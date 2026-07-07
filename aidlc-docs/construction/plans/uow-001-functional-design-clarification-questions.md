# UOW-001 기능 설계 추가 확인 질문

## 배경

UOW-001 기능 설계 계획의 10개 답변은 모두 입력되었다. 다만 다음 항목은 기능 설계 산출물 생성 전에 더 정확한 결정이 필요하다.

- Question 2: 사내 표준을 사용하면서 필요한 값만 저장한다는 방향은 확인되었지만, 정확한 저장 필드 범위가 아직 정해지지 않았다.
- Question 3: `csct`는 사업자 로그인 여부 판정이 아니라 권한 컨텍스트로만 저장하는 답변이 선택되었다. 따라서 사업자 로그인 상태의 출처가 필요하다.
- Question 8: JWT 관련 값도 필요한 것만 저장한다고 답변되었으나, 어떤 JWT claim을 남길지 확정이 필요하다.

다음 질문에 각 항목의 문자만 `[Answer]:` 뒤에 입력해 주세요. 선택지와 다른 기준이 필요하면 마지막 `X`를 선택하고 설명을 적어 주세요.

## Question 1
`TB_EQUP_TOKEN`에 추가 저장할 로그인 컨텍스트 필드 범위는 무엇인가요?

A) 기능상 필수 최소 필드만 저장한다: 거래처 ID, 마지막 권한 컨텍스트, 사업자 로그인 여부, MFA 완료 여부, 로그인 만료 일시

B) 기능 필수 필드에 JWT 추적 필드를 추가한다: 거래처 ID, 마지막 권한 컨텍스트, 사업자 로그인 여부, MFA 완료 여부, 로그인 만료 일시, JWT issuer, JWT audience, JWT ID

C) 기존 `TB_EQUP_TOKEN` 컬럼만 사용하고 추가 로그인 컨텍스트 필드는 만들지 않는다. 이 경우 UOW-002의 미리보기 허용 판단은 별도 외부 조회 또는 기본 차단 정책으로 처리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 2
Question 1에서 선택한 필드의 실제 DB 컬럼명은 어떻게 정할까요?

A) 다음 후보명을 사용한다: `CUST_ID`, `LAST_AUTH_CTX_CN`, `BIZ_LOGIN_YN`, `MFA_CMPL_YN`, `LOGIN_EXPIRES_DTM`, 필요 시 `JWT_ISS`, `JWT_AUD`, `JWT_ID`

B) 사내 DB 표준 컬럼명을 사용한다. `[Answer]:` 뒤에 실제 컬럼명 목록을 적는다.

C) Functional Design에서는 논리 필드명만 확정하고, 실제 컬럼명은 Code Generation 또는 migration 작성 시 확정한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: X A 후보명을 따르되 `LAST_AUTH_CTX_CN`는 의미하는바를 알지 못함

## Question 3
`csct`를 사업자 로그인 여부 판정에 사용하지 않는다면, 사업자 로그인 상태는 어디서 얻을까요?

A) 별도 JWT claim으로 판단한다. `[Answer]:` 뒤에 claim 이름과 true 조건을 적는다.

B) `csct`의 존재 또는 유효 코드를 사업자 로그인 상태로도 사용한다. 기존 답변을 이 방향으로 보정한다.

C) UOW-001에서는 사업자 로그인 상태를 저장하지 않는다. UOW-002 미리보기 판단 시 별도 서비스 조회 또는 기본 차단 정책으로 처리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 4
JWT `iss`, `aud`, `jti`는 저장하지 않아도 될까요?

A) 저장하지 않는다. 검증에는 사용하지만 DB에는 업무 판단에 필요한 파생 상태만 남긴다.

B) `iss`, `aud`는 저장하지 않고 `jti`만 저장한다.

C) `iss`, `aud`, `jti`를 모두 저장한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Extension Compliance Check

| Extension | 현재 상태 | 근거 |
|---|---|---|
| 보안 | Compliant for clarification | raw JWT와 FCM token 원문 저장은 선택지에서 기본 제외하고, 필요한 claim 또는 파생 상태만 저장하도록 확인한다. |
| 속성 기반 테스트 | Compliant for clarification | 저장 필드가 확정되어야 anonymous transition invariant와 invalid JWT mapping invariant를 정확히 정의할 수 있다. |
| 복원력 | Compliant for clarification | 사업자 로그인 상태 출처가 확정되어야 UOW-002에서 외부 조회 의존성 또는 fail-closed 정책을 명확히 분리할 수 있다. |

차단 항목: 없음. 단, 위 질문이 해결되기 전에는 UOW-001 기능 설계 산출물 생성을 진행하지 않는다.
