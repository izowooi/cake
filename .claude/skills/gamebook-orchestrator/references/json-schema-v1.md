# 게임북 JSON 스키마 v1.0

앱이 바로 로드할 수 있는 게임북 콘텐츠 파일의 스키마 정의.

## 파일 네이밍

```
gamebooks/{book_id}/{book_id}.{locale}.json
```

예: `gamebooks/neo-seoul-detective/neo-seoul-detective.ko.json`

## 최상위 구조

```json
{
  "schema_version": "1.0",
  "id": "neo-seoul-detective",
  "meta": { ... },
  "style_guide": { ... },
  "initial_state": { ... },
  "scenes": [ ... ],
  "endings": [ ... ],
  "acts": [ ... ]
}
```

## 필드 상세

### `meta`
```json
{
  "title_ko": "안개 너머의 증인",
  "title_en": null,
  "title_ja": null,
  "author": "팀 게임북",
  "version": "1.0.0",
  "default_locale": "ko",
  "supported_locales": ["ko"],
  "tags": ["느와르", "탐정", "사이버펑크"]
}
```

추후 영어/일본어 번역 추가 시 `title_en`, `title_ja`에 값을 채우고 `supported_locales`에 `"en"`, `"ja"`를 추가한다.

### `style_guide`
```json
{
  "visual_prefix": "cinematic illustration, hand-painted digital art, moody atmosphere, muted color palette with deep teal and warm amber accents, soft volumetric lighting, 16:9 landscape composition",
  "negative_prompt": "photorealistic, 3d render, ugly, deformed, text, watermark",
  "palette": ["#0A1F33", "#C4A574", "#2B3A4A"]
}
```

### `initial_state`
플레이어의 시작 상태:
```json
{
  "hp": 3,
  "max_hp": 5,
  "inventory": [],
  "flags": {},
  "skills": { "agility": 0, "knowledge": 0, "charisma": 0 }
}
```

### `scenes[]`
```json
{
  "id": "scene_001",
  "act": 1,
  "text": { "ko": "본문 — 2인칭 현재형" },
  "image": {
    "prompt": "영어 프롬프트 (공통 스타일 프리픽스 제외)",
    "intent_ko": "한국어 의도 설명"
  },
  "on_enter": {
    "set_flags": { "visited_001": true },
    "modify_hp": 0,
    "add_items": [],
    "remove_items": []
  },
  "choices": [ /* 아래 참조 */ ]
}
```

### `choices[]` — 2가지 타입

**타입 1: 단순 선택 (판정 없음)**
```json
{
  "id": "c_001_a",
  "label": { "ko": "뒷골목으로 돌아선다" },
  "requires": null,
  "check": null,
  "goto": "scene_003"
}
```

**타입 2: 2d6 판정**
```json
{
  "id": "c_001_b",
  "label": { "ko": "문을 힘으로 부순다" },
  "requires": null,
  "check": {
    "type": "2d6",
    "skill": "agility",
    "base_dc": 8,
    "modifiers": [
      { "when": { "flag": "injured" }, "delta": 1 },
      { "when": { "has_item": "지렛대" }, "delta": -1 }
    ],
    "show_probability": "hint",
    "on_success": {
      "text": { "ko": "문이 박살난다. 안쪽에서 비명이 들린다." },
      "effects": { "modify_hp": 0 },
      "goto": "scene_004"
    },
    "on_failure": {
      "text": { "ko": "어깨가 문에 튕겨 나간다." },
      "effects": { "modify_hp": -1 },
      "goto": "scene_005"
    },
    "on_critical_success": null,
    "on_fumble": null
  }
}
```

### `requires` — 선택지 활성 조건

```json
"requires": { "has_item": "열쇠" }
"requires": { "flag": "met_detective" }
"requires": { "hp_gte": 2 }
"requires": { "all": [ { "has_item": "열쇠" }, { "flag": "night_time" } ] }
"requires": { "any": [ { "flag": "A" }, { "flag": "B" } ] }
```

### `show_probability`

| 값 | 의미 | UI 예시 |
|----|------|---------|
| `true` | 정확한 % 표시 | "성공 확률 42%" |
| `false` | 완전 비공개 | (표시 없음) |
| `"hint"` | 별 개수 힌트 | ★★★☆☆ |

### `modifiers` — DC 보정

- `when` 조건이 참이면 `delta`를 최종 DC에 더함
- 양수 = 더 어려워짐, 음수 = 더 쉬워짐
- 여러 modifier 중 참인 것들은 모두 합산

### `endings[]`

```json
{
  "id": "ending_good_01",
  "type": "good",
  "conditions": {
    "all": [
      { "flag": "rescued_npc" },
      { "hp_gt": 0 }
    ]
  },
  "text": { "ko": "..." },
  "image": { "prompt": "...", "intent_ko": "..." }
}
```

`type`: `"good"` / `"bad"` / `"secret"` / `"neutral"`

### `acts[]`
```json
{
  "id": 1,
  "title_ko": "1막: 안개의 항구",
  "cover_image": {
    "prompt": "...",
    "intent_ko": "..."
  }
}
```

## 런타임 계산 (앱 구현 시 참고)

### DC 최종 계산
```
final_dc = base_dc
for modifier in modifiers:
  if eval(modifier.when, current_state):
    final_dc += modifier.delta
```

### 2d6 성공 판정
```
roll = random(1..6) + random(1..6)
success = roll >= final_dc
critical_success = (roll == 12) and on_critical_success != null
fumble = (roll == 2) and on_fumble != null
```

### 성공 확률 표시 (show_probability에 따라)
`references/dice-2d6-probability.md`의 테이블 참조.

## i18n 확장

1단계: `ko`만
```json
"text": { "ko": "..." }
```

2단계: `en` 추가
```json
"text": { "ko": "...", "en": "..." }
"meta": { "supported_locales": ["ko", "en"] }
```

번역 파일을 별도로 두는 대신 단일 JSON 내에 locale 키로 병기한다. 장점: 한 파일에서 컨텍스트 비교 가능. 단점: 파일 크기 증가 — 게임북 규모에서는 문제되지 않음.

## 유효성 검증 규칙

content-engineer가 아래를 검증:

1. 모든 `goto`의 대상이 `scenes[]` 또는 `endings[]`에 존재
2. `scene_001`이 시작 씬 (있는지 확인)
3. 시작 씬에서 DFS하여 최소 1개 엔딩 도달 가능
4. 모든 `base_dc`가 5~12 범위
5. `modifiers[].delta`의 절대값이 3 이하 (과도한 보정 방지)
6. 선택지 `id`가 씬 내에서 유일
7. 씬/엔딩 `id`가 파일 내에서 전역 유일
8. `show_probability`가 `true` / `false` / `"hint"` 중 하나
