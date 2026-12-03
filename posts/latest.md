<!-- 이 파일은 posts/2026-12-03.md의 사본입니다. 자동 생성됨. -->
# 2026-12-03 기술 블로그 모음

## [JuiceFS P2P 워밍업 - GPU 노드들이 캐시를 서로 나눠 채우게 하기](https://d2.naver.com/helloworld/9583491)
- 회사: 네이버 D2
- 본문 요약: 여러 GPU 노드가 같은 데이터셋을 동시에 JuiceFS 캐시 워밍업할 때 생기는 세 가지 문제(오브젝트 스토리지 중복 다운로드, 노드마다 반복되는 메타데이터 스캔에 따른 O(N×M) 부하, 워밍업 Job·init 컨테이너를 직접 짜야 하는 사용성)를 풀기 위해 노드끼리 캐시를 나눠 채우는 `juicefs p2p-warmup`을 만든 과정입니다. 블록 키가 오브젝트 키이자 캐시 경로이고 블록이 불변이라는 점을 이용해, 로컬 캐시 → 피어 → 오브젝트 스토리지 순으로 블록을 가져오고 받은 블록은 즉시 피어에 공개합니다. p2pcp·Dragonfly 같은 기존 P2P 도구는 캐시 이중화나 메타데이터 부하를 해결하지 못해 JuiceFS 캐시 레이어 안에 전용 도구를 넣었습니다.
- 주목할 point: 피어마다 hash(내 주소 + 블록 키)로 큐를 정렬하는 랑데부 해싱을 채택해 고아 블록 없이 요청을 분산하고, 재시작해도 같은 순서로 이어받을 수 있게 했습니다. 피어당 1,000Mbps 제한 환경에서 10개 노드·100GiB 콜드 스타트 워밍업이 17분에서 3분 33초로(4.7배) 줄고 오브젝트 스토리지 읽기는 85% 감소했습니다. 사내 CSI 드라이버는 PVC 레이블만으로 headless Service와 워밍업 사이드카를 주입하고, 워밍업이 끝나야 startup probe를 통과시켜 마운트가 항상 채워진 캐시를 쓰게 합니다. 체크섬 검증·피어 간 인증/암호화가 없다는 한계도 명시했으며, 엔진은 업스트림 PR #7003으로 제안된 상태입니다.
- keyword: #JuiceFS #P2P #캐시워밍업 #Kubernetes #CSI #랑데부해싱 #GPU

## [배포 중 503에서 시작한 Istio xDS 전파 지연 개선기](https://medium.com/daangn/%EB%B0%B0%ED%8F%AC-%EC%A4%91-503%EC%97%90%EC%84%9C-%EC%8B%9C%EC%9E%91%ED%95%9C-istio-xds-%EC%A0%84%ED%8C%8C-%EC%A7%80%EC%97%B0-%EA%B0%9C%EC%84%A0%EA%B8%B0-b134d4a80b01)
- 회사: 당근마켓
- 본문 요약: API 배포와 Karpenter 노드 축출 중 일부 요청이 503(Envoy UF·URX)으로 실패한 원인을 추적한 글입니다. 종료 파드의 앱은 약 6~7초 만에 내려가는데 istiod의 프록시별 설정 전송 시간(pilot_proxy_convergence_time) p99는 약 9~10초여서, 호출 측 Envoy가 이미 내려간 파드 주소를 들고 있을 수 있었습니다. 원인은 EDS 증분 갱신이 full push와 같은 큐에서 대기하는 구조에서, 사내 사이드카 컨트롤러가 5분마다 순서만 바뀐 동일 egress.hosts를 다시 저장해 불필요한 full push를 일으킨 것과 메트릭 수집용 Headless Service 변경이었습니다. (원문 페이지는 403으로 차단되어 당근 공식 Medium RSS 본문을 바탕으로 작성)
- 주목할 point: Go map 순회 순서가 비결정적이라 호스트 배열 순서가 매번 달라졌고, istiod는 Sidecar spec 비교 시 배열 순서까지 보기 때문에 변경으로 인식했습니다. 중복 제거·순서 무시를 적용해 실제 변경이 없으면 저장하지 않도록 하자 Sidecar 기반 full push가 istiod 한 대당 시간당 약 3,000건에서 20건으로 줄었습니다. pilot_push_triggers는 프록시별 작업 단위로 집계돼 변경 횟수를 부풀린다는 점, 그래서 pilot_k8s_cfg_events/reg_events와 변경 묶음당 전송 횟수(알파 평균 19회 vs 운영 157회)로 비교한 분석 방식도 참고할 만합니다.
- keyword: #Istio #xDS #Envoy #Kubernetes #서비스메시 #SRE

## [From Deployment-Time 503s to Faster Istio xDS Updates](https://medium.com/daangn/from-deployment-time-503s-to-faster-istio-xds-updates-6270d4afe060)
- 회사: 당근마켓
- 본문 요약: 같은 날 올라온 "배포 중 503에서 시작한 Istio xDS 전파 지연 개선기"의 영문판입니다. 롤아웃·노드 드레인 중 종료된 Pod 주소가 호출 측 Envoy 엔드포인트 목록에 남아 503이 발생할 수 있었던 상황을, 앱 종료 시점과 istiod 전송 지연 비교, full push와 EDS가 공유하는 푸시 큐, 지표·코드 기반 작업량 추적으로 분석합니다. (원문 페이지는 403으로 차단되어 당근 공식 Medium RSS 본문을 바탕으로 작성)
- 주목할 point: 불필요한 Sidecar 재저장과 Kubernetes Service 변경이 만든 istiod 푸시 백로그를 줄이는 해법과 pilot_proxy_convergence_time의 관측 한계(수신 Envoy·대상 IP 식별 불가) 등 핵심 내용은 한국어판과 같습니다.
- keyword: #Istio #xDS #Envoy #Kubernetes #ServiceMesh

## [항체 후보 설계, 6개월에서 6주로 – AWS re:Invent 2026 현장 리뷰](https://tech.cloud.nongshim.co.kr/blog/aws/4653/)
- 회사: 농심데이터시스템
- 본문 요약: re:Invent 2026 첫날 세션 「How Bayer designed 50K proteins on Amazon Bio Discovery」(IND391) 리뷰입니다. 모델 과다, 후보 과잉, CRO와의 단절된 주고받음, 재학습 체계 부재라는 AI 신약 개발의 네 가지 고충과, Amazon Bio Discovery가 모델 카탈로그·에이전트·CRO 연동·실험 결과 기반 미세조정을 한 화면에 묶은 설계–테스트 루프를 소개합니다. 바이엘은 생성 모델 5개로 XPR1 항체 후보 약 5만 개를 만들고 점수화·선별해 표적 선정부터 순위 후보 3천 개까지 6주 만에 좁혔습니다(동물 면역 기반 앞단은 약 6개월).
- 주목할 point: 실험실 검증은 여전히 필수이며, 도입의 핵심은 모델이 아니라 ELN·LIMS 등 기존 연구 데이터 연동, 외부 실험 기관과의 결과 전달·출처 추적, 실험 단위(EU) 과금에 따른 권한·예산 상한 같은 비용 통제라는 점을 영업 관점 점검 항목으로 정리했습니다.
- keyword: #AWS #reInvent2026 #AmazonBioDiscovery #신약개발 #생성AI #바이오

## [[기술 분석] AI 데이터센터가 발전기를 멈추게 할 수 있는 이유: GPU 시대의 비상발전기 설계 기준 변화](https://tech.ktcloud.com/entry/2026-12-ktcloud-ai-data-center-generator-transient-response)
- 회사: KT 클라우드
- 본문 요약: GPU 클러스터가 수 밀리초 안에 수백 kW~수 MW의 스텝 부하를 만들면서, 정전 후 발전기 운전 구간에서 회전수 저하에 따른 Frequency Dip, AVR 응답 지연에 따른 Voltage Dip, UPS 바이패스 절체, 가버너 과보상, 보호계전기 동작으로 이어지는 연쇄 트립 위험을 분석합니다. 랙당 5~15kW였던 CPU 중심 부하와 달리 50~150kW 고밀도 AI 부하는 예측성이 낮아, 정격 용량에 2배 버퍼를 두어도 과도응답 성능이 부족하면 계통이 무너질 수 있다고 설명합니다.
- 주목할 point: 대응책으로 UPS 배터리가 급증 부하를 일시 분담하는 에너지 버퍼링·램프 레이트 제어, UPS의 Grid Forming(의사 동기기) 제어로 과도 상태 기준점 유지, AI 워크로드를 모사한 스텝 로드 임팩트 시험의 시운전·정기 검증 반영을 제시합니다. "몇 MW를 공급하느냐"보다 "밀리초 단위 부하 충격을 얼마나 수용하느냐"로 설계 기준이 바뀐다는 메시지입니다.
- keyword: #AI데이터센터 #비상발전기 #UPS #GPU #전력계통 #과도응답

## [[기술 분석] SGLang RadixAttention의 캐시 효과 측정과 vLLM 성능 비교](https://tech.ktcloud.com/entry/2026-12-ktcloud-sglang-radixattention-vllm-benchmark)
- 회사: KT 클라우드
- 본문 요약: H200 한 장에 Gemma 4 31B-it를 SGLang 0.5.13으로 띄워 radix tree 기반 KV Cache 재사용인 RadixAttention을 켰을 때와 껐을 때를 같은 조건에서 비교하고, 같은 워크로드를 vLLM prefix caching과도 비교했습니다. 설치 과정, Gemma 4의 hybrid SWA 구조용 SWAKVPool·SWARadixCache, 서버 로그의 cached-token으로 캐시 재사용을 확인하는 방법까지 다룹니다.
- 주목할 point: 공유 prefix 벤치마크에서 RadixAttention 활성화 시 전체 수행 시간 2.58배, TTFT 2.25배, 평균 E2E 지연 2.03배 개선됐고 효과는 decode보다 prefill에 집중됐습니다. 다만 같은 조건에서 vLLM prefix caching이 처리량·TTFT 모두 더 좋았으며, 단일 모델·단일 GPU·인위적 prefix 시나리오이고 엔진별 튜닝 조건이 통일되지 않았다는 한계를 명시합니다.
- keyword: #SGLang #RadixAttention #vLLM #KVCache #LLM서빙 #H200

## [[인사이트] AI 인프라 5계층 전략 분석](https://tech.ktcloud.com/entry/2026-12-ktcloud-ai-infrastructure-five-layer-strategy)
- 회사: KT 클라우드
- 본문 요약: 젠슨 황의 'AI 5단 케이크'(Energy·Chips·Infrastructure·Models·Applications) 프레임으로 AI를 모델이 아닌 풀스택 인프라 산업으로 해석합니다. 아래 계층의 전력·연산·연결 제약이 위 계층의 성능·비용·확장성을 직접 제한한다는 관점에서, 전력·냉각·랙 밀도, GPU·HBM·인터커넥트, GPU 클러스터·네트워크·스토리지를 하나의 데이터 흐름으로 보는 인프라 설계를 설명합니다.
- 주목할 point: CSP의 경쟁력은 GPU 보유량이 아니라 데이터 연결성, 추론 비용, 응답 지연, GPU 활용 효율을 함께 다루는 풀스택 실행 환경 설계에 있다고 정리하고, AI 도입 시 모델 성능 외에 데이터 배치·추론 비용·지연시간·업무 애플리케이션 연계를 검토하라고 제안합니다.
- keyword: #AI인프라 #AI5단케이크 #AI데이터센터 #CSP #GPU #풀스택

## [Atlassian 라이선스 관리 자동화: 회수에서 부여까지 더 유연해진 Flexible User License](https://tech.osci.kr/flexible-user-license-grant-rules-update/)
- 회사: 오픈소스컨설팅
- 본문 요약: Jira·Confluence 라이선스 관리 앱 Flexible User License 업데이트 소개입니다. 기존 회수 규칙에 더해 라이선스 부여(Add License) 규칙을 추가해 입사부터 비활성 정리까지 생애주기를 한 화면에서 자동화하고, 규칙 생성을 범위 정의 → 작업 설정 → 조건 설정 → 주기 설정의 4단계로 줄였으며 템플릿 4종으로 최소 입력만 받습니다. 특정 사용자 지정일 1회 회수(계약 종료·퇴사), 도메인별 접속자·활성 사용자 비교도 지원합니다.
- 주목할 point: '현재 라이선스 사용자 수 유지' 조건으로 라이선스 티어 초과를 막고, 규칙 실행 전 회수 대상 미리보기, Slack·Teams 웹훅 알림, 화면 내 API 키·토큰 설정 가이드를 제공합니다. 기존 규칙과 API 설정은 그대로 유지돼 업데이트 후 바로 쓸 수 있습니다.
- keyword: #Atlassian #Jira #Confluence #라이선스관리 #자동화

## [프롬프트에 규칙을 추가하기 전에 확인해야 할 것들](https://blog.cslee.co.kr/things-to-check-before-adding-rules-to-prompts/)
- 회사: CSLEE
- 본문 요약: 노코드 분석 플랫폼 빅재미의 블록 배치 AI 에이전트를 개발하며, 재질문을 줄이려고 "결측치를 지정값으로 채우는 경우 사용자가 요청한 값을 넣으라"는 규칙 한 줄을 추가했더니 타이타닉 Cabin 열 처리 성공률이 8/8에서 1/8로 떨어진 경험에서 출발합니다. 조건 없는 규칙이 해당 선택지 자체를 부각해 무관한 상황에도 적용되고, 오류만 지적하는 거절 문구가 임의 값 생성이나 부분 계획 반환을 유도한 원인을 측정으로 확인했습니다.
- 주목할 point: 원칙으로 ① 적용 조건뿐 아니라 미적용 조건과 대안을 함께 쓰기, ② 거절·보완 문구에 다음 행동을 명시, ③ 근거 불명의 판단 지침은 줄이고 측정으로 확인된 문제만 규칙화를 제시합니다. 판단 지침을 지우면서 블록 간 입출력·연결 같은 사실 정보까지 지우면 연결 규칙 위반이 늘어난다는 반대 사례와, 규칙 변경 때마다 무관한 기존 사례까지 회귀 측정하라는 검증 방식이 핵심이며, 근거 없는 지침 제거로 입력 토큰이 9,220개에서 1,559개로 줄었습니다.
- keyword: #LLM #프롬프트엔지니어링 #AI에이전트 #회귀테스트 #하네스

## [AI 에이전트의 간접 프롬프트 인젝션 대응과 도구 실행 통제](https://blog.cslee.co.kr/agent-prompt-injection-defense/)
- 회사: CSLEE
- 본문 요약: 이메일·웹페이지·문서에 심긴 지시를 에이전트가 사용자 요청으로 오인하는 간접 프롬프트 인젝션의 공격 경로(GrafanaGhost, HTTP 헤더 인젝션, 이중 표적 피싱 등)와 방어 계층(구분 표시 Spotlighting, 인젝션 탐지기, 최소 권한, 실행 전 검증 Tool Firewall)을 정리하고, Ollama 기반 로컬 LLM 3종·정상 메일 30개·악성 메일 32개로 총 3,780회 모의 실행해 방어 조건별로 비교했습니다. 제한된 모델과 합성 이메일을 쓴 탐색적 검증임을 명시합니다.
- 주목할 point: 공격 성공률(ASR), 공격 시도율, 정상 업무 완료율(BU)을 분리해 측정한 점이 특징입니다. 전송 도구 제거와 허용 수신자·인자 기반 실행 전 검증에서는 실제 공격 실행이 0%였지만 모델의 공격 시도 자체는 남아, 모델 판단과 실제 도구 실행 통제를 분리해야 함을 보여줍니다. 키워드 필터의 정상 메일 차단, 전송 도구 제거로 인한 정상 전송 불가 같은 업무 효용 비용도 함께 확인했습니다.
- keyword: #AI에이전트 #프롬프트인젝션 #LLM보안 #최소권한 #ToolFirewall

## [[데이터센터 입문 시리즈] 데이터센터 인허가_입지 검토부터 사용 승인까지](https://library.gabia.com/contents/infrahosting/16212/)
- 회사: 가비아
- 본문 요약: 데이터센터를 짓기 위한 인허가 다섯 단계(입지 검토 → 전력 공급 검토 → 환경영향 검토 → 건축허가 → 사용승인)와 각 단계가 필요한 이유를 설명합니다. 데이터센터는 건물 용도상 방송통신시설이라 용도지역상 건축 가능 여부와 부지 사용 권리부터 확인해야 하고, 전력·환경 평가 결과가 나와야 건축허가를 신청할 수 있으며, 건축허가는 23가지 허가·신고를 일괄 처리합니다.
- 주목할 point: 지정 지역에서 1만kW 이상 사용 시 전력계통영향평가 대상이 되고 평가서는 건축허가 신청 최소 3개월 전에 내야 합니다. 평가 보완 요청에 따른 계획 재제출, 관련 기관 한 곳의 검토 지연, 허가 후 2년 내 착공 의무, 증설 시 평가 대상 편입 가능성 등 일정 리스크와 완공 후 운영 역량 준비를 짚었습니다.
- keyword: #데이터센터 #인허가 #전력계통영향평가 #환경영향평가 #인프라

## [[SNR308] A leader’s guide to how Amazon built its data foundation for agents](https://blog.bespinglobal.com/post/snr308-amazon-data-foundation-for-ai-agents/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 세션 리뷰로, Amazon Retail이 AI 에이전트용 데이터 기반을 Identity, Data Discovery, Governance, Context, Compute 5대 요소로 구성한 사례를 정리합니다. 모델과 지시 파일만으로 만든 에이전트의 오답, 분산된 보안 처리, 애플리케이션 난립, 데이터 위치·의미·권한 부재 문제를 사용자 신원을 토큰으로 전달하고 카탈로그·맥락을 검색해 권한이 적용된 쿼리를 반복 실행하는 폐쇄 루프로 풀었습니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: Zero-ETL 운영 데이터 복제, Glue Catalog Federation, Lake Formation 권한 집행, IAM Identity Center 신원 전파로 사용자별 행·열 권한을 적용합니다. 큐레이션 맥락 적용 후 실제 질문 정확도가 70%→90%로 올랐고, 토큰보다 약 6배 큰 분석 컴퓨팅 비용은 별도 예산·쿼리 계량으로 관리하며 답변당 비용·정확도·쿼리 이력을 데이터 공백 탐지 지표로 씁니다.
- keyword: #AI에이전트 #데이터거버넌스 #LakeFormation #ZeroETL #reInvent2026

## [[SNR304] A leader’s guide to how AI is changing Amazon’s ways of working](https://blog.bespinglobal.com/post/snr304-amazon-ai-ways-of-working/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 세션 리뷰로, Amazon의 생성형·에이전트 AI 조직 전환 사례와 AI Enhanced·AI Native·AI Frontier의 3단계 AI 상태 모델, 개인·팀·시스템 3개 조직 계층을 정리합니다. AI가 1차 작업을 맡고 사람은 문제 정의·검증·의사결정을 담당하는 역할 재배치와 초소형 목적 중심 Builder 팀 구성을 다룹니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 기존 직무 분류·연간 계획·평가 체계가 변화의 제약이 된다고 보고, 고객 중심·리더십 원칙은 유지하되 가역적인 2-Way Door 실험을 빠르게 반복하라고 제안합니다. Ring의 Builder 직무 통합 사례와 함께, 코드 생성량 증가 뒤 보안·컴플라이언스 검토와 대량 산출물 리뷰 역량이 새 병목이 된다는 점, 사전 베이스라인으로 실험의 지속·확장·중단을 판단하라는 점을 강조합니다.
- keyword: #AI에이전트 #조직설계 #생성형AI #AI전환 #reInvent2026

## [[SNR305] A leader’s guide to escaping proof-of-concept purgatory](https://blog.bespinglobal.com/post/snr305-escaping-ai-poc-purgatory/)
- 회사: 베스핀글로벌
- 본문 요약: AWS re:Invent 2026 세션 리뷰로, AI 파일럿은 많지만 목표·데이터 연결·소유권 부재로 Production 전환이 막히는 'PoC의 늪'을 목표, 팀, 가드레일, 데이터, 스프린트 관점에서 분석합니다. 매출·비용·시간 절감에 연결된 목표와 성공률·정확도·성능·비용 스코어카드를 먼저 정의하고, 현업·도메인·데이터·기술 인력이 결과를 공동 소유하는 Cross-functional 팀을 구성하라고 제안합니다. (원문 접근이 차단되어 velopers.kr 요약을 바탕으로 작성)
- 주목할 point: 데이터·API 권한, 도구·저장 범위, Rate Limit, 지출 한도 가드레일을 사전에 두고, 중앙 플랫폼이 모델·프레임워크·거버넌스·로깅을 제공해 현업팀은 비즈니스 로직에 집중하게 합니다. 저위험 업무 → Shadow 모드 → 사람 승인 → 예외 중심 자동화 순으로 신뢰를 넓히고, 주 단위 스프린트와 45일 내 가치 검증, 상시 Evals와 Closed-loop Learning으로 모델 교체 시 회귀를 관리합니다.
- keyword: #AI도입 #PoC #Evals #거버넌스 #reInvent2026
