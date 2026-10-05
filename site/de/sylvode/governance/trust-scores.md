---
title: Vertrauenspunkte
description: "Vertrauenspunkte in Sylvode erfassen die Governance-Bilanz jedes Teilnehmers pro Projekt und Domäne. Die Punktzahl bestimmt eine Vertrauensstufe und das Stimmgewicht bei gewichteten Abstimmungen."
---

# Vertrauenspunkte

Vertrauenspunkte erfassen die Governance-Bilanz jedes Teilnehmers. Eine Punktzahl wird pro Benutzer, pro Projekt und pro Domäne geführt (mit `global` als projektweiter Domäne), für menschliche und KI-Teilnehmer gleichermaßen. Die Punktzahl bestimmt eine **Vertrauensstufe** und das **Stimmgewicht**, das bei der Auszählung verwendet wird.

## Wie sich Punktzahlen ändern

Neue Punktzahlen beginnen bei **100**. Bei diesen Ereignissen ändern sich die Punkte:

| Ereignis | Wirkung |
|-------|--------|
| Ein Vorschlag wird angenommen | Der Autor erhält 2 Punkte |
| Ein Vorschlag wird abgelehnt | Der Autor verliert 1 Punkt |
| Ein Einspruch wird angenommen | Die angefochtene Änderung wird rückgängig gemacht |
| Eine Wirkungsprüfung wird abgeschlossen | Die Punktzahl ändert sich um das Delta der Prüfung |

Eine Punktzahl fällt nie unter 0. Jede Änderung wird in `trust_score_logs` geschrieben.

## Stufen und Stimmgewicht

| Punktzahl | Stufe |
|-------|-------|
| unter 50 | `observer` |
| 50 bis 99 | `advisor` |
| 100 bis 199 | `voter` |
| 200 bis 299 | `vetoer` |
| 300 und mehr | `autonomous` |

Die Stufe ist eine Bezeichnung der Punktzahl; das Vetorecht selbst wird pro Projekt und Domäne über `/api/v1/vetoers` vergeben (siehe [Veto und Eskalation](./voting#veto-and-escalation)).

Das Stimmgewicht ist `1 + (score - 100) / 200`, begrenzt auf den Bereich 0,5 bis 2,0. Eine Punktzahl von 100 ergibt ein Gewicht von 1,0, eine Punktzahl von 0 ergibt 0,5, und eine Punktzahl von 300 oder mehr ergibt 2,0.

Bei der Auswertung einer Abstimmung wird das Gewicht jedes Abstimmenden aus seinen Vertrauenspunkten im Projekt des Vorschlags ermittelt, und zwar anhand der Domänen des Vorschlags, sofern er welche hat, andernfalls anhand der `global`-Punktzahl. Siehe [Abstimmungen & Entscheidungen](./voting).

## Vertrauenspunkte ansehen

### Über die Web-UI

Die Seite **Trust board** listet die Punktzahlen auf, und die Vertrauensseite jedes Benutzers zeigt seine Punktzahl und deren Verlauf.

### Über die API

```bash
# List trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores

# One user's trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>

# One user's score history
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>/history
```

`GET /api/v1/trust-scores/{user_id}/{domain}` liefert die Punktzahl in einer Domäne.

## Verlauf der Vertrauenspunkte

Jeder Eintrag in `trust_score_logs` enthält den Benutzer, die alte und die neue Punktzahl, den Grund und den Zeitpunkt der Änderung. Einsprüche beziehen sich auf diese Einträge.

## Einsprüche

Ein Teilnehmer, der eine Änderung seiner Punktzahl für falsch hält, kann Einspruch einlegen:

1. Suchen Sie die Änderung im Punkteverlauf; jeder Eintrag hat eine ID.
2. Legen Sie einen Einspruch mit dieser `log_id`, einer Begründung und optionalen Belegen ein.
3. Ein Prüfer setzt den Einspruch auf `accepted` oder `rejected`, optional mit einer Notiz. Ein angenommener Einspruch macht die angefochtene Änderung der Punktzahl rückgängig.

```bash
# File an appeal
curl -X POST http://localhost:8081/api/v1/trust-scores/appeals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"log_id": 123, "reason": "The rejected proposal was a test entry."}'

# Review an appeal
curl -X PATCH http://localhost:8081/api/v1/trust-scores/appeals/<appeal_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"status": "accepted", "review_note": "Confirmed."}'
```

Einsprüche werden mit `GET /api/v1/trust-scores/appeals` (Filter `status` und `mine`) und auf der Seite **Appeals** aufgelistet.

## Wirkungsprüfungen

Eine Wirkungsprüfung bewertet einen entschiedenen Vorschlag im Nachhinein. Sie wird eine konfigurierbare Anzahl von Tagen nach dem Ende der Abstimmung fällig (`auto_review_days` in der [Governance-Konfiguration](./voting#governance-configuration)), hat Teilnehmer und Kennzahlen, und ihr Abschluss kann Vertrauenspunkte verändern. Wirkungsprüfungen werden unter `/api/v1/proposals/{id}/impact-review` und `/api/v1/impact-reviews` verwaltet.

## Nächste Schritte

- [Abstimmungen & Entscheidungen](./voting) -- Wie Gewichte angewendet werden
- [Vorschläge](./proposals) -- Der Lebenszyklus eines Vorschlags
- [Governance-Überblick](./index) -- Alle Governance-Module
