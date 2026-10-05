---
title: Labels
description: Organize and categorize issues with color-coded labels in Sylvode. Labels belong to a workspace and can be used on the issues of all its projects.
---

# Labels

Labels categorize and filter issues. Each label has a name, a color and an optional description. Labels belong to a **workspace**: every project of the workspace can use them, and listing the labels of a project returns its workspace's labels.

## Creating Labels

### Via the API

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name` is required; `color` and `description` are optional.

### Via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## Example Label Schemes

These are suggestions; Sylvode does not create any labels for you.

### By Type

| Label | Color | Description |
|-------|-------|-------------|
| `bug` | `#ef4444` (red) | Something is broken |
| `feature` | `#3b82f6` (blue) | New feature request |
| `enhancement` | `#8b5cf6` (purple) | Improvement to an existing feature |
| `documentation` | `#06b6d4` (cyan) | Documentation updates |
| `refactor` | `#f59e0b` (amber) | Code refactoring |

### By Priority

| Label | Color | Description |
|-------|-------|-------------|
| `P0-critical` | `#dc2626` (red) | Production down |
| `P1-high` | `#ea580c` (orange) | Major feature broken |
| `P2-medium` | `#eab308` (yellow) | Non-critical issue |
| `P3-low` | `#22c55e` (green) | Nice to have |

## Adding Labels to Issues

### Via the API

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### Via MCP

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | Add one label |
| `work_items.add_labels` | `work_item_id`, `label_ids` | Add several labels |
| `work_items.remove_label` | `work_item_id`, `label_id` | Remove a label |
| `work_items.list_labels` | `work_item_id` | List the labels of an issue |

## Label Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Create a label |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | List workspace labels |
| GET | `/api/v1/projects/{project_id}/labels` | List the labels available to a project |
| PUT | `/api/v1/labels/{id}` | Update a label |
| DELETE | `/api/v1/labels/{id}` | Delete a label |
| GET | `/api/v1/issues/{issue_id}/labels` | List an issue's labels |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Add a label to an issue |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Add several labels (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Remove a label from an issue |

## Label Management MCP Tools

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `labels.list` | -- | List workspace labels |
| `labels.list_by_project` | `project_id` | List the labels available to a project |
| `labels.create` | `name` | Create a label; `color` is optional |
| `labels.update` | `label_id` | Update name, color or description |
| `labels.delete` | `label_id` | Delete a label |

The CLI offers `sylvode labels list [--project <PROJECT>]`.

## Next Steps

- [Issues Overview](./index) -- Issue fields
- [Workflow States](./workflow) -- Issue lifecycle
- [Sprint Planning](./sprints) -- Organize labeled issues into sprints
