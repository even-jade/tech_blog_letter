<!-- 이 파일은 posts/2026-12-01.md의 사본입니다. 자동 생성됨. -->
# 2026-12-01 기술 블로그 모음

## [왜 다들 Rust로 다시 만드는 걸까?](https://tech.hancom.com/cpp-to-rust-guide/)
- 회사: 한글과컴퓨터
- 본문 요약: 기존 C++ 코드를 Rust로 다시 써야 하는지를, Rust가 컴파일 단계에서 검사하는 범위와 실제 도입 사례의 공개 수치로 따져 본 글입니다. 소유권·빌림·수명 규칙이 해제된 메모리 접근·깨진 참조·데이터 경합을 막는 원리와, 교착 상태·메모리 누수·로직 오류는 막지 못하는 한계를 C++(RAII, unique_ptr)와 비교합니다. 도입 사례를 새 코드부터 적용(Android), 위험한 부품만 교체(Linux Binder, Chrome 폰트, Windows GDI), 통째로 재작성(Cloudflare Pingora, Discord, fish 셸)으로 나눠 정리합니다.
- 주목할 point: Android는 메모리 안전성 취약점 비율을 76%에서 20% 미만으로 낮췄지만, Pingora의 성과에는 설계 변경도 섞여 있다는 단서를 붙입니다. Go를 고른 TypeScript 네이티브 컴파일러, Rust coreutils의 `date -r` 호환성 버그(Ubuntu 25.10)처럼 바꾸지 않거나 문제를 겪은 사례도 다루고, Bun이 AI 에이전트로 약 53만 줄을 11일 만에 옮긴 사례에서도 기존 동작 검증 비용은 줄지 않았다며 "믿을 수 있는 테스트"를 재작성의 전제로 꼽습니다. 메모리 오류 비중을 숫자로 아는지, 새 코드는 어떤 언어로 쓸지, 옮긴 코드를 무엇으로 검증할지라는 3가지 판단 기준을 제시합니다.
- keyword: #Rust #C++ #메모리안전성 #마이그레이션 #테스트

## [핵심 KPI의 현재값과 변화를 스코어카드로 확인하기](https://on.com2us.com/tech/chart-scorecard-kpi-check/)
- 회사: 게임빌컴투스플랫폼
- 본문 요약: Hive 애널리틱스의 스코어카드 차트를 소개합니다. 차트에 추가한 지표의 기준 시점 수치를 카드로 강조해 보여 주고, 기간 비교(최대 3개)를 설정하면 비교 시점 대비 증감률도 함께 표시합니다. 활성 이용자 수(AU)와 신규 이용자 수(NU)를 하나의 스코어카드로 구성해 지난주 같은 요일·전일 대비 변화를 보는 예시를 단계별로 설명합니다.
- 주목할 point: 차원(국가·마켓·OS 등)을 추가하면 측정값×차원값 조합마다 카드가 나뉘어 표시됩니다. 스코어카드로 반복 확인하는 KPI의 현재 상태와 증감을 먼저 훑고, 변화가 보이는 항목만 라인 차트·테이블로 내려가 상세히 보는 활용 방식을 권합니다.
- keyword: #HiveAnalytics #스코어카드 #KPI #대시보드 #게임데이터

## [이벤트 원본 데이터를 클라우드 스토리지로 내보내기](https://on.com2us.com/tech/event-data-export-cloud-storage/)
- 회사: 게임빌컴투스플랫폼
- 본문 요약: Hive 애널리틱스의 데이터 내보내기 기능을 소개합니다. 최대 30개 이벤트를 선택해 원본 데이터를 CSV 또는 JSON(UTF-8 압축 파일)으로 AWS S3나 Google Cloud Storage에 저장하며, 상용·샌드박스 환경, 날짜, 이벤트 이름 기준으로 구분된 경로에 파일이 생성됩니다. 로그인 이벤트(app_login)를 S3로 내보내는 설정 예시를 단계별로 보여 줍니다.
- 주목할 point: 정해진 경로에 같은 형식의 파일이 쌓이므로 자체 DB 적재나 BI 도구 연결을 반복 가능한 파이프라인으로 만들 수 있습니다. 설정 등록 이후 데이터만 내보내고 과거 데이터는 소급하지 않으며, 이벤트별 추출 데이터가 500MB를 넘으면 해당 이벤트가 제외될 수 있다는 제약이 있습니다.
- keyword: #HiveAnalytics #데이터내보내기 #S3 #GCS #데이터파이프라인

## [씨드앤의 Amazon Bedrock AgentCore 기반 AI 에이전트 구축 사례: DevOps 및 IoT 기기 설치 검증 Agent](https://aws.amazon.com/ko/blogs/tech/seed-and-bedrock-agentcore-ai-agent-devops-iot/)
- 회사: AWS (씨드앤 사례)
- 본문 요약: 냉난방 공조 에너지 관리 서비스(리프)를 운영하는 씨드앤이 Amazon Bedrock AgentCore로 두 에이전트를 구축한 사례입니다. DevOps Agent는 Lambda가 Grafana Loki 로그를 폴링해 실제 오류를 선별하고, Git에서 관련 소스를 찾아 원인 후보·수정 예시를 담은 리포트를 Slack으로 보냅니다. 설치 검증 Agent는 사내 API로 설치 사진과 기기 정보를 받아 온습도 센서·에어컨 컨트롤러·허브의 설치 상태를 통과/재작업/확인 불가/검수자 확인으로 판정합니다.
- 주목할 point: AgentCore Gateway로 Loki·GitHub·사내 API를 MCP 도구로 연결하고, Identity로 외부 API 자격 증명을 업무 코드와 분리했습니다. 오류는 시간·UUID 등을 정규화한 '지문'과 DynamoDB 커서로 중복을 관리하고 심각도별 쿨다운(3~120분)을 둡니다. 설치 판정은 구조화된 출력 스키마 + 코드 검증(누락·중복·잘못된 조건 ID 재질의)으로 모델은 사진 판단과 근거만 맡깁니다. 결과는 오류 선별 정밀도 93%, 원인 분석 기준 부합률 60%, 검수자 판정 일치율 77%였고 처리 시간 목표(120초, 매장당 3분)는 충족했습니다.
- keyword: #AmazonBedrockAgentCore #AI에이전트 #DevOps #IoT #MCP #Observability

## [Text-to-SQL에서 AM Digital Twin까지: Amazon Bedrock AgentCore로 확장한 Datarize AI Studio](https://aws.amazon.com/ko/blogs/tech/datarize-ai-studio-text2sql-to-am-digital-twin-with-bedrock-agentcore/)
- 회사: AWS (데이터라이즈 사례)
- 본문 요약: 데이터라이즈가 Slack 기반 사내 Agent 플랫폼 DAIS를 Text-to-SQL Agent 하나에서 100개 이상의 Agent가 협업하는 플랫폼으로 키우고 Amazon Bedrock AgentCore로 옮긴 과정입니다. Data Agent에 되묻기·결과 검증 단계와 Semantic Layer(스키마, 지표 규칙, Golden SQL, 용어 사전)를 더했고, Agent의 판단 규칙(CLAUDE.md, Agent Card, Skill, hook)을 Behavior Repository로 분리해 현업이 직접 PR로 고치게 했습니다. AM 한 명의 판단 기준을 옮긴 AM Digital Twin이 Data Agent 등 전문 Agent에게 사실 확인을 맡겨 고객 답변 초안을 씁니다.
- 주목할 point: 사람 리뷰 대신 CI(공식 문서 기준 AI 하네스 리뷰 포함)로 병합해 수정이 다음 Turn부터 반영되며, 병합 PR의 73%를 현업 4명이 올렸습니다. Claude Agent SDK runner로 이전하고 feature flag·canary로 호출 경로를 통합했고, Agent 찾기와 호출 권한을 분리(허용 관계 133개)하고 고객 채널은 실행 경로에서 테넌트를 격리했습니다. idle timeout을 120초로 줄이자 /ping이 처리 중인 동기 Turn을 HealthyBusy로 알리지 않아 424 오류가 난 사례 등 운영 문제도 공유합니다.
- keyword: #AmazonBedrockAgentCore #TextToSQL #멀티에이전트 #ClaudeAgentSDK #SemanticLayer #테넌트격리

## [업무 특화 AI의 답변 품질 향상을 위한 설계](https://blog.cslee.co.kr/ontology-based-rag-architecture/)
- 회사: CSLEE
- 본문 요약: 유사도 기반 RAG만으로는 질문의 업무 조건(예: "장애 서버 중 핵심 업무 서비스에 영향을 주고 대체 서버가 없는 것")을 충족하는 개체를 보장하기 어렵다는 문제에서 출발합니다. 온톨로지(OWL)로 업무 개념과 관계를 명시하고, Competency Question을 기준으로 지식을 모델링해 RDF로 표현한 뒤, 자연어 질문을 SPARQL 구조화 질의로 바꿔 조건을 확인하는 방식을 예시와 함께 설명합니다.
- 주목할 point: 질문 해석 → 지식 검색 → 정책 판단(규칙 엔진·업무 로직) → 답변 생성을 계층으로 분리해, 사실은 검색 결과에서·판단은 정책에서 가져오고 LLM은 답변 생성을 맡도록 합니다. 사실 정확성, 조건 충족성, 규칙 준수, 근거 추적성, 맥락 일관성 같은 품질 요소를 설계 단위로 관리할 수 있다는 점을 강조합니다.
- keyword: #RAG #온톨로지 #RDF #SPARQL #LLM #지식그래프

## [PSM(성향점수매칭)기법으로 소방시설 설치 효과 검증하기](https://blog.cslee.co.kr/psm%ec%84%b1%ed%96%a5%ec%a0%90%ec%88%98%eb%a7%a4%ec%b9%ad%ea%b8%b0%eb%b2%95%ec%9c%bc%eb%a1%9c-%ec%86%8c%eb%b0%a9%ec%8b%9c%ec%84%a4-%ec%84%a4%ec%b9%98-%ed%9a%a8%ea%b3%bc-%ea%b2%80%ec%a6%9d%ed%95%98/)
- 회사: CSLEE
- 본문 요약: 무작위 실험이 불가능한 소방 분야에서 관측 데이터로 소방용수시설 설치 효과를 추정하기 위해 성향점수매칭(PSM)을 적용했습니다. 로지스틱 회귀로 성향점수를 구하고 캘리퍼를 둔 1:1 최근접 이웃 매칭 후 SMD로 공변량 균형을 확인했으며, 소방서 거리·화재 유형·발생 시각 등 교란을 통제한 뒤 화재진압시간과 재산 피해액을 중앙값으로 비교했습니다.
- 주목할 point: 매칭 전 단순 비교에서는 진압시간 약 40%, 피해액 절반 가까이 차이가 났지만, 매칭 후에는 진압시간 약 20% 단축·피해액 약 23% 감소(p<0.001)로 효과가 줄어 교란의 크기를 보여 줍니다. 관측되지 않은 교란은 통제 못 함, 균형 진단은 결과변수가 아닌 공변량으로, 매칭 탈락에 따른 검정력 저하, p-값과 효과 크기·신뢰구간 병기 등 적용 시 유의점을 정리합니다.
- keyword: #PSM #인과추론 #데이터분석 #공공안전 #통계

## [공간분석과 SCS-CN 유출 모형을 활용한 지하차도 침수 잠재위험지수 산정 방법](https://blog.cslee.co.kr/underpass-flood-risk-index-catchment-scs-cn/)
- 회사: CSLEE
- 본문 요약: DEM 기반 흐름 추적으로 지하차도 진입부의 상류 집수구역을 산정하고, 토양·토지피복으로 정한 유출곡선지수(CN)와 SCS-CN 모형으로 강우에 따른 유입량을 계산해 잠재침수점수를 만든 뒤, 홍수위험지도·취약지구 등 환경 취약성 점수와 결합해 지하차도별 잠재위험지수를 산정했습니다. 기상청 초단기실황·예보 격자 강우로 현재와 +1~+6시간 뒤 위험단계를 갱신합니다.
- 주목할 point: 지하차도 위치를 도로링크와 공간 매칭해 893건을 자동 보정(114건 수작업)했고, 탐색반경 민감도 분석, 5일 선행강우로 AMC·CN 결정, 2026년 8월 집중호우(일 392mm) 시뮬레이션으로 공통 배수용량 1,000㎥/h를 정했습니다. 관제 시스템에서 전국 888개 지하차도를 표시하며, 노면 배수시설 미반영·외수 침수 미평가·침수 깊이 미반영 등 한계와 보완 방향도 명시합니다.
- keyword: #공간분석 #SCS-CN #침수예측 #GIS #재난안전 #데이터분석

## [ScriptRunner Cloud vs Data Center, 뭐가 다를까?](https://tech.osci.kr/scriptrunner-dc-vs-cloud-differences/)
- 회사: 오픈소스컨설팅
- 본문 요약: Atlassian Data Center vs Cloud 비교 시리즈 3편으로, Jira 애드온 ScriptRunner의 두 버전이 이름만 같은 사실상 별개 제품이라는 점을 설명합니다. Data Center는 Jira와 같은 JVM에서 내부 Java API를 직접 호출하지만, Cloud는 외부 서버에서 REST API와 웹훅으로만 통신하며 Atlassian Connect 종료(2027년 1월)에 맞춰 Forge Remote로 이전 중입니다.
- 주목할 point: 두 버전 사이 스크립트 자동 변환은 없고, Cloud는 기능별로 Groovy·JavaScript(Behaviours)·Jira Expressions(조건·검증기)로 언어가 갈리며 외부 라이브러리 import·Fragments 등에도 제약이 있습니다. 이관 전에 Data Center 스크립트를 HAPI 방식으로 정리하고 Feature Parity를 확인하며, 내부 API 의존·대용량 스크립트를 우선 재설계하라고 권합니다.
- keyword: #Jira #ScriptRunner #AtlassianCloud #Groovy #마이그레이션

## [추천 구좌마다 모델을 만들지 않는 법, KREAM 통합 임베딩과 범용 리트리벌](https://medium.com/kream-%EA%B8%B0%EC%88%A0-%EB%B8%94%EB%A1%9C%EA%B7%B8/%EC%B6%94%EC%B2%9C-%EA%B5%AC%EC%A2%8C%EB%A7%88%EB%8B%A4-%EB%AA%A8%EB%8D%B8%EC%9D%84-%EB%A7%8C%EB%93%A4%EC%A7%80-%EC%95%8A%EB%8A%94-%EB%B2%95-kream-%ED%86%B5%ED%95%A9-%EC%9E%84%EB%B2%A0%EB%94%A9%EA%B3%BC-%EB%B2%94%EC%9A%A9-%EB%A6%AC%ED%8A%B8%EB%A6%AC%EB%B2%8C-870697a5bffd)
- 회사: 크림(KREAM)
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) 추천 구좌마다 후보 생성 모델을 따로 학습·서빙하던 운영 비용과 구좌별 성능 편차를 줄이기 위해, 상품·브랜드·카테고리·유저를 하나의 벡터 공간에 두는 통합 임베딩과 source·target·filter·top_k로 요청하는 범용 리트리벌 API를 만들었습니다. 검색어·클릭 상품 쌍 대조 학습의 공유 bi-encoder로 상품 임베딩을 만들고, 이를 집계해 브랜드·유저 등 벡터를 구성합니다.
- 주목할 point: MRL 기반 128차원 검색으로 v1(768차원) 수준 Recall@10을 유지하면서 전수 검색 시간을 9.85ms→3.20ms, 인덱스를 2.5GB→421MB로 줄였다고 합니다. 조건부 ANN의 낮은 재현율을 피하려 전수 점수 계산과 Roaring Bitmap 필터를 조합했습니다. 원문 확인 불가로 세부 구현은 확인하지 못했습니다.
- keyword: #임베딩 #추천시스템 #Retrieval #MRL #RoaringBitmap

## [켜져만 있던 린트가 다시 일하게 되기까지: ESLint에서 oxlint로](https://techblog.woowahan.com/28843/)
- 회사: 우아한형제들
- 본문 요약: (원문 사이트가 접근 제한 페이지(HTTP 403)를 반환해 원문 확인 불가 — velopers 요약 기반) warn 처리와 변경 파일 중심 검사로 9천 건 넘게 누적된 ESLint 위반, 전체 검사 2분 이상·메모리 5GB 이상, ESLint 8 지원 종료와 eslint-config-airbnb 유지보수 중단 문제를 해결한 과정입니다. 280개 규칙을 린트·AI 룰·포매터·삭제 대상으로 재분류하고 oxlint로 전환했습니다.
- 주목할 point: 코드만으로 일관되게 판정 가능한 규칙은 error 린트로, 의도·예외 판단이 필요한 규칙은 Claude Code AI 룰로 분리했습니다. jsPlugins로 ESLint 규칙 호환성을 확보하고, suppression 파일로 기존 위반 수를 기록해 신규 위반만 막으며 위반이 줄면 기록도 자동 축소합니다. 전체 검사는 약 30초, 자체 규칙 검사는 약 1초 수준이 되었다고 합니다.
- keyword: #ESLint #oxlint #TypeScript #ClaudeCode #monorepo #프론트엔드

## [AI 에이전트에게 작곡을 어디까지 맡길 수 있을까? Claude Code와 DAW로 21곡을 만든 실험](https://insight.infograb.net/blog/2026/12/01/ai-agent-music/)
- 회사: 인포그랩
- 본문 요약: 구간을 통째로 재생성하는 AI 음악 서비스 대신, 음표·악기 단위로 정교하게 고칠 수 있도록 DAW(REAPER)를 중심에 두고 Claude Code 에이전트들에게 작사·작곡·녹음·평가를 나눠 맡겨 21곡을 만든 실험입니다. 작곡 에이전트가 음표를 파이썬 코드로 쓰면 녹음 에이전트가 REAPER에서 악기별 트랙으로 연주·녹음하고, 지휘 에이전트가 단계별 에이전트를 조율합니다. 보컬만 사람이 Suno로 생성했습니다.
- 주목할 point: 곡 작업 10단계 중 7단계를 에이전트와 규칙으로 자동화하고, 장르 선택·보컬 생성·최종 선택만 사람이 맡았습니다. 에이전트는 박자·음량처럼 수치로 측정 가능한 문제를 찾아 고치는 반복 작업에 강했지만, 곡이 정말 좋은지는 사람이 끝까지 듣고 판단해야 했고, 에이전트에게는 구체적인 기준과 규칙이 지켜지는 환경을 세밀하게 구성해 줘야 했다는 교훈을 정리합니다.
- keyword: #ClaudeCode #AI에이전트 #DAW #작곡 #멀티에이전트

## [NPU란? AI 전용 칩 NPU(신경망처리장치)의 개념·원리·쓰임 쉽게 이해하기](https://blog.nota.ai/kr/insights/neural-processing-unit)
- 회사: 노타
- 본문 요약: NPU를 학습된 모델의 추론을 적은 전력으로 빠르게 처리하는 AI 전용 칩으로 소개하고, CPU(노련한 직원 창구)·GPU(창구 수천 개 요금소)·NPU(하이패스 차로) 비유로 역할 차이를 설명하는 입문 글입니다. 스마트폰·노트북·자동차·카메라 등 온디바이스 기기에서 얼굴 인식, 사진 보정, 배경 흐림 같은 기능을 처리하는 쓰임을 소개합니다.
- 주목할 point: NPU가 전력을 적게 쓰는 이유로 명령 해석 과정이 거의 없는 곱셈·덧셈 전용 회로, INT8 같은 짧은 정수 연산, 칩 안 메모리에 숫자를 두고 재사용하는 구조를 꼽습니다. 대신 정해진 연산만 처리할 수 있어, 양자화·그래프 최적화로 NPU가 지원하지 않는 연산 때문에 CPU 등으로 넘어가는 폴백을 줄이는 것이 중요하다고 짚습니다.
- keyword: #NPU #온디바이스AI #양자화 #AI반도체 #추론최적화

## [[SNR301] A leader’s guide to predicting and proving AI value](https://blog.bespinglobal.com/post/snr301-a-leaders-guide-to-predicting-and-proving-ai-value/)
- 회사: 베스핀글로벌
- 본문 요약: (원문 사이트가 HTTP 504 오류를 반환해 원문 확인 불가, velopers에도 요약 없음) 제목 기준으로 리더가 AI 도입 가치를 사전에 예측하고 사후에 입증하는 방법을 다룬 세션(SNR301) 정리 글로 보입니다. 원문을 확인하지 못해 구체적인 내용은 요약하지 않았습니다.
- 주목할 point: 원문 확인 불가로 세부 내용·수치는 확인하지 못했습니다. 원문 링크에서 직접 확인이 필요합니다.
- keyword: #AI가치 #ROI #리더십 #세션정리

## [개발 대가의 원칙을 설계와 코드 리뷰에 적용한 AI 스킬: Software Council로 설계 결정을 구현과 검증으로 연결한 과정](https://techblog.samsung.com/blog/article/113)
- 회사: 삼성전자
- 본문 요약: (원문 사이트가 응답 오류(HTTP 520)를 반환해 원문 확인 불가 — velopers 요약 기반) 마틴 파울러의 점진적 변경과 마이클 페더스의 기존 동작 검증 원칙을 설계·코드에 적용하는 Codex 스킬 Software Council을 만들어, 설계 결정을 구현과 검증 단계로 연결한 과정을 소개합니다.
- 주목할 point: 실패한 테스트의 재실행 기준을 세워 구현과 회귀 테스트에 반영했고, AI 리뷰에서 발견한 완료 응답 누락을 재현한 뒤 예외 처리 수정과 테스트로 검증했습니다. 재실행 조건을 명시적으로 정의하고, AI 리뷰 지적을 재현 가능한 테스트·회귀 검증으로 연결하라는 점을 적용 포인트로 제시합니다. 원문 확인 불가로 세부 구현은 확인하지 못했습니다.
- keyword: #Codex #AI코드리뷰 #회귀테스트 #예외처리 #리팩터링
