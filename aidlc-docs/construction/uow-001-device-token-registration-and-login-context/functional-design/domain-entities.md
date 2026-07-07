# UOW-001 도메인 엔티티

## Entity Summary

| Domain Object | 역할 | 구현 위치 후보 |
|---|---|---|
| `RegisterDeviceTokenCommand` | `v2/register` 입력을 application layer로 전달 | `com.osstem.push.application` |
| `DeviceToken` | `TB_EQUP_TOKEN` row의 domain view | `com.osstem.push.domain` |
| `LoginContext` | JWT 기반 로그인 컨텍스트 | `com.osstem.push.domain` |
| `AnonymousContext` | 미로그인 사용자 상태 전이 요청 | `com.osstem.push.domain` |
| `VerifiedJwtClaims` | 검증 완료된 JWT claim set | `com.osstem.push.infrastructure.jwt` 또는 domain adapter boundary |
| `DeviceTokenRegistrationResult` | 등록 처리 결과 | `com.osstem.push.application` |

## `RegisterDeviceTokenCommand`

| Field | Type | Rule |
|---|---|---|
| `fcmToken` | string | 필수, blank 금지, 최대 512자 |
| `platformCode` | enum | `Android`, `IOS` |
| `jwt` | nullable string | 있으면 검증 대상, 없으면 anonymous transition |
| `appVersion` | nullable string | `APP_VER` 길이 이내 |
| `languageCode` | nullable string | `LANG_CD` 길이 이내 |
| `correlationId` | string | 없으면 서버에서 생성 |

## `DeviceToken`

| Field | DB Column | Rule |
|---|---|---|
| `id` | `EQUP_TOKEN_ID` | DB identity |
| `userId` | `USER_ID` | logged-in 시 JWT `meid`, anonymous 시 `NULL` |
| `platformCode` | `PLTF_CD` | `Android`, `IOS` |
| `tokenContent` | `TOKEN_CN` | FCM registration token, unique |
| `appVersion` | `APP_VER` | 마지막 등록 요청 기준 |
| `languageCode` | `LANG_CD` | 마지막 등록 요청 기준 |
| `enabled` | `EQUP_ENBL_YN` | active면 `Y` |
| `customerId` | `CUST_ID` | JWT `cuid`, anonymous 시 `NULL` |
| `customerCategoryValue` | `CTMR_CTG_VAL` | JWT `csct`, anonymous 시 `NULL` |
| `twoFactorRegistered` | `TFA_RGST_YN` | JWT `mfa=true`이면 `Y`, logged-in incomplete면 `N`, anonymous면 `NULL` |
| `loginExpiresAt` | `LOGIN_EXRN_DTM` | JWT `exp`, anonymous 시 `NULL` |
| `createdBy` | `RGST_PROCR_ID` | 처리자 |
| `createdAt` | `RGST_PROC_DTM` | 생성 일시 |
| `updatedBy` | `UPDT_PROCR_ID` | 수정 처리자 |
| `updatedAt` | `UPDT_PROC_DTM` | 수정 일시 |

## `LoginContext`

| Field | Source | Rule |
|---|---|---|
| `userId` | JWT `meid` | 필수, blank 금지 |
| `customerId` | JWT `cuid` | preview customer match에 사용 |
| `customerCategoryValue` | JWT `csct` | 권한 컨텍스트와 사업자 로그인 상태 판단에 사용 |
| `mfaCompleted` | JWT `mfa` | boolean true일 때만 true |
| `expiresAt` | JWT `exp` | 현재 시각 이후여야 함 |

### Derived Predicates

| Predicate | 정의 |
|---|---|
| `isLoggedIn` | `userId`가 있고 `expiresAt`이 현재 이후 |
| `isBusinessLoggedIn` | `customerCategoryValue`가 존재하고 유효하며 `expiresAt`이 현재 이후 |
| `isMfaCompleted` | `mfaCompleted = true`이고 `expiresAt`이 현재 이후 |
| `lastAuthorizationContext` | `userId`, `customerId`, `customerCategoryValue` 조합 |

`lastAuthorizationContext`는 별도 DB 컬럼이 아니라 기존 및 추가 컬럼의 조합이다.

## `AnonymousContext`

| Field | Value |
|---|---|
| `userId` | `NULL` |
| `customerId` | `NULL` |
| `customerCategoryValue` | `NULL` |
| `twoFactorRegistered` | `NULL` |
| `loginExpiresAt` | `NULL` |
| `enabled` | `Y` |

`AnonymousContext`는 미로그인 장비토큰을 일반 알림 수신 기반으로 유지하기 위한 상태이다. 이 상태는 원내대화방 및 문의채팅방 사용자 대상 발송의 logged-in token 조회 대상이 아니다.

## `VerifiedJwtClaims`

| Field | Source | Persistence |
|---|---|---|
| `subjectUserId` | `meid` | `USER_ID`로 저장 |
| `customerId` | `cuid` | `CUST_ID`로 저장 |
| `customerCategoryValue` | `csct` | `CTMR_CTG_VAL`로 저장 |
| `mfa` | `mfa` | `TFA_RGST_YN`으로 저장 |
| `expiresAt` | `exp` | `LOGIN_EXRN_DTM`으로 저장 |
| `notBefore` | `nbf` | 저장하지 않음 |
| `issuedAt` | `iat` | 저장하지 않음 |
| `issuer` | `iss` | 저장하지 않음 |
| `audience` | `aud` | 저장하지 않음 |
| `jwtId` | `jti` | 저장하지 않음 |

`VerifiedJwtClaims`는 검증 완료 후 domain mapping에만 사용하고 raw JWT와 검증 전 claim set은 domain object로 노출하지 않는다.

## `DeviceTokenRegistrationResult`

| Field | 설명 |
|---|---|
| `deviceTokenId` | `EQUP_TOKEN_ID` |
| `enabled` | active 여부 |
| `loginState` | `LOGGED_IN` 또는 `ANONYMOUS` |
| `updatedAt` | 갱신 또는 생성 일시 |
| `correlationId` | 요청 추적 ID |

## State Transitions

| From | Event | To |
|---|---|---|
| none | valid JWT registration | active logged-in |
| none | JWT null registration | active anonymous |
| active logged-in | valid JWT registration | active logged-in with latest context |
| active logged-in | JWT null registration | active anonymous |
| active anonymous | valid JWT registration | active logged-in |
| active anonymous | JWT null registration | active anonymous |
| inactive | valid registration | active logged-in or active anonymous |
| any state | invalid JWT registration | unchanged |

## Persistence Contract

| Contract | 설명 |
|---|---|
| Identity | `TOKEN_CN` unique가 row identity lookup 기준이다. |
| Atomicity | context update와 active flag update는 같은 transaction에서 처리한다. |
| Last write wins | 같은 `TOKEN_CN` 동시 upsert는 마지막 commit 결과를 최종 상태로 둔다. |
| Sensitive data | raw JWT는 저장하지 않는다. FCM token은 business key로 저장하지만 로그와 응답에는 원문을 노출하지 않는다. |
| Context clearing | anonymous transition은 모든 authorization context field를 제거한다. |

## PBT Domain Generators

| Generator | 생성 대상 | 제약 |
|---|---|---|
| `FcmTokenGenerator` | FCM token 문자열 | 1자 이상 512자 이하, blank 제외 |
| `PlatformCodeGenerator` | platform code | valid set과 invalid set을 분리 |
| `ValidJwtClaimsGenerator` | valid claim 조합 | `meid` 존재, 시간 claim 유효, issuer/audience valid |
| `InvalidJwtClaimsGenerator` | invalid claim 조합 | issuer, audience, exp, nbf, missing `meid` 변형 포함 |
| `RegistrationSequenceGenerator` | 같은 token에 대한 등록 명령 sequence | logged-in, anonymous, invalid JWT event 혼합 |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | security-critical JWT verification, claim mapping, state transition을 분리하고 raw secret 저장을 배제했다. |
| 속성 기반 테스트 | Compliant | domain generator와 stateful property 대상 entity를 식별했다. |
| 복원력 | Compliant | invalid JWT와 dependency failure가 unchanged state로 귀결되는 fail-closed transition을 정의했다. |

차단 항목: 없음.
