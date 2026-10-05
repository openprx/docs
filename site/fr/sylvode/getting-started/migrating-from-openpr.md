---
title: Migrer depuis OpenPR
description: Sylvode s'appelait auparavant OpenPR. Cette page recense tous les noms renommés, les identifiants qui ne changent pas, la période de dépréciation, les règles de conflit et la procédure de mise à niveau.
---

# Migrer depuis OpenPR

Sylvode s'appelait auparavant **OpenPR**. Le produit, son outil en ligne de commande, ses fichiers de configuration, ses variables compose, ses URI de ressources MCP, ses archives de version, ses en-têtes de protocole et le service webhook associé portent désormais le nom Sylvode. Vos données ne bougent pas : l'API REST, les noms des outils MCP, les objets de base de données et l'ABI des plugins conservent leurs identifiants, et aucun renommage de base de données ni de répertoire de données n'est nécessaire.

## Période de compatibilité

- Chaque ancien nom listé ci-dessous **continue de fonctionner pendant toute la série 1.x** et passe par le même chemin de code que son nouveau nom.
- À partir de la **v1.0**, l'utilisation d'un ancien nom produit un **avertissement de dépréciation** qui indique l'ancien nom, son remplaçant et la version de suppression la plus précoce.
- Les anciens noms ne seront pas supprimés **avant la v2.0**, et uniquement après une décision de suppression distincte et acceptée.

Où l'avertissement apparaît :

| Ancien nom utilisé | Avertissement |
|---|---|
| `mcp-server` appelé avec une sous-commande CLI | Une ligne sur stderr par processus. La sortie standard est inchangée, octet pour octet. |
| `mcp-server serve` | Aucun. Le nom de l'exécutable sous forme de service est un libellé de service stable. |
| `config/openpr.toml` trouvé par la découverte par défaut | Une ligne de journal `warn` au démarrage par processus. Un `--config <ancien chemin>` explicite ne déclenche pas d'avertissement. |
| Variable compose `OPENPR_*` ou `MCP_SERVER_PORT` | `scripts/start.sh` affiche un message sur stderr par variable. |
| URI de ressource MCP `openpr://` | La réponse contient `_meta.deprecation` avec `replaced_by` et `earliest_removal: "2.0"`. Le contenu de la ressource est inchangé et les points de terminaison de liste ne renvoient que des URI `sylvode://`. |

Un avertissement ne modifie jamais un code de sortie, et l'échec de l'affichage d'un avertissement ne fait jamais échouer la commande.

## Ce qui a été renommé

### Points d'entrée du produit

| Ancien nom | Nouveau nom |
|---|---|
| `mcp-server` utilisé comme CLI | `sylvode` |
| `config/openpr.toml`, `config/openpr.compose*.toml` (découverte par défaut) | `config/sylvode.toml`, `config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`, `OPENPR_API_PORT`, `OPENPR_FRONTEND_PORT`, `MCP_SERVER_PORT`, `OPENPR_RUNTIME_BASE`, `OPENPR_FRONTEND_DOCKERFILE`, `OPENPR_WEBHOOK_PORT`, `OPENPR_WEBHOOK_IMAGE`, `OPENPR_WEBHOOK_CONFIG` (variables compose) | `SYLVODE_BIND_HOST`, `SYLVODE_API_PORT`, `SYLVODE_FRONTEND_PORT`, `SYLVODE_MCP_PORT`, `SYLVODE_RUNTIME_BASE`, `SYLVODE_FRONTEND_DOCKERFILE`, `SYLVODE_WEBHOOK_PORT`, `SYLVODE_WEBHOOK_IMAGE`, `SYLVODE_WEBHOOK_CONFIG` |
| URI de ressources MCP `openpr://` | `sylvode://` |
| Archives de version `openpr-<target>` | `sylvode-<target>` |
| Dépôt `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

Les variables compose ci-dessus sont les seules variables d'environnement concernées : `api`, `worker` et `mcp-server` ne lisent aucune variable d'environnement et tirent tous leurs réglages du fichier de configuration TOML. L'interrupteur `OPENPR_WEBHOOK_SAFE_MODE` propre au service webhook n'est pas une variable compose et ne fait pas partie de ce renommage.

### Service webhook

| Ancien nom | Nouveau nom |
|---|---|
| Nom affiché OpenPR-Webhook | Sylvode Webhook |
| Exécutable `openpr-webhook` | `sylvode-webhook` |
| Image `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| En-tête de signature entrant `x-openpr-signature` | `x-sylvode-signature` |

### En-têtes de protocole

| Domaine | Nouvel identifiant | Compatibilité |
|---|---|---|
| En-têtes d'attribution du MCP vers l'API | `X-Sylvode-MCP-Tool`, `X-Sylvode-MCP-Surface` | Pendant toute la série 1.x, le serveur MCP envoie aussi `X-OpenPR-MCP-Tool` et `X-OpenPR-MCP-Surface` avec les mêmes valeurs ; l'API accepte les deux jeux. |
| En-têtes de réponse du nombre de pièces jointes | `X-Sylvode-Attachment-Count`, `X-Sylvode-Attachment-File-Count` | L'API renvoie aussi `X-OpenPR-Attachment-Count` et `X-OpenPR-Attachment-File-Count` avec les mêmes valeurs. |
| `User-Agent` des webhooks sortants | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | L'ancien jeton reste dans la partie commentaire. Voir [le changement de comportement](#user-agent) ci-dessous. |

## Ce qui ne change pas

Ces identifiants sont stables. Ils ne sont pas renommés et aucune suppression n'est prévue :

- Le préfixe de l'API REST `/api/v1` et ses identifiants de schéma
- Les noms des outils MCP et leurs schémas d'entrée et de sortie
- Les noms de bases de données, de rôles, de tables et de colonnes ainsi que l'historique des migrations, par exemple la base de données et le rôle `openpr`
- L'ABI des plugins : `openpr_alloc`, `openpr_invoke`, `openpr_plugin_abi_version` et `openpr-plugin-v1.wit`
- Le préfixe des jetons de bot `opr_`
- Les libellés de service compose `api`, `worker`, `mcp-server` et `frontend`, ainsi que le nom du réseau compose
- L'exécutable de service `mcp-server serve`

## Règles de conflit

Lorsque les anciennes et les nouvelles entrées divergent, Sylvode refuse de deviner :

- **Les deux fichiers de configuration sont présents.** Si `config/sylvode.toml` et `config/openpr.toml` existent tous les deux, le démarrage échoue. Tant que vous conservez les deux, sélectionnez-en un explicitement avec `--config <chemin>`.
- **Variables compose contradictoires.** Si une variable `SYLVODE_*` et son ancienne équivalente sont toutes deux définies avec des valeurs différentes, `scripts/start.sh` s'arrête sur une erreur. Des valeurs identiques sont acceptées.
- **En-têtes d'attribution contradictoires.** Une requête qui contient l'ancien et le nouvel en-tête d'attribution MCP avec des valeurs différentes est rejetée.

## Changement de comportement : User-Agent des webhooks {#user-agent}

L'en-tête `User-Agent` ne peut porter qu'une seule valeur ; il ne peut donc pas être envoyé sous les deux noms. Les webhooks sortants envoient désormais :

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

Le champ `User-Agent` indiqué dans le payload correspond à l'en-tête réellement envoyé.

- Les récepteurs qui cherchent `OpenPR-Webhook/1.0` **n'importe où** dans l'en-tête continuent de fonctionner.
- Les récepteurs qui comparent l'en-tête **exactement** à `OpenPR-Webhook/1.0`, ou qui vérifient qu'il **commence par** `OpenPR-Webhook/`, ne le reconnaissent plus. Mettez-les à jour pour accepter `Sylvode-Webhook/` avant de mettre à niveau l'émetteur.

## Procédure de mise à niveau

1. Sauvegardez la base de données et la configuration existante.
2. Installez les nouveaux binaires. Les appels existants à `mcp-server` et l'ancien fichier de configuration continuent de fonctionner avant tout changement de nom.
3. Copiez l'ancienne configuration sous le nom de fichier Sylvode (par exemple `config/openpr.toml` vers `config/sylvode.toml`), comparez les deux, puis supprimez ou archivez l'ancien fichier avant de vous fier à la découverte par défaut.
4. Passez les variables compose à leurs noms `SYLVODE_*` sans définir de valeurs contradictoires. Aucun renommage du répertoire de données ni de la base de données n'est nécessaire.
5. Exécutez les migrations de base de données et les contrôles de santé, puis activez Flow selon la politique existante de votre espace de travail.

Le retour arrière est sûr : dans la version précédente, les anciens noms continuent de fonctionner et les nouveaux en-têtes sont ignorés.
