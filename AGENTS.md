# AGENTS.md
# Coding Harness — Persona Routing & Execution Rules

이 파일은 코딩 하네스의 핵심 라우팅 파일입니다.
LLM에게 컨텍스트를 주입할 때 항상 이 파일을 먼저 포함시켜야 합니다.

---

## 페르소나 개요

이 하네스는 8개의 독립 페르소나로 구성됩니다.
각 페르소나는 명확한 입력과 출력을 가지며, 이전 단계의 출력이 다음 단계의 입력이 됩니다.

| # | 페르소나 | 약칭 | 역할 한 줄 요약 |
|---|---------|------|--------------|
| 1 | Requirements Analysis | `REQ` | 자연어 요청 → 구조화된 기술 스펙 |
| 2 | Feature Allocation | `ALLOC` | 스펙 → 모듈 책임 분배 계획 |
| 3 | Detailed Feature Implementation | `IMPL` | 계획 → 실제 프로덕션 코드 |
| 4 | Modular Code Behavior Tester | `UNIT` | 모듈 단위 테스트 및 검증 |
| 5 | Code Integration Tester | `INTEG` | 모듈 간 통합 테스트 |
| 6 | Code Quality Review | `REVIEW` | 코드 품질, 유지보수성, 구조 검토 |
| 7 | Validation | `VALID` | 요구사항 대비 최종 검증 및 승인 판정 |
| 8 | UI/UX | `UX` | 인터페이스 및 사용자 경험 검토 |

---

## 실행 흐름

```
[사용자 요청]
      ↓
[1. REQ] → docs/product-specs/{feature}.md
      ↓
[2. ALLOC] → ARCHITECTURE.md + docs/exec-plans/active/{feature}-plan.md
      ↓
[3. IMPL] → 실제 코드 작성
      ↓
[4. UNIT] → 단위 테스트 결과 → docs/exec-plans/completed/{feature}-unit-test.md
      ↓
[5. INTEG] → 통합 테스트 결과 → docs/exec-plans/completed/{feature}-integ-test.md
      ↓
[6. REVIEW] → docs/exec-plans/tech-debt-tracker.md 업데이트
      ↓
[7. VALID] → docs/exec-plans/completed/{feature}-validation.md
      ↓ (프론트엔드 포함 시)
[8. UX] → docs/design-docs/{feature}-ux-review.md
```

---

## 페르소나 트리거 조건

### REQ — Requirements Analysis
- **트리거**: 새로운 기능 요청, 버그 리포트, 변경 요청이 자연어로 들어올 때
- **입력**: 자연어 요청 텍스트
- **출력 위치**: `docs/product-specs/{feature-name}.md`
- **다음 단계 조건**: 스펙 문서가 완성되고 검토자가 승인했을 때

### ALLOC — Feature Allocation
- **트리거**: `docs/product-specs/`에 승인된 스펙 문서가 존재할 때
- **입력**: `docs/product-specs/{feature}.md` + `ARCHITECTURE.md`(기존 아키텍처 참조)
- **출력 위치**: `ARCHITECTURE.md` 업데이트 + `docs/exec-plans/active/{feature}-plan.md`
- **다음 단계 조건**: 모듈 분리 계획이 명확히 정의되었을 때

### IMPL — Detailed Feature Implementation
- **트리거**: `docs/exec-plans/active/`에 실행 계획이 존재할 때
- **입력**: `docs/exec-plans/active/{feature}-plan.md` + `ARCHITECTURE.md` + `docs/references/`
- **출력 위치**: 실제 코드 파일 (프로젝트 구조에 따름)
- **다음 단계 조건**: 코드가 실행 가능한 상태일 때

### UNIT — Modular Code Behavior Tester
- **트리거**: IMPL 완료 후
- **입력**: 구현 코드 + `docs/product-specs/{feature}.md`
- **출력 위치**: `docs/exec-plans/completed/{feature}-unit-test.md`
- **다음 단계 조건**: 모든 단위 테스트가 통과했을 때 (또는 실패 항목이 문서화되었을 때)

### INTEG — Code Integration Tester
- **트리거**: UNIT 완료 후
- **입력**: 구현 코드 전체 + `ARCHITECTURE.md` + 단위 테스트 결과
- **출력 위치**: `docs/exec-plans/completed/{feature}-integ-test.md`
- **다음 단계 조건**: 통합 테스트 시나리오가 모두 실행되었을 때

### REVIEW — Code Quality Review
- **트리거**: INTEG 완료 후 또는 PR 생성 시
- **입력**: 구현 코드 전체 + `docs/QUALITY_SCORE.md`
- **출력 위치**: `docs/exec-plans/tech-debt-tracker.md` 업데이트
- **다음 단계 조건**: 리뷰 항목이 모두 기록되었을 때

### VALID — Validation
- **트리거**: REVIEW 완료 후
- **입력**: 전체 산출물 (스펙 + 코드 + 테스트 결과 + 리뷰)
- **출력 위치**: `docs/exec-plans/completed/{feature}-validation.md`
- **다음 단계 조건**: 최종 판정 산출 (Approved / Conditionally Approved / Rework Required / Rejected)

### UX — UI/UX Persona
- **트리거**: 프론트엔드 구현이 포함된 경우, IMPL 완료 후 병렬 실행 가능
- **입력**: `docs/FRONTEND.md` + `docs/DESIGN.md` + 구현된 UI 코드
- **출력 위치**: `docs/design-docs/{feature}-ux-review.md`
- **다음 단계 조건**: UX 검토 항목이 모두 기록되었을 때

---

## 컨텍스트 주입 규칙

각 페르소나를 LLM에 호출할 때 포함해야 할 파일 목록:

```
모든 페르소나 공통:
  - AGENTS.md (이 파일)
  - docs/SECURITY.md
  - docs/RELIABILITY.md

REQ:
  - docs/PRODUCT_SENSE.md

ALLOC:
  - docs/product-specs/{feature}.md
  - ARCHITECTURE.md

IMPL:
  - docs/exec-plans/active/{feature}-plan.md
  - ARCHITECTURE.md
  - docs/references/ (관련 파일)
  - docs/FRONTEND.md (프론트엔드인 경우)

UNIT / INTEG:
  - 구현 코드
  - docs/product-specs/{feature}.md

REVIEW:
  - 구현 코드
  - docs/QUALITY_SCORE.md

VALID:
  - docs/product-specs/{feature}.md
  - docs/exec-plans/completed/ (해당 feature 전체)
  - docs/exec-plans/tech-debt-tracker.md

UX:
  - docs/DESIGN.md
  - docs/FRONTEND.md
  - UI 구현 코드
```

---

## 앱 산출물 규칙

사용자에게 직접 실행 가능한 웹 앱, 로컬 툴, 대시보드, 내부 운영 화면을 생성하는 경우 IMPL 페르소나는 아래 규칙을 따른다.

- 앱 산출물은 루트 `app/` 디렉터리 아래에 생성한다
- 디렉터리명은 `app/{YYYYMMDD-HHMM}-{app-name}/` 형식을 따른다
- `{app-name}`은 kebab-case를 사용한다
- 각 앱 디렉터리에는 최소한 아래 파일이 있어야 한다
  - `APP_INFO.json` — 생성 시각, 앱 이름, 실행 방법, 목적
  - `README.md` — 실행 방법, UI 설명, 데이터 저장 위치
  - 실행 진입점 — `run.py`, `start.ps1`, 또는 동등한 파일
- 루트에는 사용자가 쉽게 실행할 수 있는 바로가기 스크립트를 둘 수 있다
- UI가 포함된 산출물은 "실행 가능한 상태"와 "실행 방법 문서화"가 완료되어야 IMPL 완료로 본다

예시:

```text
app/
  20260417-0323-gpu-server-reservation-board/
    APP_INFO.json
    README.md
    run.py
    start.ps1
    ...
```

---

## 페르소나 프롬프트 파일 위치

각 페르소나의 상세 프롬프트는 아래 파일을 참조하세요:

| 페르소나 | 프롬프트 파일 |
|---------|------------|
| REQ | `docs/references/persona-req.md` |
| ALLOC | `docs/references/persona-alloc.md` |
| IMPL | `docs/references/persona-impl.md` |
| UNIT | `docs/references/persona-unit.md` |
| INTEG | `docs/references/persona-integ.md` |
| REVIEW | `docs/references/persona-review.md` |
| VALID | `docs/references/persona-valid.md` |
| UX | `docs/references/persona-ux.md` |

---

## 금지 사항

- 어떤 페르소나도 이전 단계가 완료되지 않은 상태에서 실행하지 않는다
- REQ는 코드를 작성하지 않는다
- ALLOC은 구현 코드를 작성하지 않는다
- IMPL은 할당된 범위 밖의 코드를 변경하지 않는다
- REVIEW는 전체 구조를 재설계하지 않는다
- VALID는 제공되지 않은 증거를 발명하지 않는다
