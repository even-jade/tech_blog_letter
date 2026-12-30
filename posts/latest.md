<!-- 이 파일은 posts/2026-12-30.md의 사본입니다. 자동 생성됨. -->
# 2026-12-30 기술 블로그 모음

## [잘 돌고 있다면서요? 당근의 MySQL CDC 재구축기](https://medium.com/daangn/%EC%9E%98-%EB%8F%8C%EA%B3%A0-%EC%9E%88%EB%8B%A4%EB%A9%B4%EC%84%9C%EC%9A%94-%EB%8B%B9%EA%B7%BC%EC%9D%98-mysql-cdc-%EC%9E%AC%EA%B5%AC%EC%B6%95%EA%B8%B0-e16cd7abe752)
- 회사: 당근마켓
- 본문 요약: (원문(medium.com) 접속이 차단되어 velopers.kr 요약을 기반으로 작성) 장애 없이 "잘 돌던" MySQL CDC 파이프라인을 Flink 기반으로 재구축하며 스키마 변경, 상태 관리, NULL 처리 등에서 생기던 정합성 문제를 해결한 과정을 소개합니다. BigQuery 실시간 view와 멱등 머지(merge)를 도입해 비용과 운영 복잡도를 낮췄습니다.
- 주목할 point: 장애 알림이 없다고 데이터가 맞는 것은 아니라는 문제의식에서 출발한 재구축기입니다. 원문을 직접 확인하지 못해 세부 수치와 구현은 원문에서 확인이 필요합니다.
- keyword: #MySQL #CDC #ApacheFlink #BigQuery #데이터정합성

## [“But the Job Is Running Fine”: Rebuilding MySQL CDC at Karrot](https://medium.com/daangn/but-the-job-is-running-fine-rebuilding-mysql-cdc-at-karrot-9f75b8105a8c)
- 회사: 당근마켓
- 본문 요약: (원문(medium.com) 접속이 차단되어 velopers.kr 요약을 기반으로 작성) 위 MySQL CDC 재구축기의 영문판입니다. 무장애 상태였지만 데이터 불일치가 있던 기존 파이프라인을 Flink 기반 MySQL CDC로 다시 만들고, BigQuery 뷰와 멱등 병합으로 실시간성, PII 통제, 비용 최적화를 함께 달성했습니다.
- 주목할 point: 개인정보(PII) 통제를 CDC 파이프라인 설계 요구사항에 포함했다는 점이 국문판 요약과 함께 강조됩니다. 원문 확인 불가.
- keyword: #CDC #ApacheFlink #BigQuery #PII #Karrot

## [백엔드 개발자로 일하다가 AI 커넥터 팀까지 맡게 된 이야기](https://medium.com/miridih/%EB%B0%B1%EC%97%94%EB%93%9C-%EA%B0%9C%EB%B0%9C%EC%9E%90%EB%A1%9C-%EC%9D%BC%ED%95%98%EB%8B%A4%EA%B0%80-ai-%EC%BB%A4%EB%84%A5%ED%84%B0-%ED%8C%80%EA%B9%8C%EC%A7%80-%EB%A7%A1%EA%B2%8C-%EB%90%9C-%EC%9D%B4%EC%95%BC%EA%B8%B0-828ce7f26d87)
- 회사: 미리디
- 본문 요약: (원문(medium.com) 접속이 차단되어 velopers.kr 요약을 기반으로 작성) ChatGPT·Claude 안에서 미리캔버스 디자인을 생성·편집하는 AI 커넥터 팀의 운영 방식을 소개합니다. 사용자 원문 보존과 템플릿 품질 유지를 위해 LLM이 맡을 부분과 디자인 엔진이 맡을 부분의 역할을 분리했습니다.
- 주목할 point: 백엔드 개발자가 AI 커넥터 팀 리드로 역할을 넓히며 겪은 조직·설계 이야기입니다. 원문 확인 불가.
- keyword: #AI커넥터 #LLM #ChatGPT #Claude #MCP

## [AI가 원티드에 정문으로 들어오게 하기](https://medium.com/wantedjobs/ai%EA%B0%80-%EC%9B%90%ED%8B%B0%EB%93%9C%EC%97%90-%EC%A0%95%EB%AC%B8%EC%9C%BC%EB%A1%9C-%EB%93%A4%EC%96%B4%EC%98%A4%EA%B2%8C-%ED%95%98%EA%B8%B0-ffde692a72df)
- 회사: 원티드
- 본문 요약: (원문(medium.com) 접속이 차단되어 velopers.kr 요약을 기반으로 작성) 사내 통합 계정 OneID를 OAuth 2.1·OIDC 기반 인가 서버로 확장해, AI 에이전트가 사용자 데이터에 접근하는 경로를 정식 인가 흐름으로 통제한 사례입니다. MCP 연동을 위해 토큰 폐기, 범위(scope) 제한, 재사용 방지 등의 보안 설계를 적용했습니다.
- 주목할 point: AI가 스크래핑 같은 "뒷문" 대신 인가된 "정문"으로 들어오게 한다는 관점이 핵심입니다. 원문 확인 불가.
- keyword: #MCP #OAuth2.1 #OIDC #인가서버 #AI에이전트

## [AI 에이전트로 만든 인프라 요청 자동화](https://techblog.yogiyo.co.kr/ai-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EB%A1%9C-%EB%A7%8C%EB%93%A0-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%9A%94%EC%B2%AD-%EC%9E%90%EB%8F%99%ED%99%94-74357d9b43ee)
- 회사: 요기요
- 본문 요약: (원문 접속이 차단되어 velopers.kr 요약을 기반으로 작성) 반복되는 인프라 요청을 AI 에이전트와 폴러(poller)로 나눠 처리해 PR 생성까지 자동화한 사례입니다. 사실 확인은 AI가 아닌 코드로 하고, 승인과 실제 반영은 SRE 리뷰로 유지했습니다.
- 주목할 point: AI에게 맡길 일(초안·PR 작성)과 결정적으로 처리할 일(검증·승인)을 명확히 분리한 설계입니다. 원문 확인 불가.
- keyword: #AI에이전트 #SRE #Kubernetes #인프라자동화 #GitOps

## [Medallion 아키텍처로 QA 데이터 파이프라인 만들기: 알림과 대시보드로 살펴보는 데이터 재사용](https://techblog.lycorp.co.jp/ko/medallion-qa-test-data)
- 회사: 라인
- 본문 요약: LINE의 공통 라이브 스트리밍 플랫폼(LIVE Platform) 일일 자동화 테스트 결과에 Medallion 아키텍처를 적용한 PoC입니다. Bronze는 GitHub Actions 아티팩트 ZIP을 수정 없이 오브젝트 스토리지에 보관하고 manifest에 출처·검증 정보를 기록한 뒤 Pulsar로 수집 완료를 알립니다. Silver는 JUnit XML에서 테스트 이름·상태·소요 시간 같은 공통 정보를 추출하면서 원본 ZIP 위치, 해시, 내부 파일 경로 등 원본 연결 정보를 함께 저장합니다. Gold는 이 Silver 데이터를 Platform QA 공통 포맷의 Slack 알림과 OpenSearch 대시보드로 재사용합니다.
- 주목할 point: 해석할 수 없는 데이터를 정상 결과로 만들지 않고, 로그와 개별 테스트의 관계를 파일명·시각으로 추정하지 않는 원칙을 뒀습니다. 결과에서 원본으로 되돌아갈 수 있게 해 향후 AI 분석의 근거 추적까지 염두에 둔 설계입니다.
- keyword: #Medallion #데이터레이크 #QA #GitHubActions #Pulsar #OpenSearch

## [AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드](https://aws.amazon.com/ko/blogs/tech/post-quantum-cryptography-migration-on-aws/)
- 회사: AWS
- 본문 요약: AWS 환경을 양자 내성 암호(PQC)로 전환하는 과정을 3단계로 정리합니다. 1단계는 AWS Config 등으로 키·인증서·TLS 종단 지점을 식별해 cBOM(CycloneDX)으로 인벤토리화하고, 보호 기간과 HNDL(Harvest Now, Decrypt Later) 위험으로 우선순위를 정합니다. 2단계는 저장 중·전송 중 암호화에 PQC를 적용한 다섯 가지 검증 사례로, 예를 들어 ALB 리스너에 PQ 보안 정책(ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09)을 적용해 X25519MLKEM768 하이브리드 키 교환을 OpenSSL 3.5로 확인합니다. 3단계는 cBOM과 AWS Config·CloudWatch로 전환 현황을 지속 관리합니다.
- 주목할 point: 키 교환만 ML-KEM으로 바꿔도 인증서가 RSA인 채로 HNDL 위협을 완화할 수 있고, ML-KEM 미지원 클라이언트는 기존 X25519로 연결돼 호환성이 유지됩니다. NIST IR 8547 일정(2030년 이후 deprecated, 2035년 이후 disallowed)을 기준으로 단계적 전환을 권장합니다.
- keyword: #PQC #ML-KEM #ML-DSA #cBOM #ALB #보안

## [병원 EMR 연동은 왜 실시간 MQTT를 두고 폴링으로 돌아갔을까?](https://boostbrothers.github.io/2026-12-30-ddocdoc-agent/)
- 회사: 비브로스
- 본문 요약: 병원 PC에서 EMR과 똑닥 서버를 잇는 Windows 프로그램 '똑닥 에이전트'는 2024년 MQTT(QoS 1, 서버 아웃박스·로컬 파일 저장·재전송)로 실시간 연동을 만들었지만, 2025년 클라우드 EMR용 세 번째 연동 방식이 생기면서 운영할 방식을 줄이기 위해 2026년 HTTP 폴링으로 되돌렸습니다. MQTT·HTTP 듀얼모드로 병원을 단계적으로 옮긴 뒤 9월 HTTP 전용으로 릴리스했고, 별도로 돌던 태블릿 에이전트도 8단계 시작 과정을 갖춘 오케스트레이터 아래 모듈로 통합했습니다.
- 주목할 point: 필드 테스트에서 이미 끝난 예약에 대한 벌크 API의 400 응답이 반복되며 새 일감이 막히는 문제를 겪었고, 서버가 "다시 보낼 필요 없음"을 성공으로 응답하도록 바꿨습니다. "통신 방식보다 상태와 책임을 어디에 둘지(SSoT)를 먼저 정하라"는 결론이 인상적입니다.
- keyword: #MQTT #폴링 #EMR #멱등성 #dotnet #SSoT

## [올리브영 미국 첫 매장의 정산 시스템을 6개월 동안 구축하며 내린 결정들](https://oliveyoung.tech/2026-12-30/oliveyoung-global-settlement-system-us-store-launch/)
- 회사: 올리브영
- 본문 요약: 2026년 5월 문을 연 올리브영 미국 첫 매장의 정산 시스템을 약 6개월간 구축한 경험입니다. 데이터 특성에 따라 수집 방식을 나눠, 입고 확정마다 생기는 매입 데이터는 MSK로, 하루치가 모여야 계산되는 재고 데이터는 S3·Airflow로, 여러 영역이 함께 쓰는 매출 데이터는 S3에 두고 Athena로 조회합니다. 전표 생성·검증 흐름은 공통화했습니다.
- 주목할 point: 서머타임, 주마다 다른 Sales Tax, CRV·CBE 같은 미국 특유의 요건을 상품 단위로 연결해 처리했고, POS·현금 마감·해외 PG(Webhook 후 API로 리포트 다운로드) 데이터를 대사해 불일치는 시스템이 임의 처리하지 않고 담당자가 확인한 뒤에만 일 마감을 확정합니다.
- keyword: #정산 #MSK #Airflow #Athena #S3 #대사

## [증정 행사 검색을 percolate 쿼리에서 일반 문서 검색으로 바꾸기까지](https://oliveyoung.tech/2026-12-30/gift-promotion-search-percolate-to-document/)
- 회사: 올리브영
- 본문 요약: 미국 매장용 증정 행사 시스템에서 장바구니에 맞는 행사를 찾기 위해 OpenSearch percolate 쿼리를 먼저 택했지만, 부하 테스트에서 요청이 늘수록 지연이 커지는 것을 확인하고 행사 조건을 일반 필드로 색인하는 일반 문서 검색으로 전환했습니다. 200건·5건 매칭 시나리오 모두에서 일반 검색의 지연이 더 낮았습니다.
- 주목할 point: 태스크당 CPU·메모리 2배 상향으로 최고 요청량이 분당 29,781건→36,387건(+22%)이 된 뒤 병목이 OpenSearch로 옮겨갔고, 수백 건 문서 인덱스의 샤드를 primary 5·replica 1에서 primary 1·replica 2로 바꿔 분당 50,304건(+38%), 타임아웃 225건→0건을 달성했습니다. 블랙프라이데이 첫날에도 P99 30ms 안팎을 유지했고, 높은 처리량 뒤에 숨은 빈 응답을 의심하라는 교훈을 남깁니다.
- keyword: #OpenSearch #percolate #부하테스트 #샤드 #검색

## [GitHub (microsoft/Agensh) — 중앙 오케스트레이터 없이 1,024 에이전트 확장, 분산 멀티에이전트 하네스 내부 설계 분석](https://blog.megazone.io/2026/12/30/github-microsoft-agensh-%ec%a4%91%ec%95%99-%ec%98%a4%ec%bc%80%ec%8a%a4%ed%8a%b8%eb%a0%88%ec%9d%b4%ed%84%b0-%ec%97%86%ec%9d%b4-1024-%ec%97%90%ec%9d%b4%ec%a0%84%ed%8a%b8-%ed%99%95%ec%9e%a5/)
- 회사: 메가존클라우드
- 본문 요약: 마이크로소프트가 MIT 라이선스로 공개한 멀티에이전트 하네스 Agensh를 분석합니다. Gitea(공유 작업공간), Mattermost(메시징), DeLM 기반 공유 컨텍스트를 결합해 최대 1,024개 에이전트가 중앙 오케스트레이터 없이 "컨텍스트 수집 → 하위 태스크 선점 → 실행·검증 → 비동기 병합" 루프를 돌며, Copilot·Codex·Claude Code·Pi를 백엔드로 지원합니다. 저장소는 core/·skills/·tasks/ 3계층이고 ProgramBench·DeepSWE-Hard 재현 절차를 제공합니다.
- 주목할 point: 동일 에이전트-시간 예산(예: 단일 96시간 vs 16에이전트×6시간)에서 비용·시간 대비 성능의 파레토 프론티어를 끌어올리고, 팀 규모가 커질수록 특화 역할이 자생적으로 형성된다는 점을 짚습니다. 운영 인프라·비용 트레이드오프도 함께 정리했습니다.
- keyword: #멀티에이전트 #Agensh #AI에이전트 #ProgramBench #LLM

## [Azure Functions Hosted Skills — 이벤트 기반 서버리스에 AI 추론을 결합하는 마크다운 우선 아키텍처](https://blog.megazone.io/2026/12/30/azure-functions-hosted-skills-%ec%9d%b4%eb%b2%a4%ed%8a%b8-%ea%b8%b0%eb%b0%98-%ec%84%9c%eb%b2%84%eb%a6%ac%ec%8a%a4%ec%97%90-ai-%ec%b6%94%eb%a1%a0%ec%9d%84-%ea%b2%b0%ed%95%a9%ed%95%98%eb%8a%94/)
- 회사: 메가존클라우드
- 본문 요약: 프리뷰로 공개된 Azure Functions Hosted Skills는 YAML 프런트매터와 자연어 지시문을 담은 .agent.md 파일 하나를 Azure Function 하나에 매핑해, HTTP·타이머·큐·Event Grid·Service Bus·Kafka 등 기존 트리거 위에서 LLM 추론을 실행합니다. SKILL.md 재사용 스킬, 원격·커넥터 MCP 서버, 샌드박스 코드 실행, 커스텀 파이썬 도구(@tool)를 조립할 수 있고 Flex Consumption·관리 ID·VNet·Application Insights를 그대로 활용합니다.
- 주목할 point: 필자의 판정은 'Assess'로, 프리뷰 사양 변동과 정량 성능·비용 데이터 부재, HTTP 스트리밍 함수만 지원(비스트리밍 혼용 불가) 등의 제약 때문에 timeout·권한·비용을 PoC로 검증하라고 권합니다.
- keyword: #Azure #AzureFunctions #서버리스 #MCP #LLM

## [개인정보위 AI 에이전트 안내서 핵심 요약: 법적 리스크 줄이는 실무 체크리스트](https://techblog.ahnlabcloudmate.com/pipc-ai-agent-privacy-guide/)
- 회사: 클라우드메이트
- 본문 요약: 개인정보보호위원회가 12월 28일 발표한 '에이전틱 AI 개인정보 처리 안내서'를 이용자·고객센터 팀장·개인정보 보호 담당자·개발/보안 담당자 네 사람의 질문으로 풀어 설명하고, AI 에이전트 도입 전 확인할 16가지 기업용 체크리스트를 제시합니다. 핵심은 AI가 스스로 판단했더라도 책임은 사업자에게 있고, 맡긴 일에 꼭 필요한 정보와 권한만 줘야 하며, 새 규제가 아니라 기존 법의 적용 방법을 풀어낸 자료라는 점입니다.
- 주목할 point: 최소 권한, 외부 전송 통제, 기억(메모리)과 삭제, 자동 실행 전 승인, 프롬프트 인젝션 대비 레드티밍 등 실무 점검 항목을 정리해 AI 에이전트를 기획·개발하는 팀이 바로 참고하기 좋습니다.
- keyword: #AI에이전트 #개인정보보호 #컴플라이언스 #프롬프트인젝션 #MCP

## [[클로바 시선 #62] 목소리에 담긴 인지 건강의 단서: 치매 조기 신호를 찾는 두 가지 접근](https://blog.naver.com/n_cloudplatform/224536393258)
- 회사: 네이버 클라우드 플랫폼
- 본문 요약: Interspeech 2026에 채택된 네이버클라우드의 두 논문을 소개합니다. 인지 저하는 말에 언어적 변화(돌려 말하기, 자기 수정, 단조로운 어휘)와 음향적 변화(머뭇거림, 느린 발화 속도)를 남깁니다. 연구 ①은 Whisper 내부 표현에서 음향 단서를 뽑는 경로와 LLM이 언어 특징(LLM이 직접 만든 주제 분류 체계 포함)을 뽑는 경로를 게이트 융합으로 결합했고, 연구 ②는 멈춤 표시 전사, 발화 흐름 통계 등 네 가지 관점을 한 프롬프트에 담아 LLM 하나로 판단합니다.
- 주목할 point: 두 접근 모두 ADReSSo 벤치마크에서 F1 90.14%를 기록해 기존 최고 기록(87.32%)을 넘었습니다. 다만 실제 진단을 대체하려면 추가 검증이 필요하다는 점을 밝힙니다.
- keyword: #음성AI #치매 #Whisper #LLM #Interspeech
