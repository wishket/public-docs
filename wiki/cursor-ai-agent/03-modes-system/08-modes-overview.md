# Modes 시스템 개요

> PLAN/ACT/EVAL - 명확한 작업 단계 구분

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Modes는 작업을 **명확한 단계**로 구분하여 체계적인 개발 워크플로우를 제공합니다.

### Modes의 목적

**3가지 Mode**:
1. **PLAN**: 계획 수립
2. **ACT**: 실행
3. **EVAL**: 평가 (선택적)

---

## 🎯 Mode 상태 머신

### 다이어그램 1: Mode 전환 흐름

```mermaid
stateDiagram-v2
    [*] --> PLAN: 시작 (기본)
    
    PLAN --> ACT: User: "ACT"
    ACT --> PLAN: 자동 복귀
    
    PLAN --> EVAL: User: "EVAL"
    EVAL --> PLAN: 개선 PLAN
    
    note right of PLAN
        Frontend Developer
        자동 활성화
    end note
    
    note right of ACT
        Frontend Developer
        지속 활성화
    end note
    
    note right of EVAL
        Code Reviewer
        자동 활성화
    end note
```

### Mode 전환 규칙

**기본 흐름** (Default):
```
[시작] → PLAN → ACT → PLAN (자동) → [반복]
```

**평가 흐름** (Optional):
```
PLAN → ACT → PLAN → EVAL → Improved PLAN → ACT → ...
```

---

## 🤖 Agent 자동 활성화

### 다이어그램 2: Mode별 Agent 매핑

```mermaid
flowchart TD
    U[User Input] --> M{Mode?}
    
    M -->|PLAN| FD[Frontend Developer]
    M -->|ACT| FD
    M -->|EVAL| CR[Code Reviewer]
    
    FD --> O1[PLAN/ACT 작업]
    CR --> O2[EVAL 작업]
    
    style FD fill:#e1f5ff
    style CR fill:#fff4e1
```

### 활성화 규칙

| Mode | Agent | 활성화 방식 | 지속성 |
|------|-------|---------|--------|
| PLAN | Frontend Developer | 🔴 자동 | PLAN → ACT 유지 |
| ACT | Frontend Developer | 🔴 자동 | ACT → PLAN 유지 |
| EVAL | Code Reviewer | 🔴 자동 | EVAL만 |

---

## 📝 각 Mode 상세

### PLAN Mode

**목적**: 구현 계획 수립

**주요 작업**:
- 요구사항 분석
- TDD vs Test-After 결정
- 파일 구조 계획
- Todo 작성 (todo_write)
- 구조화된 PLAN 출력

**출력 형식**:
```
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
## ✅ Todo List
## 🎯 Implementation Steps
```

**상세**: [PLAN Mode 문서](./09-plan-mode.md)

### ACT Mode

**목적**: 계획 실행

**주요 작업**:
- Todo 순차 실행
- TDD Cycle 수행
- 코드 구현
- 품질 검증
- 자동 PLAN 복귀

**출력 형식**:
```
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress
## ✅ Quality Checks
```

**상세**: [ACT Mode 문서](./10-act-mode.md)

### EVAL Mode

**목적**: 품질 평가 (선택적)

**주요 작업**:
- 구현 분석
- 다차원 평가
- 웹 검색 증거 수집
- Risk Assessment
- 개선 PLAN 제시

**출력 형식**:
```
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
## ⚠️ Improvement Opportunities
## 🎯 Improved PLAN
```

**상세**: [EVAL Mode 문서](./11-eval-mode.md)

---

## 🔄 Mode 전환 예시

### 기본 워크플로우

```mermaid
sequenceDiagram
    participant U as User
    participant P as PLAN
    participant A as ACT
    
    Note over U,A: 기본 흐름
    U->>P: "새 기능"
    P->>U: PLAN with Todos
    U->>A: "ACT"
    A->>U: Implementation
    A->>P: Auto return
    P->>U: Ready for next
```

### 평가 포함 워크플로우

```mermaid
sequenceDiagram
    participant U as User
    participant P as PLAN
    participant A as ACT
    participant E as EVAL
    
    U->>P: "새 기능"
    P->>U: PLAN v1
    U->>A: "ACT"
    A->>U: Implementation v1
    A->>P: Auto return
    U->>E: "EVAL"
    E->>U: Improvements
    E->>P: Improved PLAN v2
    U->>A: "ACT"
    A->>U: Implementation v2
```

---

## 💡 Best Practices

### 1. 명확한 Mode 표시

**필수**:
```
# Mode: [MODE_NAME]
## Agent: [AGENT_NAME]
```

### 2. Mode별 역할 준수

- **PLAN**: 계획만, 구현 X
- **ACT**: 구현만
- **EVAL**: 평가만

### 3. EVAL은 선택적

**사용 시나리오**:
- ✅ 복잡한 기능
- ✅ 품질 중요
- ✅ 학습 목적

**생략 가능**:
- ⚪ 간단한 기능
- ⚪ 시간 제약

---

## 🚫 안티패턴

### 1. Mode 혼합

**❌ 잘못**:
```
PLAN 중에 구현 시작
```

**✅ 올바름**:
```
PLAN 완료 → ACT 시작
```

### 2. EVAL 자동 실행

**❌ 잘못**:
```
ACT → 자동 EVAL
```

**✅ 올바름**:
```
ACT → PLAN → (User: EVAL) → EVAL
```

---

## 📚 다음 단계

### Modes 상세 학습

1. [PLAN Mode](./09-plan-mode.md)
2. [ACT Mode](./10-act-mode.md)
3. [EVAL Mode](./11-eval-mode.md)

### 실전 워크플로우

- [기본 워크플로우](../05-practical-guide/18-basic-workflow.md)

---

## 🔗 관련 문서

- [← Project Rules 가이드](../02-rules-system/07-project-rules-guide.md)
- [→ PLAN Mode](./09-plan-mode.md)
- [Core Rules](../02-rules-system/05-core-rules.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

