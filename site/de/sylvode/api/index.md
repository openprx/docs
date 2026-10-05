---
title: REST-API-Überblick
description: "Sylvode stellt unter /api/v1 eine REST-API für Arbeitsbereiche, Projekte, Issues, Governance, Formulare, Flow und mehr bereit. Antwort-Umschlag, Fehlercodes, Paginierung und Health-Checks."
---

# REST-API-Überblick

Sylvode bietet eine mit **Rust** und **Axum** gebaute REST-API. Jede Route liegt unter `/api/v1`, dazu kommen die unversionierten `/health` und `/ready`. Anfragen und Antworten sind JSON, und Anfragen authentifizieren sich mit einem JWT-Access-Token oder einem Bot-Token des Arbeitsbereichs.

## Basis-URL

```
http://localhost:8081/api/v1
```

`8081` ist der API-Port, den der mitgelieferte Compose-Stack veröffentlicht, und zugleich der Standard-Listen-Port der API selbst. Das nginx des Frontends leitet `/api` an die API weiter, sodass dieselbe API hinter dem Frontend unter `http://localhost:3000/api/v1` erreichbar ist; Produktionsbereitstellungen stellen sie meist über die URL des Frontends bereit.

## Antwortformat

Antworten verwenden einen einheitlichen JSON-Umschlag.

### Erfolg

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### Fehler

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning HTTP-Status
Fehler werden im Umschlag gemeldet. Der HTTP-Status einer API-Antwort ist sowohl bei Erfolg als auch bei Fehlern `200`; prüfen Sie daher `code` statt des HTTP-Status.
:::

Fehlercodes im Umschlag:

| Code | Bedeutung |
|------|---------|
| 400 | Ungültige Anfrage (Validierungsfehler) |
| 401 | Nicht autorisiert (Token fehlt oder ist ungültig) |
| 403 | Verboten (unzureichende Berechtigungen) |
| 404 | Nicht gefunden |
| 409 | Konflikt (zum Beispiel eine bereits registrierte E-Mail-Adresse) |
| 500 | Interner oder Datenbankfehler |

Flow und andere neuere Endpunkte ergänzen den Fehlerumschlag um eine stabile Zeichenkette `error_code` und, wo sinnvoll, ein Objekt `details`.

## API-Kategorien

Alle Pfade sind relativ zu `/api/v1`:

| Kategorie | Pfade | Beschreibung |
|----------|-------|-------------|
| [Authentifizierung](./authentication) | `/auth/*` | Registrierung, Anmeldung, Refresh, Abmeldung, aktueller Benutzer |
| Admin | `/admin/*` | Benutzerverwaltung und Statistiken (Systemadministratoren) |
| Arbeitsbereiche und Mitglieder | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | Arbeitsbereiche, Mitglieder, Benutzersuche |
| Bot-Tokens | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | Verwaltung von Bot-Tokens und Operationsprotokolle |
| Projekte | `/workspaces/{id}/projects`, `/projects/{id}` | Projekt-CRUD, Ressourcen, Kontext, Plugins |
| Issues | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | Issue-CRUD, Kommentare, Labels, Aktivitäten |
| Board | `/projects/{id}/board` | Daten des Kanban-Boards |
| Workflows | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | Eigene Workflows |
| Sprints | `/projects/{id}/sprints`, `/sprints/{id}` | Sprint-CRUD |
| Labels | `/workspaces/{id}/labels`, `/labels/{id}` | Label-CRUD |
| Suche | `/search` | Teilstringsuche über Issues, Projekte und Kommentare |
| Governance | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | Governance-Center |
| KI | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | KI-Teilnehmer, Aufgaben und Callbacks |
| Formulare | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | Universelle Formulare |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Flow-Objekte und Zusammenarbeit |
| Dateien | `/upload`, `/uploads/*` | Hoch- und Herunterladen von Dateien |
| Webhooks | `/workspaces/{id}/webhooks/*` | Webhook-CRUD und Zustellungsdatensätze |
| Benachrichtigungen | `/notifications/*` | Benachrichtigungen in der Anwendung |

Die Endpunkte der Kernmodule finden Sie in der [Endpunkt-Referenz](./endpoints).

## Content-Type

`POST`-, `PUT`- und `PATCH`-Anfragen senden `Content-Type: application/json`, mit Ausnahme von Datei-Uploads, die `multipart/form-data` verwenden.

## Paginierung

Paginierte Listen-Endpunkte nehmen `page` und `per_page` entgegen:

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

Bei Issues ist `per_page` standardmäßig 15 und auf 100 begrenzt.

## Suche

Der Such-Endpunkt findet Issues, Projekte und Kommentare per Teilstringvergleich ohne Beachtung der Groß-/Kleinschreibung:

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## Health-Checks

Zwei Endpunkte benötigen keine Authentifizierung:

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## Nächste Schritte

- [Authentifizierung](./authentication) -- JWT-Authentifizierung und Bot-Tokens
- [Endpunkt-Referenz](./endpoints) -- Liste der Endpunkte
- [MCP-Server](../mcp-server/) -- KI-freundliche Schnittstelle mit 140 Tools
