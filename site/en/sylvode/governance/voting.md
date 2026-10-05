---
title: Voting & Decisions
description: Sylvode's voting system uses per-proposal voting rules, trust-score vote weights, worker-settled decision records, and veto with escalation.
---

# Voting & Decisions

Voting decides the outcome of a governance proposal. Each proposal names its **voting rule**; votes are weighted by the voters' trust scores; and when the voting window ends, the worker settles the vote and records a **decision**.

## Voting Process

1. The proposal enters `voting`, either when its author starts voting or when the worker moves it after the discussion window (see [Proposals](./proposals#cycle-templates)).
2. Participants cast votes: `yes`, `no` or `abstain`, with an optional reason. A vote can be withdrawn while voting is open.
3. When the voting window has passed, the worker tallies the votes, applies the voting rule and sets the proposal to `approved` or `rejected`.
4. A decision record is created with the outcome.

Votes cast after the voting window has passed are rejected, even before the worker has settled the proposal.

```bash
# Cast a vote
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/votes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"choice": "yes", "reason": "Improves type safety"}'

# Withdraw your vote
curl -X DELETE http://localhost:8081/api/v1/proposals/<proposal_id>/votes/mine \
  -H "Authorization: Bearer <token>"
```

## Voting Rules

| `voting_rule` | Approved when |
|---------------|---------------|
| `simple_majority` (default) | Weighted yes is greater than weighted no |
| `absolute_majority` | Weighted yes is at least 67% of weighted yes plus no |
| `consensus` | Weighted yes is at least 80% of weighted yes plus no |

Abstentions are counted but not weighted into the result. A proposal without any yes or no votes is rejected.

## Weighted Votes

Each vote counts with the voter's vote weight, taken from their trust score in the proposal's project (and domains), between 0.5 and 2.0. See [Trust Scores](./trust-scores) for how the weight is derived.

## Governance Configuration {#governance-configuration}

Governance settings are stored **per project** and read or written with `GET` / `PUT /api/v1/governance/config` (with `project_id`), or on the **Governance → Config** page:

| Field | Description |
|-------|-------------|
| `review_required` | Boolean review setting, also reported in the project's governance context |
| `auto_review_days` | Days after the end of voting at which a proposal's impact review becomes due (`>= 0`; `30` when no configuration exists) |
| `review_reminder_days` | Review reminder setting in days (`>= 0`) |
| `audit_report_cron` | Schedule of audit reports |
| `trust_update_mode` | Trust update mode, a string of at most 30 characters |
| `config` | Additional JSON settings |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

Voting thresholds are not configuration settings: they come from each proposal's `voting_rule` and `cycle_template`.

## Decision Records

When the worker settles a vote, it creates a **decision record** containing:

- the proposal
- the result (`approved` or `rejected`)
- the approval rate
- the total, yes, no and abstain vote counts
- the decision time

There are no endpoints to edit or delete a decision record.

```bash
# List decisions
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions

# Get a specific decision
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions/<decision_id>

# The decision of one proposal
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/proposals/<proposal_id>/decision
```

## Veto and Escalation {#veto-and-escalation}

Vetoers are granted per project and decision domain (`POST /api/v1/vetoers` with `user_id`, `project_id`, `domain`).

1. **Veto.** A vetoer of one of the proposal's domains vetoes a proposal that is `open` or `voting`, with a reason (`POST /api/v1/proposals/{id}/veto`). The proposal becomes `vetoed`. The vetoer can withdraw an active veto (`DELETE`).
2. **Escalation.** Only the proposal's author can escalate an active veto (`POST /api/v1/proposals/{id}/veto/escalation`).
3. **Escalation vote.** Within 48 hours of the escalation, the vetoers of the veto's domain vote to overturn or uphold it (`POST /api/v1/proposals/{id}/veto/escalation/vote` with `{"overturn": true}` or `false`). When at least two thirds of that domain's vetoers have voted to overturn, the veto is overturned and the proposal returns to `voting` if its voting window is still open, otherwise to `open`.

## Audit Logs

Governance actions such as proposal and configuration changes are written to `governance_audit_logs` with the actor, action, resource and old and new values:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

Filters: `project_id`, `action`, `resource_type`, `actor_id`, `start_at`, `end_at`, plus `page` and `per_page`.

## Decision Domains

Decision domains categorize proposals per project (for example "architecture" or "process"). Vetoers and trust scores are scoped to domains. Domains are managed under `/api/v1/projects/{project_id}/domains`.

## Next Steps

- [Trust Scores](./trust-scores) -- How vote weights are derived
- [Proposals](./proposals) -- The proposal lifecycle
- [Governance Overview](./index) -- All governance modules
