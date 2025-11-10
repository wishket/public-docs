# TDD 워크플로우

> Test-First: Red → Green → Refactor

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

**TDD (Test-Driven Development)**는 Core Logic 개발에 사용되는 워크플로우입니다.

### 적용 대상

- `entities/*/apis/` - API 호출 함수
- `entities/*/models/` - React Query 훅
- `shared/utils/` - 유틸리티 함수
- `shared/hooks/` - 비즈니스 로직 훅

---

## 🎯 TDD Cycle

### 다이어그램 1: Red → Green → Refactor 전체 흐름

```mermaid
flowchart TD
    Start([요구사항]) --> Red[Red: 실패하는 테스트]
    
    Red --> TestFile[*.unit.spec.tsx 작성]
    TestFile --> RunRed[yarn test:unit]
    RunRed --> FailCheck{실패?}
    
    FailCheck -->|No| RedFix[테스트 수정]
    RedFix --> RunRed
    FailCheck -->|Yes| Green[Green: 최소 구현]
    
    Green --> Types[*.types.ts 정의]
    Types --> Impl[*.ts 최소 구현]
    Impl --> RunGreen[yarn test:unit]
    RunGreen --> PassCheck{통과?}
    
    PassCheck -->|No| ImplFix[구현 수정]
    ImplFix --> RunGreen
    PassCheck -->|Yes| Refactor[Refactor: 리팩토링]
    
    Refactor --> Clean[중복 제거, 구조 개선]
    Clean --> RunRefactor[yarn test:unit]
    RunRefactor --> RefactorCheck{통과?}
    
    RefactorCheck -->|No| Refactor
    RefactorCheck -->|Yes| Done[완료]
    
    style Red fill:#ffe1e1
    style Green fill:#e1ffe1
    style Refactor fill:#e1f5ff
```

---

## 📝 파일 생성 순서

### 다이어그램 2: TDD 파일 순서

```mermaid
flowchart LR
    Step1[1. Test<br/>*.unit.spec.tsx] --> Step2[2. Types<br/>*.types.ts]
    Step2 --> Step3[3. Implementation<br/>*.ts]
    Step3 --> Step4[4. Refactor<br/>코드 개선]
    
    style Step1 fill:#ffe1e1
    style Step2 fill:#fff4e1
    style Step3 fill:#e1ffe1
    style Step4 fill:#e1f5ff
```

### 순서 규칙

**필수 순서**:
1. **Test 먼저** - `*.unit.spec.tsx`
2. **Types** - `*.types.ts`
3. **Implementation** - `*.ts`
4. **Refactor** - 개선

---

## 💡 실전 예시

### 예시 1: Newsletter API (완전한 TDD)

#### Step 1: Red - 실패하는 테스트

**파일**: `entities/newsletter/newsletterSubscribe.api.unit.spec.ts`

```typescript
import { newsletterSubscribeApi } from './newsletterSubscribe.api';

describe('newsletterSubscribeApi', () => {
  it('successfully subscribes with valid email', async () => {
    const result = await newsletterSubscribeApi('test@example.com');
    
    expect(result.success).toBe(true);
    expect(result.message).toBeDefined();
  });

  it('throws error with invalid email', async () => {
    await expect(
      newsletterSubscribeApi('invalid-email')
    ).rejects.toThrow('Invalid email format');
  });

  it('handles network errors', async () => {
    // MSW로 네트워크 에러 시뮬레이션
    await expect(
      newsletterSubscribeApi('test@example.com')
    ).rejects.toThrow();
  });
});
```

**실행**:
```bash
yarn test:unit
```

**결과**: ❌ FAIL (파일 없음, 예상대로)

#### Step 2: Types 정의

**파일**: `entities/newsletter/newsletterSubscribe.types.ts`

```typescript
export interface NewsletterSubscribeRequest {
  email: string;
}

export interface NewsletterSubscribeResponse {
  success: boolean;
  message: string;
}
```

#### Step 3: Green - 최소 구현

**파일**: `entities/newsletter/newsletterSubscribe.api.ts`

```typescript
import { clientAxios } from '@/shared/api';
import type {
  NewsletterSubscribeRequest,
  NewsletterSubscribeResponse,
} from './newsletterSubscribe.types';

export const newsletterSubscribeApi = async (
  email: string
): Promise<NewsletterSubscribeResponse> => {
  // 이메일 검증 (간단하게)
  if (!email.includes('@')) {
    throw new Error('Invalid email format');
  }

  const { data } = await clientAxios.post<NewsletterSubscribeResponse>(
    '/api/newsletter/subscribe',
    { email } satisfies NewsletterSubscribeRequest
  );
  
  return data;
};
```

**실행**:
```bash
yarn test:unit
```

**결과**: ✅ PASS

#### Step 4: Refactor - 리팩토링

**이메일 검증 로직 추출**:

**파일**: `shared/utils/validation.utils.ts`

```typescript
export const isValidEmail = (email: string): boolean => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
};
```

**파일**: `entities/newsletter/newsletterSubscribe.api.ts` (개선)

```typescript
import { clientAxios } from '@/shared/api';
import { isValidEmail } from '@/shared/utils/validation.utils';
import type {
  NewsletterSubscribeRequest,
  NewsletterSubscribeResponse,
} from './newsletterSubscribe.types';

export const newsletterSubscribeApi = async (
  email: string
): Promise<NewsletterSubscribeResponse> => {
  if (!isValidEmail(email)) {
    throw new Error('Invalid email format');
  }

  const { data } = await clientAxios.post<NewsletterSubscribeResponse>(
    '/api/newsletter/subscribe',
    { email } satisfies NewsletterSubscribeRequest
  );
  
  return data;
};
```

**실행**:
```bash
yarn test:unit
```

**결과**: ✅ PASS (여전히 통과)

---

## 📊 Test Coverage 추적

### 다이어그램 3: Coverage 목표

```mermaid
flowchart TD
    Tests[테스트 작성] --> Run[yarn test:unit --coverage]
    
    Run --> Check{Coverage?}
    
    Check -->|< 90%| Add[테스트 추가]
    Add --> Run
    
    Check -->|≥ 90%| Pass[✅ 목표 달성]
    
    style Check fill:#fff4e1
    style Pass fill:#e1ffe1
```

### Coverage 목표

- **Core Logic**: 90%+ 필수
- **Edge Cases**: 모든 에러 케이스
- **Happy Path**: 성공 시나리오

### Coverage 확인

```bash
yarn test:unit --coverage
```

**출력 예시**:
```
File                              | % Stmts | % Branch | % Funcs | % Lines
----------------------------------|---------|----------|---------|--------
newsletterSubscribe.api.ts        |   100   |   100    |   100   |   100
newsletterSubscribe.model.ts      |   95    |   90     |   100   |   95
```

---

## 🔄 React Query 훅 TDD

### 예시 2: Newsletter Mutation 훅

#### Step 1: Red - 테스트

**파일**: `entities/newsletter/newsletterSubscribe.model.unit.spec.tsx`

```typescript
import { renderHook, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useNewsletterSubscribeMutation } from './newsletterSubscribe.model';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  });
  
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};

describe('useNewsletterSubscribeMutation', () => {
  it('successfully subscribes with valid email', async () => {
    const { result } = renderHook(
      () => useNewsletterSubscribeMutation(),
      { wrapper: createWrapper() }
    );

    result.current.mutate('test@example.com');

    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true);
    });
  });

  it('handles error for invalid email', async () => {
    const { result } = renderHook(
      () => useNewsletterSubscribeMutation(),
      { wrapper: createWrapper() }
    );

    result.current.mutate('invalid');

    await waitFor(() => {
      expect(result.current.isError).toBe(true);
    });
  });
});
```

**실행**: ❌ FAIL

#### Step 2: Green - 구현

**파일**: `entities/newsletter/newsletterSubscribe.model.ts`

```typescript
import { useMutation } from '@tanstack/react-query';
import { newsletterSubscribeApi } from './newsletterSubscribe.api';

export const useNewsletterSubscribeMutation = () => {
  return useMutation({
    mutationFn: newsletterSubscribeApi,
  });
};
```

**실행**: ✅ PASS

#### Step 3: Refactor - 개선

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { newsletterSubscribeApi } from './newsletterSubscribe.api';

export const useNewsletterSubscribeMutation = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: newsletterSubscribeApi,
    onSuccess: () => {
      // 캐시 무효화 (필요시)
      queryClient.invalidateQueries({ queryKey: ['newsletter'] });
    },
  });
};
```

**실행**: ✅ PASS

---

## 🚫 안티패턴

### 1. 테스트 없이 구현

**❌ 잘못**:
```
구현 먼저 → 테스트 나중에
```

**✅ 올바름**:
```
Red (테스트) → Green (구현) → Refactor
```

### 2. 복잡한 첫 구현

**❌ 잘못**:
```typescript
// Green 단계에서 과도한 최적화
export const newsletterSubscribeApi = async (email: string) => {
  // 복잡한 로직, 에러 처리, 최적화...
};
```

**✅ 올바름**:
```typescript
// Green: 테스트를 통과하는 최소 코드
export const newsletterSubscribeApi = async (email: string) => {
  const { data } = await clientAxios.post('/api/newsletter/subscribe', { email });
  return data;
};

// Refactor: 그 다음 개선
```

### 3. Refactor 생략

**❌ 잘못**:
```
Red → Green → 다음 기능
(리팩토링 생략)
```

**✅ 올바름**:
```
Red → Green → Refactor → 다음 기능
```

---

## 📚 다음 단계

- [UI 워크플로우 →](./20-ui-workflow.md)
- [Code Review 워크플로우](./21-code-review-workflow.md)

---

## 🔗 관련 문서

- [← 기본 워크플로우](./18-basic-workflow.md)
- [→ UI 워크플로우](./20-ui-workflow.md)
- [ACT Mode](../03-modes-system/10-act-mode.md)
- [Augmented Coding](../02-rules-system/06-augmented-coding.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

