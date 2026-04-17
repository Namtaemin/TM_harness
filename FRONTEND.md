# FRONTEND.md
# Frontend Implementation Guidelines

이 파일은 IMPL 페르소나(프론트엔드)와 UX 페르소나가 참조하는 프론트엔드 구현 기준입니다.

---

## 프로젝트 스택 (기본값, 프로젝트별 재정의 가능)

```
[ 이 섹션은 프로젝트 시작 시 실제 스택으로 채워야 합니다 ]

예시:
- Framework: React 18 / Next.js 14
- Language: TypeScript
- Styling: Tailwind CSS
- State Management: Zustand / React Query
- Test: Vitest + Testing Library
```

---

## 컴포넌트 설계 원칙

1. **단일 책임**: 컴포넌트는 하나의 역할만 가진다
2. **Props 명확성**: Props 타입을 항상 명시한다
3. **상태 최소화**: 필요한 최소한의 상태만 유지한다
4. **재사용성**: 비즈니스 로직과 UI를 분리한다

---

## 파일 구조 권장

```
src/
├── components/          # 재사용 가능한 UI 컴포넌트
│   ├── common/          # 버튼, 인풋 등 공통 컴포넌트
│   └── features/        # 기능별 컴포넌트
├── pages/ or app/       # 라우트 페이지
├── hooks/               # 커스텀 훅
├── stores/              # 상태 관리
├── services/            # API 통신 레이어
├── types/               # TypeScript 타입 정의
└── utils/               # 유틸리티 함수
```

---

## API 통신 원칙

- API 통신은 반드시 `services/` 레이어를 통해 수행한다
- 컴포넌트에서 직접 fetch/axios 호출 금지
- 에러 처리는 서비스 레이어에서 일관되게 처리한다
- 로딩/에러/성공 상태를 항상 처리한다

---

## 실행 가능 산출물 기준

프론트엔드 또는 브라우저 UI를 포함하는 산출물은 단순히 코드만 존재해서는 안 되고, 사용자가 바로 실행할 수 있는 형태여야 합니다.

- 앱 산출물은 `app/{YYYYMMDD-HHMM}-{app-name}/` 아래에 생성하는 것을 기본 규칙으로 합니다
- 최소한 아래를 함께 제공합니다
  - `README.md` — 실행 방법, 접속 URL, 데이터 저장 위치
  - 실행 진입점 — 예: `run.py`, `npm start`, `docker compose up`
  - 메타데이터 — `APP_INFO.json`
- 브라우저 UI의 경우 기본 접속 주소 또는 포트를 문서에 명시해야 합니다
- "UI 구현 완료"는 아래가 모두 충족될 때로 봅니다
  - 페이지가 실제로 렌더링된다
  - 사용자가 실행 명령을 따라 바로 열 수 있다
  - 주요 상태(loading, empty, error, success)를 확인할 수 있다
  - 실행 방법이 저장소 안 문서에 남아 있다

---

## 성능 기준

- [ ] 불필요한 리렌더링 방지 (React.memo, useMemo, useCallback)
- [ ] 이미지 최적화 (lazy loading, 적절한 포맷)
- [ ] 번들 크기 모니터링
- [ ] Core Web Vitals 기준 충족
  - LCP < 2.5s
  - FID < 100ms
  - CLS < 0.1

---

## 금지 패턴

```typescript
// ❌ 금지: 컴포넌트에서 직접 API 호출
const MyComponent = () => {
  useEffect(() => {
    fetch('/api/data').then(...)  // 금지
  }, [])
}

// ✅ 올바른 방법: 서비스 레이어 사용
const MyComponent = () => {
  const { data } = useMyDataQuery()  // 훅 또는 서비스 사용
}
```

```typescript
// ❌ 금지: any 타입 사용
const handleData = (data: any) => { ... }

// ✅ 올바른 방법: 명시적 타입
const handleData = (data: UserProfile) => { ... }
```
