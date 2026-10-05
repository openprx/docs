---
title: Schnellstart
description: "Sylvode starten, den ersten Administrator anlegen und den ersten Arbeitsbereich, das erste Projekt und die ersten Issues erstellen."
---

# Schnellstart

Diese Anleitung führt Sie durch den Start von Sylvode und das Anlegen Ihres ersten Arbeitsbereichs, Projekts und Ihrer ersten Issues. Sie setzt voraus, dass Sie die [Installation](./installation) mit Docker Compose abgeschlossen haben, sodass die API unter `http://localhost:8081` und die Web-UI unter `http://localhost:3000` erreichbar ist.

## Schritt 1: Sylvode starten

Im Repository-Verzeichnis:

```bash
bash scripts/start.sh
```

Das Skript wartet, bis API, MCP-Server und Frontend antworten, und gibt dann die Dienst-URLs und die Ausgabe von `docker compose ps` aus. Die Dienste können Sie jederzeit erneut prüfen:

```bash
docker compose ps
```

## Schritt 2: Ersten Administrator anlegen

Die Web-UI hat eine Anmeldeseite, aber keine Registrierungsseite. Solange die Datenbank überhaupt keine Benutzer enthält, legt `POST /api/v1/auth/register` das erste Konto ohne Authentifizierung an und gibt ihm die Systemrolle `admin`:

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`, `name` und `password` sind erforderlich, und das Passwort muss mindestens 8 Zeichen lang sein.

::: warning Nur das erste Konto ist offen
Sobald ein Benutzer existiert, verlangt derselbe Endpunkt das Bearer-Token eines Systemadministrators und legt gewöhnliche `user`-Konten an. Legen Sie das erste Konto an, bevor die API für andere erreichbar ist. Administratoren legen weitere Konten in der Web-UI unter **Admin → Users** an.
:::

Für eine befüllte Demo legt `scripts/bootstrap-restaurant-demo.sh` stattdessen ein Demokonto, einen Arbeitsbereich, ein Projekt `restaurant_ordering_default` mit Beispieldatensätzen und ein Bot-Token des Arbeitsbereichs an. Nicht lokale API-URLs lehnt es ab, sofern nicht `OPENPR_DEMO_ALLOW_REMOTE=1` gesetzt ist.

## Schritt 3: Anmelden und Arbeitsbereich anlegen

Öffnen Sie `http://localhost:3000`, melden Sie sich mit dem Konto aus Schritt 2 an und legen Sie einen Arbeitsbereich an:

1. Öffnen Sie **Workspace** und wählen Sie das Anlegen eines Arbeitsbereichs.
2. Geben Sie einen Namen ein. Der Slug wird aus dem Namen erzeugt und kann bearbeitet werden.
3. Bestätigen Sie.

Ein Arbeitsbereich ist der oberste Container für Projekte, Mitglieder, Labels und Bot-Tokens. Der Benutzer, der ihn anlegt, wird sein **Owner**.

## Schritt 4: Projekt anlegen

Legen Sie im Arbeitsbereich ein Projekt an:

1. Geben Sie einen Namen und einen Projektschlüssel ein (zum Beispiel `API`). Der Schlüssel darf nur Großbuchstaben und Ziffern enthalten.
2. Wählen Sie einen Projekttyp.
3. Bestätigen Sie.

Issue-Bezeichner setzen sich aus dem Projektschlüssel und einer fortlaufenden Nummer pro Projekt zusammen, zum Beispiel `API-1`, `API-2`.

## Schritt 5: Issues anlegen

Öffnen Sie das Projekt und legen Sie ein Issue mit einem Titel und optional Beschreibung, Zustand, Priorität, Bearbeiter und Fälligkeitsdatum an. Issues lassen sich auch über die REST-API anlegen:

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "title": "Set up CI pipeline",
    "state": "todo",
    "priority": "high"
  }'
```

Das `access_token` liefert `POST /api/v1/auth/login` (siehe [Authentifizierung](../api/authentication)). Fehlt `state`, wird der Standardzustand des Projekts verwendet; fehlt `priority`, ist sie `medium`.

## Schritt 6: Kanban-Board verwenden

Öffnen Sie die Ansicht **Board** des Projekts. Issues sind in einer Spalte pro Workflow-Zustand angeordnet. Mit dem eingebauten Workflow sind das:

| Spalte | Zustand |
|--------|-------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

Projekte können stattdessen einen eigenen Workflow verwenden; siehe [Workflow-Zustände](../issues/workflow).

## Schritt 7: Teammitglieder hinzufügen

Mitglieder sind bestehende Benutzerkonten. Öffnen Sie **Workspace → Members**, suchen Sie einen Benutzer, wählen Sie eine Rolle und fügen Sie ihn hinzu.

| Rolle | Wie zugewiesen |
|------|--------------|
| `owner` | Der Ersteller des Arbeitsbereichs. Die Rolle des Owners kann nicht geändert werden. |
| `admin` | Beim Hinzufügen oder Bearbeiten eines Mitglieds gewählt. Admins verwalten Mitglieder und Arbeitsbereichseinstellungen. |
| `member` | Beim Hinzufügen oder Bearbeiten eines Mitglieds gewählt. |

Die genauen Regeln finden Sie unter [Mitglieder & Berechtigungen](../workspace/members).

## Schritt 8: KI-Assistenten verbinden (optional)

1. Legen Sie ein Bot-Token für den MCP-stdio-Transport an. Ein Bot-Token ist an den Transport gebunden, über den es verwendet wird, und in der Web-UI angelegte Tokens sind für die direkte REST-Nutzung gedacht. Legen Sie dieses daher als Owner oder Admin des Arbeitsbereichs über die API an:

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   Die Antwort enthält das unverschlüsselte `token` genau einmal; kopieren Sie es.
2. Tragen Sie das Token und die Arbeitsbereichs-ID in den Abschnitt `[mcp]` einer Sylvode-Konfigurationsdatei ein:

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. Richten Sie Ihren MCP-Client mit dieser Datei auf das Binary `mcp-server` aus. Für Claude Desktop:

   ```json
   {
     "mcpServers": {
       "sylvode": {
         "command": "/path/to/mcp-server",
         "args": ["serve", "--config", "/absolute/path/to/config/sylvode.toml"]
       }
     }
   }
   ```

Das Binary `mcp-server` liest keine Umgebungsvariablen, daher gibt es keinen `env`-Block; verwenden Sie einen absoluten Pfad, weil der Client das Arbeitsverzeichnis bestimmt. Der Assistent kann dann Projekte auflisten, Issues anlegen, Sprints verwalten und die übrigen MCP-Tools aufrufen. Die Transporte HTTP und SSE beschreibt [MCP-Server](../mcp-server/).

## Wie geht es weiter?

- [Arbeitsbereichsverwaltung](../workspace/) -- Arbeitsbereiche, Projekte und Mitglieder
- [Issues & Workflow](../issues/) -- Issue-Felder und Zustände
- [Sprint-Planung](../issues/sprints) -- Sprints
- [Governance-Center](../governance/) -- Vorschläge, Abstimmungen und Vertrauenspunkte
- [API-Referenz](../api/) -- REST-API
- [MCP-Server](../mcp-server/) -- MCP-Transporte und Tools
- [CLI](../cli/) -- Das Kommandozeilenwerkzeug `sylvode`
