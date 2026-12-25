# X 브리핑 — 2026-12-26 (토요일, KST 아침)

## 1. 일론 머스크 — 3.6T 루프드(k=2), 22만 GB300·130T 토큰으로 '약 20일'…BF16·NVLink 병목과 스타링크 학습망까지 공개

- **게시글:** https://x.com/elonmusk/status/2136508265571721228 (후속: https://x.com/elonmusk/status/2136549641315594365 · https://x.com/elonmusk/status/2136553813024854368 · https://x.com/elonmusk/status/2136565993875100110 · https://x.com/elonmusk/status/2136567402083074477 · https://x.com/elonmusk/status/2136569344268161506 · https://x.com/elonmusk/status/2136479778613903643)
- **날짜:** 2026-12-25 17:03 (UTC) / 2026-12-26 02:03 (KST). 관련 글은 같은 날 15:10~21:21 (UTC) / 12-26 00:10~06:21 (KST)

### 인용
> "To be clear, I mean it now takes SpaceX only ~20 days to train a 3.6T looped (k=2) model with a ~130T token horizon on 220k GB300s. The efficiency of our first principles C/C++ stack is paying off.
>
> With the clunky old JAX stack, which could not scale beyond ~45k GPUs and had many other issues, it would have taken over 6 months!"
> "Lot of room for improvement here. This is with the smallest unit being BF16. An optimally quantized run going down to NVFP4 where possible would be much faster, especially for improving NVLink and Ethernet throughput, which are major limiting factors (we have plenty of excess compute). There is also the practical grind of fixing/removing straggler GPUs, which becomes very hard with large runs. Special acknowledgement to the Starlink software team. Their expertise in optimizing large network communication between satellites was invaluable to solve flappy links and reduce packet overhead. This run would not be possible without using Starlink software for the training networking layer. Very big deal."
> "Our ladder experiments do not yet show confidence about our k>2 code yet. K>2 will be solved by the time this run finishes. Other improvements are in work too. We are also acquiring a massive number of new, unique training tokens."
> "~2.5e26"
> — "명확히 하자면, 이제 SpaceX는 3.6T 루프드(k=2) 모델을 약 130T 토큰 범위로 22만 개 GB300에서 약 20일이면 학습한다. 우리의 제1원리 C/C++ 스택 효율이 빛을 보는 것이다. 4만 5천 GPU를 넘지 못하고 다른 문제도 많던 낡고 투박한 JAX 스택이었다면 6개월이 넘게 걸렸을 것이다." "여기엔 개선 여지가 크다. 이번에는 가장 작은 단위가 BF16이다. 가능한 곳을 최적 양자화해 NVFP4까지 내리면 훨씬 빨라질 것이다. 특히 NVLink와 이더넷 처리량이 주요 병목인데 우리에겐 남는 컴퓨트가 많다. 큰 학습에서는 느린 straggler GPU를 고치거나 빼는 작업도 실질적인 골칫거리다. 스타링크 소프트웨어 팀에 특별히 감사한다. 위성 간 대규모 통신을 최적화한 경험이 불안정한 링크를 잡고 패킷 오버헤드를 줄이는 데 결정적이었다. 이번 학습은 스타링크 소프트웨어를 학습 네트워크 계층에 쓰지 않았다면 불가능했다. 매우 큰 일이다." "우리의 사다리 실험(ladder experiments)은 아직 k>2 코드에 대한 확신을 보여주지 못한다. 이번 학습이 끝날 때쯤 k>2는 해결될 것이다. 다른 개선도 진행 중이고, 우리는 새롭고 독특한 학습 토큰도 대량으로 확보하고 있다." "약 2.5e26." 머스크는 12월 25일 17시 3분(UTC), 전날 밝힌 '20일'의 전제를 설명하며 이 글을 썼고, 같은 날 15시 10분~21시 21분(UTC)에 관련 답글과 세부 수치, 병목, 다음 단계를 이어 붙였다.

### 해석
- **배경:** 전날(12월 24일) 저녁 머스크는 Grok 4.8을 1.8T 루프드로 바꾸고 3.6T 루프드 학습이 시작됐으며 완료까지 약 20일이라고 알렸다([전날 브리핑](../2026-12-25/X.md)). 25일 글은 그 '20일'의 전제 조건을 밝히는 글이었다. 모델은 3.6조 파라미터의 **루프드(looped model, 같은 레이어 블록을 토큰마다 여러 번 반복 통과시켜 추론 연산을 늘리는 신경망 구조)** 를 k=2로 두며, **약 130T(130조) 토큰 범위(token horizon)** 를 학습 데이터로 쓴다. 하드웨어는 **GB300(엔비디아 블랙웰 울트라(Blackwell Ultra) 세대 AI 가속기)** 22만 개다. 머스크는 이 학습을 'SpaceX'가 한다고 썼다. xAI는 2026년 2월 2일 SpaceX에 인수됐고, AI 부문은 'SpaceXSI(SpaceX Super Intelligence)'로 불린다([CNBC 2-2](https://www.cnbc.com/2026/02/02/elon-musk-spacex-xai-ipo.html), [S-1/A](https://www.stocktitan.net/sec-filings/SPCX/s-1-a-space-exploration-technologies-corp-amends-ipo-registration-sta-2116ed6e34b8.html)).
- **행간:** 숫자의 대부분은 검증 수단이 없는 본인 발표다. 머스크가 준 것은 '약 20일', '약 130T', '220k', '~2.5e26'뿐이며, **FLOPs(부동소수점 연산, 계산량)** 2.5e26은 다른 사용자가 추정한 값에 '~2.5e26'이라 답장한 것이다. 논문·모델 카드·학습 로그·단계별 처리량은 없다. 그가 밝힌 기술적 세부는 방향을 알려주지만 그 자체로 독립 검증은 아니다. **BF16(bfloat16, 16비트 부동소수점 형식)** 을 최소 단위로 썼고, **NVFP4(엔비디아의 4비트 부동소수점 형식)** 로의 양자화 여지가 크다고 했다. 병목은 컴퓨트가 아니라 **NVLink(엔비디아 GPU 간 고속 연결)** 와 이더넷 처리량이며 "남는 컴퓨트가 많다"고 썼다. **straggler GPU(대규모 학습에서 유독 느려 전체 동기화를 끌어내리는 GPU)** 제거도 대규모 학습의 실제 작업이지만 고치거나 빼기가 매우 어렵다고 했다. 스타링크 소프트웨어 팀이 위성 간 통신에서 불안정한 링크를 다루고 패킷 오버헤드를 줄인 경험이 학습 네트워크 계층에 쓰였다는 부분은 이날 글에서 가장 구체적인 '비밀 무기' 공개다. 랙 전력은 평균이 최대전력(MaxP)의 50%를 웃돌고 순간 최대 90%까지 간다고 했고, 본인 컴퓨터에서 전력 변동과 손실 곡선을 실시간으로 본다고 했다. 다음 단계로 **사다리 실험(ladder experiments)** 은 아직 **k>2(레이어를 두 번 넘게 반복하는 설정)** 코드에 확신을 주지 못했지만 이번 학습이 끝날 즈음 해결될 것이라 했고, 새롭고 독특한 학습 토큰을 대량 확보 중이라고 덧붙였다. 추론 쪽에서 루핑은 비용이 들지만 k를 1, 2 등으로 바꿔 노력 수준(effort level)을 쉽게 나눌 수 있다고도 했다.
- **업계 영향:** 주장이 사실이라면 6개월 걸릴 학습을 3주로 줄여 '반복 주기'를 앞당긴다는 뜻이다. 머스크는 "동일 지능(iso-intelligence)에서는 달력 효율(calendar efficiency)만이 중요하고 그것이 반복 주기를 정한다. 다른 건 신경 쓸 필요가 없다"고 썼다. 경쟁력의 축을 파라미터·컴퓨트에서 소프트웨어 스택과 네트워크 효율로 옮기려는 주장이며, NVLink·이더넷을 병목으로 지목한 점은 네트워킹 공급망(스위치·광·이더넷)에도 직접적인 시사점이다. Grok 4.8 베타는 '크리스마스 직후', 3.6T 학습 완료는 12월 24일 시작 기준 약 20일 뒤인 2027년 1월 13일 전후로 추정된다.

### 논조·다른 시각
- **논조:** 단정적인 진행 보고와 기술 해설. "plenty of excess compute", "Very big deal", "Pointless to care about anything else"처럼 자신감이 앞선다.
- **논조 점검:** 전부 본인·회사 미검증 수치다. '20일'은 완료된 결과가 아니라 12월 24일 시작 기준 추정치이고, '3.6T', 'k=2', '130T 토큰 범위'의 정의도 밝히지 않았다. 'JAX가 4.5만 GPU를 넘지 못했다'는 측정된 실행이 아니라 그의 주장이며, 특정 소프트웨어의 보편적 상한을 뜻하지 않는다. '2.5e26'은 반올림된 답장 값이고, 'CE'가 무엇을 뜻하는지(교차엔트로피 손실 등) 풀어 쓰지 않았다. '학습이 돌아가는 중'이라는 보고가 성능·벤치마크·출시를 뜻하지는 않는다.
- **다른 시각:**
  - Teslanorth(12-25): 같은 칩 기준 4만 5천→22만 개(4.9배)만으로는 6개월이 '최소 5주를 조금 넘는' 수준으로 줄 뿐이므로 나머지 단축은 소프트웨어에서 나와야 한다. 20일은 추정치이며 현재로선 머스크 말뿐이라고 짚었다 ([Teslanorth](https://teslanorth.com/2026/12/25/musk-spacex-grok-3-6t-training-20-days/)).
  - Digg(12-25): 독립 검증도 학습 로그도 하드웨어 목록도 벤치마크도 없다. 게시글은 '3.6T', 'looped (k=2)', '약 130T'가 어떻게 계산되는지 밝히지 않으며, 'JAX 상한 4.5만 GPU'는 측정된 6개월 학습이 아니라 그 추정이라는 점도 구분했다 ([Digg](https://digg.com/tech/wizmcuwo)).
  - FourWeekMBA(12-25): 130T를 20일로 나누면 하루 6.5T 토큰, 22만 칩이 20일 내내 돌았다고 가정하면 칩당 초당 약 342토큰이다. 12월 24일 시작이라면 완료는 2027년 1월 13일 전후로 계산되며, 머스크는 공개한 수치 가운데 '20일'과 '130T'에는 '~'를 붙였지만 '220k'에는 붙이지 않았다 ([FourWeekMBA](https://fourweekmba.com/ai-musk-says-3-6t-grok-trains-in-20-days-on-220k-gb300s/)).
  - X @abuthinks: "k>2에서 주된 문제는 학습 불안정, 추론 지연, 추가 루프의 수익 감소 중 무엇인가"라고 물었다 ([X](https://x.com/abuthinks/status/2136570673502040192)). X @bnjimng45315188: "학습 주장이지 출시나 벤치마크가 아니다" ([X](https://x.com/bnjimng45315188/status/2136575824887423176)).
  - X @caproninsights: 6개월→20일 약 9배 단축 가운데 약 4.9배는 GPU 수(4.5만→22만), 나머지 약 1.8배는 GPU당 효율에서 나온 셈이라며 NVLink·이더넷이 병목이라는 말과 연결했다 ([X](https://x.com/caproninsights/status/2136577939705577830)). X @naumowf: 2.5e26이면 GPU당 초당 평균 658 TFLOP/s로, GB300의 BF16 밀집 2.5 PFLOPS 대비 **MFU(Model FLOPs Utilization, 이론 성능 대비 모델 연산 활용률)** 약 26.3%라는 계산을 내놨다 ([X](https://x.com/naumowf/status/2136575176963932205)).
  - 그록(@grok) 공식 계정은 별도로 "유통되는 차트는 측정 결과가 아닌 추측성 투영이며, Grok 4.8은 아직 RL 중"이라고 선을 그었다 ([X](https://x.com/grok/status/2136586258860191829)).
  - 예상 쟁점: 1월 중순 완료 여부와 Grok 4.8 베타 벤치마크, k>2·NVFP4 적용 시점, 'JAX 4.5만 GPU 상한'의 실제 근거, 3.6T 모델의 공개 여부·역할.

---

## 2. 얀 르쿤 — "JEPA는 정보량 최대화와 예측 오차 최소화의 줄다리기… 정보량엔 객관적 척도가 없다"

- **게시글:** https://x.com/ylecun/status/2136464897282035908 (자기 리트윗: https://x.com/ylecun/status/2136464914592010572 · Sora 비판: https://x.com/ylecun/status/2136449013754863647 · AI 소멸 확률 답글: https://x.com/ylecun/status/2136462455739908334 · 인터뷰 인용 RT: https://x.com/ylecun/status/2136479579338399895 · NGO 자금 RT: https://x.com/ylecun/status/2136465050005020702)
- **날짜:** 2026-12-25 14:11 (UTC) / 23:11 (KST). Sora 글 13:08 (UTC) / 22:08 (KST), AI 소멸 확률 답글 14:01 (UTC) / 23:01 (KST), 인터뷰 인용 RT 15:10 (UTC) / 12-26 00:10 (KST)

### 인용
> "The whole point of JEPA is to find a trade-off between preserving as much information as possible about the observations in the representation while only preserving the part that is predictable. If a part of the information in the input is unpredictable, it cannot be useful.
>
> This is why JEPA has two objective functions working against each other: minimizing the prediction error at the representation level and maximizing the information content of the representation.
>
> The issue is that there is no objective measure of information content from a finite number of samples. More precisely, there is no lower bound on that information content (which is what we would need to maximize it).
>
> So we are reduced to engineering good proxies for information content, all of which require to make some assumption about the underlying distribution and the dependencies between variables in the representation. It's an engineering design problem for which there is no perfect solution. The same way designing a deep learning architecture or an airplane configuration is a design problem for which there is no perfect solution."
> "Video generation != world model. Sora totally sucked at capturing physics. Sora was cancelled and the group was disbanded. It was briefly revived as a robotics group, but that was also disbanded. I feel sorry for Aditya Ramesh who was leading both projects (he studied with me at NYU)."
> "In our quantum world, nothing has zero probability. But let's say the possibility of human-extinction-by-AI before the next winter solstice is considerably less than, say, a nuclear holocaust. More importantly, AI is not a natural phenomenon we have no influence on. We have agency. It's stupendously difficult to keep a frontier AI system running and hence stupendously easy to shut it down."
> RT @kerrylegit: "Yann LeCun: AI doom is overrated, the real danger is centralized control over our information" … "Human misuse, yeah, that's a problem. I'm not overly worried about it. Some of my friends are, but I think it's just yet another risk, not a particularly existential one."
> RT @rohanpaul_ai: "AI safety NGOs are funded by the AI companies themselves. - Arthur Mensch, CEO of Mistral AI"
> — "JEPA의 핵심은 표현(representation)에 관측 정보를 최대한 많이 담으되, 예측 가능한 부분만 남기는 절충점을 찾는 것이다. 입력 정보 가운데 예측할 수 없는 부분은 쓸모가 없다. 그래서 JEPA에는 표현 수준의 예측 오차 최소화와 표현의 정보량 최대화라는, 서로 맞서는 두 목적 함수가 있다. 문제는 유한한 표본으로는 정보량을 재는 객관적 척도가 없다는 점이다. 더 정확히는 정보량에 하한이 없는데, 최대화하려면 하한이 필요하다. 결국 우리는 분포와 변수 간 의존성에 대한 가정을 해야 하는 '좋은 프록시(대리 지표)'를 설계하는 수밖에 없고, 이는 완벽한 해법이 없는 설계 문제다. 딥러닝 구조나 비행기 형상을 설계하는 것처럼 말이다." "영상 생성은 세계 모델이 아니다. Sora는 물리를 전혀 담지 못했다. Sora는 취소됐고 그 조직은 해체됐다. 잠시 로보틱스 조직으로 다시 살아났지만 그것도 해체됐다. 두 프로젝트를 이끈 아디티야 라메시(내가 NYU에서 가르친 학생)가 안타깝다." "우리 양자 세계에서 확률 0인 일은 없다. 다만 '다음 동지(2027년 12월) 전에 AI가 인류를 멸종시킬 가능성'은 핵전쟁보다는 상당히 낮다고 하자. 더 중요한 것은 AI가 우리가 영향을 미칠 수 없는 자연현상이 아니라는 점이다. 우리에게는 주체성이 있다. 최전선 AI 시스템을 계속 돌리는 일은 지독히 어렵고, 따라서 끄는 일은 지독히 쉽다." 르쿤은 12월 25일 14시 11분(UTC) 앞서 @TaNGSoFT에게 답했던 글을 다시 퍼뜨렸다. 같은 날 @kerrylegit의 인터뷰 인용 글과 @rohanpaul_ai의 미스트랄 AI CEO 아르튀르 멘슈 발언 글을 리트윗했다.

### 해석
- **배경:** 르쿤은 메타를 떠나 2026년 3월 AMI Labs(Advanced Machine Intelligence)를 세워 10억 3,000만 달러 시드 투자를 받았고(투자 전 가치 35억 달러), **JEPA(Joint Embedding Predictive Architecture, 픽셀 대신 잠재 공간에서 상태를 예측하는 세계 모델 구조)** 를 기반으로 한 월드 모델을 미는 진영의 대표다([TechCrunch 3-9](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)). 2026년 JEPA 연구는 폭발해 Turing Post 집계로 약 440편 가운데 370편이 2026년에 나왔고 LeJEPA·V-JEPA 2.1 등 변형이 쏟아졌다([Turing Post 12-16](https://www.turingpost.com/p/jepa-world-models-2026)). 이 글은 JEPA의 가장 아픈 지점을 본인이 직접 정리한 기술 해설이다.
- **행간:** '두 목적 함수가 맞서고, 정보량은 유한 표본에서 객관적으로 잴 수 없으며, 하한이 없어 최대화를 보장할 수 없고, 결국 분포 가정에 기댄 프록시를 설계하는 수밖에 없다'는 것은 JEPA 계열의 핵심 난제다. **표현 붕괴(representation collapse, 인코더가 입력을 구별하지 못하고 같은 표현만 내놓는 현상)** 를 막으려면 정보량을 높여야 하는데, 우리가 가진 추정량은 대개 상한이어서 "최대화하면 실제로 정보량이 오른다"는 보장이 없다는 문제다. 르쿤은 이를 "완벽한 해법이 없는 설계 문제"라고 수용했다. 같은 날 그는 Sora를 두고 "영상 생성 ≠ 세계 모델", "Sora는 물리를 전혀 담지 못했다"며 OpenAI가 Sora를 접고 로보틱스 조직도 정리한 일을 거론했다. 실제로 OpenAI는 Sora 앱을 4월 26일, API를 9월 24일 종료했고([OpenAI Help Center](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)), 로보틱스 팀은 11월 13일 연구조직으로 재편됐다([Fortune 11-13](https://fortune.com/2026/11/13/openai-disbands-robotics-team-as-its-general-models-start-running-robots/)). AI 안전 논쟁에서는 "AI 둠은 과대평가됐고 진짜 위험은 정보에 대한 중앙집중적 통제"라는 인터뷰 인용과 "AI 안전 NGO가 AI 기업의 돈을 받는다"는 미스트랄 CEO 발언을 리트윗하며 안전 담론을 압박했다.
- **업계 영향:** JEPA는 LLM과 다른 '월드 모델' 노선의 대표 주자다. 르쿤이 공개적으로 '정보량 프록시' 문제를 인정한 것은 이 노선이 이론적으로 아직 미완이라는 뜻이면서, 동시에 다음 격전지가 '어떤 대리 지표와 분포 가정을 쓰느냐'임을 드러낸다. 영상 생성 모델을 세계 모델로 보는 회사들(OpenAI Sora, 구글 영상 모델 등)과 JEPA 진영의 노선 차이가 계속 커질 수 있다. AMI Labs는 아직 제품이 없고 상용화까지 수년이 걸릴 수 있다고 밝혀 왔다.

### 논조·다른 시각
- **논조:** 기술적 솔직함과 공세적 확신이 뒤섞였다. "완벽한 해법은 없다"고 인정하면서도 AI 소멸 확률은 "핵전쟁보다 훨씬 낮다", "끄기는 지독히 쉽다"고 단언한다.
- **논조 점검:** 르쿤은 JEPA를 굽는 AMI Labs 의장이자 이해 당사자다. JEPA의 한계는 본인이 말한 그대로지만, 'AI 소멸 확률' 비교는 서로 다른 위험을 수치 없이 견주는 수사다. 'AI 둠은 과대평가'라는 문장은 인터뷰를 인용한 제3자 계정(@kerrylegit)의 글이고, 멘슈 발언도 노르웨이 중앙은행 투자운용(Norges Bank Investment Management) 인터뷰 영상을 옮긴 계정의 요약이지 자금 흐름 감사가 아니다. 'Sora 조직 해체'는 Sora 팀 해산(3월)과 로보틱스 팀 재편(11월)을 하나로 묶은 표현이고, OpenAI는 로보틱스 팀에 대해 "해체가 아니다"라고 반박했다.
- **다른 시각:**
  - arXiv 2612.26987(12-16): "Why JEPA and LeJEPA Can Fail at Every Global Optimum" — 모든 전역 최적점에서 쓸모없는 표현을 고르는 정상 과정(stationary process)을 구성해, 예측형 표현 학습의 수학적 불가능성 결과를 제시한다. 행동 조건 손실이 제어에 무용한 코드를 고르거나, 페널티가 배경만 전달하는 예시를 든다 ([arXiv](https://arxiv.org/abs/2612.26987)).
  - Novcog "The World-Model Bet"(12-16): AMI Labs가 10억 달러를 모은 지 1년 가까이 됐지만 2026년 12월 18일 기준 제품·모델 공개가 없고, 투자자들이 정리가 아니라 연구 프로그램에 돈을 넣은 상태라고 짚었다 ([Novcog](https://jepa.novcog.us.com/the-money)).
  - Fortune(11-13) / Humanoids Daily(11-20): OpenAI는 로보틱스 팀을 폐지한 게 아니라 연구·응용 조직으로 재배치했다고 반박했고, 사내 엔지니어는 "로보틱스는 살아 있고 15개 직무를 채용 중"이라고 밝혔다 ([Fortune](https://fortune.com/2026/11/13/openai-disbands-robotics-team-as-its-general-models-start-running-robots/), [Humanoids Daily](https://www.humanoidsdaily.com/news/openai-robotics-team-reorganized-gpt-6-astra)).
  - OpenAI Help Center(12-04): Sora 웹·앱은 2026년 4월 26일, Sora API는 9월 24일 종료됐다 ([OpenAI Help Center](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)).
  - AGI Hunt(12-19): 르쿤이 언론인 메디 하산과의 X 논쟁에서 전 최전선 연구소 직원들의 위험 경고(일부는 선서 증언)를 두고 "컬트에 현혹됐다"고 말했고, 진짜 위험은 소수 비밀스러운 기업이 지식 유통 매체를 장악하는 것이라 주장했다고 정리했다 ([AGI Hunt](https://agihunt.info/en/e/1a28e8c09099965bc9f48dd112d)). 하산은 "그렇게 확신하는 태도가 오히려 둠주의자만큼 컬트 같다"고 반박했다 ([X 아카이브](https://teapawt.org/ylecun/with_replies)).
  - 예상 쟁점: JEPA 정보량 프록시의 이론적 보완, AMI Labs 첫 제품·논문 시점, 영상 생성 모델과 월드 모델의 경계, '인류 소멸 확률' 발언의 정치적 파장.

---

## 3. 데미스 허사비스 — "구글 AI 스튜디오 빌드, 2월 중순부터 앱 5,000만 개" 리트윗…"1인 사용·버려진 앱은 몇 %인가"

- **게시글:** https://x.com/demishassabis/status/2136230489908547811 (원글: https://x.com/OfficialLoganK/status/2136213844511060276 · 반응: https://x.com/Grady_Booch/status/2136231446507626688)
- **날짜:** 허사비스 리트윗 2026-12-24 22:40 (UTC) / 2026-12-25 07:40 (KST). 원글 2026-12-24 21:34 (UTC) / 2026-12-25 06:34 (KST). 그레이디 부치 반응 22:44 (UTC) / 07:44 (KST)

### 인용
> "since mid feb of 2026, people all over the world have built more than 50,000,000 apps directly in @GoogleAIStudio Build!! wild, and this is just the start..." — Logan Kilpatrick, Google AI Studio
> (후속) "hopefully 500,000,000 next year : 0" / "nah, millions deployed per month, much more than todo apps : )" / "all of these are full stack apps, millions of them have databases, backend, and are deployed every month" / "this is the new focus, help people go deeper with their ideas, find first 100 users"
> (반응) "I celebrate the creativity of these builders. Just curious, Logan, what percentage of those 50 million apps have exactly one user; what percentage of those have already been discarded, never to be used again?" — Grady Booch
> — "2026년 2월 중순 이후 전 세계 사람들이 @GoogleAIStudio Build에서 직접 5,000만 개가 넘는 앱을 만들었다!! 대단한 일이고 이건 시작에 불과하다…" "내년엔 5억이길 : 0" "아니, 매달 수백만 개가 배포되고 할 일(todo) 앱보다 훨씬 많다 : )" "이것들은 모두 풀스택 앱이고, 수백만 개가 데이터베이스와 백엔드를 갖고 매달 배포된다" "이제 초점은 사람들이 자기 아이디어를 더 깊이 밀고 나가 첫 사용자 100명을 찾도록 돕는 것이다". 그레이디 부치는 "빌더들의 창의력을 축하한다. 그저 궁금한데, 그 5,000만 개 앱 중 사용자가 정확히 한 명인 것은 몇 퍼센트이고, 이미 버려져 다시는 쓰지 않게 된 것은 몇 퍼센트인가"라고 물었다. 딥마인드 CEO 허사비스는 이 원글을 12월 25일 07시 40분(KST)에 리트윗했다.

### 해석
- **배경:** 구글 AI 스튜디오는 Gemini API를 시험해 보는 개발자 콘솔에서 'Build'라는 프롬프트 기반 풀스택 앱 제작 화면(AI 스튜디오 빌드, AI Studio Build)으로 영역을 넓혔다. 프로젝트 담당자 로건 킬패트릭(@OfficialLoganK)이 12월 24일 5,000만 앱이라는 숫자를 올렸고, 구글 딥마인드 CEO 허사비스가 리트윗하며 회사 안팎에 확산됐다. 12월 15일 구글은 개인 계정의 무료 배포 한도를 Cloud Run(구글 클라우드의 컨테이너 서버리스 실행 서비스) 기준 2개에서 10개로 늘리고 파이어스토어 데이터베이스 뷰어와 배포 앱 분석 기능을 추가했다([Google Developers Blog 12-15](https://developers.googleblog.com/en/publish-more-apps-google-ai-studio/)). 무료는 구글 클라우드 스타터 티어 자격 계정에 한정되고 앱당 인스턴스 1개·유휴 시 0으로 축소·ai.studio 서브도메인 같은 제한이 붙는다([AI Studio 문서](https://aistudio.google.com/docs/aistudio-deploying)).
- **행간:** 5,000만은 '만들어진 앱 누적 수'이지 사용자 수, 게시된 앱 수, 활성 앱 수가 아니다. 무엇을 '앱'으로 세는지, 중복·폐기는 어떻게 처리하는지도 밝히지 않았다. 후속 글에서 킬패트릭은 "매달 수백만 개 배포", "수백만 개가 DB·백엔드를 갖춘 풀스택"이라고 했지만 수치의 출처는 제시하지 않았고, 부치의 '1인 사용 앱·버려진 앱' 질문에는 직접 답하지 않았다. 대신 "첫 사용자 100명을 찾도록 돕는 것이 새 초점"이라고 방향을 돌렸다. 2월 중순부터 10개월여 만에 5,000만 개면 단순 평균으로 하루 16만 개 안팎이다.
- **업계 영향:** 프롬프트 하나로 앱을 만드는 '바이브 코딩'이 실험 단계를 넘어 대량 생성 단계에 들어섰다는 신호다. 구글이 Cloud Run·파이어스토어·인증을 묶어 배포·데이터·분석까지 제공하면 Vercel·Netlify·Supabase·Lovable·Bolt 같은 앱 빌더·호스팅 업체와 정면으로 겹친다. 동시에 경쟁의 축은 '생성'에서 '유지·배포·재방문'으로 옮겨가고 있다.

### 논조·다른 시각
- **논조:** 자축형 마일스톤 발표. "wild, and this is just the start..."에 딥마인드 CEO의 리트윗이 붙었다.
- **논조 점검:** 구글 측 자체 집계이고 집계 규칙이 없다. 5,000만 사용자나 5,000만 활성 앱으로 읽으면 안 된다. "수백만 개가 매달 배포", "풀스택"도 구글의 주장이며 독립 확인이 없다. 부치의 질문(1인 사용·폐기 앱 비율)은 답을 피했고, '첫 100명'을 강조한 것은 오히려 대부분 앱이 사용자 확보에서 멈춘다는 방증으로 읽힐 수 있다.
- **다른 시각:**
  - 그레이디 부치(소프트웨어 방법론·UML 개척자): 5,000만 앱 가운데 사용자가 한 명뿐인 비율, 이미 버려져 다시 쓰지 않는 비율을 질문했다 ([X](https://x.com/Grady_Booch/status/2136231446507626688)). Digg는 "게시글은 앱의 정의도 집계 방식도 밝히지 않으며, 게시되었거나 계속 쓰이는 앱의 수치도 없다"며 "5,000만 사용자·5,000만 활성 앱으로 읽어서는 안 된다"고 짚었다 ([Digg 12-25](https://digg.com/tech/zcqlatn8), [Digg 12-24](https://digg.com/ai/k1h1pq88)).
  - X @surlymochan: "아무도 올리지 않는 숫자는 둘째 사용자, 둘째 주, API가 바뀌었을 때 유지보수해 줄 사람이 있는 앱이 얼마나 되느냐"라며 "생성은 싸졌지만 유지는 여전히 엔지니어링 가격"이라고 꼬집었다 ([X](https://x.com/surlymochan/status/2136236380816592901)).
  - Google Developers Blog(12-15): 무료 배포는 자격이 있는 스타터 티어 계정에 한정되고 10개까지이며, 인스턴스 1개·축소 조건 같은 제한이 있다. 5,000만 중 실제 공개 배포는 이보다 훨씬 적을 수 있다 ([Google Developers Blog](https://developers.googleblog.com/en/publish-more-apps-google-ai-studio/), [AI Studio 문서](https://aistudio.google.com/docs/aistudio-deploying)).
  - 예상 쟁점: 활성 앱·재방문 통계 공개 여부, API 변경 후 유지보수 부담, 무료 한도·유료 전환율, 어뷰징·쿼터.

---

## 4. 기예르모 라우흐 — "이번 주 배포 7배, 빌드 후 '라이브' 중앙값 4.24→1.66초"…네이티브 Go 전환 효과

- **게시글:** https://x.com/rauchg/status/2136240031555858900 (전날 댓글: https://x.com/rauchg/status/2136229310390514010)
- **날짜:** 2026-12-24 23:18 (UTC) / 2026-12-25 08:18 (KST). 컨테이너 댓글 22:35 (UTC) / 07:35 (KST)

### 인용
> "This week we processed 7x the number of deployments as the same week last year. And that was fresh off Opus 4.5!
>
> One of the metrics we (and I in particular) obsess about is how much it takes to 'go live' after the build completes. The numbers went:
>
> ‣ Median: 4.24s → 1.66s (−61%)
> ‣ Average: 7.27s → 2.68s (−63%)
> ‣ p95: 20.37s → 6.45s (−68%)
> ‣ p99: 42.47s → 13.80s (−68%)
>
> Growing this much, this fast usually comes with availability and performance degradation. Vercel experienced the opposite, thanks to @javivelasco and team's relentless infrastructure optimization work.
>
> Some of these wins are attributed to our ongoing migration to a native stack (@golang in this case). 2027 will be marked by the world embracing native optimization, and we have a lot more up our sleeves!"
> (22:35 UTC 댓글) "How's in-VPC better? Hack the VPC? It's been known container-based solutions were NGMI for a very long time. The only real solution is microVM boundary. v8 isolates and containers are DOA in 2027"
> — "이번 주 우리는 작년 같은 주의 7배에 달하는 배포를 처리했다. 그것도 Opus 4.5 출시 직후였던 작년 같은 주 대비다. 우리가 (특히 내가) 집착하는 지표 가운데 하나는 빌드가 끝난 뒤 '서비스에 올라가기까지(go-live)' 얼마나 걸리느냐다. 숫자는 이렇게 됐다. 중앙값 4.24초→1.66초(−61%), 평균 7.27초→2.68초(−63%), p95 20.37초→6.45초(−68%), p99 42.47초→13.80초(−68%). 이렇게 빨리, 많이 자라면 보통 가용성과 성능이 나빠지는데 Vercel은 반대였다. @javivelasco와 팀의 끊임없는 인프라 최적화 덕분이다. 성과의 일부는 네이티브 스택(이번에는 @golang)으로 옮기는 작업 덕이다. 2027년은 세계가 네이티브 최적화를 받아들이는 해가 될 것이고 우리에게는 더 많은 카드가 있다." "VPC 안이 왜 더 낫나? VPC를 해킹하는 건가? 컨테이너 기반 해법은 오래전부터 답이 아니었다. 진짜 해법은 마이크로VM 경계뿐이다. V8 아이솔레이트와 컨테이너는 2027년에 끝난다." 라우흐는 12월 24일 23시 18분(UTC), 즉 25일 08시 18분(KST)에 이 수치를 올렸다.

### 해석
- **배경:** Vercel CEO 기예르모 라우흐가 공개한 자사 플랫폼 지표다. 비교 대상인 '작년 같은 주'는 Claude Opus 4.5 출시(2025년 11월) 직후로, AI 코딩 도구가 배포량을 본격적으로 늘리기 시작한 시점이다. 'go-live'는 빌드가 끝난 뒤 배포가 실제 서비스에 반영되기까지의 시간으로, 전체 배포 소요 시간에서 빌드 시간을 뺀 구간이다. p95·p99는 각각 상위 5%·1% 최악값의 경계다. 라우흐는 꼬리 지연까지 68% 줄었다는 점을 강조하며 인프라 팀과 Go 기반 네이티브 스택 전환을 공으로 돌렸다. 같은 날 앞선 댓글에서는 컨테이너와 V8 아이솔레이트(V8 isolate, 크롬 V8 자바스크립트 엔진의 격리 실행 단위)를 두고 "진짜 격리 경계는 마이크로VM(microVM, 작은 가상머신 단위의 격리 경계)뿐"이라고 주장했다.
- **행간:** 절대 배포 건수는 공개하지 않았다. 7배는 '크리스마스 주'끼리 비교한 값으로 계절성·프로모션·신규 가입자의 영향을 받을 수 있다. 라우흐 본인이 "성과의 일부는" 네이티브 Go 전환 덕이라고 했듯 인과는 부분적이다. 마이크로VM 주장은 특정 경쟁 기술을 겨냥한 댓글이고 벤치마크나 수치가 없다. "2027년은 네이티브 최적화의 해"라는 문장은 설계상 예측이고, 7배라는 배포량 증가가 AI 코딩 에이전트 덕이라는 점도 라우흐의 해석(Opus 4.5 언급)이다.
- **업계 영향:** 코딩 에이전트가 만든 배포 폭증이 플랫폼의 병목을 '빌드'에서 '롤아웃·검토·롤백'으로 옮기고 있다는 신호다. 호스팅 사업자들은 빌드 후 반영 속도와 보안 격리(컨테이너 vs 마이크로VM vs V8 아이솔레이트)를 경쟁 축으로 삼게 된다. 배포가 잦아질수록 배포당 비용이 아니라 '되돌리기 속도'와 관측 가능성이 중요해진다는 지적이 이어졌다.

### 논조·다른 시각
- **논조:** 수치 중심의 자신감 있는 홍보. "Vercel experienced the opposite", "we have a lot more up our sleeves".
- **논조 점검:** 자사 플랫폼 자체 보고이고 표본·절대치·측정 조건이 공개되지 않았다. go-live 시간은 빌드 시간을 제외하며, 7배는 작년 같은 주 대비다. Go 전환 기여는 "일부"로 한정됐다. 마이크로VM·V8 아이솔레이트에 대한 "DOA in 2027" 발언은 근거 없는 수사에 가깝다.
- **다른 시각:**
  - X @thesam: "7배 배포에 1.66초 go-live라면 병목은 이제 검토(review)와 롤백으로 옮겨갔다. 에이전트가 저렇게 자주 배포하면 되돌리기까지 걸리는 시간(time-to-revert)을 같은 차트에 올려야 한다" ([X](https://x.com/thesam/status/2136244142128652766)).
  - X @liberight: 작은 팀에 빠른 배포는 도움이 되지만, 제품을 라이브에 올리는 것은 첫 단계일 뿐이라고 짚었다 ([X](https://x.com/liberight/status/2136303564733735252)).
  - X @thedailysom: "코드 배포는 더 이상 린(lean) B2B 팀의 병목이 아니다. 진짜 격차는 무엇을 출시할지 정하고 무엇이 깨지는지 잡아내는 선임의 판단력"이라고 썼다 ([X](https://x.com/thedailysom/status/2136462352249663641)). X @ymgbuilds: "작년 같은 주 대비 7배 배포는 2026년 코딩 에이전트가 실제로 무엇을 했는지 보여주는 가장 분명한 실사용 통계"라고 평가했다 ([X](https://x.com/ymgbuilds/status/2136253500833267716)).
  - 예상 쟁점: 절대 배포량과 무료·유료 구성, 롤백·복구 지표, 다른 클라우드의 유사 지표, 마이크로VM 전환 비용 대비 효과.

---

## 5. 빌 애크먼 — 뉴욕시 '홈리스 산업' 누적 442억 달러 리트윗…"연 42.6억 달러·수용 8만 7천 명"

- **게시글:** https://x.com/BillAckman/status/2136280553246912827 (원글: https://x.com/RezaC1/status/2136273472665932165)
- **날짜:** 애크먼 리트윗 2026-12-25 01:59 (UTC) / 10:59 (KST). 원글 01:31 (UTC) / 10:31 (KST)

### 인용
> "THE RISE OF NYC'S HOMELESS INDUSTRIAL COMPLEX: 1994–2026
>
> $44.24 BILLION LATER.
>
> In 1994, NYC's Department of Homeless Services spent $424M and the June shelter population was 23,246.
>
> In 2026, annual expenditures reached $4.26 BILLION and the June shelter population was 87,145.
>
> • Annual nominal expenditures: 10×
> • Shelter population: 3.75×
> • Cumulative DHS expenditures: $44.24 billion
> • Recorded contractor payments since FY2011: $31.38 billion
> • Payments matched by name to 501(c)(3) organizations: $21.62 billion
>
> An extraordinary achievement in the expansion of an industry. A considerably less impressive achievement in the resolution of homelessness.
>
> New York City has built an enormous government-funded economic ecosystem around the administration of human misery."
> — "뉴욕시 '홈리스 산업 복합체'의 부상: 1994~2026. 그 사이 442억 4,000만 달러. 1994년 뉴욕시 무숙자서비스국(DHS)은 4억 2,400만 달러를 썼고 6월 쉼터 수용 인구는 2만 3,246명이었다. 2026년 연간 지출은 42억 6,000만 달러, 6월 쉼터 수용 인구는 8만 7,145명에 달했다. 연간 명목 지출 10배, 쉼터 인구 3.75배, 누적 DHS 지출 442억 4,000만 달러, 2011회계연도 이후 기록된 계약업체 지급액 313억 8,000만 달러, 이름으로 501(c)(3) 단체와 대조된 지급액 216억 2,000만 달러. 산업의 확장이라는 면에서는 놀라운 성과이고, 노숙 해결이라는 면에서는 그보다 훨씬 덜 인상적인 성과다. 뉴욕시는 인간의 비참함을 관리하는 거대한 정부 재정 생태계를 만들었다." 빌 애크먼(퍼싱스퀘어 회장)은 12월 25일 10시 59분(KST), 별도 코멘트 없이 이 글을 리트윗했다.

### 해석
- **배경:** 뉴욕시는 법원 판결에 따라 모든 무숙자에게 쉼터를 제공해야 하는 **right to shelter(쉴터 제공 권리)** 의무가 있다. 2022년부터 망명 신청자 유입으로 쉼터 인구가 급증해 2023년 12월 10일 8만 9,558명으로 정점을 찍었고, 이후 감소해 2026년 2월 23일 기준 8만 6,037명, 2026회계연도 하루 평균 8만 5,066명이었다([뉴욕시의회 2026-03](https://council.nyc.gov/budget/wp-content/uploads/sites/54/2026/03/Department-of-Homeless-Services.pdf)). 뉴욕시 무숙자서비스국(DHS, Department of Homeless Services)의 2026회계연도 관리보고서(MMR, Mayor's Management Report)는 하루 평균 수용 인구가 전년보다 2% 줄어 2022회계연도 이후 첫 감소를 기록했다고 밝혔다. 지출 표에는 2026회계연도 44억 2,090만 달러(계획 44억 8,030만)가 적혀 있다([NYC DHS MMR 2026](https://www.nyc.gov/assets/operations/downloads/pdf/mmr2026/dhs.pdf)). 망명 신청자 유입이 꺾이면서 2024년 9월~2026년 5월 전체 DHS 수용 인구는 약 3만 4,540명(29%) 줄었다는 시 감사관 집계도 있다([NYC Comptroller 2026-06](https://comptroller.nyc.gov/wp-content/uploads/2026/06/Monthly-Economic-Newsletter-No.-114.pdf)). 한편 지출 확대는 시의회 예산 논쟁의 중심이기도 하다. 2027회계연도 예산안에서는 DHS 예산이 46억 3,000만 달러로 제안됐다([뉴욕시의회](https://council.nyc.gov/budget/wp-content/uploads/sites/54/2026/03/Department-of-Homeless-Services.pdf)).
- **행간:** 442억 4,000만 달러는 1994~2026년 32년간의 명목 누적치로 물가 조정이 없다. '2026년 42억 6,000만 달러'도 시의 공식 MMR의 2026회계연도 지출(44억 2,090만 달러)과 다르다. 회계연도 정의나 시점(계획·수정예산·실적)이 다를 수 있다. '이름으로 501(c)(3)(미국 세법상 면세 비영리단체 지위)와 대조된 지급액'이 어떤 방법론으로 계산됐는지도 설명하지 않았다. '홈리스 산업 복합체'는 수사적 규정이고, 애크먼은 코멘트 없이 리트윗했다. 뉴욕시는 쉼터 비용 증가 요인으로 인건비·물가 조정과 망명 신청자 대응을 꼽았고, 수용 인구 감소는 예방·재주거 프로그램(Homebase, CityFHEPS) 덕이라고 설명한다.
- **업계 영향:** 뉴욕시 재정·지방채 투자자와 비영리 계약업체(2026회계연도 인적서비스 계약 예산 38억 1,600만 달러)에 직접 관련된 논쟁이다. 시의회·시장 예산안이 2027년에도 늘어나는 상황에서, '지출 대비 결과'를 둘러싼 보수·진보 양쪽의 공방이 계속될 전망이다. 애크먼 같은 억만 투자자의 리트윗은 지방 재정과 거버넌스 이슈를 전국 단위 논쟁으로 끌어올리는 역할을 한다.

### 논조·다른 시각
- **논조:** 비판적·아이러니한 통계 요약. "산업의 확장에는 놀라운 성과, 노숙 해결에는 덜 인상적인 성과".
- **논조 점검:** 명목치·누적치·회계연도 정의가 섞여 있다. 뉴욕시 MMR 기준 2026회계연도 지출은 44억 2,090만 달러로 글의 42억 6,000만 달러와 차이가 난다. 6월 수용 인구 8만 7,145명은 월별 수치로 보이나 MMR의 연평균은 8만 5,066명이다. 지출 증가가 노숙을 줄이지 못했다는 인과는 법원이 정한 쉼터 제공 의무, 주택 비용, 망명 신청자 유입, 연방·주 지원금 변동을 빼고 읽으면 과대 단순화가 된다. 501(c)(3) 대조 지급액의 산정 방식은 확인되지 않는다. 애크먼의 리트윗은 지지·반대 표명이 아니라 별도 코멘트가 없다.
- **다른 시각:**
  - NYC DHS 2026 MMR: 2026회계연도 하루 평균 쉼터 인구 8만 5,066명으로 전년 대비 2% 감소, 2022회계연도 이후 첫 감소. 망명 신청자 유입으로 늘었던 인구를 예방·재주거(Homebase, **CityFHEPS(시의 저렴주택 임대 보조금)** ) 프로그램으로 줄였다고 설명한다. 지출 표는 2026회계연도 44억 2,090만 달러, 계획 44억 8,030만 달러다 ([NYC DHS MMR](https://www.nyc.gov/assets/operations/downloads/pdf/mmr2026/dhs.pdf)).
  - 뉴욕시의회 재정분석 보고서(2026-03): 2026회계연도 DHS 예산 44억 2,000만 달러, 2027회계연도 예비안 46억 3,000만 달러. 쉼터 수용 인구는 2023년 12월 10일 8만 9,558명으로 정점을 찍은 뒤 망명 신청자 유입 감소와 체류기간 제한 등으로 줄었다. DHS는 쉼터 비용 인상 요인으로 인건비 조정을 언급했다 ([뉴욕시의회](https://council.nyc.gov/budget/wp-content/uploads/sites/54/2026/03/Department-of-Homeless-Services.pdf)).
  - NYC 감사관 월간 경제·재정 전망(2026-06): 2024년 9월~2026년 5월 전체 DHS 수용 인구가 약 3만 4,540명(29%) 감소했고, 망명 신청자는 3만 3,310명 넘게(54%) 줄었다 ([Comptroller](https://comptroller.nyc.gov/wp-content/uploads/2026/06/Monthly-Economic-Newsletter-No.-114.pdf)).
  - NY Post(2026-05-22): 시장의 2027년 무숙자 서비스 예산안이 2026회계연도 35억 달러에서 42억 달러로 늘어 망명 위기 때보다 많다는 비판 보도. 다만 이 수치는 시의회 예비안·MMR 표와 다른 버전이어서 시점·회계 기준을 같이 봐야 한다 ([NY Post](https://nypost.com/2026/05/22/us-news/mamdani-wants-to-spend-stunning-4-2b-on-nyc-homeless-services-more-than-during-crippling-migrant-crisis/)).
  - 예상 쟁점: 2027회계연도 확정 예산, 망명 신청자 감소세 지속 여부, 계약 단가·회계 기준, 연방·주 지원금 변동, 노숙 인구 통계의 정의.
