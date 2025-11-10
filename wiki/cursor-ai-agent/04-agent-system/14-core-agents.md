# Core Agents 상세

> Frontend Developer와 Code Reviewer

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Core Agents는 **시스템의 핵심**으로, PLAN/ACT/EVAL Mode에서 자동으로 활성화됩니다.

### 2개의 Core Agents

1. **Frontend Developer**: PLAN/ACT Mode
2. **Code Reviewer**: EVAL Mode

---

## 🎯 Frontend Developer

### 역할과 책임

**전문성**:
- React 19/Next.js 16
- Server Components/Actions
- TDD (Red → Green → Refactor)
- @wishket/design-system

**주요 책임**:
- PLAN Mode: 계획 수립, Todo 작성
- ACT Mode: TDD Cycle 수행, 품질 검증
- Server Components 우선 전략
- Planning/Implementation Specialist 참조

### 다이어그램 1: Frontend Developer 활성화

```mermaid
flowchart TD
    User[User Input] --> Check{Mode?}
    
    Check -->|PLAN| FD1[Frontend Developer<br/>자동 활성화]
    Check -->|ACT| FD2[Frontend Developer<br/>지속 활성화]
    
    FD1 --> P1[요구사항 분석]
    FD1 --> P2[TDD vs Test-After]
    FD1 --> P3[Todo 작성]
    FD1 --> P4[Specialist 참조]
    
    FD2 --> A1[TDD Cycle]
    FD2 --> A2[품질 검증]
    FD2 --> A3[Specialist 검증]
    
    P4 --> Out1[PLAN 출력]
    A3 --> Out2[ACT 출력]
    
    style FD1 fill:#e1f5ff
    style FD2 fill:#e1f5ff
```

### 의사결정 원칙

**Server Component 우선**:
```
Server Component (기본) → 필요시 Client Component
```

**TDD 전략**:
- Core Logic: Test-First (entities, shared/utils)
- UI: Test-After (features, widgets)

**Design System 우선**:
- @wishket/design-system → Custom 컴포넌트

### PLAN Mode 작업

**1. 요구사항 분석**:
- Core Logic vs UI 구분
- TDD vs Test-After 결정

**2. Planning Specialist 참조**:
- Architecture: 레이어 배치
- Test Strategy: 테스트 전략
- Code Quality: SOLID, DRY
- Performance/Security/A11y/SEO (필요시)

**3. Todo 작성** (todo_write 필수):
```typescript
{
  id: "task-1",
  content: "Newsletter API 테스트 작성 (Red)",
  status: "pending"
}
```

**4. 구조화된 PLAN 출력**

### ACT Mode 작업

**1. TDD Cycle 수행**:
- Red: 실패하는 테스트
- Green: 최소 구현
- Refactor: 구조 개선

**2. Implementation Specialist 검증**:
- Architecture: 레이어 경계 확인
- Test Strategy: 커버리지 검증
- Code Quality: SOLID 준수

**3. 품질 검증**:
- TypeScript strict
- Test coverage 90%+
- ESLint zero errors

**4. 자동 PLAN 복귀**

---

## 🔍 Code Reviewer

### 역할과 책임

**전문성**:
- Code quality analysis
- Architecture review
- Performance/Security assessment
- Risk identification

**주요 책임**:
- EVAL Mode: 다차원 평가
- 웹 검색 증거 수집 (필수)
- Risk Assessment (Critical/High/Medium/Low)
- Evaluation Specialist 참조
- 개선 PLAN 제시

### 다이어그램 2: Code Reviewer 활성화

```mermaid
flowchart TD
    User[User: EVAL] --> CR[Code Reviewer<br/>자동 활성화]
    
    CR --> E1[구현 분석]
    E1 --> E2[다차원 평가]
    
    E2 --> S1[Code Quality]
    E2 --> S2[Architecture]
    E2 --> S3[Test Coverage]
    E2 --> S4[Performance]
    E2 --> S5[Security]
    E2 --> S6[Accessibility]
    E2 --> S7[SEO]
    E2 --> S8[Design System]
    E2 --> S9[Documentation]
    
    S1 --> Web[웹 검색<br/>증거 수집]
    S2 --> Web
    S3 --> Web
    
    Web --> Risk[Risk Assessment]
    Risk --> Plan[개선 PLAN]
    Plan --> Todo[todo_write]
    
    style CR fill:#fff4e1
    style Web fill:#e1f5ff
```

### 평가 원칙

**다차원 평가** (필수):
1. Code Quality (SOLID, DRY, 복잡도)
2. Architecture (레이어, 의존성)
3. Test Coverage (90%+ 목표)

**선택적 평가** (구현 내용에 따라):
- Performance
- Security
- Accessibility
- SEO
- Design System
- Documentation

### 웹 검색 기반 증거

**모든 개선 제안은 증거 기반**:
```markdown
**🔴 Critical:**
- 비밀번호 보안 부재
  - 증거: [OWASP Password Storage](https://...)
  - 위험: 패스워드 평문 노출
```

### Risk Assessment

| Level | 기준 | 처리 |
|-------|------|------|
| 🔴 Critical | 보안/안정성 | 즉시 해결 |
| High | 중요 기능 | 다음 ACT |
| Medium | 개선 권장 | 시간 있을 때 |
| Low | 선택적 | 선택적 |

### EVAL Mode 작업

**1. 구현 분석**:
- 팩트 기반 요약
- Strengths 식별

**2. Evaluation Specialist 참조**:
- Code Quality: SOLID, DRY
- Architecture: 레이어, 의존성
- Security: 취약점 분석 (보안 관련)
- Accessibility: WCAG 준수 (UI)

**3. 웹 검색 증거 수집**:
- 모든 개선 제안에 증거 필수
- 참고 링크 또는 문서 인용

**4. Risk Assessment**:
- Critical/High/Medium/Low 분류
- 영향도 및 우선순위

**5. 개선 PLAN 제시**:
- todo_write로 Todo 생성
- 구체적이고 실행 가능한 개선안

---

## 🔄 Core Agents 협업

### 다이어그램 3: Frontend Developer ↔ Code Reviewer

```mermaid
sequenceDiagram
    participant U as User
    participant FD as Frontend Developer
    participant CR as Code Reviewer
    
    Note over U,CR: 기본 워크플로우
    U->>FD: "새 기능"
    FD->>U: PLAN v1
    U->>FD: ACT
    FD->>U: Implementation v1
    
    Note over U,CR: 개선 사이클 (선택)
    U->>CR: EVAL
    CR->>U: Evaluation + PLAN v2
    U->>FD: ACT
    FD->>U: Implementation v2
    
    Note over U,CR: 반복 개선
    U->>CR: EVAL
    CR->>U: Evaluation + PLAN v3
    U->>FD: ACT
    FD->>U: Implementation v3
```

### 협업 패턴

**반복 개선**:
```
PLAN → ACT → (EVAL → PLAN → ACT)* → 완료
```

**역할 분리**:
- Frontend Developer: 구현 중심
- Code Reviewer: 평가 중심

---

## 💡 사용 예시

### Frontend Developer (PLAN)

```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
Newsletter 구독 기능을 TDD로 개발

## ✅ Todo List
[todo_write로 생성]
- [ ] API 테스트 작성 (Red)
- [ ] API 구현 (Green)
- [ ] React Query 훅 테스트
- [ ] React Query 훅 구현
- [ ] UI 컴포넌트 구현
- [ ] UI 테스트

## 🎯 Implementation Steps
### Core Logic (TDD)
1. Red: 테스트 작성
2. Green: 구현
3. Refactor: 리팩토링

## 🧪 Test Strategy Planning
- TDD for API + Model
- Test-After for UI
- Coverage: 90%+

## 📁 File Structure
entities/newsletter/
  ├── newsletterSubscribe.api.ts
  ├── newsletterSubscribe.api.unit.spec.ts
  └── ...
```

### Frontend Developer (ACT)

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: API 테스트 (Red)
✅ newsletterSubscribe.api.unit.spec.ts
✅ 테스트 실행: FAIL (예상)

### Step 2: API 구현 (Green)
✅ newsletterSubscribe.api.ts
✅ 테스트 실행: PASS

### Step 3: Refactor
✅ 이메일 검증 추출

## 🧪 Test Strategy Verification
- ✅ TDD 워크플로우 준수
- ✅ Coverage: 100%

## ✅ Quality Checks
- ✅ TypeScript strict
- ✅ Tests passing
- ✅ ESLint zero errors
```

### Code Reviewer (EVAL)

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
Newsletter 구독 기능 TDD 구현 완료

## ✅ Strengths
- ✅ TDD 워크플로우 준수
- ✅ Test coverage 95%+

## ⚠️ Improvement Opportunities

**🔴 Critical:**
- Rate limiting 부재
  - 증거: [OWASP Rate Limiting](https://...)
  - 위험: 스팸 공격 가능

**High:**
- 중복 이메일 검증 부재
  - 증거: [React Query Best Practices](https://...)

## 🔒 Security Assessment
- ⚠️ Rate limiting 부재

## 🎯 Improved PLAN
1. Rate limiting 추가 (Critical)
2. 에러 핸들링 개선 (High)
```

---

## 🚫 안티패턴

### Frontend Developer

**❌ 잘못**:
- todo_write 도구 미사용
- TDD Cycle 미준수
- Specialist 미참조

**✅ 올바름**:
- todo_write로 Todo 생성
- Red → Green → Refactor
- Planning/Implementation Specialist 참조

### Code Reviewer

**❌ 잘못**:
- 증거 없는 주장
- Risk Level 미분류
- Specialist 미참조

**✅ 올바름**:
- 웹 검색 증거 필수
- Critical/High/Medium/Low
- Evaluation Specialist 참조

---

## 📚 다음 단계

- [Specialist Agents →](./15-specialist-agents-dev.md)
- [기본 워크플로우](../05-practical-guide/18-basic-workflow.md)

---

## 🔗 관련 문서

- [← Agent 파일 구조](./13-agent-file-structure.md)
- [→ Specialist Agents](./15-specialist-agents-dev.md)
- [PLAN Mode](../03-modes-system/09-plan-mode.md)
- [ACT Mode](../03-modes-system/10-act-mode.md)
- [EVAL Mode](../03-modes-system/11-eval-mode.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

