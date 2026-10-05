---
title: Migration von OpenPR
description: Sylvode hieß früher OpenPR. Diese Seite listet alle umbenannten Namen, die unveränderten Bezeichner, das Abkündigungsfenster, die Konfliktregeln und die Upgrade-Reihenfolge auf.
---

# Migration von OpenPR

Sylvode hieß früher **OpenPR**. Das Produkt, sein Kommandozeilenwerkzeug, die Konfigurationsdateien, die Compose-Variablen, die MCP-Ressourcen-URIs, die Release-Archive, die Protokoll-Header und der zugehörige Webhook-Dienst tragen jetzt den Namen Sylvode. Ihre Daten bleiben, wo sie sind: REST-API, MCP-Tool-Namen, Datenbankobjekte und Plugin-ABI behalten ihre bisherigen Bezeichner, und weder die Datenbank noch das Datenverzeichnis muss umbenannt werden.

## Kompatibilitätsfenster

- Jeder unten aufgeführte alte Name **funktioniert während der gesamten 1.x-Reihe weiter** und durchläuft denselben Codepfad wie sein neuer Name.
- Ab **v1.0** erzeugt die Verwendung eines alten Namens eine **Abkündigungswarnung**, die den alten Namen, seinen Ersatz und die früheste Entfernungsversion nennt.
- Alte Namen werden **frühestens in v2.0** entfernt, und nur nach einer separaten, angenommenen Entfernungsentscheidung.

Wo die Warnung erscheint:

| Verwendeter alter Name | Warnung |
|---|---|
| `mcp-server` mit einem CLI-Unterbefehl aufgerufen | Eine Zeile auf stderr pro Prozess. Die Standardausgabe bleibt Byte für Byte unverändert. |
| `mcp-server serve` | Keine. Der Name der Programmdatei in der Dienstform ist ein stabiles Service-Label. |
| `config/openpr.toml` über die Standardsuche gefunden | Eine `warn`-Logzeile beim Start pro Prozess. Ein explizites `--config <alter Pfad>` erzeugt keine Warnung. |
| Compose-Variable `OPENPR_*` oder `MCP_SERVER_PORT` | `scripts/start.sh` gibt pro Variable einen Hinweis auf stderr aus. |
| MCP-Ressourcen-URI `openpr://` | Die Antwort enthält `_meta.deprecation` mit `replaced_by` und `earliest_removal: "2.0"`. Der Ressourceninhalt bleibt unverändert, und List-Endpunkte liefern nur `sylvode://`-URIs. |

Eine Warnung ändert nie einen Exit-Code, und ein Fehler beim Ausgeben einer Warnung lässt den Befehl nie fehlschlagen.

## Was umbenannt wurde

### Einstiegspunkte des Produkts

| Alter Name | Neuer Name |
|---|---|
| `mcp-server` als CLI verwendet | `sylvode` |
| `config/openpr.toml`, `config/openpr.compose*.toml` (Standardsuche) | `config/sylvode.toml`, `config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`, `OPENPR_API_PORT`, `OPENPR_FRONTEND_PORT`, `MCP_SERVER_PORT`, `OPENPR_RUNTIME_BASE`, `OPENPR_FRONTEND_DOCKERFILE`, `OPENPR_WEBHOOK_PORT`, `OPENPR_WEBHOOK_IMAGE`, `OPENPR_WEBHOOK_CONFIG` (Compose-Variablen) | `SYLVODE_BIND_HOST`, `SYLVODE_API_PORT`, `SYLVODE_FRONTEND_PORT`, `SYLVODE_MCP_PORT`, `SYLVODE_RUNTIME_BASE`, `SYLVODE_FRONTEND_DOCKERFILE`, `SYLVODE_WEBHOOK_PORT`, `SYLVODE_WEBHOOK_IMAGE`, `SYLVODE_WEBHOOK_CONFIG` |
| MCP-Ressourcen-URIs `openpr://` | `sylvode://` |
| Release-Archive `openpr-<target>` | `sylvode-<target>` |
| Repository `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

Die oben genannten Compose-Variablen sind die einzigen betroffenen Umgebungsvariablen: `api`, `worker` und `mcp-server` lesen überhaupt keine Umgebungsvariablen und beziehen jede Einstellung aus der TOML-Konfigurationsdatei. Der eigene Schalter `OPENPR_WEBHOOK_SAFE_MODE` des Webhook-Dienstes ist keine Compose-Variable und nicht Teil dieser Umbenennung.

### Webhook-Dienst

| Alter Name | Neuer Name |
|---|---|
| Anzeigename OpenPR-Webhook | Sylvode Webhook |
| Programmdatei `openpr-webhook` | `sylvode-webhook` |
| Image `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| Eingehender Signatur-Header `x-openpr-signature` | `x-sylvode-signature` |

### Protokoll-Header

| Bereich | Neuer Bezeichner | Kompatibilität |
|---|---|---|
| Zuordnungs-Header von MCP zur API | `X-Sylvode-MCP-Tool`, `X-Sylvode-MCP-Surface` | Der MCP-Server sendet während der gesamten 1.x-Reihe zusätzlich `X-OpenPR-MCP-Tool` und `X-OpenPR-MCP-Surface` mit denselben Werten; die API akzeptiert beide Sätze. |
| Antwort-Header für die Anzahl der Anhänge | `X-Sylvode-Attachment-Count`, `X-Sylvode-Attachment-File-Count` | Die API liefert zusätzlich `X-OpenPR-Attachment-Count` und `X-OpenPR-Attachment-File-Count` mit denselben Werten. |
| `User-Agent` ausgehender Webhooks | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | Das alte Token bleibt im Kommentarteil erhalten. Siehe [die Verhaltensänderung](#user-agent) unten. |

## Was gleich bleibt

Diese Bezeichner sind stabil. Sie werden nicht umbenannt, und ihre Entfernung ist nicht geplant:

- Das REST-API-Präfix `/api/v1` und seine Schema-Bezeichner
- MCP-Tool-Namen und ihre Ein- und Ausgabeschemas
- Namen von Datenbanken, Rollen, Tabellen und Spalten sowie die Migrationshistorie, zum Beispiel die Datenbank und Rolle `openpr`
- Die Plugin-ABI: `openpr_alloc`, `openpr_invoke`, `openpr_plugin_abi_version` und `openpr-plugin-v1.wit`
- Das Bot-Token-Präfix `opr_`
- Die Compose-Service-Labels `api`, `worker`, `mcp-server` und `frontend` sowie der Name des Compose-Netzwerks
- Die Dienst-Programmdatei `mcp-server serve`

## Konfliktregeln

Wenn alte und neue Eingaben voneinander abweichen, verweigert Sylvode, statt zu raten:

- **Beide Konfigurationsdateien vorhanden.** Existieren `config/sylvode.toml` und `config/openpr.toml` gleichzeitig, schlägt der Start fehl. Solange Sie beide behalten, wählen Sie eine davon explizit mit `--config <Pfad>`.
- **Widersprüchliche Compose-Variablen.** Sind eine `SYLVODE_*`-Variable und ihr altes Gegenstück mit unterschiedlichen Werten gesetzt, bricht `scripts/start.sh` mit einem Fehler ab. Gleiche Werte werden akzeptiert.
- **Widersprüchliche Zuordnungs-Header.** Eine Anfrage, die den alten und den neuen MCP-Zuordnungs-Header mit unterschiedlichen Werten enthält, wird abgelehnt.

## Verhaltensänderung: Webhook-User-Agent {#user-agent}

Der Header `User-Agent` kann nur einen Wert tragen und lässt sich daher nicht unter beiden Namen senden. Ausgehende Webhooks senden jetzt:

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

Das im Payload angegebene Feld `User-Agent` stimmt mit dem tatsächlich gesendeten Header überein.

- Empfänger, die `OpenPR-Webhook/1.0` **an beliebiger Stelle** im Header suchen, funktionieren weiterhin.
- Empfänger, die den Header **exakt** mit `OpenPR-Webhook/1.0` vergleichen oder prüfen, ob er **mit** `OpenPR-Webhook/` **beginnt**, erkennen ihn nicht mehr. Passen Sie diese Empfänger so an, dass sie `Sylvode-Webhook/` akzeptieren, bevor Sie den Absender aktualisieren.

## Upgrade-Reihenfolge

1. Sichern Sie die Datenbank und die bestehende Konfiguration.
2. Installieren Sie die neuen Binärdateien. Bestehende `mcp-server`-Aufrufe und die alte Konfigurationsdatei funktionieren weiter, bevor Sie irgendeinen Namen ändern.
3. Kopieren Sie die alte Konfiguration unter den Sylvode-Dateinamen (zum Beispiel `config/openpr.toml` nach `config/sylvode.toml`), vergleichen Sie beide und entfernen oder archivieren Sie die alte Datei, bevor Sie sich auf die Standardsuche verlassen.
4. Stellen Sie die Compose-Variablen auf ihre `SYLVODE_*`-Namen um, ohne widersprüchliche Werte zu definieren. Eine Umbenennung des Datenverzeichnisses oder der Datenbank ist nicht nötig.
5. Führen Sie die Datenbankmigrationen und Health-Checks aus und aktivieren Sie anschließend Flow gemäß Ihrer bestehenden Workspace-Richtlinie.

Ein Rollback ist sicher: In der früheren Version funktionieren die alten Namen weiter, und die neuen Header werden ignoriert.
