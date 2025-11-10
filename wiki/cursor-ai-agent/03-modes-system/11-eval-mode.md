# EVAL Mode 상세

> 선택적 품질 평가 및 개선안 제시

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

EVAL Mode는 **ACT 완료 후 선택적으로** 구현 품질을 평가하고 개선안을 제시하는 단계입니다.

### 핵심 특징

- **🔴 선택적**: User가 명시적으로 요청 (`EVAL`)
- **Code Reviewer Agent 자동 활성화**
- **웹 검색 기반 증거 수집**
- **Risk Assessment (Critical/High/Medium/Low)**
- **개선된 PLAN 제시**

---

## 🎯 EVAL Mode 워크플로우

### 다이어그램 1: EVAL Mode 전체 흐름

```mermaid
flowchart TD
    Start([User: EVAL]) --> CR[Code Reviewer<br/>자동 활성화]
    
    CR --> A1[구현 분석]
    A1 --> A2[다차원 평가]
    
    A2 --> S1[Code Quality]
    A2 --> S2[Architecture]
    A2 --> S3[Test Coverage]
    A2 --> S4[Performance]
    A2 --> S5[Security]
    A2 --> S6[Accessibility]
    A2 --> S7[SEO]
    A2 --> S8[Design System]
    A2 --> S9[Documentation]
    
    S1 --> Web[웹 검색<br/>증거 수집]
    S2 --> Web
    S3 --> Web
    S4 --> Web
    S5 --> Web
    S6 --> Web
    S7 --> Web
    S8 --> Web
    S9 --> Web
    
    Web --> Risk[Risk Assessment]
    Risk --> Plan[개선 PLAN]
    
    Plan --> Todo[todo_write<br/>개선 Todo]
    Todo --> Output[EVAL 출력]
    
    Output --> Wait[User 대기]
    Wait -->|ACT| NextACT[ACT Mode]
    
    style CR fill:#fff4e1
    style Web fill:#e1f5ff
    style Risk fill:#ffe1e1
```

---

## 🤖 Agent 역할

### Code Reviewer 자동 활성화

**활성화 조건**:
- 🔴 User가 `EVAL` 입력 시 **자동**으로 활성화
- 한국어: `평가해`, `개선안 제시해`도 인식

**주요 책임**:
1. 구현 분석 (다차원 평가)
2. Evaluation Specialist 참조
3. 웹 검색 증거 수집 (필수)
4. Risk Assessment
5. 개선 PLAN + Todo 작성

---

## 📋 Evaluation Specialist Agents 통합

### Evaluation Specialist 역할

| Specialist | Evaluation 역할 | 필수/선택 |
|------------|---------------|---------|
| Code Quality | SOLID, DRY, 복잡도 평가 | 필수 |
| Architecture | 레이어 경계, 의존성 검증 | 필수 |
| Test Strategy | 테스트 품질, 커버리지 검증 | 필수 |
| Performance | 번들 크기, Core Web Vitals | 선택 |
| Security | 인증/인가, 취약점 분석 | 선택 (보안 관련) |
| Accessibility | WCAG 준수 검증 | 선택 (UI) |
| SEO | Metadata, 구조화 데이터 검증 | 선택 (페이지) |
| Design System | 컴포넌트 사용 검증 | 선택 (UI) |
| Documentation | 문서 품질 평가 | 선택 |

---

## 🔍 웹 검색 기반 증거 수집

### 핵심 원칙

**모든 개선 제안은 증거 기반**:
- 🔴 웹 검색으로 **증거 수집 필수**
- 참고 링크 또는 문서 인용
- 근거 없는 주장 금지

**증거 예시**:
```markdown
**🔴 Critical:**
- 비밀번호 입력 시 보안 처리 부재
  - 증거: [OWASP Authentication Guide](https://owasp.org/...)
  - 위험: 패스워드 평문 노출 가능성
```

---

## 📊 Risk Assessment

### 다이어그램 2: Risk 우선순위

```mermaid
flowchart TD
    Issues[발견된 이슈들] --> Eval{Risk 평가}
    
    Eval -->|보안/안정성| Critical[🔴 Critical]
    Eval -->|중요 기능| High[High]
    Eval -->|개선 권장| Medium[Medium]
    Eval -->|선택적| Low[Low]
    
    Critical --> P1[즉시 해결 필수]
    High --> P2[다음 ACT에서 해결]
    Medium --> P3[시간 있을 때]
    Low --> P4[선택적 개선]
    
    style Critical fill:#ffe1e1
    style High fill:#fff4e1
    style P1 fill:#ffe1e1
```

### Risk Level 기준

| Level | 기준 | 예시 | 처리 |
|-------|------|------|------|
| 🔴 Critical | 보안/안정성 문제 | XSS 취약점, 메모리 누수 | 즉시 해결 |
| High | 중요 기능 문제 | 테스트 커버리지 부족, 접근성 위반 | 다음 ACT |
| Medium | 개선 권장 | 코드 복잡도, 성능 최적화 | 시간 있을 때 |
| Low | 선택적 개선 | 스타일 개선, 문서화 | 선택적 |

---

## 📝 EVAL 출력 형식

### 기본 구조

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
[구현 내용 팩트 기반 요약]

## ✅ Strengths
- [좋은 점 1 with 구체적 증거]
- [좋은 점 2 with 구체적 증거]

## ✅ Improvement Todo List
[todo_write로 생성 - Critical/High/Medium/Low 우선순위]

## ⚠️ Improvement Opportunities

**🔴 Critical:**
- [이슈 1 + 영향 + 증거/웹 검색 링크]

**High:**
- [이슈 2 + 영향 + 증거/웹 검색 링크]

**Medium/Low:**
- [이슈 3 + 영향 + 증거]

## 🔒 Security Assessment
(보안 관련 코드 있을 때)

## ♿ Accessibility Assessment
(UI 컴포넌트 있을 때)

## 📐 Code Quality Assessment
(필요시)

## 🏗️ Architecture Assessment
(필요시)

## 🧪 Test Quality Assessment
(필요시)

## ⚡ Performance Assessment
(필요시)

## 🔍 SEO Assessment
(필요시)

## 🎨 Design System Assessment
(필요시)

## 📚 Documentation Quality Assessment
(필요시)

## 🎯 Improved PLAN
1. [개선 1 with 이유 및 증거]
2. [개선 2 with 이유 및 증거]

**Next:** Type `ACT` to apply, `PLAN` to modify, or `EVAL` after next ACT
```

---

## 💡 평가 전략

### 다차원 평가

**필수 평가 항목**:
1. Code Quality (SOLID, DRY, 복잡도)
2. Architecture (레이어, 의존성)
3. Test Coverage (90%+ 목표)

**선택 평가 항목** (구현 내용에 따라):
- Performance (번들, 렌더링)
- Security (인증, XSS/CSRF)
- Accessibility (WCAG)
- SEO (Metadata)
- Design System (컴포넌트 사용)
- Documentation (문서 품질)

---

## 🔍 실전 예시

### 예시 1: Newsletter 구독 기능

**EVAL 출력**:

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
Newsletter 구독 기능이 TDD로 구현되었습니다:
- API 함수: `newsletterSubscribeApi`
- React Query 훅: `useNewsletterSubscribeMutation`
- UI 컴포넌트: `NewsletterSubscription`

## ✅ Strengths
- ✅ TDD 워크플로우 준수 (Red → Green → Refactor)
- ✅ Test coverage 95%+
- ✅ TypeScript strict mode 준수
- ✅ Design System 컴포넌트 활용

## ✅ Improvement Todo List
[todo_write로 생성]
- [ ] 🔴 Rate limiting 추가 (Critical)
- [ ] 이메일 중복 검증 UI 개선 (High)
- [ ] 성공 메시지 애니메이션 추가 (Medium)

## ⚠️ Improvement Opportunities

**🔴 Critical:**
- **Rate limiting 부재**
  - 영향: 스팸 구독 공격 가능
  - 증거: [OWASP Rate Limiting Guide](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/10-Business_Logic_Testing/05-Test_for_Business_Logic_Flaws)
  - 해결: Server Action에 rate limiting 추가

**High:**
- **중복 이메일 검증 부재**
  - 영향: 사용자 경험 저하
  - 증거: [React Query Mutation Best Practices](https://tanstack.com/query/latest/docs/react/guides/mutations)
  - 해결: onError 핸들링 개선

**Medium:**
- **성공 메시지 단순함**
  - 영향: UX 개선 여지
  - 해결: framer-motion 애니메이션 추가

## 🔒 Security Assessment
- ⚠️ Rate limiting 부재 (Critical)
- ✅ CSRF 보호 (Next.js 기본)
- ✅ XSS 방지 (React 기본 escape)
- 권장: Server Action에 throttling 추가

## 🧪 Test Quality Assessment
- ✅ Test coverage: 95%
- ✅ No mocking (MSW 사용)
- ✅ User perspective testing
- 권장: E2E 테스트 추가 고려

## 🎯 Improved PLAN

### 1. Rate Limiting 추가 (Critical)
- Server Action에 rate limiting 추가
- IP 기반 throttling (10req/min)
- 증거: OWASP 권장 사항

### 2. 에러 핸들링 개선 (High)
- 중복 이메일 명확한 메시지
- Toast 알림 추가
- 증거: React Query 베스트 프랙티스

### 3. UX 개선 (Medium)
- 성공 시 애니메이션
- 로딩 상태 Skeleton

**Next:** Type `ACT` to apply improvements
```

### 예시 2: 로그인 폼

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
로그인 폼이 구현되었으나 접근성 및 보안 개선이 필요합니다.

## ✅ Strengths
- ✅ Server Component 우선 사용
- ✅ @wishket/design-system 활용
- ✅ TypeScript 타입 안전성

## ⚠️ Improvement Opportunities

**🔴 Critical:**
- **비밀번호 입력 보안 부재**
  - 영향: 패스워드 평문 노출 가능
  - 증거: [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
  - 해결: 입력 즉시 암호화, type="password" 확인

**High:**
- **ARIA 레이블 누락**
  - 영향: 스크린 리더 접근성 저하
  - 증거: [WCAG 2.1 Success Criterion 4.1.2](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html)
  - 해결: aria-label, aria-describedby 추가

**Medium:**
- **키보드 네비게이션 개선**
  - 영향: 키보드 사용자 경험
  - 해결: Tab 순서 최적화

## 🔒 Security Assessment
- ⚠️ 패스워드 보안 부재 (Critical)
- ✅ CSRF 보호 (Next.js)
- 권장: JWT 보안 헤더 추가

## ♿ Accessibility Assessment
- ⚠️ ARIA 레이블 누락 (High)
- ⚠️ 키보드 네비게이션 미흡 (Medium)
- 권장: WCAG 2.1 AA 전체 점검

## 🎯 Improved PLAN
1. 비밀번호 보안 강화 (Critical)
2. ARIA 레이블 추가 (High)
3. 키보드 네비게이션 개선 (Medium)

**Next:** Type `ACT` to apply improvements
```

---

## 🚫 안티패턴

### 1. 증거 없는 주장

**❌ 잘못**:
```markdown
**High:**
- 성능이 느릴 수 있습니다
```

**✅ 올바름**:
```markdown
**High:**
- 번들 크기 초과 (2.5MB > 2MB 목표)
  - 증거: [Web Performance Best Practices](https://...)
  - 해결: Code splitting 적용
```

### 2. Risk Level 모호

**❌ 잘못**:
```markdown
## ⚠️ Improvement Opportunities
- 문제 1
- 문제 2
```

**✅ 올바름**:
```markdown
## ⚠️ Improvement Opportunities

**🔴 Critical:**
- 문제 1

**High:**
- 문제 2
```

### 3. Specialist 미참조

**❌ 잘못**:
```markdown
(Specialist Assessment 섹션 없음)
```

**✅ 올바름**:
```markdown
## 🔒 Security Assessment
## ♿ Accessibility Assessment
```

---

## 📚 다음 단계

- [Agent 시스템 →](../04-agent-system/12-agent-basics.md)
- [Code Review 워크플로우](../05-practical-guide/21-code-review-workflow.md)

---

## 🔗 관련 문서

- [← ACT Mode](./10-act-mode.md)
- [→ Agent 시스템](../04-agent-system/12-agent-basics.md)
- [Code Reviewer Agent](../04-agent-system/14-core-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

