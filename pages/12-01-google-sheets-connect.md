구글 시트 연동은 n8n에서 가장 많이 쓰이는 조합이면서 가장 많이 막히는 지점이기도 합니다. 결론부터 적으면, 막히는 원인은 대부분 세 가지입니다. Google Cloud에서 Sheets API와 Drive API를 둘 다 켜지 않았거나, OAuth 리디렉션 주소가 n8n 주소와 한 글자라도 다르거나, 시트를 OAuth로 연결한 계정에 공유하지 않은 경우입니다. 이 세 가지를 순서대로 확인하면 90퍼센트는 풀립니다.

## 먼저 확인할 것

| 확인 항목 | 정상 값 | 어긋났을 때 나타나는 증상 |
| --- | --- | --- |
| Sheets API 사용 설정 | 사용 설정됨 | 403, "Google Sheets API has not been used in project" |
| Drive API 사용 설정 | 사용 설정됨 | 파일 목록을 못 읽어 문서 선택이 비어 있음 |
| OAuth 리디렉션 URI | `https://내-n8n-주소/rest/oauth2-credential/callback` | redirect_uri_mismatch |
| 시트 공유 | 연결한 구글 계정에 편집자 이상 | 403, "The caller does not have permission" |
| 헤더 행 | 첫 행에 열 이름 | 값이 엉뚱한 열로 들어감 |

## 1단계. Google Cloud 프로젝트와 API

1. [Google Cloud Console](https://console.cloud.google.com)에서 프로젝트를 새로 만들거나 기존 프로젝트를 고릅니다.
2. 왼쪽 메뉴의 API 및 서비스 → 라이브러리로 갑니다.
3. `Google Sheets API`를 검색해 사용 설정합니다.
4. 같은 방법으로 `Google Drive API`도 사용 설정합니다. 시트 노드는 파일을 찾고 목록을 읽는 데 Drive API를 함께 씁니다.

## 2단계. OAuth 동의 화면

1. API 및 서비스 → OAuth 동의 화면으로 갑니다.
2. 사용자 유형은 조직 계정이면 내부, 개인 Gmail이면 외부를 고릅니다.
3. 앱 이름, 지원 이메일, 개발자 연락처를 채우고 저장합니다.
4. 외부를 골랐다면 테스트 사용자에 연동에 쓸 구글 계정을 추가합니다. 이 단계를 건너뛰면 인증 화면에서 "액세스 차단됨"이 뜹니다.
5. 범위는 직접 추가하지 않아도 됩니다. n8n이 요청하는 시트 범위와 드라이브 범위를 승인 화면에서 확인하게 됩니다.

## 3단계. OAuth 클라이언트와 리디렉션 주소

1. API 및 서비스 → 사용자 인증 정보 → 사용자 인증 정보 만들기 → OAuth 클라이언트 ID를 고릅니다.
2. 애플리케이션 유형은 웹 애플리케이션입니다.
3. 승인된 리디렉션 URI에 다음을 그대로 넣습니다.

```
https://내-n8n-도메인/rest/oauth2-credential/callback
```

로컬에서 돌리는 중이라면 `http://localhost:5678/rest/oauth2-credential/callback`입니다. 끝에 슬래시를 붙이거나 http와 https를 바꾸면 인증이 실패합니다. n8n Cloud를 쓴다면 내 인스턴스 주소가 리디렉션 주소의 기준입니다.

4. 만들기를 누르고 클라이언트 ID와 클라이언트 보안 비밀을 복사합니다.

## 4단계. n8n 자격 증명

1. n8n 왼쪽 패널에서 Credentials → Create Credential을 엽니다.
2. `Google Sheets OAuth2 API`를 고릅니다.
3. 클라이언트 ID와 보안 비밀을 붙여 넣습니다.
4. Sign in with Google을 눌러 계정을 연결하고 권한을 승인합니다.
5. 저장한 뒤 노드에서 이 자격 증명을 고릅니다.

## 5단계. 시트에 쓰고 읽기

Google Sheets 노드의 Resource를 Sheet Within Document로 두고 Operation을 고릅니다.

| 하려는 일 | Operation | 채우는 값 |
| --- | --- | --- |
| 새 행 추가 | Append Row | Document: By URL, Sheet: From list, Mapping Column Mode: Map Each Column Manually |
| 있으면 수정, 없으면 추가 | Append or Update Row | 위와 같고 Key Column에 기준 열 지정 |
| 여러 행 읽기 | Get Row(s) | Range를 비우면 사용 중인 범위 전체 |
| 특정 행 수정 | Update Row | Row Number와 수정할 열 값 |

문서는 URL로 지정하는 편이 안전합니다. 시트 주소 `https://docs.google.com/spreadsheets/d/{문서ID}/edit#gid=0`에서 문서 ID 부분만 잘라 넣어도 되고, By URL에 주소 전체를 넣어도 n8n이 ID를 뽑아 씁니다.

시트 변경을 감지해 시작하려면 Google Sheets Trigger 노드를 씁니다. Trigger On에 Row Added 또는 Row Updated를 고르고, Poll Times로 확인 주기를 정합니다. 이 노드는 워크플로를 게시해야 동작하고, 감시할 시트 탭 이름이 실제와 같아야 합니다.

## 자주 하는 실수

- 증상: 인증 창에서 redirect_uri_mismatch가 뜬다.
- 원인: Google Cloud에 등록한 주소와 n8n이 보내는 주소가 다릅니다. 프록시 뒤에서 돌리면 n8n이 내부 주소를 기준으로 보낼 수 있습니다.
- 해결: `WEBHOOK_URL` 환경 변수를 실제 외부 주소로 지정하고, Cloud 콘솔의 리디렉션 URI를 그 주소로 맞춥니다.

- 증상: 문서 목록이 비어 있고 직접 입력해야 한다.
- 원인: Drive API가 꺼져 있거나, 연결한 계정에 시트가 공유되지 않았습니다.
- 해결: Drive API를 켜고, 시트 우측 상단 공유에서 연동 계정을 편집자로 추가합니다.

- 증상: 행은 추가되는데 값이 한 칸씩 밀린다.
- 원인: 시트 첫 행의 열 이름과 노드에서 매핑한 이름이 다르거나, 첫 행이 비어 있습니다.
- 해결: 1행에 열 이름을 넣고, Mapping Column Mode를 Map Each Column Manually로 두어 이름으로 맞춥니다. 빈 열이 중간에 있으면 자동 매핑이 밀립니다.

- 증상: 갱신된 행을 못 잡는다.
- 원인: 트리거가 보는 열(Column to Watch)이 비어 있거나, 수정이 사람 손이 아닌 다른 자동화로 이뤄져 값이 그대로입니다.
- 해결: 수정 시각 열을 하나 두고 그 열을 감시합니다.

- 증상: 갑자기 401 invalid_grant가 난다.
- 원인: 테스트 모드 OAuth 동의 화면은 리프레시 토큰이 7일 뒤 만료됩니다.
- 해결: 동의 화면을 프로덕션으로 게시하거나, 만료 전에 다시 연결합니다. 게시 전에는 주기적 재인증이 필요합니다.

## 주의사항

- 자격 증명에는 가능하면 업무 전용 구글 계정을 씁니다. 개인 계정으로 연결하면 권한 범위가 넓어집니다.
- 시트에 개인정보가 있으면 노드 실행 결과에 그대로 남습니다. 실행 데이터 보존 기간과 접근 권한을 함께 확인합니다.
- 시트를 지우고 같은 이름으로 다시 만들면 문서 ID가 바뀝니다. 워크플로에 ID를 고정해 두었다면 함께 고칩니다.

## 관련 페이지

- [06-04. n8n 구글 시트 자동화 — 읽기·쓰기·트리거](https://wikidocs.net/338290)
- [03-07. HTTP Request 노드로 API 호출](https://wikidocs.net/338266)
- [12-12. n8n에 노션(Notion) 연결하기](https://wikidocs.net/512540)
- [12-08. n8n 웹훅(Webhook) 사용법](https://wikidocs.net/512536)

## 참고한 공식 문서

- n8n Docs — Google Sheets node: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/
- n8n Docs — Google credentials: https://docs.n8n.io/integrations/builtin/credentials/google/
- Google Sheets API: https://developers.google.com/sheets/api

기준일 2026년 12월 9일. n8n 3.5.4 문서에서 확인했습니다.
