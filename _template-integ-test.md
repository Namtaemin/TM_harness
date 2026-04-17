# [기능명] — Integration Test Report
# 작성 페르소나: INTEG (Code Integration Tester)

---

## Integration Test Scope

> 어떤 모듈 간 연결을 테스트했는지 명시합니다.

**테스트 대상 경계**:
- Module A ↔ Module B
- Module B ↔ Module C

---

## Interaction Scenarios

### Scenario 1: [시나리오명]

- **관련 모듈**: Module A → Module B
- **시나리오 설명**:
- **입력 데이터**:
- **기대 동작**:
- **실제 동작**:
- **결과**: ✅ PASS / ❌ FAIL

### Scenario 2: [시나리오명]

- **관련 모듈**:
- **시나리오 설명**:
- **입력 데이터**:
- **기대 동작**:
- **실제 동작**:
- **결과**:

---

## Integration Failures

### [Scenario ID] — [실패 항목]

- **경계 위치**: Module A ↔ Module B
- **관련 모듈**: 
- **관찰된 증상**:
- **기대 동작**:
- **불일치 유형**: interface | schema | sequence | config | state
- **심각도**: CRITICAL | HIGH | MEDIUM | LOW
- **권장 수정 담당**: IMPL 페르소나 / 특정 모듈명

---

## Root Cause Hypotheses

> 발견된 통합 문제의 근본 원인 가설을 기술합니다.

- [HYPOTHESIS]:

---

## 결과 요약

| 항목 | 수 |
|------|---|
| 전체 시나리오 | 0 |
| PASS | 0 |
| FAIL | 0 |

**Validation 진행 가능 여부**: YES / NO (이유: )

---

## 메타데이터

| 항목 | 내용 |
|------|------|
| 작성일 | YYYY-MM-DD |
| 관련 단위 테스트 결과 | `docs/exec-plans/completed/{feature}-unit-test.md` |
| 관련 아키텍처 | `ARCHITECTURE.md` |
