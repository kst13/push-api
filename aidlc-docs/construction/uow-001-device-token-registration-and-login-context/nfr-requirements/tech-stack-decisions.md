# UOW-001 Tech Stack Decisions

## Decision Summary

| Decision Area | 선택 | 이유 |
|---|---|---|
| Application framework | Spring Boot | 기존 요구사항의 Java/Spring Boot/Gradle 결정 유지 |
| JWT implementation | Nimbus JOSE JWT 직접 사용 | JWT 검증 adapter를 명확히 분리하고 Spring Security Resource Server 의존 없이 `v2/register` nullable JWT 흐름을 제어 |
| PBT framework | jqwik | JUnit 5 통합, custom generator, shrinking, seed 재현성, stateful property test 지원 |
| Persistence approach | Spring Data JPA repository | domain/persistence 분리와 기존 Spring Boot stack 적합 |
| Upsert style | JPA transaction 안에서 find-by-token 후 insert/update | 사용자 결정 반영. unique 충돌 처리는 별도 재조회 또는 재시도로 보완 |
| Database | MariaDB 또는 MySQL | `schema.sql` 기준 MariaDB 호환 DDL 반영 |
| Observability | Micrometer style metric + structured logging | latency, request count, validation/JWT/DB failure metric 제공 |
| Rate limiting | IP 기준 분당 60 requests | `v2/register` abuse 완화. 구현 위치는 Infrastructure Design에서 확정 |

## JWT Verification Stack

| 항목 | 결정 |
|---|---|
| Library | Nimbus JOSE JWT |
| JWKS URL | 설정값으로 주입 |
| Timeout | 3초 |
| Cache TTL | 60분 |
| Stale key fallback | 사용하지 않음 |
| Failure behavior | safe error, DB 변경 없음 |
| Persistence | raw JWT, `iss`, `aud`, `jti` 미저장 |

### Rationale

`v2/register`는 API 자체 인증 토큰이 아니라 nullable login-context JWT를 입력으로 받는다. Spring Security Resource Server filter chain에 등록하기보다 Nimbus JOSE JWT를 infrastructure adapter에서 직접 사용하면 JWT가 없는 anonymous registration 흐름과 JWT가 있는 logged-in registration 흐름을 application service가 명확히 제어할 수 있다.

## Persistence Stack

| 항목 | 결정 |
|---|---|
| Repository style | Spring Data JPA |
| Transaction boundary | token lookup, insert/update, context update를 하나의 transaction으로 처리 |
| Upsert implementation | find-by-`TOKEN_CN` 후 insert/update 분기 |
| Race handling | unique constraint violation 시 기존 row 재조회 후 update 또는 제한된 재시도 |
| Required index | `TOKEN_CN` unique |
| Read model for UOW-002 | `USER_ID`, `EQUP_ENBL_YN`, `PLTF_CD`, `LOGIN_EXRN_DTM` 활용 |

### Risk and Mitigation

| Risk | 영향 | 완화 |
|---|---|---|
| find-then-insert race | 같은 `TOKEN_CN` 동시 신규 등록 시 unique 충돌 | unique violation catch 후 재조회와 update |
| JPA entity에 민감 field 노출 | log 또는 debug 출력 위험 | entity `toString`에 `TOKEN_CN`, user/customer id 원문 제외 |
| DB transaction 장기화 | latency 증가 | JWKS 조회는 transaction 전에 수행 |

## Testing Stack

| 항목 | 결정 |
|---|---|
| Unit test runner | JUnit 5 |
| PBT framework | jqwik |
| PBT requirements | custom generator, shrinking, seed 재현성 |
| Example tests | registration happy path, anonymous transition, invalid JWT no-write, inactive reactivation |
| Stateful PBT | registration sequence generator로 같은 token의 상태 전이 검증 |

### PBT Targets

| Property | jqwik generator |
|---|---|
| token upsert invariant | `RegistrationSequenceGenerator` |
| anonymous transition idempotence | `RegistrationSequenceGenerator` |
| invalid JWT no-write invariant | `InvalidJwtClaimsGenerator` |
| MFA mapping invariant | `ValidJwtClaimsGenerator` with varied `mfa` values |
| platform domain invariant | valid/invalid platform generator |

## Observability Stack

| 항목 | 결정 |
|---|---|
| Metrics | request count, latency, validation failure, JWT failure, DB failure |
| Logging | structured logging with correlation ID |
| Sensitive data policy | JWT, FCM token, user ID, customer ID 원문 금지 |
| Token diagnostics | 원문 저장 금지. 필요 시 서버 내부 일회성 masking만 허용 |
| Alerting ownership | UOW-004에서 통합 기준 확정 |

## Security Stack

| 항목 | 결정 |
|---|---|
| Input validation | controller DTO validation and allowlist |
| Rate limiting | IP 기준 분당 60 requests |
| Error handling | global safe error response |
| JWT failure | fail closed, DB no-write |
| DB connection | 운영 환경 TLS 전제 |
| Storage | 운영 환경 encryption at rest 전제 |

## Deferred Decisions

| 항목 | 후속 단계 | 이유 |
|---|---|---|
| Rate limiting 구현 위치 | Infrastructure Design | gateway, application filter, reverse proxy 중 배포 구조에 따라 결정 |
| DB TLS/encryption 구체 설정 | Infrastructure Design | 운영 DB 배치와 관리형 DB 여부에 따라 결정 |
| metric backend와 dashboard | UOW-004 및 Infrastructure Design | 관측성 통합 단위에서 결정 |
| exact dependency versions | Code Generation | Gradle dependency 작성 시 lock file과 함께 확정 |
| build/test CI seed logging | Build and Test | Jenkins test instruction에 반영 |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | JWT, validation, rate limiting, safe error, 민감정보 정책을 stack 결정에 반영했다. |
| 속성 기반 테스트 | Compliant | PBT-09에 따라 Java framework로 jqwik을 선택하고 요구 기능을 문서화했다. |
| 복원력 | Compliant | JWKS timeout/cache, no stale fallback, DB race mitigation, metric 요구사항을 stack 결정에 반영했다. |

차단 항목: 없음.
