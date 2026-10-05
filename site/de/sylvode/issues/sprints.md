---
title: Sprint-Verwaltung
description: "Arbeit in zeitlich begrenzten Iterationen mit Sylvode-Sprints planen und verfolgen. Sprints anlegen, Issues zuweisen und Sprints durch ihre Status führen."
---

# Sprint-Verwaltung

Sprints sind zeitlich begrenzte Iterationen, um Arbeit zu organisieren und zu verfolgen. Jeder Sprint gehört zu einem Projekt und hat einen Namen, optionale Daten und einen Status. In der Web-UI werden Sprints in der Ansicht **Cycles** des Projekts verwaltet.

## Sprint anlegen

### Über die API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### Über MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## Sprint-Felder

| Feld | API-Name | Erforderlich | Beschreibung |
|-------|----------|----------|-------------|
| Name | `name` | Ja | Name des Sprints (zum Beispiel „Sprint 1“) |
| Beschreibung | `description` | Nein | Sprint-Ziel oder Notizen |
| Startdatum | `start_date` | Nein | Startdatum des Sprints |
| Enddatum | `end_date` | Nein | Enddatum des Sprints |
| Status | `status` | Nein | `planned` (Standard), `active`, `completed` oder `cancelled` |

Der Status wird beim Anlegen oder Aktualisieren eines Sprints ausdrücklich gesetzt. Wechselt der Status eines Sprints zu `active`, wird das Webhook-Ereignis `sprint.started` ausgelöst, ein Wechsel zu `completed` löst `sprint.completed` aus.

## Issues Sprints zuweisen

Setzen Sie die `sprint_id` des Issues:

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

Die MCP-Tools `work_items.create` und `work_items.update` akzeptieren ebenfalls `sprint_id`.

## Sprint-Endpunkte

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | Sprint anlegen |
| GET | `/api/v1/projects/{project_id}/sprints` | Sprints des Projekts auflisten |
| PUT | `/api/v1/sprints/{id}` | Sprint aktualisieren, einschließlich seines Status |
| DELETE | `/api/v1/sprints/{id}` | Sprint löschen |

## Ablauf der Sprint-Planung

Ein typischer Zyklus:

1. **Sprint anlegen** mit Start- und Enddatum; er beginnt als `planned`.
2. **Backlog prüfen** und bei den aufzunehmenden Issues `sprint_id` setzen.
3. **Prioritäten und Bearbeiter festlegen** für die Issues des Sprints.
4. **Sprint starten**, indem Sie seinen Status auf `active` setzen.
5. **Fortschritt verfolgen** auf dem Board.
6. **Sprint abschließen**, indem Sie seinen Status auf `completed` setzen.

## MCP-Tools

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | Sprints eines Projekts auflisten |
| `sprints.create` | `project_id`, `name` | Sprint anlegen; optional `description`, `start_date`, `end_date`, `status` |
| `sprints.update` | `sprint_id` | Name, Daten oder Status aktualisieren |
| `sprints.delete` | `sprint_id` | Sprint löschen |

Die CLI bietet `sylvode sprints list --project <PROJECT>`.

## Nächste Schritte

- [Workflow-Zustände](./workflow) -- Issue-Zustände
- [Labels](./labels) -- Issues kategorisieren
- [Issues-Überblick](./index) -- Issue-Felder
