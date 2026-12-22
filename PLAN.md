# meta-prompt-skill 설계 합의안

## 2026-09-05 확장: Agent Team Composer

meta-prompt를 역할별 프롬프트 컴파일러로 재사용하는 팀 구성 스킬을 추가했다.
서비스·모델·역할을 구분하고 현재 실행 환경에 맞는 최소 팀, 작업 의존성, 결과 인계와 검증을 정의한다.
상세 기획은 [agent-team-design.md](docs/agent-team-design.md),
구현은 [skills/agent-team-composer/SKILL.md](skills/agent-team-composer/SKILL.md),
검증 범위는 [agent-team-validation.md](docs/agent-team-validation.md)를 참고한다.

2026-07-22 grill 세션에서 합의된 설계. 구현의 기준 문서.

## 목적

타깃 모델을 파악하고, 모델별 프롬프트 가이드북(문법 카드)에 맞춰 사용자의 요청을
최적화된 프롬프트로 변환하는 스킬. 텍스트 LLM과 미디어 생성 모델을 처음부터 모두
커버하는 범용 체계.

동작 흐름: ①모델 감지 → ②가이드북 조회 → ③요청 변환 → ④필요시 컨텍스트 보강 → ⑤전달/실행

핵심 제약: 가이드북의 **최신성 유지**와 **토큰 사용 최소화**의 양립.

## 결정 사항

| 분기 | 결정 |
|---|---|
| 폼 팩터 | Claude Code 스킬 먼저. 가이드북 데이터는 스킬 본체와 분리해 나중에 MCP(Context7식)가 그대로 서빙 가능한 구조로 |
| 가이드북 형식 | 모델별 디렉토리 + 주제별 YAML 문법 카드 (semantic-os 형식 차용, 데이터는 무관) |
| 카드 소유권 | 이 레포에 완전 독립 저장. semantic-os와 연결 없음 |
| 갱신 | 카드·레지스트리에 source_url·last_verified 메타데이터. 사용 시 30일 초과면 경고만, 갱신은 `/meta-prompt refresh <model>`로 명시 실행 (WebFetch → 변경 카드만 수정) |
| 모델 감지 | ⓪ 환경 자체 감지(현재 세션 모델, 연결된 MCP 도구) → ① 사용자 명시 → ② 맥락 추론(추론 시 반드시 명시) → ③ 레지스트리 목록에서 질문 |
| 컨텍스트 보강 | 모델 index.yaml이 required/optional 슬롯 정의. 필수 슬롯 누락분만 묶어 1라운드 질문, optional은 기본값 + 가정 명시 |
| 실행 | 변환된 프롬프트 전달이 기본. 세션에 실행 경로(Higgsfield MCP, codex 등)가 있으면 비용 명시 후 확인받고 실행 |
| v1 커버리지 | GPT-5.x, Claude, Gemini, GLM + Seedance 2.0, Higgsfield (기존 seedance-prompt 스킬은 카드 작성 참고자료로만) |
| 호출 | `/meta-prompt`, 자연어 자동 트리거 병행. 서브커맨드: `refresh <model>`, `add <model>` |

## 세부 설계

- **토큰 절약(3단 점진 로딩)**: `registry.yaml`(전 모델 목록+갱신일, 극소, 항상 로드)
  → 모델별 `index.yaml`(카드 목록+용도 설명+슬롯 정의) → 해당 요청에 필요한 카드만 선별 로드.
- **산출 언어**: index.yaml이 모델별로 정의. 미디어 모델은 영어 프롬프트 + 한국어 해설,
  LLM 프롬프트는 타깃 용도의 언어를 따름.
- **카드 제작 절차**: 모델별 `sources.yaml`에 공식 가이드 URL 목록 → WebFetch로 수집 →
  카드 증류 → 사용자 검토 후 확정. `add <model>`도 같은 절차.

## 디렉토리 구조

```
meta-prompt-skill/                 # 레포 루트 = 스킬 디렉토리 (통째로 심링크)
  SKILL.md                         # ~/.claude/skills/ 및 ~/.gemini/config/skills/ 로 심링크
  PLAN.md
  guidebooks/
    registry.yaml                  # 모델 목록+별칭+갱신일 (항상 로드, 극소)
    <model-id>/
      sources.yaml                 # 공식 가이드 URL 목록 (refresh의 입력)
      index.yaml                   # 카드 목록+when+슬롯 정의 (변환 시 로드)
      cards/*.yaml                 # 주제별 문법 카드 (선별 로드)
```

## 실행 순서

1. ✅ 스킬 골격 + 레지스트리/카드 스키마 확정
2. ✅ GPT-5.x 카드 1세트로 파이프라인 끝까지 검증
3. ✅ 나머지 4개 모델 확장 (Claude, Gemini, Seedance 2.0, Higgsfield)

주의: v1 카드는 모델 지식 기반 초안(`verification: knowledge-based`)으로 작성됨.
첫 `/meta-prompt refresh <model>` 실행이 공식 가이드 대조 검증을 수행한다.

## v1.1 개선 (2026-07-22, 생태계 비교분석 반영)

유사 스킬(prompt-optimizer, prompt-architect, getsentry prompt-optimizer 등) 조사 결과
모델별 가이드북·신선도 파이프라인·미디어 커버는 유일했고, 아래 3가지를 역수입:

1. **범용 폴백** — `guidebooks/_generic/` (CO-STAR/RTF/RISEN). 레지스트리 미등록 모델
   요청 시 즉시 변환 후 `add` 권고. registry에 `fallback: _generic` 필드 추가.
2. **변환 전 진단** — 원 요청을 명확성·구체성·맥락 3차원으로 진단하고 낮은 차원을
   변환에서 보강, 산출물에 진단 표기. (prompt-architect의 5차원 채점에서 착안, 3으로 압축)
3. **`/meta-prompt eval`** — 원본 vs 변환본을 동일 조건 실행해 A/B 비교. 변환본이
   우세하지 않으면 정직 보고 + 해당 카드 개선점 기록(가이드북 피드백 루프).
   (getsentry의 eval-first 접근에서 착안)

보류: 훅 기반 auto 모드(철학 상이 — 모델별 변환이 아닌 전 프롬프트 정제),
마켓플레이스 등재(외부 공개는 별도 결정).

## 2026-08-17 모델 갱신

- OpenAI 패밀리를 GPT-5.6 Sol/Terra/Luna 기준으로 갱신하고, 간결한 결과 중심 프롬프트·승인 경계·reasoning effort/pro mode 규칙을 공식 문서로 재검증.
- Claude Fable 5 전용 카드를 추가하고, always-on adaptive thinking·effort·장시간 실행·refusal 처리·숨은 추론 비노출 규칙을 반영.
- Z.ai GLM-5.3 가이드북을 추가. Coding Plan 제공과 일반 API 미출시 상태를 분리하고, agentic engineering·검증·thinking/도구 규칙을 등록.

## 2026-09-03 모델 갱신 (v1.2)

8월 중순 이후 릴리스를 반영하고, 커버리지를 8종 → 12종으로 넓혔다.

**기존 가이드북 갱신**

- **Claude**: Fable 5.1(2026-09-01) 반영. `fable-5-runtime`을 5.1 기준으로 다시 쓰고(effort에 `max` 추가,
  forced tool use 미지원, thinking 블록의 대화 바인딩, turn-scoped system message·per-message effort·
  `display: updates` 베타, cache read 0.025배), 5.1에서 달라진 기본 동작의 증상→처방 대응표를
  `fable-5-1-behaviors` 카드로 신설했다.
- **Gemini**: `gemini-3-runtime` 카드 신설. 3.8 Flash(2026-09-02)를 기본으로 두고 `thinking_level` 체계와
  temperature 1.0 고정·top_p/top_k/candidate_count 폐기를 명시했다. 기존 `iteration-parameters` 카드가
  권고하던 "결정적 작업은 temperature 0" 지침은 2.x 시대 규칙이라 3.x 기준으로 교체했다.
- **GLM**: GLM-5.3 일반 API가 출시돼 "coming soon" 상태 표기를 걷어내고, GLM-5.3-Flash(2026-08-26, MIT
  오픈웨이트, 320B/활성 18B)를 라인업에 추가했다. `reasoning_effort` low/high/max(기본 max)와
  temperature 1.0을 공식 문서로 확정했다.
- **Codex**: GPT-5.4/5.4-mini 은퇴(2026-08-31)와 Terra/Luna 대체, 신뢰되지 않은 프로젝트의 AGENTS.md
  미주입(v0.150.0), 태스크 @ 멘션을 반영.
- **Seedance**: 2.5(2026-07-31)로 갱신. 30초 원테이크·다회 연장, 영상과 동시 생성되는 오디오,
  참조 50개(이미지 30/영상 10/오디오 10), 클레이 렌더·모션·조명 참조, 타임스탬프 편집.
- **나노바나나**: video-to-image, 이미지 검색 그라운딩, 3.1 Flash의 thinking level, 모델별 참조 상한.
- **Higgsfield**: 현재 탑재 모델 라인업과 Genjutsu 편집 경로(legacy motion_control 대체)로 라우팅 갱신.
- **GPT-5.x**: 2026-09-03 재확인 결과 GPT-5.6(Sol/Terra/Luna)이 여전히 최신 — 검증일만 갱신.

**신규 가이드북 4종** (사용자 선택으로 범위 확정)

| ID | 근거 |
|---|---|
| `alibaba-qwen` | Qwen3.8-Max(2.4T MoE, 1M) / Flash. Model Studio·QwenCloud 공식 문서 대조 |
| `xai-grok` | Grok 4.6(500K). docs.x.ai 기준 — xAI는 별도 프롬프팅 가이드 미발행 |
| `deepseek` | V4-Pro / V4-Flash. thinking·non-thinking 이중 모드, 레거시 ID 은퇴 |
| `moonshot-kimi` | Kimi K3(2.8T 오픈웨이트, 1M). 상시 thinking, reasoning_effort 기본 max |

**메타데이터 규약 추가**: `verification: partial` — 스펙·라인업은 공식 대조했지만 프롬프트 문법 카드는
지식 기반 초안인 상태(현재 Seedance, Higgsfield). SKILL.md의 신선도 표기 규칙에 반영했다.

## 2026-11-09 모델 갱신

10월 말 이후 릴리스 가운데 등록된 가이드북에 해당하는 것만 반영했다.

- **Claude**: Fable 5.2(2026-11-09) 반영. `fable-5-runtime`을 5.2 기준으로 다시 썼다 — 모델 ID
  `claude-fable-5-2`/`claude-mythos-5-2`, 가격 인하($8/$40), 모든 계정에 적용되는 prefix check,
  5.2 전용 thinking 블록, `computer_toolset_20260801` 전환, advisor 짝, 허용 fallback 대상(Opus 4.8·Opus 5).
  5.2에서 달라진 동작의 증상→처방은 `fable-5-2-behaviors` 카드로 신설했다(중도 종료, 승인 규칙,
  코드 소유권 문장, 진행 업데이트, 서브에이전트, 누적된 주의 지시, 보고문). 버전 없는 Fable은 5.2로
  해석하고, `fable-5-1-behaviors`는 5.1을 명시한 요청용으로 남겼다.
- **GPT Image**: 2.6 Flare/Sunburst(2026-11-04) 반영. `complexity`, SVG·루프 GIF 출력, markup 편집,
  이전 출발점(2/2.5 Flare → 2.6 Flare, 2.5 Sunburst → 2.6 Sunburst)을 추가했다.
- **Higgsfield**: GPT Image 2.6, Gemini Omni Flash 1.2, Kling 4.0/4.0 Flash를 라우팅 카드에 추가하고,
  연결마다 다른 MCP 도구 이름(models_explore 등)을 고정 사실로 적지 않도록 고쳤다.
- **GPT-6**: 접근 제한 모델 `gpt-6-cyber`·`gpt-6-rosalind`를 별칭으로 등록하고 자동 라우팅 금지 규칙만 추가했다.

검증 범위: 위 항목만 공식 문서와 대조했다. Claude 5.5 카드·공통 카드, GPT Image의 내장 imagegen 규칙,
Higgsfield의 기존 라인업은 이전 검증일을 유지한다. 이미지·영상 생성 품질 A/B와 Fable 5.2 대상
`/meta-prompt eval`은 실행하지 않았다.

## 2026-11-16 모델 갱신

Gemini·Claude·Codex의 신모델을 공식 문서로 확인했다.

- **Gemini**: 4 Carbon(2026-11-10 GA)과 4 Hydrogen(2026-11-12 GA) 반영. `gemini-3-runtime`을 Gemini 4
  세 모델 기준으로 다시 썼다 — 모델 선택 기준, 모델별 `thinking_level`(Hydrogen은 기본 high에 `xhigh` 추가,
  Carbon·Argon은 기본 medium), 샘플링·explicit caching 제거가 Gemini 4 공통이라는 점, 툴 선언, thought
  signature 보존, Carbon 계획 + Hydrogen 실행 조합, 2.5 Pro·Flash의 12/01 라우팅. 공식 권장 출발점이
  바뀌어 `model_variant` 기본값을 `gemini-4-argon`에서 `gemini-4-hydrogen`으로 옮겼다. 문서 주소는
  `aistudio.google.com/docs`로 이동했다.
- **Claude**: Fable 5.2 이후 신규 모델 없음. 모델 개요의 현행 4종이 카드와 일치해 변경하지 않았다.
- **Codex**: 권장 모델 4종(Astra·6.1 Sol·6.1 Terra·Luna) 그대로, 신규 모델 없음. 카드는 변경하지 않았다.

검증 범위: Gemini는 런타임·파라미터 카드만 대조했고 구조·구조화 출력·롱 컨텍스트 카드는 이전 검증을
유지한다. Carbon의 프롬프팅 지침은 외부 개발자 가이드에만 있어 확인하지 못했다. Codex 체인지로그의
10/14~10/26 구간은 읽지 못했다. Gemini 4 대상 `/meta-prompt eval`은 실행하지 않았다.

## 2026-11-21 모델 갱신

11/16(Gemini) 브랜치를 main에 합친 뒤, 등록된 16개 가이드북 전체에서 마지막 확인 이후의 신모델을 공식 문서로 확인했다.
조사는 제공사별 서브에이전트가 했고, GPT-6.2(11/17)·Gemini 4 Neon(11/18)·Seedream 5.5(11/09)의 ID와 날짜, Qwen4-Max·GLM-5.3-FlashX·FLUX 3 Image Klein·
Ideogram 4.6의 존재는 공식 원문에서 다시 확인했다. 나머지 날짜·세부는 서브에이전트가 연 근거(`sources.yaml`)에 따른다.

- **GPT-6**: GPT-6.2 Astra·Sol(`gpt-6.2-astra`/`gpt-6.2-sol`, 2026-11-17) 반영. 툴 호출은 Responses 필수, `reasoning.effort: none` 거부,
  top-level `instructions`가 `input` 뒤에 붙는 변경, prefix 편집 시 추론 항목 제거, Flex 미지원. 버전 없는 GPT/Sol/Astra는
  6.2로 해석하도록 `model_variant` 기본값을 `gpt-6.2-sol`로 옮겼다. 6.2의 effort 지원 값 목록은 문서에 없어 미확인.
- **Codex**: 권장 모델에 GPT-6.2 Sol(기본)·Astra(여러 패키지 변경) 추가. CLI 최소 버전은 미확인.
- **Gemini**: 4 Neon(`gemini-4-neon`, 2026-11-18 GA) 추가 — thinking low~xhigh(기본 high), explicit caching 미지원. 샘플링 처리는 미확인.
- **Qwen**: Qwen4-Max(`qwen4-max`, 2026-11-16) 추가, 기본 모델을 qwen4-max·reasoning_effort high로 옮겼다. qwen3.8-max는
  09/05부터 0902 스냅샷으로 전환. 리전 범위는 문서끼리 상충.
- **GLM**: GLM-5.3-FlashX·FlashX-Legal 추가(출시일 미기재). 5.3 계열은 thinking을 끌 수 없다는 점을 카드에 반영.
- **DeepSeek**: deepseek-flash의 V4.1-Flash-1017 스냅샷(10/17)과 11/13 웹 검색·URL 읽기 도구 반영. 신규 ID 없음.
- **Kimi**: 신모델 없음. K2.x 은퇴 일정과 캐시 TTL 옵션 추가, K3.1 웨이트 공개 상태는 확인 불가로 정정.
- **FLUX**: FLUX 3 Image Klein(10/15, 5.6B 오픈웨이트) 추가, 10/22 크기 옵션(width/height·match_input)과 바운딩 박스 형식 보강.
  Klein 요청 형식은 릴리스 노트와 API 레퍼런스가 달라 레퍼런스를 우선하고 실행 전 확인하도록 했다.
- **Ideogram**: 4.6(`ideogram-4-6`) generate·precise-edit 엔드포인트 추가 — size `auto_2k`/`auto_4k`, 정확한 크기 4096×4096 이하,
  precise-edit quality 4단계와 출력 상한 16.8MP. 출시일과 공식 공지는 찾지 못해 확인 불가로 남겼다.
- **Seedream**: 5.5(`dola-seedream-5-5-261028`, 11/09) 추가 — RGBA 출력, 최대 99 레이어 분해, 다회 편집 일관성. 5.5 Pro는 미출시.
- **Seedance**: 2.5 Flash 추가(Higgsfield 공지·카탈로그 기준, 공급자 ID·출시일 확인 불가)와 BytePlus 2.5 가이드의 참조 상한·편집·연장 규칙.
- **Higgsfield**: 카탈로그 목록 조회(읽기 전용)와 changelog로 Seedance 2.5 Flash, Kling Image 4.0, Intone, Cinema Studio 4.0,
  Genjutsu Lite 등 추가. 카탈로그에 없는 Sora 2는 라인업에서 뺐다(단종 여부 미확인).
- **변경 없음**: Claude(Fable 5.2 이후 신규 없음), GPT Image(2.6 그대로), Grok(4.7 그대로), 나노바나나(신규 없음).

검증 범위: 위 항목과 관련 카드만 대조했고, registry의 `last_verified`는 전체 카드를 재확인한 가이드북이 없어 유지했다.
각 가이드북의 확인 불가 소스는 `sources.yaml`에 적었다. 가이드북 범위 밖 신모델(GPT-Live, Genie 4, FLUX 3 Video,
Recraft V4.1 등)은 등록하지 않았다. 생성 품질 A/B와 신모델 대상 `/meta-prompt eval`은 실행하지 않았다.

## 2026-11-28 모델 갱신

등록된 16개 가이드북 전체에서 11/21 이후 신모델을 공식 문서로 확인했다. 제공사별 읽기 전용 서브에이전트 6개가 조사했고,
반영한 두 항목(Qwen 프리뷰 은퇴, MAGI-2)과 Ideogram 4.6 quality 값은 원문 인용으로 다시 확인했다.

- **Qwen**: `qwen4-max-preview` 2026-11-25 은퇴 반영 — 기존 ID는 `qwen4-max`로 자동 라우팅, 표준 요금, 미리보기 할인 종료.
  별칭은 그대로 두고 카드에 "preview ID를 지정해도 qwen4-max가 응답한다"를 적었다.
- **Higgsfield**: MAGI-2(`magi_2`, Sand AI 영상, changelog 11월 최상단·일자 미표시) 추가. 카탈로그 get 기준 4~30초·1080p 고정·
  화면비 6종·오디오 기본 켜짐, 첫 프레임은 참조 미디어와 함께 쓸 수 없음, 참조 이미지 10·영상 5·오디오 5. 별칭은 다른 Higgsfield 전용 모델과 같이 추가하지 않았다.
- **변경 없음**(연 근거의 최신 항목): GPT·GPT Image(OpenAI changelog 11/24 — chat-latest 갱신·헬스케어 구성만), Codex(CLI 0.172.0, 11/24),
  Claude(release notes 11/23 — Opus 4.5 은퇴 공지만), Gemini·나노바나나(changelog 11/19), Grok(grok-build-0.1이 목록에서 빠짐),
  DeepSeek(updates 11/13), GLM(release notes 08/26), Kimi(모델 목록), FLUX(release notes 10/22), Seedream(5.5 Pro 미출시). 주요 changelog의 최신 항목은 원문 인용으로 다시 확인했다.
- **신모델 공지 확인 못함**: Ideogram(뉴스 페이지는 4.0 한 건, API 개요에 changelog 없음), Seedance(2.5 가이드 일부만, 모델 목록 본문 미확인).
- **미반영·보류**: Model Studio 목록의 `kimi-k3.1-pro-prime`(11/19)은 Kimi 공식 목록에 없어 보류. Higgsfield changelog의 Editing Room,
  Property Studio, Short Drama 등은 도구라 라인업에 넣지 않았다. Ideogram 4.6 quality는 API 페이지에 very_low와 기본 medium만 있어
  기존 메모가 맞았다(네 단계 목록은 Higgsfield UI 표기).
- **다음 refresh 후보(신모델 아님)**: DeepSeek `safety_check` 파라미터와 thinking 모드 tool_choice 제약, Grok 4.5 xhigh→high 처리와
  grok-4.3 1M 컨텍스트 표기, Higgsfield 카드의 models_explore `recommend`·get_workflow_instructions 표기(현재 연결에 없음),
  GPT latest-model의 캐시 TTL 교체 규칙, Gemini 11/19 tool retrieval.

검증 범위: 위 두 항목과 관련 카드만 고쳤고 `last_verified`는 유지했다. registry 주석에 11/28 확인 결과를 적었다. 범위 밖 신모델
(gpt-live-1.1, Genie 4, qwen-audio-3.1-live, decision-model, Model Studio의 Xing4.1-Preview 등)은 등록하지 않았다. 생성 품질 A/B와 `/meta-prompt eval`은 실행하지 않았다.

## 2026-12-10 모델 갱신

등록된 16개 가이드북 전체에서 11/28 이후 신모델을 공식 문서로 확인했다. 제공사별 읽기 전용 서브에이전트 6개가 조사했고,
카드·registry를 바꾼 항목의 공식 근거는 메인 세션에서 원문(md·HTML·구조화 데이터)을 직접 받아 다시 확인했다. Higgsfield 카탈로그 값은 연결 MCP list 응답 그대로이고, "변경 없음" 판정은 서브에이전트 요약 기준이다.

- **GLM-5.4**(`glm-5.4`): 공식 모델 페이지·가격표 원문 기준 최신 플래그십(첫 Loop Transformer, 1M·128K, 입력 $1.4·출력 $4.4로 5.3과 같음,
  Coding Plan 전원 제공). 권장 설정(temperature 1, top_p 0.95, reasoning_effort max, thinking enabled만)과 marathon thinking 한계를 카드에 넣고 기본 변형을 glm-5.4로 바꿨다.
  Z.ai 릴리스 노트에는 아직 항목이 없어 공식 출시일은 확인 못했다(Higgsfield 12/02, Model Studio 12/04). 오픈웨이트 여부도 확인 못함.
- **FLUX 3.1 Image**(`POST /v1/flux-3.1-image`, 12/03 GA): mode·크기·참조 10장(mask 시 9)·mask·`bounding_boxes` 필드(0~1, `[y_min,x_min,y_max,x_max]`)·grounding off/auto/force를
  FLUX 3 Image와 구분해 편집·런타임 카드에 추가. 마스크 색 규칙(흰색 변경·검은색 고정·회색 혼합)은 편집 가이드 원문으로 확인했고, API 레퍼런스는 열지 않았다. 작성 카드(prompt-composition)에는 3.1 전용 지침을 넣지 않았다.
- **Nano Banana 3**(`gemini-nano-banana-3`, 12/08 GA, 유료 전용): 1K~8K, 투명·레이어 분해·객체 분할·업샘플링·레이어 SVG·하드 마스크 편집, 참조 표(오브젝트 10·캐릭터 4).
  공식 가이드가 새 프로젝트에 3을 쓰라고 안내해 기본 변형을 3으로 바꾸고, 무료 경로·기존 작업은 2.1(종료 공지 없음)로 안내했다.
- **Qwen4-35B-A3B**(`qwen4-35b-a3b`, 12/04 오픈소스): 출시 목록 원문만 확인(35B/활성 약 3B, 1M). thinking 설정·가격·웨이트 배포처는 미확인이라 qwen4-max 규칙을 옮기지 말라고 적었다.
- **Gemini 4 Argon 은퇴**(12/01 공지): 12/15부터 `gemini-4-carbon`으로 자동 라우팅·Carbon 요금. 런타임 카드·index 기본 안내에 반영하고 Carbon 도입가 종료(11/30)를 표기했다.
- **Higgsfield**: changelog 구조화 데이터로 MAGI-2(11/24) 위 10개 항목 확인, 카탈로그 list를 11/28 저장본과 기계 대조. FLUX 3.1 Image·Nano Banana 3·Happy Wan/Prime(영상, 2~45초; Model Studio happywan과 같은 모델이라는 것은 추정)을
  라우팅 카드에 추가하고 Seedream 5.5 4K를 반영했다. cameo·Property Studio Lite는 도구로 기록만 했다.
- **변경 없음**(서브에이전트 WebFetch 요약 기준 — 원문 직접 대조 아님): GPT·GPT Image(changelog 12/06까지 SDK·관리 기능만), Codex(CLI 0.175.0까지, 12/02 선택기에서 GPT-5.6 Sol·Terra 제거),
  Claude(release notes 12/09까지, 11/30 Sonnet 4.5 은퇴), Grok(docs.grok.com 이동, 12월 항목 없음), DeepSeek(최신 11/13 그대로), Kimi(3종 그대로).
- **신모델 공지 확인 못함·보류**: Ideogram(API 개요는 4.5·4.0만 표기, 뉴스 403), Seedream(5.5 Pro 미출시), Seedance(공식 신모델 없음, 3.0 출시설은 제3자 보도라 미반영, ModelArk 모델 표 미확인),
  `kimi-k3.1-pro-prime`(여전히 Kimi 공식 목록에 없음).
- **범위 밖**(등록 안 함): FLUX 3.1 Video, gemini-4-live·live-translate, Seed Audio 1.5, MiniMax-M4, Step 5, qwen-audio-3.1-understanding, Kling V4 이미지(Model Studio).

검증 범위: 위 항목과 관련 카드만 고쳤고 registry `last_verified`는 유지했다(전체 카드를 재확인한 가이드북 없음). 수정한 카드의 `last_verified`만 12/10으로 올렸다.
11/28의 "다음 refresh 후보"(DeepSeek safety_check, Grok xhigh 처리 등)는 이번 요청 범위가 아니라 다루지 않았다. 생성 품질 A/B와 `/meta-prompt eval`은 실행하지 않았다.

## 2026-12-22 모델 갱신

12/10 이후 공개된 모델을 공식 changelog·모델 페이지로 확인했다(서브에이전트 WebFetch, 핵심 사실은 원문 인용으로 대조).

- **Claude**: Opus 5.6·Sonnet 5.6(2026-12-21) 반영. `claude-5-6-runtime` 카드를 신설했다 — 공식 권장 출발 모델이
  Opus 5.6으로 바뀌어 기본값을 `claude-opus-5-6`으로 옮겼다. 두 모델 모두 기본 effort medium(Sonnet은 5.5의 high에서 하향),
  Sonnet 5.6은 thinking을 끌 수 없음, append-only 대화, schema_enforcement_failed, 두 프롬프팅 가이드의 증상→처방을 담았다.
  버전 없는 Opus/Sonnet은 5.6으로 해석하고 명시한 5.5는 유지한다.
- **GPT**: GPT-6.3 Astra(12/11) — 한도·effort 값·가격, 6.2 Astra 이전(Pro·Ultrafast 미지원), persistent reasoning(beta),
  오디오 입력·video_read 툴. gpt-6.2-cyber(12/21)는 제한 접근 별칭으로만 등록. 공식 페이지의 '모르면 6.3 Astra' 권장에 따라
  기본값을 `gpt-6.3-astra`로 옮겼다(사용자 결정). 단가가 Sol의 4배라 비용이 중요하면 `gpt-6.2-sol`을 제안하도록 남겼다.
- **Codex**: CLI 0.178.0(12/15)부터 미설정 계정의 새 대화가 GPT-6.3 Astra로 시작. 선택 기준(어려운 작업 6.3 Astra, 일상 6.2 Sol),
  기본 컨텍스트(272K/500K, 최대 872K), Persistent mode, 12/23 GPT-5.6 자동 전환을 추가.
- **Gemini**: Gemini Helium(12/18 GA) — latest-model의 권장 출발 모델이자 Hydrogen 후속이라 기본값을 `gemini-helium`으로 옮겼다.
  Gemini 4 계열 중 유일하게 minimal 지원, 이전 시 영상·PDF 기본 처리 변경, Neon 계획 + Helium 실행 조합, 2027-01-12 캐시 쓰기 단가.
- **DeepSeek**: V4.1-Flash-1214(12/14, ID `deepseek-flash` 유지)와 thinking·샘플링 파라미터 제약.
- **Higgsfield·Seedance**: FLUX 3.1 Video, Kling 4.5 Preview, Muse Video/Image 2, Seedance 2.6/2.6 Flash를 라우팅 카드에 추가.
  Seedance 2.6은 Higgsfield 공지만 근거라 기본 버전은 2.5로 둔다.

변경 없음: Grok(12월 신모델 없음), GLM(공식 노트 최신 08/26), Kimi(신규 없음, K2.x 12월 말 은퇴는 기존 카드에 있음),
Qwen(12/10 Ling-3.2-Air 등 파트너 모델만, Qwen 신모델 없음), GPT Image, FLUX 이미지, Nano Banana, Seedream(12/14 Seed3D 3.0만).
확인 못함: Ideogram 뉴스(403), BytePlus Seedance 2.6 본문(렌더링 안 됨), Claude 5.6 migration guide 후반부(요약만),
GPT-6.3 Astra의 API 기본 effort(문서 미기재), Codex best-practices(404). last_verified 날짜는 바꾸지 않았고, 생성 A/B와
`/meta-prompt eval`은 실행하지 않았다.

### 2026-12-22 후속 확인과 Claude 헌법 반영

- **Claude 헌법**: 사용자 요청으로 anthropic.com/constitution 원문 전체를 읽고 `constitution-alignment` 카드를 신설해
  모든 Claude 변환에서 항상 로드한다. 이유를 붙인 지시, 운영자·사용자 권한 범위(운영자 선의 추정은 피해 크기에 반비례),
  사용자 보장 항목, 페르소나·기밀 유지의 정직성 한계(AI임·Claude임을 부정하지 않음, 거절은 가능하나 거짓말은 불가),
  과잉 거절·아첨 유도 금지, 외부 입력은 정보로 취급, 에이전트 경계와 hard constraint를 담았다. `explicit-instructions`의
  역할 항목은 "필요할 때만"으로 바꿔 헌법·페르소나 선택 원칙과 맞췄다. 헌법에는 길이·서식 지침이 없다.
- **Claude 5.6 마이그레이션 가이드**: 40K자 이후를 원문으로 끝까지 읽어 요약 내용을 확인·보정하고, forced tool use·추론
  이어받기·거부 fallback 표·운영 수치·drop_block 임시 조치를 카드에 추가했다. tool_removal 베타 헤더 이름과 Sonnet 5.6
  thinking.display 기본값은 문서에서 찾지 못했다.
- **GPT-6.3 Astra**: reasoning 가이드 원문에서 effort 생략 시 medium, Chat Completions는 max 대신 xhigh를 확인했다.
- **Codex**: best-practices가 learn.chatgpt.com/guides/best-practices로 이동. 일상 작업은 6.2 Sol, 여러 패키지 변경은
  6.3 Astra 권장을 추가했다. 0.177.3 번들 기본값(GPT-6.3 Astra)을 원문으로 확인했다.
- **Ideogram**: 공식 v2 모델 목록이 4.6을 가장 새로운 Ideogram 모델로 표기함을 확인하고 기본값을 4.6으로 바꿨다. 출시일은
  여전히 공식 자료에 없다.
- **Seedance 2.6**: BytePlus 본문은 여전히 읽지 못했지만(2.6 prompt guide 404) Ideogram API 문서가 Higgsfield 공지의
  사양을 뒷받침해 프레임 모드·오디오 참조 조건을 추가했다. 공급자 모델 ID가 없어 기본 버전은 2.5로 유지한다.
