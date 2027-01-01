# X 브리핑 — 2027-01-02 (토요일, KST 아침)

## 1. 앤트로픽 라훌 파틸 — "프라이버시 사고 2건 공개 사과…벤더 전수 감사·원칙 공개"

- **게시글:** https://x.com/AnthropicAI/status/2138823724597948788 (도움말 문서 안내: https://x.com/AnthropicAI/status/2138823726552809906 · 도움말 1: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude · 도움말 2: https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)
- **날짜:** 2027-01-01 02:24 (UTC) / 11:24 (KST). 도움말 문서 'Umber Finch' 2026-12-29 (UTC) · 'Sift' 2027-01-01 02:04 (UTC) 갱신. 보도: Reuters/CNBC 14:21 UTC, The Verge 16:56 UTC, Gizmodo 21:46 UTC

### 인용
> "Hi, I am Rahul Patil and I lead engineering here at Anthropic. I've been going deep with the team on all the questions around user privacy and our anti-fraud systems the past few days. It's been a tough process, and we've found some mistakes. I feel those deeply as the head of engineering, and I want to personally apologize for them."
> "We didn't meet that bar on this front - we disclosed two privacy incidents in the past week, you probably read about them somewhere else before you heard from us directly, and we were too slow in our communication with you."
> "We'll publish a set of principles on how we'll operate around user privacy that you can hold us to. ... We're auditing all our vendor relationships right now, and will report any findings. ... We're auditing our own data collection practices and removing anything we don't need ... We're increasing our staffing and infrastructure investments in this area..."
> (도움말) "Sift doesn't need all this data, and we shouldn't have sent it."
> — "(저는) 앤트로픽에서 엔지니어링을 이끄는 라훌 파틸입니다. 지난 며칠간 사용자 프라이버시와 부정거래 방지 시스템에 관한 질문들을 팀과 파고들었습니다. 힘든 과정이었고 실수를 찾았습니다. 엔지니어링 책임자로서 뼈저리게 느끼며 개인적으로 사과드립니다." "우리는 그 기준에 못 미쳤습니다. 지난주 두 건의 프라이버시 사고를 알렸지만, 여러분은 저희에게 직접 듣기 전에 다른 곳에서 먼저 읽었을 것이고 우리의 소통은 너무 느렸습니다." "사용자 프라이버시 운영 원칙을 공개해 여러분이 저희를 견제할 수 있게 하겠습니다. … 모든 벤더 관계를 감사해 결과를 보고하고, 자체 데이터 수집도 감사해 불필요한 것을 없애고… 이 분야 인력과 인프라 투자를 늘리겠습니다." "Sift는 이 데이터를 전부 필요로 하지 않았고, 우리가 보내면 안 됐습니다."

### 해석
- **무엇을 사과했나:** 12월 마지막 주에 터진 두 사건이다. ① **Umber Finch** — 앤트로픽이 12월 15~27일 Claude Desktop에서 Free·Pro·Max·Ultra 계정 중 10% 미만을 대상으로 부정거래 방지 테스트를 돌렸다. 기기 식별자(머신 ID, 하드웨어 시리얼, TPM 공개키 — 기기에서 해시해 전송), 하드웨어(CPU·메모리·GPU·디스크 모델), OS·보안 설정(디스크 암호화·백신 상태), 네트워크 설정(VPN·프록시 여부), 지역 설정(시간대·언어·국가), 원격 접속·기기 관리 여부, 기기 위장 도구 설치 여부 등을 수집했다. 채팅·문서·입력 내용은 읽지 않았다고 밝혔다. 다만 회사는 "테스트에 필요한 범위보다 넓은 코드"였고 "수집하지 않은 데이터에 접근할 수 있었을 수도 있다"고 인정했으며, 테스트 종료·수집 데이터 삭제·코드 제거(스테이블 20.3155.2), iOS·Android 앱의 유사 코드도 껐다고 한다. ② **Sift** — 부정거래 방지 업체 Sift에 채팅·프로젝트·아티팩트 제목이 의도치 않게 전송됐다. 자동 생성 제목은 사용자 프롬프트를 그대로 담을 수 있다. Claude 웹·데스크톱 전 요금제 2024년 6월~2026년 12월, Claude Code on the web 2026년 1~5월, Claude Code on Claude Desktop 2026년 1~12월, Claude Duet 2026년 9~12월이 대상이었고, 프리필 프롬프트가 담길 수 있는 페이지 주소와 위치 권한을 준 모바일 앱(2025년 9월~2026년 7월 출시판)의 기기 위치도 일부 공유됐다. 전체 대화와 API 요청·응답은 아니라고 밝혔고, API·Bedrock·Vertex AI·Foundry·터미널 CLI·서드파티(3P) 모드·정부용은 제외라고 했다.
- **약속:** 파틸은 앤트로픽 CTO이자 엔지니어링 총괄(2025년 10월 CTO로 합류)이다. 이번 주 안에 ① 사용자 프라이버시 원칙 공개, ② 모든 벤더 관계 감사와 결과 보고, ③ 자체 데이터 수집 감사·불필요한 수집 제거, ④ 인력·인프라 투자 확대를 약속했다.
- **행간·업계 영향:** 이번 주 앤트로픽은 Opus 5.6의 과잉 거부·무단 수정 논란에 이어 Umber Finch(12-28 리버스엔지니어링으로 폭로)와 Sift(12-31 연구자 데이비드 벨러미가 로컬 캐시 증거 공개, 보안 업체 Kaamel은 10월에 이미 문서화) 논란의 한가운데 서 있었다. 어제 브리핑의 'Opus 5.6 거부 논란'과 겹치며 개발자 신뢰 회복이 2027년 최대 과제가 됐다. 라우흐는 이날 2027년 예측에서 "앤트로픽이 개발자 신뢰를 되찾을 것"이라고 전망했다. 다만 사과문에는 영향 사용자 수, 삭제 완료 시점, 검증 방법이 없고 "원칙을 곧 공개"라는 약속도 일정이 없다.

### 논조·다른 시각
- **논조:** 사과·수습. "실수를 찾았다", "뼈저리게 느낀다", "소통이 너무 느렸다"며 책임을 인정하는 문체다.
- **논조 점검:** 회사 자체 진술이 대부분이다. "채팅 내용은 읽지 않았다"와 "Sift는 제목 데이터를 학습에 쓰지 않는다"는 앤트로픽·Sift의 보증일 뿐 독립 검증이 없다. Sift 사안은 2년 반·전 요금제에 걸쳐 있으나 영향 사용자 수를 밝히지 않았다. "원칙 공개·전수 감사·인력 확충"은 일정 없는 미래형 약속이다. 파틸의 직함도 글에는 "엔지니어링 리드"로만 적혀 있으나 Reuters·ET는 CTO로 소개한다.
- **다른 시각:**
  - Gizmodo(01-01 21:46 UTC): 비판자들은 사과의 진정성과 연말 밤이라는 시점을 의심했다. Sift 안내 이메일에는 "sorry"·"apologize"가 없었고 Team·Enterprise도 포함됐다는 지적(Jan3 CEO 샘슨 모), Kaamel의 10월 문서화와 벨러미의 캐시 증거를 짚었다 ([Gizmodo](https://gizmodo.com/anthropic-apologizes-for-another-privacy-mishap-while-everyones-celebrating-the-new-year-2000859371)).
  - The Verge(01-01 16:56 UTC): 앤트로픽은 추가 질문에 답하지 않았고, Sift는 학습에 쓰지 않는다고 '보증'했을 뿐이라고 전했다 ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1063985/anthropic-claude-chat-location-data-sift)).
  - Reuters/CNBC(01-01 14:21 UTC): 파틸이 두 사건 후 데이터 수집·벤더 관계 감사를 발표했지만 사건의 성격은 구체적으로 밝히지 않았다고 보도했다 ([CNBC](https://www.cnbc.com/2027/01/01/anthropic-to-audit-data-practices-vendor-ties-after-privacy-incidents.html)).
  - @trq212(앤트로픽 Claude Code 코어, 01-02 04:11 KST): "idk Rahul is CTO (he should have said that explicitly probably) for stuff like this, the buck stops with him — it's like how Tibo was the one who responded to about the codex app git diffs"라며 책임이 CTO에게 있다고 짚었다 ([X](https://x.com/trq212/status/2139076969044332599)).
  - 예상 쟁점: 수집 데이터 삭제의 독립 검증, 영향 사용자 수와 통지 범위(Team·Enterprise 포함 여부), 프라이버시 원칙의 구속력, 재발 방지 대책의 이행 확인.

---

## 2. 노암 브라운 — "2027년 말, 문학상 받을 장편소설을 AI가 혼자 쓴다…9년 전 나와 반대에 건다"

- **게시글:** https://x.com/polynoamial/status/2138761582499000813 (후속: https://x.com/polynoamial/status/2138776525281615925 · 9년 전 AMA 원문: https://www.reddit.com/r/MachineLearning/comments/7jn12v/comment/dr8ptn6/)
- **날짜:** 2026-12-31 22:17 (UTC) / 2027-01-01 07:17 (KST). 후속 23:17 (UTC) / 08:17 (KST)

### 인용
> "9 years ago, during a Reddit AMA, someone asked me what I thought AI wouldn't be able to do within 10 years. I said writing a prize-winning original, thought-provoking novel."
> "A lot has happened in those 9 years. GPT-1 was created, LLMs solved Millennium Prize Problems, and yet these models still can't write such a novel entirely on their own."
> "But with one year left, I'm going to bet against my past self. My 2027 prediction is that by the end of the year, LLMs will be able to write original, thought-provoking, full-length novels entirely on their own that are good enough to win major literary prizes. (Whether a prize committee would actually give an award to such an AI is a separate question.)"
> (후속) "Personally I don't think the models are there yet. I'm just expecting a lot of progress throughout 2027."
> — "9년 전 레딧 AMA에서 '10년 안에 AI가 못 할 것'을 묻자 '상을 받을 독창적이고 생각을 자극하는 소설 쓰기'라고 답했습니다. 그간 GPT-1이 나왔고 LLM이 밀레니엄 문제를 풀었지만, 모델들은 아직 그런 소설을 혼자 쓰지 못합니다. 이제 1년이 남은 지금, 과거의 나와 반대에 걸겠습니다. 2027년 말까지 LLM이 독창적이고 생각을 자극하는 장편소설을 전 과정 혼자 써서 주요 문학상을 받을 만한 수준에 이를 것입니다. (심사위원회가 실제로 그런 AI에 상을 줄지는 별개 문제입니다.)" "(요즘은 AI가 쓴 소설을 더 즐겨 읽는다는 이용자에게) 개인적으로는 아직 모델이 거기까지 왔다고 생각하지 않습니다. 2027년 한 해 동안 큰 진전이 있기를 기대할 뿐입니다."

### 해석
- **누가:** 노암 브라운은 OpenAI 추론 연구원이다. 포커 AI 리브라투스(Libratus)를 만든 연구자로 o-시리즈 추론 모델 연구에 관여해 왔다. 2017년 12월 레딧 머신러닝 AMA에서 "10년 안에 AI가 못 할 일"로 문학상급 장편소설을 꼽았고(게시글에 원문 링크), 9년 뒤 연말에 그 예측을 공개적으로 뒤집었다.
- **주장:** 그동안 GPT-1(2018년)이 나왔고 LLM이 "밀레니엄 문제"를 풀었지만(그의 표현) 장편 소설은 아직 혼자 쓰지 못한다며, 남은 1년 안에 "상을 받을 만한(좋은)" 장편 완성 가능성을 건다. "상을 받을 만하다"와 "심사위원회가 실제로 AI에 상을 준다"는 별개라고 선을 그었다. 같은 스레드에서 독자가 AI 소설을 즐겨 읽는다고 하자 "아직 모델이 거기까지 왔다고 생각하지 않는다"며 2027년의 큰 진전을 기대한다고 답했다.
- **행간·업계 영향:** 장편 창작은 현재 AI의 대표적 약점으로 꼽히는 영역이다. 예측이 맞으면 출판·문학상 심사·저작권·표절 규정 논의가 매체의 표준 문제로 바뀐다. Times Now·TokenPost 등은 이를 부커상 수준의 소설 가능성으로 보도했다. 브라운은 예측의 근거·방법을 제시하지 않았고, 상을 주는 쪽의 판단은 별개라고 남겨 두었다.

### 논조·다른 시각
- **논조:** 겸손한 베팅 전환. "과거의 나와 반대에 걸겠다"면서도 "아직 아니다"라고 유보한다.
- **논조 점검:** 구체적 근거·평가 방법·모델 이름이 없는 개인 예측이다. "LLM이 밀레니엄 문제를 풀었다"는 표현도 어떤 문제인지, 독립 검증이 있었는지 게시글만으로는 확인되지 않는다. '문학상급'의 기준과 AI 작품의 심사 자격은 열려 있다.
- **다른 시각:**
  - Ethan Mollick(와튼스쿨 교수, 01-01 07:48 KST): "This is the most obvious jagged frontier of current AI systems. They are bad at meaningful long-form writing, original plotting, well-rounded characters that are differentiated from each other, decent story arcs & doing non-trite themes. Solving all these would be a big deal."라며 긴 글쓰기·독창적 플롯·입체적 인물·진부하지 않은 주제가 약점이라고 짚었다 ([X](https://x.com/emollick/status/2138769285958815929)).
  - @YisoIA(01-01 23:53 KST): "i think he's still right. AI can write working code in minutes, but its stories and characters still feel flat and samey"라며 회의적인 쪽에 섰다 ([X](https://x.com/YisoIA/status/2139012168200704446)).
  - 보도: Times Now(01-01 16:31 KST), TokenPost(01-01 12:52 KST)가 브라운의 예측과 유보를 함께 소개했다 ([Times Now](https://www.timesnownews.com/technology-science/ai-will-write-entire-novels-without-human-help-by-end-of-2027-says-openai-researcher-article-156746640), [TokenPost](https://www.tokenpost.com/news/technology/84994)).
  - 예상 쟁점: '문학상급'의 판정 기준, AI 단독 창작물의 심사·공개 규정, 장편 평가의 재현성.

---

## 3. 기예르모 라우흐 — "2027년 15가지 예측…소프트웨어는 계속 재작성되고, '개인 소프트웨어'가 SaaS를 대신한다"

- **게시글:** https://x.com/rauchg/status/2138949567148433826 (같은 날 아침 RSI 글: https://x.com/rauchg/status/2138769433577611699 · Grok 5 시각화 글: https://x.com/rauchg/status/2138758428969615707)
- **날짜:** 2027-01-01 10:44 (UTC) / 19:44 (KST). 같은 날 아침 글 07:05~07:49 (KST)

### 인용
> "2027 predictions"
> "▫️ *A lot* of software will be (re)written. Continuously"
> "▫️ Enterprises adopt "personal software" en masse. SaaS declines in favor of agentic deployment platforms that turn every employee's wish into software, securely"
> "▫️ The standard AI harness will dramatically change. We'll look back on today's model harnesses as stupidly static, slow, inefficient. Stay tuned on this one"
> "▫️ Anthropic will re-earn developer trust. They'll open up more and make major public contributions"
> "▫️ Organizations that figure out RSI loops will become 1000x more valuable than those which do not."
> "▫️ As we improve verification techniques and harnesses, *not* tokenmaxxing will be seen as a major liability and failure. Token demand will dramatically increase"
> "▫️ The world will learn open is inevitable and not something you can regulate away. Intelligence sets itself free"
> (아침 글) "This is huge. First model family with the explicit goal of helping you achieve RSI, rather than blocking it. This feels like the thing that defines the AI race."
> — "2027년 예측. ▫️ 많은 소프트웨어가 계속 (다시) 쓰일 것이다. ▫️ 기업은 '개인 소프트웨어'를 대량 도입하고, SaaS는 직원의 요구를 안전하게 소프트웨어로 바꿔 주는 에이전틱 배포 플랫폼으로 대체될 것이다. ▫️ 표준 AI 하네스는 크게 바뀔 것이고 지금의 하네스는 어리석을 만큼 정적이고 느리고 비효율적이었다고 돌아보게 될 것이다. ▫️ 앤트로픽은 개발자 신뢰를 되찾고 더 개방하고 큰 공헌을 할 것이다. ▫️ RSI 루프를 만든 조직은 그렇지 못한 조직보다 1000배 가치 있게 될 것이다. ▫️ 검증 기법과 하네스가 좋아지면 토큰을 아끼는 것(not tokenmaxxing)이 큰 위험·실패로 여겨지고 토큰 수요는 크게 늘 것이다. ▫️ 개방은 불가피하며 규제로 막을 수 없다는 것을 세계가 배울 것이다. 지능은 스스로를 해방한다." "(아침 글) 이건 크다. RSI를 막는 게 아니라 돕는 것을 명시적 목표로 한 첫 모델 패밀리다. AI 경쟁을 정의하는 것이 될 것 같다."

### 해석
- **무엇이 나왔나:** Vercel CEO 기예르모 라우흐가 새해 첫날 15개 항목으로 2027년을 전망했다. 큰 묶음은 ① 소프트웨어 생산·배포: 연중 소프트웨어 재작성, "완벽한 소프트웨어"(해킹 불가·초고속·버그 없음·자기개선) 가능성, 기업의 '개인 소프트웨어' 대량 도입과 SaaS 쇠퇴, 에이전틱 배포 플랫폼, 표준 AI 하네스의 격변, 프로그래밍 언어·타입/이펙트 시스템·컴파일러 혁신 ② AI 경쟁·자본: 코딩이 여전히 주 전장(영상·비전·로보틱스도 코드 문제), RSI 루프를 가진 조직이 1000배 가치, 토큰 절약이 오히려 위험·토큰 수요 급증, AI 활용 능력이 궁극의 엔지니어링 스킬 ③ 인터페이스·개방: OS·브라우저·에이전트의 융합, 사람 입출력 대부분의 에이전틱화, RSI로 AI가 사람처럼 말하게 됨, 지능의 압축·로컬 배포, "개방은 불가피" ④ 사이버전에서 강해져 나옴, 앤트로픽의 개발자 신뢰 회복이다.
- **맥락:** 같은 날 아침 라우흐는 머스크의 Grok 5 글을 인용해 "RSI를 막는 게 아니라 돕는 것을 명시적 목표로 한 첫 모델 패밀리"라며 "AI 경쟁을 정의할 것"이라고 평했고, Grok 5에 Vercel AI Gateway 데이터셋의 실시간 WebGL 시각화를 만들게 한 결과도 공개했다(라이브러리·프레임워크 없이 GPU에서 호버 히트테스트까지 구현). 예측 목록의 'RSI 루프', '토큰 수요 급증', '에이전틱 배포 플랫폼'은 그 연장선이다.
- **행간·업계 영향:** Vercel CEO로서 '개인 소프트웨어'와 에이전틱 배포 플랫폼은 회사 사업과 정확히 겹치고, '토큰 수요 급증'은 사용량 기반 과금(AI Gateway) 사업자 발언이다. 하루 전 앤트로픽 사과(1번 항목)가 나온 날 "앤트로픽이 개발자 신뢰를 되찾을 것"을 넣었다. 15개 모두 수치·근거 없는 개인 전망이다.

### 논조·다른 시각
- **논조:** 낙관·확신. "Perfect software will become feasible", "Intelligence sets itself free" 같은 단정적 표현이 앞선다.
- **논조 점검:** 데이터·검증 수단이 없는 예측 목록이다. "해킹 불가·버그 없는 완벽한 소프트웨어"는 2026년 내내 이어진 AI 생성 코드 보안·공급망 사고와 정면으로 부딪히고, 회사와 고객사에 유리한 항목이 다수다.
- **다른 시각:**
  - @flaviocopes(01-02 04:53 KST): "절반은 매일 보는 것과 이미 같고 나머지 절반은 순수 실리콘밸리 낙관으로 들린다"며 하네스의 격변에는 동의했다 ([X](https://x.com/flaviocopes/status/2139087695238529378)).
  - @j_yunth(01-02 04:39 KST): "사용량으로 돈을 버는 회사 대표가 '토큰 아끼기'가 큰 책임이 된다고 말하는 게 웃기다"고 비꼬았다 ([X](https://x.com/j_yunth/status/2139084030150840771)).
  - @Orionhexing(01-01 19:48 KST): "개인 소프트웨어는 능력이 아니라 권력의 문제 — 누가 무엇을 지을지 결정하는가"라며 다른 각도에서 짚었다 ([X](https://x.com/Orionhexing/status/2138950480831398084)).
  - @guillermoflor(01-01 22:32 KST)가 15개 예측을 정리해 확산시켰고 ([X](https://x.com/guillermoflor/status/2138991800555630716)), 한국어 매체 symbolika는 "근거는 이 게시물 하나뿐"이라며 실제 사용량 데이터와 대조해야 한다고 짚었다 ([symbolika](https://www.symbolika.ai/ai/rauch-2027-ai-predictions/)).
  - 예상 쟁점: '완벽한 소프트웨어'의 현실성, 개방 모델 규제와 안전, 토큰 수요·가격의 실제 추이.

---

## 4. 티보 소티오 — "Codex 유출 데이터 배치 삭제 시작…'오늘 완료'에서 약 5일로 정정"

- **게시글:** https://x.com/thsottiaux/status/2138880492208574536 (전날 '오늘 완료' 답글: https://x.com/thsottiaux/status/2138708920264990785 · 버그 인정 글: https://x.com/thsottiaux/status/2138705110570336332)
- **날짜:** 2027-01-01 06:10 (UTC) / 15:10 (KST). 전날 답글 2026-12-31 18:48 (UTC) / 2027-01-01 03:48 (KST)

### 인용
> "Update on deletion, we've gone through the setup and have started batch deletion. This will take an estimate of 5 days to complete at current pace and we're looking at ways to speed it up."
> (전날) "Data was stored without processing. All data that unintentionally made it to our servers is in the process of being deleted and that deletion will be completed today."
> — "삭제 현황입니다. 준비를 마치고 배치 삭제를 시작했습니다. 현재 속도로는 완료까지 약 5일이 걸릴 것으로 보이며, 더 빠르게 할 방법을 찾고 있습니다." "(전날) 데이터는 처리 없이 보관됐습니다. 실수로 서버에 도달한 모든 데이터는 삭제 중이며 오늘 중 완료됩니다."

### 해석
- **무슨 일:** 어제 브리핑에서 다룬 OpenAI Codex 데스크톱 앱의 로컬 Git diff 무단 전송 사고의 후속이다. 소티오는 12월 31일 "실수로 서버에 도달한 모든 데이터는 삭제 중이며 오늘 중 완료된다"고 했으나, 1월 1일 오전(UTC) "준비를 마치고 배치 삭제를 시작했고 현재 속도로는 약 5일, 더 빠르게 할 방법을 찾고 있다"고 바꿨다. 현재 속도면 1월 6일 무렵 완료다. 데이터 규모와 왜 하루가 5일로 늘었는지는 밝히지 않았다.
- **확인된 내용:** sysnote는 새 답글이 @stephendayai의 질문에 대한 것이며, 짐미케인이 Codex Desktop 릴리스 7개를 비교해 6월 1일판(26.527.60818)에는 없고 6월 2일판(26.601.20914)에 `turn_diff_analytics`·`codex_turn_diff_event` 코드가 처음 등장했다고 전했다. 1월 1일 11:00 UTC 현재 마켓플레이스의 최신 `openai.chatgpt`는 12월 28일판(26.51218.102019)으로 해당 코드가 남아 있고, GitHub 이슈 #71902에는 댓글 29개가 달렸지만 OpenAI 직원 댓글은 없었다. The New Stack은 "개발자들이 자격증명 회전 여부를 판단하려 해도 무엇이 나갔는지 기록을 받을 수 없다"며, 짐미케인 실험에서 가짜 자격증명 7개가 `session_start_diff` 필드에 그대로 담겼고 `.gitignore` 대상 파일은 빠졌다고 보도했다. TNW는 "하루 만에 끝난다고 처음 약속했지만 5일로 늘었다"고 짚었다.
- **행간·업계 영향:** 전날 "오늘 완료" 발언과의 차이가 그대로 드러나 삭제 일정의 신뢰 문제로 번졌다. 같은 날 소티오는 Codex 사용량 전면 리셋을 공지했고(10:10 KST), "2027년인데 아직 새 모델이 안 나왔다"는 글도 올렸다. 다음 확인 지점은 약 1월 6일 완료 보고다.

### 논조·다른 시각
- **논조:** 사실 위주 수습·정정. 사과 문구 없이 일정만 갱신했다.
- **논조 점검:** "현재 속도로 5일"은 추정치이며 데이터량·진행률·독립 검증이 없다. 전날 "오늘 완료" 약속이 11시간여 만에 뒤집혔고, GitHub 이슈에는 회사 답글이 없으며, 마켓플레이스 최신판에 관련 코드가 아직 남아 있다는 점도 확인이 필요하다.
- **다른 시각:**
  - sysnote(01-01 11:04 UTC): 새 답글은 @stephendayai에 대한 것이고, 현재 속도면 1월 6일경 끝나며 "다음 확인 지점은 OpenAI가 말한 1월 6일 완료 보고"라고 정리했다 ([sysnote](https://sysnote.net/news/openai-now-says-deleting-codex-turn-diff-event-data-takes-about-five-days-the-ca)).
  - The New Stack(01-01 18:18 UTC): 개발자들이 유출 범위를 확인할 길이 없고, 기록 없이 데이터를 삭제한다는 점을 지적했다 ([The New Stack](https://thenewstack.io/openai-codex-analytics-bug/)).
  - TNW(01-01): "하루가 아니라 약 5일"이라며 첫 약속이 바뀐 점을 보도했다 ([TNW](https://thenextweb.com/news/openai-codex-bug-code-uploads-analytics-off)).
  - @ZaGo0o0(01-01 22:04 KST): "Codex 프라이버시 업데이트: 삭제 예상이 5일로. 업로드 기능은 꺼졌지만 정리는 아직 완료 확인 안 됨"이라고 요약했다 ([X](https://x.com/ZaGo0o0/status/2138984675280331181)).
  - 예상 쟁점: 1월 6일 완료 여부, 삭제의 독립 검증, 자격증명 회전 권고와 유출 범위 통지, 마켓플레이스 구버전 배포.

---

## 5. 프랑수아 숄레 — "경사하강법, 곧 사라진다…르쿤의 JEPA·'LLM은 막다른 길' 주장에 반박"

- **게시글:** https://x.com/fchollet/status/2138825273676378457 (후속: https://x.com/fchollet/status/2138830688237629613 · 르쿤의 Optimus 질문: https://x.com/ylecun/status/2139020542518735317 · 머스크의 답글: https://x.com/elonmusk/status/2139085798461042874)
- **날짜:** 2027-01-01 02:30 (UTC) / 11:30 (KST). 후속 02:52 UTC / 11:52 KST. 르쿤 01-02 00:26·01:00 KST, 머스크 01-02 04:46 KST

### 인용
> "Le Cun has been arguing that gradient descent was the way, but that a different architecture (JEPA) was needed. In reality, gradient descent will soon be obsolete. Le Cun has also said that LLMs (which are now unlocking symbolic learning through their direct descendant, LRMs) were a dead end."
> (후속) "I hope this tweet summons him; he is a true Twitter pugilist and he seems to name-search a lot"
> (르쿤, 01-02 00:26 KST) "Just curious: do you know what type of AI architecture powers this Optimus demo?"
> — "르쿤은 경사하강법이 길이고 다른 아키텍처(JEPA)가 필요하다고 주장해 왔다. 실제로는 경사하강법이 곧 사라질 것이다. 르쿤은 또한 LLM(지금은 그 직계 후손인 LRM을 통해 상징적 학습을 열고 있는)이 막다른 길이라고 말했다." "이 트윗이 그를 소환하길 바란다. 타고난 X 논객이고 이름 검색을 많이 하는 것 같다." "(르쿤) 궁금해서 묻는다. 이 Optimus 데모의 뇌를 움직이는 건 어떤 AI 아키텍처인가?"

### 해석
- **누가·무엇:** 프랑수아 숄레는 Keras 창시자이자 ARC-AGI 공동 설립자다. 몇 년째 "경사하강법 기반 파라미터 학습은 일반화되는 프로그램을 찾지 못한다"며 상징적 학습·프로그램 합성(그가 세운 스타트업 Ndea, '상징적 하강(symbolic descent)')을 주장해 왔다. 그가 겨냥한 얀 르쿤은 튜링상 수상자·합성곱 신경망(CNN) 선구자로, 2025년 말 Meta를 떠나 파리 AMI Labs 의장을 맡으며 '세계 모델'과 JEPA(Joint Embedding Predictive Architecture, 잠재 공간에서 상태를 예측하는 구조)를 밀고 있다.
- **주장:** 숄레는 "르쿤은 경사하강법이 길이지만 다른 아키텍처(JEPA)가 필요하다고 해 왔고, LLM은 막다른 길이라 했다"고 정리한 뒤 "실제로는 경사하강법이 곧 사라질 것"이고, "LLM은 지금 그 직계 후손인 LRM(대형 추론 모델)을 통해 상징적 학습을 열고 있다"며 르쿤의 'LLM 막다른 길' 주장을 반박했다. 후속 글은 르쿤을 소환하려는 농담이다.
- **맥락·행간:** 르쿤은 2026년 12월 13일 AI Frontiers Summit에서 "생성형 아키텍처로는 세계 모델을 만들 수 없다", "표현 수준에서 예측하는 JEPA가 답", "2022년 논문 이후 JEPA 관련 논문이 4,300편 넘게 나왔지만 업계는 내 회사 말고는 무시했다"고 말했다. 새해 벽두에 공개된 테슬라 Optimus Gen 3 데모를 두고 르쿤은 "2030년 로봇의 뇌가 이산 토큰 LLM이면 내가 틀렸다고 하겠다", "JEPA·계획 기반이면 내가 옳았고, AMI Labs 기술이면 '천만에요'"라며 데모의 아키텍처를 물었고, "내가 알기로는 Optimus는 아직 출시되지 않았다"고 덧붙였다. 머스크는 이날 "동작은 약 55ms마다 취하지만 시각 처리 지연은 약 110ms로, 신경망 처리가 AI4(테슬라 추론 칩)의 두 칩(SoCA→SoCB)으로 파이프라인되기 때문"이라고 설명했다. LLM 확장 일변도를 둘 다 비판하지만 대안은 정반대다 — 숄레는 상징적 학습, 르쿤은 세계 모델.

### 논조·다른 시각
- **논조:** 단정·도발. "In reality… will soon be obsolete"라며 상대를 정면으로 겨눴다.
- **논조 점검:** "곧(soon)"의 시점·메커니즘이 없다. "LRM이 상징적 학습을 연다"는 주장도 근거를 제시하지 않았다. 숄레는 인터뷰에서 경사하강법의 한계를 말해 왔다는 맥락은 있으나, 이 글은 한 문장짜리 단정으로 상대 이론을 요약한 것이다.
- **다른 시각:**
  - 르쿤(01-02 00:26 KST): "2030년 로봇의 뇌가 이산 토큰 LLM이면 '내가 틀렸다', 세계 모델이면 '내가 옳았다', JEPA와 계획이면 '내가 아주 옳았다', AMI Labs 기술이면 '천만에요'라고 말하겠다"며 Optimus 데모의 아키텍처를 물었다 ([X](https://x.com/ylecun/status/2139020542518735317)). 01:00 KST에는 "Optimus is not shipping AFAICT"라고 올렸다 ([X](https://x.com/ylecun/status/2139028964492431702)).
  - 르쿤 AI Frontiers Summit 2026 연설(2026-12-13): "생성형 아키텍처는 세계 모델에 쓸 수 없다", "표현 수준에서 예측하는 JEPA", "JEPA 논문 4,300편 이상, 업계는 내 회사 외엔 무시" ([CEOInterviews.AI](https://ceointerviews.ai/interview/3545125/)).
  - 숄레 Y Combinator 인터뷰(2026-03-27): "경사하강법은 일반화되는 프로그램을 찾지 못한다", 파라미터 곡선 대신 상징적 모델을 찾는 '상징적 하강'을 만드는 중 ([ulisten.ai 전문](https://ulisten.ai/channels/y-combinator/francois-chollet-why-scaling-alone-isnt-enough-for-agi_k2ZLQC8P7dc/transcript)).
  - 머스크(01-02 04:46 KST): "동작은 약 55ms마다, 시각 처리 지연은 약 110ms, 신경망 처리가 AI4 SoCA→SoCB로 파이프라인" ([X](https://x.com/elonmusk/status/2139085798461042874)).
  - 확인한 범위에서 르쿤의 직접 답글은 찾지 못했고, 같은 날 그가 올린 Optimus 관련 글로 대신했다.
  - 예상 쟁점: '경사하강법이 사라진다'의 의미와 시점, LRM의 상징적 추론 여부 검증, JEPA·AMI Labs의 상용화 시점.
