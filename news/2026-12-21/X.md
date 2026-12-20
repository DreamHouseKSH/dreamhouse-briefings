# X 브리핑 — 2026-12-21 (월요일, KST 아침)

## 1. 샘 알트만 — OpenAI, 버치-스위너턴다이어 '랭크 추측' 증명 공개…Lean 검증은 통과, 클레이 상금은 2년 뒤
- **게시글:** https://x.com/sama/status/2134459705598894566
- **날짜:** 2026-12-20 (UTC) / 2026-12-20 (KST)

### 인용
> "The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q:"
> — "유리수(ℚ) 위 타원곡선에 대한 버치-스위너턴다이어(BSD, Birch and Swinnerton-Dyer) 랭크 추측"이라는 한 줄과 함께 alphaXiv 논문 링크를 올렸다. 몇 분 전 OpenAI 연구원 댄 로버츠가 "수학 저장소에 밀레니엄(업데이트)을 냈다(We made a millennial update to our math repo)"며 공개 저장소를 알렸고([댄 로버츠](https://x.com/danintheory/status/2134458685774876774), 알트만이 재게시 [RT](https://x.com/sama/status/2134460488209863127)), 알트만은 이어 "Millennials FTW — 대단한 세대"라고 농담을 덧붙였다([게시글](https://x.com/sama/status/2134461318984094151)). 사장 그레그 브록먼은 "버치-스위너턴다이어 추측의 증명"이라는 표현으로 같은 링크를 공유했다([브록먼](https://x.com/gdb/status/2134463393884967064)).

### 해석
- **배경:** OpenAI는 12월 19일(미 시간) 공개 수학 저장소 `openai/math`에 896쪽 논문과 약 23,600개의 Lean(수학 증명의 모든 논리 단계를 컴퓨터가 검사하도록 적는 증명 보조 언어) 파일을 올렸다. 주장은 "모든 유리수 위 타원곡선(elliptic curve, y² = x³ + ax + b 꼴의 방정식으로 정의되는 곡선) E에 대해 E(Q)의 랭크가 L(E,s)가 s=1에서 사라지는 차수와 같다"는 랭크 등식으로, 앤드루 와일스가 클레이수학연구소의 밀레니엄 문제(Millennium Prize Problems, 7대 난제·문제당 상금 100만 달러) 공식 문제 설명에 쓴 형태다. 논문은 익명의 OpenAI 내부 모델이 만들었고, 동반 논문 3편(테이트-샤파레비치 군의 유한성, 유리수 위 타원곡선과 대칭 거듭제곱의 리만 가설, 양의 표수에서의 테이트 추측)에 기댄다([README](https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/README.md), [TNW](https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof)). MIT 수학자 앤드루 서덜랜드는 독립 검증 결과를 공개했다 — 6개 챌린지에서 48개 Lean 검사가 모두 통과했고(비교기 5개 챌린지에 대한 40개 검사 포함), 그는 Claude Code를 써서 이 검사를 돌렸다([Can't Ban Math](https://cantbanmath.org/updates/openai-bsd-rank-lean-checks/), [i10x](https://i10x.ai/news/analysis-birch-swinnerton-dyer-proof-lean-check-openai)). Scientific American은 그가 일요일 새벽(미 동부)까지 Lean 증명을 독립 확인했다고 전했다([Scientific American](https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/)).
- **행간:** 다만 증명은 '랭크 등식'만 다룬다. 완전한 BSD 추측이 요구하는 L함수의 선행 계수(leading coefficient)는 "일반적으로 결정되지 않았다"고 풀 리퀘스트(PR, Pull Request, 코드 변경을 합쳐 달라는 요청)에 적혀 있고, 대칭 거듭제곱의 고차 항은 형식화 밖이다. 기계 검사는 형식문을 정확히 도출했는지만 확인할 뿐 896쪽 산문의 논증이나 클레이 문제 문구와의 정의 일치를 보장하지 않는다. 브록먼의 "BSD 추측의 증명"이라는 표현은 범위가 넓고, 알트만은 "랭크 추측"이라는 정확한 제목을 달았다. PR 작성자는 "Lean과 비교기(Comparator, Lean 정의와 증명 결과를 대조해 검증하는 도구)를 직접 돌려보지 않았다"고 적었고, PR은 열린 뒤 45초 만에 병합됐다. 목표 문장(weakBSD)은 OpenAI가 쓴 게 아니라 Formal Conjectures 프로젝트가 미리 적어 둔 것이라 "더 약한 정리를 증명했다"는 우려는 줄지만, 사람의 수학적 검토는 아직 공개되지 않았다.
- **업계 영향:** 9월 OpenAI의 나비에-스토크스, 11월 Anthropic의 리만 가설에 이어 3개월 새 세 번째 밀레니엄 문제 주장이다. 클레이수학연구소는 해법이 심사 학술지 게재와 최소 2년의 '수학계 일반 수용'을 거쳐야 한다고 규정하며, 마틴 브리드슨 소장은 AI 도구를 쓴 수학자의 수상 자격이 불명확하다고 말해 왔다("규정은 AI 이전 시대에 만들어졌다"). 검증 속도도 빨라졌다: 서덜랜드는 Claude Code로 약 3시간 만에 검사를 마쳤고, BSD 해 하나에 1만 4,694개 모듈·약 209만 줄의 Lean이 들어갔다. 반면 896쪽 산문을 읽고 수학적 아이디어를 이해하는 '사람의 병목'은 그대로다. 논문은 합동수(congruent number)에 대한 터넬 판정법을 완성하고, 독립 유리점 탐색을 언제 멈출지 알려 주는 '정지 규칙'을 준다고 밝혔다([CryptoBriefing](https://cryptobriefing.com/openai-proof-birch-swinnerton-dyer/)). 저장소 설명에 따르면 결과마다 평균 약 3시간의 ChatGPT Pro 사고 연산이 들었고 모델은 약 4,000개 문제를 다뤘다.

### 논조·다른 시각
- **논조:** 발표 자체는 절제된 링크 한 줄이지만, 클레이 문제 3건을 3개월 만에 잇달아 내놓는 흐름과 함께 'AI가 순수수학을 정복한다'는 기대와 '검증 없이 쏟아지는 결과'라는 우려가 동시에 붙는다.
- **논조 점검:** 주로 회사 자체 발표(저장소·PR)와 이를 옮긴 보도다. 896쪽 논문은 아직 수학자 누구도 공개 서평을 내지 않았고, Lean 통과는 '랭크 등식'에 한정된다. "밀레니엄 문제 해결"이라는 제목은 클레이 규정(2년 검증)을 빼면 과장이 된다. 반대로 "독립 검증이 없다"는 초기 보도([CryptoBriefing](https://cryptobriefing.com/openai-proof-birch-swinnerton-dyer/))는 서덜랜드의 검증 공개(12-20 06:33 UTC 갱신) 이후 상황과 다르다 — 기계 검증은 있었고, 사람의 검토와 상금 수여가 남았다. 본문 수치(쪽수·줄 수·파일 수)도 OpenAI PR과 서덜랜드 보고서 기준이다.
- **다른 시각:**
  - The Verge: 조용한 발표 뒤에 AI 생성 연구가 쏟아져 수학계가 검증·맥락화 부담을 떠안고 있다는 불만('슬롭')과 결과 생산 방식·공로 배분·비용의 투명성 문제를 짚었다. 클레이 규정상 2년의 검토가 필요하며 AI 사용 수상 자격도 미정이라고 봤다 ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem)).
  - DEV Community(마이클 몬투오리): "Lean 커널 검사가 통과해도 형식문이 클레이 문제 문구와 같은지(statement fidelity), 896쪽 산문과 Lean 증명이 같은 논리인지는 별개"라며, 지난 14일 베알 추측에서 산문과 Lean이 다른 경로를 썼던 전례를 꼽았다 ([DEV](https://dev.to/mmontuori/openai-claims-a-proof-of-the-birch-and-swinnerton-dyer-rank-conjecture-what-the-lean-checks-11je)).
  - Signal Desk: 클레이수학연구소가 12월 초 "형식 검증에서 엄밀한 인간의 이해로 가는 길은 어렵다"며 '정확함과 이해·수용' 두 기준을 재확인했다고 전했다. 이론컴퓨터과학자 스콧 아론슨이 "이런 복잡한 증명의 즉각적 영향은 크지 않을 수 있지만 과정의 아이디어와 AI의 능력 자체가 중요하다"고 한 언급도 소개했다 ([Signal Desk](https://deskofai.com/news/openai-claims-its-internal-ai-model-has-cracked-another-major-unsolved-problem-i)).
  - Scientific American: 서덜랜드는 "BSD는 내 경력의 등대"라며 대부분 수학자가 이미 참이라고 가정해 왔고 암호학에 즉각적 영향은 없다고 짚었다. 다만 결과를 이끌어낸 '산술 텐서 기하' 도구가 타원곡선 암호(ECC, Elliptic Curve Cryptography, 타원곡선 위 연산의 어려움을 이용한 공개키 암호)에 위협이 될 수 있으며, 미국 NSA가 12월 2일 ECC에서 벗어나라는 권고를 낸 것과 시기가 겹친다고 전했다 ([Scientific American](https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/)).
  - 예상 쟁점: 클레이수학연구소가 AI 생성 증명의 수상 자격과 '이해' 기준을 어떻게 해석할지, 896쪽 논문의 인적 검토가 언제 누구에 의해 이뤄질지가 다음 관전점이다.

---

## 2. 사티아 나델라 — 'AI 사이버 세금' 경고…다이먼 "방화범에게 소화기를 사는 격"에 공감, 프런티어 랩에 원가 제공 촉구
- **게시글:** https://x.com/satyanadella/status/2134674194805731805 (X 아티클: https://x.com/i/article/2134672896954109952)
- **날짜:** 2026-12-20 (UTC) / 2026-12-21 (KST)

### 인용
> "The floor for cyberattacks has fallen. Someone can now send a simple message to an AI agent and unleash a persistent attacker with capabilities that once required a nation-state. That introduces enormous fragility into the system."
> "Left unchecked, every advance in AI capability raises what everyone else has to spend on defense, imposing a permanent tax on the world."
> — "사이버 공격의 문턱이 내려앉았다. 이제 누군가 AI 에이전트에 짧은 메시지 하나를 보내면 한때 국가 수준의 역량이 필요했던 끈질긴 공격자를 풀어놓을 수 있다. 이는 시스템에 엄청난 취약성을 초래한다." "내버려 두면 AI 능력이 한 단계 오를 때마다 다른 모두가 방어에 써야 할 돈이 올라, 세계에 영구적인 세금을 매기는 셈이 된다." 나델라 마이크로소프트 CEO는 X와 링크드인에 '불의 비대칭성과 사이버의 새로운 물리학(The asymmetry of fire and new physics of cyber)'이라는 글을 올렸다. 글은 제이미 다이먼 JP모건 CEO의 "프런티어 AI 연구소에 사이버 방어를 맡기는 것은 방화범에게 소화기를 사는 격"이라는 말로 시작해, "그 좌절이 이해된다"며 공감을 표한다.

### 해석
- **배경:** 글의 논지는 세 가지다. ① 공격자는 취약점 하나만 찾으면 되고 방어자는 모든 취약점과 변형을 막아야 한다. 기업이 취약점 패치를 테스트하던 '일주일'이 이제 '몇 분'으로 줄었다. ② 작가 마이클 닐슨의 비유(성냥 한 개비 대 수천억 달러의 소방 비용)를 인용해, AI 능력이 오를 때마다 보안 지출이 따라 오르는 구조를 바꿔야 한다며 여러 프런티어 모델을 섞어 쓰고 토큰 마진이 아닌 '컴퓨트 원가'로 파는 '사이버 모델 시스템'을 제안했다. ③ 방어자에게 최첨단 모델의 신뢰된 조기 접근을 주고 악용을 제한하며, 네트워크 격리·빠른 패치·암호 민첩성(crypto agility, 암호 알고리즘을 비교적 쉽게 교체할 수 있는 설계 능력)으로 디지털 자산을 다시 설계해야 한다고 주장했다. 나델라는 "프런티어 랩이 바이너리에서 익스플로잇을 찾는 대신 검증 우선 설계(verification by design) 같은 방어 기술에 더 많은 노력을 쓰길 바란다"고 썼다([The Decoder](https://the-decoder.com/microsoft-ceo-satya-nadella-warns-ai-favors-cyberattackers-and-urges-labs-to-prioritize-defense/), [Firstpost](https://www.firstpost.com/tech/microsoft-satya-nadella-ai-cyberattacks-cybersecurity-warning-14067939.html), [Business Insider](https://www.businessinsider.com/satya-nadella-shares-idea-lowering-the-cost-to-fight-cyberattacks-2026-12)).
- **행간:** 다이먼의 발언은 11월 행사에서 나왔고 FT가 12월 7일 보도했다. JP모건의 시스템 장애 직후였고, 다른 은행 CEO들도 같은 불만을 공개했다. 배경에는 보스턴컨설팅그룹(BCG)의 "글로벌 은행권 사이버 보안 재구축에 단기 $250억 필요" 추정과, 10~12월의 AI 관련 침해 보도(바이낸스 $63억 탈취에 내부 AI 도구 침해가 포함, 도어대시·올스테이트)가 있다([Irish Times](https://www.irishtimes.com/business/2026/12/10/jamie-dimon-on-ai-buying-a-fire-extinguisher-from-the-arsonists/), [Business Insider](https://www.businessinsider.com/satya-nadella-shares-idea-lowering-the-cost-to-fight-cyberattacks-2026-12)). 나델라는 마이크로소프트가 오픈AI의 최대 후원사라는 이해관계 속에서 "모델을 파는 쪽이 보안 비용까지 가격에 얹는" 구조를 정면으로 건드렸다. 다만 구체적인 제품명·가격·출시 시점은 밝히지 않아 제안 단계다. 그는 "우리는 시간을 곱셈적으로 잃고 있다. 공격 AI 능력이 한 번 오를 때마다 공격이 더 많고 더 빠르게 온다"고도 썼다.
- **업계 영향:** 'AI 사이버 세금' 논쟁이 은행 CEO들의 불만에서 빅테크 CEO의 공개 제안으로 번졌다. 컴퓨트 원가 판매는 프런티어 랩의 고마진 토큰 사업, 특히 사이버 보안 용도의 가격 구조에 압력을 넣는다. 나델라는 같은 글에서 "이 모델들이 도는 인프라를 제공하는 우리(클라우드 사업자)도 그 인프라에서 시작된 공격을 탐지·차단할 책임이 있다"며 마이크로소프트 자신도 예외가 아니라고 적었다. 같은 날 공개된 Node.js 26.x 치명적 취약점(CVE-2026-143945)이 AI 연구자(Claude 협업)의 보고로 드러난 것도 이 흐름과 맞물린다([Node.js 보안 공지](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)). 게시물은 1시간 안에 조회 12만 회를 넘었고([Fathom](https://www.fathom.news/ai-cyber-tax/)), 일요일 저녁(중부유럽시간) 기준 반응 6,100개·댓글 466개를 기록했다([Chip Dispatch](https://chipdispatch.com/articles/nadella-proposes-multi-model-cyber-defense-against-ai-enabled-attacks)).

### 논조·다른 시각
- **논조:** 문제 제기와 자기비판(빅테크·클라우드 포함)을 섞은 정책 제언 톤이며, 특정 기업을 지목하지 않았다.
- **논조 점검:** 글의 수치·사례는 나델라 개인 분석과 회사 설명이며, '영구적 세금'은 추정·수사다. '컴퓨트 원가로 모든 프런티어 모델을 묶어 파는 시스템'은 구체적 제품도 가격도 없이 "시장·산업 표준이 강제해야 한다"는 규범적 주장이다. 마이크로소프트는 보안 제품을 파는 당사자이자 오픈AI 최대 후원사라, '프런티어 랩 비판'을 이해관계 없이 받아들이면 안 된다는 지적이 나온다. 최근 몇 달 AI 공격으로 보이는 사고가 잇따랐다는 보도도 개별 사고의 AI 관련성은 각 회사 발표·당국 조사 기준이라는 점을 구분해야 한다.
- **다른 시각:**
  - The Decoder: 중국 오픈 모델(최신 딥시크 등)이 해킹 능력에서 반년 전 프런티어 모델 수준에 오르고 훨씬 싸게 돌아가며, 칩 밀수와 모델 증류 대응 지연으로 서방도 책임의 일부가 있다고 짚었다 ([The Decoder](https://the-decoder.com/microsoft-ceo-satya-nadella-warns-ai-favors-cyberattackers-and-urges-labs-to-prioritize-defense/)).
  - Chip Dispatch: "구체적 제품도 가격도 없이 아키텍처와 정책 방향만 제시했고, 이 제안은 아직 로드맵"이라며 다음 상업적 시험대는 컴퓨트 기반 가격 공개 여부라고 정리했다 ([Chip Dispatch](https://chipdispatch.com/articles/nadella-proposes-multi-model-cyber-defense-against-ai-enabled-attacks)).
  - Fathom: "나델라는 특정 랩을 지목하지 않았지만 겨냥은 분명하다. 마이크로소프트가 오픈AI 최대 후원사라는 점은 이 비판을 라이벌의 불평으로 치부하기 어렵게 만든다"며, "어느 랩도 스스로 마진을 깎지 않을 것"이라고 짚었다 ([Fathom](https://www.fathom.news/ai-cyber-tax/)).
  - Seeking Alpha: 컴퓨트 기반 가격과 상호운용 플랫폼 요구가 프런티어 랩의 가격·마진에 압력을 줄 수 있다고 분석했다 ([Seeking Alpha](https://seekingalpha.com/news/4684870-microsoft-s-nadella-warns-ai-cyberattacks-threaten-to-impose-permanent-tax-on-global-economy)).
  - X 반응: @Harshit_io777은 "나델라는 잘못된 것을 탓하고 있다. AI는 원래 취약하던 소프트웨어의 버그를 더 빨리 보게 됐을 뿐이며, 공격자가 아니라 운영자·정부가 같은 속도로 패치·자동화해야 한다"고 반박했다 ([X](https://x.com/Harshit_io777/status/2134692948302512455)).
  - 예상 쟁점: 프런티어 랩이 실제로 '컴퓨트 원가' 사이버 방어 요금제를 내놓을지, 은행 등 대형 고객이 그 요구를 구매 조건으로 밀어붙일지가 다음 관전점이다.

---

## 3. 일론 머스크 — 스타십 Flight 16, 지상 연료 누출로 발사 21분 전 중단…21일 재시도, X 참여 지표 전면 제거도 시사
- **게시글:** https://x.com/elonmusk/status/2134756778826990060
- **날짜:** 2026-12-20 (UTC) / 2026-12-21 (KST)

### 인용
> "Postponing Starship launch to tomorrow. Several issues today, including questionable weather, some ships too close to flight path and launchpad glitches, make it prudent to push the date."
> — "스타십 발사는 내일로 미룬다. 오늘 여러 문제가 있었다 — 의심스러운 날씨, 비행 경로에 너무 가까운 선박들, 발사대 결함. 날짜를 미루는 것이 신중하다." 머스크가 12월 20일 21시 4분(UTC, 한국시간 21일 오전 6시 4분)에 남긴 글이다. 스페이스엑스 방송에 따르면 카운트다운이 T-20분 54초에서 멈췄고, 원인은 지상측 연료 주입(propellant loading) 시스템의 "상당한 누출"이었다. 스페이스엑스는 "수리를 빨리 마치고 내일 다시 시도한다"고 밝혔다.

### 해석
- **배경:** Flight 16은 발사대 2(Pad 2, 텍사스 스타베이스)에서 12월 20일 오후 3시(미 중부시간, 21:00 UTC) 75분 창으로 예정돼 있었고, 목표는 슈퍼헤비 부스터(Booster 23)와 우주선(Ship 43)을 같은 임무에서 처음으로 둘 다 발사탑 손잡이로 '더블 캐치'하는 것이었다. 성공하면 3세대 슈퍼헤비의 첫 회수이자 궤도급 로켓의 첫 완전 회수가 된다. 우주선은 약 22.5시간·14바퀴 이상 궤도를 돈 뒤 24기의 스타링크 V3 위성을 배치할 계획이다. 연료 적재 도중 누출이 확인돼(우주선은 약 절반, 부스터는 30~40% 수준) 자동 중단과 재배유(detanking, 탱크에 넣은 추진제를 다시 빼내는 것)가 이뤄졌다. 다음 창은 12월 21일 오후 3시(중부시간) = 한국시간 22일 오전 6시(21:00 UTC)이고 22일(한국시간 23일)이 예비, 둘 다 안 되면 1월 4일까지 대기다([Spaceflight Now](https://spaceflightnow.com/2026/12/20/live-coverage-spacex-attempts-full-rocket-recovery-with-starship-flight-16/), [Reuters](https://www.investing.com/news/stock-market-news/spacex-postpones-starship-test-flight-over-launchpad-issue-5097251), [Euronews](https://www.euronews.com/2026/12/20/spacex-postpones-starship-launch-after-leak-derails-latest-test-flight), [Space.com](https://www.space.com/space-exploration/launches-spacecraft/spacex-launching-starship-megarockets-flight-16-on-dec-20-watch-it-live)). 머스크는 앞서 19일에도 "월요일(21일) 발사"라고 했다가 "날씨가 좋아지면 일요일도 가능"이라고 번복해 혼선을 빚었다([Starlust](https://starlust.org/is-starship-flight-16-launching-on-december-20-or-21-spacex-ceo-elon-musks-post-sparks-confusion/)).
- **행간:** 머스크의 글에는 누출 외에 날씨·항행 선박·발사대 문제까지 섞여 있으나, 스페이스엑스가 밝힌 직접 원인은 지상측 연료 시스템 누출이다. 날씨 여건은 애초에 "45% go(55% 위반 확률)"로 미지근했다. Flight 15(11월 13일)에서는 우주선 회수를 처음 성공했지만 부스터는 연료 부족으로 바다에 버렸다. 한편 12월 20일에는 케이프커내버럴 LC-39A에서도 슈퍼헤비 Booster 24의 첫 연료 주입 시험을 마쳤다(동부 해안 발사장 준비). Flight 16이 미뤄지면 스타링크 V3 위성 배치도 함께 밀린다 — 전날 브리핑에서 다룬 '2027년 니어 기가비트' 스타링크가 V3 위성을 스타십으로 수백 기 올리는 데 달려 있기 때문이다.
- **업계 영향:** 발사 창이 12월 20~22일, 이후 1월 4일로 끊겨 있어 이번 주가 사실상 연내 마지막 기회다. Flight 15 이후 5주 만의 비행이라는 점에서 발사대 정비 속도가 스타십 연간 발사 빈도를 가르는 변수가 됐다. 머스크는 같은 날 X의 조회수 표시 제거를 두고 빌 애크먼의 질문에 "게시물을 열면 여전히 볼 수 있다. 이게 싫었다면 메인 피드에서 모든 참여 지표(조회·좋아요·리포스트 등)를 빼는 걸 더 싫어할 것"이라며 "메인 피드의 픽셀 잡음이 줄어드는 이득이 크다"고 답했다([머스크 답글](https://x.com/elonmusk/status/2134748394442694681), [다음 답글](https://x.com/elonmusk/status/2134755858735091736), [애크먼 질문](https://x.com/BillAckman/status/2134729944316211526)).

### 논조·다른 시각
- **논조:** 사과 없이 간결한 상태 보고 톤. 문제를 나열한 뒤 "신중하다"는 한 줄로 마무리한다.
- **논조 점검:** 머스크의 글만 보면 원인이 '여러 가지'로 뭉뚱그려져 있으나, 스페이스엑스 방송·공지 기준으로는 지상측 연료 누출이 직접 원인이다. '월요일 재시도'도 날씨에 따라 다시 밀릴 수 있다. 또 이번 성공이 '완전 재사용'이나 상업용 스타링크 서비스의 즉각 변화를 뜻하지는 않는다(2027년 니어 기가비트는 V3 위성 수백 기가 전제).
- **다른 시각:**
  - NASASpaceflight: 당초 날씨 확률이 45% go(55% 위반)였고, 카운트다운이 T-20:54에서 자동 중단돼 4개 주 탱크를 즉시 배유했으며, 24시간 뒤 재시도가 잡혔다고 보도했다 ([NASASpaceflight](https://www.nasaspaceflight.com/2026/12/starship-flight-16-catch-ship-booster/)).
  - Euronews: "20분여 전 카운트다운 중단… 21일 2차 시도, 22일 예비, 둘 다 불발되면 1월 4일까지 대기"라고 정리했다 ([Euronews](https://www.euronews.com/2026/12/20/spacex-postpones-starship-launch-after-leak-derails-latest-test-flight)).
  - X 반응: @wvmattz는 "발사대 하부에 한 번도 본 적 없는 배출구(vent)가 보인다, 원인일 가능성이 크다"며 사진을 올렸으나 스페이스엑스 확인은 없다고 밝혔다 ([X](https://x.com/wvmattz/status/2134773309350801532)); 다른 이용자들은 "더블 캐치를 앞둔 신중한 판단"이라며 대체로 호평했다.
  - 예상 쟁점: 21일 재시도가 이뤄지면 발사대 측 누출이 재발하지 않는지, 첫 더블 캐치가 성공할지가 스타십 연간 발사 계획(스타링크 V3·2027년 달 착륙선 시험)의 속도를 좌우한다.

---

## 4. 얀 르쿤 — "재귀적 자기개선은 검증 가능한 분야에서만"…노동시장은 "경제학자에게 들어라"
- **게시글:** https://x.com/ylecun/status/2134661689328959565 (노동시장) / https://x.com/ylecun/status/2134729914628665694 (LLM 논쟁)
- **날짜:** 2026-12-20 (UTC) / 2026-12-20~21 (KST)

### 인용
> "Recursive Self-Improvement won't happen in most real-world fields, only in verifiable domains."
> "No one is ‘writing off LLMs’. Keep them for what they're good at. Don't use them for what they suck at."
> "Listen to economists when it comes to measuring and predicting the effects of AI on the labor market and the economy."
> — "재귀적 자기개선(RSI, Recursive Self-Improvement, AI가 스스로를 개선해 성능을 계속 높이는 것)은 대부분의 현실 분야에서는 일어나지 않고 자동 검증이 되는 분야에서만 일어난다"(로한 폴이 정리한 르쿤의 12월 12일 파리 MBZUAI AI 프런티어스 서밋 Q&A, 르쿤 계정이 재게시). "LLM(Large Language Model, 대규모 언어 모델)을 저버리는 사람은 없다. 잘하는 데 쓰고 못하는 데 쓰지 말라." "AI가 노동시장과 경제에 미치는 영향을 재고 예측할 때는 경제학자의 말을 들어라."

### 해석
- **배경:** 르쿤은 12월 20일 하루 동안 RSI론·노동시장론·LLM 논쟁에 연달아 개입했다. ① 우선 로한 폴의 요약을 재게시하며, 신약 개발처럼 실험·동물시험·임상시험의 '현실 시간'이 필요한 분야는 RSI가 안 된다는 발언(12월 12일 MBZUAI 발언, [로한 폴 정리](https://x.com/rohanpaul_ai/status/2134439870395539954))을 다시 폈다. "자연은 실시간보다 빨리 돌릴 수 없고, 자원·에너지·시간·위험을 감수해야 한다"고 덧붙였다([답글](https://x.com/ylecun/status/2134734924812816825)). ② GZERO Media가 스탠퍼드 경제학자 에릭 브린욜프슨의 'AI와 미국 경제 호황의 지속가능성' 인터뷰를 올리자, "노동시장·경제 예측은 경제학자에게 들어라"라고 말했다([답글](https://x.com/ylecun/status/2134661689328959565)) — 4월에도 AI 업계 인사가 아닌 경제학자(아제모을루·브린욜프슨·오토 등)의 말을 들으라고 한 것과 같은 논조다([4월 글](https://x.com/ylecun/status/2045610129119117574)). ③ "르쿤이 틀렸음을 인정할 때"라는 글([제이슨 슈뢰더](https://x.com/jpschroeder/status/2133961531800830323))에서 시작된 스레드에 "내 비판은 오토회귀(autoregressive, 앞의 토큰을 보고 다음 토큰을 차례로 생성하는) LLM이 아니라 이산 기호 공간의 '생성형 아키텍처'의 한계이며 JEPA(Joint Embedding Predictive Architecture, 잠재 공간에서 상태를 예측하는 세계 모델 구조) 같은 비생성·연속 공간 모델이 필요하다"고 선을 그었다([답글](https://x.com/ylecun/status/2134643720771252606), [후속](https://x.com/ylecun/status/2134645192976155066)). "RSI는 아이디어 자체는 완전히 뻔하고 어려운 건 작동하게 만드는 것"이라고도 했다([답글](https://x.com/ylecun/status/2134734631014654191)).
- **행간:** 르쿤의 '검증 가능한 분야만 RSI'는 허사비스의 주장과 겹친다. 로한 폴은 12월 19일 허사비스(구글 딥마인드)가 "수학·코딩·이론물리학의 발전이 빠른 건 검증 가능한 분야라서"라고 말한 영상도 올렸다([허사비스 영상 정리](https://x.com/rohanpaul_ai/status/2134403936455213501)). 다른 점은 결론이다 — 허사비스는 검증 가능 분야의 RSI를 AI 발전의 엔진으로 보지만, 르쿤은 그 영역이 '작다(tiny)'는 점을 강조하며 약 개발·제조·로봇처럼 실험이 필요한 곳에서는 그 속도가 나오지 않는다고 본다. 이날 르쿤의 답글 중 일부는 상대를 향한 인신공격성 표현("I just think you'an idiot")과 "It's Sunday" 같은 농담이 섞여 화제가 됐다. "학계가 펀딩 받으려는 것"이라는 비판엔 AT&T 15년, NYU 10년, FAIR 설립(2013), PyTorch, AMI Labs(2026) 경력을 늘어놓으며 반박했다([답글](https://x.com/ylecun/status/2134733123640598813)).
- **업계 영향:** 'RSI'가 업계 최대 화두로 떠오른 가운데, 르쿤의 발언은 RSI 논쟁을 '모델 지능'이 아니라 '현실 세계의 검증 비용' 문제로 되돌린다. 수학·코드처럼 자동 검증이 되는 분야에서 AI가 밀레니엄 문제급 성과를 내는 것과(같은 날 OpenAI의 BSD 증명 보도), 실험실 밖 분야에서 스스로를 개선하는 것은 다른 문제라는 구도다. 노동시장에 대해서는 "경제학자에게 들어라"는 오래된 처방을 다시 내놓았는데, 경제학자들 사이에서도 전망이 갈린다(아제모을루는 '그저 그런 자동화(so-so automation)'와 완만한 생산성 증가, 브린욜프슨은 증강·전환 강조).

### 논조·다른 시각
- **논조:** 단호하고 공격적인 방어 톤. 논점을 다듬다가 중간에 비아냥·욕설로 흐르는 대목이 있다.
- **논조 점검:** "검증 가능한 분야만 RSI"는 12월 12일 발언의 재게시이고, 로한 폴의 요약에는 르쿤이 말한 '충분히 정확한 시뮬레이터·월드 모델이 있으면 확장 가능'이라는 단서가 빠져 있다(Digg가 원 영상과 대조해 지적). 또 "경제학자에게 들어라"는 말은 경제학자 안에도 반대 견해가 많다는 점을 생략한다. 'LLM을 저버리지 않는다'고 하면서도 상대 발언을 "그냥 거짓(false)"이라며 끊는 부분은 논쟁을 감정적으로 만든다. 인용한 '문장' 중 상당수는 짧은 답글이라 문맥이 잘려 읽힐 수 있다.
- **다른 시각:**
  - 위르겐 슈미트후버: "우리는 RSI를 작동시켰다. 1987~2022년에 수십 개의 구체적 RSI 알고리즘(자기 참조 신경망 등)을 발표했고 그것들은 작동한다"며 르쿤의 '뻔한 아이디어, 어려운 건 작동' 발언에 반박했다 ([X](https://x.com/SchmidhuberAI/status/2134759879831371808)).
  - Digg: 르쿤의 논지를 소개하면서 "충분히 정확한 시뮬레이터·월드 모델이 피드백을 제공할 수 있다고도 말했으며, 이는 실험이나 임상시험을 대체할 수 있음을 보여주는 것은 아니다"라고 짚었다 ([Digg](https://digg.com/ai/jmxp3wej)).
  - Meet Pandya: "최근 V-JEPA-LM 논문은 둘을 결합하는 설득력 있는 사례를 보여준다. 영상 속도 비교 과제에서 정확도가 33.7%(우연 수준)에서 92.8%로 뛰었다"며 "LLM을 아직 저버리지 말라"고 반박했고, 르쿤은 "누구도 저버리지 않는다"고 답했다 ([X](https://x.com/meetp_ai/status/2134682466900381770), [arXiv 2611.17831](https://arxiv.org/abs/2611.17831)).
  - Oliver: "프런티어 LLM에 프레임만 넣어도 JEPA보다 10배 낫다(효율은 떨어져도)" — 르쿤은 "[출처 필요]"라고 답했다 ([X](https://x.com/XOS9000/status/2134688078337884424)). 멜코르 바우글리는 "르쿤 같은 학계는 펀딩을 위해 자기 아이디어를 홍보한다"고 비판했고, 르쿤은 경력으로 반박했다 ([X](https://x.com/melkor99534/status/2134711340115628054)).
  - 예상 쟁점: RSI가 '자동 검증 가능한 분야'에서 얼마나 빨리 번지는지, 르쿤이 말한 월드 모델(시뮬레이터)이 실험 비용을 실제로 줄일 수 있는지가 르쿤-슈미트후버 논쟁의 시험대다.

---

## 5. 기예르모 라우흐 — Vercel, Node.js 26.x 치명적 취약점(CVE-2026-143945) 19개 리전 일괄 패치…재배포 불필요
- **게시글:** https://x.com/rauchg/status/2134495279487549595
- **날짜:** 2026-12-20 (UTC) / 2026-12-20 (KST)

### 인용
> "We've patched all Node.js 26.x Functions on Vercel, across 19 regions. No redeploy needed. Very thankful to the Vercel teams keeping the platform safe 24x7. Read on for Sandbox, Builds, Containers (Dockerfile) mitigation details ↓"
> — "Vercel의 모든 Node.js 26.x Functions를 19개 리전에서 패치했다. 재배포는 필요 없다. 플랫폼을 24시간 안전하게 지키는 Vercel 팀에 감사한다. 샌드박스·빌드·컨테이너(Dockerfile, 컨테이너 이미지를 만들 일련의 명령을 적은 파일) 대응 방법은 이어서 읽어 보라." 라우흐가 Vercel 개발자 계정의 "Node.js 26.15.1이 Vercel Functions에 적용됐고 CVE-2026-143945(치명적 JSON 파싱 취약점)를 고친다"는 글을 인용해 알렸다.

### 해석
- **배경:** CVE-2026-143945는 Node.js 26이 쓰는 V8(V8 JavaScript engine, 구글 크롬과 Node.js가 쓰는 자바스크립트 엔진) 14.6의 `JSON.parse()` 메모리 손상 취약점이다. 깊게 중첩된 잘못된 JSON(JavaScript Object Notation, 데이터를 글자로 주고받는 표준 형식) 문서를 만나면 예외(SyntaxError)를 던진 뒤에도 프로세스의 메모리 상태가 깨진 채 남는다. `try/catch`나 프레임워크의 JSON 바디 파서를 써도 막을 수 없다. 원격·비인증 공격자가 프로세스를 죽일 수 있고(서비스 거부, DoS, Denial of Service), Node.js 팀은 공식 26.15.0 바이너리에서 원격 코드 실행(RCE, Remote Code Execution, 공격자가 원격으로 코드를 돌릴 수 있는 취약점)까지 재현했다고 밝혔다. 다만 악용 조건은 까다롭다 — 파싱한 JSON을 응답에 되돌려 보내는 엔드포인트, 정확히 같은 바이너리, HTTP 리버스 프록시(reverse proxy, 서버 앞에서 요청을 받아 내부 서버로 넘기는 중계 서버)가 없는 연결이 모두 필요했다. nginx가 앞에 있으면 재현된 익스플로잇은 막히지만 프로세스는 여전히 죽일 수 있다. Node.js 22·24와 Bun은 영향이 없다. 수정 버전은 26.15.1(12월 17일 정규 릴리스에 이미 포함)과 27 알파 0.4.0이며, Node.js 팀은 정규 일정이 아닌 목·금·연휴 직전에 공지한 점을 사과하면서 "치명 등급이라 즉시 공개하는 게 낫다고 판단했다"고 밝혔다([Node.js 보안 공지](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability), [heise](https://www.heise.de/en/news/Node-js-26-15-1-fixes-critical-security-flaw-11566997.html), [Vercel KB](https://vercel.com/kb/bulletin/node-js-json-parse-vulnerability-cve-2026-143945)).
- **행간:** 라우흐의 "재배포 필요 없음"은 Vercel Functions(관리형 런타임)에 한정된다. Vercel 공지도 빌드 환경은 자동 업데이트됐지만, 샌드박스는 기존 인스턴스(특히 스냅샷)를 업데이트된 이미지의 새 샌드박스로 다시 만들어야 하고, Vercel 밖에서 직접 돌리는 Node.js 26(자체 호스팅 Next.js, CI 러너, 로컬 개발, 구형 베이스 이미지 컨테이너)은 26.15.1로 올리고 모든 프로세스를 재시작해야 한다고 적는다. "Functions 패치 완료"가 스택 전체가 안전하다는 뜻은 아니다. 취약점은 Node.js 팀에 따르면 타일러 나이스완더가 Claude와 Anthropic Research 협업으로 신고했다.
- **업계 영향:** Vercel은 새 프로젝트의 기본 런타임이 Node 26.x라 영향 범위가 넓다. AI 코딩 에이전트가 만든 코드가 늘면서, AI가 찾아낸 취약점을 클라우드 사업자가 고객 재배포 없이 일괄 패치하는 모델이 표준이 되어 가고 있다. 같은 날 나델라의 'AI 사이버 세금' 글과 맞물려, 방어자는 공격 속도만큼 패치 속도를 높여야 한다는 과제가 드러났다. 한편 라우흐는 몇 시간 전 "열린 질문 같지만 open은 이미 이겼다"며, AI 에이전트 프레임워크 월간 SDK(Software Development Kit, 개발 도구 모음) 다운로드에서 Vercel AI SDK와 LangChain이 Claude·OpenAI를 앞질렀다는 게시글에 답하기도 했다([게시글](https://x.com/rauchg/status/2134751224343982204), [원 게시글](https://x.com/juampitech/status/2134715147533107489)).

### 논조·다른 시각
- **논조:** 빠른 대응을 내세우는 안정적·실무적인 톤. "재배포 필요 없음"을 앞세운다.
- **논조 점검:** "재배포 필요 없음"은 Functions에만 해당한다. 샌드박스·셀프 호스팅·CI·로컬 Node.js를 쓰는 사용자는 별도 조치가 필요하다. 또 Node.js 팀이 밝힌 RCE는 특정 조건에서만 재현된 사례이고, 조건이 맞지 않아도 서비스 거부는 가능하다. 취약점 공개 시점(12월 17일 정식 릴리스 뒤 뒤늦은 보안 공지, 연휴 직전)도 논란 여지가 있다.
- **다른 시각:**
  - TechMe: "Functions 패치가 샌드박스·빌드·자체 관리 컨테이너까지 덮는다는 뜻은 아니며, 워크로드별로 어느 환경에서 도는지 확인해 Vercel 안내를 따라야 한다"고 짚었다 ([TechMe](https://techmeltd.com/en/blog/vercel-patches-critical-nodejs-26-json-parse-vulnerability-without-redeploys-548bf37d7ffc461af94aaf5fd6d7f6aa6e91e6869f37868f65759e43e723e6a2/)).
  - heise: "프로젝트가 정규 일정을 깨고 연휴 직전에 치명 취약점 공지를 내야 했다"며 업그레이드 후 모든 Node.js 프로세스 재시작을 강조했다 ([heise](https://www.heise.de/en/news/Node-js-26-15-1-fixes-critical-security-flaw-11566997.html)).
  - Vercel 문서: 샌드박스는 새 이미지로 새로 만들고 스냅샷은 다시 저장하라고 안내하며, "Node.js 22·24·Bun은 영향 없다"고 명시했다 ([Vercel KB](https://vercel.com/kb/bulletin/node-js-json-parse-vulnerability-cve-2026-143945)).
  - 예상 쟁점: Node 26.x를 직접 운영하는 조직(CI 러너·구형 컨테이너 이미지)이 연휴 기간에 제때 업그레이드·재시작을 마쳤는지가 다음 확인 지점이다.
