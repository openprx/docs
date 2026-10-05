---
title: Vote & Décisions
description: "Le système de vote de Sylvode repose sur des règles de vote propres à chaque proposition, des poids de vote issus des scores de confiance, des enregistrements de décision établis par le worker, ainsi que le veto et l'escalade."
---

# Vote & Décisions

Le vote détermine l'issue d'une proposition de gouvernance. Chaque proposition indique sa **règle de vote** ; les votes sont pondérés par les scores de confiance des votants ; et à la fin de la fenêtre de vote, le worker clôt le scrutin et enregistre une **décision**.

## Processus de vote

1. La proposition passe à l'état `voting`, soit lorsque son auteur lance le vote, soit lorsque le worker l'y fait passer après la fenêtre de discussion (voir [Propositions](./proposals#cycle-templates)).
2. Les participants votent : `yes`, `no` ou `abstain`, avec une justification facultative. Un vote peut être retiré tant que le vote est ouvert.
3. Une fois la fenêtre de vote écoulée, le worker décompte les votes, applique la règle de vote et fait passer la proposition à `approved` ou `rejected`.
4. Un enregistrement de décision est créé avec le résultat.

Les votes exprimés après la fin de la fenêtre de vote sont refusés, même si le worker n'a pas encore clôturé la proposition.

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

## Règles de vote

| `voting_rule` | Approuvée lorsque |
|---------------|-------------------|
| `simple_majority` (par défaut) | Le total pondéré des oui dépasse celui des non |
| `absolute_majority` | Le total pondéré des oui atteint au moins 67 % du total pondéré des oui et des non |
| `consensus` | Le total pondéré des oui atteint au moins 80 % du total pondéré des oui et des non |

Les abstentions sont comptabilisées mais n'entrent pas dans le calcul pondéré du résultat. Une proposition sans aucun vote oui ou non est rejetée.

## Votes pondérés

Chaque vote compte avec le poids de vote du votant, tiré de son score de confiance dans le projet (et les domaines) de la proposition, compris entre 0.5 et 2.0. Voir [Scores de confiance](./trust-scores) pour savoir comment ce poids est calculé.

## Configuration de la gouvernance {#governance-configuration}

Les paramètres de gouvernance sont stockés **par projet** ; on les lit ou les écrit avec `GET` / `PUT /api/v1/governance/config` (avec `project_id`), ou sur la page **Governance → Config** :

| Champ | Description |
|-------|-------------|
| `review_required` | Paramètre booléen de revue, également remonté dans le contexte de gouvernance du projet |
| `auto_review_days` | Nombre de jours après la fin du vote au bout duquel la revue d'impact d'une proposition devient due (`>= 0` ; `30` en l'absence de configuration) |
| `review_reminder_days` | Paramètre de rappel de revue, en jours (`>= 0`) |
| `audit_report_cron` | Planification des rapports d'audit |
| `trust_update_mode` | Mode de mise à jour de la confiance, une chaîne de 30 caractères au plus |
| `config` | Paramètres JSON supplémentaires |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

Les seuils de vote ne sont pas des paramètres de configuration : ils proviennent du `voting_rule` et du `cycle_template` de chaque proposition.

## Enregistrements de décision

Lorsque le worker clôt un vote, il crée un **enregistrement de décision** contenant :

- la proposition
- le résultat (`approved` ou `rejected`)
- le taux d'approbation
- le nombre total de votes et les nombres de oui, de non et d'abstentions
- la date de la décision

Aucun endpoint ne permet de modifier ou de supprimer un enregistrement de décision.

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

## Veto et escalade {#veto-and-escalation}

Le droit de veto est accordé par projet et par domaine de décision (`POST /api/v1/vetoers` avec `user_id`, `project_id`, `domain`).

1. **Veto.** Un détenteur du droit de veto sur l'un des domaines de la proposition oppose son veto à une proposition à l'état `open` ou `voting`, en le motivant (`POST /api/v1/proposals/{id}/veto`). La proposition passe à `vetoed`. Le détenteur peut retirer un veto actif (`DELETE`).
2. **Escalade.** Seul l'auteur de la proposition peut faire escalader un veto actif (`POST /api/v1/proposals/{id}/veto/escalation`).
3. **Vote d'escalade.** Dans les 48 heures suivant l'escalade, les détenteurs du droit de veto du domaine concerné votent pour annuler ou maintenir le veto (`POST /api/v1/proposals/{id}/veto/escalation/vote` avec `{"overturn": true}` ou `false`). Dès qu'au moins deux tiers des détenteurs du droit de veto de ce domaine ont voté l'annulation, le veto est levé et la proposition revient à `voting` si sa fenêtre de vote est encore ouverte, sinon à `open`.

## Journaux d'audit

Les actions de gouvernance, comme les modifications de propositions et de configuration, sont écrites dans `governance_audit_logs` avec l'acteur, l'action, la ressource ainsi que les anciennes et nouvelles valeurs :

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

Filtres : `project_id`, `action`, `resource_type`, `actor_id`, `start_at`, `end_at`, plus `page` et `per_page`.

## Domaines de décision

Les domaines de décision classent les propositions par projet (par exemple « architecture » ou « processus »). Les droits de veto et les scores de confiance sont rattachés à des domaines. Les domaines se gèrent sous `/api/v1/projects/{project_id}/domains`.

## Étapes suivantes

- [Scores de confiance](./trust-scores) -- Comment les poids de vote sont calculés
- [Propositions](./proposals) -- Le cycle de vie d'une proposition
- [Vue d'ensemble de la gouvernance](./index) -- Tous les modules de gouvernance
