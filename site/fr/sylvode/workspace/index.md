---
title: Gestion des espaces de travail
description: Les espaces de travail sont l'unité organisationnelle de plus haut niveau dans Sylvode. Apprenez à créer, configurer et gérer des espaces de travail.
---

# Gestion des espaces de travail

Un **espace de travail** est l'unité organisationnelle de plus haut niveau dans Sylvode. Chaque espace de travail possède ses propres projets, membres, étiquettes, jetons bot, webhooks et workflows, et un utilisateur peut appartenir à plusieurs espaces de travail.

## Créer un espace de travail

Après connexion, ouvrez **Workspace** et créez un espace de travail avec :

| Champ | Requis | Description |
|-------|--------|-------------|
| Nom | Oui | Nom d'affichage (par exemple « Équipe ingénierie ») |
| Slug | Oui | Identifiant adapté aux URL ; l'interface web le génère à partir du nom |

L'utilisateur qui crée l'espace de travail en devient le **propriétaire** (owner).

## Structure de l'espace de travail

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

Les étiquettes sont créées par espace de travail ; voir [Étiquettes](../issues/labels).

## Pages de l'espace de travail

L'interface web regroupe l'administration de l'espace de travail dans les pages suivantes :

- **Projects** -- les projets de l'espace de travail. Voir [Projets](./projects).
- **Members** -- ajouter des utilisateurs existants, changer les rôles, retirer des membres et gérer les jetons bot. Voir [Membres](./members).
- **Webhooks** -- les points de terminaison de webhooks sortants pour les intégrations externes.
- **Workflows** -- les états de workflow personnalisés. Voir [États du workflow](../issues/workflow).
- **Connections** -- les enregistrements d'opérations des bots de l'espace de travail, limités aux métadonnées.
- **Flow** -- les pages Flow, navigateurs et Collections de l'espace de travail.
- **Settings** -- renommer l'espace de travail (le slug est affiché en lecture seule) ou le supprimer.

## Accès API

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| Méthode | Point de terminaison | Description |
|---------|----------------------|-------------|
| POST | `/api/v1/workspaces` | Créer un espace de travail (`slug`, `name`) |
| GET | `/api/v1/workspaces` | Lister les espaces de travail |
| GET | `/api/v1/workspaces/{id}` | Obtenir un espace de travail |
| PUT | `/api/v1/workspaces/{id}` | Modifier `name` ou `slug` |
| DELETE | `/api/v1/workspaces/{id}` | Supprimer un espace de travail |

## Webhooks {#webhooks}

Les webhooks d'espace de travail livrent des événements à un point de terminaison HTTP, signés en HMAC-SHA256 dans `X-Webhook-Signature: sha256=<hex>`. Ils se gèrent sous `/api/v1/workspaces/{workspace_id}/webhooks`.

Un webhook peut s'abonner exactement à ces 14 événements ; l'API refuse tout autre nom d'événement lors de la création ou de la modification d'un webhook :

| Domaine | Événements |
|---------|------------|
| Problèmes | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| Commentaires | `comment.created`, `comment.updated`, `comment.deleted` |
| Étiquettes | `label.added`, `label.removed` |
| Sprints | `sprint.started`, `sprint.completed` |
| Tâches IA | `ai.task_completed`, `ai.task_failed` |

La page **Webhooks** de l'interface web propose `issue.created`, `issue.updated` et `comment.created` ; utilisez l'API pour vous abonner aux autres. Chaque livraison est envoyée une seule fois et enregistrée avec ses en-têtes de requête, son statut de réponse et son corps ; il n'y a pas de nouvelle tentative automatique. Les enregistrements de livraison sont listés sous `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries`.

Chaque livraison porte les en-têtes `Content-Type: application/json`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`, `X-Webhook-Signature`, `X-Webhook-Event` et `X-Webhook-Delivery`. Les points de terminaison qui se résolvent en adresses privées ou internes sont refusés, sauf s'ils figurent dans [`[outbound]`](../configuration/#outbound-requests). [Sylvode Webhook](/fr/sylvode-webhook/) est un récepteur qui distribue ces livraisons à des agents.

## Accès MCP

Le serveur MCP et la CLI `sylvode` agissent dans l'espace de travail défini par `mcp.workspace_id` dans le fichier de configuration, et un jeton bot ne fonctionne que dans son propre espace de travail. Les outils MCP comme `projects.list` opèrent sur cet espace de travail ; il ne peut pas être choisi appel par appel.

## Étapes suivantes

- [Projets](./projects) -- Créer et gérer des projets dans un espace de travail
- [Membres & Permissions](./members) -- Membres, rôles et jetons bot
