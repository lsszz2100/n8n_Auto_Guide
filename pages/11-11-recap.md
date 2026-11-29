## 11-11. 11장 핵심 정리

> **2026년 11월의 n8n을 한 페이지로 정리합니다.**

---

## 세 가지 변화

1. **Agents** — 워크플로우와 나란한 1급 개체. 지시문 중심, 채널·스케줄·세션·서브에이전트 지원. 아직 Preview.
2. **3.0** — 안정성·보안 중심 정리. 셀프 호스팅은 Docker만, 제거된 노드 다수, 되돌릴 수 없음.
3. **MCP** — 70개 이상 클릭 연결, n8n 자체가 MCP 서버로 워크플로우 생성.

## 지금 해야 할 일

- [ ] 최신 2.x로 올리고 Migration Report 확인
- [ ] 백업(DB + 암호화 키) 후 스테이징에서 3.0 테스트
- [ ] `npx n8n`으로 돌리던 인스턴스를 Docker로 전환
- [ ] Cron/Interval 노드를 Schedule Trigger로 교체
- [ ] AI Agent v1 노드를 최신으로 교체
- [ ] 첫 에이전트를 Preview로 만들어 보고, 승인 필요 도구 설정

## 기억할 숫자

| 항목 | 값 |
| --- | --- |
| 3.0 Beta | 2026-10-27 |
| 3.x 정식 | 2026년 12월 초 |
| 1.x 지원 종료 | 2026-12-31 |
| 2.x 보안 지원 | 정식 후 12개월 |
| MCP 원클릭 서버 | 70개 이상 |
| Code 노드 기본 타임아웃 | 1분 |

## 다음 장

10장의 "다음 단계와 학습 로드맵"과 함께 읽으면 좋습니다. 워크플로우 기초가 탄탄하면 에이전트는 지시문만 잘 쓰면 됩니다. 반대로 기초가 없으면 에이전트의 실패를 디버깅할 수 없습니다.

---

### 참고한 공식 문서

- n8n Docs — Release notes: https://docs.n8n.io/changelog/release-notes
- n8n Docs — Build and manage agents: https://docs.n8n.io/build/build-and-manage-agents
- n8n Blog — Introducing n8n 3.0: https://blog.n8n.io/introducing-n8n-v3/
- n8n Blog — Introducing n8n Agents: https://blog.n8n.io/introducing-n8n-agents/
