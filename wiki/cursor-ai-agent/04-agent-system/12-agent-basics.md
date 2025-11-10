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
# Specialist Agent Modes 워크플로우

## Mode 비교 다이어그램

```mermaid
flowchart TD
    Start([개발 시작]) --> PlanMode[PLAN Mode]
    
    PlanMode --> Planning[Planning Mode<br/>계획 수립]
    Planning --> PlanOutput["📋 계획 및 전략 제시<br/>• 무엇을 어떻게 구현할지<br/>• Risk Assessment<br/>• 구현 가이이드라인"]
    
    PlanOutput --> ActMode{사용자: ACT}
    ActMode -->|ACT 입력| Implementation[Implementation Mode<br/>구현 검증]
    
    Implementation --> ImplOutput["✅ 구현 검증 결과<br/>• 계획대로 구현되었는지<br/>• 위반 사항 감지<br/>• Critical/High/Medium/Low"]
    
    ImplOutput --> ReturnPlan[자동으로 PLAN Mode로 복귀]
    ReturnPlan --> PlanMode
    
    ImplOutput --> EvalMode{사용자: EVAL}
    EvalMode -->|EVAL 입력| Evaluation[Evaluation Mode<br/>품질 평가]
    
    Evaluation --> EvalOutput["🔍 평가 및 개선 제안<br/>• 코드 품질 평가<br/>• 문제점 식별<br/>• 우선순위별 개선안"]
    
    EvalOutput --> ImprovedPlan[개선된 PLAN 생성]
    ImprovedPlan --> PlanMode
    
    style Planning fill:#e1f5ff,stroke:#0277bd,stroke-width:2px
    style Implementation fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style Evaluation fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style PlanOutput fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style ImplOutput fill:#fff9c4,stroke:#f9a825,stroke-width:2px
    style EvalOutput fill:#fce4ec,stroke:#c2185b,stroke-width:2px
```

## Specialist Agent별 Mode 상세 비교

```mermaid
graph TB
    subgraph "Planning Mode - 계획 수립"
        P1[컨텍스트 파악] --> P2[계획 수립]
        P2 --> P3[전략 제시]
        P3 --> P4[Risk Assessment]
        P4 --> P5["출력: 계획 및 가이드라인"]
    end
    
    subgraph "Implementation Mode - 구현 검증"
        I1[컨텍스트 파악] --> I2[구현 검증]
        I2 --> I3[위반 감지]
        I3 --> I4[검증 결과 보고]
        I4 --> I5["출력: 검증 결과 및 위반 사항"]
    end
    
    subgraph "Evaluation Mode - 품질 평가"
        E1[컨텍스트 파악] --> E2[코드 리뷰]
        E2 --> E3[문제점 식별]
        E3 --> E4[개선안 제시]
        E4 --> E5["출력: 평가 결과 및 개선 권장사항"]
    end
    
    style P1 fill:#e1f5ff
    style P2 fill:#e1f5ff
    style P3 fill:#e1f5ff
    style P4 fill:#e1f5ff
    style P5 fill:#c8e6c9
    
    style I1 fill:#fff3e0
    style I2 fill:#fff3e0
    style I3 fill:#fff3e0
    style I4 fill:#fff3e0
    style I5 fill:#ffe082
    
    style E1 fill:#f3e5f5
    style E2 fill:#f3e5f5
    style E3 fill:#f3e5f5
    style E4 fill:#f3e5f5
    style E5 fill:#f8bbd0
```

## Mode별 체크리스트 특성

```mermaid
mindmap
  root((Specialist Agent<br/>Modes))
    Planning
      "MUST plan"
      계획 수립
      전략 제시
      Risk Assessment
      구현 가이드라인
    Implementation
      "MUST verify"
      구현 검증
      위반 감지
      검증 결과 보고
      Critical/High/Medium/Low
    Evaluation
      "MUST verify"
      코드 리뷰
      문제점 식별
      개선안 제시
      우선순위별 권장사항
```

## Specialist Agent 종류별 Mode 적용 예시

```mermaid
graph LR
    subgraph "Architecture Specialist"
        A1[Planning<br/>레이어 배치 계획] --> A2[Implementation<br/>레이어 배치 검증] --> A3[Evaluation<br/>레이어 경계 위반 검토]
    end
    
    subgraph "Code Quality Specialist"
        C1[Planning<br/>SOLID 원칙 계획] --> C2[Implementation<br/>SOLID 원칙 검증] --> C3[Evaluation<br/>SOLID 위반 평가]
    end
    
    subgraph "Test Strategy Specialist"
        T1[Planning<br/>TDD vs Test-After 결정] --> T2[Implementation<br/>TDD 워크플로우 검증] --> T3[Evaluation<br/>테스트 품질 평가]
    end
    
    subgraph "Performance Specialist"
        P1[Planning<br/>번들 크기 최적화 계획] --> P2[Implementation<br/>번들 크기 검증] --> P3[Evaluation<br/>성능 문제 평가]
    end
    
    subgraph "Security Specialist"
        S1[Planning<br/>인증 구현 계획] --> S2[Implementation<br/>인증 구현 검증] --> S3[Evaluation<br/>보안 취약점 평가]
    end
    
    style A1 fill:#e1f5ff
    style A2 fill:#fff3e0
    style A3 fill:#f3e5f5
    
    style C1 fill:#e1f5ff
    style C2 fill:#fff3e0
    style C3 fill:#f3e5f5
    
    style T1 fill:#e1f5ff
    style T2 fill:#fff3e0
    style T3 fill:#f3e5f5
    
    style P1 fill:#e1f5ff
    style P2 fill:#fff3e0
    style P3 fill:#f3e5f5
    
    style S1 fill:#e1f5ff
    style S2 fill:#fff3e0
    style S3 fill:#f3e5f5
```

## 전체 워크플로우 타임라인

```mermaid
gantt
    title Specialist Agent Mode 워크플로우 타임라인
    dateFormat X
    axisFormat %s
    
    section Planning
    컨텍스트 파악           :a1, 0, 1
    계획 수립               :a2, after a1, 2
    전략 제시               :a3, after a2, 1
    Risk Assessment         :a4, after a3, 1
    
    section Implementation
    구현 검증               :b1, after a4, 2
    위반 감지               :b2, after b1, 1
    검증 결과 보고           :b3, after b2, 1
    
    section Evaluation
    코드 리뷰               :c1, after b3, 2
    문제점 식별             :c2, after c1, 1
    개선안 제시             :c3, after c2, 1
```

## Mode별 출력 형식 비교

```mermaid
graph TD
    subgraph "Planning Output"
        PO1[계획 및 전략]
        PO2[Risk Assessment<br/>Critical/High/Medium/Low]
        PO3[구현 가이드라인]
        PO4[파일 구조 계획]
    end
    
    subgraph "Implementation Output"
        IO1[구현 검증 결과]
        IO2[위반 사항 감지<br/>Critical/High/Medium/Low]
        IO3[검증 체크리스트]
        IO4[수정 제안]
    end
    
    subgraph "Evaluation Output"
        EO1[품질 평가 결과]
        EO2[문제점 식별<br/>Critical/High/Medium/Low]
        EO3[개선 권장사항]
        EO4[우선순위별 개선안]
    end
    
    style PO1 fill:#c8e6c9
    style PO2 fill:#c8e6c9
    style PO3 fill:#c8e6c9
    style PO4 fill:#c8e6c9
    
    style IO1 fill:#ffe082
    style IO2 fill:#ffe082
    style IO3 fill:#ffe082
    style IO4 fill:#ffe082
    
    style EO1 fill:#f8bbd0
    style EO2 fill:#f8bbd0
    style EO3 fill:#f8bbd0
    style EO4 fill:#f8bbd0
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

