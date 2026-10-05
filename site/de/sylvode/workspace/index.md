---
title: Arbeitsbereichsverwaltung
description: "Arbeitsbereiche sind die oberste Organisationseinheit in Sylvode. Erfahren Sie, wie Sie Arbeitsbereiche anlegen, konfigurieren und verwalten."
---

# Arbeitsbereichsverwaltung

Ein **Arbeitsbereich** ist die oberste Organisationseinheit in Sylvode. Jeder Arbeitsbereich hat eigene Projekte, Mitglieder, Labels, Bot-Tokens, Webhooks und Workflows, und Benutzer können mehreren Arbeitsbereichen angehören.

## Arbeitsbereich anlegen

Öffnen Sie nach der Anmeldung **Workspace** und legen Sie einen Arbeitsbereich mit folgenden Angaben an:

| Feld | Erforderlich | Beschreibung |
|-------|----------|-------------|
| Name | Ja | Anzeigename (zum Beispiel „Engineering Team“) |
| Slug | Ja | URL-freundlicher Bezeichner; die Web-UI erzeugt ihn aus dem Namen |

Der anlegende Benutzer wird **Owner** des Arbeitsbereichs.

## Aufbau eines Arbeitsbereichs

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

Labels werden pro Arbeitsbereich angelegt; siehe [Labels](../issues/labels).

## Seiten des Arbeitsbereichs

Die Web-UI gliedert die Verwaltung eines Arbeitsbereichs in diese Seiten:

- **Projects** -- die Projekte des Arbeitsbereichs. Siehe [Projekte](./projects).
- **Members** -- bestehende Benutzer hinzufügen, Rollen ändern, Mitglieder entfernen und Bot-Tokens verwalten. Siehe [Mitglieder](./members).
- **Webhooks** -- ausgehende Webhook-Endpunkte für externe Integrationen.
- **Workflows** -- eigene Workflow-Zustände. Siehe [Workflow-Zustände](../issues/workflow).
- **Connections** -- die Operationsprotokolle (nur Metadaten) der Bots des Arbeitsbereichs.
- **Flow** -- die Flow-Seiten, Navigatoren und Collections des Arbeitsbereichs.
- **Settings** -- den Arbeitsbereich umbenennen (der Slug wird schreibgeschützt angezeigt) oder löschen.

## API-Zugriff

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | Arbeitsbereich anlegen (`slug`, `name`) |
| GET | `/api/v1/workspaces` | Arbeitsbereiche auflisten |
| GET | `/api/v1/workspaces/{id}` | Arbeitsbereich abrufen |
| PUT | `/api/v1/workspaces/{id}` | `name` oder `slug` aktualisieren |
| DELETE | `/api/v1/workspaces/{id}` | Arbeitsbereich löschen |

## Webhooks {#webhooks}

Webhooks des Arbeitsbereichs stellen Ereignisse an einen HTTP-Endpunkt zu, signiert mit HMAC-SHA256 in `X-Webhook-Signature: sha256=<hex>`. Sie werden unter `/api/v1/workspaces/{workspace_id}/webhooks` verwaltet.

Ein Webhook kann genau diese 14 Ereignisse abonnieren; jeden anderen Ereignisnamen lehnt die API beim Anlegen oder Aktualisieren eines Webhooks ab:

| Bereich | Ereignisse |
|------|--------|
| Issues | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| Kommentare | `comment.created`, `comment.updated`, `comment.deleted` |
| Labels | `label.added`, `label.removed` |
| Sprints | `sprint.started`, `sprint.completed` |
| KI-Aufgaben | `ai.task_completed`, `ai.task_failed` |

Die Seite **Webhooks** der Web-UI bietet `issue.created`, `issue.updated` und `comment.created` an; die übrigen abonnieren Sie über die API. Jede Zustellung wird einmal gesendet und mit ihren Anfrage-Headern, dem Antwortstatus und dem Body aufgezeichnet; eine automatische Wiederholung gibt es nicht. Zustellungsdatensätze werden unter `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` aufgelistet.

Jede Zustellung trägt die Header `Content-Type: application/json`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`, `X-Webhook-Signature`, `X-Webhook-Event` und `X-Webhook-Delivery`. Endpunkte, die zu privaten oder internen Adressen aufgelöst werden, werden abgelehnt, sofern sie nicht in [`[outbound]`](../configuration/#outbound-requests) aufgeführt sind. [Sylvode Webhook](/de/sylvode-webhook/) ist ein Empfänger, der diese Zustellungen an Agenten weiterleitet.

## MCP-Zugriff

Der MCP-Server und die `sylvode`-CLI handeln innerhalb des Arbeitsbereichs, den `mcp.workspace_id` in der Konfigurationsdatei festlegt, und ein Bot-Token funktioniert nur in seinem eigenen Arbeitsbereich. MCP-Tools wie `projects.list` arbeiten auf diesem Arbeitsbereich; er lässt sich nicht pro Aufruf wählen.

## Nächste Schritte

- [Projekte](./projects) -- Projekte in einem Arbeitsbereich anlegen und verwalten
- [Mitglieder & Berechtigungen](./members) -- Mitglieder, Rollen und Bot-Tokens
