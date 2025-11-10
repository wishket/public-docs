# ACT Mode 상세

> 계획 실행 및 TDD Cycle 수행

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

ACT Mode는 **PLAN을 실행**하고 **실제 코드를 구현**하는 단계입니다.

### 핵심 특징

- **Frontend Developer Agent 지속 활성화**
- **TDD Cycle 엄격히 준수** (Red → Green → Refactor)
- **품질 검증 필수**
- **완료 후 자동으로 PLAN으로 복귀**

---

## 🎯 ACT Mode 워크플로우

### 다이어그램 1: ACT Mode 전체 흐름

```mermaid
flowchart TD
    Start([User: ACT]) --> FD[Frontend Developer<br/>지속 활성화]
    
    FD --> T1{Todo 1}
    T1 -->|Core Logic| TDD[TDD Cycle]
    T1 -->|UI| TA[Test-After]
    
    TDD --> Impl1[구현 완료]
    TA --> Impl1
    
    Impl1 --> Q1[품질 검증]
    Q1 --> T2{다음 Todo?}
    
    T2 -->|있음| T1
    T2 -->|없음| Final[최종 검증]
    
    Final --> Return[자동 PLAN 복귀]
    
    style FD fill:#e1f5ff
    style TDD fill:#ffe1e1
    style Q1 fill:#e1ffe1
```

---

## 🔄 TDD Cycle (엄격 준수)

### 다이어그램 2: Red → Green → Refactor

```mermaid
stateDiagram-v2
    [*] --> Red: 테스트 작성
    
    Red --> Green: 최소 구현
    Green --> TestPass{테스트 통과?}
    
    TestPass -->|No| Green: 수정
    TestPass -->|Yes| Refactor: 리팩토링
    
    Refactor --> TestPass2{테스트 여전히 통과?}
    TestPass2 -->|No| Refactor: 수정
    TestPass2 -->|Yes| [*]: 완료
    
    note right of Red
        실패하는 테스트
        먼저 작성
    end note
    
    note right of Green
        테스트를 통과하는
        최소한의 코드
    end note
    
    note right of Refactor
        중복 제거
        구조 개선
    end note
```

### TDD 규칙

**Red (실패하는 테스트)**:
1. 테스트 파일 먼저 작성 (`*.unit.spec.tsx`)
2. 구현 전 테스트 실행 → 실패 확인
3. 명확한 실패 메시지

**Green (최소 구현)**:
1. 테스트를 통과하는 최소 코드
2. 중복/복잡성 무시
3. 테스트 통과만 목표

**Refactor (리팩토링)**:
1. 테스트 통과 상태 유지
2. 중복 제거 (DRY)
3. 구조 개선 (SOLID)
4. 테스트 재실행

---

## 🤖 Implementation Specialist 통합

### 다이어그램 3: Specialist 검증 구조

```mermaid
flowchart LR
    FD[Frontend Developer<br/>ACT Mode] --> IS{Implementation<br/>Specialists}
    
    IS --> Arch[Architecture<br/>검증]
    IS --> Test[Test Strategy<br/>검증]
    IS --> Perf[Performance<br/>검증]
    IS --> Sec[Security<br/>검증]
    IS --> A11y[Accessibility<br/>검증]
    IS --> SEO[SEO<br/>검증]
    IS --> DS[Design System<br/>검증]
    IS --> Doc[Documentation<br/>검증]
    IS --> CQ[Code Quality<br/>검증]
    
    style FD fill:#e1f5ff
    style IS fill:#f0f0f0
```

### Implementation Specialist 역할

| Specialist | Implementation 검증 | 필수/선택 |
|------------|------------------|---------|
| Architecture | 레이어 경계, 의존성 방향 | 필수 |
| Test Strategy | TDD 워크플로우, 커버리지 | 필수 |
| Code Quality | SOLID, DRY 준수 | 필수 |
| Performance | 번들 크기, 렌더링 최적화 | 선택 |
| Security | 인증/인가, XSS/CSRF | 선택 (보안 관련) |
| Accessibility | WCAG 준수 | 선택 (UI) |
| SEO | Metadata 구현 | 선택 (페이지) |
| Design System | 컴포넌트 사용 검증 | 선택 (UI) |
| Documentation | 문서화 품질 | 선택 |

---

## 📝 ACT 출력 형식

### 기본 구조

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: [Task Name]
✅ [완료된 작업]
- [생성/수정된 파일]: [설명]

### Step 2: [Task Name]
✅ [완료된 작업]
- [생성/수정된 파일]: [설명]

## 🏗️ Architecture Implementation Verification
(필요시)

## 🧪 Test Strategy Implementation Verification
(필요시)

## ⚡ Performance Implementation Verification
(필요시)

## 🔒 Security Implementation Verification
(필요시)

## ♿ Accessibility Implementation Verification
(필요시)

## 🔍 SEO Implementation Verification
(필요시)

## 🎨 Design System Implementation Verification
(필요시)

## 📚 Documentation Implementation Verification
(필요시)

## 📐 Code Quality Implementation Verification
(필요시)

## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing (coverage: X%)
- ✅ ESLint: Zero errors
- ✅ Design System: Used where applicable

## 📝 Next Steps
[자동으로 PLAN Mode로 복귀]

**Next:** Type `ACT` to continue, `PLAN` to review, or `EVAL` for quality assessment
```

---

## 💡 구현 전략

### TDD (Test-First) 구현

**순서**:
```
1. *.unit.spec.tsx 작성 (Red)
2. yarn test:unit 실행 → 실패 확인
3. *.types.ts 정의
4. *.ts/tsx 최소 구현 (Green)
5. yarn test:unit 실행 → 통과 확인
6. 리팩토링 (Refactor)
7. yarn test:unit 실행 → 여전히 통과
```

### Test-After 구현

**순서**:
```
1. *.types.ts 정의
2. *.constants.ts 정의 (필요시)
3. {Feature}.tsx 구현
4. {Feature}.parts.tsx 구현 (필요시)
5. *.unit.spec.tsx 작성
6. yarn test:unit 실행 → 통과 확인
7. 리팩토링
```

---

## 🔍 실전 예시

### 예시 1: Newsletter API (TDD)

**ACT 실행**:

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: Newsletter API 테스트 작성 (Red)
✅ 테스트 파일 생성
- `entities/newsletter/newsletterSubscribe.api.unit.spec.ts`
  - POST /api/newsletter/subscribe 성공 케이스
  - 잘못된 이메일 검증
  - 네트워크 에러 처리

```typescript
// newsletterSubscribe.api.unit.spec.ts
describe('newsletterSubscribeApi', () => {
  it('successfully subscribes with valid email', async () => {
    const result = await newsletterSubscribeApi('test@example.com');
    expect(result.success).toBe(true);
  });

  it('throws error with invalid email', async () => {
    await expect(
      newsletterSubscribeApi('invalid')
    ).rejects.toThrow();
  });
});
```

✅ 테스트 실행: **FAIL** (예상대로)

### Step 2: 타입 정의
✅ 타입 파일 생성
- `entities/newsletter/newsletterSubscribe.types.ts`

```typescript
export interface NewsletterSubscribeRequest {
  email: string;
}

export interface NewsletterSubscribeResponse {
  success: boolean;
  message: string;
}
```

### Step 3: API 함수 구현 (Green)
✅ API 함수 구현
- `entities/newsletter/newsletterSubscribe.api.ts`

```typescript
import { clientAxios } from '@/shared/api';
import type { NewsletterSubscribeRequest, NewsletterSubscribeResponse } from './newsletterSubscribe.types';

export const newsletterSubscribeApi = async (
  email: string
): Promise<NewsletterSubscribeResponse> => {
  const { data } = await clientAxios.post<NewsletterSubscribeResponse>(
    '/api/newsletter/subscribe',
    { email } satisfies NewsletterSubscribeRequest
  );
  return data;
};
```

✅ 테스트 실행: **PASS** ✅

### Step 4: 리팩토링 (Refactor)
✅ 이메일 검증 추출
- 유효성 검사 로직 분리

```typescript
// shared/utils/validation.utils.ts
export const isValidEmail = (email: string): boolean => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
};

// newsletterSubscribe.api.ts
if (!isValidEmail(email)) {
  throw new Error('Invalid email format');
}
```

✅ 테스트 실행: **PASS** ✅

## 🧪 Test Strategy Implementation Verification
- ✅ TDD 워크플로우 준수 (Red → Green → Refactor)
- ✅ Test coverage: 100% (API 함수)
- ✅ No mocking (실제 clientAxios 사용)

## 📐 Code Quality Implementation Verification
- ✅ SOLID: Single Responsibility (API 함수 하나의 책임)
- ✅ DRY: 이메일 검증 로직 재사용
- ✅ TypeScript strict: 모든 타입 명시

## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing (coverage: 100%)
- ✅ ESLint: Zero errors

## 📝 Next Steps
자동으로 PLAN Mode로 복귀합니다.

**Next:** Type `ACT` to continue
```

### 예시 2: UI 컴포넌트 (Test-After)

```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress

### Step 1: 타입 및 상수 정의
✅ 파일 생성
- `features/NewsletterSubscription/NewsletterSubscription.types.ts`
- `features/NewsletterSubscription/NewsletterSubscription.constants.ts`

### Step 2: 컴포넌트 구현
✅ Server Component 우선
- `features/NewsletterSubscription/NewsletterSubscription.tsx`

```typescript
import { Typography, Input, Button } from '@wishket/design-system';
import { twMerge } from 'tailwind-merge';

export const NewsletterSubscription = ({ className }: Props) => {
  return (
    <div className={twMerge('flex flex-col gap-4', className)}>
      <Typography variant="heading2" className="text-w-gray-900">
        뉴스레터 구독
      </Typography>
      <NewsletterForm />
    </div>
  );
};
```

✅ Client Component 분리
- `features/NewsletterSubscription/NewsletterSubscription.parts.tsx`

```typescript
'use client';

import { useNewsletterSubscribeMutation } from '@/entities/newsletter';

export const NewsletterForm = () => {
  const { mutate, isPending } = useNewsletterSubscribeMutation();
  // ... 구현
};
```

### Step 3: 테스트 작성
✅ 테스트 파일
- `features/NewsletterSubscription/NewsletterSubscription.unit.spec.tsx`

### Step 4: 리팩토링
✅ 중복 제거, 접근성 개선

## ♿ Accessibility Implementation Verification
- ✅ ARIA labels 추가
- ✅ Keyboard navigation 지원
- ✅ Error messages role="alert"

## 🎨 Design System Implementation Verification
- ✅ @wishket/design-system 컴포넌트 우선 사용
- ✅ twMerge로 className 조합
- ✅ Design tokens (w- prefix) 사용

## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing (coverage: 95%)
- ✅ ESLint: Zero errors
- ✅ Design System: Typography, Input, Button 사용

**Next:** Type `EVAL` for quality assessment
```

---

## 🚫 안티패턴

### 1. TDD Cycle 미준수

**❌ 잘못**:
```
구현 먼저 → 테스트 나중에
```

**✅ 올바름**:
```
Red (테스트) → Green (구현) → Refactor
```

### 2. 품질 검증 생략

**❌ 잘못**:
```markdown
## ✅ Quality Checks
(생략)
```

**✅ 올바름**:
```markdown
## ✅ Quality Checks
- ✅ TypeScript: All types explicit
- ✅ Tests: All passing (coverage: 95%)
- ✅ ESLint: Zero errors
```

### 3. Specialist 검증 미수행

**❌ 잘못**:
```markdown
(Specialist 검증 섹션 없음)
```

**✅ 올바름**:
```markdown
## 🧪 Test Strategy Implementation Verification
## 📐 Code Quality Implementation Verification
```

---

## 📚 다음 단계

- [EVAL Mode →](./11-eval-mode.md)
- [TDD 워크플로우](../05-practical-guide/19-tdd-workflow.md)
- [UI 워크플로우](../05-practical-guide/20-ui-workflow.md)

---

## 🔗 관련 문서

- [← PLAN Mode](./09-plan-mode.md)
- [→ EVAL Mode](./11-eval-mode.md)
- [Frontend Developer Agent](../04-agent-system/14-core-agents.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

