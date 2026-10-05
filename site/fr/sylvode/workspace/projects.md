---
title: Gestion des projets
description: Les projets organisent les problèmes, sprints, formulaires et la gouvernance au sein d'un espace de travail. Apprenez à créer et gérer des projets dans Sylvode.
---

# Gestion des projets

Un **projet** se trouve dans un espace de travail et contient des problèmes, des sprints, des formulaires, des ressources et des propositions de gouvernance. Chaque projet a une **clé** (par exemple `API`, `FRONT`, `OPS2`) qui préfixe les identifiants de ses problèmes.

## Créer un projet

Dans votre espace de travail, ouvrez **Projects** et créez un projet :

| Champ | Requis | Description | Exemple |
|-------|--------|-------------|---------|
| Nom | Oui | Nom d'affichage | « Backend API » |
| Clé | Oui | Lettres majuscules et chiffres uniquement | « API » |
| Type de projet | Non | Type de scénario, par exemple `code_project` | `code_project` |
| Description | Non | Résumé du projet | « API REST et logique métier » |

Les identifiants de problèmes combinent la clé et un numéro de séquence propre au projet : `API-1`, `API-2`, etc.

Un projet peut aussi être créé à partir d'un modèle de scénario (`scenario_template_key`), qui installe son workflow, ses formulaires et ses ressources ; `GET /api/v1/scenario-templates` en donne la liste.

## Vues du projet

L'interface web propose ces vues pour chaque projet :

- **Issues** -- vue en liste avec filtres et recherche.
- **Board** -- vue kanban avec une colonne par état du workflow.
- **Cycles** -- planification des sprints. Voir [Sprints](../issues/sprints).
- **Forms** -- les formulaires métier universels et leurs enregistrements.

## Référence API

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| Méthode | Point de terminaison | Description |
|---------|----------------------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Créer un projet (`key`, `name` ; facultatifs : `description`, `type_key`, `type_settings`, `scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Lister les projets |
| GET | `/api/v1/projects/{id}` | Obtenir un projet |
| PUT | `/api/v1/projects/{id}` | Modifier un projet |
| DELETE | `/api/v1/projects/{id}` | Supprimer un projet |
| GET | `/api/v1/export/project/{id}` | Exporter un projet |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Importer un projet |

## Outils MCP

| Outil | Paramètres requis | Description |
|-------|-------------------|-------------|
| `projects.list` | -- | Lister les projets de l'espace de travail du bot |
| `projects.get` | `project_id` | Obtenir les détails d'un projet |
| `projects.create` | `key`, `name` | Créer un projet |
| `projects.update` | `project_id` | Modifier le nom, la clé, la description ou le type |
| `projects.delete` | `project_id` | Supprimer un projet |

La CLI `sylvode` propose `projects list`, `projects get <ID>` et `projects create --key <KEY> --name <NAME>` ; voir [CLI](../cli/).

## Étapes suivantes

- [Problèmes](../issues/) -- Créer et gérer des problèmes dans les projets
- [Membres](./members) -- Rôles de l'espace de travail
