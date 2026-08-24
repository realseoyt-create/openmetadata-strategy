# 벤치마킹 노트 — 네이버 D2 OpenMetadata 활용 사례

본 문서는 발표 내용을 TSS 상황에 맞게 재구성한 요약이며, 원문을 그대로 옮기지 않고
관찰된 아키텍처 패턴 위주로 정리했다.

## 핵심 구조 5단계

1. **Sources** — Hive, Iceberg, OpenSearch, REST API, 파이프라인(Argo) 등 다양한 소스
2. **Ingestion** — 스케줄러(Argo CronWorkflow)로 매일 특정 시간대에 커넥터별 순차 수집, 커넥터 단위로 장애 격리
3. **OpenMetadata (중심)** — Catalog / Description / Lineage / Profile·Quality / Tags·Owner를 한 곳에 축적
4. **Serve** — 축적된 메타데이터를 UI, 자연어 조회, REST API, SKILL.md 형태로 제공
5. **Interface** — 사람은 UI로, AI Agent는 REST API·SKILL.md로 동일한 컨텍스트에 접근

## 인상적이었던 설계 포인트

- **자동 갱신 규모**: 300개 이상의 자산이 사람 개입 없이 매일 자동으로 갱신됨
- **품질 검증 = 컨텍스트**: 완전성/유일성/분포·범위/참조무결성 4가지 체크를 전체 엔티티에 적용하고, 결과를 카탈로그에 자동 누적해 Agent 추천의 신뢰도 근거로 활용
- **SKILL.md의 역할**: Agent가 코드를 작성하기 전에 스스로 스키마·계보·설명을 조회하도록 만드는 진입점. 팀 위키에 공유해 팀원 전체가 동일한 환경에서 Agent를 사용하도록 표준화
- **Description 생성 파이프라인**: 테이블 발견(자동) → LLM 초안 생성(자동) → PR 검수(사람) → 카탈로그 반영(자동). 사람의 역할이 작성자에서 검수자로 바뀌며 작업 시간 대폭 단축
- **로드맵 우선순위**: "자산 Context Platform 구축 → Lineage 그리기 → 품질 게이트 → Agent 인터페이스 강화" 순서로 진행

## TSS에 그대로 가져올 수 있는 부분

- SKILL.md를 Agent의 데이터 조회 진입점으로 삼는 패턴 → 기존 Claude Code SKILL.md 하네스 전략과 설계 철학 동일
- Description 자동 초안 + PR 검수 흐름 → PCP의 검증 결과 기록에 준하는 감사 추적으로 확장 가능성
- 품질 검증 결과가 곧 컨텍스트라는 프레이밍 → PCP의 사후 피드백 루프 공백을 메울 방향성 참고

## TSS와 다른 조건 (그대로 적용 어려운 부분)

- 빅데이터 스택(Hive/Iceberg) 중심 사례 — Oracle RDBMS는 커넥터 성숙도는 높으나 뷰 스키마 이슈 등 별도 검증 필요
- Argo 기반 스케줄링은 해당 팀의 기존 인프라 전제 — TSS 환경에 맞는 대체재 확인 필요
- column-level lineage, RBAC 거버넌스는 해당 팀도 아직 로드맵(남은 과제) 단계
