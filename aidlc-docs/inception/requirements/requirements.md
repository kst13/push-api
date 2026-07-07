# Push Application Requirements

## 1. Intent Analysis

### 1.1 Source Request

사용자는 `push-notification-requirements.md`의 요구사항에 맞게 AI-DLC를 사용하여 push application을 만들고자 한다.

추가 입력으로 `schema.sql`이 제공되었으며, 이 파일은 기존에 push 서버 구축을 위해 준비한 MariaDB 테이블 정의로 반영한다.

### 1.2 Request Classification

| 항목 | 판단 |
|---|---|
| Request Type | New Project |
| Workspace Type | Greenfield |
| Scope Estimate | Multiple components within one push API server |
| Complexity Estimate | Complex |
| Requirements Depth | Comprehensive |
| Primary Domain | 원내대화방 및 문의채팅방 푸시 알림 |
| Risk Profile | Security-sensitive messaging and device-token authorization |

### 1.3 Confirmed Implementation Scope

이번 AI-DLC 범위는 푸시 API 서버 구현이다.

포함 범위:

- `v2/register` API
- 로그아웃 시 장비토큰 미로그인 상태 전환
- 원내대화방 및 문의채팅방 사용자 대상 푸시 발송 API
- 장비토큰별 로그인 컨텍스트 저장 및 갱신
- 장비토큰별 메시지 미리보기 허용 여부 판단
- 장비토큰별 FCM payload 생성
- 푸시 전송 이력 저장
- 미로그인 FCM registration token 등록

제외 범위:

- 원내대화방 서비스 구현
- 모바일 앱 구현
- 미로그인 장비토큰 대상 공지, 마케팅, 앱 공통 알림 발송 API
- 실제 Firebase 연동 구현
- `push-notification-review-checklist.md` 기반 추가 분석

## 2. Confirmed Technical Decisions

| Decision Area | Confirmed Decision |
|---|---|
| Application Stack | Java + Spring Boot + Gradle |
| Database | MySQL 또는 MariaDB |
| Existing Schema Source | `schema.sql` |
| Existing Tables | 기존 `TB_EQUP_TOKEN`, `TB_PUSH_NTF_MSG`, `TB_PUSH_NTF_MSG_HIS` 전제, 필요한 컬럼 또는 연계 테이블은 후속 설계에서 결정 |
| JWT Verification | 설정 가능한 JWKS URL을 통해 공개키 조회 및 캐시 |
| `v2/register` API Auth | 별도 API 인증 없음. 요청에 포함된 JWT를 검증하여 로그인 컨텍스트 저장 |
| FCM Registration Token Input | 일반 request parameter 또는 form parameter로 받음 |
| JWT Input | 로그인 컨텍스트 구성용 nullable JWT로 받음 |
| FCM Sending | 발송 인터페이스와 mock 구현 우선, 실제 Firebase 연동은 후속 단계 |
| Chat Message Delivery to Push Server | 원내대화방 서비스가 푸시 서버 HTTP API 호출 |
| Push Request Recipient Data | 수신자 사용자 ID 목록, 채팅방 권한 컨텍스트, 거래처 ID, 원문 메시지, 대체 메시지 전달 |
| Notification Consent | 푸시 서버가 저장소에서 사용자 또는 장비토큰별 수신 동의 상태 조회 |
| Hidden Preview Payload | 민감 정보 제거, 채팅방 ID와 알림 타입 등 상세 조회에 필요한 최소 식별자 허용 |
| Push History | 요구사항 기본 항목 저장 |
| Target Platforms | `PLTF_CD` 코드값 `Android`, `IOS`를 지원하는 서버 구현 |
| Body Length Limit | 화면 표시 문자 기준으로 한글, 영문, 숫자, 기호를 모두 동일하게 1자로 계산해 최대 20자 |

## 3. Domain Terms

| Term | Meaning |
|---|---|
| 원내대화방 | 특정 병원에 소속되어 있는 사용자가 권한별로 참여하는 채팅방 |
| 문의채팅방 | 개인권한이용자가 병원에 문의할 때 사용하는 채팅방 |
| 발신자 | 대화방에 메시지를 작성한 사용자 |
| 수신자 | 대화방 참여자 중 푸시 알림 대상이 되는 사용자 |
| 장비토큰 | FCM registration token. 이번 범위에서 별도 단말기 ID 대신 사용 |
| 로그인 컨텍스트 | 장비토큰에 마지막으로 등록된 JWT claim 기반 상태 |
| 마지막 로그인 권한 컨텍스트 | 마지막 등록 JWT의 `meid`, `cuid`, `csct` 조합 |
| 채팅방 권한 컨텍스트 | 알림이 발생한 대화방이 속한 권한 및 거래처 컨텍스트 |
| 메시지 미리보기 | 푸시 title/body 또는 data payload를 통해 실제 메시지 내용을 노출하는 것 |
| 메시지 미표시 | 푸시 알림은 보내되 실제 메시지, 발신자명, 병원명 등 민감 정보를 노출하지 않는 것 |

## 4. Functional Requirements

### FR-001. Device Token Registration

`v2/register` API는 FCM registration token을 필수값으로 받아 장비토큰을 등록 또는 갱신해야 한다.

Acceptance criteria:

- 같은 FCM registration token이 다시 등록되면 기존 `TB_EQUP_TOKEN` row를 갱신한다.
- 새로운 FCM registration token이면 새 장비토큰 row를 생성한다.
- `TB_EQUP_TOKEN.TOKEN_CN`은 FCM registration token의 unique 기준으로 사용한다.
- FCM registration token은 `null` 또는 blank일 수 없다.
- 앱은 FCM token 변경 여부를 직접 비교하지 않고 현재 조회된 token으로 반복 등록할 수 있다.
- `previousFcmToken` 전달은 필수 요구사항이 아니다.

### FR-002. Nullable JWT Registration

`v2/register` API는 JWT를 nullable 값으로 받아야 한다.

Acceptance criteria:

- JWT가 있는 요청은 JWT를 검증한 뒤 claim 기반 로그인 컨텍스트를 저장한다.
- JWT가 `null`인 요청은 로그인 컨텍스트 없이 장비토큰만 등록한다.
- JWT가 `null`인 요청이 기존 로그인 컨텍스트가 있는 FCM registration token으로 들어오면 기존 사용자 ID, 거래처 ID, 권한 컨텍스트, 사업자 로그인 상태, MFA 상태, 로그인 만료 시간을 제거한다.
- 미로그인 장비토큰은 원내대화방 및 문의채팅방 사용자 대상 발송에서는 제외한다.
- 미로그인 장비토큰은 후속 일반 푸시 기능의 기반 등록 상태로만 유지한다.

### FR-003. JWT Claim Processing

푸시 서버는 JWT claim을 다음 의미로 사용해야 한다.

| Claim | Required Meaning |
|---|---|
| `meid` | 푸시 대상 사용자 ID |
| `cuid` | 원내대화방 또는 문의채팅방 거래처 ID 비교 |
| `csct` | 사업자 로그인 상태 및 마지막 로그인 권한 컨텍스트 |
| `mfa` | 2차 인증 완료 여부 |
| `exp` | 로그인 및 MFA 만료 기준 |
| `nbf` | JWT 유효 시작 시간 |
| `iat` | JWT 발급 시간 |
| `jti` | 필요 시 추적 또는 중복 확인 |
| `iss` | `osstem-auth-service` |
| `aud` | `oss-mem-web` |

Acceptance criteria:

- `iss=osstem-auth-service`를 검증한다.
- `aud=oss-mem-web`을 허용하고 검증한다.
- `exp`, `nbf`를 검증한다.
- `mfa` key가 있고 값이 `true`인 경우에만 MFA 완료로 판단한다.
- `mfa` key가 없거나 값이 `true`가 아니면 MFA 미완료로 판단한다.

### FR-004. Login Context Storage

푸시 서버는 장비토큰 단위 로그인 컨텍스트를 저장해야 한다.

Required stored data:

- 장비토큰 ID (`TB_EQUP_TOKEN.EQUP_TOKEN_ID`)
- FCM registration token (`TB_EQUP_TOKEN.TOKEN_CN`)
- 사용자 ID (`meid`, `TB_EQUP_TOKEN.USER_ID`)
- 플랫폼 코드 (`TB_EQUP_TOKEN.PLTF_CD`, `Android` 또는 `IOS`)
- 앱 버전 (`TB_EQUP_TOKEN.APP_VER`)
- 언어 코드 (`TB_EQUP_TOKEN.LANG_CD`)
- 장비토큰 활성 여부 (`TB_EQUP_TOKEN.EQUP_ENBL_YN`)
- 거래처 ID (`cuid`)
- 마지막 로그인 권한 컨텍스트 (`meid`, `cuid`, `csct`)
- 사업자 로그인 상태 (`csct`)
- 2차 인증 상태 (`mfa`)
- 로그인 만료 시간 (`exp`)
- JWT issuer, audience, JWT ID
- 등록/수정 처리자 및 처리일시

Acceptance criteria:

- 로그인 상태, 사업자 로그인 상태, 권한, MFA 완료 여부가 변경되면 앱의 재등록 요청으로 컨텍스트가 갱신된다.
- 권한 선택 또는 권한 전환마다 새로 등록된 JWT claim이 장비토큰의 마지막 로그인 권한 컨텍스트가 된다.
- 다른 단말기에서 완료한 MFA 상태는 현재 장비토큰에 공유하지 않는다.
- `schema.sql`에 없는 로그인 컨텍스트 상세 컬럼은 `TB_EQUP_TOKEN` 확장 또는 별도 context table 중 하나로 후속 설계에서 결정한다.

### FR-005. Logout Anonymous State Transition

로그아웃 시 FCM registration token에 해당하는 장비토큰은 비활성화하지 않고 미로그인 사용자 상태로 업데이트해야 한다.

Acceptance criteria:

- 로그아웃 상태 전환은 FCM registration token을 활성 상태로 유지한다.
- 로그아웃 상태 전환 시 기존 사용자 ID, 거래처 ID, 권한 컨텍스트, 사업자 로그인 상태, MFA 상태, 로그인 만료 시간을 제거한다.
- `TB_EQUP_TOKEN`을 직접 확장해 저장하는 설계에서는 미로그인 상태를 `USER_ID = NULL` 및 `EQUP_ENBL_YN = 'Y'`로 표현하는 방안을 우선 검토한다.
- 로그아웃 후 장비토큰은 미로그인 사용자에게도 발송 가능한 공지, 마케팅, 앱 공통 알림의 수신 기반으로 남는다.
- 미로그인 상태 장비토큰은 로그인 컨텍스트가 없으므로 원내대화방 및 문의채팅방처럼 사용자와 권한 판단이 필요한 알림 발송 대상에는 포함하지 않는다.
- 앱은 로그아웃 시 JWT 없이 `v2/register`를 호출하여 장비토큰을 미로그인 상태로 갱신할 수 있다.

### FR-006. Chat Push Request API

푸시 서버는 원내대화방 서비스가 HTTP로 호출하는 사용자 대상 푸시 발송 API를 제공해야 한다.

Request data must include:

- 알림 타입
- 메시지 ID
- 채팅방 ID
- 채팅방 제목
- 채팅방 권한 컨텍스트
- 채팅방 거래처 ID
- 발신자 사용자 ID
- 수신자 사용자 ID 목록
- 원문 title/body 또는 원문 표시 데이터
- 대체 title/body 또는 미표시 표시 데이터
- 상세 조회에 필요한 최소 식별자

Acceptance criteria:

- 호출자가 장비토큰 목록을 직접 계산하지 않는다.
- 푸시 서버가 수신자 사용자 ID 기준으로 활성 장비토큰을 조회한다.
- 푸시 서버가 알림 수신 동의 조건을 확인한다.
- 푸시 서버가 장비토큰별로 최종 payload를 다르게 생성할 수 있다.

### FR-007. Push Target Selection

원내대화방 또는 문의채팅방 메시지 발생 시 실제 발송 대상은 다음 조건을 모두 만족해야 한다.

- 해당 대화방 참여자이다.
- 메시지 발신자 본인이 아니다.
- 수신자가 해당 장비토큰에서 로그인 상태이다.
- 장비토큰이 활성 상태이다.
- 앱 알림 수신 동의 조건을 만족한다.
- 장비토큰 로그인 컨텍스트가 존재하고 만료되지 않았다.

Acceptance criteria:

- 로그인 컨텍스트가 없거나 조회 실패한 장비토큰은 원내대화방 및 문의채팅방 발송 대상에서 제외한다.
- 한 사용자가 여러 단말기에 로그인한 경우 조건을 만족하는 모든 장비토큰에 발송한다.
- 같은 사용자의 단말기별 권한 상태가 서로 달라도 장비토큰별로 독립 판단한다.

### FR-008. Preview Allow Decision

메시지 미리보기는 장비토큰별로 다음 조건을 모두 만족할 때만 허용한다.

- 해당 단말기에서 로그인 상태이다.
- 해당 단말기에서 사업자 로그인 상태이다.
- 해당 단말기에서 MFA를 완료했다.
- 마지막 로그인 권한 컨텍스트와 채팅방 권한 컨텍스트가 일치한다.
- 대화방 거래처 ID와 사용자 거래처 ID가 일치한다.

Acceptance criteria:

- 위 조건 중 하나라도 만족하지 않으면 푸시는 발송할 수 있으나 메시지 내용은 미표시한다.
- 마지막 로그인 권한 정보가 없거나 만료된 경우 메시지 내용은 미표시한다.
- MFA가 만료되었거나 완료되지 않은 경우 메시지 내용은 미표시한다.
- 로그인 상태, 사업자 로그인 상태, MFA 상태의 만료 기준은 JWT `exp`를 따른다.

### FR-009. Payload Generation

푸시 서버는 장비토큰별 판단 결과에 따라 원문 또는 대체 표시 데이터를 선택해야 한다.

Acceptance criteria:

- FCM 전송 방식은 `notification + data` 구조를 유지한다.
- 미리보기 허용 장비토큰에는 원문 title/body와 허용된 data payload를 생성한다.
- 미리보기 차단 장비토큰에는 대체 title/body를 생성한다.
- 미리보기 차단 장비토큰의 data payload에는 메시지 원문, 발신자명, 병원명 등 민감 정보를 포함하지 않는다.
- 미리보기 차단 data payload에는 채팅방 ID, 알림 타입 등 상세 조회에 필요한 최소 식별자만 포함할 수 있다.
- 앱 단독 표시 제어와 data-only 전송 방식은 1차 보안 방식으로 채택하지 않는다.

### FR-010. Message Length Limit

푸시 본문에 표시할 메시지 내용은 최대 20자로 제한해야 한다.

Acceptance criteria:

- 한글, 영문, 숫자, 기호를 화면 표시 문자 기준으로 동일하게 1자로 계산한다.
- 20자를 초과하는 경우 푸시 서버가 표시 본문을 최대 20자로 제한한다.
- 원문과 대체 문구 모두 최종 payload 생성 전에 제한을 적용한다.

### FR-011. Push Send History

푸시 서버는 `TB_PUSH_NTF_MSG_HIS` 기준으로 장비토큰별 전송 이력을 저장해야 한다.

`schema.sql`은 메시지 원장 또는 예약 발송 용도의 `TB_PUSH_NTF_MSG`와 장비토큰별 이력 용도의 `TB_PUSH_NTF_MSG_HIS`를 함께 제공한다. 대화방 즉시 발송에서 `TB_PUSH_NTF_MSG` row를 생성할지, upstream 메시지 ID만 이력에 저장할지는 Application Design에서 확정한다.

Required history fields:

- 메시지 ID (`TB_PUSH_NTF_MSG_HIS.MSG_ID`)
- 장비토큰 ID (`TB_PUSH_NTF_MSG_HIS.EQUP_TOKEN_ID`)
- 플랫폼 코드 (`TB_PUSH_NTF_MSG_HIS.PLTF_CD`)
- FCM 발신자 메시지 ID (`TB_PUSH_NTF_MSG_HIS.SNDR_MSG_ID`)
- 전송 결과 코드 (`TB_PUSH_NTF_MSG_HIS.TRSM_RSLT_CD`, `SUCCESS`, `RETRY`, `FAILED`)
- 전송 결과 내용 (`TB_PUSH_NTF_MSG_HIS.TRSM_RSLT_CN`)
- 이력 변경 구분 코드 (`TB_PUSH_NTF_MSG_HIS.HST_CHG_DVCD`)
- 변경 일시 (`TB_PUSH_NTF_MSG_HIS.CHG_DTM`)
- 등록/수정 처리자 및 처리일시

Acceptance criteria:

- 메시지 미리보기 허용 또는 차단 판단 결과를 별도 이력으로 저장하는 것은 필수 요구사항이 아니다.
- 구현 과정에서 운영 대응에 필요한 항목이 확인되면 후속 설계에서 컬럼 추가를 검토한다.

### FR-012. Invalid FCM Token Handling

FCM 전송 실패 응답으로 기존 FCM registration token이 유효하지 않음이 확인되면 해당 장비토큰을 비활성화해야 한다.

Acceptance criteria:

- FCM 발송 결과 인터페이스는 성공, 일시 실패, 영구 실패를 구분할 수 있어야 한다.
- 성공은 `TRSM_RSLT_CD = SUCCESS`, 일시 실패는 `TRSM_RSLT_CD = RETRY`, 영구 실패는 `TRSM_RSLT_CD = FAILED`로 저장한다.
- 영구 실패로 판단된 장비토큰은 비활성화한다.
- 전송 실패 결과는 푸시 전송 이력에 저장한다.

### FR-013. Inquiry Chat Policy

문의채팅방에도 원내대화방과 동일한 푸시 알림 및 메시지 미리보기 정책을 적용해야 한다.

Acceptance criteria:

- 문의채팅방에서 권한 또는 거래처 비교가 필요한 경우 호출 서비스가 채팅방 권한 컨텍스트와 거래처 ID를 전달한다.
- 개인권한이용자와 병원 사용자에게 동일한 메시지 미리보기 정책을 적용한다.

### FR-014. Detailed View Revalidation Contract

알림 클릭 후 상세 조회 시에는 서버에서 권한과 인증 상태를 다시 검증해야 한다.

Acceptance criteria:

- 푸시 서버는 payload에 권한 없는 메시지 내용을 포함하지 않는다.
- 상세 조회 권한 검증은 원내대화방 또는 문의채팅방 서비스의 책임으로 계약에 명시한다.
- 푸시 data payload의 식별자는 상세 조회 재검증을 우회할 수 있는 권한 증명으로 사용하지 않는다.

## 5. Non-Functional Requirements

### NFR-001. Security

보안 baseline 확장 규칙은 full mode로 적용한다.

Requirements:

- 모든 API 입력은 type, length, format을 검증해야 한다.
- JWT는 signature, issuer, audience, expiration, not-before를 서버에서 검증해야 한다.
- 권한 판단 실패, 컨텍스트 조회 실패, JWT 검증 실패는 fail closed로 처리해야 한다.
- 메시지 원문, JWT, FCM registration token, 사용자 식별자 등 민감 정보는 로그에 남기지 않아야 한다.
- 미리보기 차단 payload에는 메시지 원문, 발신자명, 병원명 등 민감 정보를 포함하지 않아야 한다.
- 운영 환경에서는 TLS를 전제로 해야 한다.
- DB 연결은 TLS를 사용하고 저장소 암호화를 적용해야 한다.
- 오류 응답은 내부 경로, stack trace, DB 세부 정보를 노출하지 않아야 한다.
- 공개 API에는 rate limiting 또는 throttling이 필요하다.
- CORS는 명시 허용 origin만 사용해야 하며 인증성 endpoint에서 wildcard를 사용하지 않아야 한다.

### NFR-002. Resiliency

복원력 baseline 확장 규칙은 full mode로 적용한다.

Confirmed targets:

| Area | Decision |
|---|---|
| Workload Criticality | Medium |
| DR Strategy | Cross-region DR 없음. 단일 리전 multi-zone 배포 허용 |
| Regional Topology | Single-region, multi-zone |
| Change Management | 공식 프로세스 없음. AI-DLC가 경량 change record, 승인, rollback note 기반 프로세스 제안 |
| CI/CD Tool | Jenkins |
| Rollback Mechanism | 이전 IaC 또는 artifact version 재배포 |
| Deployment Style | Direct / in-place 유지. 위험은 명시적으로 수용 |
| Incident Response | 공식 프로세스 없음. AI-DLC가 경량 incident response 및 COE 프로세스 제안 |

Requirements:

- 푸시 API 서버는 health check endpoint를 제공해야 한다.
- DB, JWKS, FCM sender 등 외부 의존성 호출에는 timeout이 있어야 한다.
- 외부 의존성 장애가 권한 없는 메시지 노출로 이어져서는 안 된다.
- 운영 지표는 latency, error rate, throughput, FCM send result, invalid token count를 포함해야 한다.
- structured logging과 correlation/request ID를 적용해야 한다.
- multi-zone 배포와 DB multi-zone 구성을 후속 인프라 설계에서 반영해야 한다.
- direct/in-place 배포의 blast radius는 설계 문서와 build/test 지침에 위험 수용 사항으로 기록해야 한다.

### NFR-003. Testability and Property-Based Testing

PBT 확장 규칙은 full mode로 적용한다.

Requirements:

- 장비토큰 등록 및 로그인 컨텍스트 갱신 로직은 예제 기반 테스트와 property-based test를 함께 가져야 한다.
- payload 민감 정보 제거 로직은 모든 인증 실패 조합에서 원문, 발신자명, 병원명을 포함하지 않는 불변성을 검증해야 한다.
- 메시지 20자 제한 로직은 다양한 한글, 영문, 숫자, 기호 입력에 대해 길이 제한 불변성을 검증해야 한다.
- JWT claim parsing 및 validation 결과 매핑은 valid/invalid claim 조합에 대한 property-based generator를 사용해야 한다.
- Java 프로젝트의 PBT framework는 후속 NFR Requirements 단계에서 선택한다.

### NFR-004. Maintainability

Requirements:

- JWT 검증, 로그인 컨텍스트 저장, 미리보기 판단, payload 생성, FCM 발송, 이력 저장은 분리된 컴포넌트로 설계해야 한다.
- FCM 실제 연동은 인터페이스 뒤에 숨기고 mock sender를 기본 구현으로 제공해야 한다.
- 기존 테이블 확장은 migration 파일 또는 명확한 DDL 문서로 관리해야 한다.
- 원내대화방과 문의채팅방은 동일 정책 엔진을 재사용해야 한다.

### NFR-005. Observability

Requirements:

- 모든 발송 요청은 correlation/request ID로 추적 가능해야 한다.
- 장비토큰별 발송 성공, 실패, 제외 사유는 운영 진단에 충분한 수준으로 관찰 가능해야 한다.
- 민감 정보 없이 집계 가능한 metric을 제공해야 한다.
- 보안 관련 거부 이벤트는 민감 정보를 제외하고 구조화 로그로 남겨야 한다.

## 6. Data Requirements

### DR-001. `TB_EQUP_TOKEN`

`schema.sql`의 `TB_EQUP_TOKEN`은 FCM registration token과 장비토큰 활성 여부를 관리하는 기준 테이블로 사용한다.

Existing schema fields:

- `EQUP_TOKEN_ID`
- `USER_ID`
- `PLTF_CD`
- `TOKEN_CN`
- `APP_VER`
- `LANG_CD`
- `EQUP_ENBL_YN`
- `PROC_PRGM_ID`
- `RGST_PROCR_ID`
- `RGST_PROC_DTM`
- `UPDT_PROCR_ID`
- `UPDT_PROC_DTM`

Required additional data, either in the same table or associated context table:

- 거래처 ID
- 사업자 로그인 상태
- MFA 완료 여부
- 로그인 만료 시간
- JWT issuer
- JWT audience
- JWT ID
- 마지막 로그인 권한 컨텍스트
- notification consent reference or status

Constraints and indexes:

- `TOKEN_CN`은 unique key이다.
- `USER_ID`, `EQUP_ENBL_YN`, `PLTF_CD` 인덱스를 대상 조회에 활용한다.

Code domains:

- `PLTF_CD`: `Android`, `IOS`

### DR-002. `TB_PUSH_NTF_MSG`

`schema.sql`의 `TB_PUSH_NTF_MSG`는 푸시 알림 메시지 원장 또는 예약 발송 후보 테이블로 반영한다.

Existing schema fields:

- `PUSH_NTF_MSG_ID`
- `MSG_TTL`
- `MSG_BDY_CN`
- `MSG_WHL_CN`
- `TRGT_TYCD`
- `TRGT_VAL`
- `RSVT_DTM`
- `MSG_STACD`
- `PROC_PRGM_ID`
- `RGST_PROCR_ID`
- `RGST_PROC_DTM`
- `UPDT_PROCR_ID`
- `UPDT_PROC_DTM`

Design decision needed:

- 대화방 즉시 푸시 발송 API가 이 테이블에 메시지 row를 생성할지, 예약/관리자 발송 등 후속 기능용으로만 남길지 Application Design에서 결정한다.

Code domains:

- `TRGT_TYCD`: `ALL`, `TOKEN`, `USER`, `TOPIC`
- 대화방 푸시 API의 수신자 사용자 ID 목록은 메시지 원장에는 `TRGT_TYCD = USER`로 매핑한다.

### DR-003. `TB_PUSH_NTF_MSG_HIS`

`schema.sql`의 `TB_PUSH_NTF_MSG_HIS`는 장비토큰별 전송 이력 기준 테이블로 사용한다.

Required fields are defined in FR-011.

Constraints and indexes:

- `MSG_ID`, `PLTF_CD`, `EQUP_TOKEN_ID` 인덱스를 이력 조회와 운영 진단에 활용한다.

Code domains:

- `TRSM_RSLT_CD`: `SUCCESS`, `RETRY`, `FAILED`
- `SUCCESS`: FCM 발송 성공
- `RETRY`: 일시 실패 또는 retry 가능한 실패
- `FAILED`: 영구 실패 또는 retry 불가 실패. 유효하지 않은 FCM token이면 장비토큰 비활성화로 이어진다.

### DR-004. Consent Data

푸시 서버는 사용자 또는 장비토큰별 알림 수신 동의 상태를 조회할 수 있어야 한다.

Implementation note:

- 실제 저장 위치는 후속 design에서 기존 schema와 맞춰 결정한다.
- Requirements 기준으로는 푸시 서버 책임으로 조회한다.

## 7. API Requirements

### API-001. Register Device Token

Endpoint:

- `POST /v2/register`

Input:

- FCM registration token: required request parameter or form parameter
- JWT: nullable login-context token
- platform code: required, `Android` 또는 `IOS`

Behavior:

- FCM registration token 기준 upsert
- JWT가 있으면 검증 후 로그인 컨텍스트 저장
- JWT가 없으면 로그인 컨텍스트 제거 후 일반 푸시 수신용 장비토큰으로 등록

### API-002. Update Device Token to Anonymous State

Endpoint:

- `POST /v2/register`

Input:

- FCM registration token: required
- JWT: `null`

Behavior:

- 해당 장비토큰을 활성 상태로 유지한다.
- 해당 장비토큰의 로그인 컨텍스트를 제거한다.
- 해당 장비토큰을 미로그인 사용자 상태로 갱신한다.

### API-003. Send Chat Push

Endpoint:

- `POST /v2/push/chat-message`

Input:

- 알림 타입
- 메시지 ID
- 채팅방 ID
- 채팅방 제목
- 채팅방 권한 컨텍스트
- 채팅방 거래처 ID
- 발신자 사용자 ID
- 수신자 사용자 ID 목록
- 원문 title/body
- 대체 title/body
- 상세 조회 최소 식별자

Behavior:

- 발신자를 제외한다.
- 수신자별 활성 장비토큰을 조회한다.
- 로그인 컨텍스트, 알림 동의, 활성 여부를 확인한다.
- 장비토큰별 미리보기 허용 여부를 판단한다.
- 장비토큰별 payload를 생성한다.
- FCM sender interface를 호출한다.
- 전송 이력을 저장한다.

## 8. Security and Misuse Cases

### SM-001. Wrong Role on Same User

같은 사용자가 여러 권한을 가지고 있고 현재 단말기에서 마지막 로그인 권한이 채팅방 권한과 다르면 푸시는 발송할 수 있으나 메시지 내용은 노출하지 않는다.

### SM-002. MFA Missing or Expired

장비토큰 로그인 컨텍스트가 있어도 `mfa=true`가 아니거나 JWT `exp`가 만료되면 메시지 내용은 노출하지 않는다.

### SM-003. Anonymous Token State After Logout

로그아웃 후 JWT 없이 등록된 같은 FCM registration token은 활성 상태를 유지하되 기존 로그인 컨텍스트를 제거해야 한다. 이 token은 미로그인 사용자 대상 공지, 마케팅, 앱 공통 알림에는 사용할 수 있으나 사용자와 권한 판단이 필요한 대화방 알림에서는 제외해야 한다.

### SM-004. Payload Leakage

권한 불일치 또는 인증 미충족 단말기에 전송되는 notification과 data payload에는 메시지 원문, 발신자명, 병원명 등 민감 정보가 없어야 한다.

### SM-005. Dependency Failure

JWKS 조회, DB 조회, FCM sender, consent 조회 실패가 메시지 원문 노출로 이어져서는 안 된다. 권한 판단에 필요한 정보가 없으면 fail closed로 처리한다.

## 9. Acceptance Summary

The requirements are satisfied when:

- 로그인 사용자 장비토큰 등록 시 JWT claim 기반 로그인 컨텍스트가 저장된다.
- 로그아웃 또는 미로그인 등록 시 장비토큰은 활성 상태를 유지하고 기존 로그인 컨텍스트가 제거된다.
- 원내대화방 및 문의채팅방 메시지 발송 요청에서 발신자는 제외된다.
- 로그인 컨텍스트가 없는 장비토큰은 사용자 대상 대화방 알림에서 제외된다.
- 미리보기 허용 조건을 모두 만족한 장비토큰에만 원문이 표시된다.
- 미리보기 차단 장비토큰에는 대체 문구와 최소 data payload만 전송된다.
- 같은 사용자의 여러 장비토큰에 서로 다른 payload를 보낼 수 있다.
- FCM 영구 실패 응답으로 장비토큰을 비활성화할 수 있다.
- 전송 이력이 장비토큰별로 저장된다.
- 보안, PBT, 복원력 확장 규칙이 후속 설계와 구현 단계로 전달된다.

## 10. Extension Compliance Summary

### Security Baseline

| Rule Area | Requirements Stage Status | Rationale |
|---|---|---|
| SECURITY-01 | Compliant | 저장소 암호화와 TLS 요구사항을 NFR에 반영 |
| SECURITY-02 | N/A | 네트워크 intermediary 설계는 후속 Infrastructure Design 대상 |
| SECURITY-03 | Compliant | structured logging, centralized logging 전제, 민감 정보 로그 금지 반영 |
| SECURITY-04 | N/A | HTML-serving endpoint가 현재 요구 범위에 없음 |
| SECURITY-05 | Compliant | API 입력 검증 요구사항 반영 |
| SECURITY-06 | N/A | IAM policy 설계는 후속 Infrastructure Design 대상 |
| SECURITY-07 | N/A | network configuration은 후속 Infrastructure Design 대상 |
| SECURITY-08 | Compliant | JWT 검증, fail closed, CORS 제한 요구사항 반영 |
| SECURITY-09 | Compliant | 안전한 오류 응답과 supported runtime 요구 반영 |
| SECURITY-10 | Compliant | dependency pinning, scanning, SBOM은 후속 Build and Test로 전달 |
| SECURITY-11 | Compliant | 보안 핵심 로직 분리, rate limiting, misuse cases 반영 |
| SECURITY-12 | N/A | 비밀번호 인증 기능은 이 푸시 서버 범위에 없음 |
| SECURITY-13 | Compliant | critical data auditability와 안전한 입력 처리 요구 반영 |
| SECURITY-14 | Compliant | security event logging and monitoring 요구 반영 |
| SECURITY-15 | Compliant | fail closed, global error handling, external-call error handling 요구 반영 |

Blocking security findings: None.

### Property-Based Testing

| Rule Area | Requirements Stage Status | Rationale |
|---|---|---|
| PBT-01 through PBT-10 | N/A at Requirements stage | PBT 확장은 활성화되었고, 적용 대상은 Functional Design, NFR Requirements, Code Generation, Build and Test 단계 |

Blocking PBT findings: None.

### Resiliency Baseline

| Rule Area | Requirements Stage Status | Rationale |
|---|---|---|
| RESILIENCY-01 | Compliant | workload criticality를 Medium으로 확정 |
| RESILIENCY-02 | Compliant | single-region multi-zone, cross-region DR 없음으로 확정 |
| RESILIENCY-03 | Compliant | 경량 change management 프로세스 제안으로 확정 |
| RESILIENCY-04 | Compliant with accepted risk | Jenkins, version rollback, direct/in-place 배포와 위험 수용 명시 |
| RESILIENCY-05 | Compliant | metrics, logs, tracing 고려사항 반영 |
| RESILIENCY-06 | Compliant | health check 요구사항 반영 |
| RESILIENCY-07 | Compliant | capacity and resiliency monitoring 요구사항 반영 |
| RESILIENCY-08 | Compliant | single-region multi-zone topology 확정 |
| RESILIENCY-09 | Compliant | auto-scaling and quota awareness는 후속 NFR/Infrastructure Design으로 전달 |
| RESILIENCY-10 | Compliant | timeout, fail closed, dependency handling 요구 반영 |
| RESILIENCY-11 | Compliant | cross-region DR 없음으로 확정 |
| RESILIENCY-12 | Compliant | backup and encryption requirements는 후속 Infrastructure Design으로 전달 |
| RESILIENCY-13 | Compliant | rollback and recovery procedure requirement 반영 |
| RESILIENCY-14 | N/A at Requirements stage | 규칙상 NFR Design에서 resiliency testing approach를 질문 |
| RESILIENCY-15 | Compliant | 경량 incident response and COE 프로세스 제안으로 확정 |

Blocking resiliency findings: None.
