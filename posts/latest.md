<!-- 이 파일은 posts/2026-11-30.md의 사본입니다. 자동 생성됨. -->
# 2026-11-30 기술 블로그 모음

## [Slipper: 에이전트로 모바일 앱을 디버깅하고 테스트하기](https://medium.com/daangn/slipper-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EB%A1%9C-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%95%B1%EC%9D%84-%EB%94%94%EB%B2%84%EA%B9%85%ED%95%98%EA%B3%A0-%ED%85%8C%EC%8A%A4%ED%8A%B8%ED%95%98%EA%B8%B0-042a562b9938)
- 회사: 당근마켓
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) 빌드 설치, 로그인, 화면 이동, 로그 확인으로 이어지는 모바일 로컬 테스트 병목을 줄이려고, Android·iOS 기기의 화면·네트워크·이벤트·로그·앱 데이터를 MCP 도구로 에이전트에 제공하는 Slipper를 만들었습니다. UI 요소의 위치·문구·클릭 가능 여부를 텍스트로 돌려주고, SDK batch 명령으로 조작·대기·화면 읽기를 묶어 실행합니다.
- 주목할 point: 스크린샷 해석 대신 뷰포트 안의 UI 요소만 텍스트로 넘겨 토큰 사용량과 소요 시간을 30% 이상 줄였고, 기기에 상주하는 화면 구조 서버로 수십 ms 수준에 조회합니다. 앱 내부 신호 기반 조건 대기, TOON 인코딩과 도구 설명 크기 제한으로 MCP 컨텍스트 비용을 관리합니다. 다중 기기·계정 QA, mock 응답 기반 UI 검증, 머지 후 실기기 정기 시나리오로 확장할 계획입니다.
- keyword: #MCP #모바일테스트 #AI에이전트 #Android #iOS #QA자동화

## [AI에게 일머리 가르치기 ① 지식저장소: AI는 왜 자꾸 그럴듯하게 틀릴까?](https://techblog.woowahan.com/28663/)
- 회사: 우아한형제들
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) WMS 정책·논의·설계 의도가 위키, 슬랙, 담당자 기억에 흩어져 AI가 그럴듯하지만 틀린 답을 내는 문제를 GitLab 기반 지식저장소로 풀었습니다. 과제별 원본 기록(소스)과 현재 유효한 지식(번들)을 분리하고, 번들에 정책·흐름·용어·테이블·외부 참조를 정본으로 관리하며 MR 리뷰로 승인합니다.
- 주목할 point: REASONS 기반 캔버스로 요구사항·대안·구현 구조·안전장치를 기록하고, 배포 코드와 캔버스·기획서를 대조해 정본 MR을 자동 생성한 뒤 사람이 검토합니다. 실제 시스템 문의 107개로 검증한 결과 올바른 안내 비율이 51%→79%로 오르고 헛안내는 42개→16개로 줄었습니다. Git 경험이 없는 PM을 위한 작업 스킬과 마크다운 리뷰 환경도 제공했습니다.
- keyword: #지식저장소 #AI에이전트 #WMS #GitLab #문서화 #LLM

## [AI에게 일머리 가르치기 ② 에이전틱 코딩: AI는 왜 자꾸 개발자를 찾을까?](https://techblog.woowahan.com/28696/)
- 회사: 우아한형제들
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) 캔버스·팀 리뷰 이후에도 AI가 설계 선택, 파일 수정 승인, 리뷰 반영을 계속 물어 개발자 개입이 이어지던 문제를 다룹니다. 도입 전 38건 분석에서 진행 지시·승인·질문 응답이 사람 개입의 4분의 3 이상이었고, 이를 바탕으로 개발·테스트·리뷰 응답·배포 점검을 원격 CI에서 AI가 수행하도록 바꿨습니다.
- 주목할 point: 사람의 필수 검수 지점은 캔버스 검수와 코드 MR 결과 검수 두 곳으로 두고, Jira·위키·베타 DB·Grafana는 읽기 전용 MCP로 연결하되 운영 DB·비밀값은 차단합니다. 근거 부족·테스트 반복 실패·충돌 시에는 WIP 브랜치·Draft MR로 사람에게 넘깁니다. 리뷰 코멘트 첫 응답 23.1시간→8.4분, 코드 MR 최종 승인 중앙값 11.1시간→1.1시간으로 단축됐습니다.
- keyword: #에이전틱코딩 #CI/CD #MCP #GitLab #코드리뷰 #하네스

## [원천 데이터에서 표준 데이터까지](https://blog.cslee.co.kr/data-cleansing-and-quality/)
- 회사: CSLEE
- 본문 요약: CSV·Excel·DB·API 등 원천 데이터를 수집해 정제 → 표준화 → 품질 검증 → 저장·활용으로 이어지는 처리 흐름을 정리했습니다. 정제와 표준화의 목적·기법 차이를 구분하고, 원천별로 다른 컬럼·타입·형식·코드·단위를 표준 스키마와 매핑 규칙으로 공통 구조화하는 설계 기준을 설명합니다.
- 주목할 point: 완전성·유효성·일관성·유일성·정확성 기준의 품질 검증과 함께 원본 보존, 오류 데이터 분리·실패 사유 기록, 처리 이력·데이터 계보·규칙 버전 관리를 운영 요소로 제시합니다. 이상값을 무조건 삭제·보정하기보다 업무 의미로 판단하고, 형식 유효성과 실제 정확성을 구분해야 한다고 강조합니다.
- keyword: #데이터품질 #표준화 #ETL #데이터정제 #데이터계보

## [JEV를 활용한 기업 감성분석: 판단 기준 설계부터 확률 기반 후처리까지](https://blog.cslee.co.kr/jev-corporate-sentiment-analysis-criteria-and-probability-based-post-processing/)
- 회사: CSLEE
- 본문 요약: ELECTRA 기반 기업 평판 감성분석의 운영 성능이 떨어지자 JEV Choice 기반 분류로 전환한 사례입니다. 기사 본문과 분석 대상 기업명을 State로 넘기고, 공통 지침과 감성별 기준을 Instructions·Criteria로 분리해 자연어 판단 기준만 고쳐도 고객사·목적별 기준 변화에 대응할 수 있게 했습니다.
- 주목할 point: 선택지별 확률을 활용한 후처리로, 부정 선택이지만 부정 확률이 51% 이하이거나 긍정·부정 확률 차이가 5%p 이하인 모호한 결과를 중립으로 조정합니다. 임계값 경계의 부동소수점 오차를 막기 위해 Decimal로 계산합니다. 사람 검수 데이터로 F1·부정 재현율 비교, 채널별 임계값 검토를 후속 과제로 제시합니다.
- keyword: #감성분석 #JEV #LLM #확률후처리 #텍스트분류

## [LLM을 가볍게 만드는 기술, 양자화(Quantization)](https://blog.cslee.co.kr/llm-quantization-for-model-compression/)
- 회사: CSLEE
- 본문 요약: 가중치·활성화 값을 FP32·FP16·BF16에서 INT8·INT4 등 저정밀 형식으로 바꾸는 LLM 양자화의 원리를 설명합니다. Scale과 Zero Point 기반 실수-정수 매핑, 역양자화 과정의 양자화 오차, 적용 시점에 따른 PTQ·QAT 구분과 오차를 완화하는 GPTQ·AWQ 방식을 다룹니다.
- 주목할 point: 7B 모델 기준 FP16 대비 INT4로 가중치 메모리를 약 75% 줄일 수 있어 온디바이스·로컬 LLM 실행 가능성이 커집니다. 다만 하드웨어·추론 엔진 지원 여부에 따라 실제 추론 성능이 달라지므로 메모리뿐 아니라 응답시간·처리량, 정확도 저하를 함께 검증해야 한다고 강조합니다.
- keyword: #LLM #양자화 #GPTQ #AWQ #온디바이스AI #모델경량화

## [메모장 한 파일에서 테스트 스위트까지: WinUI 3 데스크톱 자동화를 키워온 기록](https://blog.cslee.co.kr/winui3-desktop-automation-pywinauto-pytest/)
- 회사: CSLEE
- 본문 요약: (원문 사이트 연결이 거부되어(connection reset) 원문 확인 불가 — velopers 요약 기반) 스프린트마다 약 1시간 걸리던 WinUI 3 데스크톱 앱 수동 회귀 테스트를, 메모장 단일 pywinauto 스크립트에서 시작해 pytest fixture 기반 테스트 스위트로 단계적으로 확장한 기록입니다. 13개 시나리오를 약 3분 10초에 실행합니다.
- 주목할 point: UIA 요소는 AutomationId와 대기 조건으로 찾고, UIA에 노출되지 않는 캔버스 입력은 PyAutoGUI 이미지 인식으로 보완하며, 결과는 UIA로 접근 가능한 모델 탐색기 트리에서 assert합니다. 화면 단위 POM 대신 동작 단위 모듈을 택했고, 포커스 보정·상대 좌표·재시도로 안정화했습니다. Allure·Jenkins 연동 CI를 계획 중입니다.
- keyword: #pywinauto #pytest #WinUI3 #테스트자동화 #UIAutomation

## [AI 에이전트 시대, 조직이 가치를 안전하게 키우는 방법 | 파수 AI CEO Talk](https://medium.com/@fasoo.marcom/ai-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%9C%EB%8C%80-%EC%A1%B0%EC%A7%81%EC%9D%B4-%EA%B0%80%EC%B9%98%EB%A5%BC-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%ED%82%A4%EC%9A%B0%EB%8A%94-%EB%B0%A9%EB%B2%95-%ED%8C%8C%EC%88%98-ai-ceo-talk-5f120ccf2f44)
- 회사: 파수 AI
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) AI 활용이 개인 생산성 보조 단계에서 여러 에이전트가 업무를 처리하는 단계로 넘어가면서, Agent-Ready Data, Agent Control Plane, 회복탄력성을 함께 갖춰야 한다는 CEO 발표 내용입니다. 조직 고유 용어와 업무 맥락을 반영한 도메인 특화 모델(DSM)과 메타데이터의 중요성을 설명합니다.
- 주목할 point: 컨텍스트·메타데이터로 정확도를 높이고 토큰 사용량을 줄일 수 있으며, 원본 데이터에 없는 맥락은 RAG·GraphRAG로도 보완되지 않는다고 지적합니다. 엔드포인트·네트워크·API 경로를 결합한 에이전트 사용 가시성·통제, 침해 방지뿐 아니라 사고 후 빠른 복구를 위한 회복탄력성을 강조합니다.
- keyword: #AI에이전트 #AIGovernance #메타데이터 #RAG #보안 #회복탄력성

## [Human out of the loop: 판정 하네스에서 사람이 빠지는 기준](https://tech.imweb.me/posts/human-out-of-the-loop/)
- 회사: 아임웹
- 본문 요약: CS 상담 해결 여부를 판정하는 경량 모델 Jev의 정확도를 유지하려면 주간 표본 레이블링이 필요했는데, 트래픽이 늘며 인력 비용이 커졌습니다. Jev 판정 → 사람 레이블링 → 불일치 수집 → LLM 문구 후보 생성 → 리플레이 → 조건부 활성화로 이어지는 판정 하네스에 독립적인 대리 LLM 판정기와 예외 규칙을 더해 사람 레이블링 대상을 줄였습니다.
- 주목할 point: 동일 버전 재판정 변동(재실행 노이즈 2.1%)을 개선 효과와 중단 판단의 기준선으로 삼고, 대리 판정기의 컨피던스는 자기보고 확률 대신 동일 입력 5회 판정 일치로 측정합니다. 섀도 검증에서 합의 구간 645건의 자동 확정 불일치율은 0.9%였고, 예외 비율 2% 미만이면 전체 자동화, 2주 연속 초과나 PSI 0.2 이상이면 레이블링을 재개합니다.
- keyword: #LLM판정 #하네스 #레이블링자동화 #PSI #모니터링

## [AI로 SQL 작성과 검토를 보조하는 방법](https://blog.bespinglobal.com/post/how-to-use-ai-to-assist-sql-writing-and-review/)
- 회사: 베스핀글로벌
- 본문 요약: AI가 만든 SQL은 문법적으로 실행돼도 날짜 기준, 조인 키, 집계 grain, 중복·NULL 처리 때문에 지표를 왜곡할 수 있다는 점에서 출발해, 목적·테이블·기간·집계 단위·필터·조인 기준·SQL dialect를 담은 구조화된 요청으로 초안·설명·오류 수정·성능 개선 후보를 받는 방법을 정리했습니다.
- 주목할 point: 본 쿼리와 함께 row count, 중복 키, NULL, 합계 비교용 검증 쿼리를 함께 생성하게 하고, UPDATE·DELETE·MERGE·CREATE OR REPLACE 등은 테스트 환경·승인·롤백 절차를 분리하라고 권합니다. 성능 제안은 실행 계획, dry run 비용, 결과 동일성까지 확인해야 합니다.
- keyword: #SQL #TextToSQL #LLM #데이터분석 #BigQuery #Snowflake

## [AI로 데이터 품질 규칙 초안 만들기](https://blog.bespinglobal.com/post/drafting-data-quality-rules-with-ai/)
- 회사: 베스핀글로벌
- 본문 요약: 테이블 설명·컬럼·샘플·장애 사례를 입력으로 완전성·유효성·고유성·정합성·신선도·분포 규칙 후보를 AI로 만들고, 자연어 규칙을 SQL Boolean 조건으로 바꿔 실행 가능한 검증 조건으로 관리하는 방법입니다. 규칙 확정이 아니라 확인 질문까지 포함한 후보 생성을 요청하는 것이 핵심입니다.
- 주목할 point: 과거 데이터 sample run → warn 관찰 → 기준 조정 → 알림 연결 → fail·drop 적용 순으로 점진 운영을 권합니다. 환불 음수 금액, null 허용, 상태 코드 예외, 월말 변동 같은 업무 의미는 사람이 검증해야 하고, 규칙 ID·owner·action·예외 기준·변경 이력을 문서화하라고 제안합니다.
- keyword: #데이터품질 #SQL #LLM #DataQuality #데이터운영

## [AI로 먼저 검토하고 사람이 확인하는 업무 흐름](https://blog.bespinglobal.com/post/ai-first-review-human-verified-workflow/)
- 회사: 베스핀글로벌
- 본문 요약: 자료 수집 → AI 1차 요약 → 위험도·우선순위 후보 산정 → 근거·확인 항목 표시 → 사람의 대응 결정과 이력 기록으로 이어지는 AI 선검토 흐름을 설명합니다. AI의 검토 보조를 배치 재실행·설정 변경·고객 응답 같은 자동 대응과 명확히 분리하는 것이 출발점입니다.
- 주목할 point: 위험도는 1~5점 정도로 단순화하고 점수와 원문 근거를 함께 제시해 AI 판단을 반박·수정할 수 있게 합니다. 단순 확인·대응 승인·실행 승인의 3단계를 나누고, 오탐·미탐과 AI·사람 판단 차이, 프롬프트 수정 이력을 기록해 사례가 쌓인 뒤 기준을 보정하라고 권합니다.
- keyword: #HumanInTheLoop #LLM #운영자동화 #RAG #구조화출력

## [반복 업무를 AI로 줄일 때 먼저 정리해야 할 것](https://blog.bespinglobal.com/post/what-to-organize-first-when-reducing-repetitive-work-with-ai/)
- 회사: 베스핀글로벌
- 본문 요약: 반복 업무를 입력·판단·출력으로 분해해 AI 보조 단계와 사람 책임 단계를 구분하고, 초안 생성·요약·분류·체크리스트처럼 오류가 초안 수정으로 끝나는 업무부터 적용한 뒤 조회·승인·실행·기록으로 자동화 수준을 넓히는 방법을 정리했습니다.
- 주목할 point: 도구 호출 가능 여부와 자동 실행 허용 여부를 분리해 권한을 설계하고, 데이터 수정·삭제, 권한·보안 정책, 비용 발생 작업은 사람 승인을 유지하라고 강조합니다. guardrail, human review, tracing, 구조화된 출력으로 실패 지점을 기록하고, 사람이 고친 내용을 프롬프트·템플릿에 되먹임합니다.
- keyword: #업무자동화 #LLM #Guardrail #MCP #프롬프트

## [필요한 정보만 골라 받는 AI 활용 방식](https://blog.bespinglobal.com/post/ai-strategy-for-receiving-only-the-information-you-need/)
- 회사: 베스핀글로벌
- 본문 요약: 문서·로그 기반 AI 응답이 길고 목적과 무관한 정보가 섞여 오히려 재검토 부담이 커지는 문제를, 목적·범위·제외 조건·출력 형식·근거·불확실성의 여섯 요소로 요청을 설계해 해결하는 방법입니다. Structured Outputs로 형식을 고정하고, File Search로 검색 범위를 제한하며, Function Calling으로 도구 사용 조건을 연결합니다.
- 주목할 point: 원인 확정 대신 후보·근거 위치·추가 확인 항목 중심으로 결과를 구성하고 항목 수를 제한해 검토 범위를 줄입니다. 배치 모니터링, 테이블 변경 영향 검토, 주간 보고, 회의록 액션 아이템 추출에 적용할 수 있으며, 스키마 검증과 근거 ID의 실제 타당성 검증은 별개라는 점을 짚습니다.
- keyword: #StructuredOutput #FunctionCalling #프롬프트설계 #LLM #운영업무

## [Databricks Gen AI Engineer 자격 대비 학습 로드맵](https://blog.bespinglobal.com/post/databricks-gen-ai-engineer-certification-study-roadmap/)
- 회사: 베스핀글로벌
- 본문 요약: Databricks Gen AI Engineer Associate 시험 범위를 요구사항 분해 → 데이터 준비 → RAG·에이전트 개발 → 배포 → 거버넌스 → 평가·모니터링으로 이어지는 Gen AI 애플리케이션 생명주기로 해석해 정리한 학습 로드맵입니다. AI Search, MLflow, Model Serving, Unity Catalog 기반 운영 구성을 다룹니다.
- 주목할 point: 출제 비중이 높은 Application Development, Assembling and Deploying Apps 영역에 집중하라고 권합니다. chunk 크기·overlap에 따른 검색 정확도·인덱스 크기·비용·지연 균형, MLflow 기반 프롬프트·모델 버전 관리와 롤백, 추론 로그·평가 점수 기반 지표 관리를 핵심으로 짚습니다.
- keyword: #Databricks #RAG #MLflow #UnityCatalog #자격증 #GenAI

## [SOTC 7기의 AX 스토리: AI가 정리한 회의록, 어디까지 믿을 수 있을까?](https://techblog.samsung.com/blog/article/112)
- 회사: 삼성전자
- 본문 요약: (원문 사이트가 응답 오류(HTTP 520)를 반환해 원문 확인 불가 — velopers 요약 기반) SOTC 7기가 생성형 AI 회의록 요약에서 논의 중인 제안이 확정된 결정처럼 정리될 수 있다는 정확성 문제를 살펴본 글입니다. 자연스러운 문장과 사실 정확성은 다르다는 점에서 출발합니다.
- 주목할 point: 정보별 상태(제안/확정 등)와 원문 근거를 포함하는 구조화 출력을 설계하고, AI 결과물을 확인하는 검증 파이프라인을 두어 AI는 초안 생성, 사람은 사실 검증을 맡는 역할 분담을 제안합니다. 원문 확인 불가로 구체적인 구현 방식이나 수치는 확인하지 못했습니다.
- keyword: #생성형AI #회의록요약 #StructuredOutput #LLM #AX

## [수동 모니터링을 줄이는 유사 텍스트 필터: MinHash 기반 검색부터 k-NN 분류까지](https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn)
- 회사: 라인
- 본문 요약: 완전 일치 필터로는 잡히지 않는 표기·표현이 조금씩 다른 유사 텍스트를 걸러내기 위해 OpenSearch MinHash 기반 후보 검색 → 정확한 Jaccard 유사도 재순위화 → k-NN 정책 분류의 3단계 필터를 만들었습니다. ICU 정규화·토큰화 후 bigram shingle 집합으로 다국어 텍스트의 표면적 유사도를 계산합니다.
- 주목할 point: 신경망 인코더 없이 역색인 기반 검색으로 가볍게 처리하고 기존 분류 모델과 역할을 나눴습니다. 임계값 이상 상위 5개 사례의 유사도를 합산해 정책 클래스를 정하고(5-NN), 짧은 텍스트에는 임계값을 차등 적용하며, 반복 패턴은 가중 Jaccard로 보정해 거짓 양성을 줄였습니다. 미탐지 건은 후속 필터·수동 검수로 넘깁니다.
- keyword: #MinHash #Jaccard #kNN #OpenSearch #유사텍스트 #모니터링

## [Collecting Web Behavior Logs at Karrot: Building the KarrotAnalytics Web SDK](https://medium.com/daangn/collecting-web-behavior-logs-at-karrot-building-the-karrotanalytics-web-sdk-16b483ca404b)
- 회사: 당근마켓
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) 아래 한국어 글 「당근의 웹 사용자 행동 로그 수집」의 영문판입니다. 앱·서버 로그와 외부 분석 서비스의 웹 로그가 분리돼 사용자 여정 통합 분석이 어려웠던 문제를 KarrotAnalytics Web SDK로 해결한 과정과 수집 정책·구조를 설명합니다.
- 주목할 point: 세션·식별자·봇 판별을 서버 중심으로 설계해, 이벤트 본문의 봇 판별값은 버리고 서버 판정값만 신뢰하는 경계를 둡니다. 수집 서버가 요청 헤더로 User-Agent를 보정하고 Flink 정제 단계에서 브라우저·OS·디바이스를 분류합니다.
- keyword: #WebSDK #로그수집 #Flink #Analytics #Karrot

## [당근의 웹 사용자 행동 로그 수집: KarrotAnalytics Web SDK 개발기](https://medium.com/daangn/%EB%8B%B9%EA%B7%BC%EC%9D%98-%EC%9B%B9-%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%96%89%EB%8F%99-%EB%A1%9C%EA%B7%B8-%EC%88%98%EC%A7%91-karrotanalytics-web-sdk-%EA%B0%9C%EB%B0%9C%EA%B8%B0-6cac42009e9a)
- 회사: 당근마켓
- 본문 요약: (원문 사이트가 HTTP 403을 반환해 원문 확인 불가 — velopers 요약 기반) 앱과 분리돼 식별 체계·이벤트 규칙·분석 도구가 달랐던 웹 행동 로그를 통합하기 위해 KarrotAnalytics Web SDK를 개발했습니다. init() 자동 수집과 track() 제품별 이벤트, localStorage 기반 브라우저 식별자(web_device_id)와 로그인 후 identify() 연동, 30분 비활성 기준 세션 관리를 제공합니다.
- 주목할 point: 백그라운드 탭·MPA 이동 문제를 피하려 타이머 대신 이벤트 발생 시점에 세션 만료를 판단하고, 봇 이벤트는 삭제하지 않고 is_bot 플래그로 보존해 판정 기준 변경과 오탐 검증에 대비합니다. 3초/30개 버퍼링, 100개·64kB 청크 분할, keepalive·sendBeacon 전송, 429·408·5xx 지수 백오프(최대 10회)와 SSR 가드·예외 격리로 호스트 서비스 영향을 최소화했습니다.
- keyword: #WebSDK #로그수집 #세션관리 #sendBeacon #봇탐지 #데이터분석

## [[26년 11월] 미래의 강한 군대는 어떤 AI가 필요할까?](https://blog.naver.com/n_cloudplatform/224497963873)
- 회사: 네이버 클라우드 플랫폼
- 본문 요약: 네이버클라우드의 월간 소식지 「월간 네클폼」 11월호입니다. 육군 군수사령부와 업무협약을 맺고 AI 매칭 기반 군 특화 조달 플랫폼, 고장 전에 미리 정비하는 상태기반정비(CBM+), 디지털 트윈 기반 스마트 물류를 함께 실증한다는 소식과, IAMSEC 2026 기조연설에서 제시한 "중앙 AI 팩토리·임무 AI·현장 AI" 연결 구상을 소개합니다.
- 주목할 point: 군 AI의 신뢰 조건으로 근거 교차 검증과 사람 승인(휴먼 인 더 루프), 데이터·모델을 군이 직접 통제하는 소버린 AI 환경을 꼽습니다. 흩어진 데이터·부서별 용어·폐쇄망 같은 현장 제약을 풀기 위한 FDE(전방 배치 엔지니어) 사례로 한국수력원자력의 HyperCLOVA X 기반 RAG 플랫폼 하이누리, 범정부 AI 공통기반의 부처별 AI 어시스턴트, 국방 현장의 옴니모달 AI·온톨로지 적용을 소개합니다.
- keyword: #국방AI #HyperCLOVAX #RAG #디지털트윈 #FDE #소버린AI
