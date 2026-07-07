# Component Methods

## Type Model

Application Design에서는 method signature에 Java record/value object를 사용한다. JPA entity 내부의 primitive field mapping은 infrastructure 계층에서 처리한다.

### Identifier Value Objects

| Type | Backing Value | Purpose |
|---|---|---|
| `DeviceTokenId` | `Long` | `TB_EQUP_TOKEN.EQUP_TOKEN_ID` |
| `FcmRegistrationToken` | `String` | `TB_EQUP_TOKEN.TOKEN_CN` |
| `PushNotificationMessageId` | `Long` | `TB_PUSH_NTF_MSG.PUSH_NTF_MSG_ID` |
| `PushSendHistoryId` | `Long` | `TB_PUSH_NTF_MSG_HIS.PUSH_NTF_MSG_HIS_ID` |
| `UserId` | `String` | JWT `meid`, `TB_EQUP_TOKEN.USER_ID` |
| `CustomerId` | `String` | JWT `cuid`, 채팅방 거래처 ID |
| `BusinessContextCode` | `String` | JWT `csct` |
| `PlatformCode` | `String` | `Android`, `IOS` |
| `PushTargetTypeCode` | `String` | `ALL`, `TOKEN`, `USER`, `TOPIC` |
| `ChatRoomId` | `String` | 상세 조회 식별자 |
| `UpstreamMessageId` | `String` | 원내대화방/문의채팅방 메시지 ID |
| `FcmSenderMessageId` | `String` | FCM 발송 결과 message ID |

### Core DTOs and Domain Records

| Type | Purpose |
|---|---|
| `RegisterDeviceTokenCommand` | `v2/register` 입력 command |
| `ChatPushCommand` | 대화방 푸시 발송 입력 command |
| `VerifiedJwt` | 검증 완료 JWT representation |
| `LoginContext` | 장비토큰별 로그인/권한/MFA/만료 상태 |
| `DeviceTokenContext` | 저장된 장비토큰 상태 |
| `PreviewDecision` | 미리보기 허용 여부와 deny reason |
| `PushPayload` | FCM notification/data payload |
| `FcmSendResult` | `SUCCESS`, `RETRY`, `FAILED` 전송 결과 |
| `PushTarget` | 발송 대상 장비토큰과 사용자 context |
| `PushMessageRecord` | `TB_PUSH_NTF_MSG` 생성 결과 |

## Web Layer

### DeviceTokenController

```java
ResponseEntity<RegisterDeviceTokenResponse> register(RegisterDeviceTokenRequest request)
```

Purpose:

- 입력을 검증하고 `RegisterDeviceTokenCommand`로 변환한다.
- `DeviceTokenRegistrationService.register(command)`를 호출한다.

Input:

- `fcmRegistrationToken`
- nullable `jwt`
- `platformCode`: `Android` 또는 `IOS`
- optional `appVersion`
- optional `languageCode`

Output:

- 장비토큰 등록 또는 갱신 결과
- 로그인 상태 또는 anonymous 상태

### ChatPushController

```java
ResponseEntity<ChatPushResponse> sendChatPush(ChatPushRequest request)
```

Purpose:

- 대화방 발송 요청을 검증하고 `ChatPushCommand`로 변환한다.
- `ChatPushApplicationService.sendChatPush(command)`를 호출한다.

Output:

- 생성된 message ledger ID
- 발송 대상 수, 제외 수, 성공/실패 요약

## Application Services

### DeviceTokenRegistrationService

```java
RegisterDeviceTokenResult register(RegisterDeviceTokenCommand command)
```

Purpose:

- JWT 존재 여부에 따라 로그인 컨텍스트 저장 또는 anonymous 상태 전환을 수행한다.

High-level behavior:

- JWT가 있으면 `JwtVerifier.verify`와 `JwtClaimMapper.toLoginContext`를 호출한다.
- JWT가 없으면 `DeviceTokenContextManager.toAnonymousState`를 호출한다.
- 결과를 `DeviceTokenRepository.upsertByToken`으로 저장한다.

### ChatPushApplicationService

```java
ChatPushResult sendChatPush(ChatPushCommand command)
```

Purpose:

- 대화방 발송 요청의 전체 flow를 orchestration한다.

High-level behavior:

- `PushNotificationMessageRepository.createImmediateMessage`로 `TB_PUSH_NTF_MSG` row를 생성한다.
- `RecipientTokenSelector.selectTargets`로 대상 장비토큰을 산정한다.
- 각 대상에 대해 `PreviewPolicyEngine.evaluate`와 `PushPayloadBuilder.build`를 호출한다.
- `FcmSender.send` 결과를 `PushSendHistoryWriter.record`로 저장한다.

## Domain Components

### JwtVerifier

```java
VerifiedJwt verify(RawJwt rawJwt)
```

Purpose:

- signature, issuer, audience, expiration, not-before를 검증한다.

Failure:

- 검증 실패 시 login context를 저장하지 않고 safe error로 변환 가능한 예외 또는 result를 반환한다.

### JwtClaimMapper

```java
LoginContext toLoginContext(VerifiedJwt verifiedJwt)
```

Purpose:

- 검증된 claim을 `LoginContext`로 매핑한다.

Notes:

- `mfa=true`만 MFA 완료로 매핑한다.
- `exp`는 로그인 및 MFA 만료 기준으로 매핑한다.

### DeviceTokenContextManager

```java
DeviceTokenContext applyLoginContext(DeviceTokenContext current, LoginContext loginContext)
DeviceTokenContext toAnonymousState(DeviceTokenContext current)
DeviceTokenContext disableForPermanentFailure(DeviceTokenContext current)
boolean isEligibleForChatPush(DeviceTokenContext context, Instant now)
```

Purpose:

- 장비토큰 상태 전이를 domain 규칙으로 표현한다.

Important invariant:

- anonymous 상태는 활성 상태를 유지하지만 대화방 푸시 대상에는 포함되지 않는다.

### RecipientTokenSelector

```java
List<PushTarget> selectTargets(ChatPushCommand command, Instant now)
```

Purpose:

- 수신자 ID 목록에서 발송 가능한 장비토큰을 선택한다.

Dependencies:

- `DeviceTokenRepository`
- `NotificationConsentRepository`
- `DeviceTokenContextManager`

### PreviewPolicyEngine

```java
PreviewDecision evaluate(DeviceTokenContext tokenContext, ChatPushContext chatContext, Instant now)
```

Purpose:

- 미리보기 허용 조건을 판단한다.

Output:

- `allowed`
- `denyReason`

### PushPayloadBuilder

```java
PushPayload build(ChatPushCommand command, PushTarget target, PreviewDecision decision)
```

Purpose:

- preview decision에 따라 원문 또는 대체 payload를 생성한다.

Dependencies:

- `MessageLengthLimiter`
- `PushPayloadSanitizer`

### PushPayloadSanitizer

```java
PushPayload sanitizeBlockedPreview(PushPayload candidate)
boolean containsSensitivePreviewData(PushPayload payload, SensitivePreviewData sensitiveData)
```

Purpose:

- 미리보기 차단 payload에 민감 정보가 포함되지 않도록 보장한다.

### MessageLengthLimiter

```java
DisplayText limit(DisplayText input, int maxVisibleCharacters)
```

Purpose:

- 표시 본문을 화면 표시 문자 기준 최대 길이로 제한한다.

## Persistence Components

### DeviceTokenRepository

```java
DeviceTokenContext upsertByToken(FcmRegistrationToken token, DeviceTokenContext nextState)
Optional<DeviceTokenContext> findByToken(FcmRegistrationToken token)
List<DeviceTokenContext> findActiveLoggedInTokensByUsers(Collection<UserId> userIds)
void disable(DeviceTokenId deviceTokenId, AuditActor actor)
```

Purpose:

- `TB_EQUP_TOKEN` 저장과 조회를 담당한다.

### PushNotificationMessageRepository

```java
PushMessageRecord createImmediateMessage(ChatPushCommand command)
PushMessageRecord createMessage(PushTargetTypeCode targetTypeCode, PushMessageContent content)
void markCompleted(PushNotificationMessageId messageId)
void markFailed(PushNotificationMessageId messageId, FailureSummary failureSummary)
```

Purpose:

- `TB_PUSH_NTF_MSG` 메시지 원장을 생성하고 상태를 관리한다.
- `TRGT_TYCD`는 `ALL`, `TOKEN`, `USER`, `TOPIC` 중 하나로 제한한다.
- 대화방 푸시의 수신자 사용자 ID 목록은 `USER` target type으로 저장한다.

### PushSendHistoryWriter

```java
PushSendHistoryId record(PushMessageRecord message, PushTarget target, FcmSendResult result)
```

Purpose:

- `TB_PUSH_NTF_MSG_HIS` 장비토큰별 전송 결과를 저장한다.
- `TRSM_RSLT_CD`는 `SUCCESS`, `RETRY`, `FAILED` 중 하나로 제한한다.

### NotificationConsentRepository

```java
NotificationConsent findConsent(UserId userId, DeviceTokenId deviceTokenId)
```

Purpose:

- 사용자 또는 장비토큰별 알림 수신 동의 상태를 조회한다.

Failure:

- 조회 실패는 fail closed 처리를 위해 `ConsentUnavailable`로 표현한다.

## External Integration

### FcmSender

```java
FcmSendResult send(FcmRegistrationToken token, PushPayload payload)
```

Purpose:

- FCM 발송을 추상화한다.

Implementation:

- `MockFcmSender`를 기본 구현으로 제공한다.

## Observability and Error Handling

### RequestCorrelationProvider

```java
CorrelationId currentOrCreate(HttpRequest request)
```

Purpose:

- request correlation ID를 생성 또는 전파한다.

### PushMetricsRecorder

```java
void recordRequestLatency(ApiName apiName, Duration latency)
void recordSendResult(FcmSendResult result)
void recordInvalidToken(DeviceTokenId deviceTokenId)
```

Purpose:

- 민감 정보 없이 운영 metric을 기록한다.

### GlobalApiExceptionHandler

```java
ErrorResponse handle(Throwable throwable, CorrelationId correlationId)
```

Purpose:

- 내부 예외를 안전한 오류 응답으로 변환한다.
- stack trace, DB 상세, JWT, FCM token을 응답에 포함하지 않는다.

## Extension Compliance

| Extension | Status | Rationale |
|---|---|---|
| Security | Compliant | security-critical method boundary가 분리되어 있고 fail closed result가 표현된다. |
| Property-Based Testing | Compliant for Application Design | `PreviewPolicyEngine`, `PushPayloadSanitizer`, `MessageLengthLimiter`, token state transition이 PBT 후보로 식별된다. |
| Resiliency | Compliant | 외부 의존성 실패를 result/exception boundary에서 처리할 수 있는 method가 정의되어 있다. |

Blocking findings: None.
