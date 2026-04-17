# Coding Harness — 사용 가이드

이 하네스는 8개 페르소나로 구성된 문서 기반 LLM 코딩 파이프라인입니다.
새 기능 개발 시 아래 순서대로 각 페르소나를 호출하며 진행합니다.

---

## 전체 구조

```
harness/
├── AGENTS.md                        ← 핵심 라우팅 파일 (항상 포함)
├── ARCHITECTURE.md                  ← 모듈 레지스트리 (ALLOC이 관리)
└── docs/
    ├── PLANS.md                     ← 파이프라인 현황 대시보드
    ├── PRODUCT_SENSE.md             ← REQ 판단 기준
    ├── QUALITY_SCORE.md             ← REVIEW 품질 기준
    ├── RELIABILITY.md               ← VALID 판정 기준
    ├── SECURITY.md                  ← 전 페르소나 공통 보안 기준
    ├── DESIGN.md                    ← UX 설계 기준
    ├── FRONTEND.md                  ← 프론트엔드 구현 기준
    │
    ├── product-specs/               ← REQ 출력물
    │   ├── index.md
    │   └── _template.md
    │
    ├── exec-plans/
    │   ├── active/                  ← ALLOC 출력물 (진행 중)
    │   │   └── _template.md
    │   ├── completed/               ← UNIT/INTEG/VALID 출력물
    │   │   ├── _template-unit-test.md
    │   │   ├── _template-integ-test.md
    │   │   └── _template-validation.md
    │   └── tech-debt-tracker.md    ← REVIEW 누적 기록
    │
    ├── design-docs/                 ← UX 출력물
    │   └── _template-ux-review.md
    │
    ├── generated/
    │   └── db-schema.md             ← ALLOC이 관리하는 DB 스키마
    │
    └── references/                  ← 각 페르소나 프롬프트
        ├── persona-req.md
        ├── persona-alloc.md
        ├── persona-impl.md
        ├── persona-unit.md
        ├── persona-integ.md
        ├── persona-review.md
        ├── persona-valid.md
        └── persona-ux.md
```

---

## 새 기능 개발 절차

### Step 1 — REQ: 요구사항 분석

**LLM에 주입할 파일:**
```
AGENTS.md
docs/PRODUCT_SENSE.md
docs/SECURITY.md
docs/references/persona-req.md
```

**프롬프트 예시:**
```
[persona-req.md 내용 붙여넣기]

---

아래 요청을 분석해주세요:
{사용자 요청 내용}
```

**출력:** `docs/product-specs/{feature}.md` 생성 후 APPROVED 확인

---

### Step 2 — ALLOC: 기능 분배 설계

**LLM에 주입할 파일:**
```
AGENTS.md
ARCHITECTURE.md
docs/product-specs/{feature}.md
docs/SECURITY.md
docs/references/persona-alloc.md
```

**출력:**
- `ARCHITECTURE.md` 업데이트
- `docs/exec-plans/active/{feature}-plan.md` 생성
- `docs/generated/db-schema.md` 업데이트 (DB 변경 시)

---

### Step 3 — IMPL: 구현

**LLM에 주입할 파일:**
```
AGENTS.md
ARCHITECTURE.md
docs/exec-plans/active/{feature}-plan.md
docs/SECURITY.md
docs/references/persona-impl.md
docs/FRONTEND.md  ← 프론트엔드인 경우
docs/references/ 관련 파일
```

**출력:** 실제 코드

---

### Step 4 — UNIT: 단위 테스트

**LLM에 주입할 파일:**
```
AGENTS.md
docs/product-specs/{feature}.md
docs/SECURITY.md
docs/references/persona-unit.md
[구현 코드]
```

**출력:** `docs/exec-plans/completed/{feature}-unit-test.md`

---

### Step 5 — INTEG: 통합 테스트

**LLM에 주입할 파일:**
```
AGENTS.md
ARCHITECTURE.md
docs/exec-plans/completed/{feature}-unit-test.md
docs/SECURITY.md
docs/references/persona-integ.md
[구현 코드 전체]
```

**출력:** `docs/exec-plans/completed/{feature}-integ-test.md`

---

### Step 6 — REVIEW: 코드 품질 리뷰

**LLM에 주입할 파일:**
```
AGENTS.md
docs/QUALITY_SCORE.md
docs/SECURITY.md
docs/references/persona-review.md
[구현 코드]
```

**출력:** `docs/exec-plans/tech-debt-tracker.md` 업데이트

---

### Step 7 — VALID: 최종 검증

**LLM에 주입할 파일:**
```
AGENTS.md
docs/product-specs/{feature}.md
docs/exec-plans/completed/{feature}-unit-test.md
docs/exec-plans/completed/{feature}-integ-test.md
docs/exec-plans/tech-debt-tracker.md
docs/RELIABILITY.md
docs/SECURITY.md
docs/references/persona-valid.md
```

**출력:** `docs/exec-plans/completed/{feature}-validation.md`

---

### Step 8 — UX: UI/UX 리뷰 (프론트엔드 포함 시)

**LLM에 주입할 파일:**
```
AGENTS.md
docs/DESIGN.md
docs/FRONTEND.md
docs/product-specs/{feature}.md
docs/references/persona-ux.md
[UI 구현 코드]
```

**출력:** `docs/design-docs/{feature}-ux-review.md`

---

## 파일명 규칙

| 산출물 | 파일명 패턴 |
|------|-----------|
| 요구사항 스펙 | `docs/product-specs/{feature}.md` |
| 실행 계획 | `docs/exec-plans/active/{feature}-plan.md` |
| 단위 테스트 결과 | `docs/exec-plans/completed/{feature}-unit-test.md` |
| 통합 테스트 결과 | `docs/exec-plans/completed/{feature}-integ-test.md` |
| 검증 결과 | `docs/exec-plans/completed/{feature}-validation.md` |
| UX 리뷰 | `docs/design-docs/{feature}-ux-review.md` |

> `{feature}`는 kebab-case로 통일합니다. 예: `user-authentication`, `payment-integration`

---

## 체크리스트 — 기능 완료 기준

- [ ] `docs/product-specs/{feature}.md` — APPROVED
- [ ] `ARCHITECTURE.md` — 모듈 등록 완료
- [ ] `docs/exec-plans/active/{feature}-plan.md` — 작성 완료
- [ ] 구현 코드 — 실행 가능
- [ ] `docs/exec-plans/completed/{feature}-unit-test.md` — PASS
- [ ] `docs/exec-plans/completed/{feature}-integ-test.md` — PASS
- [ ] `docs/exec-plans/tech-debt-tracker.md` — CRITICAL/HIGH 이슈 없음
- [ ] `docs/exec-plans/completed/{feature}-validation.md` — APPROVED 또는 CONDITIONALLY APPROVED
- [ ] `docs/design-docs/{feature}-ux-review.md` — 작성 완료 (프론트 포함 시)
- [ ] `docs/PLANS.md` — 현황 업데이트
