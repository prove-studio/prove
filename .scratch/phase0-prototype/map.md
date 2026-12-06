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
- [15 리서치: 대본 생성 LLM 품질](issues/15-research-llm-script-quality.md): Opus 5.5로 시작, Sonnet 5.5와 비교, 사투리는 원어민 검수로 결정
- [08 리서치: 대사 비교](issues/08-research-line-comparison.md): 백엔드 Kiwi 형태소 정렬, 오인식 의심은 '확인 필요', STT 힌트는 키워드만
- [05 리서치: 한국어 STT](issues/05-research-korean-stt.md): 후보 2개를 실측해 결정: RTZR sommers_ko, OpenAI gpt-live-transcribe. 예비는 Google Chirp 3. 감정 발화·사투리 정확도는 자체 테스트셋으로
- [07 리서치: 대사 종료 감지](issues/07-research-end-of-turn.md): 대본 진행을 추적해 판단: 대사 끝부분이 맞고 200–400ms 무음이면 종료. AI 다음 대사는 미리 합성. 에코는 OS 내장 AEC, 처음엔 AI가 말하는 동안 듣지 않기
- [06 리서치: 한국어 TTS](issues/06-research-korean-tts.md): ElevenLabs v4 Turbo → Gemini TTS → Typecast 순으로 실측, 사투리는 블라인드 청취 테스트로 결정
- [14 GitHub 저장소 생성과 이슈 트래커](issues/14-repo-and-tracker.md): prove-studio/prove(비공개), 티켓은 당분간 로컬 마크다운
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
