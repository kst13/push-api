# UOW-001 NFR Requirements 계획

## 단위 정보

| 항목 | 내용 |
|---|---|
| Unit | UOW-001. 장비토큰 등록과 로그인 컨텍스트 |
| Construction Stage | NFR Requirements |
| 선행 단계 | Functional Design 승인 완료 |
| 주요 API | `POST /v2/register` |
| 주요 외부 의존성 | JWKS provider, MariaDB |
| 주요 보안 경계 | JWT 검증, 입력 검증, 민감정보 미로깅, safe error |

## 설계 입력 요약

UOW-001 Functional Design에서 다음 결정을 확정했다.

- `TB_EQUP_TOKEN`을 직접 확장한다.
- 추가 필드는 `CUST_ID`, `CTMR_CTG_VAL`, `TFA_RGST_YN`, `LOGIN_EXRN_DTM`로 한정한다.
- raw JWT, `iss`, `aud`, `jti`는 저장하지 않는다.
- JWT 검증 실패와 JWKS 조회 실패는 DB 변경 없이 safe error로 처리한다.
- JWT 없는 등록은 active anonymous 상태로 전환한다.
- 같은 `TOKEN_CN`은 unique upsert로 처리하고 마지막 commit 결과를 최종 상태로 둔다.

## 계획 체크리스트

- [x] Functional Design 산출물을 검토한다.
- [x] NFR Requirements 규칙을 검토한다.
- [x] enabled extension 적용 범위를 확인한다.
- [x] UOW-001 NFR 불확실성을 식별한다.
- [x] 아래 질문의 모든 `[Answer]:` 값을 수집한다.
- [x] 답변의 누락, 모순, 모호성을 분석한다.
- [x] 필요 시 clarification question 파일을 생성한다.
- [x] `nfr-requirements.md`를 생성한다.
- [x] `tech-stack-decisions.md`를 생성한다.
- [x] 보안, 속성 기반 테스트, 복원력 extension compliance를 검증한다.
- [x] NFR Requirements 완료 메시지를 표준 2-option 형식으로 제시한다.

## 질문

다음 질문에 각 항목의 문자만 `[Answer]:` 뒤에 입력해 주세요. 선택지와 다른 기준이 필요하면 마지막 `X`를 선택하고 설명을 적어 주세요.

## Question 1
`POST /v2/register`의 응답 시간 목표는 어떻게 둘까요?

A) p95 300ms 이하. JWKS cache hit와 DB 정상 상태 기준.

B) p95 500ms 이하. 모바일 재등록과 네트워크 변동을 고려한 보수적 목표.

C) p95 1000ms 이하. 초기 버전에서는 안정성과 구현 단순성을 우선.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 2
`POST /v2/register`의 초기 처리량 목표는 어떻게 둘까요?

A) 초당 50 requests 기준으로 설계한다.

B) 초당 200 requests 기준으로 설계한다.

C) 초당 1000 requests 기준으로 설계한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 3
JWKS 조회 timeout과 cache 정책은 어떤 방향이 좋을까요?

A) timeout 1초, cache TTL 10분, cache miss 실패 시 safe error.

B) timeout 2초, cache TTL 30분, cache miss 실패 시 safe error.

C) timeout 3초, cache TTL 60분, cache miss 실패 시 safe error.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 4
JWKS provider 장애 시 기존 cached key는 어떻게 사용할까요?

A) TTL이 유효한 cached key만 사용한다. TTL 만료 후에는 safe error.

B) TTL 만료 후에도 짧은 grace period 동안 stale key를 사용한다. grace period 값은 `[Answer]:` 뒤에 적는다.

C) JWKS provider 장애 시 cached key를 사용하지 않고 항상 safe error.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 5
공개 성격의 `v2/register` API rate limiting은 어떤 기준으로 둘까요?

A) IP 기준 기본 제한을 둔다. 예: 분당 60 requests.

B) IP와 token fingerprint 기준을 함께 둔다. 예: IP 분당 60 requests, token fingerprint 분당 10 requests.

C) 현재 단계에서는 요구사항만 문서화하고 실제 제한값은 Infrastructure Design에서 확정한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
JWT 검증 구현 라이브러리는 어떤 방향이 좋을까요?

A) Spring Security OAuth2 Resource Server와 Nimbus JOSE JWT 조합을 사용한다.

B) Nimbus JOSE JWT를 직접 사용하고 Spring Security Resource Server는 사용하지 않는다.

C) 사내 표준 JWT 검증 라이브러리가 있다. `[Answer]:` 뒤에 라이브러리 이름 또는 참조를 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 7
Java property-based testing framework는 무엇을 사용할까요?

A) jqwik. JUnit 5 통합, shrinking, seed 재현성, stateful property test를 지원한다.

B) junit-quickcheck. JUnit 기반이지만 jqwik보다 생태계와 기능 검토가 필요하다.

C) PBT framework는 아직 선택하지 않고 NFR Requirements에는 선택 필요 사항으로 남긴다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8
`TOKEN_CN` 등 민감 식별자를 운영 진단에 어떻게 사용할까요?

A) 로그와 응답에는 원문을 절대 남기지 않고, 필요 시 서버 내부에서만 일회성 masking 표시를 사용한다.

B) 원문 대신 HMAC 또는 hash fingerprint를 만들어 metric/log correlation에 사용한다.

C) 운영 진단에서도 token 기반 추적은 하지 않고 correlation ID와 장비토큰 ID만 사용한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9
DB upsert 구현 방식은 어떤 방향이 좋을까요?

A) MariaDB native upsert를 사용한다. `INSERT ... ON DUPLICATE KEY UPDATE` 기반.

B) JPA repository에서 transaction 안에 find-by-token 후 insert/update를 분기한다.

C) Code Generation 단계에서 구현 방식은 확정하고, NFR Requirements에는 atomic upsert 요구사항만 남긴다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 10
UOW-001의 metric과 alert 기준은 어디까지 필요할까요?

A) 기본 metric만 수집한다: request count, latency, validation failure, JWT failure, DB failure.

B) 기본 metric에 token state transition metric을 추가한다: logged-in 등록, anonymous 전환, inactive 재활성화.

C) metric 항목은 UOW-004에서 통합 설계하고 UOW-001은 event 이름만 제공한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Extension Compliance Check

| Extension | 현재 상태 | NFR Requirements 반영 방향 |
|---|---|---|
| 보안 | Compliant for planning | 입력 검증, rate limiting, JWT 검증 라이브러리, 민감 식별자 로깅 정책을 질문에 포함했다. |
| 속성 기반 테스트 | Compliant for planning | PBT-09 framework selection을 명시 질문으로 포함했다. |
| 복원력 | Compliant for planning | JWKS timeout, cache, stale key, DB upsert, metric/alert 기준을 질문에 포함했다. |

차단 항목: 없음.

## 다음 단계

사용자가 모든 `[Answer]:` 값을 채운 뒤 완료를 알리면, 답변을 검토하고 누락 또는 모호성이 없을 때 UOW-001 NFR Requirements 산출물을 생성한다.
