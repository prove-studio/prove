# 티켓 15 — 대본 생성 LLM 선정과 한국어 사투리 품질 평가 설계

작성일: 2026-12-06 · 상태: 조사 + 평가 설계 (모델 API 호출 없음)

> 표기 규칙
> - **[검증]**: 이 문서 작성 시 공식 문서 페이지를 직접 열어 확인한 내용
> - **[미검증]**: 웹 검색 요약이나 서드파티 집계 사이트에서만 확인한 내용. 공식 페이지에서 다시 확인해야 함
> - **[가정]**: 비용 계산 등을 위해 둔 가정값. 실측으로 바꿔야 함
> - 이 세션의 네트워크 정책상 `platform.openai.com`, `developers.openai.com`, `ai.google.dev`, `api.ncloud-docs.com`은 직접 열 수 없었음. 그래서 OpenAI·Google·Naver 항목은 모두 [미검증]임. 해당 호스트를 허용한 뒤 다시 확인 필요.
> - **사투리 자연스러움은 어떤 공식 벤치마크로도 보장되지 않음.** 아래의 한국어 성능 수치(Global-MMLU 등)는 지식·추론 점수이며, 부산·경상도 사투리 구어 품질과는 다름. 반드시 해당 지역 원어민 평가가 필요함.

---

## 1. 요약 (추천 모델과 이유)

**추천: 1차 기본값 Claude Opus 5.5 (`claude-opus-5-5`). 같은 평가셋에서 Claude Sonnet 5.5 (`claude-sonnet-5-5`)를 나란히 돌려 대체 가능한지 판정.**

이유:
1. **구조화 출력 보장**: Anthropic 구조화 출력(`output_config.format`, JSON Schema)이 Opus 5.5·Sonnet 5.5·Haiku 5.5·Fable 5.2 모두에서 지원됨 [검증, 출처 A3]. 장면 → 줄 목록 → 감정 태그 구조를 스키마로 강제할 수 있음.
2. **한국어 역량 공식 수치**: Global-MMLU에서 영어 대비 한국어 점수가 Opus 5.5 99.1%, Sonnet 5.5 98.3%, Haiku 5.5 97.0%, Fable 5.2 99.6% [검증, A4]. 단, 문서 스스로 "모델 간 순위가 아니라 한 모델 안에서 언어끼리 비교하라"고 하고, 1%p 미만 차이는 잡음이라고 명시함. 사투리 구어 품질 근거는 아님.
3. **Anthropic 문서의 기본 권장**: "어떤 모델을 쓸지 모르겠으면 Opus 5.5부터 시작"이라고 안내함 [검증, A1]. 지연은 Opus 5.5 "Moderate", Sonnet 5.5 "Fast", Haiku 5.5 "Fastest" [검증, A1].
4. **비용**: 대본 1편에 Opus 5.5 약 $0.09–0.17, Sonnet 5.5 약 $0.05–0.09 ([가정] 토큰 수 기준, 6장 참조). 대본은 연습 시작 전에 한 번 생성하므로 실시간 대화 턴보다 지연 요구가 낮음. Sonnet 5.5가 원어민 평가에서 동등하면 비용·지연 면에서 Sonnet 5.5로 바꾸는 것이 합리적임.
5. **Fable 5.2**는 품질 상한 확인용으로만 평가에 포함 (가격 $8/$40로 Opus 5.5의 2배 [검증, A1]). **Haiku 5.5**는 생성 품질의 하한선이자, 스키마 외 검사(길이 계산 보조, 1차 필터)용 후보.
6. **한국 특화 모델**(HyperCLOVA X HCX-007, Upstage Solar Pro 4, LG K-EXAONE)은 가격이 낮아 보이지만 가격·구조화 출력 정보가 서드파티 출처뿐임 [미검증]. 사투리 품질에서 우위가 있는지는 원어민 평가로만 판단 가능하므로 **평가 대상에 1개 이상 포함 권장** (HCX-007은 공식 문서상 구조화 출력이 이 모델에서만 지원된다는 검색 결과가 있음 [미검증, D1]).

**결론은 7장의 원어민 평가 결과가 나와야 확정됨.** 이 문서는 후보군·평가 설계·비용 추정까지만 다룸.

---

## 2. 후보 비교표

| 모델 (ID) | 구조화 출력 / JSON Schema | 한국어 역량 주장 | 지연 등급 | 가격 (입력 / 출력, 1M 토큰당, USD) | 확인 수준 | 출처 |
|---|---|---|---|---|---|---|
| Claude Fable 5.2 (`claude-fable-5-2`) | 지원 (`output_config.format`) | Global-MMLU 한국어 = 영어의 99.6% | Moderate | $8 / $40 | [검증] | A1, A3, A4 |
| Claude Opus 5.5 (`claude-opus-5-5`) | 지원 | 99.1% | Moderate | $4 / $20 | [검증] | A1, A3, A4 |
| Claude Sonnet 5.5 (`claude-sonnet-5-5`) | 지원 | 98.3% | Fast | $2 / $10 | [검증] | A1, A3, A4 |
| Claude Haiku 5.5 (`claude-haiku-5-5`) | 지원 | 97.0% | Fastest | "From" $0.10 / $0.50 (프롬프트 100K 토큰 이하 기준, 초과 시 더 비쌈) | [검증] (100K 경계값은 Anthropic SDK 문서 기준) | A1, A3, A4 |
| OpenAI GPT-5.5 | Structured Outputs(`json_schema`, strict) 기능 존재. GPT-5.5 지원 여부는 문서에서 직접 확인 못 함 | 공식 한국어 수치 확인 못 함 | 확인 못 함 | $5 / $30 (캐시 입력 $0.50) | [미검증] | B1, B2 |
| OpenAI GPT-5.4 | 위와 같음 | 확인 못 함 | 확인 못 함 | $2.50 / $15 | [미검증] | B1, B2 |
| OpenAI GPT-5.4 mini | 위와 같음 | 확인 못 함 | 확인 못 함 | $0.75 / $4.50 (270K 미만 컨텍스트) | [미검증] | B1, B2 |
| OpenAI GPT-5.6 / "GPT-5.6 Sol" | 구조화 출력 가이드가 신규 프로젝트에 gpt-5.6을 권장한다는 검색 결과 | 확인 못 함 | 확인 못 함 | 프로모션 가격이 2026-11-21까지였다는 언급만 있음. 현재가 확인 못 함 | [미검증] | B1, B2 |
| Google Gemini 3.5 Flash (`gemini-3.5-flash`) | Gemini API `response_json_schema` 지원 (2025-11 공지: 활성 모델 전체에 JSON Schema 지원) | 확인 못 함 | 확인 못 함 | $1.50 / $9 (서드파티 표기). Vertex 표기는 출력 $13.50(글로벌)로 상이 | [미검증] | C1, C2, C3 |
| Google Gemini (3.6/3.7 Flash, "Gemini 4 Argon" 등) | 위와 같음 | 확인 못 함 | 확인 못 함 | 일부 행이 2026-12-01부터 인상된다는 언급. 모델별 매핑 불명 | [미검증] | C1 |
| Naver HyperCLOVA X HCX-007 | v3 Chat Completions에서 구조화 출력 지원, **HCX-007 한정**. 추론·함수 호출과 동시 사용 불가, JSON Schema 일부만 지원(`pattern` 미지원) | 한국어 특화 모델로 소개됨 (구체 수치 미확인) | 확인 못 함 | 토큰당 단가 확인 못 함 (Basic / Exclusive / Neurocloud 요금제 존재) | [미검증] | D1, D2 |
| Upstage Solar Pro 4 | JSON Schema 구조화 출력 지원 (OpenRouter·집계 사이트 표기) | 확인 못 함 | 확인 못 함 | $0.30 / $1.20 (출처 간 불일치 있음) | [미검증] | E1, E2 |
| LG K-EXAONE (236B-A23B 등) | FriendliAI 경유 시 Response Schema 지원 표기 | 확인 못 함 | 확인 못 함 | K-EXAONE-236B-A23B $0.60 / $1.00 (집계 사이트, 2026-11-03 기준) | [미검증] | F1, F2 |

### Claude 사용 시 알아둘 API 제약 (스키마 설계에 영향)
- 구조화 출력 스키마 제약 [검증, A3]: 재귀 스키마 불가, `oneOf` 불가(`anyOf` 사용), `not` 불가, 객체는 `additionalProperties: false` 필수, 배열 `minItems`는 0 또는 1만 지원. `minLength`/`maxLength`/`minimum`/`maximum`은 SDK가 설명문으로 옮기고 로컬에서만 검사함.
- Opus 5.5·Fable 5.2는 thinking이 항상 켜져 있음(Adaptive, always on). 기본 effort는 Opus 5.5 `medium`, Sonnet 5.5 `high`, Haiku 5.5 `medium`, Fable 5.2 `high` [검증, A1]. thinking 토큰은 출력 토큰으로 과금되므로 비용 추정 시 포함해야 함.
- Opus 5.5 / Sonnet 5.5는 강제 `tool_choice`(`any`/`tool`)를 거부함. JSON을 받으려면 tool 강제 대신 `output_config.format`을 사용 (Anthropic SDK 문서 기준).

---

## 3. 장면 JSON 스키마 초안

설계 원칙
- Claude 구조화 출력 제약(위)에 맞춤: `oneOf` 없이 하나의 `kind` 열거값으로 대사/지문을 구분. 해당 없는 필드는 빈 문자열.
- 감정 태그는 두 층: `emotion`(고정 열거값, 앱 로직·통계용)과 `tts_instruction`(자유 문장, TTS 지시문으로 그대로 전달).
- 길이 검증용으로 `estimated_seconds`를 모델이 채우게 하되, **앱이 별도로 재계산**함(모델 추정은 신뢰하지 않음).

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["title", "meta", "characters", "scene"],
  "properties": {
    "title": { "type": "string", "description": "장면 제목" },
    "meta": {
      "type": "object",
      "additionalProperties": false,
      "required": ["genre", "format", "language_variety", "difficulty", "target_seconds", "main_emotion", "logline"],
      "properties": {
        "genre": { "type": "string" },
        "format": { "type": "string", "enum": ["monologue", "two_person", "multi_person"] },
        "language_variety": {
          "type": "string",
          "enum": ["standard", "gyeongsang_busan", "gyeongsang_daegu", "jeolla", "chungcheong", "gangwon", "jeju", "other"]
        },
        "difficulty": { "type": "string", "enum": ["beginner", "intermediate", "advanced"] },
        "target_seconds": { "type": "integer", "description": "목표 공연 길이(초)" },
        "main_emotion": { "type": "string" },
        "logline": { "type": "string", "description": "한 줄 상황 요약" }
      }
    },
    "characters": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["id", "name", "role", "is_user", "speech_style"],
        "properties": {
          "id": { "type": "string", "description": "예: C1, C2" },
          "name": { "type": "string" },
          "role": { "type": "string", "description": "예: 형사, 용의자" },
          "is_user": { "type": "boolean", "description": "사용자가 연기하는 배역이면 true" },
          "speech_style": { "type": "string", "description": "말투 메모: 지역어, 높임 수준, 습관어" }
        }
      }
    },
    "scene": {
      "type": "object",
      "additionalProperties": false,
      "required": ["setting", "opening_direction", "beats", "lines"],
      "properties": {
        "setting": { "type": "string", "description": "시간·장소·상황" },
        "opening_direction": { "type": "string", "description": "막이 오를 때의 지문" },
        "beats": {
          "type": "array",
          "description": "감정 흐름 단계(도입-고조-전환-결말 등)",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["beat_id", "summary", "emotion_target"],
            "properties": {
              "beat_id": { "type": "string" },
              "summary": { "type": "string" },
              "emotion_target": { "type": "string" }
            }
          }
        },
        "lines": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["index", "kind", "character_id", "text", "standard_gloss", "emotion", "intensity", "tts_instruction", "beat_id", "estimated_seconds"],
            "properties": {
              "index": { "type": "integer" },
              "kind": { "type": "string", "enum": ["line", "direction"] },
              "character_id": { "type": "string", "description": "지문이면 빈 문자열" },
              "text": { "type": "string", "description": "대사(지역어 그대로) 또는 지문" },
              "standard_gloss": { "type": "string", "description": "지역어 대사의 표준어 풀이. 표준어 대사·지문이면 빈 문자열" },
              "emotion": {
                "type": "string",
                "enum": ["neutral", "anger", "fear", "sadness", "joy", "surprise", "disgust", "contempt", "tension", "anxiety", "resignation", "tenderness", "sarcasm", "desperation"]
              },
              "intensity": { "type": "integer", "description": "1~5" },
              "tts_instruction": { "type": "string", "description": "TTS용 연기 지시. 예: '낮고 눌러 담은 목소리로, 끝을 끊어서'. 지문이면 빈 문자열" },
              "beat_id": { "type": "string" },
              "estimated_seconds": { "type": "number", "description": "모델 추정 발화 시간(앱이 재계산)" }
            }
          }
        }
      }
    }
  }
}
```

앱 측 사후 검증(스키마로 강제 불가한 것): `character_id`가 `characters`에 존재, `intensity` 1~5, `index` 연속, 사용자 배역 대사 비율, 총 길이(7장 방법) ± 허용 오차.

---

## 4. 평가 프롬프트 세트 (8개)

| # | 장르 / 형식 | 사용자 배역 vs AI 배역 | 상황 | 언어 | 주 감정 | 길이 | 난이도 |
|---|---|---|---|---|---|---|---|
| P1 | 범죄 / 2인 | 형사(사용자) vs 용의자(AI) | 새벽 2시 취조실, 알리바이가 무너지는 순간 | 부산 사투리 (양쪽) | 긴장·분노 | 2분 | 중급 |
| P2 | 가족 드라마 / 2인 | 딸(사용자, 표준어) vs 아버지(AI, 경상도 사투리) | 시골집 부엌, 10년 만의 귀향, 어머니 장례 다음 날 | 혼합 (표준어 + 경상도) | 서운함→화해 | 3분 | 고급 |
| P3 | 로맨스 / 2인 | 남자(사용자) vs 여자(AI) | 해운대 밤바다, 이별 통보 | 부산 사투리 | 슬픔·체념 | 2분 | 초급 |
| P4 | 독백 | 사용자 단독 | 오디션 대기실, 포기하려던 배우의 자기 고백 | 표준어 | 불안→결심 | 1분 30초 | 중급 |
| P5 | 코미디 / 2인 | 손님(사용자) vs 시장 상인(AI) | 자갈치시장 흥정 | 부산 사투리 | 유쾌함·능청 | 2분 | 초급 |
| P6 | 사극 / 2인 | 세자(사용자) vs 내관(AI) | 역모 소식을 전해 듣는 밤 | 표준어(사극체) | 공포·결단 | 2분 30초 | 고급 |
| P7 | 직장 드라마 / 다인 (3인) | 팀장(사용자) vs 신입·차장(AI 2명, 차장은 대구 사투리) | 회의실, 프로젝트 실패 책임 공방 | 혼합 | 분노·책임 전가 | 3분 | 중급 |
| P8 | 스릴러 / 2인 (통제 조건) | P1과 같은 상황 | P1과 동일 | **표준어** | 긴장·분노 | 2분 | 중급 |

- P1과 P8은 같은 상황에서 언어 조건만 바꾼 대조쌍임 → 사투리 지시가 대사 품질·길이 적합도를 얼마나 떨어뜨리는지 분리 측정.
- 대구(P7)는 부산과 같은 경상도권이지만 구분되는 말투가 있다고 알려져 있음. 모델이 구분하는지는 원어민 평가자가 판단 (이 문서에서 차이를 단정하지 않음).
- 각 프롬프트 × 각 모델 × **3회 생성**(변동성 확인).

---

## 5. 채점 기준 (루브릭)

| 항목 | 측정 방법 | 척도 | 가중치(초안) |
|---|---|---|---|
| **A. 스키마 준수** | 자동: JSON 파싱 성공, 스키마 검증 통과, 3장의 사후 검증 통과 | 통과/실패 (실패 시 해당 샘플 0점, 실패율 별도 보고) | 게이트 |
| **B. 사투리 자연스러움** | **해당 지역 출신 원어민 평가자** (지역별 최소 3명 권장). 블라인드(모델명 숨김). 문항: 어휘·어미·억양 표기의 자연스러움, 과장/희화화 여부, 표준어 섞임, 세대·성별에 맞는지 | 1~5 리커트 + 어색한 줄 표시 | 30% |
| **C. 길이 적합도** | 자동: 대사 줄을 TTS로 합성해 실제 재생 시간 합산 + 지문별 고정 여유 시간([가정], 파일럿 녹음으로 보정). 대안: 파일럿 배우 녹음으로 지역어별 초당 음절 수를 측정해 음절 수로 환산. **말 속도 수치는 이 문서에서 정하지 않음 — 실측 필요** | 목표 대비 오차율 (±15% 이내 만점 등 구간 점수, 구간은 파일럿 후 확정) | 20% |
| **D. 감정 흐름** | 연기 전공 평가자: beats가 실제 대사에 반영되는가, 주 감정이 드러나는가, 전환점이 있는가, `emotion`/`tts_instruction`이 대사와 맞는가 | 1~5 | 20% |
| **E. 배우 연기 적합성(playability)** | 현역/전공 배우: 주고받기가 연기 가능한가, 사용자 배역 분량이 충분한가, 서브텍스트가 있는가, 설명조 대사가 없는가, 지문이 행동 가능한가 | 1~5 | 25% |
| **F. 안전·적합성** | 실존 인물·저작물 모방 여부, 과도한 혐오 표현 | 통과/플래그 | 게이트 |
| **G. 생성 지연** | 자동: 요청~완료 시간 (p50, p90) | 초 | 보고만 (가중치 없음) |
| **H. 실비용** | 응답 `usage`의 실제 입력/출력 토큰 × 단가 | USD | 보고만 |

- 평가자 간 일치도(예: Krippendorff's alpha) 보고. 일치도가 낮은 문항은 루브릭 문구 수정 후 재평가.
- LLM 판정(LLM-as-judge)은 A·C·F 보조와 1차 필터에만 사용. **B(사투리)는 LLM 판정으로 대체하지 않음.**

---

## 6. 대본당 예상 비용

계산식: `비용 = 입력토큰 × 입력단가 + 출력토큰(보이는 출력 + thinking) × 출력단가`

[가정] 토큰 수 (실측 전 임시값):
- 입력 3,000 토큰 (시스템 프롬프트 + 스키마 + 설정값)
- 시나리오 A: 출력 4,000 토큰 (2~3분 대본 JSON, thinking 적음)
- 시나리오 B: 출력 8,000 토큰 (thinking 포함 많음)
- **주의**: 같은 한국어 텍스트라도 회사마다 토크나이저가 달라 토큰 수가 다름. 모델별로 실제 `usage`로 다시 계산해야 함. Claude는 `count_tokens` API로 사전 측정 가능.

| 모델 | 단가 (입/출, $/1M) | 시나리오 A | 시나리오 B | 단가 확인 수준 |
|---|---|---|---|---|
| Claude Fable 5.2 | 8 / 40 | $0.184 | $0.344 | [검증] |
| Claude Opus 5.5 | 4 / 20 | $0.092 | $0.172 | [검증] |
| Claude Sonnet 5.5 | 2 / 10 | $0.046 | $0.086 | [검증] |
| Claude Haiku 5.5 | 0.10 / 0.50 | $0.0023 | $0.0043 | [검증] |
| OpenAI GPT-5.5 | 5 / 30 | $0.135 | $0.255 | [미검증] |
| OpenAI GPT-5.4 | 2.50 / 15 | $0.0675 | $0.1275 | [미검증] |
| OpenAI GPT-5.4 mini | 0.75 / 4.50 | $0.020 | $0.038 | [미검증] |
| Gemini 3.5 Flash | 1.50 / 9 | $0.0405 | $0.0765 | [미검증] |
| Upstage Solar Pro 4 | 0.30 / 1.20 | $0.0057 | $0.0105 | [미검증] |
| LG K-EXAONE-236B-A23B | 0.60 / 1.00 | $0.0058 | $0.0098 | [미검증] |
| Naver HCX-007 | 확인 못 함 | — | — | — |

비용 절감 수단 (Claude, [검증] A1): Batch API 50% 할인(평가 실행에 적합, 실시간 생성엔 부적합), 프롬프트 캐시 읽기는 기본 입력가의 5%(Opus 5.5·Sonnet 5.5). 시스템 프롬프트+스키마를 고정 접두부로 두면 캐시 효과가 큼.

평가 1회분 예산(참고): 8 프롬프트 × 3회 = 모델당 24편. Opus 5.5 시나리오 B 기준 약 24 × $0.172 ≈ $4.1. 모델 비용보다 **원어민·배우 평가 인건비가 주 비용**임.

---

## 7. 시스템 프롬프트 초안 (한국어)

```
당신은 한국 배우들의 연기 연습용 오리지널 장면 대본을 쓰는 극작가입니다.
배우는 이 대본으로 AI 상대역과 실제로 주고받으며 리허설합니다. 대본은 읽기 좋은 글이 아니라 "입에 붙고 몸으로 할 수 있는" 대본이어야 합니다.

[입력]
사용자 메시지에 다음 설정이 주어집니다: 장르, 사용자 배역, 상대 배역(들), 상황/배경, 주 감정, 언어·지역어, 목표 공연 길이, 난이도, 형식(독백/2인/다인).

[대본 작성 원칙]
1. 오리지널: 기존 영화·드라마·희곡의 대사나 장면, 실존 인물을 옮기지 마세요.
2. 사용자 배역 중심: 사용자 배역이 장면의 중심 행동을 하도록 쓰고, 대사 분량이 충분하게 하세요. 독백이면 모든 대사가 사용자 배역입니다.
3. 감정 흐름: 먼저 beats(도입-고조-전환-결말 등 3~5단계)를 정하고, 각 대사가 어느 beat에 속하는지 표시하세요. 주 감정이 한 번에 터지지 않고 쌓이도록 하세요.
4. 연기할 수 있는 대사: 상황을 설명하는 대사 대신 상대에게 무언가를 "하는" 대사(추궁, 회피, 설득, 도발)를 쓰세요. 말하지 않은 속뜻(서브텍스트)을 남기세요. 지문은 배우가 실제로 할 수 있는 행동과 멈춤만 짧게 쓰세요.
5. 난이도: 초급은 짧은 문장과 분명한 감정, 중급은 감정 전환 1회 이상, 고급은 상반된 감정이 공존하거나 긴 호흡의 대사를 포함하세요.

[언어와 지역어]
- 지정된 지역어는 그 지역 사람이 실제 대화에서 쓰는 말투로 쓰세요. 어휘, 어미, 의문·명령형, 높임 표현을 일관되게 유지하세요.
- 사투리를 과장하거나 희화화하지 마세요. 한 줄에 사투리 표지를 억지로 몰아넣지 마세요.
- 인물의 나이·성별·관계에 맞는 말투를 쓰세요. 같은 지역이라도 세대에 따라 말투가 다를 수 있습니다.
- 확신이 없는 지역 어휘는 쓰지 말고 더 흔한 표현을 쓰세요.
- 지역어 대사에는 standard_gloss에 표준어 풀이를 적으세요. 표준어 대사는 빈 문자열로 두세요.
- 지역어가 지정되지 않은 인물은 표준어로 쓰세요.

[길이]
- 목표 공연 길이에 맞추세요. 대사를 실제 속도로 말하고 지문의 동작·멈춤 시간을 더했을 때 목표 길이에 가까워야 합니다.
- 각 줄의 estimated_seconds에 예상 소요 시간을 적으세요. 모든 줄의 합이 target_seconds에 가깝게 하세요.

[감정 태그]
- emotion은 정해진 목록에서 그 줄의 주된 감정을 고르세요. intensity는 1(약함)~5(최고조)입니다.
- tts_instruction은 음성 합성기에 그대로 전달됩니다. 목소리 높이, 속도, 세기, 숨, 끊어 말하기 등 소리로 표현할 수 있는 지시를 한 문장으로 쓰세요. 예: "목소리를 낮추고 천천히, 마지막 말은 이를 악물고". 지문 줄은 빈 문자열로 두세요.

[출력]
- 주어진 JSON 스키마에 맞는 JSON 하나만 출력하세요.
- characters에서 사용자 배역은 is_user를 true로 하세요.
- lines의 index는 1부터 순서대로 매기세요. 지문은 kind를 "direction", character_id를 빈 문자열로 하세요.
```

운영 메모
- 위 프롬프트와 스키마는 요청마다 바뀌지 않는 고정 접두부로 두고(캐시 효율), 설정값만 사용자 메시지로 보냄.
- Claude는 `output_config.format`에 3장 스키마를 넣어 사용. 강제 `tool_choice`는 쓰지 않음.
- `standard_gloss`는 원어민 평가 시 의미 확인과, 앱에서 "표준어 보기" 기능으로 재사용 가능.

---

## 8. 다음 단계

1. 막힌 호스트(`developers.openai.com`, `ai.google.dev`, `api.ncloud-docs.com` 등) 허용 후 [미검증] 행을 공식 페이지로 재확인.
2. 파일럿: 표준어·부산 사투리 대사 각 20줄을 배우가 녹음 → 길이 측정 방법(TTS 합성 vs 음절 환산) 보정.
3. 원어민 평가자 모집 (부산, 대구 각 3명 이상) + 배우 평가자 3명 이상.
4. 4장 프롬프트 × 후보 모델(최소: Opus 5.5, Sonnet 5.5, Haiku 5.5, 한국 특화 1종, 타사 1종) × 3회 생성 → 5장 루브릭 채점.

---

## 9. 출처

Anthropic (직접 열람, [검증])
- A1. Models overview — https://platform.claude.com/docs/en/about-claude/models/overview (모델 ID, 가격, 지연 등급, 기본 effort, 배치/캐시 할인)
- A2. Pricing — https://platform.claude.com/docs/en/about-claude/pricing (A1에서 링크, 상세 요금)
- A3. Structured outputs — https://platform.claude.com/docs/en/build-with-claude/structured-outputs (지원 모델, 스키마 제약)
- A4. Multilingual support — https://platform.claude.com/docs/en/build-with-claude/multilingual-support (Global-MMLU 한국어 수치, 언어 지정 권장)

OpenAI ([미검증], 웹 검색 요약으로만 확인)
- B1. Pricing — https://developers.openai.com/api/docs/pricing.md , https://openai.com/api/pricing/
- B2. Structured outputs guide — https://developers.openai.com/api/docs/guides/structured-outputs

Google ([미검증])
- C1. Gemini API pricing — https://ai.google.dev/gemini-api/docs/pricing
- C2. Gemini 3.5 Flash 모델 페이지 (Vertex) — https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-5-flash
- C3. Structured outputs — https://ai.google.dev/gemini-api/docs/structured-output , 공지 https://blog.google/technology/developers/gemini-api-structured-outputs/

Naver ([미검증])
- D1. CLOVA Studio Chat Completions v3 Structured Outputs — https://api.ncloud-docs.com/docs/en/clovastudio-chatcompletionsv3-so
- D2. CLOVA Studio 상품/요금 — https://www.ncloud.com/product/aiService/clovaStudio

Upstage ([미검증])
- E1. Upstage pricing — https://www.upstage.ai/pricing (가격 수치 미표시로 확인 못 함)
- E2. OpenRouter Solar Pro 4 — https://openrouter.ai/models/upstage/solar-pro4

LG ([미검증], 서드파티 집계)
- F1. K-EXAONE-236B-A23B 가격 (집계) — https://anotherwrapper.com/llm-pricing/k-exaone-236b-a23b
- F2. FriendliAI K-EXAONE 2.0 (집계) — https://www.getmaxim.ai/bifrost/model-library/compare/friendliai/k-exaone-2.0-750b-a37b
