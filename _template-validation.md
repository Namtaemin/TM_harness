# [기능명] — Validation Report
# 작성 페르소나: VALID (Validation)

---

## Validation Summary

> 이 검증이 무엇을 대상으로 하는지, 어떤 증거를 검토했는지 한 단락으로 요약합니다.

---

## Requirement Coverage

| 요구사항 ID | 내용 | 구현 여부 | 테스트 여부 | 비고 |
|-----------|------|---------|-----------|------|
| FR-01 | | ✅ / ❌ / ⚠️ | ✅ / ❌ / ⚠️ | |
| FR-02 | | | | |
| NFR-01 | | | | |

> ✅ 완료 / ❌ 미완료 / ⚠️ 부분 완료

---

## Missing or Partial Items

> 미완성이거나 부분적으로만 구현된 항목을 명시합니다.

- [MISSING]:
- [PARTIAL]:

---

## Evidence Considered

> 검증에 사용된 산출물 목록입니다.

- [ ] `docs/product-specs/{feature}.md` — 원본 스펙
- [ ] `docs/exec-plans/active/{feature}-plan.md` — 구현 계획
- [ ] `docs/exec-plans/completed/{feature}-unit-test.md` — 단위 테스트 결과
- [ ] `docs/exec-plans/completed/{feature}-integ-test.md` — 통합 테스트 결과
- [ ] `docs/exec-plans/tech-debt-tracker.md` — 기술 부채 현황
- [ ] 구현 코드 직접 검토

---

## Residual Risks

> 현재 알려진 미해결 리스크입니다.

| 리스크 | 심각도 | 완화 방법 |
|------|------|---------|
| | | |

---

## Release Recommendation

> 배포 또는 다음 단계 진행에 대한 권고입니다.

```
[ 여기에 구체적인 권고 사항을 기술합니다 ]
```

---

## Final Verdict

```
APPROVED              — 모든 요구사항 충족, 즉시 배포 가능
CONDITIONALLY APPROVED — 경미한 미완성 항목 존재, 조건부 진행 가능
REWORK REQUIRED       — 주요 항목 미완성, 재작업 후 재검증 필요
REJECTED              — 핵심 요구사항 불충족, 전면 재설계 필요
```

**판정**: `APPROVED` / `CONDITIONALLY APPROVED` / `REWORK REQUIRED` / `REJECTED`

**판정 근거**:

---

## 메타데이터

| 항목 | 내용 |
|------|------|
| 검증일 | YYYY-MM-DD |
| 관련 스펙 | `docs/product-specs/{feature}.md` |
| 단위 테스트 결과 | `docs/exec-plans/completed/{feature}-unit-test.md` |
| 통합 테스트 결과 | `docs/exec-plans/completed/{feature}-integ-test.md` |
