---
title: Projektverwaltung
description: "Projekte organisieren Issues, Sprints, Formulare und Governance innerhalb eines Arbeitsbereichs. Erfahren Sie, wie Sie Projekte in Sylvode anlegen und verwalten."
---

# Projektverwaltung

Ein **Projekt** liegt innerhalb eines Arbeitsbereichs und enthält Issues, Sprints, Formulare, Ressourcen und Governance-Vorschläge. Jedes Projekt hat einen **Schlüssel** (zum Beispiel `API`, `FRONT`, `OPS2`), der seinen Issue-Bezeichnern vorangestellt wird.

## Projekt anlegen

Öffnen Sie in Ihrem Arbeitsbereich **Projects** und legen Sie ein Projekt an:

| Feld | Erforderlich | Beschreibung | Beispiel |
|-------|----------|-------------|---------|
| Name | Ja | Anzeigename | „Backend API“ |
| Schlüssel | Ja | Nur Großbuchstaben und Ziffern | „API“ |
| Projekttyp | Nein | Szenariotyp wie `code_project` | `code_project` |
| Beschreibung | Nein | Projektzusammenfassung | „REST-API und Geschäftslogik“ |

Issue-Bezeichner setzen sich aus dem Schlüssel und einer fortlaufenden Nummer pro Projekt zusammen: `API-1`, `API-2` und so weiter.

Ein Projekt lässt sich auch aus einer Szenariovorlage (`scenario_template_key`) anlegen, die ihren Workflow, ihre Formulare und Ressourcen installiert; `GET /api/v1/scenario-templates` listet sie auf.

## Projektansichten

Die Web-UI bietet pro Projekt diese Ansichten:

- **Issues** -- Listenansicht mit Filtern und Suche.
- **Board** -- Kanban-Ansicht mit einer Spalte pro Workflow-Zustand.
- **Cycles** -- Sprint-Planung. Siehe [Sprints](../issues/sprints).
- **Forms** -- universelle Geschäftsformulare und ihre Datensätze.

## API-Referenz

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Projekt anlegen (`key`, `name`; optional `description`, `type_key`, `type_settings`, `scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Projekte auflisten |
| GET | `/api/v1/projects/{id}` | Projekt abrufen |
| PUT | `/api/v1/projects/{id}` | Projekt aktualisieren |
| DELETE | `/api/v1/projects/{id}` | Projekt löschen |
| GET | `/api/v1/export/project/{id}` | Projekt exportieren |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Projekt importieren |

## MCP-Tools

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `projects.list` | -- | Projekte des Arbeitsbereichs des Bots auflisten |
| `projects.get` | `project_id` | Projektdetails abrufen |
| `projects.create` | `key`, `name` | Projekt anlegen |
| `projects.update` | `project_id` | Name, Schlüssel, Beschreibung oder Typ aktualisieren |
| `projects.delete` | `project_id` | Projekt löschen |

Die `sylvode`-CLI bietet `projects list`, `projects get <ID>` und `projects create --key <KEY> --name <NAME>`; siehe [CLI](../cli/).

## Nächste Schritte

- [Issues](../issues/) -- Issues in Projekten anlegen und verwalten
- [Mitglieder](./members) -- Arbeitsbereichsrollen
