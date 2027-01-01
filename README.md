<div align="center">

# Tier.GG

**리그 오브 레전드(KR) 전적·통계 사이트 + LLM·RAG 기반 한 판 피드백**

챔피언 티어·빌드 통계와 전적 검색을 제공하고,<br/>
한 판을 골라 **"내가 이 판에서 무엇을 잘했고, 무엇을 다음 판에 고쳐야 하는지"** 를 데이터 근거와 함께 알려 줍니다.

![version](https://img.shields.io/badge/version-v0.8.1-blue)
![status](https://img.shields.io/badge/status-개발%20중-orange)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express)
![Supabase](https://img.shields.io/badge/Supabase-pgvector-3FCF8E?logo=supabase&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-Opus%205.5-D97757?logo=anthropic&logoColor=white)
![tests](https://img.shields.io/badge/backend%20tests-658%20passed-brightgreen)

</div>

---

## 한눈에 보기

| | |
|---|---|
| **무엇을** | 롤 전적 사이트 (op.gg·lol.ps 흐름 참고, 디자인·코드는 직접 작성) |
| **핵심 기능** | ① 챔피언 티어리스트·추천 빌드 ② 소환사 전적 검색 ③ **AI 한 판 분석** |
| **AI 원칙** | **판단은 코드가, 문장은 LLM이.** LLM이 숫자나 판정을 지어낼 수 없게 검증기로 막음 |
| **데이터** | 매일 자동 수집 · 최근 21일 **17,942판** · 표본 플레이어 **1,500명** (2026-12-31 기준) |
| **품질** | 백엔드 단위 테스트 **658개** · AI 평가 세트로 변경마다 비교 · 최종 문장 오류 0 |
| **개발 방식** | AI 에이전트(Claude Code)와 **Plan → 승인 → Build → Review** 흐름, 영역끼리는 계약 문서로만 소통 |

---

## 화면

<table>
  <tr>
    <td width="50%" valign="top"><b>챔피언 티어리스트</b><br/>포지션별 티어·승률·픽률·밴률 (최근 14일, 매일 갱신)<br/><br/><img src="docs/images/tierlist.png" alt="챔피언 티어리스트"/></td>
    <td width="50%" valign="top"><b>챔피언 상세</b><br/>추천 룬·소환사 주문·스킬 순서·아이템<br/><br/><img src="docs/images/champion-detail.png" alt="챔피언 상세"/></td>
  </tr>
  <tr>
    <td colspan="2"><b>전적 검색</b><br/>프로필·랭크 카드, 최근 판 요약, 매치 목록(킬관여·라인전 15분 골드 비율)<br/><br/><img src="docs/images/summoner.png" alt="전적 검색"/></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>매치 상세 기록</b><br/>두 팀 10명의 KDA·딜·골드·CS·시야·아이템·룬<br/><br/><img src="docs/images/match-detail.png" alt="매치 상세 기록"/></td>
    <td width="50%" valign="top"><b>AI 한 판 분석</b><br/>라인전·교전·운영별 좋은 점/부족한 점, 결정적 장면<br/><br/><img src="docs/images/ai-feedback.png" alt="AI 한 판 분석"/></td>
  </tr>
</table>

<sub>※ 다른 플레이어 닉네임은 블러 처리했습니다. AI 분석 캡처는 LLM을 끈 "간단 분석" 모드입니다. 판정 엔진이 계산한 사실로 코드가 직접 쓴 문장이고, LLM을 켜면 같은 사실을 바탕으로 문장을 다듬습니다.</sub>

---

## 아키텍처

> 자세한 그림(데이터 흐름 시퀀스, 코드 구조 포함): **[docs/architecture.md](docs/architecture.md)**

```mermaid
flowchart LR
    user([사용자])

    subgraph FE["🖥️ 프론트엔드 · Next.js"]
        pages["티어리스트 · 챔피언 상세<br/>전적 검색 화면"]
        proxy["라우트 핸들러<br/>(백엔드 중계)"]
    end

    subgraph BE["⚙️ 백엔드 · Express"]
        api["읽기 API<br/>/api/v1/*"]
        ai["AI 피드백<br/>판정 엔진 + LLM + RAG"]
        col["수집 워커"]
    end

    subgraph DB["🗄️ Supabase · PostgreSQL"]
        raw[("원본 게임<br/>21일 보관")]
        agg[("집계 통계<br/>최근 14일")]
        vec[("RAG 지식<br/>pgvector")]
    end

    subgraph EXT["🌐 외부 API"]
        riot["Riot API"]
        claude["Claude"]
        voyage["Voyage 임베딩"]
    end

    gha["⏰ GitHub Actions<br/>매일 02:00 수집"]
    cron["⏰ pg_cron<br/>매일 05:00 집계"]

    user --> pages & proxy
    pages --> api
    proxy --> api & ai
    api --> agg
    api --> riot
    ai --> riot & claude & voyage & vec
    gha --> col --> riot
    col --> raw
    cron --> raw --> agg
```

| 흐름 | 설명 |
|------|------|
| **통계** | 밤에 게임을 모으고(02:00) 새벽에 DB 안에서 다시 센 뒤(05:00), 화면은 미리 센 결과만 읽습니다. 화면 요청이 Riot API 호출 한도를 쓰지 않습니다. |
| **전적 검색** | Riot API를 실시간으로 부르고 짧게 캐시합니다(저장하지 않음). |
| **AI 분석** | 버튼을 누른 판 하나만 Riot에서 받아 분석합니다. 아래 그림 참고. |

---

## AI 한 판 분석은 이렇게 동작합니다

```mermaid
flowchart LR
    A["📥 Riot<br/>매치 + 타임라인"] --> B["🧮 판정 엔진 (코드)<br/>라인전 · 데스 유형 · 교전<br/>조언 R1~R12 · 칭찬 P1~P4"]
    B --> C["📚 RAG 검색<br/>유형·과목에 맞는<br/>해석 조각"]
    C --> D["✍️ Claude<br/>엔진이 준 사실만으로<br/>문장 작성"]
    D --> E{"🔍 검증기 (코드)<br/>숫자 · 사실 · 금지어<br/>규칙 인용"}
    E -- 통과 --> F["✅ 피드백"]
    E -- 실패 --> G["📝 템플릿 문장<br/>(코드가 직접)"] --> F
```

**예시** (아리 미드 vs 다이애나, 42분 승리 · 실제 분석 결과에서 발췌)

> **라인전 · 부족한 점**<br/>
> 15:00 라인전은 경험치는 따라갔지만 골드를 내줬고, 골드가 다이애나보다 260 적었습니다. CS가 121개로 상대의 128개보다 적었습니다. 다음 판에는 CS에 신경 쓰세요.
>
> **교전 · 좋은 점**<br/>
> 40:38 싸움은 우리 팀이 더 얻었고, 내 데스 1번(상대 팀 7점)으로 우리 팀이 장로 용(80점)을 얻어 이득 교환이었습니다.
>
> <sub>↳ 문장 속 숫자(260, 121, 7점, 80점 …)는 모두 판정 엔진이 계산한 값이며, 검증기가 LLM 문장과 대조합니다.</sub>

| 단계 | 하는 일 | 왜 이렇게 했나 |
|------|---------|----------------|
| 판정 엔진 | 15분 골드×레벨 표로 라인전 판정, 데스를 1:1·갱·로밍·다이브·수적 열세로 분류, 오브젝트 싸움 득실 계산 | 판단 기준을 코드로 고정해야 같은 판에 같은 결과가 나옵니다 |
| 경계값 | "앞섰다/비슷하다"의 기준을 실제 **200판(플레이어 2,000명)** 분포로 정함 | 감으로 정한 숫자 대신 데이터로 |
| RAG | 지식 문서 12개(조각 46개)를 Voyage로 임베딩해 pgvector에 저장, 유형·과목으로 거른 뒤 뜻으로 검색 | LLM의 오래된 일반론 대신 검수한 해설을 근거로 |
| 검증기 | LLM 문장의 숫자가 엔진 값과 같은지, 칭찬·조언이 규칙을 인용했는지, 금지어("하드캐리" 등)가 없는지 검사 | LLM이 숫자를 지어내면 그 문장만 템플릿으로 바꿉니다 |

더 자세히: [docs/ai/README.md](docs/ai/README.md) (사람용 요약) · [feedback_design.md](docs/ai/feedback_design.md) (평가 기준)

---

## 기술적으로 고민한 점

| 문제 | 선택 | 결과 |
|------|------|------|
| LLM이 숫자를 지어내거나 판정을 바꿀 수 있음 | 판정은 코드, LLM은 문장만. 검증기 + 1회 재시도 + 템플릿 대체 | 평가 세트 최종 문장 오류 **0** |
| Riot 키 한도(2분 100회)로는 요청마다 통계를 계산할 수 없음 | 미리 수집해 DB 안(pg_cron)에서 집계, 화면은 읽기만 | 통계 화면이 Riot 호출 **0회** |
| 수집기를 돌릴 서버가 없음 | GitHub Actions 예약 실행 (공개 저장소라 무료), 로그에서 키·DB 주소 가림 | 매일 자동 수집, 21일 약 1.8만 판 유지 |
| 유료 API 예산이 총 $5 | 비용 장부·예산 가드·하루 상한, 녹화 재생으로 0원 반복 테스트 | 실행 전 예상 비용 확인, 한도 넘으면 자동 중단 |
| RAG가 정말 도움이 되는지 모름 | RAG 없는 기준선과 같은 판으로 비교, 사람이 채점표로 평가 | 변경마다 수치·채점으로 판단 |
| "피드백이 지표 나열뿐"이라는 사용자 지적 | 사용자 판단 틀(성장·라인전·오브젝트·교전)을 규칙으로 옮김: 데스 직전 피해, 동시간 어시스트로 갱 추론 | 조언 규칙 R1~R12, 칭찬 규칙 P1~P4 |

---

## 주요 기능

| 기능 | 내용 | 상태 |
|------|------|:----:|
| 챔피언 티어리스트 | 포지션별 티어, 승률·픽률·밴률 (최근 14일) | ✅ |
| 챔피언 상세 | 추천 룬·아이템·소환사 주문·스킬 순서, 스킨 | ✅ |
| 전적 검색 | 프로필·랭크 카드, 최근 20판 요약, 킬관여·라인전 15분 골드 | ✅ |
| 매치 상세 | 두 팀 10명 상세 표(KDA·딜·골드·CS·시야·아이템·룬), 오브젝트·밴 | ✅ |
| **AI 한 판 분석** | 라인전·교전·운영별 좋은 점/부족한 점, 결정적 장면, 요약 | ✅ |
| RAG 지식 검색 | 해석 조각을 검색해 피드백 근거로 사용 (사이트 스위치 기본 꺼짐) | ✅ |
| 배포 | Vercel + CI | 🔜 |
| 롤 재판 | 같은 판의 두 플레이어 1:1 비교 | 🔜 |

---

## 기술 스택

| 영역 | 스택 |
|------|------|
| 프론트엔드 | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| 백엔드 | Node.js, Express, TypeScript |
| DB | Supabase (PostgreSQL 17, pg_cron, pgvector) |
| AI | Claude API (`claude-opus-5-5`, 구조화 출력), Voyage AI (`voyage-4`, 1,024차원) |
| 자동화 | GitHub Actions (매일 수집) |
| 외부 데이터 | Riot API (match-v5, league-v4, account-v1), Data Dragon |

---

## 개발 방식 — AI 에이전트와 협업

```mermaid
flowchart LR
    U(["👤 사용자"]) -- 요청 --> P["📝 Plan<br/>메인 에이전트"]
    P -- 계획 문서 --> U
    U -- 승인 --> B["🔨 Build<br/>서브에이전트"]
    B --> V{"위험한 변경?<br/>DB·계약·수집·유료"}
    V -- 예 --> R["🔎 Review<br/>독립 에이전트"]
    V -- 아니오 --> S["자체 검증<br/>타입·린트·테스트"]
    R & S --> D["📄 기록<br/>spec · build · review"]
```

- 영역(`!db` → `!백엔드` → `!프론트`, `!ai`)은 **계약 문서로만** 소통합니다: [db_contract](docs/contracts/db_contract.md) · [api_contract](docs/contracts/api_contract.md)
- 리뷰 비용이 크므로 **되돌리기 어려운 변경에만** 독립 Review를 붙입니다.
- 모든 규칙은 [CLAUDE.md](CLAUDE.md)에 있습니다.

---

## 프로젝트 구조

```
Tier.GG/
├── frontend/          Next.js 화면 (src/app, src/components, src/lib)
├── backend/
│   └── src/
│       ├── api/       읽기 API, AI 피드백 서비스
│       ├── analysis/  AI 판정 엔진 · llm/ · rag/
│       ├── collector/ Riot 수집 워커
│       └── riot/      Riot API 클라이언트 (호출 한도 관리)
├── db/migrations/     마이그레이션 SQL (001~017)
├── docs/
│   ├── architecture.md  시스템 아키텍처
│   ├── contracts/       DB·API 계약
│   └── ai/              AI 설계 문서, RAG 지식 문서
└── .github/workflows/   매일 수집
```

| 영역 | 현재 상태 | 계획 / 구현 / 검토 |
|------|-----------|--------------------|
| DB | [db_overview](db/docs/db_overview.md) | [spec](db/docs/db_spec.md) · [build](db/docs/db_build.md) · [review](db/docs/db_review.md) |
| 백엔드 | [back_overview](backend/docs/back_overview.md) | [spec](backend/docs/back_spec.md) · [build](backend/docs/back_build.md) · [review](backend/docs/back_review.md) |
| 프론트 | [front_overview](frontend/docs/front_overview.md) | [spec](frontend/docs/front_spec.md) · [build](frontend/docs/front_build.md) · [review](frontend/docs/front_review.md) |
| AI | [docs/ai/README.md](docs/ai/README.md) | [spec](docs/ai/ai_spec.md) · [build](docs/ai/ai_build.md) · [review](docs/ai/ai_review.md) |

---

## 로컬 실행

<details>
<summary><b>펼쳐 보기</b></summary>

1. 저장소 루트에 `.env`를 만듭니다. 변수 목록과 설명은 [.env.example](.env.example)에 있습니다.
2. 백엔드와 프론트를 실행하고 http://localhost:3000 을 엽니다.
   ```bash
   cd backend && npm install && npm run dev
   ```
   ```bash
   cd frontend && npm install && npm run dev
   ```

**AI 분석 켜기** — 실수로 유료 호출이 나가지 않도록 기본은 꺼져 있습니다.

```
ANTHROPIC_API_KEY=...
FEEDBACK_ENABLED=true
FEEDBACK_LLM_ENABLED=true        # false면 돈이 들지 않는 템플릿 문장만
FEEDBACK_API_BUDGET_USD=0.50     # 누적 비용 상한
```

**직접 수집**

```bash
cd backend && npm run collect -- run --preset test --players-per-tier 250
```

**자동 수집 (GitHub Actions)** — [collect.yml](.github/workflows/collect.yml)이 매일 02:00 KST에 수집하고 21일 지난 게임을 정리합니다.

- Settings → Secrets and variables → Actions에 Secrets `DATABASE_URL`, `RIOT_API_KEY`, Variables `RIOT_PLATFORM_URL`, `RIOT_REGION_URL`을 등록합니다.
- 바로 돌리려면 Actions → "Collect matches" → Run workflow.
- 공개 저장소라 로그는 누구나 볼 수 있습니다. 키·DB 주소는 가리고 puuid는 앞 8자만 남깁니다.

</details>

---

## 로드맵

- [x] 통계 사이트 기반 · 전적 검색 · 매치 상세 (v0.1 ~ v0.5)
- [x] AI 한 판 분석 · 숫자 검증기 (v0.4)
- [x] RAG: pgvector, 지식 조각, 기준선 비교 (v0.6)
- [x] 매일 자동 수집 (v0.7)
- [x] 판단 규칙 확장: 라인전 골드×레벨, 데스 유형, 조언 R6~R12, 칭찬 P1~P4 (v0.8)
- [ ] 배포 (Vercel) + CI (타입 검사·린트·테스트)
- [ ] 같은 데스를 두 규칙이 다르게 해석하는 문제 정리
- [ ] 매치 빌드 탭 (아이템 구매·스킬 순서)
- [ ] 롤 재판 (같은 판 1:1 비교)

---

## 버전 기록

`v0.MINOR.PATCH` — 새 기능·눈에 띄는 화면/API 변경은 MINOR, 버그 수정·작은 조정·문서는 PATCH. **푸시할 때마다** 아래 표에 한 줄을 추가하고, 맨 위 배지의 버전도 함께 바꿉니다.

<details>
<summary><b>버전 표 펼쳐 보기</b> (현재 v0.8.1)</summary>

| 버전 | 날짜 | 내용 | 커밋 |
|------|------|------|------|
| v0.8.1 | 2027-01-01 | README를 한눈에 보기 좋게 재구성(요약 표·화면 캡처 5장·아키텍처·AI 흐름·개발 방식 그림, 다른 플레이어 닉네임 블러), 시스템 아키텍처 문서 `docs/architecture.md` 추가 | (이번) |
| **v0.8.0** | 2026-11-24 | **AI 판단 규칙 확장**: 사용자 판단 틀(성장·라인전·오브젝트·교전)로 라인전 판정(골드×레벨), 데스 유형·라인 밖 관여·포탑 방패, 조언 R6~R12, 칭찬 규칙 P1~P4(딜 캐리·1:1 킬·후반 영향력·오브젝트 싸움), 오브젝트 싸움 내 기여(확정 값), 판단 틀 빠짐 막기, 채점 반영 문구 | `784727f` |
| **v0.7.0** | 2026-11-15 | **게임 자동 수집**: GitHub Actions 매일 02:00 KST 수집·정리(05:00 DB 집계와 연결). RAG3 R4를 "내 기준"으로(팀원 첫 데스 제거), 시각 표기 통일, RAG3 5판 실제 실행·채점표 | `e25932e` |
| v0.6.3 | 2026-11-11 | RAG3(Q3): 데이터로 뒷받침되는 조언만 — 조언 규칙 R1~R5(반영 비율·득실 점수·첫 데스 해석·단독 데스), 분:초 시간 표기, 지식 조각 34개로 재작성(유료 실행 전) | `b89a98f` |
| v0.6.2 | 2026-11-11 | RAG2 채점표 사용자 채점 기록(세나 판: 분:초 표기, 근거 없는 조언 지적), 버전 이름 RAG1·RAG2로 정리 | `ea3e8e2` |
| v0.6.1 | 2026-11-10 | AI 조언 구체화(Q2): 엔진 장면 정보(오브젝트별 60초 시야·싸움 득실·데스 시각·지역, 점수 불변), 기준 시간 표기, "낀"·일반론 조언 금지, 지식 조각 81개 재작성·재적재, 화면 모양 채점표 | `ec9263b` |
| **v0.6.0** | 2026-11-04 | **RAG**: 해석 조각 81개 작성·적재, 유형·과목 필터 + 뜻 검색, LLM에 근거로 전달, 기준선 비교(같은 5판, 최종 오류 0) | `967c9f4` |
| v0.5.4 | 2026-11-04 | RAG 3단계: Supabase pgvector, 조각 테이블 `rag_chunk`(1,024차원)·검색 함수 `search_rag_chunks`, DB 계약 v9 | `6a23a78` |
| v0.5.3 | 2026-11-04 | AI 문장 품질: 역전 장면 표현, 숫자 단위 검사, 좋은 점/부족한 점 칸 방향 검사, 기준선 5판 재생성(최종 오류 0) | `855e8f4` |
| v0.5.2 | 2026-11-04 | Riot 개인 키 전환, 옛 데이터 삭제 후 전체 재수집(표본 1,500명, 6,800판, 10/20~11/03) 기록 | `3721553` |
| v0.5.1 | 2026-11-04 | 커밋 작성자 이메일을 GitHub 계정으로 정정(10/12 이후 48개 커밋 재작성), 문서의 커밋 해시 갱신 | `39a8629` |
| **v0.5.0** | 2026-11-03 | **매치 상세 기록**: 펼친 매치에 "상세 기록 · AI 분석" 탭, 두 팀 10명 상세 표(KDA·딜·골드·CS·시야·아이템·룬)와 팀 요약(오브젝트·밴) | `3f8cbe5` |
| v0.4.1 | 2026-11-03 | GitHub README 작성, 버전 기록·규칙 도입 | `fe13788` |
| **v0.4.0** | 2026-11-03 | **AI 게임 분석**: 판정 엔진, Claude 문장 생성·숫자 검증, 분석 API, 매치 펼침 화면 | `42f1981` |
| v0.3.0 | 2026-10-30 | 전적 검색 요약 카드, 킬관여, 라인전 15분 골드, 자유랭크 카드, 프로필 헤더(갱신하기) | `4b87c48` |
| v0.2.0 | 2026-10-27 | 전적 검색 API·화면, 매치 행(아이템·룬·참가자 딜량), 티어 엠블럼 | `1690173` |
| v0.1.0 | 2026-10-17 | DB 스키마·매일 집계, Riot 수집기·읽기 API, 챔피언 티어리스트·상세 페이지 | `f13595b` |
| v0.0.x | 2025 | 초기 시도 (Airflow 인프라, 챔피언 목록·상세 UI 시제품) | `6836c41`~`0234719` |

</details>

<details>
<summary><b>주요 변경 펼쳐 보기</b> (MINOR 버전)</summary>

**v0.8.0 · AI 판단 규칙 확장 (2026-11-17 ~ 11-24)**
- 사용자 판단 틀을 뼈대로 규칙 확장: 라인전 판정을 골드×레벨 표로 바꾸고, 골드 차 원인(CS·킬 현상금·방패), 데스 유형(1:1·갱·로밍·다이브·수적 열세, 죽기 직전 받은/준 피해), 라인 밖 관여를 타임라인에서 계산
- 조언 R6~R12와 칭찬 P1~P4: 코드가 조건을 판정하고 LLM은 문장만. 칭찬은 확정 데이터만(1분 단위 추정 값 제외). 경계값은 최근 200판 분포로
- 판단 틀 항목이 칸 수 때문에 빠지지 않게 빈 칸 채우기·합치기(응답 칸 수는 계약 그대로), 채점 메모 반영(킬 관여·득실 점수·딜 문장·제어 와드 문구)
- 실제 확인: 사용자 계정 최근 판(아리·사일러스·오공)으로 Q4~Q7 실행, 최종 오류 0

**v0.7.0 · 게임 자동 수집 (2026-11-15)**
- DB의 pg_cron은 SQL만 실행해 Riot 수집기를 돌릴 수 없어서, GitHub Actions 예약 실행(매일 02:00 KST)으로 수집 → 05:00 DB 집계가 이어서 반영
- Secrets(`DATABASE_URL`, `RIOT_API_KEY`)·Variables 사용, 입력은 환경 변수로만, 로그는 키·DB 주소 가림, 실패 시 GitHub 메일 알림

**v0.6.0 · RAG (2026-11-04)**
- 지식 조각(`docs/ai/knowledge/`, 숫자 금지) → Voyage `voyage-4` 임베딩 → Supabase `rag_chunk`(DB 계약 v9)
- 검색: 유형·포지션·영역·과목·좋음/부족으로 거른 뒤 뜻 순위, 과목당 2개·판당 8개. 숫자는 여전히 엔진 facts에서만
- 같은 5판 비교: 1차 통과 52→51/54, 최종 오류 0 유지, 비용 +27%
- 사이트 연결은 `FEEDBACK_RAG_ENABLED` 스위치(기본 꺼짐)

**v0.5.0 · 매치 상세 기록 (2026-11-03)**
- 전적 검색 응답(계약 2-5)에 참가자 상세 19개 항목과 팀 요약 추가. Riot 추가 호출 없음
- 펼친 매치에 탭(상세 기록 / AI 분석), 본인 줄 강조, 1280px 한 줄 표 · 360px 접힌 줄(가로 스크롤 없음)

**v0.4.0 · AI 게임 분석 (2026-11-01 ~ 11-03)**
- 피드백 설계: 라인전(상대 라이너 대비)·교전(오브젝트 앞뒤 40초)·운영(그 밖), 유형 10개(탱/딜 × 포지션, 유틸 서폿), 과목별 반영 비율, A~E 등급을 실제 200판 분포로 설정
- 판정 엔진(`backend/src/analysis`): LLM·DB 없이 한 판을 계산
- LLM 단계: Claude Opus 5.5, 구조화 출력, 검증기, 비용 장부·예산 가드, 녹화 재생(0원 반복). 기준선 5판 54문장 1차 통과 94.4%, 최종 오류 0
- 분석 API `POST /api/v1/matches/:matchId/feedback`: 스위치 기본 꺼짐, 하루 20회, 예산 예약, 메모리 캐시

**v0.2.0 · 전적 검색 (2026-10-27)**
- Riot API 실시간 조회(저장 없음, 60초 캐시), API 전용 호출 한도

**v0.1.0 · 통계 사이트 기반 (2026-10-14 ~ 10-17)**
- Supabase 스키마(원본 21일 보관, 14일 창 집계, pg_cron 매일 집계), 포지션별 티어리스트·추천 빌드 API와 화면

</details>

---

<sub>Tier.GG는 Riot Games의 보증을 받지 않았으며 Riot Games 또는 리그 오브 레전드 제작·관리에 관여한 사람들의 견해를 반영하지 않습니다. League of Legends 및 Riot Games는 Riot Games, Inc.의 상표 또는 등록 상표입니다.</sub>
