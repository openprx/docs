---
title: Authentication
description: Sylvode uses JWT access and refresh tokens for users and workspace bot tokens for AI assistants, the MCP server and the CLI. Registration, login, refresh, logout and bot tokens.
---

# Authentication

Sylvode uses **JWT access and refresh tokens** for users and **bot tokens** for AI assistants, the MCP server, the `sylvode` CLI and other automation.

## User Authentication (JWT)

### Register

`POST /api/v1/auth/register` takes `email`, `name` and `password` (at least 8 characters):

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

Response:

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

The response also sets the access and refresh tokens as cookies.

::: tip Who can register
While the database has no users, registration is open and the new account gets the system role `admin`. After that, the request must carry the access token of a system administrator, and the new account gets the role `user`. The web UI has no sign-up page; administrators create accounts under **Admin → Users**.
:::

### Login

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

The response has the same shape as the registration response: `user` with its `role`, and `tokens`. Bot users cannot log in.

### Using the Access Token

Send the access token in the `Authorization` header:

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### Token Refresh

When the access token expires, use the refresh token to get a new pair. The refresh token can be sent in the body or, from a browser, as the `refresh_token` cookie:

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### Current User

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

Returns the current user, including `role` (`admin` or `user`).

## Token Configuration

Token signing and lifetimes are set in the `[auth]` section of the configuration file, not in environment variables:

| Key | Default | Description |
|-----|---------|-------------|
| `jwt_secret` | none; **required** | Signs every access and refresh token. At least 16 characters; 64 hex characters recommended |
| `access_ttl_seconds` | `1296000` (15 days) | Access token lifetime |
| `refresh_ttl_seconds` | `1728000` (20 days) | Refresh token lifetime |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger Production security
Generate `jwt_secret` with `openssl rand -hex 32` and keep it secret. Rotating it invalidates every issued token. Placeholder values are rejected at startup.
:::

## Bot Token Authentication

Bot tokens authenticate AI assistants and automated tools. They belong to one workspace and use the `opr_` prefix.

### Creating Bot Tokens

Workspace owners and admins create bot tokens in the web UI (**Workspace → Members**) or through the API:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

The response contains the raw `token` once.

### Using Bot Tokens

Bot tokens are sent like access tokens:

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### Bot Token Properties

| Property | Description |
|----------|-------------|
| Prefix | `opr_` |
| Scope | One workspace |
| Permissions | `read` (safe HTTP methods; the default), `write` (adds unsafe methods), `admin` (also counts as a workspace administrator) |
| Transport surface | `rest` (default), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` or `cli_tools_call`; the token is refused on any other transport |
| Expiry | Optional `expires_at` |
| Identity | Creates a bot user; actions are recorded under that bot |

Tokens created in the web UI use the `rest` surface. For the MCP server and the CLI, see [Bot Tokens](../workspace/members#bot-tokens).

## Auth Endpoints Summary

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | Create an account; open while no user exists, afterwards requires a system administrator's token |
| `/api/v1/auth/login` | POST | Log in and get tokens |
| `/api/v1/auth/refresh` | POST | Refresh the token pair |
| `/api/v1/auth/logout` | POST | Log out |
| `/api/v1/auth/me` | GET | Current user |
| `/api/v1/auth/me/profile` | PUT | Update name, email and avatar |
| `/api/v1/auth/me/password` | PUT | Change password |
| `/api/v1/auth/me/preferences` | GET, PUT | Notification preferences |

## Next Steps

- [Endpoints Reference](./endpoints) -- Endpoint list
- [MCP Server](../mcp-server/) -- Bot tokens with MCP
- [Members & Permissions](../workspace/members) -- Roles
