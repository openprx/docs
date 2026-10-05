---
title: 工作区管理
description: 工作区是 Sylvode 的顶级组织单元。了解如何创建、配置和管理工作区。
---

# 工作区管理

**工作区**是 Sylvode 的顶级组织单元。每个工作区拥有自己的项目、成员、标签、Bot Token、Webhook 和工作流，用户可以属于多个工作区。

## 创建工作区

登录后，打开 **Workspace**，填写以下字段创建工作区：

| 字段 | 必填 | 说明 |
|-------|----------|-------------|
| 名称 | 是 | 显示名称（例如"工程团队"） |
| 标识（Slug） | 是 | URL 友好的标识符；Web 界面会根据名称自动生成 |

创建者成为该工作区的 **owner**。

## 工作区结构

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

标签按工作区创建；参见[标签](../issues/labels)。

## 工作区页面

Web 界面把工作区管理分为以下页面：

- **Projects** -- 工作区的项目。参见[项目](./projects)。
- **Members** -- 添加已有用户、更改角色、移除成员以及管理 Bot Token。参见[成员](./members)。
- **Webhooks** -- 用于外部集成的出站 Webhook 端点。
- **Workflows** -- 自定义工作流状态。参见[工作流状态](../issues/workflow)。
- **Connections** -- 工作区内各 Bot 的操作记录（仅含元数据）。
- **Flow** -- 工作区的 Flow 页面、导航器和 Collection。
- **Settings** -- 重命名工作区（标识只读显示）或删除工作区。

## API 访问

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | 创建工作区（`slug`、`name`） |
| GET | `/api/v1/workspaces` | 列出工作区 |
| GET | `/api/v1/workspaces/{id}` | 获取工作区 |
| PUT | `/api/v1/workspaces/{id}` | 更新 `name` 或 `slug` |
| DELETE | `/api/v1/workspaces/{id}` | 删除工作区 |

## Webhook {#webhooks}

工作区 Webhook 把事件投递到一个 HTTP 端点，并在 `X-Webhook-Signature: sha256=<hex>` 中附带 HMAC-SHA256 签名。它们在 `/api/v1/workspaces/{workspace_id}/webhooks` 下管理。

Webhook 只能订阅以下 14 种事件；创建或更新 Webhook 时，API 会拒绝其他任何事件名：

| 领域 | 事件 |
|------|--------|
| Issue | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| 评论 | `comment.created`, `comment.updated`, `comment.deleted` |
| 标签 | `label.added`, `label.removed` |
| Sprint | `sprint.started`, `sprint.completed` |
| AI 任务 | `ai.task_completed`, `ai.task_failed` |

Web 界面的 **Webhooks** 页面提供 `issue.created`、`issue.updated` 和 `comment.created`；订阅其他事件请使用 API。每次投递只发送一次，并记录其请求头、响应状态和响应体；没有自动重试。投递记录列在 `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` 下。

每次投递都携带请求头 `Content-Type: application/json`、`User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`、`X-Webhook-Signature`、`X-Webhook-Event` 和 `X-Webhook-Delivery`。解析到私有或内部地址的端点会被拒绝，除非它们列在 [`[outbound]`](../configuration/#outbound-requests) 中。[Sylvode Webhook](/zh/sylvode-webhook/) 是一个接收端，负责把这些投递分发给代理。

## MCP 访问

MCP 服务器和 `sylvode` CLI 在配置文件中 `mcp.workspace_id` 指定的工作区内操作，Bot Token 也只在其所属的工作区内有效。`projects.list` 等 MCP 工具作用于该工作区；无法在单次调用中另行选择。

## 下一步

- [项目](./projects) -- 在工作区内创建和管理项目
- [成员与权限](./members) -- 成员、角色与 Bot Token
