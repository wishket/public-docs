# Core Rules

> PLAN/ACT/EVAL Modes와 Agent 자동 활성화를 정의하는 핵심 규칙

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

`core.mdc`는 Cursor AI Agent System의 **기본 동작 방식**을 정의하는 핵심 Rules 파일입니다.

### core.mdc의 역할

**정의 내용**:
1. PLAN/ACT/EVAL Modes
2. Agent 자동 활성화 규칙
3. Mode 전환 흐름
4. 커뮤니케이션 규칙

**특징**:
- ✅ 프로젝트 독립적 (어디서나 동일)
- ✅ Always Applied (모든 대화에 적용)
- ✅ 수정 불필요 (표준)

---

## 🎯 3가지 Modes

### Mode 정의

```mermaid
stateDiagram-v2
    [*] --> PLAN: 시작 (기본 모드)
    
    PLAN --> ACT: User: "ACT"
    ACT --> PLAN: 자동 복귀
    
    PLAN --> EVAL: User: "EVAL"
    EVAL --> PLAN: 개선안 제시
    
    PLAN --> [*]: 작업 완료
```

### 1. PLAN Mode (계획)

**목적**: 구현 계획 수립

**자동 활성화 Agent**: Frontend Developer

**주요 작업**:
- 요구사항 분석
- TDD vs Test-After 전략 결정
- 파일 구조 계획
- Todo 작성 (`todo_write` tool 사용)
- 구조화된 계획 출력

**출력 형식**:
```
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
...

## ✅ Todo List
(todo_write tool로 작성)

## 🎯 Implementation Steps
...
```

**중요 규칙**:
- 🔴 Frontend Developer Agent **자동 활성화**
- 🔴 반드시 `todo_write` tool 사용하여 Todo 작성
- 🔴 모든 Todo는 `pending` 상태로 생성
- 🔴 한국어로 응답 (Frontend Developer Agent 설정)

### 2. ACT Mode (실행)

**목적**: 계획 실행 및 코드 구현

**자동 활성화 Agent**: Frontend Developer

**주요 작업**:
- PLAN의 Todo 순차 실행
- TDD Cycle 또는 Test-After 수행
- 단계별 구현 및 테스트
- 품질 체크리스트 검증
- 완료 후 자동으로 PLAN Mode 복귀

**출력 형식**:
```
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress
### Step 1: [Task Name]
✅ [Completed]

### Step 2: [Task Name]
✅ [Completed]

## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing
- ✅ ESLint: Zero errors

## 📝 Next Steps
[자동 복귀: PLAN Mode]
```

**중요 규칙**:
- 🔴 Frontend Developer Agent 계속 활성화
- 🔴 ACT 완료 후 **자동으로 PLAN Mode 복귀**
- 🔴 TDD: Red → Green → Refactor 순서 준수
- 🔴 각 단계마다 Todo 상태 업데이트

### 3. EVAL Mode (평가) - 선택적

**목적**: 코드 품질 평가 및 개선안 제시

**자동 활성화 Agent**: Code Reviewer

**주요 작업**:
- 구현 내용 분석
- 다차원 품질 평가
- 웹 검색으로 증거 수집
- Risk Assessment (Critical/High/Medium/Low)
- 개선된 PLAN 제시

**출력 형식**:
```
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
...

## ✅ Strengths
...

## ⚠️ Improvement Opportunities
**🔴 Critical:**
- [Issue + Evidence + Web search link]

**High:**
- [Issue + Evidence + Web search link]

## 🎯 Improved PLAN
...
```

**중요 규칙**:
- 🔴 Code Reviewer Agent **자동 활성화**
- 🔴 사용자가 **명시적으로 요청**해야 실행 (자동 실행 X)
- 🔴 모든 권장사항은 **웹 검색으로 검증**
- 🔴 Risk 레벨 명시 (Critical/High/Medium/Low)

---

## 🔄 Mode 전환 흐름

### 기본 흐름 (Default)

```mermaid
sequenceDiagram
    participant U as User
    participant P as PLAN Mode
    participant A as ACT Mode
    
    U->>P: Request
    P->>U: PLAN with Todos
    U->>A: "ACT"
    A->>U: Implementation
    A->>P: Auto return
```

**특징**:
- 간단하고 빠름
- 대부분의 작업에 적합
- EVAL 생략 가능

### 개선 흐름 (Optional with EVAL)

```mermaid
sequenceDiagram
    participant U as User
    participant P as PLAN Mode
    participant A as ACT Mode
    participant E as EVAL Mode
    
    U->>P: Request
    P->>U: PLAN v1
    U->>A: "ACT"
    A->>U: Implementation v1
    A->>P: Auto return
    U->>E: "EVAL"
    E->>U: Evaluation + Improvements
    E->>P: Improved PLAN v2
    U->>A: "ACT"
    A->>U: Implementation v2
```

**특징**:
- 반복적 개선
- 고품질 보장
- 학습 효과

**사용 시나리오**:
- 복잡한 기능
- 품질이 중요한 경우
- Best Practice 학습

---

## 🤖 Agent 자동 활성화

### 활성화 규칙

```mermaid
flowchart TD
    M{Current Mode?} --> |PLAN| FD[Frontend Developer<br/>Auto Activate]
    M --> |ACT| FD
    M --> |EVAL| CR[Code Reviewer<br/>Auto Activate]
    
    FD --> W1[Work in PLAN/ACT]
    CR --> W2[Work in EVAL]
```

**자동 활성화 규칙**:

| Mode | Agent | 활성화 방식 |
|------|-------|---------|
| PLAN | Frontend Developer | 🔴 자동 |
| ACT | Frontend Developer | 🔴 자동 |
| EVAL | Code Reviewer | 🔴 자동 |

**핵심 원칙**:
- 사용자는 Mode만 선택
- Agent는 시스템이 자동 선택
- 일관성 보장

### Agent 지속성

```mermaid
sequenceDiagram
    participant U as User
    participant FD as Frontend Developer
    participant CR as Code Reviewer
    
    Note over FD: PLAN Mode
    U->>FD: "로그인 폼 개발"
    FD->>U: PLAN output
    
    Note over FD: ACT Mode
    U->>FD: "ACT"
    FD->>U: Implementation
    
    Note over FD: Back to PLAN
    FD->>FD: Auto return
    
    Note over CR: EVAL Mode (optional)
    U->>CR: "EVAL"
    CR->>U: Evaluation
```

**지속성 규칙**:
- PLAN → ACT: **같은 Agent** (Frontend Developer)
- ACT → PLAN: **같은 Agent** 유지
- PLAN → EVAL: **다른 Agent** (Code Reviewer)

---

## 📝 커뮤니케이션 규칙

### Mode 출력 형식

**필수 요소**:
```
# Mode: [MODE_NAME]
## Agent: [AGENT_NAME]

[Content...]
```

**예시**:
```
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
...
```

**중요**:
- 🔴 첫 줄에 Mode 표시
- 🔴 두 번째 줄에 Agent 표시
- 🔴 일관된 형식 유지

### 응답 언어

**Frontend Developer Agent**: 한국어
**Code Reviewer Agent**: 한국어

**이유**: 한국어 프로젝트에 최적화

---

## 🔧 Todo 관리 규칙

### todo_write Tool 사용

**PLAN Mode에서**:
```typescript
todo_write({
  merge: false,  // 새로 생성
  todos: [
    {
      id: "task-1",
      content: "테스트 작성",
      status: "pending"
    },
    {
      id: "task-2",
      content: "구현",
      status: "pending"
    }
  ]
})
```

**ACT Mode에서**:
```typescript
todo_write({
  merge: true,  // 기존 업데이트
  todos: [
    {
      id: "task-1",
      status: "completed"
    }
  ]
})
```

**규칙**:
- 🔴 PLAN: `merge: false`, 모든 항목 `pending`
- 🔴 ACT: `merge: true`, 상태 업데이트
- 🔴 완료 즉시 `completed`로 변경
- 🔴 한 번에 하나씩 `in_progress`

---

## ✅ 필수 체크리스트

### PLAN Mode 체크리스트

- [ ] Mode 표시 (`# Mode: PLAN`)
- [ ] Agent 표시 (`## Agent: Frontend Developer`)
- [ ] `todo_write` tool 사용
- [ ] TDD vs Test-After 전략 명시
- [ ] 파일 구조 계획
- [ ] 품질 목표 (90%+ 커버리지)

### ACT Mode 체크리스트

- [ ] Mode 표시 (`# Mode: ACT`)
- [ ] Agent 표시 (`## Agent: Frontend Developer`)
- [ ] Todo 순차 실행
- [ ] TDD Cycle 준수 (해당 시)
- [ ] 각 단계마다 Todo 상태 업데이트
- [ ] 품질 검증 (TypeScript, Tests, ESLint)
- [ ] 자동 PLAN 복귀 메시지

### EVAL Mode 체크리스트

- [ ] Mode 표시 (`# Mode: EVAL`)
- [ ] Agent 표시 (`## Agent: Code Reviewer`)
- [ ] 다차원 평가 (Code/Architecture/Performance/Security)
- [ ] 웹 검색으로 증거 수집
- [ ] Risk Assessment (Critical/High/Medium/Low)
- [ ] 증거 링크 포함
- [ ] 개선된 PLAN 제시

---

## 🎯 실전 예시

### 시나리오: 로그인 폼 개발

#### 1. PLAN Mode
```
User: "로그인 폼 개발해줘"

System:
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
로그인 폼을 TDD 방식으로 개발합니다.

## ✅ Todo List
- [ ] 로그인 폼 테스트 작성
- [ ] 폼 컴포넌트 구현
- [ ] 유효성 검사 로직 구현
- [ ] API 연동

## 🎯 Implementation Steps
1. Red: 테스트 작성
2. Green: 구현
3. Refactor: 리팩토링
```

#### 2. ACT Mode
```
User: "ACT"

System:
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress
### Step 1: 테스트 작성 (Red)
✅ LoginForm.unit.spec.tsx 생성
✅ 기본 렌더링 테스트 작성

### Step 2: 구현 (Green)
✅ LoginForm.tsx 생성
✅ 테스트 통과

## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing
- ✅ ESLint: Zero errors

## 📝 Next Steps
자동으로 PLAN Mode로 복귀합니다.
```

#### 3. EVAL Mode (선택적)
```
User: "EVAL"

System:
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
로그인 폼이 기본 기능은 구현되었으나 개선이 필요합니다.

## ✅ Strengths
- TypeScript 타입 안전성 확보
- 테스트 커버리지 90%+

## ⚠️ Improvement Opportunities

**🔴 Critical:**
- 비밀번호 입력 시 보안 처리 부재
  - 증거: [OWASP Authentication Guide](https://...)
  
**High:**
- 접근성 (a11y) 개선 필요
  - ARIA labels 누락
  - 증거: [WCAG 2.1 Guidelines](https://...)

## 🎯 Improved PLAN
1. 비밀번호 입력 마스킹 추가
2. ARIA 레이블 추가
3. 키보드 네비게이션 개선
```

---

## 🚫 안티패턴

### 1. Mode 표시 누락

**❌ 잘못된 예시**:
```
여기 로그인 폼 계획입니다...
```

**✅ 올바른 예시**:
```
# Mode: PLAN
## Agent: Frontend Developer

여기 로그인 폼 계획입니다...
```

### 2. EVAL Mode 자동 실행

**❌ 잘못된 예시**:
```
ACT 완료 → 자동으로 EVAL 실행
```

**✅ 올바른 예시**:
```
ACT 완료 → PLAN Mode 복귀 → 사용자가 "EVAL" 입력 시에만 EVAL 실행
```

### 3. Agent 수동 선택

**❌ 잘못된 예시**:
```
User: "@Frontend Developer PLAN"
```

**✅ 올바른 예시**:
```
User: "PLAN"
System: Frontend Developer 자동 활성화
```

---

## 💡 Best Practices

### 1. 명확한 Mode 전환

**좋은 흐름**:
```
1. User: "새 기능"
2. System: PLAN Mode (Frontend Developer)
3. User: "ACT"
4. System: ACT Mode (Frontend Developer)
5. System: Auto return to PLAN
```

### 2. Todo 상태 관리

**PLAN**:
```typescript
todos: [
  { id: "task-1", content: "...", status: "pending" }
]
```

**ACT 중**:
```typescript
todos: [
  { id: "task-1", status: "in_progress" }
]
```

**ACT 완료**:
```typescript
todos: [
  { id: "task-1", status: "completed" }
]
```

### 3. EVAL 활용

**간단한 구현**: EVAL 생략
**복잡한 구현**: EVAL 활용
**학습 목적**: EVAL 적극 활용

---

## 📚 다음 단계

### Rules 시스템 계속 학습

1. **Augmented Coding**: [Augmented Coding 상세](./06-augmented-coding.md)
2. **Project Rules**: [Project Rules 가이드](./07-project-rules-guide.md)

### Modes 시스템 상세

1. **Modes 개요**: [Modes 시스템](../03-modes-system/08-modes-overview.md)
2. **각 Mode 상세**: PLAN/ACT/EVAL Mode 문서

---

## 🔗 관련 문서

- [← Rules 기본 개념](./04-rules-basics.md)
- [→ Augmented Coding](./06-augmented-coding.md)
- [Modes 시스템](../03-modes-system/08-modes-overview.md)
- [README](../README.md) - Wiki 홈

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0
