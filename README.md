# Kling Anime Rules

2D 애니메이팅 · Kling 4.5 규칙을 모아 둔 공개 규칙 파서(JSON + 웹 뷰어)입니다.
`클링 애니 검수실`의 치트시트에 있던 애니메이팅 핵심 규칙(§16~§30 · 35차 · 2027-01-01 기준)을
검색·복사하기 좋은 형태로 옮긴 것으로, **순수 애니메이팅 규칙과 공개 출처 표기만** 담고 있습니다.

| 항목 | 값 |
|---|---|
| 버전 | `2027-01-01` |
| 라운드 | 35차 |
| 범위 | §16~§30 |
| 카테고리 | 6개 |
| 규칙 | 121개 |
| 복사용 영문 구문 | 89개 |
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
| `rules.json` | 전체 규칙 데이터 (6 카테고리 · 121 규칙 · 89 영문 구문 · 14 체크포인트) |
| `index.html` | `./rules.json`을 읽어 검색·필터·복사해 주는 정적 웹 뷰어 (외부 CDN 없음) |
| `README.md` | 이 문서 |

## 웹 뷰어 기능

- **키워드 실시간 검색** — 제목(`t`) · 설명(`d`) · 영문 구문(`p`) · 출처(`s`)을 한 번에 검색
- **카테고리 필터 칩** — 전체 + 6개 카테고리, 카테고리를 고르면 핵심 요약 4줄 표시
- **원클릭 복사** — 영문 구문마다 `복사` 버튼, 누르면 `복사됨 ✓` 피드백
- **JSON 다운로드 / Raw JSON / GitHub 저장소** 링크
- **드래프트 검수 체크포인트 14개** — 접이식 목록, 화면에서 체크해 보기 가능
- 모바일 390px 우선, 다크 톤, 외부 스크립트·폰트·CDN 없음

## 카테고리

| id | 제목 | 규칙 | 영문 구문 |
|---|---|---:|---:|
| `contact` | 타격·접촉 물리 | 24 | 20 |
| `daily` | 일상·소품·변신 | 8 | 7 |
| `sakuga` | 사쿠가 카메라·타이밍 | 40 | 34 |
| `acting` | 연기·입·시선 | 16 | 11 |
| `isolate` | 컷 격리·다인 | 13 | 10 |
| `post` | 블러·보간·복구 | 20 | 7 |

## `rules.json` 스키마

```jsonc
{
  "name": "Kling Anime Rules",
  "version": "2027-01-01",
  "updatedAt": "2027-01-01T00:52:59+09:00",
  "round": 35,
  "section": "§16~§30",
  "totalRules": 121,
  "totalPhrases": 89,
  "totalCheckpoints": 14,
  "checkpoints": [
    { "id": "mute", "t": "드래프트는 소리를 끄고 먼저 본다", "d": "소리에 속지 않고 컷만 보고 캐릭터 추적·카메라 정지를 확인" }
  ],
  "categories": [
    {
      "id": "contact",
      "title": "타격·접촉 물리",
      "sub": "맞기 전에 깨지거나, 각도가 바뀐 뒤 같은 공격을 반복하는 오류를 막는 문장",
      "summary": ["핵심 요약 1", "핵심 요약 2", "핵심 요약 3", "핵심 요약 4"],
      "featured": ["anim:contact:0", "anim:contact:3"],
      "ruleCount": 24,
      "phraseCount": 20,
      "rules": [
        {
          "key": "anim:contact:0",
          "t": "2프레임 지연 파괴",
          "d": "맞기 전에 먼저 깨지는 AI 오류 차단 — 주먹이 온전한 금속을 2프레임 누른 뒤에만 움푹 들어간다.",
          "p": "Show the closed knuckles physically pressing into intact metal for two frames. Only THEN does the lens cave in.",
          "s": "@bangnikas"
        }
      ]
    }
  ]
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `version` | string | 규칙 스냅샷 날짜 (`YYYY-MM-DD`) |
| `updatedAt` | string | ISO 8601 생성 시각 (+09:00) |
| `round` | number | 마스터 가이드 반영 라운드 |
| `section` | string | 마스터 가이드 절 범위 |
| `totalRules` / `totalPhrases` / `totalCheckpoints` | number | 전체 개수 |
| `checkpoints[]` | object | `id`, `t`(제목), `d`(보충 설명, 선택) |
| `categories[].id` | string | 카테고리 id (`contact` · `daily` · `sakuga` · `acting` · `isolate` · `post`) |
| `categories[].title` / `sub` | string | 카테고리 제목과 한 줄 설명 |
| `categories[].summary` | string[] | 핵심 요약 3~4줄 |
| `categories[].featured` | string[] | 대표 영문 구문의 규칙 `key` 목록 |
| `categories[].ruleCount` / `phraseCount` | number | 카테고리별 규칙·영문 구문 수 |
| `rules[].key` | string | `anim:<catId>:<index>` (0부터) |
| `rules[].t` | string | 규칙 제목 |
| `rules[].d` | string | 규칙 설명 (한국어) |
| `rules[].p` | string? | 프롬프트에 그대로 붙이는 영문 구문 (없는 규칙도 있음) |
| `rules[].s` | string? | 출처 핸들·사이트 표기 |

## 출처와 사용

- 각 규칙의 `s`는 그 규칙·구문을 공개한 원문 작성자 핸들이나 사이트를 적은 것입니다.
- 영문 구문은 원문의 요지에 맞춰 정리한 프롬프트용 문장입니다. 원문 작성자의 이용 조건이 있는 경우 원문을 확인하세요.
- 이 저장소에는 개인 작품·캐릭터·계정 정보나 내부 작업 경로를 담지 않습니다.
