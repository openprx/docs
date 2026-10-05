---
title: Authentification
description: "Sylvode utilise des jetons JWT d'accès et de rafraîchissement pour les utilisateurs, et des jetons bot d'espace de travail pour les assistants IA, le serveur MCP et la CLI. Enregistrement, connexion, rafraîchissement, déconnexion et jetons bot."
---

# Authentification

Sylvode utilise des **jetons JWT d'accès et de rafraîchissement** pour les utilisateurs et des **jetons bot** pour les assistants IA, le serveur MCP, la CLI `sylvode` et les autres outils d'automatisation.

## Authentification utilisateur (JWT)

### S'enregistrer

`POST /api/v1/auth/register` attend `email`, `name` et `password` (au moins 8 caractères) :

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

Réponse :

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

La réponse dépose également les jetons d'accès et de rafraîchissement sous forme de cookies.

::: tip Qui peut s'enregistrer
Tant que la base de données ne contient aucun utilisateur, l'enregistrement est ouvert et le nouveau compte reçoit le rôle système `admin`. Ensuite, la requête doit porter le jeton d'accès d'un administrateur système, et le nouveau compte reçoit le rôle `user`. L'interface web n'a pas de page d'inscription ; les administrateurs créent les comptes sous **Admin → Users**.
:::

### Connexion

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

La réponse a la même forme que celle de l'enregistrement : `user` avec son `role`, et `tokens`. Les utilisateurs bot ne peuvent pas se connecter.

### Utiliser le jeton d'accès

Envoyez le jeton d'accès dans l'en-tête `Authorization` :

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### Rafraîchissement de jeton

Quand le jeton d'accès expire, utilisez le jeton de rafraîchissement pour obtenir une nouvelle paire. Le jeton de rafraîchissement peut être envoyé dans le corps de la requête ou, depuis un navigateur, via le cookie `refresh_token` :

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### Utilisateur actuel

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

Retourne l'utilisateur actuel, y compris son `role` (`admin` ou `user`).

## Configuration des jetons

La signature et la durée de vie des jetons se règlent dans la section `[auth]` du fichier de configuration, et non via des variables d'environnement :

| Clé | Défaut | Description |
|-----|--------|-------------|
| `jwt_secret` | aucun ; **obligatoire** | Signe chaque jeton d'accès et de rafraîchissement. Au moins 16 caractères ; 64 caractères hexadécimaux recommandés |
| `access_ttl_seconds` | `1296000` (15 jours) | Durée de vie du jeton d'accès |
| `refresh_ttl_seconds` | `1728000` (20 jours) | Durée de vie du jeton de rafraîchissement |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger Sécurité en production
Générez `jwt_secret` avec `openssl rand -hex 32` et gardez-le secret. Le changer invalide tous les jetons émis. Les valeurs fictives sont rejetées au démarrage.
:::

## Authentification par jeton bot

Les jetons bot authentifient les assistants IA et les outils automatisés. Ils appartiennent à un seul espace de travail et utilisent le préfixe `opr_`.

### Créer des jetons bot

Les propriétaires et administrateurs de l'espace de travail créent des jetons bot dans l'interface web (**Workspace → Members**) ou via l'API :

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

La réponse contient le `token` brut, une seule fois.

### Utiliser les jetons bot

Les jetons bot s'envoient comme les jetons d'accès :

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### Propriétés des jetons bot

| Propriété | Description |
|-----------|-------------|
| Préfixe | `opr_` |
| Portée | Un espace de travail |
| Permissions | `read` (méthodes HTTP sûres ; valeur par défaut), `write` (ajoute les méthodes non sûres), `admin` (compte aussi comme administrateur de l'espace de travail) |
| Surface de transport | `rest` (défaut), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` ou `cli_tools_call` ; le jeton est refusé sur tout autre transport |
| Expiration | `expires_at` optionnel |
| Identité | Crée un utilisateur bot ; les actions sont enregistrées au nom de ce bot |

Les jetons créés dans l'interface web utilisent la surface `rest`. Pour le serveur MCP et la CLI, consultez [Jetons bot](../workspace/members#bot-tokens).

## Résumé des points de terminaison d'authentification

| Point de terminaison | Méthode | Description |
|---------------------|---------|-------------|
| `/api/v1/auth/register` | POST | Créer un compte ; ouvert tant qu'aucun utilisateur n'existe, exige ensuite le jeton d'un administrateur système |
| `/api/v1/auth/login` | POST | Se connecter et obtenir des jetons |
| `/api/v1/auth/refresh` | POST | Rafraîchir la paire de jetons |
| `/api/v1/auth/logout` | POST | Se déconnecter |
| `/api/v1/auth/me` | GET | Utilisateur actuel |
| `/api/v1/auth/me/profile` | PUT | Modifier le nom, l'e-mail et l'avatar |
| `/api/v1/auth/me/password` | PUT | Changer le mot de passe |
| `/api/v1/auth/me/preferences` | GET, PUT | Préférences de notification |

## Étapes suivantes

- [Référence des points de terminaison](./endpoints) -- Liste des points de terminaison
- [Serveur MCP](../mcp-server/) -- Jetons bot avec MCP
- [Membres & Permissions](../workspace/members) -- Rôles
