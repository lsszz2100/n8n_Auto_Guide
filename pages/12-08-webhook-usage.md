웹훅은 n8n을 API 서버처럼 쓰는 방법입니다. 외부 서비스가 특정 주소로 요청을 보내면 워크플로가 시작됩니다. 처음 붙일 때 404가 나는 이유는 거의 하나입니다. 테스트 URL과 운영 URL을 헷갈렸기 때문입니다. 테스트 URL은 수신 대기를 누른 동안에만 살아 있고, 운영 URL은 워크플로를 게시해야 열립니다.

## 테스트 URL과 운영 URL

| 구분 | 주소 모양 | 살아 있는 조건 | 데이터 확인 |
| --- | --- | --- | --- |
| 테스트 | `.../webhook-test/경로` | Listen for test event 또는 Execute workflow를 누른 동안 한 번 | 에디터에 바로 표시 |
| 운영 | `.../webhook/경로` | 워크플로를 게시(활성화)한 동안 계속 | 실행 기록에서 확인 |

개발할 때는 테스트 URL로 요청 형식을 확인하고, 확인이 끝나면 호출하는 쪽 주소를 운영 URL로 바꾸고 워크플로를 게시합니다. 게시하지 않은 채 운영 URL을 부르면 `404 The requested webhook is not registered`가 돌아옵니다.

## 기본 설정

| 항목 | 값 |
| --- | --- |
| HTTP Method | POST, GET, PUT, PATCH, DELETE, HEAD 중 선택 |
| Path | 비우면 임의 문자열, 직접 정할 수도 있음. 예: `order-created` |
| Authentication | None, Basic, Header, JWT, n8n User Auth |
| Respond | Immediately, When Last Node Finishes, Using Respond to Webhook node |
| Response Code | 200, 201, 202 등 |
| Response Data | First Entry, All Entries, No Data 등 |

경로에는 변수를 넣을 수 있습니다. `order/:orderId`로 두면 요청 경로의 값이 `$json.params.orderId`로 들어옵니다. 쿼리 문자열은 `$json.query`, 본문은 `$json.body`, 헤더는 `$json.headers`에서 꺼냅니다.

본문 크기 상한은 16MB입니다. 셀프 호스팅이면 `N8N_PAYLOAD_SIZE_MAX`로 늘릴 수 있지만, 큰 파일을 주고받는 용도라면 웹훅 대신 파일 저장소를 거치는 편이 낫습니다.

## 응답을 돌려주는 세 가지 방식

1. Immediately: 요청을 받자마자 응답하고 워크플로는 뒤에서 계속 돕니다. 호출하는 쪽이 오래 기다리지 않아야 할 때 씁니다.
2. When Last Node Finishes: 마지막 노드의 결과를 응답 본문으로 돌려줍니다. 간단한 조회 API에 적합합니다.
3. Respond to Webhook: 응답 시점과 내용을 노드로 직접 정합니다. 처리 중간에 200을 먼저 주고, 실패 시 500을 주는 식의 제어가 됩니다.

## 붙이는 순서

1. Webhook 노드를 추가하고 Method와 Path를 정합니다.
2. 테스트 URL을 복사해 호출하는 쪽(예: 결제 서비스, 폼, 스크립트)에 넣습니다.
3. Listen for test event를 누르고 실제 요청을 한 번 보냅니다. 데이터 구조가 에디터에 나타납니다.
4. 뒤에 처리 노드를 붙이고 표현식으로 값을 꺼냅니다.
5. 확인이 끝나면 워크플로를 게시하고, 호출하는 쪽 주소를 운영 URL로 바꿉니다.
6. 호출하는 쪽에 응답 코드를 확인하는 로직이 있는지 봅니다. 2xx가 아니면 재전송하는 서비스가 많습니다.

## 자주 하는 실수

- 증상: 404, `The requested webhook ... is not registered`.
- 원인: 워크플로가 게시되지 않았거나, 테스트 URL을 게시 후에 쓰고 있거나, 경로가 다릅니다.
- 해결: 게시 상태와 주소를 함께 확인합니다. 테스트 중이면 Listen을 누른 채로 요청합니다.

- 증상: 403 또는 401.
- 원인: Webhook 노드에 인증을 걸어 두고 호출하는 쪽에 헤더가 없습니다.
- 해결: Header Auth를 쓸 때는 `Authorization`이나 사용자 정의 헤더 이름과 값을 정확히 맞춥니다. Basic은 `아이디:비밀번호`를 base64로 보냅니다.

- 증상: 내 컴퓨터에서는 되는데 외부 서비스에서 못 붙는다.
- 원인: `localhost`나 사설 IP는 인터넷에서 접근할 수 없습니다.
- 해결: 공인 주소가 있는 서버에 n8n을 두거나, 임시 터널을 씁니다. n8n 문서는 cloudflared 터널 사용법을 안내합니다. 운영에는 터널보다 고정 주소를 권합니다.

- 증상: 본문이 비어 있다.
- 원인: Content-Type이 JSON이 아닌데 JSON으로 읽으려 했거나, GET 요청에 본문을 넣었습니다.
- 해결: 호출하는 쪽 Content-Type을 `application/json`으로 맞추고, GET은 쿼리로 값을 넘깁니다.

- 증상: 같은 경로에 다른 워크플로가 반응한다.
- 원인: 경로는 인스턴스 전체에서 겹치면 안 됩니다.
- 해결: 경로에 서비스 이름을 붙여 중복을 피합니다.

## 보안에서 반드시 할 것

- 인증 없는 웹훅은 인터넷에 열린 문입니다. 최소한 Header Auth를 겁니다.
- 메일 발송, 결제, 삭제 같은 일을 하는 웹훅은 서명 검증을 더합니다. 제공자가 서명 헤더를 준다면 HMAC으로 검증합니다.
- 같은 요청이 두 번 들어와도 결과가 한 번만 생기도록 중복 키를 둡니다. 결제 웹훅은 재전송이 흔합니다.
- 응답에 내부 오류 메시지를 그대로 싣지 않습니다. 오류는 실행 기록과 알림으로 남기고, 호출자에게는 짧은 메시지만 돌려줍니다.

## 관련 페이지

- [06-07. n8n 웹훅(Webhook)으로 외부 서비스 연결하기](https://wikidocs.net/338293)
- [03-07. HTTP Request 노드로 API 호출](https://wikidocs.net/338266)
- [12-01. n8n 구글 시트 연동하기](https://wikidocs.net/512529)
- [12-10. n8n 오류가 났을 때 해결법](https://wikidocs.net/512538)
- [08-05. 보안 모범 사례](https://wikidocs.net/338308)

## 참고한 공식 문서

- n8n Docs — Webhook node: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/
- n8n Docs — Respond to Webhook: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/
- n8n Docs — Webhook 자격 증명: https://docs.n8n.io/integrations/builtin/credentials/webhook/

기준일 2026년 12월 9일. n8n 3.5.4 문서에서 확인했습니다.
