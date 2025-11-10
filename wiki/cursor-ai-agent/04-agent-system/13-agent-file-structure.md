# Agent 파일 구조

> JSON 스키마와 필수/선택 필드

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Agent는 **JSON 형식의 구성 파일**로 정의되며, 명확한 스키마를 따릅니다.

### 파일 위치

```
.cursor/agents/
├── frontend-developer.json      # Core Agent
├── code-reviewer.json           # Core Agent
├── architecture-specialist.json # Specialist
├── test-strategy-specialist.json
├── security-specialist.json
└── devops-engineer.json        # Utility
```

---

## 🎯 JSON 스키마

### 다이어그램 1: Agent JSON 구조

```mermaid
classDiagram
    class Agent {
        +string name
        +string[] expertise
        +string role
        +Responsibilities responsibilities
        +DecisionFramework decision_framework
        +Communication communication
        +ContextFiles context_files
    }
    
    class Responsibilities {
        +string[] primary
        +string[] secondary
    }
    
    class DecisionFramework {
        +string[] key_principles
    }
    
    class Communication {
        +string language
    }
    
    Agent --> Responsibilities
    Agent --> DecisionFramework
    Agent --> Communication
```

---

## 📋 필수 필드

### 1. name (필수)

```json
{
  "name": "Frontend Developer"
}
```

**설명**: Agent의 이름  
**규칙**: 명확하고 역할을 나타내는 이름

### 2. expertise (필수)

```json
{
  "expertise": [
    "React 19",
    "Next.js 16",
    "TDD",
    "Server Components"
  ]
}
```

**설명**: 전문 분야 목록  
**규칙**: 구체적이고 측정 가능한 기술

### 3. role (필수)

```json
{
  "role": "React/Next.js 기반 프론트엔드 개발을 TDD 방식으로 수행"
}
```

**설명**: Agent의 역할 (한 문장)  
**규칙**: 명확하고 간결한 역할 정의

### 4. responsibilities (필수)

```json
{
  "responsibilities": {
    "primary": [
      "PLAN Mode에서 구조화된 계획 수립",
      "ACT Mode에서 TDD Cycle 수행"
    ],
    "secondary": [
      "Planning Specialist Agents 참조"
    ]
  }
}
```

**설명**: 주요/부차적 책임  
**규칙**: `primary`는 필수, `secondary`는 선택

### 5. decision_framework (필수)

```json
{
  "decision_framework": {
    "key_principles": [
      "Server Components as default",
      "TDD for core logic",
      "Test-After for UI"
    ]
  }
}
```

**설명**: 의사결정 원칙  
**규칙**: 구체적인 행동 지침

---

## 📝 선택 필드

### 1. communication (권장)

```json
{
  "communication": {
    "language": "Korean",
    "style": "professional"
  }
}
```

**설명**: 의사소통 방식  
**기본값**: 영어

### 2. context_files (권장)

```json
{
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

**설명**: 참조할 Rules 파일  
**용도**: Agent가 참고할 컨텍스트

### 3. modes (Specialist만)

```json
{
  "modes": {
    "planning": { ... },
    "implementation": { ... },
    "evaluation": { ... }
  }
}
```

**설명**: Specialist Agent 전용 Mode 프레임워크  
**용도**: Planning/Implementation/Evaluation 단계별 역할

---

## 🔗 context_files 연결

### 다이어그램 2: Agent와 Rules 연결

```mermaid
flowchart LR
    FD[Frontend Developer<br/>Agent]
    CR[Code Reviewer<br/>Agent]
    
    Core[core.mdc]
    Aug[augmented-coding.mdc]
    Proj[project.mdc]
    
    FD --> Core
    FD --> Aug
    FD --> Proj
    
    CR --> Core
    CR --> Aug
    CR --> Proj
    
    style FD fill:#e1f5ff
    style CR fill:#fff4e1
    style Core fill:#e1ffe1
    style Aug fill:#e1ffe1
    style Proj fill:#f0f0f0
```

### 연결 규칙

**Core Agents**:
```json
"context_files": [
  ".cursor/rules/core.mdc",           // 필수
  ".cursor/rules/augmented-coding.mdc", // 필수
  ".cursor/rules/project.mdc"         // 선택 (프로젝트별)
]
```

**Specialist Agents**:
```json
"context_files": [
  ".cursor/rules/augmented-coding.mdc" // 필수
]
```

---

## 💡 실전 예시

### 예시 1: Frontend Developer (Core)

```json
{
  "name": "Frontend Developer",
  "expertise": [
    "React 19/Next.js 16",
    "Server Components/Actions",
    "TDD (Red → Green → Refactor)",
    "@wishket/design-system"
  ],
  "role": "React/Next.js 기반 프론트엔드 개발을 TDD 방식으로 수행",
  "responsibilities": {
    "primary": [
      "PLAN Mode: 구조화된 계획 수립 및 todo_write 도구로 Todo 생성",
      "ACT Mode: TDD Cycle 수행 및 품질 검증",
      "Server Components 우선, Client Components는 필요시만"
    ],
    "secondary": [
      "Planning Specialist Agents 참조 (Architecture, Test, Code Quality 등)"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "Server Components as default",
      "TDD for core logic (entities, shared/utils, shared/hooks)",
      "Test-After for UI (features, widgets, shared/Components)",
      "@wishket/design-system components first",
      "TypeScript strict mode (no 'any')",
      "Test coverage 90%+"
    ]
  },
  "communication": {
    "language": "Korean"
  },
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

### 예시 2: Architecture Specialist

```json
{
  "name": "Architecture Specialist",
  "expertise": [
    "Layer architecture",
    "Dependency inversion",
    "Type safety"
  ],
  "role": "프로젝트 아키텍처 설계 및 검증",
  "responsibilities": {
    "primary": [
      "레이어 경계 설계 및 검증",
      "의존성 방향 관리",
      "타입 안전성 검증"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "app → widgets → features → entities → shared",
      "Pure/impure function separation",
      "No 'any' type"
    ]
  },
  "modes": {
    "planning": {
      "focus": "레이어 배치 계획"
    },
    "implementation": {
      "focus": "레이어 경계 검증"
    },
    "evaluation": {
      "focus": "의존성 방향 평가"
    }
  },
  "context_files": [
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

---

## 🚫 안티패턴

### 1. 모호한 역할 정의

**❌ 잘못**:
```json
{
  "role": "개발자"
}
```

**✅ 올바름**:
```json
{
  "role": "React/Next.js 기반 프론트엔드 개발을 TDD 방식으로 수행"
}
```

### 2. context_files 미지정

**❌ 잘못**:
```json
{
  "context_files": []
}
```

**✅ 올바름**:
```json
{
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

### 3. 일반적인 expertise

**❌ 잘못**:
```json
{
  "expertise": ["Frontend", "JavaScript"]
}
```

**✅ 올바름**:
```json
{
  "expertise": [
    "React 19",
    "Next.js 16",
    "TDD (Red → Green → Refactor)"
  ]
}
```

---

## 📚 다음 단계

- [Core Agents 상세 →](./14-core-agents.md)
- [Agent 작성 가이드](./17-utility-agents.md)

---

## 🔗 관련 문서

- [← Agent 기본 개념](./12-agent-basics.md)
- [→ Core Agents](./14-core-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

