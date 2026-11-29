## 11-05. 워크플로우에서 에이전트 부르기 — Message an Agent 노드

> **에이전트는 밖에서도 부르지만, 워크플로우 안에서도 부를 수 있습니다.**

---

## 노드의 역할

Message an Agent 노드는 워크플로우 중간에서 에이전트에게 메시지를 보내고, 그 답을 다음 노드로 넘깁니다. 에이전트는 자기 지시문, 도구, 메모리를 그대로 가지고 실행됩니다.

```
[Webhook] → [데이터 정리] → [Message an Agent] → [Slack 게시]
```

## 설정 항목

| 항목 | 설명 |
| --- | --- |
| Agent | 같은 프로젝트의 에이전트 중 선택. 또는 노드 안에서 인라인 정의 |
| Message | 사람에게 말하듯 요청. 표현식으로 앞 노드 데이터 삽입 가능 |
| Require Specific Output Format | 뒤 노드가 정해진 형태를 필요로 할 때 켬 |

### 메시지 예시

```
환불 요청 {{ $json.order_id }} 건을 처리하고, 고객에게 승인되었음을 확인해 줘.
```

### 구조화 출력

뒤 노드가 표 형태를 기대한다면 출력 형식을 강제합니다.

- Generate From JSON Example — 예시 객체를 붙이면 스키마를 자동 생성 (예시의 모든 속성이 필수)
- Define Using JSON Schema — 직접 스키마 작성

주의: 구조화 출력 지원은 모델 제공자에 따라 다릅니다. 가능하면 모든 속성을 required로 두는 편이 안정적입니다.

## 초안과 게시본

| 실행 종류 | 사용되는 버전 |
| --- | --- |
| 수동 실행, 채팅 실행 | 현재 초안 |
| 운영(스케줄·웹훅 등) | 게시된 버전 |

지시문을 고쳤는데 운영 결과가 그대로라면, 게시를 잊었을 가능성이 큽니다.

## 비용

메시지 한 번은 실행 1회입니다. 일반 워크플로우 실행과 같은 쿼터를 씁니다. 루프 안에서 에이전트를 부르면 반복 횟수만큼 실행이 늘어납니다. 100건을 한 번에 처리하려고 루프를 돌리면 100회로 계산될 수 있으니, 배치로 묶어 한 번에 넘기는 편이 좋습니다.

## 언제 노드 대신 에이전트를 쓸까

| 상황 | 선택 |
| --- | --- |
| 순서가 정해진 작업 | 일반 노드 |
| 입력에 따라 판단이 필요 | AI Agent 노드 또는 Message an Agent |
| 여러 팀이 같은 판단을 공유 | Agents (한 곳에서 수정, 전체 반영) |
| 대화 맥락을 이어 가야 함 | Agents (세션 저장) |

---

### 참고한 공식 문서

- n8n Docs — Message an Agent node: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.messageanagent
- n8n Docs — Build and manage agents: https://docs.n8n.io/build/build-and-manage-agents
- n8n Blog — Introducing n8n Agents: https://blog.n8n.io/introducing-n8n-agents/
