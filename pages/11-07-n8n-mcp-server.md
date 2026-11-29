## 11-07. n8n이 MCP 서버가 되다 — 프롬프트로 워크플로우 만들기

> **2026년 4월부터 n8n의 MCP 서버는 워크플로우를 실행할 뿐 아니라 만들어 줍니다.**

---

## 두 가지를 구분하기

| 이름 | 무엇인가 |
| --- | --- |
| n8n MCP 서버 | n8n 인스턴스 전체를 외부 AI 클라이언트에 연결 |
| MCP Server Trigger 노드 | 워크플로우 하나를 MCP 서버로 노출 |

이 절에서 다루는 것은 첫 번째입니다.

## 무엇을 할 수 있나

- 프롬프트로 새 워크플로우 생성
- 기존 워크플로우 수정
- 워크플로우 검증(validate)
- 테스트 실행 및 테스트 데이터 생성

일반적인 흐름은 클라이언트가 스스로 반복합니다.

```
1. 워크플로우 생성
2. 검증 → 오류 발견
3. 수정 후 재검증
4. 테스트 실행 (필요하면 테스트 데이터 생성)
5. 실패하면 오류를 읽고 다시 수정
```

이 과정은 n8n이 클라이언트에 지시해서 생기는 것이 아니라, 대부분의 AI 클라이언트가 자연스럽게 하는 행동입니다.

## 어디서 쓰나

MCP를 지원하는 클라이언트라면 어디서든 됩니다. Claude, ChatGPT, Cursor, Windsurf 등입니다. 새 도구를 배울 필요가 없다는 것이 장점입니다.

## 어떤 에디션에서 되나

Cloud, Enterprise, 무료 셀프 호스팅 Community 모두에 기본 포함됩니다. n8n이 직접 유지하므로 별도 서비스를 함께 돌릴 필요가 없습니다.

## 실무에서의 기대치

공식 발표도 "복잡한 워크플로우는 두세 번의 시도가 필요하다"고 밝힙니다. 다음처럼 쓰면 만족도가 높습니다.

- 목적을 한 문장으로 명확히
- 트리거, 사용할 앱, 읽고 쓸 데이터, 성공·실패 시 동작을 함께 설명
- 생성 후 노드를 눈으로 검토
- 민감한 동작은 승인 추가

## n8n Assistant와의 차이

| 구분 | n8n Assistant | n8n MCP 서버 |
| --- | --- | --- |
| 위치 | n8n 화면 안 | 외부 AI 클라이언트 |
| 대상 | n8n 사용자 | Claude·ChatGPT 등 |
| 결과 | 워크플로우 초안 | 생성·검증·실행까지 반복 |

둘 다 "AI가 워크플로우를 만든다"는 점은 같지만, 작업하는 자리가 다릅니다.

---

### 참고한 공식 문서

- n8n Blog — n8n's MCP server can now build workflows (2026-04-29): https://blog.n8n.io/n8n-mcp-server/
- n8n Docs — Release notes: https://docs.n8n.io/changelog/release-notes
- n8n Docs — Use n8n Assistant: https://docs.n8n.io/build/ways-of-building-workflows/n8n-assistant
