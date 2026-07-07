# 사용자 스토리

## 생성 기준

| 항목 | 적용 내용 |
|---|---|
| 분해 방식 | 기능 기반 + 페르소나 기반 + 보안 시나리오 기반 하이브리드 |
| 세분화 수준 | 핵심 기능은 넓은 스토리로 묶고, 보안/오류 시나리오는 별도 스토리로 분리 |
| Acceptance Criteria | Given/When/Then |
| Traceability | 각 스토리에 요구사항 ID 표시 |
| 언어 스타일 | 한국어 문장 중심, story ID와 필요한 기술 용어는 영어 병행 |
| PBT | 관련 스토리에 property-based testing 후보 표시 |

## Epic E-01. 장비토큰 등록과 로그인 컨텍스트

### US-001. 앱이 장비토큰과 로그인 컨텍스트를 등록한다

**Story**: 모바일 앱 연동 담당자로서, 앱 실행, 로그인, 권한 전환, MFA 완료, FCM token 갱신 시점에 FCM registration token과 nullable JWT를 푸시 서버에 등록하고 싶다. 그래야 푸시 서버가 장비토큰별 최신 로그인 컨텍스트로 메시지 미리보기 정책을 판단할 수 있다.

**Personas**: P-001 모바일 수신자, P-006 모바일 앱 연동 담당자

**Requirement References**: FR-001, FR-002, FR-003, FR-004, API-001, DR-001, NFR-001, NFR-003

**Acceptance Criteria**:

- Given 유효한 FCM registration token과 유효한 JWT가 전달된다, When 앱이 `POST /v2/register`를 호출한다, Then 푸시 서버는 token을 upsert하고 JWT claim 기반 로그인 컨텍스트를 저장한다.
- Given 같은 FCM registration token이 다시 전달된다, When 앱이 `v2/register`를 반복 호출한다, Then 푸시 서버는 기존 장비토큰 row를 갱신하고 이전 token 전달을 요구하지 않는다.
- Given JWT가 `null`이다, When 앱이 `v2/register`를 호출한다, Then 푸시 서버는 장비토큰을 일반 푸시 수신용으로 등록하고 로그인 컨텍스트를 저장하지 않는다.
- Given FCM registration token이 비어 있거나 `null`이다, When 앱이 `v2/register`를 호출한다, Then 푸시 서버는 요청을 거부한다.
- Given JWT에 `meid`, `cuid`, `csct`, `exp`, `nbf`, `iss`, `aud`가 포함된다, When 푸시 서버가 JWT를 검증한다, Then claim을 장비토큰 로그인 컨텍스트로 매핑한다.
- Given `mfa=true`가 포함된다, When 로그인 컨텍스트를 저장한다, Then 해당 장비토큰의 MFA 완료 상태를 true로 저장한다.
- Given `mfa` key가 없거나 true가 아니다, When 로그인 컨텍스트를 저장한다, Then 해당 장비토큰의 MFA 완료 상태를 false로 저장한다.
- PBT 후보: FCM token upsert는 같은 token 반복 등록 시 row identity를 유지하고 마지막 요청의 컨텍스트가 최종 상태가 되는 invariant를 만족해야 한다.
- PBT 후보: JWT claim 조합 generator로 valid/invalid `mfa`, `exp`, `nbf`, `iss`, `aud` 조합을 생성해 검증 결과 매핑을 확인한다.

**INVEST Check**: 독립적이며, 등록 API 동작으로 협상 가능하고, 메시지 미리보기 판단의 기반 가치를 제공하며, API와 저장소 테스트로 추정 및 검증 가능하다.

### US-002. 앱이 로그아웃 시 장비토큰을 미로그인 상태로 전환한다

**Story**: 모바일 앱 연동 담당자로서, 사용자가 로그아웃할 때 FCM registration token을 비활성화하지 않고 미로그인 사용자 상태로 업데이트하고 싶다. 그래야 로그아웃 상태 단말기가 공지, 마케팅, 앱 공통 알림은 계속 받을 수 있고, 사용자 권한 판단이 필요한 대화방 알림에서는 제외된다.

**Personas**: P-001 모바일 수신자, P-006 모바일 앱 연동 담당자

**Requirement References**: FR-005, FR-007, API-002, SM-003

**Acceptance Criteria**:

- Given 로그인된 단말기가 있다, When 앱이 JWT 없이 `POST /v2/register`를 호출한다, Then 푸시 서버는 해당 FCM registration token을 활성 상태로 유지하고 미로그인 사용자 상태로 갱신한다.
- Given 기존 로그인 컨텍스트가 있는 장비토큰이 로그아웃 상태로 갱신된다, When 푸시 서버가 요청을 처리한다, Then 사용자 ID, 거래처 ID, 권한 컨텍스트, 사업자 로그인 상태, MFA 상태, 로그인 만료 시간이 제거된다.
- Given 미로그인 상태 장비토큰이 있다, When 원내대화방 또는 문의채팅방 메시지 푸시 발송 대상이 조회된다, Then 해당 장비토큰은 사용자와 권한 판단이 필요한 대화방 알림 대상에서 제외된다.
- Given 미로그인 상태 장비토큰이 있다, When 공지, 마케팅, 앱 공통 알림 발송 정책이 적용된다, Then 해당 장비토큰은 일반 푸시 수신 후보로 남을 수 있다.
- Given 없는 FCM registration token으로 JWT 없는 `v2/register` 요청이 들어온다, When 푸시 서버가 요청을 처리한다, Then 새 장비토큰을 미로그인 사용자 상태로 등록한다.

**INVEST Check**: 로그아웃 상태 전환과 대화방 알림 제외 정책을 독립적으로 검증할 수 있다.

## Epic E-02. 대화방 푸시 발송 요청과 대상 선정

### US-003. 원내대화방 서비스가 대화방 메시지 푸시를 요청한다

**Story**: 원내대화방 서비스 호출자로서, 메시지 발생 시 발신자, 수신자 목록, 채팅방 권한 컨텍스트, 거래처 ID, 원문 및 대체 문구를 푸시 서버에 전달하고 싶다. 그래야 푸시 서버가 장비토큰별 정책에 맞게 안전한 payload를 생성할 수 있다.

**Personas**: P-002 메시지 발신자, P-003 원내대화방 서비스 호출자, P-001 모바일 수신자

**Requirement References**: FR-006, FR-007, API-003, DR-003, NFR-001

**Acceptance Criteria**:

- Given 원내대화방 서비스가 메시지 ID, 채팅방 ID, 채팅방 권한 컨텍스트, 거래처 ID, 발신자 ID, 수신자 ID 목록, 원문 title/body, 대체 title/body를 전달한다, When 푸시 서버가 발송 요청을 받는다, Then 요청 schema와 필수값을 검증한다.
- Given 발신자 ID가 수신자 목록에 포함되어 있다, When 푸시 서버가 발송 대상을 산정한다, Then 발신자는 발송 대상에서 제외된다.
- Given 수신자에게 여러 활성 장비토큰이 있다, When 푸시 서버가 대상 장비토큰을 조회한다, Then 조건을 만족하는 모든 장비토큰을 개별 판단 대상으로 포함한다.
- Given 장비토큰이 비활성, 미로그인, 로그인 컨텍스트 없음, 또는 알림 수신 미동의 상태이다, When 발송 대상이 산정된다, Then 해당 장비토큰은 사용자 대상 대화방 알림에서 제외된다.
- Given 수신자별 장비토큰이 서로 다른 권한 상태를 가진다, When 푸시 서버가 발송 요청을 처리한다, Then payload는 사용자 단위가 아니라 장비토큰 단위로 결정된다.

**INVEST Check**: 발송 API 계약과 대상 선정 로직을 하나의 사용자 가치 단위로 검증할 수 있다.

### US-004. 푸시 서버가 장비토큰별 메시지 미리보기를 허용한다

**Story**: 모바일 수신자로서, 현재 단말기에서 로그인 권한, 사업자 로그인, MFA, 거래처 조건이 모두 맞는 대화방 메시지는 알림에서 내용을 확인하고 싶다. 그래야 앱을 열기 전에 도착한 메시지를 빠르게 파악할 수 있다.

**Personas**: P-001 모바일 수신자, P-005 보안 검토자

**Requirement References**: FR-008, FR-009, FR-010, SM-001, SM-002, NFR-003

**Acceptance Criteria**:

- Given 장비토큰이 로그인 상태이고 사업자 로그인 상태이다, And MFA가 완료되어 있다, And 마지막 로그인 권한 컨텍스트가 채팅방 권한 컨텍스트와 일치한다, And 거래처 ID가 일치한다, When 푸시 서버가 payload를 생성한다, Then 원문 미리보기 title/body를 생성한다.
- Given 원문 본문이 20자를 초과한다, When 푸시 서버가 표시 본문을 생성한다, Then 화면 표시 문자 기준 최대 20자로 제한한다.
- Given data payload가 생성된다, When 미리보기가 허용된다, Then 상세 조회에 필요한 식별자와 허용된 표시 정보만 포함한다.
- PBT 후보: 다양한 한글, 영문, 숫자, 기호 문자열에 대해 표시 본문 길이가 항상 20자 이하가 되는 property를 검증한다.
- PBT 후보: 권한 컨텍스트와 거래처 ID가 일치하는 생성 입력에서 preview allowed 결과가 일관되게 true가 되는 invariant를 검증한다.

**INVEST Check**: 미리보기 허용 조건과 표시 데이터 생성 결과가 명확하고 테스트 가능하다.

### US-006. 문의채팅방에도 동일한 푸시 정책을 적용한다

**Story**: 문의채팅방 메시지를 처리하는 서비스 호출자로서, 원내대화방과 동일한 발송 및 미리보기 정책을 문의채팅방에도 적용하고 싶다. 그래야 개인권한이용자와 병원 사용자에게 일관된 보안 정책을 제공할 수 있다.

**Personas**: P-001 모바일 수신자, P-002 메시지 발신자, P-003 원내대화방 서비스 호출자

**Requirement References**: FR-013, FR-006, FR-008, FR-009

**Acceptance Criteria**:

- Given 문의채팅방 메시지 발송 요청에 권한 컨텍스트와 거래처 ID가 포함된다, When 푸시 서버가 요청을 처리한다, Then 원내대화방과 동일한 미리보기 판단 정책을 적용한다.
- Given 문의채팅방 수신자가 개인권한이용자 또는 병원 사용자이다, When payload가 생성된다, Then 사용자 유형과 무관하게 동일한 미리보기 정책을 적용한다.
- Given 문의채팅방 요청에 필요한 권한 또는 거래처 비교 정보가 누락된다, When 푸시 서버가 요청을 검증한다, Then 안전하게 요청을 거부하거나 미리보기 차단 처리한다.

**INVEST Check**: 원내대화방 정책 재사용 여부를 문의채팅방 컨텍스트에서 독립 검증할 수 있다.

## Epic E-03. 보안 및 negative scenario

### US-101. 권한 또는 거래처가 일치하지 않으면 미리보기를 차단한다

**Story**: 보안 검토자로서, 마지막 로그인 권한 컨텍스트 또는 거래처 ID가 대화방과 일치하지 않는 단말기에는 메시지 원문이 노출되지 않기를 원한다. 그래야 같은 계정의 다른 권한 메시지가 잘못 표시되지 않는다.

**Personas**: P-001 모바일 수신자, P-005 보안 검토자

**Requirement References**: FR-008, FR-009, SM-001, SM-004, NFR-001

**Acceptance Criteria**:

- Given 마지막 로그인 권한 컨텍스트가 채팅방 권한 컨텍스트와 다르다, When payload가 생성된다, Then notification title/body에는 대체 문구만 포함된다.
- Given 장비토큰의 `cuid`와 채팅방 거래처 ID가 다르다, When payload가 생성된다, Then 메시지 원문은 notification과 data payload 모두에 포함되지 않는다.
- Given 미리보기 차단 payload가 생성된다, When 보안 검토자가 payload를 검사한다, Then 메시지 원문, 발신자명, 병원명은 포함되지 않는다.
- PBT 후보: 모든 권한/거래처 불일치 조합에서 payload에 민감 정보가 포함되지 않는 property를 검증한다.

**INVEST Check**: 권한/거래처 불일치 차단이라는 보안 행동을 독립적으로 검증할 수 있다.

### US-102. MFA 또는 JWT 상태가 유효하지 않으면 미리보기를 차단한다

**Story**: 보안 검토자로서, MFA가 완료되지 않았거나 JWT가 만료된 단말기에는 메시지 원문이 표시되지 않기를 원한다. 그래야 인증 수준이 부족한 단말기에서 민감한 메시지가 노출되지 않는다.

**Personas**: P-001 모바일 수신자, P-005 보안 검토자

**Requirement References**: FR-003, FR-008, FR-009, SM-002, NFR-001, NFR-003

**Acceptance Criteria**:

- Given `mfa` key가 없거나 true가 아니다, When 푸시 서버가 미리보기 허용 여부를 판단한다, Then 미리보기는 차단된다.
- Given JWT `exp`가 만료되었다, When 푸시 서버가 발송 대상을 판단한다, Then 해당 장비토큰은 로그인 상태가 아닌 것으로 처리된다.
- Given JWT `nbf`가 아직 유효하지 않다, When `v2/register`가 호출된다, Then 로그인 컨텍스트 저장은 거부된다.
- Given JWT issuer 또는 audience가 허용값과 다르다, When JWT 검증이 수행된다, Then 로그인 컨텍스트 저장은 거부된다.
- PBT 후보: `mfa`, `exp`, `nbf`, `iss`, `aud` 조합 generator로 preview allowed가 true가 될 수 없는 invalid 조합을 검증한다.

**INVEST Check**: 인증 상태별 차단 정책이 명확하며 JWT validator와 policy decision 테스트로 검증 가능하다.

### US-103. JWT 없이 재등록하면 기존 로그인 컨텍스트를 제거한다

**Story**: 모바일 앱 연동 담당자로서, 로그아웃 후에도 앱이 FCM registration token을 등록할 수 있기를 원한다. 단, 이전 로그인 컨텍스트는 반드시 제거되어야 한다.

**Personas**: P-001 모바일 수신자, P-006 모바일 앱 연동 담당자

**Requirement References**: FR-002, FR-005, SM-003

**Acceptance Criteria**:

- Given 기존 로그인 컨텍스트가 있는 FCM registration token이 있다, When 앱이 JWT 없이 `v2/register`를 호출한다, Then 사용자 ID, 거래처 ID, 권한 컨텍스트, 사업자 로그인 상태, MFA 상태, 로그인 만료 시간이 제거된다.
- Given JWT 없이 등록된 장비토큰이 활성 상태이다, When 대화방 메시지 발송 대상이 조회된다, Then 해당 장비토큰은 발송 대상에서 제외된다.
- Given JWT 없이 등록된 장비토큰이 있다, When 후속 일반 푸시 기능이 추가된다, Then 해당 token은 일반 푸시 수신 기반으로 사용할 수 있다.
- PBT 후보: 임의의 기존 로그인 컨텍스트 상태에서 JWT null 등록 후 사용자/권한 관련 필드가 모두 비어 있는 invariant를 검증한다.

**INVEST Check**: 로그아웃 및 미로그인 등록 상태 전이를 독립적으로 검증할 수 있다.

### US-104. 미리보기 차단 payload에서 민감 정보를 제거한다

**Story**: 보안 검토자로서, 미리보기 차단 단말기의 notification과 data payload 어디에도 메시지 원문, 발신자명, 병원명이 포함되지 않기를 원한다. 그래야 앱 상태와 무관하게 민감 정보 노출을 방지할 수 있다.

**Personas**: P-001 모바일 수신자, P-005 보안 검토자

**Requirement References**: FR-009, SM-004, NFR-001, NFR-003

**Acceptance Criteria**:

- Given 미리보기 차단 조건이 하나라도 존재한다, When 푸시 서버가 notification payload를 생성한다, Then title/body는 대체 문구만 사용한다.
- Given 미리보기 차단 조건이 하나라도 존재한다, When 푸시 서버가 data payload를 생성한다, Then 메시지 원문, 발신자명, 병원명은 포함하지 않는다.
- Given data payload가 필요하다, When 미리보기가 차단된다, Then 채팅방 ID, 알림 타입 등 상세 조회에 필요한 최소 식별자만 포함한다.
- PBT 후보: 원문, 발신자명, 병원명에 임의 문자열을 생성하고 모든 차단 조건에서 payload에 해당 값이 나타나지 않는 property를 검증한다.

**INVEST Check**: payload sanitization은 독립적인 보안 기능이며 unit test와 PBT로 검증 가능하다.

### US-105. 의존성 장애 시 fail closed로 처리한다

**Story**: 보안 검토자로서, JWKS, DB, consent 조회, FCM sender 등 외부 의존성 장애가 메시지 원문 노출로 이어지지 않기를 원한다. 그래야 장애 상황에서도 보안 기본값이 유지된다.

**Personas**: P-005 보안 검토자, P-004 푸시 운영자

**Requirement References**: SM-005, NFR-001, NFR-002, NFR-005

**Acceptance Criteria**:

- Given JWKS 조회 또는 JWT 검증이 실패한다, When `v2/register`가 호출된다, Then 로그인 컨텍스트를 저장하지 않고 안전한 오류를 반환한다.
- Given DB에서 로그인 컨텍스트를 조회하지 못한다, When 대화방 푸시 발송 대상이 산정된다, Then 해당 장비토큰은 발송 대상에서 제외된다.
- Given 알림 수신 동의 조회가 실패한다, When 발송 대상이 산정된다, Then 해당 장비토큰은 발송하거나 원문을 노출하지 않는다.
- Given 외부 호출 timeout이 발생한다, When 오류 응답을 생성한다, Then stack trace, 내부 경로, DB 상세 정보는 노출하지 않는다.

**INVEST Check**: 의존성 장애별 fail closed 동작을 독립적으로 검증할 수 있다.

### US-106. 잘못된 API 입력을 거부한다

**Story**: 원내대화방 서비스 호출자와 보안 검토자로서, 필수 필드 누락, 잘못된 타입, 길이 초과, 형식 오류가 있는 요청이 처리되지 않기를 원한다. 그래야 잘못된 요청이 저장소나 payload 생성 단계로 전달되지 않는다.

**Personas**: P-003 원내대화방 서비스 호출자, P-005 보안 검토자

**Requirement References**: API-001, API-002, API-003, NFR-001

**Acceptance Criteria**:

- Given FCM registration token이 누락되었다, When `v2/register`가 호출된다, Then 요청은 검증 오류로 거부된다.
- Given `POST /v2/push/chat-message` 요청에서 메시지 ID, 수신자 목록, 채팅방 권한 컨텍스트, 거래처 ID, 원문 또는 대체 문구가 누락된다, When 요청이 검증된다, Then 요청은 처리되지 않는다.
- Given 문자열 필드가 허용 길이를 초과한다, When API 요청이 들어온다, Then validation layer에서 거부된다.
- Given SQL 또는 script injection 형태의 입력이 들어온다, When 저장소 접근이 필요하다, Then parameterized query와 입력 검증을 통해 실행되지 않는다.

**INVEST Check**: API validation은 명확한 입력/출력 조건을 가진 독립 검증 대상이다.

### US-107. 알림 클릭 후 상세 조회는 서비스 서버가 재검증한다

**Story**: 보안 검토자와 모바일 앱 연동 담당자로서, 사용자가 알림을 눌러 상세 화면에 진입할 때 대화방 서비스가 권한과 인증 상태를 다시 검증하기를 원한다. 그래야 푸시 payload의 식별자가 권한 우회 수단이 되지 않는다.

**Personas**: P-001 모바일 수신자, P-003 원내대화방 서비스 호출자, P-005 보안 검토자, P-006 모바일 앱 연동 담당자

**Requirement References**: FR-014, SM-004, NFR-001

**Acceptance Criteria**:

- Given 사용자가 알림을 클릭한다, When 앱이 상세 조회를 요청한다, Then 대화방 서비스는 현재 사용자 권한과 인증 상태를 다시 검증한다.
- Given 푸시 data payload에 채팅방 ID가 포함된다, When 상세 조회가 수행된다, Then 해당 ID는 권한 증명이 아니라 조회 식별자로만 사용된다.
- Given 사용자가 알림 발생 권한으로 전환하지 않았다, When 상세 조회를 시도한다, Then 서비스 서버는 메시지 상세 노출을 거부한다.

**INVEST Check**: 푸시 서버와 대화방 서비스 사이의 보안 계약을 검수 가능한 스토리로 분리했다.

## Epic E-04. 전송 이력, FCM 결과, 운영 관측성

### US-005. 푸시 서버가 전송 결과와 유효하지 않은 token을 관리한다

**Story**: 푸시 운영자로서, FCM 발송 결과와 전송 이력을 장비토큰별로 확인하고 싶다. 그래야 실패 원인을 추적하고 더 이상 유효하지 않은 FCM registration token을 비활성화할 수 있다.

**Personas**: P-002 메시지 발신자, P-004 푸시 운영자

**Requirement References**: FR-011, FR-012, DR-002, NFR-005

**Acceptance Criteria**:

- Given 푸시 서버가 FCM sender interface를 호출한다, When 발송 결과를 받는다, Then 메시지 ID, 장비토큰 ID, 플랫폼 코드, FCM 발신자 메시지 ID, 결과 코드, 결과 내용, 이력 변경 구분 코드, 변경 일시를 저장한다.
- Given FCM sender가 영구 실패를 반환한다, When 푸시 서버가 결과를 처리한다, Then 해당 장비토큰을 비활성화한다.
- Given FCM sender가 일시 실패를 반환한다, When 푸시 서버가 결과를 처리한다, Then 이력을 저장하고 후속 retry 정책은 설계 단계에서 결정할 수 있도록 결과를 보존한다.
- Given 운영자가 장애를 조사한다, When 전송 이력을 조회한다, Then 민감 정보 없이 메시지 ID와 장비토큰 단위 결과를 확인할 수 있다.

**INVEST Check**: 전송 결과 저장과 token 비활성화는 운영 가치가 명확하고 독립 검증 가능하다.

### US-108. 푸시 서버가 health check와 운영 지표를 제공한다

**Story**: 푸시 운영자로서, 푸시 서버의 health, latency, error rate, throughput, FCM send result, invalid token count를 확인하고 싶다. 그래야 장애나 품질 저하를 빠르게 감지할 수 있다.

**Personas**: P-004 푸시 운영자

**Requirement References**: NFR-002, NFR-005, SECURITY-03, SECURITY-14, RESILIENCY-05, RESILIENCY-06

**Acceptance Criteria**:

- Given 운영자가 health endpoint를 호출한다, When 푸시 서버와 주요 dependency가 정상이다, Then health status는 정상으로 응답한다.
- Given DB 또는 JWKS 같은 주요 dependency에 문제가 있다, When deep health check가 수행된다, Then dependency 이상이 관측 가능해야 한다.
- Given 발송 요청이 처리된다, When structured log가 기록된다, Then timestamp, correlation/request ID, log level, message가 포함되고 JWT, FCM token, 메시지 원문은 포함되지 않는다.
- Given 운영 지표가 수집된다, When dashboard 또는 metric backend에서 조회한다, Then latency, error rate, throughput, FCM send result, invalid token count를 확인할 수 있다.

**INVEST Check**: 운영 관측성은 기능 구현과 독립적으로 검수 가능한 운영 가치 단위다.

### US-201. 운영 변경과 incident response를 경량 프로세스로 관리한다

**Story**: 푸시 운영자로서, Jenkins 기반 배포, 이전 artifact rollback, direct/in-place 배포 위험 수용, 경량 incident response를 문서화하고 싶다. 그래야 Medium criticality workload에 맞는 운영 기준을 갖출 수 있다.

**Personas**: P-004 푸시 운영자

**Requirement References**: NFR-002, RESILIENCY-03, RESILIENCY-04, RESILIENCY-15

**Acceptance Criteria**:

- Given 운영 변경이 필요하다, When 배포 계획을 작성한다, Then change record, 승인, rollback note가 포함된다.
- Given Jenkins 배포가 실패한다, When rollback이 필요하다, Then 이전 IaC 또는 artifact version 재배포 절차를 따른다.
- Given direct/in-place 배포를 사용한다, When 운영 문서를 검토한다, Then blast radius 위험 수용 사항이 명시되어 있다.
- Given 운영 incident가 발생한다, When 대응이 끝난다, Then 경량 incident response 및 Correction of Errors 기록이 남는다.

**INVEST Check**: 운영 프로세스 기준은 후속 Build and Test 및 Operations placeholder에 전달 가능한 검수 단위다.

## INVEST 검토 요약

| 기준 | 검토 결과 |
|---|---|
| Independent | 핵심 기능 스토리와 보안/오류 스토리를 분리해 독립 검증 가능하도록 구성했다. |
| Negotiable | API 세부 필드명, retry 정책, 저장소 컬럼 위치 등은 후속 설계에서 조정 가능하다. |
| Valuable | 각 스토리는 모바일 사용자, 서비스 호출자, 운영자, 보안 검토자 중 하나 이상의 명확한 가치를 가진다. |
| Estimable | 각 스토리는 API, 정책 엔진, payload 생성, 이력 저장, 운영 관측성 등 구현 경계가 있다. |
| Small | 사용자 선택에 따라 핵심 기능은 넓게 묶었지만, 보안/오류 시나리오는 별도 테스트 단위로 분리했다. |
| Testable | 모든 스토리에 Given/When/Then acceptance criteria를 포함했다. |

## Extension Compliance Summary

### Security

| 항목 | 상태 | 근거 |
|---|---|---|
| 입력 검증 | Compliant | US-106에 API validation story 포함 |
| JWT 검증 및 fail closed | Compliant | US-001, US-102, US-105에 반영 |
| 민감 정보 payload 제거 | Compliant | US-101, US-104에 반영 |
| 상세 조회 재검증 | Compliant | US-107에 반영 |
| 구조화 로그와 민감 정보 로그 금지 | Compliant | US-108에 반영 |

Blocking security findings: None.

### Property-Based Testing

| 항목 | 상태 | 근거 |
|---|---|---|
| Token upsert invariant | Compliant | US-001, US-103에 PBT 후보 포함 |
| Payload sanitization invariant | Compliant | US-101, US-104에 PBT 후보 포함 |
| JWT claim combination | Compliant | US-001, US-102에 PBT 후보 포함 |
| Message length limit | Compliant | US-004에 PBT 후보 포함 |

Blocking PBT findings: None.

### Resiliency

| 항목 | 상태 | 근거 |
|---|---|---|
| Workload criticality and deployment risk | Compliant | US-201에 Medium criticality와 direct/in-place 위험 수용 반영 |
| Health checks and metrics | Compliant | US-108에 반영 |
| Dependency timeout and fail closed | Compliant | US-105에 반영 |
| Incident response and COE | Compliant | US-201에 반영 |

Blocking resiliency findings: None.
