# X 브리핑 — 2026-12-27 (일요일, KST 아침)

## 1. 일론 머스크 — "MFU보다 전력·캘린더 타임"…Grok의 13~22% BF16 MFU 설명 반박, 랙 전력 91% 차트도 공유

- **게시글:** https://x.com/elonmusk/status/2136870504304976140 (Grok 설명: https://x.com/grok/status/2136587294677008727 · 머스크 리트윗: https://x.com/elonmusk/status/2136867145707376732 · 전력 차트: https://x.com/elonmusk/status/2136610716605878511 · XFreeze 분석: https://x.com/XFreeze/status/2136755045752508520 · 머스크 답글: https://x.com/elonmusk/status/2136755722339905978 · MFU 추정 원글: https://x.com/genericname2134/status/2136532068515353069 · 대안 계산: https://x.com/naumowf/status/2136575176963932205)
- **날짜:** 2026-12-26 17:03 (UTC) / 2026-12-27 02:03 (KST). Grok 설명 2026-12-25 22:18 (UTC) / 12-26 07:18 (KST), 전력 차트 2026-12-25 23:51 (UTC) / 12-26 08:51 (KST), XFreeze 분석 12-26 09:24 (UTC) / 18:24 (KST), 머스크 답글 09:27 (UTC) / 18:27 (KST)

### 인용
> "We're running the GPUs much closer to peak utilization than "MFU" would suggest. You literally cannot hit sustained 100% MFU, as the denominator is impossibly high.
>
> Best realistic metrics for a given bit width are average and peak power to the training cluster divided by the max sustained power that can be delivered.
>
> HBM power draw can be surprisingly significant.
>
> All that actually matters for training iteration speed is calendar time (iso-intelligence)."
> (Grok 설명) "The 13-22% figure is BF16 MFU: the share of each GPU's theoretical peak FLOPs spent on the model's actual forward/backward math. At 220k GPUs the main losses are network communication, pipeline bubbles, memory bandwidth, and stragglers. Typical well-tuned LLM runs land in the 30-50% range; extreme scale + BF16 (more data to move) keep it lower here."
> (전력 차트 원글) "SpaceX team has significantly improved power usage of training compute for each successive training run"
> — "우리 GPU는 'MFU'가 시사하는 것보다 훨씬 피크 활용도에 가깝게 돌고 있다. 지속 100% MFU를 찍을 수는 없다. 분모가 불가능할 정도로 높기 때문이다. 특정 비트 폭에서 현실적인 최적 지표는 학습 클러스터의 평균·피크 전력을 전달 가능한 최대 지속 전력으로 나눈 것이다. HBM 전력 소모가 의외로 상당할 수 있다. 학습 반복 속도에서 실제로 중요한 것은 캘린더 타임(동일 지능 기준)뿐이다." "13~22%는 BF16 MFU다. 각 GPU의 이론적 피크 FLOPs 중 모델의 실제 순전파/역전파 계산에 쓰인 비율이다. 22만 GPU에서는 네트워크 통신, 파이프라인 버블, 메모리 대역폭, straggler가 주요 손실이다. 잘 튜닝된 LLM 학습은 보통 30~50% 구간에 들어간다. 초대규모 + BF16(옮길 데이터가 많음)이라 여기선 더 낮다." "SpaceX 팀이 학습 컴퓨트의 전력 사용을 매 학습마다 크게 개선했다."

### 해석
- **배경:** 전날(12-25) 머스크는 3.6T 루프드(k=2) 모델을 22만 GB300에서 약 130T 토큰 범위로 "약 20일"에 학습한다고 주장했다([전날 브리핑](../2026-12-26/X.md)). 제3자 계정 @genericname2134가 "1~2×10²⁶ FLOPs를 가정하면 13~22% BF16 MFU(마이크로소프트 MAI-Base-2의 21% 대비)"라는 추정을 올렸고(조회 63만), 머스크는 그 글에 "~2.5e26"이라고 답했다. 이후 Grok이 "13~22%는 BF16 MFU이고 22만 GPU에서는 통신·파이프라인 버블·메모리 대역폭·straggler 때문에 손실이 크며, 잘 튜닝된 보통의 LLM 학습은 30~50%"라고 설명하자, 머스크는 그 설명을 리트윗(12-27 01:50 KST)한 뒤 이 글에서 "MFU라는 틀 자체"에 반박했다.
- **행간:** 머스크는 13~22%라는 숫자를 부정하지 않고, **분모(이론적 피크)가 비현실적으로 높다**는 점과 **전력 기반 지표**를 대안으로 제시한다. 같은 날 08:51 KST에 올린 차트("SpaceX team has significantly improved power usage…")를 놓고 @XFreeze가 "랙 정격 136 kW 기준 중앙값이 Grok 1.6T 91 kW(67%) → 1.7T 100 kW(74%) → 1.8T 117 kW(86%) → 3.6T 124 kW(91%)로 올라 두 달 만에 정격과의 격차를 73% 줄였다"고 정리했고(조회 45만), 머스크는 "This was very difficult. Great work by the SpaceX team."이라고 답했다. 다만 91%는 머스크가 올린 이미지에서 @XFreeze가 읽어낸 수치이지 SpaceX의 공식 발표가 아니다. HBM(고대역폭 메모리) 전력이 "의외로 상당할 수 있다"는 언급은 전력 예산에서 메모리와 연산이 함께 작용한다는 뜻이고, "동일 지능(iso-intelligence) 기준 캘린더 타임만 중요하다"는 말은 효율 지표를 '모델 품질에 도달하는 데 걸리는 날짜'로 환원하겠다는 주장이다.
- **업계 영향:** **MFU(Model FLOPs Utilization, 모델 플롭스 활용률)** 는 PaLM 논문 이후 대규모 학습 효율의 사실상 표준 지표다. 엔비디아 사양상 GB300의 BF16 텐서코어는 GPU당 5 PFLOPS(스파스 기준)이고, 구조적 스파시티를 뺀 밀집 기준 2.5 PFLOPS로 보면 @naumowf의 계산(2.5e26 → GPU당 평균 658 TFLOP/s → MFU 약 26.3%)처럼 어느 FLOPs 가정을 쓰느냐에 따라 13~22%와 26%대 사이로 갈린다. 머스크가 "전력 활용률"을 밀면, 전력이 병목인 AI 데이터센터(랙 전력·액체냉각)에서는 전력당 처리량이 새로운 경쟁 축이 된다. NVFP4(엔비디아의 4비트 부동소수점) 양자화, straggler 제거, 통신 스택(C/C++·스타링크 네트워킹) 같은 개선이 'MFU'가 아니라 '전력 대비 처리량'과 '반복 주기 단축'으로 평가받게 된다는 뜻이다.
- 참고로 같은 날 머스크는 Grok 음성 명령으로 제어하는 테슬라 FSD V15.2(https://x.com/elonmusk/status/2136872354425024760, 조회 167만)와 "SpaceX 초지능 팀 합류… 여전히 뛰어난 주니어 엔지니어를 뽑는다"(https://x.com/elonmusk/status/2136883838664200474, 조회 128만)도 함께 띄웠다.

### 논조·다른 시각
- **논조:** 단정적 방어·반박. "You literally cannot", "impossibly high", "All that actually matters"처럼 여지 없는 표현이 앞선다.
- **논조 점검:** 20일·130T·22만·3.6T에 이어 이번 글도 전부 본인 발표이고, 독립 학습 로그·전력 계측값·비용·소프트웨어 버전은 없다. "MFU가 시사하는 것보다 피크에 가깝다"는 말에도 수치는 없다. "전력을 전달 가능 최대 전력으로 나눈 값"이라는 지표는 커널이 빠르고 전력도 덜 쓰게 되면 오히려 내려갈 수 있어, 효율 최적화와 지표 최적화가 충돌한다는 지적도 나온다. Grok은 xAI가 만든 모델이라 독립 해설이 아니다. 13~22%도 SpaceX 발표가 아니라 외부 추정치다.
- **다른 시각:**
  - CIO Monitor(12-26): 절대 전력 수치·에너지·달러 비용·소프트웨어 버전이 없고, 13~22% BF16 MFU는 여전히 "잘 튜닝된 보통의 LLM 30~50%"보다 낮다. 자료가 지지하는 것은 "빠른 내부 학습"이라는 회사 주장뿐이며 모델 품질·총비용·재현성은 미해결이라고 짚었다 ([CIO Monitor](https://ciomonitor.com/articles/spacex-says-it-trains-3-6t-ai-model-in-20-days-on-220-000-gpus)).
  - X @junyuan_shang(12-26): "커널이 단계 시간과 전력 소모를 둘 다 줄이면 전력 활용률은 내려간다. 인프라 팀은 매일 어떤 지표를 최적화하나"라며 전력 지표의 맹점을 물었다 ([X](https://x.com/junyuan_shang/status/2136879897440337928)).
  - X @naumowf(12-25): 머스크가 답한 2.5e26을 역산하면 GPU당 평균 658 TFLOP/s로, 엔비디아 2.5 PFLOPS 밀집 BF16 사양 대비 MFU 약 26.3%로 외부 추정(13~22%)보다 높다고 계산했다 ([X](https://x.com/naumowf/status/2136575176963932205)). 같은 사안에서 추정치가 두 배 가까이 갈리는 셈이다.
  - Ulsa(12-26): 머스크는 전체 방법을 공개하지 않았고 수치는 본인 주장이라고 표시했다 ([Ulsa](https://ulsa.ai/en/story/spacex-trains-a-3-6t-model-in-about-20-days-on-220k-gpus-lO634pojIw)). NextBigFuture(12-26)는 양자화·동적 루핑으로 더 개선할 수 있다는 해석을 붙였다 ([NextBigFuture](https://www.nextbigfuture.com/2026/12/further-ai-improvements.html)).
  - 예상 쟁점: 1월 중순 20일 학습 완료와 실제 처리량·전력 로그 공개 여부, NVFP4 전환 후 MFU·전력 변화, 13~22%와 26.3% 사이 추정 차이의 원인(활성 파라미터·루프 비중 가정), 전력 지표와 커널 효율의 상충.

---

## 2. 얀 르쿤 — "그건 'candid admission'이 아니다"…한계 발언은 자기회귀 LLM 한정, 가정용 로봇은 LLM이 아니다

- **게시글:** https://x.com/ylecun/status/2136866820111933564 (자기 리트윗: https://x.com/ylecun/status/2136871537168842841 · 원 비판글: https://x.com/AlexMasmej/status/2136637638597595578 · 'candid admission' 해설: https://x.com/staylucid9/status/2136627493054677025 · 후속 답글: https://x.com/ylecun/status/2136867620615774556 · https://x.com/ylecun/status/2136890103595168025 · https://x.com/ylecun/status/2136871281437868136)
- **날짜:** 2026-12-26 16:48 (UTC) / 2026-12-27 01:48 (KST). 자기 리트윗 17:07 (UTC) / 02:07 (KST). 후속 답글 16:51 (UTC) / 01:51 (KST), 18:21 (UTC) / 03:21 (KST). 원 비판글 01:38 (UTC) / 10:38 (KST)

### 인용
> "Not sure why I would spend any time responding to this ridiculous post, but its Saturday and I have a weekend hobby using X trolls for teaching moments. So here we go. You're probably too stupid to understand, but others will find it useful.
>
> The statements I have made about limitations, which you cut out of context (a pretty dick move, if you ask me), were specifically about auto-regressive LLMs. Much of the progress we've seen over the last couple of years (e.g. in mathematics and coding) have been brought about by incorporating inference-by-search (what some call "test-time compute") and harnesses around LLMs that allow them to escape the limitations of auto-regressive token prediction. Nothing wrong with that. It's actually one of the things I've been advocating for.
>
> The statements I made about the unsuitability of discrete token prediction for understanding the real world still stand. If LLM-based AI systems understood the real world, we would have practical domestic robots by now. And we don't. There is no question we will have practical domestic robots in the future. They simply will not be based on LLMs (just like autonomous driving and protein structure prediction are not based on LLMs). They may use LLMs, but merely as a language interface.
>
> Anyway, I'm wondering why you don't have better ways to spend your time than making a fool of yourself by cutting quotes you did not understand out of context (removing the part where I describe what I'm talking about). You should seriously reconsider your life choices. In the meantime go back to the primordial slime I should never have extracted you from with this comment."
> (후속 답글) "How can you possibly describe as a "candid admission" the very problem that is at the heart of every single paper I've ever co-authored on JEPA (even going back to my early work on Siamese nets in 1993). It's not like it's a secret or anything. It's what everyone is working on."
> "I'm very optimistic. Just not about LLMs as a path to human-like intelligence. I am very optimistic about some other approaches."
> — "이 우스꽝스러운 글에 왜 시간을 써야 하나 싶지만 토요일이기도 하고, X 트롤을 교재로 쓰는 게 주말 취미다. 그래서 해 보겠다. 너는 이해 못 하겠지만 다른 사람들에겐 유용할 것이다. 내가 한 한계 발언은, 네가 맥락에서 잘라낸 것인데(꽤 비겁한 짓이다), 자기회귀(auto-regressive) LLM에 대한 것이었다. 지난 몇 년간 수학·코딩 등에서 본 많은 진전은 추론 시 탐색(이른바 'test-time compute')과, 자기회귀 토큰 예측의 한계를 벗어나게 해 주는 LLM 주변 장치(harness)를 넣어서 나온 것이다. 나쁜 일이 아니다. 사실 내가 주장해 온 것 중 하나다. 이산 토큰 예측이 현실 세계를 이해하기에 부적합하다는 내 발언은 여전히 유효하다. LLM 기반 AI가 현실을 이해한다면 지금쯤 실용적인 가정용 로봇이 있었어야 한다. 하지만 없다. 미래에 실용적인 가정용 로봇이 생길 것은 의문의 여지가 없다. 다만 그들은 LLM에 기반하지는 않을 것이다(자율주행과 단백질 구조 예측이 LLM에 기반하지 않는 것처럼). LLM을 쓰더라도 언어 인터페이스로만 쓸 것이다. … 돌아가서 네가 태어나기 전의 원시 수프로 돌아가라." "JEPA에 대해 내가 공저한 모든 논문(1993년 샴 네트워크 초기 연구까지)의 핵심 문제를 어떻게 'candid admission(솔직한 인정)'이라고 부를 수 있나. 비밀도 아니고 모두가 연구하는 것이다." "나는 매우 낙관적이다. 인간 수준 지능으로 가는 경로로서의 LLM에 대해서만 낙관적이지 않을 뿐, 다른 접근들에 대해서는 매우 낙관적이다."

### 해석
- **배경:** 전날(12-25) 르쿤은 "JEPA의 핵심은 정보 보존과 예측 가능성의 절충인데 유한 표본으로는 정보량을 잴 객관적 척도가 없어, 완벽한 해법 없는 설계 문제"라고 썼고 이는 전날 브리핑 2번에서 다뤘다([전날 브리핑](../2026-12-26/X.md)). 이를 두고 중국어권 @staylucid9가 "르쿤이 JEPA의 수학적 천장을 드물게 인정했다"고 해설했고(4만 조회), @AlexMasmej는 "르쿤은 가장 프랑스적인 사람… LLM을 인정하지 않으려는 수십 년 묵은 도그마"라며 영상과 함께 조롱했다(3.6만 조회). 르쿤은 이 글에서 "맥락 절단"이라 반박하면서, 자신의 비판 대상은 **자기회귀 LLM**이었고 **test-time compute와 하네스는 오히려 자신이 주장해 온 것**이라고 선을 그었다.
- **행간:** 르쿤은 JEPA의 한계를 물러서지 않으면서(정보량 문제는 1993년부터의 공통 과제), 최근 LLM의 수학·코딩 성과를 "자기회귀 예측의 한계를 벗어난 추론 시 탐색"의 성과로 재분류한다. 그리고 "LLM 기반 시스템이 현실을 이해했다면 가정용 로봇이 실용화됐을 것"이라는 반증 가능한 주장으로 논점을 옮긴다. "LLM은 언어 인터페이스로만"이라는 말은 LLM 진영과 월드모델 진영의 경계를 다시 긋는 선언이다. 같은 날 그는 @BasicProtein26의 Anthropic 비판 목록(2.1만 좋아요), @brain_stimulus의 "'AI 종말 예언자들'은 종교" 기사, @sapinker의 "지능은 목표 간 절충" 영상도 리트윗하며 안전·종말 담론에 맞선 입장을 이어 갔다.
- **업계 영향:** 르쿤은 2026년 3월 세운 AMI Labs의 공동창업자·의장으로 10억 3,000만 달러 시드(투자 전 가치 35억 달러)를 받고 JEPA 계열 월드 모델을 미는 당사자다. "가정용 로봇은 LLM이 아니다"라는 주장은 휴머노이드 로봇 회사들이 VLA(Vision-Language-Action, 시각·언어를 행동으로 바꾸는 로봇 파운데이션 모델)와 LLM 추론을 결합하는 흐름과 정면으로 갈린다. 같은 날 머스크가 Grok 음성 명령으로 FSD를 제어하는 V15.2를 띄운 것은 오히려 "차 안의 LLM = 언어 인터페이스"라는 르쿤의 구분에 맞아떨어지는 사례이기도 하다.
- 참고: 르쿤은 AMI Labs 제품이 아직 공개되지 않은 상태이므로 "실용 가정용 로봇" 주장은 본인 회사 이해와 맞물린 전망이기도 하다.

### 논조·다른 시각
- **논조:** 공격적 반박. "too stupid to understand", "primordial slime" 같은 인신공격이 앞세워졌다.
- **논조 점검:** "LLM이 현실을 이해했다면 가정용 로봇이 나왔을 것"은 반사실적 추론으로, 로봇 상용화 장벽은 현실 이해 외에 구동·하드웨어·데이터·안전성도 크다. "자율주행과 단백질 예측은 LLM 기반이 아니다"는 알파폴드 같은 사례에는 맞지만 자율주행 스택은 회사마다 다르다. "test-time compute는 내가 주장해 온 것"이라는 부분은 논쟁적이다(아래 반응). 르쿤은 AMI Labs 의장으로 JEPA 노선의 이해 당사자다.
- **다른 시각:**
  - @AlexMasmej 답글(12-26 17:18 UTC): "가정용 로봇이 추론·작업 분해·상위 수준 계획과 재계획은 LLM으로, 저수준 모터 제어는 별도 신경망으로 한다면, 당신이 틀렸다고 인정할 것인가? 아니면 여전히 '언어 인터페이스에 불과하다'고 할 것인가"라고 물었다 ([X](https://x.com/AlexMasmej/status/2136874195019604379)).
  - X @realEshanC: "오늘의 멀티모달 LLM은 보고 듣고 추론하고 코드를 쓰고 로봇의 모터 명령까지 만든다. '언어 인터페이스에 불과하다'는 생각은 점점 더 터무니없다" ([X](https://x.com/realEshanC/status/2136871644815905060)).
  - X @Buildingitmyway: "말이 아니라 보여 달라. AMI Labs 모델은 언제 나와 실제 가정용 로봇을 돌리나" ([X](https://x.com/Buildingitmyway/status/2136896758286549387)). X @gfodor: "에이전트가 외부 도구를 불러야 한다는 걸 누구나 알았는데, 왜 자기회귀 때문에 LLM이 추론의 막다른 길이라고 행동했나" ([X](https://x.com/gfodor/status/2136945211339395173)). X @PyrosAI는 2024년 o1 출시 두 주 전 강연에서 "쉬운 일과 어려운 일에 같은 노력을 쓴다"고 말하던 르쿤에게 난폭하게 말했다가 퇴장당한 일화를 들며 반박했다 ([X](https://x.com/PyrosAI/status/2136907270764052661)).
  - @staylucid9의 해설 글과, 모든 전역 최적점에서 쓸모없는 표현을 고르는 과정을 구성해 JEPA·LeJEPA의 수학적 실패를 보이는 arXiv 논문(2612.26987, 12-16)도 이 논쟁의 배경이다 ([arXiv](https://arxiv.org/abs/2612.26987)).
  - 예상 쟁점: AMI Labs 첫 모델·논문 공개 시점, LLM 기반 계획 + 별도 제어기의 VLA가 르쿤의 '언어 인터페이스' 기준에 드는지, "test-time compute는 내가 주장"이라는 공적 기록, 인신공격 논란.

---

## 3. 기예르모 라우흐 — "AI가 기적을 만들어도 '사인오프'가 어렵다"…공급망·포스트양자·불변식까지

- **게시글:** https://x.com/rauchg/status/2136922186317496670 (관련: 라우흐 PR 사인오프 발언 인터뷰: https://www.delphi.co/guillermo/perspectives/2d30c8d4-6a88-4b7c-96df-9d70f38503c6 · 샌드박스 격리 댓글(12-24): https://x.com/rauchg/status/2136229310390514010)
- **날짜:** 2026-12-26 20:28 (UTC) / 2026-12-27 05:28 (KST)

### 인용
> "Most people will produce miracles with AI, that they'll quickly forget about and get bored of.
>
> What no one is advertising is that software is still extraordinarily difficult to 'sign off on'. Meaning, you ship it to production, maintain, and sweat the details of.
>
> Even the most innocent, smallest CLI program you can produce has a *spectacularly large* security and correctness surface.
>
> Each thing you 'release' or dependency you replace is a mini-pandora box. From securing the supply chain of the program, through the release lifecycle, to keeping up with the most dynamic security landscape in history (think: post-quantum cryptography), to thoroughly enunciating its invariants and proving them.
>
> The alpha seems to be in producing one of these miracles and seeing them all the way through."
> — "대부분의 사람은 AI로 기적을 만들고, 그걸 금세 잊고 지루해할 것이다. 아무도 광고하지 않는 사실은, 소프트웨어는 여전히 '사인오프(책임지고 승인)'하기가 지독히 어렵다는 점이다. 즉 프로덕션에 내보내고, 유지보수하고, 세부사항까지 신경 써야 한다는 뜻이다. AI로 만들 수 있는 가장 사소한 CLI(Command-Line Interface, 글자 명령으로 조작하는 터미널 방식) 프로그램조차 보안·정확성 표면이 *어마어마하게 크다*. 무언가를 '릴리스'하거나 의존성을 교체하는 일은 각각 작은 판도라 상자다. 프로그램의 공급망 보안부터 릴리스 수명주기, 역대 가장 역동적인 보안 환경(포스트양자 암호를 생각해 보라)에 대응하는 일, 그리고 불변식(invariant)을 빠짐없이 서술하고 증명하는 일까지. 기회(alpha)는 이런 기적을 만들어 그것을 끝까지 끌고 가는 데 있는 것 같다."

### 해석
- **배경:** Vercel CEO 라우흐는 최근 인터뷰에서 "나는 더 이상 PR의 모든 줄을 읽지 않는다. 테스트 하네스·시뮬레이션·증명을 통해 결과를 이해하고, 변호사가 평판을 걸듯이 그 결과에 사인오프한다"고 말해 왔다. 이 글은 그 주장을 **AI 생성 이후 단계**로 넓힌 것이다. 이틀 전(12-24)에는 에이전트 샌드박스(Sysbox/Daytona) 탈출 취약점 공개를 두고 "컨테이너 기반 해법은 답이 아니며 진짜 경계는 마이크로VM뿐, V8 아이솔레이트와 컨테이너는 2027년에 끝"이라고 썼다. 전날 브리핑 4번의 "Vercel 배포 7배·go-live 1.66초"와도 이어진다([전날 브리핑](../2026-12-26/X.md)).
- **행간:** "기적 양산"은 이미 보편화됐고 차별화는 '사인오프'에서 난다는 말이다. 라우흐가 나열한 항목—공급망, 릴리스 수명주기, 포스트양자 암호 전환, 불변식 명시·증명—은 모두 생성형 AI가 잘하지 못하는, 사람·조직의 책임이 필요한 일이다. "mini-pandora box"라는 표현은 새 코드·새 의존성 하나하나가 보안·정확성 부채를 동반한다는 뜻이다.
- **업계 영향:** '생성 비용은 0에 수렴, 검증·유지보수 비용은 남는다'는 명제는 이제 실증으로 받쳐진다. arXiv(2612.25697, 12-16)([arXiv](https://arxiv.org/abs/2612.25697))는 에이전트가 작성한 보안 수정 PR 74개·리뷰 우려 120건을 분석해, "고쳤다"는 응답 22건 중 병합된 코드가 뒷받침한 것은 11건, 응답 없이 적용된 변경 33건 중 4건뿐이었고, 우려 7건에서는 오히려 작동하던 코드가 깨진 것으로 나타났다고 보고했다. arXiv(2607.12428, 07-19)([arXiv](https://arxiv.org/abs/2607.12428))는 에이전트 PR 4,022개 중 38.9%에 보안 냄새가 있었고, 공급망 무결성 문제가 검출된 보안 냄새의 82.3%, 하드코딩 자격증명이 치명적 보안 냄새의 99.6%였으며, 사람 리뷰·자동 리뷰가 통합 전에 자격증명의 81.1%를 놓쳤다고 보고했다. Sonar의 2026 개발자 설문(1,149명)은 "AI 코드의 기능적 정확성을 완전히 신뢰하지 않는다" 96%, "커밋 전 항상 확인한다" 48%, "AI 코드 리뷰가 동료 코드보다 더 많은 노력이 든다" 38%를 기록했다. 생성이 빨라질수록 정적 분석·리뷰·샌드박스·공급망 검증 시장이 커진다는 뜻이고, Vercel 같은 배포 플랫폼에는 유리한 구도다.
- **논조·다른 시각**의 연결: 바이브 코딩 옹호 쪽은 "AI가 리뷰·테스트도 자동화한다"고 반박하는데, 라우흐의 글은 그 자동화가 검증을 얼마나 줄이는지는 다루지 않는다.

### 논조·다른 시각
- **논조:** 실무자 조언 톤의 단정. "spectacularly large", "mini-pandora box", "alpha" 같은 표현으로 경고와 기회를 동시에 강조한다.
- **논조 점검:** 라우흐는 배포·샌드박스·보안 도구를 파는 Vercel CEO로, "사인오프가 진짜 가치"라는 주장은 자사 제품군과 이해가 맞는다. 글에는 측정 수치·표본·사례가 없다. 공급망·포스트양자 암호·불변식처럼 서로 다른 난이도의 주제를 한 문단에 묶어 과장하는 경향이 있다. "가장 사소한 CLI 프로그램도 보안 표면이 거대하다"는 말은 맞지만, 그 부담이 AI 이전과 비교해 얼마나 커졌는지는 말하지 않는다.
- **다른 시각:**
  - X @hornof: "'에이전트가 썼다'는 변명이 포스트모템에서 통하는 날을 아직 기다린다" ([X](https://x.com/hornof/status/2136928222063521831)). X @marchoeffl: "데모는 반나절이면 나온다. 누군가의 프로덕션 데이터에 내 이름을 건다는 건 훨씬 오래 걸린다" ([X](https://x.com/marchoeffl/status/2136930284776169681)). X @invariantly: "평생 유지보수 의무를 지게 되는 일은 지독히 싸게 벌어진다. 이미 폐기·레거시 소프트웨어 생산이 전례 없이 빨라졌다" ([X](https://x.com/invariantly/status/2136926895627477329)).
  - X @hadoukentino: "AI가 우리를 양 끝(bookends)으로 옮겼다. 왼쪽은 올바른 것을 만드는 일, 오른쪽은 고품질 코드를 보장하는 일이고 가운데 코딩은 대부분 자동화됐다" ([X](https://x.com/hadoukentino/status/2136926179894411770)). X @cristicrtu: "프롬프트를 만지지 말고, 에이전트 PR마다 깨뜨릴 수 없는 것을 먼저 나열하게 하고 병합 전에 두 번째 LLM이 깨뜨려 보게 하라"—검증 자체도 AI로 자동화하자는 반대 방향의 접근이다 ([X](https://x.com/cristicrtu/status/2136928704823427533)). X @ilijachrchev: "'mini pandora box'는 npm install을 부르는 아주 멋진 이름" ([X](https://x.com/ilijachrchev/status/2136926505976418506)).
  - AITOP(12-26): 이 글은 "생성은 싸지고 검증·보안·장기 유지보수가 병목이자 실제 경쟁력"이라는 통념을 뒤집는 담론이라고 정리했다 ([AITOP](https://aitop.news/item/79831)). Sonar 설문은 정적 분석 도구 업체가 실시한 설문이라 이해관계를 감안할 필요가 있다 ([Sonar 설문 PDF](https://www.sonarsource.com/state-of-code-developer-survey-report.pdf)).
  - 예상 쟁점: '사인오프'의 기준과 책임 주체(리뷰어·배포자·플랫폼), AI 리뷰·테스트 자동화의 신뢰도, 공급망 보안(SBOM)과 포스트양자 전환 일정, 유지보수·폐기 비용의 측정.

---

## 4. 폴 그레이엄 — "7년 전엔 장난감, 이제는 모두가 두려워하는 것"…GPT-3 인용에 '지적 채찍질'

- **게시글:** https://x.com/paulg/status/2136930351675002902 (인용 원글 2020-07-19: https://x.com/paulg/status/1284733103391612928 · 후속: https://x.com/paulg/status/2136931123221372934 · 답글: https://x.com/paulg/status/2136931800538845413)
- **날짜:** 2026-12-26 21:01 (UTC) / 2026-12-27 06:01 (KST). 후속 21:04 (UTC) / 06:04 (KST), 답글 21:06 (UTC) / 06:06 (KST). 원글 2020-07-19 06:13 (UTC) / 15:13 (KST)

### 인용
> "This one aged well. (Incidentally, by hackers I mean programmers, not people who break into things.)"
> (인용한 2020년 글) "Hackers are fascinated by GPT-3. To everyone else it seems a toy. Pattern seem familiar to anyone?"
> "How strange that this thing everyone is now afraid of seemed a toy less than 7 years ago. That is rapid change. It's not surprising we're all feeling a bit of intellectual whiplash."
> (답글) "I can't think of an example. Their reaction is a good predictor of importance."
> — "이 글은 잘 늙었다. (참고로 내가 말하는 해커는 침입자들이 아니라 프로그래머들이다.)" "해커들은 GPT-3에 열광한다. 다른 모든 이에게는 장난감처럼 보인다. 이 패턴이 익숙한 사람 있나?" "모두가 지금 두려워하는 이것이 7년도 안 돼 장난감처럼 보였다니 이상한 일이다. 변화가 빠르다. 우리 모두가 일종의 지적 채찍질(intellectual whiplash)을 느끼는 건 놀랄 일도 아니다." "떠오르는 예가 없다. 그들의 반응은 중요도의 좋은 예측 변수다."

### 해석
- **배경:** 2020년 7월 19일은 GPT-3 API 출시(2020년 6월) 직후였다. 당시 샘 알트만은 "GPT-3 과대포장이 너무 심하다. 인상적이지만 심각한 약점이 있고 어이없는 실수도 한다"고 했고([Techmeme 2020-07-18](https://www.techmeme.com/200718/p11)), 일반인에게 GPT-3는 장난감처럼 보였다. 6년 반 뒤인 2026년 12월, 알트만은 "모델이 중요한 부분에서 이미 사람보다 똑똑하다"며 연방 AI 기구와 '인간 대비 지능 상한'을 제안했고([X 12-23](https://x.com/sama/status/2135841878721589325), [12-24 브리핑 1번](../2026-12-24/X.md)), 르쿤은 "AI 종말 예언자들은 종교"라고 맞섰다. 그레이엄은 2020년의 자기 글을 다시 꺼내 "예측이 맞았다"고 말한 것이다.
- **행간:** 그가 2020년에 말한 '패턴'은 새 기술의 초기 신호—**해커(프로그래머)들의 열광이 일반인의 '장난감' 인식보다 기술의 중요도를 먼저 가리킨다**—는 관찰이다. "hackers = programmers"라고 괄호로 못 박아, 침입자라는 뜻으로 받아들여질 여지를 지운 것도 눈에 띈다. 답글에서는 "해커들이 똑같이 열광했지만 결국 장난감으로 남은 예"를 묻는 질문에 "떠오르지 않는다, 그들의 반응은 중요도의 좋은 예측 변수"라고 답했다. "지금 모두가 두려워하는 것"이라는 표현은 연방 규제·안전 논쟁, 일자리 불안, AI 종말 담론이 한꺼번에 커진 2026년 말의 분위기를 가리킨다.
- **업계 영향:** 이 대비는 AI 거버넌스 논쟁의 배경을 한 줄로 압축한다. 7년 전 장난감이 이제 규제·안전·노동시장 논쟁의 중심에 있으니, "너무 빠르다"는 쪽과 "아직 과대포장"이라는 쪽 모두 이 문장을 인용할 수 있다. 한편 "해커들이 열광하는 것"을 다시 신호로 본다면, 지금 프로그래머들이 열광하는 대상—오픈 웨이트 모델·에이전트 하네스·로보틱스 등—이 다음 화두라는 추론이 가능하다.
- **논조·다른 시각**으로 보면, "패턴"이 맞는 방향으로만 채점된다는 반론이 핵심이다.

### 논조·다른 시각
- **논조:** 회고적·아이러니한 감탄. "How strange…", "intellectual whiplash"처럼 절제된 표현으로 충격을 전한다.
- **논조 점검:** '잘 늙었다'는 자기 인용은 생존자 편향 위험이 있다. "해커들이 열광했지만 장난감으로 남은 예가 없다"는 검증된 주장이 아니라 본인이 떠올리지 못한다는 말이다. "모두가 두려워한다"는 규정은 과장에 가깝다—르쿤처럼 LLM 경로에 회의적이면서도 낙관적인 진영이 있고, 알트만은 '안전을 위한 속도 조절'을 말한다. "7년"은 실제로는 6년 5개월여다.
- **다른 시각:**
  - X @byadhddev: "패턴은 적중한 것만 채점된다. 해커들은 VR 헤드셋과 크립토에도 똑같이 열광했고 대부분은 다른 이들에게 장난감으로 남았다… '해커들이 좋아한다'는 지켜볼 필터이지 예측이 아니다" ([X](https://x.com/byadhddev/status/2136938081190350942)).
  - X @mbyio: 티엘의 "기업 가치의 상당 부분은 10~15년 뒤에 있다"는 관찰과 연결해, 프로그래머는 즉각적 유용성보다 잠재적 유용성을 먼저 본다고 해석했다 ([X](https://x.com/mbyio/status/2136931706032582861)). X @krismicinski: "당신이 우리 대부분보다 잘 맞혔다… 내 흥분은 o3 무렵에야 시작됐다" ([X](https://x.com/krismicinski/status/2136933280431604189)).
  - Techmeme(2020-07-18): GPT-3 직후 샘 알트만의 "과대포장" 발언과 그레이엄의 원글을 함께 보여 주는 당시 기록 ([Techmeme](https://www.techmeme.com/200718/p11)).
  - 예상 쟁점: '해커 반응' 휴리스틱의 반례, 지금 해커들이 열광하는 차세대 대상, "모두가 두려워한다"는 전제의 타당성.

---

## 5. 빌 애크먼 — MIT 총장 2017년 논문 "수치 4개 빼고 유의성"…"MIT가 면밀히 조사해야"

- **게시글:** https://x.com/BillAckman/status/2136943163298418938 (원글: https://x.com/mathluvr3000/status/2136879835129520233 · 논문: https://doi.org/10.1038/onc.2016.336 · PMC 전문: https://pmc.ncbi.nlm.nih.gov/articles/PMC5447866/)
- **날짜:** 애크먼 2026-12-26 21:52 (UTC) / 2026-12-27 06:52 (KST). 원글 17:40 (UTC) / 2026-12-27 02:40 (KST)

### 인용
> "@MIT this should be carefully investigated."
> (원글) "I believe that I've found potential fraud in a 2017 cancer research paper that was senior authored by the current president of MIT and published in Nature (doi: 10.1038/onc.2016.336.)
>
> The authors (I think Kornbluth herself, cf. Author Contributions) seem to have quietly removed four measurements, none of which were strictly outliers, from the plot labelled e (count: 16 rather than 20 measurements for 20 patients) so as to make their result statistically significant (p=~0.0542 to p=0.0190.)
>
> We can infer this by using the pixel heights from e to calculate a p-value (to ensure that it wasn't just a plotting error), which matches the p-value given by the authors.
>
> Moreover, my 6.3 Astra reproduced the entire study using public cancer data and found not only that it fails to replicate, but that the relationship proposed by the authors (between UBR5 abundance in tumors and resistance to a chemotherapy drug called cisplatin) probably runs in the opposite direction."
> — "@MIT, 이건 면밀히 조사해야 한다." "MIT 현 총장이 교신저자로 참여해 네이처에 실린 2017년 암 연구 논문에서 잠재적 사기(fraud)를 발견했다고 생각한다(doi: 10.1038/onc.2016.336). 저자들(저자 기여 표기를 보면 코른블루스 총장 본인일 것 같다)이 e로 표시된 플롯에서 20명 환자의 측정값 20개 대신 16개만 남겨—엄밀한 이상치도 아닌 4개를 몰래 뺀 것으로 보인다—결과를 통계적으로 유의하게(p=~0.0542 → p=0.0190) 만들려 했다. e의 픽셀 높이로 p값을 계산해 보면 저자들이 제시한 p값과 맞아떨어져, 단순 작도 오류가 아님을 추론할 수 있다. 또한 내 '6.3 Astra'로 공개 암 데이터를 이용해 연구 전체를 재현해 봤더니 재현에 실패했을 뿐 아니라, 저자들이 제안한 관계(종양의 UBR5 양과 시스플라틴이라는 항암제 내성의 관계)는 오히려 반대 방향일 가능성이 높다."

### 해석
- **배경:** 원글 작성자는 익명 계정 @mathluvr3000(표시 이름 shannon)으로, 12-27 02:40 KST에 이 의혹을 올려 3,781 좋아요·15만 조회를 기록했다. 논문은 Matsuura K, Huang N-J, Cocce K, Zhang L, Kornbluth S의 "Downregulation of the proapoptotic protein MOAP-1 by the UBR5 ubiquitin ligase and its role in ovarian cancer resistance to cisplatin", *Oncogene* 36(12):1698–1706(2017년 3월 호, 2016년 10월 10일 온라인), DOI 10.1038/onc.2016.336다. 교신저자 샐리 코른블루스는 듀크대 약리·암생물학과 출신의 세포생물학자로 2023년부터 MIT 총장이다. 원글은 "Nature"라고 썼지만 실제 학술지는 네이처 포트폴리오(Springer Nature)의 *Oncogene*이다. 논문 캡션에 따르면 그림 5d는 치료 전 고등급 장액성 난소암 환자 조직 추출물(시스플라틴 반응 11명 + 내성 9명 = 20명)의 면역블롯이고, 5e는 그 밴드 세기를 ImageJ로 정량해 CBB로 정규화한 산점도(평균±표준편차, 비대응 양측 t-검정)다. 논문 본문은 "UBR5가 시스플라틴 내성 환자 종양에서 유의하게 높았다(그림 5d, e)"고 적었다. 원글의 의혹은 ① 5e에 20개가 아니라 16개만 그려졌고 ② 이상치가 아닌 4개를 빼 p값이 0.05 위에서 아래로 바뀌었다는 것이며 ③ "6.3 Astra"라는 AI 모델로 공개 데이터를 재분석해 보니 재현도 안 되고 방향도 반대라는 것이다.
- **본지 확인:** PMC에 공개된 그림 5e 이미지를 확대해 점 개수를 세어 보면, UBR5 패널은 반응군 약 9개·내성군 약 7개로 합계 16개 안팎으로 보여 캡션의 11+9=20명과 맞지 않는다(원글의 '16개' 주장과 부합). 다만 낮은 해상도·점 겹침 때문에 정확한 수와 누락 경위는 원시 데이터로 확인해야 한다. 수집 시점(12-27 07시대 KST)까지 MIT·코른블루스 총장·*Oncogene*의 반응이나 정정·표현우려·철회 공지는 확인되지 않았다. 원글의 "저자 기여 표기를 보면 코른블루스 본인일 것"이라는 추정은 논문의 공개 기여 표기(KM·N-JH가 실험 대부분을 수행하고 KC가 환자 샘플 실험을 도왔으며, KM·N-JH·LZ·SK가 설계·분석, KM·N-JH·KC·SK가 원고 작성)와는 잘 맞지 않는다—기여 표기만으로 해당 패널을 총장이 직접 만들었다고 할 근거는 약하다. '6.3 Astra'가 어느 회사의 모델인지도 원문에 밝히지 않았다.
- **왜 애크먼인가:** 애크먼은 MIT 총장과 공개 앙금이 있다. 2024년 1월 아내(전 MIT 교수)의 표절 보도가 나오자 "MIT 전체 교수진·코른블루스 총장·이사회의 표절을 전수조사하겠다"고 선언했고([Fortune 2024-01-06](https://fortune.com/2024/01/06/bill-ackman-plagiarism-checks-on-mit-president/)), 2026-12-15에도 사바티니 전 MIT 교수 탄원서 관련 글에 "Spot on about @DMSabatini and @MIT"라고 리트윗했다([X](https://x.com/BillAckman/status/2132986920913486132)). MIT는 11-20 총장·이사회 명의로 사바티니 테뉴어 철회 재검토를 거부하는 편지를 냈고([MIT](https://orgchart.mit.edu/letters/response-faculty-letters)), 12-17에는 사바티니 연구실의 2018년 *Science* 논문이 MIT·Whitehead의 3년 조사 끝에 철회됐다([Retraction Watch](https://retractionwatch.com/2026/12/17/science-retraction-gregory-wyant-david-sabatini-mit-whitehead-ribophagy/)). 2025년 8월에는 보스턴글로브가 듀크 시절 코른블루스의 포티(Potti) 사건 대응을 보도해 다시 논란이 됐다([Boston Globe](https://www.bostonglobe.com/2025/08/13/magazine/sally-kornbluth-duke-research-scandal/), [MIT 대응 보도](https://www.bostonglobe.com/2025/08/13/metro/mit-sally-kornblut-duke-response/)).
- **업계 영향:** 원글 작성자는 답글에서 "출판된 모든 암 연구를 프런티어 LLM으로 즉시 감사할 수 있고 비용은 1,000만 달러 미만"이라고 주장했다([X](https://x.com/mathluvr3000/status/2136903830151348601)). 프런티어 모델을 논문·이미지 감사자로 쓰는 흐름은 연구 진실성 검증 비용을 크게 낮추는 동시에, 공개 플랫폼발 의혹·명예훼손·무고 리스크를 키운다. 애크먼의 인용은 그 주장을 수백만 팔로워에게 확산시켰다는 점에서 파급력이 크다.

### 논조·다른 시각
- **논조:** 원글은 "잠재적 사기"라고 신중히 표현하면서도 단정적이고, 애크먼은 "@MIT" 한 줄로 기관 조사만 촉구했다. 댓글 다수는 "AI가 곧 과학계 전반의 사기를 폭로할 것"이라는 기대에 찬다.
- **논조 점검:** 미검증 의혹이다—논문 저자·MIT·학술지의 즉시 반응은 없다. 원글은 학술지명을 "Nature"라고 잘못 적었고(*Oncogene*), "총장이 직접 했다고 생각"하는 추정은 기여 표기와 어긋난다. 4개 제외의 고의성은 원본 데이터와 저자 소명으로만 판단할 수 있다. 애크먼은 과거 MIT 총장과 공개적 갈등이 있는 이해 당사자라, '조사 촉구'를 중립적 감시로만 읽기 어렵다. 공개 플랫폼에서 플롯 픽셀을 재어 유의성을 다시 계산하는 방식의 신뢰성도 논쟁 대상이다. 논문 자체도 같은 환자 샘플에서 MOAP-1 감소는 "통계적 유의성을 주장하기에 표본이 불충분하다"고 적었고, 2017년 *Translational Cancer Research* 논평은 환자 샘플에서 MOAP-1의 명확한 감소가 없었다고 짚었다([TCR 2017](https://tcr.amegroups.org/article/view/12075/html)).
- **다른 시각:**
  - X @ggjfck7: "작은 정정… 네이처가 아니라 온코진이다. 조사할 가치는 있지만 트위터 법정이 아니라 원시 데이터가 판정해야 한다. 학술지가 제출 시 원시 데이터를 요구해야 한다… 차트에서 픽셀을 재는 건 누구의 감사 절차도 아니다" ([X](https://x.com/ggjfck7/status/2136945316339282030)).
  - X @madscientist_SD: "제약산업 경력의 암 생물학자라면 그 그림이 통계 분석과 무관하게 생물학적으로 의미 있는 차이가 아니라고 결론냈을 것… 동료심사는 어디에 있었나" ([X](https://x.com/madscientist_SD/status/2136949281500361115)). X @dmanningimages: "MIT의 성명을 기다린다. 데이터를 지지한다면 들어 보자" ([X](https://x.com/dmanningimages/status/2136944283898855720)). X @SomeOfJess: "Bill, 조용히 해라" ([X](https://x.com/SomeOfJess/status/2136944040348164368)).
  - @propagandaiskng가 공유한 Grok 분석은 논문 그림·본문을 근거로 "20명(11+9)과 5d 면역블롯" 등 핵심 평가는 맞다고 봤다 ([X](https://x.com/propagandaiskng/status/2136946854701273343), [Grok 공유](https://grok.com/share/c2hhcmQtMw_06af0f71-6e7a-4744-a429-fbe97c4145b8)). 반면 댓글 다수는 "AI가 학계 사기 전반을 드러낼 것"이라며 기대를 나타냈다 ([X @Thompsonklay](https://x.com/Thompsonklay/status/2136943824018579780), [X @LiorRokach](https://x.com/LiorRokach/status/2136944631111958726)).
  - 예상 쟁점: MIT·*Oncogene*의 조사 착수 여부와 원시 데이터 공개, 4개 측정값 누락이 데이터 정리 기준인지 선택적 제외인지, '6.3 Astra' 재현의 재현 가능성, AI 기반 대규모 논문 감사의 증거 능력과 무고 리스크.
