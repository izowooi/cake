# 게임북 하네스 구성 요약

**프로젝트**: `game-book` 디렉토리에 **콘텐츠 생성 전용** 하네스. 앱 빌드는 제외 (한 번 만든 앱에 JSON만 추가하는 구조).

## 팀 구성 (6 에이전트)

| 에이전트 | 역할 |
|---------|------|
| **producer** (리더) | 브리프 작성, 팀 감독, 충돌 중재, 최종 리뷰 |
| **worldbuilder** | 장소·세력·NPC·세계 규칙 |
| **game-designer** | 2d6 판정 스펙, 씬 그래프, DC 곡선, 자원/플래그 |
| **narrative-writer** | 2인칭 현재형 한국어 본문·선택지·결과 텍스트 |
| **art-director** | 모델 중립 영어 이미지 프롬프트 + 한국어 의도 + 공통 스타일 가이드 |
| **content-engineer** | 4개 산출물을 i18n 가능 JSON 스키마로 통합·검증 |

## 실행 모드: 하이브리드

- **Phase 2**: worldbuilder ↔ game-designer ↔ narrative-writer 3인 **에이전트 팀** (SendMessage로 실시간 설정·룰·서사 일관성 맞춤)
- **Phase 3·4·5**: art-director → content-engineer → producer 리뷰 순차 **서브 에이전트**

## 핵심 설계 포인트

- **2d6 시스템**: DC 5~12, 성공 확률표, modifier(±1~2), `show_probability: true | false | "hint"` 세 모드
- **난이도 곡선**: 초반 DC 6~7 → 후반 10~11, 히든 12
- **i18n 구조**: 텍스트를 `{ "ko": "..." }` 객체로 저장 → 추후 `en`/`ja` 추가만 하면 됨
- **캐릭터 일관성은 사용자 처리**: 아트 프롬프트는 얼굴 디테일 최소화, 실루엣/의상/분위기 중심
- **후속 작업 지원**: `_workspace/` 확인으로 "씬만 수정", "아트만 재생성" 같은 부분 재실행 지원

## 파일 산출물 (하네스 구조)

```
.claude/
├── agents/  (producer, worldbuilder, game-designer, narrative-writer, art-director, content-engineer)
└── skills/gamebook-orchestrator/
    ├── SKILL.md
    └── references/
        ├── user-prompt-examples.md   ← 예시 프롬프트
        ├── json-schema-v1.md
        └── dice-2d6-probability.md
CLAUDE.md
```

## 최종 콘텐츠 출력 위치

```
gamebooks/{book_id}/{book_id}.ko.json
gamebooks/{book_id}/validation_report.md
_workspace/04_art_director_prompts.md  ← 이미지 프롬프트
```

## 바로 시도해볼 수 있는 예시 프롬프트

### A. 느와르 탐정 (대표 예시)
> 사이버펑크 서울 2044년을 배경으로, 기억을 잃은 탐정이 자신의 과거 사건을 재수사하는 게임북을 만들어줘. 씬 25개, 엔딩 5개(진실/구원/파멸/은폐/히든). 톤은 건조한 느와르. 2d6 판정은 씬의 40%에서, 확률은 별 힌트로만. 시각 스타일은 수묵화 + 네온 색감.

### B. 한국 민담 호러
> 조선시대 산골 마을에서 처녀들이 하나씩 사라지는 사건을 조사하는 선비 이야기. 씬 20개, 엔딩 3개(해결/실종/금기). 확률은 완전히 숨겨줘. 시각은 빛바랜 병풍화 느낌.

### C. 가벼운 아동용
> 새끼 용이 첫 비행으로 친구를 찾아가는 모험 게임북. 씬 20개, 엔딩 4개 전부 해피엔딩. 2d6 판정은 30% 씬에서, 확률은 숫자로 명시. 파스텔 수채화 스타일.

### D. 가장 작은 프로토타입 (먼저 이걸로 해보기를 추천)
> 테스트 용도로 씬 10개짜리 짧은 게임북을 만들어줘. 아무 장르나, 2d6 판정이 동작하는지 확인할 정도.

### E. 후속 작업 예시
> scene_007 본문 톤이 너무 가벼워. 분위기를 더 무겁게 다시 써줘. 선택지 구조는 그대로.

---

전체 예시는 `.claude/skills/gamebook-orchestrator/references/user-prompt-examples.md`에 있습니다. 프로토타입(D)부터 한 번 돌려보면서 밸런스·톤을 확인한 뒤 본격 작품을 만드는 흐름을 권장합니다.
