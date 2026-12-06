<!-- 이 파일은 posts/2026-12-06.md의 사본입니다. 자동 생성됨. -->
# 2026-12-06 기술 블로그 모음

## [Amazon Bedrock AgentCore Runtime과 Kiro로 CloudWatch 알람에서 수정 PR 만들기까지 자동화하기](https://aws.amazon.com/ko/blogs/tech/create-incident-fix-pull-requests-with-amazon-bedrock-agentcore-and-kiro/)
- 회사: AWS
- 본문 요약: CloudWatch 알람이 울리면 EventBridge → SQS → Lambda를 거쳐 AgentCore Runtime에서 Kiro 에이전트를 실행하고, 워크로드 상태와 최근 배포 기록을 조사해 원인을 고치는 PR을 CodeCommit에 자동 생성하는 샘플을 소개합니다. kiro-agent-sdk(Python 비동기 라이브러리)가 Kiro CLI를 ACP로 호출하며, Collector·Writer·Reviewer·Fixer 역할로 조사·보고서 작성·근거 검토·수정을 나눕니다. ALB 헬스체크 경로를 `/health`에서 `/healthz`로 바꾼 커밋을 재현해, 알람 발생 약 5분 뒤 수정 PR이 생성되고 병합·배포 후 알람이 OK로 돌아오는 과정을 보여줍니다.
- 주목할 point: 역할별로 `can_use_tool`과 IAM 실행 역할을 분리해 Fixer는 `incident/` 브랜치에만 변경을 제안하고 main 변경·병합은 IAM으로 거부, 최종 병합은 사람이 하도록 설계했습니다. Reviewer가 근거 부족으로 세 번 통과시키지 않으면 PR 없이 종료하는 등 '파이프라인은 성공했지만 서비스는 실패한' 배포를 지표·커밋·변경 경로를 연결해 진단하는 구조가 핵심입니다.
- keyword: #AmazonBedrock #AgentCore #Kiro #CloudWatch #장애대응 #RCA #CodeCommit

## [AWS 환경에서 Physical AI 모델 구축하기 – (2) 모델 학습](https://aws.amazon.com/ko/blogs/tech/physical-ai-model-training/)
- 회사: AWS
- 본문 요약: Physical AI 시리즈 2부로, 로봇 정책 학습을 imitation learning(SFT)·RL·world model 관점에서 정리하고 VLM/VLA/WFM/WAM 모델 계열과 역할별 필요한 학습을 비교합니다. 공개 VLA를 내 로봇 시연(50~100개 이상)으로 LoRA→FFT 순서로 SFT하고, 부족하면 교정 데이터와 RL을 더하며, 보행·전신 제어는 시뮬레이션 RL로 학습하는 선택 기준을 제시합니다. 단계별 AWS 구성으로 pre-training은 SageMaker HyperPod+EFA+FSx for Lustre, post-training은 SageMaker AI Training Jobs, 카메라 렌더링 시뮬레이션 RL은 RT 코어가 있는 G 계열 인스턴스를 권장합니다.
- 주목할 point: LLM 학습과 달리 연속 액션 출력, 시뮬레이터 기반 학습, closed-loop 평가가 필요해 학습용 외에 시뮬레이션·평가용 GPU가 별도로 든다는 점, World model 예측은 길어질수록 오차가 누적되므로 실제 사용 길이로 검증해야 한다는 점을 강조합니다. Cosmos 3(SageMaker JumpStart 제공), HyperPod auto-resume·tiered checkpointing, SageMaker training plans·EC2 Capacity Blocks를 통한 GPU 용량 예약까지 다룹니다.
- keyword: #PhysicalAI #VLA #WorldModel #강화학습 #SageMakerHyperPod #로보틱스
