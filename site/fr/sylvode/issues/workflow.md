---
title: États du workflow
description: "Les problèmes Sylvode suivent un workflow. Découvrez les états intégrés, les workflows personnalisés, la résolution du workflow effectif et le tableau kanban."
---

# États du workflow

Chaque problème dans Sylvode possède un **état** qui représente sa position dans un workflow. Le tableau kanban affiche une colonne par état.

Sylvode est livré avec un workflow système intégré de quatre états et prend en charge les workflows personnalisés. Le workflow qui s'applique à un projet -- son **workflow effectif** -- est déterminé à partir du projet, puis de l'espace de travail, puis de la valeur par défaut du système.

## États intégrés

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| État | Clé | Catégorie | Initial | Terminal |
|------|-----|-----------|---------|----------|
| Backlog | `backlog` | `active` | oui | non |
| Todo | `todo` | `active` | non | non |
| In Progress | `in_progress` | `active` | non | non |
| Done | `done` | `done` | non | oui |

Le workflow système par défaut ne peut pas être modifié. Créez un workflow personnalisé pour changer les états. Sa catégorie `done` est définie par la migration qui le crée ; les états que vous créez choisissent parmi les catégories listées dans [Workflows personnalisés](#custom-workflows).

## Changements d'état

L'API vérifie uniquement que le nouvel état appartient au workflow effectif du projet ; elle ne restreint pas l'enchaînement des états. N'importe quel état peut être défini depuis n'importe quel autre.

Si l'on envoie un état qui ne fait pas partie du workflow effectif, la requête est rejetée avec une enveloppe d'erreur dont le `code` vaut `400` et dont le message liste les états autorisés (`state must be one of: ...`).

## Workflows personnalisés {#custom-workflows}

Le workflow effectif d'un projet est déterminé dans cet ordre :

```
Project workflow  >  Workspace workflow  >  System default
```

Les workflows sont créés par espace de travail et assignés à des projets ; l'API REST n'a aucun endpoint permettant d'assigner un workflow à tout un espace de travail. Les workflows personnalisés sont stockés dans les tables `workflows` et `workflow_states` (migration `0024_workflow_config.sql`).

Chaque état possède les propriétés suivantes :

| Champ | Type | Description |
|-------|------|-------------|
| `key` | string | Identifiant lisible par machine (par exemple `in_review`), unique au sein du workflow |
| `display_name` | string | Nom lisible (par exemple « In Review ») |
| `category` | string | `unstarted`, `active`, `completed` ou `cancelled` (`active` par défaut) |
| `position` | integer | Ordre d'affichage, unique au sein du workflow |
| `color` | string | Couleur du badge de l'état |
| `is_initial` | boolean | Indique s'il s'agit de l'état par défaut des nouveaux problèmes |
| `is_terminal` | boolean | Indique si cet état représente l'achèvement |

### Créer un workflow personnalisé via l'API

**Étape 1 -- Créer un workflow dans l'espace de travail :**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**Étape 2 -- Ajouter des états au workflow :**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**Étape 3 -- Assigner le workflow à un projet :**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

Envoyer `"workflow_id": null` retire le workflow propre au projet, de sorte que le workflow de l'espace de travail ou du système s'applique à nouveau.

### Endpoints des workflows

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | Créer un workflow (`name`, `description` facultatif) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | Lister les workflows |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | Lire, modifier ou supprimer un workflow |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | Lister ou ajouter des états |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Réordonner les états (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | Modifier ou supprimer un état |
| PUT | `/api/v1/projects/{project_id}/workflow` | Assigner un workflow à un projet (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Lire le workflow effectif du projet |

L'interface web gère les workflows sous **Workspace → Workflows**.

### Exemple : workflow d'ingénierie à 6 états

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| État | Clé | Catégorie | Initial | Terminal |
|------|-----|-----------|---------|----------|
| Backlog | `backlog` | `unstarted` | oui | non |
| Todo | `todo` | `unstarted` | non | non |
| In Progress | `in_progress` | `active` | non | non |
| In Review | `in_review` | `active` | non | non |
| QA | `qa` | `active` | non | non |
| Done | `done` | `completed` | non | oui |

## Tableau kanban

La vue **Board** du projet affiche les problèmes sous forme de cartes, dans une colonne par état du workflow effectif, dans l'ordre des états. `GET /api/v1/projects/{project_id}/board` renvoie les données du tableau.

## Mettre à jour l'état via l'API

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## Mettre à jour l'état via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## Niveaux de priorité

| Priorité | Valeur |
|----------|--------|
| Basse | `low` |
| Moyenne | `medium` (par défaut) |
| Haute | `high` |
| Urgente | `urgent` |

## Étapes suivantes

- [Planification des sprints](./sprints) -- Organiser les problèmes en sprints
- [Étiquettes](./labels) -- Catégoriser les problèmes
- [Vue d'ensemble des problèmes](./index) -- Champs d'un problème
