---
title: Vue d'ensemble de l'API REST
description: "Sylvode expose une API REST sous /api/v1 pour les espaces de travail, projets, problèmes, la gouvernance, les formulaires, Flow et plus encore. Enveloppe de réponse, codes d'erreur, pagination et vérifications de santé."
---

# Vue d'ensemble de l'API REST

Sylvode fournit une API REST construite avec **Rust** et **Axum**. Toutes les routes se trouvent sous `/api/v1`, à l'exception de `/health` et `/ready`, qui ne sont pas versionnées. Les requêtes et les réponses sont en JSON, et les requêtes s'authentifient avec un jeton d'accès JWT ou un jeton bot d'espace de travail.

## URL de base

```
http://localhost:8081/api/v1
```

`8081` est le port de l'API publié par la stack compose fournie, ainsi que le port d'écoute par défaut de l'API elle-même. Le nginx du frontend redirige `/api` vers l'API ; derrière le frontend, la même API est donc accessible à `http://localhost:3000/api/v1`. Les déploiements de production l'exposent généralement via l'URL du frontend.

## Format de réponse

Les réponses utilisent une enveloppe JSON unique.

### Succès

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### Erreur

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning Statut HTTP
Les erreurs sont signalées dans l'enveloppe. Le statut HTTP d'une réponse de l'API est `200` aussi bien en cas de succès que d'erreur : vérifiez donc `code` plutôt que le statut HTTP.
:::

Codes d'erreur de l'enveloppe :

| Code | Signification |
|------|--------------|
| 400 | Requête invalide (erreur de validation) |
| 401 | Non autorisé (jeton manquant ou invalide) |
| 403 | Interdit (permissions insuffisantes) |
| 404 | Non trouvé |
| 409 | Conflit (par exemple, une adresse e-mail déjà enregistrée) |
| 500 | Erreur interne ou de base de données |

Flow et les autres points de terminaison plus récents ajoutent à l'enveloppe d'erreur une chaîne stable `error_code` et, le cas échéant, un objet `details`.

## Catégories de l'API

Tous les chemins sont relatifs à `/api/v1` :

| Catégorie | Chemins | Description |
|-----------|---------|-------------|
| [Authentification](./authentication) | `/auth/*` | Enregistrement, connexion, rafraîchissement, déconnexion, utilisateur actuel |
| Admin | `/admin/*` | Gestion des utilisateurs et statistiques (administrateurs système) |
| Espaces de travail et membres | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | Espaces de travail, membres, recherche d'utilisateurs |
| Jetons bot | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | Gestion des jetons bot et journal des opérations |
| Projets | `/workspaces/{id}/projects`, `/projects/{id}` | CRUD des projets, ressources, contexte, plugins |
| Problèmes | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | CRUD des problèmes, commentaires, étiquettes, activités |
| Tableau | `/projects/{id}/board` | Données du tableau kanban |
| Workflows | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | Workflows personnalisés |
| Sprints | `/projects/{id}/sprints`, `/sprints/{id}` | CRUD des sprints |
| Étiquettes | `/workspaces/{id}/labels`, `/labels/{id}` | CRUD des étiquettes |
| Recherche | `/search` | Recherche par sous-chaîne dans les problèmes, projets et commentaires |
| Gouvernance | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | Centre de gouvernance |
| IA | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | Participants IA, tâches et rappels |
| Formulaires | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | Formulaires universels |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Objets Flow et collaboration |
| Fichiers | `/upload`, `/uploads/*` | Téléversement et téléchargement de fichiers |
| Webhooks | `/workspaces/{id}/webhooks/*` | CRUD des webhooks et historique des livraisons |
| Notifications | `/notifications/*` | Notifications dans l'application |

Consultez la [Référence des points de terminaison](./endpoints) pour les points de terminaison des modules principaux.

## Type de contenu

Les requêtes `POST`, `PUT` et `PATCH` envoient `Content-Type: application/json`, sauf les téléversements de fichiers, qui utilisent `multipart/form-data`.

## Pagination

Les points de terminaison de liste paginés acceptent `page` et `per_page` :

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

Pour les problèmes, `per_page` vaut 15 par défaut et est plafonné à 100.

## Recherche

Le point de terminaison de recherche trouve les problèmes, projets et commentaires par correspondance de sous-chaîne insensible à la casse :

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## Vérifications de santé

Deux points de terminaison ne nécessitent aucune authentification :

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## Étapes suivantes

- [Authentification](./authentication) -- Authentification JWT et jetons bot
- [Référence des points de terminaison](./endpoints) -- Liste des points de terminaison
- [Serveur MCP](../mcp-server/) -- Interface adaptée à l'IA avec 140 outils
