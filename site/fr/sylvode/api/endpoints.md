---
title: Référence des points de terminaison API
description: "Référence des principaux points de terminaison de l'API REST Sylvode sous /api/v1 -- authentification, espaces de travail, membres, jetons bot, projets, problèmes, commentaires, étiquettes, sprints, workflows, gouvernance, IA, téléversements, webhooks, recherche et administration."
---

# Référence des points de terminaison API

Cette page liste les points de terminaison des modules principaux. Tous les chemins se trouvent sous `/api/v1` sauf indication contraire, et tous exigent une authentification sauf mention explicite. Les formulaires, Flow, les plugins, les types de projet et les modèles de scénario disposent d'autres points de terminaison qui ne sont pas listés ici ; `apps/api/src/main.rs` enregistre toutes les routes.

Les paramètres de chemin sont notés `{name}`.

## Authentification

| Méthode | Point de terminaison | Description | Auth |
|---------|---------------------|-------------|------|
| POST | `/api/v1/auth/register` | Créer un compte ; ouvert uniquement tant qu'aucun utilisateur n'existe | Jeton admin après le premier compte |
| POST | `/api/v1/auth/login` | Se connecter et recevoir les jetons | Non |
| POST | `/api/v1/auth/refresh` | Rafraîchir la paire de jetons | Non (jeton de rafraîchissement) |
| POST | `/api/v1/auth/logout` | Se déconnecter | -- |
| GET | `/api/v1/auth/me` | Utilisateur actuel | Oui |
| PUT | `/api/v1/auth/me/profile` | Modifier le profil | Oui |
| PUT | `/api/v1/auth/me/password` | Changer le mot de passe | Oui |
| GET, PUT | `/api/v1/auth/me/preferences` | Préférences de notification | Oui |

## Espaces de travail

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/workspaces` | Lister les espaces de travail de l'utilisateur |
| POST | `/api/v1/workspaces` | Créer un espace de travail (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | Obtenir un espace de travail |
| PUT | `/api/v1/workspaces/{id}` | Modifier un espace de travail |
| DELETE | `/api/v1/workspaces/{id}` | Supprimer un espace de travail |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | Flux d'activité de l'espace de travail |

## Membres de l'espace de travail

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Lister les membres |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Ajouter un membre (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Changer le rôle d'un membre |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Retirer un membre |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Rechercher des utilisateurs à ajouter |

## Jetons bot

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Lister les jetons bot |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Créer un jeton bot |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Révoquer un jeton bot |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Journal des opérations des bots |

## Projets

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Lister les projets |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Créer un projet |
| GET | `/api/v1/projects/{id}` | Obtenir un projet |
| PUT | `/api/v1/projects/{id}` | Modifier un projet |
| DELETE | `/api/v1/projects/{id}` | Supprimer un projet |
| GET | `/api/v1/projects/{project_id}/activities` | Flux d'activité du projet |
| GET | `/api/v1/projects/{project_id}/board` | Données du tableau kanban |
| GET | `/api/v1/export/project/{id}` | Exporter un projet |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Importer un projet |

## Problèmes (éléments de travail)

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | Lister les problèmes (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | Créer un problème |
| GET | `/api/v1/issues/{id}` | Obtenir un problème par UUID |
| GET | `/api/v1/issues/by-identifier/{identifier}` | Obtenir un problème par identifiant, par exemple `API-42` |
| PUT | `/api/v1/issues/{id}` | Modifier un problème |
| DELETE | `/api/v1/issues/{id}` | Supprimer un problème |
| GET | `/api/v1/issues/{issue_id}/activities` | Flux d'activité du problème |
| GET | `/api/v1/my/issues` | Problèmes de l'utilisateur actuel |

### Champs du problème (création/modification)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## Commentaires

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | Lister les commentaires d'un problème |
| POST | `/api/v1/issues/{issue_id}/comments` | Créer un commentaire (`content`, `mentions` optionnel) |
| PUT | `/api/v1/comments/{id}` | Modifier un commentaire |
| DELETE | `/api/v1/comments/{id}` | Supprimer un commentaire |

## Étiquettes

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Lister les étiquettes de l'espace de travail |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Créer une étiquette |
| GET | `/api/v1/projects/{project_id}/labels` | Étiquettes disponibles pour un projet |
| PUT | `/api/v1/labels/{id}` | Modifier une étiquette |
| DELETE | `/api/v1/labels/{id}` | Supprimer une étiquette |
| GET | `/api/v1/issues/{issue_id}/labels` | Lister les étiquettes d'un problème |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Ajouter une étiquette à un problème |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Ajouter plusieurs étiquettes (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Retirer une étiquette d'un problème |

## Sprints

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | Lister les sprints |
| POST | `/api/v1/projects/{project_id}/sprints` | Créer un sprint |
| PUT | `/api/v1/sprints/{id}` | Modifier un sprint |
| DELETE | `/api/v1/sprints/{id}` | Supprimer un sprint |

## Workflows

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | Lister ou créer des workflows |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | Lire, modifier ou supprimer un workflow |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | Lister ou ajouter des états |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Réordonner les états |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | Modifier ou supprimer un état |
| PUT | `/api/v1/projects/{project_id}/workflow` | Affecter un workflow à un projet |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Workflow effectif du projet |

## Propositions

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/proposals` | Lister les propositions (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | Créer une proposition |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | Lire, modifier ou supprimer une proposition (modification et suppression uniquement en `draft`) |
| POST | `/api/v1/proposals/{id}/submit` | Soumettre un brouillon (auteur) |
| POST | `/api/v1/proposals/{id}/start-voting` | Ouvrir le vote (auteur) |
| POST | `/api/v1/proposals/{id}/archive` | Archiver (auteur ou admin) |
| GET, POST | `/api/v1/proposals/{id}/votes` | Lister les votes ou voter (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | Retirer votre vote |
| GET, POST | `/api/v1/proposals/{id}/comments` | Lister ou ajouter des commentaires sur la proposition |
| GET, POST | `/api/v1/proposals/{id}/issues` | Lister ou lier des problèmes |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | Délier un problème |
| GET | `/api/v1/proposals/{id}/decision` | Décision de la proposition |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | Chronologie et chaîne |

## Veto

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | Lire, exercer ou retirer un veto |
| POST | `/api/v1/proposals/{id}/veto/escalation` | Escalader un veto (auteur de la proposition) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | Voter sur une escalade (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | Lister, accorder ou révoquer des détenteurs de veto |

## Gouvernance et décisions

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET, PUT | `/api/v1/governance/config` | Configuration de gouvernance par projet (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | Journaux d'audit de gouvernance |
| GET | `/api/v1/decisions` | Lister les décisions |
| GET | `/api/v1/decisions/{id}` | Obtenir une décision |
| GET | `/api/v1/decisions/analytics` | Analyse des décisions |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | Revue d'impact d'une proposition |
| GET | `/api/v1/impact-reviews` | Lister les revues d'impact |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | Modèles de proposition |

## Scores de confiance

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/trust-scores` | Lister les scores de confiance |
| GET | `/api/v1/trust-scores/{user_id}` | Scores de confiance d'un utilisateur |
| GET | `/api/v1/trust-scores/{user_id}/history` | Historique des scores d'un utilisateur |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | Score d'un utilisateur dans un domaine |
| GET, POST | `/api/v1/trust-scores/appeals` | Lister ou déposer des appels (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | Lire, examiner ou supprimer un appel |

## Participants et tâches IA

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | Lister ou enregistrer des participants IA |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | Lire, modifier ou retirer un participant IA |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | Statistiques d'un participant IA |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | Lister ou créer des tâches IA |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | Signaler l'avancement d'une tâche |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | Terminer une tâche |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | Marquer une tâche en échec |

## Téléversement de fichiers

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| POST | `/api/v1/upload` | Téléverser un fichier (`multipart/form-data`, champ `file`, 50 MB au maximum) |
| GET | `/api/v1/uploads/{file_name}` | Télécharger un fichier téléversé |

Extensions acceptées : `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## Webhooks

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | Lister les webhooks |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | Créer un webhook (`url`, `events` ; optionnels : `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Obtenir un webhook |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Modifier un webhook |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Supprimer un webhook |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | Historique des livraisons |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | Détail d'une livraison |

`events` accepte exactement ces 14 noms : `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. Consultez [Webhooks de l'espace de travail](../workspace/#webhooks).

## Notifications

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/notifications` | Lister les notifications |
| GET | `/api/v1/notifications/unread-count` | Nombre de notifications non lues |
| PATCH ou PUT | `/api/v1/notifications/{id}/read` | Marquer une notification comme lue |
| PATCH ou PUT | `/api/v1/notifications/read-all` | Tout marquer comme lu |
| DELETE | `/api/v1/notifications/{id}` | Supprimer une notification |

## Recherche

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET | `/api/v1/search?q=<query>` | Recherche par sous-chaîne dans les problèmes, projets et commentaires (`type`, `limit`) |

## Admin

| Méthode | Point de terminaison | Description |
|---------|---------------------|-------------|
| GET, POST | `/api/v1/admin/users` | Lister ou créer des utilisateurs (administrateur système) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | Lire, modifier ou supprimer un utilisateur (administrateur système) |
| PATCH | `/api/v1/admin/users/{id}/status` | Activer ou désactiver un utilisateur |
| PUT | `/api/v1/admin/users/{id}/password` | Réinitialiser le mot de passe d'un utilisateur |
| GET | `/api/v1/admin/stats` | Statistiques du système |

## Santé

Ces deux chemins se trouvent en dehors de `/api/v1`.

| Méthode | Point de terminaison | Description | Auth |
|---------|---------------------|-------------|------|
| GET | `/health` | Vivacité (liveness) | Non |
| GET | `/ready` | Disponibilité (readiness), y compris un ping de la base de données | Non |

## Étapes suivantes

- [Authentification](./authentication) -- Jetons
- [Vue d'ensemble de l'API](./index) -- Format de réponse et conventions
- [Serveur MCP](../mcp-server/) -- Interface adaptée à l'IA
