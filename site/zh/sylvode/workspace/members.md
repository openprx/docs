---
title: 成员与权限
description: 管理 Sylvode 工作区成员、角色和 Bot Token。工作区角色分为 owner、admin 和 member；Bot Token 具有 read、write 和 admin 权限，并绑定到一个传输面。
---

# 成员与权限

Sylvode 的角色分为两层：

- 用户账号上的**系统角色**：`admin` 或 `user`。第一个创建的账号成为 `admin`；系统管理员在 **Admin → Users** 下管理用户账号。
- 每个成员关系上的**工作区角色**：`owner`、`admin` 或 `member`。

## 工作区角色

| 角色 | 如何分配 | 权限 |
|------|--------------------|----------------|
| **owner** | 创建工作区的用户 | 拥有 admin 的全部权限，并可分配或更改 `admin` 角色。owner 的角色不可更改，owner 也不能被移除。 |
| **admin** | 在添加或编辑成员时选择 | 添加和移除成员、更改 `member` 角色、创建和吊销 Bot Token、更新工作区设置。admin 不能分配 `admin` 角色，也不能更改其他 admin。 |
| **member** | 在添加或编辑成员时选择 | 在工作区的项目中工作。member 不能添加或移除成员。 |

## 添加成员

成员必须是已有的用户账号；Web 界面不提供邮件邀请。打开 **Workspace → Members**，按名称或邮箱搜索用户，选择 `admin` 或 `member`，然后添加。尚无账号的用户需要先由系统管理员在 **Admin → Users** 下创建。

## 管理成员

在成员列表中，你可以在 `admin` 和 `member` 之间更改成员的角色（遵循上述规则），也可以移除成员。

## 用户类型

用户账号带有一个实体类型：

| 类型 | 说明 | 创建方式 |
|------|-------------|------------|
| `human` | 使用邮箱和密码登录的人 | 首次注册，或由系统管理员创建 |
| `bot` | Bot Token 背后的身份 | 创建 Bot Token |

创建 Bot Token 时会同时创建一个以该 token 显示名称命名的 Bot 用户。它会出现在活动流和审计日志中，Bot 用户不能用密码登录。

## Bot Token {#bot-tokens}

Bot Token 让 AI 助手、MCP 服务器、`sylvode` CLI 和其他工具调用 API。每个 token：

- 带有 `opr_` 前缀，只在创建时显示一次；
- 属于一个工作区；
- 携带**权限**：`read`（安全的 HTTP 方法）、`write`（增加不安全的方法）或 `admin`（同时视为工作区管理员）；后者包含前者的全部权限，默认为 `read`；
- 绑定到一个**传输面**：`rest`（默认）、`mcp_http`、`mcp_sse`、`mcp_stdio`、`cli` 或 `cli_tools_call`。如果 token 通过与创建时不同的传输面出示，API 会拒绝它；
- 可以设置过期时间。

只有工作区 owner 和 admin 可以创建或吊销 Bot Token。

### 创建 Bot Token

在 Web 界面中，**Workspace → Members** 可以创建带显示名称和权限的 token。这些 token 使用默认的 `rest` 传输面，因此用于直接调用 REST API。

对于 MCP 服务器或 CLI，请通过 API 创建 token，并选择它将使用的传输面 -- stdio MCP 客户端用 `mcp_stdio`，共享 MCP 服务器的客户端用 `mcp_http` 或 `mcp_sse`，`sylvode` CLI 用 `cli`：

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

响应中只包含一次原始 `token`。请立即复制。

### 使用 Bot Token

用于 MCP stdio 传输或 CLI 的 token 写在配置文件的 `[mcp]` 段中：

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

共享 HTTP 或 SSE MCP 服务器的客户端在 `Authorization: Bearer opr_...` 中发送自己的 token。`rest` token 直接用于调用 API：

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## API 参考

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | 列出成员 |
| POST | `/api/v1/workspaces/{workspace_id}/members` | 添加成员（`user_id`、`role`） |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 更改成员角色（`role`） |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 移除成员 |
| GET | `/api/v1/workspaces/{workspace_id}/users` | 搜索可添加的用户（`search`、`limit`） |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | 列出 Bot Token |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | 创建 Bot Token（`name`；可选 `permissions`、`transport_surface`、`expires_at`） |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | 吊销 Bot Token |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | 列出 Bot 操作记录（仅含元数据） |

## MCP 工具

| 工具 | 说明 |
|------|-------------|
| `members.list` | 列出工作区成员及其角色 |
| `bot_operation_logs.list` | 列出 Bot 操作记录（仅含元数据） |

## 下一步

- [工作区管理](./index) -- 工作区配置
- [MCP 服务器](../mcp-server/) -- 在 AI 助手中使用 Bot Token
