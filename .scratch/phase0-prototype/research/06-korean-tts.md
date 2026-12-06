# 06. 한국어 TTS 비교 (PROVE: AI 상대역 음성)

- 작성일: 2026-12-06
- 범위: 감정 연기, 여러 배역의 목소리 구분, 경상도(부산) 사투리, 첫 음성까지 약 1초 이내, 모바일(React Native/Expo)과 얇은 백엔드 구성
- 조사 방법과 한계 (먼저 읽어 주세요)
  - 이 세션의 네트워크 정책 때문에 elevenlabs.io, developers.openai.com, docs.cloud.google.com, learn.microsoft.com, ncloud-docs.com, typecast.ai, supertone.ai, huggingface.co 본문을 **직접 열 수 없었습니다**. 직접 열어 확인한 원문은 GitHub(raw.githubusercontent.com)에 있는 README 두 개(Supertonic, Qwen3-TTS)뿐입니다.
  - 나머지 내용은 웹 검색 결과에 나온 공식 페이지 발췌로 확인했습니다. 그래서 신뢰도를 아래처럼 표시합니다.
    - **[원문]** 공식 원문을 직접 열어 확인
    - **[공식·발췌]** 공식 페이지 URL의 검색 발췌로 확인. 본문 전체는 보지 못해 맥락이 빠졌을 수 있음
    - **[3자]** 제3자 자료(블로그, 리셀러, 경쟁사 비교글)라 검증되지 않음
    - **[미확인]** 찾지 못했거나 출처끼리 내용이 다름
  - 가격과 지연 시간은 자주 바뀝니다. 계약하기 전에 공식 페이지를 다시 확인해야 합니다.
  - **사투리 품질은 공식 문서로는 사실상 검증할 수 없습니다.** 어느 공급사도 "부산 사투리 억양 품질"을 수치나 문서로 보증하지 않습니다. 그래서 §4의 청취 테스트로 판단해야 합니다.

---

## 1. 요약: 추천과 이유

### 결론 (프로토타입 단계)

1. **1순위 후보: ElevenLabs Eleven v4 Turbo** (보조: Flash v2.5)
   - 오디오 태그(`[whispers]`, `[shouts]`, `[sarcastically]` 등)로 대사마다 감정을 지시할 수 있습니다. 실시간용으로 나온 v4 Turbo의 중앙값 지연은 공급사 주장 기준 약 100ms(추론)~150ms(첫 음성)입니다. 지원 언어는 90개 이상입니다. 보이스 라이브러리에 "Gyeongsang-do Dialect"라는 라벨이 붙은 한국어 보이스가 있다는 제3자 목록도 있습니다.
   - 단점: 한국어 감정 태그 품질과 사투리 품질은 문서로 확인되지 않습니다. v3/v4 계열은 일반 TTS의 멀티 컨텍스트 WebSocket이 아니라 Text-to-Dialogue WebSocket을 써야 합니다.
2. **2순위 후보: Google Gemini TTS** (Gemini 3.1 Flash TTS / 3.8 Flash·Flash-Lite TTS, Cloud TTS의 Gemini-TTS)
   - 자연어 연기 지시(스타일, 억양, 속도, 톤)와 대괄호 오디오 태그(3.1 기준 200개 이상)를 쓸 수 있고, 한국어(ko-KR)는 GA입니다. 멀티 화자 대화를 기본으로 지원합니다.
   - 단점: 3.x 모델은 Preview이고, 스트리밍 지원 범위와 첫 음성 지연이 문서로 확인되지 않습니다(실측 필요). 2027-01-01부터 3.8 Flash TTS 단가가 약 2배로 오릅니다.
3. **한국어 특화 후보: Typecast** (ssfm-v30/v31)
   - 감정 프리셋 7종과 강도(0.0~2.0)를 지원합니다. 앞뒤 대사(`previous_text`/`next_text`)를 넣으면 문맥으로 감정을 추론하는 Smart Emotion도 있는데, **대본 리허설과 구조적으로 가장 잘 맞습니다**. 스트리밍 TTFB는 공급사 주장 170~200ms입니다. 경상도 사투리 캐릭터(용식, 정봉, 개나리)가 웹 서비스에 있습니다.
   - 단점: 사투리 캐릭터를 API(ssfm-v30/v31)로 호출할 수 있는지 확인하지 못했습니다. 감정은 프리셋 7종이라 "비꼼"이나 "공포" 같은 세밀한 지시는 약합니다.
4. **안정적인 기준선(baseline): Azure Neural/HD TTS**
   - SSML `mstts:express-as`로 스타일을 지정합니다. 다만 한국어에서 스타일을 지원하는 보이스는 일부입니다(제3자 집계: 5개, 그중 4개 Preview). 연기 표현력보다는 비교 기준과 폴백으로 둡니다.

### 제외 또는 보류할 후보와 이유

- **OpenAI gpt-4o-mini-tts**: tts-1/tts-1-hd와 함께 **2027-01-06 종료 예정**이고, 대체 모델 gpt-realtime-2.1-mini는 `/v1/audio/speech`를 지원하지 않는다고 보도됐습니다. 신규 설계에는 넣지 않는 것을 권장합니다. Realtime API로 "대사 낭독"을 하는 방식은 대사를 그대로 읽는다는 보장이 없어서 별도 검토가 필요합니다.
- **Supertone (Sona API, Supertonic)**: 공식 "service discontinuation" 공지(2026-07-15 갱신)가 있고, Supertonic GitHub 저장소는 "archived, development and support have ended" 상태입니다. 신규 도입은 제외합니다.
- **Fish Audio S1**: 2026-12-31에 퇴역하고 s2.1-pro로 전환됩니다. 검토하려면 s2.1-pro로 해야 합니다.
- **Naver CLOVA Voice**: 감정 파라미터를 쓸 수 있는 화자가 일부뿐이고, 1회 호출에 2,000자, 문장당 200자 제한이 있습니다. 호출하지 않아도 기본 요금이 나옵니다. 스트리밍 여부는 확인하지 못했습니다. 한국어 표준어 품질 비교용으로만 둡니다.

### 이유 요약

- PROVE의 핵심 요구는 "대사마다 감정 지시"와 "1초 안에 첫 음성"입니다. 두 조건을 **공식 문서상 함께 충족한다고 주장하는 곳**은 ElevenLabs(v4 Turbo + 오디오 태그 + WebSocket)뿐입니다. Gemini와 Typecast는 각각 지연(Gemini)과 감정 세밀도(Typecast)가 실측 대상입니다.
- 사투리는 **어떤 공급사도 문서로 보장하지 않습니다**. 접근은 (a) 사투리 화자 프리셋(Typecast), (b) 부산 화자 음성 클로닝(ElevenLabs, Typecast, Qwen3-TTS), (c) 자연어로 억양 지시(Gemini, ElevenLabs v4)의 세 갈래입니다. 셋 모두 §4 청취 테스트로 판정해야 합니다.

---

## 2. 비교표

> 표의 기호: [원문] / [공식·발췌] / [3자] / [미확인]. 근거 URL은 §3 후보별 메모와 §6 출처에 있습니다.

| 항목 | ElevenLabs (v4 Turbo / v4 / v3 / Flash v2.5) | Google Gemini TTS (3.1 Flash / 3.8 Flash·Lite) | Google Chirp 3 HD | Azure Neural / HD | OpenAI gpt-4o-mini-tts | Typecast (ssfm-v30/v31) | Naver CLOVA Voice Premium | Supertone | Qwen3-TTS (오픈소스) |
|---|---|---|---|---|---|---|---|---|---|
| 감정·스타일 제어 | 인라인 오디오 태그(v3/v4/v4 Turbo). Flash에는 태그 없음 [공식·발췌] | 자연어 스타일 프롬프트 + 대괄호 태그(3.1: 200개 이상). 3.8은 `speech_metadata.style` [공식·발췌] | 감정 태그 없음. 속도와 쉼 정도 [미확인] | SSML `express-as` 스타일과 강도. 한국어는 일부 보이스만 [공식·발췌]/[3자] | 자연어 `instructions` [공식·발췌] | 프리셋 7종(normal, happy, sad, angry, whisper, toneup, tonedown)과 강도, Smart(앞뒤 문맥) [공식·발췌] | `emotion`, `emotion-strength`(0~2). 지원 화자 6종 [공식·발췌] | (서비스 종료) | 자연어 instruct, VoiceDesign [원문] |
| 한국어 보이스 수와 다양성 | 라이브러리 기준 한국어 119개(3자 집계), 클로닝 가능 [3자] | Chirp 3 HD 계열 보이스 30종을 공유 [공식·발췌] | 30종 스타일, ko-KR 지원 [공식·발췌] | ko-KR 약 10개 + HD(SunHi, Hyunsu) + MAI-Voice Junho [공식·발췌]/[3자] | 내장 13종(언어 공통, 한국어 전용 아님) [공식·발췌] | 웹 기준 500개 이상 캐릭터. API에서 쓸 수 있는 수는 [미확인] | 전체 100종(5개 언어 합산) [공식·발췌] | – | 프리셋 9종 중 한국어는 Sohee(여) 1종, 3초 클로닝 [원문] |
| 사투리 근거 | "Beomjin - Gyeongsang-do Dialect" 등 라벨(3자 목록). 품질 [미확인] | "accent"를 자연어로 지시 가능하다는 일반 서술뿐. 한국 방언 예시 없음 [공식·발췌] | 없음 | 없음 | 없음 | 경상도 캐릭터 용식, 정봉, 개나리(웹). API에서 쓸 수 있는지 [미확인] | 사투리 화자 확인 못 함 | – | 방언 프로필은 중국어(베이징, 쓰촨)만 [원문] |
| 스트리밍과 첫 음성 | v4 Turbo 추론 중앙값 약 100ms, 첫 음성 약 150ms(WS). Flash 약 75ms(추론). v3는 실시간에 부적합 [공식·발췌] | 3.1 Flash 스트리밍은 [3자]. 3.8 TTFA [미확인] | 양방향 스트리밍 지원(Chirp 3 HD 전용) [공식·발췌] | SDK가 WebSocket을 쓰고 입력 텍스트 스트리밍 지원. SLA 없음 [공식·발췌] | 스트리밍 지원. 지연 수치 [미확인] | 스트리밍 TTFB 약 170~200ms(공급사 주장) [공식·발췌] | [미확인] | – | 첫 패킷 97ms(0.6B)/101ms(1.7B), 자체 보고 [원문] |
| 가격 | Flash/Turbo $0.05, Multilingual v2/v3 $0.10, v4 $0.08, v4 Turbo $0.04 (/1K자) [공식·발췌]/[3자] | 3.8 Flash: 입력 $0.50, 출력 $9/1M 토큰(~2026-12-31), 2027-01-01부터 $1/$18. 3.8 Lite 출력 $6. 3.1 Flash 입력 $1, 출력 $20 [공식·발췌]/[3자] | $30/1M자(일본어 페이지에는 $16, 불일치) [공식·발췌] | 1M자 단위 과금. 금액은 [미확인] | 텍스트 입력 $0.60, 오디오 출력 $12/1M 토큰. 분당 약 $0.015(추정) [공식·발췌]/[3자] | Lite $15/월(200K 크레딧), 초과 $0.09/1K, 1자 = 1크레딧 [공식·발췌] | 월 100만 자 포함, 초과분 1,000자 단위. 금액 [미확인], 기본료 있음 [공식·발췌] | – | 무료(Apache-2.0). GPU 비용 별도 [원문] |
| 상업 이용, 클로닝 | 무료 플랜은 비상업. 유료 플랜은 상업 라이선스(Beta 제외). 클로닝은 권리 보유 음성만 [공식·발췌] | SynthID 워터마크(3.1) [공식·발췌] | – | Custom Neural Voice와 Personal Voice는 별도 과금 [공식·발췌] | AI 음성임을 고지할 의무. Custom Voices는 자격 고객만 [공식·발췌] | API는 퀵클로닝만. Lite 50슬롯 [공식·발췌] | – | – | 상업 이용 가능(Apache-2.0) [원문]/[3자] |
| 모바일·WebSocket | TTS WS(Flash/Multilingual), Text-to-Dialogue WS(v3/v4) [공식·발췌] | gRPC 양방향 스트리밍(Cloud TTS), Gemini API stream [공식·발췌] | 양방향 스트리밍 [공식·발췌] | Speech SDK(JS) WebSocket. RN 공식 예제 없음 [공식·발췌] | HTTP 스트리밍 [공식·발췌] | REST와 `/v1/text-to-speech/stream` [공식·발췌] | REST `/tts` [공식·발췌] | – | 자체 호스팅. vLLM-Omni는 오프라인 추론만 [원문] |
| 상태와 리스크 | v3는 실시간 부적합. Turbo v2/v2.5는 deprecated 보도 [3자] | 3.x는 Preview | Preview/GA 표기가 문서마다 다름 | 안정 | **2027-01-06 종료** | 자사 비교글이 많아 편향 가능 | 단가 비공개 | **서비스 종료 공지, 저장소 아카이브** | 직접 운영 부담 |

---

## 3. 후보별 메모

### 3.1 ElevenLabs

- **모델 구성**
  - Eleven v4와 v4 Turbo가 2026-09-28에 출시됐습니다. v4 Turbo는 음성 에이전트와 실시간용이고, 둘 다 90개 이상 언어를 지원합니다. [공식·발췌] https://elevenlabs.io/docs/changelog/2026/9/28 , [3자] https://techcrunch.com/2026/09/28/elevenlabs-new-v4-speech-model-supports-more-expression-control-and-90-languages/
  - v3는 70개 이상 언어를 지원하지만, 공식 도움말에 "실시간·대화형에는 부적합하니 Flash/Turbo를 쓰라"고 적혀 있습니다. [공식·발췌] https://elevenlabs.io/docs/help-center/product/core-capabilities/text-to-speech/what-is-eleven-v3-alpha
  - 요청당 문자 한도: v3 5,000자, v3 Conversational 10,000자, Flash v2.5 40,000자, Multilingual v2 10,000자. [공식·발췌] https://elevenlabs.io/docs/overview/models.md
  - Multilingual v2는 29개, Flash v2.5는 32개 언어를 지원합니다. 검색 발췌만으로는 한국어가 포함되는지 직접 확인하지 못했습니다 [미확인]. 다만 ElevenLabs 한국어 TTS 페이지가 있습니다. https://elevenlabs.io/text-to-speech/korean
- **감정 제어**
  - 오디오 태그는 감정(`[curious]`, `[crying]` 등), 전달 방식(`[whispers]`, `[shouts]`), 인간 반응의 세 부류로 나뉩니다. Eleven v4, v4 Turbo, v3에서 동작합니다. [공식·발췌] https://elevenlabs.io/docs/help-center/product/core-capabilities/text-to-speech/how-do-audio-tags-work-with-eleven-v3-and-v4
  - 비꼼 예시는 `[sarcastically]`입니다. [공식·발췌] https://elevenlabs.io/blog/elevenlabs-audio-tags-list
  - 한국어 텍스트에서 태그가 얼마나 잘 따라지는지는 문서에 없습니다. [미확인] → 실측 대상입니다.
  - 자연어 프롬프트로 억양(accent)까지 바꿀 수 있지만 "결과가 매번 다를 수 있다"는 한국어 문서 서술이 있습니다. [공식·발췌] https://elevenlabs.io/docs/ko/eleven-creative/playground/text-to-speech.md
- **지연**
  - Flash 모델은 짧은 입력에서 추론 약 75ms입니다(네트워크 제외, 내부 측정). [공식·발췌] https://elevenlabs.io/docs/ko/eleven-api/concepts/latency
  - 측정 방법 문서에는 Flash v2.5 서버측 중앙값이 약 100ms로 나옵니다. [공식·발췌] https://elevenlabs.io/docs/ko/eleven-api/concepts/latency-methodology.md
  - v4 Turbo: 추론 중앙값 약 100ms, WebSocket 기준 첫 음성 중앙값 약 150ms. [공식·발췌] https://elevenlabs.io/blog/eleven-v4-turbo-in-elevenagents , [3자] https://www.digitalapplied.com/blog/eleven-v4-turbo-voice-agents-latency-pricing
  - 모두 공급사 수치이고 한국(서울)에서의 왕복 시간은 포함되지 않았습니다.
- **WebSocket**
  - 멀티 컨텍스트 TTS WebSocket은 `eleven_v3`를 지원하지 않습니다. 연결당 동시 컨텍스트는 5개입니다. [공식·발췌] https://elevenlabs.io/docs/eleven-api/guides/how-to/websockets/multi-context-web-socket.md
  - v3/v4는 Text-to-Dialogue WebSocket을 씁니다(model_id가 eleven_v3 또는 eleven_v4로 시작해야 하고, 기본값은 eleven_v3_conversational). [공식·발췌] https://elevenlabs.io/docs/api-reference/text-to-dialogue/ttd-multi-websocket
  - 실사용 보고: eleven_v3로 multi-stream-input에 연결하면 403이 납니다. [3자] https://community.livekit.io/t/elevenlabs-eleven-v3-with-livekit-agents-js-plugin-fails-with-websocket-403/1007
  - PROVE에서 배역 여러 명을 한 연결로 다루려면 **멀티 컨텍스트(Flash)** 또는 **Text-to-Dialogue(v4 계열)** 중 하나를 골라야 합니다.
- **가격**
  - Flash/Turbo $0.05/1K자, Multilingual v2/v3 $0.10/1K자. [공식·발췌] https://elevenlabs.io/pricing/api
  - v4 $0.08, v4 Turbo $0.04/1K자. 공식 가격 페이지 발췌이지만 일부는 제3자 정리라 [공식·발췌/3자] 혼재입니다. https://elevenlabs.io/pricing/api , https://www.eesel.ai/blog/en/eleven-v4-pricing.md
- **약관**
  - 무료 플랜은 비상업 용도만 허용됩니다. [공식·발췌] https://elevenlabs.io/terms-of-use
  - 유료 플랜은 상업 라이선스를 포함합니다(Beta 서비스 제외). [공식·발췌] https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform.md
  - 클로닝은 본인 음성이나 공유 권한이 있는 음성만 가능합니다. [공식·발췌] https://elevenlabs.io/terms-of-use
  - 검증 절차의 세부 내용은 [미확인]입니다.
- **사투리**
  - 제3자 목록에 "Beomjin - Gyeongsang-do Dialect"(남) 등 gyeongsang 라벨이 붙은 보이스가 있습니다. [3자] https://www.famulor.io/voices/elevenlabs/languages/ko
  - 한국어 보이스는 119개로 집계됩니다. [3자] https://json2video.com/ai-voices/elevenlabs/languages/korean/?page=3
  - 품질은 [미확인]입니다. 라이브러리 보이스는 사용자가 올린 것이라 품질 편차가 큽니다(일반론, 미검증).

### 3.2 OpenAI (gpt-4o-mini-tts → Realtime)

- **감정 제어**: 자연어 `instructions`로 억양, 톤, 감정을 지시합니다. [공식·발췌] https://developers.openai.com/api/docs/models/gpt-4o-mini-tts , https://openai.com/blog/introducing-our-next-generation-audio-models
- **보이스**: 내장 13종입니다. [공식·발췌] https://developers.openai.com/api/docs/guides/text-to-speech
- **가격**: 텍스트 입력 $0.60/1M 토큰, 오디오 출력 $12/1M 토큰. [공식·발췌] https://developers.openai.com/api/docs/models/gpt-4o-mini-tts
  - 분당 약 $0.015라는 수치는 언론 추정입니다. [3자] https://venturebeat.com/ai/openais-new-voice-ai-models-gpt-4o-transcribe-let-you-add-speech-to-your-existing-text-apps-in-seconds/
- **입력 한도**: 2,000 토큰. 기본 스냅샷은 2025-12-15입니다. [공식·발췌] https://developers.openai.com/api/docs/models/gpt-4o-mini-tts.md
- **약관**: AI 음성임을 최종 사용자에게 분명히 알려야 합니다. [공식·발췌] https://developers.openai.com/api/docs/guides/text-to-speech , https://openai.com/policies/service-terms/
  - Custom Voices는 자격을 갖춘 고객에게만 제공됩니다. [공식·발췌] https://developers.openai.com/blog/updates-audio-models
- **치명적 리스크**: gpt-4o-mini-tts(두 스냅샷 모두)와 tts-1, tts-1-hd가 2027-01-06에 종료됩니다. 대체 모델은 gpt-realtime-2.1-mini입니다. [공식·발췌] https://developers.openai.com/api/docs/deprecations
  - 대체 모델이 `/v1/audio/speech`를 지원하지 않는다는 보도가 있습니다. [3자] https://mixed-news.com/en/openai-tts-replacement-gpt-realtime-2-1-mini-audio-speech-not-supported/
- **한국어 품질과 사투리**: 문서 근거가 없습니다. [미확인]

### 3.3 Google: Gemini TTS / Chirp 3 HD

- **Gemini-TTS (Cloud TTS)**
  - ko-KR은 GA입니다. [공식·발췌] https://docs.cloud.google.com/text-to-speech/docs/gemini-tts
  - 스타일은 `prompt` 필드에 자연어로 넣고("Say the following in a curious way"), 텍스트 안에 `[laughs]`, `[sigh]`, `[extremely fast]` 같은 태그를 쓸 수 있습니다. [공식·발췌] 같은 URL
  - 스타일, 억양, 속도, 톤을 자연어로 제어할 수 있다고 되어 있습니다. [공식·발췌] https://ai.google.dev/gemini-api/docs/speech-generation
  - 한국 방언 예시는 없습니다. [미확인]
- **Gemini 3.1 Flash TTS (2026-04-15 출시)**
  - 오디오 태그 200개 이상, 70개 이상 언어, 멀티 화자, SynthID 워터마크. API ID는 `gemini-3.1-flash-tts-preview`입니다. [공식·발췌] https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-tts , https://cloud.google.com/blog/products/ai-machine-learning/gemini-3-1-flash-tts-on-google-cloud/
  - 입력 8,192 토큰, 출력 16,384 토큰. [공식·발췌] https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-tts-preview?hl=ko
  - 스트리밍(`stream=True`)은 [3자]입니다. https://dev.to/jangwook_kim_e31e7291ad98/gemini-31-flash-tts-production-api-guide-for-developers-37ff
- **Gemini 3.8 Flash TTS / Flash-Lite TTS**
  - Flash는 표현력 중심, Flash-Lite는 저지연·고처리량용입니다. 스키마가 같아서 모델 이름만 바꾸면 됩니다. [공식·발췌] https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash-tts , https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash-lite-tts
  - `speech_metadata`(speaker, style)를 쓰고, text는 글자 그대로 읽힙니다(verbatim). [공식·발췌] 같은 URL
  - Hume AI 품질 지수 1·2위라는 서술이 있습니다. [공식·발췌] https://deepmind.google/models/gemini-audio/speech-generation/
  - TTFA 수치는 없고, 포럼에 질문만 있습니다. [미확인] https://discuss.ai.google.dev/t/gemini-3-8-flash-lite-tts-time-to-first-audio-for-live-phone-agents/198477
- **가격** [공식·발췌, 표가 깨져 일부 불확실] https://cloud.google.com/text-to-speech/pricing
  - 3.8 Flash TTS: 입력 $0.50, 출력 $9.00/1M 토큰(2026-12-31까지). 2027-01-01부터 $1.00/$18.00.
  - 3.8 Flash-Lite: 출력 $6.00/1M(2026년 말까지).
  - 오디오 1초 = 25 토큰.
    - (계산) 출력 $18/1M 기준: 25 × 60 = 1,500 토큰/분 → 분당 약 $0.027.
    - (계산) $9 기준이면 분당 약 $0.0135.
  - 3.1 Flash: 입력 $1, 출력 $20/1M. [3자] https://cloudprice.net/models/gemini-3.1-flash-tts-preview
- **Chirp 3 HD**
  - ko-KR을 지원합니다. 양방향 스트리밍은 Chirp 3 HD만 가능하고, 출력은 PCM, OGG_OPUS, MULAW, ALAW입니다. [공식·발췌] https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd , https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-streaming
  - 스타일은 30종입니다. [공식·발췌] https://docs.cloud.google.com/text-to-speech/docs/voices
  - 감정 태그는 확인하지 못했습니다. 연기 용도로는 약합니다(추정).
  - 가격 $30/1M자(일본어 페이지는 $16, 불일치). [공식·발췌] https://cloud.google.com/text-to-speech/pricing , https://cloud.google.com/text-to-speech/pricing?hl=ja

### 3.4 Azure AI Speech

- **한국어 보이스**: SunHi, InJoon, Hyunsu, HyunsuMultilingual, BongJin, GookMin, JiMin, SeoHyeon, SoonBok, YuJin. [3자] https://docs.signalwire.com/voice/tts/azure
  - HD 보이스: `ko-KR-Hyunsu:DragonHDLatestNeural`, SunHi HD. [공식·발췌] https://docs.azure.cn/en-us/ai-services/speech-service/high-definition-voices
  - MAI-Voice-2-Flash: ko-KR-Junho(남). happy, sad, excited 등 스타일이 있고 텍스트를 보고 감정을 자동으로 맞춥니다. [공식·발췌] https://learn.microsoft.com/azure/ai-services/speech-service/mai-voices
- **감정**: SSML `mstts:express-as`의 style과 styledegree를 씁니다. 스타일 값이 잘못되면 요소 전체가 무시되고 중립으로 읽습니다. [공식·발췌] https://learn.microsoft.com/en-za/Azure/ai-services/speech-service/speech-synthesis-markup-voice
  - 한국어에서 스타일을 쓸 수 있는 보이스는 5개이고 그중 4개가 Preview라는 집계가 있습니다. [3자, 경쟁사] https://typecast.ai/kr/learn/?p=7999
  - 보이스별 스타일 표는 공식 언어 지원 페이지에 있으나 본문을 열지 못했습니다. [미확인] https://learn.microsoft.com/azure/ai-services/speech-service/language-support?tabs=tts
- **지연**: 첫 바이트 지연을 따로 측정할 수 있습니다. 연결을 미리 열고 재사용하라고 권장하고, JS SDK는 입력 텍스트 스트리밍을 지원합니다. SLA는 없습니다. [공식·발췌] https://learn.microsoft.com/en-gb/azure/ai-services/speech-service/how-to-lower-speech-synthesis-latency
- **가격**: Neural과 Neural HD를 1M자 단위로 과금합니다. 검색 발췌에서는 금액 칸이 "$-"로 나와 [미확인]입니다. 무료 0.5M자/월 표기도 출처마다 다릅니다. [공식·발췌] https://azure.microsoft.com/en-us/pricing/details/speech/
- **React Native**: 공식 예제를 찾지 못했습니다. [미확인]

### 3.5 Naver CLOVA Voice (Premium)

- **API**: `POST /tts`로 화자, 속도, 감정 등을 파라미터로 넘깁니다. [공식·발췌] https://api.ncloud-docs.com/docs/ai-naver-clovavoice-ttspremium
- **감정 강도**: `emotion-strength` 0~2를 쓸 수 있는 화자는 vara, vmikyung, vdain, vyuna, vgoeun, vdaeseong입니다. nara는 분노(3)를 지원하지 않습니다. [공식·발췌] 같은 URL
- **제한**: 1회 호출 최대 2,000자, 문장당 200자. [공식·발췌] 같은 URL
- **보이스 수**: 100종입니다(한국어, 영어, 중국어, 일본어, 스페인어 합산). [공식·발췌] https://m.ncloud.com/product/aiService/clovaVoice
- **요금**: 월 1,000,000자가 포함되고 초과분은 1,000자 단위로 과금합니다. 원화 금액은 발췌에서 확인되지 않았습니다 [미확인]. 호출하지 않아도 기본 요금이 발생합니다. [공식·발췌] https://m.ncloud.com/product/aiService/clovaVoice , https://guide.ncloud-docs.com/docs/clovavoice-spec
- **스트리밍, WebSocket, 사투리 화자**: 확인하지 못했습니다. [미확인]
- **평가**: 표준어 낭독 품질은 한국 특화 업체라 강점일 수 있지만, 감정 종류가 제한적이고 지연 정보가 없습니다.

### 3.6 Typecast (Neosapience)

- **모델**: ssfm-v30은 37개 언어를 지원하고 한국어가 포함됩니다. ssfm-v31도 있습니다. [공식·발췌] https://typecast.ai/docs/models?lang=en , https://typecast.ai/docs/changelog
- **감정**
  - 프리셋은 normal, happy, sad, angry, whisper, toneup, tonedown입니다. [공식·발췌] https://typecast.ai/docs/api-reference/text-to-speech/text-to-speech
  - 강도는 0.0~2.0입니다. [공식·발췌] https://typecast.ai/kr/learn/typecast-api-ssfm-v30-smart-emotion/
  - Smart 모드는 `previous_text` → `text` → `next_text`의 흐름을 보고 감정을 추론합니다. **대본 리허설에 그대로 쓸 수 있는 구조**입니다. [공식·발췌] https://typecast.ai/docs/api-reference/text-to-speech
- **스트리밍**: `POST /v1/text-to-speech/stream`이 2026년 4월에 추가됐습니다. [공식·발췌] https://typecast.ai/docs/changelog.md
  - TTFB는 약 200ms라는 표기와 170ms라는 표기가 함께 있습니다(공급사 주장). [공식·발췌] https://typecast.ai/developers/api/ , https://typecast.ai/kr/learn/?p=7999
- **가격**: Free 30K 크레딧/월(동시 요청 2), Lite $15/월(200K 크레딧, 초과 $0.09/1K, 동시 요청 5, Instant Cloning 50슬롯), Plus $280/월~. 1자 = 1크레딧입니다. [공식·발췌] https://typecast.ai/pricing/api/
- **클로닝**: API에서는 퀵클로닝만 됩니다. 웹에서 만든 클론은 API에서 쓸 수 없습니다. [공식·발췌] https://typecast.ai/kr/developers/api/
- **상업 이용 약관**: 원문을 확인하지 못했습니다. [미확인]
- **사투리**
  - 경상도 캐릭터로 용식, 정봉(청년), 개나리(여)가 있고, 충청도 박창수, 전라도 곽두필도 있습니다. [공식 블로그·발췌] https://typecast.ai/kr/learn/reels-dubbing-dialect-top3/ , https://typecast.ai/kr/learn/introducing-characters-speaking-in-different-dialects/
  - **이 캐릭터들을 ssfm-v30/v31 API로 쓸 수 있는지는 [미확인]**입니다. 프로토타입 첫 작업으로 `GET voices?model=ssfm-v31` 결과에 포함되는지 확인해야 합니다.
- **주의**: 한국어 비교글 대부분이 Typecast 자사 블로그라 편향 가능성이 있습니다.

### 3.7 Supertone (Sona API, Supertonic)

- 공식 "Supertone service discontinuation" 공지가 있습니다(Last updated: 2026-07-15). [공식·발췌] https://www.supertone.ai/ko/sunset
- Supertonic 저장소: "This repository is archived. Development and support have ended." [원문] https://github.com/supertone-inc/supertonic
  - Supertonic 3은 31개 언어(ko 포함)를 지원하고, 고정 프리셋 보이스이며, 감정 제어는 없습니다. 코드는 MIT, 모델은 OpenRAIL-M입니다. [원문] 같은 URL
  - 한국어 CER 3.26(Minimax-MLS-test, 자체 보고). [원문] 같은 URL
- **판단**: 서비스가 끝났으므로 제외합니다. Supertonic 3을 온디바이스 저지연 폴백으로 쓰는 안은 있지만, 감정 연기가 되지 않아 PROVE의 핵심 요구에 맞지 않습니다.

### 3.8 그 밖의 상용 후보

- **MiniMax Speech 2.8 (HD/Turbo)**
  - 인라인 태그 `(laughs)`, `(sighs)`가 있고, 감정 파라미터는 7종이라는 정리가 있습니다. [3자] https://invideo.io/blog/minimax-ai-voice-models/ , https://blogs.novita.ai/minimax-speech-2-8-series-on-novita/
  - 가격은 Turbo $60, HD $100/1M자(리셀러 기준)입니다. [3자]
  - **한·중·일 문자는 2자로 계산한다**는 표기가 있습니다. [3자] https://www.segmind.com/models/minimax-speech/pricing → 한국어 비용이 사실상 2배가 될 수 있습니다.
  - WebSocket은 `wss://api.minimax.io/ws/v1/t2a_v2`입니다. [3자] https://minimax-ai.chat/?p=328
  - 공식 가격 페이지: https://platform.minimax.io/docs/guides/pricing-speech (본문 미열람)
- **Cartesia Sonic 3 / 3.5 / 3.6**
  - Sonic 3는 42개 언어(ko 포함)를 지원하고, 감정 파라미터와 `[laughter]` 태그가 있습니다. [3자] https://docs.livekit.io/agents/models/tts/cartesia/
  - 지연: 중앙값 약 190ms(공급사) / 166ms(Vapi 측정). [3자] https://invideo.io/blog/cartesia-sonic-ai-voice/
  - 가격 정보는 출처마다 다릅니다. [미확인]
- **Inworld Realtime TTS-2**
  - 한국어를 지원하고, 자연어로 스타일을 지시합니다(`[be happy and upbeat]`). [3자] https://inworld.ai/tts , https://docs.inworld.ai/tts
  - P90 250ms 미만(공급사). 가격은 $10~35/1M자로 출처마다 다릅니다. [미확인]
- **Fish Audio**
  - S1은 2026-12-31에 퇴역하고 s2.1-pro로 전환되며, 감정 태그 문법이 괄호에서 대괄호로 바뀝니다. [공식·발췌] https://docs.fish.audio/developer-platform/models-pricing/pricing-and-rate-limits , https://docs.fish.audio/developer-guide/core-features/emotions
  - 한국어를 지원합니다(S1 기준 13개 언어). [3자] https://openrouter.ai/fish-audio/s1

### 3.9 오픈소스

- **Qwen3-TTS (Alibaba Qwen)** — 오픈소스 1순위
  - 10개 언어(ko 포함)를 지원하고, 스트리밍과 instruct 제어가 됩니다. 1.7B VoiceDesign/CustomVoice/Base, 0.6B 모델이 있습니다. [원문] https://github.com/QwenLM/Qwen3-TTS
  - 첫 패킷 지연 97ms(자체 보고). [원문] 같은 URL, 기술 보고서 https://arxiv.org/abs/2601.15621
  - 한국어 프리셋은 Sohee(여) 1종뿐입니다. 방언 프로필은 중국어(베이징, 쓰촨)만 있습니다. [원문]
  - Base 모델로 3초 클로닝이 되므로, 부산 화자 음성을 레퍼런스로 넣는 실험이 가능합니다.
  - 라이선스는 Apache-2.0입니다. [3자/모델카드 발췌] https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice/blob/main/README.md
  - vLLM-Omni는 현재 오프라인 추론만 지원합니다. [원문]
- **Fun-CosyVoice3-0.5B-2512**
  - 9개 언어(ko 포함)와 중국어 방언 18종 이상을 지원합니다. 양방향 스트리밍(bi-streaming)이 되고 지연은 약 150ms입니다. 라이선스는 Apache-2.0으로 보이며 [3자], 확인이 필요합니다. https://raw.githubusercontent.com/QwenAudio/CosyVoice/main/README.md (검색 발췌)
- **Chatterbox Multilingual (Resemble AI)**
  - 23개 언어(ko 포함), MIT, 감정 강도(`exaggeration`)를 조절할 수 있고, Perth 워터마크가 들어갑니다. [3자/모델카드 발췌] https://huggingface.co/ResembleAI/chatterbox/blob/main/README.md , https://build.nvidia.com/resembleai/chatterbox-multilingual-tts/modelcard
- **Supertonic 3**: §3.7 참고. 아카이브된 상태이고 감정 제어가 없습니다.
- **오픈소스 공통**
  - 한국어 감정과 사투리 품질은 문서 근거가 없습니다. [미확인]
  - 직접 호스팅하면 GPU, 콜드스타트, 서울 리전 배치를 모두 감당해야 합니다.
  - 프로토타입에서는 "상용 대비 품질 상한 확인용"으로만 씁니다.

---

## 4. 사투리 청취 테스트 제안

### 4.1 왜 필요한가

- 사투리 품질을 문서로 보증하는 공급사는 없습니다(§3 참고).
- 입력은 **글로 적은 사투리**("니 와 그라노?", "밥 문나?")입니다. 이때 TTS가 글자는 맞게 읽어도 **억양은 서울말처럼** 나오는 경우가 가장 흔한 실패일 것으로 봅니다(가설, 미검증). 경상 방언은 성조(높낮이)가 의미와 자연스러움에 중요하므로 귀로 판정해야 합니다.

### 4.2 비교할 조건 (블라인드)

- A. 표준어 프리셋 보이스 + 사투리 텍스트 (ElevenLabs, Gemini, Typecast, Azure, CLOVA, Qwen3)
- B. 사투리 화자 프리셋 (Typecast 경상도 캐릭터. API로 쓸 수 있으면 포함), ElevenLabs의 gyeongsang 라벨 보이스
- C. 자연어 억양 지시 (Gemini `prompt`: "부산 사투리 억양으로, 화난 듯이"), ElevenLabs v4 태그나 지시
- D. 부산 화자 음성 클로닝 (ElevenLabs IVC, Typecast 퀵클로닝, Qwen3-TTS Base). 레퍼런스 녹음은 **본인 동의를 받은** 부산 출신 배우의 것으로 합니다.
- R. 기준(앵커): 같은 대사를 부산 출신 배우가 직접 녹음한 것. 상한 기준입니다.
- L. 하한 앵커: 표준어 TTS가 표준어 텍스트를 읽은 것(사투리 없음).

### 4.3 자극(문장)

- 대사 20개 × 감정 4종(분노, 공포, 슬픔, 비꼼) = 80개를 기본으로 하고, 중립 대사 10개를 더합니다.
- 경상 방언 특징이 드러나게 구성합니다.
  - 의문 어미 "~나/~노"
  - "와", "~카이", "~데이", "~예"
  - "문디", "억수로"
  - "아이다", "맞나"
  - 높낮이가 중요한 짧은 문장
- 같은 대사를 표준어로 바꾼 버전도 만들어, 표준어 품질과 사투리 품질을 따로 봅니다.
- 문장은 부산 출신 작가나 배우가 쓰고 검수합니다. AI로 사투리를 생성하지 않습니다.

### 4.4 평가자

- 부산·경남 출신으로 그 지역에 15년 이상 거주한 원어민 최소 12명(성별과 20~50대 연령을 고르게). 가능하면 배우나 연기 전공자를 절반 넣습니다.
- 대조군으로 대구·경북 출신 4명 이상을 둡니다. 경상도 안에서도 "부산 같다"는 판정이 갈리는지 봅니다.
- 별도로 서울·경기 출신 평가자 6명 이상을 두고 "사투리를 모르는 사람이 듣기에도 자연스러운가"를 봅니다.

### 4.5 절차

- 웹 기반 MUSHRA 방식으로 진행합니다. 한 화면에 같은 대사의 조건 A~D, R, L을 무작위 순서로, 이름을 가리고 놓습니다. 시간 제한 없이 반복 재생할 수 있게 합니다.
- 각 샘플을 0~100으로 평가합니다(대안: 5점 MOS).
  1. **사투리 진정성**: "부산 사람이 실제로 이렇게 말한다"
  2. **억양·성조 자연스러움**
  3. **감정 일치도**: 지시한 감정과 맞는가
  4. **발음 정확도**: 글자를 틀리게 읽거나, 건너뛰거나, 반복하는가
  5. **상대역 수용성**: "이 상대와 리허설하겠다"
- 오류 체크리스트(체크박스): 서울 억양으로 들림 / 어미를 틀리게 읽음 / 태그를 소리 내어 읽음 / 소리가 깨짐 / 같은 배역인데 목소리가 달라짐
- 평가 화면마다 R과 L을 숨겨서 넣습니다. R을 90점 미만으로 주거나 L을 50점 넘게 준 평가자는 신뢰도 기준으로 제외합니다(MUSHRA 관례).

### 4.6 분석

- 조건별 평균과 95% 신뢰구간을 구하고, Wilcoxon 부호순위 검정 또는 혼합효과 모델로 비교합니다.
- 평가자 간 일치도는 ICC 또는 Krippendorff α로 봅니다.
- 합격 기준(제안): 사투리 진정성이 R 대비 80% 이상이고, "서울 억양" 체크 비율이 20% 미만인 조건만 출시 후보로 둡니다. 기준값은 팀이 합의해서 정합니다.
- 비용과 시간: 80~90개 샘플 × 6조건은 한 사람당 60분을 넘을 수 있으므로 2세션으로 나눕니다.

### 4.7 윤리와 법

- 클로닝용 녹음은 서면 동의를 받고, 용도와 보관 기간을 명시하고, 공급사의 클로닝 약관을 지킵니다(ElevenLabs·OpenAI 약관 §3 참고).
- 평가 데이터는 익명으로 처리합니다.

---

## 5. 프로토타입에서 실측할 항목

### 5.1 지연 (가장 중요)

1. **TTFA**: 서버가 요청을 보낸 시점부터 첫 오디오 바이트가 도착할 때까지와, 단말에서 첫 소리가 들릴 때까지를 각각 잽니다.
   - 서울 또는 한국 모바일망에서 p50/p95를 측정합니다. 공급사 수치는 대부분 "네트워크 제외"라서 그대로 비교할 수 없습니다.
   - 대사 길이는 짧은 것(10자 이하), 보통(30자), 긴 것(100자 이상)으로 나눠 잽니다.
2. 연결 재사용(WebSocket을 미리 열어 둠)과 매번 새 연결의 차이를 잽니다. Azure는 사전 연결을 권장합니다.
3. 대사 하나를 문장 단위로 나눠 스트리밍할 때 TTFA와 끊김을 봅니다.
4. 리전 차이: Google `global`과 아시아 리전, Azure Korea Central(존재 여부는 확인 필요)을 비교합니다.
5. 전체 예산: STT 종료 → (LLM 불필요, 대본 대사 조회) → TTS 첫 음성까지 1초 이내인지 끝에서 끝까지 잽니다.

### 5.2 품질과 제어

6. 감정 지시가 지켜지는지: 감정 4종 × 공급사별 제어 방식으로 같은 대사를 생성하고, 내부 청취자 3명이 빠르게 판정합니다(§4의 축소판).
7. 태그나 지시가 새는지: 태그가 소리로 읽히거나 지시문이 발화되는 비율.
8. 배역 구분: 4~6명 배역에 보이스를 배정했을 때 청취자가 화자를 맞히는 정확도와, 같은 배역의 대사 간 일관성.
9. 한국어 텍스트 처리 오류: 숫자, 영어 섞임, 말줄임표, 감탄사("하...", "흐윽")를 어떻게 읽는지, 건너뛰거나 반복하는 비율.
10. 사투리 1차 선별: §4 본 테스트 전에 내부의 부산 출신 1~2명이 후보를 줄입니다.

### 5.3 비용과 운영

11. 리허설 1분당 실제 비용: 한국어 대사의 분당 글자 수를 실측하고, 공급사별 과금 단위(문자, 크레딧, 오디오 토큰)로 환산합니다. MiniMax의 한글 2배 계산 여부도 확인합니다.
12. 동시 요청 한도와 레이트 리밋(Typecast Lite는 동시 5, Supertone은 해당 없음)과 429가 나는 빈도.
13. 캐싱 효과: 같은 대본을 반복 리허설하면 같은 대사가 다시 나옵니다. 사전 생성 + 캐시로 TTFA를 0에 가깝게 만들 수 있는지, 약관상 캐시 보관이 허용되는지 확인합니다.
14. 모바일 재생: Expo 환경에서 PCM/Opus 청크를 스트리밍 재생할 수 있는지와 재생 지연. API 키는 단말에 두지 않고 백엔드 프록시를 거치게 하고, 그때 늘어나는 지연을 잽니다.
15. 공급사 수명 리스크: 모델 deprecation 일정(OpenAI 2027-01-06, Fish S1 2026-12-31, Gemini 3.x Preview, Google 가격 인상 2027-01-01)을 추적합니다.

### 5.4 우선 실험 조합 (제안)

- ElevenLabs v4 Turbo(Text-to-Dialogue WS) / Flash v2.5(멀티 컨텍스트 WS)
- Gemini 3.8 Flash-Lite TTS / 3.1 Flash TTS (스트리밍)
- Typecast ssfm-v31 (stream, Smart Emotion)
- 기준선: Azure HD(Hyunsu/SunHi) 또는 MAI-Voice Junho
- 오픈소스 상한 확인용: Qwen3-TTS 1.7B (instruct + 부산 화자 클로닝)

---

## 6. 출처

### 직접 열람 [원문]
- Supertonic README(아카이브 공지, 언어, 라이선스): https://github.com/supertone-inc/supertonic (raw: https://raw.githubusercontent.com/supertone-inc/supertonic/main/README.md)
- Qwen3-TTS README: https://github.com/QwenLM/Qwen3-TTS (raw: https://raw.githubusercontent.com/QwenLM/Qwen3-TTS/main/README.md)

### ElevenLabs
- 모델: https://elevenlabs.io/docs/overview/models.md
- v3 실시간 부적합: https://elevenlabs.io/docs/help-center/product/core-capabilities/text-to-speech/what-is-eleven-v3-alpha
- 지연: https://elevenlabs.io/docs/ko/eleven-api/concepts/latency , https://elevenlabs.io/docs/ko/eleven-api/concepts/latency-methodology.md
- v4 changelog: https://elevenlabs.io/docs/changelog/2026/9/28 · v4 Turbo: https://elevenlabs.io/blog/eleven-v4-turbo-in-elevenagents · v4 문서: https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4
- 오디오 태그: https://elevenlabs.io/docs/help-center/product/core-capabilities/text-to-speech/how-do-audio-tags-work-with-eleven-v3-and-v4 , https://elevenlabs.io/blog/elevenlabs-audio-tags-list
- WebSocket: https://elevenlabs.io/docs/eleven-api/guides/how-to/websockets/multi-context-web-socket.md , https://elevenlabs.io/docs/api-reference/text-to-dialogue/ttd-multi-websocket
- 가격: https://elevenlabs.io/pricing/api
- 약관: https://elevenlabs.io/terms-of-use , https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform.md
- 한국어 페이지: https://elevenlabs.io/text-to-speech/korean · 한국어 프롬프트 문서: https://elevenlabs.io/docs/ko/eleven-creative/playground/text-to-speech.md
- [3자] https://techcrunch.com/2026/09/28/elevenlabs-new-v4-speech-model-supports-more-expression-control-and-90-languages/ · https://www.digitalapplied.com/blog/eleven-v4-turbo-voice-agents-latency-pricing · https://www.eesel.ai/blog/en/eleven-v4-pricing.md · https://community.livekit.io/t/elevenlabs-eleven-v3-with-livekit-agents-js-plugin-fails-with-websocket-403/1007 · https://www.famulor.io/voices/elevenlabs/languages/ko · https://json2video.com/ai-voices/elevenlabs/languages/korean/?page=3

### OpenAI
- 모델: https://developers.openai.com/api/docs/models/gpt-4o-mini-tts
- 가이드: https://developers.openai.com/api/docs/guides/text-to-speech
- 지원 중단: https://developers.openai.com/api/docs/deprecations
- 음성 업데이트: https://developers.openai.com/blog/updates-audio-models
- 출시 글: https://openai.com/blog/introducing-our-next-generation-audio-models
- 서비스 약관: https://openai.com/policies/service-terms/
- [3자] https://mixed-news.com/en/openai-tts-replacement-gpt-realtime-2-1-mini-audio-speech-not-supported/ · https://venturebeat.com/ai/openais-new-voice-ai-models-gpt-4o-transcribe-let-you-add-speech-to-your-existing-text-apps-in-seconds/

### Google
- Gemini-TTS: https://docs.cloud.google.com/text-to-speech/docs/gemini-tts
- Chirp 3 HD: https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd
- 양방향 스트리밍: https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-streaming
- 보이스: https://docs.cloud.google.com/text-to-speech/docs/voices
- 가격: https://cloud.google.com/text-to-speech/pricing , https://cloud.google.com/text-to-speech/pricing?hl=ja
- Gemini API 음성 생성: https://ai.google.dev/gemini-api/docs/speech-generation
- 3.1 Flash TTS: https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-tts-preview?hl=ko , https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-tts , https://cloud.google.com/blog/products/ai-machine-learning/gemini-3-1-flash-tts-on-google-cloud/
- 3.8 Flash TTS: https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash-tts , https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash-lite-tts
- DeepMind 음성 생성: https://deepmind.google/models/gemini-audio/speech-generation/
- 포럼: https://discuss.ai.google.dev/t/gemini-3-8-flash-lite-tts-time-to-first-audio-for-live-phone-agents/198477
- [3자] https://cloudprice.net/models/gemini-3.1-flash-tts-preview · https://dev.to/jangwook_kim_e31e7291ad98/gemini-31-flash-tts-production-api-guide-for-developers-37ff

### Azure
- SSML: https://learn.microsoft.com/en-za/Azure/ai-services/speech-service/speech-synthesis-markup-voice
- 언어 지원: https://learn.microsoft.com/azure/ai-services/speech-service/language-support?tabs=tts
- HD 보이스: https://docs.azure.cn/en-us/ai-services/speech-service/high-definition-voices
- MAI 보이스: https://learn.microsoft.com/azure/ai-services/speech-service/mai-voices
- 지연 줄이기: https://learn.microsoft.com/en-gb/azure/ai-services/speech-service/how-to-lower-speech-synthesis-latency
- 가격: https://azure.microsoft.com/en-us/pricing/details/speech/
- HD 업데이트: https://techcommunity.microsoft.com/t5/microsoft-foundry-blog/azure-speech-neural-hd-text-to-speech-recent-voice-updates/ba-p/4505380
- [3자] https://docs.signalwire.com/voice/tts/azure · https://json2video.com/ai-voices/azure/voices/ko-kr-injoonneural

### Naver CLOVA Voice
- TTS Premium API: https://api.ncloud-docs.com/docs/ai-naver-clovavoice-ttspremium
- 상품 페이지: https://m.ncloud.com/product/aiService/clovaVoice
- 사양: https://guide.ncloud-docs.com/docs/clovavoice-spec

### Typecast
- 모델: https://typecast.ai/docs/models?lang=en
- 변경 이력: https://typecast.ai/docs/changelog
- TTS API: https://typecast.ai/docs/api-reference/text-to-speech , https://typecast.ai/docs/api-reference/text-to-speech/text-to-speech
- 개발자 페이지: https://typecast.ai/developers/api/ , https://typecast.ai/kr/developers/api/
- API 가격: https://typecast.ai/pricing/api/
- SSFM 3.0 Smart Emotion: https://typecast.ai/kr/learn/typecast-api-ssfm-v30-smart-emotion/
- 사투리 캐릭터: https://typecast.ai/kr/learn/reels-dubbing-dialect-top3/ , https://typecast.ai/kr/learn/introducing-characters-speaking-in-different-dialects/
- 감정 TTS 비교(자사 글, 편향 주의): https://typecast.ai/kr/learn/?p=7999

### Supertone
- 서비스 종료 공지: https://www.supertone.ai/ko/sunset
- API: https://www.supertone.ai/api

### 기타 상용
- MiniMax: https://platform.minimax.io/docs/guides/pricing-speech · [3자] https://www.segmind.com/models/minimax-speech/pricing · https://invideo.io/blog/minimax-ai-voice-models/ · https://blogs.novita.ai/minimax-speech-2-8-series-on-novita/ · https://minimax-ai.chat/?p=328
- Cartesia: [3자] https://docs.livekit.io/agents/models/tts/cartesia/ · https://invideo.io/blog/cartesia-sonic-ai-voice/
- Inworld: https://inworld.ai/tts · https://docs.inworld.ai/tts
- Fish Audio: https://docs.fish.audio/developer-platform/models-pricing/pricing-and-rate-limits · https://docs.fish.audio/developer-guide/core-features/emotions · [3자] https://openrouter.ai/fish-audio/s1

### 오픈소스
- Qwen3-TTS 보고서: https://arxiv.org/abs/2601.15621
- Qwen3-TTS 모델카드: https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice/blob/main/README.md
- CosyVoice: https://raw.githubusercontent.com/QwenAudio/CosyVoice/main/README.md
- Chatterbox: https://huggingface.co/ResembleAI/chatterbox/blob/main/README.md , https://build.nvidia.com/resembleai/chatterbox-multilingual-tts/modelcard

### 한국어 평가 참고
- Ko-TTS-Arena(순위표 본문은 미확인): https://huggingface.co/spaces/channelcorp/Ko-TTS-Arena
- AI Hub 방언 데이터 보도: https://www.asiae.co.kr/en/article/2021061810034641304
