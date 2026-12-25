Docker로 설치한 n8n을 업데이트하는 일은 컨테이너를 새 이미지로 갈아 끼우는 것입니다. 명령은 두 줄이면 끝나지만, 순서를 틀리면 워크플로와 자격 증명이 통째로 사라질 수 있습니다. 안전한 순서는 현재 버전 확인, 릴리스 노트 확인, 볼륨과 암호화 키 백업, 버전 고정, 교체, 동작 확인입니다. 특히 암호화 키는 반드시 함께 백업합니다. 키가 바뀌면 저장된 자격 증명을 복호화하지 못해 모든 연결이 끊긴 것처럼 보입니다.

## 1. 현재 버전과 대상 버전 확인

에디터 좌측 하단의 버전 표시나 About 화면에서 지금 버전을 확인합니다. 2026년 12월 25일 기준 안정 버전은 3.7.6이고, 프리릴리스는 3.8.2입니다. n8n은 대개 매주 마이너 버전을 내므로, 한 번에 여러 버전을 건너뛰기보다 두세 달 주기로 따라가는 편이 안전합니다.

릴리스 노트에서 breaking changes를 먼저 봅니다. 3.0처럼 큰 변경이 있으면 업그레이드 도구의 Migration Report를 먼저 돌립니다. 절차는 11-02에 정리해 두었습니다.

## 2. 백업

Compose를 쓰는 디렉터리에서 아래를 실행합니다. 볼륨 이름은 `docker volume ls`로 확인합니다.

```bash
# 데이터 볼륨 백업
docker run --rm -v n8n_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/n8n_data_$(date +%F).tar.gz -C /data .

# PostgreSQL을 쓴다면 덤프도 함께
docker exec -t postgres pg_dump -U n8n n8n > n8n_$(date +%F).sql
```

볼륨 안의 `/home/node/.n8n/config`에 암호화 키가 들어 있습니다. 이 파일이 백업에 포함됐는지 확인합니다. 별도로 `N8N_ENCRYPTION_KEY` 환경 변수를 쓰고 있다면 그 값이 바뀌지 않게 관리합니다.

## 3. 버전 고정

Compose 파일이 `n8nio/n8n:latest`처럼 태그를 쓰고 있다면, `.env`에 버전을 두고 파일에서 그 값을 참조하게 바꿉니다.

```yaml
services:
  n8n:
    image: n8nio/n8n:${N8N_VERSION}
```

```
N8N_VERSION=3.7.6
```

이미지 이름은 문서에 따라 `n8nio/n8n`으로 적혀 있고, 배포용 Compose 예시는 `docker.n8n.io/n8nio/n8n`을 쓰기도 합니다. 새로 바꾸지 말고 지금 쓰는 이미지 줄을 그대로 두고 태그만 고정하는 편이 안전합니다.

## 4. 교체

```bash
docker compose pull n8n
docker compose up -d n8n
docker compose logs -f n8n
```

로그에서 마이그레이션이 끝나고 `Editor is now accessible via` 같은 문구가 나오면 준비된 것입니다. `docker run`으로 직접 띄웠다면 아래 순서입니다. 실행 옵션(포트, 볼륨, 환경 변수)을 그대로 다시 적어야 하므로 메모해 둡니다.

```bash
docker pull n8nio/n8n:3.7.6
docker stop n8n
docker rm n8n
docker run -d --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE="Asia/Seoul" -e TZ="Asia/Seoul" \
  -v n8n_data:/home/node/.n8n n8nio/n8n:3.7.6
```

## 5. 확인

1. 버전이 바뀌었는지 봅니다.
2. 자격 증명을 하나 열어 연결 테스트를 합니다. 실패하면 암호화 키가 달라졌는지 먼저 의심합니다.
3. 주요 워크플로를 수동 실행해 봅니다.
4. 스케줄 트리거가 붙은 워크플로가 게시 상태인지 확인합니다.
5. 하루 뒤 실행 기록에서 실패가 늘지 않았는지 봅니다.

## 되돌리기

`.env`의 버전을 이전 값으로 바꾸고 `docker compose up -d`를 실행합니다. 다만 새 버전이 DB 스키마를 바꿨다면 구버전이 뜨지 않을 수 있습니다. 이때는 백업한 볼륨과 DB 덤프를 복원합니다. 그래서 다운그레이드를 전제로 한다면 업그레이드 직전 백업이 필수입니다.

## 자주 하는 실수

- 증상: 업데이트 후 모든 자격 증명이 "Could not decrypt"로 바뀌었다.
- 원인: 볼륨이 새로 만들어졌거나 암호화 키가 달라졌습니다.
- 해결: 이전 볼륨을 되살리거나, 백업한 config의 키를 복원합니다. 키를 새로 만들면 기존 자격 증명은 복구되지 않고 다시 연결해야 합니다.

- 증상: 워크플로가 모두 사라졌다.
- 원인: 볼륨 마운트 없이 컨테이너를 새로 만들었습니다.
- 해결: 이전 볼륨이 남아 있는지 `docker volume ls`로 확인합니다. `docker compose down -v`는 볼륨까지 지우므로 절대 습관처럼 쓰지 않습니다.

- 증상: 시작하다가 계속 재시작한다.
- 원인: 메모리 부족, DB 연결 실패, 마이그레이션 오류입니다.
- 해결: 로그에서 첫 오류를 찾습니다. PostgreSQL을 쓰면 접속 정보와 볼륨 권한을 확인합니다.

- 증상: 업데이트했는데 노드 하나가 갑자기 오류를 낸다.
- 원인: 노드 파라미터나 기본 동작이 바뀌었습니다.
- 해결: 해당 노드를 열어 새 파라미터를 확인하고 다시 저장합니다. 실행 기록에서 입력값이 같은지 비교합니다.

## 주의사항

- 컨테이너 안에서 npm으로 n8n을 올리는 방식은 지원되지 않습니다. 이미지를 교체합니다.
- `next` 태그는 베타입니다. 운영에는 쓰지 않습니다.
- 업데이트는 업무가 적은 시간에 합니다. 마이그레이션 중에는 에디터가 잠시 멈춥니다.
- 자동 업데이트 도구를 붙였다면 백업이 함께 도는지 확인합니다. 백업 없는 자동 업데이트는 사고를 자동화하는 일입니다.

## 관련 페이지

- [09-02. n8n 버전 업그레이드 관리](https://wikidocs.net/338311)
- [02-04. n8n Docker 설치 방법 (Windows·macOS·Ubuntu)](https://wikidocs.net/338254)
- [09-01. 백업과 복원](https://wikidocs.net/338310)
- [11-02. 3.0 업그레이드 실전 — Migration Report 사용법](https://wikidocs.net/504003)
- [12-03. n8n vs Zapier 요금 비교](https://wikidocs.net/512531)

## 참고한 공식 문서

- n8n Docs — Install with Docker (업데이트 절차 포함): https://docs.n8n.io/deploy/host-n8n/install-options/install-with-docker/
- n8n Docs — Docker Compose 설치: https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose/
- n8n GitHub Releases: https://github.com/n8n-io/n8n/releases

기준일 2026년 12월 25일. 안정 버전 3.7.6과 프리릴리스 3.8.2는 n8n GitHub Releases에서 확인한 값입니다(2026년 12월 24일 공개).
