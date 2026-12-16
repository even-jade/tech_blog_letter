<!-- 이 파일은 posts/2026-12-16.md의 사본입니다. 자동 생성됨. -->
# 2026-12-16 기술 블로그 모음

## [더 빠르고 안전하게: 토스증권 셀프서비스 ML 플랫폼 구축기](https://toss.tech/article/securities-ml-platform)
- 회사: 토스(토스증권)
- 본문 요약: 노트북 생성과 모델 배포가 모두 소수의 플랫폼 담당 엔지니어를 거치던 토스증권이 Kubeflow·KServe 기반 사내 ML 플랫폼 MLHub를 만들어, 데이터 사이언티스트와 서비스 담당자가 직접 노트북을 띄우고 모델을 서빙하도록 바꾼 과정을 다룹니다. 권한을 넘기면서 생긴 설정 실수, 소유자를 알 수 없는 서빙, 유휴 GPU 문제를 기본값·사전 검증, 소유자 추적, 조건부 회수라는 세 가지 안전장치로 대응했습니다.
- 주목할 point: 사용자가 직접 수행한 라이브 서빙 배포·수정·재시작은 2025년 9~12월 월평균 3건에서 2026년 10월 94건으로 늘어 플랫폼팀(45건)보다 많아졌고, 개발 인원은 두 명이었습니다. 노트북 GPU 회수 판정 기간을 7일에서 24시간으로 줄이고 GPU가 부족할 때만 회수하며, 서빙은 일괄 회수 대신 저사용 알림과 KServe 신버전의 '완전 정지' 기능만 백포트해 적용했습니다. CPU 서빙 약 60개 rightsizing으로 CPU 735코어·메모리 540GiB를 확보했습니다.
- keyword: #MLOps #Kubeflow #KServe #GPU #셀프서비스 #토스증권

## [은행 망 안에서 WebRTC로 영상 인증 시스템 만들기](https://toss.tech/article/webrtc-video-verification)
- 회사: 토스(토스뱅크)
- 본문 요약: 토스뱅크가 상담원의 비대면 본인확인용 영상 인증 시스템(헬프밋)을 직접 만든 경험을 공유합니다. 외부·서비스·내부로 나뉜 은행 망과 VDI 환경에서 고객 영상을 한 방향으로 받아 녹화해야 했기 때문에, P2P 대신 SFU 미디어 서버를 두고 내부의 상담원 화면·녹화기는 TURN over TLS 중계를 거치게 했습니다. 방·녹화·본인확인 상태는 미디어 서버가 아닌 자체 영상 인증 서버 DB에 중앙화했습니다.
- 주목할 point: 녹화는 본인확인 증적이므로 녹화가 안 되면 영상 인증을 이어가지 않는 정책을 먼저 정하고, 녹화 시작 이벤트 지연·녹화기 이탈·녹화기 정지 세 시점에서 실패를 감지합니다. 방 전체 대신 고객 영상 트랙 하나만 녹화하고, 데이터센터별 녹화기 옆에 업로더를 둬 자기 디스크의 파일만 올리게 했습니다. 현재 평일 하루 220~260건을 처리합니다.
- keyword: #WebRTC #SFU #TURN #영상인증 #녹화 #토스뱅크

## [Tencent Cloud 2026년 하반기 신규 제품 DataBuddy 소개 및 테스트](https://blog.megazone.io/2026/12/16/tencent-cloud-data-buddy/)
- 회사: 메가존클라우드
- 본문 요약: Tencent Cloud 국제판에 공개된 데이터 플랫폼 DataBuddy를 트라이얼 계정(기본 모델 Kimi-K3)으로 직접 써 본 글입니다. 합성 더미 데이터를 올리고 자연어로 질문해 분석 Agent의 답을 pandas로 만든 정답지와 비교했으며, 장르별 비율·월별 GMV·지역별 하락 기여도·리뷰 통계 등 핵심 수치가 정답지와 일치했습니다.
- 주목할 point: 일부러 심어 둔 이상치 3개를 모두 찾아 원인까지 짚었고, 정의가 모호한 컬럼은 추측하지 않고 먼저 되물었습니다. 마이그레이션 관점에서는 47종 이상 소스 연동, 기존 DAG를 그대로 돌리는 관리형 Airflow, Iceberg 호환 레이크하우스, 전체 이전·연합 분석·직접 분석의 세 가지 단계적 도입 방식을 정리했습니다(마이그레이션 자체는 테스트하지 않음).
- keyword: #TencentCloud #DataBuddy #데이터분석Agent #Airflow #마이그레이션 #LLM

## [[Microsoft Tech Community] — 단일 모델 종속성을 깨는 멀티 프로바이더 거버넌스: Mistral Large 4 및 Grok의 Microsoft Copilot 통합 분석](https://blog.megazone.io/2026/12/16/microsoft-tech-community-%eb%8b%a8%ec%9d%bc-%eb%aa%a8%eb%8d%b8-%ec%a2%85%ec%86%8d%ec%84%b1%ec%9d%84-%ea%b9%a8%eb%8a%94-%eb%a9%80%ed%8b%b0-%ed%94%84%eb%a1%9c%eb%b0%94%ec%9d%b4%eb%8d%94/)
- 회사: 메가존클라우드
- 본문 요약: Microsoft Copilot이 Mistral Large 4와 Grok 모델을 공식 편입한 업데이트를 멀티 프로바이더 거버넌스 관점에서 분석했습니다. 사용자는 Copilot Chat·Cowork·Word·Excel·PowerPoint·Copilot Studio 안에서 작업에 맞는 모델을 바꿔 쓰고, IT 관리자는 Microsoft 365 관리 센터에서 사용자별 접근 권한과 Copilot Credits 기반 사용량 과금을 중앙 통제합니다.
- 주목할 point: Mistral Large 4는 독립 처리자로 제공돼 Mistral 약관이 적용되고 EU/EFTA 고객 데이터는 역내에서 처리되는 반면, Grok은 Microsoft 하위 처리자로 M365 앱 전반에 통합됩니다. 글은 이를 API 게이트웨이 뒤 이기종 백엔드처럼 보고, 처리자 경계·접근 제어·종량제 비용을 검토한 단계적 도입을 권합니다.
- keyword: #MicrosoftCopilot #MistralLarge4 #Grok #멀티모델 #AI거버넌스 #데이터주권

## [[트렌드 리포트] 클라우드 운영, 우리는 얼마나 잘 보고 있을까?](https://tech.ktcloud.com/entry/2026-12-ktcloud-trendreport)
- 회사: KT 클라우드
- 본문 요약: 12월 2일 웨비나 참석자 설문으로 클라우드 운영 현장의 과제를 정리했습니다. 가장 큰 어려움은 '장애 원인 파악 및 신속한 대응'(63.4%)이었고, 운영 상태는 장애·알람 등 이벤트 발생 시 확인한다는 응답(40.9%)이 상시 모니터링(23.8%)보다 많았습니다.
- 주목할 point: 분석의 어려움으로 '지표·로그 연계 분석'(43.9%)과 '정보가 여러 도구에 분산'(43.3%)이 비슷하게 높아, 데이터 양보다 통합해 보는 환경이 중요하다는 결론입니다. 제공사에 기대하는 역량은 이중화·복구 체계(51.2%), 이상 징후 상시 감지(47.6%) 순이었으며, 통합 대시보드와 Observability 기반 모니터링·자동화를 소개합니다.
- keyword: #클라우드운영 #Observability #모니터링 #장애대응 #설문조사

## [[기술 소개] Headlamp 플러그인 생태계: Kubernetes 대시보드의 변화](https://tech.ktcloud.com/entry/2026-12-ktcloud-headlamp-kubernetes-dashboard-plugins)
- 회사: KT 클라우드
- 본문 요약: Kubernetes Dashboard가 사실상 유지보수 종료 수순을 밟으면서 대안으로 주목받는 SIG UI의 Headlamp를 소개합니다. 인클러스터 서비스와 데스크톱 앱 방식을 모두 지원하고, 프론트엔드 코어에 플러그인을 런타임으로 로드해 포크 없이 CRD 뷰를 사이드바·전용 페이지·상세 화면에 얹을 수 있습니다. Helm 설치와 ServiceAccount 토큰(기본 1시간 유효) 기반 접속 흐름도 실습합니다.
- 주목할 point: 인증(ServiceAccount 토큰·OIDC·kubeconfig), RBAC, 멀티클러스터 API 어그리게이션은 백엔드 headlamp-server가 전담하고, 브라우저와는 WebSocket 하나로 멀티플렉싱해 동시 연결 제한을 우회합니다. Karpenter·Volcano·Kubeflow 등 CRD 기반 프로젝트가 잇따라 Headlamp 플러그인을 내며 공통 관제 화면으로 수렴하는 흐름을 짚었습니다.
- keyword: #Headlamp #Kubernetes #KubernetesDashboard #CRD #플러그인 #RBAC

## [랜섬웨어 시뮬레이션에서 복구까지, AWS Backup 데이터 보호 실습 – AWS re:Invent 2026 현장 리뷰](https://tech.cloud.nongshim.co.kr/blog/aws/4726/)
- 회사: 농심데이터시스템
- 본문 요약: AWS re:Invent 2026 STG339-R 워크숍(Level 300, 약 3시간 핸즈온) 참석 후기로, 금융사를 본뜬 환경에서 태그 하나로 EC2·EFS·S3를 자동 선택하는 3계층(Gold Tier) Backup Plan을 설계하고 Vault Lock과 Cross-Region Copy를 더한 뒤 랜섬웨어·데이터 손실을 시뮬레이션해 복구까지 진행했습니다.
- 주목할 point: 실측 복구 시간은 EFS 1분 33초, S3 4분 16초였고, 복구 후 대시보드에서 S3 파일 8건이 모두 확인됐습니다. "복구 가능성은 백업 설정이 아니라 실측 복구로만 증명된다"는 점을 핵심 시사점으로 정리했습니다.
- keyword: #AWSBackup #랜섬웨어 #VaultLock #CrossRegionCopy #RTO #reInvent2026

## [Arm과 함께 Model Hardware Standard 확장](https://www.anthropic.com/news/model-hardware-standard-arm)
- 회사: Anthropic
- 본문 요약: Anthropic과 HHMI Janelia가 Arm과 함께 AI 에이전트가 물리 장비를 안전하게 조작하도록 하는 사양 MHS(Model Hardware Standard, 연구 프리뷰)의 적용 범위를 센서부터 로봇까지 넓힌 소식입니다. 에이전트는 하나의 인터페이스로 여러 장비를 제어하고, 장비별 안전 한도가 적용됩니다.
- 주목할 point: Arm은 네트워크 기능으로 단일 장비에서 대규모 장비군까지 확장하고 온도 센서 칩 같은 저전력 장치에서도 MHS가 동작하게 했습니다. Infineon·NXP(칩), Universal Robots(협동 로봇), AWS Strands Agents, Oracle 등이 통합을 진행 중이며, 표준의 오픈소스화를 준비하고 있습니다.
- keyword: #ModelHardwareStandard #AI에이전트 #Arm #로보틱스 #하드웨어 #오픈소스
