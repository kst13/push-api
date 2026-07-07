# UOW-001 NFR Requirements

## Scope

이 문서는 UOW-001 장비토큰 등록과 로그인 컨텍스트의 비기능 요구사항을 정의한다. 대상 기능은 `POST /v2/register`, JWT 검증, JWKS 조회, `TB_EQUP_TOKEN` upsert, anonymous 상태 전이, 민감정보 보호, 관측성 이벤트 생성이다.

## Confirmed NFR Decisions

| 항목 | 결정 |
|---|---|
| 응답 시간 | p95 500ms 이하. JWKS cache hit와 DB 정상 상태 기준 |
| 초기 처리량 | 초당 200 requests 기준 |
| JWKS timeout | 3초 |
| JWKS cache TTL | 60분 |
| JWKS provider 장애 시 fallback | provider 장애, cache miss, refresh 실패 시 stale key fallback 없이 safe error |
| rate limiting | IP 기준 분당 60 requests |
| JWT 라이브러리 | Nimbus JOSE JWT 직접 사용 |
| PBT framework | jqwik |
| 민감 식별자 운영 진단 | 로그와 응답에 원문 금지. 필요 시 서버 내부 일회성 masking만 허용 |
| DB upsert 방식 | JPA repository transaction 안에서 find-by-token 후 insert/update 분기 |
| metric 범위 | request count, latency, validation failure, JWT failure, DB failure |

## Performance Requirements

| Requirement ID | 요구사항 | 측정 기준 |
|---|---|---|
| UOW001-NFR-PERF-001 | `POST /v2/register`는 정상 DB와 JWKS cache hit 조건에서 p95 500ms 이하로 응답해야 한다. | API latency histogram |
| UOW001-NFR-PERF-002 | 초기 설계 처리량은 초당 200 requests를 기준으로 한다. | load test target |
| UOW001-NFR-PERF-003 | JWT 검증은 JWKS cache hit를 우선 경로로 삼아야 한다. | JWKS cache hit ratio |
| UOW001-NFR-PERF-004 | DB transaction에는 JWKS HTTP 조회를 포함하지 않는다. | transaction boundary review |

## Scalability Requirements

| Requirement ID | 요구사항 | 근거 |
|---|---|---|
| UOW001-NFR-SCALE-001 | application service는 stateless하게 유지한다. | horizontal scaling 가능 |
| UOW001-NFR-SCALE-002 | `TOKEN_CN` unique index와 `USER_ID`, `EQUP_ENBL_YN`, `PLTF_CD` index를 활용한다. | token upsert와 UOW-002 대상 조회 지원 |
| UOW001-NFR-SCALE-003 | IP 기준 분당 60 requests rate limit을 적용할 수 있어야 한다. | 공개 성격 API abuse 완화 |
| UOW001-NFR-SCALE-004 | rate limit 저장소 또는 gateway 적용 방식은 Infrastructure Design에서 확정한다. | 구현 위치 분리 |

## Availability and Resiliency Requirements

| Requirement ID | 요구사항 | 실패 시 동작 |
|---|---|---|
| UOW001-NFR-REL-001 | JWKS HTTP 조회 timeout은 3초로 제한한다. | safe error, DB 변경 없음 |
| UOW001-NFR-REL-002 | JWKS cache TTL은 60분이다. | TTL 내 key만 정상 경로에서 사용 |
| UOW001-NFR-REL-003 | JWKS provider 장애, cache miss, refresh 실패 시 stale key fallback을 사용하지 않는다. | safe error, DB 변경 없음 |
| UOW001-NFR-REL-004 | JWT 검증 실패, 만료, issuer 또는 audience 불일치 시 DB 변경을 하지 않는다. | safe error |
| UOW001-NFR-REL-005 | DB upsert 실패 시 transaction rollback 후 safe error를 반환한다. | partial context 저장 방지 |
| UOW001-NFR-REL-006 | JPA find-by-token 후 insert/update 방식은 `TOKEN_CN` unique 충돌을 처리해야 한다. | 충돌 시 재조회 후 갱신 또는 안전한 재시도 |
| UOW001-NFR-REL-007 | 같은 `TOKEN_CN`에 대한 동시 요청은 마지막 commit 결과를 최종 상태로 둔다. | Functional Design state transition 유지 |

## Security Requirements

| Requirement ID | 요구사항 | 관련 규칙 |
|---|---|---|
| UOW001-NFR-SEC-001 | 모든 API 입력은 type, length, format allowlist로 검증한다. | SECURITY-05 |
| UOW001-NFR-SEC-002 | JWT는 signature, issuer, audience, expiration, not-before를 서버에서 검증한다. | SECURITY-08 |
| UOW001-NFR-SEC-003 | raw JWT, FCM token 원문, 사용자 ID, 거래처 ID는 로그와 응답에 남기지 않는다. | SECURITY-03 |
| UOW001-NFR-SEC-004 | 운영 진단에는 원문 대신 correlation ID와 필요한 경우 서버 내부 일회성 masking만 사용한다. | SECURITY-03 |
| UOW001-NFR-SEC-005 | `v2/register`에는 IP 기준 분당 60 requests rate limit을 적용할 수 있어야 한다. | SECURITY-11 |
| UOW001-NFR-SEC-006 | 오류 응답은 stack trace, DB 오류 세부, 내부 경로를 노출하지 않는다. | SECURITY-15 |
| UOW001-NFR-SEC-007 | DB connection은 운영 환경에서 TLS를 사용하고 저장소 암호화를 전제로 한다. | SECURITY-01 |

## Observability Requirements

| Requirement ID | Metric or Event | 설명 |
|---|---|---|
| UOW001-NFR-OBS-001 | `push.register.request.count` | `v2/register` 요청 수 |
| UOW001-NFR-OBS-002 | `push.register.latency` | p95 500ms 목표 측정 |
| UOW001-NFR-OBS-003 | `push.register.validation.failure.count` | 입력 검증 실패 수 |
| UOW001-NFR-OBS-004 | `push.register.jwt.failure.count` | JWT 검증 실패, 만료, issuer/audience 불일치 |
| UOW001-NFR-OBS-005 | `push.register.db.failure.count` | DB upsert 실패 수 |
| UOW001-NFR-OBS-006 | structured log event | correlation ID, logical result, platform, failure category 포함 |

UOW-001은 기본 metric만 직접 요구한다. token state transition 상세 metric은 UOW-004에서 통합 관측성 설계 시 확장할 수 있다.

## Testability Requirements

| Requirement ID | 요구사항 | 근거 |
|---|---|---|
| UOW001-NFR-TEST-001 | 장비토큰 등록과 로그인 컨텍스트 갱신은 example-based test와 PBT를 모두 포함한다. | NFR-003 |
| UOW001-NFR-TEST-002 | jqwik을 Java PBT framework로 사용한다. | PBT-09 |
| UOW001-NFR-TEST-003 | jqwik property는 custom generator, shrinking, seed 재현성을 사용해야 한다. | PBT-07, PBT-08, PBT-09 |
| UOW001-NFR-TEST-004 | PBT 대상은 token upsert invariant, anonymous transition invariant, invalid JWT no-write invariant, MFA mapping invariant, platform domain invariant이다. | Functional Design |
| UOW001-NFR-TEST-005 | critical path는 PBT만으로 검증하지 않고 example-based test를 함께 둔다. | PBT-10 |

## Maintainability Requirements

| Requirement ID | 요구사항 |
|---|---|
| UOW001-NFR-MAINT-001 | JWT 검증, claim mapping, token context state transition, persistence adapter를 분리한다. |
| UOW001-NFR-MAINT-002 | Nimbus JOSE JWT 사용은 infrastructure adapter에 캡슐화한다. |
| UOW001-NFR-MAINT-003 | `TB_EQUP_TOKEN` 추가 컬럼은 migration 또는 DDL 문서로 관리한다. |
| UOW001-NFR-MAINT-004 | JPA find/update upsert 구현은 unique 충돌 처리 정책을 테스트로 고정한다. |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | input validation, JWT server validation, rate limiting, safe error, 민감정보 미로깅 요구사항을 명시했다. |
| 속성 기반 테스트 | Compliant | PBT-09에 따라 jqwik을 선택했고 generator, shrinking, seed 재현성 요구사항을 포함했다. |
| 복원력 | Compliant | JWKS timeout/cache, stale key 금지, DB rollback, metric 요구사항을 명시했다. |

차단 항목: 없음.
