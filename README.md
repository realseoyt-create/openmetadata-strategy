# TSS Data Context Platform — OpenMetadata 도입 전략

> Test기술팀 TSS 셀의 AX(AI Transformation) 전략 하위 이니셔티브.
> Oracle 서버 전환을 계기로 흩어진 데이터 자산(Oracle, ELT 서버 산출물, Data Lake)에
> **단일 메타데이터 컨텍스트 레이어**를 구축하고, 이를 SKILL.md 하네스를 통해
> AI Agent가 직접 조회 가능한 형태로 연결한다.

---

## 1. 배경 (Why now)

- Oracle 서버 마이그레이션으로 커넥션·스키마 정보를 어차피 재정리해야 하는 시점 → 카탈로그 온보딩 비용 최소화
- ELT는 별도 서버에서 서빙 중이라, Oracle 원본과 ELT 산출물 사이의 연결고리가 사람 머릿속·코드에만 존재
- 현재 PCP(변경관리) 프로세스는 승인 후 실제 운영 영향을 추적하는 피드백 루프가 없음
- TSS AX 전략의 4개 축 중 (1) SKILL.md 하네스 + Data Lake 통합, (4) AI Ready Data 분류(50% ingestion 목표)와 직접 연결되는 인프라

## 2. 목표

1. Oracle → ELT → Data Lake로 이어지는 데이터 자산의 **가시성**과 **계보(lineage)** 확보
2. 사람이 등록하지 않아도 **매일 자동 갱신**되는 카탈로그
3. AI Agent(Claude Code 등)가 스키마·설명·계보를 **스스로 조회**할 수 있는 SKILL.md 인터페이스 제공
4. 품질 검증 결과가 카탈로그에 누적되어, Agent가 데이터를 추천할 때 **신뢰도 근거**로 활용

## 3. 참고 사례

네이버 D2 발표에서 소개된 OpenMetadata 활용 아키텍처를 참고했다. 핵심은 카탈로그를 조회 도구로
끝내지 않고 **AI Agent가 참조하는 컨텍스트 레이어**로 확장한 점이다:

- 다중 소스(Hive/Iceberg/OpenSearch/REST API/파이프라인)를 스케줄러로 매일 자동 수집
- 데이터 품질 검증 결과를 카탈로그에 자동 누적 → Agent가 신뢰 등급과 함께 추천
- SKILL.md로 Agent용 SDK 사용법을 문서화 → 코드 작성 전에 Agent가 스스로 컨텍스트 조회
- LLM이 테이블 설명 초안을 생성하고 사람은 검수만 수행 → 작업 시간 대폭 단축

자세한 벤치마킹 노트는 `docs/benchmark-notes.md` 참고.

## 4. 아키텍처 (TSS 적용안)

```
[Sources]              [Ingestion]        [OpenMetadata]           [Quality]           [Interface]
Oracle (신규 서버)  →   스케줄 수집    →    Catalog                  Profiler/품질   →   OM UI (사람)
ELT 서버 산출물          (주기: 일 1회)      Description              검증 결과 누적      SKILL.md (Agent)
Data Lake                                  Lineage                  신뢰 등급 부여      REST API (Agent)
                                            Tags / Owner
```

- **Ingestion**: OpenMetadata Oracle 커넥터(python-oracledb 기반, 12c~21c 지원)로 read-only 계정을 통해 스키마 수집. 컨테이너는 ELT 서버와 물리적으로 분리 가능.
- **Lineage**: 1단계는 Oracle → ELT 산출물 테이블 단위 연결부터. dbt 기반이면 manifest.json/catalog.json 연동으로 자동화 가능.
- **SKILL.md**: search_tables, get_table, get_lineage 등 OpenMetadata SDK 사용법을 SKILL.md로 문서화 — 기존 Claude Code SKILL.md 하네스 전략과 동일 패턴.

## 5. 단계별 로드맵

| 단계 | 내용 | 산출물 |
|---|---|---|
| 0. POC | 별도 VM에 Docker Compose로 OpenMetadata 기동, Oracle 신규 서버 1개 스키마 대상 ingestion 검증 | 동작하는 카탈로그, 뷰 스키마 이슈 여부 확인 |
| 1. 자산 Context Platform 구축 | Oracle + ELT 산출물 전체 스키마 카탈로그화, 매일 자동 갱신 | 카탈로그 커버리지 리포트 |
| 2. Lineage 그리기 | Oracle → ELT → (필요 시 Data Lake)까지 테이블 단위 계보 연결 | Lineage 그래프 |
| 3. 품질 게이트 | Profiler/검증 규칙 설정, 결과를 카탈로그에 누적 | 품질 대시보드 |
| 4. Agent 인터페이스 강화 | SKILL.md 작성 및 팀 공유, Description 자동 초안 생성 파이프라인 | SKILL.md, PR 기반 검수 워크플로 |
| 5. 운영 전환 | POC 검증 후 Kubernetes/Helm 기반 운영 배포로 전환 | 운영 배포본 |

## 6. PCP(변경관리)와의 연계 (탐색 과제)

현재 PCP는 Excel 기반 검증 결과 기록에 그치고, 승인 후 운영 영향을 추적하지 않는다.
OpenMetadata의 lineage + 변경 이력을 PCP 근거자료로 활용할 수 있는지는 별도 검토가 필요한
후속 과제로 남겨둔다 (본 저장소 범위 밖).

## 7. 리스크 / 확인 필요 사항

- Oracle 뷰가 많은 스키마는 ALL_VIEWS.TEXT(LONG 컬럼) 제약으로 schemaDefinition이 비어 나올 수 있음 → 뷰 의존도가 높으면 사전 검증 필요
- Ingestion 계정은 CREATE SESSION + SELECT_CATALOG_ROLE 최소 권한으로 PCP 사전 등록 대상
- 운영 규모(사용자 수, 자산 수)가 커지면 메타데이터 저장소는 MySQL보다 Postgres, 검색엔진은 전용 Elasticsearch 인스턴스 권장 (커뮤니티 운영 사례 기준)

## 8. 저장소 구성

```
.
├── README.md
└── docs/
    └── benchmark-notes.md
```

## 9. 다음 액션

- [ ] POC용 VM 확보 및 Docker Compose 기동
- [ ] Oracle read-only 계정 PCP 사전 등록
- [ ] 1개 스키마 대상 ingestion 1회 실행 및 뷰 이슈 확인
- [ ] TSS 내부 데모 및 AI Ready Data 프레임워크 연결 논의
