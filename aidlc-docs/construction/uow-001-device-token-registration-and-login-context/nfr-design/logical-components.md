# UOW-001 Logical Components

## Component Summary

| Component | Layer | Responsibility |
|---|---|---|
| `RegisterRateLimitFilter` | web | IP 기준 분당 60 requests 제한 |
| `DeviceTokenController` | web | request validation과 safe response mapping |
| `DeviceTokenRegistrationService` | application | register orchestration과 transaction boundary 조율 |
| `JwtVerificationAdapter` | infrastructure | Nimbus JOSE JWT 기반 signature/claim 검증 |
| `JwksSharedCache` | infrastructure | Redis 같은 shared cache에 JWKS key set 저장 |
| `JwksProviderClient` | infrastructure | JWKS provider HTTP 조회, 3초 timeout, 짧은 retry 1회 |
| `JwtClaimMapper` | domain | verified claims를 `LoginContext`로 변환 |
| `DeviceTokenContextManager` | domain | logged-in 또는 anonymous state transition 생성 |
| `DeviceTokenRepository` | infrastructure | JPA find-by-token insert/update와 unique 충돌 복구 |
| `RegisterMetricsRecorder` | observability | UOW-001 metric 기록 |
| `RegisterLogEventPublisher` | observability | UOW-004로 넘길 event contract 발행 |
| `RegisterReadinessContributor` | observability | DB와 JWKS cache/provider 상태 기반 readiness 판단 |
| `GlobalApiExceptionHandler` | web | safe error response |

## Request Path

| Step | Component | Responsibility |
|---|---|---|
| 1 | `RegisterRateLimitFilter` | IP rate limit을 먼저 평가한다. 초과 시 safe rate limit response를 반환한다. |
| 2 | `DeviceTokenController` | platform, FCM token, app version, language code, JWT 입력 형식을 검증한다. |
| 3 | `DeviceTokenRegistrationService` | JWT 존재 여부에 따라 logged-in 또는 anonymous flow를 선택한다. |
| 4 | `JwtVerificationAdapter` | JWT가 있으면 JWKS key를 사용해 검증한다. |
| 5 | `JwtClaimMapper` | 검증된 claim을 domain `LoginContext`로 변환한다. |
| 6 | `DeviceTokenContextManager` | 저장할 state transition을 만든다. |
| 7 | `DeviceTokenRepository` | `TOKEN_CN` 기준 row를 insert/update한다. |
| 8 | `RegisterMetricsRecorder` | request, latency, failure metric을 기록한다. |
| 9 | `RegisterLogEventPublisher` | correlation ID 중심 event를 발행한다. |
| 10 | `DeviceTokenController` | 장비토큰 ID, active 여부, login state, updatedAt, correlation ID를 반환한다. |

## `RegisterRateLimitFilter`

| Aspect | Design |
|---|---|
| Key | client IP |
| Limit | 분당 60 requests |
| Position | controller validation 전 |
| Storage | Infrastructure Design에서 확정 |
| Error | DB/JWT 처리 없이 safe rate limit response |
| Logging | correlation ID, result category, failure category만 기록 |

## `JwtVerificationAdapter`

| Aspect | Design |
|---|---|
| Library | Nimbus JOSE JWT |
| Input | nullable이 아닌 JWT string |
| Validation | signature, issuer, audience, expiration, not-before |
| Timeout source | `JwksProviderClient` 3초 |
| Cache source | `JwksSharedCache` |
| Output | `VerifiedJwtClaims` |
| Failure | safe error, DB 변경 없음 |

## `JwksSharedCache`

| Aspect | Design |
|---|---|
| Type | Redis 같은 shared cache |
| Key | JWKS URL 또는 issuer와 `kid` 조합 |
| TTL | 60분 |
| Stale fallback | 없음 |
| Read failure | cache miss처럼 취급하고 provider 조회로 이동 |
| Write failure | provider 조회가 성공했으면 JWT 검증은 진행하되 cache write failure metric 후보를 남긴다 |
| Sensitive data | public key material만 저장. JWT 원문 저장 금지 |

## `JwksProviderClient`

| Aspect | Design |
|---|---|
| Timeout | 전체 provider 조회 3초 이내 |
| Retry | 실패 시 짧은 retry 1회 |
| Backoff | 고정 짧은 delay. exponential backoff는 사용하지 않음 |
| Circuit breaker | 사용하지 않음 |
| Bulkhead | 사용하지 않음 |
| Failure | cache에도 유효 key가 없으면 safe error |

## `DeviceTokenRepository`

| Aspect | Design |
|---|---|
| Persistence | Spring Data JPA |
| Lookup | `TOKEN_CN` unique 기준 |
| Transaction | lookup, insert/update, context update를 하나의 transaction으로 처리 |
| New row | insert |
| Existing row | update |
| Unique violation | row 재조회 후 update |
| Pool protection | 기본 HikariCP pool 설정과 connection timeout 명시 |
| Sensitive data | entity `toString` 또는 log event에 `TOKEN_CN`, user ID, customer ID 원문 노출 금지 |

## `RegisterReadinessContributor`

| Dependency | Readiness logic |
|---|---|
| DB | DB unreachable이면 down |
| JWKS shared cache | 유효 key가 있으면 provider 일시 장애와 무관하게 up |
| JWKS provider | 유효 cache가 없을 때 provider 조회 성공이면 up |
| JWKS cache and provider | 유효 cache가 없고 provider도 실패하면 down |

이 component는 UOW-004의 health endpoint 통합 대상이다. UOW-001은 readiness 판단 규칙을 제공하고 endpoint 노출과 dashboard 구성은 UOW-004 및 Infrastructure Design에서 확정한다.

## Observability Components

### `RegisterMetricsRecorder`

| Metric | Allowed tags |
|---|---|
| `push.register.request.count` | `platform`, `resultCategory` |
| `push.register.latency` | `platform`, `resultCategory` |
| `push.register.validation.failure.count` | `platform`, `failureCategory` |
| `push.register.jwt.failure.count` | `platform`, `failureCategory` |
| `push.register.db.failure.count` | `platform`, `failureCategory` |

`loginState`, user ID, customer ID, token fingerprint는 metric tag로 사용하지 않는다.

### `RegisterLogEventPublisher`

| Field | Required | Notes |
|---|---|---|
| `eventName` | Yes | UOW-004 event contract |
| `correlationId` | Yes | request tracing |
| `platform` | Yes | `Android` 또는 `IOS` |
| `resultCategory` | Conditional | success 또는 accepted event |
| `failureCategory` | Conditional | rejected 또는 failure event |

JWT 원문, FCM token 원문, user ID, customer ID, token fingerprint, masking된 token 표시는 UOW-001 log event에 포함하지 않는다.

## Error Response Components

| Component | Responsibility |
|---|---|
| `GlobalApiExceptionHandler` | exception을 safe response로 변환 |
| `SafeErrorResponseFactory` | generic message와 correlation ID를 포함한 response 생성 |
| `RegisterMetricsRecorder` | failure metric 기록 |
| `RegisterLogEventPublisher` | 민감정보 없는 failure event 발행 |

## Test Components

| Test Support Component | Purpose |
|---|---|
| `FakeJwksProviderClient` | cache miss, provider success/failure, retry path 재현 |
| `FakeJwksSharedCache` | valid key, expired key, cache miss, cache read failure 재현 |
| `RegistrationSequenceGenerator` | jqwik stateful property input |
| `InvalidJwtClaimsGenerator` | invalid JWT no-write property input |
| `DeviceTokenRepositoryRaceTestFixture` | unique violation 후 재조회/update path 검증 |

## Deferred Infrastructure Mapping

| Logical Component | Infrastructure Design에서 확정할 항목 |
|---|---|
| `JwksSharedCache` | Redis 배포 형태, TLS, auth, eviction, HA |
| `RegisterRateLimitFilter` | rate limit counter 저장소, cluster-wide enforcement 방식 |
| `RegisterReadinessContributor` | actuator endpoint 노출 범위와 load balancer 연동 |
| `RegisterMetricsRecorder` | metric backend와 dashboard |
| `DeviceTokenRepository` | DB TLS, pool size, connection timeout 값 |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | rate limit, safe error, 민감정보 없는 log/event, low-cardinality metric tag component를 정의했다. |
| 속성 기반 테스트 | Compliant | jqwik generator와 fake dependency component를 명시했다. |
| 복원력 | Compliant | shared JWKS cache, bounded retry, DB unique 충돌 복구, readiness contributor를 정의했다. |

차단 항목: 없음.
