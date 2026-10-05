---
title: Labels
description: "Issues in Sylvode mit farbcodierten Labels organisieren und kategorisieren. Labels gehören zu einem Arbeitsbereich und können bei den Issues all seiner Projekte verwendet werden."
---

# Labels

Labels kategorisieren und filtern Issues. Jedes Label hat einen Namen, eine Farbe und eine optionale Beschreibung. Labels gehören zu einem **Arbeitsbereich**: Jedes Projekt des Arbeitsbereichs kann sie verwenden, und das Auflisten der Labels eines Projekts liefert die Labels seines Arbeitsbereichs.

## Labels anlegen

### Über die API

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name` ist erforderlich; `color` und `description` sind optional.

### Über MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## Beispielhafte Label-Schemata

Dies sind Vorschläge; Sylvode legt keine Labels für Sie an.

### Nach Typ

| Label | Farbe | Beschreibung |
|-------|-------|-------------|
| `bug` | `#ef4444` (rot) | Etwas ist defekt |
| `feature` | `#3b82f6` (blau) | Wunsch nach einer neuen Funktion |
| `enhancement` | `#8b5cf6` (lila) | Verbesserung einer bestehenden Funktion |
| `documentation` | `#06b6d4` (cyan) | Aktualisierungen der Dokumentation |
| `refactor` | `#f59e0b` (bernstein) | Code-Refactoring |

### Nach Priorität

| Label | Farbe | Beschreibung |
|-------|-------|-------------|
| `P0-critical` | `#dc2626` (rot) | Produktion ausgefallen |
| `P1-high` | `#ea580c` (orange) | Wichtige Funktion defekt |
| `P2-medium` | `#eab308` (gelb) | Unkritisches Problem |
| `P3-low` | `#22c55e` (grün) | Wäre schön |

## Labels zu Issues hinzufügen

### Über die API

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### Über MCP

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | Ein Label hinzufügen |
| `work_items.add_labels` | `work_item_id`, `label_ids` | Mehrere Labels hinzufügen |
| `work_items.remove_label` | `work_item_id`, `label_id` | Ein Label entfernen |
| `work_items.list_labels` | `work_item_id` | Die Labels eines Issues auflisten |

## Label-Endpunkte

| Methode | Endpunkt | Beschreibung |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Label anlegen |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Labels des Arbeitsbereichs auflisten |
| GET | `/api/v1/projects/{project_id}/labels` | Die für ein Projekt verfügbaren Labels auflisten |
| PUT | `/api/v1/labels/{id}` | Label aktualisieren |
| DELETE | `/api/v1/labels/{id}` | Label löschen |
| GET | `/api/v1/issues/{issue_id}/labels` | Labels eines Issues auflisten |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Label zu einem Issue hinzufügen |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Mehrere Labels hinzufügen (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Label von einem Issue entfernen |

## MCP-Tools zur Label-Verwaltung

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `labels.list` | -- | Labels des Arbeitsbereichs auflisten |
| `labels.list_by_project` | `project_id` | Die für ein Projekt verfügbaren Labels auflisten |
| `labels.create` | `name` | Label anlegen; `color` ist optional |
| `labels.update` | `label_id` | Name, Farbe oder Beschreibung aktualisieren |
| `labels.delete` | `label_id` | Label löschen |

Die CLI bietet `sylvode labels list [--project <PROJECT>]`.

## Nächste Schritte

- [Issues-Überblick](./index) -- Issue-Felder
- [Workflow-Zustände](./workflow) -- Lebenszyklus eines Issues
- [Sprint-Planung](./sprints) -- Gelabelte Issues in Sprints organisieren
