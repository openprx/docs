---
title: 从 OpenPR 迁移
description: Sylvode 原名 OpenPR。本页列出所有改名项、保持不变的标识、弃用窗口、冲突规则以及升级步骤。
---

# 从 OpenPR 迁移

Sylvode 原名 **OpenPR**。产品本身、命令行工具、配置文件、compose 变量、MCP 资源 URI、发布归档、协议请求头以及配套的 Webhook 服务现在都使用 Sylvode 名称。你的数据不需要迁移：REST API、MCP 工具名、数据库对象和插件 ABI 保留原有标识，也不需要重命名数据库或数据目录。

## 兼容窗口

- 下文列出的所有旧名称在**整个 1.x 周期内继续可用**，与对应新名称走同一条代码路径。
- 自 **v1.0** 起，使用旧名称会产生**弃用警告**，警告中写明旧名称、替代名称和最早移除版本。
- 旧名称的移除**不早于 v2.0**，并且必须另有一份获得通过的移除决策。

警告出现的位置：

| 使用的旧名称 | 警告 |
|---|---|
| 以 `mcp-server` 名称调用 CLI 子命令 | 每个进程在 stderr 输出一行。标准输出逐字节不变。 |
| `mcp-server serve` | 不告警。服务形态的可执行名是稳定的服务标签。 |
| 默认发现到 `config/openpr.toml` | 每个进程启动时输出一条 `warn` 日志。显式传入 `--config <旧路径>` 不告警。 |
| `OPENPR_*` 或 `MCP_SERVER_PORT` compose 变量 | `scripts/start.sh` 按变量名在 stderr 提示一次。 |
| `openpr://` MCP 资源 URI | 响应携带 `_meta.deprecation`，包含 `replaced_by` 和 `earliest_removal: "2.0"`。资源正文不变，list 端点只返回 `sylvode://` URI。 |

警告不会改变退出码，警告输出失败也不会导致命令失败。

## 改名项

### 产品入口

| 旧名称 | 新名称 |
|---|---|
| 作为 CLI 使用的 `mcp-server` | `sylvode` |
| `config/openpr.toml`、`config/openpr.compose*.toml`（默认发现） | `config/sylvode.toml`、`config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`、`OPENPR_API_PORT`、`OPENPR_FRONTEND_PORT`、`MCP_SERVER_PORT`、`OPENPR_RUNTIME_BASE`、`OPENPR_FRONTEND_DOCKERFILE`、`OPENPR_WEBHOOK_PORT`、`OPENPR_WEBHOOK_IMAGE`、`OPENPR_WEBHOOK_CONFIG`（compose 变量） | `SYLVODE_BIND_HOST`、`SYLVODE_API_PORT`、`SYLVODE_FRONTEND_PORT`、`SYLVODE_MCP_PORT`、`SYLVODE_RUNTIME_BASE`、`SYLVODE_FRONTEND_DOCKERFILE`、`SYLVODE_WEBHOOK_PORT`、`SYLVODE_WEBHOOK_IMAGE`、`SYLVODE_WEBHOOK_CONFIG` |
| `openpr://` MCP 资源 URI | `sylvode://` |
| `openpr-<target>` 发布归档 | `sylvode-<target>` |
| 仓库 `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

上表中的 compose 变量是唯一涉及的环境变量：`api`、`worker` 和 `mcp-server` 完全不读取环境变量，所有设置都来自 TOML 配置文件。Webhook 服务自身的 `OPENPR_WEBHOOK_SAFE_MODE` 开关不是 compose 变量，不在本次改名范围内。

### Webhook 服务

| 旧名称 | 新名称 |
|---|---|
| 显示名称 OpenPR-Webhook | Sylvode Webhook |
| 可执行文件 `openpr-webhook` | `sylvode-webhook` |
| 镜像 `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| 入站签名请求头 `x-openpr-signature` | `x-sylvode-signature` |

### 协议请求头

| 位置 | 新标识 | 兼容方式 |
|---|---|---|
| MCP 到 API 的归因请求头 | `X-Sylvode-MCP-Tool`、`X-Sylvode-MCP-Surface` | 整个 1.x 周期内 MCP 服务器同时发送值相同的 `X-OpenPR-MCP-Tool` 和 `X-OpenPR-MCP-Surface`；API 两套都接受。 |
| 附件计数响应头 | `X-Sylvode-Attachment-Count`、`X-Sylvode-Attachment-File-Count` | API 同时返回值相同的 `X-OpenPR-Attachment-Count` 和 `X-OpenPR-Attachment-File-Count`。 |
| 出站 Webhook 的 `User-Agent` | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | 旧标记保留在注释段中。见下文[行为变化](#user-agent)。 |

## 保持不变的标识

以下是稳定标识，不改名，也没有移除计划：

- REST API 前缀 `/api/v1` 及其 schema 标识
- MCP 工具名及其输入输出 schema
- 数据库、角色、表、列名称以及迁移历史，例如名为 `openpr` 的数据库和角色
- 插件 ABI：`openpr_alloc`、`openpr_invoke`、`openpr_plugin_abi_version` 和 `openpr-plugin-v1.wit`
- 机器人令牌前缀 `opr_`
- compose 服务标签 `api`、`worker`、`mcp-server`、`frontend` 以及 compose 网络名
- 服务可执行文件 `mcp-server serve`

## 冲突规则

当新旧输入不一致时，Sylvode 拒绝猜测：

- **两个配置文件同时存在。** 如果 `config/sylvode.toml` 和 `config/openpr.toml` 都存在，启动失败。在两者并存期间，用 `--config <路径>` 显式指定其中一个。
- **compose 变量冲突。** 如果某个 `SYLVODE_*` 变量和对应的旧变量都被设置且值不同，`scripts/start.sh` 报错退出。值相同则接受。
- **归因请求头冲突。** 同一请求中同时携带新旧 MCP 归因请求头且值不同时，请求被拒绝。

## 行为变化：Webhook User-Agent {#user-agent}

`User-Agent` 请求头只能有一个值，无法以新旧两个名称同时发送。出站 Webhook 现在发送：

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

payload 内自述的 `User-Agent` 字段与实际发送的请求头一致。

- 在请求头**任意位置**查找 `OpenPR-Webhook/1.0` 的接收方不受影响。
- 将请求头与 `OpenPR-Webhook/1.0` **精确比较**，或检查其是否**以** `OpenPR-Webhook/` **开头**的接收方将无法匹配。请在升级发送方之前，把这些接收方改为接受 `Sylvode-Webhook/`。

## 升级步骤

1. 备份数据库和现有配置。
2. 安装新的二进制文件。在更改任何名称之前，现有的 `mcp-server` 调用和旧配置文件都继续可用。
3. 把旧配置复制为 Sylvode 文件名（例如从 `config/openpr.toml` 复制为 `config/sylvode.toml`），对比两者，然后在依赖默认发现之前删除或归档旧文件。
4. 把 compose 变量迁移到 `SYLVODE_*` 名称，不要定义互相冲突的值。不需要重命名数据目录或数据库。
5. 运行数据库迁移和健康检查，然后按照现有的工作区策略启用 Flow。

回滚是安全的：旧版本中旧名称照常工作，并且会忽略新的请求头。
