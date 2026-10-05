---
title: Miembros y Permisos
description: Gestiona los miembros, los roles y los tokens de bot del espacio de trabajo en Sylvode. Roles de espacio de trabajo owner, admin y member; tokens de bot con permisos read, write y admin vinculados a un único transporte.
---

# Miembros y Permisos

Sylvode tiene dos niveles de roles:

- **Roles del sistema** en la cuenta de usuario: `admin` o `user`. La primera cuenta creada pasa a ser `admin`; los administradores del sistema gestionan las cuentas de usuario en **Admin → Users**.
- **Roles del espacio de trabajo** en cada membresía: `owner`, `admin` o `member`.

## Roles del Espacio de Trabajo

| Rol | Cómo se asigna | Qué puede hacer |
|------|--------------------|----------------|
| **owner** | El usuario que creó el espacio de trabajo | Todo lo que puede hacer un admin, además de asignar o cambiar roles `admin`. El rol del owner no se puede cambiar y el owner no se puede quitar. |
| **admin** | Se elige al añadir o editar un miembro | Añadir y quitar miembros, cambiar roles `member`, crear y revocar tokens de bot, actualizar la configuración del espacio de trabajo. Un admin no puede asignar el rol `admin` ni modificar a otro admin. |
| **member** | Se elige al añadir o editar un miembro | Trabajar en los proyectos del espacio de trabajo. Los miembros no pueden añadir ni quitar miembros. |

## Añadir Miembros

Los miembros son cuentas de usuario existentes; la interfaz web no tiene invitaciones por correo electrónico. Abre **Workspace → Members**, busca un usuario por nombre o correo electrónico, elige `admin` o `member` y añádelo. Un usuario que aún no tiene cuenta debe crearlo primero un administrador del sistema en **Admin → Users**.

## Gestionar Miembros

Desde la lista de miembros puedes cambiar el rol de un miembro entre `admin` y `member` (según las reglas anteriores) y quitar a un miembro.

## Tipos de Usuario

Las cuentas de usuario tienen un tipo de entidad:

| Tipo | Descripción | Creado por |
|------|-------------|------------|
| `human` | Una persona que inicia sesión con correo electrónico y contraseña | El primer registro o un administrador del sistema |
| `bot` | La identidad detrás de un token de bot | La creación de un token de bot |

Al crear un token de bot también se crea un usuario bot con el nombre visible del token. Aparece en los feeds de actividad y en los registros de auditoría, y los usuarios bot no pueden iniciar sesión con contraseña.

## Tokens de Bot {#bot-tokens}

Los tokens de bot permiten que los asistentes de IA, el servidor MCP, la CLI `sylvode` y otras herramientas llamen a la API. Cada token:

- tiene el prefijo `opr_` y solo se muestra una vez, al crearlo;
- pertenece a un único espacio de trabajo;
- lleva **permisos**: `read` (métodos HTTP seguros), `write` (añade los métodos no seguros) o `admin` (además cuenta como administrador del espacio de trabajo); cada uno incluye los anteriores, y el valor predeterminado es `read`;
- está vinculado a una única **superficie de transporte**: `rest` (la predeterminada), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` o `cli_tools_call`. La API rechaza un token que se presenta a través de un transporte distinto de aquel para el que se creó;
- puede tener una fecha de caducidad.

Solo los owners y admins del espacio de trabajo pueden crear o revocar tokens de bot.

### Crear un Token de Bot

En la interfaz web, **Workspace → Members** crea tokens con un nombre visible y permisos. Estos tokens usan la superficie predeterminada `rest`, así que sirven para llamar directamente a la API REST.

Para el servidor MCP o la CLI, crea el token mediante la API y elige la superficie con la que se va a usar -- `mcp_stdio` para un cliente MCP por stdio, `mcp_http` o `mcp_sse` para un cliente de un servidor MCP compartido, `cli` para la CLI `sylvode`:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

La respuesta contiene el `token` en bruto una sola vez. Cópialo de inmediato.

### Usar Tokens de Bot

Un token para el transporte MCP stdio o para la CLI va en la sección `[mcp]` del archivo de configuración:

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

Un cliente de un servidor MCP compartido por HTTP o SSE envía su propio token en `Authorization: Bearer opr_...`. Un token `rest` se usa directamente contra la API:

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## Referencia de la API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Lista los miembros |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Añade un miembro (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Cambia el rol de un miembro (`role`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Quita un miembro |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Busca usuarios para añadir (`search`, `limit`) |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Lista los tokens de bot |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Crea un token de bot (`name`; `permissions`, `transport_surface` y `expires_at` opcionales) |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Revoca un token de bot |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Lista los registros de operaciones de bots, solo de metadatos |

## Herramientas MCP

| Herramienta | Descripción |
|------|-------------|
| `members.list` | Lista los miembros del espacio de trabajo y sus roles |
| `bot_operation_logs.list` | Lista los registros de operaciones de bots, solo de metadatos |

## Próximos Pasos

- [Gestión del Espacio de Trabajo](./index) -- Configuración del espacio de trabajo
- [Servidor MCP](../mcp-server/) -- Usar tokens de bot con asistentes de IA
