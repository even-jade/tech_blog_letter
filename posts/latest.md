<!-- 이 파일은 posts/2026-12-07.md의 사본입니다. 자동 생성됨. -->
# 2026-12-07 기술 블로그 모음

## [re:Invent 2026 키노트 리뷰: 에이전트가 슈퍼 유저가 됐다 – AWS re:Invent 2026 현장 리뷰](https://tech.cloud.nongshim.co.kr/blog/aws/4776/)
- 회사: 농심데이터시스템
- 본문 요약: 12월 1일 Matt Garman CEO 기조연설을 현장에서 듣고 인프라·데이터·추론·비용 통제 순으로 정리한 리뷰입니다. "에이전트는 서비스의 새로운 슈퍼 유저"라는 메시지 아래 신뢰·비용·보안을 핵심 우려로 제시했고, Nitro V7(최대 1.6Tbps), Graviton5 인스턴스, P7 Vera Rubin UltraServer, Athena powered by DuckDB(프리뷰), AWS Context(정식 출시), 오픈 웨이트 모델 Amazon Ergo, Bedrock Gateway(게이트 프리뷰) 발표를 표로 정리합니다. DoorDash의 세 가지 교훈과 AWS Context로 대출 심사 에이전트 정확도를 54%→89%로 올린 BBVA 사례도 소개합니다.
- 주목할 point: Ergo는 Trainium3에서 초당 400토큰, 입력/출력 100만 토큰당 1/3달러이며 가중치를 Hugging Face로 바로 받을 수 있고(vLLM·SGLang·SageMaker 지원), Ergo Turbo 모드는 초당 2,200토큰입니다. DuckDB Scales로 DuckDB 쿼리를 분산 실행하고 DuckDB SQL을 AWS 분석 서비스의 공통 SQL로 삼는다는 방향, Bedrock Gateway의 사용자·그룹·앱 단위 달러 예산 사전 강제가 눈에 띕니다. 필자는 데이터 정의 정리(Context)·비용 통제(Gateway)·속도·비용·통제권을 함께 보는 모델 선택을 준비 과제로 꼽습니다.
- keyword: #AWSreInvent #AmazonErgo #AWSContext #BedrockGateway #DuckDB #에이전틱AI

## [코드로 디자인했더니, 개발도 맡기게 됐습니다](https://medium.com/jobkorea-tech/%EC%BD%94%EB%93%9C%EB%A1%9C-%EB%94%94%EC%9E%90%EC%9D%B8%ED%96%88%EB%8D%94%EB%8B%88-%EA%B0%9C%EB%B0%9C%EB%8F%84-%EB%A7%A1%EA%B8%B0%EA%B2%8C-%EB%90%90%EC%8A%B5%EB%8B%88%EB%8B%A4-2f0773c05091)
- 회사: 잡코리아
- 본문 요약: (원문 사이트(Medium) 접근이 차단되어 원문 확인 불가 — velopers.kr 요약 기반) 디자인·기획·작업 지시·API 연결 기능이 늘며 작업 폴더와 사이트 코드의 경계가 섞이자, 저장소를 작업 공간·공통 틀·디자인 시스템·사이트로 나누고 단방향 의존성 규칙을 경계 검사로 강제했습니다. Swagger 원본 명세와 화면 영역 연결 정보를 분리하고, 별도 서버에서 요청 대기 → 격리 컨테이너 검사 → AI 작업 → PR 생성 흐름으로 작은 확정 작업의 PR 초안을 AI가 만들도록 자동화했습니다.
- 주목할 point: 패키지화 대신 폴더 구조+경계 검사로 설정·잠금 파일 충돌을 줄였고, 경계 위반 시 빌드 실패·담당자 승인·AI 리뷰 봇을 적용했습니다. 기본 브랜치 직접 반영은 금지하고 PR 초안만 만들며, 확정 카드와 작은 작업만 구현하고 미확정 API·복잡한 작업은 제외해 자동화 범위를 좁혔습니다. 디자인 시스템 버전 변경 시 서비스 프로젝트 수정 PR도 자동 생성합니다.
- keyword: #디자인시스템 #아키텍처 #의존성규칙 #AI자동화 #PR자동화 #container

## [모든 임직원을 위한 Copilot, 생산성 도약은 Copilot Studio](https://blog.megazone.io/2026/12/07/%eb%aa%a8%eb%93%a0-%ec%9e%84%ec%a7%81%ec%9b%90%ec%97%90%ea%b2%8c%eb%8a%94-copilot-%ec%83%9d%ec%82%b0%ec%84%b1%ec%9d%98-%eb%8f%84%ec%95%bd%ec%9d%b4-%ed%95%84%ec%9a%94%ed%95%9c-%ec%97%85%eb%ac%b4/)
- 회사: 메가존클라우드
- 본문 요약: 기업의 Microsoft AI 도입을 '모든 임직원의 기본 생산성 향상'과 '특정 업무의 생산성 도약' 두 관점으로 나눕니다. 전자는 일반 임직원용 Microsoft 365 Copilot과 개발자용 GitHub Copilot으로 마련하고 Skills·커넥터·Agent Builder로 회사 업무 방식과 내부 시스템을 반영하며, 후자는 Copilot Studio로 특정 업무를 전문 에이전트에 위임하고 코드 수준 제어가 필요하면 Microsoft Foundry로 확장하는 구조를 제안합니다.
- 주목할 point: 정형 업무에는 Standard Harness, 다단계 계획·반복 추론이 필요한 복잡 업무에는 Microsoft Copilot Harness, 실시간 상담·상담원 인계가 중요한 업무에는 Customer Conversation Harness를 고르라는 기준과, 단순 업무에 복잡한 Harness를 쓰면 불필요한 추론·지연·Copilot Credits 소비가 생긴다는 트레이드오프를 짚습니다. 전문 에이전트 경제성을 인력·시간 비용, 구축·유지보수 비용, 업무당 소비 비용으로 평가하고 기본 AI·업무 혁신·AI 엔지니어링 예산을 분리 편성하라고 권합니다.
- keyword: #Microsoft365Copilot #GitHubCopilot #CopilotStudio #MicrosoftFoundry #AI에이전트 #AI도입전략

## [업무 문제에서 기술적 해결 방안까지: 네트워크 분석 서비스 설계](https://blog.cslee.co.kr/data-analysis-service-design/)
- 회사: CSLEE
- 본문 요약: 사이버범죄 수사 분석 플랫폼 프로젝트에서, 수사관이 자료 유형과 수사 목적에 맞게 네트워크 분석을 활용하도록 돕는 템플릿 기반 분석 서비스를 설계한 과정을 설명합니다. 워크플로우 기반 No-Code 환경에서도 데이터 선정·모델링·알고리즘 선택에 기술적 판단이 필요하다는 문제를 정의하고, 수사 자료 유형·목적별 분석 템플릿과 직접 구성형 분석을 병행 제공합니다. 통화 분석은 중심성·K-Core·커뮤니티 분석, 계좌 분석은 시계열·타임라인 시각화로 나눴습니다.
- 주목할 point: 연결차수 중심성으로 직접 연결 구조를, 매개 중심성으로 집단 간 구조적 위치를 확인하고, 개별 거래 모델과 집계 관계 모델을 목적·알고리즘 특성에 따라 구분합니다. 같은 통화내역도 전화번호 간 관계(1-Mode)와 전화번호–발신위치 관계(2-Mode)로 정의하면 분석 관점이 달라진다는 예시가 핵심이며, 네트워크 분석 결과를 실제 역할·사건 관련성과 구분하고 메시지 내용 등 다른 자료와 결합해 해석해야 한다고 강조합니다.
- keyword: #네트워크분석 #그래프데이터모델링 #중심성분석 #수사분석 #NoCode #workflow
