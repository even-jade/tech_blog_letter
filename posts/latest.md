<!-- 이 파일은 posts/2026-12-14.md의 사본입니다. 자동 생성됨. -->
# 2026-12-14 기술 블로그 모음

## [AI 산출물을 믿어도 되게 만드는 법 - 품질 게이트와 거버넌스 엔지니어링](https://tech.kakaopay.com/post/ai-output-trust-governance/)
- 회사: 카카오페이
- 본문 요약: 카카오페이 QA가 if(kakao)26에서 발표한 내용을 정리한 글로, "AI가 만든 산출물을 어디까지 믿을 수 있는가"라는 질문에 사람의 승인만 믿지 않고 막는 지점(게이트)과 확인 방법을 먼저 설계하는 접근을 다룹니다. AI 에이전트가 따르는 규칙과 에이전트 없이도 돌아가는 검사 코드를 묶은 하네스를 공개용 FH(Forge Harness)와 사내용 PMH(Pay Meta Harness)로 운영하며, 그 방법론을 논문(arXiv 프리프린트)으로 공개했습니다. 결제·송금처럼 되돌리기 어려운 도메인에서 AI 산출물을 쓰기 위한 '거버넌스 엔지니어링'의 구조와 운영 기록, 게이트를 화면 도구로 옮기는 다음 단계까지 다룹니다.
- 주목할 point: 감시 도구가 없으면 개발자 94%가 AI 에이전트의 악의적 변경을 못 알아챘다는 외부 연구를 근거로 사람 승인 단계의 한계를 짚습니다. 같은 모델에서 구조화된 검토가 비구조화 프롬프트보다 재현율이 높게(느슨한 기준 62% 대 50%) 나왔지만, 석 달 뒤 재시험과 사전 등록 실험에서는 재현되지 않았다는 점과 표본이 작다는 한계를 숨기지 않고 함께 적었습니다. 게이트는 특정 도구 API가 아니라 산출물 파일만 읽어 판정하도록 설계했고, 사람의 승인은 되돌릴 수 없는 지점에만 남긴다는 원칙을 제시합니다.
- keyword: #AI거버넌스 #품질게이트 #하네스 #QA #AI에이전트 #핀테크

## [직방의 Amazon VPC Lattice 기반 IP 중복 VPC 간 DB 연결 구축 사례](https://aws.amazon.com/ko/blogs/tech/zigbang-vpc-lattice-overlapping-ip-vpc-db-connectivity/)
- 회사: AWS
- 본문 요약: 직방이 서울 리전의 애플리케이션과 다른 AWS 계정·도쿄 리전의 Aurora MySQL을 사설로 연결한 사례입니다. 두 VPC가 같은 IP 대역(예: 172.31.0.0/16)을 쓰고 있어 VPC 피어링이나 주소 변환 없는 Transit Gateway 라우팅은 쓸 수 없었고, 기존 DB 호스트명 유지·Aurora 측 변경 없음·보안 그룹 단위 접근 허용이라는 제약도 있었습니다. 이를 VPC Lattice의 리소스 접근 기능(Resource Gateway, Resource Configuration, Service Network)으로 해결했습니다.
- 주목할 point: VPC Lattice는 IP 라우팅 대신 관리형 엔드포인트(AWS 소유 129.224.0.0/17 대역)로 연결해 대역 중복의 영향을 받지 않습니다. 리전 간 연결은 서울·도쿄에 겹치지 않는 대역의 연결 전용 VPC를 두고 피어링한 뒤, 도쿄 쪽에 Service Network Endpoint(SNE)를, 서울 쪽에 도메인 이름 대상의 Resource Gateway를 두어 이었습니다. Private Hosted Zone으로 기존 DB 호스트명을 유지하고 보안 그룹으로 애플리케이션 단위 접근 제어를 유지했습니다.
- keyword: #VPCLattice #AWS #Aurora #멀티리전 #IP중복 #네트워크

## [Amazon Aurora, Aurora DSQL, DynamoDB로 메시징 지연 검증하기](https://aws.amazon.com/ko/blogs/tech/validating-messaging-latency-with-amazon-dynamodb-and-aurora-dsql/)
- 회사: AWS
- 본문 요약: 어떤 DB가 더 빠른지 가리는 비교가 아니라, 메시지 발송 시스템에서 지연 원인을 좁혀 간 진단 사례입니다. 같은 메시지 업무를 동기식 4개(Aurora PostgreSQL·MySQL·DSQL·DynamoDB)와 비동기식 2개(Aurora DSQL·DynamoDB) 구성으로 서울 리전에서 초당 5천~2만 건 부하로 측정하며, '접수 응답(HTTP 200) 지연'과 '처리 완료(상태 갱신 3회 끝) 지연'을 분리해 해석해야 한다고 설명합니다.
- 주목할 point: 1만 TPS에서 SQL 네 구성의 접수 응답 p99는 34~112ms였지만 처리 완료 p99는 9~48초까지 밀렸고, DynamoDB 두 구성은 1.5만 TPS에서도 완료 p99가 1초 미만이었습니다. 측정 도구 쪽 문제(JDK 내장 HTTP 서버의 단일 selector 스레드, 가상 스레드 pinning 가능성, ALB 유휴 시간 불일치)도 지연을 만들 수 있어 DB 비교 전에 측정 경로부터 점검하라고 강조합니다. DB별 준비 용량이 달랐고 장애 복구·장시간 운영 등은 측정하지 않았다는 한계를 명시합니다.
- keyword: #AuroraDSQL #DynamoDB #지연측정 #부하테스트 #비동기처리 #MSK

## [AWS re:Invent 2026 참가 후기](https://www.postype.com/@team/post/23832414)
- 회사: 포스타입
- 본문 요약: 포스타입 백엔드 엔지니어가 MSP 파트너의 초청으로 라스베이거스에서 열린 AWS re:Invent 2026(11/30~12/4)에 참가한 후기입니다. LMI(Lambda Managed Instances) 소개 세션, Amazon Bedrock 비용 최적화 세션, Developer Keynote 등 AWS 서비스 활용 팁과 'AI 에이전트 시대에 개발자는 무엇을 해야 하나'를 다룬 세션들을 정리하고, 행사 현장과 여행 이야기도 함께 담았습니다.
- 주목할 point: LMI는 EC2 위에서 도는 Lambda로, 인스턴스가 감당하는 범위에서는 요청이 늘어도 추가 과금이 없어 쿠버네티스의 대안이 될 수 있다는 의견을 소개합니다. Bedrock 비용 최적화 팁으로 글로벌 엔드포인트 활용, 토큰 단가보다 총 토큰 사용량을 보는 '피자 이론', 읽기 비중을 확인한 캐싱, 프롬프트 복잡도에 따른 모델 라우팅을 정리했습니다. 키노트의 '소프트웨어 팩토리'와 '프론티어 엔지니어링' 키워드를 바탕으로, AI가 코드 리뷰와 작성을 맡고 개발자는 에이전트를 관리·책임지는 방향으로 바뀌고 있는 팀의 변화를 돌아봅니다.
- keyword: #reInvent #AWS #LambdaManagedInstances #Bedrock #비용최적화 #컨퍼런스

## [AWS 환경에서 Physical AI 모델 구축하기 – (3) 시뮬레이션](https://aws.amazon.com/ko/blogs/tech/physical-ai-model-simulation/)
- 회사: AWS
- 본문 요약: 4부작 Physical AI 시리즈의 3부로, 로봇 정책 모델 개발에서 시뮬레이션이 맡는 네 가지 역할(병렬 강화학습 환경, 합성 데이터 생성, closed-loop 평가, 배포 전 검증)과 시뮬레이터의 구성을 설명합니다. 물리 엔진과 렌더러로 계산하는 물리 시뮬레이터와 학습된 world model로 다음 장면을 생성하는 world model 시뮬레이터를 비교하고, 시뮬레이션과 현실의 차이(sim-to-real, real-to-sim)를 줄이는 방법과 AWS에서 목적별로 시뮬레이션 환경을 구성하는 방법을 소개합니다.
- 주목할 point: Isaac Lab 3.0부터 물리 엔진(Newton, MuJoCo 등)과 렌더러를 따로 고를 수 있어, 카메라 영상이 필요 없으면 레이 트레이싱 하드웨어 없는 GPU에서도 실행할 수 있습니다. 시뮬레이터 제품보다 시뮬레이션에 맡길 역할을 먼저 정해야 GPU 종류와 실행 방식이 결정된다고 강조합니다. 대규모 평가는 AWS Batch 배열 작업(최대 1만 개 복제)으로 체크포인트×조건 조합을 병렬 실행하고, 화면 확인은 Amazon DCV로 하는 구성을 제시합니다.
- keyword: #PhysicalAI #시뮬레이션 #IsaacLab #WorldModel #강화학습 #로보틱스

## [삼성전자 영상디스플레이 사업부의 AI-DLC로 만드는 Amazon Bedrock AgentCore 기반 멀티 계정 통합 대시보드](https://aws.amazon.com/ko/blogs/tech/how-to-build-multi-account-dashboard-with-amazon-bedrock-agentcore/)
- 회사: AWS
- 본문 요약: 삼성전자 영상디스플레이(VD) 사업부가 수백 개 AWS 계정의 거버넌스 위반, 비용, 비용 절감 기회, 지원 종료(EOS)·메인터넌스 공지를 Cloud Portal 한 화면에서 보도록 만든 통합 대시보드 사례입니다. 별도 수집 파이프라인 없이 AWS Config Aggregator, AWS Health(Organizational View), Cost Explorer, Cost Optimization Hub의 원천 데이터를 직접 조회하고, 자연어로 질문하는 AI 챗봇과 AI 종합진단도 붙였습니다.
- 주목할 point: 부서→과제→계정 계층의 권한 범위를 서버에서 토큰 기반으로 계산해 대시보드와 AI 챗봇 답변에 똑같이 적용했습니다. 도메인별 백엔드(거버넌스·비용·Health·비용 최적화)를 Amazon Bedrock AgentCore Runtime에 컨테이너로 배포해 서버리스로 운영하고, API Gateway와 BFF Lambda·Lambda Authorizer를 거쳐 호출하도록 구성했습니다. AI-DLC 방식으로 문서화와 후속 개발을 진행한 과정도 함께 설명합니다.
- keyword: #BedrockAgentCore #멀티계정 #클라우드거버넌스 #FinOps #AIDLC #대시보드

## [실사 느낌 광고 영상 제작을 위한 harness MCP 기반 프롬프팅](https://d2.naver.com/helloworld/3951194)
- 회사: 네이버 D2
- 본문 요약: 네이버 사내 기술 교류 행사 NAVER Engineering Day 10th에서 발표된 세션을 공개한 글입니다. 실사에 가까운 AI 인물을 만들고 이를 이용해 광고 이미지와 긴 영상을 만드는 데 필요한 프롬프트 작성 방법을 공유하며, 실사 같은 AI 사진, MCP Registry, 시각적인 프롬프팅, 광고 이미지, 영상 만들기(K-pop 댄스 쇼츠) 순서로 진행됩니다.
- 주목할 point: 본문은 발표 개요와 목차 중심이며 상세 내용은 발표 영상·자료로 제공됩니다. harness MCP와 MCP Registry를 활용한 시각적 프롬프팅으로 이미지 생성부터 긴 영상 제작까지 이어지는 흐름을 다루며, AI로 이미지·영상을 만드는 데 관심 있는 사람과 MCP 활용법이 궁금한 사람을 대상으로 합니다.
- keyword: #MCP #프롬프팅 #생성형AI #영상생성 #NAVEREngineeringDay

## [Improving the Reliability of Karrot’s Inbound Traffic: Troubleshooting Timeouts Across HAProxy →…](https://medium.com/daangn/improving-the-reliability-of-karrots-inbound-traffic-troubleshooting-timeouts-across-haproxy-31b360e38489)
- 회사: 당근마켓
- 본문 요약: 아래 한국어 글의 영문판으로, HAProxy → NLB → Istio Ingress Gateway 경로의 gRPC 요청에서 발생한 두 종류의 타임아웃(특정 호출 Pod에 고착되는 장기 타임아웃, 60초 뒤 504로 끝나는 간헐적 타임아웃)을 분리해 분석한 글입니다. (원문 접근이 차단되어 velopers 요약을 바탕으로 작성했습니다. 원문 확인 불가)
- 주목할 point: 여러 NLB 대상 그룹의 client IP preservation과 동일 Pod·포트 수렴으로 TCP 4-tuple 충돌이 생기고, Linux challenge ACK와 RST 처리로 기존 장수명 gRPC 연결이 Pod 쪽에서만 끊기는 흐름을 원인으로 찾았습니다. 4개 대상 그룹 중 3개의 client IP preservation을 끄고 HAProxy max-reuse를 적용해 gRPC 경로 HAProxy 5xx를 약 99% 줄였으며, cross-zone load balancing을 켜면 다른 AZ 경로까지 같은 Pod로 모일 수 있다는 제약도 짚습니다.
- keyword: #HAProxy #NLB #Istio #gRPC #트러블슈팅 #SRE

## [당근의 Inbound Traffic 안정성 향상기: HAProxy → NLB → Istio Ingress Gateway 구간의 타임아웃 트러블슈팅](https://medium.com/daangn/%EB%8B%B9%EA%B7%BC%EC%9D%98-inbound-traffic-%EC%95%88%EC%A0%95%EC%84%B1-%ED%96%A5%EC%83%81%EA%B8%B0-haproxy-nlb-istio-ingress-gateway-%EA%B5%AC%EA%B0%84%EC%9D%98-%ED%83%80%EC%9E%84%EC%95%84%EC%9B%83-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-ca60c01af1f1)
- 회사: 당근마켓
- 본문 요약: HAProxy → NLB → Istio Ingress Gateway 구간에서 발생한 두 종류의 gRPC 타임아웃을 로그와 패킷 흐름으로 분리 분석한 트러블슈팅 기록입니다. 이슈 1은 ACK만 반환되고 응답 데이터가 돌아오지 않는 재사용 커넥션 패턴, 이슈 2는 여러 NLB 경로가 동일 pod:8080으로 수렴하며 client IP preservation 때문에 생긴 4-tuple 충돌이었습니다. (원문 접근이 차단되어 velopers 요약을 바탕으로 작성했습니다. 원문 확인 불가)
- 주목할 point: 동일 4-tuple SYN에 대한 Linux challenge ACK와 RST가 기존 장수명 gRPC 커넥션을 끊는 원리를 밝혔습니다. 4개 target group 중 3개의 client IP preservation을 비활성화하고 HAProxy max-reuse로 문제 커넥션을 주기적으로 교체해 gRPC 경로 HAProxy 5xx를 약 99% 줄였습니다. Istio access log에 downstream_remote_disconnect 조건을 추가해 HAProxy 로그와 대조했고, 이슈 1은 드물게 남아 근본 원인 조사를 이어가고 있습니다.
- keyword: #HAProxy #NLB #Istio #gRPC #TCP #트러블슈팅

## [ML 서빙, 모델만 완성하면 될까요?: 모델을 서비스하기 위해 DeciML이 풀어 온 문제들](https://techblog.musinsa.com/ml-%EC%84%9C%EB%B9%99-%EB%AA%A8%EB%8D%B8%EB%A7%8C-%EC%99%84%EC%84%B1%ED%95%98%EB%A9%B4-%EB%90%A0%EA%B9%8C%EC%9A%94-%EB%AA%A8%EB%8D%B8%EC%9D%84-%EC%84%9C%EB%B9%84%EC%8A%A4%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%B4-deciml%EC%9D%B4-%ED%92%80%EC%96%B4-%EC%98%A8-%EB%AC%B8%EC%A0%9C%EB%93%A4-506638f94e6f)
- 회사: 무신사
- 본문 요약: 무신사 ML 서빙 플랫폼 DeciML이 실시간 API·배치 잡·비동기 워커로 결과가 필요한 시점과 전달 방식을 구분해 ML 서빙과 운영 기준을 플랫폼화한 과정을 소개합니다. Kubernetes·FastAPI 기반 서빙 유닛과 공통 운영 기능, Decision API 단일 호출 경로, 모델·피처 스냅샷·전처리 메타데이터를 묶은 불변 모델 아티팩트와 블루-그린 배포를 다룹니다. (원문 접근이 차단되어 velopers 요약을 바탕으로 작성했습니다. 원문 확인 불가)
- 주목할 point: 짧은 단일 노드 배치 전처리에 Spark 대신 DuckDB를 써서 96초(Spark 493초)로 줄이고 실행당 추산 비용을 약 78% 절감했습니다. 부하 판단은 요청량 대신 이용률·대기 비율·거절/실패 비율·CPU 사용률로 통일하고, 컨테이너당 단일 Uvicorn 워커와 파드 복제로 확장을 단순화했습니다. LMDB·NumPy mmap으로 메모리를 줄이는 대신 p99 조회 지연이 늘어나는 교환 관계와, 모델 학습 시점과 외부 피처 갱신 주기 차이에 따른 버전 호환성 관리 같은 주의점도 정리했습니다.
- keyword: #MLOps #모델서빙 #DuckDB #Kubernetes #FastAPI #피처관리

## [Kiro Agent + GitHub 이슈로 만든 보안 취약점 자동 조치](https://blog.megazone.io/2026/12/14/kiro-agent-github-%ec%9d%b4%ec%8a%88%eb%a1%9c-%eb%a7%8c%eb%93%a0-%eb%b3%b4%ec%95%88-%ec%b7%a8%ec%95%bd%ec%a0%90-%ec%9e%90%eb%8f%99-%ec%a1%b0%ec%b9%98/)
- 회사: 메가존클라우드
- 본문 요약: 패치 버전이 아직 없는 취약점은 담당자가 권고문과 코드를 직접 대조해야 해서 대부분 '미확인'으로 남던 문제를, AI 개발 에이전트 Kiro Agent에게 맡겨 해결한 사례입니다. 매일 점검(pip-audit, npm audit, ECR 이미지 스캔)이 찾은 취약점을 GitHub 이슈로 만들면, Kiro가 우리 코드에서 취약한 함수까지 가는 호출 경로를 조사해 '사용함/사용 안 함/애매함'으로 판정하고, 쓰는 곳이 있으면 서비스 동작을 바꾸지 않는 우회 수정 PR을 올립니다.
- 주목할 point: 판정 요청 77건 중 70건이 자동 종료되고 사람이 결정한 애매한 건은 4건, 머지된 수정 PR은 7건이었습니다. Kiro를 API로 부르지 않고 GitHub 이슈·라벨과 감시 잡 하나로만 연동했으며, 같은 이슈에서 세션이 이어지는 특성 때문에 판정 이슈와 수정 이슈를 분리했습니다. 동시 작업 2건 제한, 처리 전 kiro 라벨 제거, 샌드박스를 레포 접근만 허용해 빌드·테스트는 PR CI에서 돌리는 등 운영 노하우도 공유합니다.
- keyword: #KiroAgent #AI에이전트 #취약점관리 #GitHub #DevSecOps #자동화

## [AWS CloudTrail과 GuardDuty 정리](https://blog.megazone.io/2026/12/14/aws-cloudtrail%ea%b3%bc-guardduty-%ec%a0%95%eb%a6%ac/)
- 회사: 메가존클라우드
- 본문 요약: AWS 계정 보안의 기본인 '누가 무엇을 했는지 남기기(CloudTrail)'와 '이상 징후 알아채기(GuardDuty)'의 역할과 설정 방법을 정리한 글입니다. CloudTrail의 이벤트 기록·트레일·CloudTrail Lake 차이, GuardDuty의 기본 데이터 소스와 보호 플랜, 콘솔·CLI·Terraform별 활성화 방법과 S3 버킷 정책·KMS·로그 파일 검증 같은 보안 모범 사례를 다룹니다.
- 주목할 point: GuardDuty는 CloudTrail 관리 이벤트를 자체 스트림으로 받아 트레일이 없어도 동작하지만, 몇 달 전 기록을 조사하려면 트레일이 필요합니다. CloudTrail Lake는 2026-05-31부터 신규 고객이 쓸 수 없고, 콘솔로 만든 트레일은 항상 다중 리전·즉시 로깅인 반면 CLI는 단일 리전 기본에 start-logging을 따로 실행해야 한다는 차이를 짚습니다. AI Protection은 기본 활성화 목록에 없어 따로 켜야 하며, ECS Fargate Runtime Monitoring의 사이드카 메모리 한도와 프라이빗 서브넷 ECR 엔드포인트 필요 같은 제약도 정리했습니다.
- keyword: #CloudTrail #GuardDuty #AWS보안 #위협탐지 #Terraform #감사로그

## [Gemini Enterprise에서 A2UI가 실제로 동작하는지 검증했습니다](https://blog.megazone.io/2026/12/14/a2ui-gemini-enterprise-test/)
- 회사: 메가존클라우드
- 본문 요약: 에이전트가 텍스트 대신 폼·카드·버튼 같은 화면으로 답하게 하는 오픈소스 A2UI(Agent-to-User Interface)가 Gemini Enterprise(GE)에서 실제로 동작하는지 검증한 글입니다. 같은 업무 에이전트를 텍스트판과 A2UI판으로 만들어 출장 신청, 비용 조회, 회의실 예약, 자유 질문 네 업무에서 비교했고, 에이전트는 Cloud Run에 배포하고 GE에는 에이전트 카드로 등록했습니다.
- 주목할 point: GE는 A2UI v0.9 화면과 버튼 왕복을 지원했고, 값을 입력하거나 고르는 업무에서 사용자 입력 횟수가 확실히 줄었습니다. A2UI판은 LLM 호출과 업무 도구는 그대로 두고 환경 변수(UI_MODE)로 화면 응답 계층만 덧붙인 구조라 기존 텍스트 챗봇에도 도입할 수 있다고 봅니다. 버튼 처리는 LLM을 거치지 않고 코드로 검증하며, 버전 호환성과 OAuth·세션 운영, A2UI 미지원 클라이언트용 텍스트 대체 분기는 따로 고려해야 한다고 정리했습니다.
- keyword: #A2UI #GeminiEnterprise #AI에이전트 #CloudRun #A2A #생성형UI

## [PMO 업무를 AI 에이전트에게 맡기면 무엇이 달라질까? 인포그랩 에이전트 Atlas 운영기](https://insight.infograb.net/blog/2026/12/14/atlas-pmo-ai-agent/)
- 회사: 인포그랩
- 본문 요약: 인포그랩 PMO 담당자가 Slack 채널 37개와 Notion, GitLab에 흩어진 프로젝트 기록 정리, 약속·기한 추적, 보안 공지 대응, 라이선스·인증서 만료 관리 같은 업무를 AI 에이전트 Atlas에게 맡긴 운영기입니다. 팀원이 따르던 PMO 업무 절차서 21개를 그대로 '스킬'로 넘기고, 정보 수집과 반복 작업부터 시작해 패치 대응, 자산 관리, 프로젝트 관리 순으로 범위를 넓혔습니다.
- 주목할 point: Atlas는 정기 작업 35개를 06:40~18:00 근무표에 따라 스스로 실행하며 최근 30일 동안 313건의 작업과 5,125회의 모델 호출을 처리했고, 정기 작업 35개 중 24개는 모델 없이 규칙대로만 돌립니다. 고객 메일은 초안까지만 쓰고 시스템 변경은 담당자 승인 후에만 하는 등 기록·확인은 에이전트가, 판단·고객 응대는 사람이 맡도록 나눴습니다. 실제 운영 중 생긴 실수와 보완 조치, 데이터 접근 통제 장치도 함께 공유합니다.
- keyword: #AI에이전트 #PMO #업무자동화 #Slack #거버넌스 #인포그랩
