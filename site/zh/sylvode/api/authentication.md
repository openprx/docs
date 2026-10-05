---
title: 认证
description: Sylvode 对用户使用 JWT 访问令牌和刷新令牌，对 AI 助手、MCP 服务器和 CLI 使用工作区 Bot Token。涵盖注册、登录、刷新、登出和 Bot Token。
---

# 认证

Sylvode 对用户使用 **JWT 访问令牌和刷新令牌**，对 AI 助手、MCP 服务器、`sylvode` CLI 及其他自动化工具使用 **Bot Token**。

## 用户认证（JWT）

### 注册

`POST /api/v1/auth/register` 接收 `email`、`name` 和 `password`（至少 8 个字符）：

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

响应：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

响应还会把访问令牌和刷新令牌写入 Cookie。

::: tip 谁可以注册
数据库中还没有任何用户时，注册是开放的，新账号获得系统角色 `admin`。此后，请求必须携带系统管理员的访问令牌，新账号获得角色 `user`。Web 界面没有注册页面，由管理员在 **Admin → Users** 中创建账号。
:::

### 登录

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

响应结构与注册响应相同：包含带 `role` 的 `user`，以及 `tokens`。Bot 用户无法登录。

### 使用访问令牌

在 `Authorization` 头部中携带访问令牌：

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### 令牌刷新

访问令牌过期后，使用刷新令牌获取新的令牌对。刷新令牌可以放在请求体中发送，在浏览器中也可以通过 `refresh_token` Cookie 发送：

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### 获取当前用户

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

返回当前用户，包含 `role`（`admin` 或 `user`）。

## 令牌配置

令牌签名和有效期在配置文件的 `[auth]` 段中设置，而不是通过环境变量：

| 键 | 默认值 | 说明 |
|-----|---------|-------------|
| `jwt_secret` | 无；**必填** | 用于签名所有访问令牌和刷新令牌。至少 16 个字符，建议使用 64 个十六进制字符 |
| `access_ttl_seconds` | `1296000`（15 天） | 访问令牌有效期 |
| `refresh_ttl_seconds` | `1728000`（20 天） | 刷新令牌有效期 |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger 生产安全
使用 `openssl rand -hex 32` 生成 `jwt_secret` 并妥善保密。轮换该值会使所有已签发的令牌失效。占位值会在启动时被拒绝。
:::

## Bot Token 认证

Bot Token 用于 AI 助手和自动化工具的认证。每个 Bot Token 属于一个工作区，使用 `opr_` 前缀。

### 创建 Bot Token

工作区所有者和管理员可以在 Web 界面（**Workspace → Members**）或通过 API 创建 Bot Token：

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

响应中只会返回一次原始 `token`。

### 使用 Bot Token

Bot Token 的发送方式与访问令牌相同：

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### Bot Token 属性

| 属性 | 说明 |
|----------|-------------|
| 前缀 | `opr_` |
| 范围 | 单个工作区 |
| 权限 | `read`（安全 HTTP 方法；默认值）、`write`（增加非安全方法）、`admin`（同时视为工作区管理员） |
| 传输面 | `rest`（默认）、`mcp_http`、`mcp_sse`、`mcp_stdio`、`cli` 或 `cli_tools_call`；在其他传输方式上使用会被拒绝 |
| 过期 | 可选的 `expires_at` |
| 身份 | 创建一个 Bot 用户；操作记录在该 Bot 名下 |

在 Web 界面中创建的令牌使用 `rest` 传输面。MCP 服务器和 CLI 的用法见 [Bot Token](../workspace/members#bot-tokens)。

## 认证端点汇总

| 端点 | 方法 | 说明 |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | 创建账号；系统中尚无用户时开放注册，之后需要系统管理员的 token |
| `/api/v1/auth/login` | POST | 登录并获取令牌 |
| `/api/v1/auth/refresh` | POST | 刷新令牌对 |
| `/api/v1/auth/logout` | POST | 登出 |
| `/api/v1/auth/me` | GET | 当前用户 |
| `/api/v1/auth/me/profile` | PUT | 更新姓名、邮箱和头像 |
| `/api/v1/auth/me/password` | PUT | 修改密码 |
| `/api/v1/auth/me/preferences` | GET, PUT | 通知偏好 |

## 下一步

- [端点参考](./endpoints) -- 端点列表
- [MCP 服务器](../mcp-server/) -- 在 MCP 中使用 Bot Token
- [成员与权限](../workspace/members) -- 角色
