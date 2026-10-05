---
title: 인증
description: Sylvode는 사용자에게 JWT 액세스 토큰과 리프레시 토큰을, AI 어시스턴트, MCP 서버, CLI에는 워크스페이스 봇 토큰을 사용합니다. 등록, 로그인, 토큰 갱신, 로그아웃, 봇 토큰에 대해 알아봅니다.
---

# 인증

Sylvode는 사용자에게 **JWT 액세스 토큰과 리프레시 토큰**을, AI 어시스턴트, MCP 서버, `sylvode` CLI 및 기타 자동화에는 **봇 토큰**을 사용합니다.

## 사용자 인증 (JWT)

### 등록

`POST /api/v1/auth/register`는 `email`, `name`, `password`(8자 이상)를 받습니다:

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

응답:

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

응답은 액세스 토큰과 리프레시 토큰을 쿠키로도 설정합니다.

::: tip 등록할 수 있는 사람
데이터베이스에 사용자가 없는 동안에는 등록이 열려 있으며, 새 계정은 시스템 역할 `admin`을 받습니다. 그 이후에는 요청에 시스템 관리자의 액세스 토큰이 있어야 하며, 새 계정은 역할 `user`를 받습니다. 웹 UI에는 가입 페이지가 없으며, 관리자가 **Admin → Users**에서 계정을 만듭니다.
:::

### 로그인

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

응답은 등록 응답과 같은 형태로, `role`이 포함된 `user`와 `tokens`를 담고 있습니다. 봇 사용자는 로그인할 수 없습니다.

### 액세스 토큰 사용

액세스 토큰을 `Authorization` 헤더에 담아 보냅니다:

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### 토큰 갱신

액세스 토큰이 만료되면 리프레시 토큰으로 새 토큰 쌍을 받습니다. 리프레시 토큰은 요청 본문에 담거나, 브라우저에서는 `refresh_token` 쿠키로 보낼 수 있습니다:

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### 현재 사용자

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

`role`(`admin` 또는 `user`)을 포함한 현재 사용자를 반환합니다.

## 토큰 설정

토큰 서명과 유효 기간은 환경 변수가 아니라 설정 파일의 `[auth]` 섹션에서 지정합니다:

| 키 | 기본값 | 설명 |
|-----|---------|-------------|
| `jwt_secret` | 없음, **필수** | 모든 액세스 토큰과 리프레시 토큰에 서명합니다. 16자 이상이며, 16진수 64자를 권장합니다 |
| `access_ttl_seconds` | `1296000`(15일) | 액세스 토큰 유효 기간 |
| `refresh_ttl_seconds` | `1728000`(20일) | 리프레시 토큰 유효 기간 |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger 프로덕션 보안
`jwt_secret`은 `openssl rand -hex 32`로 생성하고 비밀로 유지하세요. 이 값을 교체하면 발급된 모든 토큰이 무효화됩니다. 플레이스홀더 값은 시작 시 거부됩니다.
:::

## 봇 토큰 인증

봇 토큰은 AI 어시스턴트와 자동화 도구를 인증합니다. 봇 토큰은 하나의 워크스페이스에 속하며 `opr_` 접두사를 사용합니다.

### 봇 토큰 생성

워크스페이스 소유자와 관리자는 웹 UI(**Workspace → Members**) 또는 API로 봇 토큰을 만듭니다:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

응답에는 원본 `token`이 한 번만 포함됩니다.

### 봇 토큰 사용

봇 토큰은 액세스 토큰과 같은 방식으로 보냅니다:

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### 봇 토큰 속성

| 속성 | 설명 |
|----------|-------------|
| 접두사 | `opr_` |
| 범위 | 하나의 워크스페이스 |
| 권한 | `read`(안전한 HTTP 메서드, 기본값), `write`(안전하지 않은 메서드 추가), `admin`(워크스페이스 관리자로도 간주) |
| 전송 표면 | `rest`(기본값), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` 또는 `cli_tools_call`. 그 외의 전송에서는 토큰이 거부됩니다 |
| 만료 | 선택 사항 `expires_at` |
| 신원 | 봇 사용자를 생성하며, 작업은 해당 봇 이름으로 기록됩니다 |

웹 UI에서 만든 토큰은 `rest` 표면을 사용합니다. MCP 서버와 CLI에 대해서는 [봇 토큰](../workspace/members#bot-tokens)을 참조하세요.

## 인증 엔드포인트 요약

| 엔드포인트 | 메서드 | 설명 |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | 계정 생성. 사용자가 없는 동안에는 공개되며, 이후에는 시스템 관리자의 토큰이 필요 |
| `/api/v1/auth/login` | POST | 로그인 및 토큰 발급 |
| `/api/v1/auth/refresh` | POST | 토큰 쌍 갱신 |
| `/api/v1/auth/logout` | POST | 로그아웃 |
| `/api/v1/auth/me` | GET | 현재 사용자 |
| `/api/v1/auth/me/profile` | PUT | 이름, 이메일, 아바타 수정 |
| `/api/v1/auth/me/password` | PUT | 비밀번호 변경 |
| `/api/v1/auth/me/preferences` | GET, PUT | 알림 환경설정 |

## 다음 단계

- [엔드포인트 레퍼런스](./endpoints) -- 엔드포인트 목록
- [MCP 서버](../mcp-server/) -- MCP에서 봇 토큰 사용
- [멤버 및 권한](../workspace/members) -- 역할
