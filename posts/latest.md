<!-- 이 파일은 posts/2026-12-26.md의 사본입니다. 자동 생성됨. -->
# 2026-12-26 기술 블로그 모음

## [콘솔에서 코드로, 원본에서 지표까지: 사내 데이터 시스템 구축기](https://boostbrothers.github.io/2026-12-20-snowflake-data-system-rebuild/)
- 회사: 비브로스
- 본문 요약: 비브로스 DevOps팀 데이터 엔지니어가 콘솔 중심으로 관리되던 Snowflake 데이터 시스템을 두 단계에 걸쳐 재구축한 기록입니다. Phase 1에서는 Snowflake 객체·dbt·데이터 컨트랙트·문서를 하나의 DataOps 레포로 모아 PR 기반 순차 배포를 만들고, Kafka→S3→External Table 경유 적재를 Snowpipe Streaming 직접 적재(append-only 변경 로그 + 최신 상태 테이블)로 바꿨습니다. 변환은 dbt DAG로 옮긴 뒤 외부 러너 장애를 계기로 dbt Projects on Snowflake로 전환해 원본 갱신 Task 완료 후(AFTER) dbt가 돌도록 했고, 작업 실패·dbt 테스트·신선도·데이터 컨트랙트·지표 이상 감지를 SEV1~3 등급 Slack 알림으로 묶었으며, 용도별 웨어하우스 분리와 4겹 개인정보 방어선을 적용했습니다. Phase 2에서는 공통/도메인 마트, 병원·유저 마스터 테이블, Snowflake Semantic View로 지표 계산식을 고정해 사람과 AI(똑쿼리)가 같은 숫자를 보게 하고, 런북·ADR 문서화와 Grafana 비용·통합 파이프라인 대시보드를 구축했습니다.
- 주목할 point: 같은 "진료완료 건수"가 컬럼 선택에 따라 3.3배, 스냅샷 지표인 구독자 수를 기간 합산해 31배까지 어긋났던 실제 사례를 Semantic View 규칙으로 고정한 점, 그리고 대시보드가 웨어하우스를 깨우지 않도록 적재로 이미 깨어 있을 때만 스냅샷을 읽는 자체 exporter를 만든 점이 인상적입니다. 1인 데이터 엔지니어 체제의 운영 지식을 레포 안 정책·런북·ADR로 옮겨 에이전트 자동화 기반으로 삼은 접근도 참고할 만합니다.
- keyword: #Snowflake #dbt #DataOps #SnowpipeStreaming #SemanticLayer #데이터품질 #Grafana #Kafka
