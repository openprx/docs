---
title: Centro de Gobernanza
description: El centro de gobernanza de Sylvode ofrece propuestas, reglas de votación, registros de decisiones, puntuaciones de confianza, veto y escalación, apelaciones, revisiones de impacto y registros de auditoría para una toma de decisiones transparente en el equipo.
---

# Centro de Gobernanza

El centro de gobernanza aporta una toma de decisiones estructurada a la gestión de proyectos. Ofrece propuestas, votación, registros de decisiones, puntuaciones de confianza, veto y escalación, apelaciones, revisiones de impacto y registros de auditoría.

## ¿Por Qué Gobernanza?

- **Las decisiones quedan documentadas.** Las propuestas, los votos y las decisiones se almacenan, y las acciones de gobernanza se escriben en un registro de auditoría.
- **Las reglas son explícitas.** Cada propuesta indica su regla de votación y su ciclo de revisión.
- **El poder está distribuido.** Los vetadores pueden detener una propuesta, y el autor de la propuesta puede escalar un veto a una votación entre los vetadores del dominio.
- **La participación se pondera según la trayectoria.** Las puntuaciones de confianza por proyecto y dominio determinan el peso del voto de cada votante.

## Módulos de Gobernanza

```mermaid
graph TB
    GOV["Governance Center"]
    GOV --> PROP["Proposals<br/>Draft · Open · Voting"]
    GOV --> VOTE["Voting<br/>Rules · Weighted tally"]
    GOV --> DEC["Decision Records"]
    GOV --> VETO["Veto & Escalation"]
    GOV --> TRUST["Trust Scores<br/>Levels · History · Appeals"]
    GOV --> AUDIT["Audit Logs"]

    PROP --> VOTE
    VOTE --> DEC
    VETO --> PROP
    TRUST --> VOTE
```

| Módulo | Descripción |
|--------|-------------|
| [Propuestas](./proposals) | Crear, discutir, enviar y votar propuestas |
| [Votación y Decisiones](./voting) | Reglas de votación, recuentos ponderados, registros de decisiones, veto y escalación |
| [Puntuaciones de Confianza](./trust-scores) | Puntuaciones por usuario, por proyecto y dominio, niveles, pesos de voto y apelaciones |
| Dominios de decisión | Dominios por proyecto a los que se acotan las propuestas, los vetadores y las puntuaciones de confianza |
| Revisiones de impacto | Revisiones posteriores a la decisión con participantes |
| Registros de auditoría | Registro de las acciones de gobernanza |

La interfaz web tiene las páginas **Proposals**, **Governance** (con **Config** y **Audit logs**), **Proposal templates**, **Impact reviews**, **Trust board** y **Decisions analytics**.

## Tablas de la Base de Datos

El módulo de gobernanza guarda sus datos en estas tablas:

| Tabla | Propósito |
|-------|---------|
| `proposals` | Registros de propuestas |
| `proposal_templates` | Plantillas de propuesta reutilizables |
| `proposal_comments` | Discusión sobre las propuestas |
| `proposal_issue_links` | Vínculos entre propuestas e incidencias |
| `votes` | Votos individuales |
| `decisions` | Registros de decisiones |
| `decision_domains` | Dominios de decisión |
| `decision_audit_reports` | Informes de auditoría |
| `governance_configs` | Configuración de gobernanza por proyecto |
| `governance_audit_logs` | Registro de acciones de gobernanza |
| `vetoers` | Usuarios con poder de veto, por proyecto y dominio |
| `veto_events` | Vetos y escalaciones |
| `appeals` | Apelaciones contra cambios en la puntuación de confianza |
| `trust_scores` | Puntuaciones de confianza actuales |
| `trust_score_logs` | Historial de cambios de la puntuación de confianza |
| `impact_reviews` | Revisiones de impacto |
| `impact_metrics` | Métricas de las revisiones de impacto |
| `review_participants` | Participantes de las revisiones de impacto |
| `feedback_loop_links` | Vínculos del ciclo de retroalimentación |

## Endpoints de la API

Todas las rutas son relativas a `/api/v1`:

| Categoría | Rutas | Operaciones |
|----------|-------|------------|
| Propuestas | `/proposals`, `/proposals/{id}`, `/proposals/{id}/submit`, `/proposals/{id}/start-voting`, `/proposals/{id}/archive`, `/proposals/{id}/votes`, `/proposals/{id}/comments`, `/proposals/{id}/issues` | Crear, actualizar, enviar, votar, comentar, vincular incidencias, archivar |
| Veto | `/proposals/{id}/veto`, `/proposals/{id}/veto/escalation`, `/proposals/{id}/veto/escalation/vote`, `/vetoers` | Vetar, retirar, escalar, votar la escalación, gestionar vetadores |
| Decisiones | `/decisions`, `/decisions/{id}`, `/proposals/{id}/decision`, `/decisions/analytics` | Registros de decisiones |
| Gobernanza | `/governance/config`, `/governance/audit-logs` | Configuración por proyecto, registros de auditoría |
| Puntuaciones de confianza | `/trust-scores`, `/trust-scores/{user_id}`, `/trust-scores/{user_id}/history`, `/trust-scores/appeals` | Puntuaciones, historial, apelaciones |
| Plantillas | `/proposal-templates` | Plantillas de propuesta |
| Revisiones de impacto | `/proposals/{id}/impact-review`, `/impact-reviews` | Revisiones de impacto y participantes |
| Dominios | `/projects/{project_id}/domains`, `/decision-domains` | Dominios de decisión |

Consulta la [Referencia de Endpoints](../api/endpoints) para ver la lista completa.

## Herramientas MCP

| Herramienta | Parámetros obligatorios | Descripción |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | Lista propuestas; filtros opcionales `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Obtiene los detalles de una propuesta |
| `proposals.create` | `title`, `content`, `project_id` | Crea una propuesta en estado de borrador |
| `proposals.create_from_result` | `check_result_id` | Crea una propuesta a partir de un resultado de comprobación |
| `check_results.create` | `project_id`, `title`, `summary` | Registra un resultado de comprobación para una acción de alto riesgo |
| `context.get_governance` | `project_id` | Contexto de gobernanza y de flujo de trabajo de un proyecto |

## Próximos Pasos

- [Propuestas](./proposals) -- Crear y gestionar propuestas
- [Votación y Decisiones](./voting) -- Reglas de votación y decisiones
- [Puntuaciones de Confianza](./trust-scores) -- Cómo funcionan las puntuaciones de confianza
