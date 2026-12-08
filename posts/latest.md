<!-- 이 파일은 posts/2026-12-08.md의 사본입니다. 자동 생성됨. -->
# 2026-12-08 기술 블로그 모음

## [운영 DB master 권한을 회수하기까지](https://tech.inflab.com/20261128-db-schema-auto-migration/)
- 회사: 인프런
- 본문 요약: 인프랩 보안 강화 시리즈 첫 글로, 인프런·랠릿의 스키마 변경을 db-schema 저장소 PR로 관리하면서도 머지 후 실행은 master 권한을 상시 보유한 DB 담당자가 손으로 하던 구조를 바꾼 과정입니다. 머지되면 Argo Events/Argo Workflows가 공식 Flyway 이미지로 파일을 자동 실행하고, 실행 기록은 flyway_schema_history에, 작성·승인·머지 이력은 PR에 남기며 Slack·Jira로 결과를 알립니다. 이후 담당자의 master 권한을 회수해 평소엔 RDS IAM 인증을 쓰는 Workflow만 스키마를 바꿀 수 있게 했습니다.
- 주목할 point: 필수 검사 migration-review가 정적 검사(머지된 파일 수정·파일명 규칙·버전 중복·파일 내 lock_timeout/statement_timeout 변경 차단)와 운영과 비슷한 빈 PostgreSQL에서 처음부터 실행해 보는 두 단계로 머지를 막습니다. 실패 시 자동 재실행하지 않고 멈춘 뒤 db:fix-failed 라벨 PR + flyway repair로 복구하며, 잠금 대기 초과(55P03)이면서 첫 구문이고 create index concurrently가 아닐 때만 5분간 재개를 기다립니다. 장애 대응 직접 실행분은 db:emergency-applied 라벨로 기록만 남기고, 이제 머지 후 대부분 1~2분 안에 반영됩니다.
- keyword: #Flyway #PostgreSQL #ArgoWorkflows #최소권한 #스키마마이그레이션 #DevOps

## [에이전트, 개념부터 같이 정리해봐요 — 워크플로와 하네스, 도구](https://d2.naver.com/helloworld/3643442)
- 회사: 네이버 D2
- 본문 요약: (원문이 자바스크립트 렌더링 페이지라 본문을 직접 확인하지 못해 velopers.kr 요약을 기반으로 작성) 워크플로·에이전트·하네스의 경계를 "다음 실행 순서를 누가 소유하는가"로 정리합니다. 코드가 순서를 소유하면 워크플로, 모델이 관측에 따라 도구를 고르면 에이전트 루프이며, 둘을 섞은 에이전틱 워크플로까지 구분합니다. 실행 경로를 미리 그릴 수 있는 업무는 워크플로를 우선하고, 예측이 어려우면서 검증 수단이 있는 구간만 에이전트에 위임하라고 권합니다.
- 주목할 point: 하네스를 루프·도구·상태(대화 이력·장기 기억·도메인 지식)·컨텍스트·권한/상한/관측으로 구성하고, 최대 턴·권한 승인·체크포인트·자동 압축·JSONL 기록으로 비용과 실패 복구를 관리한다는 관점입니다. 도구의 이름·설명·스키마·응답·오류 자체가 모델의 다음 행동을 정하는 프롬프트이므로 오류 원인, 입력 수정 조건, 부분 반영 여부, 멱등성까지 전달해야 한다는 점과 MCP(도구 표준화)·A2A(목표 위임)의 구분을 짚습니다.
- keyword: #AI에이전트 #하네스 #워크플로 #MCP #A2A #LLM

## [멈추지 않는 도시를 만드는 기술, WOOWACON 2026](https://techblog.woowahan.com/29098/)
- 회사: 우아한형제들
- 본문 요약: (원문 사이트 접근이 차단(403)되어 원문 확인 불가 — velopers.kr 요약 기반) '멈추지 않는 도시'를 주제로 주문 전 탐색부터 배달 완료까지 고객·가게·라이더가 겪는 기다림을 줄이는 기술 사례를 공유한 WOOWACON 2026 소개 글입니다. 41개 세션에서 초개인화, 조리·배달 시간 예측, 우천 수요 예측, 로봇 배달, SRE와 AI 에이전트 등을 다뤘습니다.
- 주목할 point: 서비스 지연을 고객·가게·라이더 간 대기 흐름으로 쪼개 보는 관점, 그리고 AI 활용 자체보다 문제 정의·의사결정 근거·시행착오를 공개하는 발표 구성을 강조합니다.
- keyword: #WOOWACON #배달의민족 #수요예측 #로봇배달 #SRE #AI에이전트

## [AI 시대 클라우드 운영, 표준화와 검증이 먼저다 – AWS re:Invent 2026 Meetup 후기](https://tech.cloud.nongshim.co.kr/blog/aws/4711/)
- 회사: 농심데이터시스템
- 본문 요약: 11월 30일 re:Invent 현장에서 열린 두 Meetup(A new area of AWS Cloud Observability, Dealing with Terraform/IaC/Compliance in AI-era·COM354)을 정리한 후기입니다. 옵저버빌리티에서는 텔레메트리 공통 규칙과 데이터 품질이, AI 기반 IaC에서는 권한 분리와 테스트·승인 절차가 먼저라는 결론입니다. 멀티 클라우드 Tier-0 워크로드의 벤더 종속 회피 요구와 이그레스·보안 부담의 충돌, OTel 계측이 EC2·Lambda·ECS·Glue마다 달라 생기는 운영 마찰을 다룹니다.
- 주목할 point: 서드파티 에이전트 도입에 보안 심사만 약 6개월, 300개 이상 앱의 대시보드·알림·쿼리 언어(PromQL·SPL) 전환 비용이 걸림돌로 소개됩니다. 대안으로 OTel 기반 저장소 전환+서비스 태그, 사내 포털로 벤더 문서 큐레이션, OpenTelemetry Weaver로 시맨틱 컨벤션 검증이 언급되며, 대화형 에이전트가 주 진입점이 돼도 비표준 텔레메트리는 오분석과 토큰 낭비로 이어져 결국 "데이터 문제"로 돌아온다고 강조합니다.
- keyword: #AWSreInvent #Observability #OpenTelemetry #Terraform #IaC #DevSecOps

## [Project Quantum Leap: Cloudflare는 2027년에 포스트 퀀텀 전환을 완전히 완료합니다](https://blog.cloudflare.com/ko-kr/project-quantum-leap/)
- 회사: Cloudflare
- 본문 요약: 2029년으로 잡았던 포스트 퀀텀(PQ) 전환 완료 시점을 2027년으로 2년 앞당긴다는 발표입니다. AI로 가속된 암호 연구와 NSA·CISA·ONCD 공동 성명을 계기로, RSA·타원 곡선 암호에 의존하는 모든 시스템을 전환합니다. 현재 Cloudflare로 들어오는 사람 트래픽의 73%가 PQ 암호화를 쓰지만 인증은 여전히 기존 인증서라, 이제 인증 전환을 가속한다고 설명합니다.
- 주목할 point: '지금 수집, 나중에 해독' 위협 때문에 암호화를 먼저, 인증은 나중에 바꿨던 우선순위가 AI 가속 연구로 바뀌었다는 논리가 핵심입니다. 일정은 2026년 내부 CA 등 핵심 구성요소 PQ 지원 → 2027년 1분기 PQ MTC(Merkle Tree Certificates) 인증서 발급 준비 → 2분기 모든 인터페이스에서 PQ JWT·TLS·SSH 지원 → 2027년 전 제품·인프라 완료이며, 주요 공급업체에도 PQ 사용을 의무화합니다. 원본 서버가 준비되지 않았다면 Cloudflare Tunnel 뒤에 두는 방법을 안내합니다.
- keyword: #포스트퀀텀 #PQC #TLS #MerkleTreeCertificates #WebPKI #보안

## [EDR 보안관제란? 엔드포인트에서 시작하는 실시간 위협 탐지·대응](https://library.gabia.com/contents/infrahosting/16232/)
- 회사: 가비아
- 본문 요약: 백신·방화벽만으로는 APT·파일리스·랜섬웨어 같은 지능형 위협을 막기 어렵다며 EDR 보안관제의 역할을 설명합니다. 업무에 생성형 AI·자동화 에이전트가 섞이면서 단말의 도구 호출·스크립트 실행이 늘고, 정상 업무처럼 보이는 연속 행위 속에 침해·권한 남용이 숨을 수 있어 엔드포인트의 실제 실행 흔적을 관리해야 한다고 봅니다(OWASP LLM Top 10의 Excessive Agency 인용).
- 주목할 point: 일반 관제와 다른 EDR 특화 기준으로 ① 프로세스·접근·연결을 단말 기준 타임라인으로 재구성하는 가시성, ② 자동 처리와 원격 실시간 대응(RTR)으로 탐지에서 조치까지 바로 잇는 대응, ③ 24×365 위협 헌팅(MTH)을 제시합니다. 자사 서비스 소개 성격이 섞인 글입니다.
- keyword: #EDR #보안관제 #RTR #위협헌팅 #엔드포인트보안

## [직접 만들어 보는 MoE: 라우터는 토큰마다 전문가를 어떻게 고르는가](https://blog.kyobodts.co.kr/2026/12/08/%ec%a7%81%ec%a0%91-%eb%a7%8c%eb%93%a4%ec%96%b4-%eb%b3%b4%eb%8a%94-moe-%eb%9d%bc%ec%9a%b0%ed%84%b0%eb%8a%94-%ed%86%a0%ed%81%b0%eb%a7%88%eb%8b%a4-%ec%a0%84%eb%ac%b8%ea%b0%80%eb%a5%bc-%ec%96%b4%eb%96%bb/)
- 회사: 교보DTS
- 본문 요약: MoE 라우터(선형 레이어 하나 → softmax → Top-k → 가중합)를 PyTorch로 직접 구현하고 전문가 8개·Top-2·d_model 512 설정을 Dense FFN(1x·2x·8x)과 비교 측정했습니다. MoE는 전체 파라미터 16.80M로 가중치 메모리가 Dense 8x와 같은 67.2MB지만, 토큰당 활성 파라미터는 4.20M로 지연시간이 모든 구간에서 Dense 8x보다 빠르고 Dense 2x보다 느렸습니다.
- 주목할 point: 무작위 라우터에서도 토큰 8개만 모이면 평균 7.2개, 32개부터는 8개 전문가가 모두 선택돼 배치 처리 시 사실상 전체 가중치가 필요합니다. 보조 손실(Switch Transformers 식, 계수 0.01)이 없으면 한 전문가가 토큰 28.8%까지 몰리고 5회 중 3회는 거의 놀고 있는 전문가가 생겼지만, 넣으면 최대 14.0%로 고르게 나뉩니다. 서버 메모리는 전체 파라미터 기준(Qwen3-30B-A3B BF16 ≈ 61GB)으로 잡아야 한다는 결론이며, 장난감 모델 실험이라는 한계도 명시합니다.
- keyword: #MoE #MixtureOfExperts #PyTorch #LLM #로드밸런싱 #라우터

## [AI Agent 운영 비용을 줄이는 5가지 아키텍처 최적화 전략](https://blog.kyobodts.co.kr/2026/12/08/ai-agent-%ec%9a%b4%ec%98%81-%eb%b9%84%ec%9a%a9%ec%9d%84-%ec%a4%84%ec%9d%b4%eb%8a%94-5%ea%b0%80%ec%a7%80-%ec%95%84%ed%82%a4%ed%85%8d%ec%b2%98-%ec%b5%9c%ec%a0%81%ed%99%94-%ec%a0%84%eb%9e%b5/)
- 회사: 교보DTS
- 본문 요약: AI Agent 비용을 LLM 추론, 오케스트레이션(반복 추론·Agent 간 협업), Tool 실행, 인프라(Runtime·Memory·관측)로 분해하고 AWS 기반 최적화 구조를 제안합니다. 다섯 가지 전략은 Model Routing, Prompt Caching, Context Optimization, Reasoning Loop Control, Observability/Cost Analytics이며 AWS Well-Architected Agentic AI Lens와 Bedrock AgentCore를 참조합니다.
- 주목할 point: Cost Explorer는 실시간이 아니라 요청별 예산 강제에 맞지 않으므로, 실행 중 토큰·단가로 추정 비용을 계산해 추가 호출을 막고 청구 데이터와 대조해 보정하라고 권합니다. 가상 시나리오(작업당 호출 4→2회, 토큰 축소)로 월 40→40(약 68.2%) 절감을 보이되 실측이 아님을 명시하고, 값싼 모델의 재시도 비용·과도한 루프 제한의 부작용 등 비용-품질-안정성 균형을 강조합니다.
- keyword: #AIAgent #비용최적화 #AmazonBedrock #PromptCaching #ModelRouting #FinOps

## [[인터뷰] "PR이 새로운 Figma 파일입니다"](https://tech.buzzvil.com/blog/the-pr-is-the-new-figma-file)
- 회사: 버즈빌
- 본문 요약: 디자이너가 프로덕션 레포에 직접 코드를 올리게 되면서(디자인 PR 2026년 1분기 10건 → 3분기 245건) 생긴 "어디서 보느냐" 문제를 DevOps팀이 PR별 프리뷰 임시환경으로 해결한 과정을 CDO와 DevOps 엔지니어 인터뷰로 소개합니다. RFC 후 프론트엔드(라벨 하나당 앱 하나, PR에 URL 게시)를 6월 먼저 출시하고, 백엔드는 스테이징 위에 변경 서비스만 띄우고 요청 헤더 전파로 라우팅하는 방식으로 이어갔습니다.
- 주목할 point: 출시 직후 사내망 접근 권한, 스테이징의 SDK 전용 트래픽 허용, CDN 에셋 404·CORS, 빌드 전 ArgoCD 환경 생성으로 인한 ImagePullBackOff 등이 깨졌고 하나씩 고쳤습니다. 디자이너 전용 경로 없이 필수 체크+코드 오너 승인, AI 리뷰 에이전트를 적용했고, Figma Dev Mode 시트가 4월 24개에서 11월 0개가 됐으며 프리뷰 준비는 프론트 6.1분·백엔드 2.6분입니다. 남은 과제는 네이티브 SDK 화면과 외부 파트너 접근입니다.
- keyword: #프리뷰환경 #ArgoCD #Kubernetes #DevOps #디자인시스템 #개발자경험

## [계약이 만료되면 다운로드 버튼이 잠긴다](https://techblog.musinsa.com/%EA%B3%84%EC%95%BD%EC%9D%B4-%EB%A7%8C%EB%A3%8C%EB%90%98%EB%A9%B4-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EB%B2%84%ED%8A%BC%EC%9D%B4-%EC%9E%A0%EA%B8%B4%EB%8B%A4-3fd810615487)
- 회사: 무신사
- 본문 요약: (원문 사이트(Medium) 접근이 차단(403)되어 원문 확인 불가 — velopers.kr 요약 기반) 에셋 파일은 Drive, 계약·만료 정보는 스프레드시트에 흩어져 있던 브랜드 에셋 관리를 MAS로 통합해 라이선스 리스크를 통제한 사례입니다. 등록 시 계약 기간·허용 국가를 메타데이터로 연결하고, 사용자 국가 권한과 에셋 허용 국가의 교집합으로 행 단위 가시성을 제어하며, 원본 Asset·제작 Guide·결과물 Deliverable의 양방향 관계를 추적합니다.
- 주목할 point: 만료 30·7·1일 전 알림과 계약 종료 다음 날 다운로드 자동 차단, 만료 후 30일 유예·영구 허용 옵션으로 예외를 수용하고, 승인 요청·반려·다운로드·차단 시도까지 감사 이력을 남깁니다. 베리에이션은 원본 라이선스 교집합을 자동 상속하며, 탐색 화면에서 '승인 상태'와 '사용 가능 상태'를 분리 표시해 혼동을 줄였습니다.
- keyword: #접근제어 #라이선스관리 #에셋관리 #감사로그 #UX

## [쏘카의 Live Activity 도입기](https://tech.socar.kr/mobile/2026/12/08/interactive-live-activity)
- 회사: 쏘카
- 본문 요약: iOS Live Activity로 세 가지 기능을 만들었습니다. 잠금 화면 스마트키 버튼(iOS 17, LiveActivityIntent), CarPlay 대시보드 표시(iOS 26, ActivityFamily), 서버 푸시 기반 배달 현황(iOS 17.2 push-to-start)입니다. LiveActivityIntent는 앱 프로세스에서 실행되므로 위젯 익스텐션은 화면만 그리고, 실제 제어는 앱을 백그라운드로 깨워 기존 차량 제어 SDK 로직을 그대로 재사용했습니다.
- 주목할 point: push-to-start 토큰(타입당 하나, start용)과 Live Activity 토큰(인스턴스당 하나, update/end용)을 구분하고 앱은 토큰 스트림을 계속 관찰해 서버에 재등록만 합니다. 출시 8주차에 사용 가능 고객 83.7%가 써봤고 75.5%가 재사용, 차량 조작 시간 6.6초→0.6초(91% 단축), iOS 스마트키 조작의 41%가 잠금 화면에서 일어나며 하루 33,165회입니다. 모바일 개발자가 기획·서버·앱을 모두 맡은 PE 사례이기도 합니다.
- keyword: #iOS #Swift #LiveActivity #ActivityKit #CarPlay #APNs
