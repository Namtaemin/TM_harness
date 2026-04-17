# Repository Harness Engineering
# Coding Harness를 Repository-Level Engine으로 승격하기 위한 구체 설계안

이 문서는 현재 저장소에 있는 문서 중심 페르소나 하네스를 실제 실행 가능한 repository-level harness engine으로 확장하기 위한 기준 설계안이다.

현재 저장소는 이미 다음을 갖고 있다:

- 페르소나 정의
- 단계별 입력/출력 규칙
- 산출물 템플릿
- 품질, 보안, 검증 기준

아직 없는 것은 다음이다:

- 저장소 전체를 스캔하고 실행 가능한 단위로 해석하는 런타임
- 단계 전이를 강제하는 상태 머신
- 컨텍스트를 자동 수집하는 계층
- 산출물을 실제 파일과 상태로 관리하는 엔진
- 실패, 재시도, 승인, 증거 추적을 다루는 orchestration layer

이 문서는 그 엔진을 어떤 구조로 만들지 구체적으로 정의한다.

---

## 1. 최종 목표

이 엔진의 목적은 다음과 같다.

1. 임의의 코드 저장소에 하네스를 부착할 수 있어야 한다.
2. 기능 단위(feature-level)로 페르소나 파이프라인을 실행할 수 있어야 한다.
3. 각 단계는 문서와 코드 산출물을 남겨야 한다.
4. 이전 단계의 완료 여부가 없으면 다음 단계로 진행할 수 없어야 한다.
5. 각 판정은 증거 기반으로 남아야 한다.
6. LLM 호출 방식이 바뀌어도 하네스 상태 모델은 유지되어야 한다.

핵심 철학은 다음 한 문장으로 정리된다.

> "Prompt collection"이 아니라 "repository-aware engineering workflow runtime"을 만든다.

---

## 2. 현재 저장소 진단

현재 저장소는 하네스 명세 관점에서 강점이 분명하다.

- `AGENTS.md`가 단계 규칙의 중심축 역할을 한다.
- `persona-*.md`가 각 페르소나의 책임과 금지사항을 분리한다.
- `_template*.md`가 산출물 구조를 표준화한다.
- `SECURITY.md`, `QUALITY_SCORE.md`, `RELIABILITY.md`가 공통 판정 기준을 제공한다.

하지만 engine 관점에서는 세 가지 공백이 있다.

### 2.1 문서 구조와 실제 파일 구조가 어긋남

문서들은 `docs/...` 구조를 전제로 하지만 실제 저장소는 루트에 파일이 놓여 있다.

예:

- 현재 참조: `docs/PRODUCT_SENSE.md`
- 실제 위치: `PRODUCT_SENSE.md`

이 상태에서는 사람은 해석 가능하지만 엔진은 경로 해석 규칙 없이는 안정적으로 동작하기 어렵다.

### 2.2 상태 저장소가 없음

현재는 파일이 생겼는지 여부만으로 상태를 추측해야 한다.

이 방식의 문제:

- APPROVED 여부를 구조적으로 검사하기 어렵다
- 실패/재시도/보류 상태를 추적하기 어렵다
- 여러 feature를 동시에 운영하기 어렵다

### 2.3 실행 책임이 사람에게 과도하게 남아 있음

현재는 사람이 다음을 직접 해야 한다.

- 어떤 파일을 읽을지 선택
- 어떤 페르소나를 실행할지 결정
- 출력 파일 경로를 정리
- 다음 단계 가능 여부를 수동 판단

repository-level engine은 이 결정을 코드가 맡아야 한다.

---

## 3. 제안하는 엔진의 큰 구조

엔진은 아래 7개 계층으로 구성한다.

1. Repository Contract Layer
2. Workflow State Machine
3. Context Assembly Layer
4. Persona Execution Layer
5. Artifact & Evidence Store
6. Policy & Gate Layer
7. CLI / Automation Interface

각 계층은 서로 분리되어야 하며, 특히 "LLM 호출"과 "상태 전이"는 반드시 분리한다.

---

## 4. Repository Contract Layer

이 계층은 "이 저장소가 하네스에 어떻게 연결되는가"를 정의한다.

### 4.1 핵심 개념

저장소마다 다음이 달라질 수 있다.

- 문서 기준 디렉터리
- 코드 기준 디렉터리
- 테스트 실행 명령
- 아키텍처 파일 위치
- 템플릿 위치
- 프론트엔드 유무
- DB schema 문서 위치

이 차이를 흡수하기 위해 루트에 `harness.yaml`을 둔다.

### 4.2 제안하는 `harness.yaml`

```yaml
version: 1

repo:
  name: coding_harness
  default_feature_slug_style: kebab-case

paths:
  agents: AGENTS.md
  architecture: ARCHITECTURE.md
  plans_dashboard: PLANS.md
  security: SECURITY.md
  reliability: RELIABILITY.md
  product_sense: PRODUCT_SENSE.md
  quality_score: QUALITY_SCORE.md
  frontend: FRONTEND.md
  design: DESIGN.md
  tech_debt: tech-debt-tracker.md

  personas:
    req: persona-req.md
    alloc: persona-alloc.md
    impl: persona-impl.md
    unit: persona-unit.md
    integ: persona-integ.md
    review: persona-review.md
    valid: persona-valid.md
    ux: persona-ux.md

  templates:
    spec: _template.md
    exec_plan: mnt/user-data/outputs/harness/docs/exec-plans/active/_template.md
    unit_report: _template-unit-test.md
    integ_report: _template-integ-test.md
    validation_report: _template-validation.md
    ux_review: _template-ux-review.md

artifacts:
  root: .harness
  feature_specs_dir: .harness/artifacts/product-specs
  active_plans_dir: .harness/artifacts/exec-plans/active
  completed_plans_dir: .harness/artifacts/exec-plans/completed
  ux_reviews_dir: .harness/artifacts/design-docs

runtime:
  language: python
  entrypoint: python -m harness

testing:
  unit_command: null
  integration_command: null

llm:
  context_common:
    - AGENTS.md
    - SECURITY.md
    - RELIABILITY.md
```

### 4.3 왜 별도 artifact root를 두는가

현재 루트 파일들을 바로 이동시키면 기존 작업물을 흔들 수 있다.

그래서 1차 설계는:

- 기존 문서는 그대로 유지
- 실제 실행 산출물은 `.harness/` 아래로 모은다
- 필요하면 2차 마이그레이션에서 `docs/` 정규 구조로 이동

이 접근이 더 안전하다.

---

## 5. Workflow State Machine

repository-level harness의 핵심은 페르소나 프롬프트가 아니라 상태 머신이다.

### 5.1 Feature 상태 모델

각 feature는 아래 상태를 가진다.

```text
IDEA
  -> REQ_DRAFTED
  -> REQ_APPROVED
  -> ALLOC_PLANNED
  -> IMPL_IN_PROGRESS
  -> IMPL_COMPLETED
  -> UNIT_TESTED
  -> INTEG_TESTED
  -> REVIEWED
  -> VALIDATED
  -> UX_REVIEWED   (optional branch)
  -> DONE
```

실패 또는 보류를 위해 보조 상태도 필요하다.

```text
BLOCKED
FAILED
NEEDS_APPROVAL
NEEDS_REWORK
ARCHIVED
```

### 5.2 단계 전이 규칙

| 현재 상태 | 허용 전이 | 조건 |
|------|---------|------|
| IDEA | REQ_DRAFTED | 사용자 요청이 등록됨 |
| REQ_DRAFTED | REQ_APPROVED | 스펙 문서 존재 + 상태가 APPROVED |
| REQ_APPROVED | ALLOC_PLANNED | 실행 계획 파일 생성 완료 |
| ALLOC_PLANNED | IMPL_IN_PROGRESS | 구현 대상 범위 잠금 |
| IMPL_IN_PROGRESS | IMPL_COMPLETED | 코드 변경 존재 + 구현 로그 기록 |
| IMPL_COMPLETED | UNIT_TESTED | 단위 테스트 보고서 작성 |
| UNIT_TESTED | INTEG_TESTED | 통합 테스트 보고서 작성 |
| INTEG_TESTED | REVIEWED | 리뷰 결과 작성 + 기술 부채 기록 반영 |
| REVIEWED | VALIDATED | validation 보고서 작성 |
| VALIDATED | DONE | 최종 판정이 APPROVED 또는 CONDITIONALLY APPROVED |

### 5.3 강제해야 할 규칙

- `REQ_APPROVED` 없이 `ALLOC` 실행 금지
- `ALLOC_PLANNED` 없이 `IMPL` 실행 금지
- `UNIT_TESTED` 없이 `INTEG` 실행 금지
- `REVIEWED` 없이 `VALID` 실행 금지
- `VALIDATED` 전에 `DONE` 선언 금지
- `UX`는 프론트엔드 feature일 때만 optional parallel branch로 허용

---

## 6. 상태 저장소 설계

파일 존재 여부만으로 상태를 판단하지 않고, feature별 메타데이터 파일을 둔다.

### 6.1 위치

`/.harness/state/features/{feature}.json`

### 6.2 예시

```json
{
  "feature": "repository-harness-engine",
  "title": "Repository Harness Engine MVP",
  "status": "ALLOC_PLANNED",
  "frontend_required": false,
  "created_at": "2026-04-17T10:30:00+09:00",
  "updated_at": "2026-04-17T11:05:00+09:00",
  "artifacts": {
    "spec": ".harness/artifacts/product-specs/repository-harness-engine.md",
    "exec_plan": ".harness/artifacts/exec-plans/active/repository-harness-engine-plan.md",
    "unit_report": null,
    "integ_report": null,
    "validation_report": null,
    "ux_review": null
  },
  "gates": {
    "req_approved": true,
    "impl_scope_locked": true,
    "unit_passed": false,
    "integ_passed": false,
    "review_has_blockers": false
  },
  "owners": {
    "current_persona": "ALLOC"
  },
  "history": [
    {
      "from": "REQ_DRAFTED",
      "to": "REQ_APPROVED",
      "at": "2026-04-17T10:45:00+09:00",
      "reason": "Spec approved"
    }
  ]
}
```

### 6.3 왜 JSON 기반인가

- diff 친화적이다
- 사람이 읽기 쉽다
- 엔진 구현이 단순하다
- 외부 DB 없이도 repository-local 상태 관리가 가능하다

추후 다중 사용자 협업이 커지면 SQLite로 확장할 수 있다.

---

## 7. Context Assembly Layer

이 계층은 각 페르소나 실행에 필요한 컨텍스트를 자동으로 묶는다.

사람이 매번 "무슨 파일을 넣어야 하지?"를 고민하게 하면 엔진이 아니다.

### 7.1 입력

- persona
- feature slug
- repository contract
- feature state
- 변경 대상 파일 후보

### 7.2 출력

- system context bundle
- required document bundle
- code context bundle
- task prompt

### 7.3 페르소나별 컨텍스트 규칙

#### REQ

- `AGENTS.md`
- `PRODUCT_SENSE.md`
- `SECURITY.md`
- `RELIABILITY.md`
- `persona-req.md`
- 사용자 요청 본문

#### ALLOC

- `AGENTS.md`
- `ARCHITECTURE.md`
- `SECURITY.md`
- `RELIABILITY.md`
- `persona-alloc.md`
- feature spec

#### IMPL

- `AGENTS.md`
- `ARCHITECTURE.md`
- `SECURITY.md`
- `RELIABILITY.md`
- `persona-impl.md`
- active exec plan
- 관련 코드 파일
- 필요 시 `FRONTEND.md`

#### UNIT / INTEG / REVIEW / VALID / UX

현재 문서의 규칙을 그대로 기계 규칙으로 옮기되, 엔진은 다음을 추가해야 한다.

- feature와 관련 없는 파일은 자동 제외
- 최대 컨텍스트 크기를 넘으면 우선순위 기반으로 축약
- 이전 단계 산출물 요약본을 함께 생성 가능

### 7.4 관련 코드 선택 방식

MVP에서는 다음 방식으로 시작한다.

1. exec plan의 `파일 위치 제안` 섹션 읽기
2. feature state에 연결된 touched files 읽기
3. 최근 변경 파일 우선순위 반영

추후에는 semantic search를 붙일 수 있다.

---

## 8. Persona Execution Layer

이 계층은 실제 페르소나 실행을 추상화한다.

핵심 원칙:

- 상태 전이 로직과 LLM 호출 로직을 분리한다
- persona는 플러그인처럼 교체 가능해야 한다

### 8.1 인터페이스

```text
PersonaExecutor.execute(
  persona,
  feature,
  context_bundle,
  output_target
) -> PersonaRunResult
```

### 8.2 `PersonaRunResult`

반환값은 최소한 아래를 포함한다.

- generated_artifacts
- summary
- warnings
- blockers
- evidence
- proposed_state_transition

### 8.3 실행 단위

한 번의 실행은 아래 5단계로 나뉜다.

1. preflight gate check
2. context assemble
3. persona execution
4. artifact validation
5. state transition commit

artifact validation 없이 바로 상태를 올리면 안 된다.

---

## 9. Artifact & Evidence Store

이 계층은 생성물과 근거를 분리해서 저장한다.

### 9.1 Artifact

사람이 읽는 산출물이다.

예:

- spec markdown
- exec plan markdown
- unit report markdown
- integ report markdown
- validation markdown
- ux review markdown

### 9.2 Evidence

판정 근거를 담는 구조 데이터다.

예:

- 어떤 파일을 읽었는가
- 어떤 테스트 명령을 실행했는가
- 어떤 산출물이 사용되었는가
- 어떤 이슈가 blocker였는가

### 9.3 위치

```text
.harness/
  artifacts/
  evidence/
  state/
  logs/
```

예시:

```text
.harness/evidence/repository-harness-engine/valid-2026-04-17T1110.json
```

### 9.4 Evidence JSON 예시

```json
{
  "feature": "repository-harness-engine",
  "persona": "VALID",
  "read_files": [
    "AGENTS.md",
    "ARCHITECTURE.md",
    ".harness/artifacts/product-specs/repository-harness-engine.md"
  ],
  "artifacts_used": [
    "spec",
    "exec_plan",
    "unit_report",
    "integ_report"
  ],
  "test_commands": [],
  "blocking_findings": [],
  "decision": "CONDITIONALLY_APPROVED"
}
```

---

## 10. Policy & Gate Layer

이 계층은 "실행해도 되는가"와 "완료로 간주해도 되는가"를 판정한다.

### 10.1 Gate 종류

- prerequisite gate
- artifact completeness gate
- approval gate
- blocker gate
- policy gate

### 10.2 예시

#### REQ approval gate

- spec 파일 존재
- 상태 섹션 존재
- `# 상태: APPROVED` 또는 등가 메타데이터 확인

#### UNIT completion gate

- unit report 존재
- FAIL 항목이 있으면 severity 기록 존재
- `통합 테스트 진행 가능 여부`가 구조적으로 파싱 가능

#### VALID completion gate

- validation report 존재
- 최종 판정 존재
- 판정 근거 존재
- unresolved CRITICAL blocker가 있으면 `APPROVED` 금지

### 10.3 Gate 실패 처리

gate 실패는 즉시 state transition을 막고 feature를 아래 중 하나로 둔다.

- `BLOCKED`
- `NEEDS_APPROVAL`
- `NEEDS_REWORK`

---

## 11. Repository Scanner

repository-level engine이라면 코드 저장소를 읽을 수 있어야 한다.

### 11.1 Scanner 책임

- 코드 디렉터리 탐색
- 테스트 파일 탐색
- 아키텍처 관련 파일 탐색
- feature 관련 파일 후보 추천
- 변경 파일 목록 수집

### 11.2 MVP 규칙

아직 semantic understanding 없이도 아래는 할 수 있다.

- 파일명 기반 탐색
- 디렉터리 패턴 기반 탐색
- 최근 수정 시간 기반 후보 정렬
- exec plan의 `파일 위치 제안` 매칭

### 11.3 고도화 방향

- import graph 추적
- symbol reference 추적
- feature-to-file linkage scoring
- test impact analysis

---

## 12. CLI Surface

엔진은 사람과 자동화가 모두 쓰기 쉬워야 한다.

그래서 첫 인터페이스는 CLI로 잡는 것이 좋다.

### 12.1 제안 명령

```text
harness init
harness doctor
harness feature create <feature-slug>
harness feature status <feature-slug>
harness feature list
harness run req <feature-slug> --from-request request.md
harness run alloc <feature-slug>
harness run impl <feature-slug>
harness run unit <feature-slug>
harness run integ <feature-slug>
harness run review <feature-slug>
harness run valid <feature-slug>
harness run ux <feature-slug>
harness promote <feature-slug> --to req-approved
harness evidence show <feature-slug>
harness dashboard rebuild
```

### 12.2 핵심 명령 설명

#### `harness init`

- `harness.yaml` 생성
- `.harness/` 구조 생성
- 현재 루트 문서와 매핑 관계 초기화

#### `harness doctor`

- 필수 파일 존재 여부 검사
- 경로 불일치 검사
- 템플릿 누락 검사
- 상태 파일 무결성 검사

#### `harness feature create`

- feature state 파일 생성
- spec 초안 위치 예약
- dashboard row 생성

#### `harness run <persona>`

- gate 검사
- 컨텍스트 조립
- persona 실행
- 산출물 저장
- 검증
- 상태 갱신

---

## 13. 내부 모듈 설계

Python 기준으로 아래 패키지 구성을 제안한다.

```text
harness/
  __init__.py
  __main__.py
  cli.py
  config.py
  contracts.py
  scanner.py
  context/
    assembler.py
    selectors.py
    summarizer.py
  personas/
    base.py
    req.py
    alloc.py
    impl.py
    unit.py
    integ.py
    review.py
    valid.py
    ux.py
  workflow/
    states.py
    transitions.py
    gates.py
    engine.py
  artifacts/
    manager.py
    templates.py
    validators.py
  evidence/
    recorder.py
  dashboard/
    plans.py
  utils/
    files.py
    slug.py
    time.py
```

### 13.1 모듈별 역할

- `config.py`: `harness.yaml` 로드 및 path resolution
- `contracts.py`: repository contract 정의
- `scanner.py`: 저장소 파일 탐색과 관련 파일 추론
- `context/assembler.py`: persona별 컨텍스트 묶음 생성
- `personas/*`: 페르소나 실행 어댑터
- `workflow/engine.py`: 전이 오케스트레이션
- `workflow/gates.py`: 전이 가능 여부 검사
- `artifacts/manager.py`: 산출물 생성 및 위치 관리
- `artifacts/validators.py`: 템플릿 필수 섹션 검사
- `evidence/recorder.py`: 증거 로그 생성
- `dashboard/plans.py`: `PLANS.md` 재생성

---

## 14. PLANS Dashboard의 역할 재정의

현재 `PLANS.md`는 사람이 수동 관리하는 현황판에 가깝다.

엔진 도입 후에는 이 파일을 "source of truth"로 두지 않고, state store로부터 재생성되는 파생 산출물로 다루는 것이 좋다.

즉:

- 진실의 원본: `.harness/state/features/*.json`
- 사람이 보는 요약판: `PLANS.md`

이렇게 해야 상태 충돌이 줄어든다.

---

## 15. 현재 저장소에 대한 구체 적용안

이 저장소 기준으로는 바로 아래 구조를 추가하는 것이 좋다.

```text
coding_harness/
  AGENTS.md
  ARCHITECTURE.md
  ...
  harness.yaml
  REPOSITORY_HARNESS_ENGINEERING.md
  .harness/
    artifacts/
      product-specs/
      exec-plans/
        active/
        completed/
      design-docs/
    evidence/
    logs/
    state/
      features/
```

### 15.1 왜 `docs/`를 바로 만들지 않았는가

당장 문서를 전부 옮기면:

- 기존 참조가 깨질 수 있고
- 아직 엔진이 없어서 migration 이점이 작고
- 사용 중인 문서 흐름을 불필요하게 흔든다

따라서 1차 목표는 "실행 엔진 추가", 2차 목표는 "문서 구조 정규화"가 적절하다.

---

## 16. MVP 범위

첫 번째 구현은 욕심내지 말고 아래만 완성해도 충분하다.

### MVP 포함

- `harness.yaml`
- `.harness/` 상태 저장소
- feature 생성
- REQ / ALLOC / VALID 상태 전이
- artifact path management
- `PLANS.md` 자동 재생성
- doctor 명령

### MVP 제외

- 완전 자동 LLM 호출
- semantic code retrieval
- 병렬 feature scheduling
- PR 자동 생성
- 다중 사용자 락 관리

즉, 첫 MVP는 "문서형 하네스가 실제 엔진으로 작동하기 시작하는 최소선"을 만든다.

---

## 17. Phase별 구현 로드맵

### Phase 1 — Repository Contract 정립

- `harness.yaml` 도입
- `.harness/` 디렉터리 도입
- 상태 파일 스키마 정의
- `doctor` 구현

완료 기준:

- 저장소가 하네스 실행 가능 상태인지 기계적으로 판정 가능

### Phase 2 — State Machine 구현

- feature create/status/list
- 상태 전이 규칙 구현
- gate 검사 구현

완료 기준:

- feature별 파이프라인 진행 상태를 엔진이 알고 있음

### Phase 3 — Artifact Engine 구현

- 템플릿 기반 산출물 생성
- artifact validator 구현
- `PLANS.md` 재생성

완료 기준:

- 사람이 손으로 복붙하지 않아도 산출물 구조가 정돈됨

### Phase 4 — Persona Runtime 연결

- REQ/ALLOC/VALID 우선 연결
- 이후 IMPL/UNIT/INTEG/REVIEW/UX 확장

완료 기준:

- 일부 단계라도 엔진 명령 하나로 실행 가능

### Phase 5 — Repository Intelligence 고도화

- 관련 파일 선택 개선
- 코드/테스트 영향 분석
- evidence 확장

완료 기준:

- repository-aware라는 이름이 어울리는 수준의 문맥 수집 가능

---

## 18. 주요 설계 결정

### 결정 1: 엔진 구현 언어는 Python을 우선 제안

이유:

- 파일 시스템 처리와 Markdown/JSON/YAML 다루기가 쉽다
- Windows 환경에서 빠르게 MVP를 만들 수 있다
- 외부 툴 통합과 subprocess 실행이 단순하다

### 결정 2: 상태 저장은 파일 기반 JSON으로 시작

이유:

- 이 저장소는 아직 단일 사용 시나리오에 가깝다
- Git diff와 사람이 직접 읽는 흐름에 잘 맞는다
- SQLite는 2차 고도화 때 충분하다

### 결정 3: 기존 루트 문서는 유지하고 `.harness`에 실행 산출물 적재

이유:

- 현재 작업물을 깨지 않고 엔진을 붙일 수 있다
- migration보다 runtime 추가를 먼저 할 수 있다

### 결정 4: `PLANS.md`는 파생 산출물로 전환

이유:

- 수동 갱신은 오래 버티지 못한다
- 엔진의 state store가 단일 진실 원본이어야 한다

---

## 19. 오픈 이슈

아래는 구현 전에 확정이 필요한 항목이다.

1. 산출물 최종 위치를 `.harness/`로 고정할지, 나중에 `docs/`로 승격할지
2. `REQ_APPROVED`를 사람이 승인할지, 엔진이 메타데이터로만 처리할지
3. IMPL 단계에서 실제 LLM 코드 작성까지 자동화할지, 우선 사람 보조형으로 갈지
4. REVIEW/VALID의 blocker 정책을 얼마나 엄격하게 걸지
5. 하나의 feature가 여러 하위 모듈로 쪼개질 때 상태를 feature 단위만 볼지 task 단위까지 내려갈지

---

## 20. 다음 구현 추천 순서

지금 이 저장소에서 바로 시작한다면 순서는 아래가 가장 안정적이다.

1. `harness.yaml` 추가
2. `.harness/` 상태/산출물 구조 생성
3. Python CLI 스캐폴딩 추가
4. `doctor`, `feature create`, `feature status` 구현
5. `PLANS.md` 자동 생성기 구현
6. REQ와 ALLOC 단계부터 stateful execution 연결

이 순서로 가면, 문서 자산을 버리지 않고 엔진으로 자연스럽게 진화시킬 수 있다.

---

## 21. 한 문장 결론

이 저장소의 다음 단계는 페르소나 문서를 더 늘리는 것이 아니라, "repository contract + state machine + artifact manager + context assembler" 네 축을 가진 실제 실행 엔진을 붙이는 것이다.
