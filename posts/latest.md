<!-- 이 파일은 posts/2026-12-18.md의 사본입니다. 자동 생성됨. -->
# 2026-12-18 기술 블로그 모음

## [올리브영 국내 정산 시스템 개선기 Part 1. 매출마감 운영 개선](https://oliveyoung.tech/2026-12-18/%EC%A0%95%EC%82%B0-%EB%A7%A4%EC%B6%9C%EB%A7%88%EA%B0%90-%EC%9A%B4%EC%98%81%EA%B0%9C%EC%84%A0/)
- 회사: 올리브영
- 본문 요약: 2016년에 만들어진 10년 차 매장 정산 시스템에서, 매출마감 중 영수증 금액과 집계 금액이 맞지 않을 때 하던 '매출 재처리'를 개선한 이야기입니다. 기존에는 회계팀 차액 문의 → 원인 역추적 → 결제팀에 메신저로 보정 요청 → 삭제·재전송 대기 → 검증을 세 팀이 주고받았고, 70개 매장 재처리에 5명이 2시간 35분을 쓴 날도 있었습니다. 이제는 집계 전 금액 검사로 오류 영수증을 미리 걸러 알림을 보내고, 결제팀이 운영 화면에서 직접 재처리를 실행합니다.
- 주목할 point: 집계 전 가드 로직 덕분에 영수증 한 건 재처리 시 삭제할 테이블이 약 70개에서 4개로 줄었습니다. 삭제·집계는 기존 Spring Batch를 AWS Batch에서 돌리고 순서·대기·완료 확인은 Airflow(MWAA)가 맡도록 나눴으며, Sensor에 mode='reschedule', AWS Batch Operator에 deferrable=True를 적용해 대기 중 워커 슬롯 점유와 상태 불일치를 줄였습니다. Redis 분산 락(TTL·소유 확인 후 해제)으로 '따닥' 중복 실행을 막고, 적재 배치 실행 여부 사전 점검·삭제 전 백업·화면 복구를 더해 기존 방식 대비 평균 소요 시간이 약 79% 줄었습니다. 다음 편은 월마감 개선입니다.
- keyword: #정산 #Airflow #MWAA #SpringBatch #AWSBatch #Redis분산락 #운영자동화

## [페이퍼 제로 #2: 개발 없이 만드는 접수 화면](https://toss.tech/article/paper-zero-2)
- 회사: 토스(토스뱅크)
- 본문 요약: 토스뱅크 '페이퍼제로' 시리즈 2편으로, 앱 화면이 없어 종이 서식으로 받던 고객 접수를 개발 없이 앱 화면으로 만드는 노코드 도구 '고객접수메이커'를 소개합니다. 설명·입력·분기·실행 등 미리 만든 블록을 캔버스에서 잇고, 프로토타입으로 눌러 본 뒤 발행 검사와 승인을 거쳐 내보내며, 현재 접수 약 40종을 이 방식으로 받고 있습니다. 쓰는 고객 수(분자)는 못 늘려도 화면 제작 리소스(분모)를 줄이자는 접근입니다.
- 주목할 point: AI로 React 코드를 생성하는 방식도 검토했지만 비결정적 코드의 검증 문제 때문에, 제약을 끝까지 걸어 '블록 선택·설정·연결'만 남긴 JSON 스키마를 택했습니다(디자인 하방 보장). JSON을 해석하는 엔진을 공통 패키지로 뽑아 어드민 프로토타입(Mock API·인메모리 라우터)과 고객 앱(실제 API·Next.js 라우터)이 구현체만 주입받아 같은 화면을 그립니다. 플로우를 '프로그램', 엔진을 인터프리터로 보고 발행 시 구문·이름 해석·선언 전 사용·타입·제어 흐름 검사를 컴파일러처럼 수행하고, 어드민을 IDE처럼 설계해 실수할 자리 자체를 줄였습니다.
- keyword: #노코드 #JSON스키마 #React #인터프리터 #정적검사 #토스뱅크 #페이퍼리스

## [ELB for Envoy 활용하기 [1부: Istio Ingress Gateway 대체]](https://aws.amazon.com/ko/blogs/tech/elb-for-envoy-1/)
- 회사: AWS
- 본문 요약: Istio Ingress Gateway를 직접 운영할 때의 부담(Envoy 패치·AZ별 확장, 7~8개월의 짧은 마이너 버전 지원 주기, 컨트롤/데이터 플레인 버전 제약, Kubernetes 호환 범위)을 짚고, 관리형 Envoy인 Elastic Load Balancing for Envoy로 인입 역할을 옮기는 방법을 다루는 3부작 첫 편입니다. 설정 전달은 Envoy bootstrap/xDS를 CloudFormation으로 넣는 '직접 구성'과 Envoy Gateway가 Gateway API를 xDS로 변환하는 'Amazon EKS 통합' 두 가지이며, 주문 API 예제의 리스너·경로·subset을 Gateway API로 옮깁니다.
- 주목할 point: 인입 게이트웨이가 메시 업그레이드 대상에서 빠져 istiod와 사이드카만 관리하면 되고, 하나의 인입 정책으로 EC2·ECS·EKS 백엔드를 모두 라우팅합니다. 다만 ELB for Envoy는 VirtualService/DestinationRule 같은 Istio CRD를 읽지 않으므로 Gateway API 변환이나 xDS 직접 작성이 필요하고, 메시 신원·동서 트래픽 정책·Pod별 제한 등은 사이드카에 남습니다. EKS 통합은 v1alpha1 초기 단계라 버전 호환을 확인해야 합니다(테스트: Envoy 1.40, Envoy Gateway 1.10, Gateway API 1.6.1, 도쿄 리전).
- keyword: #ELBforEnvoy #Envoy #Istio #GatewayAPI #EKS #서비스메시

## [ELB for Envoy 활용하기 [2부: 하이브리드 환경의 트래픽 분배와 이전]](https://aws.amazon.com/ko/blogs/tech/elb-for-envoy-2/)
- 회사: AWS
- 본문 요약: 온프레미스와 Amazon EKS가 공존하는 이전 기간에 ELB for Envoy 하나로 트래픽을 나누고 옮기는 방법을 다룹니다. Ready Pod 수에 비례해 나누는 방식(headless Service 두 개를 STRICT_DNS 클러스터 하나에 넣고 ROUND_ROBIN)과, 사이트를 별도 백엔드로 두고 가중치를 고정하는 방식(weighted_clusters 또는 HTTPRoute backendRefs.weight)을 비교하고, Blue/Green 클러스터 이전 절차와 EC2·ECS·EKS에 같은 정책을 적용한 측정 결과를 정리했습니다.
- 주목할 point: 온프레미스 Pod 50개 + EKS Pod 10개라도 한 풀에 넣으면 EKS 비중이 약 16.7%, 사이트별 가중치 95:5면 5%로 달라진다는 예시로 '준비된 용량'과 '맡길 트래픽'을 분리해 설명합니다. 실측에서 EKS Pod를 1→3개로 늘리자 120건이 60:60에서 30:90으로 바뀌었습니다. DNS 캐시·TTL·응답 크기, 사이트 간 지연을 점검하고, 전환 단계마다 오류율·p95·429 비율·미완료 요청을 확인하며, 서비스 간 mTLS·Pod 단위 정책이 필요할 때만 백엔드 프록시를 추가하라는 기준을 제시합니다.
- keyword: #ELBforEnvoy #하이브리드클라우드 #BlueGreen #카나리 #STRICT_DNS #EKS

## [ELB for Envoy 활용하기 [3부: mTLS, 요청 제한, xDS 연결 보안]](https://aws.amazon.com/ko/blogs/tech/elb-for-envoy-3/)
- 회사: AWS
- 본문 요약: 시리즈 마지막 편으로, 라우팅을 넘어 운영 투입에 필요한 백엔드 mTLS, 요청 제한, 자체 xDS 서버 연결 보안을 다룹니다. AWS가 프록시 기반을 운영해도 어떤 Envoy 설정을 넣을지는 사용자 책임이라는 전제에서, 리스너→필터 체인→라우트→클러스터→엔드포인트 처리 순서와 SNI·SAN 개념부터 정리합니다.
- 주목할 point: 백엔드 mTLS는 EKS 통합에선 BackendTLSPolicy·clientCertificateRef, 직접 구성에선 transport_socket+파일 기반 SDS로 설정하되 SAN 검증을 빠뜨리면 같은 CA가 서명한 다른 인증서도 통과합니다. 요청 제한은 인입 로컬·외부 RLS 글로벌·사이드카 Pod별 중 보호 대상에 맞게 고르며, 글로벌 제한은 EKS 통합에서 미지원입니다. 자체 xDS는 프록시별 클라이언트 인증서 mTLS와 SAN↔node.cluster 인가, Delta xDS·컨트롤 플레인 라우트 차단이 필요하고, 인증서가 든 설정 ZIP은 KMS 고객 관리형 키와 명시적 Deny로 보호하면서 ZIP 교체로 무중단 갱신합니다.
- keyword: #ELBforEnvoy #mTLS #RateLimit #xDS #SDS #KMS

## [온프레미스 자체 관리 Active Directory로 AWS 데이터베이스 접근 통제와 쿼리 감사, 권한 관리하기](https://aws.amazon.com/ko/blogs/tech/control-and-audit-aws-database-access-with-self-managed-active-directory/)
- 회사: AWS
- 본문 요약: 온프레미스 자체 관리 AD의 직원·그룹 정보를 AWS 데이터베이스 접근 통제에 그대로 쓰는 구성을 RDS for SQL Server, Aurora MySQL/PostgreSQL, DocumentDB, ElastiCache for Valkey, DynamoDB 여섯 서비스에 적용해 설명합니다. SQL Server는 AD 보안 그룹을 Windows 인증 로그인으로 등록하고, 나머지 엔진은 연결 브로커가 Windows 호출자 SID·AD 그룹을 검증해 IAM 직무 역할의 STS 임시 자격 증명(세션 태그·SourceIdentity 포함)을 발급하는 방식입니다. 입사·전배·퇴사 반영과 감사 범위까지 가상 환경에서 확인했습니다.
- 주목할 point: 엔진마다 '접속 신원'과 '데이터 권한 기준'이 달라(SQL Server 데이터베이스 역할, MySQL/PostgreSQL 권한, DocumentDB RBAC, Valkey ACL, DynamoDB 정책·권한 경계) 직원 정보는 하나로 두되 연결은 엔진별로 맞춰야 합니다. 직무 DB 사용자를 공유하는 Aurora·DocumentDB는 감사 로그에 ad_dev 같은 직무명만 남아 개인 식별이 어렵고, Valkey slow log는 전체 감사로 쓸 수 없습니다. AD 변경으로 새 인증은 막아도 기존 토큰·STS 자격 증명·열린 연결은 즉시 회수되지 않으며, 운영에선 IAM Identity Center·Directory Service를 먼저 검토하라고 권합니다.
- keyword: #ActiveDirectory #IAM #STS #DB접근통제 #감사로그 #Aurora #DynamoDB

## [온프레미스 자체 관리 Kerberos와 LDAP으로 AWS 데이터베이스 접근 통제와 쿼리 감사 구성하기](https://aws.amazon.com/ko/blogs/tech/control-and-audit-aws-database-access-with-self-managed-kerberos-and-ldap/)
- 회사: AWS
- 본문 요약: 자체 관리 MIT Kerberos와 OpenLDAP을 쓰는 조직이 Aurora MySQL/PostgreSQL, DocumentDB, Valkey, DynamoDB에 접근하는 구성을 설명합니다. Kerberos 티켓으로 신원을 확인하고 LDAPS에서 활성 상태와 직무 그룹(DBA·개발자·분석가)을 읽어, 학습용 연결 브로커가 STS AssumeRole로 직무 역할의 임시 자격 증명을 발급하면 클라이언트가 DB에 직접 접속합니다. 가상 직원으로 입사·전배·퇴사와 쿼리 감사 결과를 확인했습니다.
- 주목할 point: 다섯 서비스는 Kerberos/LDAP에 직접 연동되지 않고 브로커가 사내 신원과 AWS 역할을 잇는 구조이며, IAM 인증 이후 테이블·키 권한은 엔진 내부(SQL 권한, $external 사용자 매핑, Valkey ACL, DynamoDB IAM 정책)에서 이중으로 인가합니다. LDAP에서 사용자를 잠가도 이미 발급된 STS 자격 증명과 열린 연결은 회수되지 않으므로 '신규 발급 차단'과 '기존 세션 회수'를 구분해 회수 목표 시간을 정해야 하고, 공유 직무 DB 사용자로는 개인별 쿼리 실행자를 특정할 수 없다는 한계를 명시합니다.
- keyword: #Kerberos #LDAP #STS #IAM인증 #DB접근통제 #pgAudit

## [신지모루의 AWS Quick 활용 사례: 전산개발팀 업무비서에서 현업이 직접 만드는 AI 업무 도구까지](https://aws.amazon.com/ko/blogs/tech/sinjimoru-aws-quick-erp-workflow-automation/)
- 회사: AWS
- 본문 요약: 스마트폰 액세서리 기업 신지모루가 2026년 5월 AWS Data Lab 설계, 6~7월 PoC를 거쳐 8월 AWS Quick을 정식 도입한 사례입니다. ERP 분석의 엑셀 가공·개발 요청 의존, 시스템 간 반복 수작업, 수기 팀 업무관리라는 세 가지 불편에서 출발해, 전산개발팀 업무관리 → 규칙이 분명한 부서 업무 자동화 → 현업이 직접 에이전트·자동화·Quick Apps를 만드는 단계로 확산했습니다.
- 주목할 point: ERP 데이터는 사내 파이프라인으로 S3에 하루 1~3회 적재해 Glue Data Catalog·Athena·Quick 데이터세트로 연결(운영 DB 직접 조회 부하와 미러링 DB 비용 회피)하고, 공식 커넥터가 없는 시스템은 MCP 서버·API 서버를 직접 만들어 붙였습니다. 오픈마켓 판매중지 소명 업무가 두 팀 45단계에서 6단계로 줄었고, 팀 업무 등록은 주 7건 안팎에서 약 38건으로, 회의록 작성은 약 20분에서 2분으로 단축됐습니다. 도입 전 약관·AI 학습 사용 여부·국외 이전·SOC 2 범위를 검토하고 Cognito 인증을 적용한 점도 참고할 만합니다.
- keyword: #AWSQuick #MCP #업무자동화 #Athena #ERP #AI에이전트

## [말로 설명하면 만들어지는 웹 서비스 — Proxmox 기반 AI-Infra 및 AI-Helper 구축기](https://techblog.yogiyo.co.kr/%EB%A7%90%EB%A1%9C-%EC%84%A4%EB%AA%85%ED%95%98%EB%A9%B4-%EB%A7%8C%EB%93%A4%EC%96%B4%EC%A7%80%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4-proxmox-%EA%B8%B0%EB%B0%98-ai-infra-%EB%B0%8F-ai-helper-%EA%B5%AC%EC%B6%95%EA%B8%B0-22efb3131e95)
- 회사: 요기요
- 본문 요약: (원문 접근이 차단되어(403) velopers.kr 요약을 바탕으로 작성) 비개발자가 AI로 만든 웹 도구가 개인 PC에서만 돌고, 파일 수정·공유·운영이 끊기며 PC 종료나 담당자 변경 시 서비스가 멈추는 문제를 풀기 위해, 유휴 장비에 Proxmox VE 4-노드 온프레미스 VM 클러스터(AI-Infra)를 만들고 AI-Helper 포털로 생성·배포·공유 흐름을 제공한 사례입니다. Apache Guacamole 웹 콘솔에서 Gemini CLI와 GEMINI.md 템플릿으로 서비스를 만듭니다.
- 주목할 point: Okta SSO·LDAP/SSSD와 VM별 AllowUsers를 결합한 2단계 Keyless ACL, noVNC의 한글 입출력 제약을 보완한 Guacamole 콘솔, 퍼블릭 클라우드 상시 비용 대신 유휴 장비 재활용을 택했습니다. PBS 증분 백업·중복 제거·30일 보존, 운영계/개발계 노드·VLAN 분리, Default-Deny 네트워크, 미사용 VM 자동 회수로 '인프라 통제'와 '앱 제작 자율성'을 분리했습니다.
- keyword: #Proxmox #온프레미스 #바이브코딩 #GeminiCLI #SSO #사내플랫폼

## [n8n 자동화를 실무에 쓰려면? 웹 페이지·워크플로 품질·도구 연결](https://insight.infograb.net/blog/2026/12/18/n8n-automation-in-practice/)
- 회사: 인포그랩
- 본문 요약: n8n 자동화를 실무에 쓸 때 생기는 세 가지 문제(담당자가 결과를 보고 승인할 웹 페이지 부재, 사람마다 다른 AI 생성 워크플로 품질, n8n만으로 어려운 작업의 도구 연결)와 인포그랩의 n8n 운영 관리 플랫폼 Nelper로 푼 방법을 정리했습니다. 승인 대기 목록처럼 사람이 판단하는 단계가 있는 자동화에는 현황·조건 입력·승인·결과 파일 웹 페이지가 필요하다고 봅니다.
- 주목할 point: Nelper 페이지 기능(Beta)은 AI로 만든 HTML을 올리면 버튼별 호출 워크플로를 찾아 표시하고, 공개 범위·승인자 지정 → 실데이터 미리보기 승인 → 공유 순으로 게시하며, 격리된 영역에서 실행돼 로그인 정보를 읽지 못합니다. 버튼 클릭은 페이지 전용 키로 서명한 JWT로 n8n 웹훅에 전달돼 워크플로가 실행자 신원을 검증합니다. 워크플로 라이브러리(정식 출시)는 동료 워크플로를 설명과 함께 모으고 시크릿을 걸러 공유하며, MCP 도구 4개로 AI가 사내 예시를 참고해 Code 노드 남용을 줄이게 합니다. RAG 챗봇·보고서 생성·사내 LLM 구성 예시도 다룹니다.
- keyword: #n8n #워크플로자동화 #MCP #JWT #RAG #LLM

## [[GitHub / microsoft/Agensh] — 1,024 에이전트 비동기 협업을 구현하는 분산 하네스, Agensh 아키텍처 분석](https://blog.megazone.io/2026/12/18/github-microsoft-agensh-1024-%ec%97%90%ec%9d%b4%ec%a0%84%ed%8a%b8-%eb%b9%84%eb%8f%99%ea%b8%b0-%ed%98%91%ec%97%85%ec%9d%84-%ea%b5%ac%ed%98%84%ed%95%98%eb%8a%94-%eb%b6%84%ec%82%b0/)
- 회사: 메가존클라우드
- 본문 요약: Microsoft가 MIT 라이선스로 공개한 Agensh 저장소를 분석한 글입니다. Agensh는 중앙 오케스트레이터 없이 Gitea(공유 작업공간)·Mattermost(메시지)·DeLM 기반 공유 컨텍스트 위에서 에이전트들이 컨텍스트 수집 → 하위 작업 청구 → 실행 → 검증 → 병합 루프를 비동기로 반복하는 탈중앙 하네스로, Copilot·Codex·Claude Code·Pi를 백엔드로 수용하고 core/·skills/·tasks/ 구조와 재현 가이드(REPRODUCE.md)를 제공합니다.
- 주목할 point: 무인터넷·6시간 예산의 ProgramBench 최난도 5개 과제 평균 통과율이 1 에이전트 19.31%에서 128 에이전트 28.78%로 올랐고, Pandoc 테스트에서는 1,024 에이전트 55.06%로 수확 체감이 나타나 1.5 버전은 16에이전트·6시간 같은 제어된 예산의 파레토 효율을 전면에 둡니다. 동시 접근에 따른 Gitea·Mattermost 부하, 머지 충돌, 백엔드 CLI 인증·비용 통제가 리스크이며, 실무에서는 4~16 에이전트부터 단계적으로 확장하고 브랜치 보호·테스트 게이트·시크릿 격리를 갖추라고 권합니다.
- keyword: #멀티에이전트 #Agensh #AI에이전트 #코딩에이전트 #오픈소스 #벤치마크

## [[행사스케치] 국방 AI 활용을 위한 기반을 만듭니다 : K-DEX 2026 대한민국 국제지상군방위산업전](https://blog.naver.com/n_cloudplatform/224522040205)
- 회사: 네이버 클라우드 플랫폼
- 본문 요약: 12월 8~11일 킨텍스에서 열린 K-DEX 2026에 'THE AI FACTORY FOR DEFENSE' 부스로 참가해 중앙 AI 데이터센터 중심의 국방 AI 인프라를 소개한 행사 후기입니다. 중앙 AI 데이터센터, 국방 특화 AI 기술, 데이터 온톨로지 플랫폼, 국방 AI 생태계 네 개 체험 존으로 구성됐습니다.
- 주목할 point: 중앙에서 AI를 공급하고 현장 데이터로 다시 개선하는 순환 구조와, 군 현장 요구를 검증·반영하는 FDE(전방 배치 엔지니어) 운영이 핵심입니다. 영상·음성·문서를 함께 다루는 옴니모델, 3D 디지털트윈, VLA 기반 군집 드론 16대가 총지휘관·분대장 역할로 나눠 수색 구역을 실시간 재배분하는 데모를 선보였고, 데이터 패브릭으로 흩어진 군 데이터를 연결한 뒤 온톨로지로 지휘결심용 지식체계를 만드는 플랫폼도 소개했습니다.
- keyword: #국방AI #AI데이터센터 #온톨로지 #VLA #군집드론 #FDE

## [뱅크샐러드, 마이데이터로 금융 혜택 찾아주는 '2026 머니리포트' 공개](https://corp.banksalad.com/blog/news/bs1506/)
- 회사: 뱅크샐러드
- 본문 요약: 마이데이터를 기반으로 올해 1월 1일부터 조회 전날까지의 자산·부채·소비 흐름을 보여 주는 '2026 머니리포트' 출시 보도자료입니다. 월별 순자산 변화와 또래 대비 위치, 고정비(보험료·통신비·OTT 정기결제)와 최다 소비 카테고리의 연간 합계·결제 횟수를 분석해 보여 줍니다.
- 주목할 point: 연말정산 공제, 여유자금 이자받기, 안 쓴 구독 점검 등 놓친 금융 혜택을 최대 3건 제안하고, 1년 금융 생활을 65가지 회사 유형으로 분류하며, 대출 이자·보험료·통신비 조정 시 내년에 남길 수 있는 금액도 미리 보여 줍니다. 별도 신청 없이 앱·웹에서 확인할 수 있습니다.
- keyword: #마이데이터 #머니리포트 #개인금융 #핀테크 #보도자료

## [뱅크샐러드, 대출 비교 서비스 고객에 우대금리 제공…고객 금융 부담 완화](https://corp.banksalad.com/blog/news/bs1505/)
- 회사: 뱅크샐러드
- 본문 요약: 12월 31일까지 대출 비교 서비스로 대출을 조회·실행한 고객에게 제휴 금융사(교보SBI저축은행, BNK저축은행, 한국캐피탈 등 5개사)와 함께 우대금리를 제공한다는 보도자료입니다. 신용대출 0.2~0.6%p, 주택담보대출 최대 2%p, 자동차담보대출 0.6%p 우대금리가 적용됩니다.
- 주목할 point: 8월부터 제휴 금융사 상품 선택 시 별도 신청 없이 금리가 인하되는 방식으로 운영해 왔고, 서비스 출시 후 총 이자 절감액은 연 기준 3,524만 원이라고 밝혔습니다. 마이데이터 기반으로 신용점수 구간의 최저 금리 상품을 추천하며 제휴사를 늘릴 계획입니다.
- keyword: #대출비교 #우대금리 #마이데이터 #핀테크 #보도자료
