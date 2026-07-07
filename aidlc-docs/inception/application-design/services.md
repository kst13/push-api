# Application Services

## Service Boundary Summary

| Service | Layer | Primary Role |
|---|---|---|
| `DeviceTokenRegistrationService` | application | `v2/register` orchestration |
| `ChatPushApplicationService` | application | 대화방 푸시 발송 orchestration |
| `PushMessageLedgerService` | application | `TB_PUSH_NTF_MSG` 생성 및 상태 관리 |
| `PushDeliveryService` | application | payload 발송과 결과 수집 |
| `OperationalHealthService` | application | health check와 dependency 상태 확인 |

## DeviceTokenRegistrationService

### Responsibilities

- FCM registration token upsert를 수행한다.
- JWT가 있는 등록 요청은 로그인 컨텍스트 저장으로 처리한다.
- JWT가 없는 등록 요청은 anonymous 상태 전환으로 처리한다.
- 영구 실패로 비활성화된 token이 재등록될 때 활성화 정책을 Functional Design에서 확정할 수 있도록 hook을 둔다.

### Registration Flow

1. `DeviceTokenController`가 입력을 검증한다.
2. `DeviceTokenRegistrationService`가 command를 받는다.
3. JWT가 있으면 `JwtVerifier`가 token을 검증한다.
4. `JwtClaimMapper`가 claim을 `LoginContext`로 매핑한다.
5. `DeviceTokenContextManager`가 logged-in 상태를 만든다.
6. JWT가 없으면 `DeviceTokenContextManager`가 anonymous 상태를 만든다.
7. `DeviceTokenRepository`가 `TOKEN_CN` unique 기준으로 upsert한다.
8. 결과는 민감 정보 없이 응답한다.

### Transaction Boundary

- DB upsert는 하나의 transaction으로 처리한다.
- JWKS 조회는 DB transaction 전에 수행한다.
- JWT 검증 실패 시 DB 변경은 발생하지 않는다.

### Error Strategy

- 입력 검증 실패: 400 계열 safe error
- JWT 검증 실패: login context 저장 없이 safe error
- DB 실패: safe error 및 structured log
- 로그에는 JWT, FCM token 원문을 남기지 않는다.

## ChatPushApplicationService

### Responsibilities

- 원내대화방 및 문의채팅방 발송 요청을 동일 policy로 처리한다.
- 대화방 즉시 발송 요청마다 `TB_PUSH_NTF_MSG` row를 생성한다.
- 수신자 사용자 ID 기준으로 장비토큰을 조회하고 발신자, 미로그인, 비활성, 만료, 미동의 token을 제외한다.
- 장비토큰별 preview decision과 payload를 생성한다.
- FCM sender 결과를 장비토큰별 이력으로 저장한다.

### Chat Push Flow

1. `ChatPushController`가 요청 schema, 필수값, 길이, 형식을 검증한다.
2. `ChatPushApplicationService`가 `PushMessageLedgerService.createImmediateMessage`를 호출한다.
3. `RecipientTokenSelector`가 발신자를 제외하고 수신자별 활성 로그인 장비토큰을 조회한다.
4. `NotificationConsentRepository`가 수신 동의를 확인한다.
5. `PreviewPolicyEngine`이 장비토큰별 미리보기 허용 여부를 판단한다.
6. `PushPayloadBuilder`가 원문 또는 대체 payload를 생성한다.
7. `PushDeliveryService`가 `FcmSender.send`를 호출한다.
8. `PushSendHistoryWriter`가 `TB_PUSH_NTF_MSG_HIS`에 결과를 저장한다.
9. `TRSM_RSLT_CD = FAILED`가 유효하지 않은 FCM token을 의미하면 `DeviceTokenContextManager.disableForPermanentFailure`로 비활성화한다.
10. 메시지 원장 상태를 완료, 실패, 취소 중 하나로 갱신한다.

### Transaction Boundary

- `TB_PUSH_NTF_MSG` 생성은 발송 시작 전 별도 transaction으로 처리한다.
- 각 장비토큰 발송 결과 저장은 token 단위로 독립 transaction을 허용한다.
- FCM sender 호출은 DB transaction 내부에 오래 묶지 않는다.
- 모든 발송이 실패하더라도 요청 추적과 이력 저장이 가능한 범위를 Functional Design에서 확정한다.

### Error Strategy

- 대상 조회 실패: 해당 요청을 safe error로 종료하거나 fail closed 제외 처리한다. 상세 기준은 Functional Design에서 결정한다.
- 동의 조회 실패: 해당 token은 발송 대상에서 제외한다.
- preview 판단 실패: 원문 노출 없이 fail closed 처리한다.
- payload 생성 실패: 해당 token은 발송하지 않고 실패 이력을 남긴다.
- FCM 일시 실패: `TRSM_RSLT_CD = RETRY` 이력 저장, retry 정책은 후속 설계 대상이다.
- FCM 영구 실패: `TRSM_RSLT_CD = FAILED` 이력 저장 및 장비토큰 비활성화.

## PushMessageLedgerService

### Responsibilities

- `TB_PUSH_NTF_MSG` row를 생성한다.
- `TRGT_TYCD`와 `TRGT_VAL`에 대화방 푸시 발송 대상 유형과 값을 저장한다.
- `MSG_STACD` 상태 전이를 관리한다.

### Target Type Codes

| Code | Meaning |
|---|---|
| `ALL` | 전체 대상 |
| `TOKEN` | 특정 FCM registration token 대상 |
| `USER` | 특정 사용자 대상 |
| `TOPIC` | FCM topic 대상 |

대화방 푸시 API는 수신자 사용자 ID 목록 기반 발송이므로 메시지 원장에는 `TRGT_TYCD = USER`로 저장한다. `ALL`, `TOKEN`, `TOPIC`은 기존 코드 도메인으로 인정하되 현재 대화방 푸시 API의 직접 입력 범위에는 포함하지 않는다.

### Status Candidate

| Status | Meaning |
|---|---|
| `PENDING` | 메시지 원장 생성됨 |
| `SENT` | 발송 처리가 완료됨. 일부 장비토큰 실패 여부는 이력 집계로 판단한다. |
| `FAILED` | 메시지 처리 자체가 실패했거나 발송 처리를 완료할 수 없음 |
| `CANCELED` | 발송 전 또는 예약 발송 전 취소됨 |

현재 사용 중인 `MSG_STACD` 값은 `PENDING`, `SENT`, `FAILED`, `CANCELED`로 제한한다. 일부 장비토큰만 실패한 경우는 `TB_PUSH_NTF_MSG_HIS`의 장비토큰별 `TRSM_RSLT_CD`를 집계해 운영 화면 또는 리포트에서 파생 상태로 표현하고, `MSG_STACD`에 별도 `PARTIAL_FAILED` 값을 추가하지 않는다.

## PushDeliveryService

### Responsibilities

- `FcmSender` 호출을 캡슐화한다.
- timeout과 sender result mapping을 적용한다.
- 성공, 일시 실패, 영구 실패를 `SUCCESS`, `RETRY`, `FAILED`로 표준화한다.

### Send Result Codes

| Code | Meaning |
|---|---|
| `SUCCESS` | FCM 발송 성공 |
| `RETRY` | 일시 실패 또는 retry 가능한 실패 |
| `FAILED` | 영구 실패 또는 retry 불가 실패 |

`FAILED`가 유효하지 않은 FCM registration token을 의미하는 경우 해당 장비토큰을 비활성화한다. `RETRY`는 이력에 남기되, 실제 재시도 방식은 Functional Design에서 결정한다.

### Mock First Strategy

- 기본 구현은 `MockFcmSender`이다.
- mock은 deterministic 결과를 반환할 수 있어 example test와 PBT에서 사용 가능해야 한다.
- 실제 Firebase Admin SDK adapter는 후속 확장으로 둔다.

## OperationalHealthService

### Responsibilities

- shallow health: process alive 확인
- deep health: DB, JWKS provider, FCM sender mock availability 확인
- 운영 metric과 structured log의 기본 tag를 제공한다.

### Health Endpoints

| Endpoint Candidate | Purpose |
|---|---|
| `GET /actuator/health` | shallow health |
| `GET /actuator/health/readiness` | readiness/deep health |
| `GET /actuator/metrics` | metric exposure |

실제 actuator 노출 범위와 보안 설정은 NFR Design과 Infrastructure Design에서 확정한다.

## Cross-Service Policies

### Security

- Controller는 입력 검증만 담당하고, 인증/권한성 판단은 domain component에 위임한다.
- JWT 검증, claim mapping, preview policy, payload sanitization을 분리한다.
- 모든 오류 응답은 generic message와 correlation ID만 포함한다.

### Resiliency

- DB, JWKS, FCM sender, consent 조회에는 timeout이 필요하다.
- 외부 의존성 장애는 원문 노출로 이어지지 않는다.
- 발송 처리는 장비토큰 단위 실패 격리가 가능해야 한다.

### Testability

- `DeviceTokenContextManager`, `PreviewPolicyEngine`, `PushPayloadBuilder`, `MessageLengthLimiter`는 가능한 pure function 또는 deterministic component로 유지한다.
- Functional Design에서 example-based test와 PBT property를 함께 정의한다.

## Extension Compliance

| Extension | Status | Rationale |
|---|---|---|
| Security | Compliant | validation, JWT, policy, sanitization, safe error handling service boundary가 분리되어 있다. |
| Property-Based Testing | Compliant for Application Design | deterministic service/component 경계가 명확해 후속 PBT 식별이 가능하다. |
| Resiliency | Compliant | health, timeout, fail closed, token 단위 실패 격리 방향이 반영되었다. |

Blocking findings: None.
