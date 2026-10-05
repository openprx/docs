---
title: Gestión de Proyectos
description: Los proyectos organizan incidencias, sprints, formularios y gobernanza dentro de un espacio de trabajo. Aprende a crear y gestionar proyectos en Sylvode.
---

# Gestión de Proyectos

Un **proyecto** vive dentro de un espacio de trabajo y contiene incidencias, sprints, formularios, recursos y propuestas de gobernanza. Cada proyecto tiene una **clave** (por ejemplo, `API`, `FRONT`, `OPS2`) que sirve de prefijo a los identificadores de sus incidencias.

## Crear un Proyecto

En tu espacio de trabajo, abre **Projects** y crea un proyecto:

| Campo | Obligatorio | Descripción | Ejemplo |
|-------|----------|-------------|---------|
| Nombre | Sí | Nombre visible | "Backend API" |
| Clave | Sí | Solo letras mayúsculas y dígitos | "API" |
| Tipo de proyecto | No | Tipo de escenario, como `code_project` | `code_project` |
| Descripción | No | Resumen del proyecto | "REST API and business logic" |

Los identificadores de incidencias combinan la clave con un número de secuencia propio del proyecto: `API-1`, `API-2`, etc.

Un proyecto también se puede crear a partir de una plantilla de escenario (`scenario_template_key`), que instala su flujo de trabajo, sus formularios y sus recursos; `GET /api/v1/scenario-templates` las lista.

## Vistas del Proyecto

La interfaz web ofrece estas vistas por proyecto:

- **Issues** -- vista de lista con filtros y búsqueda.
- **Board** -- vista kanban con una columna por estado del flujo de trabajo.
- **Cycles** -- planificación de sprints. Consulta [Sprints](../issues/sprints).
- **Forms** -- formularios de negocio universales y sus registros.

## Referencia de la API

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Crea un proyecto (`key`, `name`; `description`, `type_key`, `type_settings` y `scenario_template_key` opcionales) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Lista los proyectos |
| GET | `/api/v1/projects/{id}` | Obtiene un proyecto |
| PUT | `/api/v1/projects/{id}` | Actualiza un proyecto |
| DELETE | `/api/v1/projects/{id}` | Elimina un proyecto |
| GET | `/api/v1/export/project/{id}` | Exporta un proyecto |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Importa un proyecto |

## Herramientas MCP

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `projects.list` | -- | Lista los proyectos del espacio de trabajo del bot |
| `projects.get` | `project_id` | Obtiene los detalles de un proyecto |
| `projects.create` | `key`, `name` | Crea un proyecto |
| `projects.update` | `project_id` | Actualiza el nombre, la clave, la descripción o el tipo |
| `projects.delete` | `project_id` | Elimina un proyecto |

La CLI `sylvode` ofrece `projects list`, `projects get <ID>` y `projects create --key <KEY> --name <NAME>`; consulta [CLI](../cli/).

## Próximos Pasos

- [Incidencias](../issues/) -- Crear y gestionar incidencias en los proyectos
- [Miembros](./members) -- Roles del espacio de trabajo
