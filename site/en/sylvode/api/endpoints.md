---
title: API Endpoints Reference
description: Reference for the core Sylvode REST API endpoints under /api/v1 -- authentication, workspaces, members, bot tokens, projects, issues, comments, labels, sprints, workflows, governance, AI, uploads, webhooks, search and admin.
---

# API Endpoints Reference

This page lists the endpoints of the core modules. All paths are under `/api/v1` unless noted, and all require authentication except where marked. Forms, Flow, plugins, project types and scenario templates have further endpoints that are not listed here; `apps/api/src/main.rs` registers every route.

Path parameters are written as `{name}`.

## Authentication

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | Create an account; open only while no user exists | Admin token after the first account |
| POST | `/api/v1/auth/login` | Log in and receive tokens | No |
| POST | `/api/v1/auth/refresh` | Refresh the token pair | No (refresh token) |
| POST | `/api/v1/auth/logout` | Log out | -- |
| GET | `/api/v1/auth/me` | Current user | Yes |
| PUT | `/api/v1/auth/me/profile` | Update profile | Yes |
| PUT | `/api/v1/auth/me/password` | Change password | Yes |
| GET, PUT | `/api/v1/auth/me/preferences` | Notification preferences | Yes |

## Workspaces

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | List the user's workspaces |
| POST | `/api/v1/workspaces` | Create a workspace (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | Get a workspace |
| PUT | `/api/v1/workspaces/{id}` | Update a workspace |
| DELETE | `/api/v1/workspaces/{id}` | Delete a workspace |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | Workspace activity feed |

## Workspace Members

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | List members |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Add a member (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Change a member's role |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Remove a member |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Search users to add |

## Bot Tokens

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | List bot tokens |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Create a bot token |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Revoke a bot token |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Bot operation records |

## Projects

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | List projects |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Create a project |
| GET | `/api/v1/projects/{id}` | Get a project |
| PUT | `/api/v1/projects/{id}` | Update a project |
| DELETE | `/api/v1/projects/{id}` | Delete a project |
| GET | `/api/v1/projects/{project_id}/activities` | Project activity feed |
| GET | `/api/v1/projects/{project_id}/board` | Kanban board data |
| GET | `/api/v1/export/project/{id}` | Export a project |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Import a project |

## Issues (Work Items)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | List issues (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | Create an issue |
| GET | `/api/v1/issues/{id}` | Get an issue by UUID |
| GET | `/api/v1/issues/by-identifier/{identifier}` | Get an issue by identifier, for example `API-42` |
| PUT | `/api/v1/issues/{id}` | Update an issue |
| DELETE | `/api/v1/issues/{id}` | Delete an issue |
| GET | `/api/v1/issues/{issue_id}/activities` | Issue activity feed |
| GET | `/api/v1/my/issues` | Issues of the current user |

### Issue Fields (Create/Update)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## Comments

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | List comments on an issue |
| POST | `/api/v1/issues/{issue_id}/comments` | Create a comment (`content`, optional `mentions`) |
| PUT | `/api/v1/comments/{id}` | Update a comment |
| DELETE | `/api/v1/comments/{id}` | Delete a comment |

## Labels

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | List workspace labels |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Create a label |
| GET | `/api/v1/projects/{project_id}/labels` | Labels available to a project |
| PUT | `/api/v1/labels/{id}` | Update a label |
| DELETE | `/api/v1/labels/{id}` | Delete a label |
| GET | `/api/v1/issues/{issue_id}/labels` | List an issue's labels |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Add a label to an issue |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Add several labels (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Remove a label from an issue |

## Sprints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | List sprints |
| POST | `/api/v1/projects/{project_id}/sprints` | Create a sprint |
| PUT | `/api/v1/sprints/{id}` | Update a sprint |
| DELETE | `/api/v1/sprints/{id}` | Delete a sprint |

## Workflows

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | List or create workflows |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | Read, update or delete a workflow |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | List or add states |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Reorder states |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | Update or delete a state |
| PUT | `/api/v1/projects/{project_id}/workflow` | Assign a workflow to a project |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | The project's effective workflow |

## Proposals

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | List proposals (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | Create a proposal |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | Read, update or delete a proposal (update and delete only in `draft`) |
| POST | `/api/v1/proposals/{id}/submit` | Submit a draft (author) |
| POST | `/api/v1/proposals/{id}/start-voting` | Start voting (author) |
| POST | `/api/v1/proposals/{id}/archive` | Archive (author or admin) |
| GET, POST | `/api/v1/proposals/{id}/votes` | List votes or cast a vote (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | Withdraw your vote |
| GET, POST | `/api/v1/proposals/{id}/comments` | List or add proposal comments |
| GET, POST | `/api/v1/proposals/{id}/issues` | List or link issues |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | Unlink an issue |
| GET | `/api/v1/proposals/{id}/decision` | The proposal's decision |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | Timeline and chain |

## Veto

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | Read, exercise or withdraw a veto |
| POST | `/api/v1/proposals/{id}/veto/escalation` | Escalate a veto (proposal author) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | Vote on an escalation (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | List, grant or revoke vetoers |

## Governance and Decisions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, PUT | `/api/v1/governance/config` | Per-project governance configuration (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | Governance audit logs |
| GET | `/api/v1/decisions` | List decisions |
| GET | `/api/v1/decisions/{id}` | Get a decision |
| GET | `/api/v1/decisions/analytics` | Decision analytics |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | Impact review of a proposal |
| GET | `/api/v1/impact-reviews` | List impact reviews |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | Proposal templates |

## Trust Scores

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | List trust scores |
| GET | `/api/v1/trust-scores/{user_id}` | A user's trust scores |
| GET | `/api/v1/trust-scores/{user_id}/history` | A user's score history |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | A user's score in one domain |
| GET, POST | `/api/v1/trust-scores/appeals` | List or file appeals (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | Read, review or delete an appeal |

## AI Participants and Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | List or register AI participants |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | Read, update or remove an AI participant |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | AI participant statistics |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | List or create AI tasks |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | Report task progress |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | Complete a task |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | Fail a task |

## File Upload

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/upload` | Upload a file (`multipart/form-data`, field `file`, at most 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | Download an uploaded file |

Accepted extensions: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## Webhooks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | List webhooks |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | Create a webhook (`url`, `events`; optional `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Get a webhook |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Update a webhook |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Delete a webhook |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | Delivery records |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | One delivery record |

`events` accepts exactly these 14 names: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. See [Workspace webhooks](../workspace/#webhooks).

## Notifications

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | List notifications |
| GET | `/api/v1/notifications/unread-count` | Unread count |
| PATCH or PUT | `/api/v1/notifications/{id}/read` | Mark one as read |
| PATCH or PUT | `/api/v1/notifications/read-all` | Mark all as read |
| DELETE | `/api/v1/notifications/{id}` | Delete a notification |

## Search

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | Substring search over issues, projects and comments (`type`, `limit`) |

## Admin

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, POST | `/api/v1/admin/users` | List or create users (system admin) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | Read, update or delete a user (system admin) |
| PATCH | `/api/v1/admin/users/{id}/status` | Enable or disable a user |
| PUT | `/api/v1/admin/users/{id}/password` | Reset a user's password |
| GET | `/api/v1/admin/stats` | System statistics |

## Health

These two paths are outside `/api/v1`.

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/health` | Liveness | No |
| GET | `/ready` | Readiness, including a database ping | No |

## Next Steps

- [Authentication](./authentication) -- Tokens
- [API Overview](./index) -- Response format and conventions
- [MCP Server](../mcp-server/) -- AI-friendly interface
