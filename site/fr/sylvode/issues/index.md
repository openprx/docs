---
title: Problèmes & Suivi
description: "Les problèmes (éléments de travail) Sylvode sont l'unité de travail principale. Suivez tâches, bugs et fonctionnalités avec des états, priorités, responsables, sprints, étiquettes et commentaires."
---

# Problèmes & Suivi

Les problèmes, également appelés éléments de travail, sont l'unité de travail principale de Sylvode. Ils représentent des tâches, des bugs, des fonctionnalités ou tout autre travail à suivre au sein d'un projet.

## Champs d'un problème

| Champ | Nom dans l'API | Requis | Description |
|-------|----------------|--------|-------------|
| Titre | `title` | Oui | Courte description du travail |
| Description | `description` | Non | Description plus détaillée |
| État | `state` | Non | Un état du workflow effectif du projet (voir [Workflow](./workflow)) ; par défaut, l'état par défaut du projet |
| Priorité | `priority` | Non | `low`, `medium`, `high` ou `urgent` ; `medium` par défaut |
| Responsable | `assignee_id` | Non | Utilisateur responsable du problème, humain ou bot |
| Sprint | `sprint_id` | Non | Sprint auquel appartient le problème |
| Date d'échéance | `due_at` | Non | Date d'achèvement visée |
| Étiquettes | -- | Non | Ajoutées via les endpoints d'étiquettes (voir [Étiquettes](./labels)) |

## Identifiants de problèmes

Chaque problème possède un identifiant lisible composé de la clé du projet et d'un numéro séquentiel propre au projet :

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` et l'outil MCP `work_items.get_by_identifier` recherchent un problème par son identifiant.

## Créer des problèmes

### Via l'interface web

1. Ouvrez la vue **Issues** de votre projet.
2. Créez un problème et renseignez le titre ainsi que les champs facultatifs.
3. Enregistrez.

### Via l'API REST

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

### Via la CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## Commentaires

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

Les commentaires peuvent comporter des `mentions` (UUID d'utilisateurs). Ils sont aussi accessibles via les outils MCP `comments.create`, `comments.list` et `comments.delete`, ainsi que via `sylvode comments list|create`.

## Flux d'activité

Les modifications sont consignées dans des flux d'activité, consultables par problème, par projet et par espace de travail :

| Endpoint | Portée |
|----------|--------|
| `GET /api/v1/issues/{issue_id}/activities` | Un problème |
| `GET /api/v1/projects/{project_id}/activities` | Un projet |
| `GET /api/v1/workspaces/{workspace_id}/activities` | Un espace de travail |

## Envoi de fichiers

`POST /api/v1/upload` accepte du `multipart/form-data` avec un champ `file`, jusqu'à 50 MB :

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

Ou via MCP, avec le contenu encodé en base64 :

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

Extensions acceptées : `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. Les outils MCP `work_items.create`, `work_items.update` et `comments.create` acceptent un argument `attachments`.

## Recherche

`GET /api/v1/search` recherche dans les problèmes (titre et description), les projets (nom, clé et description) et les commentaires, par correspondance de sous-chaîne insensible à la casse :

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` vaut `issue`, `project` ou `comment` (les trois s'il est omis), et `limit` vaut 50 par défaut, avec un maximum de 100. L'outil MCP `search.all` et `sylvode search <QUERY>` utilisent la même recherche ; `work_items.search` recherche des éléments de travail dans tous les projets accessibles à l'appelant.

## Outils MCP

| Outil | Paramètres requis | Description |
|-------|-------------------|-------------|
| `work_items.list` | `project_id` | Lister les problèmes d'un projet, avec filtres et pagination |
| `work_items.get` | `work_item_id` | Obtenir un problème par UUID |
| `work_items.get_by_identifier` | `identifier` | Obtenir un problème par identifiant (par exemple `API-42`) |
| `work_items.create` | `project_id`, `title` | Créer un problème |
| `work_items.update` | `work_item_id` | Mettre à jour un problème |
| `work_items.delete` | `work_item_id` | Supprimer un problème |
| `work_items.search` | `query` | Rechercher des problèmes |
| `comments.create` | `work_item_id`, `content` | Ajouter un commentaire |
| `comments.list` | `work_item_id` | Lister les commentaires |
| `comments.delete` | `comment_id` | Supprimer un commentaire |
| `files.upload` | `filename`, `content_base64` | Envoyer un fichier |

## Étapes suivantes

- [États du workflow](./workflow) -- Le cycle de vie d'un problème
- [Planification des sprints](./sprints) -- Organiser les problèmes en sprints
- [Étiquettes](./labels) -- Catégoriser les problèmes
