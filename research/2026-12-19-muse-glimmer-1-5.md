# 심층 리서치: Muse Glimmer 1.5의 100만 토큰과 32GB 조건

- **요청:** [#7](https://github.com/DreamHouseKSH/dreamhouse-briefings/issues/7)
- **원래 기사:** [2026-12-19 X · 2. 알렉산더 왕의 Muse Glimmer 1.5 발표](../news/2026-12-19/X.md)
- **원문:** https://research.meta.ai/blog/muse-glimmer-1-5
- **작성:** 2026-12-19 08:02 KST

Meta는 300억 파라미터 모델의 가중치를 Apache 2.0으로 공개했다. 32GB 기기에서 100만 토큰을 처리할 수 있다는 설명은 특정한 메모리 절약 방식의 결과다. 모든 배포본과 장치에서 같은 크기나 속도를 보장하지 않는다.
{: .research-lead}

<div class="research-essay" markdown="1">

## 공개한 것은 하나의 다운로드가 아니다

[Meta 연구 블로그](https://research.meta.ai/blog/muse-glimmer-1-5)는 Muse Glimmer 1.5를 코드 작업과 여러 단계의 업무에 초점을 둔 모델로 소개했다. 이미지와 영상을 읽을 수 있도록 전용 시각 인코더를 두고, 공개 가중치는 양자화하지 않은 버전과 두 가지 4비트 변형으로 나눴다. 가중치는 모델이 학습한 숫자이며, 양자화는 이 숫자를 더 적은 비트로 저장해 메모리 사용을 줄이는 방법이다. [Meta 모델 카드](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)는 해당 변형이 NVIDIA Blackwell용이며, 기본 엔진에 모델 지원이 들어가기 전에는 별도 시작 안내를 참고하라고 적었다. 가중치를 받을 수 있다는 사실과 현재 쓰는 엔진에서 별도 조정 없이 실행된다는 말은 다르다.

## 32GB는 모델 크기가 아니라 실행 조건이다

모델이 긴 텍스트를 처리할 때는 가중치 외에도 앞서 읽은 토큰을 재사용하는 KV 캐시(Key-Value Cache, 이전 입력의 계산을 저장하는 메모리)가 필요하다. Meta가 제시한 조건은 4비트 가중치와 4비트 캐시를 함께 쓰는 것이다. 회사 표에서 두 변형의 가중치와 100만 토큰 캐시 합계는 약 21.8~22.1GiB다. 여기에는 계산에 쓰는 임시 메모리 약 2.5~3.5GiB가 들어 있지 않다. 운영체제와 다른 앱, 이미지나 영상 처리에도 여유 공간이 필요하다. Meta는 24GiB 그래픽 카드에서는 약 51만 토큰을 기준으로 들고, 100만 토큰을 쓰려면 시각 인코더를 중앙처리장치 쪽으로 옮기는 조건을 덧붙였다. 따라서 '32GB 로컬 실행'은 양자화하지 않은 모델이 어떤 32GB 기기에서든 실행된다는 뜻이 아니다.

## 속도와 점수는 시험 조건을 붙여 읽어야 한다

[The New Stack](https://thenewstack.io/meta-muse-glimmer-1-5-local/)은 Meta가 제시한 Apple M5 Max 약 초당 50토큰, NVIDIA RTX 5090 약 초당 250토큰을 소개했다. 기기와 처리 조건이 다른 회사 측 수치이며, 기사 자체가 32GB 환경에서 100만 토큰을 넣어 독립 재현했다는 뜻은 아니다. 긴 입력을 처음 읽는 데 얼마나 기다리는지와 읽은 뒤 초당 몇 토큰을 만드는지는 다른 지표다. [Artificial Analysis](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5)는 종합 지수 5.1에서 최고 추론 강도 기준 31점을 집계했다. 평가기관의 400억 파라미터 미만 공개 가중치 모델 비교에서 높은 점수였지만, Meta 발표와 일부 보도에 나온 34는 이전 지수 버전 기준이다. 서로 다른 버전의 숫자로 성능이 떨어졌다거나 개선됐다고 판단할 수 없다. 양자화한 로컬 모델에서 같은 점수가 나온다고 보기도 어렵다.

## 그래서 어떻게 보면 되나

Glimmer 1.5는 민감한 코드나 문서를 기기에서 처리할 선택지를 늘렸다. 다만 가중치가 로컬에 있어도 에이전트에 외부 검색이나 원격 도구를 연결하면 요청 일부는 기기 밖으로 갈 수 있다. 예상 쟁점: 팀마다 가장 큰 이득은 100만 토큰을 채우는 능력보다, 실제 저장소에서 네트워크 없이 어느 정도 작업을 마칠 수 있느냐일 수 있다. 기존 기기로 평가한다면 가중치·캐시 정밀도, 최대 메모리, 첫 출력까지 기다린 시간, 완료율을 함께 기록하고 시각 입력은 별도로 시험하는 편이 낫다.

</div>

---

<details class="research-refs" markdown="1">
<summary>참고 자료: 핵심 수치 · 체크포인트 · 출처 목록</summary>

### 핵심 수치

| 수치·사실 | 출처 | 검증 여부 |
|---|---|---|
| 300억 파라미터, Apache 2.0 | [Meta 모델 카드](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) | 공식 공개 조건 |
| 가중치와 100만 토큰 캐시 약 21.8~22.1GiB | [Meta 연구 블로그](https://research.meta.ai/blog/muse-glimmer-1-5) | 회사 발표, 임시 버퍼 제외 |
| 지수 5.1 기준 31점 | [Artificial Analysis](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5) | 독립 평가, 최고 추론 강도 |

### 앞으로 볼 체크포인트

- 현재 쓰는 서빙 엔진의 정식 모델 지원 여부와 실제 체크포인트 호환성.
- 32GB 기기에서 짧은 입력과 긴 입력 각각의 최대 메모리, 초기 대기 시간, 완료율.

### 출처 목록

1. [Muse Glimmer 1.5 공식 발표, Meta](https://research.meta.ai/blog/muse-glimmer-1-5)
2. [Muse Glimmer 1.5 모델 카드, Meta](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)
3. [Muse Glimmer 1.5 독립 성능 평가, Artificial Analysis](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5)
4. [로컬 구동과 장치별 사용 보도, The New Stack](https://thenewstack.io/meta-muse-glimmer-1-5-local/)
5. [공개 가중치 출시 보도, The Verge](https://www.theverge.com/tech/1059549/meta-announced-a-new-version-of-its-open-weight-model)
6. [종합 지수 해설, Crypto Briefing](https://cryptobriefing.com/meta-muse-glimmer-1-5-intelligence-index/)

</details>
