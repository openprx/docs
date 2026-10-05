---
title: Governance-Center
description: "Das Governance-Center von Sylvode bietet Vorschläge, Abstimmungsregeln, Entscheidungsprotokolle, Vertrauenspunkte, Veto und Eskalation, Einsprüche, Wirkungsprüfungen und Audit-Logs für transparente Entscheidungen im Team."
---

# Governance-Center

Das Governance-Center bringt strukturierte Entscheidungsfindung in das Projektmanagement. Es bietet Vorschläge, Abstimmungen, Entscheidungsprotokolle, Vertrauenspunkte, Veto und Eskalation, Einsprüche, Wirkungsprüfungen und Audit-Logs.

## Warum Governance?

- **Entscheidungen sind dokumentiert.** Vorschläge, Stimmen und Entscheidungen werden gespeichert, und Governance-Aktionen werden in ein Audit-Log geschrieben.
- **Regeln sind ausdrücklich.** Jeder Vorschlag nennt seine Abstimmungsregel und seinen Prüfzyklus.
- **Macht ist verteilt.** Veto-Berechtigte können einen Vorschlag stoppen, und der Autor des Vorschlags kann ein Veto zu einer Abstimmung der Veto-Berechtigten der Domäne eskalieren.
- **Beteiligung wird nach bisheriger Leistung gewichtet.** Vertrauenspunkte pro Projekt und Domäne bestimmen das Stimmgewicht jedes Abstimmenden.

## Governance-Module

```mermaid
graph TB
    GOV["Governance Center"]
    GOV --> PROP["Proposals<br/>Draft · Open · Voting"]
    GOV --> VOTE["Voting<br/>Rules · Weighted tally"]
    GOV --> DEC["Decision Records"]
    GOV --> VETO["Veto & Escalation"]
    GOV --> TRUST["Trust Scores<br/>Levels · History · Appeals"]
    GOV --> AUDIT["Audit Logs"]

    PROP --> VOTE
    VOTE --> DEC
    VETO --> PROP
    TRUST --> VOTE
```

| Modul | Beschreibung |
|--------|-------------|
| [Vorschläge](./proposals) | Vorschläge anlegen, diskutieren, einreichen und darüber abstimmen |
| [Abstimmungen & Entscheidungen](./voting) | Abstimmungsregeln, gewichtete Auszählung, Entscheidungsprotokolle, Veto und Eskalation |
| [Vertrauenspunkte](./trust-scores) | Punkte pro Benutzer, Projekt und Domäne, Stufen, Stimmgewichte und Einsprüche |
| Entscheidungsdomänen | Domänen pro Projekt, auf die Vorschläge, Veto-Berechtigte und Vertrauenspunkte bezogen sind |
| Wirkungsprüfungen | Nachträgliche Prüfungen von Entscheidungen mit Teilnehmern |
| Audit-Logs | Aufzeichnung der Governance-Aktionen |

Die Web-UI hat die Seiten **Proposals**, **Governance** (mit **Config** und **Audit logs**), **Proposal templates**, **Impact reviews**, **Trust board** und **Decisions analytics**.

## Datenbanktabellen

Das Governance-Modul speichert seine Daten in diesen Tabellen:

| Tabelle | Zweck |
|-------|---------|
| `proposals` | Vorschlagsdatensätze |
| `proposal_templates` | Wiederverwendbare Vorschlagsvorlagen |
| `proposal_comments` | Diskussion zu Vorschlägen |
| `proposal_issue_links` | Verknüpfungen zwischen Vorschlägen und Issues |
| `votes` | Einzelne Stimmen |
| `decisions` | Entscheidungsprotokolle |
| `decision_domains` | Entscheidungsdomänen |
| `decision_audit_reports` | Audit-Berichte |
| `governance_configs` | Governance-Einstellungen pro Projekt |
| `governance_audit_logs` | Protokoll der Governance-Aktionen |
| `vetoers` | Benutzer mit Vetorecht, pro Projekt und Domäne |
| `veto_events` | Vetos und Eskalationen |
| `appeals` | Einsprüche gegen Änderungen der Vertrauenspunkte |
| `trust_scores` | Aktuelle Vertrauenspunkte |
| `trust_score_logs` | Änderungsverlauf der Vertrauenspunkte |
| `impact_reviews` | Wirkungsprüfungen |
| `impact_metrics` | Kennzahlen der Wirkungsprüfungen |
| `review_participants` | Teilnehmer der Wirkungsprüfungen |
| `feedback_loop_links` | Verknüpfungen von Feedback-Schleifen |

## API-Endpunkte

Alle Pfade sind relativ zu `/api/v1`:

| Kategorie | Pfade | Operationen |
|----------|-------|------------|
| Vorschläge | `/proposals`, `/proposals/{id}`, `/proposals/{id}/submit`, `/proposals/{id}/start-voting`, `/proposals/{id}/archive`, `/proposals/{id}/votes`, `/proposals/{id}/comments`, `/proposals/{id}/issues` | Anlegen, aktualisieren, einreichen, abstimmen, kommentieren, Issues verknüpfen, archivieren |
| Veto | `/proposals/{id}/veto`, `/proposals/{id}/veto/escalation`, `/proposals/{id}/veto/escalation/vote`, `/vetoers` | Veto einlegen, zurückziehen, eskalieren, über Eskalation abstimmen, Veto-Berechtigte verwalten |
| Entscheidungen | `/decisions`, `/decisions/{id}`, `/proposals/{id}/decision`, `/decisions/analytics` | Entscheidungsprotokolle |
| Governance | `/governance/config`, `/governance/audit-logs` | Konfiguration pro Projekt, Audit-Logs |
| Vertrauenspunkte | `/trust-scores`, `/trust-scores/{user_id}`, `/trust-scores/{user_id}/history`, `/trust-scores/appeals` | Punkte, Verlauf, Einsprüche |
| Vorlagen | `/proposal-templates` | Vorschlagsvorlagen |
| Wirkungsprüfungen | `/proposals/{id}/impact-review`, `/impact-reviews` | Wirkungsprüfungen und Teilnehmer |
| Domänen | `/projects/{project_id}/domains`, `/decision-domains` | Entscheidungsdomänen |

Die vollständige Liste finden Sie in der [Endpunkt-Referenz](../api/endpoints).

## MCP-Tools

| Tool | Erforderliche Parameter | Beschreibung |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | Vorschläge auflisten; optionale Filter `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Details eines Vorschlags abrufen |
| `proposals.create` | `title`, `content`, `project_id` | Vorschlag im Entwurfszustand anlegen |
| `proposals.create_from_result` | `check_result_id` | Vorschlag aus einem Prüfergebnis anlegen |
| `check_results.create` | `project_id`, `title`, `summary` | Prüfergebnis für eine risikoreiche Aktion festhalten |
| `context.get_governance` | `project_id` | Governance- und Workflow-Kontext eines Projekts |

## Nächste Schritte

- [Vorschläge](./proposals) -- Vorschläge anlegen und verwalten
- [Abstimmungen & Entscheidungen](./voting) -- Abstimmungsregeln und Entscheidungen
- [Vertrauenspunkte](./trust-scores) -- Wie Vertrauenspunkte funktionieren
