# 작업 단위

## 분해 결정

Units Generation 질문 답변은 모두 `A`로 확인되었다. 따라서 작업 단위는 예비 후보 4개를 유지하고, 단일 Spring Boot 프로젝트 안에서 package 기준으로 분리한다.

## 신규 프로젝트 코드 조직 전략

애플리케이션 코드는 workspace root에 생성한다. `aidlc-docs/`는 문서 전용이다.

권장 package 구성:

| Package | 목적 |
|---|---|
| `com.osstem.push.web` | controller, request/response DTO, validation, exception handler |
| `com.osstem.push.application` | use case service, orchestration, transaction boundary |
| `com.osstem.push.domain` | value object, policy, state transition, payload decision |
| `com.osstem.push.infrastructure.persistence` | Spring Data JPA entity/repository 구현 |
| `com.osstem.push.infrastructure.jwt` | JWKS client와 JWT 검증 adapter |
| `com.osstem.push.infrastructure.fcm` | `FcmSender` 구현, mock sender |
| `com.osstem.push.infrastructure.observability` | metric, logging, health indicator |
| `com.osstem.push.config` | Spring configuration, properties, bean wiring |

배포 모델:

- 단일 배포 가능한 Spring Boot API 서버
- 단일 Gradle project
- 작업 단위는 배포 단위가 아니라 구현 순서, 검토 경계, 설계 산출물 경계로 사용한다.

## UOW-001. 장비토큰 등록과 로그인 컨텍스트

### 목적

`POST /v2/register` 기반으로 FCM registration token을 등록하고, JWT 기반 로그인 컨텍스트 또는 anonymous state를 `TB_EQUP_TOKEN`에 저장한다.

### 주요 기능

- FCM registration token 검증
- `PLTF_CD` 검증: `Android`, `IOS`
- nullable JWT 처리
- JWKS 기반 JWT 검증
- JWT claim 매핑
- `TOKEN_CN` unique 기준 upsert
- 로그인 컨텍스트 저장
- 로그아웃 또는 JWT `null` 등록 시 anonymous state 전환
- 유효하지 않은 token 비활성화 hook 제공

### 컴포넌트

- `DeviceTokenController`
- `DeviceTokenRegistrationService`
- `JwtVerifier`
- `JwtClaimMapper`
- `DeviceTokenContextManager`
- `DeviceTokenRepository`
- `GlobalApiExceptionHandler`

### 데이터 범위

| Table | 용도 |
|---|---|
| `TB_EQUP_TOKEN` | FCM token, platform, user, login context, anonymous state, active/disabled state |

### 주요 스토리

- US-001
- US-002
- US-103

### 보조 스토리

- US-102
- US-105
- US-106

### PBT 후보

- 같은 FCM token 반복 등록 시 row identity를 유지하고 마지막 요청의 context가 최종 상태가 된다.
- JWT `null` 등록은 모든 사용자/권한 context field를 제거한다.
- 유효하지 않은 JWT claim 조합은 유효한 login context를 생성하지 않는다.

### Construction 전달 사항

- Functional Design에서 `TB_EQUP_TOKEN` 확장 컬럼을 정의해야 한다.
- NFR Requirements에서 JWT/JWKS timeout과 cache 요구사항을 확정해야 한다.
- Code Generation에서 token state transition에 대한 example-based test와 PBT를 포함해야 한다.

## UOW-002. 대화방 푸시 대상 선정과 미리보기 정책

### 목적

대화방 푸시 요청을 수신하고, 수신자별 장비토큰 대상 선정과 미리보기 허용 여부를 장비토큰 단위로 판단한다.

### 주요 기능

- `POST /v2/push/chat-message` 요청 검증
- 발신자 제외
- 수신자 사용자 ID 기반 active logged-in token 조회
- anonymous token 제외
- notification consent 조회
- 원내대화방/문의채팅방 동일 policy 적용
- preview allow/deny decision
- fail closed 대상 제외

### 컴포넌트

- `ChatPushController`
- `ChatPushApplicationService`
- `RecipientTokenSelector`
- `NotificationConsentRepository`
- `PreviewPolicyEngine`
- `DeviceTokenRepository`
- `DeviceTokenContextManager`

### 데이터 범위

| Table | 용도 |
|---|---|
| `TB_EQUP_TOKEN` | active logged-in token 조회, anonymous 제외 |
| Consent table TBD | notification consent 조회 |

### 주요 스토리

- US-003
- US-004
- US-006
- US-101
- US-102

### 보조 스토리

- US-105
- US-106
- US-107

### PBT 후보

- MFA, login state, role context, customer context 중 하나라도 유효하지 않으면 preview는 허용되지 않는다.
- 동일한 room context와 token context 조합은 일관된 preview decision을 생성한다.
- consent 조회 실패는 제외 또는 fail closed behavior로 이어진다.

### Construction 전달 사항

- Functional Design에서 정확한 preview decision table을 정의해야 한다.
- Functional Design에서 consent 조회 실패 동작을 정의해야 한다.
- Code Generation에서 모든 allow/deny 조합에 대한 policy test를 포함해야 한다.

## UOW-003. 페이로드 생성과 전송 이력

### 목적

장비토큰별 preview decision에 따라 FCM payload를 생성하고, mock FCM sender 결과를 `TB_PUSH_NTF_MSG` 및 `TB_PUSH_NTF_MSG_HIS`에 저장한다.

### 주요 기능

- `TB_PUSH_NTF_MSG` message ledger 생성
- `TRGT_TYCD` code 처리: `ALL`, `TOKEN`, `USER`, `TOPIC`
- 대화방 사용자 대상 발송 시 `TRGT_TYCD = USER`
- `MSG_STACD` code 처리: `PENDING`, `SENT`, `FAILED`, `CANCELED`
- preview 허용/차단에 따른 payload 생성
- 표시 문자 기준 20자 제한
- 민감 preview data sanitization
- mock FCM sender 연동
- `TRSM_RSLT_CD` 처리: `SUCCESS`, `RETRY`, `FAILED`
- token-level send history 저장
- 유효하지 않은 token에 해당하는 `FAILED` 처리 시 token 비활성화

### 컴포넌트

- `PushPayloadBuilder`
- `PushPayloadSanitizer`
- `MessageLengthLimiter`
- `PushMessageLedgerService`
- `PushNotificationMessageRepository`
- `PushDeliveryService`
- `FcmSender`
- `MockFcmSender`
- `PushSendHistoryWriter`
- `PushSendHistoryRepository`
- `DeviceTokenContextManager`
- `DeviceTokenRepository`

### 데이터 범위

| Table | 용도 |
|---|---|
| `TB_PUSH_NTF_MSG` | message ledger와 message status |
| `TB_PUSH_NTF_MSG_HIS` | token-level FCM send result |
| `TB_EQUP_TOKEN` | invalid token disable |

### 주요 스토리

- US-005
- US-104

### 보조 스토리

- US-003
- US-004
- US-101
- US-105
- US-107

### PBT 후보

- blocked preview payload에는 message text, sender name, hospital name, JWT, FCM token이 포함되지 않는다.
- `MessageLengthLimiter` 결과는 항상 표시 문자 기준 20자 이하다.
- `TRSM_RSLT_CD`는 항상 `SUCCESS`, `RETRY`, `FAILED` 중 하나다.
- 부분 token-level 실패는 history row로 표현하며 `MSG_STACD = PARTIAL_FAILED`를 사용하지 않는다.

### Construction 전달 사항

- Functional Design에서 payload allowlist를 정의해야 한다.
- Functional Design에서 mock sender 결과와 `TRSM_RSLT_CD` 매핑을 정의해야 한다.
- NFR Design에서 timeout과 retry policy boundary를 정의해야 한다.

## UOW-004. 관측성, 복원력, 빌드 통합

### 목적

푸시 서버 전체의 운영 관측성, fail closed error handling, health check, build/test instruction, Jenkins-oriented deployment guidance를 통합한다.

### 주요 기능

- correlation ID 포함 structured logging
- 민감 정보 logging 제외
- global safe error handler
- shallow/deep health check
- latency, error rate, throughput metric
- FCM send result와 invalid token metric
- dependency timeout guidance
- Jenkins build/test instruction handoff
- direct/in-place deployment risk documentation
- lightweight change record, rollback note, incident response, COE guidance

### 컴포넌트

- `RequestCorrelationProvider`
- `PushMetricsRecorder`
- `OperationalHealthService`
- `GlobalApiExceptionHandler`
- infrastructure health indicator
- build/test documentation component

### 데이터 범위

| Data | 용도 |
|---|---|
| Structured logs | 민감 정보 없는 운영 및 보안 이벤트 진단 |
| Metrics | latency, error rate, throughput, FCM result, invalid token count |
| Health checks | process와 dependency readiness |

### 주요 스토리

- US-105
- US-108
- US-201

### 보조 스토리

- US-001
- US-003
- US-005
- US-106

### PBT 및 테스트 통합

- 이 unit은 test 실행 지침을 모으지만 모든 PBT를 소유하지는 않는다.
- 기능 unit이 각자의 PBT 후보를 유지한다.
- Build/Test는 example-based test와 PBT를 함께 실행해야 한다.

### Construction 전달 사항

- NFR Requirements에서 Java PBT framework를 선택해야 한다.
- NFR Design에서 metric, alerting, timeout, resiliency testing approach를 정의해야 한다.
- Build and Test에서 Jenkins 호환 build/test instruction을 포함해야 한다.

## 실행 순서

| 순서 | Unit | 이유 |
|---|---|---|
| 1 | UOW-001 | Token과 login context가 targeting 및 preview policy의 선행 조건이다. |
| 2 | UOW-002 | Target selection과 preview decision은 token context에 의존한다. |
| 3 | UOW-003 | 페이로드와 send history는 target 및 preview decision에 의존한다. |
| 4 | UOW-004 | 관측성과 build integration은 앞선 모든 unit을 검증하고 보강한다. |

## 확장 규칙 준수

| 확장 규칙 | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | security-critical logic이 명시적 unit에 배정되었고 cross-cutting validation이 유지된다. |
| 속성 기반 테스트 | Compliant | PBT 후보가 기능 unit에 배정되었고 Construction으로 전달된다. |
| 복원력 | Compliant | dependency failure, health, metric, build/test, 운영 process가 배정되었다. |

차단 항목: 없음.
