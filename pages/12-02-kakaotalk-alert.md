n8n에는 카카오톡 전용 노드가 없습니다. 그래서 카카오톡 알림은 HTTP Request 노드로 카카오 메시지 API를 직접 호출해 만듭니다. 보낼 수 있는 대상은 크게 둘입니다. 나와의 채팅으로 보내는 나에게 보내기, 그리고 비즈니스 채널을 통해 고객에게 보내는 알림톡입니다. 개인 자동화 알림이라면 나에게 보내기가 훨씬 간단하고, 하루 호출 한도 안에서 무료로 쓸 수 있습니다.

## 나에게 보내기 한 번에 정리

| 항목 | 값 |
| --- | --- |
| 방식 | REST API, POST |
| 주소 | `https://kapi.kakao.com/v2/api/talk/memo/default/send` |
| 인증 | OAuth2 액세스 토큰, 범위 `talk_message` |
| 본문 형식 | `application/x-www-form-urlencoded; charset=utf-8` |
| 본문 필드 | `template_object` 하나에 JSON 문자열 |
| 성공 응답 | `{"result_code":0}` |
| 글자 수 제한 | 텍스트 200자, 링크 필수 |

## 1단계. 카카오 개발자 앱 만들기

1. [카카오 디벨로퍼스](https://developers.kakao.com)에 로그인하고 내 애플리케이션 → 애플리케이션 추가하기를 누릅니다.
2. 앱 이름과 사업자 정보(개인이면 본인 정보)를 넣고 저장합니다.
3. 앱 설정 → 플랫폼 키에서 REST API 키를 확인합니다. 이것이 OAuth2의 클라이언트 ID입니다.
4. 같은 화면의 카카오 로그인 리디렉션 URI에 n8n 주소를 넣습니다.

```
https://내-n8n-도메인/rest/oauth2-credential/callback
```

로컬이면 `http://localhost:5678/rest/oauth2-credential/callback`입니다. 끝 슬래시와 http/https를 정확히 맞춥니다.

5. 클라이언트 시크릿을 발급하고 활성화합니다. 시크릿을 켜지 않으면 토큰 요청이 거절될 수 있습니다.

## 2단계. 카카오 로그인과 동의 항목

1. 제품 설정 → 카카오 로그인을 사용 설정으로 바꿉니다.
2. 카카오 로그인 → 동의항목에서 `카카오톡 메시지 전송(talk_message)`을 찾아 설정을 누릅니다.
3. 동의 단계를 선택 동의로 두고, 동의 목적에 "개인 자동화 알림 수신"처럼 실제 용도를 적습니다.
4. 저장합니다. 이 범위가 꺼져 있으면 메시지 발송 시 `insufficient scopes` 오류가 납니다.

## 3단계. n8n OAuth2 자격 증명

HTTP Request 노드에서 Authentication을 Generic Credential Type으로, Generic Auth Type을 OAuth2 API로 고른 뒤 새 자격 증명을 만듭니다.

| 자격 증명 항목 | 넣을 값 |
| --- | --- |
| Grant Type | Authorization Code |
| Authorization URL | `https://kauth.kakao.com/oauth/authorize` |
| Access Token URL | `https://kauth.kakao.com/oauth/token` |
| Client ID | REST API 키 |
| Client Secret | 클라이언트 시크릿 코드 |
| Scope | `talk_message` |
| Authentication | Body |

Authentication을 Body로 두는 것이 핵심입니다. 기본값인 Header로 두면 카카오가 토큰 요청을 거절합니다. 설정을 마치고 Connect를 눌러 카카오 계정으로 로그인한 뒤 저장합니다.

## 4단계. HTTP Request 노드

| 노드 항목 | 값 |
| --- | --- |
| Method | POST |
| URL | `https://kapi.kakao.com/v2/api/talk/memo/default/send` |
| Authentication | Generic Credential Type → OAuth2 API |
| Send Headers | 켜고 `Content-Type: application/x-www-form-urlencoded;charset=utf-8` |
| Send Body | 켜고 Body Content Type은 Form Urlencoded |
| Body 파라미터 | 이름 `template_object`, 값은 아래 JSON 문자열 |

```json
{"object_type":"text","text":"매일 09시 보고: 신규 주문 12건, 매출 480,000원","link":{"web_url":"https://example.com/dashboard"},"button_title":"대시보드 열기"}
```

`link.web_url`은 카카오 개발자 콘솔의 제품 링크 관리에 등록한 도메인이어야 합니다. 등록하지 않은 주소를 넣으면 링크 오류로 발송이 거절됩니다. 알림만 필요하고 버튼이 필요 없으면 `button_title`을 빼고 `link`는 그대로 둡니다.

응답이 왔을 때 실제 발송 여부는 `result_code`로 판정합니다. HTTP 200이어도 `result_code`가 0이 아니면 메시지는 가지 않았습니다. IF 노드로 `{{ $json.result_code }}`가 0인지 확인하고, 아니면 실패 경로로 보냅니다.

## 긴 내용은 이렇게 나눕니다

텍스트 템플릿은 200자까지만 들어갑니다. 보고서 전문을 보내려면 요약 200자와 링크를 보내고, 전문은 링크 뒤에 두는 방식이 안전합니다. 여러 줄이 필요하면 피드나 리스트 템플릿을 쓰거나, 200자 안에서 줄바꿈(`\n`)으로 문단을 나눕니다.

## 자주 하는 실수

- 증상: 401 Unauthorized, `msg`에 토큰 관련 문구가 나온다.
- 원인: 자격 증명의 Scope가 비었거나, Authentication이 Header로 되어 있거나, 카카오 로그인 사용 설정이 꺼져 있습니다.
- 해결: Scope에 `talk_message`를 넣고 Authentication을 Body로 바꾼 뒤 다시 연결합니다.

- 증상: 403, `insufficient scopes` 또는 `[talk_message] scopes ... Enable it first`.
- 원인: 동의항목에서 카카오톡 메시지 전송이 꺼져 있습니다.
- 해결: 콘솔에서 켜고, 기존 토큰은 범위가 반영되지 않으므로 자격 증명을 다시 연결합니다.

- 증상: 400, `template_object is invalid`.
- 원인: 본문을 JSON으로 보냈거나, 따옴표 이스케이프가 깨졌습니다.
- 해결: Body Content Type을 Form Urlencoded로 두고, `template_object` 값 칸에 한 줄 JSON 문자열을 넣습니다. n8n 표현식으로 조립할 때는 `JSON.stringify()`를 써서 문자열로 만듭니다.

- 증상: 며칠 잘 되다가 갑자기 알림이 끊긴다.
- 원인: 리프레시 토큰이 회전했거나 만료됐습니다. 카카오는 리프레시 토큰 만료가 한 달 안쪽으로 남으면 갱신 응답에 새 토큰을 함께 내려줍니다.
- 해결: 자격 증명 방식(OAuth2)을 쓰면 n8n이 새 토큰을 저장합니다. 반면 노드 파라미터에 액세스 토큰을 직접 적어 두면 갱신되지 않아 반드시 끊깁니다.

## 주의사항

- 나에게 보내기는 본인에게만 보낼 수 있습니다. 고객에게 보내려면 알림톡(비즈니스 채널, 발신 프로필, 템플릿 검수)이라는 별도 상품이 필요합니다.
- 호출 한도는 카카오 콘솔의 쿼터 화면에서 확인합니다. 자료에 따라 하루 1,000건 수준으로 안내되지만 앱 상태에 따라 다르므로, 대량 발송 전에 실제 값을 확인합니다.
- 메시지에 개인정보나 결제 정보를 넣지 않습니다. 카카오톡은 잠금 화면에 내용이 그대로 보입니다.
- 업무 알림을 여러 명이 받아야 한다면 카카오톡보다 텔레그램이나 슬랙이 적합합니다. 이 경우 12-05, 12-06을 참고합니다.

## 관련 페이지

- [12-05. n8n 텔레그램 봇 만들기](https://wikidocs.net/512533)
- [12-06. n8n 슬랙 알림 자동화](https://wikidocs.net/512534)
- [03-07. HTTP Request 노드로 API 호출](https://wikidocs.net/338266)
- [04-06. 에러 핸들링 완전 가이드](https://wikidocs.net/338275)
- [12-09. n8n 스케줄러(Cron) 설정](https://wikidocs.net/512537)

## 참고한 공식 문서

- 카카오 디벨로퍼스 — 카카오톡 메시지 REST API: https://developers.kakao.com/docs/ko/kakaotalk-message/rest-api
- 카카오 디벨로퍼스 — 메시지 템플릿: https://developers.kakao.com/docs/ko/message-template/common
- n8n Docs — HTTP Request node: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/

기준일 2026년 12월 9일. 카카오 API 주소와 파라미터는 공식 문서에서, n8n 설정 항목은 n8n 3.5.4 문서에서 확인했습니다.
