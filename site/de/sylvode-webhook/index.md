---
title: Sylvode Webhook
description: "Webhook-Event-Dispatcher für Sylvode. Empfängt Webhook-Events, filtert nach Bot-Kontext und leitet an konfigurierbare Agenten weiter."
---

# Sylvode Webhook

Sylvode Webhook ist ein Webhook-Event-Dispatcher-Dienst für [Sylvode](https://github.com/openprx/sylvode). Er empfängt Webhook-Events von der Sylvode-Plattform, filtert sie nach Bot-Kontext und leitet sie an einen oder mehrere konfigurierbare Agenten zur Verarbeitung weiter.

> Sylvode Webhook wurde zusammen mit Sylvode umbenannt. Die alten Namen für Programmdatei, Image und Signatur-Header funktionieren während der gesamten 1.x-Reihe weiter; siehe den [Migrationsleitfaden](/de/sylvode/getting-started/migrating-from-openpr).

## Was es macht

Wenn ein Event in Sylvode auftritt (z.B. ein Issue wird erstellt oder aktualisiert), sendet die Plattform eine Webhook-POST-Anfrage an diesen Dienst. Sylvode Webhook:

1. **Verifiziert die Anfrage** mit HMAC-SHA256-Signaturvalidierung
2. **Filtert Events** -- nur Events mit `bot_context.is_bot_task = true` werden verarbeitet
3. **Leitet an Agenten weiter** -- ordnet das Event einem konfigurierten Agenten nach Name oder Typ zu
4. **Verteilt** -- führt die Aktion des Agenten aus (Nachricht senden, CLI-Tool aufrufen, an einen anderen Webhook weiterleiten usw.)

## Architektur-Übersicht

```
Sylvode-Plattform
    |
    | POST /webhook (HMAC-SHA256 signiert)
    v
+-------------------+
| sylvode-webhook   |
|                   |
| Signatur prüfen   |
| Event filtern     |
| Agenten abgleichen|
+-------------------+
    |           |           |
    v           v           v
 openclaw    webhook     cli-Agent
 (Signal/    (HTTP-      (codex /
  Telegram)  Weiter-     claude-code)
             leitung)
```

## Hauptfunktionen

- **HMAC-SHA256-Signaturverifikation** bei eingehenden Webhooks mit Multi-Secret-Rotationsunterstützung
- **Bot-Task-Filterung** -- ignoriert Events, die nicht für Bots bestimmt sind, lautlos
- **5 Agenten-/Executor-Typen** -- openclaw, openprx, webhook, custom, cli
- **Nachrichtenvorlagen** mit Platzhaltervariablen für flexible Benachrichtigungsformatierung
- **Zustandsübergänge** -- Issue-Status bei Taskstart, Erfolg oder Fehler automatisch aktualisieren
- **WSS-Tunnel** (Phase B) -- aktive WebSocket-Verbindung zu einer Steuerungsebene für Push-basierte Task-Verteilung
- **MCP Closed-Loop-Automatisierung** -- KI-Agenten lesen vollständige Issue-Informationen und schreiben Ergebnisse via Sylvode-MCP-Tools zurück
- **Umgebungsvariablen pro Agent** -- `OPENPR_BOT_TOKEN`, `OPENPR_API_URL` usw. je Agent injizieren
- **Sicherheitsorientierte Standards** -- gefährliche Funktionen (Tunnel, CLI, Callback) sind standardmäßig DEAKTIVIERT, hinter Feature-Flags und Safe Mode gesichert

## Unterstützte Agenten-Typen

| Typ | Zweck | Protokoll |
|-----|-------|-----------|
| `openclaw` | Benachrichtigungen über Signal/Telegram via OpenClaw-CLI senden | Shell-Befehl |
| `openprx` | Nachrichten über OpenPRX-Signal-API oder CLI senden | HTTP-API / Shell |
| `webhook` | Vollständige Event-Nutzlast an einen HTTP-Endpunkt weiterleiten | HTTP POST |
| `custom` | Einen beliebigen Shell-Befehl mit der Nachricht als Argument ausführen | Shell-Befehl |
| `cli` | Einen KI-Coding-Agenten (codex, claude-code, opencode) auf dem Issue ausführen | Unterprozess |

## Schnelllinks

- [Installation](getting-started/installation.md)
- [Schnellstart](getting-started/quickstart.md)
- [Agenten-Typen](agents/index.md)
- [Executor-Referenz](agents/executors.md)
- [WSS-Tunnel](tunnel/index.md)
- [Konfigurationsreferenz](configuration/index.md)
- [Fehlerbehebung](troubleshooting/index.md)

## Repository

Quellcode: [github.com/openprx/openpr-webhook](https://github.com/openprx/openpr-webhook)

Lizenz: MIT OR Apache-2.0
