# 작업 단위 스토리 맵

## 스토리 배정 요약

| Story | Primary Unit | Secondary Unit | 근거 |
|---|---|---|---|
| US-001 | UOW-001 | UOW-004 | Token registration, JWT verification, login context |
| US-002 | UOW-001 | UOW-002 | Anonymous state transition과 chat push exclusion |
| US-003 | UOW-002 | UOW-003, UOW-004 | Chat push request, target selection, downstream payload/history |
| US-004 | UOW-002 | UOW-003 | Preview policy와 preview-dependent payload |
| US-006 | UOW-002 | UOW-003 | 문의채팅방도 동일 targeting 및 preview policy 사용 |
| US-101 | UOW-002 | UOW-003 | Role/customer mismatch preview deny와 safe payload |
| US-102 | UOW-002 | UOW-001 | MFA/JWT validity가 token context와 preview decision에 영향 |
| US-103 | UOW-001 | UOW-002 | JWT null registration이 context를 제거하고 chat push에서 제외 |
| US-104 | UOW-003 | UOW-002 | Blocked preview payload sanitization |
| US-105 | UOW-004 | UOW-001, UOW-002, UOW-003 | 모든 flow의 dependency failure와 fail closed |
| US-106 | UOW-001 | UOW-002, UOW-004 | register와 chat push API validation |
| US-107 | UOW-002 | UOW-003 | Push payload detail identifier와 downstream revalidation contract |
| US-005 | UOW-003 | UOW-004 | Send result, history, invalid token handling |
| US-108 | UOW-004 | UOW-001, UOW-002, UOW-003 | 모든 feature flow의 health, metric, log |
| US-201 | UOW-004 | 없음 | Change management, rollback, incident response |

## UOW-001 스토리 세부 배정

| Story | 포함된 acceptance theme |
|---|---|
| US-001 | FCM token upsert, JWT validation, claim mapping, `mfa=true`, invalid token input rejection |
| US-002 | JWT null 로그아웃, active anonymous token, context clearing |
| US-103 | JWT null 재등록 시 user/authorization context 제거 |
| US-102 secondary | invalid JWT `exp`, `nbf`, issuer, audience 처리 |
| US-106 secondary | `v2/register` validation |

PBT 배정:

- token upsert invariant
- JWT claim combination generator
- anonymous transition invariant

## UOW-002 스토리 세부 배정

| Story | 포함된 acceptance theme |
|---|---|
| US-003 | chat push API validation, sender exclusion, recipient token selection, per-token decision |
| US-004 | login, business login, MFA, role context, customer match 시 preview allowed |
| US-006 | 문의채팅방에 동일 policy 적용 |
| US-101 | role/customer mismatch 시 preview denied |
| US-102 | MFA/JWT invalidity 시 preview denied |
| US-107 secondary | payload identifier는 authorization proof가 아님 |
| US-105 secondary | DB/consent failure fail closed |

PBT 배정:

- valid context combination에서만 preview allowed
- invalid auth/context combination은 preview allowed를 생성할 수 없음
- consent lookup failure는 안전하게 제외 또는 차단

## UOW-003 스토리 세부 배정

| Story | 포함된 acceptance theme |
|---|---|
| US-005 | FCM result, send history, invalid token disable |
| US-104 | blocked preview payload에서 sensitive data 제외 |
| US-003 secondary | token-level payload generation과 history persistence |
| US-004 secondary | 20자 제한이 적용된 preview allowed payload |
| US-101 secondary | role/customer mismatch에 대한 blocked payload |
| US-107 secondary | data payload는 최소 detail identifier만 포함 |

PBT 배정:

- blocked preview payload에는 sensitive preview data가 없음
- visible body length는 최대 20자
- `TRSM_RSLT_CD`는 `SUCCESS`, `RETRY`, `FAILED` 중 하나
- partial token failure에 `PARTIAL_FAILED` `MSG_STACD`를 사용하지 않음

## UOW-004 스토리 세부 배정

| Story | 포함된 acceptance theme |
|---|---|
| US-105 | dependency failure fail closed, safe error response |
| US-108 | health endpoint, deep health, structured logging, metrics |
| US-201 | change record, Jenkins, rollback, direct/in-place risk, incident response, COE |
| US-001 secondary | 민감 정보 없는 registration logging/metrics |
| US-003 secondary | chat push request tracing |
| US-005 secondary | FCM send result and invalid token metrics |
| US-106 secondary | global validation/error handling |

PBT 배정:

- 이 unit은 feature-level property 정의가 아니라 test execution integration을 소유한다.
- Build/Test는 UOW-001부터 UOW-003까지의 PBT suite와 example-based suite를 실행해야 한다.

## 요구사항 적용 범위

| 요구사항 영역 | 담당 Unit |
|---|---|
| FR-001 through FR-005 | UOW-001 |
| FR-006, FR-007, FR-008, FR-013, FR-014 | UOW-002 |
| FR-009, FR-010, FR-011, FR-012 | UOW-003 |
| NFR-001 | UOW-001, UOW-002, UOW-003, UOW-004 |
| NFR-002 | UOW-004 |
| NFR-003 | UOW-001, UOW-002, UOW-003, UOW-004 |
| NFR-004 | All units |
| NFR-005 | UOW-004 |
| API-001, API-002 | UOW-001 |
| API-003 | UOW-002, UOW-003 |
| DR-001 | UOW-001, UOW-002 |
| DR-002 | UOW-003 |
| DR-003 | UOW-003 |
| DR-004 | UOW-002 |
| SM-001 through SM-005 | UOW-001, UOW-002, UOW-003, UOW-004 |

## 스토리 적용 범위 검증

모든 user story는 하나 이상의 primary unit에 배정되었다.

| Check | 상태 |
|---|---|
| US-001 assigned | 완료 |
| US-002 assigned | 완료 |
| US-003 assigned | 완료 |
| US-004 assigned | 완료 |
| US-005 assigned | 완료 |
| US-006 assigned | 완료 |
| US-101 assigned | 완료 |
| US-102 assigned | 완료 |
| US-103 assigned | 완료 |
| US-104 assigned | 완료 |
| US-105 assigned | 완료 |
| US-106 assigned | 완료 |
| US-107 assigned | 완료 |
| US-108 assigned | 완료 |
| US-201 assigned | 완료 |

## 확장 규칙 준수

| 확장 규칙 | 상태 | 근거 |
|---|---|---|
| 보안 | Compliant | security story와 misuse scenario가 feature 및 observability unit에 배정되었다. |
| 속성 기반 테스트 | Compliant | 각 PBT 후보가 소유 unit에 배정되었다. |
| 복원력 | Compliant | health, dependency failure, deployment, rollback, incident story가 배정되었다. |

차단 항목: 없음.
