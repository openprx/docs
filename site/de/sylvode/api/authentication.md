---
title: Authentifizierung
description: "Sylvode verwendet JWT-Access- und Refresh-Tokens für Benutzer und Bot-Tokens des Arbeitsbereichs für KI-Assistenten, den MCP-Server und die CLI. Registrierung, Anmeldung, Refresh, Abmeldung und Bot-Tokens."
---

# Authentifizierung

Sylvode verwendet **JWT-Access- und Refresh-Tokens** für Benutzer und **Bot-Tokens** für KI-Assistenten, den MCP-Server, die `sylvode`-CLI und andere Automatisierung.

## Benutzerauthentifizierung (JWT)

### Registrierung

`POST /api/v1/auth/register` nimmt `email`, `name` und `password` (mindestens 8 Zeichen) entgegen:

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

Antwort:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

Die Antwort setzt das Access- und das Refresh-Token außerdem als Cookies.

::: tip Wer sich registrieren kann
Solange die Datenbank keine Benutzer enthält, ist die Registrierung offen, und das neue Konto erhält die Systemrolle `admin`. Danach muss die Anfrage das Access-Token eines Systemadministrators tragen, und das neue Konto erhält die Rolle `user`. Die Web-UI hat keine Registrierungsseite; Administratoren legen Konten unter **Admin → Users** an.
:::

### Anmeldung

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

Die Antwort hat dieselbe Form wie die Registrierungsantwort: `user` mit seiner `role` sowie `tokens`. Bot-Benutzer können sich nicht anmelden.

### Access-Token verwenden

Senden Sie das Access-Token im Header `Authorization`:

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### Token-Refresh

Läuft das Access-Token ab, verwenden Sie das Refresh-Token, um ein neues Paar zu erhalten. Das Refresh-Token kann im Body oder, aus einem Browser, als Cookie `refresh_token` gesendet werden:

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### Aktueller Benutzer

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

Liefert den aktuellen Benutzer einschließlich `role` (`admin` oder `user`).

## Token-Konfiguration

Token-Signierung und -Lebensdauern werden im Abschnitt `[auth]` der Konfigurationsdatei festgelegt, nicht in Umgebungsvariablen:

| Schlüssel | Standard | Beschreibung |
|-----|---------|-------------|
| `jwt_secret` | keiner; **erforderlich** | Signiert jedes Access- und Refresh-Token. Mindestens 16 Zeichen; 64 Hex-Zeichen empfohlen |
| `access_ttl_seconds` | `1296000` (15 Tage) | Lebensdauer des Access-Tokens |
| `refresh_ttl_seconds` | `1728000` (20 Tage) | Lebensdauer des Refresh-Tokens |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger Sicherheit in der Produktion
Erzeugen Sie `jwt_secret` mit `openssl rand -hex 32` und halten Sie es geheim. Eine Rotation macht jedes ausgestellte Token ungültig. Platzhalterwerte werden beim Start abgelehnt.
:::

## Authentifizierung mit Bot-Tokens

Bot-Tokens authentifizieren KI-Assistenten und automatisierte Werkzeuge. Sie gehören zu einem Arbeitsbereich und verwenden das Präfix `opr_`.

### Bot-Tokens anlegen

Owner und Admins eines Arbeitsbereichs legen Bot-Tokens in der Web-UI (**Workspace → Members**) oder über die API an:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

Die Antwort enthält das unverschlüsselte `token` genau einmal.

### Bot-Tokens verwenden

Bot-Tokens werden wie Access-Tokens gesendet:

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### Eigenschaften von Bot-Tokens

| Eigenschaft | Beschreibung |
|----------|-------------|
| Präfix | `opr_` |
| Geltungsbereich | Ein Arbeitsbereich |
| Berechtigungen | `read` (sichere HTTP-Methoden; der Standard), `write` (ergänzt unsichere Methoden), `admin` (gilt zusätzlich als Arbeitsbereichsadministrator) |
| Transportschnittstelle | `rest` (Standard), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` oder `cli_tools_call`; auf jedem anderen Transport wird das Token abgelehnt |
| Ablauf | Optionales `expires_at` |
| Identität | Legt einen Bot-Benutzer an; Aktionen werden unter diesem Bot aufgezeichnet |

In der Web-UI angelegte Tokens verwenden die Schnittstelle `rest`. Für den MCP-Server und die CLI siehe [Bot-Tokens](../workspace/members#bot-tokens).

## Übersicht der Auth-Endpunkte

| Endpunkt | Methode | Beschreibung |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | Konto anlegen; offen, solange kein Benutzer existiert, danach ist das Token eines Systemadministrators erforderlich |
| `/api/v1/auth/login` | POST | Anmelden und Tokens erhalten |
| `/api/v1/auth/refresh` | POST | Token-Paar erneuern |
| `/api/v1/auth/logout` | POST | Abmelden |
| `/api/v1/auth/me` | GET | Aktueller Benutzer |
| `/api/v1/auth/me/profile` | PUT | Name, E-Mail und Avatar aktualisieren |
| `/api/v1/auth/me/password` | PUT | Passwort ändern |
| `/api/v1/auth/me/preferences` | GET, PUT | Benachrichtigungseinstellungen |

## Nächste Schritte

- [Endpunkt-Referenz](./endpoints) -- Liste der Endpunkte
- [MCP-Server](../mcp-server/) -- Bot-Tokens mit MCP
- [Mitglieder & Berechtigungen](../workspace/members) -- Rollen
