# 升级与迁移太一

**v3.8.4 → v3.8.5。** 备份 Controller 和 Agent 状态、密钥、服务配置与二进制。执行签名更新并重启 Controller，数据库从 163 原地迁移至 170，保留节点注册。旧升级任务尚未完成时，请先核对相关主机的运行版本。检查配置下发结果和真实请求。降级时同时恢复升级前匹配的状态和二进制。[v3.8.5 发行说明](release-3.8.5.md)

### 升级远端 Agent

逐台排空流量。首次从 v3.8.4 升级时，请手动安装已验证的 v3.8.5 二进制，保留现有注册信息、环境和状态目录。标准 Linux systemd 安装使用 `/usr/local/bin/tiyi` 时，在远端主机上执行以下命令启用监督模式并重启服务。自定义服务选项需重新指定。

```sh
sudo /usr/local/bin/tiyi install --mode agent --unit-name tiyi-agent --binary-path /usr/local/bin/tiyi
sudo systemctl restart tiyi-agent.service
```

后续更新可在**节点 → 全部节点 → 升级 Agent**中操作。受监督的 Agent 需能通过 HTTPS 访问 Controller 的 `/api/agent/upgrades/` 路径。核对受影响站点，选择签名版本，确认重启。验证工作进程版本、节点配置和实际流量后再将节点加入负载均衡池。回滚工作进程时需保留上一个健康版本的签名包。前台运行或未开启监督模式的 Agent 需手动更新。

只要还有已注册的 Agent 不支持共享策略文件，Controller 就会发布内联策略的 v10 配置包。全部支持后可发布 v11。发布 v11 后如需降级至 v3.8.4，请恢复匹配的升级前备份。

**v3.8.3 → v3.8.4。** 签名更新前请备份完整安装和二进制。重启后 Controller 数据库原地迁移，保留 Agent 注册。检查健康状态、节点应用结果和业务流量。回退时请一起恢复匹配的备份和二进制。导入大型 GeoIP 数据库前请为新旧两份数据和预写日志留足空间。[v3.8.4 发行说明](release-3.8.4.md)

先备份完整安装和匹配的二进制，再按指南执行签名更新。保留 Controller 状态和 Agent 注册。重启后核对服务健康、配置发布结果和站点正常流量。

Controller 和 Agent 支持读取上一版配置包。还有已注册的 Agent 未上报共享策略文件能力时，Controller 继续发布上一版格式。升级 Agent 后核对节点应用结果。升级 Controller 状态或发布新版配置包后，如需回退，请恢复匹配的升级前 Controller 备份以及受影响的 Agent 状态。v3.7.2 及更早版本请按指南重建状态。[发行说明](release-3.8.3.md)

v3.8.0 → v3.8.1：先备份，按常规签名更新、重启并验证；启动时迁移 v3.8.0 状态，不要清除。发布新版自定义规则格式前升级远端 Agent，详见 [v3.8.1 发行说明](release-3.8.1.md)。

先按目标选择流程：

| 目标 | 流程 |
|---|---|
| 在原主机安装兼容的签名版本 | 备份 → `tiyi update --yes` → 重启 → 验证 |
| 不改变状态格式，把 Controller 搬到新主机 | 停止源端 → 完整复制状态和配置 → 在目标端用相同版本启动 |
| 安装无法读取当前状态的版本 | 备份 → `uninstall --purge` → 用保留的二进制更新 → `install --now` → 重新配置 |

更新器只验证发行元数据、校验和与签名，没有硬编码最低版本，也不替代数据兼容性判断。
更新前应阅读目标版本说明，并先保存可回滚副本。

<a id="backup"></a>
## 先准备一份能恢复的备份

日常备份也可直接使用本节，不需要执行后面的升级或 purge。下面针对默认 systemd 安装；
自定义数据库、外部 KEK、证书、license 或其他持久目录时，把实际路径一起纳入。
备份会短暂停止本节点业务，先安排维护窗口或切流，确认磁盘空间足够。

```sh
tiyi --version
sudo systemctl cat tiyi
TIYI_BACKUP_ID=$(date -u +%Y%m%dT%H%M%SZ)
sudo install -d -m 0700 /var/backups/tiyi
sudo systemctl stop tiyi
sudo tar --xattrs --acls -C / \
  -czf "/var/backups/tiyi/tiyi-${TIYI_BACKUP_ID}.tar.gz" \
  var/lib/tiyi etc/tiyi etc/systemd/system/tiyi.service usr/local/bin/tiyi
sudo tar -tzf "/var/backups/tiyi/tiyi-${TIYI_BACKUP_ID}.tar.gz" >/dev/null
sudo systemctl start tiyi
sudo tiyi system health
```

归档和目录读取都应成功，服务恢复健康后，将备份复制到独立且受限的存储，记录实际二进制版本、配置路径和时间。
备份含私钥和账号数据，不能作为普通工单附件。归档失败时恢复原服务并处理磁盘/路径问题，不继续升级。
恢复演练按下方[迁移到另一台主机](#restore)进行：在隔离目标上使用备份里的匹配二进制和完整状态，验证登录、站点、证书与请求。
不要在同一业务入口同时运行两个独立恢复出的 Controller。站点 JSON 导出和单独复制 `state.db` 不能代替这份完整一致备份。

## 日常签名更新

先完成[备份](#backup)，核对目标版本的状态和 Agent 协议兼容性。以下只运行一次更新；强制 Gitee 时用 `sudo tiyi update --yes --mirror gitee` 替代默认更新命令。

目标版本的状态与 Agent 协议兼容时：

```sh
tiyi --version
sudo tiyi update --check
sudo tiyi update --yes                 # GitHub，失败自动回退 Gitee
sudo systemctl restart tiyi
tiyi --version
sudo tiyi system health
sudo journalctl -u tiyi -b -n 200 --no-pager
```

`update` 验证成功后原子替换 `/usr/local/bin/tiyi`，但不会重启正在运行的进程。

## 状态不兼容的更新

先运行 `sudo tiyi update --check` 核对目标。`update` 选择当前频道的最新发行版，没有 `--version` 参数；
只有目标确实是你已审核的版本时才执行下面的更新。如果要固定 v3.8.0 而频道已经有更新版本，
先按[离线安装的下载与签名核验](installation.md)准备对应架构的 v3.8.0 文件，备份/purge 后用
`sudo install -m 0755 tiyi-release/tiyi /usr/local/bin/tiyi` 替代下面的 `update --yes`，核对版本后再安装服务。


v3.8.0 无法读取 v3.7.2 或更早版本创建的状态。完成这一次过渡时，应把旧安装保存为
离线回滚归档，并用空状态和空配置启动。不要把旧归档导入新的在线路径；重建
Controller 后重新注册每一个远程 Agent。

### 1. 停止并归档

```sh
tiyi --version
systemctl cat tiyi
sudo systemctl stop tiyi

stamp=$(date -u +%Y%m%dT%H%M%SZ)
sudo install -d -m 0700 /var/backups/tiyi
sudo tar --xattrs --acls -C / \
  -czf "/var/backups/tiyi/tiyi-before-update-${stamp}.tar.gz" \
  var/lib/tiyi \
  etc/tiyi \
  etc/systemd/system/tiyi.service \
  usr/local/bin/tiyi
sudo sha256sum "/var/backups/tiyi/tiyi-before-update-${stamp}.tar.gz"
sudo tar -tzf "/var/backups/tiyi/tiyi-before-update-${stamp}.tar.gz" | head
```

若二进制、状态、配置、license、证书或密钥使用了自定义路径，把它们加入归档。
归档和校验和必须放在太一在线目录之外。归档可能包含私钥、密码、Token、请求证据和
个人数据，应按密钥等级保护。

### 2. purge、更新并安装

`uninstall --purge` 会删除服务 unit、`/var/lib/tiyi`、`/etc/tiyi` 和服务账号，
但有意保留 `/usr/local/bin/tiyi`，因此旧二进制可以把同一个文件替换为已验证版本：

```sh
sudo /usr/local/bin/tiyi uninstall --purge
sudo /usr/local/bin/tiyi update --yes --mirror gitee
/usr/local/bin/tiyi --version
sudo /usr/local/bin/tiyi doctor --mode run
sudo /usr/local/bin/tiyi install --now
sudo systemctl status tiyi --no-pager
sudo journalctl -u tiyi -b -n 200 --no-pager
sudo /usr/local/bin/tiyi system health
```

若保留的二进制没有 `update` 命令，先验证归档，只删除那个准确的二进制路径，再运行
公开安装器。保存新的一次性管理员密码，重新创建审核过的站点、策略、证书、认证、
信任、SIEM 和告警配置；重新注册每一个远程 Agent，不要把旧身份、spool 或 bundle
缓存恢复到 v3.8.0。

<a id="restore"></a>
## 把 Controller 迁移到另一台主机

两台主机应尽量使用**完全相同的太一版本**。只有目标版本说明明确声明状态兼容时，
才可以直接迁移到更新版本；单向 schema 变化应先在隔离副本上测试。

必须复制**完整状态目录**，不能只复制 `state.db`。`/var/lib/tiyi` 还可能包含 SQLite
WAL 文件、默认 KEK、日志/明细分区、请求证据、CRS 数据、发行制品、生成 bundle 和
内嵌 Agent 身份。同时复制 `/etc/tiyi`，以及配置引用的外部 KEK、license、证书和
密钥文件。

### 1. 获取一致的源端归档

```sh
tiyi --version
systemctl cat tiyi
sudo systemctl stop tiyi
stamp=$(date -u +%Y%m%dT%H%M%SZ)
sudo install -d -m 0700 /var/backups/tiyi
sudo tar --xattrs --acls -C / \
  -czf "/var/backups/tiyi/tiyi-migrate-${stamp}.tar.gz" \
  var/lib/tiyi etc/tiyi
sudo sha256sum "/var/backups/tiyi/tiyi-migrate-${stamp}.tar.gz"
```

生成最终归档后不要再启动源端。记录自定义 unit 选项、drop-in 与注入的环境变量，
再通过有认证的通道传输归档和校验和。

### 2. 在干净目标主机恢复

安装同一签名版本，先创建服务账号和 unit，但不要启动。把 `vX.Y.Z` 和归档文件名
替换为源端准确值：

```sh
source_tag=vX.Y.Z
archive=/secure/path/tiyi-migrate-YYYYMMDDTHHMMSSZ.tar.gz
curl -fsSL https://www.tiyisec.com/install.sh \
  | TIYI_VERSION="$source_tag" bash
sudo /usr/local/bin/tiyi install

sudo sha256sum "$archive"
sudo tar --xattrs --acls -C / -xzf "$archive"
sudo chown -R tiyi:tiyi /var/lib/tiyi
sudo chgrp -R tiyi /etc/tiyi
sudo chmod -R g+rX /etc/tiyi

sudo /usr/local/bin/tiyi doctor --mode run --fix-state-ownership
sudo /usr/local/bin/tiyi install --now
sudo systemctl status tiyi --no-pager
sudo journalctl -u tiyi -b -n 200 --no-pager
sudo /usr/local/bin/tiyi system health
```

解压前先把目标端校验和与源端记录值进行比较。在运行 `doctor` 前重建审核过的 unit
定制并恢复所有外部文件，保证 `tiyi` 服务用户可读。启动后检查站点、
证书、远程 Agent 状态、当前 bundle revision、`tiyi audit verify` 和本地 `/metrics`。

严禁源端与克隆的 Controller 同时运行：它们共享部署身份、签名密钥和 Agent 信任。
回滚时必须先停止目标端，再启动未改动的源端。两边一旦都接受过写入，不能合并两份
状态树。

## 排查失败

```sh
sudo /usr/local/bin/tiyi doctor --mode run
systemctl status tiyi --no-pager
journalctl -u tiyi -b -n 200 --no-pager
journalctl -u tiyi -f
ss -ltnp
```

- 安装器拒绝表示新主机安装器发现了已有二进制、状态、配置或 unit，应改用升级或
  迁移流程。
- schema 不兼容表示目标二进制无法读取该状态；停止服务，改用匹配的二进制，或恢复/
  重置预期状态。
- sudo 下 `command not found` 通常是 `secure_path` 未包含安装目录；请明确使用
  `/usr/local/bin/tiyi`。
- 更新失败不会破坏现有二进制；修复镜像、网络、磁盘空间或权限后重试。

Prometheus 接入见[日常运维：接入 Prometheus](operations.md#7-接入-prometheus)，
其他问题见[排障](troubleshooting.md)。
