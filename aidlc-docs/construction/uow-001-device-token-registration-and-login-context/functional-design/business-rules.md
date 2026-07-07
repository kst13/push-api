# UOW-001 비즈니스 규칙

## 입력 검증 규칙

| Rule ID | 규칙 | 실패 처리 |
|---|---|---|
| UOW001-BR-001 | FCM registration token은 필수이며 `null`, blank일 수 없다. | safe error, DB 변경 없음 |
| UOW001-BR-002 | FCM registration token은 현재 `schema.sql`의 `TOKEN_CN VARCHAR(512)` 한도를 초과할 수 없다. | safe error, DB 변경 없음 |
| UOW001-BR-003 | `PLTF_CD`는 `Android`, `IOS`만 허용한다. | safe error, DB 변경 없음 |
| UOW001-BR-004 | `APP_VER`, `LANG_CD`는 저장 컬럼 길이를 초과할 수 없다. | safe error, DB 변경 없음 |
| UOW001-BR-005 | JWT는 nullable이다. 값이 없는 것은 오류가 아니라 anonymous transition 요청이다. | 해당 없음 |

## JWT 검증 규칙

| Rule ID | 규칙 | 실패 처리 |
|---|---|---|
| UOW001-BR-010 | JWT가 있으면 signature를 JWKS 기반으로 검증한다. | safe error, DB 변경 없음 |
| UOW001-BR-011 | JWT `iss`는 `osstem-auth-service`여야 한다. | safe error, DB 변경 없음 |
| UOW001-BR-012 | JWT `aud`는 `oss-mem-web`을 포함하거나 일치해야 한다. | safe error, DB 변경 없음 |
| UOW001-BR-013 | JWT `exp`는 현재 시각 이후여야 한다. | safe error, DB 변경 없음 |
| UOW001-BR-014 | JWT `nbf`가 있으면 현재 시각이 `nbf` 이후여야 한다. | safe error, DB 변경 없음 |
| UOW001-BR-015 | raw JWT, `iss`, `aud`, `jti`는 DB에 저장하지 않는다. | 해당 없음 |

## Claim Mapping 규칙

| Rule ID | 규칙 | 저장 또는 판단 |
|---|---|---|
| UOW001-BR-020 | `meid`는 logged-in context의 사용자 ID이다. | `TB_EQUP_TOKEN.USER_ID` |
| UOW001-BR-021 | `meid`가 없거나 blank이면 logged-in context를 만들 수 없다. | safe error, DB 변경 없음 |
| UOW001-BR-022 | `cuid`는 거래처 ID이다. | `CUST_ID` |
| UOW001-BR-023 | `csct`는 고객/권한 구분 값이다. | `CTMR_CTG_VAL` |
| UOW001-BR-024 | `csct` 값이 존재하고 유효하면 사업자 로그인 상태로 판단한다. | `CTMR_CTG_VAL` 기반 파생 |
| UOW001-BR-025 | `mfa`는 boolean true일 때만 MFA 완료로 판단한다. | `TFA_RGST_YN = 'Y'` |
| UOW001-BR-026 | `mfa`가 없거나 true가 아니면 MFA 미완료로 판단한다. | `TFA_RGST_YN = 'N'` |
| UOW001-BR-027 | `exp`는 로그인 컨텍스트 만료 일시이다. | `LOGIN_EXRN_DTM` |

## 로그인 컨텍스트 저장 규칙

| Rule ID | 규칙 |
|---|---|
| UOW001-BR-030 | 로그인 컨텍스트 상세 정보는 `TB_EQUP_TOKEN`을 직접 확장해 저장한다. |
| UOW001-BR-031 | 추가 저장 컬럼은 `CUST_ID`, `CTMR_CTG_VAL`, `TFA_RGST_YN`, `LOGIN_EXRN_DTM`로 한정한다. |
| UOW001-BR-032 | `LAST_AUTH_CTX_CN`은 추가하지 않는다. 마지막 권한 컨텍스트는 `USER_ID`, `CUST_ID`, `CTMR_CTG_VAL` 조합이다. |
| UOW001-BR-033 | 별도 `BIZ_LOGIN_YN`은 필수 저장 컬럼으로 두지 않는다. 사업자 로그인 여부는 `CTMR_CTG_VAL` 존재와 유효성으로 판단한다. |
| UOW001-BR-034 | `iss`, `aud`, `jti`, raw JWT는 검증 이후 폐기하고 저장하지 않는다. |

## Anonymous 상태 전이 규칙

| Rule ID | 규칙 |
|---|---|
| UOW001-BR-040 | JWT가 없는 `v2/register` 요청은 anonymous transition이다. |
| UOW001-BR-041 | anonymous transition은 장비토큰을 비활성화하지 않는다. |
| UOW001-BR-042 | anonymous transition 후 `EQUP_ENBL_YN = 'Y'`를 유지한다. |
| UOW001-BR-043 | anonymous transition 후 `USER_ID`, `CUST_ID`, `CTMR_CTG_VAL`, `TFA_RGST_YN`, `LOGIN_EXRN_DTM`은 `NULL`이다. |
| UOW001-BR-044 | anonymous token은 후속 일반 푸시의 수신 기반으로 남는다. |
| UOW001-BR-045 | anonymous token은 UOW-002의 원내대화방 및 문의채팅방 사용자 대상 발송에서 제외된다. |

## Upsert와 재활성화 규칙

| Rule ID | 규칙 |
|---|---|
| UOW001-BR-050 | `TOKEN_CN`은 장비토큰 row의 unique 기준이다. |
| UOW001-BR-051 | 같은 `TOKEN_CN`이 다시 등록되면 기존 row를 갱신한다. |
| UOW001-BR-052 | 새로운 `TOKEN_CN`이면 새 row를 생성한다. |
| UOW001-BR-053 | 같은 `TOKEN_CN`에 여러 요청이 동시에 들어오면 마지막으로 commit된 요청의 context가 최종 상태가 된다. |
| UOW001-BR-054 | 영구 실패로 inactive 처리된 token도 유효한 등록 요청이 들어오면 `EQUP_ENBL_YN = 'Y'`로 재활성화한다. |
| UOW001-BR-055 | JWT 검증 실패 요청은 existing row를 anonymous로 전환하지 않는다. DB 변경 없이 거부한다. |

## 응답과 로깅 규칙

| Rule ID | 규칙 |
|---|---|
| UOW001-BR-060 | 성공 응답에는 장비토큰 ID, active 여부, 로그인 상태, 갱신 일시, correlation ID만 포함한다. |
| UOW001-BR-061 | 성공 또는 오류 응답에는 JWT 원문, FCM token 원문, claim 원문을 포함하지 않는다. |
| UOW001-BR-062 | structured log는 correlation ID, 결과 코드, platform, logical state 정도만 남긴다. |
| UOW001-BR-063 | log에는 JWT, FCM token, 사용자 식별자, 거래처 ID를 원문으로 남기지 않는다. |
| UOW001-BR-064 | 오류 응답은 stack trace, DB 오류 세부, 내부 경로를 노출하지 않는다. |

## UOW-002 전달 규칙

| Rule ID | 전달 내용 |
|---|---|
| UOW001-BR-070 | UOW-002는 `USER_ID IS NOT NULL`, `EQUP_ENBL_YN = 'Y'`, `LOGIN_EXRN_DTM` 미만료 조건을 logged-in active token 조회 조건으로 사용한다. |
| UOW001-BR-071 | UOW-002는 `CUST_ID`와 채팅방 거래처 ID를 비교한다. |
| UOW001-BR-072 | UOW-002는 `CTMR_CTG_VAL`과 채팅방 권한 컨텍스트를 비교한다. |
| UOW001-BR-073 | UOW-002는 `TFA_RGST_YN = 'Y'`일 때만 MFA 완료로 판단한다. |
| UOW001-BR-074 | `CTMR_CTG_VAL`이 없거나 유효하지 않으면 사업자 로그인 상태가 아니므로 preview는 차단한다. |

## Example-Based Test 후보

| Test ID | 시나리오 |
|---|---|
| UOW001-EX-001 | 신규 FCM token과 유효 JWT 등록 시 row 생성 및 context 저장 |
| UOW001-EX-002 | 같은 FCM token으로 다른 JWT 등록 시 row identity 유지 및 context 갱신 |
| UOW001-EX-003 | JWT 없는 등록 시 active anonymous 상태 전환 |
| UOW001-EX-004 | 만료 JWT 등록 시 DB 변경 없음 |
| UOW001-EX-005 | platform이 `Android`, `IOS`가 아니면 거부 |
| UOW001-EX-006 | inactive token 재등록 시 active 재전환 |

## Property-Based Test 후보

| Property ID | 범주 | 검증할 규칙 |
|---|---|---|
| UOW001-PBT-001 | Stateful, Invariant | 같은 `TOKEN_CN`에 대한 임의의 valid registration sequence는 하나의 row identity를 유지한다. |
| UOW001-PBT-002 | Idempotence, Invariant | anonymous transition을 반복 적용해도 active anonymous 상태가 유지된다. |
| UOW001-PBT-003 | Invariant | invalid JWT 조합은 어떤 경우에도 logged-in context를 저장하지 않는다. |
| UOW001-PBT-004 | Invariant | `mfa`가 boolean true가 아닌 모든 값은 `TFA_RGST_YN = 'Y'`를 만들 수 없다. |
| UOW001-PBT-005 | Invariant | 저장되는 platform code는 `Android`, `IOS` 집합 밖으로 나갈 수 없다. |

## Extension Compliance

| Extension | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | 입력 검증, JWT fail closed, 민감정보 미저장과 미로깅, safe error 규칙을 명시했다. |
| 속성 기반 테스트 | Compliant | PBT-01 설계 단계 요구에 맞춰 testable property와 example test 후보를 분리했다. |
| 복원력 | Compliant | JWKS 실패, JWT 실패, DB 실패가 권한 없는 context 저장으로 이어지지 않도록 fail closed 규칙을 명시했다. |

차단 항목: 없음.
