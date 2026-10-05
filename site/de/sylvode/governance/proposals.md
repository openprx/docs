---
title: Vorschläge
description: "Governance-Vorschläge in Sylvode anlegen, diskutieren, einreichen und darüber abstimmen. Vorschlagstypen, Zyklusvorlagen, Vorlagen, Kommentare und verknüpfte Issues."
---

# Vorschläge

Vorschläge sind der Einstiegspunkt für Governance-Entscheidungen in Sylvode. Ein Vorschlag beschreibt eine Änderung oder Entscheidung, die die Mitwirkung des Teams erfordert, und durchläuft einen festen Lebenszyklus vom Entwurf über die Abstimmung bis zur Entscheidung.

## Lebenszyklus eines Vorschlags

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| Status | Wie ein Vorschlag dorthin gelangt |
|--------|---------------------------|
| `draft` | Angelegt. Nur Entwürfe können bearbeitet werden. |
| `open` | Der Autor reicht ihn ein (`POST /proposals/{id}/submit`). Das Diskussionsfenster beginnt. |
| `voting` | Der Autor startet die Abstimmung (`POST /proposals/{id}/start-voting`), oder der Worker verschiebt ihn, wenn das Diskussionsfenster abgelaufen ist. |
| `approved` / `rejected` | Der Worker wertet die Abstimmung aus, sobald das Abstimmungsfenster abgelaufen ist, und hält eine Entscheidung fest. |
| `vetoed` | Ein Veto-Berechtigter einer der Domänen des Vorschlags legt ein Veto ein, während dieser `open` oder `voting` ist. |
| `archived` | Der Autor oder ein Administrator archiviert ihn (`POST /proposals/{id}/archive`). |

### Zyklusvorlagen {#cycle-templates}

Die Zyklusvorlage legt das Diskussions- und das Abstimmungsfenster fest:

| `cycle_template` | Diskussion | Abstimmung |
|------------------|-----------:|-------:|
| `rapid` | 1 Stunde | 1 Stunde |
| `fast` | 24 Stunden | 24 Stunden |
| `standard` | 72 Stunden | 48 Stunden |
| `critical` | 168 Stunden | 72 Stunden |

Wird keine angegeben, hängt der Standard vom Vorschlagstyp ab: `standard` für `architecture` und `resource`, `critical` für `governance`, `rapid` für die übrigen.

## Vorschlag anlegen

### Über die Web-UI

Öffnen Sie **Proposals** und legen Sie einen neuen Vorschlag mit Titel, Typ, Inhalt und Domänen an.

### Über die API

```bash
curl -X POST http://localhost:8081/api/v1/proposals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Adopt TypeScript for frontend modules",
    "proposal_type": "architecture",
    "content": "Migrate frontend modules from JavaScript to TypeScript for better type safety.",
    "domains": ["frontend"],
    "voting_rule": "simple_majority"
  }'
```

| Feld | Erforderlich | Werte |
|-------|----------|--------|
| `title` | Ja | -- |
| `proposal_type` | Ja | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | Ja | Text des Vorschlags |
| `domains` | Ja | Mindestens eine Entscheidungsdomäne |
| `voting_rule` | Nein | `simple_majority` (Standard), `absolute_majority`, `consensus` |
| `cycle_template` | Nein | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | Nein | Eine Vorschlagsvorlage, aus der die Felder befüllt werden |
| `workspace_id` | Nein | Nur nötig, wenn er sich weder aus der Vorlage noch aus dem einzigen Arbeitsbereich des Autors ableiten lässt |

### Über MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "proposals.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Adopt TypeScript for frontend modules",
      "content": "Migrate frontend modules from JavaScript to TypeScript."
    }
  }
}
```

## Vorschlagsvorlagen

Vorlagen vereinheitlichen Vorschläge pro Projekt. Eine Vorlage hat einen `name`, optional eine `description` und einen `template_type`, einen JSON-`content` sowie die Flags `is_default` / `is_active`. Sie werden unter `/api/v1/proposal-templates` und auf der Seite **Proposal templates** verwaltet. Mit einer inaktiven Vorlage kann kein Vorschlag angelegt werden.

## Vorschläge mit Issues verknüpfen

`POST /api/v1/proposals/{id}/issues` mit einer `issue_id` verknüpft ein Issue mit einem Vorschlag; `GET` listet die verknüpften Issues auf, und `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` entfernt eine Verknüpfung. Verknüpfungen werden in `proposal_issue_links` gespeichert.

## Kommentare zu Vorschlägen

Jeder Vorschlag hat einen eigenen Diskussionsstrang, getrennt von Issue-Kommentaren. Ein Kommentar hat einen `content` und einen `comment_type`: `support`, `concern`, `objection`, `amendment` oder `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## MCP-Tools

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | Vorschläge auflisten; optionale Filter `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Details eines Vorschlags abrufen |
| `proposals.create` | `title`, `content`, `project_id` | Vorschlag im Entwurfszustand anlegen |
| `proposals.create_from_result` | `check_result_id` | Vorschlag aus einem Prüfergebnis anlegen |

## Nächste Schritte

- [Abstimmungen & Entscheidungen](./voting) -- Wie Stimmen gezählt und Entscheidungen festgehalten werden
- [Vertrauenspunkte](./trust-scores) -- Wie Vertrauenspunkte die Stimmgewichte bestimmen
- [Governance-Überblick](./index) -- Alle Governance-Module
