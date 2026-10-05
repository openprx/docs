---
title: Inicio Rápido
description: Inicia Sylvode, crea el primer administrador y crea tu primer espacio de trabajo, proyecto e incidencias.
---

# Inicio Rápido

Esta guía te lleva por el arranque de Sylvode y la creación de tu primer espacio de trabajo, proyecto e incidencias. Asume que ya has completado la [instalación](./installation) con Docker Compose, de modo que la API está publicada en `http://localhost:8081` y la interfaz web en `http://localhost:3000`.

## Paso 1: Iniciar Sylvode

Desde el directorio del repositorio:

```bash
bash scripts/start.sh
```

El script espera hasta que la API, el servidor MCP y el frontend respondan, y luego imprime las URL de los servicios y la salida de `docker compose ps`. Puedes volver a comprobar los servicios en cualquier momento:

```bash
docker compose ps
```

## Paso 2: Crear el Primer Administrador

La interfaz web tiene una página de inicio de sesión pero ninguna página de registro. Mientras la base de datos no tenga ningún usuario, `POST /api/v1/auth/register` crea la primera cuenta sin autenticación y le asigna el rol de sistema `admin`:

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`, `name` y `password` son obligatorios, y la contraseña debe tener al menos 8 caracteres.

::: warning Solo la Primera Cuenta Es Abierta
En cuanto existe un usuario, el mismo endpoint requiere el token bearer de un administrador del sistema y crea cuentas `user` ordinarias. Crea la primera cuenta antes de que nadie más pueda alcanzar la API. Los administradores crean más cuentas en la interfaz web en **Admin → Users**.
:::

Si prefieres una instancia de demostración con datos, `scripts/bootstrap-restaurant-demo.sh` crea una cuenta de demostración, un espacio de trabajo, un proyecto `restaurant_ordering_default` con registros de ejemplo y un token de bot del espacio de trabajo. Rechaza las URL de API no locales salvo que se fije `OPENPR_DEMO_ALLOW_REMOTE=1`.

## Paso 3: Iniciar Sesión y Crear un Espacio de Trabajo

Abre `http://localhost:3000`, inicia sesión con la cuenta del paso 2 y crea un espacio de trabajo:

1. Abre **Workspace** y elige crear un espacio de trabajo.
2. Introduce un nombre. El slug se genera a partir del nombre y se puede editar.
3. Confirma.

Un espacio de trabajo es el contenedor de nivel superior para proyectos, miembros, etiquetas y tokens de bot. El usuario que lo crea se convierte en su **owner**.

## Paso 4: Crear un Proyecto

Dentro del espacio de trabajo, crea un proyecto:

1. Introduce un nombre y una clave de proyecto (por ejemplo, `API`). La clave solo puede contener letras mayúsculas y dígitos.
2. Elige un tipo de proyecto.
3. Confirma.

Los identificadores de las incidencias combinan la clave del proyecto y un número de secuencia por proyecto, por ejemplo `API-1`, `API-2`.

## Paso 5: Crear Incidencias

Abre el proyecto y crea una incidencia con un título y, opcionalmente, una descripción, un estado, una prioridad, un responsable y una fecha de vencimiento. Las incidencias también se pueden crear mediante la API REST:

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "title": "Set up CI pipeline",
    "state": "todo",
    "priority": "high"
  }'
```

El `access_token` lo devuelve `POST /api/v1/auth/login` (consulta [Autenticación](../api/authentication)). Si se omite `state`, se usa el estado predeterminado del proyecto; si se omite `priority`, es `medium`.

## Paso 6: Usar el Tablero Kanban

Abre la vista **Board** del proyecto. Las incidencias se organizan en una columna por cada estado del flujo de trabajo. Con el flujo de trabajo integrado, son:

| Columna | Estado |
|---------|--------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

Los proyectos pueden usar en su lugar un flujo de trabajo personalizado; consulta [Estados del Flujo de Trabajo](../issues/workflow).

## Paso 7: Añadir Miembros del Equipo

Los miembros son cuentas de usuario existentes. Abre **Workspace → Members**, busca un usuario, elige un rol y añádelo.

| Rol | Cómo se asigna |
|-----|----------------|
| `owner` | El creador del espacio de trabajo. El rol del owner no se puede cambiar. |
| `admin` | Se elige al añadir o editar un miembro. Los admins gestionan los miembros y la configuración del espacio de trabajo. |
| `member` | Se elige al añadir o editar un miembro. |

Consulta [Miembros y Permisos](../workspace/members) para las reglas exactas.

## Paso 8: Conectar un Asistente de IA (Opcional)

1. Crea un token de bot para el transporte MCP stdio. Un token de bot está vinculado al transporte por el que se usa, y los tokens creados en la interfaz web son para uso directo de REST, así que crea este con la API como owner o admin del espacio de trabajo:

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   La respuesta contiene el `token` en bruto una sola vez; cópialo.
2. Pon el token y el ID del espacio de trabajo en la sección `[mcp]` de un archivo de configuración de Sylvode:

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. Apunta tu cliente MCP al binario `mcp-server` con ese archivo. Para Claude Desktop:

   ```json
   {
     "mcpServers": {
       "sylvode": {
         "command": "/path/to/mcp-server",
         "args": ["serve", "--config", "/absolute/path/to/config/sylvode.toml"]
       }
     }
   }
   ```

El binario `mcp-server` no lee ninguna variable de entorno, así que no hay bloque `env`; usa una ruta absoluta porque el cliente decide el directorio de trabajo. A partir de ahí, el asistente puede listar proyectos, crear incidencias, gestionar sprints y llamar a las demás herramientas MCP. Consulta [Servidor MCP](../mcp-server/) para los transportes HTTP y SSE.

## ¿Qué Sigue?

- [Gestión de Espacios de Trabajo](../workspace/) -- Espacios de trabajo, proyectos y miembros
- [Incidencias y Flujo de Trabajo](../issues/) -- Campos y estados de las incidencias
- [Planificación de Sprints](../issues/sprints) -- Sprints
- [Centro de Gobernanza](../governance/) -- Propuestas, votación y puntuaciones de confianza
- [Referencia de la API](../api/) -- API REST
- [Servidor MCP](../mcp-server/) -- Transportes y herramientas MCP
- [CLI](../cli/) -- La herramienta de línea de comandos `sylvode`
