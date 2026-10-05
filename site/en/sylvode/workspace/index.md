---
title: Workspace Management
description: Workspaces are the top-level organizational unit in Sylvode. Learn how to create, configure, and manage workspaces.
---

# Workspace Management

A **workspace** is the top-level organizational unit in Sylvode. Each workspace has its own projects, members, labels, bot tokens, webhooks and workflows, and users can belong to several workspaces.

## Creating a Workspace

After logging in, open **Workspace** and create a workspace with:

| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | Display name (for example "Engineering Team") |
| Slug | Yes | URL-friendly identifier; the web UI generates it from the name |

The creating user becomes the workspace **owner**.

## Workspace Structure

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

Labels are created per workspace; see [Labels](../issues/labels).

## Workspace Pages

The web UI groups workspace administration into these pages:

- **Projects** -- the workspace's projects. See [Projects](./projects).
- **Members** -- add existing users, change roles, remove members, and manage bot tokens. See [Members](./members).
- **Webhooks** -- outbound webhook endpoints for external integrations.
- **Workflows** -- custom workflow states. See [Workflow States](../issues/workflow).
- **Connections** -- the metadata-only operation records of the workspace's bots.
- **Flow** -- the Flow pages, navigators and Collections of the workspace.
- **Settings** -- rename the workspace (the slug is shown read-only) or delete it.

## API Access

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | Create a workspace (`slug`, `name`) |
| GET | `/api/v1/workspaces` | List workspaces |
| GET | `/api/v1/workspaces/{id}` | Get a workspace |
| PUT | `/api/v1/workspaces/{id}` | Update `name` or `slug` |
| DELETE | `/api/v1/workspaces/{id}` | Delete a workspace |

## Webhooks {#webhooks}

Workspace webhooks deliver events to an HTTP endpoint, signed with HMAC-SHA256 in `X-Webhook-Signature: sha256=<hex>`. They are managed under `/api/v1/workspaces/{workspace_id}/webhooks`.

A webhook can subscribe to exactly these 14 events; the API refuses any other event name when a webhook is created or updated:

| Area | Events |
|------|--------|
| Issues | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| Comments | `comment.created`, `comment.updated`, `comment.deleted` |
| Labels | `label.added`, `label.removed` |
| Sprints | `sprint.started`, `sprint.completed` |
| AI tasks | `ai.task_completed`, `ai.task_failed` |

The **Webhooks** page of the web UI offers `issue.created`, `issue.updated` and `comment.created`; use the API to subscribe to the others. Each delivery is sent once and recorded with its request headers, response status and body; there is no automatic retry. Delivery records are listed under `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries`.

Every delivery carries the headers `Content-Type: application/json`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`, `X-Webhook-Signature`, `X-Webhook-Event` and `X-Webhook-Delivery`. Endpoints that resolve to private or internal addresses are refused unless they are listed in [`[outbound]`](../configuration/#outbound-requests). [Sylvode Webhook](/en/sylvode-webhook/) is a receiver that dispatches these deliveries to agents.

## MCP Access

The MCP server and the `sylvode` CLI act within the workspace set by `mcp.workspace_id` in the configuration file, and a bot token only works in its own workspace. MCP tools such as `projects.list` operate on that workspace; it cannot be chosen per call.

## Next Steps

- [Projects](./projects) -- Create and manage projects in a workspace
- [Members & Permissions](./members) -- Members, roles and bot tokens
