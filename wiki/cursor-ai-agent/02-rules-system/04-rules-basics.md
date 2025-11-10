# Rules 기본 개념 (Rules Basics)

> Rules는 AI Assistant의 행동 원칙을 정의하는 설정 파일입니다.

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Rules는 `.mdc` (Markdown with Cursor) 포맷으로 작성된 설정 파일로, AI Assistant에게 **무엇을**, **어떻게** 개발할지 지시합니다.

### Rules의 역할

```mermaid
graph LR
    R[Rules] --> A[AI Assistant]
    A --> C[High Quality Code]
    
    R --> R1["개발 원칙"]
    R --> R2["코드 기준"]
    R --> R3["프로세스"]
```

**핵심 기능**:
- AI Assistant의 행동 정의
- 개발 방법론 제시
- 코드 품질 기준 설정
- Mode와 Agent 제어

---

## 📁 .mdc 파일 포맷

### 기본 구조

```markdown
---
description: Rules 파일 설명
globs:
alwaysApply: true
---

# Rules 제목

## 섹션 1
내용...

## 섹션 2
내용...
```

### YAML Frontmatter

#### `description`
**목적**: Rules 파일 설명

**예시**:
```yaml
description: Core system rules for PLAN/ACT/EVAL modes and agent activation
```

#### `globs`
**목적**: 특정 파일 패턴에만 적용 (선택적)

**예시**:
```yaml
globs:
  - "**/*.tsx"
  - "**/*.ts"
```

**권장**: 비워두기 (모든 파일에 적용)

#### `alwaysApply`
**목적**: 항상 적용 여부

**값**:
- `true`: 모든 대화에서 항상 적용 (권장)
- `false`: 특정 조건에서만 적용

**권장**: `true` (일관성 보장)

---

## 📂 Rules 파일 구조

### 다이어그램: Rules 파일 구조

```mermaid
graph TD
    ROOT[".cursor/rules/"] --> CORE["core.mdc"]
    ROOT --> AUG["augmented-coding.mdc"]
    ROOT --> PROJ["project.mdc"]
    ROOT --> STYLE["styles.mdc (optional)"]
    
    CORE --> C1["YAML Frontmatter"]
    CORE --> C2["Modes 정의"]
    CORE --> C3["Agent 활성화"]
    
    AUG --> A1["YAML Frontmatter"]
    AUG --> A2["TDD Cycle"]
    AUG --> A3["Tidy First"]
    AUG --> A4["Code Quality"]
    
    PROJ --> P1["YAML Frontmatter"]
    PROJ --> P2["프로젝트 구조"]
    PROJ --> P3["기술 스택"]
    PROJ --> P4["도메인 규칙"]
```

### Rules 파일 종류

#### 1. core.mdc (필수)
**역할**: 시스템 기본 동작

**포함 내용**:
- PLAN/ACT/EVAL Modes 정의
- Agent 자동 활성화 규칙
- Mode 전환 흐름
- 커뮤니케이션 규칙

**특징**:
- ✅ 프로젝트 독립적
- ✅ Always Applied
- ✅ 수정 불필요 (표준)

#### 2. augmented-coding.mdc (필수)
**역할**: 개발 방법론

**포함 내용**:
- TDD Cycle (Red → Green → Refactor)
- Tidy First Approach
- 코드 품질 기준 (SOLID, DRY)
- 커밋 규칙
- AI 모니터링 체크포인트

**특징**:
- ✅ 방법론 중심
- ✅ 언어/프레임워크 독립적
- ✅ 수정 불필요 (표준)

#### 3. project.mdc (프로젝트별 커스터마이징)
**역할**: 프로젝트 특화 규칙

**포함 내용**:
- 기술 스택 (React, Next.js 등)
- 프로젝트 구조
- 파일 명명 규칙
- 도메인별 규칙
- 개발 규칙 (코딩 컨벤션)

**특징**:
- ⚠️ 프로젝트마다 다름
- ✅ core + augmented 참조
- 🔧 커스터마이징 필요

#### 4. styles.mdc (선택적)
**역할**: 디자인 시스템 및 스타일 가이드

**포함 내용**:
- 디자인 시스템 사용법
- 스타일 작성 규칙
- 컴포넌트 우선순위

**특징**:
- ⚠️ UI 프로젝트만 필요
- ⚠️ 프로젝트마다 다름
- 🔧 커스터마이징 필요

---

## 🔗 Rules 간 관계

### 참조 구조

```mermaid
graph TD
    C[core.mdc<br/>표준] --> P[project.mdc<br/>커스텀]
    A[augmented-coding.mdc<br/>표준] --> P
    
    P --> APP[Application Code]
    
    C -.->|참조| A
    C -.->|참조| P
    A -.->|참조| P
```

**관계 설명**:
- `core.mdc`: 기본 동작 제공 (독립)
- `augmented-coding.mdc`: 방법론 제공 (독립)
- `project.mdc`: core + augmented를 참조하여 적용

### 우선순위

**로드 순서**: core → augmented-coding → project

**충돌 시 해결**:
- 더 구체적인 Rules 우선
- project.mdc가 최우선
- 명시적 규칙 > 암묵적 규칙

---

## 📝 Rules 작성 가이드

### Frontmatter 작성

```yaml
---
description: |
  Clear, concise description of what this rules file contains.
  Can be multi-line.
globs:
  - "**/*.ts"
  - "**/*.tsx"
alwaysApply: true
---
```

**Best Practices**:
- `description`: 명확하고 간결하게
- `globs`: 특별한 이유 없으면 비워두기
- `alwaysApply`: 일반적으로 `true`

### 마크다운 본문 작성

```markdown
## 섹션 제목

### 하위 섹션

**규칙**:
- 항목 1
- 항목 2

**예시**:
```typescript
// 코드 예시
```

**중요**: 🔴로 강조할 내용 표시
```

**Best Practices**:
- 명확한 섹션 구조 (##, ###)
- 불릿 포인트 활용
- 코드 예시 포함
- 🔴 마커로 필수 사항 강조

---

## 🎯 Rules 작성 원칙

### 1. 명확성 (Clarity)

**나쁜 예시**:
```markdown
- 코드를 잘 작성하세요
```

**좋은 예시**:
```markdown
- TypeScript strict mode 사용: `any` 타입 금지
- 테스트 커버리지 90% 이상 유지
- 함수는 10-20줄 이하로 작성
```

### 2. 구체성 (Specificity)

**나쁜 예시**:
```markdown
- 테스트를 작성하세요
```

**좋은 예시**:
```markdown
**TDD Cycle**:
1. Red: 실패하는 테스트 작성
2. Green: 최소한의 코드로 통과
3. Refactor: 구조 개선

**파일 명명**:
- 테스트: `{Feature}.unit.spec.tsx`
- 컴포넌트: `{Feature}.tsx`
```

### 3. 실행 가능성 (Actionability)

**나쁜 예시**:
```markdown
- 품질을 고려하세요
```

**좋은 예시**:
```markdown
**품질 체크리스트**:
- [ ] ESLint 오류 0개
- [ ] TypeScript 타입 명시
- [ ] 테스트 통과 (yarn test:unit)
- [ ] 커버리지 90%+ (yarn test:coverage)
```

### 4. 일관성 (Consistency)

**원칙**:
- 용어 통일 (예: "Component" vs "컴포넌트")
- 형식 통일 (예: 불릿 포인트 스타일)
- 구조 통일 (예: 섹션 순서)

---

## ⚙️ Rules 로딩 방식

### Agent가 Rules를 읽는 방법

```mermaid
sequenceDiagram
    participant A as Agent
    participant CF as context_files
    participant R as Rules Files
    
    A->>CF: Read context_files list
    CF-->>A: [core.mdc, augmented-coding.mdc, project.mdc]
    
    loop For each file
        A->>R: Read .mdc file
        R-->>A: YAML + Markdown content
        A->>A: Parse and apply rules
    end
    
    A->>A: Generate output based on rules
```

### Agent JSON의 context_files

**예시**:
```json
{
  "name": "Frontend Developer",
  "version": "1.0.0",
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

**동작**:
1. Agent 활성화
2. `context_files` 읽기
3. 각 Rules 파일 로드
4. Rules 기반으로 동작

---

## 📊 Rules 적용 범위

### Always Applied Rules

```mermaid
flowchart TD
    A[User Request] --> B[Load Rules]
    B --> C[core.mdc]
    B --> D[augmented-coding.mdc]
    B --> E[project.mdc]
    
    C --> F[Apply to ALL conversations]
    D --> F
    E --> F
    
    F --> G[AI Response]
```

**특징**:
- `alwaysApply: true` 설정
- 모든 대화에서 적용
- 일관성 보장

### Conditional Rules (선택적)

```yaml
---
description: TypeScript specific rules
globs:
  - "**/*.ts"
  - "**/*.tsx"
alwaysApply: false
---
```

**특징**:
- 특정 파일에만 적용
- `globs` 패턴 매칭
- 조건부 활성화

---

## 🔄 Rules 수정 및 적용

### 수정 프로세스

```mermaid
flowchart LR
    A[Edit .mdc file] --> B[Save]
    B --> C[Restart Cursor]
    C --> D[Test with simple prompt]
    D --> E{Works?}
    E -->|Yes| F[Done]
    E -->|No| G[Debug]
    G --> A
```

**주의사항**:
1. **.mdc 파일 수정 후 Cursor 재시작** 필요
2. 간단한 프롬프트로 테스트
3. Agent 활성화 확인
4. Rules 적용 확인

### 테스트 방법

**간단한 테스트**:
```
User: "PLAN: Hello World 출력"

Expected Output:
# Mode: PLAN
## Agent: Frontend Developer
...
```

**Agent 활성화 확인**:
- Mode 출력 확인
- Agent 이름 출력 확인
- Rules 기반 응답 확인

---

## 🚫 일반적인 실수

### 1. Frontmatter 누락

**❌ 잘못된 예시**:
```markdown
# My Rules

## Section 1
...
```

**✅ 올바른 예시**:
```markdown
---
description: My custom rules
alwaysApply: true
---

# My Rules

## Section 1
...
```

### 2. 너무 모호한 규칙

**❌ 잘못된 예시**:
```markdown
- 좋은 코드를 작성하세요
```

**✅ 올바른 예시**:
```markdown
- TypeScript strict mode 활성화
- 함수당 복잡도 10 이하 유지
- 테스트 커버리지 90% 이상
```

### 3. Rules 간 충돌

**문제**:
```markdown
// core.mdc
- 항상 TDD 사용

// project.mdc
- UI 컴포넌트는 Test-After 사용
```

**해결**:
```markdown
// project.mdc
- Core Logic: TDD (core.mdc 준수)
- UI Components: Test-After (프로젝트 예외)
```

### 4. 너무 긴 Rules 파일

**문제**: 5000줄 이상의 거대한 파일

**해결**: 파일 분리
- `core.mdc`: Mode/Agent
- `augmented-coding.mdc`: 방법론
- `project.mdc`: 프로젝트
- `domain-rules.mdc`: 도메인별 (추가)

---

## 💡 Best Practices

### 1. 표준 Rules는 수정하지 않기

**권장**:
- `core.mdc`: 그대로 사용
- `augmented-coding.mdc`: 그대로 사용
- `project.mdc`: 커스터마이징

**이유**: 표준 Rules는 검증된 방법론

### 2. project.mdc는 참조 중심

**나쁜 방식** (중복):
```markdown
// project.mdc
## TDD Cycle
1. Red: 테스트 작성
2. Green: 구현
3. Refactor: 리팩토링
(augmented-coding.mdc 내용 복사)
```

**좋은 방식** (참조):
```markdown
// project.mdc
## Development Workflow
- Follow TDD Cycle from augmented-coding.mdc
- Core Logic: Test-First
- UI Components: Test-After
```

### 3. 명확한 섹션 구조

**권장 구조**:
```markdown
---
description: ...
alwaysApply: true
---

# Rules 제목

## 📖 Overview
[개요]

## 🎯 Core Principles
[핵심 원칙]

## 📝 Development Rules
[개발 규칙]

## 🔧 Tools & Setup
[도구 및 설정]

## ✅ Quality Checklist
[품질 체크리스트]
```

---

## 📚 다음 단계

### Rules 시스템 상세 학습

1. **Core Rules**: [Core Rules 상세](./05-core-rules.md)
2. **Augmented Coding**: [Augmented Coding 상세](./06-augmented-coding.md)
3. **Project Rules**: [Project Rules 작성 가이드](./07-project-rules-guide.md)

### 실습

- [초기 셋업](../06-project-adoption/23-initial-setup.md)
- [프로젝트 맞춤화](../06-project-adoption/24-project-customization.md)

---

## 🔗 관련 문서

- [← 시스템 아키텍처](../01-system-overview/03-architecture.md)
- [→ Core Rules](./05-core-rules.md)
- [README](../README.md) - Wiki 홈

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

