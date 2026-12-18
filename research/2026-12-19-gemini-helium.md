# 심층 리서치: Gemini Helium의 가격과 Hydrogen 전환

- **요청:** [#6](https://github.com/DreamHouseKSH/dreamhouse-briefings/issues/6)
- **원래 기사:** [2026-12-19 X · 1. 데미스 허사비스의 Gemini Helium 발표](../news/2026-12-19/X.md)
- **원문:** https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- **작성:** 2026-12-19 08:02 KST

구글은 Gemini Helium을 내놓으면서 Hydrogen과 같은 기본 토큰 단가를 유지했다. 바뀐 것은 단가보다 같은 일을 할 때 필요한 추론량과 서비스별 기본 모델이다. 비용 절감은 가능하지만 어떤 설정과 과제를 비교하느냐에 따라 달라진다.
{: .research-lead}

<div class="research-essay" markdown="1">

## 앱의 기본값 교체와 개발자 전환은 다르다

구글은 12월 18일 현지 발표에서 Helium을 코드 수정, 여러 단계의 사무 작업, 요청량이 많은 서비스에 쓰는 모델로 소개했다. [DeepMind 모델 카드](https://deepmind.google/models/model-cards/gemini-helium/)는 Helium이 Hydrogen에서 파생됐다고 밝힌다. 바탕 모델을 바꾸기보다 같은 계열에서 속도와 추론 효율을 조정한 출시다. [Ars Technica](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/)에 따르면 Gemini 앱에서 Helium이 Hydrogen의 자리를 이어받지만 개발자 도구와 API(Application Programming Interface, 프로그램이 모델을 호출하는 접점)에서는 당분간 Hydrogen도 함께 제공된다. 앱에서 새 모델이 보인다는 사실을 기존 모델 호출이 이미 종료됐다는 뜻으로 읽으면 안 된다. 이번에 읽은 자료로는 기존 호출의 최종 종료일을 확인하지 못했다.

## 100만 토큰과 단가를 어떻게 읽나

[Gemini API 문서](https://ai.google.dev/gemini-api/docs/models/gemini-helium)의 1,048,576 토큰은 입력과 출력을 합한 한도다. 토큰은 모델이 글이나 다른 입력을 나눠 세는 단위다. 기본 요청당 최대 출력은 65,536 토큰이며, 출력 한도를 높여도 입력과 출력은 같은 전체 창을 나눠 쓴다. 긴 문서를 통째로 넣을 수 있다는 것과 그 문서 모든 부분에서 정답을 똑같이 잘 찾는다는 것은 별개다. 도구 응답과 여러 번 이어지는 대화까지 길어질 경우에는 필요한 부분을 좁혀 넣는 방식과 비교해야 한다.

표준 유료 요금은 텍스트의 경우 100만 입력 토큰당 1.50달러, 100만 출력 토큰당 7.50달러다. 출력에는 사고 토큰도 포함된다. 이용자 화면에 보이는 답이 짧더라도 내부에서 많이 추론하면 청구가 달라진다. 검색 연결이나 캐시 사용 등은 [요금표](https://ai.google.dev/gemini-api/docs/pricing)의 별도 조건을 적용한다. 첫 응답 한 번의 값 대신 요청 실패와 재시도를 포함한 성공 건당 비용을 기록하면, 단가가 같아도 서비스 지출이 줄었는지 볼 수 있다.

## 회사의 절감 주장과 독립 평가의 다른 질문

[CNBC](https://www.cnbc.com/2026/12/18/google-gemini-helium-ai-model.html)는 구글 내부 코딩 비교에서 일부 작업 비용이 20~30% 낮아졌다고 보도했다. 이를 모든 요청의 절감률로 쓰기는 어렵다. [Artificial Analysis](https://artificialanalysis.ai/articles/gemini-helium)에서는 Helium 기본 고강도 설정이 Hydrogen 최고 강도와 같은 종합 점수 50을 냈고, 그 시험의 과제당 비용은 2.28달러 대 3.61달러였다. 반면 두 모델 모두 최고 강도로 맞추면 사용 출력 토큰은 비슷했다. 설정을 바꿔 같은 점수에 이르는 비교와, 같은 설정에서 점수를 얼마나 올리는지 보는 비교는 다른 질문이다. 같은 독립 평가에서 최고 강도 기준 잘못된 사실을 답한 비율도 Hydrogen 8%에서 Helium 18%로 올랐다. 이 비율은 평가의 특정 문항 집합에서 나온 수치이지 실제 서비스 전체의 오류율은 아니다.

## 그래서 어떻게 보면 되나

Helium은 같은 토큰 단가에서 일부 업무를 더 적은 비용으로 끝낼 수 있는 후속 모델이다. 지금 전환을 판단한다면 짧은 분류, 긴 문서 질의, 여러 도구를 쓰는 업무를 따로 골라 기존 모델과 성공률·지연·총비용을 비교하는 편이 낫다. 사실성이 중요한 업무에서는 확인 불가를 표시할 때와 잘못 답할 때를 구분해 평가해야 한다. 100만 토큰이나 한 개의 종합 점수로 전환을 결정하기보다, 같은 업무를 같은 품질로 끝낼 때 드는 비용을 보는 것이 핵심이다.

</div>

---

<details class="research-refs" markdown="1">
<summary>참고 자료: 핵심 수치 · 체크포인트 · 출처 목록</summary>

### 핵심 수치

| 수치·사실 | 출처 | 검증 여부 |
|---|---|---|
| 입력 1.50달러, 출력 7.50달러 / 100만 토큰 | [Gemini API 사양](https://ai.google.dev/gemini-api/docs/models/gemini-helium) | 표준 유료 요금 공식 확인 |
| 입력과 출력 합계 1,048,576토큰 | [Gemini API 사양](https://ai.google.dev/gemini-api/docs/models/gemini-helium) | 공식 한도, 정확도 보장 아님 |
| 종합 점수 50에서 과제당 2.28달러 대 3.61달러 | [Artificial Analysis](https://artificialanalysis.ai/articles/gemini-helium) | 독립 지표, 강도가 다른 두 설정 비교 |

### 앞으로 볼 체크포인트

- 사용 중인 제품마다 Hydrogen 호출 지원 종료일이 공지되는지 확인.
- 업무 샘플별 사실 오류, 재시도, 평균 비용을 전환 전후 같은 기준으로 측정.

### 출처 목록

1. [Gemini Helium 발표, Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
2. [Gemini Helium 모델 카드, Google DeepMind](https://deepmind.google/models/model-cards/gemini-helium/)
3. [모델 사양, Google AI for Developers](https://ai.google.dev/gemini-api/docs/models/gemini-helium)
4. [요금표, Google AI for Developers](https://ai.google.dev/gemini-api/docs/pricing)
5. [Hydrogen과 제품별 교체 범위, Ars Technica](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/)
6. [Gemini Helium 초기 독립 평가, Artificial Analysis](https://artificialanalysis.ai/articles/gemini-helium)
7. [코딩 비용 관련 보도, CNBC](https://www.cnbc.com/2026/12/18/google-gemini-helium-ai-model.html)

</details>
