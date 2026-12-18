# X 브리핑 — 2026-12-19 (토요일, KST 아침)

## 1. 데미스 허사비스 — Google 'Gemini Helium' 전격 공개 (Hydrogen 대체, 1M 컨텍스트·$1.50/$7.50)
- **게시글:** https://x.com/demishassabis/status/2133966950648643796
- **날짜:** 2026-12-18 (UTC) / 2026-12-19 (KST)
- **심층 리서치:** [Gemini Helium의 가격과 Hydrogen 전환](../../research/2026-12-19-gemini-helium.md)

### 인용
> "Excited to introduce Gemini Helium! Best-in-class intelligence, super fast & token efficient: it's great for high-volume workloads, parallel subagents, coding & everyday tasks. Rolling out today across @GeminiApp, @Antigravity, & more, enjoy!"
> — **Gemini Helium**을 공개하며 "동급 최고의 지능, 빠른 속도와 토큰 효율"을 내세우고 대용량 작업, 병렬 서브에이전트(subagent, 상위 에이전트가 맡긴 하위 작업을 수행하는 작은 AI), 코딩, 일상 업무에 적합하다고 밝혔다. 같은 날 Google DeepMind는 공식 블로그에서 Helium이 한 달 전 나온 Gemini 4 Hydrogen을 대체한다고 발표했다([공식 블로그](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)).

### 해석
- **배경:** Google은 12월 18일 Gemini Helium을 Gemini API(Application Programming Interface, 프로그램끼리 기능을 주고받는 창구), Google AI Studio, Antigravity, 기업용 Gemini, Gemini 앱, AI 모드 검색에 전 세계 동시에 출시했다. 가격은 입력 100만 토큰당 $1.50·출력 100만 토큰당 $7.50에 1M(100만) 토큰 컨텍스트 창(context window, AI가 한 번에 읽고 처리할 수 있는 글의 양). 회사 발표 기준으로 기본 추론 단계에서 Hydrogen의 최고 지능 점수와 동률이면서 출력 토큰을 40% 이상 줄였고, 내부 코딩 테스트에서는 xhigh 단계에서 코딩 턴이 최대 2배 빨라졌다.
- **행간:** 독립 평가기관 Artificial Analysis는 Helium(xhigh)이 Intelligence Index v5.1에서 **55점**으로 Hydrogen(50점)보다 5점 앞서고 Claude Opus 5.5(max, 55점)와 동률이지만 작업당 비용은 약 32%($3.80 vs $11.99)에 그쳤다고 평가했다. 기본값인 high 단계에서도 Hydrogen의 최고 점수와 같은 50점을 약 37% 낮은 비용($2.28 vs $3.61)에 낸다. Google은 Helium을 "더 큰 Gemini Neon이 계획을 세우고 Helium이 병렬 서브에이전트로 실행한다"는 분업용 모델로 밀고 있는데, 가격·속도·1M 컨텍스트가 모두 그 용도에 맞춰졌다.
- **업계 영향:** 저렴한 '실행 모델'이 프런티어 모델과 같은 지능 지수대에 올라서면서 코딩 에이전트의 비용 구조가 '계획 모델–실행 모델' 분업으로 빠르게 재편되고 있다. Gemini 앱에서는 무료 사용자도 자동 모델 선택을 통해 Helium을 쓰게 되고, 새 Gemini 에이전트의 기본 모델로도 지정됐다.

### 논조·다른 시각
- **논조:** 속도·비용 효율을 앞세운 실용형 모델 출시로, "동급 최고 지능"이라는 자신감이 묻어난다.
- **논조 점검:** "40% 이상 토큰 절감"과 "2배 빠른 코딩 턴"은 회사 내부 테스트 기준이다. Artificial Analysis가 확인한 55점은 xhigh 단계의 수치이고 기본 High 단계는 50점이어서, "55점"만 떼어 읽으면 과대평가가 된다. 또 AA는 Helium의 답변 정확도가 56%로 Hydrogen(50%)보다 높아졌지만 **환각률은 18%로 Hydrogen(8%)의 2배를 넘어섰다**고 짚었다 — 낮은 단계에서는 low 30%, minimal 59%까지 올라간다. 저가 모델로 넘어가는 만큼 사실 확인 절차가 더 필요하다는 뜻이다.
- **다른 시각:**
  - Artificial Analysis: "Opus 5.5와 지능 지수는 같지만 비용은 약 32%"라며 강점을 인정하면서도 "환각에서 한 걸음 후퇴(A step back on hallucination)"라고 평가했다 ([Artificial Analysis](https://artificialanalysis.ai/articles/gemini-helium)).
  - felloai: 최고점 55점은 xhigh 기준이고 앱 도움말에는 xhigh가 보이지 않으며, 앱에서 모델을 수동 선택하면 기본값이 Low로 떨어진다고 지적했다 ([felloai](https://felloai.com/gemini-helium/)).
  - Ars Technica: Google이 버전 번호 대신 이름을 쓰며 한 달 만에 Gemini 4 Hydrogen을 Helium으로 대체하는 흐름을 짚었다 ([Ars Technica](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/)).

---

## 2. 알렉산더 왕 — Meta 'Muse Glimmer 1.5' 오픈 모델 공개 (30B·1M 컨텍스트, 32GB 로컬 실행)
- **게시글:** https://x.com/alexandr_wang/status/2134033542409601057 (스레드 1/3)
- **날짜:** 2026-12-18 (UTC) / 2026-12-19 (KST)
- **심층 리서치:** [Muse Glimmer 1.5의 100만 토큰과 32GB 조건](../../research/2026-12-19-muse-glimmer-1-5.md)

### 인용
> "🚨 OPEN MODEL ALERT 🚨 1/ muse glimmer 1.5 is here as our next open model! same 30b architecture as glimmer 1.0, but with a massive leap in performance. it can take on bigger coding jobs and still run locally on a supported mac or a pc with a single consumer gpu."
> — "Glimmer 1.0과 같은 30B(300억 파라미터) 구조지만 성능이 크게 올라, 더 큰 코딩 작업을 맡으면서도 지원되는 Mac이나 소비자용 GPU 1개를 단 PC에서 로컬 실행이 된다"고 밝혔다. 이어 2/ "더 짧은 추론 궤적과 더 적은 도구 호출"로 효율을 높였고, 4비트 가중치와 압축 KV 캐시(KV cache, 앞서 계산한 토큰의 키·값을 저장해 다시 계산하지 않게 하는 저장소)로 **32GB에서 100만 토큰 이상 컨텍스트**를 담는다고 설명했다([스레드 2/3](https://x.com/alexandr_wang/status/2134033545391681651), [3/3](https://x.com/alexandr_wang/status/2134033548860620803)).

### 해석
- **배경:** Meta Superintelligence Labs(MSL)는 12월 18일 Muse Glimmer 1.5를 Apache 2.0 라이선스의 오픈웨이트(open-weight, 모델 가중치를 공개해 누구나 내려받아 쓸 수 있게 한 모델)로 공개했다. 30B(정확히 약 29.6B, 1.8B 인식 인코더 포함) 밀집 멀티모달(multimodal, 글·이미지·영상 등 여러 형식의 입력을 함께 이해하는 방식) 모델로 텍스트·이미지·비디오 입력을 받고 1,048,576 토큰 컨텍스트를 지원한다. BF16 풀 정밀도 외에 INT4·NVFP4 양자화(quantization, 모델 숫자의 정밀도를 낮춰 크기를 줄이는 기법)본과 DFlash-2 초안 모델, 로컬 추론 엔진 muse-inference를 함께 내놨고 llama.cpp·ExecuTorch·vLLM·SGLang·TorchTitan을 지원한다.
- **행간:** 회사 발표 기준으로 M5 Max에서 초당 약 50토큰, RTX 5090에서 약 250토큰(입력 128K에서도 160~180토큰/초)이며, RTX 4090(24GB)에서는 51.2만 토큰 컨텍스트(비전 인코더를 CPU로 넘기면 100만)를 처리한다. The New Stack은 Artificial Analysis Intelligence Index에서 Glimmer 1.5(xhigh)가 **34점**으로 1.0(6점)에서 도약해 Claude Haiku 5.5(37점)·Mistral 5 Nano(36점)와 비슷한 대열에 섰고, Terminal-Bench 4.1에서는 Haiku 5.5(33.3)를 34.9로 앞섰다고 전했다. Artificial Analysis 벤치마크 묶음을 푸는 데 쓴 출력 토큰은 약 8,900만 개로 Qwen4-35B-A3B(약 1억 7,500만 개)의 절반 수준이었다.
- **업계 영향:** API 요금 없이 인터넷 없이도 도는 '로컬 코딩 에이전트' 영역에서 30B급 오픈웨이트 모델이 Anthropic·OpenAI의 소형 모델과 같은 평가 대열에 올랐다. 기업 입장에서는 코드베이스를 외부로 보내지 않고 사내 PC·Mac에서 에이전트를 돌릴 수 있는 선택지가 넓어진다.

### 논조·다른 시각
- **논조:** "muse glimmer 1.5. heavy lifting. light footprint"라는 표현처럼 적은 자원으로 큰 성능을 냈다는 자신감이 중심이다.
- **논조 점검:** 회사 비교표는 1.5를 xhigh, 비교 대상인 Glimmer 1.0을 high 추론 단계에서 측정했다는 점(The New Stack 지적)을 주의해야 한다. AA 지수 34점은 여전히 Haiku 5.5(37)·Amazon Ergo(38)·Mistral 5 Flash(40) 아래이고, 100만 토큰 컨텍스트는 4비트 KV 캐시·양자화 기준이다. 같은 기사에서 FrontierCode-AA 2.0은 Haiku 5.5(34.9)가 Glimmer 1.5(26.2)보다 앞섰다 — "Haiku급"이라는 표현은 과제에 따라 갈린다.
- **다른 시각:**
  - The New Stack: "표준 벤치마크에서 Claude Haiku 5.5·GPT-6 Luna와 겨루는 로컬 모델"이라며 높이 평가하면서도, Meta가 비교 시 추론 단계를 달리 설정한 점과 벤치마크별 편차를 함께 적었다 ([The New Stack](https://thenewstack.io/meta-muse-glimmer-1-5-local/)).
  - The Verge: "30B 파라미터로 전작과 같지만 성능이 향상됐다"는 Meta의 주장을 전하며 회사 발표 수치임을 분명히 했다 ([The Verge](https://www.theverge.com/tech/1059549/meta-announced-a-new-version-of-its-open-weight-model)).
  - 모델 카드: "가중치가 공개돼 있어 안전장치(거절 응답)가 파인튜닝으로 약화·제거될 수 있고, 공개 체크포인트의 평가 결과를 수정된 모델에 그대로 적용해서는 안 된다"고 명시했다 ([Hugging Face](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)).

---

## 3. 짐 판 — NVIDIA 'SuperSONIC' 휴머노이드 기초 모델 공개…전면 오픈소스 예고
- **게시글:** https://x.com/DrJimFan/status/2134010475092566277
- **날짜:** 2026-12-18 (UTC) / 2026-12-19 (KST)

### 인용
> "All I want for Christmas is a humanoid robot that generalizes. 🎄 Meet SuperSonic, a single humanoid foundation model that simply works out of the box, zero-shot, in the wild. We're going to OPEN-source everything, just in time for you to unleash SOTA humanoids in your backyard! SuperSonic gives frontier LLM agents a new faculty: whole-body intelligence."
> — "크리스마스에 갖고 싶은 건 하나뿐, 바로 일반화하는 휴머노이드(humanoid, 사람처럼 두 발로 걷고 두 손으로 조작하는 로봇)"라며 "따로 학습하지 않고 처음 보는 현장에서 바로(제로샷, zero-shot) 작동하는 단일 휴머노이드 기초 모델"이라고 소개했다. "모든 것을 오픈소스로 공개하겠다"며 "프런티어 LLM(대규모 언어 모델) 에이전트에 전신 지능이라는 새 능력을 준다"고 밝혔다.

### 해석
- **배경:** NVIDIA GEAR 연구팀(Zhengyi Luo, Jim Fan, Yuke Zhu 등)이 공개한 SuperSONIC은 휴머노이드 로봇(Unitree G1)에서 걷기·계단 오르기·문 열기·물건 줍기 같은 '이동+조작(loco-manipulation)'을 하나의 정책으로 묶은 모델이다. 50Hz로 전신 관절을 제어하는 System 0, 카메라 입력으로 앞으로 1.6초(80스텝)의 동작을 예측하는 System 1, 여러 기술을 이어 붙이는 에이전트 층으로 나뉜다. 학습에는 Isaac Lab(엔비디아의 로봇 학습·시뮬레이션 환경)에서 256개 GPU로 동시에 52만 4,288개 환경을 돌린 강화학습(RL, Reinforcement Learning, 보상 신호로 행동을 개선하는 학습)과 정책을 조금씩 안전하게 바꾸는 PPO(Proximal Policy Optimization) 알고리즘, G1 원격 조작 실데이터가 쓰였고, 인식·제어 전체가 로봇 등에 얹은 Jetson Thor(엔비디아의 로봇 탑재용 임베디드 컴퓨터)에서 돈다.
- **행간:** 프로젝트 페이지가 내세운 숫자는 탁자·바닥·10개 위치 줍기 성공률 94%·78%·87%, 목표 지점 놓기 88%, 문·서랍 열기 78%(105회), 학습에서 보지 못한 두 방의 내비게이션 97%(184회 중 178회), 야외 계단 97.2%(176개 계단 중 171개), 넘어졌을 때 스스로 일어서기 40/40회(앞선 SONIC 컨트롤러는 0/40)다. 이 모델이 공개되면 G1 같은 휴머노이드 위에서 누구나 전신 제어 에이전트를 실험할 수 있는 기준점이 생긴다.
- **업계 영향:** NVIDIA가 'System 0(전신 제어)–System 1(지각 정책)–LLM 에이전트'를 층으로 나누고 시뮬레이션·실데이터·재토큰화 파이프라인을 함께 공개하면, 휴머노이드 소프트웨어 생태계의 '공통 기초 모델' 경쟁이 빨라질 전망이다.

### 논조·다른 시각
- **논조:** "제로샷, 야생에서(in the wild)"를 강조한 데모 영상 중심의 자신감 있는 발표다.
- **논조 점검:** 가장 큰 한계는 **아직 코드와 가중치가 풀리지 않았다**는 점이다. 프로젝트 페이지는 "SuperSONIC을 오픈소스로 내놓고 태블릿 앱을 공개할 것"이라고 미래형으로만 밝혔고, The Defiant는 "모델 다운로드도, 공개 날짜도 없다"고 짚었다. 성공률 수치도 NVIDIA 자체 평가이고, 각 시도마다 사람 도움 없이 최대 두 번의 재시도가 허용됐으며 실험실과 야외 조건이 섞여 있다. 로봇도 Unitree G1·Jetson Thor 조합으로 한정된다.
- **다른 시각:**
  - The Defiant: "프로젝트 페이지는 기술 보고서만 링크하고 모델 다운로드는 제공하지 않는다. 코드가 아직 준비 전"이라고 보도했다 ([The Defiant](https://thedefiant.io/frontier/ai/nvidia-unveils-supersonic-humanoid-ai-code-still-to-come)).
  - Neural Daily News: "연구진은 오픈소스 가중치·코드·태블릿 인터페이스의 정확한 공개 날짜를 밝히지 않았다"고 전했다 ([Neural Daily News](https://neuraldailynews.com/nvidia-unveils-supersonic-open-source-humanoid-foundation-model.html)).
  - 프로젝트 페이지: "각 시도는 사람 도움 없이 최대 두 번의 재시도를 허용했다"고 명시해, 성공률을 읽는 조건을 밝혔다 ([NVIDIA GEAR / SuperSONIC](https://nvlabs.github.io/SuperSONIC/)).

---

## 4. 사티아 나델라 — Microsoft, 포스트양자 암호 전환 2029→2027년 말로 앞당겨
- **게시글:** https://x.com/satyanadella/status/2133971370824650921
- **날짜:** 2026-12-18 (UTC) / 2026-12-19 (KST)

### 인용
> "As we advance the AI frontier, we must advance safety and security with equal urgency. That's why we're accelerating our transition to post-quantum cryptography for our critical products and services by the end of 2027 and helping our customers do the same."
> — "AI 최전선을 넓히는 만큼 안전과 보안도 같은 긴급성으로 나아가야 한다"며, 핵심 제품·서비스의 포스트양자 암호(PQC, Post-Quantum Cryptography, 양자컴퓨터 공격에도 견디도록 설계한 암호) 전환 시한을 **2027년 말**로 앞당기고 고객도 같은 전환을 하도록 돕겠다고 밝혔다.

### 해석
- **배경:** Microsoft CTO(부CISO) Mark Russinovich는 같은 날 보안 블로그에서 목표를 2029년에서 2027년 말로 당긴다고 공식화했다. 이유는 양자컴퓨터의 진전뿐 아니라 **최근 프런티어 AI 연구소의 발견** — AI가 기존(고전) 암호의 수학적 기반을 공격할 새 방법을 찾을 수 있다는 것 — 이다. Microsoft는 기존 암호와 PQC를 함께 쓰는 하이브리드 암호(hybrid cryptography, 고전 암호와 PQC를 함께 쓰는 방식)로 전환하고, 리눅스 재단의 PQCA(Post-Quantum Cryptography Alliance, 포스트양자 암호 전환 연합)에 가입해 '애플리케이션을 고치지 않고도 암호 알고리즘을 바꿀 수 있는' 암호 민첩성 표준을 추진한다. 세부 로드맵은 2027년 1월 말에 공개한다.
- **행간:** 미국 국가안보국(NSA, National Security Agency)은 12월 2일 "즉시 PQC로 전환을 가속하라"는 성명을 냈고, Amazon·Anthropic·Apple·Cloudflare·Google·Meta·OpenAI·Oracle 등이 참여한 공동 성명도 이어졌다. Microsoft는 2025년에는 2033년을, 올해 6월에는 2029년을 말했으니 반년 사이에 두 번 앞당긴 셈이다. NSA는 펌웨어 서명과 루트 오브 트러스트(root of trust, 하드웨어·펌웨어가 신뢰할 수 있는지 판단하는 기준점)처럼 나중에 바꾸기 어려운 곳을 우선하라고 권고했는데, 이는 구매·조달 주기를 바로 건드린다.
- **업계 영향:** '양자컴퓨터가 오면 바꾸자'가 아니라 'AI가 지금 쓰는 암호를 위협하니 당장 바꾸자'는 구도로 넘어가면서, 암호 자산 목록화와 하이브리드 전환, 하드웨어 교체 예산이 대기업·정부 조달의 당면 과제로 올라왔다. Cloudflare는 2029년 목표를 내년 말로 당겼고([WIRED](https://www.wired.com/story/all-hands-on-deck-how-to-understand-the-nsas-and-big-techs-encryption-warnings/)), Microsoft도 2027년 초 암호 인벤토리·PQC 준비 진단 제품을 내놓겠다고 예고했다.

### 논조·다른 시각
- **논조:** AI 발전과 보안을 한 묶음으로 본 위기감이 앞서는 발표다.
- **논조 점검:** "2027년 말까지"는 *핵심 제품·서비스*를 하이브리드 암호로 전환한다는 목표이며, 전체 제품군이나 고객 시스템의 완전 전환을 뜻하지는 않는다. 구체적 범위와 로드맵은 2027년 1월 말에 나오므로 지금은 선언 단계다. 한편 미 정부(국가사이버총괄국(ONCD, Office of the National Cyber Director)·NSA·CISA)는 12월 2일 공동 성명에서 "최근 초지능 모델의 진전은 현재 쓰는 암호에 즉각적이고 광범위한 위협을 주지는 않는다"고 평가했다 — 위험은 실재하지만 '내일 당장 깨지는 것'은 아니라는 균형이 필요하다.
- **다른 시각:**
  - ONCD·NSA·CISA 공동 성명: "최근 초지능(SI) 모델의 진전은 현재 암호에 즉각적이고 광범위한 위협을 제시하지는 않지만, 산업과 정부가 신속히 디지털 인프라를 업그레이드해야 한다"고 밝혔다 ([CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)).
  - Axios: Anthropic이 공개한 "포스트양자 표준 2종의 수학을 공격할 이론적 방법"은 독립 암호학자들 기준으로 현실 공격보다 훨씬 많은 계산이 필요해 "현재의 온라인 보안은 그대로"라고 짚었다 ([Axios](https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning)).
  - Reuters: NSA의 경고가 "알려진 것 외에 더 중대한 발견이 있다는 신호"로 읽히는 한편, 발견의 내용과 주체는 아직 공개되지 않았다고 전했다 ([Reuters](https://www.reuters.com/5f374b32b07b/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/)).

---

## 5. 기예르모 라우흐 — Vercel 보안 리뷰, 첫 6주에 취약점 11만 건 수정…"27,000건은 치명적·높음"
- **게시글:** https://x.com/rauchg/status/2134027907999887617
- **날짜:** 2026-12-18 (UTC) / 2026-12-19 (KST)

### 인용
> "In its first 6 weeks, Vercel Security Review has fixed 110,000+ vulnerabilities. Of which 27,000 were critical or high. The biggest W here is that we're preventing vulnerabilities from being shipped in the first place. Our ambition is to help you build perfect software"
> — "출시 6주 만에 Vercel Security Review가 11만 건 넘는 취약점을 고쳤고 그중 2만 7천 건이 치명적이거나 높은 등급"이라며, "가장 큰 성과는 취약점이 출시되기 전에 막는 것"이라고 밝혔다.

### 해석
- **배경:** Vercel Security Review는 11월 초 공개 베타로 나온 Vercel Agent 기능이다. 연결된 GitHub 저장소에 푸시가 들어올 때마다 변경분을 검사해 보안 대시보드·PR(Pull Request, 코드 변경을 합쳐 달라는 요청) 코멘트·CLI(Command-Line Interface, 글자 명령으로 조작하는 터미널 방식)로 결과를 보여 주고, 팀이 허용하면 Vercel Agent가 수정안을 검증해 푸시할 수 있다. 12월 15일에는 기본 브랜치 전체를 주기적으로 훑는 '예약 딥 스캔'도 추가됐다.
- **행간:** 초기 숫자와 대비하면 규모가 읽힌다. 라우흐는 11월 5일 24시간 만에 6,817건(치명·높음 580건), 11월 10일 첫 주에 57,897건(치명·높음 6,029건, 에이전트가 14,665건 수정)을 공개했다. 첫 주 5만 8천 건에서 6주 11만 건으로, 남은 5주 동안의 증가분은 약 5만 2천 건(하루 평균 약 1,500건) — 첫 주 하루 평균(약 8,300건)의 5분의 1 수준으로 발생 속도는 크게 줄었다(추정: 새로 켠 팀들의 코드에 쌓여 있던 취약점이 첫 주에 몰려 나왔을 가능성).
- **업계 영향:** '코드를 올리기 전에 AI 에이전트가 보안 리뷰를 통과시킨다'는 흐름은 개발자 보안 시장을 '취약점 스캐너'에서 '상시 리뷰+자동 수정'으로 옮겨 놓고 있다. 다만 검사는 소스 코드만 본다는 한계가 분명해, 런타임·침투 테스트·설계 리뷰를 대체한다고 보기는 어렵다.

### 논조·다른 시각
- **논조:** 숫자와 속도를 앞세운 제품 성과 홍보 톤이다.
- **논조 점검:** 11만 건은 Vercel이 자체 집계한 수치이고, '치명적·높음' 등급은 각 취약점에 AI가 붙인 것이다. 11월 10일에는 "발견 57,897건 중 14,665건을 에이전트가 수정"이었는데 이번에는 "고쳤다(fixed)"로 표현이 바뀌었고, 유형별 분류·재수정률·실제 악용 가능성 내역은 공개되지 않았다. Vercel 문서도 "소스 코드를 분석하는 것이지 보안 감사가 아니고, 런타임·침투 테스트를 하지 않으며 취약점이 없다고 보장하지 않는다"고 못 박는다.
- **다른 시각:**
  - The Specialty News: "수치는 Vercel 자체 집계로 유형별 분류가 없고 모든 심각도는 AI가 생성한다"고 짚었고, 첫 주에 발견한 것의 약 4분의 1만 이미 고쳐진 상태였다고 정리했다 ([The Specialty News](https://thespecialtynews.com/article/vercel-security-review-flags-6029-serious-flaws)).
  - LinkedIn 댓글(라우흐 게시글): "한 주에 5만 7천 건은 탐지가 아니라 분류(triage)의 문제"라며 "치명 6천 건은 무엇이 진짜인지, 누가 패치를 승인할지 결정해야 하는데 대부분의 팀이 여기서 막힌다"고 지적했다 ([LinkedIn](https://www.linkedin.com/posts/rauchg_introducing-vercel-security-review-activity-7525956647379271680-Sj96)).
  - Vercel 문서: "Security Review는 코드를 분석하는 것이지 실행 중인 애플리케이션을 보는 게 아니며, 보안 감사·런타임·침투 테스트를 대신하지 못한다"고 한계를 밝힌다 ([Vercel Docs](https://vercel.com/docs/agent/security-review)).
  - 예상 쟁점: "고쳤다"는 표현에는 자동 수정의 정확성(오탐 수정·회귀 여부)과 취약점 전체 수 대비 실제 수정 비율이 확인되지 않아, 고객사별 실제 감소 효과는 별도 검증이 필요하다.
