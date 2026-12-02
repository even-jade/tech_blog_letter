<!-- 이 파일은 posts/2026-12-02.md의 사본입니다. 자동 생성됨. -->
# 2026-12-02 기술 블로그 모음

## [빌드만 올리면 서명·공증·배포까지: 셀프호스팅 앱 스토어 Alley](https://medium.com/wantedjobs/%EB%B9%8C%EB%93%9C%EB%A7%8C-%EC%98%AC%EB%A6%AC%EB%A9%B4-%EC%84%9C%EB%AA%85-%EA%B3%B5%EC%A6%9D-%EB%B0%B0%ED%8F%AC%EA%B9%8C%EC%A7%80-%EC%85%80%ED%94%84%ED%98%B8%EC%8A%A4%ED%8C%85-%EC%95%B1-%EC%8A%A4%ED%86%A0%EC%96%B4-alley-4c5e3ec5bdc3)
- 회사: 원티드
- 본문 요약: 사내 macOS 앱의 Developer ID 서명·공증·배포·자동 업데이트를 하나로 묶은 셀프호스팅 앱 스토어 Alley를 소개합니다. Docker 기반 서버, 인증서를 보관하는 macOS 서명 워커, 사용자용 스토어 앱의 3개 구성요소로 빌드 업로드부터 출시·설치·업데이트까지 연결했습니다. 파일 공유 기반 배포에서 최신 버전·제작자·신뢰성 확인이 어렵고, App Store 샌드박스 제약으로 사내 도구 기능이 막히던 문제가 출발점입니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 개인키 격리를 위해 워커가 서버로 폴링 연결하고 인바운드 포트를 열지 않는 구조, 스토어 앱 업데이트와 Sparkle appcast 기반 앱별 업데이트의 이중 경로, CLI·MCP로 업로드·서명 상태 확인·출시를 자동화한 점이 핵심입니다. 인증서·개발자 프로그램 만료 전 단계별 알림도 갖췄고, 2개월여 시범 운영에서 11개 앱·45개 버전을 출시했습니다.
- keyword: #macOS #코드서명 #공증 #Docker #MCP #배포자동화

## [[SNR303] A leader’s guide to advanced teams models in an agentic world](https://blog.bespinglobal.com/post/snr303-a-leaders-guide-to-advanced-teams-models-in-an-agentic-world/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 세션 리뷰로, AI 에이전트 시대에 업무 무게중심이 코드 생성에서 명세·검증·책임으로 옮겨 가는 상황에서의 조직 구조, 오너십, 주니어 육성 전략을 다룹니다. 3~5명 스쿼드의 분리·배포·복귀 구조, 에이전트가 원인 진단·조치안을 내고 사람이 최종 판단하는 온콜 흐름, 모든 프로덕션 에이전트에 실명 오너를 두는 방식을 소개합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 반복 승인 요청을 무비판적으로 승인하게 되는 문제를 피하려 Human-on-the-Loop로 전환하고, 섀도우 모드에서 같은 케이스를 병렬 처리해 사람과 비교 평가합니다. 제재 심사 사례에서 에이전트 직접 결정 60% 이상·정확도 96%를 소개하며, 실패 테스트 삭제 같은 AI 지름길을 막는 LLM 외부 하드 게이트와 "LOG ONLY FIRST → THEN ENFORCE" 점진 적용을 강조합니다.
- keyword: #AI에이전트 #거버넌스 #조직설계 #HumanOnTheLoop #reInvent2026

## [하루 150만건의 에러, AI로 자동 사냥하기](https://tech.channel.io/kr/articles/frontend-observability-ai-10bb47e3)
- 회사: 채널톡
- 본문 요약: 아무도 보지 않던 Datadog 알림방 문제에서 출발해, 웹 제품 '웍스'의 성능 기준·에러 수집 구조·모니터링을 통째로 개편하고 알림을 AI 에이전트 '오토픽서'가 받아 수정 PR까지 올리게 만든 과정입니다. 부팅·방 전환·전송·수신 등 7개 지표의 목표를 정하고, 에러를 critical/error/warning으로 나눠 영역별 에러 바운더리·fingerprint·sourcemap으로 누락과 중복 없이 수집하도록 바꿨습니다. 기준을 그대로 14개 Datadog 모니터로 옮기고, 장애·대규모 확산만 사람에게 직접 알립니다.
- 주목할 point: 하루 150만 건이던 에러 로그를 약 4천 건으로, critical을 하루 3,750건에서 300건 수준으로 줄였고 분류된 에러 비중은 0.9%→74%가 됐습니다. 오토픽서는 "해결"을 PR이 아닌 배포 후 3영업일 무재발·제보자 확인으로 정의하고, 원인을 모르면 계측 PR부터 올리며, 판단은 LLM이·단계 전이와 기한은 서버가 결정적으로 처리합니다. 28일간 117건을 접수해 44건을 프로덕션에 배포했고, 배포까지 중앙값 8.6영업시간이 걸렸습니다(자동 머지는 없음).
- keyword: #Datadog #프론트엔드 #관측성 #에러트래킹 #AI에이전트 #LLM

## [[SNR302] A leader’s guide to the AI you haven’t seen yet](https://blog.bespinglobal.com/post/snr302-a-leaders-guide-to-the-ai-you-havent-seen-yet/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 세션 리뷰로, 장기 실행 AI 에이전트를 대비한 리더의 의사결정 방식을 다룹니다. 모델 성능·비용·응답 속도·가용성 변화에 맞춰 AI 투자 전제와 재검토 시점을 기록하고, 에이전트의 탐색·실행·결과 전달 단계별로 권한을 분리하는 설계를 제안합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: AI 비용을 호출당 추론 단가가 아니라 데이터 저장·인적 검토까지 포함한 "작업 완료 비용"과 성과로 평가하자는 관점, 운영 중 허용 범위·중단 조건·사후 검토 증거를 통한 런타임 검증, 되돌리기 어려운 결정의 사전 검토 강화가 핵심입니다. 실패 실험의 가정과 원인을 법무·재무·인사 등 교차 기능 조직과 공유하라고 권합니다.
- keyword: #AI에이전트 #AI비용 #런타임검증 #권한관리 #reInvent2026

## [AI FinOps로 EKS 비용 최적화, 월 $291에서 $29로 – AWS re:Invent 2026 현장 리뷰](https://tech.cloud.nongshim.co.kr/blog/aws/4660/)
- 회사: 농심데이터시스템
- 본문 요약: re:Invent 2026 워크숍 COP324(AI-Powered FinOps) 실습기입니다. Kiro AI 에이전트가 비용 데이터 수집·이상 분석·kubectl 명령 생성을 맡고 엔지니어가 검토·승인하는 방식으로, c8g.large ON_DEMAND 5노드(월 $291) EKS 환경을 진단했습니다. 웹 서비스는 CPU requests가 실사용의 10~200배로 과다했고, 학습 워크로드는 과소 요청으로 한 노드에 몰려 103%까지 포화된 "Requests Drift"가 원인이었습니다.
- 주목할 point: requests 조정+HPA(월 $174.67, 40%↓) → 학습 잡 CronJob화·scale=0·VPA($121.39, 58%↓) → Spot 전환($29.37, 90%↓) 순으로 줄였고, Spot보다 requests 정확도가 먼저라는 점을 강조합니다(부정확한 requests 위에 Spot을 얹으면 중단 시 연쇄 장애 위험). Measure First, Right-size Before Scale, Automate Governance, Architect for Cost의 AI FinOps 4원칙을 정리했습니다.
- keyword: #EKS #Kubernetes #FinOps #Spot #VPA #HPA #Kiro

## [[KEY001] Developer Keynote](https://blog.bespinglobal.com/post/key001-developer-keynote/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 Developer Keynote 리뷰입니다. 코딩 에이전트로 코드 작성 속도는 빨라졌지만 배포·협업·신뢰성·품질 보장이 새 병목이 됐다고 보고, AWS Amplify 기반 로컬 풀스택 개발·프리뷰/운영 배포·카나리 배포와 즉시 롤백 흐름, 테스트·린터·브라우저 기반 자체 검증 루프를 소개합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 에이전트의 제안은 격리·사실 기반 추론·시스템 검증을 거친 뒤 실행해야 한다는 원칙, 하네스에서 도구 결과 분리·컨텍스트 캐싱·작업별 도구 축소로 토큰·지연을 관리하는 방법, Shared Kiro Crew(메모리·스킬·스케줄 공유)와 Project C2(모델 제안+자동 추론 검증으로 동시성·분산 버그 탐색)가 소개됐습니다. 프롬프트 지시만으로는 부족한 권한 통제와 에이전트가 수정할 수 없는 감사 로그의 필요성도 짚습니다.
- keyword: #AWS #AI에이전트 #Amplify #Kiro #하네스 #reInvent2026

## [FE News 26년 12월 소식을 전해드립니다.](https://d2.naver.com/news/4996935)
- 회사: 네이버 D2
- 본문 요약: 네이버 FE 엔지니어들이 큐레이션한 12월 FE 소식입니다. 배달의민족 웹뷰의 인라인 스크립트로 번들보다 먼저 API를 요청해 LCP를 25.2~36.0% 줄인 Vite 플러그인 critical-script, React Server Components 인증 없는 원격 코드 실행 취약점(CVE-2026-126187, CVSS 9.5), Next.js 16.5 canary의 실험적 Go Route Handler(route.go), TypeScript 7.1 Beta, AI 에이전트용 React DevTools(react-devtools-cdt-mcp)를 다룹니다.
- 주목할 point: RSC 취약점은 react-server-dom-* 19.0.9/19.1.10/19.2.9/19.3.1, Next.js 16.4.5/15.5.29 이상으로 올려야 합니다. route.go는 CPU 집약 라우트에서 처리량 6.6~10.6배였지만 I/O 대기 위주 엔드포인트는 빨라지지 않았고, TypeScript 7.1 Beta는 7.0 대비 빌드 시간 13.2~46.6%·메모리 15.8~49.6% 감소를 보였습니다.
- keyword: #React #Nextjs #TypeScript #보안취약점 #웹성능 #FENews

## [하나의 질문을 여럿이 나눠 맡는 구조: 멀티에이전트](https://blog.cslee.co.kr/%ed%95%98%eb%82%98%ec%9d%98-%ec%a7%88%eb%ac%b8%ec%9d%84-%ec%97%ac%eb%9f%bf%ec%9d%b4-%eb%82%98%eb%88%a0-%eb%a7%a1%eb%8a%94-%ea%b5%ac%ec%a1%b0%eb%a9%80%ed%8b%b0%ec%97%90%ec%9d%b4%ec%a0%84%ed%8a%b8/)
- 회사: CSLEE
- 본문 요약: 이해와 생성, 검색과 판단, 생성과 검증을 분리하고 에이전트들이 서로 직접 호출하지 않고 TypedDict 기반 공유 상태 객체로 값을 주고받는 멀티에이전트 구조를 설명합니다. 법령·판례·매뉴얼을 근거로 답하는 경찰관용 지식보조 챗봇을 사례로, 가드레일 검사→문맥 분류→대응 판단→의도 분류→근거 검색→답변 생성→인용 검증의 단계와 오케스트레이터·연계·대화 에이전트의 경계를 정리했습니다.
- 주목할 point: 의도 분류는 키워드 규칙·ML 분류기·LLM 세 표의 다수결로 정하고 누가 어떻게 판정했는지 기록합니다. 첫 질문은 규칙으로 검색 질의를 만들고, 결과가 부실할 때만 확장 검색하며, 독립 판정은 병렬로 출발시켜 호출 수를 줄였습니다. 보조 단계 실패는 결과만 비우고 진행하며, 프롬프트 예산을 이번 턴 근거→대화 이력→되살린 자료 순으로 배분하지 않아 긴 대화에서 근거가 통째로 빠졌던 실패 사례도 공유합니다.
- keyword: #멀티에이전트 #RAG #LLM #오케스트레이션 #챗봇

## [은어·변형어 텍스트 분류를 위한 전처리 방법론: 온라인 불법·유해 게시물 사례](https://blog.cslee.co.kr/text-preprocessing-for-slang-and-obfuscated-text/)
- 회사: CSLEE
- 본문 요약: 천 건 남짓의 소규모·클래스 불균형·라벨 노이즈·적대적 텍스트라는 조건에서 불법·유해 의심 게시물을 이진 분류(LightGBM·XGBoost·RandomForest soft voting 앙상블)한 경험을 전처리 중심으로 정리했습니다. 과거 신고 데이터는 회피 유형 파악·물질명 사전 구축 등 도메인 지식 추출에만 쓰고, 학습에는 예측 대상과 형식·분포가 같은 데이터만 사용했습니다. 전각·서체 변형 문자는 NFKC, 자모 분리는 공백 제거 후 NFC 재결합, 명칭 중간 특수문자는 제거하는 식으로 회피 유형별 정규화 단계를 짝지었습니다.
- 주목할 point: URL 조인 전 프로토콜·끝 슬래시·utm 파라미터 표기를 통일하지 않으면 실제 양성이 음성으로 라벨링되는 함정을 짚습니다. 라벨 노이즈는 넓게 잡기(물질 키워드 AND 거래·연락처)→반작용 제거(뉴스·광고 환원, '해피벌룬'·'웃음가스' 같은 중의어)→중복 간 일관성의 3단계로 보정하고 원본·단계별 라벨을 별도 컬럼으로 보존했습니다. 작은 데이터에서는 모델 복잡도보다 입력 품질과 분포 일치가 중요했다고 결론짓습니다.
- keyword: #NLP #텍스트분류 #유니코드정규화 #라벨노이즈 #한국어NLP

## [[고객 사례] 경상북도, kt cloud와 함께 지역 공공 클라우드 및 AX의 기반을 마련하다](https://tech.ktcloud.com/entry/2026-12-gyeongbuk)
- 회사: KT 클라우드
- 본문 요약: 경상북도가 kt cloud와 2025년 5월 개소한 경북 AI 클라우드 데이터센터로 도내 공공 정보시스템 일부를 옮기는 시범 전환을 추진하는 사례를 경북도청 담당자 인터뷰로 소개합니다. 시스템 변경 부담을 줄이려 기존 Classic 환경의 서버 이미지를 활용하는 마이그레이션 방식을 검토하고, 기관별 프로젝트 분리와 통합 모니터링, 보안 랜딩존으로 관리 영역과 서비스 운영 영역을 나누는 운영·보안 체계를 살펴보고 있습니다.
- 주목할 point: 기관마다 보안 요구사항이 달라 공통 관리 영역과 개별 운영 영역을 구분하는 것이 핵심이며, kt cloud가 전담 PM과 기술 인력을 배정하고 지역 MSP(피플데이타)에 아키텍처 설계·구축 가이드를 제공했습니다. 향후 서울·경북 리전 연계 재해복구(DR)와 재난 대응·돌봄 등 생활 밀착 분야의 AI 활용(AX)으로 확장할 계획입니다.
- keyword: #공공클라우드 #마이그레이션 #랜딩존 #DR #AX #ktcloud

## [하네스는 낡는다: 갱신 가능한 하네스 구조 만들기](https://blog.cslee.co.kr/harnesses-go-stale-building-an-reuseable-harness-structure/)
- 회사: CSLEE
- 본문 요약: AGENTS.md 같은 에이전트 지시 파일에 규칙이 누적·화석화·충돌하고, 에이전트가 작은 교정을 과잉 일반화해 하네스가 낡는 문제를 다룹니다. 에이전트가 주석과 문서를 근거로 우회책(명령형 타이머)을 정당화해 코드베이스 전체로 퍼진 사례, 컨텍스트 파일이 성공률을 유의하게 높이지 못하고 추론 비용만 평균 20% 넘게 늘렸다는 Evaluating AGENTS.md 연구를 근거로, 오래된 코드베이스 자체도 지시가 된다고 지적합니다.
- 주목할 point: 갱신 가능한 하네스의 조건으로 ① 규칙마다 막으려는 실패·추가 맥락·폐기 조건을 (커밋 메시지 등에) 기록, ② 기계 판정 가능한 규칙은 lint·타입·테스트로 이전하고 특정 작업용은 스킬로 분리, ③ 원인 소멸·모델 변경·코드 이전·중복·충돌 시 삭제, ④ 모델·주요 라이브러리 변경 시와 정기 점검을 제안합니다. 지시 파일 커밋은 추가가 대부분이고 삭제는 적다는 Agent READMEs 연구도 인용합니다.
- keyword: #AI에이전트 #하네스 #AGENTSmd #컨텍스트엔지니어링 #LLM

## [Decision Model로 RAG 파이프라인 최적화하기](https://aws.amazon.com/ko/blogs/tech/optimize-rag-architecture-with-decision-model/)
- 회사: AWS
- 본문 요약: RAG 파이프라인의 일을 후보 간 미세 비교인 "순위 매기기"와 입력 하나에 대한 예/아니오·분류인 "판단"으로 나누고, 선택지와 확률을 함께 돌려주는 decision model을 어느 지점에 쓰는 게 유리한지 KorQuAD로 검증했습니다. Strands Agents 애플리케이션이 검색 필요성·문서 합격선·groundedness gate의 세 판단을 decision model에 맡기고, 검색·순위는 BGE-m3와 bge-reranker, 생성은 Amazon Bedrock의 Claude가 담당하는 구성입니다.
- 주목할 point: 판단 3곳에서 decision model은 최신 LLM 판정과 대등하거나 앞서면서(검색 필요성 0.933, groundedness 0.977) 약 10배 빨라, query당 판단 오버헤드가 약 8.5초→0.23초로 줄었습니다. 확률 filter는 top-20을 평균 1.8개로 줄이면서 정답의 99.3%를 보존했습니다. 순위 품질은 v2 decision model이 cross-encoder를 앞서지만 지연 민감한 핫패스에는 65ms reranker를 권장하며, 확률 threshold와 판정 프롬프트는 자기 데이터로 보정·재검증해야 한다고 강조합니다.
- keyword: #RAG #LLM #AmazonBedrock #Reranker #DecisionModel

## [Hermes 기반 AI 에이전트 구축 사례: 개발자 없는 회사의 하루 1004회 무인 자동화](https://insight.infograb.net/blog/2026/12/02/hermes-ai-agent-case/)
- 회사: 인포그랩
- 본문 요약: 임직원 10명 미만, 전담 개발자가 없는 고객사 A사에 2026년 9~11월 Nous Research의 오픈소스 Hermes Agent 기반 AI 에이전트 환경을 구축한 사례입니다. 사람이 호출할 때만 쓰는 '도구형' 대신 Slack 채널에 상주하며 예약된 시각에 스스로 일하는 '동료형'을 택했고, 회사 자료를 모으는 지식 저장소(지식 DB·LLM Wiki)와 에이전트 6개를 사무실 Mac mini 한 대에 설치했습니다.
- 주목할 point: 11월 12일 하루 예약 작업 1004회를 실패·누락 없이 실행했고, A사가 역할 템플릿으로 에이전트 4개를 직접 만들고 스킬 52종을 직접 추가했습니다. Slack 승인 카드, 감시기·일일 요약, Mac mini 밖 백업·감시 등 안전망을 두었고, 검수 시연에서 전체 정지 명령 47초 만에 작업 배정이 멈췄습니다. 에이전트가 승인 범위를 벗어나는 인증 복구는 고친 척하지 않고 사람에게 넘긴 사례도 소개합니다.
- keyword: #AI에이전트 #Hermes #Slack #업무자동화 #MacMini

## [두 개발자가 AI와 배포몬을 만든 7주](https://techblog.samsung.com/blog/article/114)
- 회사: 삼성전자
- 본문 요약: 두 개발자가 7주 동안 배포 일정과 담당 결함을 보여 주는 Windows 위젯 '배포몬'을 만든 이야기입니다. 이미지 생성 도구와 Codex를 활용해 캐릭터 '새싹이'를 구현하고, 표정별 디자인을 보정하며 위젯형 개발 도구에 일정·결함 정보를 시각화했습니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 개발 도구에 캐릭터를 입혀 배포 일정·결함 정보를 위젯으로 상시 노출하는 접근과, 생성형 AI 도구로 캐릭터 에셋을 만들고 표정 디자인을 사람이 보정한 협업 방식이 눈에 띕니다.
- keyword: #Windows #위젯 #Codex #생성형AI #개발도구
