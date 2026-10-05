---
title: Project Management
description: Projects organize issues, sprints, forms and governance within a workspace. Learn how to create and manage projects in Sylvode.
---

# Project Management

A **project** lives inside a workspace and contains issues, sprints, forms, resources and governance proposals. Each project has a **key** (for example `API`, `FRONT`, `OPS2`) that prefixes its issue identifiers.

## Creating a Project

In your workspace, open **Projects** and create a project:

| Field | Required | Description | Example |
|-------|----------|-------------|---------|
| Name | Yes | Display name | "Backend API" |
| Key | Yes | Uppercase letters and digits only | "API" |
| Project type | No | Scenario type such as `code_project` | `code_project` |
| Description | No | Project summary | "REST API and business logic" |

Issue identifiers combine the key with a per-project sequence number: `API-1`, `API-2`, and so on.

A project can also be created from a scenario template (`scenario_template_key`), which installs its workflow, forms and resources; `GET /api/v1/scenario-templates` lists them.

## Project Views

The web UI provides these views per project:

- **Issues** -- list view with filters and search.
- **Board** -- kanban view with one column per workflow state.
- **Cycles** -- sprint planning. See [Sprints](../issues/sprints).
- **Forms** -- universal business forms and their records.

## API Reference

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Create a project (`key`, `name`; optional `description`, `type_key`, `type_settings`, `scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | List projects |
| GET | `/api/v1/projects/{id}` | Get a project |
| PUT | `/api/v1/projects/{id}` | Update a project |
| DELETE | `/api/v1/projects/{id}` | Delete a project |
| GET | `/api/v1/export/project/{id}` | Export a project |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Import a project |

## MCP Tools

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `projects.list` | -- | List the projects of the bot's workspace |
| `projects.get` | `project_id` | Get project details |
| `projects.create` | `key`, `name` | Create a project |
| `projects.update` | `project_id` | Update name, key, description or type |
| `projects.delete` | `project_id` | Delete a project |

The `sylvode` CLI offers `projects list`, `projects get <ID>` and `projects create --key <KEY> --name <NAME>`; see [CLI](../cli/).

## Next Steps

- [Issues](../issues/) -- Create and manage issues in projects
- [Members](./members) -- Workspace roles
