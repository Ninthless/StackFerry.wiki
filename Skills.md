# Skills

Skills 在 StackFerry 里只保留一份副本，再投影到你勾选的 CLI。不必在 Claude、Codex、Grok 里各装一遍。

技能须含 `SKILL.md`，且 YAML frontmatter 里有 `name` 与 `description`。`name` 只能用小写字母、数字和连字符。

## 本机导入

右上角 **导入技能**：选中单个技能文件夹，或包含多个技能的目录。StackFerry 会复制到自己的目录中管理。

磁盘上已经有、但尚未纳入 StackFerry 的技能会标为 **磁盘上已有**，可选择 **纳入目录**。

## 市场

1. 点 **仓库**，粘贴 GitHub 仓库链接。一般粘贴仓库根即可；只要某个目录时，可用 `github.com/owner/repo/tree/main/skills` 这种目录链接。
2. 点 **刷新**，扫描其中的 `SKILL.md`。
3. 在市场里 **安装** / **更新**。也可 **全部更新**。

卸载会删除 StackFerry 目录中的副本，并在 Claude、Codex、Grok 中停用该技能。

## 投影到哪些 CLI

每个技能可分别勾选：

| 目标 | 链接到 |
| --- | --- |
| Claude | `~/.claude/skills` |
| Codex | `~/.agents/skills`（以及旧的 `~/.codex/skills`） |
| Grok | `~/.grok/skills` |

Grok 开关**只**链接 `~/.grok/skills`。Grok Build 仍可能自行读取 Claude 与 Agents 技能。
