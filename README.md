# yoooclaw Agent Skills

[![skills.sh](https://skills.sh/b/YoooClaw/skills)](https://skills.sh/YoooClaw/skills)

让 AI Agent 通过 `yoooclaw`（短别名 `yc`）操作手机通知、录音、图片、灯效、Relay 隧道与本地 daemon。

本仓库只分发 Agent Skills。使用前请先安装 `yoooclaw` CLI：

```bash
npm install -g @yoooclaw/cli
```

## 安装

### Codex + Claude Code

同时安装到 Codex 和 Claude Code 的用户级目录：

```bash
npx skills@latest add YoooClaw/skills --skill yoooclaw-cli --global --agent codex --agent claude-code --copy --yes
```

只安装到 Codex：

```bash
npx skills@latest add YoooClaw/skills --skill yoooclaw-cli --global --agent codex --copy --yes
```

只安装到 Claude Code：

```bash
npx skills@latest add YoooClaw/skills --skill yoooclaw-cli --global --agent claude-code --copy --yes
```

### Codex 内置安装器

也可以在 Codex 对话中直接输入：

```text
$skill-installer install https://github.com/YoooClaw/skills/tree/main/yoooclaw-cli
```

`@yoooclaw/cli@0.1.1` 起也自带 `yoooclaw skills install --agent codex|claude`，用于安装随 CLI 发布的内置 Skills。本仓库中的 `yoooclaw-cli` 总览 Skill 仍按上面的命令单独安装。

### Hermes Agent

Hermes 支持从 URL 安装单文件 skill：

```bash
hermes skills install https://raw.githubusercontent.com/YoooClaw/skills/main/yoooclaw-cli/SKILL.md
```

## 已有 Skills

| Skill | 用途 |
| --- | --- |
| `yoooclaw-cli` | `yoooclaw` CLI 总览、命令路由、输出契约、daemon 依赖与错误处理 |

## 更新

Codex 或 Claude Code：

```bash
npx skills@latest update yoooclaw-cli --global --yes
```

Hermes Agent：

```bash
hermes skills update yoooclaw-cli
```

发布新版本只需要把更新后的 skill 推送到 GitHub。安装器会从本仓库拉取最新内容。
