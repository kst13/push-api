# UOW-001 NFR Design Patterns

## Scope

이 문서는 UOW-001 장비토큰 등록과 로그인 컨텍스트의 NFR 요구사항을 설계 패턴으로 반영한다. 대상은 `POST /v2/register`, JWT 검증, JWKS cache, rate limiting, JPA upsert, readiness, metric/log event contract이다.

## Confirmed Pattern Decisions

| 영역 | 결정 |
|---|---|
| JWKS cache | Redis 같은 shared cache를 사용하는 논리 컴포넌트 |
| JWKS resilience | timeout, TTL cache, short retry 1회. circuit breaker와 bulkhead는 사용하지 않음 |
| JWKS retry | cache miss 후 provider 조회 실패 시 1회 짧은 retry. 전체 provider 조회 시간은 3초 안에 제한 |
| JWKS stale fallback | 사용하지 않음 |
| Rate limiting | application filter/interceptor에서 IP 기준 분당 60 requests 적용 |
| DB unique 충돌 | insert unique violation 발생 시 재조회 후 update |
| DB pool 보호 | 기본 HikariCP pool 설정과 connection timeout 명시 |
| Readiness | 유효 JWKS cache가 있으면 up. 유효 cache가 없고 provider도 실패하면 down |
| 민감 식별자 로깅 | masking 표시도 사용하지 않고 correlation ID와 result category 중심으로 로깅 |
| Metric tags | `platform`, `resultCategory`, `failureCategory`까지만 허용 |
| UOW-004 event contract | event 이름과 필수 field만 전달 |

## Resilience Patterns

### JWKS Lookup Pattern

| Step | Pattern | 동작 |
|---|---|---|
| 1 | Shared cache lookup | `kid` 기준으로 Redis shared cache에서 JWKS key를 조회한다. |
| 2 | TTL validation | cache entry는 60분 TTL 안에서만 유효하다. |
| 3 | Provider fetch | cache miss 또는 만료 시 JWKS provider를 3초 timeout 안에서 호출한다. |
| 4 | Short retry | provider 조회 실패 시 1회 짧은 retry를 허용한다. 전체 provider 조회 시간은 3초 안에 제한한다. |
| 5 | Cache write | provider 조회 성공 시 shared cache에 key set을 저장한다. |
| 6 | Failure | cache miss, provider 실패, retry 실패가 겹치면 stale key를 사용하지 않고 safe error를 반환한다. |

Circuit breaker와 bulkhead는 UOW-001 NFR Design에서는 사용하지 않는다. 이유는 사용자 결정에 따라 timeout, TTL cache, safe error를 주요 failure containment로 사용하며, register 요청에서 JWKS provider 실패 시 fallback이 허용되지 않기 때문이다. 이 선택은 UOW-004 관측성 metric으로 재검토할 수 있다.

### DB Upsert Race Handling Pattern

| Step | Pattern | 동작 |
|---|---|---|
| 1 | Lookup | transaction 안에서 `TOKEN_CN`으로 기존 row를 조회한다. |
| 2 | Insert or update | row가 있으면 update, 없으면 insert를 시도한다. |
| 3 | Unique violation handling | 동시 신규 등록으로 insert unique violation이 발생하면 row를 재조회한다. |
| 4 | Recovery update | 재조회된 row에 최신 context를 update한다. |
| 5 | Rollback | 재조회 또는 update도 실패하면 transaction rollback 후 safe error를 반환한다. |

이 패턴은 Functional Design의 last commit wins 의미를 유지한다.

### Safe Error Pattern

| Failure | Safe behavior |
|---|---|
| 입력 검증 실패 | DB 변경 없이 400 계열 safe error |
| JWT signature 또는 claim 검증 실패 | DB 변경 없이 safe error |
| JWKS cache miss와 provider 실패 | DB 변경 없이 safe error |
| DB upsert 실패 | rollback 후 safe error |
| rate limit 초과 | DB와 JWT 검증 전에 rate limit error |

## Scalability Patterns

| Pattern | 설계 |
|---|---|
| Stateless application | register 처리 상태를 application memory에 보존하지 않는다. |
| Shared JWKS cache | 인스턴스 간 JWKS cache 중복 조회를 줄이기 위해 Redis 같은 shared cache를 논리 컴포넌트로 둔다. |
| Application rate limit filter | API 처리 전 IP 기준 분당 60 requests를 제한한다. |
| Indexed lookup | `TOKEN_CN` unique index를 upsert 기준으로 사용한다. |
| Low-cardinality metric tags | `platform`, `resultCategory`, `failureCategory`까지만 tag로 허용한다. |

Rate limit counter 저장소는 Infrastructure Design에서 확정한다. application filter/interceptor는 rate limit 판단의 논리 위치이며, 실제 저장소는 Redis, gateway local store, in-memory 등 배포 구조에 따라 매핑될 수 있다.

## Performance Patterns

| Pattern | 설계 |
|---|---|
| Cache-first JWT verification | JWKS cache hit를 우선 경로로 하여 p95 500ms 목표를 지원한다. |
| Transaction minimization | JWKS 조회와 JWT 검증은 DB transaction 전에 수행한다. |
| Single-row DB mutation | `TOKEN_CN` 기준 단일 row insert/update로 DB 작업 범위를 제한한다. |
| Bounded retry | JWKS retry는 1회로 제한하고 전체 provider 조회 시간을 3초 안에 둔다. |
| Hikari connection timeout | DB connection 대기 시간을 명시해 pool 고갈 시 빠르게 실패하게 한다. |

## Security Patterns

| Pattern | 설계 |
|---|---|
| Input allowlist | platform은 `Android`, `IOS`만 허용하고 token/app/lang 길이를 제한한다. |
| Fail closed JWT verification | JWT 검증 실패와 JWKS 실패는 로그인 컨텍스트를 저장하지 않는다. |
| No raw sensitive logging | JWT, FCM token, user ID, customer ID 원문을 로그와 응답에 남기지 않는다. |
| Minimal diagnostic logging | UOW-001에서는 masking 표시도 사용하지 않고 correlation ID, result category, failure category 중심으로 기록한다. |
| Rate limiting before work | rate limit filter는 controller 또는 application service 진입 전 단계에서 동작한다. |
| Safe error response | 오류 응답은 내부 경로, stack trace, DB 세부 정보를 노출하지 않는다. |

## Readiness and Health Pattern

| 상태 | Readiness |
|---|---|
| DB reachable and JWKS shared cache has valid key | up |
| DB reachable, JWKS cache miss, provider reachable | up after provider check succeeds |
| DB reachable, JWKS cache has valid key, provider temporarily unreachable | up |
| DB reachable, JWKS cache has no valid key, provider unreachable | down |
| DB unreachable | down |

Readiness는 serving 가능성을 표현한다. 유효한 JWKS key가 shared cache에 있으면 provider 일시 장애에도 JWT 검증이 가능하므로 readiness를 down으로 내리지 않는다. 유효 key가 없고 provider도 실패하면 신규 JWT 검증이 불가능하므로 readiness down과 safe error를 사용한다.

## Observability Pattern

### Metrics

| Metric | Type | Tags |
|---|---|---|
| `push.register.request.count` | counter | `platform`, `resultCategory` |
| `push.register.latency` | timer | `platform`, `resultCategory` |
| `push.register.validation.failure.count` | counter | `platform`, `failureCategory` |
| `push.register.jwt.failure.count` | counter | `platform`, `failureCategory` |
| `push.register.db.failure.count` | counter | `platform`, `failureCategory` |

### Event Contract to UOW-004

| Event | Required fields |
|---|---|
| `push.register.accepted` | `correlationId`, `platform`, `resultCategory` |
| `push.register.rejected` | `correlationId`, `platform`, `failureCategory` |
| `push.register.jwt_verification_failed` | `correlationId`, `platform`, `failureCategory` |
| `push.register.db_failed` | `correlationId`, `platform`, `failureCategory` |
| `push.register.rate_limited` | `correlationId`, `platform`, `failureCategory` |

UOW-001은 event 이름과 필수 field만 정의한다. alert threshold와 dashboard 구성은 UOW-004 또는 Infrastructure Design에서 확정한다.

## Testability Pattern

| Pattern | 적용 |
|---|---|
| deterministic policy component | `DeviceTokenContextManager`, `JwtClaimMapper`, upsert race handler를 테스트 가능한 경계로 분리한다. |
| jqwik property tests | token upsert, anonymous transition, invalid JWT no-write, MFA mapping, platform domain invariant를 검증한다. |
| controlled fake JWKS provider | timeout, cache miss, retry, provider failure 시나리오를 재현한다. |
| repository race test | unique violation 후 재조회/update path를 example test로 고정한다. |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | rate limit, fail closed JWT, no raw sensitive logging, safe error, low-cardinality tags를 패턴으로 반영했다. |
| 속성 기반 테스트 | Compliant | PBT 대상 컴포넌트와 jqwik property 적용 경계를 명시했다. |
| 복원력 | Compliant | JWKS timeout/cache/retry, no stale fallback, DB unique 충돌 복구, readiness 조건을 명시했다. |

차단 항목: 없음.
