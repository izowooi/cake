---
name: gamebook-orchestrator
description: "게임북(2d6 기반 인터랙티브 어드벤처) 콘텐츠를 생성하는 멀티에이전트 오케스트레이터. 프로듀서가 세계관·게임디자이너·서사작가 팀을 조율하고, 아트디렉터·콘텐츠엔지니어를 순차 호출하여 앱이 바로 로드 가능한 JSON + 이미지 프롬프트를 생성한다. 사용자가 '게임북 만들어줘', '새 시나리오 써줘', '{장르} 게임북 기획해줘' 같이 요청하면 반드시 이 스킬을 사용할 것. 후속 작업 — 기존 게임북 수정, 씬 추가, 엔딩 보완, 판정 재조정, 서사 다시 쓰기, 다시 실행, 업데이트 요청 시에도 이 스킬을 사용."
---

# Gamebook Content Orchestrator

게임북(Choose Your Own Adventure + 2d6 주사위 판정)의 콘텐츠를 멀티에이전트로 생성하는 오케스트레이터.

## 실행 모드: 하이브리드

| Phase | 모드 | 이유 |
|-------|------|------|
| Phase 2 (세계관·디자인·서사) | 에이전트 팀 | 3명 간 실시간 조율로 설정·룰·서사 일관성 확보 |
| Phase 3 (아트 디렉션) | 서브 에이전트 | 팀 산출물을 읽고 단독 수행, 통신 불필요 |
| Phase 4 (콘텐츠 통합) | 서브 에이전트 | 스키마 검증 중심, 단독 수행 |

## 에이전트 구성

| 에이전트 | 타입 | 역할 | 출력 |
|---------|------|------|------|
| producer (리더) | 커스텀 | 총감독, 비전 전파, 충돌 중재 | `_workspace/00_input/project_brief.md`, `_workspace/05_final/producer_review.md` |
| worldbuilder | 커스텀 | 세계관 | `_workspace/01_worldbuilder_setting.md` |
| game-designer | 커스텀 | 2d6 판정, 씬 그래프 | `_workspace/02_game_designer_mechanics.md` |
| narrative-writer | 커스텀 | 한국어 산문, 선택지 | `_workspace/03_narrative_writer_scenes.md` |
| art-director | 커스텀 | 이미지 프롬프트 | `_workspace/04_art_director_prompts.md` |
| content-engineer | 커스텀 | JSON 통합·검증 | `gamebooks/{id}/{id}.ko.json` |

> 모든 Agent/TeamCreate 호출에 반드시 `model: "opus"` 명시.

## 워크플로우

### Phase 0: 컨텍스트 확인 (후속 작업 지원)

1. 사용자 요청에서 `book_id`(slug) 추출. 없으면 브리프 작성 시 생성
2. `gamebooks/{book_id}/` 와 `_workspace/` 존재 여부 확인
3. 실행 모드 결정:
   - 둘 다 없음 → **초기 실행** (Phase 1)
   - `_workspace/`만 있음 + 사용자가 부분 수정(예: "씬 007만 다시 써줘") → **부분 재실행** (해당 에이전트만 호출, 나머지 산출물은 유지)
   - 새로운 컨셉 입력 → **새 실행** (`_workspace/`를 `_workspace_archive_{YYYYMMDD_HHMMSS}/`로 이동 후 새로 시작)
   - `gamebooks/{book_id}/{id}.ko.json` 존재 + "추가 씬" 요청 → **증분 업데이트** (Phase 2부터 실행하되 worldbuilder/game-designer는 기존 산출물을 유지하고 narrative-writer부터 재호출 고려)
4. 부분 재실행/증분 업데이트 시: 해당 에이전트 프롬프트에 기존 파일 경로를 포함하여 Read 후 수정하도록 지시

### Phase 1: 프로젝트 브리프 작성

1. 사용자 입력 분석 — 장르, 톤, 규모, 분위기 키워드 추출
2. `_workspace/00_input/` 생성
3. producer를 서브 에이전트로 호출하여 브리프 작성:

```
Agent(
  subagent_type: "producer",
  model: "opus",
  prompt: "사용자 컨셉: {사용자 입력}\n\n프로젝트 브리프를 `_workspace/00_input/project_brief.md`에 작성하라. 씬 수 20~40, 엔딩 3~7, 난이도 곡선은 초반 DC 6~7 → 후반 DC 10~11. 한국어 콘텐츠 + i18n 구조. 에이전트 정의 파일의 템플릿을 정확히 따를 것."
)
```

4. 브리프 생성 후 사용자에게 간단 리뷰 기회 제공 (선택). "이대로 진행할까요?"

### Phase 2: 핵심 콘텐츠 팀 실행 (에이전트 팀)

**실행 모드:** 에이전트 팀

1. 팀 생성:

```
TeamCreate(
  team_name: "gamebook-core",
  members: [
    { name: "worldbuilder", agent_type: "worldbuilder", model: "opus",
      prompt: "`_workspace/00_input/project_brief.md`를 읽고 세계관을 `_workspace/01_worldbuilder_setting.md`에 작성하라. 에이전트 정의의 형식을 엄수. game-designer에게 판정 영향 규칙을, narrative-writer에게 NPC·장소 분위기를 SendMessage로 공유할 것." },
    { name: "game-designer", agent_type: "game-designer", model: "opus",
      prompt: "`_workspace/00_input/project_brief.md`와 worldbuilder의 산출물을 기다려 씬 그래프와 2d6 판정 스펙을 `_workspace/02_game_designer_mechanics.md`에 작성하라. DC 분포와 show_probability 정책을 씬별로 명시. narrative-writer에게 씬 그래프를 SendMessage." },
    { name: "narrative-writer", agent_type: "narrative-writer", model: "opus",
      prompt: "worldbuilder와 game-designer의 산출물이 준비되면 `_workspace/03_narrative_writer_scenes.md`에 각 씬 본문·선택지·판정 결과 텍스트를 2인칭 현재형 한국어로 작성하라. 씬 ID와 DC 값은 game-designer 스펙과 정확히 일치시킬 것." }
  ]
)
```

2. 작업 등록:

```
TaskCreate(tasks: [
  { title: "세계관 설계", description: "장소·세력·NPC·규칙", assignee: "worldbuilder" },
  { title: "씬 그래프 + 2d6 판정 스펙 설계", description: "DC 분포, 엔딩 조건, 자원", assignee: "game-designer", depends_on: ["세계관 설계"] },
  { title: "씬 본문 + 선택지 + 결과 텍스트 작성", description: "2인칭 현재형 한국어", assignee: "narrative-writer", depends_on: ["씬 그래프 + 2d6 판정 스펙 설계"] },
  { title: "설정-룰-서사 일관성 자체 점검", description: "팀원 간 SendMessage로 불일치 해소", assignee: "worldbuilder" },
  { title: "판정 난이도 밸런스 자체 점검", description: "초반/중반/후반 DC 분포 확인", assignee: "game-designer" },
  { title: "문체 일관성 자체 점검", description: "톤·어휘 통일", assignee: "narrative-writer" }
])
```

3. 팀 실행 모니터링:
   - 팀원 유휴 알림 수신
   - 충돌 신호 수신 시 producer(리더)가 중재
   - 필요 시 `TaskUpdate`로 범위 조정

4. 팀 정리: 모든 작업 완료 확인 후 `TeamDelete`

### Phase 3: 아트 디렉션 (서브 에이전트)

**실행 모드:** 서브 에이전트

```
Agent(
  subagent_type: "art-director",
  model: "opus",
  prompt: "`_workspace/00_input/project_brief.md`, `_workspace/01_worldbuilder_setting.md`, `_workspace/03_narrative_writer_scenes.md`를 읽고 `_workspace/04_art_director_prompts.md`를 작성하라. 모델 중립 영어 프롬프트 + 한국어 의도. 공통 스타일 프리픽스와 네거티브 프롬프트 필수. 캐릭터 얼굴 디테일은 최소화(사용자가 별도 캐릭터 일관성 처리)."
)
```

### Phase 4: 콘텐츠 통합 및 검증 (서브 에이전트)

**실행 모드:** 서브 에이전트

```
Agent(
  subagent_type: "content-engineer",
  model: "opus",
  prompt: "`_workspace/` 4개 산출물을 통합하여 `gamebooks/{book_id}/{book_id}.ko.json`을 생성하라. 에이전트 정의의 JSON 스키마 v1.0을 엄수. 검증 체크리스트 전부 통과 후 저장. `gamebooks/{book_id}/validation_report.md`에 검증 결과를 남길 것."
)
```

### Phase 5: 프로듀서 최종 리뷰

```
Agent(
  subagent_type: "producer",
  model: "opus",
  prompt: "`gamebooks/{book_id}/{book_id}.ko.json`과 `gamebooks/{book_id}/validation_report.md`를 검토하고 `_workspace/05_final/producer_review.md`를 작성하라. 체크: (1) 브리프와의 정합성 (2) 엔딩 도달성 (3) DC 곡선 (4) 문체 일관성 (5) 다국어 확장성. 수정이 필요한 Phase와 에이전트를 명시."
)
```

### Phase 6: 정리 및 보고

1. `_workspace/`는 **보존** (사후 검증·증분 업데이트용)
2. 사용자에게 요약 보고:
   - 생성된 JSON 경로
   - 씬 수 / 엔딩 수 / 판정 씬 비율
   - 검증 경고 목록
   - 아트 프롬프트 파일 위치
   - 프로듀서 리뷰의 핵심 피드백

## 데이터 흐름

```
[사용자 입력]
      ↓
[Phase 1] producer → project_brief.md
      ↓
[Phase 2 / 에이전트 팀] worldbuilder ⇄ game-designer ⇄ narrative-writer
      ├─ 01_worldbuilder_setting.md
      ├─ 02_game_designer_mechanics.md
      └─ 03_narrative_writer_scenes.md
      ↓
[Phase 3 / 서브] art-director → 04_art_director_prompts.md
      ↓
[Phase 4 / 서브] content-engineer → gamebooks/{id}/{id}.ko.json
      ↓
[Phase 5 / 서브] producer → producer_review.md
      ↓
[Phase 6] 사용자에게 보고
```

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| Phase 2 팀원 1명 중지 | 리더가 SendMessage로 상태 확인 → 재시작. 재실패 시 해당 산출물 없이 Phase 3로 진행하고 누락 명시 |
| worldbuilder-narrative-writer 설정 충돌 | `_workspace/CONFLICTS.md`에 기록. producer가 브리프 기준으로 중재. 자동 삭제 금지 |
| DC 분포가 치우침 | game-designer에게 1회 재작업 지시. 재실패 시 리포트에 경고 |
| content-engineer 스키마 검증 실패 | `validation_report.md`에 상세 명시. 해당 씬/엔딩을 JSON에서 제외하고 진행 후 producer 재호출 |
| 고아 노드 발견 | 경고만 표시, JSON은 생성. 사용자 수동 처리 여지 남김 |
| 타임아웃 | 현재까지 수집된 부분 결과로 Phase 4 시도 |

## 테스트 시나리오

### 정상 흐름

1. 사용자: "사이버펑크 서울 배경의 탐정 게임북을 만들어줘. 씬 25개 정도."
2. Phase 1: producer가 브리프 생성 → 사용자 확인
3. Phase 2: 3인 팀이 자체 조율하며 세계관→룰→서사를 작성. 팀원 간 SendMessage로 일관성 맞춤
4. Phase 3: art-director가 수묵+네온 스타일 가이드와 씬 프롬프트 생성
5. Phase 4: content-engineer가 JSON 생성. 검증 통과
6. Phase 5: producer 최종 리뷰 PASS
7. 산출물: `gamebooks/neo-seoul-detective/neo-seoul-detective.ko.json`, `validation_report.md`, `04_art_director_prompts.md`

### 에러 흐름

1. Phase 2에서 narrative-writer가 DC 7 씬을 DC 9로 잘못 표기
2. game-designer가 SendMessage로 이의 제기
3. narrative-writer가 수정 후 재제출
4. Phase 4에서 content-engineer가 scene_015의 `goto` 타겟 누락 발견
5. validation_report.md에 경고 기록, JSON은 해당 선택지를 제외하고 생성
6. Phase 5에서 producer가 "scene_015 복구 필요"로 부분 재실행 요청
7. Phase 0 컨텍스트 확인을 통해 `_workspace/` 유지한 채 narrative-writer + content-engineer만 재호출

## 사용자 예시 프롬프트

사용자가 바로 시도해볼 수 있는 프롬프트 예시는 [`references/user-prompt-examples.md`](references/user-prompt-examples.md) 참조.

## JSON 스키마 상세

스키마 v1.0 전체와 i18n 확장 방법은 [`references/json-schema-v1.md`](references/json-schema-v1.md) 참조.

## 2d6 확률표

DC별 성공 확률과 modifier 적용 방식은 [`references/dice-2d6-probability.md`](references/dice-2d6-probability.md) 참조.
