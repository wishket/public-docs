# 프로젝트 커스터마이징

> project.mdc 작성 및 Agent 커스터마이징

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

프로젝트 특성에 맞게 Rules와 Agents를 커스터마이징하는 가이드입니다.

---

## 🎯 커스터마이징 단계

### 다이어그램 1: 커스터마이징 프로세스

```mermaid
flowchart TD
    Start([기본 셋업 완료]) --> Analyze[프로젝트 분석]
    
    Analyze --> Tech[Tech Stack]
    Analyze --> Domain[Domain Models]
    Analyze --> Design[Design System]
    
    Tech --> Project[project.mdc 작성]
    Domain --> Project
    Design --> Styles[styles.mdc 작성]
    
    Project --> Agents[Agents 커스터마이징]
    Styles --> Agents
    
    Agents --> FD[Frontend Developer]
    Agents --> Custom[Custom Agents]
    
    FD --> Test[테스트]
    Custom --> Test
    
    Test --> Done[완료]
    
    style Project fill:#e1f5ff
    style Agents fill:#fff4e1
    style Done fill:#e1ffe1
```

---

## 📝 project.mdc 작성

### 템플릿 구조

```markdown
# Project Setup

## Tech Stack
- Framework: Next.js 16
- Language: TypeScript 5.8
- State: React Query 5.8

## Architecture
- Layer: app → widgets → features → entities → shared
- Dependency: 하위 → 상위 금지

## Domain Models
### Article
- 목적: 콘텐츠 관리
- API: /api/articles

### Author
- 목적: 저자 관리
- API: /api/authors

## External Services
- Auth: OAuth 2.0 (Google, Kakao)
- Monitoring: Datadog
```

### 커스터마이징 예시

```markdown
# Ecommerce Project

## Domain Models

### Product
- 목적: 상품 관리
- 엔티티: Product, Category, Inventory
- API:
  - GET /api/products - 상품 목록
  - GET /api/products/:id - 상품 상세
  - POST /api/products - 상품 등록 (admin)

### Order
- 목적: 주문 관리
- 엔티티: Order, OrderItem, Payment
- 결제 연동: 토스페이, 카카오페이
- API:
  - POST /api/orders - 주문 생성
  - GET /api/orders/:id - 주문 조회

### Cart
- 목적: 장바구니
- 상태 관리: Zustand
- 로컬 스토리지 동기화

## External Services

### Payment Gateway
- 토스페이먼츠 API
- PG 테스트 키: test_gck_***
- Webhook: /api/webhooks/payment

### Notification
- FCM (Firebase Cloud Messaging)
- 주문 상태 알림
- 배송 알림
```

---

## 🤖 Agent 커스터마이징

### 다이어그램 2: Agent 커스터마이징

```mermaid
flowchart TD
    Base[기본 Agent] --> Analyze{커스터마이징<br/>필요?}
    
    Analyze -->|Yes| Custom[커스터마이징]
    Analyze -->|No| Use[그대로 사용]
    
    Custom --> Exp[expertise 추가]
    Custom --> Ctx[context_files 추가]
    Custom --> Princ[principles 추가]
    
    Exp --> New[새 Agent?]
    Ctx --> New
    Princ --> New
    
    New -->|Yes| Create[커스텀 Agent 생성]
    New -->|No| Update[기존 Agent 수정]
    
    Create --> Done[완료]
    Update --> Done
    Use --> Done
    
    style Custom fill:#fff4e1
    style Create fill:#ffe1e1
    style Done fill:#e1ffe1
```

### Frontend Developer 커스터마이징

**기본**:
```json
{
  "name": "Frontend Developer",
  "expertise": [
    "React 19",
    "Next.js 16",
    "TDD"
  ]
}
```

**Ecommerce 프로젝트용**:
```json
{
  "name": "Frontend Developer",
  "expertise": [
    "React 19/Next.js 16",
    "TDD (Red → Green → Refactor)",
    "Ecommerce Domain (Product, Order, Cart)",
    "Payment Integration (Toss, Kakao)",
    "Zustand State Management"
  ],
  "decision_framework": {
    "key_principles": [
      "Server Components as default",
      "TDD for core logic (payment, cart)",
      "Cart state in Zustand + localStorage",
      "Payment idempotency key required"
    ]
  },
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc",  // Ecommerce domain
    ".cursor/rules/styles.mdc"
  ]
}
```

### 커스텀 Agent 생성

**Payment Specialist**:
```json
{
  "name": "Payment Specialist",
  "expertise": [
    "PG Integration (Toss, Kakao)",
    "Payment Security (PCI DSS)",
    "Idempotency",
    "Webhook Handling"
  ],
  "role": "결제 시스템 개발 및 보안 검증",
  "responsibilities": {
    "primary": [
      "PG API 연동",
      "결제 보안 검증",
      "Idempotency key 관리",
      "Webhook 핸들링"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "PCI DSS compliance",
      "Idempotency key required",
      "Webhook signature verification",
      "Payment data encryption"
    ]
  },
  "context_files": [
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

---

## 🎨 styles.mdc 커스터마이징

### Ecommerce 예시

```markdown
# Design System

## Component Library
- **Primary**: shadcn/ui
- **Icons**: lucide-react
- **Forms**: react-hook-form + zod

## Color Tokens
- Primary: `bg-blue-600`, `text-blue-600`
- Success: `bg-green-500`, `text-green-500`
- Error: `bg-red-500`, `text-red-500`
- Price: `text-red-600` (강조), `text-gray-500` (원가)

## Typography
- Heading: font-bold, text-2xl ~ text-4xl
- Body: font-normal, text-base
- Price: font-bold, text-xl (할인가), text-sm line-through (원가)

## Layout
- Container: max-w-7xl mx-auto px-4
- Card: rounded-lg border shadow-sm
- Grid: grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3
```

---

## ✅ 검증 방법

### 1. project.mdc 검증

```
1. Domain Models 명확히 정의됨
2. API 엔드포인트 문서화됨
3. External Services 명시됨
```

### 2. Agent 검증

```
User: "결제 기능 개발해줘"

Expected:
- Frontend Developer 활성화
- Ecommerce domain 이해
- Payment integration 고려
- Idempotency key 적용
```

### 3. styles.mdc 검증

```
User: "상품 카드 UI 만들어줘"

Expected:
- shadcn/ui Card 사용
- 정의된 color tokens 사용
- 가격 표시 스타일 적용
```

---

## 🚫 안티패턴

### 1. 너무 일반적

**❌ 나쁨**:
```markdown
## Domain Models
- Entity 관리
```

**✅ 좋음**:
```markdown
## Domain Models
### Product
- 목적: 상품 관리
- 엔티티: Product, Category, Inventory
- API: /api/products
```

### 2. 프로젝트 특화 없이

**❌ 나쁨**:
```json
{
  "expertise": ["React", "TypeScript"]
}
```

**✅ 좋음**:
```json
{
  "expertise": [
    "React 19/Next.js 16",
    "Ecommerce Domain",
    "Payment Integration"
  ]
}
```

---

## 📚 다음 단계

- [검증 가이드 →](./25-verification.md)
- [Best Practices](../07-best-practices/26-best-practices.md)

---

## 🔗 관련 문서

- [← 초기 셋업](./23-initial-setup.md)
- [→ 검증 가이드](./25-verification.md)
- [Project Rules 가이드](../02-rules-system/07-project-rules-guide.md)
- [Utility Agents](../04-agent-system/17-utility-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

