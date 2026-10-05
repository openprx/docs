---
title: Gestion des sprints
description: "Planifiez et suivez le travail en itérations à durée fixe avec les sprints Sylvode. Créez des sprints, assignez-leur des problèmes et faites-les passer d'un statut à l'autre."
---

# Gestion des sprints

Les sprints sont des itérations à durée fixe qui servent à organiser et à suivre le travail. Chaque sprint appartient à un projet et possède un nom, des dates facultatives et un statut. Dans l'interface web, les sprints se gèrent dans la vue **Cycles** du projet.

## Créer un sprint

### Via l'API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### Via MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## Champs d'un sprint

| Champ | Nom dans l'API | Requis | Description |
|-------|----------------|--------|-------------|
| Nom | `name` | Oui | Nom du sprint (par exemple « Sprint 1 ») |
| Description | `description` | Non | Objectif ou notes du sprint |
| Date de début | `start_date` | Non | Date de début du sprint |
| Date de fin | `end_date` | Non | Date de fin du sprint |
| Statut | `status` | Non | `planned` (par défaut), `active`, `completed` ou `cancelled` |

Le statut est défini explicitement lors de la création ou de la mise à jour d'un sprint. Passer le statut d'un sprint à `active` émet l'événement webhook `sprint.started`, et le passer à `completed` émet `sprint.completed`.

## Assigner des problèmes aux sprints

Définissez le `sprint_id` du problème :

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

Les outils MCP `work_items.create` et `work_items.update` acceptent également `sprint_id`.

## Endpoints des sprints

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | Créer un sprint |
| GET | `/api/v1/projects/{project_id}/sprints` | Lister les sprints du projet |
| PUT | `/api/v1/sprints/{id}` | Mettre à jour un sprint, y compris son statut |
| DELETE | `/api/v1/sprints/{id}` | Supprimer un sprint |

## Workflow de planification des sprints

Un cycle typique :

1. **Créez le sprint** avec ses dates de début et de fin ; il démarre à l'état `planned`.
2. **Passez en revue le backlog** et définissez `sprint_id` sur les problèmes à inclure.
3. **Fixez les priorités et les responsables** des problèmes du sprint.
4. **Démarrez le sprint** en passant son statut à `active`.
5. **Suivez l'avancement** sur le tableau.
6. **Terminez le sprint** en passant son statut à `completed`.

## Outils MCP

| Outil | Paramètres requis | Description |
|-------|-------------------|-------------|
| `sprints.list` | `project_id` | Lister les sprints d'un projet |
| `sprints.create` | `project_id`, `name` | Créer un sprint ; `description`, `start_date`, `end_date`, `status` facultatifs |
| `sprints.update` | `sprint_id` | Modifier le nom, les dates ou le statut |
| `sprints.delete` | `sprint_id` | Supprimer un sprint |

La CLI propose `sylvode sprints list --project <PROJECT>`.

## Étapes suivantes

- [États du workflow](./workflow) -- États des problèmes
- [Étiquettes](./labels) -- Catégoriser les problèmes
- [Vue d'ensemble des problèmes](./index) -- Champs d'un problème
