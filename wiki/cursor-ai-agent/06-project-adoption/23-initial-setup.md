# 초기 셋업

> .cursor 디렉토리 구성 및 기본 설정

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

새 프로젝트에 Cursor AI Agent 시스템을 설정하는 단계별 가이드입니다.

---

## 🎯 셋업 단계

### 다이어그램 1: 초기 셋업 프로세스

```mermaid
flowchart TD
    Start([프로젝트 시작]) --> Create[.cursor 디렉토리 생성]
    
    Create --> Rules[Rules 파일 생성]
    Rules --> R1[core.mdc]
    Rules --> R2[augmented-coding.mdc]
    
    R1 --> Agents[Agents 파일 생성]
    R2 --> Agents
    
    Agents --> A1[frontend-developer.json]
    Agents --> A2[code-reviewer.json]
    
    A1 --> Optional[선택적 파일]
    A2 --> Optional
    
    Optional --> P1[project.mdc]
    Optional --> P2[styles.mdc]
    Optional --> P3[Specialist Agents]
    
    P1 --> Verify[검증]
    P2 --> Verify
    P3 --> Verify
    
    Verify --> Done[완료]
    
    style Create fill:#e1f5ff
    style Rules fill:#fff4e1
    style Agents fill:#ffe1e1
    style Done fill:#e1ffe1
```

---

## 📁 디렉토리 구조

### 기본 구조

```
.cursor/
├── rules/
│   ├── core.mdc                      # 필수: PLAN/ACT/EVAL Modes
│   ├── augmented-coding.mdc          # 필수: TDD, Code Quality
│   ├── project.mdc                   # 선택: 프로젝트 특화
│   └── styles.mdc                    # 선택: 디자인 시스템
├── agents/
│   ├── frontend-developer.json       # 필수: Core Agent
│   ├── code-reviewer.json            # 필수: Core Agent
│   ├── architecture-specialist.json  # 선택: Specialist
│   ├── test-strategy-specialist.json # 선택: Specialist
│   └── ...                           # 선택: 기타 Specialists
└── README.md                         # 선택: 가이드
```

---

## 🔧 Step-by-Step 설정

### Step 1: 디렉토리 생성

```bash
mkdir -p .cursor/rules .cursor/agents
```

### Step 2: Core Rules 생성

#### core.mdc (필수)

**템플릿 사용**:
```bash
cp templates/rules/core.mdc.template .cursor/rules/core.mdc
```

**주요 내용**:
- PLAN/ACT/EVAL Modes 정의
- Agent 자동 활성화 규칙
- Mode 전환 규칙
- 의사소통 규칙

#### augmented-coding.mdc (필수)

**템플릿 사용**:
```bash
cp templates/rules/augmented-coding.mdc.template .cursor/rules/augmented-coding.mdc
```

**주요 내용**:
- TDD Cycle (Red → Green → Refactor)
- Tidy First Approach
- Code Quality Standards
- Commit Rules

### Step 3: Core Agents 생성

#### frontend-developer.json (필수)

**템플릿 사용**:
```bash
cp templates/agents/frontend-developer.json.template .cursor/agents/frontend-developer.json
```

**커스터마이징**:
```json
{
  "name": "Frontend Developer",
  "expertise": [
    "React 19/Next.js 16",  // 프로젝트 버전
    "TDD",
    "Design System"         // 프로젝트 디자인 시스템
  ],
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"  // 있는 경우
  ]
}
```

#### code-reviewer.json (필수)

**템플릿 사용**:
```bash
cp templates/agents/code-reviewer.json.template .cursor/agents/code-reviewer.json
```

### Step 4: 선택적 파일

#### project.mdc (권장)

```bash
cp templates/rules/project.mdc.template .cursor/rules/project.mdc
```

**프로젝트 정보 추가**:
- Tech Stack
- Architecture
- Domain Models
- External Services

#### styles.mdc (UI 프로젝트)

```bash
cp templates/rules/styles.mdc.template .cursor/rules/styles.mdc
```

**디자인 시스템 정보**:
- Component Library
- Design Tokens
- Layout Guidelines

---

## 📊 파일 의존성

### 다이어그램 2: Rules와 Agents 연결

```mermaid
flowchart TD
    Core[core.mdc] --> FD[Frontend Developer]
    Core --> CR[Code Reviewer]
    
    Aug[augmented-coding.mdc] --> FD
    Aug --> CR
    Aug --> Spec[Specialist Agents]
    
    Proj[project.mdc] --> FD
    Proj --> CR
    
    Styles[styles.mdc] --> FD
    
    FD -.참조.-> Spec
    CR -.참조.-> Spec
    
    style Core fill:#e1f5ff
    style Aug fill:#fff4e1
    style FD fill:#e1ffe1
    style CR fill:#ffe1e1
```

---

## ✅ 검증 체크리스트

### 필수 파일

- [ ] `.cursor/rules/core.mdc` 존재
- [ ] `.cursor/rules/augmented-coding.mdc` 존재
- [ ] `.cursor/agents/frontend-developer.json` 존재
- [ ] `.cursor/agents/code-reviewer.json` 존재

### 파일 내용

- [ ] core.mdc: PLAN/ACT/EVAL 정의됨
- [ ] augmented-coding.mdc: TDD Cycle 설명됨
- [ ] frontend-developer.json: context_files 올바름
- [ ] code-reviewer.json: context_files 올바름

### 동작 확인

```
1. Cursor 재시작
2. "새 기능 개발해줘" 입력
3. PLAN Mode 자동 활성화 확인
4. Frontend Developer Agent 활성화 확인
```

---

## 🚫 안티패턴

### 1. 파일 누락

**❌ 나쁨**:
```
.cursor/agents/만 생성 (rules/ 없음)
```

**✅ 좋음**:
```
.cursor/rules/ + .cursor/agents/ 모두 생성
```

### 2. context_files 미설정

**❌ 나쁨**:
```json
{
  "context_files": []
}
```

**✅ 좋음**:
```json
{
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

### 3. 프로젝트 정보 누락

**❌ 나쁨**:
```
project.mdc 없이 진행 (복잡한 프로젝트)
```

**✅ 좋음**:
```
project.mdc로 도메인 정의 (명확한 컨텍스트)
```

---

## 📚 다음 단계

- [프로젝트 커스터마이징 →](./24-project-customization.md)
- [검증 가이드](./25-verification.md)
- [Templates](../templates/)

---

## 🔗 관련 문서

- [← 고급 시나리오](../05-practical-guide/22-advanced-scenarios.md)
- [→ 프로젝트 커스터마이징](./24-project-customization.md)
- [Rules 기본](../02-rules-system/04-rules-basics.md)
- [Agent 파일 구조](../04-agent-system/13-agent-file-structure.md)
- [Templates](../templates/)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

