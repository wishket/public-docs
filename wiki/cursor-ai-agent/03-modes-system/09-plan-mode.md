# PLAN Mode 상세

> 계획 수립 및 구조화된 작업 정의

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

PLAN Mode는 **구현 계획을 수립**하고 **체계적인 작업 단계**를 정의하는 단계입니다.

### 핵심 특징

- **Frontend Developer Agent 자동 활성화**
- **todo_write 도구로 Todo 리스트 생성**
- **TDD vs Test-After 전략 결정**
- **Planning Specialist Agents 참조**

---

## 🎯 PLAN Mode 워크플로우

### 다이어그램 1: PLAN Mode 전체 흐름

```mermaid
flowchart TD
    Start([User 요청]) --> FD[Frontend Developer<br/>자동 활성화]
    
    FD --> A1[요구사항 분석]
    A1 --> A2{Core Logic vs UI?}
    
    A2 -->|Core Logic| TDD[TDD 전략<br/>Test-First]
    A2 -->|UI| TA[Test-After 전략]
    
    TDD --> Plan[구조화된 PLAN 작성]
    TA --> Plan
    
    Plan --> Todo[todo_write<br/>Todo 생성]
    Todo --> Output[PLAN 출력]
    
    Output --> Wait[User 대기]
    Wait -->|ACT| NextMode[ACT Mode]
    
    style FD fill:#e1f5ff
    style Todo fill:#fff4e1
```

---

## 🤖 Agent 역할

### Frontend Developer 자동 활성화

**활성화 조건**:
- 🔴 Mode가 PLAN일 때 **자동**으로 활성화

**주요 책임**:
1. 요구사항 분석 (TDD vs Test-After 결정)
2. 파일 구조 계획
3. Todo 리스트 작성 (todo_write 필수)
4. Planning Specialist 참조

---

## 📋 Planning Specialist Agents 통합

### 다이어그램 2: Specialist 참조 구조

```mermaid
flowchart LR
    FD[Frontend Developer<br/>PLAN Mode] --> PS{Planning<br/>Specialists}
    
    PS --> Arch[Architecture<br/>Specialist]
    PS --> Test[Test Strategy<br/>Specialist]
    PS --> Perf[Performance<br/>Specialist]
    PS --> Sec[Security<br/>Specialist]
    PS --> A11y[Accessibility<br/>Specialist]
    PS --> SEO[SEO<br/>Specialist]
    PS --> DS[Design System<br/>Specialist]
    PS --> Doc[Documentation<br/>Specialist]
    PS --> CQ[Code Quality<br/>Specialist]
    
    style FD fill:#e1f5ff
    style PS fill:#f0f0f0
```

### Planning Specialist 역할

| Specialist | Planning 역할 | 필수/선택 |
|------------|-------------|---------|
| Architecture | 레이어 배치, 의존성 방향 계획 | 필수 (복잡한 기능) |
| Test Strategy | TDD vs Test-After, 커버리지 목표 | 필수 |
| Code Quality | SOLID, DRY 적용 계획 | 필수 |
| Performance | 번들 크기, 렌더링 최적화 계획 | 선택 |
| Security | 인증/인가, XSS/CSRF 계획 | 선택 (보안 관련) |
| Accessibility | WCAG 준수 계획 | 선택 (UI) |
| SEO | Metadata, 구조화 데이터 계획 | 선택 (페이지) |
| Design System | 컴포넌트 선택, 토큰 사용 계획 | 선택 (UI) |
| Documentation | 문서화 전략 계획 | 선택 |

---

## ✅ Todo 작성 (todo_write 필수)

### 다이어그램 3: Todo 작성 프로세스

```mermaid
flowchart TD
    Plan[PLAN 작성] --> Break[작업 단위 분해]
    Break --> TodoW[todo_write 도구]
    
    TodoW --> T1[todo 1: pending]
    TodoW --> T2[todo 2: pending]
    TodoW --> Tn[todo n: pending]
    
    T1 --> Output[PLAN 출력]
    T2 --> Output
    Tn --> Output
    
    Output --> User[User 확인]
    
    style TodoW fill:#fff4e1
```

### Todo 작성 규칙

**필수 사항**:
- 🔴 **PLAN Mode에서 반드시 todo_write 도구 사용**
- 모든 todo는 `pending` 상태로 생성
- 구체적이고 실행 가능한 작업 단위

**구조**:
```typescript
{
  id: "unique-id",
  content: "구체적인 작업 설명",
  status: "pending"
}
```

---

## 📝 PLAN 출력 형식

### 기본 구조

```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
[고수준 요약]

## ✅ Todo List
[todo_write로 생성된 리스트]

## 🎯 Implementation Steps

### Core Logic (TDD Approach)
1. Red: 테스트 작성
2. Green: 구현
3. Refactor: 리팩토링

### UI Components (Test-After Approach)
1. Types & Constants
2. Component 구현
3. Tests 작성
4. Refactor

## 🏗️ Architecture Planning
(필요시)

## 🧪 Test Strategy Planning
(필요시)

## ⚡ Performance Planning
(필요시)

## 🔒 Security Planning
(필요시)

## ♿ Accessibility Planning
(필요시)

## 🔍 SEO Planning
(필요시)

## 🎨 Design System Planning
(필요시)

## 📚 Documentation Planning
(필요시)

## 📐 Code Quality Planning
(필요시)

## ⚠️ Risk Assessment
- 🔴 Critical
- High
- Medium
- Low

## 📁 File Structure
- 파일 목록

## ✅ Quality Checklist
- TypeScript
- Test Coverage 90%+
- Design System
- Server Components
- Accessibility/SEO

**Next:** Type `ACT` to execute
```

---

## 💡 PLAN 작성 전략

### TDD (Test-First) 전략

**대상**:
- `entities/*/apis/` - API 호출 함수
- `entities/*/models/` - React Query 훅
- `shared/utils/` - 유틸리티 함수
- `shared/hooks/` - 비즈니스 로직 훅

**순서**:
1. 실패하는 테스트 작성 (`*.unit.spec.tsx`)
2. 타입 정의 (`*.types.ts`)
3. 최소 구현
4. 테스트 통과 확인
5. 리팩토링

### Test-After 전략

**대상**:
- `features/` - 피처 컴포넌트
- `widgets/` - 복합 위젯
- `shared/Components/` - 재사용 UI 컴포넌트

**순서**:
1. 타입 정의 (`*.types.ts`)
2. 상수 정의 (`*.constants.ts`)
3. 컴포넌트 구현
   - Main: `{Feature}.tsx`
   - Parts: `{Feature}.parts.tsx`
4. 테스트 작성 (`*.unit.spec.tsx`)
5. 리팩토링

---

## 🔍 실전 예시

### 예시 1: Newsletter 구독 (TDD)

**User 요청**:
```
뉴스레터 구독 기능 개발해줘
```

**PLAN 출력**:
```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
Newsletter 구독 기능을 TDD 방식으로 개발합니다.
- API 호출 함수 (entities/newsletter)
- React Query 훅
- UI 컴포넌트 (features/NewsletterSubscription)

## ✅ Todo List
- [ ] newsletter API 테스트 작성 (Red)
- [ ] newsletter API 구현 (Green)
- [ ] React Query 훅 테스트 작성 (Red)
- [ ] React Query 훅 구현 (Green)
- [ ] UI 컴포넌트 구현 (Test-After)
- [ ] UI 테스트 작성
- [ ] 전체 통합 테스트

## 🎯 Implementation Steps

### Core Logic (TDD)
1. **Red**: `newsletterSubscribe.api.unit.spec.ts`
   - POST /api/newsletter/subscribe
   - 성공/실패 케이스
2. **Green**: `newsletterSubscribe.api.ts`
   - clientAxios 사용
   - 타입 안전성
3. **Red**: `newsletterSubscribe.model.unit.spec.tsx`
   - useMutation 훅
4. **Green**: `newsletterSubscribe.model.ts`
5. **Refactor**: 중복 제거, 타입 개선

### UI (Test-After)
1. `NewsletterSubscription.types.ts`
2. `NewsletterSubscription.tsx`
3. `NewsletterSubscription.unit.spec.tsx`
4. Refactor

## 🧪 Test Strategy Planning
- TDD for API + Model (entities/newsletter)
- Test-After for UI (features/NewsletterSubscription)
- Coverage: 90%+
- No mocking (MSW for API)

## 📁 File Structure
```
entities/newsletter/
  ├── newsletterSubscribe.api.ts
  ├── newsletterSubscribe.api.unit.spec.ts
  ├── newsletterSubscribe.model.ts
  ├── newsletterSubscribe.model.unit.spec.tsx
  └── newsletterSubscribe.types.ts

features/NewsletterSubscription/
  ├── NewsletterSubscription.tsx
  ├── NewsletterSubscription.types.ts
  └── NewsletterSubscription.unit.spec.tsx
```

## ✅ Quality Checklist
- ✅ TypeScript strict mode
- ✅ Test coverage 90%+
- ✅ No mocking
- ✅ Design system components

**Next:** Type `ACT` to execute
```

### 예시 2: 로그인 폼 (UI 중심)

**PLAN 출력**:
```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
로그인 폼을 Server Component 우선으로 개발합니다.

## ✅ Todo List
- [ ] 타입 정의
- [ ] 로그인 폼 컴포넌트 구현
- [ ] 유효성 검사 로직
- [ ] Server Action 연동
- [ ] 테스트 작성

## 🎯 Implementation Steps

### UI (Test-After)
1. `LoginForm.types.ts`
2. `LoginForm.tsx` (Server Component)
3. `LoginForm.parts.tsx` (Client Component 분리)
4. `LoginForm.unit.spec.tsx`
5. Refactor

## ♿ Accessibility Planning
- ARIA labels for form inputs
- Keyboard navigation
- Error messages with role="alert"
- Focus management

## 🔒 Security Planning
- CSRF token (Next.js 기본)
- Rate limiting
- Secure password handling

## 🎨 Design System Planning
- @wishket/design-system Input
- @wishket/design-system Button
- twJoin for className

## 📁 File Structure
```
features/LoginForm/
  ├── LoginForm.tsx
  ├── LoginForm.parts.tsx
  ├── LoginForm.types.ts
  └── LoginForm.unit.spec.tsx
```

**Next:** Type `ACT` to execute
```

---

## 🚫 안티패턴

### 1. Todo 미작성

**❌ 잘못**:
```markdown
## ✅ Todo List
- 구현할 것: 뉴스레터 구독
```

**✅ 올바름**:
```markdown
## ✅ Todo List
[todo_write 도구로 생성]
- [ ] newsletter API 테스트 작성
- [ ] newsletter API 구현
- [ ] React Query 훅 테스트
- [ ] React Query 훅 구현
```

### 2. 구현 포함

**❌ 잘못**:
```markdown
PLAN에서 코드 구현 시작
```

**✅ 올바름**:
```markdown
PLAN에서는 계획만 수립
ACT에서 구현 시작
```

### 3. Specialist 미참조

**❌ 잘못**:
```markdown
## 🧪 Test Strategy
- 테스트 작성
```

**✅ 올바름**:
```markdown
## 🧪 Test Strategy Planning
- Use Test Strategy Specialist framework
- TDD for core logic
- Coverage: 90%+
```

---

## 📚 다음 단계

- [ACT Mode →](./10-act-mode.md)
- [EVAL Mode](./11-eval-mode.md)
- [기본 워크플로우](../05-practical-guide/18-basic-workflow.md)

---

## 🔗 관련 문서

- [← Modes 개요](./08-modes-overview.md)
- [→ ACT Mode](./10-act-mode.md)
- [Frontend Developer Agent](../04-agent-system/14-core-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

