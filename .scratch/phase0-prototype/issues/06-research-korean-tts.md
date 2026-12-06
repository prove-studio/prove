# 06: 리서치: 한국어 TTS(감정·사투리)

Type: research
Status: resolved
Blocked by: None

## Question

한국어 TTS 후보를 비교한다: 감정 표현 제어(지시문/스타일), 경상도 등 사투리 발화 품질, 남녀·연령별 목소리 수, 첫 오디오까지 지연(스트리밍), 분당 가격, 상업적 이용 조건.

## Answer

자세한 내용: [research/06-korean-tts.md](../research/06-korean-tts.md)

- 실측 후보 순위: ① ElevenLabs Eleven v4 Turbo(오디오 태그로 감정 지정, 회사 발표 기준 첫 오디오 약 150ms, 1천 자당 $0.04) ② Google Gemini TTS(자연어로 지시, 한국어 정식 지원, 3.x는 Preview) ③ Typecast(앞뒤 대사로 감정을 추론하는 Smart 모드, 경상도 캐릭터 보유. 단 API에서 되는지는 미확인). 비교 기준선은 Azure.
- 제외: OpenAI gpt-4o-mini-tts(2027-01-06 종료), Supertone(서비스 종료), Fish Audio S1(2026-12-31 종료). CLOVA Voice는 비교용으로만 쓴다.
- 오픈소스 후보: Qwen3-TTS(Apache-2.0, 한국어 지원, 스타일 지시 가능). 한국어 기본 목소리는 여성 1개뿐이다.
- 사투리 품질을 문서로 보장하는 업체는 없다. 블라인드 청취 테스트로 정한다: 부산 출신 평가자 12명 이상, 부산 출신 배우의 실제 녹음을 최상 기준으로 둔다.
- 대사를 읽는 데는 원문을 그대로 읽는다는 보장이 없는 실시간 대화형 음성 모델(OpenAI Realtime 등)을 쓰지 않는다. 원본 대사를 바꾸지 않는다는 원칙 때문이다.
- 공급사 사이트가 대부분 막혀 수치는 검색 발췌 기반이다. 신뢰도를 표시해 두었다.
