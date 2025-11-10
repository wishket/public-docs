# 시스템 아키텍처 (Architecture)

> Cursor AI Agent System의 전체 구조와 실행 흐름

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

이 문서는 Cursor AI Agent System의 전체 아키텍처를 설명합니다:
- 디렉토리 구조
- 파일 간 관계
- 실행 흐름
- 데이터 흐름

---

## 🏗️ 디렉토리 구조

### 기본 구조

#### 다이어그램 1: 디렉토리 트리

```mermaid
graph TD
    ROOT[".cursor/"] --> RULES["rules/"]
    ROOT --> AGENTS["agents/"]
    
    RULES --> R1["core.mdc"]
    RULES --> R2["augmented-coding.mdc"]
    RULES --> R3["project.mdc"]
    RULES --> R4["styles.mdc (optional)"]
    
    AGENTS --> A1["frontend-developer.json"]
    AGENTS --> A2["code-reviewer.json"]
    AGENTS --> A3["architecture-specialist.json"]
    AGENTS --> A4["test-strategy-specialist.json"]
    AGENTS --> A5["performance-specialist.json"]
    AGENTS --> A6["security-specialist.json"]
    AGENTS --> A7["... other specialists"]
```

### 상세 구조

```
project-root/
└── .cursor/
    ├── rules/
    │   ├── core.mdc                    # Modes, Agent 활성화
    │   ├── augmented-coding.mdc        # TDD, Tidy First
    │   ├── project.mdc                 # 프로젝트 특화 규칙
    │   └── styles.mdc                  # (선택) 디자인 시스템
    │
    └── agents/
        ├── frontend-developer.json     # Core Agent
        ├── code-reviewer.json          # Core Agent
        ├── architecture-specialist.json # Specialist
        ├── test-strategy-specialist.json
        ├── performance-specialist.json
        ├── security-specialist.json
        ├── accessibility-specialist.json
        ├── seo-specialist.json
        ├── design-system-specialist.json
        ├── documentation-specialist.json
        ├── code-quality-specialist.json
        └── devops-engineer.json        # Utility Agent
```

---

## 🔗 파일 간 관계

### Rules 간 관계

```mermaid
graph TD
    C[core.mdc] --> P[project.mdc]
    A[augmented-coding.mdc] --> P
    
    C --> C1["Modes 정의"]
    C --> C2["Agent 활성화"]
    
    A --> A1["TDD 원칙"]
    A --> A2["품질 기준"]
    
    P --> P1["프로젝트 구조"]
    P --> P2["기술 스택"]
    
    C1 -.->|참조| P1
    A1 -.->|참조| P1
```

**관계**:
- `core.mdc`: 기본 동작 정의
- `augmented-coding.mdc`: 방법론 정의
- `project.mdc`: core + augmented를 참조하여 프로젝트에 적용

### Agent와 Rules 관계

```mermaid
graph LR
    A[Agent JSON] --> CF[context_files]
    
    CF --> R1[core.mdc]
    CF --> R2[augmented-coding.mdc]
    CF --> R3[project.mdc]
    
    R1 --> B[Agent Behavior]
    R2 --> B
    R3 --> B
```

**동작 방식**:
1. Agent는 `context_files`에 Rules 경로 지정
2. Agent 활성화 시 Rules 읽기
3. Rules 기반으로 동작 수행

**예시**:
```json
{
  "name": "Frontend Developer",
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

### Agent 간 관계

```mermaid
graph TD
    CA[Core Agents] --> FD[Frontend Developer]
    CA --> CR[Code Reviewer]
    
    FD -.->|Reference| SA[Specialist Agents]
    CR -.->|Reference| SA
    
    SA --> AS[Architecture]
    SA --> TS[Test Strategy]
    SA --> PS[Performance]
    SA --> SS[Security]
```

**통합 방식**:
- **Core Agents**: 자동 활성화, 주도적 역할
- **Specialist Agents**: Core가 필요시 참조
- **중복 방지**: Specialist는 프레임워크만 제공, Core가 통합

---

## ⚙️ 실행 흐름

### 전체 실행 흐름

#### 다이어그램 2: End-to-End 실행 흐름

```mermaid
sequenceDiagram
    participant U as User
    participant CS as Cursor System
    participant R as Rules
    participant M as Mode System
    participant A as Agent
    participant T as Tools
    participant C as Codebase
    
    Note over U,C: Phase 1: PLAN
    U->>CS: "새 기능 개발"
    CS->>R: Load all Rules
    R-->>CS: core + augmented + project
    CS->>M: Enter PLAN Mode
    M->>A: Activate Frontend Developer
    A->>R: Read context_files
    R-->>A: Development guidelines
    A->>A: Analyze requirements
    A->>T: Call todo_write
    T-->>A: Todos created
    A->>U: Structured PLAN
    
    Note over U,C: Phase 2: ACT
    U->>M: "ACT"
    M->>A: Continue Frontend Developer
    A->>C: Write test (Red)
    C-->>A: Test fails
    A->>C: Implement code (Green)
    C-->>A: Test passes
    A->>C: Refactor
    A->>U: Implementation complete
    M->>M: Auto return to PLAN
    
    Note over U,C: Phase 3: EVAL (optional)
    U->>M: "EVAL"
    M->>A: Activate Code Reviewer
    A->>C: Analyze implementation
    A->>T: Web search
    T-->>A: Evidence & links
    A->>A: Multi-dimensional evaluation
    A->>U: Improvement recommendations
    M->>M: Return to PLAN
```

### Mode별 상세 흐름

#### PLAN Mode

```mermaid
flowchart TD
    A[User Request] --> B[Load Rules]
    B --> C[Activate Frontend Developer]
    C --> D[Read context_files]
    D --> E{Code Type?}
    E -->|Core Logic| F[TDD Strategy]
    E -->|UI Component| G[Test-After Strategy]
    F --> H[Create PLAN]
    G --> H
    H --> I[Write Todos]
    I --> J[Output Structured Plan]
```

#### ACT Mode

```mermaid
flowchart TD
    A[User: ACT] --> B[Frontend Developer Active]
    B --> C{Strategy?}
    C -->|TDD| D[Write Test - Red]
    D --> E[Implement - Green]
    E --> F[Refactor]
    F --> G{More todos?}
    C -->|Test-After| H[Implement]
    H --> I[Write Tests]
    I --> G
    G -->|Yes| C
    G -->|No| J[Quality Check]
    J --> K[Auto return to PLAN]
```

#### EVAL Mode

```mermaid
flowchart TD
    A[User: EVAL] --> B[Activate Code Reviewer]
    B --> C[Analyze Implementation]
    C --> D[Multi-dimensional Evaluation]
    D --> E{Critical/High Issues?}
    E -->|Yes| F[Web Search]
    F --> G[Gather Evidence]
    G --> H[Risk Assessment]
    E -->|No| H
    H --> I[Create Improved PLAN]
    I --> J[Return to PLAN Mode]
```

---

## 📊 데이터 흐름

### Agent Context Loading

```mermaid
flowchart LR
    A[Agent Activation] --> B[Read context_files]
    B --> C[core.mdc]
    B --> D[augmented-coding.mdc]
    B --> E[project.mdc]
    
    C --> F[Mode Rules]
    D --> F[TDD Rules]
    E --> F[Project Context]
    
    F --> G[Agent Behavior]
```

### Todo 데이터 흐름

```mermaid
sequenceDiagram
    participant FD as Frontend Developer
    participant TW as todo_write tool
    participant U as User
    participant AT as ACT Mode
    
    FD->>TW: Create todos (pending)
    TW-->>U: Display plan
    U->>AT: Execute ACT
    AT->>TW: Update todo (in_progress)
    AT->>AT: Complete work
    AT->>TW: Update todo (completed)
    TW-->>U: Progress tracking
```

### 웹 검색 데이터 흐름 (EVAL Mode)

```mermaid
sequenceDiagram
    participant CR as Code Reviewer
    participant WS as Web Search Tool
    participant U as User
    
    CR->>CR: Identify issue
    CR->>WS: Search best practices
    WS-->>CR: Results + Links
    CR->>CR: Analyze evidence
    CR->>U: Recommendation with evidence
```

---

## 🔄 Mode 상태 전환

### 상태 머신

```mermaid
stateDiagram-v2
    [*] --> PLAN: 시스템 시작
    
    PLAN --> ACT: User command
    ACT --> PLAN: Auto return (기본)
    
    PLAN --> EVAL: User command (선택)
    EVAL --> PLAN: With improvements
    
    PLAN --> [*]: Work complete
    
    note right of ACT: Frontend Developer Agent
    note right of EVAL: Code Reviewer Agent
    note right of PLAN: Frontend Developer Agent
```

### Agent 활성화 규칙

```mermaid
flowchart TD
    M{Current Mode?} -->|PLAN| FD[Frontend Developer]
    M -->|ACT| FD
    M -->|EVAL| CR[Code Reviewer]
    
    FD --> SA{Need Specialist?}
    CR --> SA
    
    SA -->|Yes| SP[Reference Specialist Framework]
    SA -->|No| OUT[Output Result]
    SP --> OUT
```

---

## 🎯 확장성

### 새로운 Agent 추가

```mermaid
flowchart TD
    A[New Requirement] --> B{Agent Type?}
    
    B -->|Core| C[Auto-activation needed]
    B -->|Specialist| D[Unified pattern]
    B -->|Utility| E[On-demand]
    
    C --> F[Modify core.mdc]
    C --> G[Create agent.json]
    
    D --> H[Create specialist.json]
    H --> I[Add modes: planning/implementation/evaluation]
    
    E --> J[Create utility.json]
    
    F --> K[Test activation]
    G --> K
    I --> K
    J --> K
```

### 새로운 Rules 추가

```mermaid
flowchart LR
    A[New Rule Needed] --> B[Create .mdc file]
    B --> C[Add to Agent context_files]
    C --> D[Test loading]
    D --> E{Works?}
    E -->|Yes| F[Done]
    E -->|No| G[Debug]
    G --> C
```

---

## 🧩 컴포넌트 간 통신

### Agent ↔ Rules

```mermaid
sequenceDiagram
    participant A as Agent
    participant R as Rules
    
    A->>R: Read context_files
    R-->>A: PLAN Mode 정의
    R-->>A: TDD 원칙
    R-->>A: 프로젝트 구조
    
    A->>A: Apply guidelines
    A->>A: Generate output
```

**방식**: 
- Agent는 Rules를 읽기만 함 (단방향)
- Rules는 수동으로 작성/수정
- Agent는 Rules 기반으로 자동 동작

### Mode ↔ Agent

```mermaid
sequenceDiagram
    participant M as Mode System
    participant A as Agent Registry
    
    M->>M: Detect mode change
    M->>A: Query agent for mode
    A-->>M: Return agent instance
    M->>M: Activate agent
```

**방식**:
- Mode 변경 시 적절한 Agent 자동 활성화
- Agent는 Mode에 종속

### Agent ↔ Tools

```mermaid
sequenceDiagram
    participant A as Agent
    participant T as Tools
    participant E as External Services
    
    A->>T: todo_write
    T-->>A: Todos created
    
    A->>T: web_search
    T->>E: Search query
    E-->>T: Results
    T-->>A: Evidence & links
    
    A->>T: read_file / write_file
    T-->>A: File operations
```

**사용 가능한 Tools**:
- `todo_write`: Todo 작성 및 관리
- `web_search`: 웹 검색 (EVAL Mode)
- `read_file`, `write_file`: 파일 조작
- `codebase_search`: 코드베이스 검색

---

## 📐 레이어 아키텍처

### 계층 구조

```mermaid
graph TD
    subgraph "Layer 1: User Interface"
        U[User Input]
    end
    
    subgraph "Layer 2: Mode System"
        M[PLAN / ACT / EVAL]
    end
    
    subgraph "Layer 3: Agent System"
        CA[Core Agents]
        SA[Specialist Agents]
    end
    
    subgraph "Layer 4: Rules System"
        R[Rules Files]
    end
    
    subgraph "Layer 5: Execution"
        T[Tools]
        C[Codebase]
    end
    
    U --> M
    M --> CA
    CA -.-> SA
    CA --> R
    SA --> R
    CA --> T
    T --> C
```

**레이어 역할**:
1. **User Interface**: 사용자 입력 (PLAN, ACT, EVAL)
2. **Mode System**: 작업 단계 관리
3. **Agent System**: 전문성 제공
4. **Rules System**: 원칙과 기준 정의
5. **Execution**: 실제 작업 수행

### 의존성 방향

```
User → Modes → Agents → Rules → Tools → Codebase
```

**원칙**: 
- 상위 레이어는 하위 레이어에 의존
- 하위 레이어는 상위 레이어를 모름
- 단방향 의존성

---

## 🔄 완전한 실행 사이클

### 기본 사이클 (PLAN → ACT)

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant M as Mode
    participant FD as Frontend Developer
    participant R as Rules
    participant C as Code
    
    U->>M: "로그인 폼 개발"
    M->>M: Enter PLAN
    M->>FD: Activate
    FD->>R: Read Rules
    R-->>FD: TDD 원칙, 구조 가이드
    FD->>FD: Create plan
    FD->>U: PLAN output + todos
    
    U->>M: "ACT"
    M->>M: Enter ACT
    FD->>C: Write test
    C-->>FD: Test fails (Red)
    FD->>C: Implement
    C-->>FD: Test passes (Green)
    FD->>C: Refactor
    FD->>U: Implementation done
    M->>M: Return to PLAN
```

### 확장 사이클 (PLAN → ACT → EVAL → ACT)

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant FD as Frontend Developer
    participant CR as Code Reviewer
    participant WS as Web Search
    
    Note over U,WS: v1 Implementation
    FD->>U: Basic implementation
    
    Note over U,WS: Evaluation
    U->>CR: "EVAL"
    CR->>CR: Analyze code
    CR->>WS: Search best practices
    WS-->>CR: Evidence
    CR->>U: Improvements + evidence
    
    Note over U,WS: v2 Implementation  
    U->>FD: "ACT"
    FD->>U: Improved implementation
    
    Note over U,WS: Re-evaluation
    U->>CR: "EVAL"
    CR->>U: "Production ready ✅"
```

---

## 🎯 핵심 패턴

### 1. Auto-Activation Pattern

**원칙**: Mode 변경 시 Agent 자동 활성화

```mermaid
flowchart LR
    A[Mode Change] --> B{Which Mode?}
    B -->|PLAN| C[Activate Frontend Developer]
    B -->|ACT| C
    B -->|EVAL| D[Activate Code Reviewer]
```

**장점**:
- 사용자는 Mode만 선택
- Agent 선택 자동화
- 일관성 보장

### 2. Reference Pattern

**원칙**: Core Agent가 Specialist 프레임워크 참조

```mermaid
sequenceDiagram
    participant CA as Core Agent
    participant SF as Specialist Framework
    
    CA->>CA: Working on task
    CA->>SF: Need guidance
    SF-->>CA: Provide framework
    CA->>CA: Apply framework
```

**장점**:
- 중복 방지
- 모듈화
- 확장 용이

### 3. Evidence-Based Pattern

**원칙**: EVAL Mode에서 웹 검색으로 증거 수집

```mermaid
flowchart TD
    A[Issue Identified] --> B[Web Search]
    B --> C[Analyze Results]
    C --> D[Extract Evidence]
    D --> E[Recommendation + Link]
```

**장점**:
- 추측이 아닌 증거
- 최신 Best Practice
- 학습 효과

---

## 📚 다음 단계

### Rules 시스템 상세 학습

1. [Rules 기본 개념](../02-rules-system/04-rules-basics.md)
2. [Core Rules](../02-rules-system/05-core-rules.md)
3. [Augmented Coding](../02-rules-system/06-augmented-coding.md)

### Modes 시스템 상세 학습

1. [Modes 개요](../03-modes-system/08-modes-overview.md)
2. [PLAN Mode](../03-modes-system/09-plan-mode.md)
3. [ACT Mode](../03-modes-system/10-act-mode.md)
4. [EVAL Mode](../03-modes-system/11-eval-mode.md)

### Agents 시스템 상세 학습

1. [Agent 기본 개념](../04-agent-system/12-agent-basics.md)
2. [Agent 파일 구조](../04-agent-system/13-agent-file-structure.md)
3. [Core Agents](../04-agent-system/14-core-agents.md)

---

## 🔗 관련 문서

- [← 핵심 개념](./02-core-concepts.md)
- [Rules 시스템 →](../02-rules-system/04-rules-basics.md)
- [README](../README.md) - Wiki 홈

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

