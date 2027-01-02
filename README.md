# Kling Anime Rules

2D 애니메이팅 · Kling 4.5 규칙을 모아 둔 공개 규칙 파서(JSON + 웹 뷰어)입니다.
애니메이팅 실전 정리(§16~§31 · 40차)에서 뽑아낸 핵심 규칙을
검색·복사하기 좋은 형태로 옮기고, **2027-01-01에 121개 전수 감사(v2)와 이후 상시 보강(v2.1~v2.5)**을 거쳐
중복 병합 · 충돌 조건 분리 · 1차 출처 재검증을 반영한 것입니다.
**순수 애니메이팅 규칙과 공개 출처 표기만** 담고 있습니다.

| 항목 | 값 |
|---|---|
| 리비전 | **v2.19 · 2027-01-02 정지 유발 5단어(slow·gently·softly·calm·like) 제거·0.75s Start Board 보강** |
| 버전 | `2027-01-02` |
| 라운드 | 54차 |
| 범위 | §16~§31 |
| 카테고리 | 6개 |
| 규칙 | **81개** (v1 121개 → v2 79개 병합 → v2.1 신규 2개 추가 · v2.2~v2.5 보강) |
| 복사용 영문 구문 | **70개** |
| 드래프트 검수 체크포인트 | 14개 |

## 링크

- **웹 뷰어 (GitHub Pages)**: <https://1jsotkfkd-netizen.github.io/kling-anime-rules/>
- **Raw JSON**: <https://raw.githubusercontent.com/1jsotkfkd-netizen/kling-anime-rules/main/rules.json>
- **저장소**: <https://github.com/1jsotkfkd-netizen/kling-anime-rules>

> GitHub Pages는 `gh-pages` 브랜치(루트)에서 배포됩니다. `main`과 같은 내용이며, `main`을 고친 뒤에는
> `gh-pages`에도 함께 push하면 뷰어에 반영됩니다. 내려받은 폴더에서는
> `python3 -m http.server 8000` 후 <http://localhost:8000/>로 열어도 뷰어가 동작합니다.

## 파일

| 파일 | 설명 |
|---|---|
| `rules.json` | 전체 규칙 데이터 (6 카테고리 · 81 규칙 · 70 영문 구문 · 14 체크포인트 · scope/verified 메타) |
| `index.html` | `./rules.json`을 읽어 검색·필터·복사해 주는 정적 웹 뷰어 (외부 CDN 없음) |
| `README.md` | 이 문서 |

## 웹 뷰어 기능

- **키워드 실시간 검색** — 제목(`t`) · 설명(`d`) · 영문 구문(`p`) · 조건(`when`) · 주의(`caveat`) · 출처(`s`)
- **카테고리 필터 칩** — 전체 + 6개 카테고리, 카테고리를 고르면 핵심 요약 4줄 표시
- **scope 필터 칩** — 전체 / Kling 4.5 / 2D 작화 원리 / 편집 후처리 / 다중 모델
- **규칙 카드** — scope 배지 · verified 배지 · `언제`(적용 조건) · `주의`(한계/예외) · 병합 원본 키
- **원클릭 복사** — 영문 구문마다 `복사` 버튼, 누르면 `복사됨 ✓` 피드백
- **JSON 다운로드 / Raw JSON / GitHub 저장소** 링크
- **드래프트 검수 체크포인트 14개** — 접이식 목록, 화면에서 체크해 보기 가능
- 모바일 390px 우선, 다크 톤, 외부 스크립트·폰트·CDN 없음

## 2027-01-01 전수 감사 요약 (v1 121 → v2 79)

| 처리 | 수 | 내용 |
|---|---:|---|
| 병합 흡수 | 42 | 이름만 다르고 본질이 같은 규칙을 가장 정확한 1개로 합침 (예: 프레임률 4→1, 컷 리듬 5→1, 카메라 무브 4→1, 보간 파이프라인 4→1) |
| 충돌 해소 | 12쌍 | 반대되는 지시를 지우지 않고 `when`(언제 쓰고 언제 빼는지)으로 조건 분리 |
| 재조사 정정 | 6건 | 공식 문서·실측 연구와 어긋난 주장을 정정하거나 단일 사례로 격하 |
| scope 태그 | 4종 | `kling45` · `universal-2d` · `post-edit` · `multi-model` |

### 충돌 해소 핵심 사례

- **원근 `Lens: 24mm f/4` 숫자 고정 ↔ 플랫 2D `flat, no lens effects`** → `sakuga:lens-numbers` 하나로 합치고 "렌즈 모드 선택"(공간을 가로지르는 원근·트래킹 샷 = Lens 숫자 / 플랫 셀 샷 = 광학 어휘 제거)으로 분리.
- **부정어 0~1줄 ↔ `NO whip pans…`, `NO running cycles`, `no distortion`** → `post:negative-budget`에서 부정어 예산을 정하고, 각 금지 문장은 "그 컷 전용 표적 부정어 1줄"로 예산을 쓰는 것으로 명시. `no motion blur`는 `speed lines, smear frame, streaked multiple`로 대체.
- **진지한 무게 `no squash and stretch` ↔ 과장 사쿠가 `extreme foreshortening`** → `sakuga:grounded-cut`과 `sakuga:exaggeration-scope`로 나누고 과장은 하이라이트 1~2컷 전용.
- **히트스톱 45초 3곳 ↔ 폭발 직전 0.3초 정지 ↔ 4연속 컬러 반전 시퀀스** → `contact:hitstop-budget`: 3곳 예산을 함께 쓰고 4연속 시퀀스는 1곳으로 계산.
- **on twos 기본 ↔ 대화 3코마/동작 2코마 ↔ 한 컷 혼합 ↔ 6~8fps 제한** → `sakuga:frame-rates`: twos 기본 · 최고속 타격·전경 이펙트 ones · 대화·홀드 threes · 6~8fps는 작은 동작·무거운 원경 피사체에만.
- **정적 동사 금지 ↔ "holds perfectly still" 홀드/프리즈** → `sakuga:verbs-numbers`는 움직임 블록에서만, 홀드·프리즈 블록은 의도적으로 still을 쓴다.
- **일상 첫 프레임 고요 ↔ 전투 첫 프레임 운동량 승계** → `daily:calm-first-frame` / `sakuga:momentum-start`로 조건을 못 박고 같은 프롬프트에 함께 넣지 않는다.
- **정적·대화 씬 카메라 폭주 금지 ↔ 배경 작화 매 프레임 이동** → `sakuga:quiet-camera`(일상·대화·감정) / `sakuga:bg-animation`(고속 액션·피크 클로즈업).
- **컷은 제스처 중간 ↔ 컷은 펀치·착지·도약 순간 ↔ `Hard cut.`** → `sakuga:cut-rhythm`: 액션 임팩트 컷 = 접촉 순간 / 대화·리액션 컷 = 제스처 중간 / 거리·시간 점프 = `Hard cut.` 단독 줄.
- **감정 컷 5~10초 ↔ 감정 컷 3~5초** → 감정 컷 기본 3~5초, 한 숏으로 길게 끄는 정적 감정 컷만 최대 5~10초.
- **하드스톱 1~2f·최소 바운스 ↔ 착지 쿠션(부드러운 감속)** → `contact:weight-spacing`: 충돌 = 하드스톱, 착지 말미 = 쿠션.
- **공격·반격이 겹치게 ↔ 공격·대응을 순서대로 분리** → `contact:exchange`: 화면 리듬은 겹침, 프롬프트 서술은 순차.

### 1차 출처로 다시 확인한 것 (2027-01-01)

- **Kling 4.5 Preview 공식 스펙**: 길이 3~45초(1초 단위) · 480p 드래프트 / 1080p(720p 없음) · 비율 21:9·16:9·4:3·1:1·3:4·9:16·Auto · 텍스트 최대 16,000토큰 · 입력은 텍스트·이미지(첫 프레임 / 첫+끝 프레임)뿐(영상 입력 없음 → 부분 영상 편집 불가). (`kling.ai` 공식 문서)
- **설정 우선순위 정정**: 해상도는 설정값으로만 정해지고(프롬프트의 "1080p" 문구로는 안 바뀜), 길이·비율은 설정값이 우선이되 **비워 두면 프롬프트의 "15-second video"·"9:16"을 읽는다**(기본 30초·16:9). 옛 "길이·비율까지 전부 무시한다"는 문장은 폐기.
- **요금**: 480p $0.066/s, 1080p $0.246/s. 드래프트→1080p(Draft to Video)도 1080p 요금 그대로 — **할인 없음**, 변환은 성공 후 14일 이내. 옛 "45→112.5크레딧"은 특정 래퍼 기준이라 공식 $/s로 교체.
- **84테이크 실측 정정**: 80개 중 71개가 클래식 2D로 보였고 그대로 쓸 수 있는 테이크는 84개 중 34개(고침 27·불가 23). 실험 모델은 MiniMax H3·Seedance 2.5·FLUX 3·Wan 3.0·어댑터 2종이라 **Kling 4.5는 대상이 아님**. (`alvdansen.github.io/full-shot-anime-generation`)
- **시선 선행**: Kling 공식 블로그(2026-12-28)가 직접 권장 → `official`.
- **이중 필터·부정어 목록 오탐**: 커뮤니티 규칙집(Ashen-Builds)과 제작자 보고가 근거 → `practitioner`(공식 문서 아님).
- **폐기한 주장**: "엔드프레임 `<0.4px` 정밀 착지"(단일 보고 → caveat 참고로만), "부위별 가중치 오차 0.0563→0.0413"(출처 추적 불가 → 삭제), "Kling이 대사 타이밍을 무시하고 최대 1.7초 먼저 입을 연다"(단일 사례로 격하).

## 카테고리

| id | 제목 | v1 규칙 | v2 규칙 | v2 영문 구문 |
|---|---|---:|---:|---:|
| `contact` | 타격·접촉 물리 | 24 | 17 | 17 |
| `daily` | 일상·소품·변신 | 8 | 5 | 5 |
| `sakuga` | 사쿠가 카메라·타이밍 | 40 | 22 | 22 |
| `acting` | 연기·입·시선 | 16 | 12 | 11 |
| `isolate` | 컷 격리·다인 | 13 | 10 | 9 |
| `post` | 블러·보간·복구·스펙 | 20 | 15 | 6 |

## `rules.json` 스키마 (v2)

```jsonc
{
  "name": "Kling Anime Rules",
  "version": "2027-01-01",
  "revision": 2,
  "revisionLabel": "v2 · 2027-01-01 감사 반영",
  "updatedAt": "2027-01-01T01:00:00+09:00",
  "round": 35,
  "section": "§16~§30",
  "audit": {
    "date": "2027-01-01",
    "before": 121,
    "after": 79,
    "mergedInto": 42,
    "rewrittenClaims": 6,
    "conflictsResolved": 12,
    "note": "121개 전수 감사: 중복 병합·충돌 조건 분리·1차 출처 재검증(공식 문서·실측 연구) 반영"
  },
  "totalRules": 79,
  "totalPhrases": 68,
  "totalCheckpoints": 14,
  "scopes": [
    { "id": "kling45", "label": "Kling 4.5", "desc": "Kling 4.5 Preview의 모델 습성·공식 스펙·필터·프롬프트 문장" },
    { "id": "universal-2d", "label": "2D 작화 원리", "desc": "모델과 무관하게 통하는 2D 셀 애니메이션 원칙" },
    { "id": "post-edit", "label": "편집 후처리", "desc": "생성 뒤 편집기·보간·복구 도구에서 하는 작업" },
    { "id": "multi-model", "label": "다중 모델", "desc": "다른 모델과 비교·분업하거나 모델 공통 실측·진단" }
  ],
  "verifiedLevels": [
    { "id": "official", "label": "공식", "desc": "Kling 공식 문서·블로그로 확인" },
    { "id": "study", "label": "실측", "desc": "공개된 실험·연구 수치로 확인" },
    { "id": "practitioner", "label": "제작자 다수", "desc": "제작자 가이드·다수 사례에서 반복 확인" },
    { "id": "anecdote", "label": "단일 사례", "desc": "제작자 1명의 보고 — 재현은 해 봐야 한다" },
    { "id": "craft", "label": "작화 원칙", "desc": "애니메이션 교본·업계 표준 원리" }
  ],
  "checkpoints": [
    { "id": "mute", "t": "드래프트는 소리를 끄고 먼저 본다", "d": "소리에 속지 않고 컷만 보고 캐릭터 추적·카메라 정지를 확인" }
  ],
  "categories": [
    {
      "id": "contact",
      "title": "타격·접촉 물리",
      "sub": "맞기 전에 깨지거나, 각도가 바뀐 뒤 같은 공격을 반복하는 오류를 막는 문장",
      "summary": ["핵심 요약 1", "핵심 요약 2", "핵심 요약 3", "핵심 요약 4"],
      "featured": ["anim:contact:delay-break", "anim:contact:weight-chain"],
      "ruleCount": 17,
      "phraseCount": 17,
      "rules": [
        {
          "key": "anim:contact:delay-break",
          "t": "2프레임 지연 파괴 — 맞기 전에 깨지지 않게",
          "d": "주먹·무기가 온전한 표면을 2프레임 실제로 누른 뒤에만 움푹 들어가고 부서진다.",
          "p": "Show the closed knuckles physically pressing into intact metal for two frames. Only THEN does the lens cave in.",
          "s": "@bangnikas",
          "scope": "kling45",
          "verified": "anecdote",
          "when": "물체가 움푹 들어가거나 부서지는 타격 컷. 충격파·파편이 먼저 터지는 대충격 컷에는 쓰지 않는다.",
          "caveat": "제작자 1명의 사례에서 나온 문장. 컷마다 반복해 넣어야 효과가 유지된다.",
          "mergedFrom": ["anim:contact:0"]
        }
      ]
    }
  ]
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `version` | string | 규칙 스냅샷 날짜 (`YYYY-MM-DD`) |
| `revision` / `revisionLabel` | number / string | 정비 리비전 번호와 표시 문구 (`v2 · 2027-01-01 감사 반영`) |
| `updatedAt` | string | ISO 8601 생성 시각 (+09:00) |
| `round` / `section` | number / string | 마스터 가이드 반영 라운드·절 범위 |
| `audit` | object | 전수 감사 요약 (`before`·`after`·`mergedInto`·`rewrittenClaims`·`conflictsResolved`) |
| `totalRules` / `totalPhrases` / `totalCheckpoints` | number | 전체 개수 |
| `scopes[]` | object | scope 태그 정의 (`id`, `label`, `desc`) |
| `verifiedLevels[]` | object | verified 등급 정의 (`id`, `label`, `desc`) |
| `checkpoints[]` | object | `id`, `t`(제목), `d`(보충 설명, 선택) |
| `categories[].id` | string | 카테고리 id (`contact` · `daily` · `sakuga` · `acting` · `isolate` · `post`) |
| `categories[].title` / `sub` | string | 카테고리 제목과 한 줄 설명 |
| `categories[].summary` | string[] | 핵심 요약 4줄 |
| `categories[].featured` | string[] | 대표 영문 구문의 규칙 `key` 목록 |
| `categories[].ruleCount` / `phraseCount` | number | 카테고리별 규칙·영문 구문 수 |
| `rules[].key` | string | `anim:<catId>:<slug>` (v2부터 슬러그 키 — 순서가 바뀌어도 안정) |
| `rules[].t` | string | 규칙 제목 |
| `rules[].d` | string | 규칙 설명 (한국어) |
| `rules[].p` | string? | 프롬프트에 그대로 붙이는 영문 구문 (없는 규칙도 있음) |
| `rules[].s` | string? | 출처 핸들·사이트 표기 |
| `rules[].scope` | string | `kling45` · `universal-2d` · `post-edit` · `multi-model` |
| `rules[].verified` | string | `official` · `study` · `practitioner` · `anecdote` · `craft` |
| `rules[].when` | string | **언제 쓰고 언제 빼는지** — 적용 조건·예외 조건 |
| `rules[].caveat` | string? | 한계·주의·미검증 사항 |
| `rules[].mergedFrom` | string[] | 병합 이력 — v1의 옛 규칙 `key` 목록 (121개 옛 키 전부가 어딘가에 기록됨) |

## 옛 키(v1)와의 관계

- v1의 `anim:<catId>:<index>` 키 121개는 `rules[].mergedFrom`에 **빠짐없이** 기록돼 있습니다. v1 키로 찾던 링크는 `mergedFrom`에서 검색하면 어떤 v2 규칙으로 갔는지 확인할 수 있습니다.
- v2 키는 `anim:<catId>:<slug>` 형식이라 규칙 순서가 바뀌어도 그대로 유지됩니다.

## 출처와 사용

- 각 규칙의 `s`는 그 규칙·구문을 공개한 원문 작성자 핸들이나 사이트를 적은 것입니다.
- `verified`가 `anecdote`(단일 사례)이거나 `practitioner`(제작자 다수)인 규칙은 공식 스펙이 아닙니다 — 모델 버전이 바뀌면 다시 확인하세요.
- 영문 구문은 원문의 요지에 맞춰 정리한 프롬프트용 문장입니다. 원문 작성자의 이용 조건이 있는 경우 원문을 확인하세요.
- 이 저장소에는 개인 작품·캐릭터·계정 정보나 내부 작업 경로를 담지 않습니다.
