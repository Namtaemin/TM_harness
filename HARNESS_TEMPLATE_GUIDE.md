# Harness Template Guide

이 문서는 현재 저장소를 "어떤 프로젝트에도 적용 가능한 하네스 프레임워크 템플릿"으로 사용하는 방법을 설명한다.

---

## 1. 무엇이 추가되었는가

이번 변경으로 이 저장소는 두 가지 역할을 동시에 수행한다.

1. 현재 하네스 설계 및 실험 저장소
2. 다른 저장소에 설치 가능한 reusable harness template source

이를 위해 아래 파일이 추가되었다.

- `template-manifest.json`
- `templates/harness.yaml.template`
- `templates/product-specs-index.md.template`
- `templates/db-schema.md.template`
- `templates/app-outputs-readme.md.template`
- `scripts/bootstrap_harness.py`

---

## 2. 템플릿을 다른 저장소에 설치하는 방법

다른 프로젝트 루트에 하네스를 설치하려면 아래 명령을 사용한다.

```bash
python scripts/bootstrap_harness.py --target /path/to/target-repo
```

Windows 예시:

```powershell
python .\scripts\bootstrap_harness.py --target C:\work\my-project
```

옵션:

- `--repo-name`: 대상 저장소 이름을 직접 지정
- `--dry-run`: 실제 파일 생성 없이 설치 대상 목록만 확인
- `--force`: 이미 존재하는 파일을 덮어씀

예시:

```powershell
python .\scripts\bootstrap_harness.py --target C:\work\billing-api --repo-name billing-api
python .\scripts\bootstrap_harness.py --target C:\work\billing-api --dry-run
python .\scripts\bootstrap_harness.py --target C:\work\billing-api --force
```

---

## 3. 설치 후 생성되는 구조

부트스트랩 스크립트는 대상 저장소에 아래 구조를 생성한다.

```text
target-repo/
  AGENTS.md
  ARCHITECTURE.md
  harness.yaml
  app/
    README.md
  docs/
    PLANS.md
    PRODUCT_SENSE.md
    QUALITY_SCORE.md
    RELIABILITY.md
    SECURITY.md
    DESIGN.md
    FRONTEND.md
    product-specs/
      _template.md
      index.md
    exec-plans/
      active/
        _template.md
      completed/
        _template-unit-test.md
        _template-integ-test.md
        _template-validation.md
      tech-debt-tracker.md
    design-docs/
      _template-ux-review.md
    generated/
      db-schema.md
    references/
      persona-req.md
      persona-alloc.md
      persona-impl.md
      persona-unit.md
      persona-integ.md
      persona-review.md
      persona-valid.md
      persona-ux.md
  .harness/
    artifacts/
    evidence/
    logs/
    state/
```

즉, 현재 저장소의 문서 자산을 재사용하되 대상 저장소에는 더 일관적인 `docs/` 중심 구조로 설치한다.
앱 산출물이 필요한 경우에는 `app/` 아래에 시간+이름 규칙으로 결과물을 쌓는다.

---

## 4. 대상 저장소에서 바로 해야 할 커스터마이징

설치 직후 아래 파일은 반드시 프로젝트 상황에 맞게 수정하는 것이 좋다.

### 필수 수정

- `harness.yaml`
  - 테스트 명령
  - 런타임 언어
  - 실제 artifact 경로
- `docs/FRONTEND.md`
  - 프론트엔드 스택이 있는 경우 실제 기술 스택 반영
- `docs/DESIGN.md`
  - 디자인 시스템이나 접근성 정책이 다르면 반영
- `AGENTS.md`
  - 팀의 승인 규칙, 리뷰 정책, 브랜치 정책 반영

### 권장 수정

- `docs/PRODUCT_SENSE.md`
  - 제품 우선순위 기준
- `docs/RELIABILITY.md`
  - 성능/가용성 기준
- `docs/SECURITY.md`
  - 인증/인가/민감정보 기준

---

## 5. 이 템플릿을 어떻게 운영하면 좋은가

가장 현실적인 적용 방식은 3단계다.

### 단계 1 — 문서형 하네스로 운영

아직 엔진이 없어도 사람 주도로 다음 순서를 지킨다.

1. REQ
2. ALLOC
3. IMPL
4. UNIT
5. INTEG
6. REVIEW
7. VALID
8. UX

### 단계 2 — 상태 기반 운영으로 확장

대상 저장소에 `.harness/state/features/*.json`을 도입하고 feature 상태를 관리한다.

### 단계 3 — CLI/엔진 연결

추후 `harness doctor`, `harness feature create`, `harness run req` 같은 명령을 구현해 자동화한다.

---

## 6. 이 템플릿의 장점

- 특정 제품에 종속되지 않는다
- 사람 중심 운영에서 엔진 중심 운영으로 자연스럽게 확장 가능하다
- 문서, 상태, 산출물, 검증 기준을 분리할 수 있다
- 멀티 에이전트/멀티 페르소나 작업 흐름에 잘 맞는다

---

## 7. 추천 적용 순서

새 프로젝트에 적용할 때는 아래 순서를 권장한다.

1. 템플릿 설치
2. `harness.yaml` 커스터마이징
3. 보안/신뢰성/품질 기준 문서 조정
4. 첫 feature를 REQ부터 수동 운영
5. 이후 CLI와 상태 머신을 붙여 자동화 확장

---

## 8. 현재 저장소에서의 역할

정리하면, 현재 저장소는 이제 다음 두 층을 모두 가진다.

- 하네스 설계 저장소
- 다른 저장소에 이식 가능한 템플릿 소스 저장소

즉, 앞으로 새 프로젝트를 시작할 때 이 저장소에서 템플릿을 부트스트랩한 뒤, 대상 프로젝트에서 하네스를 운영하면 된다.
