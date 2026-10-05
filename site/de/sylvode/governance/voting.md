---
title: Abstimmungen & Entscheidungen
description: "Das Abstimmungssystem von Sylvode verwendet Abstimmungsregeln pro Vorschlag, Stimmgewichte aus Vertrauenspunkten, vom Worker ausgewertete Entscheidungsprotokolle sowie Veto mit Eskalation."
---

# Abstimmungen & Entscheidungen

Die Abstimmung entscheidet über das Ergebnis eines Governance-Vorschlags. Jeder Vorschlag nennt seine **Abstimmungsregel**; Stimmen werden nach den Vertrauenspunkten der Abstimmenden gewichtet; und wenn das Abstimmungsfenster endet, wertet der Worker die Abstimmung aus und hält eine **Entscheidung** fest.

## Ablauf der Abstimmung

1. Der Vorschlag geht in den Status `voting` über, entweder wenn sein Autor die Abstimmung startet oder wenn der Worker ihn nach dem Diskussionsfenster verschiebt (siehe [Vorschläge](./proposals#cycle-templates)).
2. Teilnehmer geben ihre Stimme ab: `yes`, `no` oder `abstain`, optional mit Begründung. Solange die Abstimmung läuft, kann eine Stimme zurückgezogen werden.
3. Ist das Abstimmungsfenster abgelaufen, zählt der Worker die Stimmen aus, wendet die Abstimmungsregel an und setzt den Vorschlag auf `approved` oder `rejected`.
4. Ein Entscheidungsprotokoll mit dem Ergebnis wird angelegt.

Stimmen, die nach Ablauf des Abstimmungsfensters abgegeben werden, werden abgelehnt, auch wenn der Worker den Vorschlag noch nicht ausgewertet hat.

```bash
# Cast a vote
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/votes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"choice": "yes", "reason": "Improves type safety"}'

# Withdraw your vote
curl -X DELETE http://localhost:8081/api/v1/proposals/<proposal_id>/votes/mine \
  -H "Authorization: Bearer <token>"
```

## Abstimmungsregeln

| `voting_rule` | Angenommen, wenn |
|---------------|---------------|
| `simple_majority` (Standard) | Gewichtete Ja-Stimmen größer sind als gewichtete Nein-Stimmen |
| `absolute_majority` | Gewichtete Ja-Stimmen mindestens 67 % der gewichteten Ja- plus Nein-Stimmen ausmachen |
| `consensus` | Gewichtete Ja-Stimmen mindestens 80 % der gewichteten Ja- plus Nein-Stimmen ausmachen |

Enthaltungen werden gezählt, fließen aber nicht gewichtet in das Ergebnis ein. Ein Vorschlag ohne jede Ja- oder Nein-Stimme wird abgelehnt.

## Gewichtete Stimmen

Jede Stimme zählt mit dem Stimmgewicht des Abstimmenden, das aus seinen Vertrauenspunkten im Projekt (und in den Domänen) des Vorschlags stammt und zwischen 0,5 und 2,0 liegt. Wie das Gewicht ermittelt wird, beschreibt [Vertrauenspunkte](./trust-scores).

## Governance-Konfiguration {#governance-configuration}

Governance-Einstellungen werden **pro Projekt** gespeichert und mit `GET` / `PUT /api/v1/governance/config` (mit `project_id`) oder auf der Seite **Governance → Config** gelesen bzw. geschrieben:

| Feld | Beschreibung |
|-------|-------------|
| `review_required` | Boolesche Prüfeinstellung, die auch im Governance-Kontext des Projekts gemeldet wird |
| `auto_review_days` | Tage nach dem Ende der Abstimmung, nach denen die Wirkungsprüfung eines Vorschlags fällig wird (`>= 0`; `30`, wenn keine Konfiguration existiert) |
| `review_reminder_days` | Einstellung für Prüferinnerungen in Tagen (`>= 0`) |
| `audit_report_cron` | Zeitplan der Audit-Berichte |
| `trust_update_mode` | Modus für die Aktualisierung der Vertrauenspunkte, eine Zeichenkette mit höchstens 30 Zeichen |
| `config` | Zusätzliche JSON-Einstellungen |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

Abstimmungsschwellen sind keine Konfigurationseinstellungen: Sie ergeben sich aus `voting_rule` und `cycle_template` jedes Vorschlags.

## Entscheidungsprotokolle

Wenn der Worker eine Abstimmung auswertet, legt er ein **Entscheidungsprotokoll** an mit:

- dem Vorschlag
- dem Ergebnis (`approved` oder `rejected`)
- der Zustimmungsquote
- der Gesamtzahl der Stimmen sowie der Ja-, Nein- und Enthaltungsstimmen
- dem Zeitpunkt der Entscheidung

Es gibt keine Endpunkte, um ein Entscheidungsprotokoll zu bearbeiten oder zu löschen.

```bash
# List decisions
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions

# Get a specific decision
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions/<decision_id>

# The decision of one proposal
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/proposals/<proposal_id>/decision
```

## Veto und Eskalation {#veto-and-escalation}

Veto-Berechtigte werden pro Projekt und Entscheidungsdomäne ernannt (`POST /api/v1/vetoers` mit `user_id`, `project_id`, `domain`).

1. **Veto.** Ein Veto-Berechtigter einer der Domänen des Vorschlags legt gegen einen Vorschlag im Status `open` oder `voting` mit Begründung ein Veto ein (`POST /api/v1/proposals/{id}/veto`). Der Vorschlag wird `vetoed`. Der Veto-Berechtigte kann ein aktives Veto zurückziehen (`DELETE`).
2. **Eskalation.** Nur der Autor des Vorschlags kann ein aktives Veto eskalieren (`POST /api/v1/proposals/{id}/veto/escalation`).
3. **Eskalationsabstimmung.** Innerhalb von 48 Stunden nach der Eskalation stimmen die Veto-Berechtigten der Domäne des Vetos darüber ab, ob es aufgehoben oder bestätigt wird (`POST /api/v1/proposals/{id}/veto/escalation/vote` mit `{"overturn": true}` oder `false`). Haben mindestens zwei Drittel der Veto-Berechtigten dieser Domäne für die Aufhebung gestimmt, wird das Veto aufgehoben, und der Vorschlag kehrt zu `voting` zurück, wenn sein Abstimmungsfenster noch offen ist, andernfalls zu `open`.

## Audit-Logs

Governance-Aktionen wie Änderungen an Vorschlägen und an der Konfiguration werden mit Akteur, Aktion, Ressource sowie altem und neuem Wert in `governance_audit_logs` geschrieben:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

Filter: `project_id`, `action`, `resource_type`, `actor_id`, `start_at`, `end_at`, dazu `page` und `per_page`.

## Entscheidungsdomänen

Entscheidungsdomänen kategorisieren Vorschläge pro Projekt (zum Beispiel „architecture“ oder „process“). Veto-Berechtigte und Vertrauenspunkte sind auf Domänen bezogen. Domänen werden unter `/api/v1/projects/{project_id}/domains` verwaltet.

## Nächste Schritte

- [Vertrauenspunkte](./trust-scores) -- Wie Stimmgewichte ermittelt werden
- [Vorschläge](./proposals) -- Der Lebenszyklus eines Vorschlags
- [Governance-Überblick](./index) -- Alle Governance-Module
