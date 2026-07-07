# 애플리케이션 설계 계획

## 목적

이 계획은 승인된 요구사항, 사용자 스토리, 실행 계획, 기존 `schema.sql`을 기반으로 푸시 애플리케이션의 상위 컴포넌트와 서비스 계층을 설계하기 위한 기준입니다.

Application Design 단계에서는 상세 비즈니스 로직을 구현 수준으로 확정하지 않습니다. 상세 rule, edge case, algorithm은 이후 Construction phase의 Functional Design에서 다룹니다.

## 입력 산출물

- `aidlc-docs/inception/requirements/requirements.md`
- `aidlc-docs/inception/user-stories/stories.md`
- `aidlc-docs/inception/user-stories/personas.md`
- `aidlc-docs/inception/plans/execution-plan.md`
- `schema.sql`

## 설계 범위

이번 단계에서 설계할 주요 영역은 다음과 같습니다.

- Spring Boot API controller 경계
- 장비토큰 등록 및 로그인 컨텍스트 관리 component
- JWT 검증 및 claim mapping component
- 대화방 푸시 요청 orchestration service
- 수신자/장비토큰 selection component
- 미리보기 허용/차단 policy component
- Payload 생성 및 sanitization component
- FCM sender interface와 mock sender
- `TB_EQUP_TOKEN`, `TB_PUSH_NTF_MSG`, `TB_PUSH_NTF_MSG_HIS` 기준 persistence component
- 푸시 전송 이력 component
- Observability, health check, error handling boundary

## `schema.sql` 반영 사항

- `TB_EQUP_TOKEN`은 `TOKEN_CN` unique 제약을 가진 FCM registration token 기준 장비토큰 테이블로 본다.
- 로그아웃 또는 JWT `null` 재등록 시 미로그인 상태는 활성 상태를 유지해야 하며, `TB_EQUP_TOKEN` 직접 확장 설계에서는 `USER_ID = NULL`, `EQUP_ENBL_YN = 'Y'` 조합을 우선 검토한다.
- `TB_PUSH_NTF_MSG`는 메시지 원장 또는 예약 발송 후보 테이블이다. 대화방 즉시 발송에서 이 테이블을 사용할지는 설계 질문으로 확정한다.
- `TB_PUSH_NTF_MSG_HIS`는 장비토큰별 발송 결과 이력 테이블이며 `MSG_ID`, `EQUP_TOKEN_ID`, `PLTF_CD` 인덱스를 활용할 수 있다.

## 계획 진행 상태

- [x] 승인된 `requirements.md` 읽기
- [x] 승인된 `stories.md`와 `personas.md` 읽기
- [x] 승인된 `execution-plan.md` 읽기
- [x] `schema.sql` 읽기 및 기준 테이블 식별
- [x] 설계 범위와 주요 component 후보 식별
- [x] Application Design 질문 작성
- [x] 이 계획 문서의 모든 `[Answer]:` 답변 수집
- [x] 답변의 모호성 또는 모순 분석
- [x] 후속 질문 불필요 확인
- [x] `components.md` 생성
- [x] `component-methods.md` 생성
- [x] `services.md` 생성
- [x] `component-dependency.md` 생성
- [x] `application-design.md` 통합 문서 생성
- [x] 설계 완전성 및 확장 규칙 compliance 검토

## 필수 산출물

- [x] `aidlc-docs/inception/application-design/components.md`
- [x] `aidlc-docs/inception/application-design/component-methods.md`
- [x] `aidlc-docs/inception/application-design/services.md`
- [x] `aidlc-docs/inception/application-design/component-dependency.md`
- [x] `aidlc-docs/inception/application-design/application-design.md`

## 설계 원칙

- API, domain policy, persistence, external integration을 명확히 분리한다.
- JWT 검증, 미리보기 판단, payload sanitization은 security-critical component로 격리한다.
- FCM 실제 연동은 interface 뒤에 두고, 이번 구현에서는 mock sender를 우선한다.
- 실패 시 원문 메시지 노출로 이어지지 않도록 fail closed boundary를 명확히 둔다.
- 민감 정보는 log, error response, hidden payload에 포함하지 않는다.
- PBT 대상이 되는 pure function과 deterministic policy를 component 경계에서 식별할 수 있게 설계한다.

## Application Design 질문

각 질문의 `[Answer]:` 뒤에 선택지 문자를 입력해 주세요. 선택지가 맞지 않으면 마지막 `X) 기타`를 선택하고 원하는 내용을 함께 적어 주세요.

## Question 1
Spring Boot 내부 구조는 어떤 패키지/레이어 스타일로 설계합니까?

A) Layered + domain component 방식. `web`, `application`, `domain`, `infrastructure`로 나누고, 정책 로직은 `domain`에 둔다.

B) Hexagonal architecture 방식. inbound adapter, application port/service, domain, outbound adapter로 명확히 나눈다.

C) 단순 layered 방식. `controller`, `service`, `repository`, `client` 중심으로 나눈다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 2
DB 접근 방식은 무엇을 기준으로 설계합니까?

A) Spring Data JPA 기준으로 repository interface와 entity를 설계한다.

B) MyBatis 기준으로 mapper와 SQL XML 또는 annotation을 설계한다.

C) JDBC Template 기준으로 repository를 설계한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 3
장비토큰 로그인 컨텍스트 저장 위치는 어떻게 설계합니까?

A) 기존 `TB_EQUP_TOKEN`에 필요한 로그인 컨텍스트 컬럼을 추가하는 방향으로 설계한다. 미로그인 상태는 `USER_ID = NULL`, `EQUP_ENBL_YN = 'Y'`를 우선 기준으로 둔다.

B) `TB_EQUP_TOKEN`은 token 기본 상태만 유지하고, 별도 context table을 두는 방향으로 설계한다.

C) Application Design에서는 repository interface만 정의하고 실제 table 분리는 Functional/Infrastructure Design에서 확정한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 4
API controller는 어떻게 나눕니까?

A) `DeviceTokenController`와 `ChatPushController`로 분리한다.

B) `PushController` 하나로 `register`, anonymous update, chat push를 모두 처리한다.

C) `DeviceTokenController`, `ChatPushController`, `OperationalController`로 분리한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 5
알림 수신 동의 조회는 어떤 component boundary로 둡니까?

A) `NotificationConsentRepository`를 두고 DB에서 조회하는 내부 repository로 설계한다.

B) `NotificationConsentPort` interface만 두고 실제 구현은 후속 단계에서 결정한다.

C) Chat push request에서 호출자가 수신 동의 여부를 전달하도록 API contract에 포함한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 6
JWT 검증 component는 어떤 책임까지 포함합니까?

A) Signature, issuer, audience, exp, nbf 검증과 claim mapping을 모두 `JwtVerifier`가 담당한다.

B) `JwtVerifier`는 token 검증만 담당하고, claim mapping은 별도 `JwtClaimMapper`가 담당한다.

C) 검증 provider와 claim mapper를 모두 interface로 두고 구현은 infrastructure adapter에 둔다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: B

## Question 7
Preview policy와 payload 생성 책임은 어떻게 분리합니까?

A) `PreviewPolicyEngine`은 allow/deny와 deny reason만 반환하고, `PushPayloadBuilder`가 원문/대체 payload를 만든다.

B) `PreviewPolicyEngine`이 최종 payload까지 만든다.

C) `PushPayloadBuilder`가 policy 판단과 payload 생성을 모두 담당한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 8
FCM sender component는 어떤 수준으로 설계합니까?

A) `FcmSender` interface와 `MockFcmSender` 구현만 설계한다. 실제 Firebase adapter는 후속 확장으로 둔다.

B) `FcmSender` interface, `MockFcmSender`, `FirebaseAdminFcmSender`까지 모두 설계하되 구현은 mock 우선으로 한다.

C) FCM sender는 application design에서 제외하고 Code Generation에서 단순 stub만 만든다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 9
식별자 타입은 component method signature에서 어떻게 표현합니까?

A) 모두 `String`으로 표현한다. 예: `userId`, `customerId`, `roomId`, `messageId`, `fcmRegistrationToken`

B) Java record/value object로 표현한다. 예: `UserId`, `CustomerId`, `RoomId`, `MessageId`, `FcmRegistrationToken`

C) Application Design에서는 논리 타입명만 사용하고 Java 타입은 Functional Design에서 확정한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: B

## Question 10
컴포넌트 간 dependency 방향은 어떻게 제한합니까?

A) `web -> application -> domain -> infrastructure interface`, 구현체는 infrastructure에서 주입한다.

B) `controller -> service -> repository/client`의 단순 dependency 방향을 사용한다.

C) Hexagonal ports and adapters dependency rule을 적용한다. Domain/application은 adapter 구현체를 모른다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 11
`TB_PUSH_NTF_MSG`는 대화방 즉시 발송 흐름에서 어떻게 사용합니까?

A) 대화방 즉시 발송 요청마다 `TB_PUSH_NTF_MSG` row를 생성하고, 장비토큰별 결과는 `TB_PUSH_NTF_MSG_HIS`에 저장한다.

B) 대화방 즉시 발송은 `TB_PUSH_NTF_MSG_HIS` 중심으로만 저장하고, `TB_PUSH_NTF_MSG`는 예약 발송 또는 후속 관리자 발송 기능용으로 남긴다.

C) Application Design에서는 두 repository interface를 모두 정의하고 실제 사용 여부는 Functional Design에서 확정한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A
