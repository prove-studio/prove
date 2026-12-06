# Map: PROVE Phase 0 프로토타입

Label: wayfinder:map

## Destination

배우가 앱을 열고 → AI로 대본을 만들고 → AI 상대역과 목소리로 연습하고 → 결과 리포트를 받는 **연기 핵심 루프**의 Phase 0 프로토타입 스펙(`spec.md`)이 확정되어, `to-tickets`로 구현 티켓을 바로 쪼갤 수 있는 상태.

## Notes

- 도메인: 연기 훈련. 용어는 루트 `GLOSSARY.md`를 따른다. 결정은 `docs/adr/`에 남긴다.
- 원천 문서: `docs/spec/requirements-v0.1.md`
- 세션마다 참고할 스킬: grilling, domain-modeling(mattpocock/skills), prototype(mattpocock/skills, pstack poteto-mode `playbooks/prototype.md`)
- 판단 기준: 핵심 경쟁력은 **AI 파트너의 호흡**이다. 기능 수보다 핵심 루프 체감 품질을 우선한다(pstack `principle-experience-first`).
- 한 세션에 한 티켓만 해결한다(research 티켓 제외).

## Decisions so far

<!-- 해결된 티켓마다 한 줄: - [제목](issues/NN-slug.md): 요지 -->

- 이미 확정: 기존 작품 라이선스 대신 AI 생성 대본 ([ADR 0001](../../docs/adr/0001-ai-generated-scripts-over-licensed-catalog.md))
- 이미 확정: AI는 기존 모델·API 조합 ([ADR 0002](../../docs/adr/0002-compose-existing-ai-models.md))
- 이미 확정: Phase 0 범위는 연기(ACTING)만 다룬다
- [01 프로토타입의 목적](issues/01-prototype-purpose.md): 목업이 아니라 실제로 동작하는 핵심 루프, 화면 7개 안팎

## Not yet specified

- **AI 비용 구조**: 연습 1분당 STT+TTS+LLM 원가. research 05~07의 결과가 나와야 계산할 수 있다.
- **녹음 데이터 처리**: 녹음을 기기에만 둘지 서버로 올릴지, 보관 기간과 동의 문구. 플랫폼(02)이 정해지면 구체화한다.
- **다인극 목소리 배정 UX**: 상대역이 3명 이상일 때 목소리를 고르는 방식. 범위(03)에서 다인극을 넣으면 티켓으로 만든다.
- **시각 디자인 방향**: 브랜드 톤(다크/무대 조명 등)과 디자인 시스템. 화면 목록(03)과 연습 화면 프로토타입(10)이 나온 뒤.
- **Phase 1로 넘길 코드의 범위**: 프로토타입 코드를 버릴지, 일부를 이어 쓸지.

## Out of scope

- 노래·뮤지컬·오디션 영역 (Phase 3~4)
- 회원가입·로그인·구독·결제
- 사투리 억양 교정, 외국어 발음 교정, 감정 코칭(ACT-041, ACT-042, DIA-005, LNG-004)
- 성장 분석·알림·고객 지원 등 공통 기능 대부분
