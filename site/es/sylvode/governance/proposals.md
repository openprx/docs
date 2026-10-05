---
title: Propuestas
description: Crea, discute, envía y vota propuestas de gobernanza en Sylvode. Tipos de propuesta, plantillas de ciclo, plantillas, comentarios e incidencias vinculadas.
---

# Propuestas

Las propuestas son el punto de entrada para las decisiones de gobernanza en Sylvode. Una propuesta describe un cambio o una decisión que necesita la opinión del equipo y recorre un ciclo de vida fijo: desde el borrador, pasando por la votación, hasta una decisión.

## Ciclo de Vida de una Propuesta

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| Estado | Cómo llega una propuesta a él |
|--------|---------------------------|
| `draft` | Al crearla. Solo se pueden editar los borradores. |
| `open` | El autor la envía (`POST /proposals/{id}/submit`). Comienza la ventana de discusión. |
| `voting` | El autor inicia la votación (`POST /proposals/{id}/start-voting`), o el worker la mueve cuando ha pasado la ventana de discusión. |
| `approved` / `rejected` | El worker resuelve la votación una vez pasada la ventana de votación y registra una decisión. |
| `vetoed` | Un vetador de uno de los dominios de la propuesta la veta mientras está en `open` o `voting`. |
| `archived` | El autor o un administrador la archiva (`POST /proposals/{id}/archive`). |

### Plantillas de Ciclo {#cycle-templates}

La plantilla de ciclo fija las ventanas de discusión y de votación:

| `cycle_template` | Discusión | Votación |
|------------------|-----------:|-------:|
| `rapid` | 1 hora | 1 hora |
| `fast` | 24 horas | 24 horas |
| `standard` | 72 horas | 48 horas |
| `critical` | 168 horas | 72 horas |

Si no se indica, el valor predeterminado depende del tipo de propuesta: `standard` para `architecture` y `resource`, `critical` para `governance` y `rapid` para los demás.

## Crear una Propuesta

### Mediante la Interfaz Web

Abre **Proposals** y crea una nueva propuesta con su título, tipo, contenido y dominios.

### Mediante la API

```bash
curl -X POST http://localhost:8081/api/v1/proposals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Adopt TypeScript for frontend modules",
    "proposal_type": "architecture",
    "content": "Migrate frontend modules from JavaScript to TypeScript for better type safety.",
    "domains": ["frontend"],
    "voting_rule": "simple_majority"
  }'
```

| Campo | Obligatorio | Valores |
|-------|----------|--------|
| `title` | Sí | -- |
| `proposal_type` | Sí | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | Sí | Texto de la propuesta |
| `domains` | Sí | Al menos un dominio de decisión |
| `voting_rule` | No | `simple_majority` (predeterminado), `absolute_majority`, `consensus` |
| `cycle_template` | No | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | No | Una plantilla de propuesta de la que tomar los campos |
| `workspace_id` | No | Solo es necesario cuando no se puede deducir de la plantilla ni del único espacio de trabajo del autor |

### Mediante MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "proposals.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Adopt TypeScript for frontend modules",
      "content": "Migrate frontend modules from JavaScript to TypeScript."
    }
  }
}
```

## Plantillas de Propuesta

Las plantillas estandarizan las propuestas de cada proyecto. Una plantilla tiene un `name`, un `description` y un `template_type` opcionales, un `content` en JSON y los indicadores `is_default` / `is_active`. Se gestionan bajo `/api/v1/proposal-templates` y en la página **Proposal templates**. Una plantilla inactiva no se puede usar para crear una propuesta.

## Vincular Propuestas a Incidencias

`POST /api/v1/proposals/{id}/issues` con un `issue_id` vincula una incidencia a una propuesta; `GET` lista las incidencias vinculadas y `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` elimina un vínculo. Los vínculos se guardan en `proposal_issue_links`.

## Comentarios de Propuestas

Cada propuesta tiene su propio hilo de discusión, separado de los comentarios de las incidencias. Un comentario tiene `content` y un `comment_type`: `support`, `concern`, `objection`, `amendment` o `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## Herramientas MCP

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | Lista propuestas; filtros opcionales `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Obtiene los detalles de una propuesta |
| `proposals.create` | `title`, `content`, `project_id` | Crea una propuesta en estado de borrador |
| `proposals.create_from_result` | `check_result_id` | Crea una propuesta a partir de un resultado de comprobación |

## Próximos Pasos

- [Votación y Decisiones](./voting) -- Cómo se cuentan los votos y se registran las decisiones
- [Puntuaciones de Confianza](./trust-scores) -- Cómo fijan las puntuaciones de confianza el peso de los votos
- [Descripción General de la Gobernanza](./index) -- Todos los módulos de gobernanza
