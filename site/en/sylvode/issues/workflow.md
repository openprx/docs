---
title: Workflow States
description: Sylvode issues follow a workflow. Learn about the built-in states, custom workflows, how the effective workflow is resolved, and the kanban board.
---

# Workflow States

Every issue in Sylvode has a **state** that represents its position in a workflow. The kanban board shows one column per state.

Sylvode ships with a built-in system workflow of four states and supports custom workflows. The workflow that applies to a project -- its **effective workflow** -- is resolved from the project, then the workspace, then the system default.

## Built-in States

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| State | Key | Category | Initial | Terminal |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | yes | no |
| Todo | `todo` | `active` | no | no |
| In Progress | `in_progress` | `active` | no | no |
| Done | `done` | `done` | no | yes |

The system default workflow cannot be modified. Create a custom workflow to change states. Its `done` category is set by the migration that creates it; states you create choose from the categories listed under [Custom Workflows](#custom-workflows).

## State Changes

The API checks only that the new state belongs to the project's effective workflow; it does not restrict which state may follow which. Any state can be set from any other.

If a state that is not part of the effective workflow is sent, the request is rejected with an error envelope whose `code` is `400` and whose message lists the allowed states (`state must be one of: ...`).

## Custom Workflows {#custom-workflows}

The effective workflow of a project is resolved in this order:

```
Project workflow  >  Workspace workflow  >  System default
```

Workflows are created per workspace and assigned to projects; the REST API has no endpoint that assigns a workflow to a whole workspace. Custom workflows are stored in the `workflows` and `workflow_states` tables (migration `0024_workflow_config.sql`).

Each state has these properties:

| Field | Type | Description |
|-------|------|-------------|
| `key` | string | Machine-readable identifier (for example `in_review`), unique within the workflow |
| `display_name` | string | Human-readable name (for example "In Review") |
| `category` | string | `unstarted`, `active`, `completed` or `cancelled` (default `active`) |
| `position` | integer | Display order, unique within the workflow |
| `color` | string | Color of the state badge |
| `is_initial` | boolean | Whether this is the default state for new issues |
| `is_terminal` | boolean | Whether this state represents completion |

### Creating a Custom Workflow via API

**Step 1 -- Create a workflow in the workspace:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**Step 2 -- Add states to the workflow:**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**Step 3 -- Assign the workflow to a project:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

Sending `"workflow_id": null` removes the project's own workflow, so the workspace or system workflow applies again.

### Workflow Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | Create a workflow (`name`, optional `description`) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | List workflows |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | Read, update or delete a workflow |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | List or add states |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Reorder states (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | Update or delete a state |
| PUT | `/api/v1/projects/{project_id}/workflow` | Assign a workflow to a project (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Read the project's effective workflow |

The web UI manages workflows under **Workspace → Workflows**.

### Example: 6-State Engineering Workflow

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| State | Key | Category | Initial | Terminal |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | yes | no |
| Todo | `todo` | `unstarted` | no | no |
| In Progress | `in_progress` | `active` | no | no |
| In Review | `in_review` | `active` | no | no |
| QA | `qa` | `active` | no | no |
| Done | `done` | `completed` | no | yes |

## Kanban Board

The project's **Board** view shows the issues as cards in one column per state of the effective workflow, in state order. `GET /api/v1/projects/{project_id}/board` returns the board data.

## Updating State via API

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## Updating State via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## Priority Levels

| Priority | Value |
|----------|-------|
| Low | `low` |
| Medium | `medium` (default) |
| High | `high` |
| Urgent | `urgent` |

## Next Steps

- [Sprint Planning](./sprints) -- Organize issues into sprints
- [Labels](./labels) -- Categorize issues
- [Issues Overview](./index) -- Issue fields
