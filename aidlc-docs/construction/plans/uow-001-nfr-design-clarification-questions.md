# UOW-001 NFR Design 추가 확인 질문

## 배경

UOW-001 NFR Design 계획의 Question 7 답변이 `추천방식`으로 입력되었다. AI-DLC 질문 규칙상 선택지 문자가 필요하므로, 아래 추천안을 확인한다.

권장안은 기존 Question 7의 C와 동일하다.

- JWKS cache에 유효 key가 있으면 readiness는 up으로 둔다.
- 유효 key가 없고 JWKS provider도 실패하면 readiness를 down으로 둔다.
- 이 방식은 JWKS provider 일시 장애 중에도 이미 유효한 key로 JWT 검증이 가능한 경우 불필요한 traffic drain을 줄이고, 유효 key가 없을 때는 fail closed로 동작한다.

## Question 1
health/readiness에서 JWKS provider 상태는 어떻게 반영할까요?

A) 추천안 채택: JWKS cache에 유효 key가 있으면 readiness up, 유효 key가 없고 provider도 실패하면 readiness down.

B) readiness deep health에 JWKS provider connectivity를 항상 포함한다. provider 장애 시 readiness down.

C) readiness는 DB 중심으로 두고, JWKS provider는 별도 detail health 또는 metric으로만 노출한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Extension Compliance Check

| Extension | 현재 상태 | 근거 |
|---|---|---|
| 보안 | Compliant for clarification | JWKS 유효 key가 없을 때 readiness down과 safe error로 fail closed를 유지한다. |
| 속성 기반 테스트 | N/A | readiness 선택은 PBT framework 또는 property 식별에 직접 영향을 주지 않는다. |
| 복원력 | Compliant for clarification | valid cache 기반 가용성과 no-valid-key fail closed를 함께 반영한다. |

차단 항목: 없음. 단, 위 질문이 해결되기 전에는 UOW-001 NFR Design 산출물 생성을 진행하지 않는다.
