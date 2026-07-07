# 작업 단위 의존성

## 의존성 요약

| Unit | 의존 대상 | 의존 이유 |
|---|---|---|
| UOW-001 장비토큰 등록과 로그인 컨텍스트 | 없음 | token state와 login context의 기반 unit |
| UOW-002 대화방 푸시 대상 선정과 미리보기 정책 | UOW-001 | logged-in token context와 anonymous 제외가 필요 |
| UOW-003 페이로드 생성과 전송 이력 | UOW-001, UOW-002 | selected target과 preview decision이 필요하며 invalid token을 비활성화할 수 있음 |
| UOW-004 관측성, 복원력, 빌드 통합 | UOW-001, UOW-002, UOW-003 | health, metric, log, build/test coverage를 위해 모든 기능 flow가 필요 |

## 구현 순서

| 순서 | Unit | 진입 기준 | 종료 기준 |
|---|---|---|---|
| 1 | UOW-001 | 승인된 unit plan | `v2/register`, JWT mapping, anonymous state, token repository 설계 준비 완료 |
| 2 | UOW-002 | UOW-001 token context contract 준비 완료 | chat push request, target selection, preview policy 설계 준비 완료 |
| 3 | UOW-003 | UOW-002 target 및 preview decision 준비 완료 | payload, mock sender, message ledger, send history 설계 준비 완료 |
| 4 | UOW-004 | UOW-001부터 UOW-003까지 flow 식별 완료 | observability, resiliency, build/test integration 설계 준비 완료 |

## Unit별 컴포넌트 소유권

| Component | Primary Unit | Secondary Unit |
|---|---|---|
| `DeviceTokenController` | UOW-001 | UOW-004 |
| `DeviceTokenRegistrationService` | UOW-001 | UOW-004 |
| `JwtVerifier` | UOW-001 | UOW-004 |
| `JwtClaimMapper` | UOW-001 | UOW-002 |
| `DeviceTokenContextManager` | UOW-001 | UOW-002, UOW-003 |
| `DeviceTokenRepository` | UOW-001 | UOW-002, UOW-003 |
| `ChatPushController` | UOW-002 | UOW-004 |
| `ChatPushApplicationService` | UOW-002 | UOW-003, UOW-004 |
| `RecipientTokenSelector` | UOW-002 | UOW-004 |
| `NotificationConsentRepository` | UOW-002 | UOW-004 |
| `PreviewPolicyEngine` | UOW-002 | UOW-003 |
| `PushPayloadBuilder` | UOW-003 | UOW-002 |
| `PushPayloadSanitizer` | UOW-003 | UOW-002 |
| `MessageLengthLimiter` | UOW-003 | 없음 |
| `PushMessageLedgerService` | UOW-003 | UOW-004 |
| `PushNotificationMessageRepository` | UOW-003 | 없음 |
| `PushDeliveryService` | UOW-003 | UOW-004 |
| `FcmSender` | UOW-003 | UOW-004 |
| `MockFcmSender` | UOW-003 | UOW-004 |
| `PushSendHistoryWriter` | UOW-003 | UOW-004 |
| `PushSendHistoryRepository` | UOW-003 | 없음 |
| `RequestCorrelationProvider` | UOW-004 | UOW-001, UOW-002, UOW-003 |
| `PushMetricsRecorder` | UOW-004 | UOW-003 |
| `OperationalHealthService` | UOW-004 | 없음 |
| `GlobalApiExceptionHandler` | UOW-004 | UOW-001, UOW-002 |

## 데이터 의존성

| Data or Table | 생성 Unit | 소비 Unit |
|---|---|---|
| `TB_EQUP_TOKEN` token row | UOW-001 | UOW-002, UOW-003 |
| login context extension fields | UOW-001 | UOW-002 |
| anonymous state | UOW-001 | UOW-002 |
| active/disabled token state | UOW-001, UOW-003 | UOW-002 |
| preview decision | UOW-002 | UOW-003 |
| selected push targets | UOW-002 | UOW-003 |
| `TB_PUSH_NTF_MSG` row | UOW-003 | UOW-004 |
| `TB_PUSH_NTF_MSG_HIS` row | UOW-003 | UOW-004 |
| metrics and logs | UOW-004 | Operations and Build/Test |

## 코드 도메인 의존성

| 코드 도메인 | 소유 Unit | 적용 대상 |
|---|---|---|
| `PLTF_CD`: `Android`, `IOS` | UOW-001 | token registration, token selection, history |
| `TRGT_TYCD`: `ALL`, `TOKEN`, `USER`, `TOPIC` | UOW-003 | message ledger |
| `MSG_STACD`: `PENDING`, `SENT`, `FAILED`, `CANCELED` | UOW-003 | message ledger |
| `TRSM_RSLT_CD`: `SUCCESS`, `RETRY`, `FAILED` | UOW-003 | token-level send history |

## 공통 관심사 의존성 처리

### 보안

| 관심사 | Primary Unit | 비고 |
|---|---|---|
| JWT verification | UOW-001 | verification error 시 fail closed |
| API input validation | UOW-001, UOW-002 | controller boundary |
| preview authorization decision | UOW-002 | deterministic domain policy |
| payload sanitization | UOW-003 | blocked preview에 민감 정보 없음 |
| safe error response | UOW-004 | global error boundary |
| sensitive log exclusion | UOW-004 | 모든 unit에 적용 |

### 속성 기반 테스트

| Property 후보 | Primary Unit |
|---|---|
| token upsert invariant | UOW-001 |
| anonymous transition invariant | UOW-001 |
| invalid JWT combinations never map to valid context | UOW-001 |
| preview deny invariant | UOW-002 |
| payload sanitization invariant | UOW-003 |
| message length limit invariant | UOW-003 |
| result code domain invariant | UOW-003 |

### 복원력

| 관심사 | Primary Unit | 비고 |
|---|---|---|
| JWKS timeout/cache failure | UOW-001 | fail closed |
| DB lookup failure | UOW-002 | target exclusion 또는 safe error |
| consent lookup failure | UOW-002 | fail closed |
| FCM timeout/result mapping | UOW-003 | `SUCCESS`, `RETRY`, `FAILED` |
| health check | UOW-004 | shallow and deep |
| metric/log integration | UOW-004 | 모든 flow |
| Jenkins/build-test instruction | UOW-004 | Build and Test handoff |

## 의존성 위험

| 위험 | 영향 Unit | 완화 방안 |
|---|---|---|
| `TB_EQUP_TOKEN` extension field가 아직 확정되지 않음 | UOW-001, UOW-002 | Code Generation 전에 Functional Design에서 migration field 정의 |
| Consent table이 `schema.sql`에 없음 | UOW-002 | repository boundary를 두고 schema 결정은 Functional/Infrastructure Design으로 이관 |
| Retry policy가 아직 확정되지 않음 | UOW-003, UOW-004 | `RETRY` 결과를 history에 보존하고 retry behavior는 후속 설계에서 정의 |
| Observability가 민감 정보를 노출할 수 있음 | UOW-004 | structured logging과 masking rule을 중앙화 |

## 확장 규칙 준수

| 확장 규칙 | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | security concern이 명시적 dependency와 함께 소유 unit에 배정되었다. |
| 속성 기반 테스트 | Compliant | PBT 후보가 primary feature unit에 배정되었다. |
| 복원력 | Compliant | dependency failure mode가 소유 unit과 downstream design stage에 매핑되었다. |

차단 항목: 없음.
