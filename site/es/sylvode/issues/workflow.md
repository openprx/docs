---
title: Estados del Flujo de Trabajo
description: Las incidencias de Sylvode siguen un flujo de trabajo. Conoce los estados integrados, los flujos de trabajo personalizados, cómo se resuelve el flujo de trabajo efectivo y el tablero kanban.
---

# Estados del Flujo de Trabajo

Cada incidencia de Sylvode tiene un **estado** que representa su posición en un flujo de trabajo. El tablero kanban muestra una columna por estado.

Sylvode incluye un flujo de trabajo del sistema integrado con cuatro estados y admite flujos de trabajo personalizados. El flujo de trabajo que se aplica a un proyecto -- su **flujo de trabajo efectivo** -- se resuelve a partir del proyecto, después del espacio de trabajo y, por último, del valor predeterminado del sistema.

## Estados Integrados

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| Estado | Clave | Categoría | Inicial | Final |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | sí | no |
| Todo | `todo` | `active` | no | no |
| In Progress | `in_progress` | `active` | no | no |
| Done | `done` | `done` | no | sí |

El flujo de trabajo predeterminado del sistema no se puede modificar. Para cambiar los estados, crea un flujo de trabajo personalizado. Su categoría `done` la establece la migración que lo crea; los estados que tú crees eligen entre las categorías indicadas en [Flujos de Trabajo Personalizados](#custom-workflows).

## Cambios de Estado

La API solo comprueba que el nuevo estado pertenezca al flujo de trabajo efectivo del proyecto; no restringe qué estado puede seguir a cuál. Cualquier estado se puede establecer desde cualquier otro.

Si se envía un estado que no forma parte del flujo de trabajo efectivo, la solicitud se rechaza con un envoltorio de error cuyo `code` es `400` y cuyo mensaje enumera los estados permitidos (`state must be one of: ...`).

## Flujos de Trabajo Personalizados {#custom-workflows}

El flujo de trabajo efectivo de un proyecto se resuelve en este orden:

```
Project workflow  >  Workspace workflow  >  System default
```

Los flujos de trabajo se crean por espacio de trabajo y se asignan a proyectos; la API REST no tiene ningún endpoint que asigne un flujo de trabajo a todo un espacio de trabajo. Los flujos de trabajo personalizados se guardan en las tablas `workflows` y `workflow_states` (migración `0024_workflow_config.sql`).

Cada estado tiene estas propiedades:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `key` | string | Identificador legible por máquina (por ejemplo, `in_review`), único dentro del flujo de trabajo |
| `display_name` | string | Nombre legible (por ejemplo, "In Review") |
| `category` | string | `unstarted`, `active`, `completed` o `cancelled` (por defecto `active`) |
| `position` | integer | Orden de visualización, único dentro del flujo de trabajo |
| `color` | string | Color de la insignia del estado |
| `is_initial` | boolean | Si es el estado predeterminado de las incidencias nuevas |
| `is_terminal` | boolean | Si este estado representa la finalización |

### Crear un Flujo de Trabajo Personalizado mediante la API

**Paso 1 -- Crea un flujo de trabajo en el espacio de trabajo:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**Paso 2 -- Añade estados al flujo de trabajo:**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**Paso 3 -- Asigna el flujo de trabajo a un proyecto:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

Enviar `"workflow_id": null` elimina el flujo de trabajo propio del proyecto, de modo que vuelve a aplicarse el del espacio de trabajo o el del sistema.

### Endpoints de Flujos de Trabajo

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | Crea un flujo de trabajo (`name`, `description` opcional) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | Lista los flujos de trabajo |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | Lee, actualiza o elimina un flujo de trabajo |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | Lista o añade estados |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Reordena los estados (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | Actualiza o elimina un estado |
| PUT | `/api/v1/projects/{project_id}/workflow` | Asigna un flujo de trabajo a un proyecto (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Lee el flujo de trabajo efectivo del proyecto |

La interfaz web gestiona los flujos de trabajo en **Workspace → Workflows**.

### Ejemplo: Flujo de Trabajo de Ingeniería con 6 Estados

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| Estado | Clave | Categoría | Inicial | Final |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | sí | no |
| Todo | `todo` | `unstarted` | no | no |
| In Progress | `in_progress` | `active` | no | no |
| In Review | `in_review` | `active` | no | no |
| QA | `qa` | `active` | no | no |
| Done | `done` | `completed` | no | sí |

## Tablero Kanban

La vista **Board** del proyecto muestra las incidencias como tarjetas en una columna por cada estado del flujo de trabajo efectivo, en el orden de los estados. `GET /api/v1/projects/{project_id}/board` devuelve los datos del tablero.

## Actualizar el Estado mediante la API

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## Actualizar el Estado mediante MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## Niveles de Prioridad

| Prioridad | Valor |
|----------|-------|
| Baja | `low` |
| Media | `medium` (predeterminada) |
| Alta | `high` |
| Urgente | `urgent` |

## Próximos Pasos

- [Planificación de Sprints](./sprints) -- Organiza las incidencias en sprints
- [Etiquetas](./labels) -- Clasifica las incidencias
- [Descripción General de las Incidencias](./index) -- Campos de una incidencia
