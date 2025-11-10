# Code Review 워크플로우

> EVAL Mode를 활용한 품질 개선

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

**EVAL Mode**는 구현 완료 후 품질을 평가하고 개선하는 **선택적** 워크플로우입니다.

### EVAL 사용 시나리오

✅ **사용해야 할 때**:
- 복잡한 기능 (학습 목적)
- 품질 중요 (프로덕션 코드)
- 반복 개선 필요
- 팀 코드 리뷰 준비

⚪ **생략 가능**:
- 간단한 기능
- 시간 제약
- 이미 품질 충분

---

## 🔄 EVAL 반복 사이클

### 다이어그램 1: 개선 반복 흐름

```mermaid
sequenceDiagram
    participant U as User
    participant FD as Frontend Developer
    participant CR as Code Reviewer
    
    Note over U,CR: 첫 구현
    U->>FD: 기능 요청
    FD->>U: PLAN v1
    U->>FD: ACT
    FD->>U: Implementation v1
    
    Note over U,CR: EVAL 사이클 1
    U->>CR: EVAL
    CR->>CR: 다차원 평가
    CR->>CR: 웹 검색 증거
    CR->>U: Evaluation + PLAN v2
    
    U->>FD: ACT
    FD->>U: Implementation v2
    
    Note over U,CR: EVAL 사이클 2 (선택)
    U->>CR: EVAL
    CR->>U: Evaluation + PLAN v3
    
    U->>FD: ACT
    FD->>U: Implementation v3 (완료)
```

---

## 📊 웹 검색 기반 평가

### 다이어그램 2: 증거 기반 평가 프로세스

```mermaid
flowchart TD
    Start([ACT 완료]) --> Eval[User: EVAL]
    
    Eval --> CR[Code Reviewer<br/>활성화]
    CR --> Analysis[구현 분석]
    
    Analysis --> Issues[이슈 식별]
    Issues --> Search[웹 검색<br/>증거 수집]
    
    Search --> OWASP[OWASP]
    Search --> WCAG[WCAG]
    Search --> WebDev[Web.dev]
    Search --> ReactDocs[React Docs]
    
    OWASP --> Risk[Risk Assessment]
    WCAG --> Risk
    WebDev --> Risk
    ReactDocs --> Risk
    
    Risk --> Critical[🔴 Critical]
    Risk --> High[High]
    Risk --> Medium[Medium]
    Risk --> Low[Low]
    
    Critical --> Plan[개선 PLAN]
    High --> Plan
    Medium --> Plan
    Low --> Plan
    
    Plan --> Output[EVAL 출력]
    
    style CR fill:#fff4e1
    style Search fill:#e1f5ff
    style Critical fill:#ffe1e1
```

---

## 💡 실전 예시

### 예시 1: Newsletter 구독 (EVAL 사이클)

#### 1차 구현 완료 (ACT)

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress
- ✅ Newsletter API (TDD)
- ✅ React Query 훅
- ✅ UI 컴포넌트

## ✅ Quality Checks
- ✅ TypeScript strict
- ✅ Tests: 95% coverage
- ✅ ESLint: Zero errors
```

#### 1차 평가 (EVAL)

```
User: "EVAL"
```

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
Newsletter 구독 기능이 TDD로 구현되었습니다:
- API, 훅, UI 모두 완성
- 테스트 커버리지 95%
- TypeScript 타입 안전

## ✅ Strengths
- ✅ TDD 워크플로우 준수
- ✅ 테스트 커버리지 높음 (95%)
- ✅ Design System 활용
- ✅ Server Component 우선

## ✅ Improvement Todo List
[todo_write로 생성]
- [ ] 🔴 Rate limiting 추가 (Critical)
- [ ] 이메일 중복 검증 (High)
- [ ] 성공 메시지 애니메이션 (Medium)

## ⚠️ Improvement Opportunities

**🔴 Critical:**
- **Rate limiting 부재**
  - 영향: 스팸 공격, API abuse 가능
  - 증거: [OWASP Rate Limiting Best Practices](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html)
  - 해결: Server Action에 throttling 추가
    - IP 기반: 10 requests/min
    - 이메일 기반: 3 requests/hour

**High:**
- **중복 이메일 검증 부재**
  - 영향: 사용자 경험 저하, 혼란
  - 증거: [React Query Error Handling](https://tanstack.com/query/latest/docs/react/guides/mutations)
  - 해결: onError 핸들링 개선
    - 409 Conflict → "이미 구독된 이메일입니다"
    - Toast 알림 추가

**Medium:**
- **성공 메시지 단순**
  - 영향: UX 개선 여지
  - 해결: framer-motion 애니메이션 추가
  - 참고: [Framer Motion Best Practices](https://www.framer.com/motion/introduction/)

## 🔒 Security Assessment
- 🔴 Rate limiting 부재 (Critical)
- ✅ CSRF 보호 (Next.js 기본)
- ✅ XSS 방지 (React 기본)
- 권장: Server Action throttling

## 🧪 Test Quality Assessment
- ✅ Test coverage: 95%
- ✅ No mocking principle
- 권장: E2E 테스트 추가 고려

## 🎯 Improved PLAN

### 1. Rate Limiting 추가 (Critical)
```typescript
// app/api/newsletter/subscribe/route.ts
import { rateLimit } from '@/shared/utils/rateLimit';

const limiter = rateLimit({
  interval: 60 * 1000, // 1분
  uniqueTokenPerInterval: 500,
});

export async function POST(request: Request) {
  const ip = request.headers.get('x-forwarded-for');
  
  try {
    await limiter.check(ip, 10); // 10 requests per minute
  } catch {
    return Response.json({ error: 'Rate limit exceeded' }, { status: 429 });
  }
  
  // ... 구독 로직
}
```

### 2. 에러 핸들링 개선 (High)
```typescript
// NewsletterSubscription.parts.tsx
const { mutate, isPending, isError, error } = useNewsletterSubscribeMutation({
  onError: (error) => {
    if (error.response?.status === 409) {
      toast.error('이미 구독된 이메일입니다');
    } else {
      toast.error('구독에 실패했습니다');
    }
  },
  onSuccess: () => {
    toast.success('구독이 완료되었습니다!');
  },
});
```

### 3. UX 개선 (Medium)
```typescript
// NewsletterSubscription.tsx
import { motion } from 'framer-motion';

{isSuccess && (
  <motion.div
    initial={{ opacity: 0, y: -10 }}
    animate={{ opacity: 1, y: 0 }}
    className="text-w-success-500"
  >
    구독이 완료되었습니다!
  </motion.div>
)}
```

**Next:** Type `ACT` to apply improvements
```

#### 2차 구현 (ACT)

```
User: "ACT"
```

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: Rate Limiting 추가 (Critical)
✅ `shared/utils/rateLimit.ts` 생성
✅ Server Action에 throttling 적용
✅ 테스트 추가

### Step 2: 에러 핸들링 개선 (High)
✅ 409 Conflict 처리
✅ Toast 알림 추가
✅ 테스트 업데이트

### Step 3: UX 개선 (Medium)
✅ framer-motion 애니메이션
✅ 성공 메시지 개선

## 🔒 Security Implementation Verification
- ✅ Rate limiting: 10 req/min (IP), 3 req/hour (email)
- ✅ 에러 메시지 안전 (정보 노출 X)

## ✅ Quality Checks
- ✅ Tests: All passing (coverage: 97%)
- ✅ Security: Rate limiting applied
- ✅ UX: Animations smooth

**Next:** Type `EVAL` for final review (선택)
```

#### 2차 평가 (선택적)

```
User: "EVAL"
```

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
개선 사항 모두 반영되었습니다.

## ✅ Strengths
- ✅ Critical 이슈 해결 (Rate limiting)
- ✅ 에러 핸들링 우수
- ✅ UX 개선
- ✅ 테스트 커버리지 향상 (95% → 97%)

## ⚠️ Improvement Opportunities
(없음 - 품질 목표 달성)

## 🎯 Improved PLAN
추가 개선 없음. 프로덕션 준비 완료.

**Status:** ✅ Ready for Production
```

---

## 🔍 평가 체크리스트

### 필수 평가 항목

- [ ] **Code Quality**: SOLID, DRY, 복잡도
- [ ] **Architecture**: 레이어, 의존성
- [ ] **Test Coverage**: 90%+ 목표

### 선택 평가 항목 (구현 내용에 따라)

- [ ] **Performance**: 번들, 렌더링
- [ ] **Security**: 인증, XSS/CSRF
- [ ] **Accessibility**: WCAG AA
- [ ] **SEO**: Metadata
- [ ] **Design System**: 컴포넌트 사용

---

## 🚫 안티패턴

### 1. 증거 없는 평가

**❌ 잘못**:
```markdown
- 성능이 안 좋을 수 있습니다
```

**✅ 올바름**:
```markdown
- Bundle size 2.3MB (> 2MB 목표)
  - 증거: [Web.dev Performance Budget](https://...)
```

### 2. EVAL 자동 실행

**❌ 잘못**:
```
ACT → 자동 EVAL (시스템이 임의로)
```

**✅ 올바름**:
```
ACT → PLAN → User: EVAL (명시적)
```

### 3. Risk Level 미분류

**❌ 잘못**:
```markdown
## 개선 사항
- 문제 1
- 문제 2
```

**✅ 올바름**:
```markdown
**🔴 Critical:**
- 문제 1

**High:**
- 문제 2
```

---

## 📚 다음 단계

- [고급 시나리오 →](./22-advanced-scenarios.md)
- [Best Practices](../07-best-practices/26-best-practices.md)

---

## 🔗 관련 문서

- [← UI 워크플로우](./20-ui-workflow.md)
- [→ 고급 시나리오](./22-advanced-scenarios.md)
- [EVAL Mode](../03-modes-system/11-eval-mode.md)
- [Code Reviewer Agent](../04-agent-system/14-core-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

