# 08 리서치: 발화와 원본 대사 비교 방법 (한국어)

- 작성일: 2026-12-06
- 대상 티켓: [issues/08-research-line-comparison.md](../issues/08-research-line-comparison.md)
- 표기: **[검증]**은 1차 출처(문서·저장소·패키지 레지스트리)를 직접 열어 확인한 내용이다. **[미검증]**은 검색 결과 요약만 보았거나 출처 본문을 열지 못한 내용이다. 이 세션에서는 docs.cloud.google.com, learn.microsoft.com, cookbook.openai.com, huggingface.co, arxiv.org, mdpi.com, mfa-models.readthedocs.io에 접속할 수 없었다. **[실험]**은 이 세션에서 kiwipiepy 0.25.1로 직접 돌려 본 결과다(스크립트는 저장소 밖 스크래치 공간에서 실행했다).
- 숫자: 출처에 있는 숫자만 적었다. 임계값(신뢰도 컷 등)은 일부러 비워 두었고 Phase 0에서 측정해서 정한다.

---

## 1. 요약: 추천 파이프라인

**결론: Phase 0은 "STT 텍스트 → 정규화 → Kiwi 형태소 분석 → 내용어 단위로 묶기 → 2단계 정렬(LCS 정렬 후 이동 탐지, 이어서 Levenshtein) → 규칙으로 오류 4종 분류 → 신뢰도·발음 유사도로 '잘못 들었을 수 있음' 강등" 순서로 처리한다. forced alignment는 Phase 0에 넣지 않는다.**

```
[STT 결과: 텍스트 + 단어별 신뢰도·타임스탬프(제공되면)]
        │
        ▼
① 정규화(양쪽 동일): NFC → 숫자를 한글 읽기로(고유어/한자어 구분) → 문장부호 제거 → 공백 정리
        │
        ▼
② 토큰화: Kiwi 형태소 분석 → "내용어 1개 + 뒤에 붙은 조사·어미·접사" = 비교 단위(어절과 비슷하지만 띄어쓰기에 의존하지 않음)
        │       각 단위는 두 개의 키를 가진다: strict 키(형태소 전체), flex 키(내용어 원형만)
        ▼
③ 정렬 1차: 치환 비용 2(=LCS/diff)로 일치만 찾는다
   정렬 2차: 짝이 없는 원본 단위와 짝이 없는 발화 단위의 키가 같으면 → 순서 오류
   정렬 3차: 남은 것끼리 Levenshtein(치환 비용 1) → 치환=잘못된 단어, 삭제=누락, 삽입=추가
        │
        ▼
④ 강등 규칙: 잘못된 단어/누락/추가 후보 중 (STT 단어 신뢰도가 낮음) 또는 (발음이 같거나 자모 거리가 매우 가까움)
   → "잘못 들었을 수 있음(확인 필요)"으로 표시하고 배우 점수에서 뺀다
        │
        ▼
⑤ 리포트: 오류 4종 + 허용 변이(유연 모드) + 확인 필요 + 줄 단위 CER(참고 지표)
```

- **실행 위치:** 플랫폼 제안(티켓 02)이 Expo(React Native + TS)와 얇은 백엔드이므로, Phase 0 비교 로직은 **백엔드 Python + kiwipiepy**에 둔다. 가장 빠르고 검증하기 쉽다. kiwipiepy는 PyPI 최신 0.25.1이다 [검증: PyPI JSON]. 온디바이스가 필요해지면 Kiwi 공식 WASM 바인딩 npm `kiwi-nlp`(최신 0.25.0, Apache-2.0, 2026-11-20 배포)나 Android AAR을 검토한다 [검증]. 다만 React Native의 Hermes 엔진에서 WASM을 바로 돌릴 수 있는지는 확인하지 못했다 [미검증].
- **STT 힌트:** 원본 대사 전체를 STT 프롬프트로 넣지 않는다. 힌트는 고유명사나 희귀어 같은 짧은 키워드 부스팅만 쓴다(5절).
- **지표:** 줄 단위 정확도는 공백을 지운 뒤 **CER**로 계산한다. 단 배우에게 보여 주는 결과는 CER이 아니라 오류 4종 목록이다(7절).

---

## 2. 단계별 설명

### 2.1 정규화

원본 대사와 STT 결과 양쪽에 **같은 함수**를 적용한다. 화면에는 원문 그대로를 보여 주기 위해 원문 글자 위치(offset)를 같이 저장한다. Kiwi 토큰은 `start`와 `len`을 돌려주므로 위치를 되찾을 수 있다 [검증: [kiwipiepy README](https://github.com/bab2min/kiwipiepy)].

| 단계 | 내용 | 근거 / 도구 |
|---|---|---|
| 유니코드 | NFC로 통일한다(STT나 iOS 입력에서 자모가 분리된 형태가 들어올 수 있음) | 일반 관행 |
| 숫자 → 한글 읽기 | `3시`→`세 시`, `2명`→`두 명`, `2026년`→`이천이십육 년`. **단위 명사(수량사)에 따라 고유어/한자어가 갈린다** | g2pK README: "Arabic numbers are spelled out to their context"(예: 12 → 열두 / 십이). 문맥은 MeCab으로 판단한다 [검증: [Kyubyong/g2pK](https://github.com/Kyubyong/g2pK)]. NVIDIA NeMo-text-processing에 한국어 TN(`text_normalization/ko`: cardinal, date, time, money, measure 등)과 ITN(`inverse_text_normalization/ko`)이 있다. 고유어 수사 표(`native_ones.tsv`: 한/두/세/네…)와 수량사 목록(`counter_suffix.tsv`: 개/명/마리/잔/살…)도 들어 있다 [검증: [NeMo TN ko](https://github.com/NVIDIA/NeMo-text-processing/tree/main/nemo_text_processing/text_normalization/ko), [ITN ko](https://github.com/NVIDIA/NeMo-text-processing/tree/main/nemo_text_processing/inverse_text_normalization)] |
| 문장부호 | `?!.,…"'` 와 말줄임표 등을 지운다. 억양 정보는 비교 대상이 아니다 | — |
| 띄어쓰기 | **비교 키에서 공백을 완전히 무시한다**(엄격 모드 포함). STT 띄어쓰기는 엔진마다 다르고 배우 책임이 아니다. 원본 대본의 띄어쓰기를 고치고 싶으면 `Kiwi.space()`를 쓴다 | `Kiwi.space(text, reset_whitespace=False)` [검증: kiwipiepy README]. [실험] `니지금내가우스워보이나` → `니 지금 내가 우스워 보이나` |
| 반복·늘임 | `지이인짜` 같은 늘임은 Kiwi `typos='lengthening'` 옵션으로 흡수할 수 있다 | [검증: kiwipiepy README] |

**Phase 0 권장:** NeMo TN은 Pynini(WFST) 기반이라 서버 쪽 무거운 의존성이다 [검증: NeMo TN 문서 요약, [NVIDIA docs](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/nlp/text_normalization/intro.html) — 검색 요약만 봄, 본문 [미검증]]. 대본은 AI가 생성하므로(ADR 0001) 더 쉬운 길이 있다. **대본 생성 프롬프트에서 "숫자는 한글로 쓴다"를 강제하고**, STT 쪽 숫자만 작은 규칙 변환기로 처리한다. 규칙은 "숫자 + 수량사 목록(NeMo `counter_suffix.tsv` 참고)이면 1~99는 고유어, 그 밖은 한자어"다. 이 방식은 [실험]에서 `나는 3시에 2명을 만났다` ↔ `나 세 시에 두 명 만났어`의 숫자 부분을 일치시켰다. 그래도 남는 모호성(예: `3시간`은 세 시간, `3분`은 삼 분)은 유연 모드에서 "숫자 표기 차이 → 허용"으로 처리한다. 두 읽기 후보를 모두 만들어 어느 쪽이든 맞으면 일치로 보는 방식이다.

### 2.2 토큰화 단위

| 단위 | 장점 | 단점 |
|---|---|---|
| 어절(공백 기준) | 구현이 쉽다. 사용자에게 보여 주기 자연스럽다 | STT 띄어쓰기가 흔들리면 `우스워 보이나`/`우스워보이나`처럼 단어 수가 바뀐다. 조사·어미 변화가 모두 "다른 단어"가 된다 |
| 형태소 | 조사(J*)·어미(E*)를 분리해 유연 모드를 만들 수 있다 | 오류를 형태소 단위로 보여 주면 배우가 이해하기 어렵다(`었`, `다`…). 분석기 오류가 결과에 섞인다 |
| 음절/자모(문자) | 분석기가 필요 없다. CER 계산과 "발음이 비슷함" 판정에 좋다 | 어떤 단어가 틀렸는지 설명할 수 없다 |
| **추천: 내용어 묶음 단위** | 형태소 분석 뒤 "내용어 + 뒤따르는 기능 형태소"를 한 단위로 묶는다. 어절과 비슷해 보여 주기 좋고, 띄어쓰기와 무관하며, 유연 키(원형)와 엄격 키(전체 형태소)를 동시에 가진다 | 분석기 품사 모호성이 남는다(아래 함정 참고) |

**분석기 후보**

- **Kiwi / kiwipiepy (추천).** C++ 본체이며 Python(kiwipiepy), Java, C#, Android AAR(API 21+, ARM64), WebAssembly 바인딩이 있다. 현재 버전은 Apache-2.0이고 0.23.2 이하는 LGPL이다. 웹 텍스트 약 87%, 문어 약 94% 정확도를 주장한다 [검증: [bab2min/Kiwi](https://github.com/bab2min/Kiwi)]. WASM 바인딩 README는 npm 패키지 `kiwi-nlp`를 안내하고, 모델 파일 8개를 `builder.build({modelFiles})`로 넘겨 쓴다 [검증: [Kiwi bindings/wasm](https://github.com/bab2min/Kiwi/tree/main/bindings/wasm)]. 모델 파일 크기는 README에 적혀 있지 않다 [미검증]. 0.22.0부터 **방언 분석**(경상 `gyeongsang`, 전라, 제주 등)을 지원한다. 단 README 스스로 "아직 기초적인 수준"이라고 밝힌다 [검증: kiwipiepy README]. 오타 교정 옵션(`typos='basic'`, `'continual'` 등)도 있다 [검증]. 모호성 해소 평균 86.7%라는 논문 결과가 있다 [검증: Kiwi README의 논문 초록, [DOI 10.23287/KJDH.2024.1.1.6](https://doi.org/10.23287/KJDH.2024.1.1.6)].
- **MeCab-ko.** 성숙한 사전 기반 분석기다. g2pK가 이것에 의존한다 [검증: g2pK README]. npm에 `mecab-ko-wasm`(0.7.0, "WebAssembly bindings for MeCab-Ko")이 있다 [검증: npm 레지스트리]. 다만 유지보수 주체와 품질은 확인하지 않았다 [미검증].
- **Okt(KoNLPy).** JVM 의존성 때문에 모바일·서버리스에서 부담이 크다. 이 세션에서는 따로 확인하지 않았다 [미검증].
- **기타 JS:** `khaiii.js`(khaiii WASM 포트), `lindera-wasm`(ko-dic 사전) 등이 검색됐다 [미검증: 검색 결과만 봄, [lindera-wasm](https://docs.rs/crate/lindera-wasm/latest), [flutter_kiwi_nlp](https://pub.dev/packages/flutter_kiwi_nlp)].

**[실험] 확인한 함정:** 같은 `니`가 `니 지금 …`에서는 `NP`(대명사), `내가 지금 니 우스워 …`에서는 `MM`(관형사)로 분석됐다. 그래서 **비교 키에 세부 품사 태그를 넣지 않는다.** 내용어 형태소 형태만 쓰고, 용언(VV/VA/VX)이면 `다`를 붙여 원형처럼 표시한다. 품사를 키에 넣으면 같은 단어가 위치를 바꿨을 때 순서 오류가 아닌 잘못된 단어로 잘못 분류됐다.

**[실험] 예시 분석 (kiwipiepy 0.25.1, 표준어 모델)**

```
니 지금 내가 우스워 보이나?
→ 니/NP 지금/MAG 나/NP 가/JKS 우습/VA-I 어/EC 보이/VV 나/EF ?/SF
비교 단위: [니] [지금] [내가=나+가] [우스워=우습+어] [보이나=보이+나]
flex 키:   니 / 지금 / 나 / 우습다 / 보이다
```

`보이나`의 `-나`가 경상 방언 의문 어미지만 표준어 모델에서도 EF로 잘 잘렸다. `enabled_dialects='gyeongsang'` 결과도 같았다.

### 2.3 정렬 알고리즘

- **기본:** 토큰 배열 사이의 Levenshtein(편집 거리)으로 구한다. 이는 Needleman–Wunsch 전역 정렬에서 일치 0, 치환·삽입·삭제 비용을 준 특수한 경우다. 문장 하나는 단위가 수십 개라 O(n·m) DP로 충분하다.
- **JS/TS 대안:** `jsdiff`의 `diffArrays(old, new, {comparator})`는 Myers O(ND) 알고리즘으로 토큰 배열을 비교한다. 사용자 정의 동등 비교(`comparator`)를 지원한다 [검증: [kpdecker/jsdiff README](https://github.com/kpdecker/jsdiff), npm `diff` 최신 9.0.0]. `diff-match-patch`도 Myers 기반이지만 문자열 중심이다 [검증: [google/diff-match-patch](https://github.com/google/diff-match-patch)]. Myers/LCS diff는 치환을 내지 않고 삭제+삽입만 낸다. 그래서 1차 패스(일치 찾기)에 그대로 쓸 수 있다.
- **순서 오류(이동) 탐지:** 일반 편집 거리는 이동을 "삭제+삽입" 또는 "치환 2개"로 본다. 기계번역 평가 지표 **TER**은 단어 열의 **shift(이동)**를 편집 연산에 넣는다 [검증(초록 수준): Snover et al., AMTA 2006, [ACL Anthology](https://aclanthology.org/2006.amta-papers.25)]. 이동 비용을 줄이는 shift를 탐욕적으로 고른다는 세부 내용은 2차 자료로만 확인했다 [미검증]. Phase 0은 더 단순한 방식으로 충분하다.
  1. 치환 비용 2(=LCS)로 정렬해 확실한 일치만 고정한다.
  2. 짝 없는 원본 단위와 짝 없는 발화 단위 가운데 **키가 같은 쌍**을 순서 오류로 묶는다. 같은 키가 여러 개면 가까운 위치부터 짝짓는다.
  3. 이동으로 묶인 단위를 빼고 치환 비용 1로 다시 정렬해 치환(잘못된 단어), 삭제(누락), 삽입(추가)을 정한다.
  - [실험] 처음에는 치환 비용 1로 바로 정렬했다. 그러자 동점 경로 때문에 `니↔내가` 자리바꿈이 "잘못된 단어 2개"로 나왔다. 위의 1→2→3 순서로 바꾸자 "순서 오류 2개"로 바르게 나왔다.
- **줄 경계:** 배우가 다음 줄을 미리 말하거나 앞줄을 반복할 수 있다. Phase 0에서는 "현재 줄 + 다음 줄 앞부분"까지만 정렬 대상으로 삼고, 다음 줄과 일치한 부분은 "앞질러 말함"으로 따로 표시할 것을 제안한다(설계 제안, 출처 없음).
- **WER/CER 계산 도구(서버):** `jiwer`(Apache-2.0)가 WER/CER을 계산한다 [검증: [jitsi/jiwer](https://github.com/jitsi/jiwer)].

---

## 3. 오류 4종 판정 규칙 초안

정의(비교 단위 = 2.2의 내용어 묶음):

| 오류 | 판정 | 강등 조건(→ 확인 필요) |
|---|---|---|
| **누락** | 원본 단위가 정렬에서 삭제됨 | 해당 구간 오디오에 STT가 단어를 내지 못했거나(빈 구간) 신뢰도가 낮은 단어가 인접 → 확인 필요 |
| **잘못된 단어** | 원본 단위 ↔ 발화 단위 치환, 그리고 모드별 키가 다름 | ① STT 단어 신뢰도 < 임계값(Phase 0에서 측정해 정함) ② 두 단어의 **표준 발음**이 같음(g2pK로 비교 가능, 예: 철자만 다른 경우) ③ 자모 편집 거리가 매우 작음 → 확인 필요 |
| **추가** | 발화 단위가 삽입됨 | 감탄사(IC)·간투사(`어`, `음`, `아`)는 유연 모드에서 무시. 엄격 모드에서도 "추가(간투사)"로 약하게 표시. 신뢰도 낮은 삽입 → 확인 필요 |
| **순서 오류** | 짝 없는 원본·발화 단위의 키가 같음(이동) | 이동한 단위가 1음절 대명사·부사처럼 짧으면 우연 일치일 수 있으므로 "이동 거리 ≥ 1단위"만 인정 |

**예시**(원본 `니 지금 내가 우스워 보이나?`, [실험]으로 실제 실행해 확인한 결과)

| 발화(STT) | 엄격 모드 | 유연 모드 |
|---|---|---|
| `니 내가 우스워 보이나` | 누락(지금) | 누락(지금) |
| `니 지금 내가 정말 우스워 보이나` | 추가(정말) | 추가(정말) |
| `내가 지금 니 우스워 보이나` | 순서 오류(니), 순서 오류(내가) | 순서 오류(니), 순서 오류(내가) |
| `니 지금 내가 무서워 보이나` | 잘못된 단어(우스워→무서워) | 잘못된 단어(우스워→무서워). 단 STT 신뢰도가 낮으면 확인 필요 |
| `너 지금 내가 우습게 보이냐` | 잘못된 단어 3개(니→너, 우스워→우습게, 보이나→보이냐) | 허용 변이 2개(우습게, 보이냐) + 잘못된 단어(니→너) |
| `니 지금 내가 우스워보이나` | 오류 없음(띄어쓰기 무시) | 오류 없음 |

추가 예시(숫자): 원본 `나는 3시에 2명을 만났다` / 발화 `나 세 시에 두 명 만났어`

- 엄격: 잘못된 단어(나는→나, 명을→명, 만났다→만났어). 숫자는 정규화로 일치한다.
- 유연: 허용 변이 3개, 오류 0개.

`니→너`처럼 방언·구어 대명사 변이는 유연 모드에서 허용할지 결정이 필요하다. 사투리 대본이면 사투리 자체가 연기 요소라 엄격하게 볼 수도 있다. 제안: 유연 모드에 **작은 동치 사전**(니/너, 내/나, 뭐/무엇, 그치만/그렇지만 …)을 두고, 대본 생성 시 "사투리 대본"이면 이 사전을 끈다.

---

## 4. 엄격 모드와 유연 모드 차이

| 항목 | 엄격(암기) | 유연(연기) |
|---|---|---|
| 비교 키 | 내용어 + 조사·어미 전체 형태소(공백 제외) | 내용어 원형만(J*, E*, EP, XS 등 기능 형태소 무시) |
| 조사 변화(`나는→나`, `명을→명`) | 잘못된 단어 | 허용 변이(리포트에 회색 표시만) |
| 어미 변화(`보이나→보이냐`, `우스워→우습게`) | 잘못된 단어 | 허용 변이 |
| 시제·높임(EP `었`, `시`) | 잘못된 단어 | **제안: 오류로 유지.** 의미가 바뀌므로 기능 형태소라도 EP는 키에 남기는 옵션을 둔다 |
| 띄어쓰기 | 무시 | 무시 |
| 숫자 표기·읽기 | 정규화 후 비교 | 정규화 + 고유어/한자어 두 후보 중 하나만 맞아도 일치 |
| 간투사 추가(`어`, `음`) | 추가(약하게) | 무시 |
| 동치 사전(니/너 등) | 끔 | 켬(사투리 대본이면 끔) |
| 순서 오류 | 오류 | 오류. 단 연속된 두 단위의 단순 자리바꿈이고 의미가 같으면 "허용 가능" 표시를 검토 |
| "확인 필요" 강등 | 동일하게 적용 | 동일하게 적용 |

구현은 비교 단위마다 `strictKey`와 `flexKey`를 미리 만들어 두고, 정렬 함수에 어느 키를 쓸지만 넘긴다. 유연 모드에서 일치했지만 strict 키가 다른 단위는 "허용 변이"로 따로 모은다. 이렇게 하면 배우가 엄격 모드로 다시 볼 때 같은 결과를 재사용할 수 있다.

---

## 5. STT 신뢰도와 "기대 문장 힌트"의 편향 위험

### 5.1 단어별 신뢰도 활용

- Google Cloud STT는 `enable_word_confidence`로 단어 수준 신뢰도를 준다. 지원 언어표에 단어 신뢰도 열이 있지만, ko-KR 행의 지원 여부는 확인하지 못했다 [미검증: 검색 요약만 봄, [단어 수준 신뢰도 문서](https://cloud.google.com/speech-to-text/docs/word-confidence?hl=ko), [지원 언어](https://docs.cloud.google.com/speech-to-text/docs/v1/speech-to-text-supported-languages)].
- Apple `SFTranscriptionSegment.confidence`는 0~1 Float이다. 다만 문서 설명이 세그먼트 단위인지 문장 단위인지 모호하다고 요약됐다 [미검증: [Apple 문서](https://developer.apple.com/documentation/speech/sftranscriptionsegment)].
- 어떤 STT를 쓸지는 티켓 05의 결과를 따른다. **신뢰도를 받지 못하는 엔진이면** "발음 동일(g2pK) 또는 자모 거리 작음" 규칙만으로 강등한다.
- 임계값은 출처가 없으므로 정하지 않는다. Phase 0에서 정답 대본을 그대로 읽은 녹음과 일부러 틀린 녹음을 모아 "정답인데 오류로 잡힌 비율"(배우를 억울하게 탓한 비율)이 목표 이하가 되는 값을 고른다.

### 5.2 기대 문장을 STT 힌트로 줄 때

- **장점:** 고유명사, 인물 이름, 희귀어 인식률이 오른다. Clova Speech는 `boostings`(키워드 목록, 최대 1,000개, 한글·영어) 등 키워드 부스팅을 제공한다 [미검증: 검색 요약, [CLOVA Speech 장문 API](https://api.ncloud-docs.com/docs/ai-application-service-clovaspeech-longsentence), [gRPC](https://api.ncloud-docs.com/docs/ai-application-service-clovaspeech-grpc)]. Apple `contextualStrings`는 짧은 구(1~2단어)와 최대 100개를 권장한다 [미검증: [Apple 문서](https://developer.apple.com/documentation/speech/sfspeechrecognitionrequest/contextualstrings)].
- **위험(이 기능에서 치명적):** 힌트를 강하게 줄수록 STT가 **배우가 말하지 않은 원문을 출력**할 수 있다. 그러면 누락·잘못된 단어를 놓친다(오류를 못 잡는 쪽의 편향). 근거:
  - Whisper의 `initial_prompt`에 대해 OpenAI 측 기여자는 "the model unfortunately may ignore the prompt"라고 썼다. 사용자들은 프롬프트를 쓰면 환각이나 반복 루프가 생긴다고 보고했다 [검증: [openai/whisper Discussion #117](https://github.com/openai/whisper/discussions/117). 사용자 보고라 일반화할 수 없음].
  - Whisper가 오디오에 없는 문장 전체를 만들어 내는 환각이 전사의 약 1%에서 관찰됐다는 연구가 있다 [미검증: 초록 요약만 봄, Koenecke et al., FAccT 2024, [arXiv 2402.08021](https://arxiv.org/abs/2402.08021)].
  - 문맥 편향(contextual biasing) 연구들은 리스트에 있지만 발화되지 않은 구절이 잘못 출력되는 false trigger / over-biasing을 별도 문제로 다룬다 [미검증: 초록 수준, [Kang & Zhou arXiv 2005.01677](https://arxiv.org/abs/2005.01677), [Xu et al. arXiv 2306.00804](https://arxiv.org/abs/2306.00804)].
- **권장:**
  1. **오류 판정에 쓰는 전사는 원문 전체를 힌트로 넣지 않는다.** 힌트는 대본의 고유명사와 희귀어만 키워드 부스팅으로 준다.
  2. (선택, 비용 2배) 같은 오디오를 "힌트 없음"과 "원문 힌트" 두 번 인식한다. 두 결과가 모두 오류면 오류, 힌트 없음에서만 오류면 **확인 필요**, 둘 다 일치면 일치로 본다. 배우를 억울하게 탓하는 경우와 오류를 놓치는 경우를 함께 줄이는 설계 제안이다(출처 없음, Phase 0에서 검증 필요).
  3. Phase 0 검증 세트에 "일부러 틀리게 읽은 녹음"을 꼭 넣어, 힌트 설정이 오류를 숨기는지 측정한다.

---

## 6. forced alignment가 필요한가

**판단: Phase 0의 오류 4종 판정에는 필요 없다. 쓰는 곳은 이후의 타이밍 분석(말 빠르기, 쉼, 큐 받는 속도, 단어별 하이라이트 동기화)이다.**

이유:
- 오류 4종은 텍스트 대 텍스트 비교로 판정된다. 타이밍은 STT가 주는 단어 타임스탬프(제공되는 경우)로 Phase 0의 "어디서 틀렸나" 표시에 충분하다.
- forced alignment는 **원문 텍스트를 오디오에 맞춰 강제로 정렬**한다. 원문과 다르게 말한 부분이 있으면 정렬이 틀어질 수 있다. 오류 탐지 도구가 아니라 "맞게 말했다고 가정한" 타이밍 도구다.
- 한국어 지원 수준:
  - **Montreal Forced Aligner:** Korean MFA acoustic model v3.0.0(GMM-HMM, CC BY 4.0)이 있다. 학습 데이터에 Zeroth Korean 52.87시간, GlobalPhone Korean 20.88시간 등이 포함된다. Korean MFA dictionary, G2P 모델(일반/Jamo)도 있다 [검증: [mfa-models 저장소 문서](https://github.com/MontrealCorpusTools/mfa-models/blob/main/docs/source/acoustic/Korean/Korean%20MFA%20acoustic%20model%20v3_0_0.md)]. 한국어 정렬 벤치마크는 Seoul Corpus로 측정했는데, 이 코퍼스가 학습에도 쓰여 "particularly great" 하지 않다고 문서가 직접 밝힌다 [검증: [korean_alignments.md](https://github.com/MontrealCorpusTools/mfa-models/blob/main/docs/source/benchmarks/korean_alignments.md)]. 배치 처리용 파이썬/Kaldi 도구라 실시간 모바일용은 아니다.
  - **WhisperX:** wav2vec2 기반 forced alignment로 단어 타임스탬프를 만든다. 한국어 기본 정렬 모델은 `kresnik/wav2vec2-large-xlsr-korean`이다(`alignment.py`의 `"ko"` 항목). 정렬 모델 사전에 없는 문자(예: 숫자 "2014.")는 정렬되지 않는다고 README가 밝힌다. **그러므로 2.1의 숫자 정규화가 정렬 전에도 필요하다.** BSD-2-Clause다 [검증: [m-bain/whisperX](https://github.com/m-bain/whisperX), [alignment.py](https://github.com/m-bain/whisperX/blob/main/whisperx/alignment.py)]. kresnik 모델의 학습 데이터와 성능은 확인하지 못했다(huggingface.co 접속 불가) [미검증].
- **나중에 도입할 때 권장:** 오류 판정 결과에서 "일치" 구간만 forced alignment로 정밀 타이밍을 얻는다. 누락·추가 구간은 STT 타임스탬프를 쓰는 혼합 방식이 안전하다(설계 제안).
- 참고: Azure Speech의 발음 평가(Pronunciation Assessment)는 참조 텍스트를 받아 누락·삽입(miscue)을 판정하는 기능이 있는 것으로 알려져 있다. 그러나 문서(learn.microsoft.com)에 접속하지 못해 한국어 지원과 정확한 오류 유형은 확인하지 못했다 [미검증]. 티켓 05의 STT 후보와 함께 비교할 가치가 있다.

---

## 7. 지표: 한국어는 CER이 기본

- 한국어 ASR 평가는 보통 **CER(문자 오류율)**을 쓴다. 띄어쓰기 규칙이 유연해 WER이 공백 처리에 크게 흔들리기 때문이다. KsponSpeech 논문(Bang et al., Applied Sciences 2020, 10(19) 6936)은 CER, WER과 함께 띄어쓰기를 정규화한 **sWER(space-normalized WER)**을 제안하고 sclite로 계산한다 [미검증: 검색 요약만 봄, [MDPI](https://www.mdpi.com/2076-3417/10/19/6936)]. 이후 연구도 CER/WER/sWER을 함께 보고하며 Bang et al.을 인용한다 [미검증: [arXiv 2410.18444](https://arxiv.org/abs/2410.18444)]. KoSpeech 논문은 CER을 "Levenshtein 거리 / 정답 길이"로 정의한다 [미검증: [arXiv 2009.03092](https://arxiv.org/abs/2009.03092)].
- PROVE 적용:
  - 줄 단위 **CER(공백·문장부호 제거, 숫자 정규화 후)**을 내부 지표로 저장한다. STT 엔진 비교(티켓 05)에도 같은 정규화 함수를 쓴다.
  - 배우에게 보여 주는 점수는 CER보다 "대사 정확도 = 오류 4종 개수 기반"이 더 이해하기 쉽다. 점수 공식은 티켓 12(세션 리포트)에서 정한다.
  - 비교 엔진의 품질 지표는 따로 둔다. "확인 필요 비율"과 "정답 녹음에서의 오탐율(배우를 억울하게 탓한 비율)"을 Phase 0 검증(티켓 13)에 넣을 것을 제안한다.

---

## 8. 남은 질문 / 다음 단계

1. 티켓 05의 STT가 ko-KR 단어 신뢰도와 단어 타임스탬프를 주는가? (주지 않으면 강등 규칙이 발음 유사도에만 의존한다.)
2. 비교 로직을 백엔드(Python)에 둘지 기기(TS)에 둘지. Phase 0은 백엔드를 권장한다. 기기로 옮길 때는 `kiwi-nlp` WASM이 Hermes/Expo에서 도는지, 모델 크기가 얼마인지 측정해야 한다.
3. 유연 모드 동치 사전(니/너 등)과 EP(시제·높임) 처리 방침은 연기 강사 의견을 받아 정한다.
4. 검증용 녹음 세트: 정답 낭독, 조사·어미 변형, 누락, 추가, 자리바꿈, 사투리 대본을 대사당 몇 개씩 녹음한다.

---

## 출처

- Kiwi: https://github.com/bab2min/Kiwi
- Kiwi WASM 바인딩: https://github.com/bab2min/Kiwi/tree/main/bindings/wasm
- kiwipiepy README (토큰 offset, space(), typos, 방언): https://github.com/bab2min/kiwipiepy
- kiwipiepy PyPI: https://pypi.org/project/kiwipiepy/
- kiwi-nlp npm: https://www.npmjs.com/package/kiwi-nlp (레지스트리 https://registry.npmjs.org/kiwi-nlp 로 확인)
- mecab-ko-wasm npm: https://www.npmjs.com/package/mecab-ko-wasm
- Kiwi 논문 DOI: https://doi.org/10.23287/KJDH.2024.1.1.6
- g2pK: https://github.com/Kyubyong/g2pK
- NeMo-text-processing 한국어 TN: https://github.com/NVIDIA/NeMo-text-processing/tree/main/nemo_text_processing/text_normalization/ko
- NeMo-text-processing ITN: https://github.com/NVIDIA/NeMo-text-processing/tree/main/nemo_text_processing/inverse_text_normalization
- NeMo TN 문서: https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/nlp/text_normalization/intro.html
- jsdiff: https://github.com/kpdecker/jsdiff
- diff-match-patch: https://github.com/google/diff-match-patch
- jiwer: https://github.com/jitsi/jiwer
- TER (Snover et al. 2006): https://aclanthology.org/2006.amta-papers.25
- WhisperX: https://github.com/m-bain/whisperX
- WhisperX alignment.py: https://github.com/m-bain/whisperX/blob/main/whisperx/alignment.py
- MFA Korean acoustic model v3.0.0: https://github.com/MontrealCorpusTools/mfa-models/blob/main/docs/source/acoustic/Korean/Korean%20MFA%20acoustic%20model%20v3_0_0.md
- MFA Korean alignment benchmark: https://github.com/MontrealCorpusTools/mfa-models/blob/main/docs/source/benchmarks/korean_alignments.md
- Whisper prompt discussion: https://github.com/openai/whisper/discussions/117
- Careless Whisper (Koenecke et al. 2024): https://arxiv.org/abs/2402.08021
- Contextual biasing false trigger: https://arxiv.org/abs/2005.01677 , https://arxiv.org/abs/2306.00804
- Google STT 단어 신뢰도: https://cloud.google.com/speech-to-text/docs/word-confidence?hl=ko
- Google STT 지원 언어: https://docs.cloud.google.com/speech-to-text/docs/v1/speech-to-text-supported-languages
- Apple contextualStrings: https://developer.apple.com/documentation/speech/sfspeechrecognitionrequest/contextualstrings
- Apple SFTranscriptionSegment: https://developer.apple.com/documentation/speech/sftranscriptionsegment
- CLOVA Speech API: https://api.ncloud-docs.com/docs/ai-application-service-clovaspeech-longsentence , https://api.ncloud-docs.com/docs/ai-application-service-clovaspeech-grpc
- KsponSpeech (Bang et al. 2020): https://www.mdpi.com/2076-3417/10/19/6936
- KoSpeech: https://arxiv.org/abs/2009.03092
- 한국어 ASR 평가(CER/WER/sWER): https://arxiv.org/abs/2410.18444
- lindera-wasm: https://docs.rs/crate/lindera-wasm/latest
