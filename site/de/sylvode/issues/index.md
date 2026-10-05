---
title: Issues & Tracking
description: "Sylvode-Issues (Work Items) sind die zentrale Arbeitseinheit. Verfolgen Sie Aufgaben, Fehler und Funktionen mit Zuständen, Prioritäten, Bearbeitern, Sprints, Labels und Kommentaren."
---

# Issues & Tracking

Issues, auch Work Items genannt, sind die zentrale Arbeitseinheit in Sylvode. Sie stehen für Aufgaben, Fehler, Funktionen oder jedes andere verfolgbare Arbeitspaket innerhalb eines Projekts.

## Issue-Felder

| Feld | API-Name | Erforderlich | Beschreibung |
|-------|----------|----------|-------------|
| Titel | `title` | Ja | Kurze Beschreibung der Arbeit |
| Beschreibung | `description` | Nein | Ausführlichere Beschreibung |
| Zustand | `state` | Nein | Ein Zustand des wirksamen Workflows des Projekts (siehe [Workflow](./workflow)); Standard ist der Standardzustand des Projekts |
| Priorität | `priority` | Nein | `low`, `medium`, `high` oder `urgent`; Standard ist `medium` |
| Bearbeiter | `assignee_id` | Nein | Für das Issue verantwortlicher Benutzer, Mensch oder Bot |
| Sprint | `sprint_id` | Nein | Sprint, zu dem das Issue gehört |
| Fälligkeitsdatum | `due_at` | Nein | Angestrebtes Abschlussdatum |
| Labels | -- | Nein | Werden über die Label-Endpunkte hinzugefügt (siehe [Labels](./labels)) |

## Issue-Bezeichner

Jedes Issue hat einen menschenlesbaren Bezeichner aus dem Projektschlüssel und einer fortlaufenden Nummer pro Projekt:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` und das MCP-Tool `work_items.get_by_identifier` suchen ein Issue anhand seines Bezeichners.

## Issues anlegen

### Über die Web-UI

1. Öffnen Sie die Ansicht **Issues** Ihres Projekts.
2. Legen Sie ein Issue an und füllen Sie den Titel und optionale Felder aus.
3. Speichern Sie.

### Über die REST-API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Implement user settings page",
    "description": "Add a settings page where users can update their profile.",
    "state": "todo",
    "priority": "medium",
    "assignee_id": "<user_uuid>"
  }'
```

### Über MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Implement user settings page",
      "state": "todo",
      "priority": "medium"
    }
  }
}
```

### Über die CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## Kommentare

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

Kommentare können `mentions` (Benutzer-UUIDs) enthalten. Sie sind außerdem über die MCP-Tools `comments.create`, `comments.list` und `comments.delete` sowie über `sylvode comments list|create` verfügbar.

## Aktivitätsfeed

Änderungen werden in Aktivitätsfeeds aufgezeichnet, die pro Issue, pro Projekt und pro Arbeitsbereich lesbar sind:

| Endpunkt | Umfang |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | Ein Issue |
| `GET /api/v1/projects/{project_id}/activities` | Ein Projekt |
| `GET /api/v1/workspaces/{workspace_id}/activities` | Ein Arbeitsbereich |

## Datei-Uploads

`POST /api/v1/upload` akzeptiert `multipart/form-data` mit einem Feld `file`, bis zu 50 MB:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

Oder über MCP, mit base64-codiertem Inhalt:

```json
{
  "method": "tools/call",
  "params": {
    "name": "files.upload",
    "arguments": {
      "filename": "screenshot.png",
      "content_base64": "<base64_encoded_content>"
    }
  }
}
```

Zulässige Endungen: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. Die MCP-Tools `work_items.create`, `work_items.update` und `comments.create` akzeptieren ein Argument `attachments`.

## Suche

`GET /api/v1/search` findet Issues (Titel und Beschreibung), Projekte (Name, Schlüssel und Beschreibung) und Kommentare per Teilstringvergleich ohne Beachtung der Groß-/Kleinschreibung:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` ist `issue`, `project` oder `comment` (alle drei, wenn weggelassen), und `limit` ist standardmäßig 50 bei einem Maximum von 100. Das MCP-Tool `search.all` und `sylvode search <QUERY>` verwenden dieselbe Suche; `work_items.search` durchsucht Work Items in allen Projekten, auf die der Aufrufer zugreifen kann.

## MCP-Tools

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | Issues eines Projekts auflisten, mit Filtern und Paginierung |
| `work_items.get` | `work_item_id` | Issue per UUID abrufen |
| `work_items.get_by_identifier` | `identifier` | Issue per Bezeichner abrufen (zum Beispiel `API-42`) |
| `work_items.create` | `project_id`, `title` | Issue anlegen |
| `work_items.update` | `work_item_id` | Issue aktualisieren |
| `work_items.delete` | `work_item_id` | Issue löschen |
| `work_items.search` | `query` | Issues durchsuchen |
| `comments.create` | `work_item_id`, `content` | Kommentar hinzufügen |
| `comments.list` | `work_item_id` | Kommentare auflisten |
| `comments.delete` | `comment_id` | Kommentar löschen |
| `files.upload` | `filename`, `content_base64` | Datei hochladen |

## Nächste Schritte

- [Workflow-Zustände](./workflow) -- Der Lebenszyklus eines Issues
- [Sprint-Planung](./sprints) -- Issues in Sprints organisieren
- [Labels](./labels) -- Issues kategorisieren
