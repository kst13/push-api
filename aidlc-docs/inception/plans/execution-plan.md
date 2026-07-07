# 실행 계획

## 상세 분석 요약

### 프로젝트 context

- **프로젝트 유형**: Greenfield
- **애플리케이션 유형**: Java Spring Boot 푸시 API 서버
- **주요 목표**: FCM registration token을 등록하고, 장비토큰별 로그인 컨텍스트를 저장하며, 대화방 푸시 알림을 발송하고, 장비토큰별로 미리보기 payload 또는 미표시 payload를 선택하며, 푸시 전송 이력을 저장하는 푸시 서버를 만든다.
- **주요 입력 산출물**: `push-notification-requirements.md`, `schema.sql`, `requirements.md`, `stories.md`, `personas.md`

### 변경 영향 평가

| 영향 영역 | 평가 |
|---|---|
| 사용자 영향 | 있음. 모바일 사용자는 장비토큰 컨텍스트에 따라 메시지 미리보기 또는 미표시 알림을 받는다. |
| 구조 변경 | 있음. 신규 Spring Boot 애플리케이션, API layer, policy layer, persistence layer, sender abstraction이 필요하다. |
| 데이터 모델 변경 | 있음. `schema.sql`의 `TB_EQUP_TOKEN`, `TB_PUSH_NTF_MSG`, `TB_PUSH_NTF_MSG_HIS`가 로그인 컨텍스트, 미로그인 token 상태, 메시지 원장 또는 예약 후보, 전송 이력 요구사항을 지원해야 한다. |
| API 변경 | 있음. `POST /v2/register`, `POST /v2/push/chat-message`가 필요하다. 미로그인 상태 전환은 JWT `null`로 `v2/register`를 호출해 처리한다. |
| NFR 영향 | 있음. Security, PBT, resiliency, observability, 운영 요구사항이 구현에 큰 영향을 준다. |

### 위험 평가

| 항목 | 평가 |
|---|---|
| 위험 수준 | High |
| 위험 근거 | Payload 누출, 잘못된 권한 미리보기, JWT 검증, MFA 상태, 장비토큰 상태 전환이 모두 보안에 민감하다. |
| Rollback 복잡도 | Moderate |
| 테스트 복잡도 | Complex |
| 주요 위험 통제 | Fail closed, payload sanitization, property-based test, 민감 정보 없는 structured logging, 명시적 설계 gate |

### 예상 logical component

정확한 component는 Application Design에서 확정한다. 현재 예상되는 component 영역은 다음과 같다.

- Register API 및 장비토큰 컨텍스트 관리자
- JWT verifier 및 claim mapper
- Chat push request API
- 수신자 및 장비토큰 selector
- Preview policy engine
- Payload builder 및 sanitizer
- Mock 구현을 포함한 FCM sender interface
- Push notification message repository 또는 schema mapping component
- Push send history writer
- Observability 및 health check component

## Workflow Visualization

### Mermaid Diagram

아래 Mermaid flowchart는 alphanumeric node ID와 단순 label을 사용한다. Node ID는 Mermaid parsing 안정성을 위해 영어로 유지하고, label은 한글 중심으로 단순하게 작성했다.

```mermaid
flowchart TD
    Start([사용자 요청])

    subgraph INCEPTION[INCEPTION PHASE]
        WD[Workspace Detection<br/><b>완료</b>]
        RE[Reverse Engineering<br/><b>SKIP</b>]
        RA[Requirements Analysis<br/><b>완료</b>]
        US[User Stories<br/><b>완료</b>]
        WP[Workflow Planning<br/><b>진행중</b>]
        AD[Application Design<br/><b>실행</b>]
        UG[Units Generation<br/><b>실행</b>]
    end

    subgraph CONSTRUCTION[CONSTRUCTION PHASE]
        FD[Functional Design<br/><b>실행</b>]
        NFRA[NFR Requirements<br/><b>실행</b>]
        NFRD[NFR Design<br/><b>실행</b>]
        ID[Infrastructure Design<br/><b>실행</b>]
        CG[Code Generation<br/><b>실행</b>]
        BT[Build and Test<br/><b>실행</b>]
    end

    subgraph OPERATIONS[OPERATIONS PHASE]
        OPS[Operations<br/><b>PLACEHOLDER</b>]
    end

    Start --> WD
    WD --> RE
    RE --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG --> BT
    BT --> OPS
    OPS --> End([완료])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### Text Alternative

```text
INCEPTION
- Workspace Detection: 완료
- Reverse Engineering: SKIP, greenfield project
- Requirements Analysis: 완료
- User Stories: 완료
- Workflow Planning: 진행중
- Application Design: 실행
- Units Generation: 실행

CONSTRUCTION
- Functional Design: unit별 실행
- NFR Requirements: unit별 실행
- NFR Design: unit별 실행
- Infrastructure Design: unit별 실행
- Code Generation: unit별 실행
- Build and Test: 모든 unit 이후 실행

OPERATIONS
- Operations: placeholder
```

## 실행할 phase와 stage

### INCEPTION PHASE

- [x] Workspace Detection - 완료
- [x] Reverse Engineering - SKIP
  - **근거**: 기존 application code가 없는 greenfield project이다.
- [x] Requirements Analysis - 완료
- [x] User Stories - 완료
- [x] Workflow Planning - 진행중
- [ ] Application Design - 실행
  - **근거**: 신규 Spring Boot application component, API, policy engine, persistence boundary, service orchestration 정의가 필요하다.
- [ ] Units Generation - 실행
  - **근거**: Token context, push policy/payload, history/observability, infrastructure concern을 구현 가능한 단위로 분해해야 한다.

### CONSTRUCTION PHASE

- [ ] Functional Design - 실행
  - **근거**: 장비토큰 상태, JWT claim, MFA, 권한/거래처 매칭, 미리보기 판단, payload sanitization 등 비즈니스 로직이 복잡하다.
- [ ] NFR Requirements - 실행
  - **근거**: Security, PBT, resiliency, observability, 운영 요구사항이 활성화되어 있고 구현에 실질적 영향을 준다.
- [ ] NFR Design - 실행
  - **근거**: Fail-closed behavior, structured logging, timeout, rate limiting, PBT framework selection, deployment risk control을 설계에 반영해야 한다.
- [ ] Infrastructure Design - 실행
  - **근거**: MySQL/MariaDB storage, JWKS access, Jenkins deployment, health check, metric, TLS, multi-zone expectation, direct/in-place deployment risk를 infrastructure 관점으로 매핑해야 한다.
- [ ] Code Generation - 실행
  - **근거**: Spring Boot application, test, configuration, documentation summary 생성이 필요하다.
- [ ] Build and Test - 실행
  - **근거**: Build, test 실행, unit/integration/PBT/security test instruction 작성, generated code 검증이 필요하다.

### OPERATIONS PHASE

- [ ] Operations - PLACEHOLDER
  - **근거**: AI-DLC operations workflow는 현재 placeholder이다. 운영 관련 고려사항은 Construction 및 Build and Test 산출물에 반영한다.

## 예비 unit 후보

최종 unit은 Units Generation 단계에서 확정한다. 현재 후보는 다음과 같다.

| 후보 unit | 목적 |
|---|---|
| UOW-001 Device Token Registration and Login Context | `v2/register`, JWT validation, claim mapping, token upsert, anonymous state transition |
| UOW-002 Chat Push Targeting and Preview Policy | Chat push API, sender exclusion, recipient token selection, preview allow/deny policy |
| UOW-003 Payload Generation and Send History | Notification/data payload generation, sanitization, mock FCM sender, history persistence, invalid token handling |
| UOW-004 Observability, Resiliency, and Build Integration | Health check, metric, logging, timeout, Jenkins-oriented build/test instruction |

## 예상 실행 형태

- **남은 실행 예정 stage 수**: 8
- **예상 approval gate**: Application Design, Units Generation, 각 unit별 적용 가능한 design stage, Code Generation planning, Code Generation completion, Build and Test
- **일정 모델**: Checkpoint 기반. 실제 기간은 승인 cycle과 Units Generation에서 확정되는 구현 범위에 따라 달라진다.

## 성공 기준

- Spring Boot project가 `aidlc-docs/` 아래가 아니라 workspace root에 생성된다.
- `v2/register`가 로그인 상태와 미로그인 token 상태 전환을 모두 지원한다.
- Chat push API가 장비토큰별 payload를 생성한다.
- 미리보기는 login, business login, MFA, role context, tenant가 모두 일치할 때만 허용된다.
- Hidden preview payload에는 message text, sender name, hospital name이 포함되지 않는다.
- 전송 이력은 장비토큰별로 저장된다.
- 영구적으로 유효하지 않은 FCM token은 비활성화할 수 있다.
- Test에는 example-based coverage와 활성화된 PBT extension이 요구하는 PBT 후보가 포함된다.
- Security와 resiliency 요구사항은 design, code, build/test instruction까지 traceable해야 한다.

## Extension Compliance Summary

### Security

| Rule Area | 상태 | 근거 |
|---|---|---|
| SECURITY-01 | Planned | Infrastructure Design에서 DB encryption at rest와 TLS in transit를 다룬다. |
| SECURITY-02 | N/A | Workflow Planning 단계에서는 network intermediary 세부 구성이 아직 정의되지 않았다. |
| SECURITY-03 | Planned | Construction 단계에서 structured logging과 sensitive-data exclusion을 설계한다. |
| SECURITY-04 | N/A | HTML-serving endpoint는 계획되어 있지 않다. |
| SECURITY-05 | Planned | Functional Design과 Code Generation에서 API validation을 포함한다. |
| SECURITY-06 | Planned | IaC 또는 deployment role이 생성되는 경우 Infrastructure Design에서 least-privilege deployment permission을 다룬다. |
| SECURITY-07 | Planned | Infrastructure Design에서 network restriction을 매핑한다. |
| SECURITY-08 | Planned | Application Design과 Functional Design에서 JWT validation과 authorization boundary를 정의한다. |
| SECURITY-09 | Planned | NFR Design과 Build/Test에서 safe error handling 및 supported runtime version을 다룬다. |
| SECURITY-10 | Planned | Code Generation과 Build/Test에서 dependency pinning/scanning guidance를 포함한다. |
| SECURITY-11 | Planned | Application Design에서 security-critical logic과 abuse scenario를 분리한다. |
| SECURITY-12 | N/A | 푸시 서버는 password authentication을 구현하지 않는다. |
| SECURITY-13 | Planned | Design에서 unsafe deserialization 회피와 critical data auditability를 문서화한다. |
| SECURITY-14 | Planned | NFR Design에서 monitoring과 security event logging을 포함한다. |
| SECURITY-15 | Planned | Functional/NFR Design에서 fail-closed exception handling을 요구한다. |

Blocking security findings: None.

### Property-Based Testing

| Rule Area | 상태 | 근거 |
|---|---|---|
| PBT-01 | Planned | Functional Design에서 component별 property를 식별한다. |
| PBT-02 through PBT-08 | Planned | Code Generation에서 token upsert, JWT combination, length limit, payload sanitization에 대한 PBT를 포함한다. |
| PBT-09 | Planned | NFR Requirements에서 Java PBT framework를 선택한다. |
| PBT-10 | Planned | Build/Test에서 example-based test와 PBT를 함께 포함한다. |

Blocking PBT findings: None.

### Resiliency

| Rule Area | 상태 | 근거 |
|---|---|---|
| RESILIENCY-01 | Compliant | Workload criticality는 Medium으로 확정되었다. |
| RESILIENCY-02 | Compliant | Single-region multi-zone과 cross-region DR 없음이 선택되었다. |
| RESILIENCY-03 | Planned | NFR Design과 Build/Test에서 lightweight change management를 문서화한다. |
| RESILIENCY-04 | Planned | Jenkins, version rollback, direct/in-place deployment risk를 downstream stage에 반영한다. |
| RESILIENCY-05 through RESILIENCY-10 | Planned | NFR 및 Infrastructure Design에서 metric, health check, capacity, timeout, dependency isolation을 다룬다. |
| RESILIENCY-11 through RESILIENCY-13 | Planned | Infrastructure Design에서 선택된 topology에 맞는 backup, recovery, failover expectation을 문서화한다. |
| RESILIENCY-14 | Planned | Extension 요구에 따라 NFR Design에서 resiliency testing approach를 질문한다. |
| RESILIENCY-15 | Planned | NFR Design과 Build/Test에서 lightweight incident response 및 COE를 문서화한다. |

Blocking resiliency findings: None.
