# Glossary

> 용어 사전

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent 시스템에서 사용되는 주요 용어와 개념입니다.

---

## A

### ACT Mode
PLAN에서 정의된 계획을 실행하는 모드. Frontend Developer Agent가 자동 활성화되며, TDD Cycle을 통해 구현합니다.

### Agent
특정 역할과 전문성을 가진 AI 엔티티. Core Agents, Specialist Agents, Utility Agents로 분류됩니다.

### Augmented Coding
Kent Beck이 제시한 AI 협업 코딩 방법론. Vibe Coding과 달리 코드 품질, 복잡도, 테스트, 커버리지를 중시합니다.

---

## C

### context_files
Agent가 참조할 Rules 파일 목록. Agent JSON의 필수 필드입니다.

### Core Agents
PLAN/ACT/EVAL Mode에서 자동 활성화되는 핵심 Agent. Frontend Developer와 Code Reviewer가 포함됩니다.

---

## E

### EVAL Mode
코드 품질을 평가하고 개선 사항을 제안하는 모드. 사용자가 명시적으로 요청해야 하며, Code Reviewer Agent가 자동 활성화됩니다.

---

## G

### Green
TDD Cycle의 두 번째 단계. 실패하는 테스트를 통과시키기 위한 최소한의 코드를 작성합니다.

---

## M

### Mode
AI 작동 방식을 정의하는 상태. PLAN, ACT, EVAL 세 가지가 있습니다.

---

## P

### PLAN Mode
기능 구현 계획을 수립하는 모드. Frontend Developer Agent가 자동 활성화되며, todo_write 도구로 Todo 리스트를 생성합니다.

### Pure Function
부작용(Side Effect)이 없는 함수. 동일한 입력에 항상 동일한 출력을 반환합니다.

---

## R

### Red
TDD Cycle의 첫 번째 단계. 실패하는 테스트를 먼저 작성합니다.

### Refactor
TDD Cycle의 세 번째 단계. 테스트를 통과하는 코드를 개선하고 중복을 제거합니다.

### Rules
AI의 행동을 정의하는 `.mdc` 파일. core.mdc, augmented-coding.mdc, project.mdc, styles.mdc 등이 있습니다.

---

## S

### Server Component
Next.js의 기본 컴포넌트. 서버에서 렌더링되며, 클라이언트 번들 크기를 줄입니다.

### Specialist Agent
특정 도메인에 전문화된 Agent. Architecture, Test Strategy, Performance, Security 등이 있습니다.

---

## T

### TDD (Test-Driven Development)
테스트를 먼저 작성하는 개발 방법론. Red → Green → Refactor 사이클을 따릅니다.

### Test-After
UI 컴포넌트에 적용하는 테스트 전략. 구현 후 테스트를 작성합니다.

### Test-First
Core Logic에 적용하는 TDD 전략. 테스트를 먼저 작성합니다.

### Tidy First
구조적 변경과 행동 변경을 분리하는 접근법. 리팩토링을 먼저 하고, 기능을 추가합니다.

### todo_write
Todo 리스트를 관리하는 Cursor 도구. PLAN Mode에서 필수로 사용합니다.

---

## U

### Utility Agent
특정 작업을 수행하는 Agent. DevOps Engineer 등이 포함됩니다.

---

## V

### Vibe Coding
코드 품질을 고려하지 않고 동작만 중시하는 방식. Augmented Coding과 대비됩니다.

---

## W

### WCAG (Web Content Accessibility Guidelines)
웹 접근성 표준. WCAG 2.1 AA 준수를 목표로 합니다.

---

## 약어

| 약어 | 전체 | 설명 |
|------|------|------|
| TDD | Test-Driven Development | 테스트 주도 개발 |
| BDD | Behavior-Driven Development | 행동 주도 개발 |
| SOLID | Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion | 객체 지향 설계 원칙 |
| DRY | Don't Repeat Yourself | 중복 제거 원칙 |
| WCAG | Web Content Accessibility Guidelines | 웹 접근성 가이드라인 |
| SEO | Search Engine Optimization | 검색 엔진 최적화 |
| LCP | Largest Contentful Paint | 최대 콘텐츠풀 페인트 |
| FID | First Input Delay | 최초 입력 지연 |
| CLS | Cumulative Layout Shift | 누적 레이아웃 이동 |
| OWASP | Open Web Application Security Project | 오픈 웹 애플리케이션 보안 프로젝트 |
| JWT | JSON Web Token | JSON 웹 토큰 |
| CSRF | Cross-Site Request Forgery | 사이트 간 요청 위조 |
| XSS | Cross-Site Scripting | 사이트 간 스크립팅 |
| ARIA | Accessible Rich Internet Applications | 접근 가능한 리치 인터넷 애플리케이션 |

---

## 🔗 관련 문서

- [← References](./30-references.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

