# 배포 전략 추가 확인 질문

복원력 baseline 검증 중 아래 모순 가능성이 확인되었습니다.

- 업무 중요도: `High`
- 선택한 deployment style: `Direct / in-place`

`Direct / in-place`는 비용은 낮지만 장애 영향 범위가 크기 때문에 일반적으로 `High` workload와 정합성이 낮습니다. 아래 중 하나를 선택해 주세요.

## Question 1
푸시 API 서버의 deployment style을 어떻게 확정합니까?

A) Rolling으로 변경한다. High workload에 대한 비용과 안정성의 균형을 우선한다.

B) Blue/green으로 변경한다. 무중단 전환과 빠른 복구를 우선한다.

C) Canary로 변경한다. 점진 배포와 metric 기반 rollback을 우선한다.

D) Direct / in-place를 유지한다. High workload지만 조직 또는 인프라 제약상 해당 방식을 사용하며, 이 위험을 명시적으로 수용한다.

X) Other (please describe after [Answer]: tag below)

[Answer]: D

