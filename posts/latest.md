<!-- 이 파일은 posts/2026-12-09.md의 사본입니다. 자동 생성됨. -->
# 2026-12-09 기술 블로그 모음

## [Kubernetes에서 HBase WAL 저장소 고르기](https://d2.naver.com/helloworld/0483461)
- 회사: 네이버 D2
- 본문 요약: 사내 데이터 플랫폼 AIDA는 그동안 YARN의 Docker 지원으로 HBase를 띄웠는데, Hadoop 쪽 rolling restart 때문에 RegionServer가 죽고 공용 HDFS NameNode 부하로 flush·compaction이 늦어지는 문제가 있었습니다. 그래서 HBase를 Kubernetes로 옮기면서 저장소를 다시 골랐습니다. HFile은 크고 한 번 쓰면 바뀌지 않아 JuiceFS에 둘 수 있지만, 작은 데이터를 자주 쓰고 매번 sync를 기다리는 WAL은 기준이 다릅니다. 글은 RegionServer 장애 뒤 WAL split으로 복구하는 경로에서 저장소가 갖춰야 할 네 가지 조건을 뽑고 HDFS·JuiceFS·Ceph RBD를 비교합니다.
- 주목할 point: 네 조건을 모두 만족한 저장소는 HDFS뿐이었습니다. JuiceFS는 sync 1회 비용이 사내 오브젝트 스토리지에서 HDFS의 약 130배였고, lease 회수가 없어 죽은 것으로 판정된 RegionServer의 쓰기를 막지 못합니다. Ceph RBD는 sync 비용은 HDFS 수준이지만 한 노드에서만 쓸 수 있습니다. 그래서 결론은 HFile은 JuiceFS에, WAL은 클러스터마다 띄우는 WAL 전용 소규모 HDFS에 저장하는 구성입니다. RegionServer를 강제 종료하는 실험을 반복했을 때 모두 클라이언트 요청 실패 없이 복구됐습니다.
- keyword: #HBase #WAL #Kubernetes #HDFS #JuiceFS #CephRBD

## [한 몸에서 이웃으로: Cilium에서 분리해 eBPF 다시 만든 n3r Egress Gateway](https://d2.naver.com/helloworld/1793962)
- 회사: 네이버 D2
- 본문 요약: NAVER Engineering Day 10th 발표 영상을 공개한 글입니다. 영상 자체는 확인하지 못해 페이지 소개문 기준으로 정리했습니다. 컨테이너 플랫폼 n3r의 Egress Gateway는 원래 Cilium 포크 안에 있었습니다. 그래서 Cilium을 업그레이드할 때마다 수정한 diff를 전부 검토해야 했고, 장애가 나면 어느 쪽 문제인지 가르기 어려웠으며, eBPF verifier의 instruction 한계 때문에 기능을 넣기도 힘들었습니다. 그래서 Cilium은 CNI로 그대로 두고, 그 옆에 독립된 eBPF datapath(tcx multi-prog)로 Egress Gateway를 처음부터 다시 만들었습니다.
- 주목할 point: 레퍼런스 없이 내려야 했던 설계 결정 네 가지를 다룹니다. ① NAT 엔트리를 HASH와 LRU 중 어떤 map에 둘지 ② 언제 누가 지울지(eager GC, TCP state machine) ③ 빈 포트를 빨리 찾는 lookup 알고리즘과 최악의 경우 보장 ④ 이벤트 전달 방식(perfbuf와 ringbuf를 측정하고 커널 벤치마크에 기여)입니다. port sharding과 BGP/ECMP HA, reverse DSR 구성도 함께 소개합니다.
- keyword: #eBPF #Cilium #EgressGateway #Kubernetes #CNI #NAT

## [AI 에이전트 다계층 보안, 프롬프트에서 도구 실행까지 – AWS re:Invent 2026 현장 리뷰](https://tech.cloud.nongshim.co.kr/blog/aws/4808/)
- 회사: 농심데이터시스템
- 본문 요약: re:Invent 2026의 Level 300 워크숍 SEC341을 정리한 후기입니다. 가상의 은행 AI 비서에서 "AI가 이체할 수 있다고 해서 이체해도 되는 것은 아니다"라는 문제를 다룹니다. Cognito로 인증만 된 상태에서는 조회 권한만 있는 분석가의 이체 요청도 Lambda 도구까지 전달됐습니다. 이를 막기 위해 AgentCore Gateway와 Policy Engine(Cedar)으로 역할·금액·승인 이력에 따른 인가를 모델 판단과 분리해 적용합니다. 입력은 Bedrock Guardrails의 공격 분류와 Cedar 키워드 검사로 프롬프트 인젝션에 대비합니다.
- 주목할 point: 호출자별 Rate Limiting은 짧은 폭주를 일부 허용하는 근사적인 제어이고, 제한 기능에 장애가 나면 요청이 통과하는(Fail Open) 특성이 있습니다. 그래서 가용성·비용 보호에는 유용하지만 민감한 업무의 인가를 대신할 수 없습니다. 반복되는 악용에는 CloudWatch 알람 → EventBridge → Step Functions → Lambda로 이어지는 자동 대응을 붙입니다. 이 흐름은 해당 호출자의 호출량 한도를 0으로 바꾸고 SNS로 알립니다.
- keyword: #AI에이전트 #AmazonBedrockAgentCore #Cedar #Guardrails #프롬프트인젝션 #reInvent

## [Leak은 없는데 서버는 죽었습니다.](https://medium.com/ssgtech/leak%EC%9D%80-%EC%97%86%EB%8A%94%EB%8D%B0-%EC%84%9C%EB%B2%84%EB%8A%94-%EC%A3%BD%EC%97%88%EC%8A%B5%EB%8B%88%EB%8B%A4-4e98961b10be)
- 회사: SSG.COM
- 본문 요약: 약 20개 제휴 MSA와 티켓팅 주문/클레임이 의존하는 Oracle 기반 마스터 조회 서비스에서 Pod 재시작과 CPU throttling이 반복된 사례입니다. 그런데 heap dump의 Leak Suspect도, Datadog Profiler도 단서를 주지 못했습니다. CPU를 1→6 core로, Replica를 5→15대로 증설하고, HikariCP 풀을 공유하던 Consumer를 분리하고, OkHttp로 전환했지만 재발했습니다. 추적해 보니 조회한 원본 DTO를 쥔 채 응답 DTO를 다시 만드는 흐름 때문에 요청 중 할당량과 동시에 살아 있는 객체가 커진 것이 원인이었습니다.
- 주목할 point: 수정 후 관찰 구간에서 Major GC 표시값은 최대 9.8에서 0으로, CPU 사용량은 최대 10.8 core에서 0.07 core로, throttling은 0으로 떨어졌습니다. 다만 집계 그래프 값은 실제 횟수와 다르다고 일일이 단서를 단 점이 돋보입니다. 재발 방지책으로는 ① lastState·exit code·probe로 종료 이유를 먼저 확인하고 ② GC 후 기준선으로 누수와 할당률을 구분하고 ③ 대량 변환 경로(convertValue·copyProperties 등)와 조회 상한을 점검하고 ④ 재시작·GC 알람을 보강하라고 정리합니다.
- keyword: #JVM #G1GC #heapdump #Pod재시작 #OOM #메모리할당

## [대륜법무법인의 Amazon Connect를 통한 콜센터 혁신 사례](https://aws.amazon.com/ko/blogs/tech/daeryun-call-center-innovate-using-connect/)
- 회사: AWS
- 본문 요약: 법무법인 대륜의 리걸테크를 맡은 SKYZKOREA가 Amazon Connect로 예약 접수 전화 채널을 새로 구축한 사례입니다. 영업시간 외 전화는 AI 컨택센터(AICC)가 받고, 영업시간 내 전화도 Connect로 옮겼습니다. 컨택 플로우에서 기존 ERP와 AI 파이프라인을 직접 호출해 고객 식별, 문의 자동 생성, AI 요약, 유입경로 매칭을 붙였습니다. ARS 단계에서 끊긴 통화까지 기록되면서 이탈 구간을 처음으로 측정할 수 있게 됐습니다.
- 주목할 point: 2026년 8월 기준 성과는 다음과 같습니다. 즉시 연결되지 않은 전화의 80% 이상을 48시간 안에 콜백으로 회수했고(콜백까지 중앙값 5분 이내), 기존 의뢰인의 약 75%는 담당자에게 바로 연결됐습니다. 보이는 ARS를 선택한 고객의 약 20%는 통화 중에 예약을 마쳤고, 녹음된 접수 통화의 99% 이상이 전사·AI 요약 처리됐습니다. 통화 중 지연을 줄이려고 조회는 동기로, 쓰기는 SQS 기반 비동기로 나눴습니다.
- keyword: #AmazonConnect #AICC #ContactLens #SQS #콜센터 #ERP연동

## [[기술 분석] AI 데이터센터 전력 운영의 숨은 위험: 배터리 열 폭주(Thermal Runaway)의 화학적 메커니즘과 4대 전조 인자 분석](https://tech.ktcloud.com/entry/2026-12-ktcloud-data-center-battery-thermal-runaway)
- 회사: KT 클라우드
- 본문 요약: 정전이나 순시 전압 강하가 생기면 비상발전기가 기동할 때까지 UPS 배터리가 전력을 책임집니다. AI·GPU 확산으로 UPS 용량이 커지면서 리튬 배터리 채택이 늘었고, 함께 열 폭주 위험도 커졌습니다. 글은 열 폭주를 SEI 피막 분해(약 90~130°C)와 자가 발열, 분리막 용융과 내부 단락(약 130~180°C), 양극 구조 붕괴와 산소 방출의 3단계로 설명합니다. NMC·LFP·VRLA 배터리별 위험 특성도 비교합니다.
- 주목할 point: 단일 셀의 이상 발열은 랙에서 스트링, 배터리 룸 전체로 도미노처럼 번질 수 있습니다. 그래서 4대 전조 인자를 잡아낼 셀 레벨 모니터링, 오프가스 감지, BMS 인터록, AI 기반 예지보전을 묶어 예방 운영 전략으로 제시합니다.
- keyword: #데이터센터 #배터리열폭주 #UPS #BMS #오프가스감지 #예지보전

## [[사례연구] CI/CD 도구 다섯 개의 접근 권한을 하나의 기준으로](https://tech.ktcloud.com/entry/2026-12-ktcloud-cicd-okta-access-control)
- 회사: KT 클라우드
- 본문 요약: GitHub·Gitea·Harbor·ArgoCD·Vault 다섯 도구의 인증과 권한을 하나의 IdP(Okta)로 묶은 사례입니다. 처음에는 전사 IdP의 변경 권한이 없어서 그룹을 만들 수 없었습니다. 그래서 GitHub 팀을 손으로 채우고, ArgoCD는 GitHub OAuth 팀 정보를 그룹처럼 빌려 쓰는 식으로 우회했습니다. 그 결과 멤버 한 명이 바뀌면 여러 도구의 권한이 연쇄로 바뀌는 수동 관리 부담이 생겼습니다. 이를 Okta 공통 팀 그룹을 기준으로 정리했습니다.
- 주목할 point: 핵심은 "팀 소속"과 "서비스 사용 자격"을 분리해 권한 부여와 회수를 자동화한 설계입니다. 개발 클러스터의 셀프서비스 빌드·배포 권한과 프로덕션 배포(별도 승인 경로)의 경계도 분리해 유지합니다. 처음의 우회가 "그 시점에 동작하게 만든 현실적 선택"이었다는 회고도 함께 담았습니다.
- keyword: #CICD #Okta #RBAC #ArgoCD #Vault #접근제어

## [Microsoft — fabric-cicd: Microsoft Fabric 워크스페이스 코드 우선(Code-First) CI/CD 배포 아키텍처](https://blog.megazone.io/2026/12/09/microsoft-fabric-cicd-microsoft-fabric-%ec%9b%8c%ed%81%ac%ec%8a%a4%ed%8e%98%ec%9d%b4%ec%8a%a4-%ec%bd%94%eb%93%9c-%ec%9a%b0%ec%84%a0code-first-ci-cd-%eb%b0%b0%ed%8f%ac-%ec%95%84%ed%82%a4/)
- 회사: 메가존클라우드
- 본문 요약: Microsoft가 MIT 라이선스로 공개한 Python 라이브러리 fabric-cicd를 분석한 글입니다. Fabric 워크스페이스를 DEV/PPE/PROD로 배포하려면 그동안 REST API 호출, 환경별 GUID·연결 정보 치환, 의존성 순서, 고아 항목 정리를 직접 구현해야 했습니다. fabric-cicd는 FabricWorkspace 객체와 선언적 parameter.yml로 이 과정을 표준화합니다. 동적 변수($items.*, $workspace.*), JSONPath 치환, 의존성 기반 일괄 배포를 지원하고, 30여 종의 Fabric 항목을 다룹니다.
- 주목할 point: 매 배포마다 전체 배포를 하는 것이 기본 원칙입니다. DefaultAzureCredential 폴백이 사라져 token_credential을 반드시 넘겨야 합니다. 도입 전 체크리스트로는 CI 러너의 OIDC/Managed Identity 권한 확인, Private Link 환경의 FQDN 구성, unpublish_all_orphan_items 실행 시 Lakehouse·Warehouse 같은 상태 저장 리소스 보호, error.log 아티팩트 수집과 API retry-after 실측을 제시합니다. 단일 테넌트 제약도 고려해야 합니다.
- keyword: #MicrosoftFabric #fabric-cicd #CICD #Python #GitOps #Azure

## [Microsoft Research 외 — FREEHAND: 에이전트 하네스(Harness)의 지시 규칙을 제거해 벤더 코딩 에이전트를 절반 비용으로 능가하는 아키텍처](https://blog.megazone.io/2026/12/09/microsoft-research-%ec%99%b8-freehand-%ec%97%90%ec%9d%b4%ec%a0%84%ed%8a%b8-%ed%95%98%eb%84%a4%ec%8a%a4harness%ec%9d%98-%ec%a7%80%ec%8b%9c-%ea%b7%9c%ec%b9%99%ec%9d%84-%ec%a0%9c%ea%b1%b0/)
- 회사: 메가존클라우드
- 본문 요약: Microsoft Research와 공동 연구진이 리처드 서튼의 '쓴 교훈'을 에이전트 하네스에 적용한 논문 FREEHAND를 해설합니다. 기존 하네스는 긴 시스템 프롬프트, 수십 개의 도구 스키마, 고정 타임아웃, 임계치 기반 강제 압축을 일괄로 적용합니다. FREEHAND는 이렇게 하네스가 쥐고 있던 전략·실행·메모리 통제를 모델에 돌려줍니다. 남는 것은 약 200단어의 런타임 설명, 모델이 타임아웃을 직접 정하는 단일 bash 인터페이스, 모델이 직접 편집하는 transcript.json, 매 턴 비용·토큰·시간을 보여 주는 1줄 계량기뿐입니다.
- 주목할 point: 5개 도메인 벤치마크와 3개 프론티어 모델군을 조합한 11개 설정 모두에서 각 모델의 퍼스트파티 하네스를 앞서면서 비용은 약 절반이었다는 결과입니다. 다만 사전 설정이 오히려 도움이 되는 저성능 모델에서는 결과가 역전될 수 있고, 단일 bash는 샌드박스 보안 위험이 있습니다. 그래서 컨테이너 격리, 외부 불변 감사 로그, API 비용 상한(서킷 브레이커)을 함께 검증하라고 권합니다.
- keyword: #AI에이전트 #하네스 #코딩에이전트 #FREEHAND #컨텍스트관리 #LLM

## [[가이드] PQC 전환에 따른 웹 최적화 및 0-RTT 보안 설계: HTTP/3·QUIC](https://tech.ktcloud.com/entry/2026-12-ktcloud-pqc-quic-0rtt-security)
- 회사: KT 클라우드
- 본문 요약: Ubuntu 26.04/RHEL 10과 OpenSSL 3.5.0 LTS 환경에서 양자내성암호(PQC)를 도입할 때의 웹 최적화 가이드입니다. 이 OpenSSL 버전에는 하이브리드 키 교환(X25519MLKEM768)이 기본 활성화돼 있고, RHEL에서는 `update-crypto-policies --set DEFAULT:PQ`로 PQC 서브 정책을 강제할 수 있습니다. 문제는 PQC 공개키가 커지면서 TLS 핸드셰이크가 MTU를 넘어 패킷 분열이 생긴다는 점입니다. 가이드는 이를 HTTP/3(QUIC)로 완화하는 Nginx 구성을 설명합니다.
- 주목할 point: 0-RTT는 재전송(replay) 공격에 취약합니다. 그래서 멱등한 요청에만 허용하고, 그 밖의 요청은 HTTP 425(Too Early)로 처리하는 기준을 제시합니다. 에지·CDN 계층의 보안 설계까지 함께 다룹니다.
- keyword: #PQC #양자내성암호 #HTTP3 #QUIC #0RTT #TLS

## [AWS Continuum을 활용한 AI 에이전트 기반 웹 애플리케이션 침투 테스트 시작하기](https://aws.amazon.com/ko/blogs/tech/getting-started-with-aws-continuum-penetration-testing/)
- 회사: AWS
- 본문 요약: 침투 테스트는 일정과 전문 인력이 필요해 보통 정해진 주기에 중요한 앱 위주로만 진행됩니다. AWS Continuum for penetration testing은 전문화된 AI 에이전트가 소스 코드와 문서로 앱의 맥락을 파악한 뒤, 여러 단계로 이어지는 공격 시나리오를 실행해 취약점을 찾고 검증·보고합니다. 글은 콘솔에서 에이전트 스페이스를 만들어 대상 도메인과 자원을 등록하는 단계부터, 전용 웹 앱에서 테스트를 생성·실행하고 조사 결과(finding)를 검토해 보고서를 만드는 단계까지 순서대로 안내합니다.
- 주목할 point: 침투 테스트는 소유권 검증을 마친 도메인에만 실행할 수 있습니다. 최근 추가된 기능으로 비용 추정과 실행 일시 중지·재개가 있으며, 비용은 에이전트가 쓴 태스크 시간(task hour)으로 계산됩니다. 점검 대상이 어디에 있느냐에 따라 VPC 연결을 어떻게 구성하는지도 자세히 다룹니다.
- keyword: #AWSContinuum #침투테스트 #AI에이전트 #보안 #VPC #취약점점검

## [운영 DB야, 인사해. 오늘부터 같이 일할 ClickHouse야.](https://oliveyoung.tech/2026-12-09/clickhouse-olap-offload/)
- 회사: 올리브영
- 본문 요약: 상품 도메인의 주문·배송·정산 집계 쿼리가 운영 DB(Aurora MySQL)에서 서비스 요청과 함께 돌면서 통계 화면이 느렸고, 세일 기간에는 서비스에 영향을 줄까 봐 늘 신경을 써야 했습니다. 이를 해결하려고 OLTP는 Aurora에, 대량 집계·분석(OLAP)은 ClickHouse에 맡기도록 역할을 나누고, ClickPipes로 CDC 파이프라인을 구축해 운영에 적용한 과정입니다.
- 주목할 point: PoC에서는 약 2억 건의 데이터를 인덱스 튜닝 없이 집계했을 때 Aurora(4 vCPU/32GB)는 1회에 약 36초가 걸렸고, ClickHouse Cloud(4 vCPU/16GB)는 동시 요청 10개를 계속 보내도 2초 안에 처리했습니다. 저자는 두 시험의 조건이 달라 수치를 그대로 비교할 수는 없다고 밝힙니다. 첫 이전 대상인 엑셀 다운로드에서는 응답 시간이 줄었고, 대량 조회가 Aurora를 거치지 않아 Aurora CPU가 평상시 수준을 유지했습니다.
- keyword: #ClickHouse #OLAP #CDC #ClickPipes #AuroraMySQL #데이터파이프라인

## [if(kakao)26 기술 발표를 숏츠 자동화로 만들며 배운 AI 편집과 검토의 경계](https://tech.kakao.com/posts/852)
- 회사: 카카오
- 본문 요약: if(kakao)26 기술 세션을 숏츠로 만드는 도구를 개발한 경험담입니다. 음성 인식으로 발언·단어의 시간 정보를, 문자 인식으로 장표 내용을 뽑고, 로컬 언어 모델이 맥락을 따져 후보 구간을 고릅니다. 이후 FFmpeg로 세로 영상을 만들고, 사람이 검토·수정한 뒤 비공개로 업로드합니다. 요청한 클립 수는 반드시 채울 목표가 아니어서, 앞뒤 발표를 안 본 사람도 이해할 수 있는 후보만 만듭니다.
- 주목할 point: 실제로 겪은 사례에서 설계 원칙을 끌어냅니다. Kanana SLM 세션 클립에서는 말끝이 잘렸고, 다른 클립에서는 전사에 빠진 문장 때문에 약 1.6초 동안 자막이 비었습니다. 그래서 최종 MP4만 남기지 않고 원본 경로·선택 구간·자막·화면 구성을 편집 프로젝트로 보존해, 고칠 때 거기서 다시 시작하게 했습니다. 검토할 때는 처음과 마지막 발언을 따로 들었고, 업로드 뒤 실제 저장된 결과까지 확인했습니다. AI는 후보 찾기와 반복 편집을, 사람은 의미 보존과 최종 결과 확인을 맡았습니다.
- keyword: #LLM #영상자동화 #숏츠 #FFmpeg #STT #ifkakao

## [소프트웨이브 2026 참가 후기: monday.com 부스와 AI 세션 이야기](https://tech.osci.kr/softwave2026_monday-com/)
- 회사: 오픈소스컨설팅
- 본문 요약: 12월 2~4일 코엑스에서 열린 'AI x 소프트웨이브 2026'에서 오픈소스컨설팅이 monday.com 골드 파트너로 부스를 운영한 후기입니다. 부스에서는 sidekick·agents·vibe·workflows·notetaker 다섯 가지 AI 기능을 소개했고, 먼데이닷컴 한국 비즈니스 총괄의 'AI Work Platform' 세션도 정리했습니다. 현장 설문(유효 응답 20건)에서는 '부서 간 진행 상황 공유'와 '반복 업무 수작업'이 각각 40%로 가장 큰 고민이었습니다.
- 주목할 point: 세션의 메시지는 "AI의 성과는 도입이 아니라 AI와 어떻게 일하느냐에서 결정된다"입니다. AI를 기술 프로젝트가 아닌 성과 관리 대상으로 보고, "AI가 주간 보고서를 작성한다"처럼 역할을 정한 뒤 작성 소요 시간·재작업률 같은 지표를 붙이라고 제안합니다. 업무 데이터를 한 플랫폼에 모으고, 단계마다 사람이 승인하는 human-in-the-loop 거버넌스로 에이전트를 연결하는 방식도 함께 소개합니다.
- keyword: #컨퍼런스 #AI에이전트 #monday.com #업무자동화 #거버넌스 #소프트웨이브
