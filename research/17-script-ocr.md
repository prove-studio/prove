# Research #17 — 한국어 대본 사진에서 구조화된 장면 얻기

- 작성일: 2026-12-06
- 대상 요구사항: ACT-002(사진 촬영 및 이미지 문자 인식), ACT-004(등장인물 자동 분류), ACT-005(대사/지문 자동 구분), ACT-008(직접 수정), ACT-010(여러 상대역) — `docs/spec/requirements-v0.1.md` §4.1
- 용어는 `GLOSSARY.md`를 따른다: **장면**, **대사**, **지문**, **등장인물**, **사용자 배역**, **AI 상대역**.

## 조사 방법과 한계 (먼저 읽기)

- 이 세션의 네트워크에서 다음 공식 도메인은 **직접 열리지 않았다**: `docs.aws.amazon.com`, `www.upstage.ai`, `docs.cloud.google.com`, `developer.mozilla.org`, `arxiv.org`. `cloud.google.com/vision/pricing`은 열렸지만 표가 잘려 숫자를 읽지 못했다.
- 그래서 이 공급자들에 대한 내용은 **공식 도메인 URL이 나온 검색 결과 스니펫**을 근거로 썼다. 이런 항목에는 `[검색 스니펫]`을 붙였다. 출시 전에 해당 페이지를 직접 열어 다시 확인해야 한다.
- 직접 열어서 확인한 1차 자료는 Anthropic 문서(`platform.claude.com`), GitHub(jscanify, W3C mediacapture-image)뿐이다.
- 근거를 찾지 못했거나 서로 충돌하는 내용, 내가 추정한 값에는 `[미검증]`을 붙였다. 지연시간(latency)은 어느 공급자도 1차 자료에서 수치를 찾지 못했다. 전부 테스트에서 직접 재야 한다.
- 한국어 대본만 놓고 OCR 엔진과 멀티모달 LLM을 정면 비교한 공개 벤치마크는 **찾지 못했다**. 그래서 정확도는 결국 우리 테스트(§7)로 정해야 한다.

---

## 1. 요약 — 추천 파이프라인과 이유

### 추천: "Claude 비전이 직접 읽고 구조화(방식 2)" + 수정 UI. OCR 결합(방식 3)은 A/B 테스트용 대안으로 어댑터 뒤에 둔다.

```
[폰 브라우저]
  ① <input type="file" accept="image/*" capture="environment" multiple>  ← 기본(네이티브 카메라, 최고 해상도, iOS 포함)
     (선택) getUserMedia 라이브 미리보기 + jscanify 테두리 표시
  ② 클라이언트 전처리: EXIF 회전 반영 → (선택) jscanify 원근 보정, 사용자가 꼭짓점 조정
     → 긴 변 ≤ 2,576px로 축소 → JPEG(품질 약 0.85~0.9) → 장당 10MB 미만
[Next.js Route Handler (Vercel, 서버에서만 API 키 사용)]
  ③ 페이지별 병렬 호출: Claude Messages API + 이미지 1장 + 구조화 출력(JSON Schema)
     - 모델: 프로토타입 기본 claude-opus-5-5 (effort low~medium). 테스트에서 sonnet-5-5 / haiku-5-5와 비교
     - 지시: "원문 그대로 받아쓰기, 맞춤법 교정 금지, 손글씨·형광펜은 대사에 넣지 말고 annotations로 분리"
  ④ 장면 병합(텍스트만): 페이지 경계를 넘는 대사 잇기, 등장인물 이름 정규화(별칭 묶기)
[수정 화면]
  ⑤ 원본 사진과 항목 목록을 나란히 보여준다. 대사/지문 전환, 등장인물 변경·일괄 변경·병합,
     항목 나누기/합치기/순서 바꾸기, 확신이 낮은 항목 강조
```

### 이유

1. **문제의 핵심은 "글자 인식"보다 "구조화"다.** 대본에서 어려운 것은 누가 말하는지(이름 뒤 콜론/탭/별도 줄), 괄호 지문, 대사 안에 끼어든 지문, 페이지를 넘어가는 대사, 손글씨 메모를 대사에서 빼는 일이다. OCR만 쓰면 이 판단을 어차피 LLM이나 규칙으로 다시 해야 한다. 멀티모달 LLM은 이미지 한 장으로 받아쓰기와 구조화를 같이 하고, 레이아웃(들여쓰기, 굵기, 형광펜, 손글씨 필체)을 직접 본다.
2. **비용이 작다.** Claude는 이미지 크기만큼 토큰을 받는다. 2000×1500px 이미지는 Claude 4.7 이후 모델에서 약 3,888 토큰이다([Vision 문서](https://platform.claude.com/docs/en/build-with-claude/vision)). 아래 §2 추정으로는 Opus 5.5도 페이지당 몇 센트 수준이다 `[미검증: 출력 토큰 가정]`.
3. **스키마를 지키는 JSON이 보장된다.** Claude의 structured outputs는 constrained decoding으로 스키마에 맞는 응답을 보장한다고 문서에 적혀 있다([Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)). 파싱이 실패해서 다시 호출할 일이 줄어든다.
4. **데이터 정책이 PROVE 원칙과 맞는다.** "사용자 대본·녹음은 동의 없이 AI 학습에 쓰지 않는다"(`CLAUDE.md`). Anthropic API는 "Retained data is never used for model training without your express permission"이라고 밝힌다([API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)).
5. **위험과 보완.** LLM은 흐리거나 기울어진 이미지에서 환각할 수 있다. 문서도 "might hallucinate or make mistakes when interpreting low-quality, rotated, or very small images"라고 적었다([Vision 문서 Limitations](https://platform.claude.com/docs/en/build-with-claude/vision)). 그래서 (a) 촬영 품질 관리(§4), (b) 수정 UI를 반드시 둔다(스펙 ACT-008). (c) 한국어 전용 OCR(CLOVA 또는 Upstage)을 결합한 2단계 방식은 §7 테스트에서 비교해 보고, 정확도가 의미 있게 나으면 바꾼다. ADR 0002의 "얇은 어댑터" 원칙 덕분에 교체 비용이 작다(`docs/adr/0002-compose-existing-ai-models.md`).

### 왜 OCR을 먼저 쓰지 않나

- 한국어 OCR은 공급자 대부분이 지원하지만(§2), 출력은 "줄/단어 + 좌표"다. 대사/지문/등장인물 구분은 따로 만들어야 한다.
- 다만 OCR에는 LLM이 주기 어려운 강점이 있다. **정확한 좌표**와 **손글씨 여부 플래그**(Azure `styles.isHandwritten`, Google Document AI font style add-on)다. 수정 화면에서 "이 항목의 원본 위치 강조"를 정확히 하고 싶거나 테스트에서 손글씨가 대사에 섞이는 문제가 크면 2단계 방식이 낫다. Claude의 좌표 출력은 근사값이다(문서: "coordinate and localization outputs are approximate", [Vision 문서](https://platform.claude.com/docs/en/build-with-claude/vision)).

---

## 2. 비교표

표기: ✅ 1차 자료 확인 / 🔎 공식 도메인 검색 스니펫 / ❓ 미검증·충돌

| 항목 | Google Cloud Vision / Document AI | Azure AI Document Intelligence | Naver CLOVA OCR (General) | Upstage Document OCR / Parse | AWS Textract | 단말 OCR (Apple/Android) | Claude 비전 (Opus/Sonnet/Haiku 5.5) | OpenAI / Gemini 비전 |
|---|---|---|---|---|---|---|---|---|
| 한국어 인쇄체 | 🔎 지원(`ko`) [1] | 🔎 지원(`ko`) [6] | 🔎 지원(한·영·일) [10] | 🔎 지원, "English and Korean" 특화 모델 ocr-2.2.1 [13] | ❓ 문서끼리 충돌. 언어 표에는 없고 FAQ에는 있음 [17] | PWA에서 접근 불가(§3.6) | ✅ 비전 지원. 한국어 언어 성능은 영어 대비 Opus 5.5 99.1%, Sonnet 5.5 98.3%, Haiku 5.5 97.0%(Global-MMLU, **OCR 지표 아님**) [20][21] | 🔎 비전 지원 [25][27]. 한국어 OCR 수치 ❓ |
| 한국어 손글씨 | 🔎 Vision: DOCUMENT_TEXT_DETECTION은 손글씨 hint 불필요 [2]. 한국어 손글씨 명시 ❓ | 🔎 손글씨 언어 목록에 한국어 포함(구 자료) [7] | 🔎 필기체는 한국어·일본어 지원 [10] | ❓ 문서에 손글씨 언급 없음 [13]. 마케팅 페이지에만 "handwriting" [15] | 🔎 손글씨는 영어만 [17] | — | ❓ 정량 근거 없음. 테스트 필요 | ❓ |
| 손글씨/형광펜 분리 신호 | 🔎 Document AI font style add-on이 단어별 handwriting·색 등 표시 [4] | 🔎 `styles.isHandwritten` + 신뢰도 [8] | ❓ 문서에서 못 찾음 | ❓ | — | — | 이미지를 직접 보므로 프롬프트로 분리 지시 가능. 정확도 ❓ | 같음 ❓ |
| 2단/특이 레이아웃 | 🔎 Document AI는 블록/문단 구조 제공 [4]. 대본 레이아웃 성능 ❓ | 🔎 `content`를 읽기 순서로 연결. 순서가 애매하면 좌→우, 위→아래. **페이지를 넘는 읽기 순서는 지원 안 함** [8] | ❓ | 🔎 Parse가 레이아웃 요소를 읽기 순서로 직렬화, HTML/Markdown + 좌표 [14] | — | — | 레이아웃을 직접 해석. 정확도 ❓ | ❓ |
| 대본 규칙(이름+콜론/탭, 괄호 지문) 해석 | 없음 → 후처리 필요 | 없음 → 후처리 필요 | 없음 → 후처리 필요 | 없음 → 후처리 필요 | — | — | 프롬프트+스키마로 한 번에 | 같음 |
| 여러 페이지 | 🔎 Vision 요청당 이미지 16장 [3] | 🔎 페이지 단위 과금, 여러 페이지 문서 가능 [9] | 🔎 PDF 최대 10쪽(API), Batch 30쪽 [11] | 🔎 동기 50MB, 최대 100쪽(콘솔 문서), 비동기 1000쪽 [16] | — | — | ✅ 요청당 이미지 최대 600장, 단 20장 넘으면 장당 크기 제한이 더 엄격(3,000px 이하 권장) [20] | ❓ |
| 페이지당 가격 | 🔎 Vision DOCUMENT_TEXT_DETECTION 월 1,000건 무료, 이후 1,000건당 $1.50 [5]. Document AI Enterprise OCR 1,000쪽당 $1.50, add-on 1,000쪽당 $6 [5b] (다른 페이지에 $5 표기 있어 ❓) | ❓ 검색 스니펫에 금액이 비어 있음. 무료 월 500쪽 [9] | ❓ 금액 확인 못 함. 표 추출 포함 시 "1건당 25원" 문구는 있음 [12] | 🔎 Document OCR $0.0015/쪽, Parse Standard $0.01/쪽, Enhanced $0.03/쪽(VAT 별도) [18] | — | 무료(접근 불가) | ✅ 토큰 단가: Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Haiku 5.5 $0.10/$0.50 (입력/출력, 100만 토큰당), Batch 50% 할인 [22]. 페이지당 추정은 아래 | ❓ [26][27] |
| 지연시간 | ❓ | ❓ | ❓ | ❓ | — | — | ❓ (thinking·출력 길이에 비례) | ❓ |
| 데이터 보관 / 학습 | 🔎 Vision: 제출 콘텐츠를 모델 학습에 쓰지 않음, 온라인 요청은 메모리에서 처리하고 디스크에 저장 안 함 [19] | 🔎 입력·결과 24시간 내 삭제, 다른 목적 사용 안 함 [9b] | 🔎 원본·결과 저장 안 함, 과금용 최소 로그만 [12b]. 학습 사용 여부 ❓ | 🔎 유료 API는 별도 동의 없이 학습 미사용(제3자 요약), 무료/플레이그라운드는 학습 가능 [18b] ❓ | — | — | ✅ 동의 없이 학습 안 함. Opus/Sonnet/Haiku 5.5는 Covered Model이 아님(30일 보관 의무는 Fable/Mythos 계열) [23] | 🔎 OpenAI: API 데이터 기본 학습 미사용, 남용 모니터링 로그 최대 30일 [24]. Gemini: **무료 티어는 개선에 사용 가능**, 유료는 사용 안 함 [26] |
| 이미지 크기 제한 | 🔎 파일 20MB, JSON 요청 10MB, OCR 7,500만 화소 넘으면 축소, 권장 1024×768 이상 [3] | ❓ | 🔎 50MB, jpg/png/pdf/tiff, 권장 150dpi 이상 [11] | 🔎 50MB, JPEG/PNG/HEIC 등 [16] | — | — | ✅ 장당 8000×8000px, base64 10MB, 요청 128MB. 긴 변 2,576px 넘으면 축소 [20] | 🔎 OpenAI `detail` 설정, 패치 상한 [25] |

### Claude 페이지당 비용 추정 `[미검증: 토큰 가정]`

가정(테스트에서 실측해야 함):
- 이미지: 긴 변 2,000px(2000×1500) → **3,888 토큰** ✅ [20]
- 시스템 프롬프트 + 스키마: 약 2,000 토큰 ❓
- 출력 JSON(대본 1쪽): 약 2,000 토큰 ❓ (한국어 토큰화 비율 미측정. 4.7 이후 토크나이저는 같은 텍스트에 약 30% 더 많은 토큰을 쓴다 [22]). thinking 토큰은 출력으로 과금된다. Opus 5.5는 thinking을 끌 수 없으므로 effort를 낮춰 줄인다.

| 모델 | 입력 ≈5,900 tok | 출력 ≈2,000 tok | 합계(장당) |
|---|---|---|---|
| Opus 5.5 ($4/$20) | $0.024 | $0.040 | **약 $0.06** |
| Sonnet 5.5 ($2/$10) | $0.012 | $0.020 | **약 $0.03** |
| Haiku 5.5 ($0.10/$0.50, 10만 토큰 이하 프롬프트) | $0.0006 | $0.001 | **약 $0.002** |

참고로 Anthropic 문서의 예시도 Opus 5.5에서 1000×1000 이미지는 1,000장당 약 $5.18(입력만)이라고 적는다 [20]. OCR 전용 API(Vision 1,000건당 $1.50 = 장당 $0.0015)보다 비싸다. 하지만 한 장면(수 쪽) 등록 비용은 수십 센트 이하이고, OCR을 써도 구조화 LLM 호출 비용은 따로 든다.

---

## 3. 방식별 메모

### 3.1 Google Cloud Vision / Document AI
- Vision `DOCUMENT_TEXT_DETECTION`은 밀집 텍스트·문서용이고 `languageHints`에 `ko`를 줄 수 있다. 비우면 자동 감지한다 [1]. 손글씨 OCR이 GA가 된 뒤에는 손글씨용 hint가 필요 없다고 한다 [2]. 한국어 손글씨를 명시한 문장은 찾지 못했다 `[미검증]`.
- Document AI Enterprise Document OCR에는 "font style detection" add-on이 있다. 단어 단위로 폰트 종류, 스타일, **handwriting**, 굵기, **색**을 표시한다 [4]. 형광펜/손글씨를 대사에서 빼는 데 쓸 수 있는 신호다. 다만 add-on은 1,000쪽당 $6로 따로 과금된다 [5b].
- 데이터: 제출 콘텐츠를 Cloud Vision 기능 학습에 쓰지 않고, 동기 요청은 메모리에서만 처리한다 [19].
- 대본 구조화는 직접 해야 한다.

### 3.2 Azure AI Document Intelligence (Read / Layout)
- Read 모델은 인쇄체·손글씨를 줄/단어로 뽑고, `styles` 컬렉션에서 손글씨인 줄을 span으로 알려준다 [8]. SDK 예제는 `isHandwritten`과 신뢰도(예: 0.8)를 같이 확인한다 [8]. **손글씨 메모 필터링에는 가장 명확한 신호**다.
- `content`는 읽기 순서로 연결된다. 순서가 애매하면 좌→우, 위→아래로 간다. 페이지를 넘는 읽기 순서는 지원하지 않는다 [8]. 대본의 2단 편집(인물 열 / 대사 열)에서 어떻게 나오는지는 `[미검증]`이다.
- 한국어는 Read 언어 목록에 있다 [6]. 손글씨 지원 언어에도 한국어가 있다는 자료가 있지만 2022년 블로그 등 오래된 자료다 [7] `[미검증: 현행 v4 표 확인 필요]`.
- 가격: 검색 스니펫에서 금액이 비어 있었다. 월 500쪽 무료 티어만 확인했다 [9]. `[미검증]`
- 데이터: 입력과 결과는 24시간 안에 삭제되고 다른 목적으로 쓰지 않는다 [9b].

### 3.3 Naver CLOVA OCR (General)
- 인쇄체는 한국어·영어·일본어, **필기체는 한국어·일본어**를 지원한다고 제품 페이지에 적혀 있다 [10]. 한국 서비스라 한국어 품질 기대치가 높다. 다만 공개된 정량 수치는 찾지 못했다 `[미검증]`.
- 제한: 파일 50MB 이하, jpg/png/pdf/tiff, PDF는 API에서 최대 10쪽, Batch는 30쪽, A4 기준 150dpi 이상 권장 [11].
- 가격: 건당 종량제다. 요금표 금액을 읽지 못했다 [12] `[미검증]`. General OCR은 기본 유지 비용이 없다는 문구는 있다 [12].
- 데이터: "원본 이미지를 메모리 상에서 처리하여 결과값을 반환하기 때문에 별도로 저장하지 않으며, 인식 결과도 저장하지 않습니다"(FAQ) [12b]. 학습 사용 여부는 약관 원문을 확인해야 한다 `[미검증]`.
- 네이버 측 논문(KoNET)은 오픈소스 멀티모달 모델이 한국어 OCR에 약하고 "LLM+OCR 파이프라인"이 더 안정적이었다고 보고한다 [28]. 상용 프런티어 모델(Claude 등)과의 비교는 아니고, 네이버 소속 저자 자료라는 점에 유의한다.

### 3.4 Upstage Document OCR / Document Parse
- Document OCR 최신 모델 ocr-2.2.1은 "English and Korean" 특화에 한자·일본어도 지원한다고 콘솔 문서에 적혀 있다 [13]. "wrinkled papers and rotated text"에 강하다고 하지만 손글씨 언급은 없다 [13]. 공공기록 사례 페이지에는 손글씨 인식 주장이 있다(마케팅 자료) [15] `[미검증]`.
- Document Parse는 레이아웃 요소를 읽기 순서로 직렬화해 HTML/Markdown/텍스트로 주고, 요소별 좌표도 준다 [14]. 2단 레이아웃 처리에 유리할 수 있다 `[미검증]`.
- 가격(공식 페이지 스니펫): Document OCR $0.0015/쪽, Parse Standard $0.01/쪽, Enhanced $0.03/쪽, VAT 별도 [18].
- 제한: 50MB, 동기 최대 100쪽(콘솔 문서), 비동기 1000쪽 [16].
- 데이터: 개인정보처리방침상 비동기 결과는 완료 후 30일 보관한다. 콘솔 플레이그라운드·무료 데모 입력은 마스킹 후 학습에 쓸 수 있다 [18b]. 유료 API는 별도 동의 없이 학습에 쓰지 않는다는 내용은 제3자 요약에서만 확인했다 `[미검증]`. 계약 전에 DPA를 확인해야 한다.

### 3.5 AWS Textract — **제외 권고**
- 한국어 인쇄체 지원이 문서마다 다르다. 지원 언어 표(Category 1: DetectDocumentText)에는 영어만 있고, 새 FAQ에는 "40개 이상 언어, Korean 포함"이라고 적혀 있다 [17] `[미검증: 충돌]`.
- 손글씨는 모든 자료에서 **영어만** 지원한다 [17]. 한국어 대본의 손글씨 메모를 처리할 수 없다.

### 3.6 단말 OCR (Apple Vision / Android ML Kit) — **PWA에서 불가**
- Apple Vision 프레임워크와 Android ML Kit는 네이티브 SDK다. PWA(브라우저 JS)에서는 직접 호출할 수 없다. 네이티브 셸(Capacitor 등)이 있어야 한다 `[미검증: 일반 지식, 1차 출처 미확보]`.
- 웹 표준 후보인 Shape Detection API의 `TextDetector`는 Chrome에서도 **플래그 뒤**에 있다(`#enable-experimental-web-platform-features`) [29]. 실제 서비스에는 쓸 수 없다.
- 브라우저 내 오픈소스 대안으로 Tesseract.js가 있다. Tesseract에는 `kor` 학습 데이터가 있다 [30]. 한국어 대본 품질은 `[미검증]`이고, 손글씨·구조화는 기대하기 어렵다. 오프라인 폴백 후보로만 기록한다.

### 3.7 멀티모달 LLM 직접 구조화 (방식 2)
- **Claude** (1차 자료 확인)
  - 모델 ID: `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`. 세 모델 모두 비전과 structured outputs를 지원한다 [20][21b].
  - 해상도: Claude 4.7 이후 모델은 "High-resolution" 등급으로, 긴 변 최대 2,576px, 최대 4,784 비주얼 토큰이다. 그보다 크면 축소된다 [20]. 그래서 클라이언트에서 **긴 변 2,576px 이하로 미리 줄여 보내는 것**이 손해가 없다.
  - 제한: 장당 8000×8000px, base64 10MB, 요청 128MB. 요청당 이미지가 20장을 넘으면 장당 크기 제한이 더 엄격해진다(3,000px 이하 권장) [20].
  - 품질 지침: JPEG 과압축은 글자를 읽기 어렵게 만들 수 있다 [20]. 저품질·회전·200px 미만 이미지에서는 환각 위험이 있다 [20].
  - structured outputs 제약: 재귀 스키마, `oneOf`, `not`을 지원하지 않는다. 객체에는 `additionalProperties: false`가 필요하고, 배열 `minItems`는 0/1만 된다 [21b]. 그래서 §5 스키마는 `oneOf` 대신 `type` enum + 공통 필드로 설계했다.
  - 데이터: 학습에 쓰지 않는다(명시적 허락 없이) [23]. Batch API는 29일 보관이라 ZDR 대상이 아니다 [23]. 실시간 등록에는 Batch가 필요 없다.
  - 주의(PROVE 원칙 "AI는 원본 대사를 임의로 바꾸지 않는다"): LLM은 맞춤법을 "고쳐서" 받아쓸 수 있다. 프롬프트에 "보이는 그대로, 오탈자 포함"을 명시하고, 테스트에서 CER로 감시해야 한다(§7).
- **OpenAI**: 이미지 `detail`(low/high/auto)에 따라 비용과 해상도가 달라지고, 모델별 패치 상한이 있다 [25]. API 데이터는 기본적으로 학습에 쓰지 않고, 남용 모니터링 로그는 최대 30일 보관한다 [24]. 가격과 한국어 OCR 품질은 `[미검증]`.
- **Gemini**: `media_resolution`으로 이미지당 토큰(예: Gemini 3 계열 high 1120)을 정한다 [27]. **무료 티어(unpaid)에서는 입력·출력이 제품 개선과 사람 검토에 쓰일 수 있다**. 유료로 쓰면 해당하지 않는다 [26]. PROVE 원칙상 무료 티어로 사용자 대본을 보내면 안 된다. 가격과 한국어 OCR 품질은 `[미검증]`.

### 3.8 2단계: OCR(좌표) → LLM 구조화 (방식 3)
- 장점: (1) 글자 인식은 한국어 특화 엔진이 맡아 받아쓰기 오류(CER)가 줄 수 있다 `[미검증]`. (2) 정확한 bbox로 수정 화면에서 원본 위치를 강조할 수 있다. (3) Azure/Document AI의 손글씨 플래그로 메모를 규칙으로 걸러낼 수 있다 [4][8].
- 단점: 호출 두 번이라 비용·지연이 더해진다. OCR이 2단 레이아웃의 읽기 순서를 잘못 잡으면 LLM이 복구하기 어렵다(Azure는 페이지 경계를 넘는 순서를 지원하지 않는다 [8]). 형광펜처럼 OCR이 표현하지 않는 시각 신호가 사라진다.
- 변형 "하이브리드 C": **이미지 + OCR 텍스트를 함께** LLM에 준다. 레이아웃은 이미지로 보고, 글자는 OCR을 참고한다. §7에서 A/B/C로 비교한다.

---

## 4. 브라우저 촬영 품질 팁

1. **기본 입력은 `<input type="file" accept="image/*" capture="environment" multiple>`.**
   - `capture="environment"`는 후면 카메라를 요청한다. 다만 선호일 뿐이고, 브라우저가 지원하지 않으면 기본 동작으로 돌아간다 [31].
   - 데스크톱에서는 그냥 파일 선택창이 뜬다. Baseline 기능이 아니다 [31].
   - 네이티브 카메라 앱을 쓰므로 자동 초점·HDR·최대 해상도를 그대로 받는다. 이미 찍어 둔 사진도 올릴 수 있다. iOS Safari 호환성이 getUserMedia 경로보다 안정적이다 `[미검증: 기기 테스트 필요]`.
2. **라이브 미리보기가 필요하면 getUserMedia**
   - `{ video: { facingMode: "environment", width: { ideal: 3840 }, height: { ideal: 2160 } } }`처럼 `ideal`을 쓴다. `exact`는 실패를 부른다 `[미검증: MDN 접근 불가, 표준 의미에 근거]`.
   - 정지 사진은 `ImageCapture.takePhoto()`가 카메라의 최대 정지 해상도를 쓴다(Chrome) [32]. 구현 현황표에서 Chrome은 지원하고, Firefox는 `grabFrame`만 지원하며 플래그가 필요하고, Safari는 표가 비어 있다 [33]. 그래서 `window.ImageCapture`가 있는지 먼저 검사하고, 없으면 video 프레임을 canvas에 그리는 방식으로 폴백한다.
   - `focusMode` 지원은 Chrome Android에서 ✓, Mac은 111부터 [33].
3. **테두리 검출·원근 보정: jscanify** (MIT, OpenCV.js 기반)
   - `highlightPaper(image)`, `extractPaper(image, w, h)` API를 쓴다. v1.3.0+에서 반사광 억제와 색종이 지원이 추가됐다 [34].
   - 한계: "평평한 곳, 단색 배경"에서 가장 잘 된다고 README에 적혀 있다 [34]. OpenCV.js 로딩이 느리므로 비동기로 지연 로드한다 [34].
   - 자동 검출 결과를 그대로 믿지 말고 **사용자가 네 꼭짓점을 드래그해 조정**하게 한다. 검출이 실패하면 원본을 그대로 보낸다. Claude는 약간 기운 사진도 읽을 수 있으므로 보정은 품질 향상용이지 필수가 아니다 `[미검증: 테스트에서 보정 유/무 비교]`.
4. **클라이언트 전처리**
   - EXIF 회전을 반영한다(회전된 이미지는 오인식 위험이 있다 [20]).
   - 긴 변을 2,576px 이하로 줄인다(Claude 고해상도 상한 [20]). OCR을 쓰면 Vision 권장 1024×768 이상 [3], CLOVA 150dpi 이상 [11]을 지킨다.
   - JPEG 품질은 과압축을 피해 약 0.85~0.9로 한다 [20]. 값 자체는 `[미검증]`.
   - EXIF 위치정보를 제거한다(Media Capture 스펙이 메타데이터 누출 주의를 권고 [31]).
5. **촬영 가이드 UX**: 한 장에 한 쪽, 그림자·손가락 금지, 밝은 곳, 페이지 번호 순서대로 찍기, 촬영 직후 썸네일로 흐림 확인과 재촬영. 흐림 자동 판정(라플라시안 분산 등)은 OpenCV.js로 할 수 있다 `[미검증]`.

---

## 5. 장면 구조화 출력 형식 초안

설계 원칙:
- **대사 원문을 바꾸지 않는다.** `text`는 보이는 그대로 적는다.
- 대사 안의 괄호 지문은 `segments`로 나눈다. 지문은 소리 내어 말하지 않고 정확도 평가에도 넣지 않으므로(GLOSSARY) `speech`만 원본 대사로 쓴다.
- 손글씨, 형광펜, 밑줄은 대사에 섞지 않고 `annotations`와 `marks`로 보관한다. **형광펜이 칠해진 대사는 사용자 배역 추천 신호**로 쓴다(배우는 자기 대사에 표시하는 경우가 많다 `[미검증: 사용자 인터뷰로 확인]`).
- 등장인물은 `id`로 참조한다. 수정 화면에서 일괄 변경·병합이 쉬워진다.
- Claude structured outputs의 제약(`oneOf` 금지 등 [21b]) 때문에 항목은 하나의 객체 형태 + `type` enum으로 둔다.

### 5.1 페이지별 LLM 출력 스키마 (JSON Schema 초안)

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["page_number_printed", "characters", "items", "annotations", "continues_from_previous_page", "continues_to_next_page"],
  "properties": {
    "page_number_printed": { "type": ["string", "null"], "description": "종이에 인쇄된 쪽 번호. 없으면 null" },
    "scene_heading": { "type": ["string", "null"], "description": "예: 'S#12. 카페 (낮)'. 없으면 null" },
    "characters": {
      "type": "array",
      "items": {
        "type": "object", "additionalProperties": false,
        "required": ["name_as_written"],
        "properties": { "name_as_written": { "type": "string" } }
      }
    },
    "items": {
      "type": "array",
      "items": {
        "type": "object", "additionalProperties": false,
        "required": ["type", "character", "segments", "marks", "uncertain"],
        "properties": {
          "type": { "type": "string", "enum": ["line", "direction"] },
          "character": { "type": ["string", "null"], "description": "line이면 종이에 적힌 이름 그대로, direction이면 null" },
          "segments": {
            "type": "array",
            "items": {
              "type": "object", "additionalProperties": false,
              "required": ["kind", "text"],
              "properties": {
                "kind": { "type": "string", "enum": ["speech", "direction"] },
                "text": { "type": "string", "description": "보이는 그대로. 맞춤법 교정 금지" }
              }
            }
          },
          "marks": {
            "type": "array",
            "items": { "type": "string", "enum": ["highlighted", "underlined", "struck_through", "handwritten_edit_nearby"] }
          },
          "uncertain": { "type": "boolean", "description": "글자나 화자 판단이 불확실하면 true" },
          "uncertain_reason": { "type": ["string", "null"] }
        }
      }
    },
    "annotations": {
      "type": "array",
      "description": "손글씨 메모 등. 대사/지문에 넣지 않는다",
      "items": {
        "type": "object", "additionalProperties": false,
        "required": ["kind", "text", "near_item_index"],
        "properties": {
          "kind": { "type": "string", "enum": ["handwritten_note", "handwritten_correction", "other"] },
          "text": { "type": "string" },
          "near_item_index": { "type": ["integer", "null"] }
        }
      }
    },
    "continues_from_previous_page": { "type": "boolean", "description": "첫 항목이 이전 쪽 대사의 이어짐인가" },
    "continues_to_next_page": { "type": "boolean" }
  }
}
```

> 손글씨 수정(예: 연출이 대사를 고쳐 적음)은 원문을 바꾸지 않고 `handwritten_correction`으로 따로 둔다. 수정 화면에서 사용자가 반영할지 고른다.

### 5.2 앱 내부 장면 모델 (병합 후, TypeScript 초안)

```ts
type SceneDraft = {
  id: string;
  title: string | null;            // scene_heading
  sourcePages: { pageIndex: number; imageUrl: string; printedNumber: string | null }[];
  characters: { id: string; name: string; aliases: string[]; suggestedUserRole: boolean }[];
  items: SceneItem[];               // 순서 = 배열 순서
  annotations: { pageIndex: number; kind: string; text: string; nearItemId: string | null }[];
};

type SceneItem = {
  id: string;
  type: "line" | "direction";
  characterId: string | null;       // line일 때만
  segments: { kind: "speech" | "direction"; text: string }[];
  pageIndex: number;                // 이어진 대사는 시작 쪽
  marks: string[];
  uncertain: boolean;
  uncertainReason: string | null;
  editedByUser: boolean;            // 수정 추적 → 테스트 지표(§7)
};
```

병합 규칙(결정적 코드 + 필요하면 텍스트 전용 LLM 1회):
- `continues_to_next_page`와 다음 쪽 `continues_from_previous_page`가 둘 다 true이고 화자가 같거나 다음 쪽 화자가 null이면 두 항목을 합친다.
- 이름 정규화: 공백 제거와 완전 일치 묶기는 코드로 한다. "철수 / 김철수 / 철" 같은 별칭은 LLM 제안 + 사용자 확인으로 한다.

### 5.3 수정 UX (ACT-008, "등장인물이나 대사가 잘못 분류되었으면 사용자가 직접 고칠 수 있어야 한다")
- 위아래(또는 좌우) 분할 화면: 위는 원본 사진(확대·이동), 아래는 항목 카드 목록. 카드를 누르면 해당 쪽으로 이동한다. 정확한 영역 강조는 2단계 방식의 bbox가 있을 때만 한다.
- 카드에서 할 수 있는 일: **대사↔지문 토글**, **등장인물 드롭다운**(새 인물 추가 포함), 텍스트 편집, 괄호 부분을 지문 segment로 분리, **나누기/합치기**, 드래그로 순서 변경, 삭제.
- 인물 단위 작업: 이름 바꾸기(전체 반영), **두 인물 병합**(OCR이 "철수"와 "칠수"로 나눈 경우), 이 인물의 모든 대사 보기.
- `uncertain` 카드와 `annotations`가 붙은 카드를 먼저 보여주는 "검토 필요 n개" 필터.
- 수정 내역(`editedByUser`)을 기록해 모델·프롬프트 개선 지표로 쓴다. 이 데이터를 학습에 쓰려면 사용자 동의가 필요하다(`CLAUDE.md` 원칙).

---

## 6. 대본 형식 관례 (프롬프트에 넣을 것)

`[미검증: 1차 출처 없음 — 실제 대본 샘플 20쪽으로 확인 후 프롬프트 확정]`
- 희곡/연극: `인물명 : 대사`, `인물명  대사`(탭/공백 정렬), 괄호 지문 `(웃으며)`가 대사 중간에 들어감, 단독 단락 지문.
- 드라마/영화 시나리오: `S#번호. 장소 (시간)` 장면 머리, 인물명 다음 줄에 대사, `(E)`/`E)`(화면 밖 소리), `(N)`/`NA`(내레이션), `(F)`(필터/전화 음성), `Insert`, `cut to` 같은 표기.
- 방송 대본: 표 형태 2단(왼쪽 인물, 오른쪽 대사), 가로 A4에 두 쪽을 이어 붙인 인쇄물.
- `NA`/`E`처럼 화자는 있지만 연기 방식이 다른 대사는 `line`으로 두고, 표기는 `segments`의 direction으로 남긴다. AI 상대역의 처리 방식은 별도 결정이다.

---

## 7. 테스트 계획 (작게, 1~2일 분량)

### 7.1 데이터셋: 실제 대본 20쪽 (사진 원본 + 정답 JSON)
| 묶음 | 쪽수 | 내용 |
|---|---|---|
| A. 깨끗한 인쇄 1단 | 6 | 콜론형 2, 탭 정렬형 2, 이름 별도 줄(시나리오) 2 |
| B. 손글씨·형광펜·밑줄 | 6 | 실제 배우가 연습하며 표시한 대본. 여백 메모, 대사 위 수정, 형광펜 |
| C. 2단/특이 레이아웃 | 4 | 표형 방송 대본 2, 가로 2쪽 모아찍기 2 |
| D. 나쁜 촬영 조건 | 4 | 기울기 20°↑, 그림자, 휜 페이지, 저조도 |
- 이 중 연속된 3~4쪽 묶음 2개는 **페이지를 넘는 대사**를 포함해야 한다. 3인 이상 장면 1개를 포함한다(ACT-010).
- 정답은 2명이 독립적으로 작성하고 불일치를 조정한다. 사용자 대본은 동의를 받고 쓴다(학습 아님, 평가 전용, 테스트 후 삭제).

### 7.2 비교 조건
| ID | 방식 |
|---|---|
| A1/A2/A3 | Claude 이미지 직접 → JSON: Opus 5.5 / Sonnet 5.5 / Haiku 5.5 (effort는 각각 low와 medium 2종) |
| B | CLOVA OCR General(또는 Upstage Document OCR) → 텍스트+좌표 → Claude(가장 좋은 A 모델) |
| C | 이미지 + OCR 텍스트 함께 → Claude |
| ±P | 각 조건에 jscanify 원근 보정 유/무 (D 묶음에서만) |

### 7.3 지표
| 지표 | 정의 |
|---|---|
| 등장인물 정확도 | 정답 `line`과 정렬된 예측 `line` 중 화자가 맞은 비율(이름 정규화 후) |
| 항목 유형 정확도 | 대사/지문 분류 정확도 |
| 항목 경계 F1 | 정답 항목과 예측 항목을 텍스트 정렬로 매칭한 뒤 precision/recall (나눔·합침 오류 포착) |
| 대사 CER | `speech` segment 텍스트의 문자 오류율(Levenshtein / 정답 글자 수). 공백만 정규화하고 맞춤법 정규화는 하지 않음. **"교정해서 받아쓰기"를 잡는 핵심 지표** |
| 손글씨 혼입률 | 손글씨·메모 텍스트가 `speech`에 들어간 건수 / 전체 손글씨 주석 수 |
| 지문 누출률 | 괄호 지문이 `speech`에 남은 건수 |
| 페이지 병합 정확도 | 쪽을 넘는 대사가 하나로 합쳐진 비율 |
| 지연시간 | 쪽당 p50/p90, 장면(4쪽) 전체 p50/p90 (업로드 포함) |
| 비용 | 쪽당 실측 `usage` 기반 USD |
| 수정 부담 | 사용자 3명이 수정 화면으로 정답과 같아질 때까지 걸린 시간과 조작 수 (최종 후보 1~2개만) |

### 7.4 통과 기준 (제안값, 팀 합의 필요)
- 등장인물 정확도 ≥ 98%, 항목 유형 정확도 ≥ 97%, 대사 CER ≤ 1%, 손글씨 혼입률 ≤ 5%, 장면(4쪽) p90 ≤ 30초. 숫자는 **근거 없는 제안**이다 `[미검증]`. 첫 측정 후 다시 정한다.
- A 조건이 기준을 넘으면 A를 채택한다. B/C가 CER이나 손글씨 혼입률에서 크게 나으면 2단계로 바꾼다.

---

## 8. 열린 질문 / 후속 결정
1. 원본 사진을 수정 화면용으로 얼마나 보관할지(Vercel Blob 등), 언제 삭제할지 — 개인정보 정책 티켓.
2. PDF 업로드(ACT-001)도 같은 경로로 처리할지. Claude는 PDF 입력도 지원한다(요청 32MB, 600쪽 — claude-api 참고 문서 기준 `[미검증: 이 조사에서 PDF 문서 직접 확인 안 함]`).
3. Vercel 함수 최대 실행 시간과 장면 단위 처리 시간이 맞는지 — 쪽별 병렬 호출 + 클라이언트에서 진행 상황 표시 권장 `[미검증: Vercel 제한 미확인]`.
4. 네트워크 차단으로 확인하지 못한 가격(Azure, CLOVA, Gemini, OpenAI)과 Textract 한국어 지원은 해당 공식 페이지를 직접 열어 다시 확인해야 한다.

---

## 출처

표기: ✅ 직접 열어 확인 / 🔎 공식 도메인 검색 스니펫으로만 확인

- [1] 🔎 Google Cloud Vision OCR Language Support — https://docs.cloud.google.com/vision/docs/languages
- [2] 🔎 Google Cloud Vision, Detect handwriting — https://docs.cloud.google.com/vision/docs/handwriting
- [3] 🔎 Google Cloud Vision, Supported files / best practices (20MB, 10MB JSON, 75MP, 1024×768) — https://docs.cloud.google.com/vision/docs/supported-files , quotas(16 images/request) — https://docs.cloud.google.com/vision/quotas
- [4] 🔎 Google Document AI, Enterprise Document OCR add-ons (font style, handwriting) — https://docs.cloud.google.com/document-ai/docs/ocr-add-ons , processor list — https://docs.cloud.google.com/document-ai/docs/processors-list
- [5] 🔎 Cloud Vision pricing — https://cloud.google.com/vision/pricing (직접 열었으나 표 잘림; 금액은 지역화 페이지 스니펫 https://cloud.google.com/vision/pricing?hl=hi)
- [5b] 🔎 Document AI pricing — https://cloud.google.com/document-ai/pricing
- [6] 🔎 Azure Document Intelligence read model — https://learn.microsoft.com/azure/ai-services/document-intelligence/concept-read
- [7] 🔎 Azure AI Vision language support (handwritten 언어 목록) — https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/language-support ; Form Recognizer Read 블로그(2022) — https://techcommunity.microsoft.com/t5/ai-applied-ai-blog/read-ocr-by-form-recognizer-targets-advanced-document-text/ba-p/3630601
- [8] 🔎 Azure Document Intelligence layout/analyze response (styles, isHandwritten, reading order) — https://learn.microsoft.com/azure/ai-services/document-intelligence/concept-layout , https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/analyze-document-response
- [9] 🔎 Azure Document Intelligence pricing — https://azure.microsoft.com/pricing/details/ai-document-intelligence/
- [9b] 🔎 Azure Document Intelligence data privacy (24시간 삭제) — https://learn.microsoft.com/legal/cognitive-services/document-intelligence/data-privacy-security
- [10] 🔎 NAVER Cloud CLOVA OCR 제품 페이지 (필기체 한국어·일본어) — https://www.ncloud.com/product/aiService/ocr
- [11] 🔎 CLOVA OCR General 가이드 / API (50MB, PDF 10쪽, Batch 30쪽, 150dpi) — https://guide.ncloud-docs.com/docs/clovaocr-general , https://api.ncloud-docs.com/docs/ai-application-service-ocr-ocr
- [12] 🔎 CLOVA OCR spec / 요금 관련 — https://guide.ncloud-docs.com/docs/clovaocr-spec , https://guide.ncloud-docs.com/docs/clovaocr-troubleshoot-pricing
- [12b] 🔎 CLOVA OCR FAQ (이미지·결과 미저장) — https://guide.ncloud-docs.com/docs/clovaocr-faq
- [13] 🔎 Upstage Document OCR — https://console.upstage.ai/docs/capabilities/document-ocr , https://developers.upstage.ai/docs/apis/document-ocr
- [14] 🔎 Upstage Document Parse — https://developers.upstage.ai/docs/apis/document-parse
- [15] 🔎 Upstage 공공기록 디지털화 사례(마케팅) — https://upstage.ai/usecases-eng/public-records-digitization
- [16] 🔎 Upstage Document Parse async / 콘솔 문서 (50MB, 100쪽, 1000쪽) — https://developers.upstage.ai/docs/apis/document-parse/async , https://console.upstage.ai/docs/capabilities/document-parse/asynchronous
- [17] 🔎 AWS Textract supported languages / FAQ / 손글씨 발표 — https://docs.aws.amazon.com/textract/latest/dg/supported-languages.html , https://aws.amazon.com/textract/faqs , https://aws.amazon.com/about-aws/whats-new/2020/11/amazon-textract-supports-handwriting-and-five-new-langauges
- [18] 🔎 Upstage pricing — https://www.upstage.ai/pricing
- [18b] 🔎 Upstage privacy policy — https://www.upstage.ai/privacy-policy (2026-07-01판 https://upstage.ai/privacy-policy/updated-jul-01-2026); 제3자 요약 https://standardcompute.com/providers/upstage
- [19] 🔎 Google Cloud Vision data usage FAQ — https://docs.cloud.google.com/vision/docs/data-usage
- [20] ✅ Anthropic, Vision — https://platform.claude.com/docs/en/build-with-claude/vision
- [21] ✅ Anthropic, Multilingual support — https://platform.claude.com/docs/en/build-with-claude/multilingual-support
- [21b] ✅ Anthropic, Structured outputs — https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- [22] ✅ Anthropic, Pricing — https://platform.claude.com/docs/en/about-claude/pricing
- [23] ✅ Anthropic, API and data retention — https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- [24] 🔎 OpenAI, Your data — https://developers.openai.com/api/docs/guides/your-data
- [25] 🔎 OpenAI, Images and vision — https://developers.openai.com/api/docs/guides/images-vision , cost calculator https://developers.openai.com/api/docs/guides/image-cost-calculator
- [26] 🔎 Gemini API Additional Terms (Unpaid vs Paid) — https://ai.google.dev/gemini-api/terms (보관본 https://ai.google.dev/gemini-api/terms-archive/terms_10_07_25)
- [27] 🔎 Gemini API, Media resolution — https://ai.google.dev/gemini-api/docs/media-resolution
- [28] 🔎 KoNET (NAVER Cloud, 2025) — https://arxiv.org/pdf/2502.15422 ; 관련: KOCRBench https://arxiv.org/html/2510.02543v1 (arxiv.org 접속 불가, 스니펫만)
- [29] 🔎 Chrome, Shape Detection API — https://developer.chrome.com/docs/capabilities/shape-detection
- [30] 🔎 Tesseract 언어 데이터(kor, kor_vert) — https://github.com/tesseract-ocr/tessdoc/blob/main/Data-Files-in-different-versions.md
- [31] 🔎 W3C HTML Media Capture — https://www.w3.org/TR/html-media-capture/ , https://w3c.github.io/html-media-capture/ ; MDN capture — https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/capture
- [32] 🔎 Chrome, ImageCapture 블로그 — https://developer.chrome.com/blog/imagecapture
- [33] ✅ W3C mediacapture-image implementation status — https://github.com/w3c/mediacapture-image/blob/main/implementation-status.md
- [34] ✅ jscanify README — https://github.com/puffinsoft/jscanify
