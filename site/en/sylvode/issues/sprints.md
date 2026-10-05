---
title: Sprint Management
description: Plan and track work in time-boxed iterations with Sylvode sprints. Create sprints, assign issues, and move sprints through their statuses.
---

# Sprint Management

Sprints are time-boxed iterations for organizing and tracking work. Each sprint belongs to a project and has a name, optional dates and a status. In the web UI, sprints are managed in the project's **Cycles** view.

## Creating a Sprint

### Via the API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### Via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## Sprint Fields

| Field | API name | Required | Description |
|-------|----------|----------|-------------|
| Name | `name` | Yes | Sprint name (for example "Sprint 1") |
| Description | `description` | No | Sprint goal or notes |
| Start date | `start_date` | No | Sprint start date |
| End date | `end_date` | No | Sprint end date |
| Status | `status` | No | `planned` (default), `active`, `completed` or `cancelled` |

The status is set explicitly when creating or updating a sprint. Changing a sprint's status to `active` emits the webhook event `sprint.started`, and changing it to `completed` emits `sprint.completed`.

## Assigning Issues to Sprints

Set the issue's `sprint_id`:

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

The MCP tools `work_items.create` and `work_items.update` accept `sprint_id` as well.

## Sprint Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | Create a sprint |
| GET | `/api/v1/projects/{project_id}/sprints` | List the project's sprints |
| PUT | `/api/v1/sprints/{id}` | Update a sprint, including its status |
| DELETE | `/api/v1/sprints/{id}` | Delete a sprint |

## Sprint Planning Workflow

A typical cycle:

1. **Create the sprint** with start and end dates; it starts as `planned`.
2. **Review the backlog** and set `sprint_id` on the issues to include.
3. **Set priorities and assignees** for the sprint's issues.
4. **Start the sprint** by setting its status to `active`.
5. **Track progress** on the board.
6. **Complete the sprint** by setting its status to `completed`.

## MCP Tools

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | List sprints in a project |
| `sprints.create` | `project_id`, `name` | Create a sprint; optional `description`, `start_date`, `end_date`, `status` |
| `sprints.update` | `sprint_id` | Update name, dates or status |
| `sprints.delete` | `sprint_id` | Delete a sprint |

The CLI offers `sylvode sprints list --project <PROJECT>`.

## Next Steps

- [Workflow States](./workflow) -- Issue states
- [Labels](./labels) -- Categorize issues
- [Issues Overview](./index) -- Issue fields
