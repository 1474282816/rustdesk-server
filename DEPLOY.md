# 合并版服务端（lejianwen/rustdesk-server + 官方 1.1.16）部署说明

本仓库是 [lejianwen/rustdesk-server](https://github.com/lejianwen/rustdesk-server) 的 fork，
用途：保留 lejianwen 为 `rustdesk-api` 账号体系加的 **token / JWT 校验、KeyExchange、UDP punch**，
同时把上游 `rustdesk/rustdesk-server` 的新版本合进来。

为什么需要这个合并：lejianwen 版本基线停在官方 1.1.14（2025-09），官方 1.1.16 之后
客户端登录态连接时会先对 hbbs 的 21116 做 `secure_tcp` 的 KeyExchange 握手，
官方镜像没有这段逻辑，表现为 `Failed to secure tcp: deadline has elapsed`。

## 分支约定

| 分支 | 内容 |
|---|---|
| `forapi` | 主分支，跟随 lejianwen 原版（+ 官方同步） |
| `sync/1.1.16` | 已合入官方 tag `1.1.16`，冲突按「保留 API 适配」处理 |

同步官方新版本的流程：

```bash
git fetch upstream --tags
git checkout -b sync/<新tag> forapi
git merge <新tag>
# 冲突重点：src/rendezvous_server.rs 里 token 校验 / KeyExchange / UDP punch 必须保留
cargo check
```

## 合并时固定要保留的改动

1. `src/rendezvous_server.rs`
   - token / JWT 校验（`check_token` 一系）
   - `KeyExchange` 与 `key_exchange_phase1`（客户端登录态走 secure_tcp 必需）
   - **UDP `PunchHoleRequest` 分支**：上游 1.1.16 删掉了 UDP 打洞，只保留 TCP，
     这里恢复了 UDP 分支（见文件中的中文注释）
   - `peers_online_state` 的 `as_millis()` 用 `i64`（上游把 `REG_TIMEOUT` 改成了 100s）
2. `libs/hbb_common` submodule 指向上游 `83419b6`（proto 里 token / KeyExchange 都在）
3. `check_cmd` 帮助文本的 `{}` 占位符数量要与参数个数一致（多一个会 panic）

## 服务器部署（观星云 43.240.223.83）

不再用官方 Docker 镜像跑 hbbs/hbbr，改为 systemd 直接跑编译产物。
`/opt/rustdesk/docker-compose.yml` 里两个 service 已加 `profiles: ["disabled"]`，
`docker compose up` 不会再拉起它们抢端口；两个旧容器的 restart policy 也已改为 `no`。

### 目录

| 路径 | 用途 |
|---|---|
| `/opt/rustdesk-sync` | 源码（分支 `sync/1.1.16`） |
| `/opt/rustdesk/bin/hbbs`、`hbbr` | 编译产物 |
| `/opt/rustdesk/data` | 数据目录（`id_ed25519`、`id_ed25519.pub`、`db_v2.sqlite3`） |
| `/opt/rustdesk/data.bak-*` | 切换前备份 |
| `/etc/systemd/system/rustdesk-hbbs.service`、`rustdesk-hbbr.service` | 服务单元 |

### systemd 关键配置

```ini
Environment=HOME=/opt/rustdesk/data
WorkingDirectory=/opt/rustdesk/data
ExecStart=/opt/rustdesk/bin/hbbs -r 43.240.223.83:21117
# hbbr 同环境，ExecStart=/opt/rustdesk/bin/hbbr
```

`HOME` 必须指向数据目录，否则 hbbs 会在别处重新生成密钥，和客户端里填的 Key 对不上。

### 重新编译

```bash
cd /opt/rustdesk-sync
git pull
git submodule update --init --recursive
cargo build --release -p hbbs -p hbbr
install -m755 target/release/hbbs target/release/hbbr /opt/rustdesk/bin/
systemctl restart rustdesk-hbbs rustdesk-hbbr
```

### 端口

| 端口 | 协议 | 用途 |
|---|---|---|
| 21115 | TCP | NAT 类型测试 |
| 21116 | TCP + UDP | ID 注册 / 心跳 / KeyExchange（UDP 打洞） |
| 21117 | TCP | 中继 |
| 21118 / 21119 | TCP | WebSocket（web 客户端，当前 `APP_WEB_CLIENT=0` 关闭） |

## Key 一致性

客户端里填的 Key 必须等于 `/opt/rustdesk/data/id_ed25519.pub` 的内容，
且 `rustdesk-api` 容器环境变量 `RUSTDESK_API_RUSTDESK_KEY` 也必须是同一个值
（登录态下 API 会把 Key 下发给客户端）。

当前值不要写进仓库，以服务器 `/opt/rustdesk/data/id_ed25519.pub` 为准。

## 回滚

```bash
systemctl disable --now rustdesk-hbbs rustdesk-hbbr
cd /opt/rustdesk && docker start rustdesk-hbbs rustdesk-hbbr
```

（回滚即回到官方镜像，登录态连接会重新出现 `Failed to secure tcp`。）
