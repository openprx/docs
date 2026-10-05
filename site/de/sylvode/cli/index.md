---
title: CLI-Referenz
description: "Befehlszeilenschnittstelle für Sylvode. Projekte, Issues, Kommentare, Labels und Sprints direkt vom Terminal aus verwalten."
---

# CLI-Referenz

Sylvode enthält eine Befehlszeilenschnittstelle, die in das `mcp-server`-Binary integriert ist. Neben dem Betrieb des MCP-Servers bietet sie Befehle zur Verwaltung von Projekten, Work Items, Kommentaren, Labels, Sprints und mehr direkt vom Terminal aus.

## Installation

Die CLI ist als Teil des `mcp-server`-Crates verfügbar. Nach dem Erstellen heißt das Binary `mcp-server`.

```bash
cargo build --release -p mcp-server
```

## Globale Flags

Diese Flags gelten für alle Befehle:

| Flag | Beschreibung | Standard |
|------|-------------|---------|
| `--api-url <URL>` | API-Server-Endpunkt | `http://localhost:8080` |
| `--bot-token <TOKEN>` | Authentifizierungstoken (Präfix `opr_`) | -- |
| `--workspace-id <UUID>` | Arbeitsbereichskontext für Operationen | -- |
| `--format json\|table` | Ausgabeformat | `table` |

Diese können auch über Umgebungsvariablen gesetzt werden:

```bash
export OPENPR_API_URL=http://localhost:8080
export OPENPR_BOT_TOKEN=opr_your_token_here
export OPENPR_WORKSPACE_ID=your-workspace-uuid
```

## Befehle

### serve -- MCP-Server starten

Den MCP-Server für die KI-Tool-Integration ausführen.

```bash
# HTTP-Transport (Standard)
mcp-server serve --transport http --port 8090

# Stdio-Transport (für direkte Integration)
mcp-server serve --transport stdio
```

### projects -- Projektverwaltung

```bash
# Alle Projekte im Arbeitsbereich auflisten
mcp-server projects list --format table

# Details eines bestimmten Projekts abrufen
mcp-server projects get <project_id>

# Ein neues Projekt erstellen
mcp-server projects create --name "My Project" --key "MP"
```

### work-items -- Work-Item-Verwaltung

```bash
# Work Items mit Filtern auflisten
mcp-server work-items list --project-id <id> --state todo
mcp-server work-items list --project-id <id> --state in_progress --assignee-id <user_id>

# Ein bestimmtes Work Item abrufen
mcp-server work-items get <id>

# Ein Work Item erstellen
mcp-server work-items create --project-id <id> --title "Fix bug" --state todo
mcp-server work-items create --project-id <id> --title "New feature" --state backlog --priority high

# Ein Work Item aktualisieren
mcp-server work-items update <id> --state in_progress --assignee-id <user_id>
mcp-server work-items update <id> --state done --priority low

# Work Items nach Text suchen
mcp-server work-items search --query "authentication"
```

### comments -- Kommentarverwaltung

```bash
# Kommentare zu einem Work Item auflisten
mcp-server comments list --work-item-id <id>

# Einen Kommentar hinzufügen
mcp-server comments create --work-item-id <id> --content "Fixed in commit abc123"
```

### labels -- Label-Verwaltung

```bash
# Labels auf Arbeitsbereichsebene auflisten
mcp-server labels list --workspace

# Labels auf Projektebene auflisten
mcp-server labels list --project-id <id>
```

### sprints -- Sprint-Verwaltung

```bash
# Sprints für ein Projekt auflisten
mcp-server sprints list --project-id <id>
```

### search -- Globale Suche

```bash
# Über alle Entitäten suchen
mcp-server search --query "bug"
```

### files -- Dateianhänge

```bash
# Eine Datei zu einem Work Item hochladen
mcp-server files upload --work-item-id <id> --path ./screenshot.png
```

## Verwendungsbeispiele

### Typischer Workflow

```bash
# Zugangsdaten einrichten
export OPENPR_API_URL=https://sylvode.example.com
export OPENPR_BOT_TOKEN=opr_abc123
export OPENPR_WORKSPACE_ID=550e8400-e29b-41d4-a716-446655440000

# Projekte auflisten
mcp-server projects list

# To-Do-Elemente für ein Projekt anzeigen
mcp-server work-items list --project-id <id> --state todo --format table

# Ein Work Item aufnehmen
mcp-server work-items update <item_id> --state in_progress --assignee-id <your_user_id>

# Kommentar hinzufügen, wenn fertig
mcp-server comments create --work-item-id <item_id> --content "Completed. See PR #42."

# Als erledigt markieren
mcp-server work-items update <item_id> --state done
```

### JSON-Ausgabe für Skripting

`--format json` verwenden, um maschinenlesbare Ausgabe zu erhalten, die sich für die Weiterleitung an `jq` oder andere Tools eignet:

```bash
# Alle laufenden Elemente als JSON abrufen
mcp-server work-items list --project-id <id> --state in_progress --format json

# Elemente nach Status zählen
mcp-server work-items list --project-id <id> --format json | jq '.[] | .state' | sort | uniq -c
```

## Siehe auch

- [MCP-Server](../mcp-server/) -- MCP-Tool-Integration für KI-Agenten
- [API-Referenz](../api/) -- Vollständige REST-API-Dokumentation
- [Workflow-Zustände](../issues/workflow) -- Issue-Zustandsverwaltung und benutzerdefinierte Workflows
