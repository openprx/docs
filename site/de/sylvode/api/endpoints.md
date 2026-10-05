---
title: Endpunkt-Referenz der API
description: "Referenz der zentralen REST-API-Endpunkte von Sylvode unter /api/v1 -- Authentifizierung, Arbeitsbereiche, Mitglieder, Bot-Tokens, Projekte, Issues, Kommentare, Labels, Sprints, Workflows, Governance, KI, Uploads, Webhooks, Suche und Administration."
---

# Endpunkt-Referenz der API

Diese Seite listet die Endpunkte der Kernmodule auf. Sofern nicht anders angegeben, liegen alle Pfade unter `/api/v1`, und alle erfordern eine Authentifizierung, außer wo vermerkt. Formulare, Flow, Plugins, Projekttypen und Szenariovorlagen haben weitere Endpunkte, die hier nicht aufgeführt sind; `apps/api/src/main.rs` registriert jede Route.

Pfadparameter werden als `{name}` geschrieben.

## Authentifizierung

| Methode | Endpunkt | Beschreibung | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | Konto anlegen; nur offen, solange kein Benutzer existiert | Admin-Token nach dem ersten Konto |
| POST | `/api/v1/auth/login` | Anmelden und Tokens erhalten | Nein |
| POST | `/api/v1/auth/refresh` | Token-Paar erneuern | Nein (Refresh-Token) |
| POST | `/api/v1/auth/logout` | Abmelden | -- |
| GET | `/api/v1/auth/me` | Aktueller Benutzer | Ja |
| PUT | `/api/v1/auth/me/profile` | Profil aktualisieren | Ja |
| PUT | `/api/v1/auth/me/password` | Passwort ändern | Ja |
| GET, PUT | `/api/v1/auth/me/preferences` | Benachrichtigungseinstellungen | Ja |

## Arbeitsbereiche

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | Arbeitsbereiche des Benutzers auflisten |
| POST | `/api/v1/workspaces` | Arbeitsbereich anlegen (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | Arbeitsbereich abrufen |
| PUT | `/api/v1/workspaces/{id}` | Arbeitsbereich aktualisieren |
| DELETE | `/api/v1/workspaces/{id}` | Arbeitsbereich löschen |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | Aktivitätsfeed des Arbeitsbereichs |

## Arbeitsbereichsmitglieder

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Mitglieder auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Mitglied hinzufügen (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Rolle eines Mitglieds ändern |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Mitglied entfernen |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Hinzuzufügende Benutzer suchen |

## Bot-Tokens

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Bot-Tokens auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Bot-Token anlegen |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Bot-Token widerrufen |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Bot-Operationsprotokolle |

## Projekte

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Projekte auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Projekt anlegen |
| GET | `/api/v1/projects/{id}` | Projekt abrufen |
| PUT | `/api/v1/projects/{id}` | Projekt aktualisieren |
| DELETE | `/api/v1/projects/{id}` | Projekt löschen |
| GET | `/api/v1/projects/{project_id}/activities` | Aktivitätsfeed des Projekts |
| GET | `/api/v1/projects/{project_id}/board` | Daten des Kanban-Boards |
| GET | `/api/v1/export/project/{id}` | Projekt exportieren |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Projekt importieren |

## Issues (Work Items)

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | Issues auflisten (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | Issue anlegen |
| GET | `/api/v1/issues/{id}` | Issue per UUID abrufen |
| GET | `/api/v1/issues/by-identifier/{identifier}` | Issue per Bezeichner abrufen, zum Beispiel `API-42` |
| PUT | `/api/v1/issues/{id}` | Issue aktualisieren |
| DELETE | `/api/v1/issues/{id}` | Issue löschen |
| GET | `/api/v1/issues/{issue_id}/activities` | Aktivitätsfeed des Issues |
| GET | `/api/v1/my/issues` | Issues des aktuellen Benutzers |

### Issue-Felder (Anlegen/Aktualisieren)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## Kommentare

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | Kommentare zu einem Issue auflisten |
| POST | `/api/v1/issues/{issue_id}/comments` | Kommentar anlegen (`content`, optional `mentions`) |
| PUT | `/api/v1/comments/{id}` | Kommentar aktualisieren |
| DELETE | `/api/v1/comments/{id}` | Kommentar löschen |

## Labels

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Labels des Arbeitsbereichs auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Label anlegen |
| GET | `/api/v1/projects/{project_id}/labels` | Für ein Projekt verfügbare Labels |
| PUT | `/api/v1/labels/{id}` | Label aktualisieren |
| DELETE | `/api/v1/labels/{id}` | Label löschen |
| GET | `/api/v1/issues/{issue_id}/labels` | Labels eines Issues auflisten |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Label zu einem Issue hinzufügen |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Mehrere Labels hinzufügen (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Label von einem Issue entfernen |

## Sprints

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | Sprints auflisten |
| POST | `/api/v1/projects/{project_id}/sprints` | Sprint anlegen |
| PUT | `/api/v1/sprints/{id}` | Sprint aktualisieren |
| DELETE | `/api/v1/sprints/{id}` | Sprint löschen |

## Workflows

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | Workflows auflisten oder anlegen |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | Workflow lesen, aktualisieren oder löschen |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | Zustände auflisten oder hinzufügen |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Zustände neu anordnen |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | Zustand aktualisieren oder löschen |
| PUT | `/api/v1/projects/{project_id}/workflow` | Einem Projekt einen Workflow zuweisen |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Der wirksame Workflow des Projekts |

## Vorschläge

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | Vorschläge auflisten (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | Vorschlag anlegen |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | Vorschlag lesen, aktualisieren oder löschen (Aktualisieren und Löschen nur im Status `draft`) |
| POST | `/api/v1/proposals/{id}/submit` | Entwurf einreichen (Autor) |
| POST | `/api/v1/proposals/{id}/start-voting` | Abstimmung starten (Autor) |
| POST | `/api/v1/proposals/{id}/archive` | Archivieren (Autor oder Admin) |
| GET, POST | `/api/v1/proposals/{id}/votes` | Stimmen auflisten oder eine Stimme abgeben (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | Eigene Stimme zurückziehen |
| GET, POST | `/api/v1/proposals/{id}/comments` | Kommentare zum Vorschlag auflisten oder hinzufügen |
| GET, POST | `/api/v1/proposals/{id}/issues` | Issues auflisten oder verknüpfen |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | Verknüpfung eines Issues lösen |
| GET | `/api/v1/proposals/{id}/decision` | Die Entscheidung zum Vorschlag |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | Zeitleiste und Kette |

## Veto

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | Veto lesen, einlegen oder zurückziehen |
| POST | `/api/v1/proposals/{id}/veto/escalation` | Veto eskalieren (Autor des Vorschlags) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | Über eine Eskalation abstimmen (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | Veto-Berechtigte auflisten, ernennen oder abberufen |

## Governance und Entscheidungen

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET, PUT | `/api/v1/governance/config` | Governance-Konfiguration pro Projekt (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | Governance-Audit-Logs |
| GET | `/api/v1/decisions` | Entscheidungen auflisten |
| GET | `/api/v1/decisions/{id}` | Entscheidung abrufen |
| GET | `/api/v1/decisions/analytics` | Auswertung der Entscheidungen |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | Wirkungsprüfung eines Vorschlags |
| GET | `/api/v1/impact-reviews` | Wirkungsprüfungen auflisten |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | Vorschlagsvorlagen |

## Vertrauenspunkte

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | Vertrauenspunkte auflisten |
| GET | `/api/v1/trust-scores/{user_id}` | Vertrauenspunkte eines Benutzers |
| GET | `/api/v1/trust-scores/{user_id}/history` | Punkteverlauf eines Benutzers |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | Punkte eines Benutzers in einer Domäne |
| GET, POST | `/api/v1/trust-scores/appeals` | Einsprüche auflisten oder einlegen (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | Einspruch lesen, prüfen oder löschen |

## KI-Teilnehmer und Aufgaben

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | KI-Teilnehmer auflisten oder registrieren |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | KI-Teilnehmer lesen, aktualisieren oder entfernen |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | Statistiken eines KI-Teilnehmers |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | KI-Aufgaben auflisten oder anlegen |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | Fortschritt einer Aufgabe melden |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | Aufgabe abschließen |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | Aufgabe als fehlgeschlagen melden |

## Datei-Upload

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| POST | `/api/v1/upload` | Datei hochladen (`multipart/form-data`, Feld `file`, höchstens 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | Hochgeladene Datei herunterladen |

Zulässige Endungen: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## Webhooks

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | Webhooks auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | Webhook anlegen (`url`, `events`; optional `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Webhook abrufen |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Webhook aktualisieren |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Webhook löschen |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | Zustellungsdatensätze |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | Ein einzelner Zustellungsdatensatz |

`events` akzeptiert genau diese 14 Namen: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. Siehe [Webhooks des Arbeitsbereichs](../workspace/#webhooks).

## Benachrichtigungen

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | Benachrichtigungen auflisten |
| GET | `/api/v1/notifications/unread-count` | Anzahl ungelesener |
| PATCH oder PUT | `/api/v1/notifications/{id}/read` | Eine als gelesen markieren |
| PATCH oder PUT | `/api/v1/notifications/read-all` | Alle als gelesen markieren |
| DELETE | `/api/v1/notifications/{id}` | Benachrichtigung löschen |

## Suche

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | Teilstringsuche über Issues, Projekte und Kommentare (`type`, `limit`) |

## Administration

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET, POST | `/api/v1/admin/users` | Benutzer auflisten oder anlegen (Systemadministrator) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | Benutzer lesen, aktualisieren oder löschen (Systemadministrator) |
| PATCH | `/api/v1/admin/users/{id}/status` | Benutzer aktivieren oder deaktivieren |
| PUT | `/api/v1/admin/users/{id}/password` | Passwort eines Benutzers zurücksetzen |
| GET | `/api/v1/admin/stats` | Systemstatistiken |

## Health

Diese beiden Pfade liegen außerhalb von `/api/v1`.

| Methode | Endpunkt | Beschreibung | Auth |
|--------|----------|-------------|------|
| GET | `/health` | Liveness | Nein |
| GET | `/ready` | Readiness, einschließlich eines Datenbank-Pings | Nein |

## Nächste Schritte

- [Authentifizierung](./authentication) -- Tokens
- [API-Überblick](./index) -- Antwortformat und Konventionen
- [MCP-Server](../mcp-server/) -- KI-freundliche Schnittstelle
