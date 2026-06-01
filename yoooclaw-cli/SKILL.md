---
name: yoooclaw-cli
description: yoooclaw（短别名 yc）独立 CLI 的总览与使用约定，教 Agent 直接调命令完成手机通知/录音/图片查询、灯效与规则、daemon 与隧道、监控、Relay、日志、迁移、raw API 等操作。当用户提到 yoooclaw / yc，或想操作"手机通知插件"的本地数据与设备，而具体动作尚未匹配到更专项的 skill 时激活；也作为命令体系、全局 flags、--format 输出契约和错误码的索引。查询类纯读磁盘不需要 daemon（🟢），控制类需 daemon 在跑（🟡）。
---

# yoooclaw CLI（Agent-Native 总览）

`yoooclaw` 是 openclaw 手机通知插件的**独立 CLI 形态**，自带后台守护进程（daemon），数据在 `~/.yoooclaw/`（`YOOOCLAW_HOME` 可覆盖）。命令名 `yoooclaw`，**短别名 `yc` 完全等价**。

CLI 自身就是工具表：所有命令统一 `--format`、统一错误 schema，专为 Agent 消费设计。先读本 skill 建立全局认知，深度任务转交对应专项 skill（见末尾）。

## 何时用本 skill

- 用户提到 "yoooclaw" / "yc"，或想查/操作手机通知、录音、图片、灯效设备。
- 不确定该用哪个子命令时——先按下方命令树地图定位。
- 需要回顾全局 flags、`--format` 输出约定、`YOOOCLAW_*` 错误码处理时。

## 全局约定（每条命令都适用）

```bash
yoooclaw --help                 # 顶层 service 列表
yoooclaw <service> --help       # 某 service 的子命令与 options
```

- `--format json|pretty|table|ndjson`：**TTY 默认 pretty，管道默认 json**。Agent 批量消费首选 `--format ndjson`（每条一行 JSON，便于流式逐条处理），单对象结果用 `--format json`。
- `--profile <name>`：切换 profile（默认 `default`），多数据集时显式带上。
- `--quiet`：只输出最终结果，抑制进度日志。`--no-color`：关终端颜色。

### 输出契约（成功/失败同走 stdout）

```json
// 成功
{ "ok": true, ... }
// 失败（额外以非零退出码表达）
{ "ok": false, "error": { "code": "YOOOCLAW_...", "message": "...", "hint": "..." } }
```

失败时**先读 `error.message` 和 `error.hint`** 再决定下一步，不要盲目重试。常见码：

- `YOOOCLAW_DAEMON_NOT_RUNNING` → 该命令需 daemon：先 `yoooclaw daemon start` 再重试。
- `YOOOCLAW_UNAUTHORIZED`（401）→ token 不一致：`yoooclaw auth status` 排查，必要时 `auth token-rotate` 后重启 daemon。
- `YOOOCLAW_INVALID_ARGUMENT` / `VALIDATION_FAILED` → 按 message 修正参数/JSON。
- 空结果（如当天无通知返回 `[]`）**不是错误**，直接据此回复"暂无"。

## daemon 依赖标记

- 🟢 **不需要 daemon**：纯读磁盘或纯本地操作（通知/录音/图片查询、config、auth 本地检查、log、migrate）。
- 🟡 **需要 daemon 在跑**：控制类与联通类（light、lightrule、monitor、tunnel、gateway、api、auth check）。
- 🔵 **管理 daemon 自身**：daemon start/stop/restart/status/logs。

控制类前先确认：`yoooclaw daemon status`，未运行 → `yoooclaw daemon start`。

## 命令树地图（按需深入 `--help`）

| service | 用途 | 关键子命令 / 快捷 |
| --- | --- | --- |
| `config` 🟢 | 配置管理 | `init` / `show` / `set` / `unset` |
| `profile` 🟢 | 多 profile | `list` / `use` / `create` / `delete` |
| `auth` 🟢🟡 | 凭据与鉴权 | `set-api-key` / `add-api-key` / `list-api-keys` / `token-rotate`🟡 / `status` / `check`🟡 |
| `daemon` 🔵 | 守护进程 | `start` / `stop` / `restart` / `reload` / `status` / `logs -f` |
| `notification` 🟢 | 通知查询 | `search` / `summary` / `stats` / `+today` / `+recent` → **见 yoooclaw-notification-query** |
| `sync` 🟢 | 通知同步给记忆系统 | `scan` / `fetch --date` / `commit --date` |
| `recording` 🟢🟡 | 录音 | `list` / `status <id>` / `setup-asr` / `events --watch` / `+latest` |
| `image` 🟢 | 图片 | `list` / `status <id>` / `path <id>` / `+latest` |
| `light` 🟡 | 灯效硬件（一次性） | `send --segments/--preset/--rule` / `+blink`（连通测试） |
| `lightrule` 🟡 | 持久"通知→灯效"规则 | `list` / `create` / `update` / `enable` / `disable` / `+on` / `+off` → **见 yoooclaw-lightrule-create** |
| `monitor` 🟡 | 定时通知监控（cron） | `list` / `create <name>` / `enable` / `disable` |
| `tunnel` 🟡 | Relay 隧道 | `status` / `reconnect` / `+test` → **见 yoooclaw-tunnel-debug** |
| `gateway` 🟡 | 协议自检 | `test`（模拟手机端调 /notifications） |
| `log` 🟢 | 日志检索 | `log [keyword]` / `+errors` |
| `api` 🟡 | Raw HTTP escape hatch | `api <METHOD> <PATH> --data ...` |
| `migrate` 🟢 | 从 openclaw 插件迁移 | `from-openclaw --dry-run` |
| `update` 🟢 | 版本检查 | `self [--beta] [--json]` |
| `skills` 🟢 | 把内置 Skill 装到 Agent 目录 | `list` / `targets` / `install --agent claude` |
| `doctor` 🟢🟡 | 环境自检 | `doctor [--json] [--fix]` |

## 高频用法速查

```bash
# 状态体检（最常用的起手式）
yoooclaw daemon status --format json
yoooclaw doctor --json

# 通知：今天收到什么 / 总结
yoooclaw notification +today --format ndjson
yoooclaw notification summary --top 10 --sample 30 --format json

# 灯效：一次性测试 vs 持久规则
yoooclaw light +blink                       # 立即闪一次（连通测试）
yoooclaw lightrule list --format json       # 看已有持久规则

# 隧道/接收链路排查
yoooclaw tunnel +test --format json
yoooclaw gateway test --format json

# Raw API（没有对应 service 命令时的兜底）
yoooclaw api GET /daemon/status
echo '{"...":"..."}' | yoooclaw api POST /notifications --data -
```

## 不确定路径时的兜底

1. 先 `yoooclaw --help` 找 service，再 `yoooclaw <service> --help` 看子命令与 options。
2. 仍无对应命令 → 用 `yoooclaw api <METHOD> <PATH>` 直达 daemon HTTP 端点（🟡）。
3. 环境/配置疑似有问题 → `yoooclaw doctor --json` 一键自检（`--fix` 尝试自动修复）。

## 转交更专项的 skill

- **查/筛/总结通知** → `yoooclaw-notification-query`（流式 ndjson、时间/应用/发送人筛选）。
- **创建"通知→灯效"持久规则** → `yoooclaw-lightrule-create`（从 stdin 提交规则 JSON）。
- **手机推送收不到 / 隧道排查** → `yoooclaw-tunnel-debug`（daemon/tunnel/gateway 组合自检）。
