# Specialist Agents: Quality

> Performance, Security, Accessibility, SEO, Design System

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Quality Specialist Agents는 **품질 측면**을 전문적으로 지원하는 Agent들입니다.

### 5개의 Quality Specialists

1. **Performance Specialist**: 번들, 렌더링, Core Web Vitals
2. **Security Specialist**: OAuth, JWT, XSS/CSRF
3. **Accessibility Specialist**: WCAG 2.1 AA
4. **SEO Specialist**: Metadata, 구조화 데이터
5. **Design System Specialist**: 컴포넌트, 토큰

---

## 🎯 Quality 영역 매핑

### 다이어그램 1: Quality Specialists 분류

```mermaid
flowchart TD
    Quality[Quality Specialists] --> Tech[Technical]
    Quality --> User[User-Facing]
    
    Tech --> Perf[Performance<br/>번들, 렌더링]
    Tech --> Sec[Security<br/>인증, 취약점]
    
    User --> A11y[Accessibility<br/>WCAG]
    User --> SEO[SEO<br/>Metadata]
    User --> DS[Design System<br/>컴포넌트]
    
    style Quality fill:#fff4e1
    style Tech fill:#e1f5ff
    style User fill:#e1ffe1
```

---

## ⚡ Performance Specialist

### 전문 분야

- Bundle size optimization (< 2MB target)
- React rendering optimization
- Core Web Vitals (LCP, FID, CLS)
- Memory leak detection

### modes.planning

**초점**: 성능 최적화 계획

**작업**:
```markdown
## ⚡ Performance Planning
- Bundle size optimization (code splitting)
- Rendering optimization (React.memo, useMemo, useCallback)
- Core Web Vitals targets:
  - LCP < 2.5s
  - FID < 100ms
  - CLS < 0.1
```

### modes.implementation

**초점**: 성능 검증

**작업**:
```markdown
## ⚡ Performance Implementation Verification
- ✅ Bundle size: 1.8MB (< 2MB)
- ✅ React.memo applied to heavy components
- ✅ Dynamic imports for code splitting
```

### modes.evaluation

**초점**: 성능 평가

**작업**:
```markdown
## ⚡ Performance Assessment
- ⚠️ Bundle size: 2.3MB (> 2MB 목표)
  - 증거: [Web Performance Best Practices](https://...)
  - 권장: Code splitting, tree shaking
- ✅ Rendering optimization applied
```

---

## 🔒 Security Specialist

### 전문 분야

- OAuth 2.0/OIDC
- JWT security
- XSS/CSRF protection
- Authentication/Authorization

### modes.planning

**초점**: 보안 계획

**작업**:
```markdown
## 🔒 Security Planning
- Authentication: OAuth 2.0 + JWT
- Authorization: Role-based access control
- CSRF protection: SameSite cookies
- XSS prevention: Content Security Policy
```

### modes.implementation

**초점**: 보안 검증

**작업**:
```markdown
## 🔒 Security Implementation Verification
- ✅ JWT tokens secure (httpOnly cookies)
- ✅ CSRF protection (Next.js default)
- ✅ XSS prevention (React escape)
```

### modes.evaluation

**초점**: 보안 평가

**작업**:
```markdown
## 🔒 Security Assessment
- ⚠️ Rate limiting 부재 (Critical)
  - 증거: [OWASP API Security](https://...)
  - 위험: Brute force 공격 가능
- ✅ JWT security best practices
```

---

## ♿ Accessibility Specialist

### 전문 분야

- WCAG 2.1 AA compliance
- ARIA attributes
- Keyboard navigation
- Screen reader compatibility

### modes.planning

**초점**: 접근성 계획

**작업**:
```markdown
## ♿ Accessibility Planning
- WCAG 2.1 AA compliance
- ARIA labels for form inputs
- Keyboard navigation (Tab, Enter, Escape)
- Focus management
```

### modes.implementation

**초점**: 접근성 검증

**작업**:
```markdown
## ♿ Accessibility Implementation Verification
- ✅ ARIA labels added
- ✅ Keyboard navigation supported
- ✅ Focus management correct
```

### modes.evaluation

**초점**: 접근성 평가

**작업**:
```markdown
## ♿ Accessibility Assessment
- ⚠️ ARIA labels 누락 (High)
  - 증거: [WCAG 2.1 Success Criterion 4.1.2](https://...)
  - 영향: 스크린 리더 접근 불가
- ✅ Keyboard navigation 우수
```

---

## 🔍 SEO Specialist

### 전문 분야

- Next.js Metadata API
- Structured data (JSON-LD)
- Open Graph & Twitter Cards
- Semantic HTML

### modes.planning

**초점**: SEO 계획

**작업**:
```markdown
## 🔍 SEO Planning
- Next.js Metadata API for title, description
- Structured data (Article, BreadcrumbList)
- Open Graph tags
- Semantic HTML (article, section)
```

### modes.implementation

**초점**: SEO 검증

**작업**:
```markdown
## 🔍 SEO Implementation Verification
- ✅ Metadata API used
- ✅ JSON-LD structured data
- ✅ Open Graph tags complete
```

### modes.evaluation

**초점**: SEO 평가

**작업**:
```markdown
## 🔍 SEO Assessment
- ⚠️ Structured data 누락 (Medium)
  - 증거: [Google Structured Data Guide](https://...)
  - 권장: Article schema 추가
- ✅ Metadata API 잘 활용됨
```

---

## 🎨 Design System Specialist

### 전문 분야

- @wishket/design-system usage
- twJoin/twMerge
- Design tokens (w- prefix)
- Typography component

### modes.planning

**초점**: 디자인 시스템 계획

**작업**:
```markdown
## 🎨 Design System Planning
- @wishket/design-system components priority
  - Button, Input, Typography
- twJoin/twMerge for className
- Design tokens (w-gray-900, w-primary-600)
```

### modes.implementation

**초점**: 디자인 시스템 검증

**작업**:
```markdown
## 🎨 Design System Implementation Verification
- ✅ @wishket/design-system components used
- ✅ twMerge applied correctly
- ✅ Design tokens (w- prefix)
```

### modes.evaluation

**초점**: 디자인 시스템 평가

**작업**:
```markdown
## 🎨 Design System Assessment
- ⚠️ Custom button 대신 design system Button 사용 권장
  - 증거: [Design System Guidelines](https://...)
- ✅ Typography component 잘 활용됨
```

---

## 🔄 EVAL Mode 품질 평가

### 다이어그램 2: Code Reviewer ↔ Quality Specialists

```mermaid
flowchart TD
    CR[Code Reviewer<br/>EVAL Mode] --> Check{구현 내용}
    
    Check -->|성능 최적화| Perf[Performance<br/>Assessment]
    Check -->|보안 관련| Sec[Security<br/>Assessment]
    Check -->|UI 컴포넌트| A11y[Accessibility<br/>Assessment]
    Check -->|페이지| SEO[SEO<br/>Assessment]
    Check -->|UI 컴포넌트| DS[Design System<br/>Assessment]
    
    Perf --> Risk[Risk Assessment]
    Sec --> Risk
    A11y --> Risk
    SEO --> Risk
    DS --> Risk
    
    Risk --> Plan[개선 PLAN]
    
    style CR fill:#fff4e1
    style Risk fill:#ffe1e1
```

### 평가 우선순위

**필수 평가** (모든 경우):
- Code Quality
- Architecture
- Test Strategy

**선택 평가** (구현 내용에 따라):
| Specialist | 평가 조건 |
|-----------|---------|
| Performance | 번들 크기 증가, 렌더링 이슈 |
| Security | 인증/인가, API, 입력 처리 |
| Accessibility | UI 컴포넌트, 폼 |
| SEO | 페이지, 콘텐츠 |
| Design System | UI 컴포넌트 |

---

## 💡 실전 예시

### Performance (EVAL)

```markdown
## ⚡ Performance Assessment
- ⚠️ Bundle size 2.3MB (목표 2MB 초과) (High)
  - 증거: [Web.dev Performance Budget](https://...)
  - 원인: lodash 전체 import
  - 권장: `import { debounce } from 'lodash-es'`
  
- ✅ React.memo 적절히 활용
- ✅ Core Web Vitals 통과
```

### Security (EVAL)

```markdown
## 🔒 Security Assessment
- 🔴 Rate limiting 부재 (Critical)
  - 증거: [OWASP Rate Limiting](https://...)
  - 위험: API abuse, DDoS
  - 권장: Server Action에 throttling 추가
  
- ✅ JWT httpOnly cookies
- ✅ CSRF protection (Next.js default)
```

### Accessibility (EVAL)

```markdown
## ♿ Accessibility Assessment
- ⚠️ 폼 input에 ARIA label 누락 (High)
  - 증거: [WCAG 2.1 SC 4.1.2](https://...)
  - 영향: 스크린 리더 사용자 접근 불가
  - 권장: aria-label 또는 label 태그 추가
  
- ✅ Keyboard navigation 우수
- ✅ Focus management 적절
```

### SEO (EVAL)

```markdown
## 🔍 SEO Assessment
- ⚠️ Structured data 누락 (Medium)
  - 증거: [Google Rich Results](https://...)
  - 영향: 검색 결과 rich snippet 미표시
  - 권장: JSON-LD Article schema 추가
  
- ✅ Next.js Metadata API 활용
- ✅ Open Graph 완전
```

### Design System (EVAL)

```markdown
## 🎨 Design System Assessment
- ⚠️ Custom button 구현 (Medium)
  - 증거: [Design System Guidelines](https://...)
  - 권장: @wishket/design-system Button 사용
  
- ✅ Typography component 활용
- ✅ Design tokens (w- prefix) 사용
```

---

## 🚫 안티패턴

### 1. 모든 Specialist 평가

**❌ 잘못**:
```markdown
## ⚡ Performance Assessment
(성능 관련 없는데도 작성)

## 🔒 Security Assessment
(보안 관련 없는데도 작성)
```

**✅ 올바름**:
```markdown
(구현 내용에 따라 필요한 Specialist만 평가)
```

### 2. 증거 없는 주장

**❌ 잘못**:
```markdown
- 성능이 느릴 수 있습니다
```

**✅ 올바름**:
```markdown
- Bundle size 2.3MB (> 2MB 목표)
  - 증거: [Web.dev Performance Budget](https://...)
```

---

## 📚 다음 단계

- [Utility Agents →](./17-utility-agents.md)
- [워크플로우 가이드](../05-practical-guide/18-basic-workflow.md)

---

## 🔗 관련 문서

- [← Development Specialists](./15-specialist-agents-dev.md)
- [→ Utility Agents](./17-utility-agents.md)
- [EVAL Mode](../03-modes-system/11-eval-mode.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

