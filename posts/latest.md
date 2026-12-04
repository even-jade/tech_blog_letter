<!-- 이 파일은 posts/2026-12-04.md의 사본입니다. 자동 생성됨. -->
# 2026-12-04 기술 블로그 모음

## [[SNR310] A leader’s guide to what your board must know about AI (and shouldn’t)](https://blog.bespinglobal.com/post/snr310-board-must-know-ai-shouldnt/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 리더 대상 세션 리뷰로, 이사회의 AI 거버넌스를 파일럿 수·지출·사용자 수 같은 활동 지표(Heat)에서 성과·방향 중심의 의사결정(Light)으로 옮기는 방법을 다룹니다. AI 전략, 윤리·법적 책임, 재무·운영 영향, 리스크, 이해관계자 신뢰, 혁신 보호를 이사회의 6대 관심사로 제시하고, 중단 대상 선정·최종 책임자 지정·확률적 AI 적용 범위·롤백/중지 권한·성과 검증을 이사회 고유 역할로 정리합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 생성형 AI에만 집중해 기존 ML·컴퓨터 비전 등 전사 AI 현황을 놓치는 문제, 공동 책임 구조로 책임 주체가 모호해지는 문제를 경고합니다. 정책 문서 수준이 아니라 즉시 중지·축소·되돌리기가 가능한 통제 장치, 45일 현업 밀착 스프린트, 비승인 AI 사용을 드러내는 'AI 사면' 등을 실천 방안으로 제안합니다.
- keyword: #AI거버넌스 #이사회 #리더십 #HumanInTheLoop #reInvent2026

## [[SNR320] A leader’s guide to what separates AI leaders from the rest](https://blog.bespinglobal.com/post/snr320-separates-ai-rest/)
- 회사: 베스핀글로벌
- 본문 요약: AI 선도 조직의 운영 사례를 바탕으로, 개발 속도가 빨라진 뒤 병목이 과제 선정·조율·승인 절차로 옮겨갔다는 점을 짚은 re:Invent 2026 리더 세션 리뷰입니다. 에이전트별 접근 범위·행동 권한·검증 증거와 외부 통제 규칙에 기반한 운영, 로그인 수·도입률 대신 업무 결과와 실험·학습 축적 중심의 성과 측정을 제안합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 중간 계층을 줄이고 주니어 인재를 유지해 시니어 풀을 준비하는 '모래시계형 조직', 법무·보안·감사 검토를 개발과 병행하는 위험 수준별 승인 체계가 눈에 띕니다. 과도한 규제는 현장 우회를 부르고, 에이전트가 늘면 사람의 검토 역량이 한계가 된다는 점도 함께 경고합니다.
- keyword: #AI전략 #에이전트 #조직설계 #성과측정 #reInvent2026

## [[KEY005] Technical Innovations Keynote](https://blog.bespinglobal.com/post/key005-technical-innovations-keynote/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 기술 혁신 키노트 리뷰로, 에이전트 AI 평가 기준을 지연 시간·토큰당 비용에서 작업 완료율·작업당 비용·작업 시간으로 바꾸고 데이터센터 전력·AI 가속기·네트워크·스토리지·모델을 풀스택으로 공동 설계하는 AWS 전략을 정리합니다. Trainium3/3SR의 Prefill·Decode 분리와 EFA 연결, Trainium4의 대규모 칩 밀결합 구조, Physalia 셀 기반 EBS Adaptive Volumes 등을 소개합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: Amazon Ergo MoE 모델을 Trainium에 맞춘 하드웨어-모델 공동 설계, 공장 사전 제작·로봇 제조로 단축한 Trainium3 설치, 패키지를 격리 샌드박스에서 실행·스캔하는 Package Hound 같은 공급망 보안 자동화가 핵심입니다.
- keyword: #AWS #reInvent2026 #Trainium #EFA #EBS #공급망보안

## [포스트 퀀텀 암호화는 여전히 안전합니다](https://blog.cloudflare.com/ko-kr/pq-is-still-safe/)
- 회사: Cloudflare
- 본문 요약: 11월 30일 Anthropic이 발표한 격자 기반 암호 논문(ML-KEM·ML-DSA의 기반인 Module-LWE·Module-SIS를 푸는 이론적 양자 알고리즘)에 대해, 실제 배포된 암호 시스템에는 영향이 없다고 설명하는 글입니다. 단순 구현에도 최소 수십억 개의 논리 큐비트가 필요하고(현재는 수천 개 수준), 실제 매개변수에서는 은하보다 많은 자원이 드는 '은하적 알고리즘'이라 현재 최고의 고전 공격보다도 여러 자릿수 느리다는 근거를 제시합니다.
- 주목할 point: Cloudflare에 들어오는 사람 생성 트래픽의 73%가 이미 포스트 퀀텀 암호화로 보호되며, 양자 컴퓨터는 격자 기반보다 RSA·타원곡선을 훨씬 먼저 깨뜨릴 가능성이 크므로 PQ 전환을 계속해야 한다는 입장입니다. AI는 암호의 안전성 자체가 아니라 '정확한 보안 수준을 얼마나 빨리 이해하느냐'를 바꾼다는 관점도 정리했습니다.
- keyword: #포스트퀀텀 #ML-KEM #ML-DSA #격자암호 #양자컴퓨팅 #암호화

## [이번 온콜은 누구예요?](https://techblog.jobkorea.co.kr/%EC%9D%B4%EB%B2%88-%EC%98%A8%EC%BD%9C%EC%9D%80-%EB%88%84%EA%B5%AC%EC%98%88%EC%9A%94-231610caf2a8)
- 회사: 잡코리아
- 본문 요약: Slack 장애 제보의 화면명·오류 문구·상황 설명을 바탕으로 관련 코드와 담당 팀을 찾아 초기 조사를 돕는 AI 온콜봇을 소개합니다. 웹·서버·모바일별 스킬을 둔 AI가 실행 시점, 추가로 확인할 코드, 질문할 대상을 정리하고, 조사 당시 코드 버전과 실제로 읽은 줄 링크를 Slack 답글과 관리 웹에 남깁니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 코드 버전 고정, Slack 전송 뒤 실제 스레드 우선 확인, 재태그 시 새 댓글만 근거로 반영하고 기존 추측은 빼는 방식으로 조사 신뢰성을 관리합니다. 비슷한 시각의 서버·브라우저 오류만으로 원인을 단정하지 않는 등 조사 시 주의 원칙도 정리했습니다.
- keyword: #온콜 #AI에이전트 #Slack #장애대응 #개발생산성

## [그냥 넘기던 약관, 제대로 이해하게 만들 수 있을까?](https://toss.tech/article/terms)
- 회사: 토스
- 본문 요약: 토스뱅크 대출의 '온라인 설명의무' 화면 개선기입니다. 기존 화면은 전환율 90%였지만 사용성 테스트에서 대부분 내용을 읽지 않고 버튼만 누르는 것으로 드러났고, 금융소비자보호법 제19조가 요구하는 '이해할 수 있도록' 설명하는 데 실패하고 있었습니다. 문구 변경 불가·퍼널 증가 금지·한 화면 한 문장 방식 실패라는 제약 속에서, 은행 창구 직원이 서류에 형광펜을 그으며 설명하는 경험을 화면으로 옮겼습니다.
- 주목할 point: 실제 2단 약관 '종이' 위에 모바일 프레임을 '카메라'처럼 올려 보는 위치만 옮기고, 핵심 문장에 형광펜을 긋고, 마지막에 종이 전체로 줌아웃하는 인터랙션을 설계했습니다. 탭 수가 4번에서 8번으로 늘었는데도 전환율은 4.6%p 올랐고, 서류봉투 마무리 등 이해에 도움이 되지 않는 시안은 과감히 뺐습니다.
- keyword: #UX #인터랙션디자인 #금융소비자보호법 #설명의무 #토스뱅크

## [[상품 소개] 제로 트러스트 보안의 시작, Secure Access 출시](https://blog.naver.com/n_cloudplatform/224504043256)
- 회사: 네이버 클라우드 플랫폼
- 본문 요약: 공공 클라우드에서 제공하던 제로 트러스트 기반 접근제어 서비스 Secure Access를 12월 1일부터 민간·금융 클라우드까지 확대 제공한다는 소개 글입니다. SSO·MFA와 Sub Account 연동 역할별 권한 관리, 기기 상태·접속 시간·네트워크·MAC 주소·애플리케이션 조건 기반 접근 정책, SDP(소프트웨어 정의 경계) 기반 세분화된 리소스 접근 제어, 접속·정책 변경 이력 모니터링을 제공합니다.
- 주목할 point: 정책 위반 알림과 정책 백업·복원 기능이 새로 추가됐고, Object Storage 연동으로 로그를 장기 보관해 감사 대응에 쓸 수 있습니다. SaaS 형태라 별도 보안 장비 없이 제로 트러스트 접근 제어를 도입할 수 있다는 점을 강조합니다.
- keyword: #제로트러스트 #SecureAccess #SDP #접근제어 #NCP #보안

## [[SNR309] A Leader’s Guide to Why Agentic AI Just Made Your Data Problem Urgent](https://blog.bespinglobal.com/post/snr309-agentic-ai-made-data-problem-urgent/)
- 회사: 베스핀글로벌
- 본문 요약: 사람의 해석과 수작업 보정에 의존하던 데이터는 AI 에이전트가 소비하기 어렵다는 문제의식에서, 데이터를 명확한 계약·소유자·품질 신호를 갖춘 '에이전트용 데이터 제품'으로 전환하는 전략을 정리한 re:Invent 2026 세션 리뷰입니다. 데이터 사전·쿼리 라이브러리·리니지·문서 지식 베이스를 묶은 컨텍스트 계층과 Rethink·Rewire·Realize 프레임워크를 소개합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: AWS 마케팅 사례에서 에이전트 정확도가 5%에서 82%로, 실행 시간이 12분에서 30초 미만으로 줄고 데이터 요청 티켓이 90% 감소했다고 합니다. 전사 데이터 정비보다 단일 비즈니스 사용 사례부터 좁게 시작하라고 권합니다.
- keyword: #에이전틱AI #데이터제품 #데이터거버넌스 #컨텍스트엔지니어링 #reInvent2026

## [Microsoft Purview – 기능(3)](https://blog.megazone.io/2026/12/04/microsoft-purview-%ea%b8%b0%eb%8a%a53/)
- 회사: 메가존클라우드
- 본문 요약: Microsoft Purview 시리즈 3편으로, 3.1~3.3에서 확인한 라이선스 조건을 기능 단위로 모은 매핑 표입니다. E3에는 수동 민감도 레이블, Exchange·SharePoint·OneDrive DLP, Audit(Standard), eDiscovery 검색·보존·내보내기, 정적 범위 보존이 포함되고, 자동 레이블·Endpoint DLP·Insider Risk Management·Audit(Premium)·Records Management 같은 자동화·탐지·조사 기능은 E5 계열이 필요하다고 정리합니다.
- 주목할 point: OCR, Data Security Investigations, Microsoft 365 외 AI 앱 데이터 처리는 사용자 라이선스와 별도로 Azure 종량제로 과금되고, Fabric DLP·타사 SASE 연동처럼 라이선스와 종량제가 모두 필요한 기능도 있습니다. Copilot 상호작용의 감사·eDiscovery·보존 조건을 따로 표로 묶었고, 문서 간 상충되는 항목은 '확인 필요'로 표시했습니다.
- keyword: #MicrosoftPurview #라이선스 #DLP #eDiscovery #Copilot #컴플라이언스

## [날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며](https://techblog.woowahan.com/28592/)
- 회사: 우아한형제들
- 본문 요약: 하루 평균 20개의 에러 알람을 수동으로 조사하던 온콜 부담을 줄이려고 만든 에러 분석 AI 에이전트 개발기입니다. 단일 LLM 에이전트는 날짜 계산 오류, 시스템 구조 추측, 확증 편향, 도구 호출 예산 소진 문제를 보였고, 이를 코드 기반 초동 정보 수집 → 가설 생성 → 가설별 독립 조사자 병렬 실행 → 평가자의 가설 채택·심층 조사 → 별도 검증자의 근거·과장 검증 구조로 바꿨습니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 계산과 정해진 조회는 LLM 이전 코드 단계로 빼고, 사람이 검수한 YAML 서비스 지도(모듈·외부 호출·큐·토픽·주문 상태 흐름)를 제공했습니다. 274건 골드셋·블라인드 실행·6개 항목 루브릭으로 평가해 첫 정보 제공 중앙값이 3분 33초에서 30초로, 결론 도달 평균이 15분 27초에서 7분 29초로 줄었고, Jira 티켓 초안과 반복 알람 룰 제외 제안까지 연결합니다.
- keyword: #AI에이전트 #온콜 #에러분석 #멀티에이전트 #골드셋평가 #SRE

## [데이터 플랫폼 입문(데이터 수집부터 저장, 거버넌스, 활용까지)](https://blog.cslee.co.kr/introduction-to-data-platform/)
- 회사: CSLEE
- 본문 요약: 사이버 범죄 수사 데이터 통합 프로젝트 경험을 계기로 데이터 플랫폼의 개념과 구조를 입문자용으로 정리한 글입니다. 데이터 사일로를 없애는 '엔드투엔드 데이터 처리 허브'로서의 플랫폼을 상수도 시스템에 빗대 수집 → 저장 → 가공·정제 → 활용의 4단계와 이를 관통하는 거버넌스로 설명합니다.
- 주목할 point: 단계별 대표 스택으로 Kafka(스트리밍 수집), S3·MinIO 데이터 레이크와 Snowflake·Redshift 웨어하우스, Iceberg·Delta Lake 오픈 테이블 포맷, ELT·Spark·Trino와 Bronze/Silver/Gold 메달리온 아키텍처, Airflow 오케스트레이션, 메타데이터·리니지·RBAC/ABAC 거버넌스, 그리고 RAG용 벡터 DB(Qdrant·Milvus)와 그래프 DB(Neo4j·AgensGraph)를 짚습니다.
- keyword: #데이터플랫폼 #데이터레이크 #Iceberg #Spark #Airflow #데이터거버넌스

## [AWS Lambda GPU 함수 소개](https://aws.amazon.com/ko/blogs/tech/aws-lambda-gpu/)
- 회사: AWS
- 본문 요약: 11월 18일 출시된 Lambda Managed Instances 기반 GPU 함수(G 계열 인스턴스)를 서울 리전에서 vLLM(Qwen2.5-1.5B, g6.2xlarge L4)과 PyTorch(ResNet-50, g6f.xlarge)로 테스트한 결과입니다. 용량 공급자·함수 버전·GPU 인스턴스·실행 환경의 구조를 설명하고, 버전 발행부터 Active까지 Hugging Face 다운로드 7분 33초, S3 스트리밍 6분 4초, S3+SOCI 5분 28초가 걸렸다고 보고합니다.
- 주목할 point: 동시 요청을 1건에서 48건으로 늘리자 초당 출력 토큰이 74에서 2,885로 39배가 됐지만 응답 시간은 22%만 늘었고, 100만 출력 토큰당 비용은 4.95 USD에서 0.13 USD로 떨어졌습니다. 동시성 한도 초과와 0에서 복귀하는 약 5분 동안은 대기 없이 즉시 429를 반환하고, GPUUtilization 100%가 여력 없음을 뜻하지 않으며, 관리 수수료 9.75%가 붙는다는 점도 짚었습니다. SQS 기반 문서 요약·이미지 분류·예약 스케일링에는 맞고, 스트리밍 대화형 서비스나 GPU 한 장을 넘는 모델에는 맞지 않는다고 정리합니다.
- keyword: #AWSLambda #GPU #vLLM #서버리스추론 #SOCI #비용최적화

## [Amazon Inspector와 Amazon Bedrock AgentCore를 활용한 머신 속도로 보안 취약점(CVE) 영향도 평가하기](https://aws.amazon.com/ko/blogs/tech/assessing-cve-impact-with-amazon-inspector-and-agentcore/)
- 회사: AWS
- 본문 요약: AI 에이전트가 2025~2026년 CVE 37건 중 33건 공격에 성공(중앙값 약 4시간)하는 등 공격이 빨라진 상황에서, 취약점 정보가 공개되는 즉시 자산과 대조해 영향도를 평가하는 아키텍처를 소개합니다. Inspector가 내보낸 SBOM을 Lambda로 정규화해 S3·Athena 자산 테이블로 만들고, 여러 출처에서 취약점 글을 수집해 Bedrock LLM으로 선별한 뒤 AgentCore 하네스 에이전트가 자산 목록과 배포판 보안 권고를 조회해 리포트를 작성합니다.
- 주목할 point: CVE 번호 부여 전에 알려진 취약점도 다룰 수 있도록 글이 아닌 취약점 단위로 기록을 관리하고, 평가 절차는 S3의 스킬로만 바꾸게 했습니다. 외부 글을 읽는 에이전트의 프롬프트 인젝션에 대비해 도구를 조회 전용으로 제한하고 입력을 태그로 분리했으며, 수정 버전이 없으면 WAF·Network Firewall 가상 패치부터 적용합니다. Azure·Google Cloud·온프레미스 Linux 자산까지 같은 테이블로 확장하는 방법도 다룹니다.
- keyword: #AmazonInspector #BedrockAgentCore #SBOM #CVE #취약점관리 #가상패치

## [놓치지 않고, 먼저 확인하고, 미리 대응한다 — 요기요 DBA의 DB 성능관리 자동화](https://techblog.yogiyo.co.kr/%EB%86%93%EC%B9%98%EC%A7%80-%EC%95%8A%EA%B3%A0-%EB%A8%BC%EC%A0%80-%ED%99%95%EC%9D%B8%ED%95%98%EA%B3%A0-%EB%AF%B8%EB%A6%AC-%EB%8C%80%EC%9D%91%ED%95%9C%EB%8B%A4-%EC%9A%94%EA%B8%B0%EC%9A%94-dba%EC%9D%98-db-%EC%84%B1%EB%8A%A5%EA%B4%80%EB%A6%AC-%EC%9E%90%EB%8F%99%ED%99%94-d75d8a74c9f8)
- 회사: 요기요
- 본문 요약: 다수의 Amazon Aurora 클러스터를 수동 점검하던 DBA 업무를 자동화한 사례입니다. DI·CloudWatch 지표, Top SQL, 실행계획, 5분 단위 부하를 메타 DB에 장기 저장하고, 부하 비율·대기 유형·지속 시간 기준으로 변화 구간을 탐지해 Slack 일일 다이제스트로 묶었습니다. 원인 후보별 증거를 코드로 확인하고 검증된 근거만 채택하는 AI 분석 흐름을 붙였습니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 튜닝 사례를 pgvector에 동기화해 위험 SQL 후보 수집 → 사례 매칭 → EXPLAIN 재현 → 개선안 검증 순으로 Top SQL에 드러나지 않는 위험 쿼리를 사전에 경고합니다. 운영 DB에서는 EXPLAIN과 카탈로그 조회만 하고, AI가 내놓은 그럴듯한 원인은 원본 데이터 일치와 EXPLAIN 검증으로 걸러내며, 재수집한 실행계획과 실제 실행계획의 차이 가능성도 주의점으로 남겼습니다.
- keyword: #DBA #Aurora #성능관리 #실행계획 #pgvector #AI분석

## [Amazon EC2 워크로드 인증을 SPIRE로 강화하기](https://aws.amazon.com/ko/blogs/tech/ec2-workload-authentication-with-spire/)
- 회사: AWS
- 본문 요약: 인스턴스 프로파일·정적 시크릿·IP/보안 그룹 기반 통제는 신원을 인스턴스 단위로 구분해 같은 인스턴스의 모든 프로세스가 권한을 공유한다는 한계가 있습니다. 이를 CNCF 졸업 프로젝트인 SPIFFE/SPIRE로 해결하는 방법을 다룹니다. SPIRE Server가 EC2 IID로 노드를 증명하고 인스턴스 태그로 노드 별칭을 정한 뒤, Agent가 Workload API 호출 프로세스의 uid로 워크로드를 증명해 단기 X.509-SVID와 trust bundle을 전달합니다.
- 주목할 point: SVID로 서비스 간 mTLS를 맺고 URI SAN의 SPIFFE ID를 허용 규칙(정확 일치·접두사)과 대조해 호출을 통제하며, 인증서 없음·위조 인증서·만료 SVID·신원 없는 uid가 차단되는지 예제로 검증합니다. 서비스 간 직접 통신에는 X.509-SVID, TLS가 중간에서 끝나는 프록시 구간에는 JWT-SVID를 쓰라고 구분하고, 운영 환경에서는 Server 단일 장애 지점 해소(다중 Server·공유 SQL DB·KMS 키 관리)를 검토하라고 권합니다.
- keyword: #SPIFFE #SPIRE #mTLS #워크로드아이덴티티 #EC2 #제로트러스트

## [[AWS204] The cost of compute](https://blog.bespinglobal.com/post/aws204-cost-compute/)
- 회사: 베스핀글로벌
- 본문 요약: AI 컴퓨팅 수요가 전력·물·토지와 지역사회에 미치는 영향을 다룬 re:Invent 2026 패널 토론 리뷰입니다. 전력 연결·장비 공급·인허가 지연으로 늦어지는 데이터센터 프로젝트, 효율이 높아져도 총사용량이 늘 수 있는 Jevons 패러독스를 짚고, AI를 위성 데이터 기반 가뭄·메탄 추적과 그리드 최적화에 쓰는 사례를 소개합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 데이터센터를 유연한 그리드 부하로 운영하고 폐열을 지역난방·온실에 쓰는 접근, 액체 냉각의 에너지·물 사용 간 트레이드오프, 취수와 소비를 구분한 물 사용 공개가 주민 신뢰와 인허가 속도를 좌우한다는 점이 핵심입니다.
- keyword: #지속가능성 #데이터센터 #에너지 #액체냉각 #reInvent2026

## [Amazon Bedrock AgentCore로 AI-Ready Data 기반 제약산업 GMP 실사와 PQR 대응하기](https://aws.amazon.com/ko/blogs/tech/ai-ready-data-pharma-gmp-inspection-pqr/)
- 회사: AWS (SK바이오사이언스 공동 작성)
- 본문 요약: SK바이오사이언스가 GMP 실사 대응과 제품품질평가(PQR) 작성을 돕기 위해 구축한 Q-Insight 사례입니다. Veeva QMS·eDMS·ERP·LIMS·SDMS 등에 흩어진 품질 데이터를 Veeva Vault Direct Data API로 최초 전체 적재 + 15분 단위 증분 수집하고, 값뿐 아니라 메타데이터·Picklist·Workflow·문서 버전까지 확보해 'AI-Ready Data'로 만들었습니다. 허가 기준(CTD·RA), 현장 데이터(제조·시험·IPC), 품질 이력(일탈·CAPA·변경관리)을 연결하는 것이 목표입니다.
- 주목할 point: "Clean 데이터와 AI-Ready 데이터는 다르다"는 관점에서 Neptune 지식 그래프로 제품·배치·시험·일탈·CAPA·SOP 관계를 모델링하고, OpenSearch 벡터·전문 검색과 RDS 정형 조회를 질문 유형별로 조합했습니다. EU GMP Annex 22 초안 방향에 맞춰 AgentCore 에이전트는 결정을 내리지 않고 근거가 달린 초안만 제시하며, 출처·버전 추적과 IAM·CloudTrail 통제를 유지합니다.
- keyword: #BedrockAgentCore #GMP #PQR #지식그래프 #AmazonNeptune #제약바이오

## [[SNR321] A leader’s guide to security at the speed of AI, powered by Mythos](https://blog.bespinglobal.com/post/snr321-security-speed-ai-powered-mythos/)
- 회사: 베스핀글로벌
- 본문 요약: Claude Mythos와 보안 전문가의 협업으로 대규모 애플리케이션 보안 검토를 자동화한 사례를 다룬 re:Invent 2026 리더 세션 리뷰입니다. 탐지 → 평가 → 증거 검증 → 수정 코드 생성 → 개발팀 배포 → 결과 학습으로 이어지는 파이프라인과, 전문가 중심 보안 연구(LAN Party)와 일일 자동 검토(Frontier Scanning)를 병행하는 운영 방식을 소개합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 전문가 검증 데이터를 반영해 탐지 정밀도를 50%에서 98%로 끌어올렸고, 수정 코드 자동 제공으로 취약점 해결 시간 P90을 20% 줄였습니다. 탐지 건수보다 검증된 수정 완료와 해결 소요 시간을 핵심 지표로 삼고, 기존 검토 방식으로 돌아갈 경로를 확보한 채 단계적으로 전환하라고 권합니다.
- keyword: #AppSec #ClaudeMythos #취약점탐지 #보안자동화 #reInvent2026

## [[SNR318] A leader’s guide to reimagining complex business processes with agents](https://blog.bespinglobal.com/post/snr318-reimagining-complex-business-processes-agents/)
- 회사: 베스핀글로벌
- 본문 요약: 개별 워크플로우 최적화가 아니라 부서 간 인계·승인을 포함한 비즈니스 프로세스 전체를 에이전트 중심으로 재설계하는 BREAK 모델(사각지대 탐색, 제약 재설정, 경제성 분석, 가정 검토, 지속 개선)을 소개하는 re:Invent 2026 세션 리뷰입니다. 공통 메모리·기업 지식 체계를 공유하는 분야별 에이전트로 M&A 실사를 수행한 사례를 다룹니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 에이전트별 격리 실행 환경과 고유 Identity, 위임된 사용자 권한 범위 내 도구 사용, 도구 호출별 권한 확인·기록과 단계별 품질 검증을 갖추고, 최종 인수 판단은 사람이 맡습니다. 위험도가 높고 반복적이면서 결과 검증이 가능한 업무부터 적용하고 North Star 지표로 ROI를 계속 측정하라고 권합니다.
- keyword: #AI에이전트 #프로세스혁신 #MandA #거버넌스 #reInvent2026

## [[Team Spotlight] '음악유통팀' 발매를 넘어 '끝까지 책임지는' 유통을 만듭니다.](https://www.blog-dreamus.com/post/%EB%B3%B5%EC%A0%9C-team-spotlight-%EC%9D%8C%EC%95%85%EC%9C%A0%ED%86%B5%ED%8C%80-%EB%B0%9C%EB%A7%A4%EB%A5%BC-%EB%84%98%EC%96%B4-%EB%81%9D%EA%B9%8C%EC%A7%80-%EC%B1%85%EC%9E%84%EC%A7%80%EB%8A%94-%EC%9C%A0%ED%86%B5%EC%9D%84-%EB%A7%8C%EB%93%AD%EB%8B%88%EB%8B%A4)
- 회사: 드림어스컴퍼니
- 본문 요약: 드림어스컴퍼니 음악유통팀 리더 인터뷰입니다. 기획사 음원을 FLO·멜론·지니와 스포티파이·애플뮤직 등에 발매하는 데서 끝나지 않고, 발매 후 DSP 청취량·SNS·숏폼 음원 사용량·커뮤니티 반응을 상시 모니터링해 흥행 징후가 보이면 기획사와 마케팅 지원안을 바로 논의하는 '끝까지 책임지는 유통'을 소개합니다. 마케팅 지원 판단을 위해 자사 IP·투자·일반 유통별 심사 기준도 정비하고 있습니다.
- 주목할 point: 도경수 'Popcorn'이 약 4개월간 특정 순위대에서 횡보하는 데이터를 '탄탄한 리스너층'의 신호로 해석해, 봄 시즌에 맞춰 멜론 일간 70~80위권 진입을 목표로 바이럴을 기획했고 발매 2년 만에 20위권까지 역주행했습니다. 인위적으로 띄운다는 인상을 피하고 '숫자 하나로 성패를 단정하지 않는다'는 원칙을 강조합니다.
- keyword: #음악유통 #데이터분석 #마케팅 #DSP #팀소개

## [DevOps 에이전트를 축구팀처럼 운영하기](https://tech.imweb.me/posts/devops-bot-to-ai-agent-team/)
- 회사: 아임웹
- 본문 요약: 인프라팀의 반복 운영 업무를 역할별 AI 에이전트 팀으로 나눈 사례입니다. 운영 문의·장애 조사·PR 리뷰를 맡는 라이스(미드필더), WAF 차단·의심 IP·계정 탈취 의심 조사와 계정·권한 신청을 맡는 라야(골키퍼), 배포 알림·롤백·배포 후 지표 확인을 맡는 외데고르(주장), 매일 밤 응답을 재실행·대조해 평가하는 전략분석실(코칭 스태프)로 구성했습니다. 라이스·라야는 EKS 상시 실행 + Slack Socket Mode, 외데고르는 GitHub Actions·Lambda, 전략분석실은 Kubernetes CronJob으로 동작합니다.
- 주목할 point: 에이전트 간 협업은 서로의 내부 구조(SQS·DynamoDB 등)를 몰라도 되도록 A2A 프로토콜로 표준화하고, 지식은 공통 저장소에 쌓아 새 에이전트도 쓰게 했습니다. 조사 결과는 CODEOWNERS와 최근 수정자를 찾아 사람의 승인 후 담당자를 호출하고, IP 차단·해제 같은 보안 판단은 사람이 유지합니다. 로그 조회 0건이 '문제 없음'이 아닐 수 있어 확인한 범위와 미확인 항목을 답변에 명시하게 한 점도 인상적입니다.
- keyword: #DevOps #AI에이전트 #A2A #EKS #Slack #멀티에이전트

## [Microsoft AI — MAI Transcribe 2.5: 1시간 오디오 6초 미만 처리 및 시간당 $0.10로 재정의한 엔터프라이즈 음성 인식 프런티어](https://blog.megazone.io/2026/12/04/microsoft-ai-mai-transcribe-2-5-1%ec%8b%9c%ea%b0%84-%ec%98%a4%eb%94%94%ec%98%a4-6%ec%b4%88-%eb%af%b8%eb%a7%8c-%ec%b2%98%eb%a6%ac-%eb%b0%8f-%ec%8b%9c%ea%b0%84%eb%8b%b9-0-10%eb%a1%9c/)
- 회사: 메가존클라우드
- 본문 요약: Microsoft의 음성 인식 모델 MAI Transcribe 2.5를 분석한 글입니다. 단일 통합 모델로 65개 언어를 자동 감지·전사하고, 1시간 오디오를 6초 미만(Speed Factor 425.7)에 처리하며 Artificial Analysis 비스트리밍 WER 1.95%, FLEURS 64개 언어 평균 WER 4.5%를 기록했다고 정리합니다. 요청당 최대 10,000개 도메인 키워드 바이어싱, 단어 단위 타임스탬프, 화자 분리를 지원하며 Public Preview 가격은 오디오 1시간당 0.10달러입니다.
- 주목할 point: 같은 정확도의 Scribe v3 대비 7.6배 빠르고, 전작 대비 복합 회의 환경의 단어 화자 분리 오류율(WDER)을 66% 줄였으며 David AI cpWER 평균 9.60%로 2위권(22~23%)과 격차가 큽니다. 다만 일부 저자원 언어의 높은 오류율, 겹치는 발화가 많을 때의 화자 분리 한계, Preview 단계의 SLA·데이터 보존·스트리밍 엔드포인트 차이는 도입 전에 검증하라고 짚습니다.
- keyword: #MAITranscribe #음성인식 #ASR #화자분리 #Azure #키워드바이어싱

## [실시간 대화부터 긴 녹음 처리까지 지원하는 Kanana-2-audio-encoder 개발기](https://tech.kakao.com/posts/851)
- 회사: 카카오
- 본문 요약: 옴니 언어모델 Kanana-o의 '귀' 역할을 하는 자체 오디오 인코더 개발기입니다. 외부 인코더 가중치에 의존하지 않고 Kanana-2 LLM 가중치에서 출발해, 하나의 모델에서 청크 크기(80ms~30초)를 조절해 스트리밍과 논스트리밍을 모두 지원하도록 block-causal attention, causal convolution, 절대 위치 임베딩을 적용했습니다. 긴 음성에는 SWA(슬라이딩 윈도우 어텐션)와 full attention 레이어를 섞고 GQA를 써서, 10분 음성 기준 full attention+MHA 대비 처리 시간 47.5%, 최대 메모리 21.9%를 줄였습니다.
- 주목할 point: GenLIP식 생성 기반 학습(오디오+텍스트로 다음 토큰 예측)에 매 microbatch마다 청크 크기를 무작위로 고르는 하이브리드 학습을 적용하고, 100만 시간 데이터로 1분 → 10분 단계적 학습을 했습니다. 프루닝·지식 증류로 Large(약 9억)부터 Tiny(약 1억)까지 5종 라인업을 만들고 Medium Plus와 Tiny 가중치를 공개했으며, 청크를 80ms에서 30초로 늘리면 긴 영어 음성 WER이 최대 약 32.7% 줄어드는 정확도-지연 트레이드오프도 제시합니다.
- keyword: #Kanana #오디오인코더 #음성인식 #스트리밍 #SWA #지식증류 #카카오
