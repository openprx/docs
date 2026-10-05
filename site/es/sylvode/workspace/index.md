---
title: Gestión del Espacio de Trabajo
description: Los espacios de trabajo son la unidad organizativa de nivel superior en Sylvode. Aprende a crear, configurar y gestionar espacios de trabajo.
---

# Gestión del Espacio de Trabajo

Un **espacio de trabajo** es la unidad organizativa de nivel superior en Sylvode. Cada espacio de trabajo tiene sus propios proyectos, miembros, etiquetas, tokens de bot, webhooks y flujos de trabajo, y los usuarios pueden pertenecer a varios espacios de trabajo.

## Crear un Espacio de Trabajo

Después de iniciar sesión, abre **Workspace** y crea un espacio de trabajo con:

| Campo | Obligatorio | Descripción |
|-------|----------|-------------|
| Nombre | Sí | Nombre visible (por ejemplo, "Engineering Team") |
| Slug | Sí | Identificador apto para URL; la interfaz web lo genera a partir del nombre |

El usuario que lo crea se convierte en el **owner** (propietario) del espacio de trabajo.

## Estructura del Espacio de Trabajo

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

Las etiquetas se crean por espacio de trabajo; consulta [Etiquetas](../issues/labels).

## Páginas del Espacio de Trabajo

La interfaz web agrupa la administración del espacio de trabajo en estas páginas:

- **Projects** -- los proyectos del espacio de trabajo. Consulta [Proyectos](./projects).
- **Members** -- añadir usuarios existentes, cambiar roles, quitar miembros y gestionar tokens de bot. Consulta [Miembros](./members).
- **Webhooks** -- endpoints de webhooks salientes para integraciones externas.
- **Workflows** -- estados de flujo de trabajo personalizados. Consulta [Estados del Flujo de Trabajo](../issues/workflow).
- **Connections** -- los registros de operaciones, solo de metadatos, de los bots del espacio de trabajo.
- **Flow** -- las páginas, los navegadores y las Collections de Flow del espacio de trabajo.
- **Settings** -- renombrar el espacio de trabajo (el slug se muestra en solo lectura) o eliminarlo.

## Acceso mediante la API

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | Crea un espacio de trabajo (`slug`, `name`) |
| GET | `/api/v1/workspaces` | Lista los espacios de trabajo |
| GET | `/api/v1/workspaces/{id}` | Obtiene un espacio de trabajo |
| PUT | `/api/v1/workspaces/{id}` | Actualiza `name` o `slug` |
| DELETE | `/api/v1/workspaces/{id}` | Elimina un espacio de trabajo |

## Webhooks {#webhooks}

Los webhooks del espacio de trabajo entregan eventos a un endpoint HTTP, firmados con HMAC-SHA256 en `X-Webhook-Signature: sha256=<hex>`. Se gestionan bajo `/api/v1/workspaces/{workspace_id}/webhooks`.

Un webhook puede suscribirse exactamente a estos 14 eventos; la API rechaza cualquier otro nombre de evento al crear o actualizar un webhook:

| Área | Eventos |
|------|--------|
| Incidencias | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| Comentarios | `comment.created`, `comment.updated`, `comment.deleted` |
| Etiquetas | `label.added`, `label.removed` |
| Sprints | `sprint.started`, `sprint.completed` |
| Tareas de IA | `ai.task_completed`, `ai.task_failed` |

La página **Webhooks** de la interfaz web ofrece `issue.created`, `issue.updated` y `comment.created`; usa la API para suscribirte a los demás. Cada entrega se envía una sola vez y se registra con sus cabeceras de solicitud, el estado de la respuesta y el cuerpo; no hay reintentos automáticos. Los registros de entrega se listan bajo `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries`.

Cada entrega lleva las cabeceras `Content-Type: application/json`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`, `X-Webhook-Signature`, `X-Webhook-Event` y `X-Webhook-Delivery`. Los endpoints que se resuelven a direcciones privadas o internas se rechazan, salvo que figuren en [`[outbound]`](../configuration/#outbound-requests). [Sylvode Webhook](/es/sylvode-webhook/) es un receptor que reparte estas entregas entre agentes.

## Acceso mediante MCP

El servidor MCP y la CLI `sylvode` actúan dentro del espacio de trabajo fijado por `mcp.workspace_id` en el archivo de configuración, y un token de bot solo funciona en su propio espacio de trabajo. Las herramientas MCP como `projects.list` operan sobre ese espacio de trabajo; no se puede elegir en cada llamada.

## Próximos Pasos

- [Proyectos](./projects) -- Crear y gestionar proyectos en un espacio de trabajo
- [Miembros y Permisos](./members) -- Miembros, roles y tokens de bot
