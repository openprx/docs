---
title: Workflow-Zustände
description: "Sylvode-Issues folgen einem Workflow. Erfahren Sie mehr über die eingebauten Zustände, eigene Workflows, die Ermittlung des wirksamen Workflows und das Kanban-Board."
---

# Workflow-Zustände

Jedes Issue in Sylvode hat einen **Zustand**, der seine Position in einem Workflow angibt. Das Kanban-Board zeigt eine Spalte pro Zustand.

Sylvode bringt einen eingebauten System-Workflow mit vier Zuständen mit und unterstützt eigene Workflows. Der Workflow, der für ein Projekt gilt -- sein **wirksamer Workflow** --, wird zuerst beim Projekt, dann beim Arbeitsbereich und zuletzt beim Systemstandard gesucht.

## Eingebaute Zustände

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| Zustand | Schlüssel | Kategorie | Anfangszustand | Endzustand |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | ja | nein |
| Todo | `todo` | `active` | nein | nein |
| In Progress | `in_progress` | `active` | nein | nein |
| Done | `done` | `done` | nein | ja |

Der Standard-Workflow des Systems kann nicht geändert werden. Legen Sie einen eigenen Workflow an, um Zustände zu ändern. Seine Kategorie `done` wird von der Migration gesetzt, die ihn anlegt; selbst angelegte Zustände wählen aus den unter [Eigene Workflows](#custom-workflows) aufgeführten Kategorien.

## Zustandsänderungen

Die API prüft nur, ob der neue Zustand zum wirksamen Workflow des Projekts gehört; sie schränkt nicht ein, welcher Zustand auf welchen folgen darf. Jeder Zustand kann von jedem anderen aus gesetzt werden.

Wird ein Zustand gesendet, der nicht zum wirksamen Workflow gehört, wird die Anfrage mit einem Fehlerumschlag abgelehnt, dessen `code` `400` ist und dessen Meldung die zulässigen Zustände aufzählt (`state must be one of: ...`).

## Eigene Workflows {#custom-workflows}

Der wirksame Workflow eines Projekts wird in dieser Reihenfolge ermittelt:

```
Project workflow  >  Workspace workflow  >  System default
```

Workflows werden pro Arbeitsbereich angelegt und Projekten zugewiesen; die REST-API hat keinen Endpunkt, der einem ganzen Arbeitsbereich einen Workflow zuweist. Eigene Workflows werden in den Tabellen `workflows` und `workflow_states` gespeichert (Migration `0024_workflow_config.sql`).

Jeder Zustand hat diese Eigenschaften:

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `key` | string | Maschinenlesbarer Bezeichner (zum Beispiel `in_review`), eindeutig innerhalb des Workflows |
| `display_name` | string | Menschenlesbarer Name (zum Beispiel „In Review“) |
| `category` | string | `unstarted`, `active`, `completed` oder `cancelled` (Standard `active`) |
| `position` | integer | Anzeigereihenfolge, eindeutig innerhalb des Workflows |
| `color` | string | Farbe des Zustandsabzeichens |
| `is_initial` | boolean | Ob dies der Standardzustand für neue Issues ist |
| `is_terminal` | boolean | Ob dieser Zustand den Abschluss darstellt |

### Eigenen Workflow über die API anlegen

**Schritt 1 -- Workflow im Arbeitsbereich anlegen:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**Schritt 2 -- Zustände zum Workflow hinzufügen:**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**Schritt 3 -- Workflow einem Projekt zuweisen:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

Mit `"workflow_id": null` wird der projekteigene Workflow entfernt, sodass wieder der Workflow des Arbeitsbereichs oder des Systems gilt.

### Workflow-Endpunkte

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | Workflow anlegen (`name`, optional `description`) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | Workflows auflisten |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | Workflow lesen, aktualisieren oder löschen |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | Zustände auflisten oder hinzufügen |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Zustände neu anordnen (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | Zustand aktualisieren oder löschen |
| PUT | `/api/v1/projects/{project_id}/workflow` | Einem Projekt einen Workflow zuweisen (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Den wirksamen Workflow des Projekts lesen |

Die Web-UI verwaltet Workflows unter **Workspace → Workflows**.

### Beispiel: Engineering-Workflow mit 6 Zuständen

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| Zustand | Schlüssel | Kategorie | Anfangszustand | Endzustand |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | ja | nein |
| Todo | `todo` | `unstarted` | nein | nein |
| In Progress | `in_progress` | `active` | nein | nein |
| In Review | `in_review` | `active` | nein | nein |
| QA | `qa` | `active` | nein | nein |
| Done | `done` | `completed` | nein | ja |

## Kanban-Board

Die Ansicht **Board** des Projekts zeigt die Issues als Karten in einer Spalte pro Zustand des wirksamen Workflows, in der Reihenfolge der Zustände. `GET /api/v1/projects/{project_id}/board` liefert die Board-Daten.

## Zustand über die API ändern

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## Zustand über MCP ändern

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## Prioritätsstufen

| Priorität | Wert |
|----------|-------|
| Niedrig | `low` |
| Mittel | `medium` (Standard) |
| Hoch | `high` |
| Dringend | `urgent` |

## Nächste Schritte

- [Sprint-Planung](./sprints) -- Issues in Sprints organisieren
- [Labels](./labels) -- Issues kategorisieren
- [Issues-Überblick](./index) -- Issue-Felder
