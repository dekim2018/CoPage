# CoPage

여러 사람이 한 페이지를 동시에 고쳐도 모두 같은 결과를 보는 **블록 기반 협업 문서 서비스**입니다. (노션과 비슷한 편집기 + 구글 문서식 동시 편집)
동시 편집 충돌은 Yjs 같은 라이브러리를 쓰지 않고, **서버 주도 OT(Operational Transformation)를 Java 로 직접 구현**해서 풀었습니다.

**[시연 영상](docs/demo/copage-demo.mp4)** | **[성능 실측](#성능-목표와-실측)** | **[결정 기록 (ADR 18개)](docs/adr/README.md)** | **[전체 문서](docs/README.md)** | **[실행 방법](#실행-방법)**

<p align="center">
  <img src="docs/images/copage-main.png" alt="CoPage 첫 화면" width="720" />
</p>
<p align="center">
  <img src="docs/images/copage-write.png" alt="CoPage 편집 화면" width="720" />
</p>

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 서비스 | 블록 편집기 + 실시간 동시 편집 + 워크스페이스, 공유와 권한, 버전 기록, 댓글, 검색 |
| 핵심 기술 | 서버 주도 OT 직접 구현(Java, TypeScript 두 구현을 적합성 벡터로 일치), STOMP 없는 WebSocket 프로토콜 |
| 백엔드 | Java 25, Spring Boot 4.2, Spring Security 7.2, PostgreSQL 17, Redis 7 |
| 프론트엔드 | Vue 3, Vite, Pinia, Tiptap 3(ProseMirror) |
| 구조 | 모듈형 단일 서버(ArchUnit 으로 경계 검증), 문서 하나를 노드 하나가 맡는 다중 노드 구성 |
| 검증 | OT 변환 무작위 시험 100만 쌍, 수렴 시뮬레이션 15,000회, 장애 실험 자동화(Testcontainers, Toxiproxy) |

## 이 프로젝트로 보여 주려는 것

1. **동시성 충돌을 락이나 덮어쓰기가 아니라 연산 변환으로 해결합니다.** 같은 문단을 두 명이 고치고, 한 명이 Enter 로 블록을 나누는 순간 다른 사람이 그 블록에 글자를 쳐도 모두 같은 문서로 수렴합니다.
2. **메모리에 상태를 가진 서버를 여러 대로 늘립니다.** 한 문서는 한 노드가 맡고(소유 리스), 프록시가 문서 ID 해시로 같은 노드에 보냅니다.
3. **로그 기반 저장과 복구.** 모든 편집을 연산 로그로 남기고 스냅샷과 합쳐 과거 시점을 열고 복원합니다.
4. **끊긴 연결에서도 깨지지 않는 정합성.** 오프라인 편집, 멱등 재전송, 재접속 동기화로 확정된 편집을 하나도 잃지 않습니다.

## 주요 기능

- **편집기**: 블록 10종(문단, 제목 1~3, 글머리, 번호, 할 일, 토글, 인용, 콜아웃, 코드, 구분선), 글자 서식, 마크다운 단축 입력, 슬래시 메뉴, 블록 끌어 옮기기, 마크다운 붙여넣기
- **실시간 협업**: 동시 편집, 다른 사람의 커서와 접속자 목록, 내 편집만 되돌리기, 연결 상태 표시, 오프라인 편집(브라우저를 닫아도 IndexedDB 에 남음)
- **워크스페이스**: 페이지 트리(끌어 옮기기, 휴지통 30일), 사이드바 실시간 반영, 즐겨찾기와 최근 본 페이지
- **공유와 권한**: 전체 권한/편집/댓글/읽기 4단계, 하위 페이지 상속과 제한, 초대 링크와 공유 링크. 권한을 회수하면 열려 있는 편집기에도 1초 안에 적용
- **버전 기록, 댓글, 검색**: 과거 시점 보기와 복원(복원도 되돌릴 수 있음), 글자에 붙는 댓글, 멘션과 알림(SSE), 두 글자 한글 검색
- **계정**: 이메일 가입, JWT + Refresh 토큰 회전, 구글과 깃허브 로그인

기획서의 기능 요구사항(P0, P1, P2)은 모두 구현했습니다. 실제 AWS 서버 배포만 남았고, 구성과 절차는 [docs/DEPLOY.md](docs/DEPLOY.md)에 있습니다. 단계별 상태는 [docs/12-ROADMAP.md](docs/12-ROADMAP.md) 14.1.1 에 있습니다.

## 아키텍처

```mermaid
flowchart LR
    B["브라우저<br/>Vue 3 + Tiptap<br/>OT 클라이언트(TS)"] -->|REST / WebSocket| P["프록시<br/>문서 ID 해시로 노드 고정"]
    P --> A["노드 A<br/>문서 세션(ot-core)"]
    P --> N["노드 B<br/>다른 문서들의 세션"]
    A & N --> PG[("PostgreSQL<br/>연산 로그, 스냅샷")]
    A & N --> RD[("Redis<br/>소유 리스, 티켓")]
```

| 모듈 | 내용 |
| --- | --- |
| `ot-core` | 문서 모델과 연산 7종의 적용, 변환, 합성, 역연산. 스프링도 외부 라이브러리도 모르는 순수 Java |
| `app` | 서버. 계정, 워크스페이스, 권한, 협업(문서 세션, WebSocket), 버전 기록, 댓글, 알림, 검색 모듈을 한 애플리케이션 안에 둔 모듈형 단일 서버 |
| `frontend` | Vue 3 화면. `src/collab/` 에 TypeScript 로 옮긴 OT 코어, 상태 기계, 편집기 어댑터가 있음 |
| `loadgen` | 부하 도구. `ot-core` 의 클라이언트 상태 기계로 가상 편집자를 실제 서버에 붙임 |

<details>
<summary><b>두 사람이 동시에 편집할 때 (시퀀스 다이어그램)</b></summary>

문서 하나에 WebSocket 연결 하나를 쓰고, 서버의 문서 세션이 편집 묶음을 한 번에 하나씩 처리합니다. 늦게 도착한 묶음은 먼저 확정된 리비전에 맞게 변환한 뒤 커밋합니다.

```mermaid
sequenceDiagram
    participant A as 클라이언트 A
    participant S as 문서 세션 (서버)
    participant B as 클라이언트 B
    Note over A,B: 모두 리비전 120
    A->>S: change (clientSeq 7, baseRev 120)
    B->>S: change (clientSeq 3, baseRev 120)
    S->>S: A의 묶음 적용, 커밋 (리비전 121)
    S-->>A: ack (clientSeq 7, rev 121)
    S-->>B: remote (rev 121)
    S->>S: B의 묶음을 121번에 맞게 변환, 커밋 (리비전 122)
    S-->>B: ack (clientSeq 3, rev 122)
    S-->>A: remote (rev 122)
    Note over A,B: 모두 리비전 122, 같은 문서
```

- 연결: REST 로 30초짜리 1회용 티켓을 받아 `wss://{host}/ws/docs/{docId}?ticket=...&v=1` 로 붙습니다. 브라우저 WebSocket 은 Authorization 헤더를 붙일 수 없기 때문입니다.
- 메시지: 클라이언트 4종(`hello`, `change`, `presence`, `ping`), 서버 7종(`welcome`, `ack`, `nack`, `remote`, `presence`, `role`, `comment`)
- 종료 코드와 재접속 규칙은 [docs/05-PROTOCOL.md](docs/05-PROTOCOL.md)에 있습니다.

</details>

## 핵심 문제 해결

실제로 생길 수 있는 문제를 먼저 정하고, 고른 방법과 버린 방법을 함께 남겼습니다. 굵직한 결정 18개는 [ADR](docs/adr/README.md), 작업 중 내린 결정은 [DECISIONS](docs/review/DECISIONS.md)(D-01~)에 있습니다.

### 1. OT 를 직접 구현하고, 맞는지 증명하기

- **문제**: 문서 전체를 경로 기반 JSON OT 로 다루면 변환 규칙이 폭발합니다. 서버(Java)와 브라우저(TypeScript)의 변환 규칙이 조금만 어긋나도 사람마다 다른 문서를 보게 됩니다.
- **해결**
  - 블록은 ID 로 가리키고, 블록 안의 글자만 텍스트 OT 를 씁니다. 연산은 7종으로 줄였습니다([ADR 0002](docs/adr/0002-id-addressed-blocks.md)).
  - 무작위 문서와 연산 두 묶음을 어느 순서로 적용해도 같은 결과가 나오는지(TP1) CI 에서 **100만 쌍**을 검사합니다. 서버 하나와 클라이언트 2~5개를 가짜 네트워크로 잇고 지연, 끊김, 재접속을 섞는 수렴 시뮬레이션을 **15,000회** 돌립니다. 실패하면 시드를 출력해 그대로 재현합니다.
  - Java 가 만든 입력과 기대 결과 **14,600건**을 TypeScript 구현이 똑같이 계산하는지 Vitest 가 비교합니다. 두 구현이 한 글자라도 어긋나면 CI 가 멈춥니다([ADR 0009](docs/adr/0009-two-implementations-with-vectors.md)).
  - 변환으로 풀면 의도가 깨지는 구조 충돌은 거부(nack)하되, 거부된 묶음에서도 다른 블록의 글은 살리고 못 살린 글은 보관함에 보여 줍니다. 사용자 입력이 조용히 사라지지 않게 했습니다([ADR 0012](docs/adr/0012-nack-on-structural-conflict.md), [ADR 0017](docs/adr/0017-salvage-rejected-edits-per-block.md)).
  - 한글 조합 중에 다른 사람의 편집이 들어와도 조합이 깨지지 않는지 e2e 에서 Chrome DevTools Protocol 로 입력기를 흉내 내 확인합니다.
- **버린 방법**: CRDT(Yjs, Automerge)([ADR 0001](docs/adr/0001-server-driven-ot.md)), 문서 전체 경로 기반 JSON OT, 한 언어로 짜서 양쪽에서 실행

### 2. 확정된 편집은 절대 잃지 않기

- **문제**: 편집을 메모리에만 적용하고 나중에 모아 저장하면 빠르지만, 노드가 죽으면 "저장됨"을 본 편집이 사라집니다. 반대로 매번 커밋하면 처리량이 떨어집니다.
- **해결**
  - ack 를 보내기 전에 DB 에 커밋합니다([ADR 0005](docs/adr/0005-commit-before-ack.md)).
  - 여러 연결의 편집을 묶어 INSERT 문 하나로 커밋해 DB 왕복을 한 번으로 줄였습니다([ADR 0016](docs/adr/0016-per-connection-seq-and-single-insert.md)). DB 응답마다 200ms 지연을 넣은 실험에서 처리 시간이 **30.6초 → 7.0초**(초당 2.0개 → 8.6개)로 줄었습니다.
  - 연결마다 순번(`clientId`, `clientSeq`)을 붙여 재전송을 멱등하게 했습니다. 끊겼다 다시 붙어 같은 편집을 또 보내도 한 번만 확정됩니다. 보내지 못한 편집은 IndexedDB 에 남아 탭을 닫았다 열어도 다시 보냅니다.
- **결과**: 노드를 `kill -9` 하는 실험에서 **확정된 연산 유실 0건**, 끊김부터 편집 재개까지 p99 **6.3초 이하**([docs/CHAOS.md](docs/CHAOS.md))
- **버린 방법**: 메모리에만 적용하고 나중에 저장, 묶음마다 SELECT 와 INSERT, JDBC batch

### 3. 상태를 가진 서버를 여러 대로 늘리기

- **문제**: 모든 노드가 편집을 받고 서로 방송하면 편집 순서를 맞추기 어렵습니다. 멈췄다 깨어난 옛 소유 노드가 같은 리비전을 또 쓸 수도 있습니다.
- **해결**
  - 한 문서는 한 노드가 맡습니다([ADR 0004](docs/adr/0004-single-owner-node.md)). 문서 세션 안에서는 직렬 큐로 하나씩 처리해 락이 필요 없습니다.
  - 소유권은 Redis 리스, 정합성은 DB 기본 키로 지킵니다. 옛 소유 노드가 쓰려 해도 `doc_ops (doc_id, rev)` 기본 키 충돌로 실패합니다([ADR 0013](docs/adr/0013-primary-key-as-fence.md)).
  - 계획된 종료와 노드 추가 때는 남은 편집을 커밋하고 스냅샷을 남긴 뒤 넘깁니다. 계획 종료 시 다른 노드에서 이어 편집하기까지 p99 **0.95초**(강제 종료는 4.6초)였습니다.
- **버린 방법**: 모든 노드가 편집을 받고 Redis pub/sub 으로 방송, 펜싱 토큰을 모든 쓰기에 싣기

### 4. 권한 회수를 열린 편집기에도 바로 적용하기

- **문제**: 연결할 때 한 번만 권한을 검사하면, 권한을 회수당한 사람이 열어 둔 편집기로 계속 고칠 수 있습니다. 권한을 캐시하면 무효화 버그로 같은 일이 생깁니다.
- **해결**
  - 권한은 연결할 때가 아니라 **연산마다** 검사합니다. 읽기 권한 사용자가 WebSocket 으로 편집 연산을 보내면 서버가 거부하고, 댓글 권한은 댓글 서식만 바꿀 수 있습니다.
  - 권한은 캐시하지 않고 요청마다 재귀 CTE 로 계산하며, 바뀌면 열린 연결에 다시 적용합니다([ADR 0015](docs/adr/0015-permission-per-request-without-cache.md)). 다른 노드에 열린 편집기에도 1초 안에 적용됩니다(자동 시험 43ms).
- **버린 방법**: Redis 권한 캐시, 연결할 때만 검사

### 5. Redis 장애 때는 막기 (fail-closed)

- **문제**: Redis 가 응답하지 않을 때 토큰 차단 목록 확인을 건너뛰면 로그아웃한 토큰이 통과합니다.
- **해결**: Redis 에 닿지 못하면 인증 관련 요청을 503 으로 막고, 이미 열린 편집 연결은 계속 확정되게 했습니다. 생존 검사(liveness)는 Redis 를 보지 않아 서버가 불필요하게 재시작되지 않습니다([ADR 0014](docs/adr/0014-fail-closed-on-redis-outage.md)).
- **버린 방법**: 토큰 차단 확인만 건너뛰는 열림(fail-open)

### 6. 측정하고, 원인을 찾고, 고치기

- **문제**: 2코어 4GB 로 묶은 환경에서 문서 500개 x 4명을 돌리자 ack p99 가 **1.1초**까지 튀고 500개 중 494개만 수렴했습니다. 검색 본문과 댓글 위치를 쓰는 백그라운드 작업이 동시 실행 수 제한 없이 돌면서 커밋과 같은 연결 풀을 빼앗고 있었습니다.
- **해결**: 백그라운드 쓰기를 공정한 세마포어로 동시에 2개까지만 돌리고, 내용이 바뀌지 않았으면 쓰지 않게 했습니다. 같은 조건에서 ack p99 **75ms**, 500/500 수렴(D-51).
- **버린 방법**: 연결 풀 늘리기(PostgreSQL CPU 사용이 늘고 원인인 무제한 동시 실행은 그대로), 백그라운드용 풀 분리(설정과 지표가 늘어남)
- 아키텍처, 보안, 데이터 정합성, 성능은 스스로 진단하고 하나씩 고쳤습니다([docs/review/](docs/review/)).

## 성능 목표와 실측

목표를 숫자로 먼저 정하고 실측을 채웠습니다. 노트북 한 대에서 서버(힙 1GB)와 loadgen 을 함께 돌린 값이며, 자세한 조건은 [docs/01-PLAN.md](docs/01-PLAN.md) 1.4 에 있습니다.

| 지표 | 목표 | 실측 |
| --- | --- | --- |
| 한 문서 50명 동시 편집, ack p99 | 150ms | **9.1ms** |
| 다른 사람 화면 반영 p99 | 250ms | **9.3ms** |
| 블록 2,000개 문서 열기 p95 | 500ms | **25.5ms** (세션이 내려간 뒤 첫 열기 93ms) |
| 노드 장애 후 편집 재개 | 10초 이내 | **p99 4.4~6.3초** (서버 시작 3.3~4.0초 포함) |
| 확정된 연산 유실 | 0건 | **0건** |
| 노드 1대 수용량 | 문서 500, 연결 2,000 | 힙 1GB 에서 통과, 정점 힙 **437MB** |

<details>
<summary><b>장애 실험 결과 요약</b></summary>

장애 실험은 자동 시험으로 만들어 CI 에서 계속 돌립니다. 전체 결과와 다시 돌리는 법은 [docs/CHAOS.md](docs/CHAOS.md)에 있습니다.

| 실험 | 결과 |
| --- | --- |
| Redis 중단 | 인증 관련 요청은 503, 열린 편집 연결은 계속 확정. 되살리면 같은 Refresh 쿠키로 재발급 |
| PostgreSQL 중단 | 커밋 전 확인이 시간 한도 뒤 실패하고 세션을 버림(4009). 되살린 뒤 재접속한 클라이언트가 보내지 못한 편집을 다시 보내 45ms 만에 한 번만 확정 |
| 클라이언트 무작위 단절 | 같은 묶음이 두 번 적용되지 않고 빠지는 묶음도 없음. 모든 클라이언트가 서버와 같은 문서 |
| 느린 클라이언트 | 한 연결이 읽기를 멈춰도 다른 사람의 ack 최대 27ms. 멈춘 연결만 서버가 버림 |
| 노드 강제 종료 (`kill -9`) | 확정된 묶음 유실 0, 모든 문서 수렴 |
| 재접속 몰림 (연결 1,000개) | 1,000개 모두 이어 붙고 서버 시작 뒤 약 2초 안에 편집 재개, 서버 오류 0 |
| DB 지연 200ms | 60개 모두 확정되고 수렴. 커밋 경로 개선 후 30.6초 → 7.0초 |
| 소유 노드 강제 종료 (노드 2대) | 다른 노드가 리스 만료(6초) 뒤 넘겨받아 p99 4.6초, 20/20 수렴 |

실험으로 찾아 고친 것도 있습니다. PostgreSQL 이 응답하지 않으면 JDBC 질의가 끝없이 기다려 문서 세션이 영영 막히는 문제를 찾아 `socketTimeout` 을 두었습니다.

</details>

## 보안 설계

- Refresh 토큰은 회전하고, 재사용이 감지되면 모든 세션을 끊습니다.
- WebSocket 은 30초짜리 1회용 티켓으로만 연결합니다.
- 권한은 연산마다, 요청마다 다시 계산합니다(캐시 없음).
- Redis 에 닿지 못하면 막습니다(fail-closed, 503).
- Origin 검사, 가입과 로그인 빈도 제한, 접근 로그의 티켓과 토큰 가리기를 적용했습니다.
- 자세한 내용은 [docs/07-SECURITY.md](docs/07-SECURITY.md)에 있습니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 25, Spring Boot 4.2, Spring Security 7.2, WebSocket(STOMP 없이 직접 구현) |
| Frontend | Vue 3, Vite, Pinia, Tiptap 3(ProseMirror) |
| Data | PostgreSQL 17(연산 로그, 스냅샷, pg_trgm 검색), Redis 7(소유 리스, 티켓, 토큰) |
| Test | JUnit, Testcontainers, Toxiproxy, ArchUnit, Vitest, Playwright |
| Ops | Prometheus 지표, GitHub Actions, nginx(문서 ID 해시 라우팅), Caddy |

## 실행 방법

JDK 25, Docker, Node.js 22.12 이상이 필요합니다.

```bash
# 1. PostgreSQL(5432), Redis(6379)
docker compose up -d

# 2. 서버 (API 와 WebSocket 8080, 지표와 상태 확인은 127.0.0.1:8081)
./gradlew :app:bootRun --args='--spring.profiles.active=dev'

# 3. 다른 터미널에서 화면
cd frontend
npm ci
npm run dev
```

**동시 편집 확인하기**

1. http://localhost:5173 에서 가입하고 워크스페이스와 페이지를 만듭니다.
2. 다른 브라우저(또는 시크릿 창)에서 두 번째 사용자로 가입합니다.
3. 첫 사용자가 멤버 화면에서 그 사용자를 넣거나 공유 창에서 권한을 주면 같은 페이지를 같이 편집할 수 있습니다.

<details>
<summary><b>환경 변수</b></summary>

| 환경 변수 | 기본값 | 뜻 |
| --- | --- | --- |
| `COPAGE_DB_PORT`, `COPAGE_REDIS_PORT` | 5432, 6379 | 포트가 겹치면 `docker compose` 와 서버 두 곳에 같은 값을 줌 |
| `COPAGE_JWT_SECRET` | dev 프로필만 개발용 키 | 32바이트 이상. dev 가 아닌 프로필에서는 없으면 서버가 뜨지 않음 |
| `COPAGE_MANAGEMENT_PORT`, `COPAGE_MANAGEMENT_ADDRESS` | 8081, 127.0.0.1 | 지표(`/actuator/prometheus`)와 상태 확인 |
| `COPAGE_GOOGLE_CLIENT_ID`, `COPAGE_GITHUB_CLIENT_ID` 등 | 없음 | 소셜 로그인. 없으면 그 버튼만 동작하지 않음 |
| `SPRING_MAIL_HOST` 등, `COPAGE_MAIL_FROM` | 없음 | 초대 메일. 없으면 메일 없이 초대 링크만 씀 |
| `COPAGE_BACKEND` | `http://localhost:8080` | Vite 개발 서버가 `/api`, `/ws` 를 넘길 곳 |

</details>

<details>
<summary><b>여러 노드로 띄우기</b></summary>

노드 2대 + nginx(문서 ID 해시) 구성입니다. 프록시는 http://localhost:8088 입니다.

```bash
./gradlew :app:bootJar
docker compose -f deploy/cluster/compose.yaml up -d --build postgres redis node1 node2 proxy
docker compose -f deploy/cluster/compose.yaml up -d node3   # 노드 추가 실험
```

</details>

<details>
<summary><b>테스트</b></summary>

```bash
./gradlew build                                   # Java 전체. Testcontainers 로 PostgreSQL, Redis, Toxiproxy 를 띄움
./gradlew :ot-core:test --rerun-tasks -Dcopage.ot.scale=100   # OT 무작위 시험을 100배로 (CI 는 10배)

./gradlew :ot-core:exportVectors                  # Java 와 TypeScript 구현을 맞춰 보는 적합성 벡터
cd frontend && npm test                           # Vitest (벡터 비교 포함)

docker compose up -d && ./gradlew :app:bootJar
cd frontend && npx playwright install chromium && npm run e2e   # 브라우저 두 개로 동시 편집하는 e2e
```

시험 목록 전체는 [docs/11-TEST-PLAN.md](docs/11-TEST-PLAN.md)에 있습니다.

</details>

<details>
<summary><b>부하 측정</b></summary>

```bash
java -Xmx1g -jar app/build/libs/app-0.1.0-SNAPSHOT.jar --spring.profiles.active=dev &
./gradlew :loadgen:run --args="scenario=one-doc editors=50 seconds=60"
./gradlew :loadgen:run --args="scenario=many-docs docs=500 editors=4 seconds=60 rate=1"
```

</details>

<details>
<summary><b>ErrDeck 으로 모니터링</b></summary>

직접 만든 모니터링 서비스 ErrDeck 에 에러를 보낼 수 있습니다. 연결 방법은 [docs/ERRDECK.md](docs/ERRDECK.md)에 있습니다.

</details>

## API 요약

<details>
<summary><b>주요 REST API 펼치기</b></summary>

| Method | Path | 권한 | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | - | 회원가입 |
| POST | `/api/auth/login` | - | 로그인 (Access 토큰은 본문, Refresh 토큰은 쿠키) |
| POST | `/api/auth/refresh` | Refresh 쿠키 | 토큰 재발급과 회전 |
| POST | `/api/auth/logout` | Refresh 쿠키 | 로그아웃, Access 토큰 차단 |
| GET | `/oauth2/authorization/{provider}` | - | 구글, 깃허브 로그인 |
| GET, POST | `/api/workspaces` | 로그인 | 내 워크스페이스 목록, 생성 |
| POST | `/api/workspaces/{wsId}/invites` | OWNER | 이메일 초대 |
| GET, POST | `/api/workspaces/{wsId}/pages` | 멤버, 부모의 EDIT | 하위 페이지 목록, 페이지 생성 |
| POST | `/api/pages/{pageId}/move` | FULL + 새 부모의 EDIT | 부모와 순서 변경 |
| DELETE | `/api/pages/{pageId}` | FULL | 휴지통으로 |
| PUT, DELETE | `/api/pages/{pageId}/grants/{userId}` | FULL | 권한 부여, 회수 |
| PUT | `/api/pages/{pageId}/restricted` | FULL | 상속 끊기, 다시 잇기 |
| PUT | `/api/pages/{pageId}/share-link` | FULL | 공유 링크 켜기, 등급과 만료일 |
| POST | `/api/docs/{docId}/ws-ticket` | VIEW | WebSocket 1회용 티켓(30초) |
| GET | `/api/docs/{docId}/versions/{rev}` | VIEW | 과거 시점 문서 |
| GET, POST | `/api/docs/{docId}/comments` | VIEW, COMMENT | 댓글 스레드 목록, 작성 |
| GET | `/api/workspaces/{wsId}/search?q=` | 멤버 | 검색 (볼 수 있는 페이지만) |
| GET | `/api/notifications/stream` | 로그인 | 알림과 사이드바 변경 SSE |

</details>

전체 엔드포인트와 오류 응답은 [docs/09-API.md](docs/09-API.md), WebSocket 메시지는 [docs/05-PROTOCOL.md](docs/05-PROTOCOL.md)에 있습니다.

## 프로젝트 구조

<details>
<summary><b>폴더 구조와 모듈 규칙 펼치기</b></summary>

```
CoPage
├── ot-core/          # 순수 Java OT 코어: 문서 모델, 연산, 변환, 역연산, 동기화 상태 기계
├── app/              # Spring Boot 서버 (모듈형 단일 서버)
│   └── com.copage
│       ├── identity/       # 가입, 로그인, 토큰, 소셜 로그인
│       ├── workspace/      # 워크스페이스, 페이지 트리, 초대
│       ├── permission/     # 페이지 권한, 공유 링크
│       ├── collab/         # 문서 세션, WebSocket, 버전 기록, 소유 리스
│       ├── comment/        # 댓글
│       ├── notification/   # 알림, SSE
│       └── web/            # 공통 필터 (빈도 제한, 저장소 장애 응답)
├── frontend/         # Vue 3 화면, src/collab/ 에 TypeScript OT 코어와 편집기 어댑터
├── loadgen/          # 가상 편집자 부하 도구
├── deploy/
│   ├── cluster/      # 노드 여러 대 + nginx 실험 구성
│   └── prod/         # 운영 배포 구성 (Caddy)
└── docs/             # 기획, 설계, ADR, 진단 보고서
```

공통 필터인 `web` 을 뺀 기능 모듈은 같은 패키지 규칙(`domain`, `app`, `in`, `out`, `config`)을 따르고, 모듈끼리는 공개 인터페이스로만 주고받습니다. MSA 대신 모듈형 단일 서버를 골랐고([ADR 0008](docs/adr/0008-modular-monolith.md)), 경계는 ArchUnit 시험으로 지킵니다([ADR 0018](docs/adr/0018-module-boundaries-with-archunit.md)).

</details>

## 문서

| 문서 | 내용 |
| --- | --- |
| [01-PLAN](docs/01-PLAN.md) | 목표, 기능 요구사항, 성공 기준과 실측값 |
| [03-ARCHITECTURE](docs/03-ARCHITECTURE.md) | 모듈, 문서 세션, 노드 고정 라우팅, 저장소 장애 |
| [04-OT-DESIGN](docs/04-OT-DESIGN.md) | 블록 모델, 연산 7종, 변환 규칙 |
| [05-PROTOCOL](docs/05-PROTOCOL.md) | WebSocket 메시지, 종료 코드, 재접속 |
| [07-SECURITY](docs/07-SECURITY.md) | 토큰, 권한 모델, 연산 단위 인가 |
| [11-TEST-PLAN](docs/11-TEST-PLAN.md) | 시험 목록, 장애 실험, 부하 시나리오 |
| [12-ROADMAP](docs/12-ROADMAP.md) | 단계별 일정과 지금 상태 |
| [CHAOS](docs/CHAOS.md) | 장애 실험 결과 |
| [ADR](docs/adr/README.md) | 결정 기록 18개와 버린 대안 |
| [review/](docs/review/) | 아키텍처, 보안, 정합성, 성능 진단과 결정 기록(DECISIONS) |
| [docs/README](docs/README.md) | 전체 문서 목록 |

"왜 CRDT 가 아니라 OT 인가", "왜 STOMP 를 안 썼나", "왜 Elasticsearch 대신 PostgreSQL 검색인가" 같은 질문의 답은 ADR 에 있습니다.

## 작업 방식

1. 이슈를 먼저 만듭니다.
2. `develop` 에서 `feature/번호-작업이름` 브랜치를 만듭니다. 번호는 작업마다 1씩 올립니다(`feature/01-ot-core`). 문서만 고칠 때는 `docs/번호-작업이름` 을 씁니다.
3. PR 은 `develop` 으로 보내고, 본문에 `Closes #이슈번호` 를 적어 병합되면 이슈가 닫히게 합니다.
