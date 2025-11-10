# 기본 워크플로우

> PLAN → ACT 기본 흐름

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

가장 기본적인 **PLAN → ACT** 워크플로우를 단계별로 설명합니다.

### 기본 워크플로우

```
User 요청 → PLAN → ACT → 완료
```

---

## 🎯 전체 흐름

### 다이어그램 1: PLAN → ACT 기본 워크플로우

```mermaid
sequenceDiagram
    participant U as User
    participant FD as Frontend Developer
    participant S as System
    
    Note over U,S: 1. 요청
    U->>S: "새 기능 개발해줘"
    
    Note over U,S: 2. PLAN Mode (자동)
    S->>FD: 자동 활성화
    FD->>FD: 요구사항 분석
    FD->>FD: TDD vs Test-After 결정
    FD->>FD: todo_write 실행
    FD->>U: PLAN 출력
    
    Note over U,S: 3. ACT Mode
    U->>S: "ACT"
    FD->>FD: TDD Cycle 수행
    FD->>FD: 품질 검증
    FD->>U: Implementation 완료
    
    Note over U,S: 4. 자동 PLAN 복귀
    FD->>S: 자동 PLAN Mode
```

---

## 📝 단계별 가이드

### Step 1: 요청 작성

**명확한 요구사항**:
```
✅ Good: "뉴스레터 구독 기능 개발해줘"
✅ Good: "로그인 폼을 Server Component로 개발"
❌ Bad: "뭔가 만들어줘"
```

**시스템 응답**: 자동으로 PLAN Mode 진입

---

### Step 2: PLAN 검토

**Frontend Developer 출력**:
```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
Newsletter 구독 기능을 TDD로 개발

## ✅ Todo List
- [ ] API 테스트 작성 (Red)
- [ ] API 구현 (Green)
- [ ] React Query 훅 테스트
- [ ] React Query 훅 구현
- [ ] UI 컴포넌트 구현
- [ ] UI 테스트

## 🎯 Implementation Steps
...

## 📁 File Structure
...
```

**User 액션**:
- ✅ PLAN 만족 → `ACT` 입력
- 🔄 수정 필요 → PLAN 수정 요청

---

### Step 3: ACT 실행

**User 입력**:
```
ACT
```

**Frontend Developer 실행**:
1. Todo 순차 실행
2. TDD Cycle 수행 (Red → Green → Refactor)
3. 품질 검증
4. 구현 완료

**출력**:
```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: API 테스트 (Red)
✅ newsletterSubscribe.api.unit.spec.ts
✅ 테스트 실행: FAIL

### Step 2: API 구현 (Green)
✅ newsletterSubscribe.api.ts
✅ 테스트 실행: PASS

## ✅ Quality Checks
- ✅ TypeScript strict
- ✅ Tests: All passing (coverage: 95%)
- ✅ ESLint: Zero errors
```

---

### Step 4: 자동 복귀

**시스템**:
- 자동으로 PLAN Mode 복귀
- 다음 작업 대기

**User 선택**:
- `ACT` - 다음 기능 구현 계속
- `EVAL` - 품질 평가 (선택적)
- 새 요청 - 새로운 PLAN 시작

---

## 🔄 Todo 관리

### 다이어그램 2: Todo 생성 및 추적

```mermaid
flowchart TD
    Plan[PLAN Mode] --> TodoW[todo_write 도구]
    
    TodoW --> T1[Todo 1: pending]
    TodoW --> T2[Todo 2: pending]
    TodoW --> T3[Todo 3: pending]
    
    T1 --> Act[ACT Mode]
    
    Act --> P1{Todo 1 완료?}
    P1 -->|Yes| U1[Todo 1: completed]
    U1 --> P2{Todo 2 실행}
    
    P2 -->|Yes| U2[Todo 2: in_progress]
    U2 --> C2[Todo 2: completed]
    
    C2 --> P3{모든 Todo 완료?}
    P3 -->|Yes| Done[PLAN 복귀]
    P3 -->|No| P2
    
    style TodoW fill:#fff4e1
    style Done fill:#e1ffe1
```

---

## 💡 실전 예시

### 예시 1: Newsletter 구독 (완전한 흐름)

#### 1. User 요청
```
User: "뉴스레터 구독 기능 개발해줘"
```

#### 2. PLAN 출력
```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
Newsletter 구독 기능을 TDD 방식으로 개발합니다.
- API 함수 (entities/newsletter)
- React Query 훅
- UI 컴포넌트 (features/NewsletterSubscription)

## ✅ Todo List
[todo_write로 생성]
- [ ] newsletter API 테스트 작성 (Red)
- [ ] newsletter API 구현 (Green)
- [ ] React Query 훅 테스트 작성
- [ ] React Query 훅 구현
- [ ] UI 컴포넌트 구현 (Test-After)
- [ ] UI 테스트 작성

## 🎯 Implementation Steps

### Core Logic (TDD)
1. Red: `newsletterSubscribe.api.unit.spec.ts`
2. Green: `newsletterSubscribe.api.ts`
3. Refactor
4. Red: `newsletterSubscribe.model.unit.spec.tsx`
5. Green: `newsletterSubscribe.model.ts`

### UI (Test-After)
1. `NewsletterSubscription.types.ts`
2. `NewsletterSubscription.tsx`
3. `NewsletterSubscription.unit.spec.tsx`

## 🧪 Test Strategy Planning
- TDD for API + Model (entities/newsletter)
- Test-After for UI
- Coverage: 90%+
- No mocking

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

**Next:** Type `ACT` to execute
```

#### 3. User ACT
```
User: "ACT"
```

#### 4. ACT 실행
```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: Newsletter API 테스트 (Red)
✅ 테스트 파일 생성
- `entities/newsletter/newsletterSubscribe.api.unit.spec.ts`
✅ 테스트 실행: FAIL (예상대로)

### Step 2: 타입 정의
✅ `newsletterSubscribe.types.ts` 생성

### Step 3: API 함수 구현 (Green)
✅ `newsletterSubscribe.api.ts` 구현
✅ 테스트 실행: PASS

### Step 4: 리팩토링 (Refactor)
✅ 이메일 검증 로직 추출 → `shared/utils/validation.utils.ts`
✅ 테스트 실행: PASS (여전히 통과)

### Step 5: React Query 훅 테스트 (Red)
✅ `newsletterSubscribe.model.unit.spec.tsx` 생성
✅ 테스트 실행: FAIL

### Step 6: React Query 훅 구현 (Green)
✅ `newsletterSubscribe.model.ts` 구현
✅ 테스트 실행: PASS

### Step 7: UI 컴포넌트 (Test-After)
✅ `NewsletterSubscription.types.ts`
✅ `NewsletterSubscription.tsx` (Server Component)
✅ `NewsletterSubscription.parts.tsx` (Client Component)
✅ `NewsletterSubscription.unit.spec.tsx`

## 🧪 Test Strategy Implementation Verification
- ✅ TDD workflow: Red → Green → Refactor
- ✅ Test coverage: 95%
- ✅ No mocking principle

## 📐 Code Quality Implementation Verification
- ✅ SOLID principles
- ✅ DRY: 이메일 검증 재사용
- ✅ TypeScript strict

## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing (coverage: 95%)
- ✅ ESLint: Zero errors
- ✅ Design System: Typography, Input, Button 사용

## 📝 Next Steps
자동으로 PLAN Mode로 복귀합니다.

**Next:** Type `ACT` to continue, or `EVAL` for quality assessment
```

#### 5. 완료
시스템 자동으로 PLAN Mode 복귀

---

## 🚫 안티패턴

### 1. PLAN 건너뛰기

**❌ 잘못**:
```
User: "ACT"
(PLAN 없이 바로 ACT)
```

**✅ 올바름**:
```
User: "기능 요청"
System: PLAN Mode → PLAN 출력
User: "ACT"
```

### 2. 모호한 요청

**❌ 잘못**:
```
User: "뭔가 만들어줘"
```

**✅ 올바름**:
```
User: "뉴스레터 구독 기능 개발해줘"
```

### 3. PLAN 미확인

**❌ 잘못**:
```
PLAN 출력 → 확인 안 하고 바로 ACT
```

**✅ 올바름**:
```
PLAN 출력 → 검토 → 필요시 수정 → ACT
```

---

## 📚 다음 단계

- [TDD 워크플로우 →](./19-tdd-workflow.md)
- [UI 워크플로우](./20-ui-workflow.md)
- [Code Review 워크플로우](./21-code-review-workflow.md)

---

## 🔗 관련 문서

- [← Utility Agents](../04-agent-system/17-utility-agents.md)
- [→ TDD 워크플로우](./19-tdd-workflow.md)
- [PLAN Mode](../03-modes-system/09-plan-mode.md)
- [ACT Mode](../03-modes-system/10-act-mode.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

