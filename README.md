# n8n AI 자동화 가이드

**한국어** · [English](README.en.md)

n8n 설치부터 AI 에이전트까지, 101개 페이지로 따라 만드는 한국어 실습서

[![GitHub stars](https://img.shields.io/github/stars/lsszz2100/n8n_Auto_Guide?style=social)](https://github.com/lsszz2100/n8n_Auto_Guide/stargazers) [![GitHub forks](https://img.shields.io/github/forks/lsszz2100/n8n_Auto_Guide?style=social)](https://github.com/lsszz2100/n8n_Auto_Guide/forks)

## 이 책에서 얻는 것 세 줄

- n8n을 Cloud, Docker, npm 중 내 환경에 맞게 설치하고 첫 워크플로를 30분 안에 돌립니다.
- Gmail, 구글 시트, 슬랙, 텔레그램, 노션, 카카오톡으로 반복 업무를 자동화하는 실제 설정값을 얻습니다.
- ChatGPT, Claude, Gemini를 붙인 AI 자동화와 n8n 3.0의 Agents, MCP를 비용까지 계산해 운영합니다.

대상 독자: 반복 업무를 자동화하려는 직장인과 프리랜서, n8n을 처음 설치하는 입문자, AI 모델을 업무 흐름에 붙이려는 개발자와 기획자.

전자책(PDF·EPUB) 구매: [구매 페이지 열기](https://wikidocs.net/buy/ebook/19485), 6,000원 · [예스24](https://www.yes24.com/product/goods/203153782) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025)

## 목차 미리보기

- [02-04. n8n Docker 설치 방법 (Windows·macOS·Ubuntu)](https://wikidocs.net/338254)
- [02-07. 첫 워크플로우 만들기 — 5분 실습](https://wikidocs.net/338257)
- [06-04. n8n 구글 시트 자동화 — 읽기·쓰기·트리거](https://wikidocs.net/338290)
- [06-03. n8n 텔레그램 봇 만들기](https://wikidocs.net/338289)
- [07-01. n8n에 ChatGPT(OpenAI) API 연결하기](https://wikidocs.net/338296)
- [11-01. n8n 3.0에서 무엇이 바뀌나 — breaking changes 정리](https://wikidocs.net/504002)
- [12-03. n8n vs Zapier 요금 비교 — 실행 수 기준 계산](https://wikidocs.net/512531)
- [12-04. n8n 무료로 쓰는 한도 — Cloud 체험과 Community 차이](https://wikidocs.net/512532)

함께 읽는 책

AI_Innovation_Studio가 함께 낸 책입니다. 모두 위키독스에서 본문을 무료로 읽을 수 있고, 전자책으로도 판매합니다.

- [Claude 기초부터 고급까지 100](https://wikidocs.net/book/19729) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153839) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851)
- [GPT & Codex 기초부터 고급까지 100](https://wikidocs.net/book/20375) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153843) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921)
- [처음 시작하는 Gemini Omni](https://wikidocs.net/book/19471) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153770) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913)
- [Claude Architect 자격증 준비 가이드](https://wikidocs.net/book/19518) — 8,000원 · [예스24](https://www.yes24.com/product/goods/203153777) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921)
- [피클 초급자 자동화 프로젝트: 블로그 편](https://wikidocs.net/book/22343) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153790) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033)
- [피클 초급자 자동화 프로젝트: 쇼츠 편](https://wikidocs.net/book/22358) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153793) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050)
- [말로 만드는 안드로이드 앱: 구글 AI 스튜디오 바이브코딩](https://wikidocs.net/book/22421) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203297514) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286)

n8n은 서버에 직접 설치하면 워크플로우 수에 제한 없이 쓸 수 있는 오픈소스 자동화 도구입니다. 이 책은 n8n을 처음 설치하는 단계에서 시작해, ChatGPT·Claude·Gemini를 붙인 AI 에이전트와 매일 자동으로 도는 실무 워크플로우까지 순서대로 만들어 봅니다. 2026년 12월 기준 n8n 3.x(12월 25일 현재 안정 버전 3.7.6)의 변경 사항과 MCP 연결 방법을 반영했습니다.

이 책에서 답을 얻는 질문

- n8n은 무료인가요. Cloud와 셀프 호스팅은 무엇이 다른가요
- n8n 설치 방법 — Docker, npm, n8n Cloud 중 무엇을 골라야 하나요
- Zapier, Make와 비교해 n8n을 쓰는 이유는 무엇인가요
- n8n에 ChatGPT, Claude, Gemini를 연결하려면 어떻게 하나요
- n8n으로 Gmail, Slack, 텔레그램, 구글 시트, 노션, 카카오톡을 자동화하려면
- n8n 3.0으로 올리기 전에 무엇을 확인해야 하나요
- n8n 요금은 Zapier와 얼마나 차이 나나요. 무료로는 어디까지 쓸 수 있나요

대상 독자

- 반복 업무를 자동화하려는 직장인과 프리랜서
- n8n을 처음 설치하는 입문자
- AI 모델을 업무 흐름에 붙이려는 개발자와 기획자

이 책을 읽고 남는 것

- 설치 선택표 — Cloud, Docker, npm의 비용과 관리 난이도 비교
- 첫 워크플로 — 트리거, 노드, 표현식, HTTP 요청의 기본기
- 실무 자동화 여덟 가지 — Gmail, Slack, 텔레그램, 구글 시트, Notion, SNS, 웹훅, CRM
- AI 자동화 일곱 가지 — GPT·Claude 연동, RAG, 멀티 에이전트, 콘텐츠 생성
- 운영 점검표 — 백업, 업그레이드, 권한, 모니터링
- n8n 3.0 대응 — Migration Report 사용법과 MCP 서버 연결
- 질문 12선 — 구글 시트 연동, 카카오톡 알림, 요금 비교, 무료 한도, Cron, Docker 업데이트 등 막힐 때 바로 찾는 답

구성 (12개 부, 101개 페이지)

- 1장 자동화의 세계로 — 자동화 개념, API, 워크플로 기초
- 2장 n8n 설치와 시작하기 — 설치, 인터페이스, 첫 워크플로우
- 3장 핵심 개념과 노드 — 노드, JSON, 표현식, HTTP 요청
- 4장 워크플로 구축과 관리 — 설계 원칙, 조건, 루프, 에러 핸들링
- 5장 AI 에이전트 — Agent 노드, LLM 연동, 메모리 관리
- 6장 실전 프로젝트 — Gmail, Slack, 텔레그램, 구글 시트 등
- 7장 ChatGPT & Claude 자동화 — RAG, 멀티 에이전트, 콘텐츠 생성
- 8장 고급 활용 — Sub-Workflow, 커스텀 노드, 성능 최적화
- 9장 운영과 관리 — 백업, 업그레이드, 팀 협업, 모니터링
- 11장 2026년 11월 최신 n8n — Agents, 3.0 breaking changes, MCP 원클릭 연결, 에이전트 지시문 12선
- 12장 질문 12선 — 구글 시트, 카카오톡, 요금 비교, 무료 한도, 텔레그램, 슬랙, ChatGPT 비용, 웹훅, Cron, 오류 해결, Docker 업데이트, 노션
- 10장 마치며 — 학습 로드맵, 커뮤니티, 용어 사전

읽는 방법

- 처음 시작: 1장 → 2장 → 3장 순서대로
- 결과부터 빨리: 2장 → 6장 실전 프로젝트
- AI 자동화 집중: 5장 → 7장
- 이미 n8n을 쓰고 있다면: 11장 (3.0 업그레이드와 MCP), 12장 (막힌 지점 찾기)

무료 자료

실무에 바로 쓰는 n8n 자동화 템플릿 모음과 업데이트 안내를 단톡방에서 받으실 수 있습니다.
단톡방 입장과 1:1 문의: https://open.kakao.com/o/s4OEqBai

wikidocs.net에서 온라인으로 읽기: https://wikidocs.net/book/19485

---

⭐ 이 책이 도움이 되었다면 저장소에 **[Star](https://github.com/lsszz2100/n8n_Auto_Guide/stargazers)** 를 눌러 주세요. 오류 제보·개선 제안은 [Issues](https://github.com/lsszz2100/n8n_Auto_Guide/issues)로 남겨 주시면 확인하겠습니다.
