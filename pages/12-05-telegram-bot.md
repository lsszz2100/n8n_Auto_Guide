텔레그램은 n8n에서 가장 손이 적게 가는 알림 채널입니다. 봇 하나 만들고 토큰을 자격 증명에 넣으면, 개인 채팅이든 채널이든 바로 보낼 수 있습니다. 순서는 BotFather에서 토큰 받기, n8n 자격 증명 등록, 채팅 ID 확인, 메시지 전송 네 단계입니다. 채널로 보낼 때만 봇을 관리자로 추가하는 단계가 하나 더 붙습니다.

## 1단계. BotFather에서 봇 만들기

1. 텔레그램에서 `@BotFather`를 찾아 대화를 엽니다.
2. `/newbot`을 보냅니다.
3. 봇 표시 이름을 입력합니다. 한글도 됩니다.
4. 사용자 이름을 입력합니다. 반드시 `bot`으로 끝나야 하고, 이미 쓰는 이름은 거절됩니다.
5. BotFather가 `123456789:AAH...` 형태의 토큰을 줍니다. 이 값을 복사합니다.

봇 설정은 `/setdescription`, `/setcommands`로 나중에 바꿀 수 있습니다. 토큰이 노출됐다면 `/revoke`로 새로 발급받습니다.

## 2단계. n8n 자격 증명

1. Credentials → Create Credential → Telegram API를 고릅니다.
2. Access Token에 BotFather가 준 토큰을 붙여 넣고 저장합니다.
3. 노드에서 이 자격 증명을 선택합니다.

## 3단계. 채팅 ID 확인

개인 채팅은 먼저 봇에게 말을 걸어야 합니다. 봇을 열고 시작을 누른 뒤 아무 메시지나 보냅니다. 그다음 브라우저에서 아래 주소를 열면 `chat.id`가 보입니다.

```
https://api.telegram.org/bot<토큰>/getUpdates
```

응답에 `"chat":{"id":123456789,...}`가 있으면 그 숫자가 개인 채팅 ID입니다.

그룹은 봇을 그룹에 초대한 뒤 같은 방식으로 확인합니다. 그룹 ID는 `-100...`처럼 음수로 시작합니다. 채널은 채널 정보의 ID를 쓰거나, 봇을 관리자로 추가한 뒤 채널에 올린 글의 `getUpdates` 응답에서 확인합니다.

## 4단계. 메시지 보내기

| 노드 항목 | 값 |
| --- | --- |
| Resource | Message |
| Operation | Send Message |
| Chat ID | 위에서 확인한 숫자, 또는 `@채널사용자이름` |
| Text | 보낼 내용. 표현식으로 조립 |
| Additional Fields | Parse Mode, Disable Notification 등 필요할 때만 |

채널에 보내려면 봇을 채널 관리자로 추가하고 "게시물 게시" 권한을 줍니다. 이 단계를 빼면 `Bad Request: chat not found`나 `not enough rights`가 납니다.

텍스트는 텔레그램 자체 제한으로 한 번에 4,096자까지입니다. 그보다 길면 나눠 보내거나 파일로 첨부합니다.

## 시작 신호로 받기

봇에게 보낸 메시지로 워크플로를 시작하려면 Telegram Trigger 노드를 씁니다. Updates에 `message`를 고르고 워크플로를 게시합니다. 이때 n8n이 텔레그램에 웹훅을 등록하므로, 셀프 호스팅이라면 `WEBHOOK_URL`이 외부에서 접근 가능한 https 주소여야 합니다. 로컬 주소만 있으면 트리거가 붙지 않습니다.

## 자주 하는 실수

- 증상: `Bad Request: chat not found`.
- 원인: 봇에게 한 번도 말을 걸지 않았거나, 채팅 ID가 틀렸거나, 봇이 그룹·채널에서 나갔습니다.
- 해결: 봇과의 대화를 열어 시작을 누르고, `getUpdates`로 ID를 다시 확인합니다.

- 증상: `Forbidden: bot is not a member of the channel chat`.
- 원인: 채널에 봇이 없습니다.
- 해결: 채널 관리자 → 관리자 추가에서 봇을 넣고 게시 권한을 줍니다.

- 증상: `Forbidden: bot was blocked by the user`.
- 원인: 사용자가 봇을 차단했습니다.
- 해결: 차단을 해제해야 합니다. 자동화로는 풀 수 없습니다.

- 증상: `Conflict: can't use getUpdates method while webhook is active`.
- 원인: 같은 봇에 웹훅이 이미 걸려 있는데 다른 곳에서 수신 대기를 시도했습니다. n8n 인스턴스 두 곳에 같은 봇을 넣었을 때 자주 납니다.
- 해결: 한 인스턴스에서만 쓰거나, 다른 인스턴스의 워크플로를 끕니다.

- 증상: 메시지가 깨지거나 `can't parse entities`가 난다.
- 원인: Parse Mode를 Markdown이나 HTML로 두고 특수문자를 그대로 넣었습니다.
- 해결: Parse Mode를 비우거나, 특수문자를 이스케이프합니다. 알림 용도라면 서식 없는 텍스트가 가장 안전합니다.

## 주의사항

- 토큰은 비밀번호와 같습니다. 워크플로 JSON을 공유할 때 자격 증명이 함께 나가지 않도록 내보내기 방식을 확인합니다.
- 알림 문구에 고객 이름, 금액, 주소 같은 값을 넣을 때는 수신자를 확인합니다. 채널에 잘못 보내면 되돌릴 수 없습니다.
- 업무 알림은 조용한 시간대를 두는 편이 좋습니다. Disable Notification을 켜거나, 스케줄 단계에서 시간을 제한합니다.

## 관련 페이지

- [06-03. n8n 텔레그램 봇 만들기](https://wikidocs.net/338289)
- [12-06. n8n 슬랙 알림 자동화](https://wikidocs.net/512534)
- [12-02. n8n 카카오톡 알림 보내기](https://wikidocs.net/512530)
- [12-10. n8n 오류가 났을 때 해결법](https://wikidocs.net/512538)
- [09-04. 모니터링과 알림 설정](https://wikidocs.net/338313)

## 참고한 공식 문서

- n8n Docs — Telegram node: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.telegram/
- n8n Docs — Telegram credentials: https://docs.n8n.io/integrations/builtin/credentials/telegram
- Telegram Bot API: https://core.telegram.org/bots/api

기준일 2026년 12월 9일.
