---
title: Propositions
description: "Créer, discuter, soumettre des propositions de gouvernance dans Sylvode et voter. Types de propositions, modèles de cycle, modèles, commentaires et problèmes liés."
---

# Propositions

Les propositions sont le point d'entrée des décisions de gouvernance dans Sylvode. Une proposition décrit un changement ou une décision qui requiert l'avis de l'équipe, et suit un cycle de vie fixe, du brouillon au vote puis à la décision.

## Cycle de vie d'une proposition

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| Statut | Comment une proposition y parvient |
|--------|---------------------------|
| `draft` | Créée. Seuls les brouillons peuvent être modifiés. |
| `open` | L'auteur la soumet (`POST /proposals/{id}/submit`). La fenêtre de discussion commence. |
| `voting` | L'auteur lance le vote (`POST /proposals/{id}/start-voting`), ou le worker l'y fait passer une fois la fenêtre de discussion écoulée. |
| `approved` / `rejected` | Le worker clôt le vote une fois la fenêtre de vote écoulée et enregistre une décision. |
| `vetoed` | Un détenteur du droit de veto sur l'un des domaines de la proposition y oppose son veto alors qu'elle est `open` ou `voting`. |
| `archived` | L'auteur ou un administrateur l'archive (`POST /proposals/{id}/archive`). |

### Modèles de cycle {#cycle-templates}

Le modèle de cycle fixe les fenêtres de discussion et de vote :

| `cycle_template` | Discussion | Vote |
|------------------|-----------:|-------:|
| `rapid` | 1 heure | 1 heure |
| `fast` | 24 heures | 24 heures |
| `standard` | 72 heures | 48 heures |
| `critical` | 168 heures | 72 heures |

S'il n'est pas indiqué, la valeur par défaut dépend du type de proposition : `standard` pour `architecture` et `resource`, `critical` pour `governance`, `rapid` pour les autres.

## Créer une proposition

### Via l'interface web

Ouvrez **Proposals** et créez une nouvelle proposition avec son titre, son type, son contenu et ses domaines.

### Via l'API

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

| Champ | Obligatoire | Valeurs |
|-------|----------|--------|
| `title` | Oui | -- |
| `proposal_type` | Oui | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | Oui | Texte de la proposition |
| `domains` | Oui | Au moins un domaine de décision |
| `voting_rule` | Non | `simple_majority` (par défaut), `absolute_majority`, `consensus` |
| `cycle_template` | Non | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | Non | Un modèle de proposition à partir duquel remplir les champs |
| `workspace_id` | Non | Nécessaire uniquement s'il ne peut être déduit ni du modèle ni de l'unique espace de travail de l'auteur |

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

## Modèles de propositions

Les modèles standardisent les propositions par projet. Un modèle comporte un `name`, une `description` et un `template_type` optionnels, un `content` JSON, ainsi que les indicateurs `is_default` / `is_active`. Ils se gèrent sous `/api/v1/proposal-templates` et sur la page **Proposal templates**. Un modèle inactif ne peut pas servir à créer une proposition.

## Lier des propositions à des problèmes

`POST /api/v1/proposals/{id}/issues` avec un `issue_id` lie un problème à une proposition ; `GET` liste les problèmes liés et `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` supprime un lien. Les liens sont stockés dans `proposal_issue_links`.

## Commentaires de propositions

Chaque proposition dispose de son propre fil de discussion, distinct des commentaires de problèmes. Un commentaire comporte un `content` et un `comment_type` : `support`, `concern`, `objection`, `amendment` ou `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## Outils MCP

| Outil | Paramètres obligatoires | Description |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | Lister les propositions ; filtres optionnels `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Obtenir les détails d'une proposition |
| `proposals.create` | `title`, `content`, `project_id` | Créer une proposition à l'état de brouillon |
| `proposals.create_from_result` | `check_result_id` | Créer une proposition à partir d'un résultat de vérification |

## Étapes suivantes

- [Vote et décisions](./voting) -- Comment les votes sont décomptés et les décisions enregistrées
- [Scores de confiance](./trust-scores) -- Comment les scores de confiance fixent le poids des votes
- [Vue d'ensemble de la gouvernance](./index) -- Tous les modules de gouvernance
