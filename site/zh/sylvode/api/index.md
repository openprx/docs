---
title: REST API 概述
description: Sylvode 在 /api/v1 下提供 REST API，用于工作区、项目、Issue、治理、表单、Flow 等。涵盖响应包装格式、错误码、分页和健康检查。
---

# REST API 概述

Sylvode 提供使用 **Rust** 和 **Axum** 构建的 REST API。所有路由都位于 `/api/v1` 下，另有不带版本前缀的 `/health` 和 `/ready`。请求和响应均为 JSON，请求通过 JWT 访问令牌或工作区 Bot Token 认证。

## 基础 URL

```
http://localhost:8081/api/v1
```

`8081` 既是内置 compose 栈对外发布的 API 端口，也是 API 自身的默认监听端口。前端的 nginx 会把 `/api` 代理到 API，因此通过前端也可以在 `http://localhost:3000/api/v1` 访问同一个 API；生产部署通常通过前端的 URL 对外提供 API。

## 响应格式

响应使用统一的 JSON 包装格式。

### 成功

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### 错误

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning HTTP 状态码
错误通过包装格式返回。无论成功还是出错，API 响应的 HTTP 状态码都是 `200`，因此请检查 `code`，而不是 HTTP 状态码。
:::

包装格式中的错误码：

| 错误码 | 含义 |
|------|---------|
| 400 | 请求错误（验证错误） |
| 401 | 未授权（缺少令牌或令牌无效） |
| 403 | 禁止访问（权限不足） |
| 404 | 未找到 |
| 409 | 冲突（例如邮箱已被注册） |
| 500 | 内部错误或数据库错误 |

Flow 及其他较新的端点会在错误包装中额外加入稳定的 `error_code` 字符串，必要时还会附带 `details` 对象。

## API 分类

所有路径均相对于 `/api/v1`：

| 类别 | 路径 | 说明 |
|----------|-------|-------------|
| [认证](./authentication) | `/auth/*` | 注册、登录、刷新、登出、当前用户 |
| 管理 | `/admin/*` | 用户管理和统计（系统管理员） |
| 工作区与成员 | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | 工作区、成员、用户搜索 |
| Bot Token | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | Bot Token 管理和操作记录 |
| 项目 | `/workspaces/{id}/projects`, `/projects/{id}` | 项目 CRUD、资源、上下文、插件 |
| Issue | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | Issue CRUD、评论、标签、动态 |
| 看板 | `/projects/{id}/board` | 看板数据 |
| 工作流 | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | 自定义工作流 |
| Sprint | `/projects/{id}/sprints`, `/sprints/{id}` | Sprint CRUD |
| 标签 | `/workspaces/{id}/labels`, `/labels/{id}` | 标签 CRUD |
| 搜索 | `/search` | 在 Issue、项目和评论中按子串搜索 |
| 治理 | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | 治理中心 |
| AI | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | AI 参与者、任务和回调 |
| 表单 | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | 万能表单 |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Flow 对象与协作 |
| 文件 | `/upload`, `/uploads/*` | 文件上传和下载 |
| Webhook | `/workspaces/{id}/webhooks/*` | Webhook CRUD 和投递记录 |
| 通知 | `/notifications/*` | 站内通知 |

核心模块的端点请参阅[端点参考](./endpoints)。

## Content Type

`POST`、`PUT` 和 `PATCH` 请求使用 `Content-Type: application/json`，文件上传除外，它使用 `multipart/form-data`。

## 分页

分页的列表端点接收 `page` 和 `per_page`：

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

对于 Issue，`per_page` 默认为 15，上限为 100。

## 搜索

搜索端点以不区分大小写的子串匹配方式匹配 Issue、项目和评论：

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## 健康检查

以下两个端点不需要认证：

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## 下一步

- [认证](./authentication) -- JWT 认证和 Bot Token
- [端点参考](./endpoints) -- 端点列表
- [MCP 服务器](../mcp-server/) -- 提供 140 个工具的 AI 友好接口
