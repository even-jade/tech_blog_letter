<!-- 이 파일은 posts/2026-12-11.md의 사본입니다. 자동 생성됨. -->
# 2026-12-11 기술 블로그 모음

## [자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기](https://tech.kakao.com/posts/853)
- 회사: 카카오
- 본문 요약: 카카오 Multimodal Model Training팀이 텍스트·이미지·음성을 함께 이해하는 옴니모달 모델 Kanana-o를 기기 안에서 실행하도록 만든 1.3B 규모의 Kanana-2-o-1.3b 개발 과정을 소개합니다. 올해 공개한 자체 언어모델과 비전·오디오 인코더를 하나로 합쳤고, 멀티모달 학습 중 생기는 텍스트 성능 저하(지식 망각)와, 같은 질문을 글로 읽을 때와 음성으로 들을 때 정확도가 달라지는 모달리티 격차를 줄이는 데 집중했습니다. 발화가 끝나기 전에 받아쓰고 번역하는 스트리밍 기능과 경량화도 함께 다룹니다.
- 주목할 point: 텍스트 리플레이만으로는 기반 언어모델과의 격차가 남아, 오프폴리시 지식 증류(offKD)와 교차 모달 온폴리시 증류(X-OPD)를 순서대로 적용했습니다. 0.48초 단위 블록으로 처리하는 스트리밍 받아쓰기·번역과 다화자 구분을 구현했고, 4비트 가중치 양자화(W4A16)로 통합 모델 메모리를 3.06GB에서 1.16GB 수준으로 줄이고 DFlash2 draft 모델로 생성 속도를 높였습니다. BF16·W4A16 체크포인트와 draft 모델을 Kanana Open 라이선스(상업적 이용 가능)로 허깅페이스에 공개했으며, 악용 우려가 있는 음성 생성 모듈은 공개에서 뺐습니다.
- keyword: #온디바이스AI #옴니모달 #Kanana #지식증류 #양자화 #추측디코딩

## [Amazon Bedrock Runtime과 Mantle의 차이와 선택 기준](https://aws.amazon.com/ko/blogs/tech/bedrock-runtime-mantle/)
- 회사: AWS
- 본문 요약: Amazon Bedrock이 제공하는 두 엔드포인트 `bedrock-runtime`과 `bedrock-mantle`의 차이를 받는 API, 한쪽에만 있는 기능, 권한·할당량·관측, 모델과 리전 네 가지 기준으로 정리한 글입니다. Mantle은 2025년 12월 발표된 분산 추론 엔진의 이름이자 OpenAI 호환 엔드포인트의 이름인데, 두 엔드포인트는 같은 Mantle 엔진을 쓰고 같은 모델의 토큰 단가도 같습니다. `bedrock-runtime`은 InvokeModel·Converse와 OpenAI·Anthropic 호환 API를 받고 Guardrails·교차 리전 추론을, `bedrock-mantle`은 비동기 추론과 서버 측 도구 사용을 제공합니다.
- 주목할 point: 신규 앱은 `bedrock-runtime`을 기본으로 하고, 웹 검색 외 서버 측 도구·비동기 추론·전용 모델이 필요할 때 `bedrock-mantle`을 쓰라는 결론입니다. 엔드포인트를 옮기면 base URL, 모델 값, IAM 액션, 할당량, 지표 네임스페이스, 프로젝트가 바뀌고, 요청·응답 형식과 단가는 그대로입니다. 서울 리전에는 `bedrock-mantle`이 없어 필요한 기능만 다른 리전으로 호출하는 구성을 권합니다. 직접 성능을 측정한 글이 아니라 2026년 12월 10일 기준 문서를 정리한 글입니다.
- keyword: #AmazonBedrock #Mantle #OpenAI호환API #ResponsesAPI #엔드포인트 #AWS

## [동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다](https://techblog.lycorp.co.jp/ko/line-ai-evangelists)
- 회사: 라인
- 본문 요약: LINE Plus의 AI 전환(AX)을 이끄는 사내 AI Evangelist 제도와 활동을 세 명(황건구, 이가영, 강동훈)과의 인터뷰로 소개합니다. 전사 기술 조직에서 뽑힌 20명은 근무 시간의 약 5~10%를 공식 업무로 배정받아 AI 활용 상담, 사례 공유, 워크숍 운영, 도구 조사를 합니다. "대신 요리해 주는 게 아니라 주방에 무엇이 있는지 알려 주는 역할"이라는 표현처럼, 동료가 스스로 AI에 맡길 부분을 깨닫게 돕는 데 초점을 둡니다.
- 주목할 point: Evangelist의 핵심 역량으로 공통적으로 '소통'을 꼽았고, 도구를 권하기보다 상대의 구체적 어려움에서 출발해야 한다고 말합니다. AI가 무조건 동의하지 않도록 "내가 지적했다고 무조건 코드를 수정하지 마. 냉정하게 판단해" 같은 비판적 프롬프트를 쓰는 등 실전 팁도 공유했습니다. AI 활용을 퇴근 후 취미가 아닌 정식 업무로 인정한 제도 설계가 눈에 띕니다.
- keyword: #AX #AI활용문화 #AIEvangelist #프롬프트 #조직문화 #LINEPlus

## [Amazon Bedrock Managed Agents와 Codex Security로 Pull Request 보안 리뷰 자동화하기](https://aws.amazon.com/ko/blogs/tech/automating-security-reviews-with-amazon-bedrock-managed-agents-and-codex-security/)
- 회사: AWS
- 본문 요약: PR이 열리거나 갱신될 때마다 OpenAI의 보안 리뷰 도구 Codex Security로 변경분을 검토하고 결과를 PR 코멘트와 체크로 남기는 데모를 소개합니다. Amazon Bedrock Managed Agents(BMA, 프리뷰)가 Codex 실행 엔진을 AWS에서 돌리며 Bedrock의 OpenAI 모델을 호출하고, 명령 실행과 파일 작업은 세션마다 배정되는 AgentCore Runtime microVM에서 처리합니다. 그래서 OpenAI API 키 없이 AWS 계정 안에서 리뷰가 돌아갑니다.
- 주목할 point: CI 러너는 GitHub OIDC로 받은 1시간짜리 IAM 역할 하나만 갖고, 소스를 git bundle로 S3에 올립니다. AgentCore의 VM에는 GitHub 토큰도 S3 권한도 없이 소스 읽기·결과 쓰기·상태 쓰기만 허용하는 서명된 URL 세 개만 주어, PR 코드가 에이전트를 속여도 할 수 있는 일을 제한했습니다. 호출기는 결과가 요청한 커밋을 끝까지 스캔한 것인지 검증한 뒤 PR에 반영하고, 역할 수임 기록은 CloudTrail에 남습니다. BMA 프리뷰는 us-east-1/2, us-west-2에서만 동작합니다.
- keyword: #보안리뷰 #CodexSecurity #BedrockManagedAgents #AgentCore #OIDC #GitHubActions

## [헤럴드경제의 AI 뉴스룸 혁신: AWS, SmileShark와 함께 한 73년 언론사의 AX 도전기](https://aws.amazon.com/ko/blogs/tech/herald-ai-newsroom-transformation-with-amazon-bedrock/)
- 회사: AWS (헤럴드 사례)
- 본문 요약: 헤럴드경제·코리아헤럴드를 발행하는 헤럴드가 AWS Newsroom Jumpstart 프로그램으로 AWS·SmileShark와 함께 두 서비스를 만든 사례입니다. 상반기에는 헤럴드경제 한국어 기사를 코리아헤럴드 스타일의 영문 기사로 옮기는 번역 서비스를 Amazon Bedrock 멀티 에이전트 파이프라인으로 만들어 기존 CMS에 번역 버튼으로 붙였습니다. 하반기에는 속보 신호에서 취재 소재를 찾고 사내 기사와 공공 데이터로 초안 작성을 돕는 Heraldraft를 만들었습니다.
- 주목할 point: 번역 파이프라인은 수집 → 전처리 → Bedrock 번역 → 규칙 검사와 LLM-as-a-Judge 검증 → 자동 교정과 Slack 휴먼 리뷰 → 재조립·발행 순서로 구성됩니다. Heraldraft는 자체 UI와 함께 MCP 서버로도 제공돼, 기자가 Claude Desktop·ChatGPT·Amazon Quick Desktop 등 쓰던 도구에서 바로 기능을 호출하고 결과를 CMS에 등록할 수 있습니다. "개인의 AI 사용 확대가 아니라 편집국의 지식과 규칙을 AI에 넣고 업무 흐름 안에서 동작하게 한다"는 방향 설정이 핵심입니다.
- keyword: #생성형AI #AmazonBedrock #MCP #LLMasJudge #번역 #미디어AX


## [AI 에이전트로 AWS 운영 질문에 답하기 – 2부:Amazon Bedrock AgentCore로 운영 가시성 높이기](https://aws.amazon.com/ko/blogs/tech/awsops-chapter2/)
- 회사: AWS
- 본문 요약: 1부에서 AgentCore Runtime·Gateway와 Lambda로 운영 질문을 실제 조회에 연결한 AWSops 샘플을 확장한 글입니다. 반복 탐색할 AWS 구성 정보를 15분마다 Steampipe와 AWS 조회로 수집해 Aurora 인벤토리에 저장하고, 리소스 관계를 `topology_nodes`·`topology_edges` 테이블의 관계 그래프로 만들어 요청 흐름·인프라 배치·네트워크 토폴로지·서비스 맵 화면으로 보여 줍니다. Prometheus·Loki·Tempo·ClickHouse·Datadog 등 외부 관측 소스도 같은 서비스·기간 기준으로 읽어 분석에 씁니다.
- 주목할 point: 그래프를 "영향 후보를 좁히는 출발점"으로 보고, 수집 상태와 한도를 함께 저장해 수집 실패와 0건, 잘린 결과(ClickHouse 기본 100행·최대 1,000행)를 구분하도록 설계했습니다. Transit Gateway·VPC 피어링 연결은 구성상 연결일 뿐 도달성 검증이 아니라고 명시합니다. 정기 진단은 AgentCore와 분리해 워커에서 실행하며, 운영 적용은 실제 질문 하나를 골라 대상·기간·성공 기준을 정하고 기존 방식과 비교하는 데서 시작하라고 권합니다.
- keyword: #AgentCore #AIOps #관측가능성 #토폴로지 #Aurora #운영자동화

## [AWS에서 vLLM을 실행하는 플랫폼 여섯 가지와 선택 기준](https://aws.amazon.com/ko/blogs/tech/aws-vllm-platform/)
- 회사: AWS
- 본문 요약: 오픈 웨이트 모델을 vLLM으로 서빙할 때 고를 수 있는 EC2, ECS, EKS, Lambda(2026년 11월 추가된 GPU 함수), SageMaker AI, SageMaker HyperPod 여섯 플랫폼을 비교합니다. 여섯 곳 모두 같은 vLLM 엔진(AWS DLC 이미지)과 OpenAI 호환 API를 쓰고, 차이는 누가 GPU 노드와 엔드포인트를 운영하는지, 요청이 어떻게 들어오는지, 어떻게 확장되는지, 무엇에 과금되는지 네 가지라고 정리합니다. 기준점으로 Amazon Bedrock도 함께 놓았습니다.
- 주목할 point: AWS가 맡는 범위는 EC2가 가장 좁고 Lambda와 SageMaker AI가 가장 넓습니다. ECS, EKS, Lambda, SageMaker AI, HyperPod는 0까지 줄일 수 있지만 다시 올라오는 데 분 단위가 걸리고, Lambda도 고객 계정의 EC2에서 돌기 때문에 최소 실행 환경을 1 이상으로 두면 유휴 시간에도 과금됩니다. Bedrock으로 충분한지 먼저 보고, 직접 서빙이 필요하면 AWS가 가장 많이 운영해 주는 플랫폼부터 검토하라고 권합니다. 직접 배포해 성능을 잰 글이 아니라 2026년 12월 7일 기준 문서 비교입니다.
- keyword: #vLLM #LLM서빙 #GPU #Lambda #SageMaker #EKS

## [상담 대화가 쌓이면 AI도 똑똑해질까?](https://tech.channel.io/kr/articles/1bfbd426)
- 회사: 채널톡
- 본문 요약: 채널톡 AI 상담 에이전트 ALF가 고객사 지식 문서를 상담 대화로 계속 갱신하게 하는 기능 Suggest의 설계기입니다. RAG가 지식을 쌓지 않는다는 한계에서 출발해 Karpathy의 LLM Wiki 아이디어(Raw Sources·Wiki·Schema, Ingest·Query·Lint)를 상담 도메인에 맞췄습니다. 상담사가 답한 대화를 원본으로 삼아 문서에 없던 gap을 뽑고, 기존 문서 수정안이나 새 아티클 제안을 만듭니다. 2026년 3월 시작해 7월 전체 채널에 출시했습니다.
- 주목할 point: 아티클은 곧바로 고객 응답이 되므로 LLM은 분석·초안까지만 하고 반영은 운영자가 블록 단위 diff를 승인하도록 두 단계 Ingest를 제품 구조로 굳혔습니다. 문서 매칭은 벡터 검색 대신 제목으로 후보를 넉넉히 고른 뒤 본문으로 엄격히 검증하는 LLM 2-pass 방식이고, 파이프라인은 Dagster로 나눴습니다. 개인정보·일회성 조치·이미 문서화된 내용 등을 거르는 Quality Filter와, 원본 문서가 그 사이 수정됐는지 감지하는 충돌 방지도 있습니다. 출시 후 제안 채택률 83%, 2개월 만에 도입 고객사의 약 40%가 사용 중입니다.
- keyword: #LLM #RAG #LLMWiki #지식베이스 #HumanInTheLoop #Dagster

## [VoiceALF E2E 벤치마크 구축기](https://tech.channel.io/kr/articles/29e36f7a)
- 회사: 채널톡
- 본문 요약: 채널톡 음성 상담 에이전트 VoiceALF가 실제 전화 상담을 얼마나 잘 해내는지 재기 위해 만든 한국어 음성 상담 벤치마크 τ-VALF를 소개합니다. Sierra의 τ-Voice(텍스트 업무 과제를 음성으로 확장해 최종 DB 상태로 채점)를 참고했지만, 영어·고정 도메인·가상 시계 방식을 그대로 쓸 수 없어 한국어, VoiceALF 시스템 전체, 실제 SIP 통화 기반으로 새로 구성했습니다.
- 주목할 point: 고객 시뮬레이터가 SIP로 실제 전화를 걸고, VoiceALF는 운영과 같은 규칙·지식·Task로 상담하며 도구 호출은 고객사별 mock API/DB로 연결됩니다. 가상 시계 대신 필요한 지점에서만 턴 타이머를 멈추는 "제한된 pause"를 쓰고, pause를 뺀 타임라인으로 실제 체감 지연을 측정합니다. 합성 고객사 8곳(Easy 5, Hard 3)에 108문제(GENERAL·RAG·TASK·ESCALATION), Nemotron-Personas-Korea 기반 19–86세 페르소나를 썼고, 업무는 최종 DB 상태로, 대화 품질은 통화 기록으로 따로 채점합니다. 구체적 점수는 내부 지침상 공개하지 않았습니다.
- keyword: #VoiceAgent #벤치마크 #STT #SIP #LLM평가 #음성상담

## [Forge 앱 E2E 테스트 자동화: 간단한 게시판 앱으로 Playwright 적용하기](https://tech.osci.kr/forge-app-e2e-test-playwright/)
- 회사: 오픈소스컨설팅
- 본문 요약: Atlassian Forge로 만든 Jira 앱을 배포할 때마다 화면을 일일이 눌러 확인하던 작업을 Playwright E2E 테스트로 자동화한 실습 글입니다. Jira 앱 메뉴에서 열리는 `jira:globalPage` 모듈에 Custom UI(React, Atlaskit)로 게시판을 만들고 Forge KVS에 글을 저장한 뒤, 배포된 앱을 실제 브라우저에서 검증하는 테스트를 작성합니다. 마지막으로 Bitbucket Pipelines에 연결해 main push(또는 `npm run release` 한 번)로 빌드 → 배포 → 테스트가 이어지게 했습니다.
- 주목할 point: Custom UI 화면은 Jira 페이지 안의 iframe으로 뜨기 때문에 테스트 코드에서 이를 고려해야 한다는 점을 미리 짚습니다. 2단계 인증이 켜진 계정은 자동 로그인이 막히므로 개발 사이트 전용 테스트 계정을 권하고, 테스트 작성이 어렵다면 Playwright codegen으로 "글 쓰고 새로고침해도 남아 있는지" 같은 간단한 시나리오부터 시작하라고 조언합니다.
- keyword: #Playwright #E2E테스트 #AtlassianForge #Jira #BitbucketPipelines #CI

## [AI를 만드는 회사는 AI를 어떻게 쓸까? | 파수 AI 사내 공유 게시판 이야기](https://medium.com/@fasoo.marcom/ai%EB%A5%BC-%EB%A7%8C%EB%93%9C%EB%8A%94-%ED%9A%8C%EC%82%AC%EB%8A%94-ai%EB%A5%BC-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%93%B8%EA%B9%8C-%ED%8C%8C%EC%88%98-ai-%EC%82%AC%EB%82%B4-%EA%B3%B5%EC%9C%A0-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EC%9D%B4%EC%95%BC%EA%B8%B0-65db70ba6f62)
- 회사: 파수 AI
- 본문 요약: (원문 사이트(Medium)가 403을 반환해 원문 확인 불가 — velopers 요약 기반) 사내 AI 활용 게시판과 사용 규정으로 안전한 생성형 AI 활용 문화를 만든 사례를 소개한 글입니다. 명세 우선 개발, AI 리뷰, 슬롭스쿼팅 대응 체크리스트를 공유했습니다.
- 주목할 point: 원문 확인 불가로 세부 내용은 확인하지 못했습니다. 요약 기준으로는 AI가 지어낸 패키지 이름을 노린 공격(슬롭스쿼팅)에 대한 체크리스트를 사내 규정에 포함했다는 점이 눈에 띕니다.
- keyword: #생성형AI #AI활용문화 #사내규정 #슬롭스쿼팅 #AI리뷰

## [대용량 사진·영상, 아직도 메신저로 보내고 계신가요?](https://techblog.ahnlabcloudmate.com/blog-drive-secure-file-sharing/)
- 회사: 클라우드메이트
- 본문 요약: 유치원·어린이집처럼 고화질 사진·영상을 외부(학부모)에 자주 보내야 하는 곳을 위한 네이버웍스 드라이브 활용 가이드입니다. 메신저 전송 시 화질 저하, 링크 유출 우려, 무료 클라우드 용량 부족, 수신 여부 일일이 확인 같은 문제를 짚고, 웨딩 스튜디오·영상 프로덕션·병원·인테리어 사무소 등에도 같은 방식이 맞는다고 설명합니다.
- 주목할 point: 공유 링크에 '보안 OTP'를 켜면 받는 사람이 회원가입 없이 메일 주소를 입력하고 그 메일로 온 인증번호(5분 유효)를 넣어야 파일이 열립니다. 링크 유효기간을 함께 설정해 정한 기간만 열리게 하고, 활동 기록과 링크 히스토리로 누가 언제 접속·다운로드했는지 확인해 분쟁 예방 근거로 삼을 수 있습니다. 기술 심화보다는 제품 활용 안내 성격의 글입니다.
- keyword: #네이버웍스 #파일공유 #보안 #OTP #개인정보 #cloud

## [컴업 2026에 등장한 어피닛… 인도의 위상이 더 커졌습니다](https://blog.afinit.com/컴업-2026에-등장한-어피닛-인도의-위상이-더-커졌습니다-436983)
- 회사: 밸런스히어로(어피닛)
- 본문 요약: 55개국, 460여 개 기업·기관이 참여한 컴업(COMEUP) 2026 현장 후기입니다. 전시장 입구에 인도관이 크게 자리 잡을 만큼 인도 시장의 위상이 커졌다고 전하고, 메인 무대 Future Talk 세션 '인도에서 증명하고 세계로: AI로 다시 쓰는 금융의 공식'에서 이철원 대표가 인도 금융 플랫폼 트루밸런스와 자체 대안신용평가시스템(ACS)을 소개한 내용을 정리했습니다.
- 주목할 point: 전통 금융 이력이 없는 인도 사용자를 위해, 동의받은 스마트폰 활동 데이터를 AI·NLP로 분석해 신용을 산출하고, 대출 승인 예측·맞춤 상품 추천·리스크 관리에도 AI를 넣고 있다고 밝혔습니다. 인도에서 검증한 모델을 베트남·인도네시아 등 다른 신흥국으로 넓히는 중이며, 함께 나온 BASIC Home Loan CEO는 주마다 언어·세제가 다른 인도 시장의 마이크로 현지화를 강조했습니다. 기술 상세보다는 행사·사업 소개 글입니다.
- keyword: #컴업2026 #대안신용평가 #핀테크 #금융포용 #인도 #NLP
