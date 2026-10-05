---
title: Gestión de Sprints
description: Planifica y haz el seguimiento del trabajo en iteraciones de duración fija con los sprints de Sylvode. Crea sprints, asigna incidencias y haz avanzar los sprints por sus estados.
---

# Gestión de Sprints

Los sprints son iteraciones de duración fija para organizar el trabajo y hacer su seguimiento. Cada sprint pertenece a un proyecto y tiene un nombre, fechas opcionales y un estado. En la interfaz web, los sprints se gestionan en la vista **Cycles** del proyecto.

## Crear un Sprint

### Mediante la API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### Mediante MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## Campos de un Sprint

| Campo | Nombre en la API | Obligatorio | Descripción |
|-------|----------|----------|-------------|
| Nombre | `name` | Sí | Nombre del sprint (por ejemplo, "Sprint 1") |
| Descripción | `description` | No | Objetivo o notas del sprint |
| Fecha de inicio | `start_date` | No | Fecha de inicio del sprint |
| Fecha de fin | `end_date` | No | Fecha de fin del sprint |
| Estado | `status` | No | `planned` (predeterminado), `active`, `completed` o `cancelled` |

El estado se establece de forma explícita al crear o actualizar un sprint. Cambiar el estado de un sprint a `active` emite el evento de webhook `sprint.started`, y cambiarlo a `completed` emite `sprint.completed`.

## Asignar Incidencias a Sprints

Establece el `sprint_id` de la incidencia:

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

Las herramientas MCP `work_items.create` y `work_items.update` también aceptan `sprint_id`.

## Endpoints de Sprints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | Crea un sprint |
| GET | `/api/v1/projects/{project_id}/sprints` | Lista los sprints del proyecto |
| PUT | `/api/v1/sprints/{id}` | Actualiza un sprint, incluido su estado |
| DELETE | `/api/v1/sprints/{id}` | Elimina un sprint |

## Flujo de Planificación de Sprints

Un ciclo típico:

1. **Crea el sprint** con fechas de inicio y fin; empieza en `planned`.
2. **Revisa el backlog** y establece `sprint_id` en las incidencias que quieras incluir.
3. **Fija prioridades y responsables** para las incidencias del sprint.
4. **Inicia el sprint** cambiando su estado a `active`.
5. **Sigue el progreso** en el tablero.
6. **Completa el sprint** cambiando su estado a `completed`.

## Herramientas MCP

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | Lista los sprints de un proyecto |
| `sprints.create` | `project_id`, `name` | Crea un sprint; `description`, `start_date`, `end_date` y `status` opcionales |
| `sprints.update` | `sprint_id` | Actualiza el nombre, las fechas o el estado |
| `sprints.delete` | `sprint_id` | Elimina un sprint |

La CLI ofrece `sylvode sprints list --project <PROJECT>`.

## Próximos Pasos

- [Estados del Flujo de Trabajo](./workflow) -- Estados de las incidencias
- [Etiquetas](./labels) -- Clasifica las incidencias
- [Descripción General de las Incidencias](./index) -- Campos de una incidencia
