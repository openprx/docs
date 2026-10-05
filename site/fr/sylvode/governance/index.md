---
title: Centre de gouvernance
description: "Le centre de gouvernance de Sylvode fournit propositions, règles de vote, enregistrements de décisions, scores de confiance, veto et escalade, appels, évaluations d'impact et journaux d'audit pour une prise de décision d'équipe transparente."
---

# Centre de gouvernance

Le centre de gouvernance apporte une prise de décision structurée à la gestion de projet. Il fournit les propositions, le vote, les enregistrements de décisions, les scores de confiance, le veto et l'escalade, les appels, les évaluations d'impact et les journaux d'audit.

## Pourquoi la gouvernance ?

- **Les décisions sont documentées.** Les propositions, les votes et les décisions sont conservés, et les actions de gouvernance sont inscrites dans un journal d'audit.
- **Les règles sont explicites.** Chaque proposition indique sa règle de vote et son cycle de révision.
- **Le pouvoir est distribué.** Les détenteurs du droit de veto peuvent bloquer une proposition, et l'auteur de la proposition peut faire escalader un veto vers un vote des détenteurs du droit de veto du domaine.
- **La participation est pondérée par l'historique.** Les scores de confiance par projet et par domaine déterminent le poids du vote de chaque votant.

## Modules de gouvernance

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
| [Propositions](./proposals) | Créer, discuter, soumettre les propositions et voter |
| [Vote et décisions](./voting) | Règles de vote, décomptes pondérés, enregistrements de décisions, veto et escalade |
| [Scores de confiance](./trust-scores) | Scores par utilisateur, par projet et par domaine, niveaux, poids de vote et appels |
| Domaines de décision | Domaines propres à chaque projet, auxquels sont rattachés les propositions, les détenteurs du droit de veto et les scores de confiance |
| Évaluations d'impact | Évaluations post-décision avec des participants |
| Journaux d'audit | Enregistrement des actions de gouvernance |

L'interface web propose les pages **Proposals**, **Governance** (avec **Config** et **Audit logs**), **Proposal templates**, **Impact reviews**, **Trust board** et **Decisions analytics**.

## Tables de base de données

Le module de gouvernance stocke ses données dans les tables suivantes :

| Table | Objectif |
|-------|---------|
| `proposals` | Enregistrements de propositions |
| `proposal_templates` | Modèles de propositions réutilisables |
| `proposal_comments` | Discussions sur les propositions |
| `proposal_issue_links` | Liens entre propositions et problèmes |
| `votes` | Votes individuels |
| `decisions` | Enregistrements de décisions |
| `decision_domains` | Domaines de décision |
| `decision_audit_reports` | Rapports d'audit |
| `governance_configs` | Paramètres de gouvernance par projet |
| `governance_audit_logs` | Journal des actions de gouvernance |
| `vetoers` | Utilisateurs disposant du droit de veto, par projet et par domaine |
| `veto_events` | Vetos et escalades |
| `appeals` | Appels contre des modifications de score de confiance |
| `trust_scores` | Scores de confiance actuels |
| `trust_score_logs` | Historique des modifications de scores de confiance |
| `impact_reviews` | Évaluations d'impact |
| `impact_metrics` | Métriques des évaluations d'impact |
| `review_participants` | Participants aux évaluations d'impact |
| `feedback_loop_links` | Liens de boucles de rétroaction |

## Points de terminaison API

Tous les chemins sont relatifs à `/api/v1` :

| Catégorie | Chemins | Opérations |
|----------|-------|------------|
| Propositions | `/proposals`, `/proposals/{id}`, `/proposals/{id}/submit`, `/proposals/{id}/start-voting`, `/proposals/{id}/archive`, `/proposals/{id}/votes`, `/proposals/{id}/comments`, `/proposals/{id}/issues` | Créer, modifier, soumettre, voter, commenter, lier des problèmes, archiver |
| Veto | `/proposals/{id}/veto`, `/proposals/{id}/veto/escalation`, `/proposals/{id}/veto/escalation/vote`, `/vetoers` | Opposer un veto, le retirer, escalader, voter sur l'escalade, gérer les détenteurs du droit de veto |
| Décisions | `/decisions`, `/decisions/{id}`, `/proposals/{id}/decision`, `/decisions/analytics` | Enregistrements de décisions |
| Gouvernance | `/governance/config`, `/governance/audit-logs` | Configuration par projet, journaux d'audit |
| Scores de confiance | `/trust-scores`, `/trust-scores/{user_id}`, `/trust-scores/{user_id}/history`, `/trust-scores/appeals` | Scores, historique, appels |
| Modèles | `/proposal-templates` | Modèles de propositions |
| Évaluations d'impact | `/proposals/{id}/impact-review`, `/impact-reviews` | Évaluations d'impact et participants |
| Domaines | `/projects/{project_id}/domains`, `/decision-domains` | Domaines de décision |

Voir la [Référence des points de terminaison](../api/endpoints) pour la liste complète.

## Outils MCP

| Outil | Paramètres obligatoires | Description |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | Lister les propositions ; filtres optionnels `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Obtenir les détails d'une proposition |
| `proposals.create` | `title`, `content`, `project_id` | Créer une proposition à l'état de brouillon |
| `proposals.create_from_result` | `check_result_id` | Créer une proposition à partir d'un résultat de vérification |
| `check_results.create` | `project_id`, `title`, `summary` | Enregistrer un résultat de vérification pour une action à haut risque |
| `context.get_governance` | `project_id` | Contexte de gouvernance et de workflow d'un projet |

## Étapes suivantes

- [Propositions](./proposals) -- Créer et gérer les propositions
- [Vote et décisions](./voting) -- Règles de vote et décisions
- [Scores de confiance](./trust-scores) -- Fonctionnement des scores de confiance
