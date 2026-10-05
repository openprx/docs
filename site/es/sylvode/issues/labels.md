---
title: Etiquetas
description: Organiza y clasifica incidencias con etiquetas de colores en Sylvode. Las etiquetas pertenecen a un espacio de trabajo y se pueden usar en las incidencias de todos sus proyectos.
---

# Etiquetas

Las etiquetas sirven para clasificar y filtrar incidencias. Cada etiqueta tiene un nombre, un color y una descripción opcional. Las etiquetas pertenecen a un **espacio de trabajo**: todos los proyectos del espacio de trabajo pueden usarlas, y al listar las etiquetas de un proyecto se obtienen las de su espacio de trabajo.

## Crear Etiquetas

### Mediante la API

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name` es obligatorio; `color` y `description` son opcionales.

### Mediante MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## Esquemas de Etiquetas de Ejemplo

Son solo sugerencias; Sylvode no crea ninguna etiqueta por ti.

### Por Tipo

| Etiqueta | Color | Descripción |
|-------|-------|-------------|
| `bug` | `#ef4444` (rojo) | Algo está roto |
| `feature` | `#3b82f6` (azul) | Solicitud de nueva funcionalidad |
| `enhancement` | `#8b5cf6` (morado) | Mejora de una funcionalidad existente |
| `documentation` | `#06b6d4` (cian) | Actualizaciones de la documentación |
| `refactor` | `#f59e0b` (ámbar) | Refactorización de código |

### Por Prioridad

| Etiqueta | Color | Descripción |
|-------|-------|-------------|
| `P0-critical` | `#dc2626` (rojo) | Producción caída |
| `P1-high` | `#ea580c` (naranja) | Una funcionalidad importante está rota |
| `P2-medium` | `#eab308` (amarillo) | Problema no crítico |
| `P3-low` | `#22c55e` (verde) | Estaría bien tenerlo |

## Añadir Etiquetas a Incidencias

### Mediante la API

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### Mediante MCP

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | Añade una etiqueta |
| `work_items.add_labels` | `work_item_id`, `label_ids` | Añade varias etiquetas |
| `work_items.remove_label` | `work_item_id`, `label_id` | Quita una etiqueta |
| `work_items.list_labels` | `work_item_id` | Lista las etiquetas de una incidencia |

## Endpoints de Etiquetas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Crea una etiqueta |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Lista las etiquetas del espacio de trabajo |
| GET | `/api/v1/projects/{project_id}/labels` | Lista las etiquetas disponibles para un proyecto |
| PUT | `/api/v1/labels/{id}` | Actualiza una etiqueta |
| DELETE | `/api/v1/labels/{id}` | Elimina una etiqueta |
| GET | `/api/v1/issues/{issue_id}/labels` | Lista las etiquetas de una incidencia |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Añade una etiqueta a una incidencia |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Añade varias etiquetas (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Quita una etiqueta de una incidencia |

## Herramientas MCP de Gestión de Etiquetas

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `labels.list` | -- | Lista las etiquetas del espacio de trabajo |
| `labels.list_by_project` | `project_id` | Lista las etiquetas disponibles para un proyecto |
| `labels.create` | `name` | Crea una etiqueta; `color` es opcional |
| `labels.update` | `label_id` | Actualiza el nombre, el color o la descripción |
| `labels.delete` | `label_id` | Elimina una etiqueta |

La CLI ofrece `sylvode labels list [--project <PROJECT>]`.

## Próximos Pasos

- [Descripción General de las Incidencias](./index) -- Campos de una incidencia
- [Estados del Flujo de Trabajo](./workflow) -- Ciclo de vida de las incidencias
- [Planificación de Sprints](./sprints) -- Organiza en sprints las incidencias etiquetadas
