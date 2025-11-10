# Best Practices

> Agent 활용, Todo 작성, 웹 검색 모범 사례

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent 시스템을 효과적으로 사용하기 위한 모범 사례입니다.

---

## 🎯 Best Practices 체크리스트

### 다이어그램: 핵심 Best Practices

```mermaid
flowchart TD
    Start([시작]) --> Clear[명확한 요청]
    
    Clear --> Plan[PLAN 검토]
    Plan --> Todo[Todo 관리]
    
    Todo --> Act[ACT 실행]
    Act --> Quality[품질 검증]
    
    Quality --> Decision{EVAL 필요?}
    Decision -->|복잡| Eval[EVAL 실행]
    Decision -->|간단| Done[완료]
    
    Eval --> Improve[개선]
    Improve --> Act
    
    style Clear fill:#e1f5ff
    style Quality fill:#e1ffe1
    style Eval fill:#fff4e1
```

---

## 💡 Mode 활용

### PLAN Mode

**✅ Do**:
- 명확하고 구체적인 요청
- PLAN 출력 검토 및 확인
- Todo 리스트 확인
- 필요시 PLAN 수정 요청

**❌ Don't**:
- 모호한 요청 ("뭔가 만들어줘")
- PLAN 미확인하고 바로 ACT
- Todo 없이 진행

**예시**:
```
✅ "뉴스레터 구독 기능을 TDD로 개발해줘"
✅ "OAuth 2.0 로그인을 Server Component로 구현해줘"
❌ "로그인 만들어줘" (너무 모호)
```

### ACT Mode

**✅ Do**:
- Todo 순차 실행
- TDD Cycle 준수 (core logic)
- 품질 검증 필수
- 자동 PLAN 복귀 확인

**❌ Don't**:
- PLAN 없이 ACT
- TDD Cycle 건너뛰기
- 품질 검증 생략

### EVAL Mode

**✅ Do**:
- 복잡한 기능에 사용
- 웹 검색 증거 확인
- Risk Level 확인
- 개선 PLAN 검토

**❌ Don't**:
- 모든 기능에 EVAL (시간 낭비)
- 증거 없는 주장 수용
- Critical 이슈 무시

---

## 📝 Todo 작성

### 원칙

**SMART 원칙**:
- **S**pecific: 구체적
- **M**easurable: 측정 가능
- **A**chievable: 달성 가능
- **R**elevant: 관련성
- **T**ime-bound: 시간 제한

### 좋은 예시

```
✅ "newsletter API 테스트 작성 (Red)"
✅ "JWT 토큰 유효성 검사 구현"
✅ "로그인 폼 접근성 개선 (ARIA labels)"
```

### 나쁜 예시

```
❌ "테스트 작성" (너무 모호)
❌ "API 만들기" (범위 불명확)
❌ "뭔가 수정" (구체성 없음)
```

---

## 🔍 웹 검색 활용

### EVAL Mode에서

**필수**:
- 모든 개선 제안에 증거
- 참고 문서 링크
- 표준 및 Best Practices 인용

**예시**:
```
🔴 Critical: Rate limiting 부재
- 증거: [OWASP Rate Limiting Guide](https://...)
- 위험: API abuse, DDoS
- 해결: throttling 추가
```

### 신뢰할 수 있는 소스

- **보안**: OWASP, NIST
- **접근성**: WCAG, W3C
- **성능**: Web.dev, MDN
- **React**: React Docs, Next.js Docs
- **TypeScript**: TypeScript Handbook

---

## 🤖 Agent 활용

### Core Agents

**Frontend Developer**:
- PLAN/ACT 자동 활성화
- 기능 구현 전담

**Code Reviewer**:
- EVAL 명시적 요청
- 품질 평가 전담

### Specialist Agents

**참조 패턴**:
- Frontend Developer가 자동 참조
- Code Reviewer가 자동 참조
- 직접 호출 불필요

### Utility Agents

**명시적 참조**:
```
@.cursor/agents/devops-engineer.json Docker 최적화
```

---

## ⚡ 성능 최적화

### TDD

- 작은 단위로 Red → Green → Refactor
- 테스트 먼저, 구현 나중
- Refactor 단계 필수

### UI

- Server Component 우선
- Design System 우선
- 성능 최적화는 EVAL에서

---

## 🚫 안티패턴 요약

### 1. Mode 관련

- PLAN 건너뛰기
- EVAL 자동 실행 기대
- Mode 혼합

### 2. Todo 관련

- todo_write 도구 미사용
- 모호한 Todo
- Todo 없이 구현

### 3. Agent 관련

- Agent 직접 호출
- Specialist 직접 참조
- context_files 미설정

### 4. 품질 관련

- 테스트 생략
- TypeScript any 사용
- 품질 검증 생략

---

## 📚 학습 경로

### 초보자

1. [시스템 소개](../01-system-overview/01-introduction.md)
2. [기본 워크플로우](../05-practical-guide/18-basic-workflow.md)
3. [초기 셋업](../06-project-adoption/23-initial-setup.md)

### 중급자

1. [TDD 워크플로우](../05-practical-guide/19-tdd-workflow.md)
2. [UI 워크플로우](../05-practical-guide/20-ui-workflow.md)
3. [EVAL 활용](../05-practical-guide/21-code-review-workflow.md)

### 고급자

1. [고급 시나리오](../05-practical-guide/22-advanced-scenarios.md)
2. [커스텀 Agent](../04-agent-system/17-utility-agents.md)
3. [프로젝트 커스터마이징](../06-project-adoption/24-project-customization.md)

---

## 🔗 관련 문서

- [← 검증 가이드](../06-project-adoption/25-verification.md)
- [→ 안티패턴](./27-anti-patterns.md)
- [FAQ](./28-faq.md)
- [Troubleshooting](./29-troubleshooting.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

