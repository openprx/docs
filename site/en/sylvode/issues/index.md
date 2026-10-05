---
title: Issues & Tracking
description: Sylvode issues (work items) are the core work unit. Track tasks, bugs and features with states, priorities, assignees, sprints, labels and comments.
---

# Issues & Tracking

Issues, also called work items, are the core work unit in Sylvode. They represent tasks, bugs, features or any other trackable piece of work within a project.

## Issue Fields

| Field | API name | Required | Description |
|-------|----------|----------|-------------|
| Title | `title` | Yes | Short description of the work |
| Description | `description` | No | Longer description |
| State | `state` | No | A state of the project's effective workflow (see [Workflow](./workflow)); defaults to the project's default state |
| Priority | `priority` | No | `low`, `medium`, `high` or `urgent`; defaults to `medium` |
| Assignee | `assignee_id` | No | User responsible for the issue, human or bot |
| Sprint | `sprint_id` | No | Sprint the issue belongs to |
| Due date | `due_at` | No | Target completion date |
| Labels | -- | No | Added through the label endpoints (see [Labels](./labels)) |

## Issue Identifiers

Each issue has a human-readable identifier made of the project key and a per-project sequence number:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` and the MCP tool `work_items.get_by_identifier` look an issue up by identifier.

## Creating Issues

### Via the Web UI

1. Open your project's **Issues** view.
2. Create an issue and fill in the title and optional fields.
3. Save.

### Via the REST API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Implement user settings page",
    "description": "Add a settings page where users can update their profile.",
    "state": "todo",
    "priority": "medium",
    "assignee_id": "<user_uuid>"
  }'
```

### Via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Implement user settings page",
      "state": "todo",
      "priority": "medium"
    }
  }
}
```

### Via the CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## Comments

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

Comments can carry `mentions` (user UUIDs). They are also available through the MCP tools `comments.create`, `comments.list` and `comments.delete`, and through `sylvode comments list|create`.

## Activity Feed

Changes are recorded in activity feeds, readable per issue, per project and per workspace:

| Endpoint | Scope |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | One issue |
| `GET /api/v1/projects/{project_id}/activities` | One project |
| `GET /api/v1/workspaces/{workspace_id}/activities` | One workspace |

## File Uploads

`POST /api/v1/upload` accepts `multipart/form-data` with a `file` field, up to 50 MB:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

Or via MCP, with the content base64-encoded:

```json
{
  "method": "tools/call",
  "params": {
    "name": "files.upload",
    "arguments": {
      "filename": "screenshot.png",
      "content_base64": "<base64_encoded_content>"
    }
  }
}
```

Accepted extensions: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. The MCP tools `work_items.create`, `work_items.update` and `comments.create` accept an `attachments` argument.

## Search

`GET /api/v1/search` matches issues (title and description), projects (name, key and description) and comments with case-insensitive substring matching:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` is `issue`, `project` or `comment` (all three when omitted), and `limit` defaults to 50 with a maximum of 100. The MCP tool `search.all` and `sylvode search <QUERY>` use the same search; `work_items.search` searches work items across the projects the caller can access.

## MCP Tools

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | List issues in a project, with filters and pagination |
| `work_items.get` | `work_item_id` | Get an issue by UUID |
| `work_items.get_by_identifier` | `identifier` | Get an issue by identifier (for example `API-42`) |
| `work_items.create` | `project_id`, `title` | Create an issue |
| `work_items.update` | `work_item_id` | Update an issue |
| `work_items.delete` | `work_item_id` | Delete an issue |
| `work_items.search` | `query` | Search issues |
| `comments.create` | `work_item_id`, `content` | Add a comment |
| `comments.list` | `work_item_id` | List comments |
| `comments.delete` | `comment_id` | Delete a comment |
| `files.upload` | `filename`, `content_base64` | Upload a file |

## Next Steps

- [Workflow States](./workflow) -- The issue lifecycle
- [Sprint Planning](./sprints) -- Organize issues into sprints
- [Labels](./labels) -- Categorize issues
