# MCP

在 StackFerry 里维护一份 MCP 服务器目录，再按 CLI 开关投影到 Codex、Claude、Grok。导入不会覆盖你在 StackFerry 里已有的同名服务器。删除时，会从目录以及已启用的 CLI 配置中移除该服务器；**StackFerry 未管理的服务器不会改动**。

## 添加

右上角添加。ID 是写入各 CLI 配置的键，须以字母开头，只能用小写字母、数字、连字符或下划线。

### stdio

| 字段 | 说明 |
| --- | --- |
| 命令 | 可执行文件 |
| 参数 | 多个参数用空格分隔 |
| 工作目录 | 可选 |
| 环境变量 | 名称 / 值 |

### HTTP

| 字段 | 说明 |
| --- | --- |
| URL | `http` 或 `https` |
| 请求头 | 名称 / 值 |
| Bearer 环境变量 | 仅 Codex 用该环境变量填充 `Authorization`。Claude Code 与 Grok 请写在请求头里 |

**启用到** 可勾选 Claude、Codex、Grok。

## 从 CLI 导入

右上角 **从 CLI 导入**，读取当前机器上 Codex `config.toml`、Grok `config.toml`、Claude `~/.claude.json` 里已有的 MCP 定义。已在 StackFerry 中的同名 ID 会保留，不会被覆盖。
