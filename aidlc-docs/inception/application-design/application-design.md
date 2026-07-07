# Application Design

## Overview

이 문서는 푸시 애플리케이션의 Application Design 통합 문서이다. 상세 비즈니스 규칙, edge case, 테스트 property, migration DDL은 후속 Construction phase의 Functional Design, NFR Design, Infrastructure Design에서 확정한다.

## Source Inputs

- `push-notification-requirements.md`
- `schema.sql`
- `aidlc-docs/inception/requirements/requirements.md`
- `aidlc-docs/inception/user-stories/stories.md`
- `aidlc-docs/inception/user-stories/personas.md`
- `aidlc-docs/inception/plans/execution-plan.md`
- `aidlc-docs/inception/plans/application-design-plan.md`

## User Design Answers Applied

| Question | Answer | Applied Decision |
|---|---|---|
| Q1 | A | Layered + domain component |
| Q2 | A | Spring Data JPA |
| Q3 | A | `TB_EQUP_TOKEN` 확장 우선 |
| Q4 | A | `DeviceTokenController`, `ChatPushController` 분리 |
| Q5 | A | `NotificationConsentRepository` 내부 조회 boundary |
| Q6 | B | `JwtVerifier`와 `JwtClaimMapper` 분리 |
| Q7 | A | preview decision과 payload builder 분리 |
| Q8 | A | `FcmSender` interface와 `MockFcmSender` |
| Q9 | B | Java record/value object identifier |
| Q10 | A | `web -> application -> domain -> infrastructure interface` 방향 |
| Q11 | A | 즉시 발송마다 `TB_PUSH_NTF_MSG` row 생성 |

## Artifact Index

| Artifact | Purpose |
|---|---|
| `components.md` | component catalog와 책임 |
| `component-methods.md` | 주요 method signature와 type model |
| `services.md` | service orchestration과 transaction/error boundary |
| `component-dependency.md` | dependency rule, data flow, persistence/external dependency |

## Architecture Summary

### Layers

| Layer | Contents |
|---|---|
| `web` | controllers, request/response DTO, validation, global exception handler |
| `application` | registration service, chat push service, ledger service, delivery service |
| `domain` | JWT claim mapping model, device token state policy, preview policy, payload policy |
| `infrastructure` | Spring Data JPA repositories, schema entity mapping, JWKS client, mock FCM sender, metrics/logging adapters |

### Core Components

- `DeviceTokenController`
- `ChatPushController`
- `DeviceTokenRegistrationService`
- `ChatPushApplicationService`
- `JwtVerifier`
- `JwtClaimMapper`
- `DeviceTokenContextManager`
- `RecipientTokenSelector`
- `NotificationConsentRepository`
- `PreviewPolicyEngine`
- `PushPayloadBuilder`
- `PushPayloadSanitizer`
- `MessageLengthLimiter`
- `PushNotificationMessageRepository`
- `PushSendHistoryWriter`
- `FcmSender`
- `MockFcmSender`
- observability and global error handling components

## Schema Mapping Summary

### `TB_EQUP_TOKEN`

Usage:

- FCM registration token 기준 장비토큰 저장
- 로그인 컨텍스트 저장
- anonymous state 유지
- invalid token 비활성화

Important mapping:

- `TOKEN_CN`: FCM registration token unique key
- `USER_ID`: JWT `meid`, anonymous state에서는 `NULL`
- `EQUP_ENBL_YN`: 활성 여부, anonymous state에서는 `Y`, permanent invalid token에서는 `N`
- `PLTF_CD`: `Android`, `IOS`

Design decision:

- `schema.sql`에 없는 login context 상세 정보는 `TB_EQUP_TOKEN` 확장 컬럼으로 우선 설계한다.

### `TB_PUSH_NTF_MSG`

Usage:

- 대화방 즉시 푸시 발송 요청마다 메시지 원장 row 생성
- `PUSH_NTF_MSG_ID`를 token-level history의 `MSG_ID`로 연결
- `TRGT_TYCD`는 `ALL`, `TOKEN`, `USER`, `TOPIC` 중 하나를 사용
- 대화방 사용자 대상 발송은 `TRGT_TYCD = USER`로 저장

### `TB_PUSH_NTF_MSG_HIS`

Usage:

- 장비토큰별 FCM 발송 결과 저장
- `TRSM_RSLT_CD`는 `SUCCESS`, `RETRY`, `FAILED` 중 하나로 저장
- `SUCCESS`: FCM 발송 성공
- `RETRY`: 일시 실패 또는 retry 가능한 실패
- `FAILED`: 영구 실패 또는 retry 불가 실패
- 유효하지 않은 FCM token으로 인한 `FAILED`는 `TB_EQUP_TOKEN` 비활성화로 이어진다.

## Main Flows

### Device Token Registration

1. 앱이 `POST /v2/register`를 호출한다.
2. controller가 FCM token, nullable JWT, platform code를 검증한다.
3. JWT가 있으면 verify와 claim mapping을 수행한다.
4. JWT가 없으면 anonymous state로 전환한다.
5. `TB_EQUP_TOKEN`을 `TOKEN_CN` 기준으로 upsert한다.
6. JWT, FCM token 원문, 메시지 원문은 로그와 응답에 포함하지 않는다.

### Chat Push

1. 원내대화방 또는 문의채팅방 서비스가 `POST /v2/push/chat-message`를 호출한다.
2. `TB_PUSH_NTF_MSG` row를 생성한다.
3. 발신자를 제외하고 수신자별 활성 로그인 장비토큰을 조회한다.
4. 수신 동의와 로그인 만료를 확인한다.
5. 장비토큰별 preview decision을 계산한다.
6. preview 허용 token에는 원문 payload를 생성한다.
7. preview 차단 token에는 대체 payload와 최소 data만 생성한다.
8. mock FCM sender를 호출한다.
9. `TB_PUSH_NTF_MSG_HIS`에 token-level 결과를 저장한다.

## Security Design Summary

- 모든 API 입력은 validation layer에서 type, length, format을 검증한다.
- JWT 검증과 claim mapping을 분리해 보안 핵심 로직을 격리한다.
- preview decision은 fail closed 기본값을 가진다.
- 미리보기 차단 payload에는 메시지 원문, 발신자명, 병원명, JWT, FCM token을 포함하지 않는다.
- global error handler는 내부 경로, stack trace, DB 상세 정보를 노출하지 않는다.
- structured log에는 correlation ID를 포함하되 민감 정보를 제외한다.

## Resiliency Design Summary

- DB, JWKS, FCM sender, consent lookup에는 timeout이 필요하다.
- JWKS 또는 DB 조회 실패가 원문 노출로 이어지지 않는다.
- 동의 조회 실패는 발송 제외로 처리한다.
- FCM sender 결과는 `SUCCESS`, `RETRY`, `FAILED`로 표준화한다.
- health check는 shallow와 dependency-aware readiness를 분리한다.
- direct/in-place deployment 위험은 후속 NFR/Infrastructure/Build-Test 산출물에 계속 기록한다.

## Testability Summary

Functional Design에서 다음 component의 testable property를 확정한다.

| Component | Candidate Property |
|---|---|
| `DeviceTokenContextManager` | token upsert와 anonymous transition invariant |
| `PreviewPolicyEngine` | invalid auth/context 조합에서는 preview allowed가 true가 될 수 없음 |
| `PushPayloadSanitizer` | blocked preview payload에는 민감 정보가 포함되지 않음 |
| `MessageLengthLimiter` | 모든 입력에서 표시 본문 길이는 20자 이하 |
| `JwtClaimMapper` | valid/invalid claim 조합 mapping 결과가 일관됨 |

## Open Items for Later Stages

- `TB_EQUP_TOKEN` 확장 컬럼명과 migration DDL
- notification consent 저장 위치와 schema
- retry 정책과 일시 실패 처리
- FCM 실제 Firebase Admin SDK adapter 포함 시점
- actuator endpoint 노출 범위와 인증/네트워크 제한
- PBT framework 선택
- direct/in-place deployment 위험 완화와 rollback 절차

## Extension Compliance Summary

### Security

| Rule Area | Status | Rationale |
|---|---|---|
| SECURITY-01 | Planned | DB encryption/TLS는 Infrastructure Design에서 구체화한다. |
| SECURITY-02 | N/A | Application Design에는 network intermediary 리소스가 없다. |
| SECURITY-03 | Compliant | structured logging, correlation ID, 민감 정보 제외 boundary가 포함되었다. |
| SECURITY-04 | N/A | HTML-serving endpoint가 없다. |
| SECURITY-05 | Compliant | controller validation boundary가 포함되었다. |
| SECURITY-06 | Planned | IAM/role은 Infrastructure Design 대상이다. |
| SECURITY-07 | Planned | network restriction은 Infrastructure Design 대상이다. |
| SECURITY-08 | Compliant | JWT 검증, token context, preview policy, 상세 조회 재검증 계약이 분리되었다. |
| SECURITY-09 | Compliant | safe error response와 global exception handler가 포함되었다. |
| SECURITY-10 | Planned | dependency pinning/scanning/SBOM은 Code Generation과 Build/Test 대상이다. |
| SECURITY-11 | Compliant | security-critical logic이 전용 component로 분리되었다. |
| SECURITY-12 | N/A | 푸시 서버는 password authentication을 구현하지 않는다. |
| SECURITY-13 | Compliant | critical data 변경은 DB 처리자/시각 필드와 structured log boundary로 추적 가능하게 설계한다. |
| SECURITY-14 | Planned | alerting/dashboard 세부 구성은 NFR/Infrastructure Design 대상이다. |
| SECURITY-15 | Compliant | external dependency error와 fail closed boundary가 설계에 포함되었다. |

Blocking security findings: None.

### Property-Based Testing

| Rule Area | Status | Rationale |
|---|---|---|
| PBT-01 | Planned | Functional Design에서 component별 property를 확정한다. |
| PBT-02 through PBT-08 | Planned | Code Generation 단계에서 구체 test로 구현한다. |
| PBT-09 | Planned | NFR Requirements에서 Java PBT framework를 선택한다. |
| PBT-10 | Planned | Build/Test에서 example-based test와 PBT를 함께 실행하도록 지시한다. |

Blocking PBT findings: None.

### Resiliency

| Rule Area | Status | Rationale |
|---|---|---|
| RESILIENCY-01 | Compliant | 푸시 API 서버는 Medium criticality workload로 요구사항에 기록되어 있다. |
| RESILIENCY-02 | Compliant | single-region multi-zone, cross-region DR 없음으로 결정되어 downstream에 전파된다. |
| RESILIENCY-03 | Planned | 경량 change record는 NFR/Build-Test 문서에 구체화한다. |
| RESILIENCY-04 | Planned | Jenkins, previous artifact rollback, direct/in-place risk를 downstream에 반영한다. |
| RESILIENCY-05 | Planned | metrics/logs/dashboard 세부 구성은 NFR/Infrastructure Design 대상이다. |
| RESILIENCY-06 | Compliant | shallow/deep health check component가 포함되었다. |
| RESILIENCY-07 | Planned | resiliency-specific alarms와 capacity monitoring은 NFR/Infrastructure Design 대상이다. |
| RESILIENCY-08 | Planned | multi-zone compute/database 구성은 Infrastructure Design 대상이다. |
| RESILIENCY-09 | Planned | autoscaling과 quota는 Infrastructure Design 대상이다. |
| RESILIENCY-10 | Compliant | DB, JWKS, FCM, consent dependency timeout/fail-closed boundary가 포함되었다. |
| RESILIENCY-11 through RESILIENCY-13 | Planned | DR/backup/runbook은 Infrastructure 및 Build/Test 지침에서 구체화한다. |
| RESILIENCY-14 | Planned | resiliency testing approach는 NFR Design 질문으로 다룬다. |
| RESILIENCY-15 | Planned | 경량 incident response와 COE는 NFR/Build-Test 문서로 구체화한다. |

Blocking resiliency findings: None.
