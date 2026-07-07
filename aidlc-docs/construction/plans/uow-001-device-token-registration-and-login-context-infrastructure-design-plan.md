# UOW-001 Infrastructure Design 계획

## 단위 정보

| 항목 | 내용 |
|---|---|
| Unit | UOW-001. 장비토큰 등록과 로그인 컨텍스트 |
| Construction Stage | Infrastructure Design |
| 선행 단계 | NFR Design 승인 완료 |
| 주요 API | `POST /v2/register` |
| 주요 logical component | `RegisterRateLimitFilter`, `JwksSharedCache`, `JwksProviderClient`, `DeviceTokenRepository`, `RegisterReadinessContributor` |

## 설계 입력 요약

UOW-001 NFR Design에서 다음 logical infrastructure 요구가 확정되었다.

- `JwksSharedCache`는 Redis 같은 shared cache를 사용한다.
- JWKS provider 조회는 3초 timeout, 짧은 retry 1회, stale fallback 없음이다.
- rate limiting은 application filter/interceptor에서 IP 기준 분당 60 requests로 처리한다.
- rate limit counter 저장소는 Infrastructure Design에서 확정한다.
- DB는 MariaDB 또는 MySQL이며 `TB_EQUP_TOKEN`에 추가 컬럼을 적용해야 한다.
- 운영 환경에서는 DB TLS, 저장소 암호화, access logging, structured log 중앙화를 전제로 한다.
- workload target은 single-region, multi-zone이며 cross-region DR은 범위 밖이다.
- CI/CD tool은 Jenkins이고 deployment style은 direct/in-place 위험 수용이다.

## 계획 체크리스트

- [x] Functional Design 산출물을 검토한다.
- [x] NFR Requirements 산출물을 검토한다.
- [x] NFR Design 산출물을 검토한다.
- [x] Infrastructure Design 규칙을 검토한다.
- [x] enabled extension 적용 범위를 확인한다.
- [x] Infrastructure Design 불확실성을 식별한다.
- [ ] 아래 질문의 모든 `[Answer]:` 값을 수집한다.
- [ ] 답변의 누락, 모순, 모호성을 분석한다.
- [ ] 필요 시 clarification question 파일을 생성한다.
- [ ] `infrastructure-design.md`를 생성한다.
- [ ] `deployment-architecture.md`를 생성한다.
- [ ] shared infrastructure가 확정되면 `aidlc-docs/construction/shared-infrastructure.md`를 생성한다.
- [ ] 보안, 속성 기반 테스트, 복원력 extension compliance를 검증한다.
- [ ] Infrastructure Design 완료 메시지를 표준 2-option 형식으로 제시한다.

## 질문

다음 질문에 각 항목의 문자만 `[Answer]:` 뒤에 입력해 주세요. 선택지와 다른 기준이 필요하면 마지막 `X`를 선택하고 설명을 적어 주세요.

## Question 1
운영 배포 환경은 어떤 계열로 설계할까요?

A) AWS managed services 중심. 예: ALB, ECS/Fargate 또는 EC2, RDS MariaDB, ElastiCache Redis, CloudWatch.

B) Kubernetes 또는 on-prem container platform 중심. 예: Ingress/Nginx, Spring Boot pods, MariaDB cluster, Redis cluster, Prometheus/Grafana/ELK.

C) VM 기반 직접 배포 중심. 예: Nginx 또는 L4, Linux service 또는 Docker Compose, MariaDB, Redis, Jenkins direct deployment.

X) Other (please describe after [Answer]: tag below)

[Answer]: X Docker 사용

## Question 2
UOW-001 push API 서버의 운영 compute HA 기준은 어떻게 둘까요?

A) 단일 리전 multi-zone에 최소 2개 instance 또는 task를 둔다.

B) 단일 리전 multi-zone에 autoscaling group을 둔다. 예: minimum 2, maximum은 Infrastructure Design에서 산정.

C) 초기 운영은 단일 instance로 시작하고, multi-zone은 후속 확장으로 둔다.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 3
MariaDB/MySQL 인프라는 어떻게 매핑할까요?

A) managed DB를 사용하고 multi-zone 또는 multi-AZ, storage encryption, TLS connection을 적용한다.

B) 기존 사내 MariaDB cluster를 사용한다. TLS, backup, HA는 기존 표준을 따른다.

C) self-managed MariaDB를 사용한다. HA, backup, encryption 설정은 Infrastructure Design에서 정의한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 4
Redis shared cache는 어떤 인프라로 매핑할까요?

A) managed Redis를 사용하고 TLS, auth, multi-zone 또는 replication을 적용한다.

B) 기존 사내 Redis cluster를 사용한다. TLS/auth/HA는 기존 표준을 따른다.

C) self-managed Redis를 사용한다. HA, TLS, auth, persistence 정책을 Infrastructure Design에서 정의한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 5
rate limit counter 저장소는 무엇을 사용할까요?

A) Redis shared cache를 함께 사용한다. IP별 counter를 Redis TTL key로 저장한다.

B) application instance local memory를 사용한다. multi-instance 환경에서 global limit은 보장하지 않는다.

C) 별도 gateway 또는 reverse proxy rate limit 기능을 저장소로 사용하고, application filter는 표준 오류만 처리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
외부 진입 networking과 TLS termination은 어디에서 처리할까요?

A) public load balancer 또는 reverse proxy에서 TLS termination을 처리하고 application은 내부 TLS 또는 private network로 연결된다.

B) application instance가 직접 TLS termination을 처리한다.

C) 기존 API gateway 또는 ingress 표준을 따른다. `[Answer]:` 뒤에 표준 이름을 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 7
load balancer 또는 routing health check는 어떤 endpoint에 연결할까요?

A) readiness endpoint에 연결한다. DB와 JWKS valid cache/provider 조건을 반영한다.

B) shallow health endpoint에 연결하고 readiness는 관측용으로만 둔다.

C) 기존 운영 표준 health endpoint를 사용한다. `[Answer]:` 뒤에 endpoint를 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 8
secret과 configuration 관리는 어떻게 할까요?

A) cloud 또는 platform secrets manager를 사용한다. DB credential, Redis credential, JWKS URL 등은 secret/config로 분리한다.

B) Jenkins credential과 deployment 환경변수를 사용한다.

C) 기존 사내 secret 관리 표준을 따른다. `[Answer]:` 뒤에 표준 이름 또는 위치를 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 

## Question 9
centralized logging과 metric backend는 무엇을 기준으로 설계할까요?

A) CloudWatch 같은 cloud-native logging/metric을 사용한다.

B) Prometheus/Grafana와 ELK 또는 OpenSearch 계열을 사용한다.

C) 기존 사내 observability platform을 사용한다. `[Answer]:` 뒤에 플랫폼 이름을 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 

## Question 10
DB schema 변경과 migration 관리는 어떻게 할까요?

A) Flyway 또는 Liquibase 같은 migration tool을 사용한다.

B) 수동 SQL migration 파일과 Jenkins 승인 절차로 관리한다.

C) 기존 DBA 변경 절차를 따른다. `[Answer]:` 뒤에 절차 이름 또는 담당 기준을 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 

## Question 11
UOW-001 인프라 구성은 shared infrastructure 문서로도 분리할까요?

A) 예. DB, Redis, load balancer, logging/metric, secret은 후속 UOW에서도 공유되므로 `shared-infrastructure.md`를 만든다.

B) 아니오. UOW-001 문서 안에만 인프라 매핑을 둔다.

C) Redis와 observability만 shared infrastructure로 분리하고 DB는 UOW별 문서에 둔다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 

## Question 12
direct/in-place 배포의 위험 수용은 Infrastructure Design에 어떻게 반영할까요?

A) Jenkins artifact version pinning, 이전 artifact 재배포 rollback, readiness check, manual approval gate를 명시한다.

B) 위험 수용만 문서화하고 rollback 상세는 Build and Test에서 다룬다.

C) direct/in-place 대신 rolling 또는 blue/green으로 변경한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 

## Extension Compliance Check

| Extension | 현재 상태 | Infrastructure Design 반영 방향 |
|---|---|---|
| 보안 | Compliant for planning | TLS, encryption, access logging, secret management, restrictive network, rate limiting storage를 질문에 포함했다. |
| 속성 기반 테스트 | N/A | Infrastructure Design은 PBT framework와 직접 관련이 없고, test execution은 Code Generation 및 Build/Test에서 반영한다. |
| 복원력 | Compliant for planning | single-region multi-zone, DB/Redis HA, health check, backup/migration, rollback을 질문에 포함했다. |

차단 항목: 없음.

## 다음 단계

사용자가 모든 `[Answer]:` 값을 채운 뒤 완료를 알리면, 답변을 검토하고 누락 또는 모호성이 없을 때 UOW-001 Infrastructure Design 산출물을 생성한다.
