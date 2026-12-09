노션 연동에서 404가 나는 이유는 거의 하나입니다. 통합을 만들었지만 대상 페이지에 연결하지 않았기 때문입니다. 노션은 페이지 단위로 권한을 줍니다. 통합 토큰이 맞아도, 그 페이지의 Connections에 통합이 없으면 API는 "찾을 수 없다"고 답합니다. 순서는 통합 만들기, 토큰 복사, n8n 자격 증명 등록, 페이지에 통합 연결, 노드에서 대상 선택입니다.

## 1단계. 노션 내부 통합 만들기

1. [노션 통합 관리](https://www.notion.com/my-integrations)에 로그인합니다.
2. New integration을 누릅니다.
3. 이름을 넣습니다. 예: `n8n`.
4. Capabilities에서 Read content, Update content, Insert content를 켭니다. 사용자 정보는 이메일 없이 읽는 항목으로 충분합니다.
5. Save changes를 누릅니다.
6. Secrets 탭에서 Internal Integration Secret을 복사합니다.

## 2단계. n8n 자격 증명

1. Credentials → Create Credential → Notion API를 고릅니다.
2. Internal Integration Token 칸에 복사한 시크릿을 넣습니다.
3. 저장합니다.

여러 워크스페이스에 배포하거나 공개 통합으로 만들려면 OAuth2 방식을 씁니다. 혼자 쓰는 자동화라면 내부 통합 토큰이 간단하고 안정적입니다.

## 3단계. 페이지에 통합 연결

1. 노션에서 대상 페이지나 데이터베이스를 엽니다.
2. 오른쪽 위 점 세 개 메뉴를 엽니다.
3. Connections에서 Connect to를 선택합니다.
4. 방금 만든 통합을 검색해 고릅니다.

상위 페이지에 연결하면 하위 페이지도 함께 접근됩니다. 반대로 하위에만 연결하면 상위는 접근되지 않습니다. 404가 나면 이 단계를 가장 먼저 확인합니다.

## 4단계. 노드로 쓰고 읽기

| 하려는 일 | Resource | Operation |
| --- | --- | --- |
| 데이터베이스에 새 항목 추가 | Database Page | Create |
| 여러 항목 조회 | Database Page | Get Many |
| 항목 속성 수정 | Database Page | Update |
| 일반 페이지 만들기 | Page | Create |
| 페이지 본문에 블록 추가 | Block | Append |
| 제목으로 검색 | Page 또는 Data Source | Search |

데이터베이스를 고를 때 목록이 비어 있으면 직접 ID를 넣습니다. 데이터베이스 주소 `notion.so/workspace/문자열?v=...`에서 32자리 ID를 뽑아 넣으면 됩니다. 2026년 문서에서는 Database와 Data Source가 나뉘어 있으므로, 데이터베이스가 목록에 없으면 Data Source 쪽에서 검색합니다.

속성 매핑은 노션의 속성 이름과 형식을 그대로 따릅니다.

| 노션 속성 형식 | 넣는 값 |
| --- | --- |
| Title | 문자열 |
| Rich text | 문자열 또는 리치 텍스트 배열 |
| Select | 옵션 이름 문자열 |
| Multi-select | 배열 |
| Date | ISO 날짜 문자열, 시작과 종료 |
| Number | 숫자 |
| Checkbox | true 또는 false |
| Relation | 연결할 페이지 ID 배열 |

제목 속성은 이름이 "Name"이 아니라 "이름"일 수 있습니다. 노션에서 실제 속성 이름을 확인해 그대로 넣습니다.

## 자주 하는 실수

- 증상: 404, `object_not_found`.
- 원인: 페이지에 통합이 연결되지 않았거나, ID가 다른 워크스페이스의 것입니다.
- 해결: 페이지 메뉴 → Connections에서 통합을 연결합니다. 데이터베이스라면 상위 페이지에도 연결합니다.

- 증상: 400, `validation_error` 또는 `body failed validation`.
- 원인: 속성 이름이나 형식이 다릅니다. Select에 없는 옵션을 넣었거나, 날짜를 잘못된 형식으로 보냈습니다.
- 해결: 노드에서 속성을 다시 불러오고, 실제 형식에 맞춰 값을 만듭니다. Select 옵션은 노션에 먼저 만들어 두거나, 옵션을 만들 수 있는 설정을 확인합니다.

- 증상: 401, `unauthorized`.
- 원인: 토큰이 잘렸거나 오래된 시크릿입니다.
- 해결: Secrets 탭에서 다시 복사해 자격 증명을 갱신합니다.

- 증상: Get Many가 빈 배열을 돌려준다.
- 원인: 필터가 너무 좁거나, 정렬 기준 속성이 비어 있습니다.
- 해결: 필터를 비우고 전체를 먼저 읽어 구조를 확인합니다.

- 증상: 429, rate_limited.
- 원인: 노션 API 요청 한도(초당 요청 수)를 넘었습니다.
- 해결: 루프 안에서 항목마다 호출하지 말고 배치로 묶고, 대기 노드로 간격을 둡니다.

- 증상: 페이지 본문이 비어 보인다.
- 원인: Get Many는 속성만 돌려줍니다. 본문은 블록 조회로 따로 읽어야 합니다.
- 해결: Block → Get Many로 children을 읽습니다. Markdown으로 읽는 작업이 있으면 그쪽이 편합니다.

## 주의사항

- 통합에 준 권한은 연결한 페이지 전체에 적용됩니다. 사내 위키 전체를 연결하면 자동화가 그 내용을 읽을 수 있습니다.
- 개인 메모, 인사 정보가 있는 페이지는 연결하지 않습니다.
- 노션 속성 이름을 바꾸면 워크플로가 조용히 실패할 수 있습니다. 이름을 바꿀 때는 노드도 함께 고칩니다.
- 페이지 삭제는 휴지통으로 가지만, 자동화가 반복 삭제를 하면 복구가 번거롭습니다. 삭제 작업은 별도 확인 단계를 둡니다.

## 관련 페이지

- [06-05. n8n Notion(노션) 연동 자동화](https://wikidocs.net/338291)
- [12-01. n8n 구글 시트 연동하기](https://wikidocs.net/512529)
- [12-07. n8n ChatGPT API 비용 줄이기](https://wikidocs.net/512535)
- [03-07. HTTP Request 노드로 API 호출](https://wikidocs.net/338266)
- [12-10. n8n 오류가 났을 때 해결법](https://wikidocs.net/512538)

## 참고한 공식 문서

- n8n Docs — Notion credentials: https://docs.n8n.io/integrations/builtin/credentials/notion/
- n8n Docs — Notion node: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.notion/
- Notion 개발자 문서: https://developers.notion.com/

기준일 2026년 12월 9일.
