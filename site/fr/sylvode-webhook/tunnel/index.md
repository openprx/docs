# Tunnel WSS

Le tunnel WSS est une connexion WebSocket sortante de Sylvode Webhook vers un serveur de plan de contrôle. Au lieu d'attendre des webhooks HTTP entrants, le plan de contrôle pousse des tâches vers le service via cette connexion persistante, et le service les exécute avec un agent `cli`.

C'est utile lorsque le service s'exécute derrière un NAT ou un pare-feu et ne peut pas recevoir de requêtes HTTP entrantes. Le point de terminaison `POST /webhook` continue de fonctionner en parallèle du tunnel.

## Fonctionnement

```
Control Plane (wss://...)
    ^         |
    |         | task.dispatch
    |         v
+-------------------+
| sylvode-webhook   |
|   tunnel client   |
|                   |
| task.ack  ------->|
| heartbeat ------->|
| task.result ----->|
+-------------------+
    |
    v
  CLI agent (codex / claude-code / opencode)
```

1. Sylvode Webhook ouvre une connexion WebSocket vers l'URL du plan de contrôle
2. Il s'authentifie avec `Authorization: Bearer <auth_token>` sur la requête de mise à niveau
3. Il envoie une enveloppe de heartbeat toutes les `heartbeat_secs` secondes
4. Il reçoit les messages `task.dispatch` du plan de contrôle
5. Il acquitte immédiatement chacun d'eux avec `task.ack`
6. Il exécute la tâche de façon asynchrone avec un agent `cli`
7. Il envoie `task.result` lorsque l'exécution se termine

## Activer le tunnel

Le tunnel nécessite **les deux** éléments suivants :

1. Flag de fonctionnalité : `features.tunnel_enabled = true`
2. Section tunnel : `tunnel.enabled = true`

et `SYLVODE_WEBHOOK_SAFE_MODE` (ou l'ancien `OPENPR_WEBHOOK_SAFE_MODE`) ne doit pas être activé. Sinon, le journal de démarrage affiche `tunnel subsystem disabled (feature flag or safe mode)`.

`url`, `agent_id` et `auth_token` doivent également être définis et non vides. S'il en manque un, le service journalise une seule fois au démarrage `tunnel enabled but url is missing` (ou `agent_id` / `auth_token`) et s'exécute sans le tunnel ; il ne réessaie pas.

```toml
[features]
tunnel_enabled = true
cli_enabled = true  # Required: tasks are run by a cli agent

[tunnel]
enabled = true
url = "wss://control.example.com/ws/agent"
agent_id = "my-webhook-agent"
auth_token = "your-bearer-token"
reconnect_secs = 3
heartbeat_secs = 20

[[agents]]
id = "coder"
name = "Code Agent"
agent_type = "cli"

[agents.cli]
executor = "codex"
workdir = "/opt/projects/backend"
prompt_template = "Fix issue {issue_id}: {title}\nContext: {reason}"
```

## Format d'enveloppe des messages

Tous les messages du tunnel sont des trames texte JSON utilisant cette enveloppe :

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "heartbeat",
  "ts": 1711234567,
  "agent_id": "my-webhook-agent",
  "payload": { "alive": true },
  "sig": "sha256=abc123..."
}
```

| Champ | Type | Description |
|-------|------|-------------|
| `id` | Chaîne (UUID v4 pour les messages sortants) | Identifiant du message |
| `type` | Chaîne | Type de message (voir ci-dessous) |
| `ts` | Entier | Horodatage Unix (secondes) |
| `agent_id` | Chaîne | `tunnel.agent_id` pour les messages sortants |
| `payload` | N'importe quel JSON | Payload spécifique au type |
| `sig` | Chaîne (optionnel) | HMAC-SHA256 `sha256=<hex>` de l'enveloppe ; omis en l'absence de signature |

## Types de messages

### Sortants (service vers plan de contrôle)

| Type | Quand | Payload |
|------|------|---------|
| `heartbeat` | Toutes les `heartbeat_secs` secondes | `{"alive": true}` |
| `task.ack` | Immédiatement à la réception d'une tâche | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | Après la fin de la tâche | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | Sur un message entrant rejeté | `{"reason": "invalid_json"}`, ou `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` indique un `status` `success`, `failed` ou `timeout`. Le `summary` vaut `cli execution completed` en cas de succès, `cli execution failed` / `cli execution timeout` sinon, `cli disabled by feature flag or safe mode` lorsque `cli_enabled` est désactivé, ou `no cli agent configured` lorsqu'aucun agent adapté n'existe. Dans `task.ack` et dans un résultat `no cli agent configured`, `issue_id` est l'`issue_id` du dispatch (ou celui trouvé dans `body`) et peut valoir `null` ; dans tout autre `task.result`, c'est l'identifiant de ticket trouvé dans le corps de la tâche, ou `unknown`.

### Entrants (plan de contrôle vers service)

| Type | Objectif | Payload |
|------|---------|---------|
| `task.dispatch` | Assigner une tâche à ce service | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

Les messages entrants de tout autre type, ainsi que les trames non textuelles, sont ignorés.

## Flux de dispatch de tâches

```
Control Plane                   sylvode-webhook
    |                                 |
    |--- task.dispatch ------------->|
    |<--- task.ack (immediate) ------|
    |                                 |
    |                                 |--- run cli agent
    |                                 |    (async, up to timeout_secs)
    |                                 |
    |<--- task.result ---------------|
    |                                 |
```

Les champs du payload `task.dispatch` (tous optionnels) :

| Champ | Type | Description |
|-------|------|-------------|
| `run_id` | Chaîne | Identifiant de l'exécution ; `run-<uuid>` est généré s'il est absent |
| `issue_id` | Chaîne | ID du ticket renvoyé dans `task.ack` ; s'il est absent, il est lu dans `body` comme la variable `{issue_id}`. L'exécution elle-même (prompt, callbacks, `task.result`) lit toujours l'identifiant de ticket dans le corps |
| `agent` | Chaîne | ID de l'agent `cli` à utiliser. S'il est absent, le premier agent `cli` est utilisé ; s'il est défini mais qu'aucun agent `cli` ne porte cet ID, la tâche échoue avec `no cli agent configured` |
| `body` | Objet | Payload fourni à l'agent pour construire le prompt ; s'il est absent, l'intégralité de `payload` est utilisée |

L'exécution suit les règles de l'[exécuteur cli](../agents/executors.md#cli), à une différence près : lorsque les callbacks sont activés, un callback de résultat est envoyé quelle que soit l'issue.

## Signature HMAC de l'enveloppe

Quand `tunnel.hmac_secret` est configuré, chaque enveloppe sortante est signée :

1. L'enveloppe est sérialisée en JSON sans le champ `sig`
2. HMAC-SHA256 est calculé sur ces octets à l'aide du secret
3. La signature est placée sous la forme `sha256=<hex>` dans le champ `sig`

Les messages entrants sont contrôlés dans cet ordre :

- `require_inbound_sig = true` et pas de `sig` : rejeté avec une enveloppe `error` (`missing_signature`)
- `hmac_secret` défini et `sig` absent ou non concordant : rejeté avec une enveloppe `error` (`bad_signature`)
- `hmac_secret` non défini : `sig` n'est pas vérifié

Ainsi, `hmac_secret` seul exige déjà une signature valide sur chaque message entrant ; `require_inbound_sig` sans `hmac_secret` exige seulement la présence d'un champ `sig`.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## Comportement de reconnexion

Le client tunnel se reconnecte automatiquement :

- Délai initial avant nouvelle tentative : `reconnect_secs` (défaut : 3 secondes ; au moins 1 est utilisé)
- Backoff : double après chaque tentative
- Backoff maximum : `runtime.tunnel_reconnect_backoff_max_secs` (défaut : 60 secondes ; jamais inférieur à `reconnect_secs`)
- Revient au délai de base après une connexion réussie

Une URL qui ne commence ni par `ws://` ni par `wss://` est journalisée comme erreur et retentée selon le même calendrier.

## Contrôle de la concurrence

Les exécutions CLI lancées via le tunnel sont limitées par `runtime.cli_max_concurrency` :

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

Les tâches au-delà de la limite attendent qu'un emplacement se libère ; leur `task.ack` est tout de même envoyé immédiatement. La limite ne s'applique pas aux tâches `cli` qui arrivent via `POST /webhook`.

## Référence de configuration

| Champ | Défaut | Description |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | Activer/désactiver le tunnel |
| `tunnel.url` | -- | URL WebSocket (`wss://` ou `ws://`) ; obligatoire |
| `tunnel.agent_id` | -- | Identifiant enregistré par le plan de contrôle pour ce service ; obligatoire, sans valeur par défaut |
| `tunnel.auth_token` | -- | Jeton Bearer pour l'authentification ; obligatoire |
| `tunnel.reconnect_secs` | `3` | Intervalle de reconnexion de base (au moins 1 est utilisé) |
| `tunnel.heartbeat_secs` | `20` | Intervalle de heartbeat (au moins 3 est utilisé) |
| `tunnel.hmac_secret` | -- | Secret HMAC-SHA256 pour signer et vérifier les enveloppes |
| `tunnel.require_inbound_sig` | `false` | Rejeter les messages entrants sans `sig` |

## Notes de sécurité

- Utilisez toujours `wss://` en production. Le service journalise `tunnel using insecure ws:// transport; prefer wss:// in production` à chaque tentative de connexion via `ws://`.
- Le `auth_token` est envoyé comme en-tête HTTP lors de la mise à niveau WebSocket ; utilisez TLS.
- Définissez `hmac_secret` pour empêcher les dispatches de tâches falsifiés.
