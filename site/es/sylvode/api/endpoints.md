---
title: Referencia de Endpoints de API
description: Referencia de los endpoints principales de la API REST de Sylvode bajo /api/v1 -- autenticación, espacios de trabajo, miembros, tokens de bot, proyectos, incidencias, comentarios, etiquetas, sprints, flujos de trabajo, gobernanza, IA, subidas, webhooks, búsqueda y administración.
---

# Referencia de Endpoints de API

Esta página enumera los endpoints de los módulos principales. Todas las rutas están bajo `/api/v1` salvo que se indique lo contrario, y todas requieren autenticación excepto donde se señala. Formularios, Flow, plugins, tipos de proyecto y plantillas de escenario tienen más endpoints que no se enumeran aquí; `apps/api/src/main.rs` registra todas las rutas.

Los parámetros de ruta se escriben como `{name}`.

## Autenticación

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | Crear una cuenta; abierto solo mientras no exista ningún usuario | Token de administrador después de la primera cuenta |
| POST | `/api/v1/auth/login` | Iniciar sesión y recibir tokens | No |
| POST | `/api/v1/auth/refresh` | Renovar el par de tokens | No (token de renovación) |
| POST | `/api/v1/auth/logout` | Cerrar sesión | -- |
| GET | `/api/v1/auth/me` | Usuario actual | Sí |
| PUT | `/api/v1/auth/me/profile` | Actualizar el perfil | Sí |
| PUT | `/api/v1/auth/me/password` | Cambiar la contraseña | Sí |
| GET, PUT | `/api/v1/auth/me/preferences` | Preferencias de notificación | Sí |

## Espacios de Trabajo

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | Listar los espacios de trabajo del usuario |
| POST | `/api/v1/workspaces` | Crear un espacio de trabajo (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | Obtener un espacio de trabajo |
| PUT | `/api/v1/workspaces/{id}` | Actualizar un espacio de trabajo |
| DELETE | `/api/v1/workspaces/{id}` | Eliminar un espacio de trabajo |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | Feed de actividad del espacio de trabajo |

## Miembros del Espacio de Trabajo

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Listar miembros |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Añadir un miembro (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Cambiar el rol de un miembro |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Eliminar un miembro |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Buscar usuarios para añadir |

## Tokens de Bot

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Listar tokens de bot |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Crear un token de bot |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Revocar un token de bot |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Registros de operaciones de bots |

## Proyectos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Listar proyectos |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Crear un proyecto |
| GET | `/api/v1/projects/{id}` | Obtener un proyecto |
| PUT | `/api/v1/projects/{id}` | Actualizar un proyecto |
| DELETE | `/api/v1/projects/{id}` | Eliminar un proyecto |
| GET | `/api/v1/projects/{project_id}/activities` | Feed de actividad del proyecto |
| GET | `/api/v1/projects/{project_id}/board` | Datos del tablero kanban |
| GET | `/api/v1/export/project/{id}` | Exportar un proyecto |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Importar un proyecto |

## Incidencias (Elementos de Trabajo)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | Listar incidencias (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | Crear una incidencia |
| GET | `/api/v1/issues/{id}` | Obtener una incidencia por UUID |
| GET | `/api/v1/issues/by-identifier/{identifier}` | Obtener una incidencia por identificador, por ejemplo `API-42` |
| PUT | `/api/v1/issues/{id}` | Actualizar una incidencia |
| DELETE | `/api/v1/issues/{id}` | Eliminar una incidencia |
| GET | `/api/v1/issues/{issue_id}/activities` | Feed de actividad de la incidencia |
| GET | `/api/v1/my/issues` | Incidencias del usuario actual |

### Campos de la Incidencia (Crear/Actualizar)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## Comentarios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | Listar los comentarios de una incidencia |
| POST | `/api/v1/issues/{issue_id}/comments` | Crear un comentario (`content`, `mentions` opcional) |
| PUT | `/api/v1/comments/{id}` | Actualizar un comentario |
| DELETE | `/api/v1/comments/{id}` | Eliminar un comentario |

## Etiquetas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Listar las etiquetas del espacio de trabajo |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Crear una etiqueta |
| GET | `/api/v1/projects/{project_id}/labels` | Etiquetas disponibles para un proyecto |
| PUT | `/api/v1/labels/{id}` | Actualizar una etiqueta |
| DELETE | `/api/v1/labels/{id}` | Eliminar una etiqueta |
| GET | `/api/v1/issues/{issue_id}/labels` | Listar las etiquetas de una incidencia |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Añadir una etiqueta a una incidencia |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Añadir varias etiquetas (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Quitar una etiqueta de una incidencia |

## Sprints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | Listar sprints |
| POST | `/api/v1/projects/{project_id}/sprints` | Crear un sprint |
| PUT | `/api/v1/sprints/{id}` | Actualizar un sprint |
| DELETE | `/api/v1/sprints/{id}` | Eliminar un sprint |

## Flujos de Trabajo

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | Listar o crear flujos de trabajo |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | Leer, actualizar o eliminar un flujo de trabajo |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | Listar o añadir estados |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Reordenar estados |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | Actualizar o eliminar un estado |
| PUT | `/api/v1/projects/{project_id}/workflow` | Asignar un flujo de trabajo a un proyecto |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | El flujo de trabajo efectivo del proyecto |

## Propuestas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | Listar propuestas (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | Crear una propuesta |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | Leer, actualizar o eliminar una propuesta (actualizar y eliminar solo en `draft`) |
| POST | `/api/v1/proposals/{id}/submit` | Enviar un borrador (autor) |
| POST | `/api/v1/proposals/{id}/start-voting` | Iniciar la votación (autor) |
| POST | `/api/v1/proposals/{id}/archive` | Archivar (autor o administrador) |
| GET, POST | `/api/v1/proposals/{id}/votes` | Listar votos o emitir un voto (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | Retirar tu voto |
| GET, POST | `/api/v1/proposals/{id}/comments` | Listar o añadir comentarios de la propuesta |
| GET, POST | `/api/v1/proposals/{id}/issues` | Listar o vincular incidencias |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | Desvincular una incidencia |
| GET | `/api/v1/proposals/{id}/decision` | La decisión de la propuesta |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | Cronología y cadena |

## Veto

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | Leer, ejercer o retirar un veto |
| POST | `/api/v1/proposals/{id}/veto/escalation` | Escalar un veto (autor de la propuesta) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | Votar sobre una escalada (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | Listar, conceder o revocar vetadores |

## Gobernanza y Decisiones

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET, PUT | `/api/v1/governance/config` | Configuración de gobernanza por proyecto (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | Registros de auditoría de gobernanza |
| GET | `/api/v1/decisions` | Listar decisiones |
| GET | `/api/v1/decisions/{id}` | Obtener una decisión |
| GET | `/api/v1/decisions/analytics` | Analíticas de decisiones |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | Revisión de impacto de una propuesta |
| GET | `/api/v1/impact-reviews` | Listar revisiones de impacto |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | Plantillas de propuesta |

## Puntuaciones de Confianza

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | Listar puntuaciones de confianza |
| GET | `/api/v1/trust-scores/{user_id}` | Puntuaciones de confianza de un usuario |
| GET | `/api/v1/trust-scores/{user_id}/history` | Historial de puntuaciones de un usuario |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | Puntuación de un usuario en un dominio |
| GET, POST | `/api/v1/trust-scores/appeals` | Listar o presentar apelaciones (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | Leer, revisar o eliminar una apelación |

## Participantes y Tareas de IA

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | Listar o registrar participantes de IA |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | Leer, actualizar o eliminar un participante de IA |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | Estadísticas del participante de IA |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | Listar o crear tareas de IA |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | Informar del progreso de una tarea |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | Completar una tarea |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | Marcar una tarea como fallida |

## Subida de Archivos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/upload` | Subir un archivo (`multipart/form-data`, campo `file`, como máximo 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | Descargar un archivo subido |

Extensiones aceptadas: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## Webhooks

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | Listar webhooks |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | Crear un webhook (`url`, `events`; opcionales `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Obtener un webhook |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Actualizar un webhook |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Eliminar un webhook |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | Registros de entregas |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | Un registro de entrega |

`events` acepta exactamente estos 14 nombres: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. Consulta [Webhooks del espacio de trabajo](../workspace/#webhooks).

## Notificaciones

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | Listar notificaciones |
| GET | `/api/v1/notifications/unread-count` | Número de no leídas |
| PATCH o PUT | `/api/v1/notifications/{id}/read` | Marcar una como leída |
| PATCH o PUT | `/api/v1/notifications/read-all` | Marcar todas como leídas |
| DELETE | `/api/v1/notifications/{id}` | Eliminar una notificación |

## Búsqueda

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | Búsqueda por subcadena en incidencias, proyectos y comentarios (`type`, `limit`) |

## Administración

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET, POST | `/api/v1/admin/users` | Listar o crear usuarios (administrador del sistema) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | Leer, actualizar o eliminar un usuario (administrador del sistema) |
| PATCH | `/api/v1/admin/users/{id}/status` | Habilitar o deshabilitar un usuario |
| PUT | `/api/v1/admin/users/{id}/password` | Restablecer la contraseña de un usuario |
| GET | `/api/v1/admin/stats` | Estadísticas del sistema |

## Salud

Estas dos rutas están fuera de `/api/v1`.

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| GET | `/health` | Liveness | No |
| GET | `/ready` | Readiness, incluido un ping a la base de datos | No |

## Próximos Pasos

- [Autenticación](./authentication) -- Tokens
- [Descripción General de la API](./index) -- Formato de respuesta y convenciones
- [Servidor MCP](../mcp-server/) -- Interfaz adaptada a la IA
