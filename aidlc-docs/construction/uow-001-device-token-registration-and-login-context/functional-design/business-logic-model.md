# UOW-001 비즈니스 로직 모델

## 목적

UOW-001은 `POST /v2/register` 요청을 처리하여 FCM registration token을 `TB_EQUP_TOKEN`에 등록 또는 갱신한다. 요청에 JWT가 있으면 검증된 claim으로 장비토큰별 로그인 컨텍스트를 저장하고, JWT가 없으면 장비토큰을 비활성화하지 않고 미로그인 사용자 상태로 전환한다.

## 확정된 설계 결정

| 항목 | 결정 |
|---|---|
| 로그인 컨텍스트 저장 위치 | `TB_EQUP_TOKEN` 직접 확장 |
| upsert 기준 | `TOKEN_CN` unique |
| 플랫폼 코드 | `Android`, `IOS` |
| JWT 검증 실패 | DB 변경 없이 safe error |
| 로그아웃 또는 JWT `null` 등록 | `USER_ID = NULL`, context field `NULL`, `EQUP_ENBL_YN = 'Y'` |
| 비활성 token 재등록 | 입력과 JWT 또는 anonymous 등록 조건이 유효하면 active로 재활성화 |
| raw JWT 저장 | 저장하지 않음 |
| JWT `iss`, `aud`, `jti` 저장 | 저장하지 않음. 검증에만 사용 |
| FCM token 길이 | 현재 `schema.sql` 기준 `TOKEN_CN VARCHAR(512)` 한도 내에서 검증 |

## 주요 입력과 출력

### 입력

| 입력 | 필수 여부 | 처리 |
|---|---|---|
| FCM registration token | 필수 | blank 금지, `TOKEN_CN` 길이 제한 적용 |
| platform code | 필수 | `Android`, `IOS`만 허용 |
| JWT | nullable | 있으면 검증 후 로그인 컨텍스트 생성, 없으면 anonymous transition |
| app version | 선택 | `APP_VER`에 저장 |
| language code | 선택 | `LANG_CD`에 저장 |
| correlation ID | 선택 | 응답과 로그 추적에 사용 |

### 출력

| 출력 | 설명 |
|---|---|
| 장비토큰 ID | `EQUP_TOKEN_ID` |
| 활성 여부 | `EQUP_ENBL_YN` |
| 로그인 상태 | `LOGGED_IN` 또는 `ANONYMOUS` |
| 갱신 일시 | `UPDT_PROC_DTM` 또는 생성 시 `RGST_PROC_DTM` |
| correlation ID | 요청 추적 ID |

응답에는 JWT 원문, FCM registration token 원문, 민감 claim 원문을 포함하지 않는다.

## 처리 모델

### 1. Controller 입력 검증

`DeviceTokenController`는 request boundary에서 다음을 검증한다.

| 항목 | 검증 규칙 |
|---|---|
| `TOKEN_CN` | `null`, blank 금지. 현재 schema 기준 512자 초과 금지 |
| `PLTF_CD` | `Android`, `IOS` allowlist |
| `APP_VER` | 선택값. 저장 컬럼 길이 초과 금지 |
| `LANG_CD` | 선택값. 저장 컬럼 길이 초과 금지 |
| JWT | nullable. 값이 있으면 문자열 크기 상한을 적용하고 검증기로 전달 |

검증 실패 시 application service를 호출하지 않고 safe error를 반환한다.

### 2. JWT 분기

`DeviceTokenRegistrationService`는 JWT 존재 여부로 흐름을 나눈다.

| 조건 | 흐름 |
|---|---|
| JWT 있음 | `JwtVerifier`로 signature, issuer, audience, `exp`, `nbf` 검증 후 `JwtClaimMapper`로 `LoginContext` 생성 |
| JWT 없음 | JWT 검증 없이 `AnonymousContext` 생성 |

JWT 검증과 JWKS 조회는 DB transaction 전에 수행한다. JWT 검증 실패, 만료, issuer 또는 audience 불일치, JWKS 조회 실패는 DB 변경 없이 safe error로 종료한다.

### 3. Claim Mapping

| JWT claim | 저장 또는 사용 방식 |
|---|---|
| `meid` | `USER_ID`에 저장. logged-in context 생성 시 필수 |
| `cuid` | `CUST_ID`에 저장. 없으면 preview 판단에서 customer match 불가 |
| `csct` | `CTMR_CTG_VAL`에 저장. 값이 존재하고 유효하면 사업자 로그인 상태로도 판단 |
| `mfa` | `true`일 때만 `TFA_RGST_YN = 'Y'`, 그 외 logged-in context에서는 `N` |
| `exp` | `LOGIN_EXRN_DTM`에 저장 |
| `nbf` | 검증에만 사용 |
| `iat` | 검증 또는 추적 판단에만 사용. 저장하지 않음 |
| `iss` | `osstem-auth-service` 검증에만 사용 |
| `aud` | `oss-mem-web` 검증에만 사용 |
| `jti` | 저장하지 않음 |

`LAST_AUTH_CTX_CN` 컬럼은 추가하지 않는다. 마지막 로그인 권한 컨텍스트는 `USER_ID`, `CUST_ID`, `CTMR_CTG_VAL` 조합으로 표현한다.

### 4. 로그인 컨텍스트 생성

`DeviceTokenContextManager`는 검증된 claim을 다음 logical state로 변환한다.

| 상태 | 조건 | 결과 |
|---|---|---|
| `LOGGED_IN` | JWT 유효, `meid` 존재, `exp` 현재 이후 | `USER_ID`, `CUST_ID`, `CTMR_CTG_VAL`, `TFA_RGST_YN`, `LOGIN_EXRN_DTM` 저장 |
| `ANONYMOUS` | JWT 없음 | `USER_ID`, `CUST_ID`, `CTMR_CTG_VAL`, `TFA_RGST_YN`, `LOGIN_EXRN_DTM` 제거 |
| `REJECTED` | JWT 검증 실패 또는 필수 claim 불량 | DB 변경 없이 safe error |

사업자 로그인 여부는 별도 저장 컬럼 없이 `CTMR_CTG_VAL`의 존재와 유효성으로 판단한다. UOW-002는 `CTMR_CTG_VAL`이 없거나 유효하지 않으면 preview를 허용하지 않는다.

### 5. Upsert와 상태 전이

`DeviceTokenRepository`는 `TOKEN_CN` unique 기준으로 하나의 transaction 안에서 row를 생성 또는 갱신한다.

| 기존 row | 요청 context | 최종 상태 |
|---|---|---|
| 없음 | `LOGGED_IN` | 새 row 생성, `EQUP_ENBL_YN = 'Y'`, 로그인 컨텍스트 저장 |
| 없음 | `ANONYMOUS` | 새 row 생성, `EQUP_ENBL_YN = 'Y'`, context field `NULL` |
| active logged-in | `LOGGED_IN` | 같은 row 갱신, 마지막 요청 context가 최종 상태 |
| active logged-in | `ANONYMOUS` | 같은 row 갱신, context field 제거, active 유지 |
| active anonymous | `LOGGED_IN` | 같은 row 갱신, 로그인 컨텍스트 저장 |
| inactive | valid registration | 같은 row 갱신, `EQUP_ENBL_YN = 'Y'`로 재활성화 |

같은 `TOKEN_CN`에 동시 요청이 들어오면 unique 제약과 transaction upsert를 기준으로 마지막으로 commit된 요청의 context를 최종 상태로 둔다.

## 데이터 변경 모델

### `TB_EQUP_TOKEN` 사용 컬럼

| 컬럼 | 방향 |
|---|---|
| `EQUP_TOKEN_ID` | row identity |
| `USER_ID` | JWT `meid`, anonymous 시 `NULL` |
| `PLTF_CD` | `Android` 또는 `IOS` |
| `TOKEN_CN` | FCM registration token, unique |
| `APP_VER` | 마지막 등록 요청의 앱 버전 |
| `LANG_CD` | 마지막 등록 요청의 언어 코드 |
| `EQUP_ENBL_YN` | 등록 또는 anonymous transition 후 `Y` |
| `PROC_PRGM_ID` | push application 처리 프로그램 ID |
| `RGST_PROCR_ID` | 생성 처리자 |
| `RGST_PROC_DTM` | 생성 시각 |
| `UPDT_PROCR_ID` | 갱신 처리자 |
| `UPDT_PROC_DTM` | 갱신 시각 |

### `TB_EQUP_TOKEN` 추가 논리 필드

| 논리 필드 | DB 컬럼 | 출처 | anonymous 시 |
|---|---|---|---|
| 거래처 ID | `CUST_ID` | JWT `cuid` | `NULL` |
| 고객/권한 구분 값 | `CTMR_CTG_VAL` | JWT `csct` | `NULL` |
| 2차 인증 완료 여부 | `TFA_RGST_YN` | JWT `mfa` | `NULL` |
| 로그인 만료 일시 | `LOGIN_EXRN_DTM` | JWT `exp` | `NULL` |

`CTMR_CTG_VAL`은 마지막 로그인 권한 컨텍스트의 일부이며, 값이 존재하고 유효한 경우 사업자 로그인 상태로도 사용한다.

## 오류 모델

| 오류 | 처리 |
|---|---|
| 입력 검증 실패 | safe error, DB 변경 없음 |
| JWT signature 실패 | safe error, DB 변경 없음 |
| JWT `iss` 또는 `aud` 불일치 | safe error, DB 변경 없음 |
| JWT `exp` 만료 또는 `nbf` 미도래 | safe error, DB 변경 없음 |
| JWKS 조회 실패 | safe error, DB 변경 없음 |
| DB upsert 실패 | transaction rollback, safe error |
| 동시 upsert 충돌 | unique 제약 기반 재시도 또는 DB upsert 결과 사용. 최종 commit 우선 |

## 테스트 가능한 속성

| Property | 범주 | 설명 |
|---|---|---|
| Token upsert invariant | Invariant, Stateful | 같은 `TOKEN_CN` 반복 등록은 같은 row identity를 유지하고 마지막 valid request의 context가 최종 상태가 된다. |
| Anonymous transition invariant | Invariant, Idempotence | JWT 없는 등록을 한 번 또는 여러 번 적용해도 context field는 `NULL`, `EQUP_ENBL_YN`은 `Y`이다. |
| Invalid JWT no-write invariant | Invariant | 검증 실패 JWT는 valid login context를 생성하지 않고 DB 변경을 만들지 않는다. |
| MFA mapping invariant | Invariant | JWT `mfa`가 boolean true일 때만 `TFA_RGST_YN = 'Y'`가 된다. |
| Platform domain invariant | Invariant | 저장되는 `PLTF_CD`는 항상 `Android` 또는 `IOS`이다. |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | 입력 검증, JWT 서버 검증, raw JWT 미저장, safe error, 민감정보 응답 제외, fail closed를 모델에 포함했다. |
| 속성 기반 테스트 | Compliant | PBT-01에 따라 business logic property를 식별하고 Code Generation으로 전달할 property를 명시했다. |
| 복원력 | Compliant | JWKS와 DB 실패 시 DB 변경 없이 fail closed 처리하며 timeout 세부값은 NFR Requirements로 전달한다. |

차단 항목: 없음.
