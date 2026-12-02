# 两条命令打通异地组网：14.6k Star 的国产项目，我把它装在了所有机器上

## 一、先说结论

两条命令就能连成内网，直连不通自动走中继。

> **一句话结论**：EasyTier 用 Rust 写了一套去中心化虚拟局域网——两条命令让两台机器连上，直连打不通就自动走中继，连 NAT4 对 NAT4 都敢打。

---

## 二、先说痛点

你肯定遇到过这种场景：

想连家里那台 NAS，中间隔两层 NAT，运营商不给公网 IP。打开教程，看到的是 DDNS、端口映射、frp、TLS 证书、systemd……一套下来两小时，中间任何一步错了都不知道错在哪。

或者更日常：三台云服务器 + 一台家里软路由 + 一台笔记本，想让它们互相用内网 IP 访问，像在同一个交换机下面。

成熟方案有吗？有。ZeroTier、Tailscale、Netmaker。

但它们要么依赖海外根服务器，要么配置模型绕，要么在国内网络环境下握手握手就断了。

**EasyTier 就是冲着这个缝隙来的。**

---

## 三、它是什么

| 项目 | 数据 |
| --- | --- |
| Stars | ⭐ 14.6k |
| Forks | 🍴 1.5k |
| 语言 | Rust（单静态二进制，扔上去就能跑） |
| 协议 | LGPL-3.0，路由算法一行行可读 |
| 平台 | Win / Mac / Linux / FreeBSD / Android / OpenWrt |
| 架构 | x86 / ARM / MIPS 全覆盖 |
| 节奏 | 2023-09 建仓，至今日更 |

「去中心化」不是营销词，是架构选择：**没有服务器和客户端之分**，节点平等，谁的机器性能好谁多承担转发。

虚拟局域网拆开就三件事：

- 每台机器分配一个虚拟 IP（如 10.144.144.x）
- 每台机器知道虚拟 IP 对应哪个真实地址
- 数据包包一层从真实网络送过去，到对面拆开

传统 VPN 的做法是所有流量过一个中心服务器——简单但单点。EasyTier 让任意节点互联，自成一个网。

---

## 四、两条命令跑起来

**场景一：两台机器，都没公网 IP**（借官方公共共享节点）：

```bash
# 机器 A
sudo easytier-core -d --network-name mynet --network-secret myypass \
  -p tcp://public.easytier.top:11010

# 机器 B（参数一模一样）
sudo easytier-core -d --network-name mynet --network-secret myypass \
  -p tcp://public.easytier.top:11010
```

`--network-name` + `--network-secret` 就是这张网的唯一标识。填一样的，就是同一个局域网。

看状态：

```bash
easytier-cli peer
```

```
| ipv4         | hostname | cost | lat_ms | loss_rate | tunnel_proto | nat_type |
| ------------ | -------- | ---- | ------ | --------- | ------------ | -------- |
| 10.126.126.1 | abc-1    | Local| *      | *         | udp          | FullCone |
| 10.126.126.2 | abc-2    | p2p  | 3.452  | 0         | udp          | FullCone |
```

重点看 **cost 列**：`p2p` 说明直连没走中继，延迟 3.45ms。

**场景二：完全自建，不依赖任何公共服务**：

```bash
# 第一台机器先起
sudo easytier-core -i 10.144.144.1

# 其他机器连任意一个已在网内节点即可
sudo easytier-core -i 10.144.144.2 -p udp://第一台公网IP:11010
sudo easytier-core -i 10.144.144.3 -p udp://第一台公网IP:11010
```

**场景三：把家里整个网段带出来**：

```bash
# 家里常开的机器上
sudo easytier-core -i 10.144.144.2 -n 10.1.1.0/24
```

`-n` 就是子网代理。加完之后全网自动收到这条路由，在外面直接 ping 10.1.1.20 那台打印机就行，不用手动改路由表。

**场景四：手机连进来（最实用的一招）**：

```bash
sudo easytier-core -i 10.144.144.1 \
  --network-secret portal-secret \
  --vpn-portal wg://0.0.0.0:11013 \
  --vpn-portal-private-key "$(wg genkey)" \
  --vpn-portal-client phone=10.144.144.3

# 导出标准 WireGuard 配置
easytier-cli vpn-portal
```

把 Endpoint 换成公网 IP，导入手机 WireGuard 客户端就通了。

💡 这招的价值：手机上**不用装 EasyTier**，用系统原生支持的 WireGuard 客户端，耗电和稳定性都比第三方 VPN App 好。

---

## 五、它凭什么能打通 NAT4 对 NAT4

这部分是我最想讲的。读了一遍源码里 connectivity 层的逻辑，连接建立分四步：

### 第一步：量 NAT 类型

```
pub enum UdpNatType {
    Unknown,
    Open(NatType),                 // 公网直连
    Cone(NatType),                 // 锥形：FullCone / Restricted / PortRestricted
    EasySymmetric(NatType, bool),  // "好说话"的对称型
    HardSymmetric(NatType),        // 铁板一块的对称型
}
```

对称型 NAT 本来是打洞的死敌——每发一个包就换端口，你猜不到对面用哪个端口敲你。

但现实中很多运营商的 NAT 是**端口增量可预测**的。EasyTier 把它单独分了一类叫 `EasySymmetric`，专门给了打法。

分类粒度，直接决定能不能打通。

### 第二步：按组合选打法

```
pub enum UdpPunchClientMethod {
    None,              // 放弃，走中继
    ConeToCone,        // 两边锥形：经典打法
    SymToCone,         // 一边对称一边锥形：锥形侧主动敲门
    EasySymToEasySym,  // 两边都"好说话"：端口预测
}
```

最值得看的不是有四种方法，而是它**明确写了什么时候放弃**——HardSymmetric 对 HardSymmetric 直接返回 None，老老实实走中继，不做无用重试。

工程上这叫：**知道边界在哪。**

### 第三步：Noise 握手 + 分层加密

握手走 Noise 协议（XX 模式）+ x25519，加密支持 AES-GCM / ChaCha20 / ring / OpenSSL 多后端。

加密是**分层**的：第一层节点间隧道加密，第二层可选叠加 WireGuard——既能跟自家节点通信，也能把外部 WireGuard 客户端接进来，两套密钥体系互不干扰。

### 第四步：OSPF 算下一跳

这是它区别于「简单 P2P 打洞工具」的地方——内置 OSPF 路由，全网拼成有向图后跑**两轮 Dijkstra**：

```
// 第一轮：边权归一化成 1，只算最少跳数
let path_len_map = dijkstra(graph, start_node, None, normalize_edge_cost);
// 第二轮：只在最短跳数子图里，按真实延迟挑最低代价
```

为什么要两轮？

只按延迟算，可能选出一条 7 跳 30ms 的路，而实际有一条 2 跳 35ms 的路——省 5ms，代价是每个包多穿 5 个节点、多 5 次转发，抖动和丢包风险完全不成比例。

**先保跳数合理，再在同等跳数里挑最快的。** 典型的工程折中，不是纯粹的算法最优。

还有个小技巧：节点可以打 `avoid_relay_data` 标记（「别拿我当中转站」），实现是给边加一个几乎无穷大的代价：

```
if peer_avoid_relay_data {
    cost += AVOID_RELAY_COST;   // = i32::MAX
}
```

不删边、不改图结构，Dijkstra 自己绕开。还原真实延迟时对常量取模：

```
path_latency: (*costs.get(dst).unwrap() % AVOID_RELAY_COST) as i32,
```

一个常量，两个用途，挺省。

---

## 六、和 Tailscale / ZeroTier 怎么选

| 维度 | EasyTier | Tailscale | ZeroTier |
| --- | --- | --- | --- |
| 架构 | 去中心化，节点平等 | 中心控制面（海外） | 中心根服务器（海外） |
| 国内连通性 | ✅ 公共共享节点 + 自建灵活 | ⚠️ Derp 中继在海外，握手易断 | ⚠️ 根服务器不稳定 |
| NAT4 对 NAT4 | ✅ 尝试打通（EasySymmetric 端口预测） | ⚠️ 依赖打洞成功率 | ⚠️ 一般 |
| 手机接入 | 系统原生 WireGuard 客户端 | 专属 App | 专属 App |
| 部署 | 单静态二进制，OpenWrt 有 ipk | 客户端为主 | 客户端为主 |
| 源码可读性 | LGPL-3.0 全开源，路由可读 | 客户端开源，控制面闭源 | 部分开源 |
| 中文文档 / 社区 | ✅ 文档 + QQ 群 | 英文为主 | 英文为主 |

一句话：**国内网络环境 + 想自建 + 有几台机器要连内网，EasyTier 是目前摩擦最小的一条路。**

---

## 七、优缺点，说点不客气的

**优点：**

- 打洞能力是真的强，NAT4 对 NAT4 很多商业方案直接放弃了，它还在尝试
- 自建成本极低：1 核 1G 小机器当共享节点能撑不少设备
- 客户端齐全，GUI 是 Tauri 写的，不难看
- 中文文档 + QQ 群，出问题有人能问

**注意事项：**

- ⚠️ **不是给小白的玩具**。参数多，`-p`、`-n`、`--vpn-portal` 各有讲究，配错了不报错只是不通，排查靠 `easytier-cli` 一条条看
- ⚠️ **481 个 open issue**。已知坑：UDP 高延迟时带宽下降、OpenWrt 上 10.0.0.0/8 路由污染、FullCone 下 KCP 模式不通
- ⚠️ **v2.7.0 是 Pre-release 且有不兼容变更**：`--config-server` 纯 token 写法废弃、WireGuard 入口配置格式全换，升级前必看 upgrade notes
- ⚠️ **公共节点是共享的**。带宽看当天人数，上生产自己起一个
- ⚠️ **中继不是免费的**。打洞失败走中继时延迟和带宽受中继质量影响——好在 `easytier-cli peer` 的 cost 列会直接告诉你现在是 p2p 还是中继

---

## 八、一句话总结

**EasyTier 把「异地组网」从两小时教程压成两条命令，同时底层该有的东西——NAT 分类、打洞策略、OSPF 选路、分层加密——一样没省。**

这种「上层极简、下层极硬」的组合，是我很喜欢的工程审美。

它不完美：issue 多、参数多、升级会踩坑。但如果你正好有几台机器要连内网，而手上的方案又卡在公网 IP 或运营商 NAT 上，值得花半小时试一下。

毕竟装它的成本，只有一行 curl。

---

💬 **你用过 ZeroTier、Tailscale 还是 EasyTier？踩过什么坑？评论区聊聊。**

🔗 相关链接：

- GitHub：https://github.com/EasyTier/EasyTier
- 官网与文档：https://easytier.cn
- 精简版（仅基础组网）：https://github.com/EasyTier/easytier-mini

---

## 下期预告

**《Redfish 固件批量升级：从单台手工到 ansible 管一片》** —— 含华为 iBMC 私有端点的坑位实录，敬请期待。

---

*老柴杂货铺 · 工具选型系列*
*转载请注明出处*
