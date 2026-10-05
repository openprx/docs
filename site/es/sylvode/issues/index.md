---
title: Incidencias y Seguimiento
description: Las incidencias de Sylvode (elementos de trabajo) son la unidad de trabajo principal. Haz el seguimiento de tareas, errores y funcionalidades con estados, prioridades, responsables, sprints, etiquetas y comentarios.
---

# Incidencias y Seguimiento

Las incidencias, también llamadas elementos de trabajo, son la unidad de trabajo principal en Sylvode. Representan tareas, errores, funcionalidades o cualquier otro trabajo rastreable dentro de un proyecto.

## Campos de una Incidencia

| Campo | Nombre en la API | Obligatorio | Descripción |
|-------|----------|----------|-------------|
| Título | `title` | Sí | Descripción breve del trabajo |
| Descripción | `description` | No | Descripción más extensa |
| Estado | `state` | No | Un estado del flujo de trabajo efectivo del proyecto (consulta [Flujo de Trabajo](./workflow)); por defecto, el estado predeterminado del proyecto |
| Prioridad | `priority` | No | `low`, `medium`, `high` o `urgent`; por defecto `medium` |
| Responsable | `assignee_id` | No | Usuario responsable de la incidencia, humano o bot |
| Sprint | `sprint_id` | No | Sprint al que pertenece la incidencia |
| Fecha de vencimiento | `due_at` | No | Fecha objetivo de finalización |
| Etiquetas | -- | No | Se añaden mediante los endpoints de etiquetas (consulta [Etiquetas](./labels)) |

## Identificadores de Incidencias

Cada incidencia tiene un identificador legible formado por la clave del proyecto y un número de secuencia propio de cada proyecto:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` y la herramienta MCP `work_items.get_by_identifier` buscan una incidencia por su identificador.

## Crear Incidencias

### Mediante la Interfaz Web

1. Abre la vista **Issues** de tu proyecto.
2. Crea una incidencia y rellena el título y los campos opcionales.
3. Guarda.

### Mediante la API REST

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Implement user settings page",
    "description": "Add a settings page where users can update their profile.",
    "state": "todo",
    "priority": "medium",
    "assignee_id": "<user_uuid>"
  }'
```

### Mediante MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Implement user settings page",
      "state": "todo",
      "priority": "medium"
    }
  }
}
```

### Mediante la CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## Comentarios

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

Los comentarios pueden incluir `mentions` (UUID de usuarios). También están disponibles mediante las herramientas MCP `comments.create`, `comments.list` y `comments.delete`, y mediante `sylvode comments list|create`.

## Feed de Actividad

Los cambios se registran en feeds de actividad, que se pueden consultar por incidencia, por proyecto y por espacio de trabajo:

| Endpoint | Alcance |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | Una incidencia |
| `GET /api/v1/projects/{project_id}/activities` | Un proyecto |
| `GET /api/v1/workspaces/{workspace_id}/activities` | Un espacio de trabajo |

## Subida de Archivos

`POST /api/v1/upload` acepta `multipart/form-data` con un campo `file`, de hasta 50 MB:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

O mediante MCP, con el contenido codificado en base64:

```json
{
  "method": "tools/call",
  "params": {
    "name": "files.upload",
    "arguments": {
      "filename": "screenshot.png",
      "content_base64": "<base64_encoded_content>"
    }
  }
}
```

Extensiones aceptadas: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. Las herramientas MCP `work_items.create`, `work_items.update` y `comments.create` aceptan un argumento `attachments`.

## Búsqueda

`GET /api/v1/search` encuentra incidencias (título y descripción), proyectos (nombre, clave y descripción) y comentarios mediante coincidencia de subcadenas sin distinguir mayúsculas y minúsculas:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` es `issue`, `project` o `comment` (los tres si se omite), y `limit` vale 50 por defecto, con un máximo de 100. La herramienta MCP `search.all` y `sylvode search <QUERY>` usan la misma búsqueda; `work_items.search` busca elementos de trabajo en todos los proyectos a los que el llamante tiene acceso.

## Herramientas MCP

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | Lista las incidencias de un proyecto, con filtros y paginación |
| `work_items.get` | `work_item_id` | Obtiene una incidencia por UUID |
| `work_items.get_by_identifier` | `identifier` | Obtiene una incidencia por identificador (por ejemplo, `API-42`) |
| `work_items.create` | `project_id`, `title` | Crea una incidencia |
| `work_items.update` | `work_item_id` | Actualiza una incidencia |
| `work_items.delete` | `work_item_id` | Elimina una incidencia |
| `work_items.search` | `query` | Busca incidencias |
| `comments.create` | `work_item_id`, `content` | Añade un comentario |
| `comments.list` | `work_item_id` | Lista los comentarios |
| `comments.delete` | `comment_id` | Elimina un comentario |
| `files.upload` | `filename`, `content_base64` | Sube un archivo |

## Próximos Pasos

- [Estados del Flujo de Trabajo](./workflow) -- El ciclo de vida de las incidencias
- [Planificación de Sprints](./sprints) -- Organiza las incidencias en sprints
- [Etiquetas](./labels) -- Clasifica las incidencias
