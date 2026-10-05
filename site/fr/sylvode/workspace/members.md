---
title: Membres & Permissions
description: Gérer les membres, les rôles et les jetons bot d'un espace de travail dans Sylvode. Rôles d'espace de travail owner, admin et member ; jetons bot avec les permissions read, write et admin, liés à un seul transport.
---

# Membres & Permissions

Sylvode comporte deux niveaux de rôles :

- Les **rôles système**, portés par le compte utilisateur : `admin` ou `user`. Le premier compte créé devient `admin` ; les administrateurs système gèrent les comptes utilisateur sous **Admin → Users**.
- Les **rôles d'espace de travail**, portés par chaque adhésion : `owner`, `admin` ou `member`.

## Rôles d'espace de travail

| Rôle | Comment il est attribué | Ce qu'il permet |
|------|-------------------------|-----------------|
| **owner** | L'utilisateur qui a créé l'espace de travail | Tout ce que peut faire un admin, plus attribuer ou modifier les rôles `admin`. Le rôle du propriétaire ne peut pas être modifié et le propriétaire ne peut pas être retiré. |
| **admin** | Choisi lors de l'ajout ou de la modification d'un membre | Ajouter et retirer des membres, modifier les rôles `member`, créer et révoquer des jetons bot, mettre à jour les paramètres de l'espace de travail. Un admin ne peut ni attribuer le rôle `admin` ni modifier un autre admin. |
| **member** | Choisi lors de l'ajout ou de la modification d'un membre | Travailler dans les projets de l'espace de travail. Les membres ne peuvent ni ajouter ni retirer de membres. |

## Ajouter des membres

Les membres sont des comptes utilisateur existants ; l'interface web ne propose pas d'invitation par e-mail. Ouvrez **Workspace → Members**, recherchez un utilisateur par nom ou par e-mail, choisissez `admin` ou `member`, puis ajoutez-le. Un utilisateur qui n'a pas encore de compte doit d'abord être créé par un administrateur système sous **Admin → Users**.

## Gérer les membres

Depuis la liste des membres, vous pouvez faire passer le rôle d'un membre de `admin` à `member` et inversement (selon les règles ci-dessus), et retirer un membre.

## Types d'utilisateurs

Les comptes utilisateur ont un type d'entité :

| Type | Description | Créé par |
|------|-------------|----------|
| `human` | Une personne qui se connecte avec un e-mail et un mot de passe | La première inscription, ou un administrateur système |
| `bot` | L'identité derrière un jeton bot | La création d'un jeton bot |

La création d'un jeton bot crée aussi un utilisateur bot portant le nom d'affichage du jeton. Il apparaît dans les fils d'activité et les journaux d'audit, et les utilisateurs bot ne peuvent pas se connecter avec un mot de passe.

## Jetons bot {#bot-tokens}

Les jetons bot permettent aux assistants IA, au serveur MCP, à la CLI `sylvode` et à d'autres outils d'appeler l'API. Chaque jeton :

- porte le préfixe `opr_` et n'est affiché qu'une seule fois, à sa création ;
- appartient à un seul espace de travail ;
- porte des **permissions** : `read` (méthodes HTTP sûres), `write` (ajoute les méthodes non sûres) ou `admin` (compte aussi comme administrateur de l'espace de travail) ; chacune implique les précédentes, et la valeur par défaut est `read` ;
- est lié à une seule **surface de transport** : `rest` (par défaut), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` ou `cli_tools_call`. L'API refuse un jeton présenté via un autre transport que celui pour lequel il a été créé ;
- peut avoir une date d'expiration.

Seuls les owners et admins de l'espace de travail peuvent créer ou révoquer des jetons bot.

### Créer un jeton bot

Dans l'interface web, **Workspace → Members** crée des jetons avec un nom d'affichage et des permissions. Ces jetons utilisent la surface par défaut `rest` : ils servent donc à appeler directement l'API REST.

Pour le serveur MCP ou la CLI, créez le jeton via l'API en choisissant la surface avec laquelle il sera utilisé -- `mcp_stdio` pour un client MCP stdio, `mcp_http` ou `mcp_sse` pour un client d'un serveur MCP partagé, `cli` pour la CLI `sylvode` :

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

La réponse contient le `token` brut une seule fois. Copiez-le immédiatement.

### Utiliser les jetons bot

Un jeton destiné au transport MCP stdio ou à la CLI se place dans la section `[mcp]` du fichier de configuration :

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

Un client d'un serveur MCP partagé en HTTP ou SSE envoie son propre jeton dans `Authorization: Bearer opr_...`. Un jeton `rest` s'utilise directement contre l'API :

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## Référence API

| Méthode | Point de terminaison | Description |
|---------|----------------------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Lister les membres |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Ajouter un membre (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Modifier le rôle d'un membre (`role`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Retirer un membre |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Rechercher des utilisateurs à ajouter (`search`, `limit`) |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Lister les jetons bot |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Créer un jeton bot (`name` ; facultatifs : `permissions`, `transport_surface`, `expires_at`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Révoquer un jeton bot |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Lister les enregistrements d'opérations des bots, limités aux métadonnées |

## Outils MCP

| Outil | Description |
|-------|-------------|
| `members.list` | Lister les membres de l'espace de travail et leurs rôles |
| `bot_operation_logs.list` | Lister les enregistrements d'opérations des bots, limités aux métadonnées |

## Étapes suivantes

- [Gestion des espaces de travail](./index) -- Configuration de l'espace de travail
- [Serveur MCP](../mcp-server/) -- Utiliser les jetons bot avec des assistants IA
