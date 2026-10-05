---
title: Descripción General de la API REST
description: Sylvode expone una API REST bajo /api/v1 para espacios de trabajo, proyectos, incidencias, gobernanza, formularios, Flow y más. Envoltorio de respuesta, códigos de error, paginación y comprobaciones de salud.
---

# Descripción General de la API REST

Sylvode proporciona una API REST construida con **Rust** y **Axum**. Todas las rutas viven bajo `/api/v1`, además de `/health` y `/ready`, que no llevan versión. Las solicitudes y respuestas son JSON, y las solicitudes se autentican con un token de acceso JWT o con un token de bot del espacio de trabajo.

## URL Base

```
http://localhost:8081/api/v1
```

`8081` es el puerto de la API que publica el stack de compose incluido y también el puerto de escucha predeterminado de la propia API. El nginx del frontend redirige `/api` a la API, así que detrás del frontend la misma API está disponible en `http://localhost:3000/api/v1`; los despliegues de producción suelen exponerla a través de la URL del frontend.

## Formato de Respuesta

Las respuestas usan un único envoltorio JSON.

### Éxito

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### Error

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning Estado HTTP
Los errores se comunican en el envoltorio. El estado HTTP de una respuesta de la API es `200` tanto en los éxitos como en los errores, así que comprueba `code` en lugar del estado HTTP.
:::

Códigos de error del envoltorio:

| Código | Significado |
|------|---------|
| 400 | Solicitud incorrecta (error de validación) |
| 401 | No autorizado (token ausente o no válido) |
| 403 | Prohibido (permisos insuficientes) |
| 404 | No encontrado |
| 409 | Conflicto (por ejemplo, un correo electrónico que ya está registrado) |
| 500 | Error interno o de base de datos |

Flow y otros endpoints más recientes añaden al envoltorio de error una cadena estable `error_code` y, cuando procede, un objeto `details`.

## Categorías de la API

Todas las rutas son relativas a `/api/v1`:

| Categoría | Rutas | Descripción |
|----------|-------|-------------|
| [Autenticación](./authentication) | `/auth/*` | Registro, inicio de sesión, renovación, cierre de sesión, usuario actual |
| Administración | `/admin/*` | Gestión de usuarios y estadísticas (administradores del sistema) |
| Espacios de trabajo y miembros | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | Espacios de trabajo, miembros, búsqueda de usuarios |
| Tokens de bot | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | Gestión de tokens de bot y registros de operaciones |
| Proyectos | `/workspaces/{id}/projects`, `/projects/{id}` | CRUD de proyectos, recursos, contexto, plugins |
| Incidencias | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | CRUD de incidencias, comentarios, etiquetas, actividades |
| Tablero | `/projects/{id}/board` | Datos del tablero kanban |
| Flujos de trabajo | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | Flujos de trabajo personalizados |
| Sprints | `/projects/{id}/sprints`, `/sprints/{id}` | CRUD de sprints |
| Etiquetas | `/workspaces/{id}/labels`, `/labels/{id}` | CRUD de etiquetas |
| Búsqueda | `/search` | Búsqueda por subcadena en incidencias, proyectos y comentarios |
| Gobernanza | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | Centro de gobernanza |
| IA | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | Participantes de IA, tareas y callbacks |
| Formularios | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | Formularios universales |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Objetos de Flow y colaboración |
| Archivos | `/upload`, `/uploads/*` | Subida y descarga de archivos |
| Webhooks | `/workspaces/{id}/webhooks/*` | CRUD de webhooks y registros de entrega |
| Notificaciones | `/notifications/*` | Notificaciones dentro de la aplicación |

Consulta la [Referencia de Endpoints](./endpoints) para ver los endpoints de los módulos principales.

## Tipo de Contenido

Las solicitudes `POST`, `PUT` y `PATCH` envían `Content-Type: application/json`, salvo las subidas de archivos, que usan `multipart/form-data`.

## Paginación

Los endpoints de listado paginados aceptan `page` y `per_page`:

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

Para las incidencias, `per_page` vale 15 por defecto y está limitado a 100.

## Búsqueda

El endpoint de búsqueda encuentra incidencias, proyectos y comentarios mediante coincidencia de subcadenas sin distinguir mayúsculas y minúsculas:

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## Comprobaciones de Salud

Dos endpoints no requieren autenticación:

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## Próximos Pasos

- [Autenticación](./authentication) -- Autenticación JWT y tokens de bot
- [Referencia de Endpoints](./endpoints) -- Lista de endpoints
- [Servidor MCP](../mcp-server/) -- Interfaz pensada para IA con 140 herramientas
