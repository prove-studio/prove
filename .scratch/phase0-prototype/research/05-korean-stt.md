# 05 리서치: 한국어 실시간(스트리밍) STT 비교

- 작성일: 2026-12-06
- 대상 티켓: [05-research-korean-stt](../issues/05-research-korean-stt.md)
- 조사 방법과 한계: 이 세션은 네트워크가 제한되어 벤더 문서 페이지를 직접 열 수 없었다(`developers.openai.com`·`platform.openai.com` DNS 차단 확인 후 직접 열람을 중단). 모든 내용은 **공식 도메인으로 한정한 웹 검색의 결과 요약**에서 가져왔고, 출처 URL은 그 검색이 돌려준 1차 출처다. 숫자는 구현 전에 해당 URL에서 다시 확인해야 한다. 확인하지 못한 항목은 **[미검증]**으로 표시했다.

---

## 1. 요약 (추천)

**결론: 프로토타입에서는 아래 두 개를 같은 오디오로 맞붙여 실측한다. 기본값으로 쓸 것은 실측 뒤 정한다.**

1. **리턴제로 RTZR STT `sommers_ko` 스트리밍**: 한국어 전용 모델이다. WebSocket과 gRPC를 모두 지원하고 [R1], 발화 끝 판정(EPD)을 0.5초 기본값으로 조절할 수 있다. 앱이 직접 `FINALIZE`를 보내면 최종 결과가 중앙값 기준 약 636ms 빨라졌다는 벤더 실험이 있다 [R3]. 이 기능은 PROVE에 딱 맞는다. 대본을 알고 있으므로 "마지막 어절이 들렸다"는 판단을 앱이 직접 내리고 바로 확정을 요청할 수 있다. 가격은 시간당 1,000원(분당 약 17원)이다 [R2]. 약점: 키워드 부스팅이 한글 음절과 공백만 받고, 단어당 20자·최대 100개로 제한된다 [R4]. 즉 대사 문장 전체가 아니라 고유명사나 어려운 어휘만 힌트로 줄 수 있다. 감정 발화와 사투리 정확도는 공개 자료가 없다 [미검증].
2. **OpenAI `gpt-live-transcribe` (Realtime 전사 세션)**: 2026-07-28 출시된 스트리밍 전용 모델이다 [O1]. **자유 서술형 컨텍스트(prompt), 키워드 힌트, 언어 힌트, 지연 수준(`delay`: minimal~xhigh)**을 지원한다 [O2][O3]. 예상 대사 전체를 컨텍스트로 넣을 수 있는 몇 안 되는 후보다. 가격은 분당 $0.017 [O4]. 약점: 한국어 언어별 정확도가 공개되지 않았다 [미검증]. 레벨별 ms 지연도 문서가 "직접 측정하라"고 한다 [O3]. `delta`가 중간에 멈춘다는 커뮤니티 버그 보고도 있다 [O9]. 기존 `gpt-4o-transcribe` 계열은 2027-02-26 종료 예정이므로 새로 쓰면 안 된다 [O1].

**예비 후보(실측 3순위)**: Google Chirp 3. 문서로 확인된 "구문 힌트 최대 1,000개 + 스트리밍 + 엔드포인팅 민감도(SUPERSHORT)" 조합이 가장 명확하다 [G1][G2]. 다만 한국어 Chirp 3는 `us`/`eu` 리전에만 있다 [G3]. 따라서 한국 사용자는 왕복 지연을 실측해야 한다.

**모든 후보에 공통인 핵심 리스크**: 기대 대사로 강하게 바이어싱하면, 배우가 대사를 **틀렸는데도 STT가 원문대로 받아 적는** 거짓 일치가 생길 수 있다. PROVE의 대사 비교(08) 목적을 깎는 문제다. 바이어싱 세기는 "인식률"만이 아니라 **"틀린 대사를 틀렸다고 잡아내는 비율"**로도 튜닝해야 한다. 이 리스크는 어떤 벤더 문서에도 다뤄지지 않는다 [미검증, 실측 필요]. Google 문서도 크고 비표적인 구문 목록이 전반 정확도를 해칠 수 있다고 경고한다 [G1].

**감정 발화(외침·울먹임·속삭임)와 경상도 사투리**: 조사한 상용 후보 **어느 곳도** 이 조건의 한국어 정확도를 공개하지 않았다 [미검증]. 공개 자료로 찾은 것은 오픈 모델 Qwen3-ASR 파인튜닝 모델카드 하나다. 경상 방언 300발화에서 기본 모델 CER 5.94%였다 [Q3]. 자체 보고이고 상용 API 비교가 아니다. **결국 PROVE가 직접 만든 테스트 세트로 실측하는 것 외에는 답이 없다**(4절).

---

## 2. 비교표

표기: ✅ 문서로 확인, ⚠️ 부분 확인 또는 출처 간 충돌, ❓ 미검증.

| 후보 | 한국어 스트리밍 | 첫 부분결과 / 최종결과 지연 (공개 수치·문서상 동작) | 커스텀 어휘·대사 힌트 | 내장 EPD/VAD | 분당 가격 | 연결 방식 / 모바일 | 온디바이스 | 데이터 보관·학습 |
|---|---|---|---|---|---|---|---|---|
| **RTZR `sommers_ko`** | ✅ [R1] | 수치 공개 없음. EPD 기본 0.5s(권장 0.5~1.0s). FINALIZE로 최종결과 중앙값 −636ms (벤더 실험) [R3] | ✅ 키워드 부스팅: 한글 음절+공백, 20자 이내, 최대 100개, 가중치 −5~5 [R4] | ✅ `epd_time` + 수동 FINALIZE [R3] | 1,000원/시간 ≈ **16.7원/분** (0~1,000h 구간, VAT 별도, 세션 최소 10초) [R2] | WebSocket, gRPC [R1]. 공식 RN SDK ❓ | ❌ (클라우드) | ❓ 학습 활용·보관 정책 미확인 |
| **OpenAI `gpt-live-transcribe`** | ⚠️ 다국어, 한국어 명시 확인 못 함 [O2] | ms 수치 없음. `delay` minimal/low/medium/high/xhigh로 조절, "레벨별 지연은 직접 측정" [O3] | ✅ 자유 서술 컨텍스트 + `keywords` + 다중 언어 힌트 [O2][O3]. 개수 제한 ❓ | ✅ server_vad(무음 기반, `silence_duration_ms` 기본 500ms)/semantic_vad [O5] | **$0.017/분** [O4] | Realtime API: WebSocket/WebRTC ❓(문서 직접 확인 못 함) | ❌ | API 데이터 기본 학습 미사용, Realtime 남용감시 로그 최대 30일, ZDR 승인 시 제외 [O6] |
| **Google Chirp 3 (STT V2)** | ✅ ko-KR, `us`·`eu` 리전만 (global 아님) [G3] | 수치 없음. 엔드포인팅 민감도로 지연/정확도 조절, 샘플은 SUPERSHORT [G2] | ✅ 인라인 구문 세트 최대 1,000개, boost 값은 무시됨 [G1] | ✅ 엔드포인팅 + voice activity events(gRPC 스트리밍) [G2][G4] | V2 표준 **$0.016/분** (월 50만 분까지) [G5]. Chirp 3 동일 단가인지 ❓ | gRPC StreamingRecognize [G2]. 모바일 SDK는 서버 경유 권장 ❓ | ❌ | 스트리밍 오디오 메모리 처리·미저장. 학습은 데이터 로깅 옵트인 시(V1)만 [G6] |
| **Azure Speech** | ✅ ko-KR 실시간, 구문 목록 지원 [A1] | 수치 공개 못 찾음 ❓ | ✅ Phrase list [A1]. 커스텀 스피치(텍스트·오디오 학습) [A1] | ✅ (SDK 내장 세그먼테이션, ko-KR 시맨틱 세그먼테이션 2025-01) [A2] | 약 $1/시간 ≈ **$0.0167/분** (공식 표 렌더 실패, Q&A 기준) ⚠️ [A3][A4] | Speech SDK (iOS/Android 등) [A5] | ⚠️ Embedded Speech에 ko-KR 있음. Android 확인, iOS는 문서 간 충돌 [A6] | 실시간 STT 데이터 미보관. 오디오 로깅은 옵트인(30일) [A7][A8] |
| **AWS Transcribe Streaming** | ✅ ko-KR [W1] | 수치 없음. 부분결과 안정화(high/medium/low), 낮을수록 정확 [W2][W3] | ⚠️ 커스텀 어휘(한국어는 한글 음절 등만). 한국어 커스텀 언어모델 ❌ [W1][W4] | ❓ (부분결과 안정화는 있음, 엔드포인팅 옵션 미확인) | ⚠️ 출처 충돌: $0.024/분(T1, 블로그) vs 요금 페이지 예시 $0.01/분 [W5][W6] | HTTP/2·WebSocket, AWS SDK ❓ | ❌ | **기본값이 서비스 개선에 사용**. Organizations 옵트아웃 정책 필요 [W7]. 스트리밍은 세션 종료 후 미저장 [W8] |
| **Deepgram Nova-3** | ✅ ko / ko-KR 단일어 모델 [D1] | interim 결과 약 1초 주기(UtteranceEnd 문서) [D4]. endpointing 기본 10ms [D5] | ✅ Keyterm prompting 최대 100개, 500토큰 (+$0.0013/분) [D2] | ✅ endpointing, UtteranceEnd [D4][D5]. **Flux(턴 감지 모델)는 한국어 GA 아님** [D2] | Nova-3 단일어 **$0.0048/분** (+keyterm $0.0013) [D3] | WebSocket [D2] | ❌ (자체 호스팅은 엔터프라이즈 ❓) | ❓ |
| **ElevenLabs Scribe (v2 Realtime → v3 Live)** | ⚠️ "90+ 언어", 한국어 개별 수치 없음 [E1][E2] | **커밋된 전사 중앙값 ~150ms**(앱·네트워크 지연 제외) [E1] | ✅ v3 Live: 요청당 키워드 100개/총 1,000자, 키워드 라이브러리 1만 개 [E2] | ✅ 내장 VAD, 수동 커밋, v3는 턴 예측 커밋 [E1][E2] | ⚠️ 실시간 **$0.22/시간 ≈ $0.0037/분**(2026-11 체인지로그) vs 구 페이지 $0.28/시간 [E3] | WebSocket. 신규 기능은 공식 SDK 미지원, WS 직접 사용 [E2] | ❌ | ZRM(엔터프라이즈 한정) 시 즉시 삭제. 자체 학습 사용 여부 ❓ [E4] |
| **Naver CLOVA Speech (스트리밍)** | ✅ 한/영/일 [N1] | 수치 없음. `semanticEpd` 설정, epdType(gap 등) 응답 [N1] | ✅ 인라인 키워드 부스팅(가중치 0~5) + 도메인 부스팅(최대 30개 ID, 2026-07) [N1][N2] | ✅ semanticEpd [N1] | 스트림 15초당 5원 = **20원/분**(VAT 별도, Basic 플랜만) [N3] | **gRPC만** [N1]. 구 CSR 모바일 SDK(단문) 별도 [N4] | ❌ | ❓ 학습 활용·보관 정책 미확인 |
| **Soniox (추가)** | ✅ 한국어 페이지 [S1] | 수치 없음, "단어 단위 저지연" (벤더 주장) [S1] | ✅ 커스텀 컨텍스트 [S1] (과금 방식 충돌 ⚠️ [S2]) | ❓ | 실시간 **$0.12/시간 ≈ $0.002/분** [S2] | WebSocket [S1] | ❌ | "메모리에서만 처리" (벤더 주장) [S1] |
| **AssemblyAI 최신 실시간 모델 (추가)** | ⚠️ 32개 언어에 한국어 추가(모델명이 문서마다 다름) [AA1] | ❓ | ⚠️ 커스텀 스펠링. 한국어 keyterm 적용 여부 ❓ [AA2] | ❓ | ❓ | WebSocket ❓ | ❌ | ❓ |
| **Apple 네이티브 (SFSpeechRecognizer / iOS 26 SpeechAnalyzer)** | ⚠️ 한국어 지원 여부는 `supportedLocales`로 런타임 확인 [P1][P2] | 문서 수치 없음. volatile(중간) 결과 옵션 [P2] | ⚠️ `contextualStrings`: DictationTranscriber는 반영, SpeechTranscriber는 무시한다는 서드파티 보고 [P3] | 기기 내장 ❓ | **0원** | 네이티브. Expo는 `expo-speech-recognition`(contextualStrings, interimResults, requiresOnDeviceRecognition) [P4] | ✅ (`requiresOnDeviceRecognition`) [P4] | 온디바이스 시 오디오 기기 내 유지 [P4] |
| **Android 네이티브 SpeechRecognizer** | ⚠️ 기기·구글 앱에 따라 다름 ❓ | 부분결과 콜백 0회~여러 번(구현 의존) [P6] | ✅ `EXTRA_BIASING_STRINGS`(API 33+) [P5] | 기기 내장 ❓ | **0원** | 네이티브 / `expo-speech-recognition` [P4] | ⚠️ Android 13+에서 온디바이스, 언어팩 설치 필요 [P4] | 온디바이스 시 기기 내 [P4] |
| **Whisper 계열 온디바이스 (WhisperKit 등)** | ⚠️ Whisper 다국어(한국어 포함). 한국어 스트리밍 수치 ❓ | WhisperKit 논문: 0.46s 지연(영어, M3 Max) [K1] | ⚠️ 프롬프트 기반. 커스텀 어휘는 상용 Argmax SDK [K2] | ❓ | 0원(앱 용량·발열 비용) | iOS(Core ML). RN 연동 ❓ | ✅ | 기기 내 |
| **sherpa-onnx 한국어 스트리밍 Zipformer** | ✅ KsponSpeech 학습 스트리밍 모델 [K3] | ❓ | ❓ (핫워드 기능 한국어 적용 미확인) | ❓ | 0원 | iOS/Android/Flutter 등 [K4] | ✅ | 기기 내 |
| **Qwen3-ASR (오픈 웨이트, 추가)** | ⚠️ 다국어. 네이티브 스트리밍이 아니며 청크 재디코딩 [Q2] | 논문: TTFT 최저 92ms(0.6B, 동시성 벤치) [Q1] | ✅ 컨텍스트 바이어싱 데이터로 학습 [Q1] | ❌ (자체 구현) | 자체 호스팅 GPU 비용 | 자체 서버 | ⚠️ 1.7B/0.6B, 모바일 실시간 ❓ | 자체 통제 |

---

## 3. 후보별 메모

### OpenAI (`gpt-live-transcribe` / `gpt-transcribe`)
- 2026-07-28 출시. `gpt-live-transcribe`는 저지연 스트리밍용, `gpt-transcribe`는 파일 전사와 "커밋된 Realtime 턴의 최종 전사"용이다. 둘 다 자유 형식 컨텍스트, 키워드 힌트, 복수 예상 언어를 지원한다 [O1].
- 발표 수치(OpenAI 자체): Common Voice 22개 언어 오류율 19.70%(이전 `gpt-realtime-whisper` 20.33%). 문맥 인식 ASR 벤치에서 컨텍스트 유무에 따라 의미 정확도 38.5%→44.6% [O7]. **한국어별 수치 없음** [미검증].
- `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-transcribe-diarize`는 2027-02-26 종료 예정 [O1]. 2026-05 출시된 `gpt-realtime-whisper`도 문서는 신규 사용을 권하지 않는다 [O8].
- 이벤트: `conversation.item.input_audio_transcription.delta`(부분), `...completed`(최종) [O3].
- PROVE 관점의 장점: **예상 대사 전체를 컨텍스트로** 넣을 수 있다(형식상 가능). 이 컨텍스트가 거짓 일치를 늘리는지는 실측해야 한다.
- 리스크: 커뮤니티 보고에 따르면 `delay`가 low/medium/high일 때 delta가 아무 이벤트 없이 멈추는 문제가 있다 [O9]. 공식 확인 안 됨.
- 데이터: API 데이터는 옵트인 없으면 학습에 쓰지 않는다. Realtime은 남용 감시 로그를 최대 30일 보관하고 ZDR 대상이다(승인제) [O6].

### Google Cloud Speech-to-Text V2 (Chirp 3)
- ko-KR Chirp 3는 `us`·`eu` 리전에서 모델 적응(adaptation)과 함께 제공된다. `global` 리전 ko-KR은 long/short/telephony 계열뿐이다 [G3].
- StreamingRecognize 지원. 엔드포인팅 민감도로 지연과 정확도를 맞바꾼다. 기본 동작은 발화 뒤 짧은 무음을 기다리는 것이다 [G2].
- 적응: 요청당 최대 1,000 구문. 수치 boost는 무시된다(0~20 범위만 검사). 크고 비표적인 목록은 정확도를 해칠 수 있다는 경고가 있다 [G1]. 대사 한 줄만 구문으로 넣는 방식은 형식상 가능하다.
- 한국 → us 리전 왕복 지연이 1초 예산을 갉아먹는다. 반드시 실측해야 한다.
- 데이터: 스트리밍·동기 오디오는 메모리 처리 후 미저장. 학습은 데이터 로깅 옵트인 프로젝트만(V1에서만 옵션) [G6].

### Azure Speech
- ko-KR 실시간 지원. Phrase list와 커스텀 스피치(텍스트·오디오로 학습)를 지원한다 [A1]. 커스텀 스피치로 "대본체 한국어" 적응 모델을 만들 수 있다는 점이 차별점이다(효과는 미검증).
- Embedded Speech(온디바이스)에 ko-KR 모델이 있다. Android는 확인됐고(API 26+), iOS는 설치 가이드·릴리스노트(1.34.0 프리뷰)와 플랫폼 목록이 서로 충돌한다 [A6]. 임베디드는 별도 승인이 필요하다는 것이 일반적이나 [미검증].
- 실시간 STT 입력·출력 미보관. 오디오 로깅은 기본 꺼짐이고 켜면 30일 보관 [A7][A8].
- 가격 공식 표가 검색에서 렌더되지 않았다. Microsoft Q&A 기준 약 $1/시간 [A3], 다른 답변은 $1.32/시간 [A4]. **[공식 확인 필요]**

### AWS Transcribe Streaming
- ko-KR 스트리밍 지원. 한국어 커스텀 언어모델은 없다 [W1]. 커스텀 어휘 Phrase는 한글 음절·라틴 문자·하이픈·마침표만 허용 [W4].
- 부분결과 안정화: 켜면 마지막 몇 단어만 바뀐다. 정확도가 떨어질 수 있다 [W2][W3].
- **데이터 기본값이 불리하다**: 기본적으로 처리한 음성 입력을 서비스 개선에 쓴다. 옵트아웃하려면 AWS Organizations의 AI 서비스 옵트아웃 정책이 필요하다(단독 계정 불가) [W7]. 서비스 카드는 스트리밍 오디오를 세션 이후 저장하지 않는다고 한다 [W8]. 두 진술의 관계는 불명확하다.
- 가격 출처가 충돌한다: 2026 블로그 $0.024/분(T1) [W6] vs 요금 페이지 예시 $0.01/분 [W5]. **[공식 확인 필요]**
- 한국어 정확도 근거가 없고 데이터 기본값이 불리해, PROVE 우선순위는 낮다. 기본값 그대로 쓰면 CLAUDE.md 원칙("사용자 녹음은 동의 없이 AI 학습에 쓰지 않는다")과 충돌한다. 같은 이유로 Google의 데이터 로깅 할인도 쓰면 안 된다.

### Deepgram
- Nova-3 단일어에 ko/ko-KR이 있다. Nova-3 multilingual(55개 언어)에도 한국어가 있다 [D1].
- **턴 감지 특화 모델 Flux는 GA 언어에 한국어가 없다** [D2]. Deepgram이 "음성 에이전트는 Flux"를 권장하지만 한국어에서는 Nova-3 + endpointing을 써야 한다.
- endpointing 기본 10ms 무음 [D5]. UtteranceEnd는 interim이 1초 주기라서 1000ms 미만은 의미가 없다 [D4].
- 가장 싼 축이다($0.0048/분 + keyterm $0.0013/분) [D3]. 한국어 품질 근거는 없다 [미검증].

### ElevenLabs Scribe
- v2 Realtime: 커밋 전사 중앙값 ~150ms(네트워크 제외) [E1]. 후속 `scribe_v3_live`는 턴 예측 커밋, 다국어 모드, 키워드 라이브러리를 지원하지만 **공식 SDK는 아직 미지원이라 WebSocket을 직접 써야 한다** [E2].
- 키워드: 실시간 요청당 100개/총 1,000자(v3) [E2]. 대사 한 줄(한국어 수십 자)을 통째로 넣을 수 있는 분량이다.
- 가격은 2026-11-17 체인지로그 기준 $0.22/시간 [E3]. 이전 페이지는 $0.28/시간이라 최신 값 확인이 필요하다.
- ZRM(즉시 삭제)은 엔터프라이즈 전용. 자체 학습 사용 여부는 문서에서 확인 못 함 [E4].
- PROVE는 TTS(06)에서 ElevenLabs를 쓸 가능성이 있으므로 벤더 통합 이점이 있다(06 결과에 따라).

### Naver CLOVA Speech
- 스트리밍은 **gRPC 전용**이고 Free 플랜 불가, Basic 플랜만 가능 [N1]. 입력은 16kHz/16bit/mono PCM [N1].
- 2025-11 Streaming 2.0 출시. 2026-07 도메인별 부스팅·금칙어 ID 한도 1→30 [N2].
- `semanticEpd`(의미 기반 발화 종료 판단) 설정이 있다 [N1]. 대사 단위 턴 감지에 유리할 수 있지만 지연 수치는 없다.
- 가격 20원/분(15초 단위 올림) [N3]. RTZR보다 약간 비싸다.
- 모바일 앱에서 gRPC를 직접 쓰기보다 백엔드 중계가 현실적이다. 중계를 거치면 왕복 지연이 늘어난다.

### Return Zero (RTZR, 구 VITO)
- 스트리밍 WebSocket/gRPC [R1]. `sommers_ko`와 `whisper(ko)` 모델에서 키워드 부스팅 [R4].
- 키워드 제약: 한글 음절과 띄어쓰기만, 단어당 20자, 최대 100개. 영어 약어는 한글 발음으로 적어야 한다(예: STT→에스티티) [R4]. 대본 속 영어·숫자 표기와 비교 로직(08)에서 정규화가 필요하다.
- `epd_time` 기본 0.5s, 권장 0.5~1.0s. 짧게 하면 문장 중간 쉼을 끝으로 오인할 위험이 있다 [R3].
- **FINALIZE**: 클라이언트가 확정을 요청하면 서버 EPD를 기다리지 않는다. 벤더 블로그 실험(50발화, sommers_ko, epd 0.5)에서 최종 결과까지 중앙값 636ms 단축 [R3]. PROVE는 "대사 마지막 어절 인식됨 → 즉시 FINALIZE" 전략을 쓸 수 있다.
- 동시 스트리밍 채널: 무료 5, Basic 20 [R2]. 베타 테스트 규모에서는 문제없다.
- 감정·사투리 정확도, 데이터 학습·보관 정책은 검색으로 확인하지 못했다 [미검증, 영업 문의 필요].

### 온디바이스: Apple / Android 네이티브
- Expo에서는 `expo-speech-recognition`(jamsch) 하나로 iOS·Android 네이티브 인식기를 쓸 수 있다. `contextualStrings`(Android 12+, iOS 17+), `interimResults`, `requiresOnDeviceRecognition`을 지원한다. iOS에서 해당 로케일 온디바이스가 없으면 `not-allowed` 오류 [P4].
- iOS 26 SpeechAnalyzer: 로케일은 `supportedLocales`/`installedLocales`로 런타임 확인 [P1][P2]. 서드파티 보고로는 `contextualStrings`가 DictationTranscriber에서만 반영된다 [P3]. 한국어 SpeechTranscriber 지원 여부는 확인 못 함 [미검증].
- Android: `EXTRA_BIASING_STRINGS`(API 33+) [P5]. 부분결과 콜백 빈도는 구현마다 다르다 [P6]. 기기·OEM별 편차가 커서 일관된 품질을 보장하기 어렵다.
- 장점: 비용 0원, 네트워크 왕복 없음, 녹음이 기기를 떠나지 않는다(map.md의 "녹음 데이터 처리" 미결 항목에 유리). 단점: 정확도·바이어싱 효과·기기 편차를 통제할 수 없다. **비교 기준선(baseline)으로 측정할 가치가 있다.**

### 온디바이스: Whisper 계열 / sherpa-onnx / Qwen3-ASR
- WhisperKit 논문: Apple 기기 실시간 스트리밍, 지연 0.46s·WER 2.2%. 다만 **영어 LibriSpeech, M3 Max 측정**이라 한국어·폰 성능과는 무관하다 [K1]. 커스텀 어휘·스트리밍 API는 상용 Argmax SDK [K2].
- sherpa-onnx: KsponSpeech로 학습한 한국어 스트리밍 Zipformer(int8 포함)가 공개돼 있다 [K3]. 모바일 바인딩이 있다 [K4]. 대본 낭독·감정 발화 정확도는 미검증이다. HF 스캐너가 encoder 파일을 "suspicious"로 표시했으므로 사용 전 확인이 필요하다 [K3].
- Qwen3-ASR: 기술 보고서상 컨텍스트 바이어싱·스트리밍 강화 데이터로 학습, 0.6B TTFT 최저 92ms [Q1]. 네이티브 스트리밍이 아니라 청크마다 재디코딩한다 [Q2]. 경상 방언 CER 5.94%(1.7B 기본, 300발화, 자체 보고 파인튜닝 카드) [Q3]. Phase 0에서는 서버 GPU 운영 부담 때문에 비추천. **Phase 1 자체 호스팅 후보로 기록만** 해 둔다.

---

## 4. 프로토타입에서 실측해야 할 항목

벤더 공개 자료로는 결정할 수 없는 것들이다. 09(턴테이킹 체감) 프로토타입과 같은 하네스로 측정한다.

**테스트 세트(최소)**: AI 생성 대본(11)에서 대사 30줄 × 배우 3명 이상(서울말 1, 경상/부산 1 이상). 각 줄을 ①평이하게 ②외치며 ③울먹이며 ④속삭이며 녹음한다. 줄마다 **일부러 틀린 버전**(어절 바꿈·빠뜨림·순서 바꿈)도 1개씩 녹음한다. 무음이 섞인 실제 폰 마이크 녹음과 이어폰 녹음을 모두 포함한다.

| # | 측정 항목 | 정의 | 판단 기준(제안) |
|---|---|---|---|
| 1 | 첫 부분결과 지연 | 발화 시작 → 첫 partial 수신 | 화면 피드백용. 참고치 |
| 2 | **발화 종료 → 최종결과 지연** | 실제 발화 끝(수동 라벨) → final/committed 수신 | 1초 예산 중 STT 몫(예: ≤400ms)을 넘는지 |
| 3 | 조기 확정 전략 효과 | "대사 마지막 어절이 partial에 등장" 시점 vs 벤더 EPD 시점, 그리고 RTZR FINALIZE·OpenAI 수동 commit의 효과 | 07(턴 종료) 결정의 입력값 |
| 4 | CER (조건별) | 평이/외침/울먹임/속삭임 × 표준어/경상 | 조건별 최악값 |
| 5 | **대사 일치 판정 정확도** | 맞게 말한 줄을 "일치"로, 틀린 줄을 "불일치"로 판정한 비율(08 비교 로직 적용 후) | CER보다 이 값이 제품 지표다 |
| 6 | **바이어싱의 거짓 일치율** | 틀린 버전을 기대 대사로 바이어싱했을 때 STT가 원문으로 "교정"해 버린 비율. 힌트 없음/키워드만/대사 전체 비교 | 거짓 일치가 늘면 힌트 세기를 낮춘다 |
| 7 | 문장 중간 쉼 오판 | 극적 휴지(1~2초) 도중 최종결과가 잘리는 비율 | 연기 대사는 중간 쉼이 많다 |
| 8 | 리전 왕복 지연 | 한국 LTE/Wi-Fi에서 us 리전(Google) vs 국내(RTZR/CLOVA) | 2번 지연에 직접 반영 |
| 9 | 원가 | 연습 1분당 실제 과금(최소 과금 단위, 무음 구간 과금 포함) | map.md의 "AI 비용 구조" 입력값 |
| 10 | 안정성 | 30분 연속 세션 중 끊김·delta 정지(OpenAI 보고된 버그 [O9]) | 0회 목표 |

**후보 우선순위**: RTZR `sommers_ko`, OpenAI `gpt-live-transcribe`는 필수. Google Chirp 3(us), ElevenLabs Scribe v3 Live는 2순위. 네이티브(`expo-speech-recognition`)는 비용 0원 기준선으로 함께 측정한다.

**벤더에 서면 확인할 것**: RTZR·CLOVA의 고객 음성 학습 활용·보관 기간, ElevenLabs의 비-ZRM 학습 정책, Azure·AWS·Google Chirp 3의 현재 공식 단가.

---

## 5. 출처

※ 아래 URL은 공식 도메인으로 한정한 검색이 돌려준 것이다. 페이지를 직접 열어 대조하지는 못했다(1절 "조사 방법과 한계" 참조).

**OpenAI**
- [O1] Changelog / Migration guide — https://developers.openai.com/api/docs/changelog , https://developers.openai.com/cookbook/examples/migrating_from_whisper_to_gpt_transcribe
- [O2] GPT-Live-Transcribe 모델 페이지 — https://developers.openai.com/api/docs/models/gpt-live-transcribe
- [O3] Realtime transcription 가이드 — https://developers.openai.com/api/docs/guides/realtime-transcription ; Accept call 레퍼런스(delay 값) — https://developers.openai.com/api/reference/resources/realtime/subresources/calls/methods/accept
- [O4] Pricing — https://developers.openai.com/api/docs/pricing
- [O5] VAD 가이드 / 세션 레퍼런스 — https://developers.openai.com/api/docs/guides/realtime-vad , https://developers.openai.com/api/reference/resources/realtime/subresources/transcription_sessions/methods/create
- [O6] Data controls — https://developers.openai.com/api/docs/guides/your-data
- [O7] 출시 공지(커뮤니티 공식 공지) — https://community.openai.com/t/gpt-live-transcribe-and-gpt-transcribe-two-new-transcription-models-in-the-api/1388318
- [O8] gpt-realtime-whisper 모델 / 2026-05 발표 — https://developers.openai.com/api/docs/models/gpt-realtime-whisper , https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/
- [O9] 커뮤니티 버그 보고(비공식) — https://community.openai.com/t/gpt-live-transcribe-deltas-stop-mid-item-with-no-event-and-audio-appended-after-that-is-never-transcribed/1403323

**Google**
- [G1] Model adaptation — https://docs.cloud.google.com/speech-to-text/docs/adaptation-model
- [G2] Chirp 3 — https://docs.cloud.google.com/speech-to-text/docs/models/chirp-3
- [G3] V2 지원 언어 — https://docs.cloud.google.com/speech-to-text/docs/speech-to-text-supported-languages
- [G4] Voice activity events — https://docs.cloud.google.com/speech-to-text/docs/voice-activity-events
- [G5] Pricing — https://cloud.google.com/speech-to-text/pricing
- [G6] Data usage FAQ / Data logging — https://docs.cloud.google.com/speech-to-text/docs/v1/data-usage-faq , https://docs.cloud.google.com/speech-to-text/docs/v1/data-logging

**Microsoft Azure**
- [A1] Language support — https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support
- [A2] Release notes — https://learn.microsoft.com/en-us/azure/ai-services/speech-service/releasenotes
- [A3] Q&A ($1/h, 비공식) — https://learn.microsoft.com/en-us/answers/questions/2155625/speech-to-text-costing-1-hr-is-crazy-no-bulk-avail ; 공식 요금 페이지 — https://azure.microsoft.com/en-us/pricing/details/speech/
- [A4] Q&A ($1.32/h, 비공식) — https://learn.microsoft.com/en-us/answers/questions/5608069/pricing-and-usage-of-pronunciation-assessment-feat
- [A5] Speech SDK — https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-sdk
- [A6] Embedded Speech / SDK 설치 — https://learn.microsoft.com/en-us/azure/ai-services/speech-service/embedded-speech , https://learn.microsoft.com/en-us/azure/ai-services/speech-service/quickstarts/setup-platform
- [A7] Transparency note — https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/speech-service/speech-to-text/transparency-note
- [A8] Audio logging — https://learn.microsoft.com/en-us/azure/ai-services/speech-service/logging-audio-transcription

**AWS**
- [W1] Supported languages — https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html
- [W2] StartStreamTranscription — https://docs.aws.amazon.com/transcribe/latest/APIReference/API_streaming_StartStreamTranscription.html
- [W3] 부분결과 안정화 블로그 — https://aws.amazon.com/blogs/machine-learning/amazon-transcribe-now-supports-partial-results-stabilization-for-streaming-audio/
- [W4] Developer guide(커스텀 어휘 문자 제한) — https://docs.aws.amazon.com/pdfs/transcribe/latest/dg/transcribe-dg.pdf
- [W5] Pricing — https://aws.amazon.com/transcribe/pricing/
- [W6] AWS ML 블로그($0.024/분 언급) — https://aws.amazon.com/blogs/machine-learning/live-meeting-assistant-with-amazon-transcribe-amazon-bedrock-and-strands-agents/
- [W7] Opt-out — https://docs.aws.amazon.com/transcribe/latest/dg/opt-out.html , https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ai-opt-out_all.html
- [W8] AI Service Card — https://docs.aws.amazon.com/ai/responsible-ai/transcribe-speech-recognition/overview.html

**Deepgram**
- [D1] Models & languages — https://developers.deepgram.com/docs/models-languages-overview ; 2026-10-23 changelog — https://developers.deepgram.com/changelog/2026/10/23
- [D2] Live audio 레퍼런스 / Flux vs Nova-3 — https://developers.deepgram.com/reference/speech-to-text/listen-streaming , https://developers.deepgram.com/docs/flux/flux-nova-3-comparison
- [D3] Pricing — https://deepgram.com/pricing
- [D4] Utterance End — https://developers.deepgram.com/docs/utterance-end
- [D5] Endpointing — https://developers.deepgram.com/docs/endpointing

**ElevenLabs**
- [E1] Scribe v2 Realtime 발표 / Models — https://elevenlabs.io/blog/introducing-scribe-v2-realtime , https://elevenlabs.io/docs/models
- [E2] STT 기능 문서 / 2026-11-09 changelog — https://elevenlabs.io/docs/overview/capabilities/speech-to-text , https://elevenlabs.io/docs/changelog/2026/11/9
- [E3] 2026-11-17 changelog / API pricing — https://elevenlabs.io/docs/changelog/2026/11/17 , https://elevenlabs.io/pricing/api
- [E4] Zero Retention Mode — https://elevenlabs.io/docs/eleven-api/resources/zero-retention-mode

**Naver CLOVA**
- [N1] 실시간 스트리밍 인식 API — https://api.ncloud-docs.com/docs/ai-application-service-clovaspeech-grpc
- [N2] 릴리스 노트 — https://guide.ncloud-docs.com/docs/clovaspeech-releasenote
- [N3] 요금 — https://www.ncloud.com/charge/region/de (CLOVA Speech 항목), 사용 준비 — https://guide.ncloud-docs.com/docs/clovaspeech-spec
- [N4] CSR 모바일 SDK 예제 — https://api.ncloud-docs.com/docs/en/ai-naver-clovaspeechrecognition-mobilesdk-api-example

**Return Zero (RTZR)**
- [R1] Streaming STT — https://developers.rtzr.ai/docs/en/stt-streaming/ (WebSocket: https://developers.rtzr.ai/docs/en/stt-streaming/websocket/ , gRPC: https://developers.rtzr.ai/docs/en/stt-streaming/grpc/)
- [R2] 요금 / 2025-05 가격 공지 — https://developers.rtzr.ai/docs/en/pricing/ , https://developers.rtzr.ai/docs/en/changelog/2025/20250519/
- [R3] FINALIZE 블로그(벤더 실험) — https://blog.rtzr.ai/streaming-stt-finalize/
- [R4] 키워드 부스팅 — https://developers.rtzr.ai/docs/en/stt-file/keywords/

**기타 상용**
- [S1] Soniox 한국어 — https://soniox.com/speech-to-text/korean
- [S2] Soniox 요금 — https://soniox.com/pricing
- [AA1] AssemblyAI 다국어 스트리밍 — https://www.assemblyai.com/blog/multilingual-speech-to-text-api-universal-3-pro , https://www.assemblyai.com/docs/streaming/universal-streaming/multilingual-transcription
- [AA2] AssemblyAI 한국어 — https://www.assemblyai.com/languages/korean

**온디바이스 / 오픈 모델**
- [P1] SFSpeechRecognizer — https://developer.apple.com/documentation/speech/sfspeechrecognizer
- [P2] SpeechTranscriber / WWDC25 세션 277 — https://developer.apple.com/documentation/speech/speechtranscriber , https://developer.apple.com/videos/play/wwdc2025/277/
- [P3] DictationTranscriber(Apple) — https://developer.apple.com/documentation/speech/dictationtranscriber ; contextualStrings 동작 관찰(서드파티) — https://dev.to/simple_memo/ios-26-didnt-kill-custom-vocabulary-youre-adding-it-to-the-wrong-module-5bdc
- [P4] expo-speech-recognition — https://github.com/jamsch/expo-speech-recognition
- [P5] RecognizerIntent — https://developer.android.com/reference/android/speech/RecognizerIntent
- [P6] RecognitionListener — https://developer.android.com/reference/android/speech/RecognitionListener
- [K1] WhisperKit 논문 — https://arxiv.org/abs/2507.10860
- [K2] WhisperKit Core ML 모델카드 — https://huggingface.co/argmaxinc/whisperkit-coreml
- [K3] sherpa-onnx 한국어 스트리밍 Zipformer — https://huggingface.co/k2-fsa/sherpa-onnx-streaming-zipformer-korean-2024-06-16
- [K4] sherpa-onnx 패키지 — https://pub.dev/documentation/sherpa_onnx/latest/
- [Q1] Qwen3-ASR Technical Report — https://arxiv.org/pdf/2601.21337
- [Q2] Qwen3-ASR 스트리밍 통합 사례(커뮤니티) — https://github.com/OHF-Voice/wyoming-faster-whisper/pull/139
- [Q3] 방언 파인튜닝 모델카드(자체 보고) — https://huggingface.co/ThakiCloud/Thaki-ASR-KO-Dialects-v1
