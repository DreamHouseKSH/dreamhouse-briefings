# X 브리핑 — 2026-12-05 (토, KST 아침)

## 1. 기예르모 라우흐 — "100일 뒤 크롬 P-256 경고창… Vercel P-384 가속 배포"
- **게시글:** https://x.com/rauchg/status/2128958956806803699 · 함께: [구형 기기 호환성 평가](https://x.com/rauchg/status/2128963333189693666)
- **날짜:** 2026-12-04 (KST 2026-12-05 06:05~06:23)

### 인용
> "We’re accelerating the rollout of P-384 crypto on Vercel CDN based on Google’s new timelines. In 100 days, websites without post-quantum certificates will show a red screen on Google Chrome (like the one below)... ▪50% of new cert issuances are on P-384 ▪All of the Vercel Hobby tier is enabled so far"

기예르모 라우흐 Vercel CEO는 구글의 새 보안 타임라인에 맞춰 Vercel CDN의 `ECDSA P-384` 인증서 전환을 가속하고 있다고 밝혔다. 이미 신규 인증서 발급의 50%가 P-384로 전환됐으며, Vercel Hobby 티어 전체에 적용을 마쳤고, 호환성 문제도 2014년 이전 안드로이드·사파리 외에는 의미 있는 트래픽 영향이 없다고 설명했다.

### 해석
- **배경:** 구글 크롬 보안팀은 12월 3일 공식 블로그를 통해 **2027년 3월 15일**(약 100일 뒤)부터 `ECDSA P-256` 루트/중간 키를 사용하는 CA 인증서 신뢰를 중단하고, 해당 인증서 체인을 쓰는 웹사이트에 크롬 전체 화면 경고(interstitial)를 띄우겠다고 발표했다([Google Security Blog](https://blog.google/security/keeping-https-connections-safe-in-chrome/)).
- **행간:** 어제 양자내성암호(PQC) 진단 도구를 공개한 데 이어, 오늘은 실제 크롬 경고창 데드라인(3월 15일)을 앞두고 CDN 단의 `P-384`(NSA CNSA 1.0 중간 권고 기준) 자동 교체를 서두르는 모습이다. 완전한 양자내성 인증서(Merkle Tree Certificates, MTC) 보급 전까지 웹사이트 운영자가 당장 막아야 할 '100일 카운트다운'이 시작됐음을 알린 셈이다.
- **업계 영향:** 호스팅·CDN·클라우드 사업자들 사이에서 P-256 인증서 체인 퇴출과 P-384·ML-KEM 하이브리드 TLS 전환 작업이 내년 1분기 최우선 인프라 과제로 떠올랐다.

### 논조·다른 시각
- **논조:** 임박한 브라우저 보안 경고를 구체적 수치와 적용 현황으로 공유하는 실무 중심 어조.

---

## 2. 데미스 허사비스 — 딥마인드 전기 『The Infinity Machine』 FT 올해의 비즈니스 북 수상
- **게시글:** https://x.com/demishassabis/status/2128762910063419759 · 함께: [2010년 창립 미션 회고](https://x.com/demishassabis/status/2128793286521614719)
- **날짜:** 2026-12-04 (KST 2026-12-04 17:06~19:07)

### 인용
> "Huge congrats @scmallaby on winning @FT’s Business Book of the Year for ‘The Infinity Machine'!! I really enjoyed all the hours we spent in deep conversation for the book - thank you for telling the @GoogleDeepMind story and the rise of modern AI with such verve, care and rigour!"

데미스 허사비스 구글 딥마인드 CEO는 30시간이 넘는 심층 인터뷰를 바탕으로 딥마인드와 현대 AI의 부상을 다룬 세바스티안 말라비의 저서 『The Infinity Machine』이 2026 파이낸셜타임스(FT) 올해의 비즈니스 북을 수상한 데 대해 축하를 전했다.

### 해석
- **배경:** 미국 외교협회(CFR) 선임연구원 세바스티안 말라비는 12월 2일 런던 시상식에서 『The Infinity Machine: Demis Hassabis, DeepMind and the Quest for Superintelligence』로 FT·스탠다드차타드 올해의 비즈니스 북 상(상금 3만 파운드)을 수상했다([FT Business Book](https://businessbook.live.ft.com/), [CFR](https://www.cfr.org/articles/sebastian-mallaby-wins-the-financial-times-business-book-of-the-year-for-a-second-time)). 2016년 앨런 그린스펀 전기에 이은 사상 첫 2회 수상이다.
- **행간:** 허사비스는 수상 축하와 함께 "2010년 딥마인드 창립 당시 세웠던 원초적 미션"을 다시 언급하며, 상업적 AI 경쟁 속에서도 과학적 발견과 지능 탐구라는 초기 정체성을 강조했다.
- **업계 영향:** AI 혁명이 단순 기술 뉴스가 아닌 현대 비즈니스·지정학의 중심 서사로 자리매김했음을 상징하는 장면이다.

### 논조·다른 시각
- **논조:** 저자에 대한 감사와 창립 초심에 대한 자부심이 담긴 따뜻하고 진중한 어조.

---

## 3. 일론 머스크 (공유) — `Grok Bot` 본인 번호 통화 연동 & 미국 내 X 체류시간 약 40% 급증
- **게시글:** [Grok Bot 본인 번호 발신](https://x.com/elonmusk/status/2128956352936460702) · 함께: [통화 중 휴대폰 인계](https://x.com/elonmusk/status/2128944699956461746), [a16z X 체류시간 40% 증가](https://x.com/elonmusk/status/2128956434876407969)
- **날짜:** 2026-12-04 (KST 2026-12-05 05:09~05:55)

### 인용
> "RT @bot: A few quality-of-life updates to Grok Bot. Grok Bot can now make calls from your own phone number."
> "RT @DimaZeniuk: BREAKING: 𝕏 time spent up nearly 40% this year in the US, per a16z"

일론 머스크는 X의 AI 에이전트 `Grok Bot`이 이제 사용자 본인의 전화번호로 전화를 걸고, 통화 도중 사용자 휴대폰으로 연결하거나 다시 AI에게 넘길 수 있게 됐다는 업데이트를 공유했다. 또한 올해 미국 내 X 체류시간이 40% 가까이 늘었다는 a16z(안드리센 호로위츠) 분석 인용 글과 함께 X 플랫폼 광고를 독려했다.

### 해석
- **배경:** `Grok Bot`에 발화 속도 조절·이미지 직접 제스처·본인 번호 발신 및 라이브 통화 인계 기능이 잇달아 추가되며, 텍스트·화면 에이전트를 넘어 일상 전화 업무 대행까지 영역을 넓히고 있다.
- **행간:** AI 에이전트 기능 강화와 플랫폼 체류시간 지표 상승을 나란히 내세워, X를 정보 소비·업무 실행·광고 집행이 결합된 슈퍼앱으로 각인시키려는 행보다.
- **업계 영향:** AI 비서가 별도 가상 번호가 아니라 사용자 본인 번호로 발신하고 통화 중 사람과 실시간으로 바통을 주고받는 UX가 전화 대행 에이전트의 새로운 기준으로 부상하고 있다.

### 논조·다른 시각
- **논조:** 제품 개선과 플랫폼 성장 지표를 동시에 밀어 올리는 홍보·추진형 어조.

---

## 4. 얀 르쿤 — "추론은 토큰 공간이 아닌 표현 공간에서 일어나야 — 그래서 JEPA"
- **게시글:** https://x.com/ylecun/status/2128866992077603250
- **날짜:** 2026-12-04 (KST 2026-12-05 00:00)

### 인용
> "If you use stochastic auto-regressive prediction as a way to generate many hypotheses, and then evaluate the various hypotheses and output the best one, the overall process: 1. is no-longer auto-regressive... 2. uses an inference process by search/optimization... 3. but still performs this search in discrete input token space, which works for math and code, but is too restrictive for other domains. Prediction/reasoning must take place in representation space, not token space. (hence JEPA)."

얀 르쿤은 확률적 자기회귀 예측으로 여러 가설을 생성한 뒤 최선의 답을 고르는 방식은 더 이상 순수 자기회귀가 아니라 자신이 20년간 주창해 온 에너지 기반 모델(EBM)의 '탐색과 최적화' 과정이라고 짚었다. 다만 이산적인 입력 토큰 공간에서의 탐색은 수학·코드처럼 기호가 지배하는 영역엔 통하지만 현실 세계에는 너무 제한적이므로, 예측과 추론은 토큰이 아닌 '표현(representation) 공간'에서 일어나야 한다고 강조하며 `JEPA`의 핵심 논리를 재정리했다.

### 해석
- **배경:** 최근 추론 시점 탐색(test-time search)을 결합한 LLM의 성과가 부각되자, 르쿤이 며칠째 이어온 '자기회귀 vs 탐색 vs 표현 공간' 논쟁을 세 줄 요약으로 못 박은 글이다.
- **행간:** LLM 진영이 거둔 코딩·수학 성과를 에너지 기반 탐색 원리로 흡수해 설명하면서도, 연속적인 물리·감각 데이터를 다루는 차세대 AI 주도권은 표현 공간 월드모델(`JEPA`)에 있다는 이론적 쐐기를 박았다.
- **업계 영향:** 토큰 단위 체인 오브 소트(CoT)를 넘어 잠재 표현 공간(latent space)에서 직접 계획·추론하는 월드모델 연구가 차세대 아키텍처의 핵심 분기점으로 떠오르고 있다.

### 논조·다른 시각
- **논조:** 복잡한 아키텍처 논쟁을 1·2·3번 명제로 압축해 정리하는 명쾌한 학술적 어조.
