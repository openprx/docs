---
title: REST API Overview
description: Sylvode exposes a REST API under /api/v1 for workspaces, projects, issues, governance, forms, Flow and more. Response envelope, error codes, pagination and health checks.
---

# REST API Overview

Sylvode provides a REST API built with **Rust** and **Axum**. Every route lives under `/api/v1`, plus the unversioned `/health` and `/ready`. Requests and responses are JSON, and requests authenticate with a JWT access token or a workspace bot token.

## Base URL

```
http://localhost:8081/api/v1
```

`8081` is the API port published by the bundled compose stack and the API's own default listen port. The frontend's nginx proxies `/api` to the API, so behind the frontend the same API is reachable at `http://localhost:3000/api/v1`; production deployments usually expose it through the frontend's URL.

## Response Format

Responses use one JSON envelope.

### Success

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### Error

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning HTTP status
Errors are reported in the envelope. The HTTP status of an API response is `200` both for successes and for errors, so check `code` rather than the HTTP status.
:::

Envelope error codes:

| Code | Meaning |
|------|---------|
| 400 | Bad request (validation error) |
| 401 | Unauthorized (missing or invalid token) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not found |
| 409 | Conflict (for example, an email that is already registered) |
| 500 | Internal or database error |

Flow and other newer endpoints add a stable `error_code` string and, where relevant, a `details` object to the error envelope.

## API Categories

All paths are relative to `/api/v1`:

| Category | Paths | Description |
|----------|-------|-------------|
| [Authentication](./authentication) | `/auth/*` | Register, login, refresh, logout, current user |
| Admin | `/admin/*` | User management and statistics (system admins) |
| Workspaces and members | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | Workspaces, members, user search |
| Bot tokens | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | Bot token management and operation records |
| Projects | `/workspaces/{id}/projects`, `/projects/{id}` | Project CRUD, resources, context, plugins |
| Issues | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | Issue CRUD, comments, labels, activities |
| Board | `/projects/{id}/board` | Kanban board data |
| Workflows | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | Custom workflows |
| Sprints | `/projects/{id}/sprints`, `/sprints/{id}` | Sprint CRUD |
| Labels | `/workspaces/{id}/labels`, `/labels/{id}` | Label CRUD |
| Search | `/search` | Substring search over issues, projects and comments |
| Governance | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | Governance center |
| AI | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | AI participants, tasks and callbacks |
| Forms | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | Universal forms |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Flow objects and collaboration |
| Files | `/upload`, `/uploads/*` | File upload and download |
| Webhooks | `/workspaces/{id}/webhooks/*` | Webhook CRUD and delivery records |
| Notifications | `/notifications/*` | In-app notifications |

See the [Endpoints Reference](./endpoints) for the endpoints of the core modules.

## Content Type

`POST`, `PUT` and `PATCH` requests send `Content-Type: application/json`, except file uploads, which use `multipart/form-data`.

## Pagination

Paginated list endpoints take `page` and `per_page`:

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

For issues, `per_page` defaults to 15 and is limited to 100.

## Search

The search endpoint matches issues, projects and comments with case-insensitive substring matching:

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## Health Checks

Two endpoints need no authentication:

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## Next Steps

- [Authentication](./authentication) -- JWT authentication and bot tokens
- [Endpoints Reference](./endpoints) -- Endpoint list
- [MCP Server](../mcp-server/) -- AI-friendly interface with 140 tools
