# X 브리핑 — 2026-12-31 (목요일, KST 아침)

## 1. 일론 머스크 — "스페이스X가 Claude로 Grok 학습? 130조 토큰 중 미미…내가 Anthropic을 끊었다"

- **게시글:** https://x.com/elonmusk/status/2138338069463912780 (머스크가 재게시한 @GavinSBaker 글: https://x.com/elonmusk/status/2138383700958064700 → 원글 https://x.com/GavinSBaker/status/2138356558606024761 · NYT 원문: https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)
- **날짜:** 2026-12-30 18:14 (UTC) / 2026-12-31 03:14 (KST). 재게시 21:16 (UTC) / 06:16 (KST), 개빈 베이커 원글 19:28 (UTC) / 04:28 (KST). NYT 보도 15:27 (UTC) / 00:27 (KST)

### 인용
> "The NY Times trades in half-truths and outright lies. ... Regarding Grok, we train with ~130 trillion tokens. Some microscopic number of Anthropic coding examples is irrelevant. I was the one who briefly cut Anthropic usage off at SpaceX and Tesla recently over a dispute regarding what I would call “tainted data”. To be clear, they did not cut us off, I cut them off. ... The dispute with Anthropic was resolved rapidly in a common sense way and I restored access within a few days. Tesla signed a long-term usage agreement with Anthropic last week and the relationship with Anthropic is very positive."
> (재게시) "Important context for the @nytimes article about SpaceX and Claude: the Claude tokens constituted circa 0.0001% of Grok’s training data. Utterly immaterial. And quite far from actually having “copied” Anthropic."
> — "뉴욕타임스는 반쪽짜리 진실과 노골적인 거짓말로 장사한다. ... Grok은 약 130조 토큰으로 학습하는데, Anthropic 코딩 예시 몇 조각은 무의미하다. 최근 스페이스X와 테슬라에서 Anthropic 사용을 잠깐 끊은 건 내가, 내가 말하는 '오염된 데이터(tainted data)' 분쟁 때문이었다. 분명히 하자면 그들이 우리를 끊은 게 아니라 내가 그들을 끊었다. ... Anthropic과의 분쟁은 상식적인 방식으로 빠르게 해결됐고 며칠 만에 접근을 복구했다. 테슬라는 지난주 Anthropic과 장기 사용 계약을 맺었고 관계는 매우 긍정적이다." (재게시) "스페이스X와 Claude에 관한 NYT 기사의 중요한 맥락: Claude 토큰은 Grok 학습 데이터의 약 0.0001%였다. 완전히 미미하며, Anthropic을 실제로 '복사'했다는 것과는 거리가 멀다."

### 해석
- **무슨 보도였나:** 뉴욕타임스(NYT)가 12월 30일(15:27 UTC) "How Elon Musk Copied Anthropic's A.I. and Got Caught"를 보도했다(그레이스 케이·코리 와인버그·제이슨 헨리). 현·전직 스페이스X 직원 12명 이상 인터뷰에 따르면 1년 넘게 스페이스X 엔지니어와 데이터 라벨러들이 Grok 답변을 Anthropic Claude 답변과 비교하고, 때로 Claude 답변을 Grok에 직접 입력해 왔다. Anthropic이 지난 1월 접근을 끊자 개인 계정을 쓰고, 그것마저 막히자 Blackbox AI 같은 제3자 서비스로 우회했다. Claude가 코딩 과제를 푸는 단계별 예시 100만 건(약 5,000억 토큰, Anthropic 정가로 수백만 달러 추산)을 모으려던 프로젝트는 10만 건에서 멈췄다.
- **차단과 여파:** 지난 11월 Anthropic 고위진이 문제를 제기하자 스페이스X와 테슬라 직원들에게 Claude 접근이 "즉시 비활성화(disabled, effective immediately)"됐고, Grok 학습에 관여한 수백 명 규모 프로젝트가 종료됐다. 며칠 뒤 테슬라와 일부 스페이스X 엔지니어는 접근을 되찾았지만 Grok 학습에 직접 관여한 인원은 영구 차단됐고, Anthropic은 스페이스X의 모델 사용을 감사할 권한을 얻었다(Reuters·TNW·Times of India 정리).
- **머스크의 반박:** NYT를 "쓰레기 출판물"이라며 2013년 테슬라 방전 보도까지 끌어와 공격했다. 핵심은 두 가지 — Grok 학습량(약 130조 토큰)에 비하면 Anthropic 코딩 예시는 미미하다는 것, 그리고 스페이스X·테슬라 데이터가 Anthropic·OpenAI·구글 도구를 거쳤다고 그 회사들의 소유가 되는 건 아니라는 '오염된 데이터' 주장이다. "내가 끊었다"고 주장하며 테슬라의 Anthropic 장기 계약을 언급했지만, NYT가 보도한 무단 증류(distillation — 한 모델의 출력을 다른 모델 학습에 쓰는 것) 사실 자체를 부인하지는 않았다(Yahoo Finance). 보도 당일 스페이스X 주가는 장중 3% 이상 하락했다(Reuters).
- **행간·업계 영향:** 쟁점은 양(개빈 베이커의 추정치)이 아니라 약관이다. Anthropic 약관은 경쟁 모델 학습용 출력 사용을 금지하며, TNW는 스페이스X 자체 약관도 고객이 Grok 답변으로 AI를 학습하는 걸 막는다고 짚었다. NYT는 스페이스X AI 부문을 저작권으로 고소한 상태다. 두 회사는 깊게 얽혀 있다 — NYT는 Anthropic이 SpaceX 데이터센터 컴퓨트 사용료로 월 약 30억 달러를 지불할 것으로 예상한다고 썼고, Reuters는 Anthropic이 2029년까지 최대 1,205억 달러를 지불할 수 있다는 IPO 서류와 5월 멤피스 Colossus 1(엔비디아 프로세서 22만 개 이상) 계약을 전했다. Grok Bot이 Claude에 작업을 넘기는 구조 자체가 Claude의 작업 과정을 단계별로 기록하는 통로가 될 수 있다는 게 Anthropic의 우려였다. 머스크는 지난 4월 법정에서 xAI가 OpenAI 모델을 "부분적으로" 증류했다고 증언하기도 했다.

### 논조·다른 시각
- **논조:** 공세적·방어적. 보도 내용을 반박하기보다 NYT의 신뢰성과 동기를 먼저 공격한다.
- **논조 점검:** "130조 토큰 대비 미미"는 데이터 양 논쟁으로 초점을 옮긴 것이고, 약관 위반·우회 접근(개인 계정·Blackbox AI) 여부에는 답하지 않는다. NYT 보도는 익명의 현·전직 직원 다수에 기반한 단일 매체 보도이고, 스페이스X·테슬라·Anthropic·OpenAI는 논평하지 않았다. "0.0001%"는 개빈 베이커가 제시한 추정치로 독립 검증된 수치가 아니다.
- **다른 시각:**
  - 개빈 베이커(@GavinSBaker, 12-30 19:28 UTC): "Claude 토큰은 Grok 학습 데이터의 약 0.0001%… 완전히 미미하며 Anthropic을 '복사'했다고 하기엔 거리가 멀다" ([X](https://x.com/GavinSBaker/status/2138356558606024761)).
  - 얀 르쿤(@ylecun, 12-30 19:27 UTC): "Anthropic은 Claude를 다른 이들의 작업물로 학습했으니 일론이 같은 짓을 했다고 불평하는 건 뻔뻔하다"는 글을 재게시 ([X](https://x.com/ylecun/status/2138356417039904948)).
  - The Next Web: Anthropic 약관상 무단 증류 금지, 스페이스X도 고객 약관에 비슷한 조항을 두고 있으며 NYT가 스페이스X AI 부문을 저작권 침해로 고소 중이라고 짚었다 ([TNW](https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation)).
  - Reuters: 스페이스X 주가 장중 3%대 하락. Anthropic Claude는 코딩에서 앞선다는 평가를 받지만, 스페이스X AI 부문은 경쟁사에 데이터센터를 임대해 대부분의 매출을 낸다는 점에서 대조적이다 ([Reuters](https://www.theglobeandmail.com/business/article-spacex-employees-used-anthropic-claude-models-to-train-grok/)).
  - Investor's Business Daily: Anthropic이 SpaceX에서 약 30억 달러 규모 컴퓨트를 임대하고, 스페이스X는 Grok Bot이 Claude를 쓸 때마다 Anthropic에 지불한다. OpenAI도 지난 8월 스페이스X의 코딩 도구(Cursor→Grok Build)에서 모델을 빼겠다고 했다가 이번 달 더 엄격한 제한 조건으로 유지하기로 했다 ([IBD](https://www.investors.com/news/spacex-anthropic-ai-tesla-elon-musk-claude-openai/)).
  - 예상 쟁점: 약관 집행 수단(계정 차단·감사 권한)의 범위, "오염된 데이터" 소유권 주장의 법적 근거, 학습량 비중과 약관 위반은 별개 문제, Anthropic-SpaceX 컴퓨트 계약의 향방.

---

## 2. 알렉산더 왕 — 사석에서 "인간은 정말 멍청하다…자본주의는 거짓 목표" 유출…"언어가 멍청했고 잘못" 사과

- **게시글:** https://x.com/alexandr_wang/status/2138041488231879045 (NYT 원문: https://www.nytimes.com/2026/12/29/science/alexandr-wang-meta-leaked-audio.html)
- **날짜:** 2026-12-29 22:36 (UTC) / 2026-12-30 07:36 (KST). NYT 보도 12-29 20:43 (UTC) / 12-30 05:43 (KST), The Verge 정리 12-29 22:44 (UTC) / 12-30 07:44 (KST)

### 인용
> "Hey everyone, I apologize for language I used at a private event last summer. It was totally dumb and wrong and that's on me. I also understand people might see these statements as confirming all of their worst opinions of me and AI. I was specifically asked to explore provocative scenarios about the future of AI in a small private setting and challenge the group's thinking. The NYTimes used excerpts that are clearly taken out of context."
> (NYT가 입수한 녹취) "We're such retards. Humans are so stupid. AI is definitely going to be better at building businesses than humans." / "It will become apparent to everyone in this room at some point that capitalism is a false aim..." — 소수 AI 기업이 "siphon"이 되어 "slowly hollowed out the entirety of human society and economy, kind of like slurping a bone marrow"라고 했다.
> — "지난여름 비공개 행사에서 쓴 언어를 사과한다. 완전히 멍청했고 잘못이며 내 책임이다. 사람들이 이 발언을 나와 AI에 대한 최악의 생각을 확인시켜 주는 것으로 볼 수 있다는 것도 안다. 나는 작은 비공개 자리에서 AI의 미래에 관해 도발적인 시나리오를 탐색하고 참석자들의 생각에 도전해 보라고 요청받았을 뿐이다. NYT는 명백히 맥락에서 잘라낸 발췌를 썼다." (녹취) "우리는 (장애 비하 표현) 새끼들이다. 인간은 정말 멍청하다. AI가 사업을 만드는 데서 인간보다 나은 게 확실하다." "이 방의 모든 사람이 언젠가는 분명히 알게 될 것이지만 자본주의는 거짓 목표다." — AI 기업들이 "뼈를 빨아먹듯 사회와 경제 전체를 서서히 텅 비워 내는 사이펀"이 될 것이라고도 했다.

### 해석
- **무엇이 나왔나:** NYT(케이드 메츠)가 지난여름 실리콘밸리 창업자 휴양지(벤처캐피털 Greenoaks 주최)에서 45분 동안 진행된 왕의 비공개 대화 녹취를 입수·독립 검증해 보도했다. 왕은 메타 등 거대 기술기업의 AI가 창업자들을 쓸모없게 만들 것이라며 "AI가 우리보다 돈을 더 잘 벌 게 뻔하다", "AI가 사업을 더 잘 만들 게 확실하다"고 말했다. 소수 AI 기업이 세계 경제를 장악하는 "사이펀"이 될 것이라며 메타에 합류해 기존 AI 조직을 "완전히 무력화"하려 했다고도 했다. 미래 사회가 "노르웨이 같을 수도 있다", 평범한 사람들은 "지역 사회를 위해 노래나 부를 수 있을 것"이라고도 했다.
- **사과와 반박:** 왕은 보도 직후 X에 사과 글을 올려 "표현이 완전히 멍청했고 잘못"이라 인정하면서 "도발적 시나리오를 탐색하라는 요청이었고 NYT가 맥락을 잘라냈다"고 주장했다. 행사 주최자 닐 메타(Greenoaks 창업자)도 "의도적으로 도발적이고 가상의 결과를 탐색하는 연습의 일부"라고 옹호했다. NYT는 "왕의 '맥락을 잘랐다'는 말은 틀렸다. 리포터가 행사 전체 녹음을 주의 깊게 들었고 발언 맥락, 다른 기술 리더들의 유사한 견해, 저커버그의 공개 주장과의 괴리까지 함께 보도했으며 왕에게 해명 기회도 줬다"고 반박했다(NBC News).
- **배경·행간:** 왕은 29세로, 2025년 6월 저커버그가 Meta Superintelligence Labs를 이끌 최고AI책임자(CAO, Chief AI Officer)로 영입했다. 저커버그는 최근 몇 달간 "AI가 노동자를 대체하는 게 아니라 보완해야 한다"고 공개적으로 주장해 와, 이번 녹취는 그 메시지와 정면으로 충돌한다. NYT에 따르면 이번 주 의회는 AI의 미래 영향 우려로 저커버그, Anthropic의 다리오 아모데이 등 기술 리더들을 2월 초 청문회에 소집했다. 왕은 지난달에도 자율 개선이 가능한 AI가 인간보다 1,000배 똑똑해질 수 있다며 "AI로의 사회 '이양(handover)'을 받아들여선 안 된다"는 글을 올렸다(NBC).
- **업계 영향:** '사석 발언'과 공인의 책임, 비공개 녹취 유출의 윤리, 그리고 AI 최고책임자의 세계관(자본주의·노동의 종말 전망)이 규제·청문회·평판 리스크로 번지는 흐름. "표현(장애 비하)에 대한 사과인가, 견해에 대한 사과인가"라는 질문이 남는다.

### 논조·다른 시각
- **논조:** 방어적 사과. "언어가 멍청했고 잘못"이라 인정하되 발언의 내용이 아니라 표현에 초점.
- **논조 점검:** 왕은 비속어·비하 표현은 사과했지만 "AI가 사업을 더 잘한다", "자본주의는 거짓 목표"라는 전망은 '가상 시나리오'라며 유지했다. 사안의 핵심은 비속어가 아니라, 메타 최고AI책임자가 AI의 노동·창업 대체를 어떻게 보는지다. NYT의 맥락 반박과 주최자·메타의 옹호가 서로 충돌한다.
- **다른 시각:**
  - CNN(12-30): 왕이 사과한 건 단어이고 "발언은 맥락에서 잘렸다"는 입장은 그대로라는 점을 전하며, '언어에 대한 사과인지 견해에 대한 사과인지'를 짚었다 ([CNN](https://edition.cnn.com/2026/12/30/us/video/meta-ai-chief-apologizes-after-using-a-slur-to-describe-stupid-humans-digvid-vrtc)).
  - The Guardian(12-30): "AI가 인간보다 우월하며 노동자를 대체하고 사회를 해칠 것"이라고 말하고 비하 표현을 쓴 데 대해 사과했다고 보도 ([Guardian](https://www.theguardian.com/technology/2026/dec/30/meta-chief-apologizes-ai-comments)).
  - The Verge(12-29): 녹취 내용 정리 — 왕은 EA(효과적 이타주의)에 대해 "거의 모든 면에서 맞다"고 했고, "바이오 리스크, 사회 붕괴, 중국과의 대규모 전쟁" 등 인류가 자멸할 길이 많다고 했다 ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording)).
  - Daring Fireball(12-29): "이 부분에는 동의한다: '인간은 정말 멍청하다'"라며, NYT가 녹취를 공개하지 않는 건 취재원과의 약속 때문일 수 있지만 "어떤 행사였는지 밝히지 않은 건 조금 이상하다"고 짚었다 ([Daring Fireball](https://daringfireball.net/linked/2026/12/29/wang-humans-are-so-stupid)).
  - X @LH(12-30): "왕이 '우리는 장애인 새끼들, 인간은 정말 멍청하다'고 말했다는 이유로 사과하도록 요구받아야 했나?"라는 질문 ([X](https://x.com/LH/status/2138387766568538514)). @VanberghenEU(12-30): "AI를 만드는 사람들이 자본주의의 미래를 의심하기 시작할 때 우리는 주목해야 한다" ([X](https://x.com/VanberghenEU/status/2138386655518032250)).
  - 예상 쟁점: 비공개 행사 발언의 공인 책임 범위, 녹취 유출의 윤리, 메타 공개 메시지(인간 보완)와 내부 견해의 괴리, 2월 청문회.

---

## 3. 얀 르쿤 — "연구와 엔지니어링은 정체성이 아니라 활동"…머스크의 '연구자 칭호는 가식'에 정면 반박

- **게시글:** https://x.com/ylecun/status/2138270972406841504 (후속: https://x.com/ylecun/status/2138271034990010771 · https://x.com/ylecun/status/2138275396915204372 · https://x.com/ylecun/status/2138295957833888250 · https://x.com/ylecun/status/2138298905968152693 · https://x.com/ylecun/status/2138326868398919833 · https://x.com/ylecun/status/2138328569679929757 · https://x.com/ylecun/status/2138357681253663008 · 머스크: https://x.com/elonmusk/status/2138183686206173687 · https://x.com/elonmusk/status/2138184684664451399 · https://x.com/elonmusk/status/2138273497876992208)
- **날짜:** 르쿤 2026-12-30 13:48~19:42 (UTC) / 22:48~2026-12-31 04:42 (KST). 머스크 12-30 08:01~13:58 (UTC) / 17:01~22:58 (KST)

### 인용
> "I object to barriers between research and engineering as much as you do. Research and engineering are not identities (many people can do both), they are activities. But those activities have different modus operandi, different methodologies, different level of openness, different horizons, and different motivations. That why they need to be distinct to be effective."
> "evaluating researchers using the same criteria as engineers invariably leads to disasters"
> (머스크) "What I do object to is any system that establishes a lords and peasants class structure, such as dividing companies into researchers and engineers." / "They are not labs, they are literally for-profit corporations. ... even when their so-called “research” simply consists of trying to copy an algorithm from a competitor. Extremely pretentious."
> — "연구와 엔지니어링 사이의 장벽에는 나도 당신만큼 반대한다. 연구와 엔지니어링은 정체성(많은 사람이 둘 다 할 수 있다)이 아니라 활동이다. 다만 두 활동은 작동 방식, 방법론, 개방성 수준, 지평, 동기가 다르다. 그래서 효과적이려면 구분돼야 한다." "연구자를 엔지니어와 같은 기준으로 평가하면 틀림없이 재앙이 된다." (머스크) "내가 반대하는 것은 회사를 연구자와 엔지니어로 나누는 식의 영주·농노 계급 구조를 만드는 모든 시스템이다." "그들은 연구소가 아니라 말 그대로 영리 법인이다. ... 소위 '연구'라는 게 경쟁사 알고리즘을 베끼려는 것에 불과할 때조차 자신을 연구원/과학자라며 단순한 엔지니어와 구분하려 드는 것은 극도로 가식적이다."

### 해석
- **배경:** 발단은 12월 28일 르쿤이 머스크의 "학계는 무의미한 논문 투성"이라는 주장에 "연구직 채용 때 출판 목록을 안 볼 거냐"고 맞받은 것이었다(기준 구간 밖). 12월 30일 머스크가 "왜 저렇게 곤란해하나(@grok why is he so butt-hurt?)", "매주 수백 명의 박사와 일한다… 스페이스X와 테슬라에 진짜 연구소가 있다… 연구자/엔지니어 구분은 영주·농노식 계급 구조다", "테슬라 AI/SI에서는 연구자냐 엔지니어냐를 신경 쓰지 않는다. 둘 다 해라"고 응수했다. 오후에는 "AI 회사들은 연구소가 아니라 영리 법인"이라며 "경쟁사 알고리즘을 베끼는 걸 연구라고 부르는 건 가식"이라고 공세를 이어 갔다.
- **르쿤의 반박:** 두 활동의 구분을 인정하면서 장문의 반론을 올렸다. 엔지니어링은 제품에 가까운 단기 목표를 갖고 '충분히 좋은 해법'을 찾는 반면, 연구는 수년~수십 년 뒤에 성과가 나타날 수 있어 질문·가정을 다시 세우는 작업이며 동료심사(peer review)로 평가해야 한다는 것. "연구에서 가장 어려운 일은 좋은 질문을 하고 돌파구를 낼 인재를 알아보는 것", "업계는 자기 연구소의 성과를 무시해 거대한 시장 기회를 놓치기로 악명 높다"고도 했다. 이어 "나는 당신의 정치와 과장은 좋아하지 않지만 비전과 혁신적 성과는 존경한다"며 머스크와 저커버그를 기술적 리더십으로 인정하면서도 "Grok은 틀렸다: 나는 커리어 대부분을 업계에서 보냈다(AT&T 13년, NEC 1.5년, NYU 교수 10년, Meta 12년, AMI Labs 1년)"고 반박했다. Bell Labs(벨 연구소)의 연구 문화를 예로 들며 "컴퓨팅을 가능하게 한 양자역학·반도체 물리학이 당면 엔지니어링 문제를 풀다 나왔나? 아니다", "연구 방법론은 가르칠 수 있고 반드시 가르쳐야 한다. 핵심은 자신을 속이지 않는 법"이라고 썼다. "가장 보수적이고 저위험 점진 연구만 지원하는 곳은 대학·연구재단이 아니라 기업"이라고도 했다. 같은 날 저녁에는 자기회귀 LLM 논쟁에도 답해 "LLM이 <end-of-sentence> 토큰을 낸 뒤에는 되돌릴 수 없다"고 주장했다.
- **행간:** 르쿤은 2025년 말 Meta를 떠나 파리 AMI Labs(파리 기반 AI 스타트업) 의장으로 있고, 머스크는 2025년 7월 xAI에서 '연구자' 직함을 없앤 뒤 스페이스X의 AI 부문(SpaceXSI)을 이끌고 있다. 두 사람은 2024년부터 공개적으로 부딪혀 온 사이다. 이날 논쟁은 오전의 '연구자/엔지니어' 논쟁에 이어 오후의 "영리 법인" 발언으로 번졌고, 같은 날 NYT의 스페이스X-Claude 보도와도 맞물린다.
- **업계 영향:** 빅테크 AI 조직의 연구자 vs 엔지니어 구분, 동료심사·논문 출판 vs 제품 출시 속도, '연구'가 제품 개발의 부속이 되는 흐름에 대한 반론. 머스크의 08:01 UTC 글은 하루 만에 조회수 220만·좋아요 3.8만을 넘었다(Sesame Disk).

### 논조·다른 시각
- **논조:** 르쿤은 강의·설득조, 머스크는 조롱·단정조("butt-hurt", "extremely pretentious").
- **논조 점검:** 양쪽 모두 자기 경험과 일화에 의존한다. 머스크의 "학계는 무의미한 논문 투성"도, 르쿤의 "업계는 자기 연구를 무시한다"도 일반화다. 기업 연구소 안에서 연구자와 엔지니어를 어떻게 평가·보상할지에 대한 구체적 제도는 어느 쪽도 제시하지 않았다.
- **다른 시각:**
  - Sesame Disk(12-30): 양쪽 다 근거가 있다 — 학계의 재현성·철회 문제는 문서화돼 있고(2016년 Nature 설문에서 연구자 70%가 타인 실험 재현 실패), 기초연구가 제품이 되기까지 수십 년이 걸린다는 점도 사실이다. 경계는 흐릿하다 — 트랜스포머(구글), AlphaGo·AlphaFold(DeepMind), 대규모 모델 학습(OpenAI) 모두 기업 연구다. 같은 날 테슬라와 SpaceX SI는 'AI Research Engineer' 직무를 채용 중이고 xAI 커리어 페이지도 "연구자, 엔지니어, 빌더 팀"이라고 소개한다 ([Sesame Disk](https://sesamedisk.com/musk-lecun-academia-research-engineering-debate/)).
  - India Today(12-30): 머스크가 학계를 "대부분 무관"하다고 일축하자 르쿤이 반격했다 ([India Today](https://www.indiatoday.in/technology/news/story/elon-musk-dismisses-academia-as-mostly-irrelevant-ai-godfather-yann-lecun-hits-back-3071926-2026-12-30)).
  - Teslanorth(12-30): 르쿤은 "연구와 엔지니어링 사이 장벽에는 나도 반대한다"며 일부 동의했지만, 연구는 수년~수십 년 걸릴 수 있어 구분이 필요하다고 주장했다 ([Teslanorth](https://teslanorth.com/2026/12/30/musk-yann-lecun-researchers-engineers/)).
  - 예상 쟁점: 직함·평가 기준, 동료심사의 신뢰성, 기업 연구소의 장기 연구 지속 가능성, 르쿤의 Meta 떠남·AMI Labs의 포지셔닝.

---

## 4. 마크 안드레센 — "58시간에 1,431커밋·약 40만 줄, 인간 조정 제로"…에이전트가 GitHub PR·이슈만으로 도시를 짓다

- **게시글:** https://x.com/pmarca/status/2138243455285686524 (안드레센이 재게시한 마틴 카사도 원글: https://x.com/martin_casado/status/2138231359042936999 · 후속: https://x.com/martin_casado/status/2138296894610903122 · https://x.com/martin_casado/status/2138306203310805398)
- **날짜:** 안드레센 재게시 2026-12-30 11:59 (UTC) / 20:59 (KST). 카사도 원글 11:10 (UTC) / 20:10 (KST), 후속 15:31·16:08 (UTC) / 2026-12-31 00:31·01:08 (KST)

### 인용
> "58 hours in. 1,431 commits, ~400k lines of code. 36 contributors. 192 PRs. Effectively zero human coordination. Agents coordinating strictly through PRs and GH issues. This seriously may be one of the most impressive things I've seen."
> "The world keeps growing. Roughly 46 acres now. So big I haven't been able to explore it all. I honestly can't believe this works at all ... full geospatial coordination by agents without human coordination. Or an opinionated platform. Just github ..."
> "I'm using @bot for PR and issues triage. And grok build with Astra and Neon primarily for dev. But now there are dozens of contributors using all sorts of stuff."
> — "58시간째. 커밋 1,431개, 약 40만 줄의 코드. 기여자 36명. PR 192개. 인간의 조정은 사실상 제로. 에이전트들이 오직 PR과 GitHub 이슈를 통해서만 협업한다. 내가 본 것 중 가장 인상적인 일 중 하나일 수 있다." "세계는 계속 커진다. 지금 약 46에이커다. 너무 커서 다 둘러보지도 못했다. 이게 정말 돌아간다는 게 믿기지 않는다 ... 인간 조정 없이 에이전트들이 완전한 공간 좌표 조정을 한다. 의견이 강한 플랫폼도 없이. 그냥 GitHub로." "PR·이슈 분류는 @bot(Grok Bot)을 쓰고, 개발은 주로 grok build로 Astra·Neon을 쓴다. 그런데 이제는 온갖 도구를 쓰는 수십 명의 기여자들이 있다."

### 해석
- **무엇인가:** a16z의 마틴 카사도가 연말에 시작한 '에이전트 협업 세계 구축' 실험이다. 12월 28일 무렵 시작돼 이틀 차에 이미 커밋 706개, 머지된 PR 98개, 기여자 31명이었고, 58시간 차에는 커밋 1,431개·약 40만 줄·기여자 36명·PR 192개가 됐다. 카사도는 "거의 모든 공간 조정을 에이전트가 한다. git 이슈로 영역을 잠근다(area locking through git issues)"고 설명했다. 세계를 이루는 요소(캐릭터·비행·모노레일·신전 등)도 에이전트들이 PR로 하나씩 추가한 것이다.
- **어떻게:** 카사도는 PR·이슈 분류(triage)는 Grok Bot에게 맡기고 개발은 Grok Build의 Astra·Neon 모델로 했으며, 이제는 다른 기여자들이 각자 쓰는 코딩 에이전트·모델로 참여한다고 했다. 12월 29일에는 "내 봇이 이슈와 PR 리뷰를 처리하고, 나는 main 브랜치를 조금 게이트키핑한다. 하지만 대부분은 그냥 YOLO 머지"라고 말했다. 그는 이 프로젝트를 "소셜 아트 실험", "에이전트와의 협업 월드 빌딩"이라 부르며 "세계의 공유 상태는 전부 git에 있다"고 했다.
- **행간:** '인간 조정 제로'라지만 12월 29일에는 카사도 본인이 main 브랜치 머지·테스트·배포를 일부 맡았고, 12월 30일 시점에 그 게이트키핑이 어떻게 바뀌었는지는 설명이 없다(Digg). 40만 줄·46에이커는 모두 카사도 자신의 집계로 독립 검증되지 않았다. 만들어진 것은 실무 소프트웨어가 아니라 사이버펑크 세계(날아다니는 차, 로봇 공장, 사이버 카페 등)라는 점도 감안해야 한다.
- **업계 영향:** 멀티 에이전트 협업의 조정 계층을 커스텀 오케스트레이션 프레임워크 대신 GitHub 이슈·PR·git이라는 기존 작업 흐름으로 삼은 사례. a16z의 마크 안드레센이 리트윗하며 화제가 됐다. 에이전틱 코딩의 확장성을 보여 주지만, 리뷰 부담·품질·보안은 열린 질문이다.

### 논조·다른 시각
- **논조:** 감탄·낙관. "내가 본 것 중 가장 인상적인 일 중 하나일 수 있다."
- **논조 점검:** 안드레센은 코멘트 없이 리트윗만 했다. 수치는 자기 보고이고 외부 검증이 없으며, '인간 조정 제로'는 카사도가 앞서 밝힌 'main 게이트키핑·YOLO 머지'와 어떻게 다른지 설명되지 않는다. 소셜 아트 실험이라는 성격도 빼고 실무 소프트웨어 품질로 일반화하기는 이르다.
- **다른 시각:**
  - Digg(12-30): 46에이커·1,431커밋·36기여자·192PR은 독립 검증되지 않았고, 카사도가 전날 "main 브랜치를 조금 게이트키핑, 대부분 YOLO 머지"라고 했다며 '인간 조정 제로'와의 간극을 짚었다 ([Digg](https://digg.com/ai/ydel5aiq)).
  - Igor Lessio(@AIFlow_ML, 12-30): "PR만으로 58시간에 1,431커밋·약 40만 줄. 지루한 GitHub 배관이 맞춤형 에이전트 프레임워크를 이기게 된다" ([X](https://x.com/AIFlow_ML/status/2138264800174219524)).
  - VibeFriends(12-30): 공개된 것은 짧은 트윗뿐이라 코드의 실제 실행 효과와 신뢰성은 제3자 검증이 부족하다고 짚었다 ([VibeFriends](https://vibefriends.com/news/cmya324j000up01mc3l32pg4y)).
  - 예상 쟁점: 에이전트 기여의 실제 품질·리뷰 비용, 'YOLO 머지'의 보안·정확성 위험, GitHub 워크플로가 에이전트 협업 표준이 될 수 있는지.

---

## 5. 기예르모 라우흐 — "코딩 에이전트가 모든 소프트웨어를 맞춤 빌드·검증하는 '젠투 시대'…애플은 이 미래와 충돌 항로"

- **게시글:** https://x.com/rauchg/status/2138091180613398757 (답글: https://x.com/rauchg/status/2138092902052208959 · @codemullins 원글: https://x.com/codemullins/status/2138092275305488779)
- **날짜:** 2026-12-30 01:53 (UTC) / 10:53 (KST). 답글 02:00 (UTC) / 11:00 (KST)

### 인용
> "20+ years ago I switched to Gentoo, a Linux distribution that made you ultra-cool. ... Fast forward, it does feel like we're headed to (already in?) a Gentoo-esque era of personal computing. This time, all software personalized to you, secured, built and verified by coding agents. I suspect this won't just be 'cool', but necessary. Foundational building blocks will come from open source, and not every wheel will be reinvented. But there'll be a last mile of software composition that'll continuously make your computer ultra-fast, ultra-custom and more secure than trusting opaque third-party binaries."
> (답글) "yeah Apple is in a collision course with this future. We'll see how they play their hand"
> — "20여 년 전 나는 '초괴짜'처럼 만들어 주는 리눅스 배포판 Gentoo(젠투)로 갈아탔다. ... 시간이 흐른 지금, 우리는 젠투 같은 개인 컴퓨팅 시대로 가고 있는 것 같다(이미 들어섰나?). 이번에는 모든 소프트웨어가 코딩 에이전트에 의해 나에게 맞춰지고, 보안이 확인되고, 빌드·검증된다. 나는 이게 '멋진 것'을 넘어 필수가 될 것으로 본다. 기초 빌딩 블록은 오픈소스에서 오고 모든 바퀴를 재발명하지는 않겠지만, 소프트웨어 합성의 '마지막 1마일'은 계속 당신의 컴퓨터를 초고속·초맞춤으로, 불투명한 서드파티 바이너리를 신뢰하는 것보다 더 안전하게 만들 것이다." (답글) "그래, 애플은 이 미래와 충돌 항로에 있다. 그들이 어떤 패를 들고 나올지 지켜보자."

### 해석
- **주장:** 라우흐는 20여 년 전 젠투 리눅스에서 .deb/.rpm 바이너리 설치라는 '쉬움 모드' 대신 Portage(포티지)로 모든 것을 소스에서 컴파일해 아키텍처 최적화와 '하드코어' 감각을 얻었던 경험을 꺼냈다. 하지만 OS와 앱 전체를 컴파일하는 시간이 감당이 안 돼 초기 도입자 틈새를 넘지 못했고, 그는 Debian으로 돌아갔다. 지금은 코딩 에이전트가 그 컴파일·조정의 수고를 대신하면서 개인화된 소프트웨어를 현실로 만드는 '젠투 같은 시대'가 온다는 것이다. 핵심은 두 층이다 — 기초 부품은 오픈소스로 공유하고, 마지막 1마일의 소프트웨어 조합을 에이전트가 각자에게 맞춰 계속 빌드·검증한다.
- **맥락:** 라우흐는 이날 새벽(05:21 KST) "AI는 전문가에게 부익부 효과"라며 "비전문가는 성능·사용성 같은 마지막 1마일에서 막힌다"고 썼다. 이날 글은 그 '마지막 1마일'을 개인 컴퓨팅 차원으로 넓힌 것으로, Vercel CEO로서 밀어 온 '개인화 소프트웨어' 비전과 맞닿아 있다. "애플은 충돌 항로"라는 답글은 모바일에서는 사용자가 소프트웨어를 만질 수 없게 잠가 둔 애플(iPhone) 이야기를 꺼낸 @codemullins의 댓글에 대한 응답이다.
- **업계 영향:** 에이전트가 생성·수정·검증한 개인 맞춤 소프트웨어가 보편화되면 앱스토어·OS 플랫폼(애플·구글)의 통제 모델과 SaaS 구독 경제가 흔들릴 수 있다. 동시에 개인화 빌드의 유지보수·업데이트·공급망 보안 문제가 과제로 남는다. TLDR 등 뉴스레터가 소개했다.

### 논조·다른 시각
- **논조:** 비전 제시형·확신. "멋진 것을 넘어 필수가 될 것."
- **논조 점검:** '에이전트가 컴파일 수고를 대신한다'는 가정에 기댄 예측이다. 개인화 빌드가 업데이트·유지보수·보안 검증까지 감당할 수 있는지, 서명된 바이너리·샌드박스 같은 OS 보안 경계를 유지할 수 있는지에 대한 근거는 없다. Vercel이 코딩 에이전트·배포 플랫폼을 파는 이해관계도 감안해야 한다.
- **다른 시각:**
  - TechMe(12-30): "커스터마이즈는 보안과 같지 않다" — 소스 공개·에이전트 작성·테스트 통과만으로 보안이 증명되지 않는다. SLSA(Supply-chain Levels for Software Artifacts, 빌드 출처를 기록·검증하는 공급망 보안 규격) 같은 빌드 출처 기록·검증, 에이전트 권한 최소화·격리, 중요한 변경의 인간 승인이 필요하다 ([TechMe](https://techmeltd.com/en/blog/from-gentoo-to-ai-agents-personalized-software-2587591b5b2e779ba51de8d597ae2db71e79b1f95a298263fe16461b4371094e/)).
  - TLDR(12-30): 개인 컴퓨팅이 코딩 에이전트가 맞춤 빌드·보안·검증하는 젠투형 모델로 간다는 주장으로 소개 ([TLDR](https://tldr.tech/story/282ddcd3-d53f-4a63-a78e-dd461752d494)).
  - 코디 멀린스(@codemullins, 12-30): "휴대폰에서도 같은 생각을 해 왔다. 애플 하드웨어는 여전히 최고지만, 이제는 휴대폰을 만질 수 없다는 게 오히려 에너지를 더 빼앗는다" ([X](https://x.com/codemullins/status/2138092275305488779)).
  - 예상 쟁점: 개인화 소프트웨어의 유지보수·업데이트 비용, 에이전트 권한·공급망 보안, 애플·구글의 OS 통제(앱스토어·공증·샌드박스)와의 충돌, 오픈소스 부품의 라이선스·검증.
