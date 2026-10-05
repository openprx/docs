---
title: 멤버 및 권한
description: Sylvode에서 워크스페이스 멤버, 역할, 봇 토큰을 관리합니다. 워크스페이스 역할 owner, admin, member와 read, write, admin 권한을 가지며 하나의 전송에 묶이는 봇 토큰.
---

# 멤버 및 권한

Sylvode에는 두 계층의 역할이 있습니다:

- 사용자 계정의 **시스템 역할**: `admin` 또는 `user`. 처음 생성된 계정이 `admin`이 되며, 시스템 관리자는 **Admin → Users**에서 사용자 계정을 관리합니다.
- 각 멤버십의 **워크스페이스 역할**: `owner`, `admin` 또는 `member`.

## 워크스페이스 역할

| 역할 | 지정 방식 | 할 수 있는 일 |
|------|--------------------|----------------|
| **owner** | 워크스페이스를 만든 사용자 | admin이 할 수 있는 모든 일과 함께 `admin` 역할을 지정하거나 변경할 수 있습니다. owner의 역할은 변경할 수 없으며 owner는 제거할 수 없습니다. |
| **admin** | 멤버를 추가하거나 수정할 때 선택 | 멤버 추가 및 제거, `member` 역할 변경, 봇 토큰 생성 및 폐기, 워크스페이스 설정 수정. admin은 `admin` 역할을 지정하거나 다른 admin을 변경할 수 없습니다. |
| **member** | 멤버를 추가하거나 수정할 때 선택 | 워크스페이스의 프로젝트에서 작업합니다. member는 멤버를 추가하거나 제거할 수 없습니다. |

## 멤버 추가

멤버는 기존 사용자 계정이며, 웹 UI에는 이메일 초대 기능이 없습니다. **Workspace → Members**를 열고 이름이나 이메일로 사용자를 검색한 뒤 `admin` 또는 `member`를 선택하여 추가합니다. 아직 계정이 없는 사용자는 먼저 시스템 관리자가 **Admin → Users**에서 만들어야 합니다.

## 멤버 관리

멤버 목록에서 멤버의 역할을 `admin`과 `member` 사이에서 변경하거나(위 규칙에 따름) 멤버를 제거할 수 있습니다.

## 사용자 유형

사용자 계정에는 엔티티 유형이 있습니다:

| 유형 | 설명 | 생성 주체 |
|------|-------------|------------|
| `human` | 이메일과 비밀번호로 로그인하는 사람 | 최초 등록 또는 시스템 관리자 |
| `bot` | 봇 토큰 뒤의 신원 | 봇 토큰 생성 |

봇 토큰을 만들면 토큰의 표시 이름을 가진 봇 사용자도 함께 생성됩니다. 봇 사용자는 활동 피드와 감사 로그에 나타나며, 비밀번호로 로그인할 수 없습니다.

## 봇 토큰 {#bot-tokens}

봇 토큰을 사용하면 AI 어시스턴트, MCP 서버, `sylvode` CLI 및 기타 도구가 API를 호출할 수 있습니다. 각 토큰은:

- `opr_` 접두사를 가지며, 생성 시 한 번만 표시됩니다.
- 하나의 워크스페이스에 속합니다.
- **권한**을 가집니다: `read`(안전한 HTTP 메서드), `write`(안전하지 않은 메서드 추가) 또는 `admin`(워크스페이스 관리자로도 간주). 각 권한은 앞의 권한을 포함하며, 기본값은 `read`입니다.
- 하나의 **전송 표면**에 묶입니다: `rest`(기본값), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` 또는 `cli_tools_call`. API는 토큰이 생성될 때 지정된 것과 다른 전송으로 제시되면 해당 토큰을 거부합니다.
- 만료 시각을 가질 수 있습니다.

워크스페이스 owner와 admin만 봇 토큰을 생성하거나 폐기할 수 있습니다.

### 봇 토큰 생성

웹 UI에서는 **Workspace → Members**에서 표시 이름과 권한을 지정하여 토큰을 만듭니다. 이 토큰은 기본 `rest` 표면을 사용하므로 REST API를 직접 호출하는 용도입니다.

MCP 서버나 CLI용으로는 API로 토큰을 만들고 사용할 표면을 선택합니다. stdio MCP 클라이언트에는 `mcp_stdio`, 공유 MCP 서버의 클라이언트에는 `mcp_http` 또는 `mcp_sse`, `sylvode` CLI에는 `cli`를 사용합니다:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

응답에는 원본 `token`이 한 번만 포함됩니다. 즉시 복사하세요.

### 봇 토큰 사용

MCP stdio 전송이나 CLI용 토큰은 설정 파일의 `[mcp]` 섹션에 넣습니다:

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

공유 HTTP 또는 SSE MCP 서버의 클라이언트는 자신의 토큰을 `Authorization: Bearer opr_...`로 보냅니다. `rest` 토큰은 API에 직접 사용합니다:

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## API 레퍼런스

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | 멤버 목록 조회 |
| POST | `/api/v1/workspaces/{workspace_id}/members` | 멤버 추가(`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 멤버 역할 변경(`role`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 멤버 제거 |
| GET | `/api/v1/workspaces/{workspace_id}/users` | 추가할 사용자 검색(`search`, `limit`) |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | 봇 토큰 목록 조회 |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | 봇 토큰 생성(`name`, 선택 사항 `permissions`, `transport_surface`, `expires_at`) |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | 봇 토큰 폐기 |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | 메타데이터만 담은 봇 작업 기록 목록 조회 |

## MCP 도구

| 도구 | 설명 |
|------|-------------|
| `members.list` | 워크스페이스 멤버와 역할 목록 조회 |
| `bot_operation_logs.list` | 메타데이터만 담은 봇 작업 기록 목록 조회 |

## 다음 단계

- [워크스페이스 관리](./index) -- 워크스페이스 설정
- [MCP 서버](../mcp-server/) -- AI 어시스턴트에서 봇 토큰 사용
