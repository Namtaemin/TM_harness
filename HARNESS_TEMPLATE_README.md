# Reusable Harness Template README

이 문서는 현재 저장소를 다른 프로젝트에 재사용 가능한 하네스 프레임워크 템플릿으로 적용하는 방법과, 관련 파일들의 역할을 설명한다.

---

## 목적

이 템플릿의 목적은 어떤 프로젝트든 아래 구조를 빠르게 도입할 수 있게 하는 것이다.

- 멀티 페르소나 개발 절차
- 문서 기반 산출물 관리
- 실행 가능한 앱 산출물 관리
- 상태 저장소 확장 기반
- 이후 CLI/엔진 자동화로 이어질 수 있는 구조

즉, 이 템플릿은 "새 프로젝트마다 처음부터 하네스 규칙을 다시 쓰지 않도록" 하기 위한 시작점이다.

---

## 어떻게 적용하면 되는가

다른 저장소에 적용하는 추천 순서는 아래와 같다.

### 1. 대상 저장소를 정한다

하네스를 붙일 프로젝트 루트를 정한다.

예:

```powershell
C:\work\billing-api
```

### 2. 먼저 dry-run으로 설치 대상을 확인한다

```powershell
python .\scripts\bootstrap_harness.py --target C:\work\billing-api --dry-run
```

이 명령은 실제 파일을 복사하지 않고, 어떤 파일이 생성될지 미리 보여준다.

### 3. 실제 설치를 수행한다

```powershell
python .\scripts\bootstrap_harness.py --target C:\work\billing-api --repo-name billing-api
```

이미 파일이 있는 저장소에서 덮어써야 한다면:

```powershell
python .\scripts\bootstrap_harness.py --target C:\work\billing-api --force
```

### 4. 대상 저장소에서 필수 파일을 커스터마이징한다

최소한 아래 파일은 프로젝트에 맞게 수정하는 것이 좋다.

- `harness.yaml`
- `AGENTS.md`
- `docs/SECURITY.md`
- `docs/RELIABILITY.md`
- `docs/FRONTEND.md`
- `docs/DESIGN.md`
- `app/README.md`

### 5. 첫 feature부터 수동 운영을 시작한다

아직 엔진이 없더라도 아래 순서로 운영할 수 있다.

1. REQ
2. ALLOC
3. IMPL
4. UNIT
5. INTEG
6. REVIEW
7. VALID
8. UX

앱을 생성하는 기능이라면 IMPL 이후 결과물은 다음 형태로 정리하는 것을 기본으로 한다.

```text
app/{timestamp}-{app-name}/
```

### 6. 이후 자동화를 확장한다

다음 단계에서 붙이면 좋은 것들:

- `harness doctor`
- `harness feature create`
- `harness feature status`
- `harness dashboard rebuild`

---

## 이 템플릿이 설치하는 구조

부트스트랩 후 대상 저장소에는 보통 아래 구조가 생긴다.

```text
target-repo/
  AGENTS.md
  ARCHITECTURE.md
  harness.yaml
  docs/
    PLANS.md
    PRODUCT_SENSE.md
    QUALITY_SCORE.md
    RELIABILITY.md
    SECURITY.md
    DESIGN.md
    FRONTEND.md
    product-specs/
    exec-plans/
    design-docs/
    generated/
    references/
  app/
    README.md
  .harness/
    artifacts/
    evidence/
    logs/
    state/
```

이 구조의 의미는 다음과 같다.

- `docs/`: 사람이 읽고 운영하는 하네스 문서
- `app/`: 실행 가능한 앱 결과물 보관 위치
- `.harness/`: 엔진과 상태 저장소가 쓰는 런타임 작업 공간

---

## 파일 설명

### 핵심 설치/구성 파일

#### `template-manifest.json`

템플릿 설치 시 어떤 원본 파일을 어떤 대상 경로로 보낼지 정의하는 매핑 파일이다.

역할:

- 템플릿 소스 -> 대상 저장소 경로 매핑
- `copy` / `template` 모드 구분
- 설치 대상 전체 목록의 단일 진실 원본

이 파일을 보면 템플릿이 대상 프로젝트에 무엇을 생성하는지 한눈에 알 수 있다.

#### `scripts/bootstrap_harness.py`

이 템플릿을 다른 저장소에 실제로 설치하는 부트스트랩 스크립트다.

역할:

- manifest 로드
- 대상 저장소 경로 생성
- 파일 복사
- 템플릿 변수 치환
- `--dry-run`, `--force` 지원

이 스크립트가 템플릿의 진입점이다.

#### `templates/harness.yaml.template`

대상 저장소에 생성될 `harness.yaml`의 템플릿 파일이다.

역할:

- 하네스 경로 규약 정의
- 문서/템플릿/산출물 위치 정의
- 런타임/테스트 설정의 기본값 제공

대상 프로젝트에서 가장 먼저 커스터마이징해야 할 파일의 원형이다.

---

### 템플릿 보조 파일

#### `templates/product-specs-index.md.template`

`docs/product-specs/index.md`를 생성하기 위한 템플릿이다.

역할:

- 기능 스펙 목록 인덱스 제공
- feature 문서 naming rule 고정
- 스펙 상태 운영 규칙 안내

#### `templates/db-schema.md.template`

`docs/generated/db-schema.md`를 생성하기 위한 템플릿이다.

역할:

- DB 변경 메모의 기본 구조 제공
- ALLOC 단계에서 DB 영향 기록 가능
- 마이그레이션 필요 여부 기록 가능

#### `templates/app-outputs-readme.md.template`

`app/README.md`를 생성하기 위한 템플릿이다.

역할:

- 앱 산출물 naming rule 제공
- 필수 메타데이터 파일 규칙 제공
- 실행 진입점 규칙 제공

---

### 하네스 설계 문서

#### `HARNESS_TEMPLATE_GUIDE.md`

템플릿을 다른 저장소에 설치하고 운영하는 큰 흐름을 설명하는 가이드 문서다.

역할:

- 설치 방법 설명
- 생성 구조 설명
- 커스터마이징 포인트 설명
- 운영 단계 설명

#### `REPOSITORY_HARNESS_ENGINEERING.md`

왜 이런 구조를 쓰는지, 그리고 repository-level engine으로 어떻게 확장할지를 설명하는 설계 문서다.

역할:

- 상태 머신 설계
- artifact/evidence/store 설계
- context assembler 설계
- CLI/런타임 아키텍처 초안 제공

즉, `HARNESS_TEMPLATE_GUIDE.md`가 사용자용 가이드라면, 이 문서는 아키텍처 설계 문서에 가깝다.

#### `HARNESS_TEMPLATE_README.md`

이 문서다.

역할:

- 실제 적용 절차를 짧고 실용적으로 설명
- 관련 파일들의 역할을 한 번에 요약
- 템플릿 입문용 README 역할 수행

---

### 대상 저장소에 복사되는 주요 문서들

아래 파일들은 템플릿 설치 후 대상 저장소의 운영 규칙이 된다.

#### `AGENTS.md`

전체 페르소나 흐름과 단계 전이 규칙의 중심 문서다.

#### `ARCHITECTURE.md`

ALLOC 단계가 누적해서 관리하는 시스템 아키텍처 및 모듈 레지스트리다.

#### `docs/PLANS.md`

기능별 진행 상황을 요약하는 대시보다. 장기적으로는 state store에서 재생성되는 파일로 쓰는 것이 좋다.

#### `docs/PRODUCT_SENSE.md`

REQ 단계에서 요구사항을 해석할 때 참조하는 제품 판단 기준이다.

#### `docs/QUALITY_SCORE.md`

REVIEW 단계의 코드 품질 평가 기준이다.

#### `docs/RELIABILITY.md`

VALID 단계의 승인/보류/재작업 판정 기준이다.

#### `docs/SECURITY.md`

모든 단계에 공통 적용되는 보안 기준이다.

#### `docs/DESIGN.md`

UX 리뷰 기준이다.

#### `docs/FRONTEND.md`

프론트엔드 구현/리뷰 기준이다.

#### `docs/references/persona-*.md`

각 페르소나별 상세 프롬프트다.

#### `docs/product-specs/_template.md`

REQ 산출물 템플릿이다.

#### `docs/exec-plans/active/_template.md`

ALLOC 산출물 템플릿이다.

#### `docs/exec-plans/completed/_template-*.md`

UNIT, INTEG, VALID 산출물 템플릿이다.

#### `docs/design-docs/_template-ux-review.md`

UX 리뷰 산출물 템플릿이다.

#### `docs/exec-plans/tech-debt-tracker.md`

REVIEW 단계의 품질 이슈 누적 기록 파일이다.

---

## 언제 어떤 파일을 먼저 보면 되는가

처음 적용할 때는 아래 순서로 읽는 것이 가장 빠르다.

1. `HARNESS_TEMPLATE_README.md`
2. `HARNESS_TEMPLATE_GUIDE.md`
3. `harness.yaml`
4. `AGENTS.md`
5. `docs/references/persona-*.md`

엔진 구현까지 들어갈 때는 아래 순서가 좋다.

1. `REPOSITORY_HARNESS_ENGINEERING.md`
2. `template-manifest.json`
3. `scripts/bootstrap_harness.py`
4. `templates/harness.yaml.template`

---

## 추천 운영 방식

가장 무리 없는 운영 방식은 아래와 같다.

### 초기

- 사람 주도로 문서형 하네스를 운영

### 중간

- `.harness/state/features`에 상태 파일을 두고 반자동 운영

### 이후

- CLI와 state machine을 붙여 repository-level engine으로 확장

---

## 한 줄 요약

이 템플릿은 "문서 세트"가 아니라, 어떤 프로젝트에도 복제 가능한 하네스 프레임워크의 시작점이며, `bootstrap_harness.py`로 설치하고 `harness.yaml`과 핵심 문서를 프로젝트에 맞게 조정한 뒤 REQ부터 운영하면 된다.
