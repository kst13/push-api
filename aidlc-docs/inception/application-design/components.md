# Application Components

## 설계 결정 요약

| 항목 | 결정 |
|---|---|
| Architecture | Layered + domain component |
| Package Boundary | `web`, `application`, `domain`, `infrastructure` |
| DB Access | Spring Data JPA |
| Identifier Type | Java record/value object |
| Token Context Storage | `TB_EQUP_TOKEN` 확장 우선 |
| Anonymous Token State | `USER_ID = NULL`, `EQUP_ENBL_YN = 'Y'` |
| Controller Split | `DeviceTokenController`, `ChatPushController` |
| JWT Responsibility | `JwtVerifier`와 `JwtClaimMapper` 분리 |
| Preview/Payload Split | `PreviewPolicyEngine`은 판단, `PushPayloadBuilder`는 payload 생성 |
| FCM Sender | `FcmSender` interface와 `MockFcmSender` |
| Platform Codes | `PLTF_CD`는 `Android`, `IOS`만 사용 |
| Target Type Codes | `TRGT_TYCD`는 `ALL`, `TOKEN`, `USER`, `TOPIC`만 사용 |
| Message Ledger | 대화방 즉시 발송마다 `TB_PUSH_NTF_MSG` row 생성, 대화방 사용자 대상 발송은 `TRGT_TYCD = USER` |

## Component Catalog

### DeviceTokenController

Purpose:

- 모바일 앱의 `POST /v2/register` 요청을 수신한다.

Responsibilities:

- FCM registration token, nullable JWT, platform code, app version, language code 입력을 검증한다.
- platform code는 `Android`, `IOS` 중 하나만 허용한다.
- request/form parameter 입력을 application command로 변환한다.
- JWT 검증 실패, 입력 검증 실패, 저장소 오류를 안전한 API 응답으로 변환한다.

Interfaces:

- Inbound: `POST /v2/register`
- Outbound: `DeviceTokenRegistrationService`

Security notes:

- FCM token, JWT 원문은 로그에 남기지 않는다.
- JWT가 없을 때는 로그아웃 또는 미로그인 등록으로 처리한다.

### ChatPushController

Purpose:

- 원내대화방 및 문의채팅방 서비스의 `POST /v2/push/chat-message` 요청을 수신한다.

Responsibilities:

- 메시지 ID, 채팅방 ID, 발신자, 수신자 목록, 권한 컨텍스트, 거래처 ID, 원문/대체 문구를 검증한다.
- 호출자가 장비토큰 목록을 직접 전달하지 못하도록 API contract를 제한한다.
- application command로 변환해 `ChatPushApplicationService`에 위임한다.

Interfaces:

- Inbound: `POST /v2/push/chat-message`
- Outbound: `ChatPushApplicationService`

### DeviceTokenRegistrationService

Purpose:

- 장비토큰 등록, 로그인 컨텍스트 갱신, 미로그인 상태 전환을 orchestration한다.

Responsibilities:

- JWT가 있으면 `JwtVerifier`로 검증하고 `JwtClaimMapper`로 login context를 만든다.
- JWT가 없으면 기존 로그인 컨텍스트를 제거하고 장비토큰을 활성 미로그인 상태로 저장한다.
- `TB_EQUP_TOKEN.TOKEN_CN` unique 기준으로 upsert한다.
- 동일 FCM token 반복 등록 시 기존 row identity를 유지한다.

Interfaces:

- Inbound: `RegisterDeviceTokenCommand`
- Outbound: `JwtVerifier`, `JwtClaimMapper`, `DeviceTokenRepository`, `DeviceTokenContextManager`

### JwtVerifier

Purpose:

- JWT의 암호학적 유효성과 표준 claim을 검증한다.

Responsibilities:

- JWKS URL에서 공개키를 조회하고 캐시한다.
- signature, issuer, audience, expiration, not-before를 검증한다.
- 검증된 token representation을 반환한다.

Interfaces:

- Inbound: nullable이 아닌 JWT string
- Outbound: JWKS provider

Failure behavior:

- JWKS 조회 실패, signature 실패, issuer/audience 불일치, `exp`/`nbf` 실패는 fail closed로 처리한다.

### JwtClaimMapper

Purpose:

- 검증된 JWT claim을 장비토큰 login context value object로 변환한다.

Responsibilities:

- `meid`, `cuid`, `csct`, `mfa`, `exp`, `iat`, `jti`, `iss`, `aud`를 domain type으로 매핑한다.
- `mfa=true`만 MFA 완료로 판단한다.
- claim 누락 또는 형식 오류를 mapping error로 반환한다.

### DeviceTokenContextManager

Purpose:

- 장비토큰의 로그인/미로그인 상태 전이를 domain 규칙으로 관리한다.

Responsibilities:

- 로그인 컨텍스트 저장 상태와 anonymous 상태를 명확히 구분한다.
- 로그아웃 또는 JWT `null` 재등록 시 사용자/권한/MFA/만료 정보를 제거한다.
- `TRSM_RSLT_CD = FAILED`가 유효하지 않은 FCM token을 의미하면 비활성화 상태로 전환한다.

State mapping:

- Logged-in: `USER_ID`가 있고 로그인 컨텍스트 확장 컬럼이 채워진 상태
- Anonymous: `USER_ID = NULL`, `EQUP_ENBL_YN = 'Y'`
- Disabled: `EQUP_ENBL_YN = 'N'`

### DeviceTokenRepository

Purpose:

- `TB_EQUP_TOKEN`에 대한 persistence boundary를 제공한다.

Responsibilities:

- `TOKEN_CN` unique 기준 upsert
- `USER_ID`, `EQUP_ENBL_YN`, `PLTF_CD` 인덱스 기반 대상 조회
- `PLTF_CD`는 `Android`, `IOS` 코드값으로 저장
- 로그인 컨텍스트 확장 컬럼 저장
- invalid token 비활성화

Implementation:

- Spring Data JPA repository와 entity로 구현한다.

### NotificationConsentRepository

Purpose:

- 사용자 또는 장비토큰별 알림 수신 동의 상태를 조회한다.

Responsibilities:

- 대화방 푸시 발송 대상 산정 시 동의 여부를 반환한다.
- 조회 실패 시 fail closed 처리를 가능하게 한다.

Schema note:

- 현재 `schema.sql`에 동의 테이블은 없다. 실제 저장 위치는 Functional Design 또는 Infrastructure Design에서 확정한다.

### ChatPushApplicationService

Purpose:

- 대화방 푸시 요청의 전체 발송 흐름을 조정한다.

Responsibilities:

- `TB_PUSH_NTF_MSG` 메시지 row를 생성한다.
- 발신자 제외 및 수신자별 활성 장비토큰 조회를 orchestration한다.
- 장비토큰별 preview decision과 payload 생성 결과를 FCM sender에 전달한다.
- 전송 결과를 `TB_PUSH_NTF_MSG_HIS`에 저장한다.

### RecipientTokenSelector

Purpose:

- 수신자 사용자 ID 목록에서 실제 발송 가능한 장비토큰을 선택한다.

Responsibilities:

- 발신자를 제외한다.
- 활성 상태, 로그인 컨텍스트 존재, 로그인 만료 여부, 알림 동의 상태를 확인한다.
- 미로그인 상태 장비토큰은 대화방 알림 대상에서 제외한다.

Failure behavior:

- DB 조회 또는 동의 조회 실패 시 해당 token은 발송 대상에서 제외한다.

### PreviewPolicyEngine

Purpose:

- 장비토큰별 메시지 미리보기 허용 여부를 판단한다.

Responsibilities:

- 로그인 상태, 사업자 로그인 상태, MFA 완료, 권한 컨텍스트 일치, 거래처 ID 일치를 평가한다.
- allow/deny와 deny reason만 반환한다.
- payload 문자열을 생성하지 않는다.

PBT relevance:

- 인증/권한/거래처 조합에 대한 deterministic policy이므로 Functional Design에서 property 식별 대상이다.

### PushPayloadBuilder

Purpose:

- preview decision에 따라 최종 FCM notification/data payload를 생성한다.

Responsibilities:

- 미리보기 허용 시 원문 title/body와 허용된 data payload를 사용한다.
- 미리보기 차단 시 대체 title/body와 최소 식별자 data만 사용한다.
- `MessageLengthLimiter`와 `PushPayloadSanitizer`를 사용한다.

### PushPayloadSanitizer

Purpose:

- 미리보기 차단 payload에서 민감 정보를 제거한다.

Responsibilities:

- 메시지 원문, 발신자명, 병원명, JWT, FCM token을 notification/data payload에서 배제한다.
- payload에 포함 가능한 최소 식별자 allowlist를 적용한다.

### MessageLengthLimiter

Purpose:

- 표시 본문을 화면 표시 문자 기준 20자로 제한한다.

Responsibilities:

- 한글, 영문, 숫자, 기호를 모두 1자 기준으로 계산한다.
- 원문과 대체 문구 모두 payload 생성 전에 제한한다.

PBT relevance:

- 모든 입력 문자열에 대해 결과 길이가 20자 이하라는 invariant를 가진다.

### PushNotificationMessageRepository

Purpose:

- `TB_PUSH_NTF_MSG` 메시지 원장을 저장한다.

Responsibilities:

- 대화방 즉시 발송 요청마다 메시지 row를 생성한다.
- `PUSH_NTF_MSG_ID`를 `TB_PUSH_NTF_MSG_HIS.MSG_ID` 연계 ID로 제공한다.
- 메시지 상태 코드(`MSG_STACD`)를 발송 처리 상태와 연계한다.
- 대상 유형 코드(`TRGT_TYCD`)는 `ALL`, `TOKEN`, `USER`, `TOPIC` 중 하나만 사용한다.
- 대화방 사용자 대상 발송은 `TRGT_TYCD = USER`로 저장한다.

Implementation:

- Spring Data JPA repository와 entity로 구현한다.

### PushSendHistoryWriter

Purpose:

- 장비토큰별 발송 결과를 `TB_PUSH_NTF_MSG_HIS`에 저장한다.

Responsibilities:

- 메시지 ID, 장비토큰 ID, 플랫폼 코드, FCM 발신자 메시지 ID, 결과 코드, 결과 내용을 저장한다.
- `TRSM_RSLT_CD`는 `SUCCESS`, `RETRY`, `FAILED` 중 하나로 저장한다.
- `FAILED` 결과가 유효하지 않은 FCM token을 의미하면 `DeviceTokenContextManager`에 비활성화를 요청한다.
- 민감 정보 없이 운영 진단 가능한 이력을 남긴다.

### FcmSender

Purpose:

- FCM 발송 외부 연동을 추상화한다.

Responsibilities:

- payload와 FCM registration token을 받아 발송 결과를 반환한다.
- `SUCCESS`, `RETRY`, `FAILED` 결과를 구분한다.

Implementation:

- 이번 설계의 기본 구현체는 `MockFcmSender`이다.
- 실제 Firebase Admin SDK adapter는 후속 확장으로 둔다.

### ObservabilityComponents

Purpose:

- health check, structured logging, metric, correlation ID boundary를 제공한다.

Responsibilities:

- request correlation ID를 생성 또는 전파한다.
- latency, error rate, throughput, FCM send result, invalid token count metric을 기록한다.
- shallow/deep health check를 제공한다.
- 로그에서 JWT, FCM token, 메시지 원문, 개인 식별자를 제외한다.

## Extension Compliance

| Extension | Status | Rationale |
|---|---|---|
| Security | Compliant | JWT, input validation, payload sanitization, logging, fail closed component가 분리되어 있다. |
| Property-Based Testing | Compliant for Application Design | PBT 대상 정책/변환 component가 식별되었다. 세부 property는 Functional Design에서 확정한다. |
| Resiliency | Compliant | health check, dependency timeout, fail closed, observability boundary가 component 수준에 포함되었다. |

Blocking findings: None.
