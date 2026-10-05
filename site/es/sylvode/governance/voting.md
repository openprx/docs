---
title: Votación y Decisiones
description: El sistema de votación de Sylvode usa reglas de votación por propuesta, pesos de voto basados en la puntuación de confianza, registros de decisiones resueltos por el worker y veto con escalación.
---

# Votación y Decisiones

La votación decide el resultado de una propuesta de gobernanza. Cada propuesta indica su **regla de votación**; los votos se ponderan según las puntuaciones de confianza de los votantes; y cuando termina la ventana de votación, el worker resuelve la votación y registra una **decisión**.

## Proceso de Votación

1. La propuesta pasa a `voting`, ya sea cuando su autor inicia la votación o cuando el worker la mueve tras la ventana de discusión (consulta [Propuestas](./proposals#cycle-templates)).
2. Los participantes emiten votos: `yes`, `no` o `abstain`, con un motivo opcional. Un voto se puede retirar mientras la votación está abierta.
3. Cuando ha pasado la ventana de votación, el worker cuenta los votos, aplica la regla de votación y marca la propuesta como `approved` o `rejected`.
4. Se crea un registro de decisión con el resultado.

Los votos emitidos después de que haya pasado la ventana de votación se rechazan, incluso antes de que el worker haya resuelto la propuesta.

```bash
# Cast a vote
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/votes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"choice": "yes", "reason": "Improves type safety"}'

# Withdraw your vote
curl -X DELETE http://localhost:8081/api/v1/proposals/<proposal_id>/votes/mine \
  -H "Authorization: Bearer <token>"
```

## Reglas de Votación

| `voting_rule` | Se aprueba cuando |
|---------------|---------------|
| `simple_majority` (predeterminada) | El sí ponderado es mayor que el no ponderado |
| `absolute_majority` | El sí ponderado es al menos el 67% de la suma ponderada de sí y no |
| `consensus` | El sí ponderado es al menos el 80% de la suma ponderada de sí y no |

Las abstenciones se cuentan, pero no se ponderan en el resultado. Una propuesta sin ningún voto a favor ni en contra se rechaza.

## Votos Ponderados

Cada voto cuenta con el peso de voto del votante, tomado de su puntuación de confianza en el proyecto (y los dominios) de la propuesta, entre 0.5 y 2.0. Consulta [Puntuaciones de Confianza](./trust-scores) para ver cómo se obtiene el peso.

## Configuración de Gobernanza {#governance-configuration}

La configuración de gobernanza se guarda **por proyecto** y se lee o escribe con `GET` / `PUT /api/v1/governance/config` (con `project_id`), o en la página **Governance → Config**:

| Campo | Descripción |
|-------|-------------|
| `review_required` | Ajuste booleano de revisión, que también aparece en el contexto de gobernanza del proyecto |
| `auto_review_days` | Días tras el fin de la votación en los que vence la revisión de impacto de una propuesta (`>= 0`; `30` cuando no existe configuración) |
| `review_reminder_days` | Ajuste del recordatorio de revisión, en días (`>= 0`) |
| `audit_report_cron` | Programación de los informes de auditoría |
| `trust_update_mode` | Modo de actualización de la confianza, una cadena de 30 caracteres como máximo |
| `config` | Ajustes JSON adicionales |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

Los umbrales de votación no son ajustes de configuración: proceden del `voting_rule` y del `cycle_template` de cada propuesta.

## Registros de Decisiones

Cuando el worker resuelve una votación, crea un **registro de decisión** que contiene:

- la propuesta
- el resultado (`approved` o `rejected`)
- el porcentaje de aprobación
- el número total de votos y los recuentos de sí, no y abstención
- el momento de la decisión

No hay endpoints para editar ni eliminar un registro de decisión.

```bash
# List decisions
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions

# Get a specific decision
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions/<decision_id>

# The decision of one proposal
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/proposals/<proposal_id>/decision
```

## Veto y Escalación {#veto-and-escalation}

Los vetadores se designan por proyecto y dominio de decisión (`POST /api/v1/vetoers` con `user_id`, `project_id`, `domain`).

1. **Veto.** Un vetador de uno de los dominios de la propuesta veta una propuesta que está en `open` o `voting`, indicando un motivo (`POST /api/v1/proposals/{id}/veto`). La propuesta pasa a `vetoed`. El vetador puede retirar un veto activo (`DELETE`).
2. **Escalación.** Solo el autor de la propuesta puede escalar un veto activo (`POST /api/v1/proposals/{id}/veto/escalation`).
3. **Votación de escalación.** En las 48 horas siguientes a la escalación, los vetadores del dominio del veto votan para anularlo o mantenerlo (`POST /api/v1/proposals/{id}/veto/escalation/vote` con `{"overturn": true}` o `false`). Cuando al menos dos tercios de los vetadores de ese dominio han votado anularlo, el veto queda anulado y la propuesta vuelve a `voting` si su ventana de votación sigue abierta, o a `open` en caso contrario.

## Registros de Auditoría

Las acciones de gobernanza, como los cambios en propuestas y en la configuración, se escriben en `governance_audit_logs` con el actor, la acción, el recurso y los valores anterior y nuevo:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

Filtros: `project_id`, `action`, `resource_type`, `actor_id`, `start_at`, `end_at`, además de `page` y `per_page`.

## Dominios de Decisión

Los dominios de decisión clasifican las propuestas de cada proyecto (por ejemplo, "architecture" o "process"). Los vetadores y las puntuaciones de confianza se acotan a dominios. Los dominios se gestionan bajo `/api/v1/projects/{project_id}/domains`.

## Próximos Pasos

- [Puntuaciones de Confianza](./trust-scores) -- Cómo se obtienen los pesos de voto
- [Propuestas](./proposals) -- El ciclo de vida de las propuestas
- [Descripción General de la Gobernanza](./index) -- Todos los módulos de gobernanza
