# Agent 기본 개념

> 전문화된 AI 페르소나와 역할

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Agent는 **특정 도메인에 전문화된 AI 페르소나**로, 각각 고유한 역할과 전문성을 가집니다.

### Agent의 목적

**전문성 분리**:
- 각 Agent는 명확한 역할
- 일관된 품질과 접근 방식
- 재사용 가능한 전문 지식

---

## 🎯 Agent 계층 구조

### 다이어그램 1: Agent 분류

```mermaid
flowchart TD
    Root[Cursor AI Agent] --> Core[Core Agents]
    Root --> Specialist[Specialist Agents]
    Root --> Utility[Utility Agents]
    
    Core --> FD[Frontend Developer<br/>PLAN/ACT]
    Core --> CR[Code Reviewer<br/>EVAL]
    
    Specialist --> Dev[Development]
    Specialist --> Quality[Quality]
    
    Dev --> Arch[Architecture]
    Dev --> Test[Test Strategy]
    Dev --> CQ[Code Quality]
    Dev --> Doc[Documentation]
    
    Quality --> Perf[Performance]
    Quality --> Sec[Security]
    Quality --> A11y[Accessibility]
    Quality --> SEO[SEO]
    Quality --> DS[Design System]
    
    Utility --> DevOps[DevOps Engineer]
    Utility --> Custom[Custom Agents]
    
    style Core fill:#e1f5ff
    style Specialist fill:#fff4e1
    style Utility fill:#f0f0f0
```

---

## 🤖 Agent 분류

### 1. Core Agents (핵심 Agent)

**Frontend Developer**:
- **역할**: 기능 구현, TDD 수행
- **활성화**: PLAN/ACT Mode (자동)
- **책임**: 코드 작성, Todo 관리, 품질 기준 준수

**Code Reviewer**:
- **역할**: 품질 평가, 개선안 제시
- **활성화**: EVAL Mode (명시적 요청)
- **책임**: 다차원 평가, 웹 검색 증거, Risk Assessment

### 2. Specialist Agents (전문가 Agent)

**Development Specialists**:
- **Architecture**: 레이어, 의존성, 타입 안전성
- **Test Strategy**: TDD, Test-After, 커버리지
- **Code Quality**: SOLID, DRY, 복잡도
- **Documentation**: 문서 품질, AI 프롬프트

**Quality Specialists**:
- **Performance**: 번들 크기, 렌더링, Core Web Vitals
- **Security**: OAuth, JWT, XSS/CSRF
- **Accessibility**: WCAG 2.1 AA
- **SEO**: Metadata, 구조화 데이터
- **Design System**: 컴포넌트, 토큰

### 3. Utility Agents (유틸리티 Agent)

- **DevOps Engineer**: Docker, Datadog, 배포
- **Custom Agents**: 프로젝트별 커스텀 Agent

---

## 🔄 Agent 활성화 흐름

### 다이어그램 2: 자동 활성화 메커니즘

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant FD as Frontend Developer
    participant CR as Code Reviewer
    
    Note over U,CR: PLAN Mode
    U->>S: "새 기능 개발"
    S->>FD: 자동 활성화
    FD->>U: PLAN 출력
    
    Note over U,CR: ACT Mode
    U->>S: "ACT"
    Note over FD: 지속 활성화
    FD->>U: Implementation
    FD->>S: 자동 PLAN 복귀
    
    Note over U,CR: EVAL Mode (선택적)
    U->>S: "EVAL"
    S->>CR: 자동 활성화
    CR->>U: Evaluation
    CR->>S: Improved PLAN
```

---

## 📋 Agent 역할과 책임

### Core Agents 상세

| Agent | Mode | 활성화 | 주요 책임 |
|-------|------|-------|---------|
| Frontend Developer | PLAN/ACT | 자동 | - 요구사항 분석<br/>- TDD/Test-After 실행<br/>- Todo 작성<br/>- 품질 기준 준수 |
| Code Reviewer | EVAL | 명시적 | - 다차원 평가<br/>- 웹 검색 증거<br/>- Risk Assessment<br/>- 개선 PLAN 제시 |

### Specialist Agents 통합 방식

**Unified Specialist Pattern**:
- `modes.planning`: PLAN Mode에서 참조
- `modes.implementation`: ACT Mode에서 검증
- `modes.evaluation`: EVAL Mode에서 평가

**참조 방식**:
```
Frontend Developer (PLAN) → Planning Specialist
Frontend Developer (ACT) → Implementation Specialist
Code Reviewer (EVAL) → Evaluation Specialist
```

---

## 💡 Agent 선택 가이드

### 언제 어떤 Agent를 사용하나?

**자동 활성화** (선택 불필요):
- PLAN Mode → Frontend Developer (자동)
- ACT Mode → Frontend Developer (자동)
- EVAL Mode → Code Reviewer (자동)

**Specialist 참조** (자동 통합):
- Frontend Developer가 필요에 따라 자동 참조
- Code Reviewer가 필요에 따라 자동 참조

**Utility Agent** (명시적 참조):
```
@.cursor/agents/devops-engineer.json
```

---

## 🔍 Agent 구조 (JSON)

### 기본 스키마

```json
{
  "name": "Agent 이름",
  "expertise": ["전문 분야 1", "전문 분야 2"],
  "role": "역할 설명",
  "responsibilities": {
    "primary": ["주요 책임 1", "주요 책임 2"],
    "secondary": ["부차적 책임"]
  },
  "decision_framework": {
    "key_principles": ["원칙 1", "원칙 2"]
  },
  "communication": {
    "language": "Korean"
  },
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

**자세한 내용**: [Agent 파일 구조](./13-agent-file-structure.md)

---

## 🚫 안티패턴

### 1. Agent 수동 활성화

**❌ 잘못**:
```
User: "@.cursor/agents/frontend-developer.json을 사용해서 구현해"
```

**✅ 올바름**:
```
User: "ACT"
System: Frontend Developer 자동 활성화
```

### 2. Specialist 직접 호출

**❌ 잘못**:
```
User: "@.cursor/agents/architecture-specialist.json으로 평가해"
```

**✅ 올바름**:
```
User: "EVAL"
System: Code Reviewer가 Architecture Specialist 참조
```

### 3. Core Agent 우회

**❌ 잘못**:
```
PLAN 없이 바로 구현 시작
```

**✅ 올바름**:
```
PLAN → ACT 순서 준수
```

---

## 📚 다음 단계

- [Agent 파일 구조 →](./13-agent-file-structure.md)
- [Core Agents 상세](./14-core-agents.md)
- [Specialist Agents](./15-specialist-agents-dev.md)

---

## 🔗 관련 문서

- [← EVAL Mode](../03-modes-system/11-eval-mode.md)
- [→ Agent 파일 구조](./13-agent-file-structure.md)
- [Core Rules](../02-rules-system/05-core-rules.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

