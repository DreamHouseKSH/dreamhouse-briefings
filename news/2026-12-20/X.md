# X 브리핑 — 2026-12-20 (일요일, KST 아침)

## 1. 얀 르쿤 — "LLM은 고양이 수준에도 못 미친다"…모라벡 역설로 선 긋고, Anthropic엔 'Time to declaude'
- **게시글:** https://x.com/ylecun/status/2134306072785563740
- **날짜:** 2026-12-19 (UTC) / 2026-12-20 (KST)

### 인용
> "LLMs (augmented with many tricks) are amazing at math, coding, and a few other things where automatic evaluation/verification applies. But try plugging an LLM into a humanoid robot. Can it load your dishwasher? … But no, LLM are nowhere near human-level intelligence, or even cat-level intelligence, particularly when it comes to operating in the physical world."
> — "여러 기법을 덧붙인 LLM(Large Language Model, 대규모 언어 모델)은 수학·코딩처럼 자동 평가·검증이 되는 분야에선 놀랍지만, 휴머노이드(humanoid, 사람처럼 두 발로 걷고 두 손으로 조작하는 로봇)에 꽂아 보라. 식기세척기 정리나 집 청소, 요리, 새는 변기 고치기, 운전은 10대가 처음 시켜도(제로샷, zero-shot) 해내는 일"이라며 "LLM은 특히 물리 세계에서 인간 수준은커녕 고양이 수준 지능에도 한참 못 미친다"고 적었다. 이어 "AI가 인간 수준 지능에 도달할 것은 의심할 여지가 없지만 LLM 기반은 아닐 것"이라며 "아직 안 됐고 내년에 될 일도 아니다"라고 덧붙였다.

같은 날 후속 스레드([20:27 UTC](https://x.com/ylecun/status/2134385177992237132), [20:34 UTC](https://x.com/ylecun/status/2134386835904467061))에서 범위를 좁혀 설명했다.
> "What I'm talking about here is the Moravec Paradox, which roboticist Hans Moravec formulated in 1988. … What works for discrete token sequences (generative LLMs) don't work that well for real-world, high-dimensional, continuous, noisy inputs. That has been my point all along. It is *not* a claim that LLMs are useless."
> — "내가 말하는 건 로봇공학자 한스 모라벡이 1988년 정리한 모라벡 역설"이라며 "이산적인 토큰 열에는 잘 듣는 방식이 현실 세계의 고차원·연속·잡음 많은 입력에는 잘 듣지 않는다. 이게 내 주장이고 LLM이 쓸모없다는 말이 아니다"라고 설명했다. 또 "자율주행차 시스템도 LLM 기반이 아니며, 사람이 하는 걸 녹화해 보여 주는 모방 학습이 왜 10살이 한 번에 배울 일을 그렇게 많은 표본으로 배워야 하는지"라고 반문했다. 별도로 "수학·코딩·질의응답에서 LLM이 이겼다고 본다면 그건 틀렸다"고도 적었다.

한편 르쿤은 같은 날 Anthropic의 LLM 프리트레이닝(pretraining, 사전 학습) 연구 차단 발표를 비판하는 대화에 이렇게 답했다([14:31 UTC](https://x.com/ylecun/status/2134295429923676256)).
> "Time to declaude" 💯
> — "이제 탈(脫)Claude할 때"라는 짧은 구호와 💯 이모지다. Anthropic이 12월 18일 "AI 연구 안전장치 확대" 글에서 다음 Opus 모델부터 사전 학습 데이터·토크나이저(문장을 토큰 단위로 나누는 도구)·모델 구조·옵티마이저·스케일링 연구를 모든 모델 크기에서 차단하고, 자사 내부 연구 모델에는 같은 제한을 두지 않겠다고 밝힌 데 대한 반응이다([Anthropic 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)). 르쿤은 발표를 겨냥한 다른 이용자들의 글("발견이 퍼지는 위험"이라는 대목을 중세 가톨릭 교회의 지식 통제에 빗댄 글 등)을 잇달아 인용·재게시하기도 했다([OpenMedFuture 인용](https://x.com/ylecun/status/2134273232479891928), [ZackKorman 인용](https://x.com/ylecun/status/2134273287978947002)).

### 해석
- **배경:** 르쿤의 발언은 12월 18일 몬트리올 MAIN 2026 기조연설("월드 모델: 다음 AI 혁명")에서 시작됐다. 그는 연설을 "AI는 형편없다(AI sucks)"로 시작해, LLM은 공개 텍스트 약 20조 단어(약 10¹⁴바이트)로 학습됐는데 4세 아이가 깨어 있는 약 1만 6천 시간 동안 눈으로 받는 정보도 약 10¹⁴바이트라며, "언어·이산 기호 처리는 현실 세계를 이해하는 것보다 훨씬 쉽다"고 주장했다(중국 매체 [ifeng 보도](https://tech.ifeng.com/c/8yxWpcp7RW2), [발표 영상·전사](https://ceointerviews.ai/interview/3567305/)). 월드 모델(world model, 세상의 동작을 내부적으로 예측하는 모델)·JEPA(Joint Embedding Predictive Architecture, 잠재 공간에서 상태를 예측하는 세계 모델 구조)를 밀어 온 르쿤의 현 주장은 "LLM은 유용하지만 인간 수준 지능으로 가는 길은 아니다"로 요약된다. 전날 Anthropic의 발표와 맞물려, 같은 날 르쿤의 게시글은 'LLM 한계론'과 'Anthropic 불매(#declaude)' 두 갈래로 확산됐다.
- **행간:** 첫 글은 "고양이 수준" 같은 자극적 표현이 먼저 눈에 띄지만, 스레드의 핵심은 "내 비판은 물리 세계·고차원 연속 입력에 대한 것이고 수학·코딩에서는 LLM이 초인적이라고 인정한다"는 범위 조정이다. 실제로 그가 "고양이·10살" 비유를 드는 대상은 휴머노이드 로봇과 자율주행이다. 한편 'declaude' 구호는 EXO Labs 공동창업자 알렉스 치마가 Anthropic 발표를 인용해 "형편없고(misanthropic)"라고 비판한 데서 퍼졌고, 르쿤의 "Time to declaude" 💯가 이를 널리 퍼뜨렸다([OfficeChai](https://officechai.com/ai/declaude-anthropic/)).
- **업계 영향:** Anthropic은 발표에서 "계산 배수(compute multiplier, 같은 성능을 더 적은 칩으로 내게 하는 알고리즘 개선)"가 한 번 퍼지면 회수할 수 없다는 점, 그리고 내부 연구 모델엔 제한이 없다는 점을 인정했다. 다음 Opus부터 막을 대상은 사전 학습 전반이지만 대부분의 강화학습(RL)·커널(kernel, 하드웨어에서 직접 도는 핵심 계산 코드) 작업은 당장은 막지 않는다. 발표 직후 X에는 해지 화면 스크린샷과 구독 취소 인증글이 이어졌고(스태빌리티AI 창업자 에마드 모스타크의 투표 글 등), Hugging Face 공동창업자 토마스 울프는 Anthropic 직원을 제외하는 오픈소스 라이선스를 거론하기도 했다. 르쿤이 "LLM 한계"를 재확인하는 사이, Anthropic에 대한 신뢰 논쟁은 별개의 축으로 커지고 있다.

### 논조·다른 시각
- **논조:** 르쿤은 도발적이면서 선을 긋는 방어적 톤("고양이 수준", "그 주장이라면 당신이 틀렸다")이고, Anthropic에 대해서는 적대적이다.
- **논조 점검:** "내년에 안 된다"는 예측이며, "고양이 수준"은 물리 세계 과제에 한정한 비유다. 또 르쿤은 11월 22일에도 아모데이의 오픈웨이트 경고를 "중세적 몰이해(medieval obscurantism)"라 비판한 이력이 있어([NDTV](https://www.ndtv.com/artificial-intelligence/ai-godfather-calls-dario-amodeis-mindset-medieval-questions-openai-exit-12365981)), Anthropic 발표에 대한 비판은 중립적인 안전 논쟁이 아니다. Anthropic의 논거(계산 배수 확산, 내부 연구 모델 예외, 6월의 비공개 세이프가드 사과)도 함께 읽어야 한다.
- **다른 시각:**
  - The Decoder: Anthropic은 발표 직전 자사 내부 "Model 7"의 진전으로 자동화된 AI 연구로 인한 재앙 위험 평가를 "불확실"로 올렸고, 모델 가중치 보안 등으로 대규모 사전 학습을 최소 6주 늦췄다고 전했다. 또 6월에 비공개로 답변을 약화시킨 세이프가드가 "잘못된 선택"이었다고 샘 매캔들리시가 인정했다고 보도했다 ([The Decoder](https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/)).
  - Interconnects(네이선 램버트): "Anthropic의 오픈 사이언스 제지가 AI 위험을 오히려 빠르게 키울 것"이라며 "지식은 자기들 손에 있을 때만 안전하다는 전제"라고 비판했다 ([Interconnects](https://www.interconnects.ai/p/anthropics-guardrails-against-open)).
  - OfficeChai: "#declaude 확산은 사내 구독 취소를 인증한 게시글까지 나왔지만, 테크 기업 불매는 대개 뜨겁게 타오르다 식고, 가장 목소리 큰 비판자들은 대부분 원래부터 Anthropic 비판론자였다"고 짚었다 ([OfficeChai](https://officechai.com/ai/declaude-anthropic/)).
  - X 반응: @badbirb "10대 자식 넷을 키워 보니, 애들이 식기세척기도 안 치우고 변기도 안 고치고 집도 안 치운다. 다만 운전은 한다" ([X](https://x.com/badbirb/status/2134318818109587804)); @JoeyOtweets "테슬라 FSD가 운전을 못 하는가, LLM에 그런 신경망을 붙이면 된다" ([X](https://x.com/JoeyOtweets/status/2134308096419955116)); @isitallart "LLM이 이걸 정말 할 수 있을 것 같나요?" ([X](https://x.com/isitallart/status/2134366325958955403)).
  - 예상 쟁점: 르쿤의 핵심 반증 조건은 "인간 수준 지능에 LLM 기반이 필요 없다"는 것이다. 휴머노이드 로봇이 LLM을 뇌로 쓰는지가 앞으로의 시험대가 된다.

---

## 2. 비노드 코슬라 — "엔비디아에 곧 진짜 경쟁이 온다"…OpenAI 모델, 낯선 Etched 칩 커널 28시간에 97% 루프라인
- **게시글:** https://x.com/vkhosla/status/2134136047873454178
- **날짜:** 2026-12-19 (UTC) / 2026-12-19 (KST)

### 인용
> "Nvidia will have real competition soon..."
> — "엔비디아에 곧 진짜 경쟁이 올 것"이라는 한 줄. OpenAI가 12월 18일(미 시간) 공개한 "From better models to faster inference with Etched" 결과를 두고 적은 글로 보인다. OpenAI는 이 글에서 자사 모델이 학습 데이터에 없던 Etched 칩 아키텍처 문서만 받고, Kimi-K3용 Gated MLA(Multi-head Latent Attention, 어텐션의 키·값을 저차원으로 압축해 메모리를 줄이는 구조) 추론 커널을 수치적으로 정확하게(코사인 유사도 0.999 이상) 작성해 28시간 만에 루프라인(roofline, 하드웨어의 연산 능력과 메모리 대역폭으로 정해지는 성능 상한 추정치)의 97%까지 최적화했다고 밝혔다([OpenAI](https://openai.com/index/faster-inference-with-etched/)).

### 해석
- **배경:** OpenAI와 추론 칩 스타트업 Etched(미국 산호세, 트랜스포머 전용 'Sohu' 칩)가 공개한 결과는 네 가지다. ① Kimi-K3 Gated MLA 커널을 문서만 보고 새로 작성해 28시간 만에 루프라인 97%(코사인 유사도 >0.999), ② 이미 엔지니어가 최적화한 Kimi-K3 2.8T(2조 8천억 파라미터) 프리필(prefill, 입력 처리 단계)을 30시간에 칩당 14.21% 개선, ③ DeepSeek-V3.1 671B 디코드(생성 단계)를 동시성 1·16·256에서 각각 27%·49%·116% 개선(KL 발산 0.015 이하), ④ Kimi KDA 디코드 커널(동시성 8) 21.25% 개선 — 모두 회사 자체 발표 기준이다.
- **행간:** 세 가지를 구분해 읽어야 한다. 첫째, 97%는 "하나의 커널·하나의 모델·하나의 아키텍처"에서 나온 수치이고 루프라인 자체가 추정 상한이다. 둘째, OpenAI는 사용한 모델 이름과 칩 이름, 상용 조건, 배포일을 밝히지 않았고, 비교 기준선은 모두 사람이 이미 손본 코드였다. 셋째, 코슬라는 이 회사의 투자자다. 월스트리트저널은 12월 1일 코슬라 벤처스가 Etched의 약 400억 달러 밸류에이션 라운드를 이끄는 협상 중이라고 보도했다(미확정). Etched의 이전 밸류에이션은 8월 제인 스트리트 주도 7억 달러 라운드의 210억 달러였다([TFN](https://techfundingnews.com/khosla-to-lead-etched-round-at-40b-nearly-doubling-the-ai-chip-startups-value-in-4-months-report/)). Etched는 10억 달러 이상 수주했다고 밝혔지만 대량 출하는 아직 전 단계다.
- **업계 영향:** "칩의 진짜 해자는 소프트웨어 스택(CUDA)"이라는 통념에 대한 도전이다. 엔비디아 GPU 생태계는 수년간 쌓은 CUDA(컴퓨트 통합 장치 아키텍처, 엔비디아 GPU용 병렬 연산 플랫폼)와 커널 생태계로 지탱돼 왔는데, AI 모델이 새 칩의 저수준 소프트웨어를 며칠 만에 쓸 수 있으면 신규 가속기(AMD·구글 TPU·Etched·Cerebras·Groq 등)의 진입 장벽과 출시 기간이 줄어든다. 다만 이번 결과가 CUDA를 대체한다는 증명은 아니다.

### 논조·다른 시각
- **논조:** 확신에 찬 한 줄 경고. 발표 결과를 등에 업은 투자자의 톤이다.
- **논조 점검:** 수치는 OpenAI·Etched의 자체 발표이고 독립 재현은 없다. 루프라인은 이론적 상한 추정이며 랙 전체의 실제 서빙 성능을 말하지 않는다. "몇 주~몇 달 걸릴 일을 몇 시간에"도 회사 주장이고, 기준선이 이미 엔지니어 최적화 코드였다는 점이 과장을 키운다. 코슬라의 Etched 투자 이해관계도 감안해야 한다.
- **다른 시각:**
  - Chip Dispatch: "네 결과 모두 사람 커널 엔지니어가 이미 최적화한 코드가 기준선이었고, 어느 것도 빈 파일에서 시작하지 않았다"며 OpenAI가 모델명·칩명·상용 조건·배포일을 밝히지 않았고 "1세대 실리콘"이 목표라고 짚었다 ([Chip Dispatch](https://chipdispatch.com/articles/etched-s-chip-hits-97-of-roofline-with-openai-written-kernels)).
  - TPS Report: "초기 결과이고 한 하드웨어 업체의 1세대 시스템이며 독립 재현되지 않았다"고 정리했다 ([TPS Report](https://tpsreport.news/news/openai-etched-kimi-k3-kernel-97-percent-roofline)).
  - Singularity.Kiwi: "자체 보고 벤치마크이고, '추정치의 97%'는 '달성 가능 성능의 97%'보다 약한 숫자"라고 지적했다 ([Singularity.Kiwi](https://singularity.kiwi/openai-etched-kernel-97-roofline-2026/)).
  - X 반응: @bobby360 "칩의 진짜 해자는 소프트웨어 스택이었는데, AI가 그것도 먹기 시작했다" ([X](https://x.com/bobby360/status/2134182319288143902)).
  - 예상 쟁점: 루프라인 97%가 다른 커널·다른 가속기로 일반화되는지, 이 작업이 엔비디아 생태계 밖으로의 이식을 실제로 앞당기는지가 다음 검증 지점이다.

---

## 3. 샘 알트만 — ChatGPT 'Skydive' Windows 출시…연말엔 Plus에도 주 1시간 무료로 개방
- **게시글:** https://x.com/sama/status/2134404866571399541
- **날짜:** 2026-12-19 (UTC) / 2026-12-20 (KST)

### 인용
> "Skydive for Windows. And some access for Plus users over the holidays!"
> — "Windows용 Skydive. 그리고 연휴 동안 Plus 사용자에게도 조금 개방"이라는 뜻이다. 이 글은 OpenAI가 12월 14일 공개해 Mac용 Pro·Business Premium에 먼저 내놓았던 Skydive를, 12월 18일(현지) Windows로 넓히고 ChatGPT Plus·Business Standard에 1월 2일(미 시간 오전 10시)까지 주 최대 60분의 무료 체험을 여는 소식을 알트만이 다시 전한 것이다.

### 해석
- **배경:** Skydive는 "말하거나 글을 쓰면 화면을 보고 마우스 커서·클릭·입력·앱 전환을 대신해 주는" 컴퓨터 사용 인터페이스다. 기존에는 모델이 스크린샷을 요청해 보고 행동한 뒤 다시 스크린샷을 받는 방식이었는데, OpenAI는 데스크톱 화면을 라이브 비디오로 스트리밍하고 음성을 오디오 토큰으로 실시간 전달하도록 새로 만들었다고 밝혔다. 회사 기준으로 기존 ChatGPT 컴퓨터 사용보다 "10배 이상 빠르다"고 한다. 무료 체험은 Plus·Business Standard가 Default 속도로 주 60분이고, 유료 Pro 등급은 주간 한도가 Pro 100 5시간·Pro 200 10시간·Pro 500 25시간(Default)·2.7시간(Fastest), Business Premium 5시간이다. Mac은 macOS 26 이상, Windows는 ChatGPT 데스크톱 앱이 필요하다. 다만 유럽경제지역(EEA, European Economic Area)·영국·스위스 소비자(Plus·Pro)는 여전히 Skydive를 쓸 수 없다([OpenAI](https://openai.com/index/meet-skydive/), [도움말](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows), [The Verge](https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control)).
- **행간:** "10배 빠름"은 OpenAI 자체 측정이다. The Decoder에 따르면 OpenAI는 화면의 새 정보를 알아본 순간부터 클릭까지의 반응 시간을 재 "표준 모드에서 기존 GPT-6.1 Terra 기반 컴퓨터 사용 대비 17배, Fastest 모드 26배, 정확도 손실 없음"이라고 주장했다. 무료 개방은 '에이전트형 인터페이스'를 대중에게 한시적으로 보여 주려는 프로모션이고, 이용자는 매주 리셋되는 한도를 다 쓰면 기능이 막힌다. 화면·오디오는 저장하지 않고 학습에도 쓰지 않는다고 하지만, 모델은 서버에서 돌기 때문에 화면과 마이크 소리가 OpenAI 서버로 전송된다.
- **업계 영향:** Skydive는 브라우저 지문·봇 차단을 우회하고 사람의 로그인 세션으로 행동하는 '컴퓨터 사용 에이전트'의 대중화 신호다. 기업 입장에선 개인 ChatGPT 계정이 회사 시스템에 접근할 수 있게 되어 보안팀이 '직원이 한 행동'과 '에이전트가 한 행동'을 구분하기 어려워진다. 은행·쇼핑몰 등 웹사이트의 자동화 차단 정책도 새 국면을 맞는다.

### 논조·다른 시각
- **논조:** 짧고 자신감 있는 발표·홍보 톤이다.
- **논조 점검:** 속도 수치는 OpenAI 내부 측정이고 비교 대상도 자사 이전 기능이다. "화면·오디오를 저장하지 않는다"는 말도 전송·처리는 서버를 거치고, 안전 점검에 걸리면 화면 내용을 텍스트로 요약해 보관할 수 있다고 OpenAI가 밝혔다. EEA·영국·스위스 제외와 "1월 2일 이후 Plus는 사용 불가"라는 한시성도 함께 봐야 한다.
- **다른 시각:**
  - Axios(이나 프리드): "Skydive 안에 숨은 보안 악몽"이라며 개인·업무 앱을 오가며 기업 경계를 허물고, 사이트의 봇 차단이 통하지 않는다고 짚었다. 버지니아텍 연구진이 화상통화에서 나온 음성으로 소유자 명령 없이 Skydive가 웹사이트를 열게 할 수 있음을 보였고, ZDNET 필자는 기사 수정을 시켜 받자 검토 없이 게시됐다고 전했다. OpenAI는 VentureBeat에 다른 보이는 창의 내용도 보며 앱별 제외 기능은 아직 없다고 확인했다 ([Axios](https://www.axios.com/2026/12/19/openai-skydive-security-nightmare)).
  - Computerworld: 보안 전문가들은 "데이터를 저장하지 않는 것과 보내지 않는 것은 다르다", "Skydive는 직원이 보는 모든 것을 보고 할 수 있는 것을 다 한다"며, "메시지 전송·파일 영구 삭제 전엔 멈추지만 양식 제출·구매 승인 전엔 멈추지 않는다"고 지적했다. 한 전문가는 "관리된 환경에서의 무인 자동화는 시기상조"라고 평가했다 ([Computerworld](https://www.computerworld.com/article/4261810/chatgpts-new-skydive-computer-control-agent-raises-cost-and-privacy-concerns.html)).
  - The Verge: 기자 체험이 "빠르고 소름 돋을 만큼 잘한다(quick and almost eerie how good it is)"고 평하면서도, 쓰려면 오디오·화면 권한을 줘야 하고 클라우드로 보내야 한다고 덧붙였다 ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control)).
  - Engadget: "ChatGPT에 컴퓨터 접근 권한을 주는 위험"에서 OpenAI가 파일 영구 삭제·메시지 전송 전에는 멈추지만, 사용자가 화면을 계속 지켜보라는 주의가 사실상 경고라는 점을 짚었다 ([Engadget](https://www.engadget.com/2348384/risks-giving-chatgpt-computer-access/)).
  - 예상 쟁점: 프롬프트 인젝션(prompt injection, 웹 페이지 등에 심긴 지시로 AI가 엉뚱한 일을 하게 만드는 공격)과 기업 관리 기능(앱별 차단·감사 로그) 없이 쓰게 되는 속도가 도입 확산의 발목을 잡을 수 있다.

---

## 4. 일론 머스크 — 스타링크 "2027년부터 니어 기가비트"…V3 위성·스타십이 관건
- **게시글:** https://x.com/elonmusk/status/2134323945314886002
- **날짜:** 2026-12-19 (UTC) / 2026-12-20 (KST)

### 인용
> "Bandwidth upgrades coming to Starlink"
> — "스타링크에 대역폭 업그레이드가 온다"며 머스크가 스타링크 수석부사장 마이클 니콜스의 글을 인용했다. 니콜스 원문([16:22 UTC](https://x.com/michaelnicollsx/status/2134323388844011738))은 이렇다.
> "Starlink will begin providing near-gigabit speeds to consumers and enterprises starting in 2027. This is enabled by the wider bandwidth capabilities of the V3 satellite, which are now launching on Starship!"
> — "스타링크는 2027년부터 소비자와 기업에 '니어 기가비트' 속도를 제공하기 시작한다. 이는 지금 스타십으로 발사 중인 V3 위성의 넓어진 대역폭 덕분"이라는 설명이다. 니콜스는 "V5 안테나가 이 기능을 지원한다"고 덧붙였다([16:58 UTC](https://x.com/michaelnicollsx/status/2134332538735022439)).

### 해석
- **배경:** V3 위성은 위성당 다운링크 용량이 약 초당 1테라비트로 V2의 약 10배다. 첫 26기는 9월 스타십 Flight 14에서 배치됐고, 12월 말 현재 궤도에는 약 52기가 있는 것으로 알려졌다. 스타링크 측은 "일관된 광역 성능 향상에는 수백 기의 V3가 필요"하다고 했고 회사는 2027년 중반을 목표로 하고 있다. 미국 전역 1Gbps 목표 시점은 2029년으로, 12월 SpaceX가 연방 광대역 지원 제도 관련 상원 질의에 보낸 서한에서 밝힌 별개의 범위다. 요금·시장·출시 규모는 아직 공개되지 않았고, 니콜스의 글은 기업용 제트기 1Gbps 키트 소식에 답하는 자리에서 나왔다([TeslaNorth](https://teslanorth.com/2026/12/19/starlink-near-gigabit-internet-2027/), [BASENOR](https://www.basenor.com/blogs/news/starlink-v3-satellites-on-starship-will-bring-near-gigabit-speeds-in-2027), [Digg](https://digg.com/tech/n8z75w9z)).
- **행간:** V3는 크고 무거워 팰컨9으로 대량 발사하기 어렵고, 스타십의 발사 주기가 속도 업그레이드의 실제 상한을 정한다. 스타십 Flight 16은 12월 20일 21:00 UTC(한국시간 12월 21일 06:00) 75분 발사 창에서 24기의 V3 위성을 배치하고, 보조(Super Heavy)+우주선(Starship) 동시 포획에 다시 도전한다(지난 11월 Flight 15에서는 우주선을 처음 포획했지만 보조는 바다로 보냈다). 성공하면 "궤도 발사 시스템의 첫 완전 회수"가 된다(SpaceX 발표, [ABC News](https://abcnews.com/US/starship-flight-16-spacex-historic-double-catch/story?id=139022353), [Space.com](https://www.space.com/space-exploration/launches-spacecraft/spacex-stacks-starship-megarocket-ahead-of-flight-16-double-catch-mission-photos)).
- **업계 영향:** 스타링크가 케이블·광섬유의 유선 가입자 이탈을 노리는 단계로 넘어가려면 V3 궤도 수가 관건이다. 위성당 용량이 10배로 늘면 혼잡이 줄고 평균 속도가 오르지만, V3 용량은 사용자들이 나눠 쓰는 총량이지 안테나 한 대가 받는 속도가 아니다. V5 안테나가 필요하다는 점도 기존 가입자의 교체 수요를 뜻한다.

### 논조·다른 시각
- **논조:** 수치·지역·가격을 뺀 확신형 티저다.
- **논조 점검:** 회사 관계자 예고이며 실측 고객 속도 결과는 없다. "니어 기가비트"는 1Gbps 보장이 아니고, 2027년은 시작 시점으로 모든 지역·주소에 해당하지 않는다. PCMag가 전한 2029년(미국 전역 1Gbps)과는 범위가 달라 서로 모순은 아니지만, 제목만 보면 지연처럼 읽히기 쉽다.
- **다른 시각:**
  - Digg: "PCMag의 2029년 보도와 2027년 예고는 범위가 다를 뿐 지연을 입증하지 않는다. 니콜스의 글은 국가·규모·가격·장비 요건을 밝히지 않으며, 측정된 고객 속도 결과도 없다"고 정리했다 ([Digg](https://digg.com/tech/n8z75w9z)).
  - TeslaNorth: "위성당 최대 1테라비트는 사용자 사이에 나뉘는 용량이지 안테나 한 대가 받는 속도가 아니다"라고 짚었다 ([TeslaNorth](https://teslanorth.com/2026/12/19/starlink-near-gigabit-internet-2027/)).
  - BASENOR: "업그레이드는 스위치가 아니라 램프(점진적 상승)다. 궤도에 수백 기의 V3가 올라가야 사용자 체감이 시작된다"고 적었다 ([BASENOR](https://www.basenor.com/blogs/news/starlink-v3-satellites-on-starship-will-bring-near-gigabit-speeds-in-2027)).
  - 예상 쟁점: 스타십 발사 주기가 2027년까지 수백 기 V3를 올릴 만큼 빨라지는지, V5 안테나 교체 비용은 누가 내는지가 다음 관전점이다.

---

## 5. 기예르모 라우흐 — Vercel, 월 $5 'Token Pass' 공개…오픈웨이트 모델 코딩 비용 겨냥
- **게시글:** https://x.com/rauchg/status/2134063735912460781
- **날짜:** 2026-12-18 (UTC) / 2026-12-19 (KST)

### 인용
> "The legendary $5 Vercel plan of the prophecy is here. Enjoy! 🎅"
> — "예언의 전설적인 $5 Vercel 플랜이 도착했다"는 말이다. Vercel은 12월 18일 Token Pass를 월 $5(월 최대 $100 상당 모델 사용량)와 월 $20 Token Pass Plus(월 최대 $200, 5시간 제한 없음)의 두 단계로 개편해 Hobby·Pro 팀에 열었다. 하루 뒤 라우흐는 "연휴 특가 $10 번들: Pro + Token Pass"([12-19 21:14 UTC](https://x.com/rauchg/status/2134396859146019225))도 알렸다([Vercel 체인지로그](https://vercel.com/changelog/token-pass-now-starts-at-5-for-up-to-100-in-tokens)).
- **참고:** 이튿날(12-19 19:14 UTC) 라우흐는 "Vercel Wrapped opened my eyes to how much AI has changed the design world. Designers now ship code. A lot of it." — "Vercel Wrapped를 보니 AI가 디자인 업계를 얼마나 바꿨는지 실감했다. 디자이너들이 이제 코드를 낸다, 그것도 많이"([게시글](https://x.com/rauchg/status/2134366696794464481))라고도 적었다.

### 해석
- **배경:** Token Pass는 AI Gateway를 통해 '피처드 오픈웨이트(open-weight, 모델 가중치를 공개해 누구나 내려받아 쓸 수 있게 한 모델)' 모델을 쓰는 월 정액 구독이다. 지원 모델은 Kimi K3·K3.1 Pro(문샷), GLM 5.3·GLM 5.3 Flash(Z.ai), DeepSeek V4.1 Flash(딥시크), Amazon Ergo 1.0이다. $5 티어는 5시간 창마다 월 한도의 20%까지만 쓸 수 있고, 모든 요청이 ZDR(Zero Data Retention, 제공자가 요청·응답을 보관하지 않는 정책)로 처리된다. fx, Pi, Cline, Command Code, AI SDK 등 AI Gateway에 연결된 코딩 에이전트에서 쓸 수 있다. 모델별 환산 가치는 $5 기준 GLM 5.3이 $100, DeepSeek V4.1 Flash가 $50, Kimi K3·K3.1 Pro와 Ergo 1.0·GLM 5.3 Flash는 $25다([Vercel 문서](https://vercel.com/docs/ai-gateway/token-pass)). 연휴 번들은 첫 달 Pro $5+Token Pass $5=$10이고 1월 3일까지이며, 이후 Pro $20+Token Pass $5=$25가 자동 갱신된다([번들 문서](https://vercel.com/docs/plans/pro-plan/holiday-bundle)).
- **행간:** "$5에 $100"은 최대치이고 실제 가치는 모델에 따라 5배($25)~20배($100)로 갈린다. $5 티어는 5시간마다 한도의 20%만 쓸 수 있어 긴 에이전트 세션을 돌리면 월 한도보다 일찍 막힌다. 라우흐가 "전설의 $5 플랜"이라 한 것은 Pro 플랜($20/월)을 내린 것이 아니라 Pro와 별개인 토큰 구독 상품이다.
- **업계 영향:** Vercel이 코딩 에이전트용 '모델 토큰 구독'의 유통 창구로 나서며 OpenAI·Anthropic 월정액 구독의 가격 대안을 제시했다. 특히 GLM·Kimi·DeepSeek 등 중국계 오픈웨이트 모델을 앞세워 가격 민감한 개발자를 노린다. 오픈웨이트 모델을 쓰는 코딩 에이전트 생태계가 정액 요금제 위로 올라오는 흐름이다.

### 논조·다른 시각
- **논조:** 이벤트성·자신감 있는 마케팅 톤("전설", "예언", 🎅)이다.
- **논조 점검:** "$5에 $100"는 GLM 5.3일 때의 최대치이고, Kimi·Ergo 등은 $25어치다. 5시간 20% 캡과, 한도를 넘으면 Token Pass 전용 키는 429·403으로 막히고 일반 API 키는 일반 AI Gateway 크레딧으로 넘어가는 구조를 빼고 홍보하면 오해를 낳는다. 연휴 번들은 첫 달 이후 $25/월 자동 갱신이고 Token Pass는 환불되지 않는다.
- **다른 시각:**
  - daily.dev: "5시간 캡이 함정이다. 긴 에이전트 세션을 돌리면 월 한도에 닿기 훨씬 전에 막힌다"고 짚었다 ([daily.dev](https://daily.dev/posts/vercel-token-pass-now-starts-at-5-a-month-for-up-to-100-in-model-usage-pqbey1gzi)).
  - X 사용자 vsachar: "$5가 코딩 에이전트에 $100어치 토큰을 준다지만 GLM 5.3일 때만이다. Kimi나 Amazon Ergo로 돌리면 같은 $5로 $25이고, 그 이상은 조용히 일반 청구서로 넘어간다"고 지적했다 ([X](https://x.com/vsachar/status/2134081445606158561)).
  - Developers Codex: "호스팅 요금 인하가 아니라 첫 달 $10 결제로 끝나는 번들이며, 이후 $25/월로 갱신된다"고 정리했다 ([Developers Codex](https://developerscodex.com/vercel-pro-pricing/)).
  - Vercel 문서: 모델별 환산표와 5시간 20% 캡을 명시하고, "현재 Wafer가 제공"이라고 밝혔다 ([Vercel Docs](https://vercel.com/docs/ai-gateway/token-pass)).
  - 예상 쟁점: 장기 에이전트 세션에서 5시간 캡이 얼마나 불편한지, 모델별 배수 차이가 실제 만족도를 가를 것이다.
