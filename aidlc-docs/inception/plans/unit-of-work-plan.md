# 작업 단위 생성 계획

## 목적

이 계획은 승인된 Application Design을 기반으로 푸시 애플리케이션을 구현 가능한 작업 단위로 분해하기 위한 기준입니다.

Units Generation 단계는 두 부분으로 진행합니다.

- Part 1: 작업 단위 분해 계획과 질문 작성
- Part 2: 승인된 계획에 따라 `unit-of-work.md`, `unit-of-work-dependency.md`, `unit-of-work-story-map.md` 생성

## 입력 산출물

- `aidlc-docs/inception/requirements/requirements.md`
- `aidlc-docs/inception/user-stories/stories.md`
- `aidlc-docs/inception/user-stories/personas.md`
- `aidlc-docs/inception/plans/execution-plan.md`
- `aidlc-docs/inception/application-design/application-design.md`
- `schema.sql`

## 현재 설계 전제

| 항목 | 전제 |
|---|---|
| 배포 모델 | 단일 Spring Boot 푸시 API 서버 |
| 내부 구조 | `web`, `application`, `domain`, `infrastructure` |
| DB 접근 | Spring Data JPA |
| 기준 schema | `TB_EQUP_TOKEN`, `TB_PUSH_NTF_MSG`, `TB_PUSH_NTF_MSG_HIS` |
| Platform code | `Android`, `IOS` |
| Target type code | `ALL`, `TOKEN`, `USER`, `TOPIC` |
| Message status code | `PENDING`, `SENT`, `FAILED`, `CANCELED` |
| Send result code | `SUCCESS`, `RETRY`, `FAILED` |

## 예비 작업 단위 후보

최종 작업 단위는 아래 질문 답변 후 확정합니다.

| Candidate Unit | Scope |
|---|---|
| UOW-001 Device Token Registration and Login Context | `v2/register`, JWT 검증, claim mapping, token upsert, anonymous state transition |
| UOW-002 Chat Push Targeting and Preview Policy | Chat push API, 발신자 제외, 수신자 token selection, preview allow/deny policy |
| UOW-003 Payload Generation and Send History | payload 생성, sanitization, mock FCM sender, `TB_PUSH_NTF_MSG`, `TB_PUSH_NTF_MSG_HIS`, invalid token handling |
| UOW-004 Observability, Resiliency, and Build Integration | health check, metric, structured logging, timeout, Jenkins/build-test 지침 |

## 계획 진행 상태

- [x] 승인된 Application Design 읽기
- [x] 사용자 스토리와 예비 unit 후보 확인
- [x] schema code domain 반영 사항 확인
- [x] 작업 단위 후보 식별
- [x] Units Generation 질문 작성
- [x] 이 계획 문서의 모든 `[Answer]:` 답변 수집
- [x] 답변의 모호성 또는 모순 분석
- [x] 후속 질문 불필요 확인
- [x] 작업 단위 분해 방식 승인 확인
- [x] `unit-of-work.md` 생성
- [x] `unit-of-work-dependency.md` 생성
- [x] `unit-of-work-story-map.md` 생성
- [x] Greenfield code organization strategy 문서화
- [x] 모든 user story가 하나 이상의 작업 단위에 배정되었는지 검증
- [x] 작업 단위 dependency와 extension compliance 검토

## 필수 산출물

- [x] `aidlc-docs/inception/application-design/unit-of-work.md`
- [x] `aidlc-docs/inception/application-design/unit-of-work-dependency.md`
- [x] `aidlc-docs/inception/application-design/unit-of-work-story-map.md`

## Content Validation

- Mermaid diagram: 사용하지 않음
- ASCII diagram: 사용하지 않음
- Markdown table과 list만 사용
- 복잡한 시각 자료 대신 텍스트와 표로 표현

## Units Generation 질문

각 질문의 `[Answer]:` 뒤에 선택지 문자를 입력해 주세요. 선택지가 맞지 않으면 `X) 기타`를 선택하고 원하는 내용을 함께 적어 주세요.

## Question 1
작업 단위는 어떤 기준으로 묶습니까?

A) 예비 후보 4개를 유지한다. 등록/컨텍스트, 대상선정/미리보기, payload/이력, 관측성/빌드 통합으로 나눈다.

B) API 중심으로 3개로 묶는다. `v2/register`, `v2/push/chat-message`, 운영/관측성으로 나눈다.

C) 단일 작업 단위로 묶는다. 단일 Spring Boot 앱 전체를 하나의 unit으로 처리한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 2
작업 단위의 구현 순서는 어떻게 가져갑니까?

A) 기반부터 순차 진행한다. Device token/JWT -> 대상선정/미리보기 -> payload/이력/FCM mock -> 관측성/빌드 통합.

B) vertical slice 우선 진행한다. 최소 `register`와 최소 chat push happy path를 먼저 만들고, 이후 보안/이력/관측성을 보강한다.

C) persistence 우선 진행한다. schema/entity/repository를 먼저 확정한 뒤 API와 domain policy를 붙인다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 3
팀 또는 소유권 관점의 분해 기준이 있습니까?

A) 단일 백엔드 팀이 모든 작업 단위를 소유한다. unit은 개발 순서와 검토 경계로만 사용한다.

B) 백엔드 기능, 보안 정책, 운영/인프라 담당이 나뉜다. unit도 소유권 경계를 반영한다.

C) 원내대화방/문의채팅방 도메인 담당과 푸시 플랫폼 담당이 나뉜다. unit은 도메인 협업 경계를 반영한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 4
Greenfield 코드 조직은 어떤 방식으로 구성합니까?

A) 단일 Gradle Spring Boot 프로젝트 안에서 package로만 분리한다. 예: `web`, `application`, `domain`, `infrastructure`

B) 단일 repository 안에서 Gradle multi-module로 분리한다. 예: `push-api`, `push-domain`, `push-infrastructure`

C) 여러 deployable service로 분리한다. 예: token service, delivery service, operations service

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 5
Business domain boundary는 어떤 기준을 우선합니까?

A) 푸시 서버 내부 capability 기준을 우선한다. Registration, targeting/policy, delivery/history, observability로 나눈다.

B) 사용자 스토리 epic 기준을 우선한다. E-01, E-02, E-03, E-04에 맞춰 나눈다.

C) database table 기준을 우선한다. `TB_EQUP_TOKEN`, `TB_PUSH_NTF_MSG`, `TB_PUSH_NTF_MSG_HIS` 중심으로 나눈다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 6
Security, PBT, Resiliency 같은 cross-cutting concern은 어떻게 배치합니까?

A) 각 기능 unit에 해당 concern을 포함하고, 마지막 관측성/빌드 통합 unit에서 전체 검증을 모은다.

B) 별도 cross-cutting unit을 만든다. 보안, 테스트, 복원력 설계를 한 unit에서 관리한다.

C) Construction phase의 NFR 단계로 대부분 넘기고, Units Generation에서는 기능 unit만 정의한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Question 7
PBT 후보는 어떤 단위에 배정합니까?

A) PBT 후보가 발생하는 기능 unit에 직접 배정한다. 예: token state는 UOW-001, preview/payload는 UOW-002/UOW-003.

B) 테스트 전용 unit에 모아 배정한다.

C) 지금은 story mapping만 하고 PBT 배정은 Functional Design에서만 결정한다.

X) 기타 (원하는 내용을 [Answer]: 뒤에 적어 주세요)

[Answer]: A

## Extension Compliance Summary

| Extension | Planning Status | Rationale |
|---|---|---|
| Security | Planned | security-critical unit boundary를 질문과 후보 unit에 반영했다. |
| Property-Based Testing | Planned | PBT 후보 배정 방식을 질문으로 분리했다. |
| Resiliency | Planned | 관측성, timeout, build/test, 운영 변경 concern을 unit 후보에 포함했다. |

Blocking findings: None.
