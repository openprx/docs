---
title: Proposals
description: Create, discuss, submit and vote on governance proposals in Sylvode. Proposal types, cycle templates, templates, comments and linked issues.
---

# Proposals

Proposals are the entry point for governance decisions in Sylvode. A proposal describes a change or decision that needs the team's input and moves through a fixed lifecycle from draft through voting to a decision.

## Proposal Lifecycle

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| Status | How a proposal gets there |
|--------|---------------------------|
| `draft` | Created. Only drafts can be edited. |
| `open` | The author submits it (`POST /proposals/{id}/submit`). The discussion window starts. |
| `voting` | The author starts voting (`POST /proposals/{id}/start-voting`), or the worker moves it when the discussion window has passed. |
| `approved` / `rejected` | The worker settles the vote once the voting window has passed and records a decision. |
| `vetoed` | A vetoer of one of the proposal's domains vetoes it while it is `open` or `voting`. |
| `archived` | The author or an administrator archives it (`POST /proposals/{id}/archive`). |

### Cycle Templates {#cycle-templates}

The cycle template sets the discussion and voting windows:

| `cycle_template` | Discussion | Voting |
|------------------|-----------:|-------:|
| `rapid` | 1 hour | 1 hour |
| `fast` | 24 hours | 24 hours |
| `standard` | 72 hours | 48 hours |
| `critical` | 168 hours | 72 hours |

When it is not given, the default depends on the proposal type: `standard` for `architecture` and `resource`, `critical` for `governance`, `rapid` for the others.

## Creating a Proposal

### Via the Web UI

Open **Proposals** and create a new proposal with its title, type, content and domains.

### Via the API

```bash
curl -X POST http://localhost:8081/api/v1/proposals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Adopt TypeScript for frontend modules",
    "proposal_type": "architecture",
    "content": "Migrate frontend modules from JavaScript to TypeScript for better type safety.",
    "domains": ["frontend"],
    "voting_rule": "simple_majority"
  }'
```

| Field | Required | Values |
|-------|----------|--------|
| `title` | Yes | -- |
| `proposal_type` | Yes | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | Yes | Proposal text |
| `domains` | Yes | At least one decision domain |
| `voting_rule` | No | `simple_majority` (default), `absolute_majority`, `consensus` |
| `cycle_template` | No | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | No | A proposal template to fill the fields from |
| `workspace_id` | No | Needed only when it cannot be inferred from the template or from the author's single workspace |

### Via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "proposals.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Adopt TypeScript for frontend modules",
      "content": "Migrate frontend modules from JavaScript to TypeScript."
    }
  }
}
```

## Proposal Templates

Templates standardize proposals per project. A template has a `name`, optional `description` and `template_type`, a JSON `content`, and `is_default` / `is_active` flags. They are managed under `/api/v1/proposal-templates` and on the **Proposal templates** page. An inactive template cannot be used to create a proposal.

## Linking Proposals to Issues

`POST /api/v1/proposals/{id}/issues` with an `issue_id` links an issue to a proposal; `GET` lists the linked issues and `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` removes a link. Links are stored in `proposal_issue_links`.

## Proposal Comments

Each proposal has its own discussion thread, separate from issue comments. A comment has `content` and a `comment_type`: `support`, `concern`, `objection`, `amendment` or `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## MCP Tools

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | List proposals; optional `status`, `proposal_type`, `domain` filters |
| `proposals.get` | `proposal_id` | Get proposal details |
| `proposals.create` | `title`, `content`, `project_id` | Create a proposal in draft state |
| `proposals.create_from_result` | `check_result_id` | Create a proposal from a check result |

## Next Steps

- [Voting & Decisions](./voting) -- How votes are counted and decisions recorded
- [Trust Scores](./trust-scores) -- How trust scores set vote weights
- [Governance Overview](./index) -- All governance modules
