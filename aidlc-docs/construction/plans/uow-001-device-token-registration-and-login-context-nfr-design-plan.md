# UOW-001 NFR Design 계획

## 단위 정보

| 항목 | 내용 |
|---|---|
| Unit | UOW-001. 장비토큰 등록과 로그인 컨텍스트 |
| Construction Stage | NFR Design |
| 선행 단계 | NFR Requirements 승인 완료 |
| 주요 API | `POST /v2/register` |
| 주요 NFR 목표 | p95 500ms, 200 rps, JWKS 3초 timeout, JWKS cache TTL 60분, IP rate limit 분당 60 requests |

## 설계 입력 요약

UOW-001 NFR Requirements에서 다음 결정을 확정했다.

- JWT 검증은 Nimbus JOSE JWT를 직접 사용한다.
- JWKS timeout은 3초, cache TTL은 60분이다.
- JWKS provider 장애, cache miss, refresh 실패 시 stale key fallback 없이 safe error를 반환한다.
- rate limiting은 IP 기준 분당 60 requests이다.
- DB upsert는 JPA transaction 안에서 find-by-token 후 insert/update로 구현한다.
- JPA find/update upsert는 `TOKEN_CN` unique 충돌을 재조회 또는 재시도로 보완해야 한다.
- PBT framework는 jqwik이다.
- UOW-001 직접 metric은 request count, latency, validation failure, JWT failure, DB failure이다.

## 계획 체크리스트

- [x] NFR Requirements 산출물을 검토한다.
- [x] Functional Design 산출물을 검토한다.
- [x] NFR Design 규칙을 검토한다.
- [x] enabled extension 적용 범위를 확인한다.
- [x] NFR Design 불확실성을 식별한다.
- [x] 아래 질문의 모든 `[Answer]:` 값을 수집한다.
- [x] 답변의 누락, 모순, 모호성을 분석한다.
- [x] 필요 시 clarification question 파일을 생성한다.
- [x] `nfr-design-patterns.md`를 생성한다.
- [x] `logical-components.md`를 생성한다.
- [x] 보안, 속성 기반 테스트, 복원력 extension compliance를 검증한다.
- [x] NFR Design 완료 메시지를 표준 2-option 형식으로 제시한다.

## 질문

다음 질문에 각 항목의 문자만 `[Answer]:` 뒤에 입력해 주세요. 선택지와 다른 기준이 필요하면 마지막 `X`를 선택하고 설명을 적어 주세요.

## Question 1
JWKS cache는 어떤 논리 컴포넌트로 설계할까요?

A) 애플리케이션 인스턴스별 in-memory cache로 둔다. 외부 cache 의존성을 추가하지 않는다.

B) Spring Cache 추상화와 Caffeine 같은 local cache 구현을 사용한다.

C) Redis 같은 shared cache를 사용한다. 모든 인스턴스가 같은 JWKS cache를 공유한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 2
JWKS provider 장애를 처리하는 resilience pattern은 어떻게 둘까요?

A) timeout과 TTL cache만 사용한다. stale fallback과 circuit breaker는 사용하지 않는다.

B) timeout과 TTL cache에 circuit breaker를 추가한다. circuit open 동안에는 safe error를 빠르게 반환한다.

C) timeout, TTL cache, circuit breaker, bulkhead를 모두 둔다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3
JWKS 조회 실패 시 retry는 어떻게 설계할까요?

A) retry 없이 1회 조회만 수행한다. 실패 시 safe error.

B) 짧은 retry 1회를 허용한다. 총 소요 시간은 3초 timeout 목표 안에 제한한다.

C) exponential backoff retry를 사용한다. 단, 전체 register p95 목표 영향을 별도 관리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 4
IP 기준 rate limiting은 어느 논리 계층에서 설계할까요?

A) application filter/interceptor에서 처리한다. 구현 세부 저장소는 Infrastructure Design에서 확정한다.

B) API gateway 또는 reverse proxy에서 처리한다. application은 rate limit 초과 오류 형식만 표준화한다.

C) application과 gateway 양쪽에 둘 수 있도록 logical contract만 정의한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 5
JPA find-by-token upsert의 unique 충돌 처리는 어떤 패턴으로 설계할까요?

A) insert unique violation 발생 시 같은 transaction 또는 새 transaction에서 재조회 후 update한다.

B) 제한된 retry policy를 둔다. 예: unique violation 시 최대 1회 재시도.

C) pessimistic lock 또는 database lock을 사용해 충돌을 사전에 줄인다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
`POST /v2/register`의 DB connection pool 보호는 어떤 수준으로 설계할까요?

A) 기본 HikariCP pool 설정을 사용하고, connection timeout만 명시한다.

B) register 전용 transaction timeout과 query timeout을 둔다.

C) register flow를 위한 별도 pool 또는 bulkhead를 둔다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 7
health/readiness에서 JWKS provider 상태는 어떻게 반영할까요?

A) readiness deep health에 JWKS provider connectivity를 포함한다. 장애 시 readiness down.

B) readiness는 DB 중심으로 두고, JWKS provider는 별도 detail health 또는 metric으로만 노출한다.

C) JWKS cache에 유효 key가 있으면 readiness up, 유효 key가 없고 provider도 실패하면 readiness down.

X) Other (please describe after [Answer]: tag below)

[Answer]: 추천방식

## Question 8
민감 식별자 masking은 어디서 담당할까요?

A) logging utility 또는 masking component를 중앙화하고 모든 log event에서 사용한다.

B) 각 component가 직접 masking한다. 구현 단순성을 우선한다.

C) UOW-001에서는 masking 표시도 사용하지 않고, correlation ID와 result category만 로깅한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 9
metric tag는 어느 수준까지 허용할까요?

A) platform, result category, failure category까지만 허용한다.

B) platform, result category, failure category, login state까지 허용한다.

C) tag cardinality를 최소화하기 위해 result category만 허용한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10
NFR Design 산출물에서 UOW-004 observability로 넘길 event contract는 어디까지 정의할까요?

A) event 이름과 필수 field만 정의한다.

B) event 이름, 필수 field, metric 이름, alert 후보 threshold까지 정의한다.

C) UOW-004에서 전부 정의하고 UOW-001은 metric 요구사항만 유지한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Extension Compliance Check

| Extension | 현재 상태 | NFR Design 반영 방향 |
|---|---|---|
| 보안 | Compliant for planning | rate limit, masking, metric tag cardinality, safe error pattern을 질문에 포함했다. |
| 속성 기반 테스트 | Compliant for planning | jqwik과 generator 요구사항은 NFR Requirements에서 확정되었고, NFR Design에서는 테스트 가능 컴포넌트 경계를 반영한다. |
| 복원력 | Compliant for planning | JWKS timeout/cache/circuit breaker/retry, DB 충돌 처리, pool 보호, health/readiness 질문을 포함했다. |

차단 항목: 없음.

## 다음 단계

사용자가 clarification 질문의 `[Answer]:` 값을 채운 뒤 완료를 알리면, 답변을 검토하고 누락 또는 모호성이 없을 때 UOW-001 NFR Design 산출물을 생성한다.
