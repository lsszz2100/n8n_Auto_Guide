## 11-06. MCP 서버 연결 — 70개 이상을 클릭으로

> **2026년 8월부터 Node 패널에서 OAuth 클릭 몇 번으로 주요 MCP 서버를 붙일 수 있습니다.**

---

## 무엇이 쉬워졌나

예전에는 Notion을 에이전트에 붙이려면 관리자에게 권한을 요청하고, 내부 통합을 만들고, 페이지를 공유하고, 여러 도구를 각각 설정해야 했습니다. 지금은 OAuth 한 번이면 에이전트가 페이지 검색, 회의록 참조, 드래프트 작성, 데이터베이스 갱신을 스스로 고를 수 있습니다.

연결 가능한 예: Notion, Stripe, GitLab, Apify, Linear, monday.com, Hugging Face, Airtable, Grafana, Miro, New Relic, Jotform, PandaDoc 등 70개 이상.

## 연결 방법

1. AI Agent 노드나 에이전트의 Tools에서 Add tool을 엽니다.
2. MCP 목록에서 서비스를 고릅니다.
3. OAuth로 로그인하고 권한을 승인합니다.
4. 필요 없는 도구는 개별적으로 끕니다.

목록에 없는 서비스는 MCP Client Tool에서 엔드포인트를 직접 지정합니다. 설정이 조금 더 필요하지만 어떤 MCP 서버든 붙일 수 있습니다.

## 3.3에서 달라진 인증 옵션

n8n 3.3(2026-11-17)부터 MCP Client와 MCP Client Tool 노드가 **일반 OAuth2 API 자격 증명**을 인증 옵션으로 받습니다.

- HTTP Request 노드와 MCP 서버에 같은 OAuth2 자격 증명을 재사용할 수 있습니다.
- OAuth 앱당 활성 토큰을 하나만 허용하는 제공자에 유용합니다.
- 다만 이 자격 증명에는 Resource URL(RFC 8707) 필드가 없습니다. 서버가 이를 요구하면 MCP OAuth2를 써야 합니다.
- 토큰이 아직 없는 client-credentials OAuth2 자격 증명의 최초 토큰 획득 문제도 함께 수정되었습니다.

## MCP를 쓸까, 노드를 쓸까

공식 블로그의 기준은 명확합니다.

| 상황 | 선택 | 이유 |
| --- | --- | --- |
| 정해진 API 호출을 정확히 실행 | 노드 | 입출력·에러 처리를 세밀하게 제어 |
| 에이전트가 고르되 행동은 고정 | n8n 도구 | 도구가 명확해 추론 부담이 적고 호출 수가 줄어듦 |
| 에이전트가 무엇을 할지 판단 | MCP 서버 | 연결 한 번으로 도구 묶음 제공, 개별 토글 가능 |

실무 팁: 처음에는 MCP로 붙여 보고, 호출이 불안정하거나 비용이 튀면 그 부분만 노드로 내리는 방식이 빠릅니다.

## 보안 주의

- MCP 서버는 그 서비스의 권한을 통째로 넘깁니다. 연결 시 허용 범위를 꼭 확인하세요.
- 위험한 도구(삭제, 결제, 발송)는 승인 필요로 설정합니다.
- 여러 사람이 쓰는 워크스페이스라면 어떤 자격 증명으로 연결했는지 기록해 둡니다.

---

### 참고한 공식 문서

- n8n Blog — Easier connections to 70 MCP servers (2026-08-10): https://blog.n8n.io/one-click-connection-to-70-mcp-servers-and-when-to-use-them/
- n8n Docs — Release notes, n8n 3.3 (2026-11-17): https://docs.n8n.io/changelog/release-notes
- n8n GitHub Releases — n8n@3.3.0: https://github.com/n8n-io/n8n/releases/tag/n8n%403.3.0
