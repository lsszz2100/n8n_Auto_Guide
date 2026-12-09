슬랙 알림이 텔레그램보다 손이 가는 이유는 권한과 채널 참여 두 단계가 더 있기 때문입니다. 순서만 지키면 어렵지 않습니다. Slack 앱을 만들어 `chat:write` 권한을 주고, Bot 토큰을 n8n 자격 증명에 넣고, 봇을 알림을 보낼 채널에 초대하면 끝입니다. 이 세 번째 단계를 빼먹어 `not_in_channel`이 나는 경우가 가장 많습니다.

## 1단계. Slack 앱 만들기

1. [Slack API 앱 페이지](https://api.slack.com/apps)를 엽니다.
2. Create New App → From a manifest를 고릅니다. 권한을 한 번에 설정할 수 있어 손이 덜 갑니다.
3. 워크스페이스를 고르고 아래 매니페스트를 붙여 넣습니다. 이름은 원하는 대로 바꿉니다.

```json
{
  "display_information": { "name": "n8n 알림" },
  "features": { "bot_user": { "display_name": "n8n 알림" } },
  "oauth_config": {
    "scopes": {
      "bot": ["chat:write", "channels:read", "groups:read", "users:read"]
    }
  },
  "settings": { "org_deploy_enabled": false, "socket_mode_enabled": false }
}
```

4. Create를 누르고 생성된 앱의 OAuth & Permissions로 갑니다.
5. Install to Workspace를 누르고 Allow를 선택합니다. 워크스페이스 관리자 권한이 필요합니다.
6. Bot User OAuth Token(`xoxb-`로 시작)을 복사합니다.

## 2단계. n8n 자격 증명

1. n8n에서 Credentials → Create Credential → Slack API를 고릅니다.
2. Access Token에 `xoxb-` 토큰을 붙여 넣습니다.
3. 저장하고 노드에서 선택합니다.

슬랙 노드는 OAuth2 인증도 지원합니다. 여러 워크스페이스를 오가거나 토큰을 직접 다루고 싶지 않다면 OAuth2가 편합니다. 반면 Slack Trigger 노드는 API 액세스 토큰 방식만 됩니다. 트리거를 쓸 계획이면 토큰 방식을 고릅니다.

## 3단계. 채널 ID와 봇 초대

채널 ID는 채널 이름을 클릭했을 때 주소 끝에서 확인합니다. `https://내팀.slack.com/archives/C0123456789`에서 `C0123456789`가 ID입니다. 채널 세부정보 하단에도 표시됩니다.

그다음 채널에서 봇을 부릅니다. 채널 입력창에 아래를 입력하고 초대합니다.

```
/invite @n8n 알림
```

비공개 채널은 특히 이 단계가 필수입니다. 초대하지 않으면 봇이 채널의 존재조차 알 수 없습니다.

## 4단계. 메시지 보내기

| 노드 항목 | 값 |
| --- | --- |
| Resource | Message |
| Operation | Send |
| Channel | By ID로 채널 ID 입력, 또는 목록에서 선택 |
| Message Type | Simple Text Message 또는 Blocks |
| Text | 보낼 내용 |

알림 문구는 슬랙 서식(mrkdwn)을 쓸 수 있습니다. `*굵게*`, `<https://주소|표시할 글자>`, 백틱으로 감싼 코드가 동작합니다. 표가 필요하면 Blocks를 쓰고, 간단한 알림은 Simple Text가 안전합니다.

## 자주 하는 실수

- 증상: `channel_not_found`.
- 원인: 채널 ID가 틀렸거나, 봇이 비공개 채널에 초대되지 않았습니다.
- 해결: 주소에서 ID를 다시 복사하고 `/invite`로 봇을 넣습니다.

- 증상: `not_in_channel`.
- 원인: 공개 채널이지만 봇이 참여하지 않았습니다.
- 해결: 같은 방법으로 초대합니다. 공개 채널도 기본은 초대가 필요합니다.

- 증상: `missing_scope`, `needed: chat:write`.
- 원인: 매니페스트를 붙이지 않고 앱을 만들었거나, 권한 추가 후 재설치하지 않았습니다.
- 해결: OAuth & Permissions에서 권한을 추가하고 Reinstall to Workspace를 누릅니다. 재설치 전 토큰은 새 권한을 갖지 않습니다.

- 증상: `invalid_auth`, `token_revoked`.
- 원인: 토큰이 재발급됐거나 앱이 제거됐습니다.
- 해결: 새 Bot 토큰을 받아 자격 증명을 갱신합니다. 토큰 로테이션을 켠 워크스페이스는 주기적 갱신이 필요합니다.

- 증상: Slack Trigger가 붙지 않는다.
- 원인: Event Subscriptions가 꺼져 있거나 Request URL이 n8n의 공개 주소가 아닙니다. 슬랙은 앱당 요청 URL 하나만 허용합니다.
- 해결: Event Subscriptions를 켜고 n8n의 운영 웹훅 URL을 넣습니다. 테스트는 테스트 URL로 먼저 확인한 뒤 운영 URL로 바꿉니다.

## 주의사항

- 알림 채널과 업무 채널을 분리합니다. 자동화 알림이 고객 채널에 섞이면 되돌리기 어렵습니다.
- 권한은 필요한 것만 줍니다. 읽기 권한까지 넓히면 봇이 대화 내용을 읽을 수 있습니다.
- 무료 워크스페이스는 메시지 보관 정책이 짧습니다. 알림 기록을 남겨야 한다면 외부에 따로 적재합니다.

## 관련 페이지

- [06-02. n8n 슬랙(Slack) 봇 만들기](https://wikidocs.net/338288)
- [12-05. n8n 텔레그램 봇 만들기](https://wikidocs.net/512533)
- [12-10. n8n 오류가 났을 때 해결법](https://wikidocs.net/512538)
- [09-04. 모니터링과 알림 설정](https://wikidocs.net/338313)
- [12-07. n8n ChatGPT API 비용 줄이기](https://wikidocs.net/512535)

## 참고한 공식 문서

- n8n Docs — Slack credentials: https://docs.n8n.io/integrations/builtin/credentials/slack/
- n8n Docs — Slack node: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.slack/
- Slack API — 앱 만들기: https://api.slack.com/apps

기준일 2026년 12월 9일.
