# 요구사항 추가 확인 질문

초기 답변 검증 결과, 형식상 선택지 문자가 아닌 답변이 들어간 항목 2개와, 선택하신 복원력 baseline 확장 규칙상 Requirements 단계에서 확정해야 하는 운영 의사결정이 추가로 필요합니다.

각 질문의 `[Answer]:` 뒤에 선택지 문자를 입력해 주세요. 선택지가 맞지 않으면 마지막 `X) Other`를 선택하고 원하는 내용을 함께 적어 주세요.

## Question 1
`v2/register` API에서 FCM registration token은 정확히 어디로 받습니까?

A) JSON request body의 별도 필드로 받는다. 예: `fcmRegistrationToken`, `jwt`

B) Query parameter로 받는다. 예: `/v2/register?fcmRegistrationToken=...`

C) Form parameter 또는 일반 request parameter로 받는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 2
푸시 본문 메시지 20자 제한은 어떤 카운팅 규칙으로 적용합니까?

A) Java 문자열의 Unicode code point 기준으로 모든 문자를 동일하게 1자로 계산해 최대 20자로 자른다.

B) 화면 표시 문자 기준으로 한글, 영문, 숫자, 기호를 모두 동일하게 1자로 계산해 최대 20자로 자른다.

C) 서비스 서버가 이미 한글 글자수 20자 이내로 전달하고, 푸시 서버는 20자 초과 여부만 검증한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 3
푸시 API 서버의 업무 중요도는 어떻게 분류합니까?

A) Critical — 원내대화방 알림 누락이나 지연이 환자, 병원 업무, 규제 대응에 중대한 영향을 준다.

B) High — 업무 영향은 크지만 일시적 장애 시 앱 내 조회나 재시도로 보완 가능하다.

C) Medium — 알림은 편의 기능이며 장애 시 핵심 업무 처리는 계속 가능하다.

D) Low — PoC 또는 내부 검증용이다.

X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 4
RTO/RPO 목표와 Disaster Recovery 전략은 무엇입니까?

A) RPO/RTO: Hours — Backup & Restore 전략. 장애 시 IaC 재배포와 백업 복구를 수행한다.

B) RPO/RTO: 10s of minutes — Pilot Light 전략. 데이터는 live, 서비스는 idle 상태로 유지하고 failover 시 확장한다.

C) RPO/RTO: Minutes — Warm Standby 전략. 데이터는 live, 서비스는 축소 용량으로 실행하다 failover 시 확장한다.

D) RPO/RTO: Near real-time — Multi-site Active/Active 전략. 여러 리전에서 live service를 동시에 운영한다.

E) N/A — 단일 리전 multi-zone 배포로 충분하며 cross-region DR은 요구하지 않는다.

X) Other (please describe after [Answer]: tag below)

[Answer]: E

## Question 5
Regional topology는 어떻게 선택합니까?

A) Single-region, multi-zone — zone 장애는 견디지만 전체 region 장애는 감수한다.

B) Multi-region active-passive — region 장애 시 failover한다.

C) Multi-region active-active — region 장애에도 무중단을 목표로 한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
운영 변경 관리는 어떤 프로세스를 따릅니까?

A) 기존 조직 change management 프로세스를 사용한다. 프로세스명이나 도구명을 [Answer] 뒤에 함께 적어 주세요.

B) 공식 프로세스가 아직 없다. AI-DLC가 경량 change record, 승인, rollback note 기반 프로세스를 제안한다.

C) N/A — 이 workload는 공식 변경관리 예외 대상이다. 예외 사유를 [Answer] 뒤에 함께 적어 주세요.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 7
CI/CD tooling과 배포 프로세스는 무엇을 사용합니까?

A) 기존 CI/CD pipeline을 사용한다. 도구명을 [Answer] 뒤에 함께 적어 주세요. 예: GitHub Actions, GitLab CI, Jenkins, CodePipeline

B) 아직 pipeline이 없다. AI-DLC가 Java/Spring Boot/Gradle 기준 CI/CD pipeline을 제안한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A Jenkins

## Question 8
실패한 운영 배포는 어떻게 rollback합니까?

A) 이전 IaC 또는 artifact version을 재배포한다.

B) Blue/green 환경 전환을 되돌린다.

C) Canary health 또는 metric regression 기준으로 auto-rollback한다.

D) DB schema/data migration rollback까지 포함한 database-aware rollback이 필요하다.

E) 기존 조직 rollback 절차를 사용한다. 절차명이나 참조를 [Answer] 뒤에 함께 적어 주세요.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9
이 workload에 허용되는 deployment style은 무엇입니까?

A) Direct / in-place — 비용은 낮지만 blast radius가 크다.

B) Rolling — instance를 점진적으로 교체한다.

C) Blue/green — 무중단 전환을 목표로 하며 비용이 더 든다.

D) Canary — traffic을 점진적으로 전환하고 metric 기반 rollback을 적용한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10
운영 incident response는 어떤 프로세스를 따릅니까?

A) 기존 incident response 프로세스를 사용한다. 참조나 도구명을 [Answer] 뒤에 함께 적어 주세요. 예: PagerDuty, internal on-call, COE 프로세스

B) 공식 프로세스가 아직 없다. AI-DLC가 경량 incident response 및 Correction of Errors 프로세스를 제안한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: B

