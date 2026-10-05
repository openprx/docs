---
title: Mitglieder & Berechtigungen
description: "Mitglieder, Rollen und Bot-Tokens eines Arbeitsbereichs in Sylvode verwalten. Arbeitsbereichsrollen owner, admin und member; Bot-Tokens mit den Berechtigungen read, write und admin, gebunden an einen Transport."
---

# Mitglieder & Berechtigungen

Sylvode kennt zwei Ebenen von Rollen:

- **Systemrollen** am Benutzerkonto: `admin` oder `user`. Das erste angelegte Konto wird `admin`; Systemadministratoren verwalten Benutzerkonten unter **Admin → Users**.
- **Arbeitsbereichsrollen** an jeder Mitgliedschaft: `owner`, `admin` oder `member`.

## Arbeitsbereichsrollen

| Rolle | Wie sie vergeben wird | Was sie darf |
|------|--------------------|----------------|
| **owner** | Der Benutzer, der den Arbeitsbereich angelegt hat | Alles, was ein Admin darf, sowie `admin`-Rollen vergeben oder ändern. Die Rolle des Owners kann nicht geändert und der Owner nicht entfernt werden. |
| **admin** | Beim Hinzufügen oder Bearbeiten eines Mitglieds gewählt | Mitglieder hinzufügen und entfernen, `member`-Rollen ändern, Bot-Tokens anlegen und widerrufen, Einstellungen des Arbeitsbereichs aktualisieren. Ein Admin kann die Rolle `admin` nicht vergeben und keinen anderen Admin ändern. |
| **member** | Beim Hinzufügen oder Bearbeiten eines Mitglieds gewählt | In den Projekten des Arbeitsbereichs arbeiten. Members können keine Mitglieder hinzufügen oder entfernen. |

## Mitglieder hinzufügen

Mitglieder sind bestehende Benutzerkonten; die Web-UI hat keine Einladung per E-Mail. Öffnen Sie **Workspace → Members**, suchen Sie einen Benutzer nach Name oder E-Mail, wählen Sie `admin` oder `member` und fügen Sie ihn hinzu. Ein Benutzer ohne Konto muss zuerst von einem Systemadministrator unter **Admin → Users** angelegt werden.

## Mitglieder verwalten

In der Mitgliederliste können Sie die Rolle eines Mitglieds zwischen `admin` und `member` wechseln (gemäß den obigen Regeln) und ein Mitglied entfernen.

## Benutzertypen

Benutzerkonten haben einen Entitätstyp:

| Typ | Beschreibung | Angelegt durch |
|------|-------------|------------|
| `human` | Eine Person, die sich mit E-Mail und Passwort anmeldet | Die erste Registrierung oder einen Systemadministrator |
| `bot` | Die Identität hinter einem Bot-Token | Das Anlegen eines Bot-Tokens |

Das Anlegen eines Bot-Tokens legt zugleich einen Bot-Benutzer mit dem Anzeigenamen des Tokens an. Er erscheint in Aktivitätsfeeds und Audit-Logs, und Bot-Benutzer können sich nicht mit einem Passwort anmelden.

## Bot-Tokens {#bot-tokens}

Mit Bot-Tokens können KI-Assistenten, der MCP-Server, die `sylvode`-CLI und andere Werkzeuge die API aufrufen. Jedes Token:

- hat das Präfix `opr_` und wird nur einmal angezeigt, beim Anlegen;
- gehört zu einem Arbeitsbereich;
- trägt **Berechtigungen**: `read` (sichere HTTP-Methoden), `write` (ergänzt die unsicheren Methoden) oder `admin` (gilt zusätzlich als Arbeitsbereichsadministrator); jede schließt die vorherigen ein, Standard ist `read`;
- ist an eine **Transportschnittstelle** gebunden: `rest` (der Standard), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` oder `cli_tools_call`. Die API lehnt ein Token ab, das über einen anderen Transport vorgelegt wird als den, für den es angelegt wurde;
- kann einen Ablaufzeitpunkt haben.

Nur Owner und Admins eines Arbeitsbereichs können Bot-Tokens anlegen oder widerrufen.

### Bot-Token anlegen

In der Web-UI legt **Workspace → Members** Tokens mit Anzeigename und Berechtigungen an. Diese Tokens verwenden die Standardschnittstelle `rest` und sind daher für direkte Aufrufe der REST-API gedacht.

Für den MCP-Server oder die CLI legen Sie das Token über die API an und wählen die Schnittstelle, mit der es verwendet wird -- `mcp_stdio` für einen stdio-MCP-Client, `mcp_http` oder `mcp_sse` für einen Client eines gemeinsam genutzten MCP-Servers, `cli` für die `sylvode`-CLI:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

Die Antwort enthält das unverschlüsselte `token` genau einmal. Kopieren Sie es sofort.

### Bot-Tokens verwenden

Ein Token für den MCP-stdio-Transport oder die CLI gehört in den Abschnitt `[mcp]` der Konfigurationsdatei:

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

Ein Client eines gemeinsam genutzten HTTP- oder SSE-MCP-Servers sendet sein eigenes Token in `Authorization: Bearer opr_...`. Ein `rest`-Token wird direkt gegen die API verwendet:

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## API-Referenz

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Mitglieder auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Mitglied hinzufügen (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Rolle eines Mitglieds ändern (`role`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Mitglied entfernen |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Hinzuzufügende Benutzer suchen (`search`, `limit`) |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Bot-Tokens auflisten |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Bot-Token anlegen (`name`; optional `permissions`, `transport_surface`, `expires_at`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Bot-Token widerrufen |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Bot-Operationsprotokolle (nur Metadaten) auflisten |

## MCP-Tools

| Tool | Beschreibung |
|------|-------------|
| `members.list` | Mitglieder des Arbeitsbereichs und ihre Rollen auflisten |
| `bot_operation_logs.list` | Bot-Operationsprotokolle (nur Metadaten) auflisten |

## Nächste Schritte

- [Arbeitsbereichsverwaltung](./index) -- Konfiguration des Arbeitsbereichs
- [MCP-Server](../mcp-server/) -- Bot-Tokens mit KI-Assistenten verwenden
