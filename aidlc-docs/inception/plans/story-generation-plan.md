# 사용자 스토리 생성 계획

## 목적

이 계획은 [requirements.md](../requirements/requirements.md)를 푸시 애플리케이션의 사용자 스토리와 페르소나로 변환하기 위한 실행 기준입니다.

## 계획 진행 상태

- [x] 승인된 요구사항 `aidlc-docs/inception/requirements/requirements.md` 읽기
- [x] User Stories 단계가 필요한지 평가하기
- [x] `user-stories-assessment.md` 작성하기
- [x] 질문이 포함된 사용자 스토리 생성 계획 작성하기
- [x] 이 계획 문서의 모든 `[Answer]:` 답변 수집하기
- [x] 답변의 모호성 또는 모순 분석하기
- [x] 필요한 경우 후속 질문 파일 작성하기 (후속 질문 불필요)
- [x] 사용자 스토리 생성 계획에 대한 명시적 승인 요청하기
- [x] 계획 승인 응답을 `audit.md`에 기록하기

## 답변 분석 결과

- 선택한 분해 방식: 기능 기반 + 페르소나 기반 + 보안 시나리오 기반 하이브리드
- 선택한 페르소나 범위: 전체 이해관계자 세트
- 선택한 세분화 수준: 더 적은 수의 넓은 스토리
- 선택한 acceptance criteria 형식: Given/When/Then
- negative and abuse scenario 처리: 별도 스토리로 작성
- traceability 표시: 각 스토리에 요구사항 참조 표시
- 언어 스타일: 한국어 문장 중심, story ID와 필요한 기술 용어는 영어 병행
- PBT 후보 표시: 각 관련 스토리 acceptance criteria에 포함

Q3에서 넓은 스토리를 선택했고 Q5에서 negative scenario를 별도 스토리로 선택했으나, 이는 모순이 아니라 핵심 기능은 넓게 묶고 보안/오류 시나리오는 별도 검수 단위로 분리하는 방식으로 해석한다. 모든 생성 결과는 여전히 INVEST 기준 중 Small/Testable을 만족하도록 조정한다.

## 권장 스토리 전략

권장 접근 방식: **기능 기반 + 페르소나 기반 + 보안 시나리오 기반의 하이브리드 방식**.

선정 이유:

- 기능 기반 그룹화는 API, 장비토큰 등록, payload 생성, 전송 이력 요구사항을 추적하기 쉽다.
- 페르소나 기반 관점은 모바일 수신자, API 호출 시스템, 운영자, 보안 검토자의 기대 가치를 드러낸다.
- 보안 시나리오 기반 스토리는 권한 불일치, MFA 미완료, payload 민감 정보 제거 같은 negative case를 부가 조건이 아니라 핵심 요구사항으로 다루게 한다.

## 스토리 분해 방식 선택지

### 선택지 A. 기능 + 페르소나 + 보안 시나리오 하이브리드

기능 epic을 상위 구조로 두고, 각 epic 아래에 페르소나별 스토리와 negative/security 스토리를 포함한다.

장단점:

- 요구사항 추적성과 보안 커버리지가 높다.
- 스토리 수가 다소 많아질 수 있다.

### 선택지 B. 사용자 여정 기반

앱의 장비토큰 등록, 메시지 발생, payload 전달, 알림 표시, 상세 조회 흐름 순서로 스토리를 구성한다.

장단점:

- 비기술 이해관계자가 읽기 쉽다.
- API와 데이터 계약 추적은 별도 매핑이 필요할 수 있다.

### 선택지 C. 기능 기반만 사용

등록, 해제, 대화방 푸시 발송, payload 정책, 이력, 운영 기능 중심으로 스토리를 구성한다.

장단점:

- 백엔드 구현 계획으로 전환하기 쉽다.
- 사용자 관점과 보안 검토 관점이 약해질 수 있다.

### 선택지 D. 페르소나 기반만 사용

모바일 수신자, 원내대화방 서비스 호출자, 푸시 운영자, 보안 검토자, 모바일 앱 연동 담당자별로 스토리를 그룹화한다.

장단점:

- 이해관계자별 기대사항이 명확해진다.
- 공통 백엔드 기능이 여러 페르소나에 중복되어 보일 수 있다.

## 필수 산출물

- [x] INVEST 기준을 따르는 사용자 스토리 `aidlc-docs/inception/user-stories/stories.md` 생성
- [x] 사용자 유형과 특성을 설명하는 페르소나 `aidlc-docs/inception/user-stories/personas.md` 생성
- [x] 각 스토리가 Independent, Negotiable, Valuable, Estimable, Small, Testable 기준을 만족하는지 확인
- [x] 모든 스토리에 acceptance criteria 포함
- [x] 각 페르소나와 관련 사용자 스토리 매핑
- [x] `requirements.md`의 FR/NFR ID와 스토리 간 traceability 포함
- [x] 미리보기 차단, payload 민감 정보 제거, 권한 불일치 같은 보안 및 negative scenario 스토리 포함
- [x] 예제 기반 테스트와 property-based testing 후보에 대한 testing note 포함

## 제안된 생성 체크리스트

- [x] Step 1: 승인된 요구사항과 이 계획 문서의 답변을 읽는다.
- [x] Step 2: 모바일 수신자, 서비스 호출자, 보안 이해관계자, 운영자, 모바일 앱 연동 담당자 페르소나를 정의한다.
- [x] Step 3: 승인된 분해 방식에 따라 story epic과 story ID 체계를 정의한다.
- [x] Step 4: 장비토큰 등록과 로그아웃 시 미로그인 상태 전환 관련 스토리를 생성한다.
- [x] Step 5: 대화방 메시지 푸시 요청과 발송 대상 선정 스토리를 생성한다.
- [x] Step 6: 미리보기 허용, 미리보기 차단, payload 민감 정보 제거 스토리를 생성한다.
- [x] Step 7: 푸시 이력, 유효하지 않은 FCM token, 운영 관측성 스토리를 생성한다.
- [x] Step 8: 승인된 acceptance criteria 형식으로 모든 스토리에 검수 기준을 추가한다.
- [x] Step 9: 요구사항 traceability와 페르소나 매핑을 추가한다.
- [x] Step 10: INVEST 기준으로 스토리를 검토하고 너무 크거나 테스트하기 어려운 스토리를 수정한다.
- [x] Step 11: Security, PBT, Resiliency 확장 규칙 적용 여부를 검토한다.
- [x] Step 12: `stories.md`와 `personas.md`를 저장한다.

## 사용자 스토리 계획 질문

각 질문의 `[Answer]:` 뒤에 선택지 문자를 입력해 주세요. 선택지가 맞지 않으면 마지막 `X) 기타`를 선택하고 원하는 내용을 함께 적어 주세요.

## Question 1
어떤 스토리 분해 방식을 사용합니까?

A) 기능 기반 + 페르소나 기반 + 보안 시나리오 기반 하이브리드 방식 (이 프로젝트에 권장)

B) 사용자 여정 기반

C) 기능 기반만 사용

D) 페르소나 기반만 사용

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 2
어떤 페르소나 세트를 생성합니까?

A) 전체 이해관계자 세트: 모바일 수신자, 메시지 발신자, 원내대화방 서비스 호출자, 푸시 운영자, 보안 검토자, 모바일 앱 연동 담당자

B) 런타임 중심 세트: 모바일 수신자, 메시지 발신자, 원내대화방 서비스 호출자

C) 개발 및 운영팀 중심 세트: 원내대화방 서비스 호출자, 푸시 개발자, 모바일 앱 연동 담당자, 운영자

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 3
스토리 세분화 수준은 어떻게 잡습니까?

A) Epic과 작은 사용자 스토리로 나눈다. 각 스토리는 독립적으로 테스트 가능한 하나의 행동을 다룬다.

B) 더 적은 수의 넓은 스토리로 작성한다. 각 스토리가 관련 백엔드 동작 여러 개를 포함할 수 있다.

C) 매우 상세하게 작성한다. 가능한 한 각 edge case를 별도 스토리로 분리한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: B

## Question 4
Acceptance criteria 형식은 무엇을 사용합니까?

A) 각 스토리에 Given/When/Then 시나리오를 사용한다.

B) 각 스토리에 체크리스트 형식의 acceptance criteria를 사용한다.

C) 혼합 형식을 사용한다. 동작은 Given/When/Then으로 쓰고, 데이터, 로깅, 보안 제약은 체크리스트로 쓴다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 5
Negative scenario와 abuse scenario를 독립 스토리로 작성합니까?

A) Yes. 권한 없는 미리보기 차단, payload 누출 방지, JWT 만료, MFA 누락, 로그아웃, 유효하지 않은 FCM token, 의존성 장애를 별도 스토리로 포함한다.

B) Partial. 별도 스토리로 분리하지 않고 기능 스토리의 acceptance criteria로 포함한다.

C) No. 사용자 스토리는 happy path 사용자 가치에 집중한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 6
`stories.md`에서 요구사항 traceability를 어떻게 표시합니까?

A) 각 스토리에 `FR-001`, `NFR-001`, `SM-001` 같은 요구사항 참조를 표시한다.

B) `stories.md` 끝에 별도 traceability matrix를 포함한다.

C) 각 스토리별 요구사항 참조와 요약 traceability matrix를 모두 포함한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 7
생성될 스토리와 페르소나는 어떤 언어 스타일로 작성합니까?

A) 한국어 문장 중심으로 작성하되 story ID와 필요한 기술 용어는 영어를 함께 사용한다.

B) 영어 문장만 사용한다.

C) 한국어 문장만 사용한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 8
스토리 acceptance criteria에 property-based testing 후보를 포함합니까?

A) Yes. Payload 민감 정보 제거, 20자 제한, JWT claim 조합, token upsert invariant가 있는 스토리에 PBT 후보를 표시한다.

B) Partial. 각 스토리에는 넣지 않고 별도 testing notes 섹션에서만 언급한다.

C) No. PBT 상세 내용은 Functional Design과 Code Generation 단계에서만 다룬다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A
