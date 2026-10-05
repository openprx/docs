---
title: Members & Permissions
description: Manage workspace members, roles and bot tokens in Sylvode. Workspace roles owner, admin and member; bot tokens with read, write and admin permissions bound to one transport.
---

# Members & Permissions

Sylvode has two layers of roles:

- **System roles** on the user account: `admin` or `user`. The first account created becomes `admin`; system administrators manage user accounts under **Admin → Users**.
- **Workspace roles** on each membership: `owner`, `admin` or `member`.

## Workspace Roles

| Role | How it is assigned | What it can do |
|------|--------------------|----------------|
| **owner** | The user who created the workspace | Everything an admin can do, and assign or change `admin` roles. The owner's role cannot be changed and the owner cannot be removed. |
| **admin** | Chosen when a member is added or edited | Add and remove members, change `member` roles, create and revoke bot tokens, update workspace settings. An admin cannot assign the `admin` role or change another admin. |
| **member** | Chosen when a member is added or edited | Work in the workspace's projects. Members cannot add or remove members. |

## Adding Members

Members are existing user accounts; the web UI has no invitation by email. Open **Workspace → Members**, search for a user by name or email, choose `admin` or `member`, and add them. A user who has no account yet must first be created by a system administrator under **Admin → Users**.

## Managing Members

From the members list you can change a member's role between `admin` and `member` (subject to the rules above) and remove a member.

## User Types

User accounts have an entity type:

| Type | Description | Created by |
|------|-------------|------------|
| `human` | A person who logs in with email and password | The first registration, or a system administrator |
| `bot` | The identity behind a bot token | Creating a bot token |

Creating a bot token also creates a bot user with the token's display name. It appears in activity feeds and audit logs, and bot users cannot log in with a password.

## Bot Tokens {#bot-tokens}

Bot tokens let AI assistants, the MCP server, the `sylvode` CLI and other tools call the API. Each token:

- has the `opr_` prefix and is shown only once, when it is created;
- belongs to one workspace;
- carries **permissions**: `read` (safe HTTP methods), `write` (adds the unsafe methods) or `admin` (also counts as a workspace administrator); each implies the ones before it, and the default is `read`;
- is bound to one **transport surface**: `rest` (the default), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` or `cli_tools_call`. The API refuses a token that is presented through a different transport than the one it was created for;
- may have an expiry time.

Only workspace owners and admins can create or revoke bot tokens.

### Creating a Bot Token

In the web UI, **Workspace → Members** creates tokens with a display name and permissions. These tokens use the default `rest` surface, so they are for calling the REST API directly.

For the MCP server or the CLI, create the token through the API and choose the surface it will be used with -- `mcp_stdio` for a stdio MCP client, `mcp_http` or `mcp_sse` for a client of a shared MCP server, `cli` for the `sylvode` CLI:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

The response contains the raw `token` once. Copy it immediately.

### Using Bot Tokens

A token for the MCP stdio transport or the CLI goes into the `[mcp]` section of the configuration file:

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

A client of a shared HTTP or SSE MCP server sends its own token in `Authorization: Bearer opr_...`. A `rest` token is used directly against the API:

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | List members |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Add a member (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Change a member's role (`role`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Remove a member |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Search users to add (`search`, `limit`) |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | List bot tokens |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Create a bot token (`name`; optional `permissions`, `transport_surface`, `expires_at`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Revoke a bot token |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | List metadata-only bot operation records |

## MCP Tools

| Tool | Description |
|------|-------------|
| `members.list` | List workspace members and their roles |
| `bot_operation_logs.list` | List metadata-only bot operation records |

## Next Steps

- [Workspace Management](./index) -- Workspace configuration
- [MCP Server](../mcp-server/) -- Use bot tokens with AI assistants
