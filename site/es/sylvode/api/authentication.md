---
title: Autenticación
description: Sylvode usa tokens JWT de acceso y de renovación para los usuarios y tokens de bot del espacio de trabajo para los asistentes de IA, el servidor MCP y la CLI. Registro, inicio de sesión, renovación, cierre de sesión y tokens de bot.
---

# Autenticación

Sylvode usa **tokens JWT de acceso y de renovación** para los usuarios y **tokens de bot** para los asistentes de IA, el servidor MCP, la CLI `sylvode` y otras automatizaciones.

## Autenticación de Usuarios (JWT)

### Registrarse

`POST /api/v1/auth/register` recibe `email`, `name` y `password` (al menos 8 caracteres):

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

Respuesta:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

La respuesta también establece los tokens de acceso y de renovación como cookies.

::: tip Quién puede registrarse
Mientras la base de datos no tenga usuarios, el registro está abierto y la nueva cuenta recibe el rol de sistema `admin`. A partir de entonces, la petición debe incluir el token de acceso de un administrador del sistema y la nueva cuenta recibe el rol `user`. La interfaz web no tiene página de registro; los administradores crean las cuentas en **Admin → Users**.
:::

### Iniciar Sesión

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

La respuesta tiene la misma forma que la del registro: `user` con su `role`, y `tokens`. Los usuarios bot no pueden iniciar sesión.

### Uso del Token de Acceso

Envía el token de acceso en la cabecera `Authorization`:

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### Renovación del Token

Cuando el token de acceso caduque, usa el token de renovación para obtener un nuevo par. El token de renovación puede enviarse en el cuerpo o, desde un navegador, como la cookie `refresh_token`:

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### Usuario Actual

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

Devuelve el usuario actual, incluido su `role` (`admin` o `user`).

## Configuración de Tokens

La firma y la duración de los tokens se configuran en la sección `[auth]` del archivo de configuración, no en variables de entorno:

| Clave | Valor predeterminado | Descripción |
|-----|---------|-------------|
| `jwt_secret` | ninguno; **obligatorio** | Firma todos los tokens de acceso y de renovación. Al menos 16 caracteres; se recomiendan 64 caracteres hexadecimales |
| `access_ttl_seconds` | `1296000` (15 días) | Duración del token de acceso |
| `refresh_ttl_seconds` | `1728000` (20 días) | Duración del token de renovación |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger Seguridad en producción
Genera `jwt_secret` con `openssl rand -hex 32` y mantenlo en secreto. Rotarlo invalida todos los tokens emitidos. Los valores de ejemplo se rechazan al arrancar.
:::

## Autenticación con Token de Bot

Los tokens de bot autentican a los asistentes de IA y a las herramientas automatizadas. Pertenecen a un espacio de trabajo y usan el prefijo `opr_`.

### Crear Tokens de Bot

Los propietarios y administradores del espacio de trabajo crean tokens de bot en la interfaz web (**Workspace → Members**) o mediante la API:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

La respuesta contiene el `token` sin procesar una sola vez.

### Uso de Tokens de Bot

Los tokens de bot se envían igual que los tokens de acceso:

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### Propiedades del Token de Bot

| Propiedad | Descripción |
|----------|-------------|
| Prefijo | `opr_` |
| Ámbito | Un espacio de trabajo |
| Permisos | `read` (métodos HTTP seguros; el valor predeterminado), `write` (añade los métodos no seguros), `admin` (además cuenta como administrador del espacio de trabajo) |
| Superficie de transporte | `rest` (predeterminado), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` o `cli_tools_call`; el token se rechaza en cualquier otro transporte |
| Caducidad | `expires_at` opcional |
| Identidad | Crea un usuario bot; las acciones se registran a nombre de ese bot |

Los tokens creados en la interfaz web usan la superficie `rest`. Para el servidor MCP y la CLI, consulta [Tokens de Bot](../workspace/members#bot-tokens).

## Resumen de Endpoints de Autenticación

| Endpoint | Método | Descripción |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | Crear una cuenta; abierto mientras no exista ningún usuario, después requiere el token de un administrador del sistema |
| `/api/v1/auth/login` | POST | Iniciar sesión y obtener tokens |
| `/api/v1/auth/refresh` | POST | Renovar el par de tokens |
| `/api/v1/auth/logout` | POST | Cerrar sesión |
| `/api/v1/auth/me` | GET | Usuario actual |
| `/api/v1/auth/me/profile` | PUT | Actualizar nombre, email y avatar |
| `/api/v1/auth/me/password` | PUT | Cambiar la contraseña |
| `/api/v1/auth/me/preferences` | GET, PUT | Preferencias de notificación |

## Próximos Pasos

- [Referencia de Endpoints](./endpoints) -- Lista de endpoints
- [Servidor MCP](../mcp-server/) -- Tokens de bot con MCP
- [Miembros y Permisos](../workspace/members) -- Roles
