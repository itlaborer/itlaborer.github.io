# MongoDB 备份翻车现场：一份能直接照抄的 SOP

## 一、备份做了，不等于能恢复

备份文件躺在那儿，只能证明命令退出码是零。能不能把数据捞回来，取决于边界、流程、校验这三件事。

> 这篇不讲备份原理，只讲一套能直接照抄的 mongodump / mongorestore 作业流程：能力边界、四阶段、分场景命令、高频坑、检查清单。

---

## 二、先划边界：三类场景不能用

工具用错了，后面每一步都是白忙。下面三类场景，mongodump 从根上就不适用：

- ❌ **加密集合**：启用 Queryable Encryption 或客户端字段级加密（CSFLE）的集合，官方明确不支持导出，只能走应用层导出或平台备份。
- ❌ **秒级 RPO 的灾备**：mongodump 是逻辑备份，做不到持续增量恢复。要秒级，就得用 oplog 增量方案或云厂商持续备份。
- ❌ **跨大版本直接恢复**：BSON 只能恢复到相同大版本或相同 FCV 的目标。4.4 的 dump 不能直接灌进 7.0，中间版本得逐级升。

导出形式只有两种，选错了后面会付出代价：

| 对比项 | 目录导出（默认） | 归档导出（--archive） |
|---|---|---|
| 产物 | 每库一个目录，每集合一个 .bson + .metadata.json | 全部打成一个二进制文件 |
| 索引/选项 | 在 metadata 里，可人工翻查 | 一并写进归档 |
| 恢复范围 | 可按集合挑选，灵活 | 整实例恢复、异地传输 |
| 适用场景 | 定向恢复、人工核查 | 定时归档、脚本化、异地留存 |

⚠️ 两个坑：**`--archive` 与 `--out` 互斥**；用 `--out -` 写标准输出时**不会生成 metadata**，索引和集合选项会丢。

---

## 三、三条红线，先立在前面

1️⃣ 备份文件没做过恢复演练，就不算备份。
2️⃣ 生产恢复前必须二次确认目标实例，`--drop` 会先删目标集合。
3️⃣ 任何情况下不要把连接串或密码硬编码进脚本提交到代码库。

---

## 四、四阶段 SOP：每一步都卡住再往下走

| 阶段 | 动作 | 卡点 |
|---|---|---|
| T-1 准备 | 确认窗口、数据量、版本/FCV、磁盘余量、账号权限；通知业务方 | 任一项没确认就中止 |
| T0 执行 | 可停写直接导；在线备份用 `--oplog`；分片集群先停 balancer | 一致性手段没到位就中止 |
| T0+ 校验 | 生成 SHA256、`mongorestore --dryRun`、核对库与集合清单 | 校验不过不带疑问归档 |
| T+1 归档 | 按规范落盘、上传异地、登记台账；到期清理走审批 | 未登记视为未完成 |

---

## 五、动手前：权限、版本、磁盘

- ✅ 为备份单独建账号，授予内置 `backup` 角色 + 目标库 `read` 权限；**禁止**用 root 或 `readWriteAnyDatabase` 做备份。
- ✅ 显式加 `--authenticationDatabase=admin`，否则工具会按导出库推断凭据，容易认证失败。
- ✅ 未压缩导出体积与数据量同量级，磁盘预留**不少于 1.5 倍**；开 `--gzip` 省空间但吃 CPU。
- ✅ 密码走 `--config` 指定的 YAML 文件，权限收紧到 600。命令行里的 `--password`、URI 内嵌密码可能被 `ps` 看到。
- ❌ 不要把来源不可信的 `--uri` / `--host` 传给 mongodump —— 恶意连接串可能探测本机信息。

```bash
# 源机与目标机各跑一次，结果记进台账
mongodump --version
mongorestore --version
mongosh --quiet --eval 'db.version()'
mongosh --quiet --eval 'db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })'

# /etc/mongo-tools/backup.yaml —— 只放敏感项，权限 600
password: <备份账号密码>
```

Database Tools 与 Server 的版本对应关系以官方兼容表为准，工具升级后先在只读库上小规模验证一次。

---

## 六、分场景命令：照抄前先对号入座

### 6.1 单机 / 开发环境：最简导出

```bash
# 连接本机 27017，默认输出到当前目录 dump/
mongodump

# 指定实例与输出目录（IP 已脱敏）
mongodump --uri="mongodb://backup_user@<mongodb-ip>:27017/?authSource=admin" \
  --config=/etc/mongo-tools/backup.yaml \
  --gzip --out=/backup/dev/20261202

# 单库、单集合；不指定 --db 就是整实例全导
mongodump --db=order --collection=payment --out=/backup/order-20261202
```

### 6.2 副本集：在线一致性备份（生产主力）

需要导出期间继续接受写入、又要时间点一致，就加 `--oplog`；恢复时配 `--oplogReplay` 重放导出期间的写操作。

```bash
#!/usr/bin/env bash
set -euo pipefail
TS=$(date +%Y%m%d-%H%M)
OUT=/backup/mongo/prod
mkdir -p "$OUT"

mongodump \
  --uri="mongodb://backup_user@rs0/<node1>:27017,<node2>:27017,<node3>:27017/?authSource=admin&replicaSet=rs0" \
  --config=/etc/mongo-tools/backup.yaml \
  --gzip --archive="$OUT/prod_rs0_${TS}.gz" --oplog

sha256sum "$OUT/prod_rs0_${TS}.gz" > "$OUT/prod_rs0_${TS}.gz.sha256"
```

- ✅ 种子列表会始终连 primary；不加 `--oplog` 的普通导出可用 `--readPreference=secondary` 从从库读，给主库减负。
- ❌ 只备单库/单集合时**不能**加 `--oplog`，这是硬限制，不是建议。

⚠️ **`--oplog` 四条硬限制**：① 必须副本集成员的**全量**导出，不能叠加 `--db`、`--collection`、`--query`、`--dumpDbUsersAndRoles`；② 导出期间有人做 renameCollection、带 `$out` 的 aggregate、mapReduce、改用户/角色/权限、改集群级设置，任务会**直接失败**；③ 在 mongos 上对整个分片集群导出时 `--oplog` 无效；④ 有时序集合时不要在 8.x 与 9.0 之间变更 FCV，否则 dump 无法 replay。

### 6.3 分片集群：先停均衡器，再逐组件备份

分片集群拿不到一条命令的整体快照。标准做法是停 balancer、分别备份 config server 与每个分片，完成后恢复 balancer。mongos 本身不持久化数据，不用备。

```bash
# 1) 关闭 balancer，避免备份期间 chunk 迁移
mongosh --host mongos1:27017 --eval 'sh.stopBalancer()'

# 2) 备份 config server 副本集
mongodump --host="cfgRS/<cfg1>:27017,<cfg2>:27017,<cfg3>:27017" \
  --config=/etc/mongo-tools/backup.yaml \
  --oplog --gzip --archive=/backup/sc-cfg.gz

# 3) 逐个 shard 备份（每个分片副本集重复一次）
mongodump --host="shard01/<sh1a>:27017,<sh1b>:27017" \
  --config=/etc/mongo-tools/backup.yaml \
  --oplog --gzip --archive=/backup/sc-shard01.gz

# 4) 确认无误后恢复 balancer
mongosh --host mongos1:27017 --eval 'sh.startBalancer()'
```

恢复顺序与备份顺序相反：先恢复 config server 与各分片，再启动 mongos。

---

## 七、高频翻车对照表

| 现象 | 常见原因 | 处置 |
|---|---|---|
| 恢复报 BSON 版本不兼容 | 大版本或 FCV 不一致 | 升到同版本/同 FCV，或经中间版本迁移 |
| 集合导出为空或报加密错误 | 启用了 CSFLE / Queryable Encryption | 换应用层导出或平台备份 |
| `--oplog` 启动即失败 | 叠加了范围限定参数，或导出期间有 DDL / 权限变更 | 改全量导出；与业务约定窗口冻结变更 |
| Authentication failed | 认证库推断错、账号缺 backup/read | 显式 `--authenticationDatabase=admin`，补齐授权 |
| `cannot unmarshal DNS` | Ubuntu 18.04 上用了 SRV 串 | 改非 SRV 的 `mongodb://`，或用 `--host` 直连 |
| 导出中途磁盘写满 | 没估体积、没压缩 | 加 `--gzip`、改 `--archive`、预留 1.5 倍后重跑 |
| 导出慢且拖累主库 | 单集合串行、全读 primary | 调 `--numParallelCollections`；加 `--readPreference=secondary` |
| 恢复后索引/视图/选项丢失 | 只恢复了 BSON，或曾用 `--out -` 丢 metadata | 用完整目录或归档恢复 |
| 同一 `--query` 在 9.0 结果变少 | 点号路径与 null 比较语义变化 | 改写为显式 `$exists`，升级前做结果集比对 |
| 分片各组件时间点不一致 | 备份期间 balancer 仍在迁移 | 先 `sh.stopBalancer()`，完成后再启动 |
| 密码出现在 `ps` 输出里 | 命令行传 `--password` 或 URI 内嵌 | 改 `--config` 600 权限；轮换已泄露口令 |

---

## 八、恢复才是真正的考试

- ✅ 先 `sha256sum -c` 校验归档完整性。
- ✅ 再 `mongorestore --dryRun`，只解析不落库，验证归档可读、命名空间对得上。
- ✅ 带 oplog 的备份，恢复完数据后用 `--oplogReplay` 重放导出期间的写操作。
- ❌ **不要只拷 .bson** —— 索引定义、集合选项、校验规则都在 `.metadata.json` 里。只恢复 BSON，得到的是「有数据、没索引、没分片键」的残废集合。

```bash
# 校验 + 演练（只解析不落库）
sha256sum -c prod_rs0_20261202-0200.gz.sha256
mongorestore --uri="mongodb://dba@<drill-host>:27017/?authSource=admin" \
  --gzip --archive=prod_rs0_20261202-0200.gz \
  --nsInclude="order.*" --dryRun

# 带 oplog 的正式恢复
mongorestore --uri="mongodb://dba@<target-host>:27017/?authSource=admin" \
  --gzip --archive=prod_rs0_20261202-0200.gz --oplogReplay
```

恢复后再过四关：集合数量与文档总数对得上源端量级；`db.col.getIndexes()` 索引与分片键齐全；抽 3–5 条业务主键正查；应用侧跑一次只读健康检查。

---

## 九、执行检查清单

备份前：

- □ 源端与目标端大版本 / FCV 已确认并记入台账
- □ 备份窗口已确认，必要时已通知业务方并冻结 DDL 与权限变更
- □ 磁盘余量 ≥ 数据量 1.5 倍，或已启用 `--gzip` 并重新核算
- □ 备份账号具备 backup 角色与目标库 read 权限
- □ `--config` 文件存在、权限 600，密码未进脚本或命令行
- □ 分片集群已执行 `sh.stopBalancer()`
- □ 已确认是否需要 `--oplog`，且未叠加任何范围限定参数

备份后：

- □ 已生成并留存 SHA256 校验文件
- □ 导出库、集合清单与预期一致，无遗漏、无意外包含
- □ 已抽样 `mongorestore --dryRun`，无解析错误
- □ 已按命名规范落盘，完成异地 / 跨区副本上传
- □ 台账已登记：日期、范围、文件、校验、执行人
- □ 已确认到期时间，清理动作走审批
- □ 月度抽样恢复演练已排期（每月至少 1 次）

保留策略基线：日备 14 天、周备 8 周、月备 12 个月，叠加 3-2-1 原则（3 份副本、2 种介质、1 份异地）。**最终周期以团队审批口径为准【需补充】**。

---

## 十、落地建议

日备凌晨全量归档 + 自动校验，失败即告警到值班群；每周抽一个最近归档，在隔离实例恢复并核对集合与索引清单；每月做一次审计，核对台账与保留策略执行情况。

备份这件事，命令只是开头。真正值钱的是那套「随时能恢复」的确定性。

你们在 mongo 备份上踩过什么坑？评论区聊聊。

---

## 下期预告

**《MongoDB 恢复演练：从 dryRun 到 oplogReplay》** —— 备份文件怎么在隔离实例上真正跑通一次，把「看着有」变成「真能回」。

---

*老柴杂货铺 · 运维 SOP 系列*
*转载请注明出处*
