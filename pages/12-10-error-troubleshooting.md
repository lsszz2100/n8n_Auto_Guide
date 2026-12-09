n8n에서 오류를 만났을 때 볼 곳은 정해져 있습니다. 첫째 실행 기록(Executions), 둘째 실패한 노드의 오류 메시지와 HTTP 코드, 셋째 그 노드에 들어온 입력 데이터입니다. 이 셋을 보면 대부분의 오류는 원인이 바로 나옵니다. 그다음 단계가 재발을 막는 일인데, 워크플로마다 Error Workflow를 붙여 두면 실패를 사람이 발견하기 전에 알림으로 먼저 받습니다.

## 1. 실행 기록에서 실패 지점 찾기

1. 왼쪽 패널의 Overview 또는 워크플로의 Executions 탭을 엽니다.
2. Status를 Error로 걸러 가장 최근 실패를 엽니다.
3. 빨간 표시가 된 노드를 클릭합니다. 오류 메시지, HTTP 상태 코드, 실패한 항목이 표시됩니다.
4. 입력 데이터를 봅니다. 값이 비어 있거나 형식이 다른 경우가 절반입니다.
5. 이전 성공 실행과 비교합니다. 입력만 달라졌는지, 노드 설정이 바뀌었는지 구분됩니다.

## 2. 노드 단위로 막는 세 가지 장치

| 설정 | 위치 | 쓰는 경우 |
| --- | --- | --- |
| Retry On Fail | 노드 설정 → Settings | 일시적 오류(429, 타임아웃, 5xx)를 자동으로 다시 시도 |
| On Error: Continue | 노드 설정 → Settings | 실패해도 다음 노드로 진행. 선택 항목 처리에 적합 |
| On Error: Continue (using error output) | 노드 설정 → Settings | 실패한 항목만 별도 경로로 보내 기록·알림 |
| Always Output Data | 노드 설정 → Settings | 결과가 비어도 다음 노드가 돌게 함 |
| Stop and Error | 노드 추가 | 조건에 걸리면 일부러 실패시켜 알림 경로를 태움 |

Retry는 최대 시도 횟수와 시도 간 대기 시간을 함께 정합니다. 429가 나는 API라면 대기를 30초 이상으로 두고 횟수는 2~3회로 제한합니다. 무한 재시도는 같은 오류를 반복하며 호출 한도만 태웁니다.

## 3. Error Workflow로 알림 받기

1. 새 워크플로를 만들고 첫 노드를 Error Trigger로 둡니다.
2. 이름을 Error Handler로 저장합니다.
3. 알림 노드(슬랙, 텔레그램, 메일)를 잇고 아래 값을 표현식으로 넣습니다.

```
워크플로: {{ $json.workflow.name }}
실패 노드: {{ $json.execution.lastNodeExecuted }}
메시지: {{ $json.execution.error.message }}
실행 링크: {{ $json.execution.url }}
```

4. 알림을 받을 워크플로를 열고 Settings → Error workflow에서 Error Handler를 고릅니다.
5. 일부러 실패시켜 알림이 오는지 확인합니다. Stop and Error 노드로 확인하면 됩니다.

하나의 Error Workflow를 여러 워크플로에 붙일 수 있습니다. Error Trigger가 받는 데이터에는 실행 ID, 실행 링크, 오류 메시지, 스택, 마지막으로 실행된 노드 이름, 워크플로 이름이 들어 있습니다. 다만 트리거 노드 자체에서 실패한 경우에는 실행이 만들어지지 않아 실행 ID와 링크가 없고, 대신 `trigger.error` 아래에 정보가 담깁니다. 스케줄 트리거가 설정 오류로 발동하지 못하는 경우가 여기에 해당합니다.

## 4. 자주 나는 오류와 처방

| 메시지 | 원인 | 처방 |
| --- | --- | --- |
| 401 Unauthorized | 토큰 만료, 자격 증명 오류 | 자격 증명을 다시 연결하고, 토큰 회전 정책 확인 |
| 403 Forbidden | 권한 부족, 범위 미승인 | 앱 권한과 OAuth 범위를 확인하고 재설치·재동의 |
| 429 Too Many Requests | 호출 한도 초과 | Retry 대기 시간을 늘리고 배치 크기를 줄임 |
| ETIMEDOUT, ECONNRESET | 네트워크, 외부 서비스 지연 | 타임아웃을 늘리고 재시도, 실패 시 다음 실행에 이어받기 |
| Cannot read properties of undefined | 앞 노드에 필드가 없음 | IF로 존재를 확인하거나 표현식에 기본값 지정 |
| Expression error | 표현식 문법 오류 | `$json` 경로를 실제 데이터와 대조 |
| The resource you are requesting could not be found | 시트·페이지 ID 오류 | 대상 문서 ID와 공유 상태 확인 |
| Workflow could not be started | 동시 실행 초과, 메모리 부족 | 동시 실행 수를 줄이고 워크플로를 쪼갬 |
| JSON parameter needs to be valid JSON | 본문 형식 오류 | JSON 모드에서 따옴표와 개행 확인 |

## 5. 재발을 막는 습관

- 자주 도는 워크플로에는 반드시 Error Workflow를 붙입니다. 알림이 없으면 며칠 뒤에야 안다는 것이 가장 큰 손실입니다.
- 외부에 쓰는 작업에는 중복 방지 키를 둡니다. 재시도로 같은 행이 두 번 들어가는 사고가 흔합니다.
- 삭제, 결제, 대량 발송은 실행 전에 별도 확인 단계를 둡니다.
- 개인정보가 실행 기록에 남지 않도록, 필요한 값만 다음 노드로 넘깁니다.
- 업그레이드 전후로 실행 기록을 비교합니다. 3.0처럼 큰 변경이 있으면 노드 동작이 달라질 수 있습니다.

## 관련 페이지

- [04-06. 에러 핸들링 완전 가이드](https://wikidocs.net/338275)
- [04-07. 디버깅 기법과 팁](https://wikidocs.net/338276)
- [12-05. n8n 텔레그램 봇 만들기](https://wikidocs.net/512533)
- [12-06. n8n 슬랙 알림 자동화](https://wikidocs.net/512534)
- [12-08. n8n 웹훅(Webhook) 사용법](https://wikidocs.net/512536)

## 참고한 공식 문서

- n8n Docs — Handle errors gracefully: https://docs.n8n.io/flow-logic/error-handling/
- n8n Docs — Error Trigger: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.errortrigger/
- n8n Docs — Stop and Error: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.stopanderror/

기준일 2026년 12월 9일. 오류 데이터 구조는 n8n 3.5.4 문서의 예시를 따랐습니다.
