# UOW-001 기능 설계 계획

## 단위 정보

| 항목 | 내용 |
|---|---|
| Unit | UOW-001. 장비토큰 등록과 로그인 컨텍스트 |
| Construction Stage | Functional Design |
| 주요 API | `POST /v2/register` |
| 주요 테이블 | `TB_EQUP_TOKEN` |
| 관련 스토리 | US-001, US-002, US-103 |
| 보조 스토리 | US-102, US-106 |

## 설계 범위

이 기능 설계는 FCM registration token 등록, nullable JWT 처리, JWT claim 기반 로그인 컨텍스트 저장, JWT `null` 등록 시 미로그인 사용자 상태 전환, `TOKEN_CN` unique 기준 upsert, 입력 검증, 안전한 오류 처리, 테스트 가능한 속성을 정의한다.

UOW-001은 `TB_PUSH_NTF_MSG` 및 `TB_PUSH_NTF_MSG_HIS` 전송 이력 설계를 직접 생성하지 않는다. 해당 범위는 UOW-003에서 다룬다.

## 계획 체크리스트

- [x] UOW-001 작업 단위 정의를 검토한다.
- [x] UOW-001 스토리 배정과 요구사항 trace를 검토한다.
- [x] `schema.sql` 기반 `TB_EQUP_TOKEN` 기존 컬럼과 `TOKEN_CN` unique 제약을 반영한다.
- [x] enabled extension 적용 범위를 확인한다.
- [x] 아래 질문의 모든 `[Answer]:` 값을 수집한다.
- [x] 답변의 누락, 모순, 모호성을 분석한다.
- [x] 필요 시 추가 clarification question 파일을 생성한다.
- [x] `business-logic-model.md`를 생성한다.
- [x] `business-rules.md`를 생성한다.
- [x] `domain-entities.md`를 생성한다.
- [x] 테스트 가능한 속성 및 PBT 후보를 기능 설계 산출물에 명시한다.
- [x] 보안, 속성 기반 테스트, 복원력 extension compliance를 검증한다.
- [x] 기능 설계 완료 메시지를 표준 2-option 형식으로 제시한다.

## 설계 입력 요약

### 기존 테이블

| 컬럼 | UOW-001 사용 방향 |
|---|---|
| `EQUP_TOKEN_ID` | 장비토큰 row 식별자 |
| `USER_ID` | JWT `meid` 기반 로그인 사용자 ID. 미로그인 상태에서는 `NULL` 우선 검토 |
| `PLTF_CD` | `Android`, `IOS`만 허용 |
| `TOKEN_CN` | FCM registration token. unique upsert 기준 |
| `APP_VER` | 앱 버전 저장 |
| `LANG_CD` | 언어 코드 저장 |
| `EQUP_ENBL_YN` | 유효 장비토큰 여부. 로그아웃 또는 JWT `null` 등록 시 `Y` 유지 |
| audit fields | 등록/수정 처리자와 처리일시 저장 |

### 추가 컨텍스트 후보

- 거래처 ID: JWT `cuid`
- 사업자 로그인 상태: JWT `csct` 기반
- 마지막 로그인 권한 컨텍스트: `meid`, `cuid`, `csct`
- MFA 완료 여부: JWT `mfa`
- 로그인 만료 시간: JWT `exp`
- JWT issuer: JWT `iss`
- JWT audience: JWT `aud`
- JWT ID: JWT `jti`

## 질문

다음 질문에 각 항목의 문자만 `[Answer]:` 뒤에 입력해 주세요. 선택지와 다른 기준이 필요하면 마지막 `X`를 선택하고 설명을 적어 주세요.

## Question 1
로그인 컨텍스트 상세 정보는 어디에 저장할까요?

A) `TB_EQUP_TOKEN`을 직접 확장한다. 장비토큰과 마지막 로그인 컨텍스트를 한 row에서 관리한다.

B) `EQUP_TOKEN_ID` 기준 1:1 별도 context table을 만든다. 기존 장비토큰 row와 로그인 컨텍스트 row를 분리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 2
`TB_EQUP_TOKEN`을 확장한다면 컬럼 명명 방식은 어떤 방향이 좋을까요?

A) 업무 의미 중심 컬럼명을 사용한다. 예: `CUST_ID`, `BIZ_LOGIN_YN`, `MFA_CMPL_YN`, `LOGIN_EXPIRES_DTM`, `JWT_ISS`, `JWT_AUD`, `JWT_ID`, `LAST_AUTH_CTX_CN`

B) JWT claim 중심 컬럼명을 사용한다. 예: `CUID`, `CSCT`, `MFA_YN`, `JWT_EXP_DTM`, `JWT_NBF_DTM`, `JWT_IAT_DTM`, `JWT_JTI`

C) 사내 DB 표준 명명 규칙이 별도로 있으므로 `[Answer]:` 뒤에 기준을 적는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: X 사내 표준을 사용하는데 다음만 저장하려고 한다. 문제가 있는지 확인을 부탁함
`CUST_ID`, `MFA_CMPL_YN -> TFA_RGST_YN`, `LOGIN_EXPIRES_DTM -> LOGIN_EXRN_DTM`, `CSCT -> CTMR_CTG_VAL`

## Question 3
JWT `csct` claim은 어떻게 해석해야 할까요?

A) 값이 존재하고 유효하면 사업자 로그인 상태로 본다. `csct` 값 자체는 마지막 로그인 권한 컨텍스트에 포함한다.

B) 허용 가능한 `csct` 코드 목록이 별도로 있다. `[Answer]:` 뒤에 코드 목록 또는 참조 위치를 적는다.

C) 사업자 로그인 여부는 별도 claim이나 외부 조회로 판단하고, `csct`는 권한 컨텍스트 값으로만 저장한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 4
JWT가 전달되었지만 검증에 실패하거나 만료된 경우 `v2/register`는 어떻게 처리해야 할까요?

A) 요청을 safe error로 거부하고 DB 변경을 하지 않는다.

B) FCM token만 anonymous 상태로 등록 또는 갱신하고 로그인 컨텍스트는 저장하지 않는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 5
영구 실패로 비활성화된 FCM token이 다시 `v2/register`로 들어오면 어떻게 처리해야 할까요?

A) 입력과 JWT가 유효하면 `EQUP_ENBL_YN = 'Y'`로 재활성화하고 최신 컨텍스트로 갱신한다.

B) 비활성 상태를 유지하고 별도 관리자 처리 또는 token refresh를 요구한다.

C) 비활성 사유가 FCM invalid token인 경우에는 재활성화하지 않고, 그 외 사유만 재활성화한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
JWT `null` 등록 또는 로그아웃에 따른 미로그인 사용자 상태는 어떻게 표현할까요?

A) `USER_ID = NULL`, `EQUP_ENBL_YN = 'Y'`, 로그인 컨텍스트 컬럼은 모두 `NULL`로 만든다.

B) 별도 상태 컬럼을 추가해 `ANONYMOUS` 같은 명시 상태값을 저장하고, 로그인 컨텍스트 컬럼도 제거한다.

C) 별도 context table을 사용한다면 context row를 삭제하고 `TB_EQUP_TOKEN` row는 active로 유지한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 7
`TOKEN_CN` 길이는 기존 schema의 `VARCHAR(255)`를 그대로 사용할까요?

A) 기존 `VARCHAR(255)`를 유지하고, 255자를 초과하는 FCM registration token은 입력 검증에서 거부한다.

B) FCM registration token 길이 여유를 위해 `TOKEN_CN` 컬럼 길이를 확장하는 migration을 설계한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8
JWT 관련 값은 어디까지 저장할까요?

A) raw JWT는 저장하지 않고, 파생 claim과 `iss`, `aud`, `jti`, `exp`만 저장한다.

B) raw JWT는 저장하지 않고, `jti`도 원문 대신 hash 또는 fingerprint로 저장한다.

C) 운영 추적을 위해 raw JWT 저장이 필요하다. 저장 시 암호화와 접근 제한을 별도 설계한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: X Question 2의 답처럼 필요한것만 저장한다.

## Question 9
같은 `TOKEN_CN`에 대해 동시 등록 요청이 들어오면 어떤 upsert 의미를 사용할까요?

A) `TOKEN_CN` unique 제약과 transaction upsert를 사용하고, 마지막으로 commit된 요청의 컨텍스트를 최종 상태로 둔다.

B) 낙관적 잠금 또는 version 컬럼을 두고 충돌 시 한 요청을 거부한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10
`v2/register` 성공 응답에는 어떤 정보를 포함할까요?

A) 장비토큰 ID, active 여부, 로그인 상태, 갱신 일시, correlation ID를 반환하고 JWT/FCM token 원문은 반환하지 않는다.

B) 성공 여부와 correlation ID만 반환한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Extension Compliance Check

| Extension | 현재 상태 | 기능 설계 반영 방향 |
|---|---|---|
| 보안 | Compliant for planning | JWT 검증 실패 시 fail closed, raw token/JWT 로그 금지, 입력 검증, safe error를 설계 질문과 산출물 범위에 포함했다. |
| 속성 기반 테스트 | Compliant for planning | token upsert invariant, anonymous transition invariant, invalid JWT claim 조합 property를 기능 설계 산출물에 반영할 계획이다. |
| 복원력 | Compliant for planning | JWKS timeout/cache failure와 DB 실패 시 DB 변경 없음 또는 safe error 동작을 후속 기능 설계에서 명시할 계획이다. |

차단 항목: 없음.

## 다음 단계

사용자가 clarification 질문의 모든 `[Answer]:` 값을 채운 뒤 완료를 알리면, 답변을 검토하고 누락 또는 모호성이 없을 때 UOW-001 기능 설계 산출물을 생성한다.
