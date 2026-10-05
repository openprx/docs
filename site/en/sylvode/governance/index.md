---
title: Governance Center
description: Sylvode's governance center provides proposals, voting rules, decision records, trust scores, veto and escalation, appeals, impact reviews and audit logs for transparent team decision-making.
---

# Governance Center

The governance center brings structured decision-making to project management. It provides proposals, voting, decision records, trust scores, veto and escalation, appeals, impact reviews and audit logs.

## Why Governance?

- **Decisions are documented.** Proposals, votes and decisions are stored, and governance actions are written to an audit log.
- **Rules are explicit.** Each proposal names its voting rule and its review cycle.
- **Power is distributed.** Vetoers can stop a proposal, and the proposal's author can escalate a veto to a vote of the domain's vetoers.
- **Participation is weighted by track record.** Trust scores per project and domain set each voter's vote weight.

## Governance Modules

```mermaid
graph TB
    GOV["Governance Center"]
    GOV --> PROP["Proposals<br/>Draft · Open · Voting"]
    GOV --> VOTE["Voting<br/>Rules · Weighted tally"]
    GOV --> DEC["Decision Records"]
    GOV --> VETO["Veto & Escalation"]
    GOV --> TRUST["Trust Scores<br/>Levels · History · Appeals"]
    GOV --> AUDIT["Audit Logs"]

    PROP --> VOTE
    VOTE --> DEC
    VETO --> PROP
    TRUST --> VOTE
```

| Module | Description |
|--------|-------------|
| [Proposals](./proposals) | Create, discuss, submit and vote on proposals |
| [Voting & Decisions](./voting) | Voting rules, weighted tallies, decision records, veto and escalation |
| [Trust Scores](./trust-scores) | Per-user scores per project and domain, levels, vote weights and appeals |
| Decision domains | Domains per project that proposals, vetoers and trust scores are scoped to |
| Impact reviews | Post-decision reviews with participants |
| Audit logs | Record of governance actions |

The web UI has **Proposals**, **Governance** (with **Config** and **Audit logs**), **Proposal templates**, **Impact reviews**, **Trust board** and **Decisions analytics** pages.

## Database Tables

The governance module stores its data in these tables:

| Table | Purpose |
|-------|---------|
| `proposals` | Proposal records |
| `proposal_templates` | Reusable proposal templates |
| `proposal_comments` | Discussion on proposals |
| `proposal_issue_links` | Links between proposals and issues |
| `votes` | Individual votes |
| `decisions` | Decision records |
| `decision_domains` | Decision domains |
| `decision_audit_reports` | Audit reports |
| `governance_configs` | Per-project governance settings |
| `governance_audit_logs` | Governance action log |
| `vetoers` | Users with veto power, per project and domain |
| `veto_events` | Vetoes and escalations |
| `appeals` | Appeals against trust score changes |
| `trust_scores` | Current trust scores |
| `trust_score_logs` | Trust score change history |
| `impact_reviews` | Impact reviews |
| `impact_metrics` | Impact review metrics |
| `review_participants` | Impact review participants |
| `feedback_loop_links` | Feedback loop links |

## API Endpoints

All paths are relative to `/api/v1`:

| Category | Paths | Operations |
|----------|-------|------------|
| Proposals | `/proposals`, `/proposals/{id}`, `/proposals/{id}/submit`, `/proposals/{id}/start-voting`, `/proposals/{id}/archive`, `/proposals/{id}/votes`, `/proposals/{id}/comments`, `/proposals/{id}/issues` | Create, update, submit, vote, comment, link issues, archive |
| Veto | `/proposals/{id}/veto`, `/proposals/{id}/veto/escalation`, `/proposals/{id}/veto/escalation/vote`, `/vetoers` | Veto, withdraw, escalate, vote on escalation, manage vetoers |
| Decisions | `/decisions`, `/decisions/{id}`, `/proposals/{id}/decision`, `/decisions/analytics` | Decision records |
| Governance | `/governance/config`, `/governance/audit-logs` | Per-project configuration, audit logs |
| Trust scores | `/trust-scores`, `/trust-scores/{user_id}`, `/trust-scores/{user_id}/history`, `/trust-scores/appeals` | Scores, history, appeals |
| Templates | `/proposal-templates` | Proposal templates |
| Impact reviews | `/proposals/{id}/impact-review`, `/impact-reviews` | Impact reviews and participants |
| Domains | `/projects/{project_id}/domains`, `/decision-domains` | Decision domains |

See the [Endpoints Reference](../api/endpoints) for the full list.

## MCP Tools

| Tool | Required parameters | Description |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | List proposals; optional `status`, `proposal_type`, `domain` filters |
| `proposals.get` | `proposal_id` | Get proposal details |
| `proposals.create` | `title`, `content`, `project_id` | Create a proposal in draft state |
| `proposals.create_from_result` | `check_result_id` | Create a proposal from a check result |
| `check_results.create` | `project_id`, `title`, `summary` | Record a check result for a high-risk action |
| `context.get_governance` | `project_id` | Governance and workflow context of a project |

## Next Steps

- [Proposals](./proposals) -- Create and manage proposals
- [Voting & Decisions](./voting) -- Voting rules and decisions
- [Trust Scores](./trust-scores) -- How trust scores work
