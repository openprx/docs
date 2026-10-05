---
title: Étiquettes
description: "Organisez et catégorisez les problèmes avec des étiquettes colorées dans Sylvode. Les étiquettes appartiennent à un espace de travail et peuvent être utilisées sur les problèmes de tous ses projets."
---

# Étiquettes

Les étiquettes servent à catégoriser et à filtrer les problèmes. Chaque étiquette a un nom, une couleur et une description facultative. Les étiquettes appartiennent à un **espace de travail** : tous les projets de l'espace de travail peuvent les utiliser, et la liste des étiquettes d'un projet renvoie celles de son espace de travail.

## Créer des étiquettes

### Via l'API

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name` est requis ; `color` et `description` sont facultatifs.

### Via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## Exemples de schémas d'étiquettes

Il s'agit de suggestions ; Sylvode ne crée aucune étiquette à votre place.

### Par type

| Étiquette | Couleur | Description |
|-----------|---------|-------------|
| `bug` | `#ef4444` (rouge) | Quelque chose est cassé |
| `feature` | `#3b82f6` (bleu) | Demande de nouvelle fonctionnalité |
| `enhancement` | `#8b5cf6` (violet) | Amélioration d'une fonctionnalité existante |
| `documentation` | `#06b6d4` (cyan) | Mises à jour de la documentation |
| `refactor` | `#f59e0b` (ambre) | Refactorisation du code |

### Par priorité

| Étiquette | Couleur | Description |
|-----------|---------|-------------|
| `P0-critical` | `#dc2626` (rouge) | Production à l'arrêt |
| `P1-high` | `#ea580c` (orange) | Fonctionnalité majeure cassée |
| `P2-medium` | `#eab308` (jaune) | Problème non critique |
| `P3-low` | `#22c55e` (vert) | Souhaitable |

## Ajouter des étiquettes aux problèmes

### Via l'API

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### Via MCP

| Outil | Paramètres requis | Description |
|-------|-------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | Ajouter une étiquette |
| `work_items.add_labels` | `work_item_id`, `label_ids` | Ajouter plusieurs étiquettes |
| `work_items.remove_label` | `work_item_id`, `label_id` | Retirer une étiquette |
| `work_items.list_labels` | `work_item_id` | Lister les étiquettes d'un problème |

## Endpoints des étiquettes

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Créer une étiquette |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Lister les étiquettes de l'espace de travail |
| GET | `/api/v1/projects/{project_id}/labels` | Lister les étiquettes disponibles pour un projet |
| PUT | `/api/v1/labels/{id}` | Mettre à jour une étiquette |
| DELETE | `/api/v1/labels/{id}` | Supprimer une étiquette |
| GET | `/api/v1/issues/{issue_id}/labels` | Lister les étiquettes d'un problème |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Ajouter une étiquette à un problème |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Ajouter plusieurs étiquettes (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Retirer une étiquette d'un problème |

## Outils MCP de gestion des étiquettes

| Outil | Paramètres requis | Description |
|-------|-------------------|-------------|
| `labels.list` | -- | Lister les étiquettes de l'espace de travail |
| `labels.list_by_project` | `project_id` | Lister les étiquettes disponibles pour un projet |
| `labels.create` | `name` | Créer une étiquette ; `color` est facultatif |
| `labels.update` | `label_id` | Modifier le nom, la couleur ou la description |
| `labels.delete` | `label_id` | Supprimer une étiquette |

La CLI propose `sylvode labels list [--project <PROJECT>]`.

## Étapes suivantes

- [Vue d'ensemble des problèmes](./index) -- Champs d'un problème
- [États du workflow](./workflow) -- Cycle de vie d'un problème
- [Planification des sprints](./sprints) -- Organiser les problèmes étiquetés en sprints
