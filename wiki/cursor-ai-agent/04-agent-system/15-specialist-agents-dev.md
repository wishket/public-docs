# Specialist Agents: Development

> Architecture, Test Strategy, Code Quality, Documentation

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Development Specialist Agents는 **개발 프로세스**를 전문적으로 지원하는 Agent들입니다.

### 4개의 Development Specialists

1. **Architecture Specialist**: 레이어, 의존성, 타입
2. **Test Strategy Specialist**: TDD, 커버리지, 품질
3. **Code Quality Specialist**: SOLID, DRY, 복잡도
4. **Documentation Specialist**: 문서, 프롬프트, 규칙

---

## 🎯 Unified Specialist Pattern

### 다이어그램 1: 3단계 모드 프레임워크

```mermaid
flowchart LR
    Spec[Specialist Agent] --> Planning[modes.planning<br/>PLAN Mode]
    Spec --> Impl[modes.implementation<br/>ACT Mode]
    Spec --> Eval[modes.evaluation<br/>EVAL Mode]
    
    Planning --> P1[계획 수립]
    Impl --> I1[검증]
    Eval --> E1[평가]
    
    style Spec fill:#fff4e1
    style Planning fill:#e1f5ff
    style Impl fill:#e1ffe1
    style Eval fill:#ffe1e1
```

### 모드별 역할

| Mode | 역할 | 활성화 Agent | Specialist 역할 |
|------|------|------------|---------------|
| PLAN | 계획 | Frontend Developer | Planning 프레임워크 참조 |
| ACT | 구현 | Frontend Developer | Implementation 검증 |
| EVAL | 평가 | Code Reviewer | Evaluation 평가 |

---

## 🏗️ Architecture Specialist

### 전문 분야

- Layer architecture (app → widgets → features → entities → shared)
- Dependency direction
- Type safety (No 'any')
- Pure/impure function separation

### modes.planning

**초점**: 레이어 배치 계획

**작업**:
```markdown
## 🏗️ Architecture Planning
- Layer placement (Feature → entities 또는 widgets?)
- Dependency direction design
- Type definitions planning
- Pure/impure function separation planning
```

### modes.implementation

**초점**: 레이어 경계 검증

**작업**:
```markdown
## 🏗️ Architecture Implementation Verification
- ✅ Layer boundaries respected
- ✅ Dependency direction correct (lower → upper X)
- ✅ Type safety (no 'any')
```

### modes.evaluation

**초점**: 아키텍처 준수 평가

**작업**:
```markdown
## 🏗️ Architecture Assessment
- ⚠️ Layer boundary violation detected
  - 증거: [Clean Architecture principles](https://...)
- ⚠️ Reverse dependency found
```

---

## 🧪 Test Strategy Specialist

### 전문 분야

- TDD workflow (Red → Green → Refactor)
- Test-After strategy
- Test coverage (90%+ goal)
- No mocking principle

### modes.planning

**초점**: 테스트 전략 계획

**작업**:
```markdown
## 🧪 Test Strategy Planning
- TDD for core logic (entities, shared/utils)
- Test-After for UI (features, widgets)
- Coverage goal: 90%+
- No mocking (MSW for API)
```

### modes.implementation

**초점**: 테스트 워크플로우 검증

**작업**:
```markdown
## 🧪 Test Strategy Implementation Verification
- ✅ TDD workflow (Red → Green → Refactor)
- ✅ Test coverage: 95%
- ✅ No mocking principle
```

### modes.evaluation

**초점**: 테스트 품질 평가

**작업**:
```markdown
## 🧪 Test Quality Assessment
- ⚠️ Test coverage 85% (목표 90%)
  - 증거: [TDD Best Practices](https://...)
- ✅ No mocking principle respected
```

---

## 📐 Code Quality Specialist

### 전문 분야

- SOLID principles
- DRY (Don't Repeat Yourself)
- Complexity management
- Design patterns

### modes.planning

**초점**: 코드 품질 전략

**작업**:
```markdown
## 📐 Code Quality Planning
- SOLID principles application
- DRY strategy (code duplication elimination)
- Complexity management (function size, nesting depth)
- Design patterns (React/Next.js)
```

### modes.implementation

**초점**: 코드 품질 검증

**작업**:
```markdown
## 📐 Code Quality Implementation Verification
- ✅ SOLID: Single Responsibility
- ✅ DRY: No code duplication
- ✅ Complexity: Function < 20 lines
```

### modes.evaluation

**초점**: 코드 품질 평가

**작업**:
```markdown
## 📐 Code Quality Assessment
- ⚠️ Function complexity high (30 lines)
  - 증거: [Clean Code principles](https://...)
  - 권장: Extract method refactoring
```

---

## 📚 Documentation Specialist

### 전문 분야

- Code documentation
- Cursor rules quality
- AI prompt engineering
- Technical writing

### modes.planning

**초점**: 문서화 전략

**작업**:
```markdown
## 📚 Documentation Planning
- Code comments for complex logic
- TypeScript type definitions as documentation
- JSDoc for public APIs
- README updates
```

### modes.implementation

**초점**: 문서 존재 검증

**작업**:
```markdown
## 📚 Documentation Implementation Verification
- ✅ Complex logic commented
- ✅ TypeScript types documented
- ✅ Public APIs have JSDoc
```

### modes.evaluation

**초점**: 문서 품질 평가

**작업**:
```markdown
## 📚 Documentation Quality Assessment
- ⚠️ Complex algorithm lacks explanation
  - 증거: [Technical Writing Best Practices](https://...)
- ✅ TypeScript types clear and self-documenting
```

---

## 🔄 통합 흐름

### 다이어그램 2: Core Agent ↔ Specialist 통합

```mermaid
flowchart TD
    FD[Frontend Developer] --> Check{Mode?}
    CR[Code Reviewer]
    
    Check -->|PLAN| PS[Planning<br/>Specialists]
    Check -->|ACT| IS[Implementation<br/>Specialists]
    
    CR --> ES[Evaluation<br/>Specialists]
    
    PS --> Arch1[Architecture<br/>Planning]
    PS --> Test1[Test Strategy<br/>Planning]
    PS --> CQ1[Code Quality<br/>Planning]
    PS --> Doc1[Documentation<br/>Planning]
    
    IS --> Arch2[Architecture<br/>Verification]
    IS --> Test2[Test Strategy<br/>Verification]
    IS --> CQ2[Code Quality<br/>Verification]
    IS --> Doc2[Documentation<br/>Verification]
    
    ES --> Arch3[Architecture<br/>Assessment]
    ES --> Test3[Test Quality<br/>Assessment]
    ES --> CQ3[Code Quality<br/>Assessment]
    ES --> Doc3[Documentation<br/>Assessment]
    
    style FD fill:#e1f5ff
    style CR fill:#fff4e1
    style PS fill:#f0f0f0
    style IS fill:#f0f0f0
    style ES fill:#f0f0f0
```

---

## 💡 실전 예시

### Architecture Specialist

**PLAN Mode**:
```markdown
## 🏗️ Architecture Planning
- Newsletter 기능은 entities/newsletter에 배치
  - API 함수, React Query 훅
- UI 컴포넌트는 features/NewsletterSubscription
- Dependency: features → entities (올바름)
```

**ACT Mode**:
```markdown
## 🏗️ Architecture Implementation Verification
- ✅ Layer boundaries: features → entities (올바름)
- ✅ No reverse dependency
- ✅ Type safety: no 'any' type
```

**EVAL Mode**:
```markdown
## 🏗️ Architecture Assessment
- ✅ Layer architecture respected
- ✅ Dependency direction correct
- 권장: 더 세분화된 타입 정의
```

### Test Strategy Specialist

**PLAN Mode**:
```markdown
## 🧪 Test Strategy Planning
- TDD for Newsletter API (entities/newsletter)
  - Red: test 작성
  - Green: 최소 구현
  - Refactor: 개선
- Test-After for UI (features/NewsletterSubscription)
- Coverage goal: 90%+
```

**ACT Mode**:
```markdown
## 🧪 Test Strategy Implementation Verification
- ✅ TDD workflow: Red → Green → Refactor
- ✅ Test coverage: 95%
- ✅ User perspective testing (Testing Library)
```

**EVAL Mode**:
```markdown
## 🧪 Test Quality Assessment
- ✅ Test coverage: 95% (목표 초과)
- ✅ No mocking principle
- 권장: E2E 테스트 추가 고려
```

---

## 🚫 안티패턴

### 1. Specialist 직접 호출

**❌ 잘못**:
```
User: "@.cursor/agents/architecture-specialist.json으로 평가해"
```

**✅ 올바름**:
```
PLAN Mode: Frontend Developer가 Architecture Planning 참조
EVAL Mode: Code Reviewer가 Architecture Assessment 참조
```

### 2. 모드 혼합

**❌ 잘못**:
```
PLAN Mode에서 Implementation 검증
```

**✅ 올바름**:
```
PLAN: Planning 프레임워크
ACT: Implementation 검증
EVAL: Evaluation 평가
```

---

## 📚 다음 단계

- [Quality Specialists →](./16-specialist-agents-quality.md)
- [Utility Agents](./17-utility-agents.md)

---

## 🔗 관련 문서

- [← Core Agents](./14-core-agents.md)
- [→ Quality Specialists](./16-specialist-agents-quality.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

