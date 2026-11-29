## 11-03. n8n Agents — 워크플로우 옆에 서는 새로운 단위

> **2026년 9월, n8n은 "에이전트"를 워크플로우와 동등한 1급 개체로 만들었습니다.**

---

## 무엇이 달라졌나

기존에도 AI Agent 노드가 있었습니다. Agents는 그것과 다릅니다.

| 구분 | AI Agent 노드 | n8n Agents |
| --- | --- | --- |
| 위치 | 워크플로우 안의 노드 | 프로젝트 안의 독립 개체 |
| 만드는 법 | 노드를 캔버스에 놓고 연결 | Agent Builder에서 지시문 중심으로 구성 |
| 실행 지점 | 워크플로우 실행 중 | Slack·Telegram·Linear·Discord·스케줄, 또는 다른 워크플로우에서 호출 |
| 재사용 | 다른 워크플로우에서 복사 | 같은 에이전트를 어디서든 호출, 수정하면 전체 반영 |
| 세션 | 실행 이력 | 대화 세션 저장·재개·감사 |

기존 AI Agent 노드는 그대로 동작합니다. 3.0에서 v1 노드만 정리됩니다.

## 에이전트를 구성하는 부품

Agent Builder에서 다음 항목을 채웁니다.

| 부품 | 설명 |
| --- | --- |
| 모델 | 자격 증명이 있는 아무 모델, 또는 n8n Gateway 크레딧 |
| 지시문(Instructions) | 역할, 말투, 해야 할 일과 하지 말아야 할 일, 선호 도구 |
| 도구(Tools) | MCP 서버, n8n 기본 통합, 워크플로우, 커스텀 도구 |
| 웹 검색 | 모델의 네이티브 검색 또는 대체 서비스 |
| 스킬(Skills) | 재사용 가능한 지시문 + 참고 파일 |
| 채널 | Slack, Telegram, Linear, Discord |
| 스케줄 | 게시 후 주기 실행 |
| 서브에이전트 | 다른 에이전트에 위임 |
| 지식(Knowledge) | csv, pdf, md, txt 업로드 (Cloud), 벡터 스토어 |
| 메모리 | 세션 메모리 + 세션 간 기억(episodic) |

## 도구의 세 가지 종류와 선택 기준

n8n은 도구를 세 갈래로 나누고, 상황에 따라 고르라고 안내합니다.

1. **MCP 서버** — 서비스 하나를 연결하면 그 도구 묶음이 통째로 들어옵니다. 설정이 가장 빠르고, 필요 없는 도구는 끌 수 있습니다.
2. **n8n 도구·노드** — 이미 쓰는 통합을 특정 동작 하나로 고정합니다. 설정은 더 필요하지만 에이전트가 할 수 있는 일이 정확히 제한됩니다.
3. **워크플로우** — 이미 만든 프로세스를 그대로 도구로 씁니다. 가장 통제가 강합니다.

정리하면 이렇습니다.

- 정해진 순서로 정확히 돌아야 한다 → 노드
- 에이전트가 고르되 행동은 고정 → n8n 도구
- 에이전트가 판단해서 여러 도구를 써야 한다 → MCP 서버

## 비용과 세션

- 에이전트와 한 번 주고받는 것이 **실행 1회**로 계산됩니다.
- 워크플로우 도구 호출과 서브에이전트 호출은 별도로 세지 않습니다.
- 에이전트는 워크플로우 실행 쿼터를 함께 씁니다.
- n8n Assistant로 에이전트를 만들면 AI 크레딧을 씁니다.

## 아직 Preview입니다

공식 문서가 분명히 밝힙니다. 에이전트는 Preview이며 실수할 수 있고 동작이 바뀔 수 있습니다. 운영에 넣을 때는 다음을 지키세요.

- 민감한 도구에는 승인(Approve tool calls)을 겁니다.
- 게시 전에 Preview로 충분히 대화해 봅니다.
- 결과를 로그로 남기고 주기적으로 검토합니다.

---

### 참고한 공식 문서

- n8n Blog — Introducing n8n Agents (2026-09-25): https://blog.n8n.io/introducing-n8n-agents/
- n8n Docs — Build and manage agents: https://docs.n8n.io/build/build-and-manage-agents
- n8n Docs — What agents do: https://docs.n8n.io/build/integrate-ai/understand-ai-components/what-agents-do
- n8n Blog — One-click connection to 70 MCP servers: https://blog.n8n.io/one-click-connection-to-70-mcp-servers-and-when-to-use-them/
