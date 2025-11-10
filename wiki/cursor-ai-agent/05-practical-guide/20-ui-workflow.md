# UI 워크플로우

> Test-After: 구현 먼저, 테스트 나중에

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

**Test-After**는 UI 컴포넌트 개발에 사용되는 워크플로우입니다.

### 적용 대상

- `features/` - 피처 컴포넌트
- `widgets/` - 복합 위젯
- `shared/Components/` - 재사용 UI 컴포넌트

---

## 🎯 Test-After 흐름

### 다이어그램 1: 구현 → 테스트 흐름

```mermaid
flowchart TD
    Start([요구사항]) --> Types[1. Types 정의]
    
    Types --> Const[2. Constants 정의]
    Const --> Impl[3. 컴포넌트 구현]
    
    Impl --> Main[{Feature}.tsx]
    Impl --> Parts[{Feature}.parts.tsx]
    
    Main --> Test[4. 테스트 작성]
    Parts --> Test
    
    Test --> TestFile[*.unit.spec.tsx]
    TestFile --> Run[yarn test:unit]
    Run --> Check{통과?}
    
    Check -->|No| Fix[수정]
    Fix --> Run
    Check -->|Yes| Refactor[5. 리팩토링]
    
    Refactor --> Done[완료]
    
    style Types fill:#fff4e1
    style Impl fill:#e1f5ff
    style Test fill:#ffe1e1
    style Refactor fill:#e1ffe1
```

---

## 📝 파일 생성 순서

### 다이어그램 2: UI 파일 순서

```mermaid
flowchart LR
    Step1[1. Types<br/>*.types.ts] --> Step2[2. Constants<br/>*.constants.ts]
    Step2 --> Step3[3. Component<br/>{Feature}.tsx]
    Step3 --> Step4[4. Parts<br/>{Feature}.parts.tsx]
    Step4 --> Step5[5. Test<br/>*.unit.spec.tsx]
    Step5 --> Step6[6. Refactor]
    
    style Step1 fill:#fff4e1
    style Step3 fill:#e1f5ff
    style Step5 fill:#ffe1e1
    style Step6 fill:#e1ffe1
```

### 순서 규칙

**권장 순서**:
1. **Types** - `*.types.ts`
2. **Constants** - `*.constants.ts` (필요시)
3. **Main Component** - `{Feature}.tsx`
4. **Sub-components** - `{Feature}.parts.tsx` (필요시)
5. **Tests** - `*.unit.spec.tsx`
6. **Refactor** - 개선

---

## 💡 실전 예시

### 예시 1: Newsletter 구독 UI

#### Step 1: Types 정의

**파일**: `features/NewsletterSubscription/NewsletterSubscription.types.ts`

```typescript
export interface NewsletterSubscriptionProps {
  className?: string;
  onSuccess?: () => void;
}

export interface NewsletterFormProps {
  onSubmit: (email: string) => void;
  isPending: boolean;
  error?: Error | null;
}
```

#### Step 2: Constants 정의 (선택적)

**파일**: `features/NewsletterSubscription/NewsletterSubscription.constants.ts`

```typescript
export const NEWSLETTER_MESSAGES = {
  TITLE: '뉴스레터 구독',
  DESCRIPTION: '최신 IT 소식을 받아보세요',
  PLACEHOLDER: '이메일 주소 입력',
  BUTTON: '구독하기',
  SUCCESS: '구독이 완료되었습니다',
  ERROR: '구독에 실패했습니다',
} as const;
```

#### Step 3: Main Component 구현

**파일**: `features/NewsletterSubscription/NewsletterSubscription.tsx`

```typescript
import { Typography } from '@wishket/design-system';
import { twMerge } from 'tailwind-merge';
import type { NewsletterSubscriptionProps } from './NewsletterSubscription.types';
import { NEWSLETTER_MESSAGES } from './NewsletterSubscription.constants';
import { NewsletterForm } from './NewsletterSubscription.parts';

export const NewsletterSubscription = ({
  className,
  onSuccess,
}: NewsletterSubscriptionProps) => {
  return (
    <div className={twMerge('flex flex-col gap-4', className)}>
      <Typography variant="heading2" className="text-w-gray-900">
        {NEWSLETTER_MESSAGES.TITLE}
      </Typography>
      
      <Typography variant="body1" className="text-w-gray-600">
        {NEWSLETTER_MESSAGES.DESCRIPTION}
      </Typography>
      
      <NewsletterForm onSuccess={onSuccess} />
    </div>
  );
};
```

#### Step 4: Sub-components 구현

**파일**: `features/NewsletterSubscription/NewsletterSubscription.parts.tsx`

```typescript
'use client';

import { useState } from 'react';
import { Input, Button, Typography } from '@wishket/design-system';
import { useNewsletterSubscribeMutation } from '@/entities/newsletter';
import { NEWSLETTER_MESSAGES } from './NewsletterSubscription.constants';

export const NewsletterForm = ({
  onSuccess,
}: {
  onSuccess?: () => void;
}) => {
  const [email, setEmail] = useState('');
  const { mutate, isPending, isError, error } = useNewsletterSubscribeMutation();

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    mutate(email, {
      onSuccess: () => {
        setEmail('');
        onSuccess?.();
      },
    });
  };

  return (
    <form onSubmit={handleSubmit} className="flex flex-col gap-3">
      <Input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder={NEWSLETTER_MESSAGES.PLACEHOLDER}
        required
      />
      
      <Button type="submit" disabled={isPending}>
        {isPending ? '처리 중...' : NEWSLETTER_MESSAGES.BUTTON}
      </Button>
      
      {isError && (
        <Typography variant="body2" className="text-w-error-500">
          {error?.message || NEWSLETTER_MESSAGES.ERROR}
        </Typography>
      )}
    </form>
  );
};
```

#### Step 5: 테스트 작성

**파일**: `features/NewsletterSubscription/NewsletterSubscription.unit.spec.tsx`

```typescript
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { NewsletterSubscription } from './NewsletterSubscription';

describe('NewsletterSubscription', () => {
  it('renders newsletter subscription form', () => {
    render(<NewsletterSubscription />);
    
    expect(screen.getByText('뉴스레터 구독')).toBeInTheDocument();
    expect(screen.getByPlaceholderText('이메일 주소 입력')).toBeInTheDocument();
    expect(screen.getByRole('button', { name: '구독하기' })).toBeInTheDocument();
  });

  it('submits email on form submission', async () => {
    const user = userEvent.setup();
    const onSuccess = jest.fn();
    
    render(<NewsletterSubscription onSuccess={onSuccess} />);
    
    const input = screen.getByPlaceholderText('이메일 주소 입력');
    const button = screen.getByRole('button', { name: '구독하기' });
    
    await user.type(input, 'test@example.com');
    await user.click(button);
    
    await waitFor(() => {
      expect(onSuccess).toHaveBeenCalled();
    });
  });

  it('shows error message on failed submission', async () => {
    const user = userEvent.setup();
    
    render(<NewsletterSubscription />);
    
    const input = screen.getByPlaceholderText('이메일 주소 입력');
    const button = screen.getByRole('button', { name: '구독하기' });
    
    await user.type(input, 'invalid-email');
    await user.click(button);
    
    await waitFor(() => {
      expect(screen.getByText(/실패했습니다/)).toBeInTheDocument();
    });
  });
});
```

**실행**:
```bash
yarn test:unit
```

**결과**: ✅ PASS

#### Step 6: 리팩토링

- 중복 제거
- 접근성 개선 (ARIA labels)
- 디자인 시스템 활용도 높이기
- 성능 최적화 (React.memo 필요시)

---

## 🎨 Server Component 우선 전략

### Server Component vs Client Component

**기본 규칙**:
```
Server Component (기본) → 필요시 Client Component
```

**Client Component 필요 조건**:
- `useState`, `useEffect` 등 React hooks
- 이벤트 핸들러 (`onClick`, `onChange`)
- 브라우저 API 사용

### 분리 패턴

**Main (Server Component)**:
```typescript
// NewsletterSubscription.tsx
import { Typography } from '@wishket/design-system';
import { NewsletterForm } from './NewsletterSubscription.parts';

// Server Component (기본)
export const NewsletterSubscription = ({ className }: Props) => {
  return (
    <div className={className}>
      <Typography variant="heading2">뉴스레터 구독</Typography>
      <NewsletterForm />
    </div>
  );
};
```

**Parts (Client Component)**:
```typescript
// NewsletterSubscription.parts.tsx
'use client';

import { useState } from 'react';

// Client Component (필요시)
export const NewsletterForm = () => {
  const [email, setEmail] = useState('');
  // ... 상태와 이벤트 핸들러
};
```

---

## 🚫 안티패턴

### 1. 테스트 없는 구현

**❌ 잘못**:
```
구현만 하고 테스트 생략
```

**✅ 올바름**:
```
구현 → 테스트 → 리팩토링
```

### 2. 모든 것을 Client Component로

**❌ 잘못**:
```typescript
// NewsletterSubscription.tsx
'use client';  // 불필요

export const NewsletterSubscription = () => {
  return <div>...</div>; // 상태 없음
};
```

**✅ 올바름**:
```typescript
// Server Component (기본)
export const NewsletterSubscription = () => {
  return <div>...</div>;
};
```

### 3. Design System 미사용

**❌ 잘못**:
```typescript
<div className="text-base font-medium">제목</div>
<input className="border rounded px-4 py-2" />
<button className="bg-blue-500 text-white">버튼</button>
```

**✅ 올바름**:
```typescript
import { Typography, Input, Button } from '@wishket/design-system';

<Typography variant="heading2">제목</Typography>
<Input />
<Button>버튼</Button>
```

---

## 📚 다음 단계

- [Code Review 워크플로우 →](./21-code-review-workflow.md)
- [고급 시나리오](./22-advanced-scenarios.md)

---

## 🔗 관련 문서

- [← TDD 워크플로우](./19-tdd-workflow.md)
- [→ Code Review 워크플로우](./21-code-review-workflow.md)
- [ACT Mode](../03-modes-system/10-act-mode.md)
- [Design System](../02-rules-system/07-project-rules-guide.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

