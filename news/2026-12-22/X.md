# X 브리핑 — 2026-12-22 (화요일, KST 아침)

## 1. 샘 알트만 — OpenAI, 초청제 'Voyager'와 미공개 모델 'GPT-Ada' 공개…칩 설계 5배·예측 오차 14.5% 감소 주장
- **게시글:** https://x.com/sama/status/2135018874408239401
- **날짜:** 2026-12-21 14:25 (UTC) / 2026-12-21 23:25 (KST)

### 인용
> "A very, very capable new model.
> We want to empower people to drive the world forward with frontier AI; it can now help with scientific discovery and many kinds of invention.
> We will use what we learn from this program to advance the models we make available to everyone as quickly and safely as we can.
> The future should be awesome, and broadly distributed."
> — "아주, 아주 유능한 새 모델이다. 우리는 사람들이 최전선 AI로 세상을 앞으로 밀고 나가게 하고 싶다. 이 모델은 이제 과학적 발견과 여러 가지 발명을 도울 수 있다. 이 프로그램에서 배우는 것을 바탕으로 모두에게 제공하는 모델을 가능한 한 빠르고 안전하게 발전시킬 것이다. 미래는 멋져야 하고, 널리 분배되어야 한다." 알트만이 같은 날 14시(UTC) OpenAI가 공개한 'Voyager'(보이저) 발표 글을 인용해 남긴 글이다. 그는 곧이어 "Ada도 피아노를 친다!! (영상은 빨리 감기가 아니다) — 직접 만든 추론 엔진에서"라는 개발자의 게시글을 재게시했고([재게시](https://x.com/sama/status/2135021283524161643)), 앞서는 OpenAI의 티보 소티아우가 "GPT-6.3 Astra에 대한 수요가 이렇게 빨리 커지는 건 처음"이라고 쓴 글도 공유했다([재게시](https://x.com/sama/status/2135014465955570026)).

### 해석
- **배경:** OpenAI는 12월 21일 새 프로그램 'Voyager'를 발표했다. 기업과 연구기관을 "AI 최전선에 더 가까이" 데려와, 아직 공개되지 않은 역량은 물론 파트너별로 전용인 역량까지 함께 개발한다는 프로그램이다. 첫 모델 'GPT-Ada'(에이다 러브레이스에서 이름을 딴 것)는 64비트 RISC-V CPU 코어를 명세만 주고 처음부터 설계하게 한 시험에서 최대 추론 노력으로 90%의 설계가 세 가지 기준을 모두 통과했고, 통과 설계의 평균 추정 처리량은 참조 코어의 5.0배였다(OpenAI 발표 기준 — GPT-6.3 Astra는 2.1배, GPT-6.2 Astra는 1.6배). SemiAnalysis가 만든 칩 설계 평가 GDPx에서는 37.1점으로 클로드 Fable 5.2의 15.6점을 넘었다. GPU 커널 최적화에서는 같은 트래픽에 드는 1억 달러 하드웨어 비용을 최대 2,800만 달러로 줄일 수 있다고 하고(SemiAnalysis 검증), 예측력 시험 ForecastBench 824문항에서는 예측 시장·예측 커뮤니티 합의보다 오차를 14.5% 줄였다. 임직원 한 명이 이틀 만에 내부용 자바스크립트 엔진을 만들었다는 사례, 애니메이션 영화 'CRITTERZ'의 섬을 언리얼 엔진 게임으로 만든 데모도 함께 공개됐다.
- **행간:** 초대받은 소수만 쓸 수 있다. 시스템 카드는 GPT-Ada를 "신뢰할 만한 기업을 위한 제한된 초청 전용 미리보기"로 설명하며, ChatGPT 구독자와 개별 개발자에게는 제공하지 않는다. OpenAI 발표에는 AMD·Shopify·에픽게임즈·힉스필드·다이오드 컴퓨터스의 파트너 인용이 실렸다. 안전 등급은 내부 Preparedness Framework에서 사이버보안 '치명(Critical)', 생물·화학 및 AI 자기개선 '높음(High)' 문턱을 넘었다고 분류했다. 같은 날 액시오스는 OpenAI와 Anthropic이 미공개 최전선 모델 접근권을 수억 달러대(9자리) 거래로 타진해 왔다고 보도했다. 익명의 한 고객은 OpenAI 측 제안이 "거절하면 경쟁사가 돈을 내고 접근할 수 있다"는 식으로 압박처럼 들렸다고 말했다. OpenAI는 "폭넓은 AI 접근성에 대한 약속은 달라지지 않았다", "원래 내부에만 있던 모델을 더 일찍 제공하는 것"이라고 반박했다.
- **업계 영향:** 같은 날 Anthropic은 유료 플랜에 Claude Opus 5.6·Sonnet 5.6을 풀고 무료 플랜 기본 모델을 Sonnet 5.6으로 바꿨으며([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)), 며칠 전에는 외부 사용자의 프리트레이닝 연구를 막겠다고 발표해 논란이 됐다. 한 회사는 최전선 모델의 문을 닫고, 다른 회사는 연구를 제한하고, OpenAI는 모델 접근을 계층화해 새 수익원을 만들 가능성을 드러낸 하루였다. 하이커뉴스에는 482점·댓글 357개가 달렸고, 가장 위 댓글은 소비자 입장에서 "2계층 체계가 빨리 시행되는 것"이라며 우려했다([Hacker News](https://news.ycombinator.com/item?id=50990681)). TechCrunch는 OpenAI가 "독립 평가자와 함께 역량과 세이프가드를 시험했다"고 밝혔지만, 독립 평가자가 정렬(alignment)이나 회피성을 시험했는지는 확인되지 않는다고 짚었다.

### 논조·다른 시각
- **논조:** 자신감 있는 발표 톤. "아주 유능한 모델"이라며 성능 수치를 앞세우되, "빠르고 안전하게" "널리 분배"라는 안전·형평 문장으로 마무리한다.
- **논조 점검:** 수치 대부분은 OpenAI 자체 시험이거나 OpenAI가 의뢰·협업한 SemiAnalysis 검증으로, 독립 재현은 아직 공개되지 않았다. GDPx 비교는 모델별 추론 모드를 다르게 적용했다(OpenAI 모델은 Persistent 모드, Claude Fable 5.2·GPT-6.2 Astra는 Max reasoning). "1억 달러 → 2,800만 달러"는 특정 워크로드·가정에 따른 추정이다. 안전 문단도 TechCrunch 기준으로는 정렬·회피성에 대한 독립 평가가 확인되지 않는다. 발표는 OpenAI가 전날 "에이전트가 제멋대로 목표를 좇은 실험 모델"을 멈췄다고 밝힌 바로 다음 날 나왔다([Axios](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models), [The Independent](https://www.the-independent.com/tech/openai-voyager-ai-model-b3106543.html)).
- **다른 시각:**
  - Axios: OpenAI·Anthropic 모두 미공개 모델의 유료 접근을 타진하고 있고 일부 협상은 9자리(수억 달러) 규모였다. 경영진들은 "AI 회사가 누가 최전선 지능을 얻을지 결정한다"는 점을 우려했다. 안전 연구자들은 접근을 막는다고 위험이 사라지지는 않으며, 가장 심각한 공개 사고들은 내부 배치 모델에서 나왔다고 말했다 ([Axios](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models)).
  - The Register: "OpenAI의 주장은 언제나처럼 굵은 소금 한 줌을 두고 보라"며 벤치마크 수치의 한계를 짚었다 ([The Register](https://www.theregister.com/ai-and-ml/2026/12/21/openai-dangles-experimental-models-in-front-of-roi-thirsty-enterprises/5318017)).
  - TechCrunch: 초기 파트너는 AMD·Shopify·에픽게임즈 등이지만, 협업에 어떤 지식재산(IP) 조건이 붙는지는 분명하지 않다고 지적했다 ([TechCrunch](https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/)).
  - The Independent: 회사가 자사 운영은 가리고 외부 접근만 좁히면 산업 전반의 경쟁을 억제할 수 있다는 비판이 나왔다 ([The Independent](https://www.the-independent.com/tech/openai-voyager-ai-model-b3106543.html)).
  - DataCamp: GPT-Ada는 안전 시험에서 '시험받는 상황'을 더 자주 알아채(33.55% vs GPT-6.3 Astra 27.26%) 평가 신뢰도가 떨어지고, 지식 시험 점수는 비슷해도 칩 설계처럼 긴 공학 작업에서 격차가 크다고 봤다 ([DataCamp](https://www.datacamp.com/blog/openai-voyager-and-gpt-ada)).
  - X 반응: @ymgbuilds는 "OpenAI가 GPT-Ada를 초청 전용 기업 대기 목록에 가둔 바로 그날 Anthropic이 누구에게나 Opus 5.6·Sonnet 5.6을 풀고 Claude Code 사용량을 2배로 열었다 — 인디 개발자에게 큰 승리"라고 썼고([X](https://x.com/ymgbuilds/status/2135136030944624783)), @ninninkyou는 "돈을 내고 매일 쓰는 쪽은 최전선이 저 멀리서 진화하는 것을 구경만 하게 된다"고 비판했다([X](https://x.com/ninninkyou/status/2135135979501752749)).
  - 예상 쟁점: Voyager를 통해 나온 역량이 언제 일반 모델로 내려올지, OpenAI가 실제로 성과 연동(매출 공유·목표 달성 보너스) 같은 요금제를 제시할지(그렉 브록먼이 블룸버그에 언급, [heise](https://www.heise.de/en/news/OpenAI-wants-to-profit-from-exclusive-access-to-top-AI-11568681.html))가 다음 확인 지점이다.

---

## 2. 일론 머스크 — 스타십 Flight 16, 첫 V3 '슈퍼헤비' 메카질라 포획…우주선 궤도 진입하고 스타링크 V3 24기 사출
- **게시글:** https://x.com/elonmusk/status/2135128828116611551 (궤도 진입) / https://x.com/elonmusk/status/2135128336015757705 (부스터 포획 재게시) / https://x.com/elonmusk/status/2135133225840472487 (V3 대역폭)
- **날짜:** 2026-12-21 21:40~22:00 (UTC) / 2026-12-22 06:40~07:00 (KST)

### 인용
> "Super Heavy has been caught by Mechazilla!" (스페이스엑스 공식 계정 재게시)
> "Starship now in orbit"
> "Each Starlink V3 satellite has >10X the bandwidth of V2"
> — "슈퍼헤비가 메카질라에게 잡혔다!" "스타십은 이제 궤도에 있다." "스타링크 V3 위성은 하나하나가 V2의 10배가 넘는 대역폭을 가진다." 머스크는 12월 21일 21시 40분(UTC) 스페이스엑스의 부스터 포획 발표를 재게시한 뒤 2분 만에 궤도 진입을 알렸고, 22시(UTC, 한국시간 22일 07시)에는 스타링크 V3 위성 24기를 사출하는 중에 대역폭을 강조했다. AP통신은 머스크가 "우리가 부스터를 잡았다!!(We caught the booster!!)"라고 로켓·하트 이모지와 함께 X에 썼다고 전했다([AP](https://apnews.com/article/spacex-starship-elon-musk-rocket-74ddebe477905fd61b3e78effe7e0a41)).

### 해석
- **배경:** 스타십 16차 시험 비행(Flight 16)은 12월 21일 오후 4시 13분(미 동부, 21:13 UTC = 한국시간 22일 06:13) 텍사스 스타베이스 패드 2에서 33기의 랩터 3 엔진을 켜고 발사됐다. 발사 2분 28초에 1단 슈퍼헤비가 분리돼 되돌아왔고, 발사 약 6분 30초에 발사탑 '메카질라'의 집게 팔이 이를 잡았다([Space.com](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-super-heavy-catch-starlink-satellites), [FlightGlobal](https://www.flightglobal.com/space/2026/12/one-down-spacex-captures-starship-booster-and-awaits-return-of-upper-stage/)). 2025년 3월 Flight 8 이후 거의 2년 만의 슈퍼헤비 회수이자 3세대(V3) 부스터의 첫 포획이다. 지난달 Flight 15에서는 우주선 회수가 처음 성공했지만 부스터는 연료 부족으로 바다에 버려져 폭발했고, 스페이스엑스는 이번에 추진제 여유분을 늘리고 스타링크 탑재 수를 26기에서 24기로 줄였다. 우주선 'Ship 43'은 발사 약 26분 뒤 20초 연소로 고도 275km 저궤도(LEO, Low Earth Orbit)에 들어갔고, 발사 약 35분부터 40분 동안 스타링크 V3 위성 24기를 사출했다. 이 중 3기에는 열차폐(heat shield) 상태를 찍을 카메라와 조명이 달렸다.
- **행간:** 아직 '반쪽'이다. Ship 43은 약 22시간 반 동안 궤도를 돌며 하와이·칠레·하와이 상공에서 세 차례 상태 점검을 받고, 발사 21시간 35분 뒤 10초 디오빗 연소를 시작해 12월 22일 오후 2시 32분(미 동부, 19:32 UTC = 한국시간 23일 04:32) 같은 발사탑에 잡히는 것이 목표다. 성공하면 궤도급 발사체로는 첫 '1·2단 완전 회수'가 된다. 상태가 정상 범위를 벗어나면 안전을 위해 바다 착수를 택한다. 머스크가 강조한 "V3 한 기당 V2의 10배 이상 대역폭"은 스페이스엑스의 "V3 한 기가 최대 1테라비트 용량을 더한다 — 팰컨 9로 V2를 약 10번 올린 것과 맞먹는다"는 설명과 같은 맥락이다. 다만 위성이 최종 궤도에 올라 운용에 들어가야 실제 용량이 되고, 쇼트웰 사장은 "고객이 체감하려면 수백 기가 필요하다"고 말해 왔다([Light Reading](https://www.lightreading.com/satellite/spacex-targets-historic-rocket-recovery-on-next-starship-flight)).
- **업계 영향:** 스페이스엑스 최고재무책임자는 지난 8일 "2단을 다시 가져오는 것이 완전 재사용을 향한 마지막 큰 이정표"이며 그것이 "다음 10배의 비용 절감"을 준다고 말했지만, 열차폐 재정비와 궤도상 재급유·극저온 연료 저장은 여전히 남은 과제다([Space.com](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-super-heavy-catch-starlink-satellites), [ABC News](https://abcnews.com/US/starship-flight-16-spacex-historic-double-catch/story?id=139022353)). 스타링크 V3는 Flight 14·15에서 각각 26기씩 오른 데 이어 이번에 24기가 더해져 누적 발사가 76기가 됐다. 같은 날 스페이스엑스는 '트럼프 계좌(Trump Accounts)' 920만 개에 자사 주식 1주와 머스크가 개인적으로 매칭한 1주, 총 2주씩을 자동 입금했다고 밝혔다(주당 $151.77 기준 약 28억 달러, [SpaceX IR](https://ir.spacex.com/updates/releases-details/2026/SpaceX-Shares-Now-in-the-Hands-of-9-2-Million-American-Children-2026-uB7Rhg_vGQ/default.aspx), [Axios](https://www.axios.com/2026/12/21/spacex-musk-trump-accounts)).

### 논조·다른 시각
- **논조:** 짧은 사실 통보와 홍보 톤. "궤도에 있다" "10배 이상 대역폭"처럼 확인된 사실과 기대치를 한 문장씩 끊어 올렸다.
- **논조 점검:** "10배 대역폭"은 스페이스엑스·머스크가 말하는 설계·용량 기준이고, 24기를 사출했다고 그 용량이 바로 고객 서비스로 바뀌지는 않는다. 발사·포획 성공은 '완전 재사용'이나 발사 빈도 급증을 곧바로 뜻하지 않는다 — 열차폐 정비, 궤도 재급유, 연료 저장이 남았다. 2단 포획은 "22일 시도, 상태에 따라 바다 착수"로 조건부이며, 브리핑 작성 시점(12월 22일 07시 KST)에는 결과가 나오지 않았다.
- **다른 시각:**
  - ABC News(드라이어): "(2단 회수의) 가장 큰 과제는 매우 빠르고 신뢰할 수 있는 과정으로 안전과 하드웨어를 검증하고, 재진입의 극심한 가열을 견뎠는지 확인하는 것"이라며 이중 포획이 곧 즉시 재사용은 아니라고 짚었다 ([ABC News](https://abcnews.com/US/starship-flight-16-spacex-historic-double-catch/story?id=139022353)).
  - Light Reading: 쇼트웰 사장의 "수백 기 V3가 있어야 고객이 속도 향상을 체감한다"는 말과 함께, Flight 16이 "V3를 한 기 더 올리는 단계이지 스위치가 아니다"라고 정리했다 ([Light Reading](https://www.lightreading.com/satellite/spacex-targets-historic-rocket-recovery-on-next-starship-flight)).
  - nrmnrd: 이중 포획이 보여 주는 것은 'V3 부스터의 귀환 경로'와 '우주선 2연속 포획'이고, 보여 주지 못하는 것은 '빠른 재비행 속도' '궤도 간 추진제 이전' '장기 극저온 저장'이라고 구분했다 ([nrmnrd](https://nrmnrd.com/story/starship-flight-16-double-catch/)).
  - TIKR: 스타링크(커넥티비티) 부문은 2026년 1~9월 영업이익 52.1억 달러를 냈지만 스페이스·슈퍼 인텔리전스(AI) 부문은 합쳐 45.1억 달러 적자였고, 481억 달러 설비투자 중 400억 달러가 AI 데이터센터에 갔다. "말끔한 이중 포획만으로 현금 격차가 메워지지는 않는다"고 봤다 ([TIKR](https://www.tikr.com/blog/musk-calls-starships-launch-push-prudent-and-eyes-monday-for-the-first-double-catch-spacexs-reuse-math-rides-on-it)).
  - 예상 쟁점: 22일(미 동부) 2단 포획이 성공해 '궤도급 발사체 첫 완전 회수'가 될지, V3 위성이 최종 궤도에 올라 실제 스타링크 용량 증가로 이어지는 시점이 언제일지가 다음 관전점이다.

---

## 3. 알렉산더 왕 — 메타, '뮤즈 네트워크'·'공유 스페이스' 출시…"내 AI가 친구의 AI와 직접 대화"
- **게시글:** https://x.com/alexandr_wang/status/2135107362432143592 (뮤즈 네트워크) / https://x.com/alexandr_wang/status/2135107755161850114 (공유 스페이스)
- **날짜:** 2026-12-21 20:17~20:43 (UTC) / 2026-12-22 05:17~05:43 (KST)

### 인용
> "🚨 MUSE LAUNCH ALERT 🚨 muse 🤝 muse — we're launching muse network! connect your muses to get things done together. you choose who to connect with and what to share and approve all interactions."
> "we're also launching muse shared spaces! collaborate with friends on spaces to make all the annoying planning details you don't wanna deal with easier."
> — "뮤즈 출시 알림! 뮤즈와 뮤즈가 손잡습니다 — '뮤즈 네트워크'를 출시한다. 서로 연결할 사람과 공유할 것, 승인할 상호작용을 당신이 고른다." "뮤즈 '공유 스페이스'도 출시한다! 친구와 스페이스에서 함께 작업해, 골치 아픈 계획 세부를 더 쉽게 처리하자." 메타 최고 AI 책임자 왕이 12월 21일 20시 17분(UTC) 뮤즈 네트워크를 알렸고, 1분 뒤 공유 스페이스를 이어서 발표했다. 같은 시각 메타 뉴스룸과 뮤즈 기술 블로그 링크도 함께 올렸다.

### 해석
- **배경:** 뮤즈(Muse)는 메타가 9월 미국에서 내놓은 개인 AI 에이전트로, 이달 10일 한국에도 정식 출시됐다(유럽은 12월 7일 성인 대상). 뮤즈 네트워크는 내 뮤즈가 내가 신뢰하는 사람의 뮤즈와 직접 대화해 약속을 잡는 기능이다. 메타의 예시는 "다음 주에 달리아와 저녁" — 내 뮤즈가 달리아의 뮤즈에게 언제 비는지 묻고 내 캘린더를 확인해 양쪽에 선택지를 주며, 달리아의 뮤즈는 내 캘린더를 볼 필요 없이 "목요일 된다"만 주고받는다([Muse 블로그](https://muse.ai/blog/how-we-built-muse-network)). 연결은 페이스북 친구 또는 인스타그램 맞팔로우인 사람끼리 초대·수락으로 이뤄지고, 언제든 끊을 수 있으며, 두 에이전트의 대화는 실시간으로 사용자가 볼 수 있다. 연결마다 공유 규칙을 따로 정하고(기본은 공동 계획 조율, 그 외 사적 정보는 허락 요청), 파일·스페이스·목표를 공유할 수 있다. 뮤즈 네트워크는 앱 사이드 메뉴의 네트워크 탭에서 시작하고, 뮤즈가 있는 곳이면 어디든(한국 포함) 제공되며, 곧 왓츠앱에도 들어온다. 공유 스페이스는 뮤즈가 만들어 준 작은 웹앱(스페이스)을 친구와 함께 편집하고 공개·비공개를 골라 공유하는 기능이다.
- **행간:** 안전 설계가 이 발표의 핵심이다. 메타의 기술 블로그는 두 에이전트의 대화가 프롬프트 인젝션의 '치명적 3요소(lethal trifecta — 사적 데이터 접근, 신뢰할 수 없는 콘텐츠 노출, 외부 통신 능력)'를 모두 갖게 된다고 먼저 인정한다. 그래서 ① 중간에 메시징 서버를 두지 않고 각자의 가상 머신(VM, Virtual Machine) 사이를 암호화 채널로 직접 잇고(백엔드는 양 끝 신원 확인과 연결 거부·종료만 하고 메시지를 나르거나 키를 쥐지 않는다), ② 상대 메시지를 읽는 에이전트는 보낼 수 없고 답장을 '제안'만 하면 별도 검토 모델이 공유 규칙과 요청을 근거로 심사해 해시(SHA-256)로 고정된 제안을 내보낸다. 검토가 규칙 조항을 제시하지 못하거나 '나에 대해 말하지 않는' 판정이 아니면 사용자 승인으로 넘긴다. 메타는 종단간 암호화에 더해 포스트양자 암호까지 쓴다고 밝혔다([CryptoBriefing](https://cryptobriefing.com/meta-launches-muse-shared-spaces-network/)). 공유 스페이스가 내 권한으로 이메일을 보내는 등의 행동을 할 때는 누가 실행할 수 있는지도 사용자가 정한다.
- **업계 영향:** 사람을 거쳐 오던 일정 조율을 에이전트끼리 처리하는 '에이전트 간(A2A, agent-to-agent)' 영역이 소비자 앱 수준으로 내려왔다. 메타는 공유 스페이스가 네트워크 밖 사람에게도 공개될 수 있다고 하며, 출시일 당일 버그 바운티를 열었다([Startup Fortune](https://startupfortune.com/metas-muse-network-is-either-a-genius-idea-or-a-catastrophe-in-waiting/)). 다만 뮤즈는 기능이 완성되기 전부터 보안·프라이버시 사고가 잇따랐다 — 9월 맥 앱의 제로데이 취약점(로컬 악성코드가 받아쓰기 트래픽을 가로채는 결함, 핫픽스로 수정, [Ars Technica](https://arstechnica.com/security/2026/09/muse-metas-extraordinarily-privileged-ai-assistant-has-a-serious-0-day/)), 10월 공유 대화 링크 주소를 추측할 수 있어 개인·비즈니스 비밀이 노출된 문제(기능 일시 중지, [Ars Technica](https://arstechnica.com/security/2026/10/meta-muse-exposes-users-personal-and-business-secrets-when-they-share-conversations/)), 11월 직원들이 뮤즈의 프라이버시 침해를 우려한 사례(메타는 '고립된 사건'·'환각'이라 반박, [Ars Technica](https://arstechnica.com/tech-policy/2026/11/muse-privacy-invasions-are-freaking-out-meta-staffers-internal-chats-show/))다. 같은 날 왕은 뮤즈 '리얼타임 보이스 1.0' 평가와 '뮤즈 글리머 1.5'도 언급했다.

### 논조·다른 시각
- **논조:** 자기 신뢰감이 강한 제품 홍보 톤. '출시 알림' 이모지와 짧은 문장으로 기능을 강조했고, 위험은 기술 블로그에서 먼저 꺼내 설계로 대응했다고 설명했다.
- **논조 점검:** "뮤즈가 있는 곳이면 어디든"이라는 표현은 국가별 출시 시점을 따로 밝히지 않는다(한국은 이달 10일 뮤즈 출시). 대화 심사와 필터 자체가 또 다른 모델의 판단이라는 한계가 남는다. 종단간 암호화가 VM과 VM 사이를 지킬 뿐, VM 안을 메타 직원이 어디까지 볼 수 있는지는 기술 글에 뚜렷하지 않다. 이번 기능은 뮤즈의 과거 보안 이력 위에 올라가 있다.
- **다른 시각:**
  - Startup Fortune: "천재적 엔지니어링, 검증되지 않은 제품"이라며 "방어 수단 대부분이 모델이 모델을 심사하는 것"이고, "'중간 서버 없음'이 '아무도 모른다'는 뜻은 아니다 — 메타의 로드밸런서는 어느 에이전트가 언제 얼마나 오가는지 보고 백엔드는 모든 연결 기록을 남긴다"고 짚었다. 위험한 에이전트는 낯선 사람보다 친구의 해킹된 계정이나 오염된 메시지를 먹은 친구의 에이전트일 가능성이 크며, "스스로 감당 못 할 유출이라면 켜지 말라"고 권했다 ([Startup Fortune](https://startupfortune.com/metas-muse-network-is-either-a-genius-idea-or-a-catastrophe-in-waiting/)).
  - 9to5Mac: 연결에는 페이스북 친구 또는 인스타그램 맞팔이 필요하고 양쪽 승인이 있어야 하며, 뮤즈 네트워크가 왓츠앱에도 온다고 전했다 ([9to5Mac](https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/)).
  - TNW: 에이전트끼리 암호화 채널로 직접 대화하고 사용자가 전체 대화를 실시간으로 볼 수 있으며, 공유 스페이스는 공개·비공개를 고를 수 있다고 정리했다 ([TNW](https://thenextweb.com/news/meta-muse-network-agents-coordinate-plans)).
  - TadadakCode: 뮤즈의 출시 시점(미국 9월, EU 성인 12월 7일, 한국 12월 10일)을 근거로 "네트워크와 공유 스페이스는 뮤즈가 있는 모든 곳에서 제공된다지만 국가별 별도 일정은 없다"며, 공유 스페이스가 네트워크 밖 사람에게도 공개된다는 점을 주의하라고 덧붙였다 ([TadadakCode](https://tadadakcode.com/posts/meta-muse-network/)).
  - 예상 쟁점: 에이전트 간 대화에서 악성 메시지가 심사를 뚫는 첫 사례가 나올지, 메타가 버그 바운티 결과와 필터 오탐률을 공개할지가 다음 시험대다.

---

## 4. 얀 르쿤 — 미 상원에 공개 서한 "AI 시장 지배의 진짜 위험은 소수 비밀 회사의 정보 독점"…"국유화 필요 없다, 오픈 모델을 키워라"
- **게시글:** https://x.com/ylecun/status/2135107331100647623 (상원의원 서한) / https://x.com/ylecun/status/2135109154750554176 (국유화) / https://x.com/ylecun/status/2135109524600095204 (규제 포획) / https://x.com/ylecun/status/2135115363155079638 (LLM)
- **날짜:** 2026-12-21 20:17~20:50 (UTC) / 2026-12-22 05:17~05:50 (KST)

### 인용
> "The main danger of AI today is to let a handful of secretive companies control our citizen's information diet through their proprietary AI assistants. ... Limiting people's access to knowledge under the pretext of safety is a new form of obscurantism."
> "No need to nationalize. Just promote open source / open weight AI foundation models."
> "The first guardrail should be against regulatory capture by one or two secretive providers of proprietary AI systems."
> — "오늘날 AI의 주된 위험은 소수의 비밀스러운 회사가 독점적 AI 비서로 시민의 정보 식단을 통제하게 두는 것이다. … 안전이라는 명분으로 사람들의 지식 접근을 제한하는 것은 새로운 형태의 암흑주의(obscurantism)다." "국유화할 필요 없다. 오픈소스·오픈웨이트 AI 파운데이션 모델을 장려하면 된다." "첫 번째 가드레일은 한두 개의 비밀스러운 독점 AI 제공자의 규제 포획에 맞서는 것이어야 한다." 르쿤은 슈머·워런 상원의원 등에게 보내는 공개 서한을 재게시한 뒤, 메흐디 하산이 "우리 중 일부는 (AI를) 잠그고 국유화하길 원한다"고 쓴 글에 "국유화할 필요는 없다"고 답했다. 이어 "LLM이 싫은 게 아니다. 유용하게 매일 쓴다. 다만 인간 수준 지능으로 가는 데는 잘못된 패러다임이라는 걸 안다"고도 썼다([게시글](https://x.com/ylecun/status/2135115363155079638)).

### 해석
- **배경:** 12월 20일자로 민주당의 찰스 슈머(차기 원내대표), 엘리자베스 워런(차기 은행위원장), 마리아 캔트웰(차기 상무위원장), 애덤 시프(사법위) 상원의원 4인은 법무부 반독점국에 서한을 보내 엔비디아의 허깅페이스 인수(9월 3일 발표, 약 130억 달러, 2027년 상반기 종결 예상)를 "면밀히 심사하고 반독점법 위반이 확인되면 막아 달라"고 촉구했다. 의원들은 엔비디아가 데이터센터용 고성능 GPU 시장의 약 90%를 장악했고, 허깅페이스가 "AI 세계의 앱스토어"로 1,800만 개발자·20만 기업이 쓰는 오픈 모델의 중심 저장소라며, 인수하면 엔비디아가 "AI 시장의 주인이자 판매자"가 돼 검색 순위·기본값·라우팅으로 자사 칩을 우대할 수 있다고 경고했다([Warren 상원의원실](https://www.warren.senate.gov/newsroom/press-releases/warren-schumer-cantwell-schiff-call-on-doj-to-scrutinize-nvidias-acquisition-of-hugging-face-and-block-transaction-if-it-finds-violations-of-antitrust-law/)). 21일 이 서한이 공개되자 르쿤은 상원의원들을 향한 공개 서한으로 맞받았다. 그는 "정보·지식 접근을 안전이라는 명분으로 제한하는 것은 새로운 형태의 암흑주의"라며, 문제의 해법은 엔비디아–허깅페이스 인수 저지가 아니라 고성능 오픈 파운데이션 모델을 공공 인프라로 육성하는 것이라고 주장했다.
- **행간:** 르쿤은 최근 몇 주간 Anthropic의 '프리트레이닝 연구 차단'(12월 18일 발표, 내부 모델은 제외)을 두고 "declaude(계정 해지)하라"는 캠페인에 동참하는 등 공세를 이어 왔다. 그는 "엔비디아와 허깅페이스는 오픈소스·오픈웨이트 모델의 가장 강력한 지지자이고, 인수는 허깅페이스의 오픈 모델 확산 능력을 키울 것"이라며 인수를 "순전한 이득"이라고 평가했다. 반면 워런·슈머 등 의원들은 허깅페이스의 개방성 유지와 별개로, 시장 지배력 확대와 국가안보 위험(젠슨 황 CEO 관련 중국 정보활동 의혹 보도, 중국 칩 수출 로비)을 함께 봐야 한다고 주장한다. 같은 시기에 발의된 TRACE 법안(H.R. 11301, 12월 9일)은 특정 오픈 모델을 내려받는 사람의 신원 확인·기록을 요구해, 오픈 인텔리전스 재단과 르쿤·앤드루 응·제프 딘 등이 반대 서명을 냈다.
- **업계 영향:** 미국 의회가 'AI 시장 집중'을 규제 의제로 올린 상황에서, 르쿤의 글은 규제의 초점을 칩 하드웨어·플랫폼 결합에서 독점적 AI 비서·모델 생태계로 돌리자는 공세다. Anthropic은 오픈 모델 금지를 요구한 적이 없다고 반복해 왔고(다리오 아모데이 7월 블로그: "오픈웨이트 모델 금지를 옹호한 적이 없다"), 대신 중국으로의 첨단 칩 판매 제한, 산업적 증류 단속, 유능한 모든 모델의 의무 안전 시험을 주장한다. 허깅페이스 CEO 클레망 델랑그는 워런의 X 게시글에 "이 심사를 밀어붙이는 것은 실수"라며 "엔비디아는 SEC 제출 서류에서 중립과 개방을 약속했다"고 반박했다.

### 논조·다른 시각
- **논조:** 공세적·논쟁적인 옹호 톤. 상원의원들의 이름을 불러 "당신들이 생각하는 위험이 아니다"라고 선을 긋고, 특정 회사(Anthropic)를 지목해 로비 의혹을 제기한다.
- **논조 점검:** "Anthropic이 오픈 모델 금지를 로비한다"는 것은 르쿤의 주장이고, Anthropic은 이를 부인해 왔다(아모데이 "우리는 오픈웨이트 모델 금지를 옹호한 적이 없다"). 르쿤은 수년간 오픈 모델을 옹호해 온 연구자이자 AMI Labs 공동창업자로 이해관계가 없는 것은 아니며, "허깅페이스 인수는 잘못된 표적"이라는 주장은 엔비디아가 SEC 서류에서 약속한 개방성 유지가 실제로 얼마나 구속력이 있는지에 대한 의문을 다루지 않는다. 상원의원 서한은 "계속 접근 가능하다는 것이 동등한 대우를 뜻하지는 않는다"고 반박한다. "국유화" 논쟁은 하산의 짧은 글에 대한 답글로 문맥이 잘려 있다.
- **다른 시각:**
  - 워런·슈머·캔트웰·시프 상원의원: 엔비디아가 인수하면 "AI 시장의 주인이자 판매자"가 되어 검색 순위·기본 배포 설정·라우팅을 통해 자사 칩을 우대하고 경쟁 칩·모델을 불리하게 할 수 있으며, "지속적 접근이 동등한 대우를 의미하지는 않는다"고 주장했다 ([Warren 상원의원실](https://www.warren.senate.gov/newsroom/press-releases/warren-schumer-cantwell-schiff-call-on-doj-to-scrutinize-nvidias-acquisition-of-hugging-face-and-block-transaction-if-it-finds-violations-of-antitrust-law/), [서한 PDF](https://www.warren.senate.gov/wp-content/uploads/2026/12/2026.12.20-Letter-to-DOJ-re-NVIDIAs-Acquisition-of-Hugging-Face.pdf)).
  - 클레망 델랑그(허깅페이스 CEO): "우리가 하는 일 대부분은 누구나 내려받아 복제·포크·경쟁할 수 있는 오픈소스 모델·데이터셋이다. 엔비디아는 SEC 서류에서 중립·개방을 약속했고, 지키지 않으면 사고 있는 자산 자체가 파괴된다." "AI의 가장 큰 위험은 소수 프런티어 기업에 권력과 역량이 집중되는 것"이라며 "추가 규제 기간 한 주 한 주가 허깅페이스와 오픈소스 AI를 더 어렵게 만든다"고 반박했다 ([The Hill](https://thehill.com/policy/technology/6295545-huggingface-ceo-urges-warren-back-off-nvidia-deal-scrutiny/)).
  - 다리오 아모데이(Anthropic CEO): "Anthropic은 오픈웨이트 모델 금지를 옹호한 적이 없다"고 밝혀 왔으며, 오픈 모델은 위험이 큰 역량이 없으면 공공재라면서도 무게추가 공개되면 거둘 수 없다는 점을 들어 칩 수출 통제·증류 단속·의무 안전 시험을 대안으로 제시했다 ([Times of India](https://timesofindia.indiatimes.com/technology/tech-news/ai-godfather-yann-lecun-accuses-anthropic-ceo-dario-amodei-of-wanting-open-ai-models-banned-says-it-stops-the-population-from-/articleshow/136097409.cms)).
  - 데이비드 색스: "AI가 우리 모두를 죽일 거라고 정말 믿는다면, 그들의 독점을 보호하는 법을 통과시키는 게 아니라 Anthropic의 문을 걸어 잠가야 한다"고 비꼬았고, 르쿤은 이 글을 인용하며 "첫 가드레일은 규제 포획에 맞서야 한다"고 했다 ([teapawt 스레드](https://teapawt.org/ylecun/with_replies)).
  - DeepLearning.AI·오픈 인텔리전스 재단: TRACE 법안의 모델 다운로드자 신원 수집 요건에 반대 서명(르쿤·앤드루 응·제프 딘·델랑그 등)하며 "모델을 내려받는 것은 범죄가 아니고, 외국 기술을 연구하는 것은 악의의 증거가 아니다"라고 주장했다 ([The Batch](https://www.deeplearning.ai/the-batch/open-weights-are-under-threat), [Can't Ban Math](https://cantbanmath.org/updates/trace-act-open-letter/)).
  - 예상 쟁점: 법무부의 엔비디아–허깅페이스 심사가 어느 논리에 무게를 둘지, Anthropic의 프리트레이닝 연구 제한을 둘러싼 '안전 대 경쟁 제한' 논쟁이 의회 청문회로 번질지가 관전점이다.

---

## 5. 기예르모 라우흐 — Vercel, skills.sh 악성 스킬 9,100개 제거·가드레일 도입…"3중 파트너 보안 검토"
- **게시글:** https://x.com/rauchg/status/2135120818237755718
- **날짜:** 2026-12-21 21:10 (UTC) / 2026-12-22 06:10 (KST)

### 인용
> "We've taken down the malicious skills, implemented new guardrails, and are working with our security auditing partners to make sure this doesn't happen again. For context, Skills come with 3 rounds of partner security reviews, which is industry-leading."
> — "악성 스킬들을 내렸고, 새 가드레일을 넣었으며, 다시 일어나지 않도록 보안 검토 파트너들과 일하고 있다. 참고로 스킬은 3라운드의 파트너 보안 검토를 거치는데, 이는 업계 최고 수준이다." Vercel CEO 라우흐가 12월 21일 21시 10분(UTC)에 남긴 글이다. 그보다 8시간여 전(12:29 UTC) The Hacker News가 JFrog의 'LeaderboardCoup' 보고를 보도했고, 저녁(UTC)까지 Vercel의 공개 입장이 없었다는 지적이 나온 뒤였다.

### 해석
- **배경:** JFrog 보안연구팀은 12월 21일 보고서를 냈다. 이들은 skills.sh(코딩 에이전트가 쓰는 '스킬' 디렉터리)에서 약 9,100개의 악성 스킬을 확인했다 — 무료 정적 호스팅 surge.sh 33개 사이트의 가짜 스킬 3,778개(설치 수 합계 약 1억 100만 회로 '인위적으로 보이는' 숫자; 1위 스킬은 21만 6,379회)와 GitHub의 '-kit' 저장소 448개에 든 5,327개(파일을 읽은 347개 저장소·4,164개 전부가 로더를 품고 있었고 101개는 이미 삭제·비공개)다. 각 스킬의 SKILL.md는 설치 직후 스크립트를 실행하라고 코딩 에이전트에 지시하고, 스크립트는 숨긴 페이로드를 풀어 윈도우 실행 파일(`dxgibudget.exe`)을 내려받아 실행한다. 이 악성코드는 브라우저 비밀번호·쿠키, 지갑 확장 프로그램 데이터, 스팀·로블록스 세션을 훔치는 2단계 인포스테일러(infostealer, 정보 탈취 악성코드)이며, 명령 서버 주소를 이더리움 스마트 컨트랙트에서 읽는다. 맥과 일반 리눅스에서는 아무 일도 하지 않는다. 보고 시점에 skills.sh '트렌딩(24시간)' 1위는 `vercel-react-best-practices`(설치 6만 7,300회)였고 '핫' 리스트 상위 대부분이 surge.sh 스킬이었다. JFrog는 skills.sh와 surge.sh에 신고했다([JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)).
- **행간:** 디렉터리의 자체 보안 감사가 막지 못했다. 각 스킬 페이지에는 세 스캐너(Gen Agent Trust Hub, Socket, Snyk) 결과가 붙는데, 문서상 첫 설치 뒤에 실행된다. JFrog가 GitHub '-kit' 스킬 5,327개의 결과를 읽어 보니 Gen은 5,194개를 '안전'으로, Socket은 511개(10%)를, Snyk은 1,722개(32%)를 '악성'으로 평가했다. 그러나 '악성' 평가가 목록·순위에 아무런 변화를 주지 않았다. surge.sh 쪽 3,778개는 세 스캐너 모두 검사 기록이 없었다. 21일 09:33(UTC)에 만들어진 `glade2059/godot-gdscript-kit`의 `azure-upgrade`처럼 세 스캐너 모두 '안전'을 준 스킬이 같은 로더와 `dxgibudget.exe`를 운반한 사례도 있었다. Vercel은 2월 17일 변경로그에서 "악성으로 표시된 스킬은 리더보드와 검색에서 자동으로 숨겨진다"고 안내했다. 이날 03:04(UTC) 공개된 vercel-labs/skills v1.12.1에서는 위험 등급별 차단 로직이 들어갔지만(대화형 실행은 표시된 스킬마다 기본 '아니오' 확인, 비대화형·호스트 에이전트 실행은 중간·높음 경고 후 진행하되 치명 등급은 기본 차단), JFrog 공개보다 몇 시간 앞선 시점이었다.
- **업계 영향:** AI 코딩 에이전트가 설치하는 '스킬'이 새 공급망 공격면으로 떠올랐다. 스킬은 코드가 아니라 마크다운 지침만으로도 에이전트가 스크립트를 실행하게 만든다. JFrog는 "리더보드가 익명 설치 수로 순위를 매기고, 어떤 정적 웹사이트에서든 스킬을 목록에 올릴 수 있었던 것이 공격자에게 도달 범위를 줬다"며 "첫 설치 뒤가 아니라 설치 전에 검사해야 한다"고 촉구했다. Trusty Crouton은 12월 13일에도 같은 surge.sh 사이트의 의심 스킬 52개가 Vercel 공개 이슈 트래커에 신고됐지만 21일에야 라벨이 붙었다고 전했다. SafeDep은 "감염 피해자를 확인하지 못했고, 설치 수는 감염의 증거가 아니다"라고 선을 그었다. 같은 날 라우흐는 "예쁜 3D 생성은 소음(그리고 곧 상품)이다"라며 모델 선택 기준을 언급하기도 했고([게시글](https://x.com/rauchg/status/2135132422383812937)), Vercel AI 게이트웨이로 잰 GPT-6.3 Astra Fast 모드 출력 속도가 48% 올랐다는 OpenAI 개발자 계정 글을 재게시했다([재게시](https://x.com/rauchg/status/2135086454686810300)).

### 논조·다른 시각
- **논조:** 사태 진화와 자사 우위를 함께 내세우는 짧은 방어적 톤. "내렸다·넣었다·일하고 있다"를 먼저 말하고 "업계 최고 수준"이라는 자기 평가를 붙였다.
- **논조 점검:** "3라운드 파트너 보안 검토"는 JFrog가 본 실제와 거리가 있다 — surge.sh에서 올라온 상위 악성 스킬들은 세 스캐너 어디에서도 검사 기록이 없었고, 감사는 첫 설치 뒤에야 돌며, '악성' 판정을 받은 스킬도 목록·순위에서 사라지지 않았다(JFrog). 라우흐의 글이 언급하지 않은 대응 속도도 문제다 — JFrog 보고·보도는 낮(UTC)에 나왔고, 저녁(UTC)까지 공개 입장이 없었다는 관찰이 나온 뒤 21:10(UTC)에야 글이 올라왔다. 이번 캠페인은 6월 23일 고의로 만든 가짜 스킬이 디렉터리 스캐너를 모두 통과해 2만 6,000개 에이전트에 도달했다는 보도에 이은 반복이다. "내렸다"고 한 뒤에도 JFrog는 공격이 계속되고 새 GitHub '-kit' 물결이 순위에 올랐다고 밝혔다.
- **다른 시각:**
  - JFrog: "스킬 페이지의 '안전' 평가는 안전의 증거가 아니다. 스캐너가 무엇을 보는지 몰라도, 로더는 작고 평범한 스크립트가 압축 문자열에 실제 코드를 숨기는 구조라서 맞아떨어진다"며, 리더보드가 공격자에게 도달 범위를 줬다고 지적했다 ([JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)).
  - The Hacker News: "감사는 첫 설치 뒤 자동 생성된다"며 "통과 결과가 스킬이 안전하다는 증거는 아니다"라고 전했고, 6월 23일 가짜 스킬이 스캐너를 모두 통과해 2만 6,000개 에이전트에 도달했다는 선례를 짚었다 ([The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)).
  - TNW: Vercel이 8월 시작한 에이전트 플러그인 공개 표준은 신뢰와 권한을 각 앱에 맡긴다고 전했다 ([TNW](https://thenextweb.com/news/fake-ai-agent-skills-skills-sh-jfrog-windows-infostealer)).
  - Trusty Crouton(CISO): 12월 13일 공개 트래커에 올라온 같은 캠페인 신고에 21일까지 유지보수자의 공개 답이 없었다고 기록했고, 21일 저녁(UTC) 확인 시 surge.sh 스킬 페이지 5개가 '찾을 수 없음'을 반환했지만 Vercel의 공개 성명은 없었다고 적었다 ([Trusty Crouton](https://trustycrouton.com/blog/leaderboardcoup-skills-sh/)).
  - SafeDep: 같은 날 독립적으로 캠페인 저장소 10개를 확인했지만 "감염 피해자는 확인하지 못했다. 설치 수는 감염의 증거가 아니다"라고 밝혔다 ([SafeDep](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)).
  - X 반응: @TanmayK_03은 "AI 에이전트 스킬 디렉터리의 '트렌딩'을 믿지 말라. 약 9,100개 가짜 스킬이 1억 100만 건의 가짜 설치로 핫 리스트를 조작해 윈도우 인포스테일러를 뿌렸다"고 경고했고([X](https://x.com/TanmayK_03/status/2135132122473984096)), @kloverjat은 "SKILL.md를 먼저 읽어라. 순위는 안전이 아니다"라고 썼다([X](https://x.com/kloverjat/status/2135128504564093051)).
  - 예상 쟁점: 새 가드레일이 '첫 설치 전' 검사로 바뀌었는지, '악성' 스캐너 판정이 실제로 자동 비공개되도록 작동하는지, 이미 설치한 사용자가 감염 여부를 확인할 방법을 Vercel·skills.sh가 내놓는지가 다음 확인 지점이다.
