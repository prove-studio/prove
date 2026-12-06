# PROVE — 너를 증명해라

연기·노래·뮤지컬·오디션을 준비하는 사람이 혼자서도 전문적으로 훈련할 수 있는 AI 퍼포먼스 트레이닝 플랫폼(iOS/Android).
지금은 **기획 단계**이며, 첫 목표는 연기(ACTING) 핵심 루프의 Phase 0 프로토타입이다.

- 서비스 요구사항 명세서: `docs/spec/requirements-v0.1.md`
- Phase 0 기획 지도(wayfinder map): `.scratch/phase0-prototype/map.md`

## Agent skills

### Issue tracker

이슈·스펙·결정 티켓은 `.scratch/` 아래 로컬 마크다운 파일로 관리한다. 원격 저장소가 생기면 GitHub Issues로 옮길 수 있다. 자세한 규칙: `docs/agents/issue-tracker.md`.

### Domain docs

단일 컨텍스트 구조다. 루트의 `GLOSSARY.md`와 `docs/adr/`을 쓴다. 자세한 규칙: `docs/agents/domain.md`.

### Workflow

- 기획: mattpocock/skills의 `grilling` → `domain-modeling` → `wayfinder` → `to-spec` → `to-tickets` 순서로 진행한다.
- 구현: pstack의 `poteto-mode`(prototype, feature, multi-phase-plan 플레이북)를 쓴다.
- 결정 티켓 하나는 한 세션에서 하나만 해결한다. research 티켓은 예외다.

## 원칙

- 핵심 경쟁력은 콘텐츠 양이 아니라 **AI 파트너의 완성도**(실제 사람과 연습하는 듯한 호흡)다.
- 감정 표현은 정답이 없다. AI의 주관적 평가를 절대적인 실력 점수로 보여주지 않는다.
- AI는 원본 대사를 임의로 바꾸지 않는다.
- 사용자 대본·녹음은 동의 없이 AI 학습에 쓰지 않는다.
