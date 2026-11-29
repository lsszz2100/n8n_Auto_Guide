## 11-01. n8n 3.0에서 무엇이 바뀌나 — breaking changes 정리

> **3.0은 새 기능 릴리스가 아닙니다. 쌓아 둔 빚을 한 번에 정리하는 릴리스입니다.**

---

## 릴리스 일정

| 버전 | 시점 | 성격 |
| --- | --- | --- |
| 3.0.0 Beta | 2026년 10월 27일 | breaking change 포함, 테스트용 |
| 3.x 정식 | 2026년 12월 초 | 운영 적용 |
| 2.x 유지 | 정식 후 12개월 | 보안·치명 버그 수정만 |
| 1.x 지원 종료 | 2026년 12월 31일 | 먼저 2.x로 올려야 함 |

n8n은 시맨틱 버저닝을 따릅니다. 마이너 버전에서는 breaking change를 내지 않기 때문에, 1년 치 정리가 3.0에 모였습니다. 지난 1년간 45개 이상의 릴리스가 있었고 새 기능은 그때그때 나왔으니, 3.0 자체에 "신기능"은 거의 없습니다.

## 안정성·신뢰성

| 항목 | 변경 내용 | 대응 |
| --- | --- | --- |
| Queue mode | 수동 실행도 워커에서 실행 | 워커 자원 확인 |
| 바이너리 데이터 | 인메모리 모드 제거, 파일시스템 또는 S3 사용 | 외부 스토리지 설정 |
| Code 노드 타임아웃 | 기본 5분 → 1분 (설정 가능) | 오래 걸리는 코드 분리 |
| 압축 해제 한도 | 하향 (zip bomb 방지) | 큰 압축 파일 처리 방식 변경 |
| 스케줄링 | Cron/Interval 노드 → Schedule Trigger | 자동 마이그레이션 확인 |

## 보안 기본값

- 암호화 키 로테이션이 항상 켜집니다.
- Slack 자격 증명에 signing secret이 필수가 됩니다(위조 요청 방지).
- SSRF 차단 목록 기본값이 커집니다.
- 검증되지 않은 커뮤니티 패키지가 기본으로 꺼집니다.

## 셀프 호스팅

- Docker 기반으로 통일되었습니다. **npm 설치와 `npx n8n`은 지원되지 않습니다.**
- Kubernetes·Helm 배포는 영향이 없습니다.
- 간편 설치를 원하면 공식 one-line setup 스크립트를 씁니다.

## 제거된 것들

| 제거 | 대체 |
| --- | --- |
| Function, Function Item 노드 | Code 노드 |
| Item Lists 노드 | Split Out, Aggregate, Sort, Limit, Remove Duplicates, Summarize |
| Cron, Interval 노드 | Schedule Trigger |
| 레거시 OpenAI 노드 | 최신 OpenAI 노드 |
| AI Agent 노드의 구형 모드(v1) | 최신 Agent 노드(v3 계열) |
| Chat Hub | 기본 꺼짐 (n8n Assistant·Agents가 대체) |
| Import from URL | — |
| Code 노드의 Ask AI 탭 | — |

## 지금 해야 할 일

1. 최신 2.x로 먼저 올립니다.
2. Settings > Migration Report를 엽니다.
3. 표시된 워크플로우를 고치거나 "won't fix"로 표시합니다.
4. 전체 백업을 뜹니다.
5. 테스트 인스턴스 → 운영 순서로 올립니다.

---

### 참고한 공식 문서

- n8n Blog — Introducing n8n 3.0 (2026-10-27): https://blog.n8n.io/introducing-n8n-v3/
- n8n Docs — 3.0 breaking changes: https://docs.n8n.io/changelog/v30-breaking-changes
- n8n Docs — Release notes: https://docs.n8n.io/changelog/release-notes
- n8n Docs — One-line setup: https://docs.n8n.io/deploy/host-n8n/install-options/one-line-setup
