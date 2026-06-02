---
name: yoooclaw-cli
description: yoooclaw（短别名 yc）独立 CLI 的总览与使用约定，教 Agent 直接调命令完成手机通知/录音/图片查询、灯效与规则、daemon 与 Relay 隧道、监控、日志、迁移、raw API、多 profile 与多 clientLabel 等操作。当用户提到 yoooclaw / yc，或想操作“手机通知插件”的本地数据与设备，而具体动作尚未匹配到更专项的 skill 时激活；也作为命令体系、全局 flags、输出契约、daemon 依赖和错误处理的索引。
---

# yoooclaw CLI（Agent-Native 总览）

`yoooclaw` 是 openclaw 手机通知插件的独立 CLI 形态，自带后台守护进程（daemon）。数据默认在 `~/.yoooclaw/`，可用 `YOOOCLAW_HOME` 覆盖。命令名 `yoooclaw`，短别名 `yc` 完全等价。

本 skill 是总览和路由器。深度任务优先转交末尾的专项 skill；具体参数以 CLI 自带 `--help` 为准，不要凭记忆补参数。

## Agent 执行约定

```bash
yoooclaw --help
yoooclaw <service> --help
yoooclaw <service> <subcommand> --help
```

- 单对象或带包装对象的结果优先用 `--format json`。
- 只有顶层数组查询需要逐条处理时才用 `--format ndjson`，例如 `notification search`、`notification +today`、`notification +recent`。`ndjson` 只会拆开顶层数组。
- 默认执行会退出的有界命令。仅在用户明确要求实时跟踪时使用 `daemon logs --follow` 或 `recording events --watch`；它们会持续占用进程并直接输出行流。
- `--profile <name>` 用于切换 profile。解析优先级是：`--profile` > `YOOOCLAW_PROFILE` > active-profile 文件 > `default`。
- `--quiet`、`--no-color` 是兼容性 flags；不要依赖它们改变业务结果。
- 不要在回复中回显 api-key、gateway token 或包含它们的完整命令输出。设置 api-key 时优先从 stdin 读取，避免 secret 出现在 shell 历史中。

### 输出契约

成功结果由具体命令决定，可能是数组、对象或 `{ "ok": true, ... }`。失败固定写到 stdout，并额外使用非零退出码：

```json
{ "ok": false, "error": { "code": "YOOOCLAW_...", "message": "...", "hint": "..." } }
```

失败时先读 `error.code`、`error.message` 和可选的 `error.hint`，再决定下一步。不要盲目重试。空数组和 `null` 资源通常表示暂无数据，不是错误。

常见错误处理：

- `YOOOCLAW_DAEMON_NOT_RUNNING`：该命令需要 daemon，先 `yoooclaw daemon start`。
- `YOOOCLAW_UNAUTHORIZED`：本地 token 与 daemon 不一致。先 `yoooclaw auth status --format json`；必要时运行 `yoooclaw auth token-rotate --format json`，保护返回的新 token，并在 daemon 已运行时执行 `yoooclaw daemon restart`。
- `YOOOCLAW_CONFIG_INVALID`：通常先初始化 profile：`yoooclaw config init`。
- `YOOOCLAW_INVALID_ARGUMENT`、`INVALID_PARAMS`、`VALIDATION_FAILED`：按 message 修正参数或 JSON。
- `YOOOCLAW_CONFIRMATION_REQUIRED`：删除、覆盖等操作需要用户确认或显式 `--yes` / `--force`。

## daemon 依赖

- 🟢 不需要 daemon：纯读磁盘或本地配置操作，例如通知/录音/图片查询、config、profile、auth 本地操作、sync、log、migrate、skills、doctor。
- 🟡 需要 daemon：控制与联通操作，例如 light、lightrule、monitor、tunnel、gateway、api、`auth check`。
- 🔵 管理 daemon：`daemon start|stop|restart|reload|status|logs`。

录音接收与 ASR 调度由 daemon 执行，但现有 `recording` 查询、事件读取和 `setup-asr` 命令本身是本地操作。`auth token-rotate` 也是本地写入；daemon 已运行时需要随后 restart 才能使用新 token。

控制类命令前可先运行：

```bash
yoooclaw daemon status --format json
```

若返回 `YOOOCLAW_DAEMON_NOT_RUNNING`，再执行 `yoooclaw daemon start --format json`。

## 命令树地图

| service | 用途 | 关键子命令 / 快捷 |
| --- | --- | --- |
| `config` 🟢 | 配置管理 | `init` / `show` / `set` / `unset` |
| `profile` 🟢 | 多 profile | `list` / `use` / `create` / `delete` |
| `auth` 🟢🟡 | 凭据、gateway token、多 api-key | `set-api-key` / `add-api-key` / `list-api-keys` / `remove-api-key` / `set-default-api-key` / `token-rotate` / `status` / `check`🟡 |
| `daemon` 🔵 | 守护进程 | `start` / `stop` / `restart` / `reload` / `status` / `logs` |
| `notification` 🟢 | 通知查询 | `search` / `summary` / `stats` / `storage-path` / `+today` / `+recent` → 见 `yoooclaw-notification-query` |
| `sync` 🟢 | 通知同步给记忆系统 | `scan` / `fetch --date` / `commit --date` |
| `recording` 🟢 | 录音查询与 ASR 配置 | `list` / `status <id>` / `storage-path` / `setup-asr` / `events` / `+latest` |
| `image` 🟢 | 图片查询 | `list` / `status <id>` / `path <id>` / `storage-path` / `+latest` |
| `light` 🟡 | 一次性灯效 | `send --segments/--preset/--rule` / `+blink` |
| `lightrule` 🟡 | 持久“通知 → 灯效”规则 | `list` / `show` / `create` / `update` / `delete` / `enable` / `disable` / `+on` / `+off` → 见 `yoooclaw-lightrule-create` |
| `monitor` 🟡 | 定时通知监控 | `list` / `show` / `create <name>` / `delete` / `enable` / `disable` |
| `tunnel` 🟡 | Relay 隧道 | `status` / `reconnect` / `+test`，支持 `--client <label>` → 见 `yoooclaw-tunnel-debug` |
| `gateway` 🟡 | 协议自检 | `test`（本地）/ `test --via-relay`（当前仍复用本地回环） |
| `log` 🟢 | 日志检索 | `log [keyword]` / `+errors` |
| `api` 🟡 | Raw HTTP escape hatch | `api <METHOD> <PATH> [--data <json|@file|->]` |
| `migrate` 🟢 | 从 openclaw 插件迁移 | `from-openclaw --dry-run` |
| `update` 🟢 | 版本检查 | `self [--beta]` |
| `skills` 🟢 | 安装内置 Skill | `list` / `targets` / `install --agent codex|claude` |
| `doctor` 🟢 | 本地环境自检 | `doctor --format json [--fix]` |

## 常用流程

```bash
# 本地环境体检；网络检查另走 tunnel / gateway
yoooclaw doctor --format json
yoooclaw daemon status --format json

# 非交互初始化：按需把 {} 换成配置 JSON
printf '{}\n' | yoooclaw config init --non-interactive --from-file - --format json

# 凭据：secret 从 stdin 读，不要把真实值写进回复
printf '%s\n' "$YOOOCLAW_API_KEY" | yoooclaw auth set-api-key - --format json
yoooclaw auth status --format json

# 通知
yoooclaw notification +today --format ndjson
yoooclaw notification summary --top 10 --sample 30 --format json

# 一次性灯效 vs 持久规则
yoooclaw light +blink --format json
yoooclaw lightrule list --format json

# Relay / 接收链路
yoooclaw tunnel status --format json
yoooclaw tunnel +test --format json
yoooclaw gateway test --format json

# Raw API：没有对应 service 命令时再使用
yoooclaw api GET /daemon/status --format json
printf '%s\n' '{"...":"..."}' | yoooclaw api POST /notifications --data - --format json
```

## 多 clientLabel

daemon 运行且 Relay 启用时，多个 api-key 会形成多个 Relay 隧道，每个 key 用 label 区分：

```bash
printf '%s\n' "$KEY" | yoooclaw auth add-api-key - --label work --format json
yoooclaw auth list-api-keys --format json
yoooclaw auth set-default-api-key work --format json
yoooclaw tunnel status --client work --format json
yoooclaw tunnel +test --client work --format json
```

通知、录音和图片查询也支持按 `--client <label>` 过滤；传 `all` 表示全部。

## 不确定路径时

1. 先用 `yoooclaw --help` 找 service，再用 `yoooclaw <service> --help` 和 `yoooclaw <service> <subcommand> --help` 看当前版本参数。
2. 没有对应命令时，用 `yoooclaw api <METHOD> <PATH>` 直达 daemon HTTP 端点（🟡）。
3. 本地环境或配置疑似异常时，用 `yoooclaw doctor --format json`；Relay 网络疑似异常时，先看 `yoooclaw tunnel status --format json` 和 daemon 日志。`yoooclaw tunnel +test --format json` 只验证 daemon 本地 ingest + 鉴权回环。

## 转交专项 skill

- 查、筛选、总结通知 → `yoooclaw-notification-query`
- 创建“通知 → 灯效”持久规则 → `yoooclaw-lightrule-create`
- 手机推送收不到、Relay 隧道排查 → `yoooclaw-tunnel-debug`
