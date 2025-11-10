# 고급 시나리오

> Multi-Agent 협업과 복잡한 기능 개발

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

실전에서 만나는 **복잡한 시나리오**와 **Multi-Agent 협업** 패턴을 다룹니다.

---

## 🤝 Multi-Agent 협업

### 다이어그램 1: Frontend Developer + Utility Agent

```mermaid
sequenceDiagram
    participant U as User
    participant FD as Frontend Developer
    participant DO as DevOps Engineer
    
    Note over U,DO: 기능 개발
    U->>FD: "결제 시스템 개발"
    FD->>U: PLAN + ACT
    
    Note over U,DO: 배포 이슈
    U->>DO: "@devops Docker 최적화"
    DO->>U: Docker 개선
    
    Note over U,DO: 재배포
    U->>FD: "ACT"
    FD->>U: 최종 구현
```

### 협업 패턴

**명시적 Agent 참조**:
```
1. Frontend Developer (자동) - 기능 구현
2. @.cursor/agents/devops-engineer.json - 배포 최적화
3. Frontend Developer (자동) - 추가 구현
```

---

## 🏗️ 복잡한 기능 개발

### 시나리오 1: 인증 시스템 (Multi-Layer)

#### 요구사항
- OAuth 2.0 소셜 로그인
- JWT 토큰 관리
- 역할 기반 접근 제어 (RBAC)
- 보안 감사 로그

#### PLAN

```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
OAuth 2.0 기반 인증 시스템을 다층으로 개발합니다.

## ✅ Todo List
### Phase 1: Core Logic (TDD)
- [ ] JWT 토큰 유틸리티 테스트
- [ ] JWT 토큰 유틸리티 구현
- [ ] OAuth API 테스트
- [ ] OAuth API 구현
- [ ] 인증 훅 테스트
- [ ] 인증 훅 구현

### Phase 2: UI (Test-After)
- [ ] 로그인 폼 구현
- [ ] OAuth 버튼 구현
- [ ] 인증 라우팅 구현
- [ ] UI 테스트

### Phase 3: Security (Specialist)
- [ ] CSRF 토큰 추가
- [ ] Rate limiting
- [ ] 보안 감사 로그

## 🔒 Security Planning
- Use Security Specialist framework
- OAuth 2.0 / OIDC compliance
- JWT security best practices (httpOnly cookies)
- CSRF protection
- Rate limiting (login attempts)

## 🏗️ Architecture Planning
- Layer: entities/auth (core), features/Auth (UI)
- Dependency: features → entities → shared
- Pure/Impure separation: JWT utils (pure) vs API calls (impure)

## 📁 File Structure
```
shared/utils/
  ├── jwt.utils.ts               # Pure (TDD)
  ├── jwt.utils.unit.spec.ts

entities/auth/
  ├── apis/
  │   ├── oauth.api.ts           # TDD
  │   ├── oauth.api.unit.spec.ts
  ├── models/
  │   ├── useAuth.ts             # TDD
  │   ├── useAuth.unit.spec.tsx
  └── types.ts

features/Auth/
  ├── LoginForm.tsx              # Test-After
  ├── LoginForm.parts.tsx
  ├── LoginForm.unit.spec.tsx
  ├── OAuthButtons.tsx
  └── OAuthButtons.unit.spec.tsx
```
```

#### ACT (Phase 1)

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Phase 1: Core Logic (TDD)

#### Step 1: JWT Utils (Red → Green → Refactor)
✅ `shared/utils/jwt.utils.unit.spec.ts`
✅ `shared/utils/jwt.utils.ts`
- Token generation
- Token verification
- Token decoding
✅ Coverage: 100%

#### Step 2: OAuth API (Red → Green → Refactor)
✅ `entities/auth/apis/oauth.api.unit.spec.ts`
✅ `entities/auth/apis/oauth.api.ts`
- Google OAuth
- Kakao OAuth
- Token refresh
✅ Coverage: 95%

#### Step 3: Auth Hook (Red → Green → Refactor)
✅ `entities/auth/models/useAuth.unit.spec.tsx`
✅ `entities/auth/models/useAuth.ts`
- Login/Logout
- Session management
- Role-based access
✅ Coverage: 98%

## 🔒 Security Implementation Verification
- ✅ JWT httpOnly cookies
- ✅ CSRF tokens
- ✅ Token rotation
```

#### EVAL (Security Review)

```
User: "EVAL"
```

```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 🔒 Security Assessment

**🔴 Critical:**
- **Refresh token rotation 부재**
  - 증거: [OAuth 2.0 Security Best Practices](https://oauth.net/2/oauth-best-practice/)
  - 위험: Token theft 시 장기 접근 가능
  - 해결: Refresh token rotation 구현

**High:**
- **Rate limiting 부재**
  - 증거: [OWASP Authentication Guide](https://...)
  - 해결: 로그인 시도 제한 (5 attempts/15min)

## 🎯 Improved PLAN
1. Refresh token rotation (Critical)
2. Login rate limiting (High)
3. Security audit logging (Medium)
```

---

### 다이어그램 2: 복잡한 기능 개발 흐름

```mermaid
flowchart TD
    Plan[PLAN<br/>Multi-Phase] --> P1[Phase 1<br/>Core Logic TDD]
    
    P1 --> Act1[ACT Phase 1]
    Act1 --> Eval1[EVAL<br/>Security Review]
    
    Eval1 --> Plan2[Improved PLAN]
    Plan2 --> Act2[ACT Security Fix]
    
    Act2 --> P2[Phase 2<br/>UI Test-After]
    P2 --> Act3[ACT Phase 2]
    
    Act3 --> P3[Phase 3<br/>Integration]
    P3 --> Act4[ACT Phase 3]
    
    Act4 --> Final[Final EVAL<br/>(선택)]
    
    style P1 fill:#ffe1e1
    style P2 fill:#e1f5ff
    style P3 fill:#e1ffe1
    style Eval1 fill:#fff4e1
```

---

## 🔄 반복 개선 패턴

### 시나리오 2: 성능 최적화

#### 1차 구현

```markdown
User: "무한 스크롤 아티클 목록"
```

#### 1차 EVAL

```markdown
# Mode: EVAL

## ⚡ Performance Assessment

**High:**
- **번들 크기 과다** (2.5MB > 2MB)
  - 증거: [Web.dev Performance Budget](https://...)
  - 해결: Code splitting, dynamic imports

**Medium:**
- **렌더링 최적화 부족**
  - 증거: [React Performance](https://...)
  - 해결: React.memo, virtualization
```

#### 2차 ACT (개선)

```typescript
// Before
import { ArticleCard } from '@/features/Article/ArticleCard';

// After (Code splitting)
import dynamic from 'next/dynamic';
const ArticleCard = dynamic(() => import('@/features/Article/ArticleCard'), {
  loading: () => <ArticleCardSkeleton />,
});

// Virtualization
import { useVirtualizer } from '@tanstack/react-virtual';

const rowVirtualizer = useVirtualizer({
  count: articles.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 200,
});
```

#### 2차 EVAL

```markdown
# Mode: EVAL

## ⚡ Performance Assessment

✅ 번들 크기: 1.8MB (< 2MB) ✅
✅ LCP: 1.8s (< 2.5s) ✅
✅ 렌더링 최적화 완료

**Status:** Ready for Production
```

---

## 🎯 실전 팁

### 1. 큰 기능은 Phase로 분리

**❌ 나쁨**:
```
Todo 50개를 한 번에 ACT
```

**✅ 좋음**:
```
Phase 1 (10 todos) → ACT → EVAL
Phase 2 (15 todos) → ACT → EVAL
Phase 3 (10 todos) → ACT → Final
```

### 2. Critical 이슈는 즉시 수정

**흐름**:
```
ACT → EVAL (Critical 발견) → 즉시 ACT (수정) → EVAL (확인)
```

### 3. Specialist 적극 활용

**Security가 중요한 경우**:
```
PLAN → Security Planning
ACT → Security Verification
EVAL → Security Assessment
```

---

## 🚫 안티패턴

### 1. 과도한 Agent 참조

**❌ 잘못**:
```
@agent1 @agent2 @agent3 동시 참조
```

**✅ 올바름**:
```
기본: Frontend Developer (자동)
필요시: @devops-engineer (명시적)
```

### 2. Phase 없이 거대한 구현

**❌ 잘못**:
```
Todo 100개를 한 번에 ACT
```

**✅ 올바름**:
```
Phase 단위로 분리 및 점진적 구현
```

### 3. EVAL 없이 복잡한 기능 완료

**❌ 잘못**:
```
복잡한 인증 시스템 → EVAL 생략
```

**✅ 올바름**:
```
복잡한 기능 → 반드시 EVAL (보안, 성능)
```

---

## 📚 다음 단계

- [프로젝트 도입 →](../06-project-adoption/23-initial-setup.md)
- [Best Practices](../07-best-practices/26-best-practices.md)

---

## 🔗 관련 문서

- [← Code Review 워크플로우](./21-code-review-workflow.md)
- [→ 프로젝트 셋업](../06-project-adoption/23-initial-setup.md)
- [Multi-Agent 사용](../04-agent-system/17-utility-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

