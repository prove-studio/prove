# 07. 사용자 대사 종료(End-of-Turn) 감지 방식 조사

- 작성일: 2026-12-06
- 범위: PROVE(한국어 배우용 AI 상대역 대본 리허설 앱, RN/Expo 클라이언트와 얇은 백엔드)에서 사용자의 대사가 끝난 시점을 감지하는 방법. 목표는 대사가 끝난 뒤 약 1초 안에 AI 상대역이 응답하는 것.
- 핵심 제약은 세 가지:
  1. 배우는 대사 중간에 극적인 멈춤(dramatic pause)을 둔다.
  2. 앱은 사용자가 말할 대사 텍스트를 미리 안다.
  3. AI 음성이 폰 스피커로 나오므로 에코(자기 목소리 재인식)를 처리해야 한다.

## 근거 수준 표기

| 표기 | 의미 |
|---|---|
| **[원문확인]** | 1차 출처(공식 문서·저장소 코드·논문)를 이 조사에서 직접 열어 확인함 |
| **[검색요약]** | 웹 검색 결과의 요약·발췌로만 확인함. 원문 페이지는 이 작업 환경의 네트워크 제한으로 열지 못함 |
| **[미검증]** | 출처가 없거나 제안·가설 단계 |

> 접속 제한 메모: 이 조사 환경에서는 docs.livekit.io, developers.openai.com, developers.deepgram.com, soniox.com, docs.cloud.google.com에 직접 접속하지 못했습니다. 이 사이트들에 나오는 수치는 모두 [검색요약]입니다. 프로토타입에서 값을 정하기 전에 원문으로 다시 확인해야 합니다. GitHub 원문과 코드는 직접 확인했습니다.

---

## 1. 요약 (추천 방식)

**추천: "대본 인지형 진행도 추적 + VAD 침묵 + 안전망 타임아웃" 하이브리드.** 의미 기반 턴 모델은 대사에서 벗어난 경우(애드리브)에만 보조로 씁니다.

**1. 대본 인지형이 주 신호다.**
- 스트리밍 STT의 부분 전사(partial)를 기대 대사와 계속 정렬해, 배우가 대사의 어디까지 왔는지(진행 포인터) 추적합니다.
- 다음 두 조건을 모두 만족하면 즉시 종료로 판정합니다.
  - 대사 꼬리(마지막 몇 음절, 또는 cue word)가 매칭됨
  - VAD가 짧은 침묵(초기값 후보 200~400 ms, 실험으로 조정)을 확인함
- 대사 중간 지점에서 생긴 침묵은 길어도 종료로 보지 않습니다. 극적 멈춤 문제가 이 방식으로 구조적으로 해결됩니다.
- 상용 대사 연습 앱들(Counterpart, coldRead)도 대사의 마지막 단어(cue word)를 듣고 다음 대사로 넘어가는 방식을 씁니다 [검색요약, 앱스토어 설명][S30][S31].
- 이 문서의 설계는 그 방식을 확장한 것입니다. 마지막 단어 하나가 아니라 전체 진행도를 보고, 누락·오인식에 대비한 폴백을 둡니다.

**2. 폴백은 3단계로 둔다.**

| 상황 | 종료 조건 |
|---|---|
| 진행도는 높은데(예: 85% 이상) 꼬리가 안 잡힘(마지막 단어 누락·STT 오인식) | 중간 길이 침묵 |
| 대사 이탈(애드리브) | 의미 기반 턴 모델(Pipecat Smart Turn v3, 한국어 지원 [원문확인][S9]) + 긴 침묵 |
| 항상 | 최대 침묵 타임아웃으로 강제 종료 |

**3. 막힘(대사 까먹음) 감지는 종료 감지와 분리한다.**
- "진행도가 대사 끝이 아님 + 진행 포인터가 일정 시간 정지 + 침묵(또는 '어…', '음…' 같은 군말)"이면 단계별 힌트(다음 1~2어절 → 대사 전체)를 줍니다.
- 이 상태를 턴 종료로 처리하지 않습니다.

**4. 1초 예산 확보.**
- AI 상대역의 다음 대사도 대본에 있습니다. 따라서 TTS 오디오를 미리 합성(prefetch)해 둘 수 있습니다 [미검증: 설계 제안].
- 그러면 1초 예산은 거의 전부 종료 판정과 오디오 재생 시작에 쓸 수 있습니다.

**5. 에코.**
- 전이중(AI 재생 중에도 마이크를 켜 둠)이 필요하면 OS 내장 AEC를 켭니다.
  - iOS: `.playAndRecord` + `.voiceChat` 모드 + `setVoiceProcessingEnabled(true)`
  - Android: `VOICE_COMMUNICATION` 입력 + `MODE_IN_COMMUNICATION` + `AcousticEchoCanceler`
  - 예: `@speechmatics/expo-two-way-audio`가 정확히 이 구성을 씁니다 [원문확인, 코드][S22].
- 여기에 대본 인지형 에코 필터를 더합니다. AI 대사 텍스트도 알고 있으므로, AI 재생 중 들어온 전사가 AI 대사와 일치하면 버립니다 [미검증: 설계 제안].
- 프로토타입 1차에서는 AI가 말하는 동안 마이크 입력을 무시하는 반이중(half-duplex)으로 시작하는 것도 합리적입니다. Expo의 LiveKit 가이드도 AEC가 없는 시뮬레이터에서 마이크 음소거나 헤드폰을 권합니다 [검색요약][S24].

**6. 사용 금지: 침묵 임계값만으로 판정하는 순수 VAD.**
- 일반 대화용 기본값은 수백 ms 수준입니다(OpenAI server_vad 500 ms [검색요약][S5], LiveKit min_delay 0.5 s [원문확인][S7]).
- 극적 멈춤을 견디려고 임계값을 늘리면 1초 목표를 지킬 수 없습니다.

---

## 2. 방식별 비교

### 2.1 순수 VAD + 침묵 임계값

**Silero VAD** [원문확인][S1]
- `get_speech_timestamps` 기본값: `threshold=0.5`, `min_speech_duration_ms=250`, `min_silence_duration_ms=100`, `speech_pad_ms=30`
- 스트리밍용 `VADIterator` 기본값: `threshold=0.5`, `min_silence_duration_ms=100`, `speech_pad_ms=30`
- `neg_threshold`를 주지 않으면 `max(threshold-0.15, 0.01)`
- 16 kHz에서 창 크기는 512 샘플(약 32 ms)
- 래퍼마다 기본값이 다르니 주의. faster-whisper 래퍼는 `min_silence_duration_ms=2000`, `speech_pad_ms=400` [검색요약][S2]

**WebRTC VAD** (py-webrtcvad) [원문확인][S3]
- 공격성 모드 0~3(3이 비음성 걸러내기에 가장 공격적)
- 프레임 길이는 10/20/30 ms만 허용

**프레임워크 기본값**
- Pipecat `VADParams` [원문확인, 코드][S4]: `confidence=0.7`, `start_secs=0.2`, `stop_secs=0.2`, `min_volume=0.6`
- Pipecat의 Smart Turn 쪽 최대 침묵 `STOP_SECS=3` [원문확인, 코드][S10]
- OpenAI Realtime `server_vad`: `silence_duration_ms` 기본 500 ms [검색요약][S5]

**대화 연구 수치**
- 대화의 턴 사이 간격(gap)은 언어 간 평균에서 250 ms 이내로 차이 난다 [검색요약][S27].
- 턴 내부 쉼(pause)과 턴 사이 간격(gap)의 분포는 겹친다. 500 ms 임계값은 Swedish/Map Task 코퍼스에서 gap의 각각 51.1%와 47.5%만 잡으면서, pause도 상당수 잡았다 [검색요약: 후속 문헌 인용][S28].
- 즉 침묵 길이만으로 "쉼"과 "턴 끝"을 가르는 데는 일반 대화에서도 한계가 있습니다. 극적 멈춤이 많은 연기에서는 더 심합니다 [미검증: 연기 발화 측정 데이터 없음].

**트레이드오프**
- 임계값을 짧게 하면 극적 멈춤에서 잘림(false cut)이 납니다.
- 길게 하면 응답이 늦습니다. 예를 들어 2 s로 잡으면 1 s 목표를 원천적으로 넘습니다.

**PROVE에서의 역할**
- 단독 판정기로는 쓰지 않습니다.
- 대신 두 가지 용도로 반드시 씁니다.
  - 침묵 시작 시각을 알려 주는 저지연 신호
  - STT 호출을 줄이는 게이트

### 2.2 스트리밍 STT의 엔드포인팅 기능

| 제공자 | 관련 파라미터/동작 | 한국어 | 근거 |
|---|---|---|---|
| Google Cloud STT v2 | `voice_activity_timeout`(speech_start / speech_end timeout). 범위는 500 ms 초과 60 s 미만. speech end 후 추가 발화가 없으면 스트림 종료 | Chirp 3가 ko-KR GA, StreamingRecognize 지원. 다만 VAD 이벤트가 ko-KR에서 되는지는 미확인 | [검색요약][S11][S12] |
| Azure Speech | `Speech_SegmentationSilenceTimeoutMs`. 공식 known-issues에 "기본 650 ms 유지 권장" 문구가 있음. 범위 100~5000 ms는 커뮤니티 답변뿐 | 한국어 인식 지원(별도 확인 필요) | [검색요약, 범위는 미검증][S13] |
| Deepgram Flux | `eot_threshold`(0.5~0.9), `eager_eot_threshold`, `eot_timeout_ms`(500~60000 ms, 기본 5000). EagerEndOfTurn / TurnResumed 이벤트 | 다국어 모델 `flux-general-multi` 지원 언어 10개에 한국어 없음. 한국어는 Nova-3(턴 감지 없음)뿐 | [검색요약][S14][S15] |
| AssemblyAI Universal-Streaming | `end_of_turn_confidence_threshold`, `min_turn_silence`, `max_turn_silence`(기본값은 출처마다 다름) | 다국어 스트리밍이 영·서·불·독·이·포 6개 언어, 한국어 없음 | [검색요약][S16] |
| Soniox | `max_endpoint_delay_ms` 500~3000, 기본 2000. 저지연 권장 예시는 1500 ms | 한국어 지원, 한국어 전용 튜닝 정보 없음 | [검색요약][S17] |
| RTZR(리턴제로) 스트리밍 | 서버측 EPD. `epd_time`, `noise_threshold`, `active_threshold` 파라미터 존재. 단위와 기본값 미확인 | 한국어 전용(sommers_ko 등) | [검색요약: 서드파티 플러그인 문서][S18] |
| OpenAI Realtime 전사 | `conversation.item.input_audio_transcription.delta`로 부분 전사 스트림. 저지연 경로는 gpt-realtime-whisper. gpt-4o-transcribe 계열은 2027-02-26 종료 예고 | 한국어 성능 공식 수치 미확인 | [검색요약][S6] |
| Apple Speech (온디바이스) | SpeechAnalyzer/SpeechTranscriber의 volatile results(빠른 가안 → 이후 확정). 레거시 SFSpeechRecognizer에는 `contextualStrings`(어휘 바이어싱)가 있으나 SpeechAnalyzer(iOS 26.0)에는 대응 기능 없다는 보고 | ko-KR 지원 여부는 `supportedLocales`로 런타임 확인 필요 | [검색요약][S19] |
| sherpa-onnx (온디바이스 오픈소스) | 한국어 스트리밍 zipformer 모델(`sherpa-onnx-streaming-zipformer-korean-2024-06-16`). hotwords(문맥 바이어싱)는 transducer + modified_beam_search에서 지원 | 한국어 모델 있음, 한국어 hotwords 예시는 없음 | [검색요약][S20] |

**평가**
- STT 엔드포인팅은 대부분 "침묵 + (일부) 의미 확신도"로 동작하고, 기대 텍스트를 모릅니다.
- 그래서 극적 멈춤에서 일찍 끊거나, 그것을 피하려고 길게 잡으면 늦어집니다.
- PROVE에서는 STT의 엔드포인트를 종료 신호로 쓰지 말고, 부분 전사 공급원으로만 쓰는 편이 낫습니다. 가능하면 엔드포인팅을 길게 하거나 끄고, 스트림을 계속 유지합니다.
- STT 공급자 선정 기준은 세 가지입니다.
  1. 한국어 부분 전사의 지연과 안정성
  2. 대본 문구로 어휘를 바이어싱할 수 있는지(phrase hints, hotwords, prompt)
  3. 스트림을 오래 유지할 수 있는지

### 2.3 의미/모델 기반 턴 감지

**Pipecat Smart Turn v3** (v3.2) [원문확인][S9][S10]
- 오디오 입력 모델(Whisper Tiny 백본, 약 8M 파라미터), 23개 언어. **한국어 포함.**
- 크기: CPU int8 약 8 MB, GPU fp32 약 32 MB. 라이선스 BSD-2-Clause.
- 지연: "일부 CPU에서 10 ms, 대부분 클라우드 인스턴스에서 100 ms 미만", Pipecat Cloud 1x에서 약 65 ms.
- 입력: 16 kHz mono, 최대 8 s. VAD가 침묵을 감지할 때 턴 전체 오디오를 넣어 판정합니다.
- 기본 파라미터: `stop_secs=3`(완료 판정이 안 나올 때의 최대 침묵), `pre_speech_ms=500`, `max_duration_secs=8`
- PROVE 관점: 대사 이탈 시 폴백으로 유용합니다. 8 s를 넘는 긴 대사는 마지막 8 s만 봅니다. 연기 발화(억양을 일부러 끌거나 올리는 경우)에서 얼마나 정확한지는 공개 데이터가 없습니다 [미검증].

**LiveKit 턴 감지기** [원문확인, 코드][S7][S8] / [검색요약][S7b]
- 코드 기본값 (`livekit/agents`의 `turn.py`)
  - endpointing: `mode="fixed"`, `min_delay=0.5`, `max_delay=3.0`. 다른 프리셋은 `0.3 / 2.5`.
  - interruption: `min_duration=0.5`, `min_words=0`, `resume_false_interruption=True`, `false_interruption_timeout=2.0`
- 텍스트 기반 플러그인(`livekit-plugins-turn-detector`)
  - deprecated 표시 상태이고, 오디오 기반 통합 `inference.TurnDetector`로 이전을 권장합니다.
  - RAM 500 MB 미만, CPU에서 실행. 모델은 LiveKit Model License [원문확인][S8].
- 검색 요약 기준 [검색요약][S7b]
  - 오디오 턴 감지기는 한국어 포함 14개 언어를 지원합니다.
  - 언어별로 보정된 `unlikely_threshold`가 있습니다.
- PROVE 관점: LiveKit 서버 스택을 쓸 때만 자연스럽게 붙습니다. 대본을 모르는 것은 Smart Turn과 같습니다.

**OpenAI Realtime `semantic_vad`** [검색요약][S5]
- `eagerness`는 low / medium / high / auto이고 기본값은 auto(= medium).
- low일수록 사용자가 말을 이어 가길 오래 기다립니다.
- 커뮤니티 보고로 low에서 약 5 s를 기다렸다는 관찰이 있습니다 [검색요약, 일화][S5b]. eagerness별 정확한 최대 타임아웃은 원문에서 확인하지 못했습니다.

**Deepgram Flux**
- STT와 턴 감지를 통합했고, EagerEndOfTurn으로 LLM 선행 호출을 지원합니다.
- 그러나 현재 한국어를 지원하지 않습니다 [검색요약][S15].

**공통 한계**
- 위 모델들은 모두 "일반 대화에서 이 발화가 끝났을 법한가"를 학습했습니다.
- 대본상 아직 남은 말이 있는지는 모릅니다.
- 배우가 문장 하나를 끝내고 극적 멈춤을 둔 뒤 같은 대사의 다음 문장으로 넘어가는 경우, 의미 모델은 "완료"로 판단할 가능성이 높습니다 [미검증: 추론].

### 2.4 대본 인지형 (진행도 추적) — 선행 사례

| 분야 | 사례 | 핵심 | 근거 |
|---|---|---|---|
| 대사 연습 앱 | **Counterpart** | 기본적으로 대사의 마지막 단어를 "Cue Word"로 듣고 장면을 진행. 인식이 잘 안 되면 cue word를 끝 근처의 다른 단어로 바꿀 수 있음 | [검색요약, 앱스토어][S30] |
| 대사 연습 앱 | **coldRead** | "final word listener"로 다음 대사 자동 트리거. 리뷰에 "가끔 cue word를 다시 말해야 함"이라는 일화 | [검색요약, 앱스토어][S31] |
| 대사 연습 앱 | Cold Read: Actor Rehearsal, CueUp, LineBuddies 등 | 끝을 자동 감지해 진행하거나 탭 진행 모드 제공. 일부는 100% 온디바이스 처리를 표방 | [검색요약, 앱스토어][S32] |
| 텔레프롬프터 | **PromptSmart VoiceTrack** | 온디바이스 음성 인식으로 스크롤. 대본을 벗어나면 위치를 유지하고 돌아오기를 기다림. 신뢰성에 대한 사용자 평가는 엇갈림 | [검색요약][S33] |
| 텔레프롬프터(OSS) | **promptme-ai** | Silero VAD 게이트 → ASR → 토큰 인덱스 → **banded word-level Levenshtein** → beam tracker. 반복 단어 대응으로 마지막 확정 위치에서 멀수록 점수 감쇠(20단어마다 절반). 음성 유사 토큰은 Double Metaphone(영어용)으로 통합 | [원문확인][S34] |
| 텔레프롬프터(OSS) | **autocue** | rapidfuzz로 전사를 대본에 퍼지 매칭. 위치가 크게 뒤로 점프하면 "다시 읽기(backtrack)"로 처리 | [원문확인][S35] |
| 읽기 튜터 | **CMU Project LISTEN Reading Tutor** | 음성 인식기로 아이가 텍스트의 어디를 읽는지 추적하고, 기대 텍스트와의 차이(오독·생략)와 막힘을 감지해 개입 | [검색요약][S36][S37] |
| 읽기 튜터 논문 | Li & Mostow (2012) | 최종 가설이 아닌 **연속된 부분 가설**로 실시간 추적 정확도를 평가. 인식기 최신 출력보다 약간 뒤처져(lag) 추적하게 하여 실시간 정확도를 58% → 70%로 개선 | [검색요약][S38] |
| 읽기 튜터 논문 | Rasmussen 외 (SLaTE 2011) | 25명 아동의 1883개 발화에서 추적 전략 3종의 추적 오류율이 53% / 56% / 47% | [검색요약][S38] |
| 발음 평가 | Azure Pronunciation Assessment | 기준 텍스트 대비 Omission/Insertion(miscue) 계산. continuous 모드에서는 EnableMiscue 미지원이라 직접 비교해야 함. 스트리밍에서 miscue가 안 나온다는 사용자 보고 | [검색요약][S39] |
| 가사 정렬 | 실시간 가사-오디오 정렬 | ISMIR 2021(Brazier & Widmer), 온라인 가사 정렬. ICASSP 2024(Park 외), OLTW 창 3 s, chroma + PPG | [검색요약][S40] |

**선행 사례에서 얻는 교훈**
- 단어 하나(cue word)만 보는 방식은 단순하고 빠르지만 실패 모드가 둘 있습니다 [S31].
  - 인식 실패: 그 단어를 못 알아들으면 진행이 멈춥니다.
  - 조기 트리거: 같은 단어가 대사 중간에도 나오면 일찍 넘어갑니다.
- 전체 진행도 추적은 로컬 창 안의 퍼지 정렬, 위치 근접 가중치, 백트랙 처리가 표준적인 구성입니다 [S34][S35].
- 부분 전사는 흔들리므로 약간의 지연(lag)이나 안정화를 두면 정확도가 오릅니다 [S38].
- 최종 종료 판정에서는 이 안정화 지연과 응답 속도가 트레이드오프 관계입니다.

---

## 3. 대본 인지형 종료 감지 설계 초안

### 3.1 구성도

```
[마이크] ─AEC(OS)─▶ [Silero VAD(온디바이스)] ──speech/silence 이벤트──┐
     │                                                                 │
     └─(음성 구간만, 앞 패딩 포함)─▶ [스트리밍 STT(한국어, 대본 바이어싱)] ─partial/final─▶ [LineTracker]
                                                                       │
[TTS 재생 상태/AI 대사 텍스트] ─────────────────────────────────────────▶ [TurnController] ─▶ END / STUCK→힌트 / BARGE_IN
[Smart Turn v3 (대사 이탈 시 폴백)] ─────────────────────────────────────┘
```

**VAD 위치**
- 1초 예산 때문에 온디바이스가 유리합니다. 침묵 시작을 네트워크 왕복 없이 알 수 있습니다.
- Silero VAD는 ONNX 모델이라 RN에서는 onnxruntime 계열로 돌리는 방안을 검토합니다 [미검증: RN 통합은 별도 티켓에서 검증].

**STT 위치**
- 1차 후보는 서버 경유 스트리밍 STT입니다. 한국어 지원과 부분 전사를 제공하는 Google Chirp 3, Soniox, RTZR, OpenAI 등.
- 온디바이스 후보(Apple SpeechAnalyzer, sherpa-onnx 한국어 zipformer)는 지연 측면에서 유리할 수 있습니다. 정확도는 실험으로 비교해야 합니다 [미검증].
- 대본 바이어싱: 현재 대사의 어절·고유명사를 phrase hints나 hotwords로 넣습니다. Chirp 3는 boost 값을 무시하고 프롬프트 기반으로 적응한다는 문서 기술이 있습니다 [검색요약][S12b].

### 3.2 한국어 정규화와 정렬 단위 [미검증: 설계 제안]

**정렬 단위는 음절(한글 syllable)을 기본으로 한다.**
- 한국어 STT 출력은 띄어쓰기가 대본과 자주 다릅니다. Deepgram 변경 로그에 한국어 띄어쓰기 수정 항목이 있을 정도입니다 [검색요약][S15b].
- 따라서 공백을 제거하고 음절 단위로 비교하는 편이 안전합니다.

**정규화 규칙**
- 문장부호, 괄호 안 지문(예: "(한숨)"), 말줄임표를 제거합니다.
- 숫자와 영문은 대본 쪽을 읽는 형태로 미리 변환한 버전을 함께 보관합니다(예: "3시" → "세시"). STT가 숫자로 내도 맞을 수 있게 양쪽 형태를 모두 허용합니다.

**유사 음절 허용**
- 음절 비교 비용에 자모 분해 기반 부분 점수를 줍니다(예: 종성만 다르면 0.5).
- STT가 비슷한 음절로 오인식해도 진행을 인정할 수 있습니다.
- promptme-ai가 영어에서 Double Metaphone으로 하는 역할을 한국어에서는 자모 유사도로 대신하는 셈입니다 [S34 참고].

### 3.3 진행도 추적 (LineTracker)

```python
# 상태
expected = normalize_syllables(line_text)      # 기대 대사 음절 배열, 길이 N
ptr = 0                                         # 확정된 진행 포인터 (0..N)
tail_k = clamp(round(N * 0.15), 2, 6)           # 꼬리 길이(음절) — 실험 파라미터
last_progress_ts = now()

def on_partial(transcript, is_final):
    hyp = normalize_syllables(transcript)       # 이번 턴 누적 전사
    # 1) 로컬 창 정렬: ptr 주변 [ptr - BACK, ptr + AHEAD] 범위에서
    #    hyp의 접미부를 expected에 semi-global(끝 자유) 편집거리로 정렬
    end_pos, score = align_suffix(hyp, expected,
                                  lo=max(0, ptr - BACK), hi=min(N, ptr + AHEAD),
                                  sub_cost=jamo_sub_cost)
    # 2) 안정화: partial이면 '마지막 M음절'은 미확정으로 보고 lag 적용 (Li & Mostow식)
    stable_end = end_pos if is_final else max(ptr, end_pos - LAG_SYL)
    # 3) 단조 증가 + 점프 제한 (백트랙은 별도 처리)
    if score >= MATCH_MIN and stable_end > ptr:
        ptr = stable_end; last_progress_ts = now()
    elif score >= MATCH_MIN and end_pos < ptr - BACKTRACK_SYL:
        ptr = end_pos                            # 배우가 대사를 처음부터 다시 함
        last_progress_ts = now()
    # 4) 신호
    coverage = matched_count(hyp, expected) / N  # 순서 무관 커버리지(누락 허용)
    tail_hit = tail_matched(hyp, expected[N - tail_k:], tol=TAIL_TOL)  # 꼬리 퍼지매칭
    off_script = (score < MATCH_MIN for 최근 OFF_SCRIPT_SEC 동안)
    return ptr, coverage, tail_hit, off_script
```

- `tail_hit`는 `ptr`과 별개로, 가장 최근 전사의 끝부분이 기대 꼬리와 맞는지를 직접 봅니다.
  - 중간을 건너뛰고 끝으로 간 경우도 잡을 수 있습니다.
  - 꼬리 문자열이 대사 중간에도 나오면 조기 트리거가 생깁니다. 이를 막으려고 `coverage ≥ COV_FOR_TAIL` 조건을 함께 둡니다.

### 3.4 종료 판정 (TurnController)

```python
def on_tick():                                    # 20~50 ms 주기 또는 VAD/STT 이벤트마다
    if tts_playing and not barge_in_enabled: return
    sil = vad.silence_ms()                        # 마지막 speech 이후 침묵 길이(온디바이스)
    if not user_has_spoken: 
        if now() - turn_start > START_STUCK_MS: emit(STUCK, level=0)   # 첫마디가 안 나옴
        return

    # A. 빠른 종료: 꼬리 매칭 + 충분한 진행 + 짧은 침묵
    if tail_hit and coverage >= COV_FOR_TAIL and sil >= T_END_FAST:
        return emit(END, reason="tail")

    # B. 누락/오인식 폴백: 거의 다 왔는데 꼬리를 못 잡음
    if coverage >= COV_HIGH and sil >= T_END_MID:
        return emit(END, reason="high_coverage")

    # C. 대사 이탈(애드리브): 일반 대화용 턴 모델로 판단
    if off_script and sil >= T_SMART_GATE:
        if smart_turn.predict(turn_audio[-8s:]) >= P_SMART and sil >= T_END_OFFSCRIPT:
            return emit(END, reason="semantic")

    # D. 막힘(까먹음): 진행 정지 + 침묵 또는 군말
    stalled = now() - last_progress_ts
    if coverage < COV_HIGH and stalled >= T_STUCK and (sil >= T_STUCK_SIL or filler_detected()):
        emit(STUCK, level=next_hint_level())      # 1단계: 다음 1~2 어절 / 2단계: 대사 전체 / 3단계: 건너뛰기 버튼

    # E. 안전망: 무조건 종료(사용자 설정 가능, 연습 모드에서는 길게)
    if sil >= T_MAX_SILENCE:
        return emit(END, reason="timeout")
```

- `D`에서 막힘 힌트를 낸 뒤에도 턴은 유지합니다. 사용자가 힌트를 보고 이어 말하면 다시 A/B 경로로 종료됩니다.
- 막힘 감지 신호는 세 가지입니다.
  - 진행 포인터 정지 시간
  - 침묵 길이
  - 군말·메타 발화 전사: "어…", "음…", "뭐였지", "대사가…", "잠깐" 같은 소수 키워드 목록 [미검증: 키워드 목록은 사용자 테스트로 수집]
- Project LISTEN 튜터도 "막힘·주저"를 개입 트리거로 씁니다 [S36]. 다만 그쪽의 구체적인 임계값은 찾지 못했습니다 [검색요약][S37].
- 연출상 "다음 대사 전 긴 침묵"이 지문으로 표시된 경우(예: "(침묵)")에는 해당 위치에서 `T_STUCK`을 늘리는 대본 메타데이터를 둡니다 [미검증: 제안].

**1초 예산 분해 (가정, 측정 필요)** [미검증]

| 항목 | 예산 | 비고 |
|---|---|---|
| 마지막 음절 발화 → STT partial 도착 | 수백 ms | 공급자 측정 필요 |
| `T_END_FAST` 침묵 | 200~400 ms | 대부분은 위 STT 지연과 겹쳐 흐름 |
| TTS 재생 시작 | 사전 합성된 오디오면 수십 ms 수준 | 측정 필요 |

- STT 지연이 `T_END_FAST`보다 길면 꼬리 확인이 병목이 됩니다.
- 대안은 두 가지입니다.
  - VAD 침묵 시점에 "꼬리 직전까지 진행됨(예: N−tail_k−2 이상)"이면 **선행 재생 준비(eager)**를 하고, 꼬리 확인 시 즉시 재생합니다.
  - 온디바이스 STT나 키워드 스포팅으로 꼬리만 빠르게 확인합니다.
- Deepgram Flux의 EagerEndOfTurn / TurnResumed 패턴이 같은 발상입니다 [검색요약][S14]. Flux는 한국어를 지원하지 않으므로 패턴만 차용합니다.

### 3.5 Barge-in (사용자가 AI 대사 위로 끼어들기)

- LiveKit 기본값 [원문확인, 코드][S7]
  - 0.5 s 이상의 사용자 음성이면 인터럽트로 봅니다(`min_duration`).
  - 2.0 s 안에 실제 전사가 없으면 "거짓 인터럽트"로 보고 AI 발화를 재개합니다(`resume_false_interruption`, `false_interruption_timeout`).
- PROVE 정책 제안 [미검증]
  1. 대본상 겹치는 대사(overlap 지문)가 아니면 기본 정책은 **AI 대사를 멈추지 않음** 또는 "사용자 대사가 대본의 다음 사용자 대사와 매칭될 때만 멈춤"입니다. 리허설에서는 끼어듦 자체가 실수일 가능성이 큽니다.
  2. AI 재생 중 들어온 전사가 **AI의 현재 대사 텍스트와 일치**하면 에코로 간주해 버립니다(대본 인지형 에코 필터).
  3. 사용자가 "잠깐", "다시" 같은 제어어를 말하면 즉시 정지합니다.

---

## 4. 에코 / 모바일 오디오 주의점

### 4.1 iOS

- **AEC 활성화**
  - `AVAudioSession` 카테고리를 `.playAndRecord`, 모드를 `.voiceChat`으로 설정합니다.
  - `AVAudioEngine.inputNode.setVoiceProcessingEnabled(true)`를 켭니다(Voice-Processing I/O).
  - expo-two-way-audio iOS 코드가 정확히 이렇게 하고, 옵션으로 `.defaultToSpeaker`를 씁니다 [원문확인, 코드][S22].
  - 서드파티 문서(Unity Vivox)도 플랫폼 AEC에는 VoiceChat 모드가 필요하다고 기술합니다 [검색요약][S23].
- **제약**
  - voice processing은 엔진이 정지된 상태에서만 켤 수 있습니다(WWDC 2019 세션 510) [검색요약][S21].
  - 켜면 입력 포맷(채널 수)이 바뀔 수 있습니다. 1채널이 5채널로 바뀌었다는 개발자 보고가 있으니, 포맷은 설정 이후에 다시 읽어야 합니다 [검색요약][S21b].
  - AEC가 처음 몇백 ms는 수렴 중이라 에코를 제대로 못 지웁니다. Apple 엔지니어 답변에 따르면 수렴 후 억제량은 통상 20 dB 이상입니다 [검색요약][S21c].
    - 대응: AI 대사 재생 시작 후 첫 구간(예: 300~500 ms, 실험)에는 VAD/STT 결과의 신뢰도를 낮추거나 무시합니다.
    - 대안: 앱 시작 시 엔진을 미리 띄워 두어 수렴 상태를 유지합니다.
  - voice processing을 켜면 다른 오디오 출력이 ducking(볼륨 저하)될 수 있다는 보고가 있으나, 권위 있는 설명은 찾지 못했습니다 [미검증][S21].
  - 시뮬레이터에서는 AEC가 동작하지 않습니다. 실기기로 테스트해야 합니다 [원문확인][S22].

### 4.2 Android

- **AEC 활성화**
  - 입력 소스를 `MediaRecorder.AudioSource.VOICE_COMMUNICATION`으로 둡니다.
  - Android 10 이상 플랫폼 요구사항상 이 소스의 캡처 경로에 AEC를 제공해야 하고, `AcousticEchoCanceler` API로 노출해야 합니다 [검색요약][S25].
  - `AcousticEchoCanceler.isAvailable()`을 확인한 뒤 `create(audioRecord.audioSessionId)`를 호출합니다. 기기가 AEC를 구현하지 않으면 `create`가 null을 반환할 수 있으니 반환값을 확인합니다 [검색요약][S26].
  - expo-two-way-audio Android 코드 구성 [원문확인, 코드][S22]
    - `AudioManager.MODE_IN_COMMUNICATION`
    - `VOICE_COMMUNICATION`
    - `AcousticEchoCanceler`와 `NoiseSuppressor`(가용 시)
- **기기 편차**
  - 삼성 기기에서 `VOICE_COMMUNICATION`(audioSource 7)을 써도 AI가 자기 목소리를 듣는 자기대화 루프가 생겼다는 보고가 있습니다 [검색요약, 일화][S29].
  - 내장 AEC가 사용자 목소리까지 지운다는 보고도 있습니다. 재생 볼륨 과다나 Dolby Atmos 같은 효과가 원인일 수 있다는 답변이 붙어 있습니다 [검색요약, 일화][S26b].
  - 대응: 기기 매트릭스 테스트를 하고, 대본 인지형 에코 필터를 이중 안전장치로 둡니다.

### 4.3 RN/Expo 라이브러리 선택지

| 라이브러리 | AEC | 메모 | 근거 |
|---|---|---|---|
| `@speechmatics/expo-two-way-audio` | iOS VPIO / Android AEC + NS | 16 kHz·16 bit mono PCM 입출력. 원래 대화형 앱용. 실기기 필요 | [원문확인][S22] |
| `react-native-audio-api` (Software Mansion) | 플랫폼 AEC 필요를 문서에 명시 | 기본 iOS 예시는 `record`/`default` 모드라 voiceChat으로 바꿔야 함. 정확한 옵션명은 미확인 | [검색요약][S41] |
| `react-native-live-audio-stream` | iOS AEC 미확인 | `audioSource`는 Android 전용(기본 6 = VOICE_RECOGNITION, 7 = VOICE_COMMUNICATION) | [검색요약][S42] |
| `expo-audio` | AEC 관련 문서 없음 | `setAudioModeAsync({allowsRecording:true, ...})`. 녹음과 재생 동시 처리 관련 이슈 다수 | [검색요약][S43] |
| LiveKit / WebRTC 계열 (`@livekit/react-native`) | WebRTC 오디오 처리(AEC) | 서버 스택까지 LiveKit으로 가면 턴 감지기와 인터럽트 로직까지 활용 가능. Expo 가이드에 시뮬레이터 AEC 부재 언급 | [검색요약][S24] |

**프로토타입 권장** [미검증: 제안]
- 1차: `expo-two-way-audio` 또는 동일 구성의 자체 Expo 네이티브 모듈. PCM을 직접 받아 VAD와 STT로 보냅니다.
- AI 재생도 같은 엔진으로 내보냅니다. AEC 참조 신호가 같은 경로를 타야 하기 때문입니다.
- 별도 플레이어(예: expo-audio)로 재생하면 같은 voice processing 경로가 보장되는지 확인이 필요합니다.

---

## 5. 실험에서 조정할 파라미터

| 파라미터 | 의미 | 시작값 후보(근거) | 측정 지표 |
|---|---|---|---|
| `VAD_THRESHOLD` / `neg_threshold` | Silero 음성 확률 임계 | 0.5 / 자동(threshold−0.15) [S1] | 숨소리·속삭임 대사 검출률 |
| `VAD_MIN_SILENCE_MS` | VAD가 침묵으로 확정하는 최소 길이 | 100 ms [S1]~200 ms [S4] | 침묵 이벤트 지연 |
| `T_END_FAST` | 꼬리 매칭 후 종료까지 침묵 | 200~400 ms [미검증: Pipecat stop_secs 0.2 s, LiveKit min_delay 0.3~0.5 s 참고][S4][S7] | 응답 지연, 조기 종료율 |
| `T_END_MID` | 높은 커버리지, 꼬리 미검출 시 종료 침묵 | 0.8~1.5 s [미검증] | 누락 시 응답 지연 |
| `T_END_OFFSCRIPT` / `P_SMART` | 대사 이탈 시 침묵 / Smart Turn 확률 임계 | Smart Turn 기본 사용, 최대 3 s [S10] | 애드리브 처리 성공률 |
| `T_MAX_SILENCE` | 안전망 강제 종료 | 연습 모드 5~10 s, 사용자 설정 [미검증] | 오작동 시 체감 |
| `tail_k` / `TAIL_TOL` | 꼬리 음절 수 / 허용 편집거리 | 2~6음절 / 1 [미검증] | 조기 트리거 vs 미검출 |
| `COV_FOR_TAIL`, `COV_HIGH` | 꼬리 인정 최소 커버리지 / 폴백 커버리지 | 0.6 / 0.85 [미검증] | 누락·애드리브 시 오판 |
| `LAG_SYL` | partial 미확정 음절 수(안정화) | 1~3음절 [Li & Mostow식 lag 개념][S38] | 포인터 흔들림 vs 지연 |
| `BACK`, `AHEAD`, `BACKTRACK_SYL` | 정렬 창 / 재시작 판정 | 대사 길이 비례 [S34][S35 참고] | 반복 어구 대사에서의 정확도 |
| `jamo_sub_cost` | 유사 음절 부분 비용 | 종성만 다르면 0.5 등 [미검증] | STT 오인식 내성 |
| `MATCH_MIN`, `OFF_SCRIPT_SEC` | 대사 이탈 판정 | [미검증] | 애드리브 감지율 |
| `T_STUCK`, `T_STUCK_SIL`, `START_STUCK_MS` | 막힘 판정(진행 정지 / 침묵 / 첫마디 지연) | 3~5 s [미검증: 극적 멈춤 실측 후 결정] | 힌트 과다·과소 |
| 힌트 단계 간격 | 1단계 → 2단계 → 3단계 | [미검증] | 사용자 만족도 |
| `AEC_WARMUP_IGNORE_MS` | AI 재생 시작 후 입력 무시 구간 | 300~500 ms [미검증, 수렴 이슈][S21c] | 에코 오인식률 |
| `BARGE_IN_MIN_MS` | 끼어들기 인정 최소 음성 | 500 ms [S7] | 거짓 인터럽트율 |
| `ECHO_TEXT_SIM` | AI 대사와 전사 유사도 임계(에코 필터) | [미검증] | 에코 차단 vs 실제 발화 손실 |
| STT 공급자 / 바이어싱 방식 | 한국어 partial 지연·정확도 | Chirp 3, Soniox, RTZR, OpenAI, 온디바이스(Apple, sherpa-onnx) 비교 | 마지막 음절 → partial 도착 지연(ms), 음절 오류율 |

**실험 데이터 수집 제안** [미검증]
- 배우 5~10명이 한국어 대사 30~50개를 각각 두 번 읽습니다.
  - 의도적 극적 멈춤을 넣은 버전
  - 일부 단어를 누락한 버전
- 휴대폰 스피커로 TTS를 재생하는 조건과 이어폰 조건을 모두 녹음하고, 정답 종료 시각을 수동으로 라벨링합니다.
- 핵심 지표:
  - 조기 종료율(대사 중간 극적 멈춤에서 끊긴 비율)
  - 종료 지연(마지막 음절 끝 → AI 재생 시작) 분포(p50/p90)
  - 막힘 힌트 정밀도·재현율
  - 에코 자기 트리거 횟수

---

## 6. 출처

> [원문확인]은 직접 열람, [검색요약]은 검색 결과 요약만 확인한 것입니다.

- [S1] Silero VAD `utils_vad.py` (get_speech_timestamps / VADIterator 기본값) [원문확인] — https://github.com/snakers4/silero-vad/blob/master/src/silero_vad/utils_vad.py
- [S2] faster-whisper VAD 옵션 문서(서드파티 레지스트리) [검색요약] — https://tessl.io/registry/tessl/pypi-faster-whisper/1.2.0/files/docs/voice-activity-detection.md
- [S3] py-webrtcvad README [원문확인] — https://github.com/wiseman/py-webrtcvad
- [S4] Pipecat `vad_analyzer.py` (VAD_CONFIDENCE / START / STOP / MIN_VOLUME) [원문확인] — https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/audio/vad/vad_analyzer.py
- [S5] OpenAI Realtime VAD 가이드 (server_vad silence_duration_ms 500, semantic_vad eagerness) [검색요약] — https://developers.openai.com/api/docs/guides/realtime-vad
- [S5b] OpenAI 커뮤니티: semantic VAD low에서 약 5 s 대기 관찰 [검색요약, 일화] — https://community.openai.com/t/realtime-semantic-vad-not-working/1152461
- [S6] OpenAI Realtime 전사 가이드 / gpt-realtime-whisper [검색요약] — https://developers.openai.com/api/docs/guides/realtime-transcription , https://developers.openai.com/api/docs/models/gpt-realtime-whisper
- [S7] LiveKit agents `turn.py` (EndpointingOptions / InterruptionOptions 기본값) [원문확인] — https://github.com/livekit/agents/blob/main/livekit-agents/livekit/agents/voice/turn.py
- [S7b] LiveKit 턴 감지기 문서 (언어 목록, unlikely_threshold) [검색요약] — https://docs.livekit.io/agents/logic/turns/turn-detector , https://huggingface.co/livekit/turn-detector
- [S8] LiveKit turn-detector 플러그인 README [원문확인] — https://github.com/livekit/agents/tree/main/livekit-plugins/livekit-plugins-turn-detector
- [S9] Pipecat Smart Turn 저장소 README (v3.2, 23개 언어, 지연, 크기) [원문확인] — https://github.com/pipecat-ai/smart-turn
- [S10] Pipecat `base_smart_turn.py` (STOP_SECS=3, PRE_SPEECH_MS=500, MAX_DURATION_SECONDS=8) [원문확인] — https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/audio/turn/smart_turn/base_smart_turn.py
- [S11] Google Cloud STT 음성 활동 이벤트와 타임아웃 [검색요약] — https://docs.cloud.google.com/speech-to-text/docs/voice-activity-events
- [S12] Google Chirp 3 (ko-KR GA, StreamingRecognize) [검색요약] — https://docs.cloud.google.com/speech-to-text/docs/models/chirp-3
- [S12b] Google 모델 적응 (chirp_3는 프롬프트 기반 적응, boost 무시) [검색요약] — https://docs.cloud.google.com/speech-to-text/docs/adaptation-model?hl=zh-tw , https://docs.cloud.google.com/speech-to-text/docs/boost
- [S13] Azure Speech known issues (SegmentationTimeout 650 ms) 및 Q&A [검색요약] — https://docs.azure.cn/en-us/ai-services/speech-service/known-issues , https://learn.microsoft.com/en-us/answers/questions/1397127/speech-segmentationsilencetimeoutms-and-speech-seg
- [S14] Deepgram Flux 설정 / 상태 / 마이그레이션 문서 [검색요약] — https://developers.deepgram.com/docs/flux/configuration , https://developers.deepgram.com/docs/flux/state , https://developers.deepgram.com/docs/flux/nova-3-migration , https://docs.livekit.io/reference/agents-js/interfaces/agents.inference.DeepgramFluxOptions.html
- [S15] Deepgram 모델·언어 목록, Flux Multilingual 발표 [검색요약] — https://developers.deepgram.com/docs/models-overview , https://deepgram.com/learn/introducing-flux-multilingual
- [S15b] Deepgram 변경 로그 (한국어 띄어쓰기 수정) [검색요약] — https://developers.deepgram.com/changelog/2026/5/21
- [S16] AssemblyAI 턴 감지 / 스트리밍 API [검색요약] — https://www.assemblyai.com/docs/streaming/universal-streaming/turn-detection , https://www.assemblyai.com/docs/api-reference/streaming
- [S17] Soniox 엔드포인트 감지 [검색요약] — https://soniox.com/docs/stt/rt/endpoint-detection , https://soniox.com/speech-to-text/features/turn-detection
- [S18] RTZR STT 플러그인 (LiveKit / Pipecat 문서) [검색요약] — https://docs.livekit.io/reference/python/livekit/plugins/rtzr/index.html , https://docs.pipecat.ai/api-reference/server/services/stt/rtzr
- [S19] Apple WWDC25 SpeechAnalyzer 세션, 관련 포럼과 블로그 [검색요약] — https://developer.apple.com/videos/play/wwdc2025/277/ , https://developer.apple.com/forums/thread/806765 , https://blakecrosley.com/ko/blog/speech-framework-vs-sfspeechrecognizer
- [S20] sherpa-onnx hotwords 문서, 한국어 스트리밍 모델 [검색요약] — https://github.com/k2-fsa/sherpa/blob/master/docs/source/onnx/hotwords/index.rst , https://k2-fsa.github.io/sherpa/onnx/
- [S21] WWDC 2019 "What's New in AVAudioEngine" (voice processing) [검색요약] — https://developer.apple.com/videos/play/wwdc2019/510/
- [S21b] Apple 포럼: setVoiceProcessingEnabled 후 채널 수 5 [검색요약] — https://developer.apple.com/forums/thread/771530
- [S21c] Apple 포럼: AEC 초기 미동작, 수렴 기간 [검색요약] — https://developer.apple.com/forums/thread/829784
- [S22] speechmatics/expo-two-way-audio README, iOS `AudioEngine.swift`, Android `AudioEngine.kt` [원문확인] — https://github.com/speechmatics/expo-two-way-audio
- [S23] Unity Vivox: iOS AEC에는 AVAudioSessionModeVoiceChat 필요 [검색요약] — https://docs.unity.com/en-us/vivox-core/developer-guide/ios/acoustic-echo-cancellation
- [S24] Expo 가이드: LiveKit 사용 (시뮬레이터 AEC 부재) [검색요약] — https://docs.expo.dev/guides/using-livekit.md
- [S25] AOSP 전처리 구현 요구사항 (VOICE_COMMUNICATION + AEC) [검색요약] — https://source.android.com/docs/core/audio/implement-pre-processing
- [S26] Android AcousticEchoCanceler 레퍼런스 [검색요약] — https://developer.android.com/reference/android/media/audiofx/AcousticEchoCanceler
- [S26b] Samsung 개발자 포럼: 내장 AEC가 사용자 음성 제거 [검색요약, 일화] — https://forum.developer.samsung.com/t/built-in-aec-cancels-human-voice-how-to-configure-correctly/41426
- [S27] Stivers 외 2009, PNAS, 턴테이킹의 보편성과 문화 차이 [검색요약] — https://pmc.ncbi.nlm.nih.gov/articles/PMC2705608
- [S28] Heldner & Edlund 2010, "Pauses, gaps and overlaps in conversations", J. Phonetics [검색요약] — https://staff.fnwi.uva.nl/r.fernandezrovira/teaching/cosp/cosp2016/docs/HeldnerEdlund2010.pdf
- [S29] OpenAI 커뮤니티: Samsung 기기 VOICE_COMMUNICATION 자기대화 루프 [검색요약, 일화] — https://community.openai.com/t/samsung-device-echo-self-talking-issue-with-websockets-and-voice-communication/1374490
- [S30] Counterpart (App Store, Cue Word 방식) [검색요약] — https://apps.apple.com/us/app/-/id6755987894
- [S31] coldRead (App Store, final word listener) [검색요약] — https://apps.apple.com/us/app/coldread/id1264354117
- [S32] 기타 대사 연습 앱 (App Store) [검색요약] — https://apps.apple.com/us/app/-/id6759092894 , https://apps.apple.com/mg/app/line-reader-cueup/id6762047987 , https://www.producthunt.com/p/linebuddies/linebuddies , https://apps.apple.com/us/app/-/id6737419907
- [S33] PromptSmart Pro (App Store, VoiceTrack) [검색요약] — https://apps.apple.com/us/app/id894811756
- [S34] larsbaunwall/promptme-ai README (banded Levenshtein, 위치 감쇠, Silero 게이트) [원문확인] — https://github.com/larsbaunwall/promptme-ai
- [S35] EdNutting/autocue README (rapidfuzz, backtrack 감지) [원문확인] — https://github.com/EdNutting/autocue
- [S36] Project LISTEN Reading Tutor (CMU) [검색요약] — https://www.cs.cmu.edu/~listen/ , https://www.ri.cmu.edu/project/project-listens-reading-tutor
- [S37] Improving the Help Selection Policy in a Reading Tutor that Listens [검색요약] — https://ri.cmu.edu/?p=8965
- [S38] Li & Mostow 2012, "Evaluating and improving real-time tracking of children's oral reading" / Rasmussen 외 SLaTE 2011 [검색요약] — https://ri.cmu.edu/?p=122064 , https://people.es.aau.dk/~zt/doc/Tracking-paper_SLaTE2011.pdf , https://aclanthology.org/2026.nlp4call-1.21.pdf
- [S39] Azure Pronunciation Assessment 문서와 Q&A (miscue, continuous / streaming) [검색요약] — https://learn.microsoft.com/en-ca/azure/ai-services/speech-service/how-to-pronunciation-assessment , https://learn.microsoft.com/en-au/answers/questions/2157732/how-to-get-omissions-and-insertions-from-scripted
- [S40] 실시간 가사 정렬: Brazier & Widmer ISMIR 2021, Park 외 ICASSP 2024 [검색요약] — https://arxiv.org/abs/2107.14496 , https://arxiv.org/abs/2401.09200
- [S41] react-native-audio-api AudioRecorder 문서 [검색요약] — https://docs.swmansion.com/react-native-audio-api/docs/inputs/audio-recorder
- [S42] react-native-live-audio-stream (npm) [검색요약] — https://npmjs.com/package/react-native-live-audio-stream
- [S43] expo-audio 문서 [검색요약] — https://docs.expo.dev/versions/latest/sdk/audio/
