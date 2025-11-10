# Project Rules 작성 가이드

> 프로젝트에 맞는 project.mdc와 styles.mdc 작성 방법

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

`project.mdc`는 프로젝트 특화 규칙을 정의하는 Rules 파일입니다. **core.mdc**와 **augmented-coding.mdc**는 표준이지만, **project.mdc**는 각 프로젝트마다 다르게 작성해야 합니다.

### project.mdc의 역할

**정의 내용**:
1. 프로젝트 개요
2. 기술 스택
3. 프로젝트 구조
4. 파일 명명 규칙
5. 도메인별 규칙
6. 개발 규칙

**특징**:
- ⚠️ **프로젝트마다 다름** (커스터마이징 필수)
- ✅ core.mdc와 augmented-coding.mdc 참조
- ✅ 프로젝트 컨텍스트 제공

---

## 🎯 Rules 우선순위

### 다이어그램: Rules 적용 순서

```mermaid
graph TD
    A[AI Request] --> B[Load Rules]
    
    B --> C[core.mdc<br/>표준]
    B --> D[augmented-coding.mdc<br/>표준]
    B --> E[project.mdc<br/>커스텀]
    
    C --> F{Conflict?}
    D --> F
    E --> F
    
    F -->|Yes| G[project.mdc 우선]
    F -->|No| H[모두 적용]
    
    G --> I[Final Rules]
    H --> I
```

### 우선순위 규칙

**적용 순서**: core → augmented-coding → project

**충돌 시 해결**:
1. **project.mdc 최우선**: 더 구체적인 프로젝트 규칙이 우선
2. **명시적 > 암묵적**: 명시적으로 작성된 규칙 우선
3. **참조 방식**: 중복 작성보다 참조 권장

**예시**:
```markdown
// core.mdc
- 항상 TDD 사용

// project.mdc  
- Core Logic: TDD (core.mdc 준수)
- UI Components: Test-After (프로젝트 예외)
```

---

## 📝 project.mdc 구조

### 기본 템플릿

```mermaid
graph TD
    P[project.mdc] --> F[Frontmatter]
    P --> S1[Project Overview]
    P --> S2[Tech Stack]
    P --> S3[Project Structure]
    P --> S4[File Naming]
    P --> S5[Domain Rules]
    P --> S6[Development Rules]
    
    F --> F1[description]
    F --> F2[alwaysApply: true]
```

### 필수 섹션

#### 1. Frontmatter
```yaml
---
description: Project-specific rules for [Project Name]
globs:
alwaysApply: true
---
```

#### 2. Project Overview
```markdown
## Project Overview

[프로젝트 목적, 주요 기능, 사용자]
```

#### 3. Tech Stack
```markdown
## Tech Stack

### Core Frameworks
- **Framework**: [e.g., Next.js 15]
- **React**: [e.g., React 19]
- **Language**: TypeScript 5.x

### State Management
- [e.g., React Query, Zustand]

### UI & Styling
- [e.g., Tailwind CSS, Design System]
```

#### 4. Project Structure
```markdown
## Project Structure

[프로젝트 디렉토리 구조]
```

#### 5. File Naming Convention
```markdown
## File Naming Convention

- Component: `{Feature}.tsx`
- Types: `{Feature}.types.ts`
- Tests: `{Feature}.unit.spec.tsx`
```

#### 6. Development Rules
```markdown
## Development Rules

[프로젝트 특화 개발 규칙]
```

---

## ✍️ project.mdc 작성 방법

### Step 1: 프로젝트 분석

**질문 리스트**:
- [ ] 프로젝트 목적은?
- [ ] 주요 기술 스택은?
- [ ] 디렉토리 구조는?
- [ ] 명명 규칙은?
- [ ] 특별한 도메인 규칙이 있나?

### Step 2: 템플릿 사용

**Templates 활용**:
```bash
# Template 복사
cp templates/rules/project.mdc.template .cursor/rules/project.mdc
```

**참고**: [project.mdc.template](../templates/rules/project.mdc.template)

### Step 3: 섹션별 작성

#### Project Overview
```markdown
## Project Overview

Yozm IT Frontend - IT 미디어 플랫폼

**주요 기능**:
- 아티클 조회 및 검색
- 저자 구독 및 팔로우
- 컬렉션 관리
- 뉴스레터 구독
```

#### Tech Stack
```markdown
## Tech Stack

### Core Frameworks
- **Framework**: Next.js 16.0.1 (App Router)
- **React**: 19.2.0
- **Language**: TypeScript 5.8.3

### State Management
- **State**: @tanstack/react-query 5.80.7
- **HTTP**: axios 1.9.0
```

#### Project Structure
```markdown
## Project Structure

```
src/
├── app/              # Next.js App Router
├── entities/         # Domain entities
├── features/         # Feature components
├── widgets/          # Composite widgets
└── shared/           # Common modules
```
```

#### File Naming
```markdown
## File Naming Convention

- **Component**: `{Feature}.tsx`
- **Sub-components**: `{Feature}.parts.tsx`
- **Types**: `{Feature}.types.ts`
- **Constants**: `{Feature}.constants.ts`
- **Utils**: `{Feature}.utils.ts`
- **Unit Tests**: `{Feature}.unit.spec.tsx`
- **E2E Tests**: `{Feature}.cy.ts`
```

#### Domain Rules
```markdown
## Domain Rules

### Article Domain
- 아티클 조회, 검색, 필터링
- 관련 아티클 추천

### Author Domain
- 저자 프로필, 아티클 목록
- 구독 및 팔로우 기능
```

#### Development Rules
```markdown
## Development Rules

### Code Writing
- TypeScript strict mode
- No `any` type
- Pure/Impure function separation

### Testing
- Core Logic: TDD
- UI Components: Test-After
- Coverage: 90%+
```

### Step 4: 참조 추가

**core.mdc 참조**:
```markdown
## Development Workflow

Follow PLAN/ACT/EVAL modes from core.mdc:
- PLAN: Define implementation plan
- ACT: Execute with TDD
- EVAL: Optional quality review
```

**augmented-coding.mdc 참조**:
```markdown
## TDD Strategy

Apply TDD Cycle from augmented-coding.mdc:
- Core Logic: Test-First (Red → Green → Refactor)
- UI Components: Test-After
```

---

## 🎨 styles.mdc (선택적)

### 언제 필요한가?

**필요한 경우**:
- ✅ UI 프로젝트 (웹/앱)
- ✅ 디자인 시스템 사용
- ✅ 일관된 스타일 규칙 필요

**불필요한 경우**:
- ❌ Backend API 프로젝트
- ❌ CLI 도구
- ❌ 스타일이 없는 라이브러리

### styles.mdc 구조

```markdown
---
description: Design system and styling rules
globs:
alwaysApply: true
---

## Design System

### Component Priority
1. @your-design-system components
2. Headless UI components
3. Custom components (last resort)

### Styling Rules
- Use Tailwind CSS
- Use design tokens (e.g., w- prefix)
- Use utility-first approach

### Responsive Design
- Mobile-first
- Breakpoints: mobile, tablet, desktop

## Color Tokens
- Primary: `text-primary-600`
- Secondary: `text-secondary-500`
- Gray: `text-gray-900`, `text-gray-600`

## Typography
- Use Typography component
- Variant prop for base size
- Responsive with typo-* classes
```

---

## ✅ 작성 체크리스트

### project.mdc

- [ ] **Frontmatter 작성**
  - [ ] description 명확
  - [ ] alwaysApply: true

- [ ] **Project Overview**
  - [ ] 프로젝트 목적
  - [ ] 주요 기능
  - [ ] 사용자 정의

- [ ] **Tech Stack**
  - [ ] 프레임워크 버전
  - [ ] 주요 라이브러리
  - [ ] 개발 도구

- [ ] **Project Structure**
  - [ ] 디렉토리 구조
  - [ ] 레이어 아키텍처
  - [ ] 모듈 구성

- [ ] **File Naming**
  - [ ] 컴포넌트 명명
  - [ ] 테스트 파일 명명
  - [ ] 타입 파일 명명

- [ ] **Domain Rules**
  - [ ] 주요 도메인
  - [ ] 도메인별 규칙
  - [ ] 비즈니스 로직

- [ ] **Development Rules**
  - [ ] 코드 작성 규칙
  - [ ] 테스트 전략
  - [ ] 품질 기준

- [ ] **참조 추가**
  - [ ] core.mdc 참조
  - [ ] augmented-coding.mdc 참조

### styles.mdc (선택적)

- [ ] **Design System**
  - [ ] 컴포넌트 우선순위
  - [ ] 사용 방법

- [ ] **Styling Rules**
  - [ ] CSS 프레임워크
  - [ ] 명명 규칙
  - [ ] 반응형 규칙

- [ ] **Color Tokens**
  - [ ] Primary colors
  - [ ] Secondary colors
  - [ ] Gray scale

- [ ] **Typography**
  - [ ] 컴포넌트 사용법
  - [ ] 반응형 typography

---

## 🚫 일반적인 실수

### 1. 너무 많은 중복

**❌ 잘못된 예시**:
```markdown
// project.mdc
## TDD Cycle
1. Red: Write failing test
2. Green: Implement
3. Refactor: Improve

(augmented-coding.mdc 내용 복사)
```

**✅ 올바른 예시**:
```markdown
// project.mdc
## Development Workflow
Follow TDD Cycle from augmented-coding.mdc.

**Project-Specific**:
- Core Logic: TDD
- UI Components: Test-After
```

### 2. 너무 일반적

**❌ 잘못된 예시**:
```markdown
## Tech Stack
- React
- TypeScript
```

**✅ 올바른 예시**:
```markdown
## Tech Stack
- **React**: 19.2.0 (with Server Components)
- **TypeScript**: 5.8.3 (strict mode)
- **Next.js**: 16.0.1 (App Router, Standalone Output)
```

### 3. 프로젝트 독립적 내용

**❌ 잘못된 예시**:
```markdown
// project.mdc에 작성 (X)
## SOLID Principles
- Single Responsibility
- Open/Closed
...
```

**✅ 올바른 예시**:
```markdown
// augmented-coding.mdc에 있어야 함
// project.mdc에는 참조만
```

---

## 💡 Best Practices

### 1. 프로젝트 특화 내용만

**집중할 내용**:
- ✅ 기술 스택
- ✅ 디렉토리 구조
- ✅ 도메인 규칙
- ✅ 프로젝트 컨텍스트

**피할 내용**:
- ❌ 일반적인 개발 원칙
- ❌ TDD 설명
- ❌ SOLID 원칙 설명

### 2. 참조 방식 활용

**좋은 패턴**:
```markdown
Follow TDD Cycle from augmented-coding.mdc.
Follow PLAN/ACT/EVAL modes from core.mdc.

**Project-Specific Additions**:
- [프로젝트 특화 내용만 추가]
```

### 3. 구체적인 예시

**좋은 예시**:
```markdown
## File Naming Convention

**Component**:
```typescript
// features/LoginForm/LoginForm.tsx
export const LoginForm = () => { }

// features/LoginForm/LoginForm.parts.tsx
export const LoginFormInput = () => { }
```

**Tests**:
```typescript
// features/LoginForm/LoginForm.unit.spec.tsx
describe('LoginForm', () => { })
```
```

### 4. 주기적 업데이트

**언제 업데이트**:
- ✅ 기술 스택 변경
- ✅ 프로젝트 구조 변경
- ✅ 새로운 도메인 추가
- ✅ 명명 규칙 변경

---

## 📚 다음 단계

### Modes 시스템 학습

- [Modes 개요](../03-modes-system/08-modes-overview.md)

### 프로젝트 적용

- [초기 셋업](../06-project-adoption/23-initial-setup.md)
- [프로젝트 맞춤화](../06-project-adoption/24-project-customization.md)

### Templates 활용

- [project.mdc.template](../templates/rules/project.mdc.template)
- [styles.mdc.template](../templates/rules/styles.mdc.template)

---

## 🔗 관련 문서

- [← Augmented Coding](./06-augmented-coding.md)
- [→ Modes 시스템](../03-modes-system/08-modes-overview.md)
- [Templates](../templates/)
- [README](../README.md) - Wiki 홈

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

