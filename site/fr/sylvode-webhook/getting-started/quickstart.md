# Démarrage rapide

Ce guide configure Sylvode Webhook avec un unique agent de transfert webhook, le teste avec des livraisons simulées, puis fait pointer un webhook Sylvode vers lui.

## Étape 1 : Créer la configuration

Créez un fichier nommé `config.toml` :

```toml
[server]
listen = "127.0.0.1:9090"

[security]
webhook_secrets = ["my-test-secret"]

[[agents]]
id = "echo-agent"
name = "Echo Agent"
agent_type = "webhook"

[agents.webhook]
url = "https://httpbin.org/post"
```

Cette configuration :

- Écoute sur `127.0.0.1:9090` (utilisez `0.0.0.0:9090` lorsque Sylvode s'exécute sur un autre hôte ou dans un conteneur)
- Exige une signature HMAC-SHA256 calculée avec le secret `my-test-secret` (`allow_unsigned` vaut `false` par défaut)
- Transfère les tâches bot vers httpbin.org, qui répond `200 OK` à chaque `POST`

## Étape 2 : Démarrer le service

```bash
./target/release/sylvode-webhook config.toml
```

Vous devriez voir (les horodatages seront différents) :

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## Étape 3 : Envoyer un événement de test

Signez un payload de test avec HMAC-SHA256 sur les octets exacts que vous envoyez, puis postez-le :

```bash
# The test payload
PAYLOAD='{"event":"issue.updated","bot_context":{"is_bot_task":true,"bot_name":"echo-agent","bot_agent_type":"webhook"},"data":{"issue":{"id":"42","key":"PROJ-42","title":"Fix login bug"}},"actor":{"name":"alice"},"project":{"name":"backend"}}'

# Compute the HMAC-SHA256 signature (hex)
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

# Send the webhook
curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Réponse (renvoyée sur une seule ligne ; mise en forme ici) :

```json
{
  "agent": "echo-agent",
  "result": "webhook: 200 OK",
  "route": {
    "agent_type": "webhook",
    "bot_id": null,
    "bot_key": "echo-agent",
    "bot_name": "echo-agent",
    "event": "issue.updated",
    "form_key": null,
    "project_type": null,
    "trigger_kind": null
  },
  "status": "dispatched"
}
```

`result` est le résultat de l'agent : pour un agent `webhook`, `webhook: <HTTP status of the target>`, ou `webhook_error: ...` lorsque la requête n'a pas pu être envoyée. `route` indique les valeurs que le service a lues dans le payload pour choisir l'agent.

Le service journalise :

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## Étape 4 : Tester le filtrage

Les événements qui ne sont pas des tâches bot sont acquittés puis ignorés :

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Réponse :

```json
{"reason":"not_bot_task","status":"ignored"}
```

## Étape 5 : Tester le rejet de signature

Une signature invalide renvoie HTTP `401 Unauthorized` avec un corps vide :

```bash
curl -i -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=invalid" \
  -d '{"event":"test"}'
```

```
HTTP/1.1 401 Unauthorized
content-length: 0
```

Une requête sans en-tête de signature est refusée de la même manière, tout comme une requête dont les en-têtes de signature se contredisent.

## Étape 6 : Faire pointer Sylvode vers le service

Dans Sylvode, créez un webhook de workspace :

- **URL** : `http://<your-host>:9090/webhook`
- **Secret** : définissez-le explicitement sur l'une des valeurs de `webhook_secrets` (Sylvode génère un secret aléatoire lorsqu'aucun n'est fourni)
- **Événements** : n'importe lesquels parmi `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`
- **Utilisateur bot** (`bot_user_id`) : l'utilisateur bot pour le compte duquel ce webhook agit

L'API Sylvode signe chaque livraison avec `X-Webhook-Signature: sha256=<hex>` et envoie également `X-Webhook-Event`, `X-Webhook-Delivery` et `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`. Elle ne renseigne `bot_context` (avec `is_bot_task = true`, l'identifiant, le nom et le type d'agent de l'utilisateur bot, ainsi qu'un `trigger_reason`) que lorsque le ticket de l'événement est assigné à l'utilisateur bot du webhook ou, pour `comment.created`, lorsque le commentaire mentionne cet utilisateur bot. Toutes les autres livraisons arrivent avec `bot_context: null` et sont ignorées ici. Les livraisons ne sont pas retentées.

L'API Sylvode refuse les URL de webhook qui pointent vers des adresses privées ou de bouclage, sauf si l'hôte figure dans son paramètre `[outbound] allowed_hosts`.

## Comprendre la correspondance d'agents

Pour une tâche bot, le service prend la **clé de bot** -- `bot_context.bot_name`, ou `bot_context.bot_id` en l'absence de nom -- et choisit le premier agent qui correspond, dans cet ordre :

1. **Par identité** -- un agent dont l'`id` est exactement égal à la clé de bot, ou dont le `name` lui est égal sans tenir compte de la casse ASCII
2. **Par type** -- le premier agent dont l'`agent_type` est égal à `bot_context.bot_agent_type`
3. **Par route** -- le premier agent doté d'une table `[agents.route]` qui correspond à l'événement

Un agent doté d'une table `[agents.route]` n'est retenu, à chacune de ces étapes, que si ses contraintes de routage correspondent. Si aucun agent ne correspond, la réponse est `{"status":"no_agent","bot_key":"...","route":{...}}`. Voir [Types d'agents](../agents/index.md#agent-matching-logic) pour les détails.

## Étapes suivantes

- [Types d'agents](../agents/index.md) -- découvrir les 5 types d'agents
- [Référence des exécuteurs](../agents/executors.md) -- analyse approfondie de chaque exécuteur
- [Référence de configuration](../configuration/index.md) -- schéma TOML complet
