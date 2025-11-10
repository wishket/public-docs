# Mermaid Style Guide

Wiki 문서의 Mermaid 다이어그램 일관성을 위한 스타일 가이드입니다.

## 🎨 핵심 원칙

1. **간결함**: 하나의 다이어그램에 5-7개 노드 제한
2. **명확성**: 레이블은 짧고 명확하게
3. **일관성**: 같은 개념은 같은 노드 ID 사용
4. **중복 설명**: 텍스트 내용을 시각적으로 보완 (대체 아님)

---

## 📐 다이어그램 크기

### ✅ 적절한 크기
```mermaid
flowchart LR
    A[Start] --> B[Process]
    B --> C[End]
```

**5-7개 노드**: 가독성이 좋고 이해하기 쉬움

### ❌ 너무 큰 다이어그램
```mermaid
%% 10개 이상의 노드는 여러 다이어그램으로 분리
flowchart TD
    A --> B --> C --> D --> E
    F --> G --> H --> I --> J
    K --> L --> M --> N --> O
```

**해결책**: 큰 다이어그램은 여러 개의 작은 다이어그램으로 분리

---

## 🎯 명명 규칙

### 노드 ID 규칙

```mermaid
graph LR
    %% 짧은 대문자 약어 사용
    FD[Frontend Developer]
    CR[Code Reviewer]
    AS[Architecture Specialist]
    
    FD --> CR
    CR --> AS
```

**규칙**:
- 2-4자의 대문자 약어
- 의미있는 축약어 사용
- 일관성 유지

### 공통 약어

| 약어 | 의미 |
|------|------|
| FD | Frontend Developer |
| CR | Code Reviewer |
| AS | Architecture Specialist |
| PS | Performance Specialist |
| SS | Security Specialist |
| ACC | Accessibility Specialist |
| SEO | SEO Specialist |
| DS | Design System Specialist |
| TS | Test Strategy Specialist |
| CQ | Code Quality Specialist |
| DOC | Documentation Specialist |

---

## 📝 레이블 작성

### 한글 레이블
```mermaid
graph LR
    A[시작] --> B[처리]
    B --> C[완료]
```

**좋음**: 간결하고 명확

### 영문 레이블
```mermaid
graph LR
    A[Start] --> B[Process]
    B --> C[Complete]
```

**좋음**: 국제적 호환성

### 혼용 (프로젝트에 따라)
```mermaid
graph LR
    A[PLAN Mode] --> B[실행]
    B --> C[EVAL Mode]
```

**허용**: 고유명사는 영문, 설명은 한글

---

## 🎨 다이어그램 방향

### 좌우 (LR)

```mermaid
flowchart LR
    A[Input] --> B[Process] --> C[Output]
```

**사용**: 순차적 프로세스, 시간 흐름

### 상하 (TD)

```mermaid
flowchart TD
    A[Parent] --> B[Child 1]
    A --> C[Child 2]
```

**사용**: 계층 구조, 분기

---

## 🔗 화살표 스타일

### 기본 화살표 (-->)
```mermaid
graph LR
    A --> B
```
**사용**: 일반적인 흐름, 의존성

### 점선 (-.->)
```mermaid
graph LR
    A -.-> B
```
**사용**: 선택적 관계, 참조

### 굵은 화살표 (==>)
```mermaid
graph LR
    A ==> B
```
**사용**: 중요한 흐름, 강조

### 레이블 있는 화살표
```mermaid
graph LR
    A -->|Yes| B
    A -->|No| C
```
**사용**: 조건, 의사결정

---

## 🖼️ 노드 모양

### 사각형 `[]`
```mermaid
graph LR
    A[Process]
```
**사용**: 일반 프로세스, 상태

### 둥근 사각형 `()`
```mermaid
graph LR
    A(Start/End)
```
**사용**: 시작/종료점

### 마름모 `{}`
```mermaid
graph TD
    A{Decision}
```
**사용**: 의사결정, 조건 분기

### 원 `(())`
```mermaid
graph LR
    A((Event))
```
**사용**: 이벤트, 트리거

---

## 🎨 서브그래프 활용

```mermaid
graph TD
    subgraph "Core Agents"
        FD[Frontend Developer]
        CR[Code Reviewer]
    end
    
    subgraph "Specialist Agents"
        AS[Architecture]
        PS[Performance]
    end
    
    FD --> AS
    CR --> PS
```

**사용**: 그룹화, 논리적 구분

---

## 📊 다이어그램 타입별 스타일

### flowchart / graph

```mermaid
flowchart TD
    Start[시작] --> Process[처리]
    Process --> Decision{조건}
    Decision -->|Yes| Success[성공]
    Decision -->|No| Failure[실패]
```

**특징**: 프로세스 흐름 표현

### sequenceDiagram

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    
    U->>S: Request
    S-->>U: Response
```

**특징**: 시간순 상호작용

### stateDiagram-v2

```mermaid
stateDiagram-v2
    [*] --> State1
    State1 --> State2: Transition
    State2 --> [*]
```

**특징**: 상태 전환

---

## ✅ Best Practices

### 1. 제목과 설명 분리

```markdown
#### 다이어그램 1: 워크플로우

이 다이어그램은 기본 워크플로우를 보여줍니다.

```mermaid
flowchart LR
    A --> B --> C
```

**설명**: 다이어그램 위에 마크다운 제목과 설명 추가
```

### 2. 주석 활용

```mermaid
%% 이것은 주석입니다
%% 복잡한 로직은 주석으로 설명
flowchart TD
    A --> B
```

### 3. 일관된 간격

```mermaid
%% 좋음: 일관된 들여쓰기
flowchart TD
    A[Start]
    B[Process]
    C[End]
    
    A --> B
    B --> C
```

### 4. 논리적 그룹화

```mermaid
graph TD
    %% Group 1: Input
    A[User Input]
    B[Validation]
    
    %% Group 2: Process
    C[Process Data]
    D[Transform]
    
    A --> B --> C --> D
```

---

## 🚫 피해야 할 패턴

### ❌ 너무 많은 노드
```mermaid
%% 15개 이상의 노드: 가독성 저하
```

**해결**: 여러 다이어그램으로 분리

### ❌ 불명확한 레이블
```mermaid
graph LR
    A[a] --> B[b] --> C[c]
```

**해결**: 의미있는 레이블 사용

### ❌ 복잡한 교차
```mermaid
graph TD
    A --> B
    A --> C
    B --> D
    C --> D
    D --> A
```

**해결**: 구조 단순화 또는 분리

---

## 📏 문서 내 다이어그램 배치

### 권장 구조

```markdown
## 섹션 제목

### 개념 설명 (텍스트)
이 섹션은 핵심 개념을 설명합니다...

#### 다이어그램 1: 개념 시각화

```mermaid
graph LR
    A --> B
```

### 상세 설명 (텍스트)
다이어그램에서 본 것처럼...
```

### 다이어그램 개수

- **개요 섹션**: 1개 (전체 구조)
- **상세 섹션**: 1-2개 (구체적 흐름)
- **예제 섹션**: 1개 (실습 흐름)

**총 3-5개 다이어그램 per 문서** (권장)

---

## 🔧 렌더링 테스트

다이어그램 작성 후 반드시 테스트:

1. **GitHub Markdown**: GitHub에서 렌더링 확인
2. **Mermaid Live Editor**: https://mermaid.live/ 에서 테스트
3. **로컬 Markdown 뷰어**: VSCode, Obsidian 등

---

## 📚 참고 자료

- [Mermaid 공식 문서](https://mermaid.js.org/)
- [Mermaid Live Editor](https://mermaid.live/)
- [Mermaid Syntax Guide](./mermaid-syntax-guide.md)

---

**작성일**: 2025-11-10
**버전**: 1.0.0

