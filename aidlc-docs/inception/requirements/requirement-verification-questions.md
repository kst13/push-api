# 요구사항 검증 질문

`push-notification-requirements.md`를 기준으로 푸시 애플리케이션 요구사항을 정리하기 전에 확인이 필요한 항목입니다.

각 질문의 `[Answer]:` 뒤에 선택지 문자를 입력해 주세요. 선택지가 맞지 않으면 마지막 `X) Other`를 선택하고 원하는 내용을 함께 적어 주세요.

## Question 1
이번 AI-DLC에서 구현할 애플리케이션 범위는 어디까지입니까?

A) 푸시 API 서버만 구현한다. `v2/register`, `unregister`, 사용자 대상 푸시 발송, 장비토큰별 payload 생성, 전송 이력을 포함한다.

B) 푸시 API 서버와 원내대화방 서비스의 호출 API 또는 이벤트 발행부까지 함께 구현한다.

C) 푸시 API 서버, 원내대화방 서비스 연동, 모바일 앱 연동 샘플까지 함께 구현한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 2
구현 기술 스택은 무엇으로 진행합니까?

A) Java + Spring Boot + Gradle

B) Kotlin + Spring Boot + Gradle

C) Node.js + NestJS

D) Python + FastAPI

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3
데이터베이스는 무엇을 기준으로 설계합니까?

A) PostgreSQL

B) MySQL 또는 MariaDB

C) Oracle

D) H2 또는 SQLite 기반 로컬 개발용 저장소

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 4
장비토큰과 푸시 이력 저장 방식은 어떻게 잡습니까?

A) 기존 `TB_EQUP_TOKEN`, `TB_PUSH_NTF_MSG_HIS` 테이블을 전제로 하고 필요한 컬럼 추가를 설계한다.

B) 기존 테이블명은 유지하되, 이번 애플리케이션에서 필요한 최소 스키마를 새로 정의한다.

C) 기존 테이블과 무관하게 새 테이블을 설계한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 5
JWT 서명 검증 키 또는 JWKS 제공 방식은 어떻게 처리합니까?

A) 설정 가능한 JWKS URL을 통해 공개키를 조회하고 캐시한다.

B) 설정 파일 또는 환경변수로 제공되는 정적 공개키를 사용한다.

C) 초기 구현에서는 claim 파싱만 하고 서명 검증은 인터페이스와 테스트 더블로 분리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
`v2/register` API의 인증 모델은 어떻게 둡니까?

A) 요청 본문에 포함된 JWT를 검증하여 로그인 컨텍스트를 저장하고, 별도 API 인증은 두지 않는다.

B) 앱 또는 클라이언트 인증을 별도로 요구하고, 본문 JWT는 로그인 컨텍스트 구성용으로만 사용한다.

C) Authorization Bearer JWT를 API 인증과 로그인 컨텍스트 구성에 함께 사용하고, FCM registration token은 본문으로 받는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 요청 본문에 포함된 JWT를 검증하여 로그인 컨텍스트를 저장하고, 별도 API 인증은 두지 않고 FCM registration Token은 파라미터로 받는다.

## Question 7
FCM 전송 연동은 어떤 수준으로 구현합니까?

A) Firebase Admin SDK를 실제 연동하고 서비스 계정 설정을 외부화한다.

B) FCM 발송 인터페이스와 mock 구현을 먼저 만들고 실제 Firebase 연동은 후속 단계로 둔다.

C) FCM HTTP v1 API를 직접 호출하도록 구현한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 8
원내대화방 또는 문의채팅방 메시지 발생 시 푸시 서버로 전달되는 방식은 무엇입니까?

A) 원내대화방 서비스가 푸시 서버의 HTTP API를 호출한다.

B) 메시지 큐 또는 이벤트 스트림으로 푸시 서버가 이벤트를 소비한다.

C) 같은 애플리케이션 내부 모듈 호출로 처리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9
푸시 발송 요청에는 어떤 수신자 정보가 들어옵니까?

A) 수신자 사용자 ID 목록과 채팅방 권한 컨텍스트, 거래처 ID, 원문 메시지, 대체 메시지를 모두 전달한다.

B) 채팅방 ID와 메시지 ID만 전달하고, 푸시 서버가 참여자와 메시지 원문을 조회한다.

C) 발송 대상 장비토큰 목록까지 호출자가 계산해 전달한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10
알림 수신 동의 여부는 어디에서 판단합니까?

A) 푸시 서버가 저장소에서 사용자 또는 장비토큰별 수신 동의 상태를 조회한다.

B) 원내대화방 서비스가 수신 동의 사용자를 선별해서 푸시 서버에 전달한다.

C) 이번 구현에서는 수신 동의 조회를 인터페이스로만 두고 기본값은 동의로 처리한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 11
미로그인 장비토큰을 대상으로 하는 공지, 마케팅, 앱 공통 알림은 이번 범위에 포함합니까?

A) `v2/register`에서 미로그인 토큰 등록만 지원하고 일반 푸시 발송 API는 이번 범위에서 제외한다.

B) 미로그인 장비토큰 대상 일반 푸시 발송 API까지 포함한다.

C) 미로그인 토큰 등록과 일반 푸시는 모두 이번 범위에서 제외한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 12
메시지 미표시용 제목과 본문은 어떻게 결정합니까?

A) 서비스 서버가 원문 제목/본문과 대체 제목/본문을 모두 전달하고, 푸시 서버가 장비토큰별로 최종 선택한다.

B) 서비스 서버는 원문만 전달하고, 푸시 서버가 설정된 템플릿으로 대체 제목/본문을 생성한다.

C) 푸시 서버가 원문과 대체 문구를 모두 고정 템플릿으로 생성한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 13
푸시 본문 메시지 20자 제한은 어떤 기준으로 적용합니까?

A) 유니코드 문자 수 기준으로 20자까지 자른다.

B) UTF-8 바이트 수 기준으로 제한한다.

C) 원문은 서비스 서버가 이미 20자 이내로 전달하고 푸시 서버는 검증만 한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: 한글 글자수 20자

## Question 14
권한 불일치 또는 인증 미충족 단말기의 FCM data payload에는 어떤 정보까지 허용합니까?

A) 메시지 원문, 발신자명, 병원명 등 민감 정보는 제거하고, 채팅방 ID와 알림 타입처럼 상세 조회에 필요한 최소 식별자만 포함한다.

B) 민감 정보뿐 아니라 채팅방 ID도 제외하고, 앱은 알림 타입만으로 진입 화면을 결정한다.

C) data payload는 사용하지 않고 notification title/body만 전송한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 15
푸시 전송 이력은 어느 수준까지 저장합니까?

A) 요구사항의 기본 항목만 저장한다. 메시지 ID, 장비토큰 ID, 플랫폼 코드, FCM 발신자 메시지 ID, 전송 결과 코드, 전송 결과 내용, 이력 변경 구분 코드, 변경 일시를 포함한다.

B) 기본 항목에 preview 허용 여부, 차단 사유, payload 유형까지 추가 저장한다.

C) 전송 성공/실패 집계만 저장하고 장비토큰별 상세 이력은 저장하지 않는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 16
대상 플랫폼은 무엇입니까?

A) Android 우선 구현

B) Android와 iOS 모두 지원

C) 플랫폼 중립 서버 구현만 하고 모바일 상세 동작은 계약 문서로 남긴다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 17
`push-notification-requirements.md`에서 참조한 `push-notification-review-checklist.md` 파일이 현재 작업공간에 없습니다. 어떻게 처리합니까?

A) 현재 제공된 `push-notification-requirements.md`만 기준으로 요구사항 분석을 진행한다.

B) 체크리스트 파일을 추가로 제공한 뒤 요구사항 분석을 계속한다.

C) 체크리스트는 후속 Workflow Planning 또는 Build and Test 단계에서 보완한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 18
보안 확장 규칙을 이 프로젝트에 적용합니까?

A) Yes — 모든 SECURITY 규칙을 blocking constraint로 적용한다. 운영급 애플리케이션에 권장한다.

B) No — SECURITY 규칙을 건너뛴다. PoC, 프로토타입, 실험 프로젝트에 적합하다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 19
Property-Based Testing (PBT) 확장 규칙을 이 프로젝트에 적용합니까?

A) Yes — 모든 PBT 규칙을 blocking constraint로 적용한다. 비즈니스 로직, 데이터 변환, 직렬화, 상태 기반 컴포넌트가 있는 프로젝트에 권장한다.

B) Partial — 순수 함수와 직렬화 round-trip에만 PBT 규칙을 적용한다.

C) No — PBT 규칙을 건너뛴다. 단순 CRUD, UI 전용, 얇은 통합 계층에 적합하다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 20
복원력 baseline을 이 프로젝트에 적용합니까?

A) Yes — fault tolerance, high availability, observability, recoverability 관점의 설계-time guidance로 적용한다.

B) No — 복원력 baseline을 건너뛴다. 빠른 PoC 또는 실험 프로젝트에 적합하다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

