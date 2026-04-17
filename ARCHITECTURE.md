# ARCHITECTURE.md
# System Architecture — Module Registry

이 파일은 Feature Allocation Persona(ALLOC)의 누적 출력물입니다.
새로운 기능이 추가될 때마다 해당 섹션이 업데이트됩니다.

> **작성 규칙**: ALLOC 페르소나만 이 파일을 수정합니다. 수동 편집 시 `[MANUAL]` 태그를 명시하세요.

---

## 시스템 개요

```
[ 작성 시 이 섹션에 전체 시스템 아키텍처 다이어그램 또는 설명을 기재 ]
```

---

## 모듈 레지스트리

각 기능이 추가될 때 아래 형식으로 모듈이 등록됩니다.

### 모듈 등록 템플릿

```
### [모듈명]
- **책임**: 
- **처리 기능**: 
- **입력**: 
- **출력**: 
- **주요 인터페이스**: 
- **의존 모듈**: 
- **의존받는 모듈**: 
- **리스크/주의사항**: 
- **관련 스펙**: docs/product-specs/{feature}.md
- **등록일**: YYYY-MM-DD
```

---

## 의존성 방향 원칙

```
Presentation Layer
      ↓
Application / Use Case Layer
      ↓
Domain / Business Logic Layer
      ↓
Infrastructure / Persistence Layer
```

- 의존성은 항상 아래 방향으로만 흐릅니다
- 순환 의존성은 금지입니다
- 레이어를 건너뛰는 직접 의존은 ALLOC 승인 없이 불가합니다

---

## 변경 이력

| 날짜 | 변경 내용 | 관련 스펙 | 작성자 |
|------|---------|---------|------|
| - | 초기 파일 생성 | - | MANUAL |
