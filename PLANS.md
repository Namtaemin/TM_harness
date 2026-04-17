# PLANS.md
# Feature Planning Dashboard

이 파일은 전체 기능의 개발 파이프라인 현황을 한눈에 볼 수 있는 대시보드입니다.
각 기능이 파이프라인의 어느 단계에 있는지 추적합니다.

---

## 파이프라인 현황

| 기능명 | 스펙 | 설계 | 구현 | 단위테스트 | 통합테스트 | 리뷰 | 검증 | UX | 상태 |
|------|------|------|------|---------|---------|------|------|------|------|
| _(예시)_ | ✅ | ✅ | 🔄 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | IN_PROGRESS |

> ✅ 완료 / 🔄 진행 중 / ❌ 실패/블로킹 / ⬜ 미시작

---

## 단계별 상태 정의

| 단계 | 페르소나 | 완료 조건 |
|------|---------|---------|
| 스펙 | REQ | `docs/product-specs/{feature}.md` APPROVED 상태 |
| 설계 | ALLOC | `docs/exec-plans/active/{feature}-plan.md` 생성 + `ARCHITECTURE.md` 업데이트 |
| 구현 | IMPL | 코드 완성 및 실행 가능 |
| 단위테스트 | UNIT | `docs/exec-plans/completed/{feature}-unit-test.md` 작성 |
| 통합테스트 | INTEG | `docs/exec-plans/completed/{feature}-integ-test.md` 작성 |
| 리뷰 | REVIEW | `tech-debt-tracker.md` 업데이트 완료 |
| 검증 | VALID | `docs/exec-plans/completed/{feature}-validation.md` 판정 완료 |
| UX | UX | `docs/design-docs/{feature}-ux-review.md` 작성 (프론트엔드 포함 시) |

---

## 블로킹 이슈

> 현재 파이프라인을 막고 있는 이슈를 기록합니다.

| 기능명 | 단계 | 블로킹 이유 | 담당 |
|------|------|-----------|------|
| - | - | - | - |

---

## 완료된 기능

| 기능명 | 완료일 | 최종 판정 | 검증 문서 |
|------|------|---------|---------|
| - | - | - | - |
