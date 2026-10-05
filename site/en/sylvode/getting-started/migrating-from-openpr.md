---
title: Migrating from OpenPR
description: Sylvode was formerly named OpenPR. This page lists every renamed name, the names that stay unchanged, the deprecation window, the conflict rules, and the upgrade sequence.
---

# Migrating from OpenPR

Sylvode was formerly named **OpenPR**. The product, its command-line tool, configuration files, compose variables, MCP resource URIs, release archives, protocol headers and the companion webhook service now carry the Sylvode name. Your data does not move: the REST API, MCP tool names, database objects and plugin ABI keep their existing identifiers, and no database or data-directory rename is required.

## Compatibility window

- Every old name listed below **keeps working throughout the 1.x series** and goes through the same code path as its new name.
- Starting with **v1.0**, using an old name produces a **deprecation warning** that names the old name, its replacement, and the earliest removal version.
- Old names will be removed **no earlier than v2.0**, and only after a separate, accepted removal decision.

Where the warning appears:

| Old name used | Warning |
|---|---|
| `mcp-server` called with a CLI subcommand | One line on stderr per process. Standard output is unchanged byte for byte. |
| `mcp-server serve` | None. The executable name of the service form is a stable service label. |
| `config/openpr.toml` found by default discovery | One `warn` log line at startup per process. An explicit `--config <old path>` does not warn. |
| `OPENPR_*` or `MCP_SERVER_PORT` compose variable | `scripts/start.sh` prints one notice on stderr per variable. |
| `openpr://` MCP resource URI | The response carries `_meta.deprecation` with `replaced_by` and `earliest_removal: "2.0"`. The resource body is unchanged, and list endpoints return only `sylvode://` URIs. |

A warning never changes an exit code, and a failure to print a warning never fails the command.

## What was renamed

### Product entry points

| Old name | New name |
|---|---|
| `mcp-server` used as a CLI | `sylvode` |
| `config/openpr.toml`, `config/openpr.compose*.toml` (default discovery) | `config/sylvode.toml`, `config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`, `OPENPR_API_PORT`, `OPENPR_FRONTEND_PORT`, `MCP_SERVER_PORT`, `OPENPR_RUNTIME_BASE`, `OPENPR_FRONTEND_DOCKERFILE`, `OPENPR_WEBHOOK_PORT`, `OPENPR_WEBHOOK_IMAGE`, `OPENPR_WEBHOOK_CONFIG` (compose variables) | `SYLVODE_BIND_HOST`, `SYLVODE_API_PORT`, `SYLVODE_FRONTEND_PORT`, `SYLVODE_MCP_PORT`, `SYLVODE_RUNTIME_BASE`, `SYLVODE_FRONTEND_DOCKERFILE`, `SYLVODE_WEBHOOK_PORT`, `SYLVODE_WEBHOOK_IMAGE`, `SYLVODE_WEBHOOK_CONFIG` |
| `openpr://` MCP resource URIs | `sylvode://` |
| `openpr-<target>` release archives | `sylvode-<target>` |
| Repository `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

The compose variables above are the only environment variables involved: `api`, `worker` and `mcp-server` read no environment variables at all and take every setting from the TOML configuration file. The webhook service's own `OPENPR_WEBHOOK_SAFE_MODE` switch is not a compose variable and is not part of this rename.

### Webhook service

| Old name | New name |
|---|---|
| Display name OpenPR-Webhook | Sylvode Webhook |
| Executable `openpr-webhook` | `sylvode-webhook` |
| Image `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| Inbound signature header `x-openpr-signature` | `x-sylvode-signature` |

### Protocol headers

| Surface | New identifier | Compatibility |
|---|---|---|
| MCP-to-API attribution headers | `X-Sylvode-MCP-Tool`, `X-Sylvode-MCP-Surface` | The MCP server also sends `X-OpenPR-MCP-Tool` and `X-OpenPR-MCP-Surface` with the same values throughout 1.x; the API accepts both sets. |
| Attachment count response headers | `X-Sylvode-Attachment-Count`, `X-Sylvode-Attachment-File-Count` | The API also returns `X-OpenPR-Attachment-Count` and `X-OpenPR-Attachment-File-Count` with the same values. |
| Outbound webhook `User-Agent` | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | The old token stays in the comment part. See [the behaviour change](#user-agent) below. |

## What stays the same

These are stable identifiers. They are not renamed and there is no plan to remove them:

- The REST API prefix `/api/v1` and its schema identifiers
- MCP tool names and their input and output schemas
- Database, role, table and column names and the migration history, for example the `openpr` database and role
- The plugin ABI: `openpr_alloc`, `openpr_invoke`, `openpr_plugin_abi_version` and `openpr-plugin-v1.wit`
- The bot token prefix `opr_`
- The compose service labels `api`, `worker`, `mcp-server` and `frontend`, and the compose network name
- The `mcp-server serve` service executable

## Conflict rules

When old and new inputs disagree, Sylvode refuses to guess:

- **Both configuration files present.** If `config/sylvode.toml` and `config/openpr.toml` both exist, startup fails. Pass `--config <path>` to select one explicitly while you keep both.
- **Conflicting compose variables.** If a `SYLVODE_*` variable and its old counterpart are both set to different values, `scripts/start.sh` stops with an error. Equal values are accepted.
- **Conflicting attribution headers.** A request that carries both the old and the new MCP attribution header with different values is rejected.

## Behaviour change: webhook User-Agent {#user-agent}

The `User-Agent` header can carry only one value, so it cannot be sent under both names. Outbound webhooks now send:

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

The `User-Agent` field reported inside the payload matches the header that is actually sent.

- Receivers that search for `OpenPR-Webhook/1.0` **anywhere** in the header keep working.
- Receivers that compare the header **exactly** with `OpenPR-Webhook/1.0`, or check that it **starts with** `OpenPR-Webhook/`, stop matching. Update them to accept `Sylvode-Webhook/` before you upgrade the sender.

## Upgrade sequence

1. Back up the database and the existing configuration.
2. Install the new binaries. Existing `mcp-server` invocations and the old configuration file keep working before you change any names.
3. Copy the old configuration to the Sylvode file name (for example `config/openpr.toml` to `config/sylvode.toml`), compare the two, then remove or archive the old file before relying on default discovery.
4. Move compose variables to their `SYLVODE_*` names without defining conflicting values. No data-directory or database rename is required.
5. Run database migrations and health checks, then enable Flow according to your existing workspace policy.

Rolling back is safe: the old names keep working in the earlier release, and it ignores the new headers.
