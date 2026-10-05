---
title: API 端点参考
description: Sylvode 核心 REST API 端点（位于 /api/v1 下）参考，涵盖认证、工作区、成员、Bot Token、项目、Issue、评论、标签、Sprint、工作流、治理、AI、上传、Webhook、搜索和管理。
---

# API 端点参考

本页列出核心模块的端点。除特别注明外，所有路径都位于 `/api/v1` 下，且除标注项外均需要认证。表单、Flow、插件、项目类型和场景模板还有更多端点，此处未列出；所有路由都在 `apps/api/src/main.rs` 中注册。

路径参数写作 `{name}`。

## 认证

| 方法 | 端点 | 说明 | 需要认证 |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | 创建账号；仅在尚无任何用户时开放 | 第一个账号之后需要管理员令牌 |
| POST | `/api/v1/auth/login` | 登录并获取令牌 | 否 |
| POST | `/api/v1/auth/refresh` | 刷新令牌对 | 否（使用刷新令牌） |
| POST | `/api/v1/auth/logout` | 登出 | -- |
| GET | `/api/v1/auth/me` | 当前用户 | 是 |
| PUT | `/api/v1/auth/me/profile` | 更新个人资料 | 是 |
| PUT | `/api/v1/auth/me/password` | 修改密码 | 是 |
| GET, PUT | `/api/v1/auth/me/preferences` | 通知偏好 | 是 |

## 工作区

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | 列出用户的工作区 |
| POST | `/api/v1/workspaces` | 创建工作区（`slug`、`name`） |
| GET | `/api/v1/workspaces/{id}` | 获取工作区 |
| PUT | `/api/v1/workspaces/{id}` | 更新工作区 |
| DELETE | `/api/v1/workspaces/{id}` | 删除工作区 |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | 工作区动态 |

## 工作区成员

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | 列出成员 |
| POST | `/api/v1/workspaces/{workspace_id}/members` | 添加成员（`user_id`、`role`） |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 修改成员角色 |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 移除成员 |
| GET | `/api/v1/workspaces/{workspace_id}/users` | 搜索可添加的用户 |

## Bot Token

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | 列出 Bot Token |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | 创建 Bot Token |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | 吊销 Bot Token |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Bot 操作记录 |

## 项目

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | 列出项目 |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | 创建项目 |
| GET | `/api/v1/projects/{id}` | 获取项目 |
| PUT | `/api/v1/projects/{id}` | 更新项目 |
| DELETE | `/api/v1/projects/{id}` | 删除项目 |
| GET | `/api/v1/projects/{project_id}/activities` | 项目动态 |
| GET | `/api/v1/projects/{project_id}/board` | 看板数据 |
| GET | `/api/v1/export/project/{id}` | 导出项目 |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | 导入项目 |

## Issue（工作项）

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | 列出 Issue（`page`、`per_page`、`state`、`assignee_id`、`priority`、`label_ids`、`sort_by`、`sort_order`） |
| POST | `/api/v1/projects/{project_id}/issues` | 创建 Issue |
| GET | `/api/v1/issues/{id}` | 通过 UUID 获取 Issue |
| GET | `/api/v1/issues/by-identifier/{identifier}` | 通过标识符获取 Issue，例如 `API-42` |
| PUT | `/api/v1/issues/{id}` | 更新 Issue |
| DELETE | `/api/v1/issues/{id}` | 删除 Issue |
| GET | `/api/v1/issues/{issue_id}/activities` | Issue 动态 |
| GET | `/api/v1/my/issues` | 当前用户的 Issue |

### Issue 字段（创建/更新）

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## 评论

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | 列出 Issue 的评论 |
| POST | `/api/v1/issues/{issue_id}/comments` | 创建评论（`content`，可选 `mentions`） |
| PUT | `/api/v1/comments/{id}` | 更新评论 |
| DELETE | `/api/v1/comments/{id}` | 删除评论 |

## 标签

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | 列出工作区标签 |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | 创建标签 |
| GET | `/api/v1/projects/{project_id}/labels` | 项目可用的标签 |
| PUT | `/api/v1/labels/{id}` | 更新标签 |
| DELETE | `/api/v1/labels/{id}` | 删除标签 |
| GET | `/api/v1/issues/{issue_id}/labels` | 列出 Issue 的标签 |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | 为 Issue 添加标签 |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | 批量添加标签（`label_ids`） |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | 移除 Issue 的标签 |

## Sprint

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | 列出 Sprint |
| POST | `/api/v1/projects/{project_id}/sprints` | 创建 Sprint |
| PUT | `/api/v1/sprints/{id}` | 更新 Sprint |
| DELETE | `/api/v1/sprints/{id}` | 删除 Sprint |

## 工作流

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | 列出或创建工作流 |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | 读取、更新或删除工作流 |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | 列出或添加状态 |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | 调整状态顺序 |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | 更新或删除状态 |
| PUT | `/api/v1/projects/{project_id}/workflow` | 为项目指定工作流 |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | 项目的生效工作流 |

## 提案

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | 列出提案（`status`、`proposal_type`、`domain`、`page`、`per_page`、`sort`） |
| POST | `/api/v1/proposals` | 创建提案 |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | 读取、更新或删除提案（更新和删除仅限 `draft` 状态） |
| POST | `/api/v1/proposals/{id}/submit` | 提交草稿（作者） |
| POST | `/api/v1/proposals/{id}/start-voting` | 开始投票（作者） |
| POST | `/api/v1/proposals/{id}/archive` | 归档（作者或管理员） |
| GET, POST | `/api/v1/proposals/{id}/votes` | 列出投票或投票（`choice`、`reason`） |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | 撤回自己的投票 |
| GET, POST | `/api/v1/proposals/{id}/comments` | 列出或添加提案评论 |
| GET, POST | `/api/v1/proposals/{id}/issues` | 列出或关联 Issue |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | 取消关联 Issue |
| GET | `/api/v1/proposals/{id}/decision` | 提案的决策 |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | 时间线和链路 |

## 否决

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | 读取、行使或撤回否决 |
| POST | `/api/v1/proposals/{id}/veto/escalation` | 升级否决（提案作者） |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | 对升级投票（`overturn`） |
| GET, POST, DELETE | `/api/v1/vetoers` | 列出、授予或撤销否决者 |

## 治理与决策

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET, PUT | `/api/v1/governance/config` | 按项目的治理配置（`project_id`） |
| GET | `/api/v1/governance/audit-logs` | 治理审计日志 |
| GET | `/api/v1/decisions` | 列出决策 |
| GET | `/api/v1/decisions/{id}` | 获取决策 |
| GET | `/api/v1/decisions/analytics` | 决策分析 |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | 提案的影响评审 |
| GET | `/api/v1/impact-reviews` | 列出影响评审 |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | 提案模板 |

## 信任分

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | 列出信任分 |
| GET | `/api/v1/trust-scores/{user_id}` | 某用户的信任分 |
| GET | `/api/v1/trust-scores/{user_id}/history` | 某用户的评分历史 |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | 某用户在单个领域的评分 |
| GET, POST | `/api/v1/trust-scores/appeals` | 列出或提出申诉（`log_id`、`reason`） |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | 读取、审核或删除申诉 |

## AI 参与者与任务

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | 列出或注册 AI 参与者 |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | 读取、更新或移除 AI 参与者 |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | AI 参与者统计 |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | 列出或创建 AI 任务 |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | 上报任务进度 |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | 完成任务 |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | 标记任务失败 |

## 文件上传

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| POST | `/api/v1/upload` | 上传文件（`multipart/form-data`，字段 `file`，最大 50 MB） |
| GET | `/api/v1/uploads/{file_name}` | 下载已上传的文件 |

允许的扩展名：`png`、`jpg`、`jpeg`、`gif`、`webp`、`mp4`、`webm`、`mov`、`avi`、`zip`、`gz`、`tar.gz`、`log`、`txt`、`pdf`、`json`、`csv`、`xml`。

## Webhook

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | 列出 Webhook |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | 创建 Webhook（`url`、`events`；可选 `name`、`secret`、`active`、`bot_user_id`） |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | 获取 Webhook |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | 更新 Webhook |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | 删除 Webhook |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | 投递记录 |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | 单条投递记录 |

`events` 只接受以下 14 个名称：`issue.created`、`issue.updated`、`issue.assigned`、`issue.deleted`、`issue.state_changed`、`comment.created`、`comment.updated`、`comment.deleted`、`label.added`、`label.removed`、`sprint.started`、`sprint.completed`、`ai.task_completed`、`ai.task_failed`。参见[工作区 Webhook](../workspace/#webhooks)。

## 通知

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | 列出通知 |
| GET | `/api/v1/notifications/unread-count` | 未读数量 |
| PATCH 或 PUT | `/api/v1/notifications/{id}/read` | 标记单条为已读 |
| PATCH 或 PUT | `/api/v1/notifications/read-all` | 全部标记为已读 |
| DELETE | `/api/v1/notifications/{id}` | 删除通知 |

## 搜索

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | 在 Issue、项目和评论中按子串搜索（`type`、`limit`） |

## 管理

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| GET, POST | `/api/v1/admin/users` | 列出或创建用户（系统管理员） |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | 读取、更新或删除用户（系统管理员） |
| PATCH | `/api/v1/admin/users/{id}/status` | 启用或禁用用户 |
| PUT | `/api/v1/admin/users/{id}/password` | 重置用户密码 |
| GET | `/api/v1/admin/stats` | 系统统计 |

## 健康检查

以下两个路径不在 `/api/v1` 下。

| 方法 | 端点 | 说明 | 需要认证 |
|--------|----------|-------------|------|
| GET | `/health` | 存活检查 | 否 |
| GET | `/ready` | 就绪检查，包含一次数据库 ping | 否 |

## 下一步

- [认证](./authentication) -- 令牌
- [API 概述](./index) -- 响应格式和约定
- [MCP 服务器](../mcp-server/) -- AI 友好接口
