## 11-02. 3.0 업그레이드 실전 — Migration Report 사용법

> **3.0은 되돌릴 수 없습니다. 이 장의 순서를 그대로 지키면 사고 없이 넘어갑니다.**

---

## Migration Report란

n8n 2.39 이상에서 Settings > Migration Report에 있습니다. 다음을 해 줍니다.

- 3.0에서 영향을 받는 워크플로우와 인스턴스 설정 목록화
- 상당 부분 자동 수정 (각 수정은 새 워크플로우 버전으로 저장되어 검토 후 게시)
- 워크플로우별 담당자 제안(마지막 편집자) 및 담당자에게 수정 항목 메일 발송
- 오래 실행되지 않은 워크플로우는 걸러내고 "won't fix"로 표시 가능
- CSV 요약 내보내기

관리자는 전체를, 일반 사용자는 접근 권한이 있는 워크플로우만 봅니다. 관리자가 아니어도 볼 수 있습니다.

## 업그레이드 7단계

1. **최신 2.x로 업데이트** — 리포트가 가장 최신이고 정확합니다.
2. **리포트 열기** — Settings > Migration Report
3. **자동 수정 검토** — 게시 전에 diff를 봅니다. 운영 워크플로우는 2.x로 계속 돌아갑니다.
4. **won't fix 표시** — 오래된 실험용 워크플로우는 여기서 정리합니다.
5. **전체 백업** — DB와 암호화 키를 함께. 키가 없으면 복원이 무의미합니다.
6. **스테이징에서 먼저** — 3.0.0 Beta 또는 3.x를 테스트 인스턴스에 올립니다.
7. **운영 반영** — 짧은 재시작이 있습니다. 자격 증명과 실행 이력은 유지됩니다.

## 업그레이드 후 확인 체크리스트

- [ ] 스케줄 트리거가 정시에 도는가 (Cron 노드 대체분)
- [ ] Code 노드가 1분 안에 끝나는가
- [ ] 바이너리 파일을 다루는 워크플로우가 S3/파일시스템으로 동작하는가
- [ ] Slack 자격 증명에 signing secret이 설정되었는가
- [ ] 커뮤니티 패키지를 쓰고 있다면 신뢰 설정을 확인했는가
- [ ] Queue mode에서 수동 실행이 워커로 분산되는가
- [ ] 제거된 노드를 쓰던 워크플로우가 모두 교체되었는가

## 롤백이 필요하다면

3.0에서 2.x로 되돌리는 기능은 없습니다. 유일한 방법은 백업 복원입니다. 그래서 5단계가 가장 중요합니다.

## 1.x를 쓰고 있다면

1.x → 3.x 직접 경로는 없습니다. 1.x 지원이 2026년 12월 31일에 끝나므로, 그 전에 2.x로 올린 뒤 3.0 절차를 따릅니다.

---

### 참고한 공식 문서

- n8n Blog — Introducing n8n 3.0: https://blog.n8n.io/introducing-n8n-v3/
- n8n Docs — Migration tool: https://docs.n8n.io/changelog/v30-migration-tool
- n8n Docs — 3.0 breaking changes: https://docs.n8n.io/changelog/v30-breaking-changes
- n8n Docs — Update your Cloud version: https://docs.n8n.io/deploy/use-n8n-cloud/update-your-version
