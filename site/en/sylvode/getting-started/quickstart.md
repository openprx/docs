---
title: Quick Start
description: Start Sylvode, create the first administrator, and create your first workspace, project and issues.
---

# Quick Start

This guide walks you through starting Sylvode and creating your first workspace, project and issues. It assumes you have completed the [installation](./installation) with Docker Compose, so the API is published on `http://localhost:8081` and the web UI on `http://localhost:3000`.

## Step 1: Start Sylvode

From the repository directory:

```bash
bash scripts/start.sh
```

The script waits until the API, the MCP server and the frontend answer, then prints the service URLs and the output of `docker compose ps`. You can check the services again at any time:

```bash
docker compose ps
```

## Step 2: Create the First Administrator

The web UI has a login page but no sign-up page. While the database has no users at all, `POST /api/v1/auth/register` creates the first account without authentication and gives it the system `admin` role:

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`, `name` and `password` are required, and the password must be at least 8 characters.

::: warning Only the first account is open
Once one user exists, the same endpoint requires the bearer token of a system administrator and creates ordinary `user` accounts. Create the first account before the API is reachable by anyone else. Administrators create further accounts in the web UI under **Admin → Users**.
:::

For a populated demo instead, `scripts/bootstrap-restaurant-demo.sh` creates a demo account, a workspace, a `restaurant_ordering_default` project with sample records, and a workspace bot token. It refuses non-local API URLs unless `OPENPR_DEMO_ALLOW_REMOTE=1` is set.

## Step 3: Log In and Create a Workspace

Open `http://localhost:3000`, log in with the account from step 2, and create a workspace:

1. Open **Workspace** and choose to create a workspace.
2. Enter a name. The slug is generated from the name and can be edited.
3. Confirm.

A workspace is the top-level container for projects, members, labels and bot tokens. The user who creates it becomes its **owner**.

## Step 4: Create a Project

Inside the workspace, create a project:

1. Enter a name and a project key (for example `API`). The key may contain only uppercase letters and digits.
2. Pick a project type.
3. Confirm.

Issue identifiers combine the project key and a per-project sequence number, for example `API-1`, `API-2`.

## Step 5: Create Issues

Open the project and create an issue with a title and, optionally, a description, state, priority, assignee and due date. Issues can also be created through the REST API:

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "title": "Set up CI pipeline",
    "state": "todo",
    "priority": "high"
  }'
```

The `access_token` is returned by `POST /api/v1/auth/login` (see [Authentication](../api/authentication)). When `state` is omitted, the project's default state is used; when `priority` is omitted, it is `medium`.

## Step 6: Use the Kanban Board

Open the project's **Board** view. Issues are arranged in one column per workflow state. With the built-in workflow these are:

| Column | State |
|--------|-------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

Projects can use a custom workflow instead; see [Workflow States](../issues/workflow).

## Step 7: Add Team Members

Members are existing user accounts. Open **Workspace → Members**, search for a user, choose a role and add them.

| Role | Assigned how |
|------|--------------|
| `owner` | The workspace creator. The owner's role cannot be changed. |
| `admin` | Chosen when adding or editing a member. Admins manage members and workspace settings. |
| `member` | Chosen when adding or editing a member. |

See [Members & Permissions](../workspace/members) for the exact rules.

## Step 8: Connect an AI Assistant (Optional)

1. Create a bot token for the MCP stdio transport. A bot token is bound to the transport it is used through, and tokens created in the web UI are for direct REST use, so create this one with the API as a workspace owner or admin:

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   The response contains the raw `token` once; copy it.
2. Put the token and the workspace ID into the `[mcp]` section of a Sylvode configuration file:

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. Point your MCP client at the `mcp-server` binary with that file. For Claude Desktop:

   ```json
   {
     "mcpServers": {
       "sylvode": {
         "command": "/path/to/mcp-server",
         "args": ["serve", "--config", "/absolute/path/to/config/sylvode.toml"]
       }
     }
   }
   ```

The `mcp-server` binary reads no environment variables, so there is no `env` block; use an absolute path because the client decides the working directory. The assistant can then list projects, create issues, manage sprints and call the other MCP tools. See [MCP Server](../mcp-server/) for the HTTP and SSE transports.

## What's Next?

- [Workspace Management](../workspace/) -- Workspaces, projects and members
- [Issues & Workflow](../issues/) -- Issue fields and states
- [Sprint Planning](../issues/sprints) -- Sprints
- [Governance Center](../governance/) -- Proposals, voting and trust scores
- [API Reference](../api/) -- REST API
- [MCP Server](../mcp-server/) -- MCP transports and tools
- [CLI](../cli/) -- The `sylvode` command-line tool
