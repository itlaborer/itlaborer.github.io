# GPU 在别家云，机器在自己机房：微软开源 Unbounded 拆掉了 K8s 的 VPC 墙

## 一、先看卡点：K8s 的默认前提

算力散落在多个云和机房时，同一张网的假设就失效了，微软新开源的项目正在拆掉这堵墙。

推送版《GPU 在别家云，机器在自己机房：微软开源 Unbounded 拆掉了 K8s 的 VPC 墙》

Kubernetes 的设计前提很朴素：所有 worker 节点共享一张网。云上是一个 VPC，本地是一层扁平 LAN。单机房时代这毫无问题，算力一旦分散到多个地方，立刻散架。

三个常见的卡点：

| 场景 | 卡在哪里 |
|---|---|
| GPU 不够用，想租别家云的机器 | 不在同一个 VPC，进不了集群 |
| 机房有闲置的八卡服务器 | 隔着 NAT 和防火墙，接不进来 |
| 分公司边缘小机器想跑推理 | 连内网都出不去 |

微软 Azure 团队开源的 **Unbounded Kubernetes**，就是来撕掉这条边界线的。项目定位很直接：Kubernetes Without Boundaries。

## 二、四条路，一个终点

一句话讲清它做什么：**任何符合标准的 K8s 控制面，都能接纳来自任意位置的 worker 节点**。节点通过加密隧道回连控制面，pod、Service、DNS 照常工作，应用代码一行不改。

所有节点最终都收敛到同一个入口：unbounded-agent。这是个单独的二进制，负责把一台普通 Linux 机器变成 K8s worker，做三件事：

- 主机准备：装依赖、调内核参数、关掉跟 kubelet 打架的 Docker 和 swap
- 根文件系统准备：探测 CPU 架构和 GPU，用 systemd-nspawn 建隔离根环境，下好 containerd、runc、CNI、kubelet
- 节点启动：在 nspawn 里拉起 containerd 和 kubelet，用 bootstrap token 完成 TLS 引导

这里有个很值得学的细节：**agent 永远跑在宿主机上，被隔离的只是节点组件**。宿主机的 GPU 驱动、RDMA 设备、 infiniband 设备文件，容器里的 kubelet 直接就能看见，不用再折腾一遍设备透传。

agent 怎么送过去，有四种方式：

| 方式 | 适用场景 | 做法 |
|---|---|---|
| machina（SSH） | 机器在跑，只是没进集群 | 给一个 Machine CR，写清 SSH 地址和密钥，控制器自己连过去装 |
| Karpenter（云 API） | 机器还不存在 | pod 调度不上就调云 API 开机器，cloud-init 首次启动装 agent |
| metalman（PXE） | 连系统都没有 | DHCP 发 IP、TFTP 传 bootloader、HTTP 供内核和 initramfs |
| 手动 | 就想自己来 | kubectl 吐出安装脚本，管道给远程机器执行 |

四条渠道，一个终点。渠道再多，维护成本可控——这个收敛点选得很务实。

## 三、真正的硬骨头是网络

节点进来了只是第一步，难题是 pod 之间怎么通。云厂商 VPC 之间不通，机房在 NAT 后面，边缘设备连公网 IP 都没有，标准 CNI 在这里全部失效。

unbounded-net 引入两个概念：

- **Site（站点）**：一个物理位置，用内网 IP 段定义。节点加入时控制器拿内网 IP 匹配所有 Site 的 nodeCidrs，匹配上自动打标签归队，不用人工指定
- **GatewayPool（网关池）**：一组有公网 IP 的节点当路由器，监听 UDP 51820-51899，负责把 A 站点的流量隧道到 B 站点

一个包从 A 站点的 pod 到 B 站点的 pod，路径是：本地节点发现目标不在本网段 → 转给本站点网关 → 网关封进 WireGuard 隧道 → 对端网关解包 → 转给目标节点 → 落到目标 pod。全程对应用透明。

五种隧道按场景选：

| 类型 | 头部开销 | 加密 | 典型场景 |
|---|---|---|---|
| WireGuard | 80 字节 | 是 | 公网跨站点，外网 IP 默认选它 |
| GENEVE | 58 字节 | 否 | 内网高吞吐，内网 IP 默认选它 |
| VXLAN | 58 字节 | 否 | 网卡支持硬件卸载的内网 |
| IPIP | 20 字节 | 否 | 可信内网，开销最小 |
| None | 0 字节 | 否 | 已有专线，裸速直连 |

两个设计细节值得单独说。

**安全优先规则**：任何一个作用域显式要求 WireGuard，这条链路就用 WireGuard，不管别的配置怎么说。配置冲突时不需要人肉裁决，规则自己收敛。

**专线不套隧道**：两个站点之间已经有 ExpressRoute 或 AWS Direct Connect，就把 SitePeering 设成 meshNodes: false + tunnelProtocol: None，系统直接拿内网 IP 编程路由，走线速，零封装开销。两套方案还能在同一个集群里共存，有的站点对走公网隧道，有的走专线直连。

数据面用 eBPF 编程路由，实现上有三个关键选择：

- 只挂一个 TC egress 程序到一个 unbounded0 哑接口
- 用 LPM（最长前缀匹配）trie map 做逐目标隧道端点解析
- 隧道接口所有 peer 共用，靠 flow-based 封装区分

翻译成大白话：**不按 peer 建接口，而是按 peer 查表**。一千个节点互相建隧道接口就是百万级内核对象，共享接口加 map 查表把对象数压到常数级。这是从"能跑"到"能跑一千个节点"的分水岭。

规模化上还有两处被坑过的痕迹：SiteNodeSlice 把节点 CIDR 映射按 500 条一批切开，绕开 etcd 单对象 1.5MB 上限；网关池用 ECMP 分流加 UDP 探活，健康探测按关系作用域做，测的是"这条具体路径上节点还活着吗"，不是笼统的 ping。

## 四、顺手送的 Racer：模型权重别再被几百副本同时拉

仓库里还有个意外宝贝——Racer，Rust 写的分布式只读缓存。

要解决的问题很具体：大模型推理扩容时，几百个副本同时去拉同一个 30GB 的权重文件，源站被打爆，扩容速度取决于最慢的那次下载。

做法是把集群里每个节点的内存和本地盘池化成缓存：

- 每个文件切成 16 MiB 的页
- 每一页最多 3 个 owner 节点去源站读，其他节点从 owner 拿
- 页在节点间和磁盘上都加密，请求带签名，读到损坏页直接换源
- 同 Site 内还能走 RDMA，NVIDIA 节点可以直接写进 GPU 显存

结果是一千个节点滚动扩容时，每个页最多从源站读几次，而不是一千次。而且不用额外部署缓存服务器，没有独立的 controller Deployment，operator 看到 ClusterCache 就自动铺 DaemonSet，缓存容量和带宽随集群规模线性增长。

对跑 AI 推理的团队，这一块的价值可能比跨云纳管本身还大。

## 五、十分钟跑通（按官方文档整理，本文未实测）

官方 quickstart 是"创建一个 AKS 集群 + 接入一台远程节点"。

装 kubectl 插件：

```bash
curl -sL https://github.com/Azure/unbounded/releases/latest/download/kubectl-unbounded-linux-amd64.tar.gz | tar xz
sudo mv kubectl-unbounded /usr/local/bin/
# 或者
kubectl krew install unbounded
```

创建集群：

```bash
curl -fsSLO https://raw.githubusercontent.com/Azure/unbounded/main/hack/scripts/aks-quickstart.sh
chmod +x aks-quickstart.sh
./aks-quickstart.sh create \
  --name my-unbounded \
  --location eastus \
  --remote-node-cidr 192.168.1.0/24 \
  --remote-pod-cidr 10.245.0.0/16
```

注意 --remote-node-cidr 这个参数，它就是远程站点的内网段，后面远程节点加入时控制器靠这个段认领它。

接入远程节点，就一行：

```bash
kubectl unbounded machine manual-bootstrap my-node --site remote \
  | ssh user@<远程机器IP> sudo bash
```

验证：

```bash
kubectl get nodes -w
# 远程节点变成 Ready 后，在它上面起个 pod
kubectl run test --image=nginx --overrides='{"spec":{"nodeName":"my-node"}}'
# 从集群里其他 pod ping 它
kubectl exec -it <任意pod> -- ping <test-pod-ip>
```

已经有现成集群、不想用 AKS，走 BYO 路径：

```bash
kubectl unbounded install
kubectl unbounded site init --name onprem \
  --node-cidr 10.0.0.0/24 --pod-cidr 10.244.0.0/16
kubectl unbounded machine register my-server \
  --site onprem --ssh-host <服务器IP> --ssh-user ubuntu --ssh-key-ref my-key
```

machina 接手，SSH 过去装 agent，等节点 Ready。

## 六、冷静看：别急着上生产

| 优势 | 风险 |
|---|---|
| 真解决多云算力碎片化，成熟开源方案极少 | 官方标注 Early Development，明说会有 breaking changes |
| 四条纳管路径收敛到一个 agent | 社区还小，46 star / 18 fork，遇坑基本得自己啃源码 |
| 五种隧道、ECMP、专线直连、eBPF 共享接口，网络层有深度 | 156 个 open issue，7 个月大的项目，坑还没填完 |
| 文档分 Concepts / Guides / Reference 三层 | Site、GatewayPool、SitePeering、Machine 等 CRD 概念多，学习曲线不低 |
| 9 位 maintainer 全来自 Microsoft，周更发版，最新 v0.27.0 | 强依赖 Linux 和 eBPF，内核版本有要求，Windows 节点不支持 |
| Racer 顺手解决镜像和模型分发 | 调云 API 自动开机要把云凭据交给它，安全边界自己划 |

CNCF 还在准备阶段，目标是 Sandbox，还没进去。

## 七、我的判断

**方向是对的，工程是扎实的，团队是认真的，但现在还不到上生产的时候。**

最值得学的其实不是某个功能，而是它"让错误在架构层面不可能发生"的思路。比如私有化部署最烦的是十几个组件镜像要逐个改地址，漏一个就拉不到；一个 --image-registry 参数让 operator 和所有组件都从同一个前缀解析，结构上就不可能出现两个 registry。这比写一百条文档管用。

另一个是 agent 的重试逻辑：不记"我上次做到第几步"，每次重跑都把三个阶段走一遍，每步自己看主机现状——包装了就跳过，rootfs 注册过就保留，nspawn 还在跑就继续，配置真变了才重启服务。进度会撒谎，主机现状不会。出问题无脑重跑，不用查文档判断能不能重试。这点对运维太友好了。

如果你正在被"GPU 在别家云、机器在自己机房、集群在第三个地方"折磨，值得花一个下午跑一遍 quickstart。能跑通那行管道命令，你就已经拥有一个跨云集群了。

---

## 下期预告

**《Redfish 固件批量升级：从单台手工到 ansible 管一片》** —— 华为 iBMC 私有端点那一段怎么接，单台手工怎么变成一片机器自动跑。

---

*老柴杂货铺 · 云原生笔记*

*本文根据江达小记公开文章改写，仅借事实与选题，原创版权归原作者所有。转载需原作者授权。*
