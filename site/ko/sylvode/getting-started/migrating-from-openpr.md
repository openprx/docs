---
title: OpenPR에서 마이그레이션
description: Sylvode의 이전 이름은 OpenPR입니다. 이 페이지는 바뀐 이름, 그대로 유지되는 식별자, 지원 중단 기간, 충돌 규칙, 업그레이드 순서를 정리합니다.
---

# OpenPR에서 마이그레이션

Sylvode의 이전 이름은 **OpenPR**입니다. 제품, 명령줄 도구, 설정 파일, compose 변수, MCP 리소스 URI, 릴리스 아카이브, 프로토콜 헤더, 함께 제공되는 웹훅 서비스가 이제 모두 Sylvode 이름을 사용합니다. 데이터는 옮길 필요가 없습니다. REST API, MCP 도구 이름, 데이터베이스 객체, 플러그인 ABI는 기존 식별자를 유지하며, 데이터베이스나 데이터 디렉터리의 이름을 바꿀 필요도 없습니다.

## 호환 기간

- 아래에 나열된 모든 이전 이름은 **1.x 전체 기간 동안 계속 동작**하며, 대응하는 새 이름과 같은 코드 경로를 거칩니다.
- **v1.0**부터 이전 이름을 사용하면 **지원 중단 경고**가 출력됩니다. 경고에는 이전 이름, 대체 이름, 가장 이른 제거 버전이 표시됩니다.
- 이전 이름은 **빨라도 v2.0 이후에** 제거되며, 별도로 승인된 제거 결정이 있어야 합니다.

경고가 나타나는 위치:

| 사용한 이전 이름 | 경고 |
|---|---|
| `mcp-server` 이름으로 CLI 하위 명령 실행 | 프로세스당 stderr에 한 줄. 표준 출력은 바이트 단위로 변하지 않습니다. |
| `mcp-server serve` | 경고 없음. 서비스 형태의 실행 파일 이름은 안정적인 서비스 레이블입니다. |
| 기본 탐색으로 `config/openpr.toml`을 찾은 경우 | 프로세스당 시작 시 `warn` 로그 한 줄. `--config <이전 경로>`를 명시하면 경고하지 않습니다. |
| `OPENPR_*` 또는 `MCP_SERVER_PORT` compose 변수 | `scripts/start.sh`가 변수마다 stderr에 한 번 알립니다. |
| `openpr://` MCP 리소스 URI | 응답에 `replaced_by`와 `earliest_removal: "2.0"`을 담은 `_meta.deprecation`이 포함됩니다. 리소스 본문은 바뀌지 않으며, list 엔드포인트는 `sylvode://` URI만 반환합니다. |

경고는 종료 코드를 바꾸지 않으며, 경고 출력에 실패해도 명령이 실패하지 않습니다.

## 바뀐 이름

### 제품 진입점

| 이전 이름 | 새 이름 |
|---|---|
| CLI로 사용하는 `mcp-server` | `sylvode` |
| `config/openpr.toml`, `config/openpr.compose*.toml`(기본 탐색) | `config/sylvode.toml`, `config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST`, `OPENPR_API_PORT`, `OPENPR_FRONTEND_PORT`, `MCP_SERVER_PORT`, `OPENPR_RUNTIME_BASE`, `OPENPR_FRONTEND_DOCKERFILE`, `OPENPR_WEBHOOK_PORT`, `OPENPR_WEBHOOK_IMAGE`, `OPENPR_WEBHOOK_CONFIG`(compose 변수) | `SYLVODE_BIND_HOST`, `SYLVODE_API_PORT`, `SYLVODE_FRONTEND_PORT`, `SYLVODE_MCP_PORT`, `SYLVODE_RUNTIME_BASE`, `SYLVODE_FRONTEND_DOCKERFILE`, `SYLVODE_WEBHOOK_PORT`, `SYLVODE_WEBHOOK_IMAGE`, `SYLVODE_WEBHOOK_CONFIG` |
| `openpr://` MCP 리소스 URI | `sylvode://` |
| `openpr-<target>` 릴리스 아카이브 | `sylvode-<target>` |
| 저장소 `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

관련된 환경 변수는 위의 compose 변수뿐입니다. `api`, `worker`, `mcp-server`는 환경 변수를 전혀 읽지 않으며 모든 설정을 TOML 설정 파일에서 가져옵니다. 웹훅 서비스 자체의 `OPENPR_WEBHOOK_SAFE_MODE` 스위치는 compose 변수가 아니며 이번 이름 변경 대상이 아닙니다.

### 웹훅 서비스

| 이전 이름 | 새 이름 |
|---|---|
| 표시 이름 OpenPR-Webhook | Sylvode Webhook |
| 실행 파일 `openpr-webhook` | `sylvode-webhook` |
| 이미지 `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| 수신 서명 헤더 `x-openpr-signature` | `x-sylvode-signature` |

### 프로토콜 헤더

| 대상 | 새 식별자 | 호환 방식 |
|---|---|---|
| MCP에서 API로 보내는 귀속 헤더 | `X-Sylvode-MCP-Tool`, `X-Sylvode-MCP-Surface` | 1.x 기간 동안 MCP 서버는 같은 값의 `X-OpenPR-MCP-Tool`과 `X-OpenPR-MCP-Surface`도 함께 보냅니다. API는 두 세트를 모두 받아들입니다. |
| 첨부 파일 개수 응답 헤더 | `X-Sylvode-Attachment-Count`, `X-Sylvode-Attachment-File-Count` | API는 같은 값의 `X-OpenPR-Attachment-Count`와 `X-OpenPR-Attachment-File-Count`도 반환합니다. |
| 발신 웹훅의 `User-Agent` | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | 이전 토큰은 주석 부분에 남습니다. 아래 [동작 변경](#user-agent)을 참고하세요. |

## 그대로 유지되는 것

다음은 안정적인 식별자입니다. 이름이 바뀌지 않으며 제거 계획도 없습니다.

- REST API 접두사 `/api/v1`과 스키마 식별자
- MCP 도구 이름과 입력·출력 스키마
- 데이터베이스, 역할, 테이블, 컬럼 이름과 마이그레이션 이력(예: `openpr`라는 이름의 데이터베이스와 역할)
- 플러그인 ABI: `openpr_alloc`, `openpr_invoke`, `openpr_plugin_abi_version`, `openpr-plugin-v1.wit`
- 봇 토큰 접두사 `opr_`
- compose 서비스 레이블 `api`, `worker`, `mcp-server`, `frontend`와 compose 네트워크 이름
- 서비스 실행 파일 `mcp-server serve`

## 충돌 규칙

이전 입력과 새 입력이 서로 다르면 Sylvode는 추측하지 않고 거부합니다.

- **설정 파일이 둘 다 있는 경우.** `config/sylvode.toml`과 `config/openpr.toml`이 모두 있으면 시작에 실패합니다. 두 파일을 함께 두는 동안에는 `--config <경로>`로 하나를 명시적으로 선택하세요.
- **compose 변수 충돌.** `SYLVODE_*` 변수와 대응하는 이전 변수가 서로 다른 값으로 설정되어 있으면 `scripts/start.sh`가 오류로 중단됩니다. 값이 같으면 허용됩니다.
- **귀속 헤더 충돌.** 이전 MCP 귀속 헤더와 새 헤더를 서로 다른 값으로 함께 담은 요청은 거부됩니다.

## 동작 변경: 웹훅 User-Agent {#user-agent}

`User-Agent` 헤더는 값을 하나만 가질 수 있으므로 두 이름으로 동시에 보낼 수 없습니다. 이제 발신 웹훅은 다음 값을 보냅니다.

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

페이로드 안에 기록되는 `User-Agent` 필드는 실제로 보낸 헤더와 같습니다.

- 헤더의 **어느 위치에서든** `OpenPR-Webhook/1.0`을 찾는 수신 측은 계속 동작합니다.
- 헤더를 `OpenPR-Webhook/1.0`과 **정확히 비교**하거나 `OpenPR-Webhook/`으로 **시작하는지** 확인하는 수신 측은 더 이상 일치하지 않습니다. 발신 측을 업그레이드하기 전에 `Sylvode-Webhook/`도 받아들이도록 수신 측을 수정하세요.

## 업그레이드 순서

1. 데이터베이스와 기존 설정을 백업합니다.
2. 새 바이너리를 설치합니다. 이름을 바꾸기 전에도 기존 `mcp-server` 호출과 이전 설정 파일은 계속 동작합니다.
3. 이전 설정을 Sylvode 파일 이름으로 복사하고(예: `config/openpr.toml`을 `config/sylvode.toml`로), 두 파일을 비교한 다음, 기본 탐색에 의존하기 전에 이전 파일을 삭제하거나 보관합니다.
4. compose 변수를 `SYLVODE_*` 이름으로 옮기되 서로 충돌하는 값을 정의하지 마세요. 데이터 디렉터리나 데이터베이스 이름을 바꿀 필요는 없습니다.
5. 데이터베이스 마이그레이션과 상태 점검을 실행한 다음, 기존 워크스페이스 정책에 따라 Flow를 활성화합니다.

롤백은 안전합니다. 이전 릴리스에서는 이전 이름이 그대로 동작하며 새 헤더는 무시됩니다.
