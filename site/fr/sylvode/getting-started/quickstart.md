---
title: Démarrage rapide
description: Démarrer Sylvode, créer le premier administrateur, puis votre premier espace de travail, projet et problèmes.
---

# Démarrage rapide

Ce guide vous accompagne dans le démarrage de Sylvode et la création de votre premier espace de travail, projet et problèmes. Il suppose que vous avez effectué l'[installation](./installation) avec Docker Compose, de sorte que l'API est publiée sur `http://localhost:8081` et l'interface web sur `http://localhost:3000`.

## Étape 1 : Démarrer Sylvode

Depuis le répertoire du dépôt :

```bash
bash scripts/start.sh
```

Le script attend que l'API, le serveur MCP et le frontend répondent, puis affiche les URL des services et la sortie de `docker compose ps`. Vous pouvez revérifier les services à tout moment :

```bash
docker compose ps
```

## Étape 2 : Créer le premier administrateur

L'interface web dispose d'une page de connexion mais pas de page d'inscription. Tant que la base de données ne contient aucun utilisateur, `POST /api/v1/auth/register` crée le premier compte sans authentification et lui attribue le rôle système `admin` :

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`, `name` et `password` sont obligatoires, et le mot de passe doit comporter au moins 8 caractères.

::: warning Seul le premier compte est ouvert
Dès qu'un utilisateur existe, le même point de terminaison exige le jeton bearer d'un administrateur système et crée des comptes `user` ordinaires. Créez le premier compte avant que l'API ne soit accessible à qui que ce soit d'autre. Les administrateurs créent les comptes suivants dans l'interface web, sous **Admin → Users**.
:::

Pour disposer plutôt d'une démo pré-remplie, `scripts/bootstrap-restaurant-demo.sh` crée un compte de démonstration, un espace de travail, un projet `restaurant_ordering_default` avec des enregistrements d'exemple, et un jeton bot d'espace de travail. Il refuse les URL d'API non locales sauf si `OPENPR_DEMO_ALLOW_REMOTE=1` est défini.

## Étape 3 : Se connecter et créer un espace de travail

Ouvrez `http://localhost:3000`, connectez-vous avec le compte de l'étape 2 et créez un espace de travail :

1. Ouvrez **Workspace** et choisissez de créer un espace de travail.
2. Saisissez un nom. Le slug est généré à partir du nom et peut être modifié.
3. Confirmez.

Un espace de travail est le conteneur de niveau supérieur pour les projets, les membres, les étiquettes et les jetons bot. L'utilisateur qui le crée en devient le **propriétaire**.

## Étape 4 : Créer un projet

Dans l'espace de travail, créez un projet :

1. Saisissez un nom et une clé de projet (par exemple `API`). La clé ne peut contenir que des lettres majuscules et des chiffres.
2. Choisissez un type de projet.
3. Confirmez.

Les identifiants de problèmes combinent la clé du projet et un numéro de séquence propre au projet, par exemple `API-1`, `API-2`.

## Étape 5 : Créer des problèmes

Ouvrez le projet et créez un problème avec un titre et, en option, une description, un état, une priorité, un responsable et une date d'échéance. Les problèmes peuvent aussi être créés via l'API REST :

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "title": "Set up CI pipeline",
    "state": "todo",
    "priority": "high"
  }'
```

L'`access_token` est renvoyé par `POST /api/v1/auth/login` (voir [Authentification](../api/authentication)). Si `state` est omis, l'état par défaut du projet est utilisé ; si `priority` est omis, la priorité vaut `medium`.

## Étape 6 : Utiliser le tableau kanban

Ouvrez la vue **Board** du projet. Les problèmes sont répartis en une colonne par état du workflow. Avec le workflow intégré, ce sont :

| Colonne | État |
|--------|-------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

Les projets peuvent utiliser un workflow personnalisé à la place ; voir [États du workflow](../issues/workflow).

## Étape 7 : Ajouter des membres de l'équipe

Les membres sont des comptes utilisateur existants. Ouvrez **Workspace → Members**, recherchez un utilisateur, choisissez un rôle et ajoutez-le.

| Rôle | Mode d'attribution |
|------|--------------|
| `owner` | Le créateur de l'espace de travail. Le rôle du propriétaire ne peut pas être modifié. |
| `admin` | Choisi lors de l'ajout ou de la modification d'un membre. Les admins gèrent les membres et les paramètres de l'espace de travail. |
| `member` | Choisi lors de l'ajout ou de la modification d'un membre. |

Voir [Membres et permissions](../workspace/members) pour les règles exactes.

## Étape 8 : Connecter un assistant IA (optionnel)

1. Créez un jeton bot pour le transport MCP stdio. Un jeton bot est lié au transport par lequel il est utilisé, et les jetons créés dans l'interface web sont destinés à un usage REST direct ; créez donc celui-ci avec l'API, en tant que propriétaire ou admin de l'espace de travail :

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   La réponse contient le `token` brut une seule fois ; copiez-le.
2. Placez le jeton et l'ID de l'espace de travail dans la section `[mcp]` d'un fichier de configuration Sylvode :

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. Pointez votre client MCP vers le binaire `mcp-server` avec ce fichier. Pour Claude Desktop :

   ```json
   {
     "mcpServers": {
       "sylvode": {
         "command": "/path/to/mcp-server",
         "args": ["serve", "--config", "/absolute/path/to/config/sylvode.toml"]
       }
     }
   }
   ```

Le binaire `mcp-server` ne lit aucune variable d'environnement, il n'y a donc pas de bloc `env` ; utilisez un chemin absolu, car c'est le client qui décide du répertoire de travail. L'assistant peut alors lister les projets, créer des problèmes, gérer les sprints et appeler les autres outils MCP. Voir [Serveur MCP](../mcp-server/) pour les transports HTTP et SSE.

## Et ensuite ?

- [Gestion des espaces de travail](../workspace/) -- Espaces de travail, projets et membres
- [Problèmes et workflow](../issues/) -- Champs et états des problèmes
- [Planification de sprints](../issues/sprints) -- Sprints
- [Centre de gouvernance](../governance/) -- Propositions, vote et scores de confiance
- [Référence API](../api/) -- API REST
- [Serveur MCP](../mcp-server/) -- Transports et outils MCP
- [CLI](../cli/) -- L'outil en ligne de commande `sylvode`
