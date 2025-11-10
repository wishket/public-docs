# 핵심 개념 (Core Concepts)

> Rules, Modes, Agents - 시스템을 구성하는 3가지 핵심 요소

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent System은 세 가지 핵심 개념으로 구성됩니다:

1. **Rules**: 무엇을 어떻게 할지 정의
2. **Modes**: 언제, 어떤 단계로 할지 구분
3. **Agents**: 누가, 어떤 전문성으로 할지 결정

이 세 요소가 유기적으로 결합되어 고품질 AI 협업 환경을 만듭니다.

---

## 1️⃣ Rules (규칙)

### 개념

**Rules는 AI Assistant에게 제공되는 개발 원칙과 기준입니다.**

#### 다이어그램 1: Rules 구조

```mermaid
graph TD
    R[Rules System] --> C[Core Rules]
    R --> A[Augmented Coding Rules]
    R --> P[Project Rules]
    
    C --> C1[Modes 정의]
    C --> C2[Agent 활성화]
    C --> C3[커뮤니케이션]
    
    A --> A1[TDD Cycle]
    A --> A2[Tidy First]
    A --> A3[코드 품질]
    
    P --> P1[기술 스택]
    P --> P2[프로젝트 구조]
    P --> P3[도메인 규칙]
```

### Rules의 종류

#### Core Rules (`core.mdc`)
**역할**: 시스템의 기본 동작 방식 정의

**내용**:
- PLAN/ACT/EVAL Modes 정의
- Agent 자동 활성화 규칙
- Mode 전환 흐름
- 커뮤니케이션 규칙

**특징**: 
- ✅ 프로젝트 독립적 (어디서나 동일)
- ✅ Always Applied (항상 적용)

#### Augmented Coding Rules (`augmented-coding.mdc`)
**역할**: 개발 방법론과 품질 기준 정의

**내용**:
- TDD Cycle (Red → Green → Refactor)
- Tidy First Approach (구조/동작 분리)
- 코드 품질 기준 (SOLID, DRY)
- 커밋 규칙
- AI 모니터링 체크포인트

**특징**:
- ✅ 방법론 중심 (Kent Beck의 Augmented Coding)
- ✅ 언어/프레임워크 독립적

#### Project Rules (`project.mdc`)
**역할**: 프로젝트 특화 규칙 정의

**내용**:
- 기술 스택 정보
- 프로젝트 구조
- 파일 명명 규칙
- 도메인별 규칙

**특징**:
- ⚠️ 프로젝트마다 다름 (커스터마이징 필요)
- ✅ Core Rules와 Augmented Coding을 참조

#### Styles Rules (`styles.mdc`) - 선택적
**역할**: 디자인 시스템 및 스타일 가이드

**내용**:
- 디자인 시스템 컴포넌트 사용법
- 스타일 작성 규칙
- 반응형 디자인 가이드

**특징**:
- ⚠️ UI 프로젝트에서만 필요
- ⚠️ 프로젝트마다 다름

### Rules 파일 포맷

Rules는 `.mdc` (Markdown with Cursor) 포맷으로 작성됩니다:

```markdown
---
description: 규칙 설명
globs:
alwaysApply: true
---

# 규칙 제목

## 섹션 1
내용...

## 섹션 2
내용...
```

**YAML Frontmatter**:
- `description`: 규칙 설명
- `globs`: 적용 파일 패턴 (선택적)
- `alwaysApply`: 항상 적용 여부 (true 권장)

---

## 2️⃣ Modes (모드)

### 개념

**Modes는 작업을 명확한 단계로 구분하는 워크플로우입니다.**

#### 다이어그램 2: Modes 흐름

```mermaid
stateDiagram-v2
    [*] --> PLAN: 시작 (기본)
    
    PLAN --> ACT: User types "ACT"
    ACT --> PLAN: 자동 복귀
    
    PLAN --> EVAL: User types "EVAL"
    EVAL --> PLAN: 개선안 제시
    
    PLAN --> [*]: 작업 완료
```

### 3가지 Modes

#### PLAN Mode (계획)
**목적**: 구현 계획 수립

**동작**:
1. 요구사항 분석
2. TDD vs Test-After 전략 결정
3. 파일 구조 계획
4. Todo 작성 (todo_write tool)
5. 구조화된 계획 출력

**Agent**: Frontend Developer (자동 활성화)

**출력**:
```
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
...

## ✅ Todo List
...
```

#### ACT Mode (실행)
**목적**: 계획 실행 및 코드 구현

**동작**:
1. PLAN에서 정의한 Todo 실행
2. TDD Cycle 또는 Test-After 워크플로우 진행
3. 단계별 구현 및 테스트
4. 품질 체크리스트 검증
5. 자동으로 PLAN Mode로 복귀

**Agent**: Frontend Developer (자동 활성화)

**출력**:
```
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress
...

## ✅ Quality Checks
...
```

#### EVAL Mode (평가) - 선택적
**목적**: 코드 품질 평가 및 개선안 제시

**동작**:
1. 구현 내용 분석
2. 다차원 품질 평가 (코드/아키텍처/성능/보안 등)
3. 웹 검색으로 증거 수집
4. Risk Assessment (Critical/High/Medium/Low)
5. 개선된 PLAN 제시

**Agent**: Code Reviewer (자동 활성화)

**출력**:
```
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
...

## ⚠️ Improvement Opportunities
...
```

**중요**: EVAL은 자동 실행되지 않습니다. 사용자가 명시적으로 요청해야 합니다.

### Mode 전환 흐름

#### 기본 흐름 (Default)
```
PLAN → (User: ACT) → ACT → PLAN (자동 복귀)
```

**사용 시나리오**: 간단한 구현, 시간 제약

#### 개선 흐름 (Optional)
```
PLAN → ACT → PLAN → (User: EVAL) → EVAL → Improved PLAN → ACT → ...
```

**사용 시나리오**: 복잡한 기능, 품질 중요, 학습 목적

---

## 3️⃣ Agents (에이전트)

### 개념

**Agents는 특정 역할과 전문성을 가진 AI Assistant의 페르소나입니다.**

#### 다이어그램 3: Agents 계층

```mermaid
graph TD
    A[Agent System] --> CA[Core Agents]
    A --> SA[Specialist Agents]
    A --> UA[Utility Agents]
    
    CA --> CA1[Frontend Developer]
    CA --> CA2[Code Reviewer]
    
    SA --> SA1[Architecture Specialist]
    SA --> SA2[Test Strategy Specialist]
    SA --> SA3[Performance Specialist]
    SA --> SA4[Security Specialist]
    SA --> SA5[Accessibility Specialist]
    SA --> SA6[SEO Specialist]
    SA --> SA7[Design System Specialist]
    SA --> SA8[Documentation Specialist]
    SA --> SA9[Code Quality Specialist]
    
    UA --> UA1[DevOps Engineer]
    UA --> UA2[Custom Agents...]
```

### Agent 분류

#### Core Agents (핵심 에이전트)
**특징**: 자동 활성화

**종류**:
1. **Frontend Developer Agent**
   - 활성화: PLAN Mode, ACT Mode
   - 역할: 계획 수립, 코드 구현
   - 전문성: TDD, 컴포넌트 개발, 테스트 작성

2. **Code Reviewer Agent**
   - 활성화: EVAL Mode
   - 역할: 코드 품질 평가, 개선안 제시
   - 전문성: 다차원 평가, 웹 검색, Risk Assessment

#### Specialist Agents (전문가 에이전트)
**특징**: Core Agents가 필요시 참조

**역할**: 특정 영역의 깊이 있는 가이드 제공

**통합 방식**:
- Core Agent → Specialist Agent 프레임워크 참조
- Planning/Implementation/Evaluation 모드별 가이드
- 중복 방지 (Reference only)

**예시**:
```json
{
  "name": "Architecture Specialist",
  "modes": {
    "planning": "아키텍처 계획 프레임워크",
    "implementation": "아키텍처 구현 검증",
    "evaluation": "아키텍처 품질 평가"
  }
}
```

#### Utility Agents (유틸리티 에이전트)
**특징**: 필요시 수동 활용

**역할**: 특수 목적 작업 지원

**예시**: DevOps Engineer (인프라, 모니터링)

### Agent 활성화 방식

#### 1. 자동 활성화 (Core Agents)

```mermaid
flowchart LR
    A[User: PLAN] --> B[Auto: Frontend Developer]
    C[User: ACT] --> B
    D[User: EVAL] --> E[Auto: Code Reviewer]
```

**규칙**:
- PLAN/ACT Mode → Frontend Developer 자동 활성화
- EVAL Mode → Code Reviewer 자동 활성화
- 사용자는 Mode만 선택, Agent는 자동

#### 2. 참조 방식 (Specialist Agents)

```mermaid
sequenceDiagram
    participant CA as Core Agent
    participant SA as Specialist Agent
    
    CA->>CA: 작업 수행 중
    CA->>SA: 프레임워크 참조
    SA-->>CA: 가이드 제공
    CA->>CA: 가이드 적용
```

**규칙**:
- Core Agent가 필요시 Specialist 프레임워크 참조
- 중복 방지 (Rules에 내용 복사 X, 참조만)
- Modes별 가이드 (planning/implementation/evaluation)

---

## 🔗 3가지 요소의 상호작용

### 전체 흐름

#### 다이어그램 4: 시스템 상호작용

```mermaid
sequenceDiagram
    participant U as User
    participant M as Modes
    participant A as Agents
    participant R as Rules
    participant C as Codebase
    
    U->>M: Request (PLAN)
    M->>R: Load Rules
    R-->>M: Core + Augmented + Project
    M->>A: Activate Frontend Developer
    A->>R: Read context_files
    R-->>A: Development guidelines
    A->>U: Structured PLAN with Todos
    
    U->>M: ACT
    M->>A: Execute with Frontend Developer
    A->>C: Implement (TDD Cycle)
    C-->>A: Tests pass
    A->>U: Implementation complete
    
    U->>M: EVAL (optional)
    M->>A: Activate Code Reviewer
    A->>R: Quality standards
    A->>A: Web search for evidence
    A->>U: Evaluation with improvements
```

### 실제 예시

#### 시나리오: 새로운 기능 개발

**1. PLAN Mode**
```
User: "로그인 폼 만들어줘"

System:
1. Mode: PLAN 진입
2. Rules: core.mdc, augmented-coding.mdc 로드
3. Agent: Frontend Developer 자동 활성화
4. Agent: Augmented Coding Rules 읽고 TDD 전략 결정
5. Agent: Todo 작성 (todo_write tool)
6. Output: 구조화된 계획 제시
```

**2. ACT Mode**
```
User: "ACT"

System:
1. Mode: ACT 진입
2. Agent: Frontend Developer 계속 활동
3. Agent: TDD Cycle 실행
   - Red: 테스트 작성
   - Green: 구현
   - Refactor: 리팩토링
4. Agent: 품질 체크리스트 검증
5. Output: 구현 완료 보고
6. Mode: 자동으로 PLAN 복귀
```

**3. EVAL Mode (선택적)**
```
User: "EVAL"

System:
1. Mode: EVAL 진입
2. Agent: Code Reviewer 자동 활성화
3. Agent: 다차원 품질 평가
   - Code Quality
   - Architecture
   - Performance
   - Security
   - Accessibility
4. Agent: 웹 검색으로 증거 수집
5. Agent: Risk Assessment (Critical/High/Medium/Low)
6. Output: 개선안 제시
7. Mode: PLAN으로 복귀 (개선된 계획)
```

---

## 🎯 각 요소의 역할

### Rules의 역할

**"무엇을", "어떻게"를 정의**

```mermaid
graph LR
    R[Rules] --> W[What: 무엇을]
    R --> H[How: 어떻게]
    
    W --> W1[TDD 사용]
    W --> W2[90%+ 커버리지]
    W --> W3[타입 안전성]
    
    H --> H1[Red-Green-Refactor]
    H --> H2[Tidy First]
    H --> H3[No Mocking]
```

**예시**:
- "TDD를 사용한다" (What)
- "Red → Green → Refactor 순서로" (How)

### Modes의 역할

**"언제", "어떤 단계"를 정의**

```mermaid
graph LR
    M[Modes] --> W[When: 언제]
    M --> S[Stage: 단계]
    
    W --> W1[계획 시점]
    W --> W2[구현 시점]
    W --> W3[평가 시점]
    
    S --> S1[PLAN 단계]
    S --> S2[ACT 단계]
    S --> S3[EVAL 단계]
```

**예시**:
- "구현 전에 계획한다" (When)
- "PLAN → ACT → EVAL 순서로" (Stage)

### Agents의 역할

**"누가", "어떤 전문성"을 정의**

```mermaid
graph LR
    A[Agents] --> W[Who: 누가]
    A --> E[Expertise: 전문성]
    
    W --> W1[Frontend Developer]
    W --> W2[Code Reviewer]
    W --> W3[Specialists]
    
    E --> E1[TDD 전문]
    E --> E2[품질 평가 전문]
    E --> E3[영역별 전문]
```

**예시**:
- "Frontend Developer가" (Who)
- "TDD 전문성으로 구현한다" (Expertise)

---

## 💡 핵심 원칙

### 1. 분리된 관심사 (Separation of Concerns)

**Rules**: 무엇을, 어떻게  
**Modes**: 언제, 어떤 단계  
**Agents**: 누가, 어떤 전문성

각 요소는 독립적이면서도 유기적으로 연결됩니다.

### 2. 자동화 우선 (Automation First)

**자동 활성화**:
- PLAN/ACT → Frontend Developer (자동)
- EVAL → Code Reviewer (자동)

**수동 개입 최소화**:
- 사용자는 Mode만 선택
- Agent는 시스템이 자동 선택

### 3. 품질 보장 (Quality Assurance)

**Always Applied Rules**:
- 모든 작업에 Rules 자동 적용
- 일관된 품질 기준 유지

**Mandatory Checklists**:
- 각 Agent는 필수 체크리스트 보유
- 체크리스트 미준수 시 경고

### 4. 증거 기반 (Evidence-Based)

**EVAL Mode**:
- 웹 검색으로 Best Practice 검증
- 추측이 아닌 증거 기반 권장사항
- 공식 문서 및 연구 자료 참조

---

## 🔄 작동 원리

### 단순화된 흐름

```mermaid
flowchart TD
    A[User Request] --> B[Load Rules]
    B --> C[Determine Mode]
    C --> D[Activate Agent]
    D --> E[Execute with Guidelines]
    E --> F[Output Result]
    F --> G{More work?}
    G -->|Yes| A
    G -->|No| H[Done]
```

### 상세 흐름

1. **User Request**: 사용자가 작업 요청
2. **Load Rules**: core.mdc, augmented-coding.mdc, project.mdc 로드
3. **Determine Mode**: PLAN/ACT/EVAL 판단
4. **Activate Agent**: Mode에 따라 적절한 Agent 활성화
5. **Read context_files**: Agent가 Rules 파일 읽기
6. **Execute**: Agent가 Rules 기반으로 작업 수행
7. **Output**: 구조화된 결과 제공
8. **Mode Transition**: 다음 Mode로 전환

---

## 📚 다음 단계

### 더 알아보기

1. **Rules 시스템 상세**
   - [Rules 기본 개념](../02-rules-system/04-rules-basics.md)
   - [Core Rules](../02-rules-system/05-core-rules.md)
   - [Augmented Coding](../02-rules-system/06-augmented-coding.md)

2. **Modes 시스템 상세**
   - [Modes 개요](../03-modes-system/08-modes-overview.md)
   - [PLAN Mode](../03-modes-system/09-plan-mode.md)
   - [ACT Mode](../03-modes-system/10-act-mode.md)
   - [EVAL Mode](../03-modes-system/11-eval-mode.md)

3. **Agents 시스템 상세**
   - [Agent 기본 개념](../04-agent-system/12-agent-basics.md)
   - [Core Agents](../04-agent-system/14-core-agents.md)

### 실습 시작

프로젝트에 바로 적용하고 싶다면:
- [초기 셋업](../06-project-adoption/23-initial-setup.md)

---

## 🔗 관련 문서

- [← 시스템 소개](./01-introduction.md)
- [→ 시스템 아키텍처](./03-architecture.md)
- [README](../README.md) - Wiki 홈

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

