---
title: Migrar desde OpenPR
description: Sylvode se llamaba antes OpenPR. Esta página enumera todos los nombres renombrados, los identificadores que no cambian, el periodo de obsolescencia, las reglas de conflicto y la secuencia de actualización.
---

# Migrar desde OpenPR

Sylvode se llamaba antes **OpenPR**. El producto, su herramienta de línea de comandos, los archivos de configuración, las variables de compose, las URI de recursos MCP, los archivos de publicación, los encabezados de protocolo y el servicio webhook asociado llevan ahora el nombre Sylvode. Sus datos no se mueven: la API REST, los nombres de las herramientas MCP, los objetos de base de datos y la ABI de plugins conservan sus identificadores actuales, y no es necesario renombrar la base de datos ni el directorio de datos.

## Periodo de compatibilidad

- Cada nombre antiguo de la lista siguiente **sigue funcionando durante toda la serie 1.x** y pasa por la misma ruta de código que su nombre nuevo.
- A partir de la **v1.0**, usar un nombre antiguo genera un **aviso de obsolescencia** que indica el nombre antiguo, su reemplazo y la versión de eliminación más temprana.
- Los nombres antiguos se eliminarán **no antes de la v2.0**, y solo tras una decisión de eliminación aparte y aceptada.

Dónde aparece el aviso:

| Nombre antiguo usado | Aviso |
|---|---|
| `mcp-server` invocado con un subcomando de CLI | Una línea en stderr por proceso. La salida estándar no cambia ni un byte. |
| `mcp-server serve` | Ninguno. El nombre del ejecutable en su forma de servicio es una etiqueta de servicio estable. |
| `config/openpr.toml` encontrado por el descubrimiento predeterminado | Una línea de registro `warn` al arrancar por proceso. Un `--config <ruta antigua>` explícito no genera aviso. |
| Variable de compose `OPENPR_*` o `MCP_SERVER_PORT` | `scripts/start.sh` muestra un aviso en stderr por variable. |
| URI de recurso MCP `openpr://` | La respuesta incluye `_meta.deprecation` con `replaced_by` y `earliest_removal: "2.0"`. El contenido del recurso no cambia y los endpoints de listado solo devuelven URI `sylvode://`. |

Un aviso nunca cambia un código de salida, y un fallo al imprimir un aviso nunca hace fallar el comando.

## Qué se ha renombrado

### Puntos de entrada del producto

| Nombre antiguo | Nombre nuevo |
|---|---|
| `mcp-server` usado como CLI | `sylvode` |
| `config/openpr.toml`, `config/openpr.compose*.toml` (descubrimiento predeterminado) | `config/sylvode.toml`, `config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`, `OPENPR_API_PORT`, `OPENPR_FRONTEND_PORT`, `MCP_SERVER_PORT`, `OPENPR_RUNTIME_BASE`, `OPENPR_FRONTEND_DOCKERFILE`, `OPENPR_WEBHOOK_PORT`, `OPENPR_WEBHOOK_IMAGE`, `OPENPR_WEBHOOK_CONFIG` (variables de compose) | `SYLVODE_BIND_HOST`, `SYLVODE_API_PORT`, `SYLVODE_FRONTEND_PORT`, `SYLVODE_MCP_PORT`, `SYLVODE_RUNTIME_BASE`, `SYLVODE_FRONTEND_DOCKERFILE`, `SYLVODE_WEBHOOK_PORT`, `SYLVODE_WEBHOOK_IMAGE`, `SYLVODE_WEBHOOK_CONFIG` |
| URI de recursos MCP `openpr://` | `sylvode://` |
| Archivos de publicación `openpr-<target>` | `sylvode-<target>` |
| Repositorio `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

Las variables de compose anteriores son las únicas variables de entorno afectadas: `api`, `worker` y `mcp-server` no leen ninguna variable de entorno y toman toda su configuración del archivo TOML. El interruptor `OPENPR_WEBHOOK_SAFE_MODE` propio del servicio webhook no es una variable de compose y no forma parte de este cambio de nombre.

### Servicio webhook

| Nombre antiguo | Nombre nuevo |
|---|---|
| Nombre visible OpenPR-Webhook | Sylvode Webhook |
| Ejecutable `openpr-webhook` | `sylvode-webhook` |
| Imagen `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| Encabezado de firma entrante `x-openpr-signature` | `x-sylvode-signature` |

### Encabezados de protocolo

| Ámbito | Identificador nuevo | Compatibilidad |
|---|---|---|
| Encabezados de atribución de MCP a la API | `X-Sylvode-MCP-Tool`, `X-Sylvode-MCP-Surface` | Durante toda la serie 1.x, el servidor MCP envía también `X-OpenPR-MCP-Tool` y `X-OpenPR-MCP-Surface` con los mismos valores; la API acepta ambos conjuntos. |
| Encabezados de respuesta con el número de adjuntos | `X-Sylvode-Attachment-Count`, `X-Sylvode-Attachment-File-Count` | La API devuelve también `X-OpenPR-Attachment-Count` y `X-OpenPR-Attachment-File-Count` con los mismos valores. |
| `User-Agent` de los webhooks salientes | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | El token antiguo se mantiene en la parte de comentario. Consulte [el cambio de comportamiento](#user-agent) más abajo. |

## Qué no cambia

Estos son identificadores estables. No se renombran y no hay planes de eliminarlos:

- El prefijo de la API REST `/api/v1` y sus identificadores de esquema
- Los nombres de las herramientas MCP y sus esquemas de entrada y salida
- Los nombres de bases de datos, roles, tablas y columnas y el historial de migraciones, por ejemplo la base de datos y el rol `openpr`
- La ABI de plugins: `openpr_alloc`, `openpr_invoke`, `openpr_plugin_abi_version` y `openpr-plugin-v1.wit`
- El prefijo de los tokens de bot `opr_`
- Las etiquetas de servicio de compose `api`, `worker`, `mcp-server` y `frontend`, y el nombre de la red de compose
- El ejecutable de servicio `mcp-server serve`

## Reglas de conflicto

Cuando las entradas antiguas y nuevas no coinciden, Sylvode se niega a adivinar:

- **Ambos archivos de configuración presentes.** Si existen a la vez `config/sylvode.toml` y `config/openpr.toml`, el arranque falla. Mientras conserve ambos, seleccione uno explícitamente con `--config <ruta>`.
- **Variables de compose en conflicto.** Si una variable `SYLVODE_*` y su equivalente antigua están definidas con valores distintos, `scripts/start.sh` se detiene con un error. Los valores iguales se aceptan.
- **Encabezados de atribución en conflicto.** Se rechaza una solicitud que incluya el encabezado de atribución MCP antiguo y el nuevo con valores distintos.

## Cambio de comportamiento: User-Agent del webhook {#user-agent}

El encabezado `User-Agent` solo admite un valor, así que no puede enviarse con ambos nombres. Los webhooks salientes envían ahora:

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

El campo `User-Agent` indicado dentro del payload coincide con el encabezado realmente enviado.

- Los receptores que buscan `OpenPR-Webhook/1.0` **en cualquier parte** del encabezado siguen funcionando.
- Los receptores que comparan el encabezado **exactamente** con `OpenPR-Webhook/1.0`, o que comprueban que **empiece por** `OpenPR-Webhook/`, dejan de reconocerlo. Actualícelos para que acepten `Sylvode-Webhook/` antes de actualizar el emisor.

## Secuencia de actualización

1. Haga una copia de seguridad de la base de datos y de la configuración existente.
2. Instale los nuevos binarios. Las invocaciones existentes de `mcp-server` y el archivo de configuración antiguo siguen funcionando antes de cambiar ningún nombre.
3. Copie la configuración antigua con el nombre de archivo de Sylvode (por ejemplo, `config/openpr.toml` a `config/sylvode.toml`), compare ambos y elimine o archive el archivo antiguo antes de depender del descubrimiento predeterminado.
4. Pase las variables de compose a sus nombres `SYLVODE_*` sin definir valores en conflicto. No es necesario renombrar el directorio de datos ni la base de datos.
5. Ejecute las migraciones de base de datos y las comprobaciones de estado y, después, active Flow según la política actual de su espacio de trabajo.

La reversión es segura: en la versión anterior los nombres antiguos siguen funcionando y los encabezados nuevos se ignoran.
