# Tier.GG 시스템 아키텍처

- 요약: Tier.GG가 어떤 부품으로 이루어져 있고, 데이터가 어떤 순서로 흐르는지 그림으로 보여 주는 문서다.
- 기준: v0.8.0 (커밋 `784727f`, 2026-11-24). 배포 전 상태라 모든 서버는 로컬에서 돈다.
- 자세한 형식은 계약 문서를 본다: DB는 [db_contract.md](contracts/db_contract.md), API는 [api_contract.md](contracts/api_contract.md), AI 평가 기준은 [feedback_design.md](ai/feedback_design.md).

## 목차

1. [전체 구성](#1-전체-구성)
2. [통계 데이터 흐름 (수집 → 집계 → 화면)](#2-통계-데이터-흐름-수집--집계--화면)
3. [AI 피드백 흐름 (버튼 → 판정 → 문장)](#3-ai-피드백-흐름-버튼--판정--문장)
4. [백엔드 코드 구조](#4-백엔드-코드-구조)
5. [주요 설계 결정](#5-주요-설계-결정)

---

## 1. 전체 구성

- 요약: 화면(Next.js), 서버(Express), DB(Supabase), 외부 API(Riot·Anthropic·Voyage)로 나뉜다. 브라우저는 백엔드를 직접 부르지 않고 항상 Next.js 서버를 거친다.

```mermaid
flowchart LR
    user([사용자 브라우저])

    subgraph FE["프론트엔드 · Next.js 16"]
        pages["페이지 (서버 렌더링)<br/>/ · /champions · /champions/:id<br/>/champions/lane/:position<br/>/summoners/:region/:riotId"]
        proxy["라우트 핸들러<br/>/api/feedback · /api/lane-gold"]
    end

    subgraph BE["백엔드 · Node.js + Express"]
        api["읽기 API<br/>/api/v1/*"]
        fb["피드백 서비스<br/>(판정 엔진 + LLM + RAG)"]
        collector["수집 워커<br/>npm run collect"]
    end

    subgraph DB["Supabase · PostgreSQL"]
        raw[("원본<br/>ranked_players · matches<br/>match_players (21일)")]
        agg[("집계<br/>stats_window · champion_*<br/>(최근 14일)")]
        logs[("운영<br/>collection_logs")]
        vec[("AI<br/>rag_chunk (pgvector)")]
        cron{{"pg_cron<br/>매일 05:00 KST 집계"}}
    end

    subgraph EXT["외부 서비스"]
        riot["Riot API<br/>league · match · account"]
        claude["Anthropic API<br/>Claude Opus 5.5"]
        voyage["Voyage AI<br/>voyage-4 임베딩"]
        ddragon["Data Dragon<br/>챔피언·아이템 이미지"]
    end

    gha["GitHub Actions<br/>collect.yml · 매일 02:00 KST"]

    user --> pages
    user --> proxy
    user -. 이미지 .-> ddragon
    pages -- API_BASE_URL --> api
    proxy --> api
    proxy --> fb

    api --> agg
    api --> riot
    fb --> riot
    fb --> claude
    fb --> voyage
    fb --> vec

    gha --> collector
    collector --> riot
    collector --> raw
    collector --> logs
    cron --> raw
    cron --> agg
```

| 부품 | 하는 일 | 위치 |
|------|---------|------|
| 페이지 | 챔피언 티어·상세, 전적 검색 화면을 서버에서 그려 보낸다 | `frontend/src/app/` |
| 라우트 핸들러 | 브라우저 요청(AI 분석, 라인전 골드)을 받아 백엔드에 대신 전달한다. 백엔드 주소를 브라우저에 드러내지 않는다 | `frontend/src/app/api/` |
| 읽기 API | 집계 테이블을 읽어 계약 형식으로 응답한다. 전적 검색은 Riot을 직접 부른다 | `backend/src/api/` |
| 피드백 서비스 | 한 판을 분석해 좋은 점·부족한 점을 만든다 (3장) | `backend/src/api/feedback/`, `backend/src/analysis/` |
| 수집 워커 | 티어별 표본 플레이어의 랭크 게임을 모아 원본 테이블에 넣는다 | `backend/src/collector/` |
| pg_cron | 원본 21일 중 최근 14일을 챔피언 × 포지션으로 다시 센다 | `db/migrations/015_schedule_daily_refresh.sql` |

---

## 2. 통계 데이터 흐름 (수집 → 집계 → 화면)

- 요약: 밤에 게임을 모으고(02:00), 새벽에 다시 세고(05:00), 낮에는 미리 센 결과만 읽는다. 화면 요청이 Riot API 한도를 쓰지 않게 하려는 구조다.

```mermaid
sequenceDiagram
    autonumber
    participant GHA as GitHub Actions<br/>(02:00 KST)
    participant COL as 수집 워커
    participant RIOT as Riot API
    participant DB as Supabase
    participant CRON as pg_cron<br/>(05:00 KST)
    participant API as 읽기 API
    participant FE as Next.js 페이지

    GHA->>COL: npm run collect
    COL->>RIOT: 티어별 표본 플레이어 (league-v4)
    COL->>RIOT: 최근 랭크 게임 목록·상세 (match-v5)
    Note over COL,RIOT: 1초 20회 · 2분 100회 한도 지킴<br/>401/403이면 수집 중단 후 기록
    COL->>DB: matches · match_players 저장
    COL->>DB: collection_logs 기록
    COL->>DB: 21일 지난 게임 정리 (purge)

    CRON->>DB: 집계 함수 실행
    DB->>DB: 최근 14일 → stats_window · champion_* 통째로 다시 만듦

    FE->>API: GET /api/v1/champions
    API->>DB: 집계 테이블 읽기
    API-->>FE: 티어 리스트 (window 객체 포함)
```

---

## 3. AI 피드백 흐름 (버튼 → 판정 → 문장)

- 요약: **판단은 코드가 하고, LLM은 문장만 다듬는다.** 엔진이 Riot 타임라인으로 라인전·교전·운영을 판정하고 근거 숫자를 만든다. Claude는 그 사실만으로 문장을 쓰고, 검증기가 숫자·금지어·규칙 인용을 다시 확인한다. 어느 단계든 실패하면 코드가 만든 템플릿 문장으로 대신한다.

```mermaid
flowchart TD
    btn([매치 행의 'AI 분석' 버튼]) --> proxy["Next.js /api/feedback"]
    proxy --> svc["POST /api/v1/matches/:matchId/feedback"]

    svc --> cache{캐시에 있음?}
    cache -- 예 --> done([응답])
    cache -- 아니오 --> pre["사전 확인<br/>랭크 솔로 · 15분 이상 · 다시하기 제외"]
    pre --> riot["Riot API<br/>매치 + 타임라인"]
    riot --> engine

    subgraph engine["판정 엔진 · analysis/ (비용 0원)"]
        direction TB
        e1["라인전<br/>15분 골드 × 레벨 표"] --> e2["데스 유형<br/>1:1 · 갱 · 로밍 · 다이브 · 수적 열세"]
        e2 --> e3["교전·오브젝트 싸움<br/>득실 · 내 기여"]
        e3 --> e4["조언 규칙 R1~R12<br/>칭찬 규칙 P1~P4"]
        e4 --> e5["facts<br/>(문장에 쓸 사실과 숫자)"]
    end

    engine --> rag["RAG 검색<br/>Voyage 임베딩 → pgvector rag_chunk"]
    rag --> guard{"한도 확인<br/>하루 상한 · 예산 · 동시 실행 · 차단기"}
    guard -- 초과 --> tpl
    guard -- 통과 --> llm["Claude Opus 5.5<br/>facts + 지식 조각으로 문장 작성"]
    llm --> verify{"검증기<br/>숫자 · 사실 · 금지어 · 규칙 인용"}
    verify -- 통과 --> out["피드백<br/>영역별 좋은 점·부족한 점 0~2개"]
    verify -- 실패 --> tpl["템플릿 문장<br/>(코드가 facts로 직접 작성)"]
    tpl --> out
    out --> done
```

| 단계 | 핵심 파일 | 실패할 때 |
|------|-----------|-----------|
| 사전 확인 | `api/feedback/precheck.ts` | 분석 대상이 아니면 오류 응답 |
| 판정 엔진 | `analysis/laning.ts`, `scenes.ts`, `advice.ts`, `praise.ts`, `coverage.ts` | 오류 응답 (판정 없이는 문장을 만들지 않음) |
| RAG 검색 | `analysis/rag/retrieve.ts`, `voyage.ts` | 지식 조각 없이 진행 |
| 한도 | `api/feedback/limits.ts`, `analysis/llm/ledger.ts` | 하루 상한·예산 초과는 429, 그 밖은 템플릿 |
| LLM | `analysis/llm/generate.ts`, `prompt.ts` | 템플릿 문장 |
| 검증기 | `analysis/llm/verify.ts` | 템플릿 문장 |

---

## 4. 백엔드 코드 구조

- 요약: 한 저장소 안에서 실행 진입점을 나눈다. API 서버와 수집 워커, 분석 CLI가 같은 코드를 공유한다.

```mermaid
flowchart LR
    subgraph entry["실행 진입점"]
        server["server.ts<br/>API 서버"]
        cliCol["cli/collect.ts<br/>수집·집계·정리"]
        cliFb["cli/feedback.ts · analyze.ts<br/>평가 세트 실행"]
        cliRag["cli/rag.ts<br/>지식 조각 적재"]
    end

    server --> apiMod["api/<br/>라우트 · 캐시 · 오류"]
    apiMod --> fbMod["api/feedback/<br/>서비스 · 한도"]
    fbMod --> analysis["analysis/<br/>판정 엔진 · llm/ · rag/"]
    cliFb --> analysis
    cliRag --> analysis
    cliCol --> collectorMod["collector/"]

    apiMod --> riotMod["riot/<br/>Riot 클라이언트"]
    collectorMod --> riotMod
    fbMod --> riotMod
    collectorMod --> repo["repositories/ · db/"]
    apiMod --> repo
```

| 영역 | 담당 (CLAUDE.md 7장) | 경로 |
|------|----------------------|------|
| `!db` | 테이블, RLS, 마이그레이션, 집계 함수 | `db/migrations/` |
| `!백엔드` | 수집 워커, 읽기 API | `backend/src/{api,collector,riot,repositories,db}` |
| `!ai` | 판정 엔진, LLM, RAG | `backend/src/analysis/`, `docs/ai/knowledge/` |
| `!프론트` | 화면 | `frontend/` |

---

## 5. 주요 설계 결정

- 요약: 구조를 이렇게 고른 이유. 결정의 자세한 기록은 각 영역의 `*_spec.md` 결정 사항 표에 있다.

| 결정 | 이유 |
|------|------|
| 통계는 미리 집계해 두고 읽기만 한다 | Riot 키 한도(2분 100회)로는 요청마다 계산할 수 없다. 집계는 DB 안(pg_cron)에서 돌려 서버가 없어도 매일 갱신된다 |
| 원본 21일 보관, 통계는 최근 14일 | 패치 주기(2주)에 맞추고, 원본을 조금 더 두어 다시 집계할 여유를 둔다 |
| 수집은 GitHub Actions에서 매일 실행 | 공개 저장소라 무료이고, 로컬 컴퓨터를 켜 두지 않아도 된다 |
| 판단은 코드, 문장은 LLM | LLM이 숫자나 사실을 지어내지 않게 한다. 검증기가 실패하면 템플릿으로 대신해 화면이 비지 않는다 |
| 브라우저는 Next.js 라우트 핸들러만 부른다 | 백엔드 주소와 오류 상세를 숨기고, 응답 형식을 프론트에서 한 번 더 정리한다 |
| 영역 사이는 계약 문서로만 소통 | 서브에이전트끼리 대화할 수 없으므로, DB → 백엔드 → 프론트 순서로 계약을 고정한다 |
