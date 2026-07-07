# Component Dependencies

## Dependency Rule

선택된 dependency 방향은 다음과 같다.

- `web -> application -> domain -> persistence/external ports`
- infrastructure 구현체는 Spring dependency injection으로 주입한다.
- domain policy component는 web/controller와 JPA entity를 직접 알지 않는다.
- application service는 orchestration을 담당하고, 세부 business rule은 domain component에 둔다.

## Package-Level Dependencies

| From | Allowed To Depend On | Not Allowed |
|---|---|---|
| `web` | `application`, request/response DTO, validation | JPA entity 직접 사용, FCM sender 직접 호출 |
| `application` | `domain`, port interface, application DTO | HTTP request object, concrete infrastructure implementation |
| `domain` | domain value object, domain service, port abstraction | Spring MVC, JPA annotations, database schema detail |
| `infrastructure` | domain/application port, JPA, external clients | web controller |

## Component Dependency Matrix

| Component | Depends On |
|---|---|
| `DeviceTokenController` | `DeviceTokenRegistrationService`, validation, `GlobalApiExceptionHandler` |
| `ChatPushController` | `ChatPushApplicationService`, validation, `GlobalApiExceptionHandler` |
| `DeviceTokenRegistrationService` | `JwtVerifier`, `JwtClaimMapper`, `DeviceTokenContextManager`, `DeviceTokenRepository` |
| `JwtVerifier` | JWKS provider/client, clock |
| `JwtClaimMapper` | domain value object validators |
| `DeviceTokenContextManager` | clock, domain value objects |
| `ChatPushApplicationService` | `PushMessageLedgerService`, `RecipientTokenSelector`, `PreviewPolicyEngine`, `PushPayloadBuilder`, `PushDeliveryService`, `PushSendHistoryWriter` |
| `RecipientTokenSelector` | `DeviceTokenRepository`, `NotificationConsentRepository`, `DeviceTokenContextManager`, clock |
| `PreviewPolicyEngine` | domain value objects, clock |
| `PushPayloadBuilder` | `MessageLengthLimiter`, `PushPayloadSanitizer` |
| `PushDeliveryService` | `FcmSender`, timeout configuration, `PushMetricsRecorder` |
| `PushSendHistoryWriter` | `PushSendHistoryRepository`, `DeviceTokenContextManager`, `DeviceTokenRepository` |
| `PushMessageLedgerService` | `PushNotificationMessageRepository` |
| `OperationalHealthService` | DB health indicator, JWKS health indicator, FCM sender health indicator |

## Persistence Dependencies

| Repository | Table | Primary Usage |
|---|---|---|
| `DeviceTokenRepository` | `TB_EQUP_TOKEN` | token upsert, context update, target selection, invalid token disable |
| `PushNotificationMessageRepository` | `TB_PUSH_NTF_MSG` | immediate chat push message ledger |
| `PushSendHistoryRepository` | `TB_PUSH_NTF_MSG_HIS` | token-level send result history |
| `NotificationConsentRepository` | TBD | user/device notification consent lookup |

Code domains:

- `TB_EQUP_TOKEN.PLTF_CD`: `Android`, `IOS`
- `TB_PUSH_NTF_MSG.TRGT_TYCD`: `ALL`, `TOKEN`, `USER`, `TOPIC`
- 대화방 푸시 API는 사용자 ID 목록 기반이므로 `TRGT_TYCD = USER`를 사용한다.

## External Dependencies

| Dependency | Used By | Failure Behavior |
|---|---|---|
| JWKS URL | `JwtVerifier` | JWT 검증 실패로 처리, login context 저장 안 함 |
| MariaDB/MySQL | repositories | safe error 또는 token 제외, 원문 노출 없음 |
| FCM sender mock | `PushDeliveryService` | `SUCCESS`, `RETRY`, `FAILED` result code로 표준화, 이력 저장 |
| Metric/log backend | observability components | 발송 보안 결과에는 영향 없음 |

## Data Flow: Device Token Registration

1. 모바일 앱이 `POST /v2/register`를 호출한다.
2. `DeviceTokenController`가 입력을 검증한다.
3. `DeviceTokenRegistrationService`가 JWT 존재 여부를 판단한다.
4. JWT가 있으면 `JwtVerifier`와 `JwtClaimMapper`를 거쳐 `LoginContext`를 만든다.
5. JWT가 없으면 `DeviceTokenContextManager`가 anonymous state를 만든다.
6. `DeviceTokenRepository`가 `TB_EQUP_TOKEN.TOKEN_CN` unique 기준으로 저장한다.
7. 응답에는 FCM token, JWT, 민감 claim을 포함하지 않는다.

## Data Flow: Chat Push Send

1. 원내대화방 또는 문의채팅방 서비스가 `POST /v2/push/chat-message`를 호출한다.
2. `ChatPushController`가 요청을 검증한다.
3. `PushMessageLedgerService`가 `TB_PUSH_NTF_MSG` row를 생성한다.
4. `RecipientTokenSelector`가 발신자 제외, 활성 token, 로그인 컨텍스트, 알림 동의를 확인한다.
5. 미로그인 장비토큰은 대화방 알림 대상에서 제외한다.
6. `PreviewPolicyEngine`이 장비토큰별 미리보기 허용 여부를 판단한다.
7. `PushPayloadBuilder`가 원문 또는 대체 payload를 생성한다.
8. `PushDeliveryService`가 `FcmSender`를 호출한다.
9. `PushSendHistoryWriter`가 `TB_PUSH_NTF_MSG_HIS`에 결과를 저장한다.
10. `TRSM_RSLT_CD = FAILED`가 유효하지 않은 FCM token을 의미하면 `TB_EQUP_TOKEN.EQUP_ENBL_YN = 'N'`으로 전환한다.

## Security Boundaries

| Boundary | Enforcement |
|---|---|
| API input | controller validation and request size limits |
| JWT validation | `JwtVerifier` |
| Claim mapping | `JwtClaimMapper` |
| Authorization-like preview decision | `PreviewPolicyEngine` |
| Sensitive data removal | `PushPayloadSanitizer` |
| Safe error response | `GlobalApiExceptionHandler` |
| Auditability | DB timestamps, actor fields, structured logs without sensitive values |

## Resiliency Boundaries

| Boundary | Enforcement |
|---|---|
| DB calls | repository timeout and transaction boundaries |
| JWKS calls | timeout, cache, fail closed |
| FCM calls | timeout, standardized send result |
| Consent lookup | fail closed target exclusion |
| Token-level send | failure isolated per token where possible |
| Health | shallow and deep health indicators |

## Extension Compliance

| Extension | Status | Rationale |
|---|---|---|
| Security | Compliant | security-critical dependencies are isolated and sensitive data boundaries are explicit. |
| Property-Based Testing | Compliant for Application Design | deterministic boundaries are visible for later property identification. |
| Resiliency | Compliant | dependency failures and health boundaries are explicit. |

Blocking findings: None.
