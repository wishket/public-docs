# Mermaid Syntax Guide

올바른 Mermaid 문법으로 다이어그램을 작성하기 위한 가이드입니다.

## 🚨 일반적인 구문 오류와 해결법

### 1. 주석 (Comments)

#### ❌ 잘못된 예시
```mermaid
# 이것은 주석이 아닙니다 (Markdown 주석)
graph LR
    A --> B
```

#### ✅ 올바른 예시
```mermaid
%% 이것이 올바른 Mermaid 주석입니다
%% 여러 줄 주석은 각 줄마다 %% 사용
graph LR
    A --> B
```

**규칙**: Mermaid에서는 `%%`를 사용하여 주석을 작성합니다.

---

### 2. 다이어그램 제목

#### ❌ 잘못된 예시
```mermaid
# 다이어그램 제목
graph LR
    A --> B
```

#### ✅ 올바른 예시

**마크다운 섹션으로 분리:**
```markdown
#### 다이어그램 1: 시스템 구성

```mermaid
graph LR
    A --> B
```
```

**규칙**: 다이어그램 제목은 Mermaid 블록 밖에 마크다운 헤딩으로 작성합니다.

---

### 3. 특수 문자 처리

#### ❌ 잘못된 예시
```mermaid
graph LR
    A[괄호()가 있는 텍스트] --> B
    C[따옴표'가 있는 텍스트] --> D
```

#### ✅ 올바른 예시
```mermaid
graph LR
    A["괄호()가 있는 텍스트"] --> B
    C["따옴표'가 있는 텍스트"] --> D
    E[일반 텍스트] --> F
```

**규칙**: 
- 특수문자(괄호, 따옴표 등)가 포함된 레이블은 큰따옴표로 감쌉니다
- 일반 텍스트는 대괄호만 사용 가능

---

### 4. 한글 레이블

#### ✅ 한글 사용 가능
```mermaid
graph LR
    A[규칙] --> B[모드]
    C[에이전트] --> D[결과]
```

**규칙**: 한글 레이블은 문제없이 사용 가능합니다.

---

### 5. 노드 ID와 레이블 분리

#### ❌ 공백 포함된 ID
```mermaid
graph LR
    Frontend Developer --> Code Reviewer
```

#### ✅ ID와 레이블 분리
```mermaid
graph LR
    FD[Frontend Developer] --> CR[Code Reviewer]
```

**규칙**: 
- 노드 ID는 공백 없이 작성 (예: `FD`, `CR`)
- 레이블은 `[]` 안에 공백 포함 가능

---

### 6. 화살표 타입

```mermaid
graph LR
    A --> B    %% 실선 화살표
    C -.-> D   %% 점선 화살표
    E ==> F    %% 굵은 화살표
    G --x H    %% X 표시 화살표
```

**규칙**: 
- `-->`: 기본 화살표
- `-.->`: 점선 (optional, 참조 관계)
- `==>`: 강조 (중요한 흐름)
- `--x`: 종료/차단

---

### 7. 서브그래프 (Subgraph)

#### ✅ 올바른 서브그래프
```mermaid
graph TD
    subgraph Core
        A[Frontend Developer]
        B[Code Reviewer]
    end
    subgraph Specialist
        C[Architecture]
        D[Security]
    end
    A --> C
    B --> D
```

**규칙**: 
- `subgraph 이름` ... `end`로 그룹화
- 서브그래프 간 연결 가능

---

## 📋 다이어그램 타입별 기본 문법

### flowchart / graph

```mermaid
flowchart TD
    Start[시작] --> Decision{결정}
    Decision -->|Yes| ActionA[액션 A]
    Decision -->|No| ActionB[액션 B]
    ActionA --> End[종료]
    ActionB --> End
```

**방향**:
- `TD` / `TB`: Top to Down (위→아래)
- `BT`: Bottom to Top (아래→위)
- `LR`: Left to Right (왼→오)
- `RL`: Right to Left (오→왼)

---

### sequenceDiagram

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant D as Database
    
    U->>S: Request
    S->>D: Query
    D-->>S: Response
    S-->>U: Result
```

**규칙**:
- `participant X as Name`: 참여자 정의
- `->>`: 동기 메시지
- `-->>`: 응답 메시지
- `--)`: 비동기 메시지

---

### stateDiagram-v2

```mermaid
stateDiagram-v2
    [*] --> State1
    State1 --> State2: 전환 조건
    State2 --> State3
    State3 --> [*]
```

**규칙**:
- `[*]`: 시작/종료 상태
- `-->`: 상태 전환
- `: 설명`: 전환 조건 추가

---

### classDiagram

```mermaid
classDiagram
    class Agent {
        +name: string
        +version: string
        +activate()
    }
    class Rule {
        +description: string
        +apply()
    }
    Agent --> Rule
```

**규칙**:
- `class 이름 { ... }`: 클래스 정의
- `+`: public, `-`: private, `#`: protected
- `-->`: 관계 표시

---

## ✅ Best Practices

1. **주석은 `%%` 사용**
   ```mermaid
   %% 이것은 주석입니다
   graph LR
       A --> B
   ```

2. **제목은 마크다운으로 분리**
   ```markdown
   #### 워크플로우 다이어그램
   
   ```mermaid
   flowchart TD
       A --> B
   ```
   ```

3. **특수문자는 큰따옴표로 감싸기**
   ```mermaid
   graph LR
       A["특수문자()가 있는 레이블"] --> B
   ```

4. **간결하게 유지 (5-7개 노드)**
   ```mermaid
   %% 너무 복잡한 다이어그램은 여러 개로 분리
   flowchart LR
       A --> B --> C
   ```

5. **일관된 명명 규칙**
   ```mermaid
   graph TD
       %% 노드 ID는 대문자 약어 사용
       FD[Frontend Developer]
       CR[Code Reviewer]
       FD --> CR
   ```

---

## 🔧 일반적인 렌더링 오류 해결

### 오류 1: "Syntax error in graph"

**원인**: 잘못된 주석 문법 (`#` 사용)

**해결**: `%%`로 변경

### 오류 2: "Parse error on line X"

**원인**: 특수문자가 포함된 레이블을 큰따옴표로 감싸지 않음

**해결**: `A["특수문자()""]` 형식 사용

### 오류 3: 다이어그램이 렌더링되지 않음

**원인**: 
- 닫히지 않은 서브그래프
- 잘못된 방향 지정자
- 존재하지 않는 노드 참조

**해결**: 
- 모든 서브그래프에 `end` 추가
- 올바른 방향 지정자 사용 (`TD`, `LR` 등)
- 노드 ID 일치 확인

---

## 📚 추가 참고 자료

- [Mermaid 공식 문서](https://mermaid.js.org/)
- [Mermaid Live Editor](https://mermaid.live/) - 실시간 테스트

---

**작성일**: 2025-11-10
**버전**: 1.0.0

