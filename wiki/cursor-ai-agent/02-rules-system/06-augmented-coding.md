# Augmented Coding

> Kent Beck의 Augmented Coding 철학 - AI와 함께하는 고품질 코드 작성

**작성일**: 2025-11-10  
**Version**: 1.0.0  
**참고**: [Kent Beck's Augmented Coding: Beyond the Vibes](https://tidyfirst.substack.com/p/augmented-coding-beyond-the-vibes)

---

## 📖 개요

`augmented-coding.mdc`는 Kent Beck의 **Augmented Coding** 철학을 구현한 Rules 파일입니다.

### augmented-coding.mdc의 역할

**정의 내용**:
1. Vibe Coding vs Augmented Coding 철학
2. TDD Cycle (Red → Green → Refactor)
3. Tidy First Approach
4. 코드 품질 기준 (SOLID, DRY)
5. 커밋 규칙
6. AI 모니터링 체크포인트

**특징**:
- ✅ 방법론 중심
- ✅ 언어/프레임워크 독립적
- ✅ 수정 불필요 (표준)

---

## 🎯 철학: Beyond Vibe Coding

### Vibe Coding의 문제점

**Vibe Coding이란?**
- 코드 품질 무시, 동작만 확인
- 에러를 AI에게 무작정 피드백
- 테스트 없음
- 일관성 없음
- "그냥 돌아가면 OK"

```mermaid
flowchart TD
    A[AI에게 요청] --> B[코드 생성]
    B --> C{동작?}
    C -->|No| D[에러 복사]
    D --> A
    C -->|Yes| E[그냥 사용]
    E --> F[낮은 품질]
    F --> G[기술 부채]
```

**문제**:
- 코드를 이해하지 못함
- 품질 기준 없음
- 유지보수 불가능
- 기술 부채 누적

### Augmented Coding의 해결책

**Augmented Coding이란?**
- AI 생성 코드도 **같은 품질 기준** 적용
- 코드 품질, 복잡도, 테스트, 커버리지 모두 중요
- "깔끔한 코드가 동작한다" (Tidy code that works)
- 타이핑은 AI가, 판단은 사람이

```mermaid
flowchart TD
    A[요구사항 정의] --> B[TDD Cycle]
    B --> C[Red: 테스트]
    C --> D[Green: 구현]
    D --> E[Refactor: 개선]
    E --> F{품질 기준?}
    F -->|No| G[Tidy First]
    G --> E
    F -->|Yes| H[고품질 코드]
```

**핵심 원칙**:
- ✅ AI 생성 코드 = 손으로 작성한 코드와 **동일한 기준**
- ✅ 테스트 커버리지 90%+
- ✅ TypeScript strict mode
- ✅ SOLID 원칙 준수
- ✅ 코드 리뷰 필수

---

## 🔴🟢♻️ TDD Cycle (Strict Adherence)

### Red → Green → Refactor

```mermaid
stateDiagram-v2
    [*] --> Red: 1. 실패하는 테스트 작성
    Red --> Green: 2. 최소한의 구현
    Green --> Refactor: 3. 구조 개선
    Refactor --> Red: 다음 기능
    Refactor --> [*]: 완료
```

### 1. Red (빨강) - 실패하는 테스트

**목적**: 기능의 명세 정의

**작성 내용**:
```typescript
describe('calculateTotal', () => {
  it('should calculate total price with tax', () => {
    const result = calculateTotal(100, 0.1);
    expect(result).toBe(110);
  });
});
```

**결과**: ❌ 테스트 실패 (함수 미구현)

**규칙**:
- 🔴 한 번에 하나의 테스트만
- 🔴 구현 전에 먼저 작성
- 🔴 명확한 기대값 정의
- 🔴 Edge case 포함

### 2. Green (초록) - 최소한의 구현

**목적**: 테스트 통과

**구현 내용**:
```typescript
function calculateTotal(price: number, taxRate: number): number {
  return price + (price * taxRate);
}
```

**결과**: ✅ 테스트 통과

**규칙**:
- 🔴 최소한의 코드만 작성
- 🔴 "Fake it till you make it" 허용
- 🔴 테스트만 통과하면 OK
- 🔴 과도한 최적화 금지

### 3. Refactor (리팩토링) - 구조 개선

**목적**: 코드 품질 향상

**개선 내용**:
```typescript
function calculateTotal(price: number, taxRate: number): number {
  validatePrice(price);
  validateTaxRate(taxRate);
  
  const tax = calculateTax(price, taxRate);
  return price + tax;
}

function calculateTax(price: number, rate: number): number {
  return price * rate;
}
```

**결과**: ✅ 테스트 여전히 통과, 코드 개선

**규칙**:
- 🔴 테스트 통과 상태에서만 리팩토링
- 🔴 한 번에 하나씩 변경
- 🔴 매 변경마다 테스트 실행
- 🔴 동작 변경 금지

### TDD 핵심 규칙

1. **한 번에 하나의 테스트**
2. **최소한의 코드로 통과**
3. **매 변경마다 테스트 실행**
4. **리팩토링 단계 절대 생략 금지**

---

## 🧹 Tidy First Approach

### 핵심 원칙

**"구조 변경과 동작 변경을 절대 섞지 마라"**

```mermaid
flowchart LR
    A[작업 시작] --> B{변경 유형?}
    B -->|구조만| C[Tidy First]
    B -->|동작만| D[Behavioral Change]
    B -->|둘 다| E[구조 먼저]
    
    C --> F[Commit: refactor]
    E --> F
    F --> G[동작 변경]
    G --> H[Commit: feat/fix]
    D --> H
```

### 구조 변경 (Structural Changes)

**정의**: 동작을 바꾸지 않는 코드 정리

**예시**:
- 변수/함수/파일 이름 변경
- 함수 추출 (Extract Method)
- 파일 간 코드 이동
- Import 정리
- 포맷팅 수정

**검증 방법**:
```bash
# 변경 전 테스트 실행
yarn test  # ✅ All pass

# 구조 변경

# 변경 후 테스트 실행
yarn test  # ✅ All pass (동일한 결과)
```

**커밋 메시지**:
```
refactor: extract validation logic to utils
refactor: rename getUserData to fetchUserProfile
refactor: reorganize imports
```

### 동작 변경 (Behavioral Changes)

**정의**: 실제 기능 추가/수정

**예시**:
- 새로운 기능
- 버그 수정
- 로직 수정
- API 통합

**커밋 메시지**:
```
feat: add email subscription endpoint
fix: resolve login timeout issue
```

### Workflow 규칙

**Both 필요 시**:
```
1. Structural changes (Tidy First)
   → Commit: refactor

2. Behavioral changes
   → Commit: feat/fix
```

**절대 금지**:
```
❌ 한 커밋에 구조 + 동작 변경 혼합
```

**이유**: 
- 코드 리뷰 어려움
- 문제 발생 시 원인 파악 어려움
- Git history 복잡

---

## 🎯 코드 품질 기준

### SOLID 원칙

#### S - Single Responsibility Principle

**각 함수/클래스는 하나의 책임만**

```typescript
// ❌ Bad: 여러 책임
function handleUser(user: User) {
  validateUser(user);
  saveToDatabase(user);
  sendEmail(user);
  logActivity(user);
}

// ✅ Good: 책임 분리
function validateUser(user: User): boolean { }
function saveUser(user: User): void { }
function notifyUser(user: User): void { }
function logUserActivity(user: User): void { }
```

#### O - Open/Closed Principle

**확장에는 열려있고, 수정에는 닫혀있어야**

```typescript
// ✅ Good: 확장 가능
interface PaymentMethod {
  process(amount: number): Promise<void>;
}

class CreditCard implements PaymentMethod {
  process(amount: number) { /* ... */ }
}

class PayPal implements PaymentMethod {
  process(amount: number) { /* ... */ }
}
```

#### L - Liskov Substitution Principle

**하위 타입은 상위 타입을 대체 가능해야**

#### I - Interface Segregation Principle

**클라이언트는 사용하지 않는 인터페이스에 의존하지 않아야**

#### D - Dependency Inversion Principle

**추상화에 의존, 구체화에 의존 금지**

### DRY (Don't Repeat Yourself)

**중복 제거**

```typescript
// ❌ Bad: 중복
function getFullName(firstName: string, lastName: string) {
  return `${firstName} ${lastName}`;
}

function getUserDisplay(user: User) {
  return `${user.firstName} ${user.lastName}`;
}

// ✅ Good: 중복 제거
function formatFullName(firstName: string, lastName: string) {
  return `${firstName} ${lastName}`;
}

function getFullName(user: User) {
  return formatFullName(user.firstName, user.lastName);
}
```

### 복잡도 관리

**함수 크기**:
- 🔴 10-20줄 이하 권장
- 🔴 하나의 기능만
- 🔴 중첩 최소화 (3단계 이하)

**Cyclomatic Complexity**:
- 🔴 10 이하 유지
- 🔴 조건문 줄이기

---

## 📝 커밋 규칙

### Conventional Commits

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type**:
- `feat`: 새 기능
- `fix`: 버그 수정
- `refactor`: 리팩토링
- `test`: 테스트 추가/수정
- `docs`: 문서 변경
- `chore`: 빌드/설정 변경

**예시**:
```
feat(auth): add OAuth login support

- Implement Google OAuth
- Add login callback handler
- Update session management

Closes #123
```

### 커밋 시점

**Only when**:
1. ✅ 모든 테스트 통과
2. ✅ 모든 린터 오류 해결
3. ✅ 하나의 논리적 단위
4. ✅ 명확한 커밋 메시지

**Never**:
- ❌ 테스트 실패 상태
- ❌ 린터 오류 존재
- ❌ WIP (Work In Progress)
- ❌ 여러 작업 혼합

---

## 👀 AI 모니터링 체크포인트

### 🚨 Warning Signs (즉시 중단)

AI가 다음 행동을 하면 **즉시 중단**하고 수정:

#### 1. 불필요한 복잡도
```typescript
// 🚨 AI가 복잡한 루프 생성
for (let i = 0; i < arr.length; i++) {
  for (let j = 0; j < arr[i].length; j++) {
    // ...
  }
}

// ✅ 더 간단한 해결책
const result = arr.flatMap(item => item);
```

#### 2. 요청하지 않은 기능
```typescript
// 🚨 AI가 추가 기능 구현
function login(email: string, password: string) {
  // ... 로그인 로직
  sendWelcomeEmail(email);  // ← 요청하지 않음
  logActivity(email);        // ← 요청하지 않음
}
```

#### 3. 테스트 무시/삭제
```typescript
// 🚨 AI가 테스트 비활성화
describe.skip('LoginForm', () => {  // ← 절대 안 됨
  // ...
});
```

#### 4. 복잡도 증가
```typescript
// 🚨 더 복잡해짐
function process(data: any) {  // ← any 사용
  if (data && data.items && data.items.length) {  // ← 중첩
    for (let item of data.items) {
      if (item.valid) {
        // ...
      }
    }
  }
}
```

#### 5. 현재 요구사항 초과 구현
```typescript
// 🚨 미래를 위한 과도한 추상화
class AbstractFactoryPattern {  // ← 필요 이상으로 복잡
  // ...
}
```

### ✅ Good AI Behavior

- 정확히 요청한 것만 구현
- 현재 테스트만 통과
- 코드 단순하게 유지
- 기존 패턴 준수

### 개입 전략

**지속적인 검토**:
```
1. AI 응답 후 코드 확인
2. 요청과 일치하는지 검증
3. 벗어나면 즉시 중단
4. 구체적인 다음 단계 제시
```

**예시**:
```
You: "다음 테스트를 위해, keys를 역순으로 추가하세요"
(구체적 지시)
```

---

## 📊 테스트 표준

### 커버리지 목표

- 🔴 **Core Logic**: 90%+ 필수
- 🔴 **UI Components**: 사용자 상호작용 중심
- 🔴 **Edge Cases**: 모든 경계 조건
- 🔴 **Error Cases**: 모든 에러 시나리오

### 테스트 구조

```typescript
describe('[ComponentName]', () => {
  describe('when [condition]', () => {
    it('should [expected behavior]', () => {
      // Arrange
      const input = createTestInput();
      
      // Act
      const result = performAction(input);
      
      // Assert
      expect(result).toBe(expected);
    });
  });
});
```

### No Mocking 원칙

**실제 동작하는 코드만 작성**

```typescript
// ❌ Bad: Mocking
jest.mock('./api');

// ✅ Good: Real implementation or MSW
import { setupServer } from 'msw/node';
const server = setupServer(/* handlers */);
```

---

## 🎯 실전 적용

### TDD Workflow 예시

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant AI as AI Assistant
    participant Test as Test Suite
    
    Dev->>AI: "테스트 작성: 사용자 인증"
    AI->>Test: auth.unit.spec.tsx (Red)
    Test-->>Dev: ❌ Fail
    
    Dev->>AI: "테스트 통과하는 최소 구현"
    AI->>Test: auth.ts (Green)
    Test-->>Dev: ✅ Pass
    
    Dev->>AI: "리팩토링: 검증 로직 분리"
    AI->>Test: Refactored code
    Test-->>Dev: ✅ Pass
```

### Tidy First 예시

```mermaid
flowchart TD
    A[새 기능 요청] --> B{리팩토링 필요?}
    B -->|Yes| C[Tidy First]
    C --> D[Commit: refactor]
    D --> E[새 기능 구현]
    B -->|No| E
    E --> F[Commit: feat]
```

---

## 💡 Best Practices

### 1. 작은 단계로

**나쁜 방식**:
```
한 번에 전체 기능 구현
```

**좋은 방식**:
```
1. 첫 번째 테스트 → 구현 → 리팩토링
2. 두 번째 테스트 → 구현 → 리팩토링
3. ...
```

### 2. 테스트가 명세서

**테스트 = 문서**

```typescript
describe('User Registration', () => {
  it('accepts valid email addresses', () => {});
  it('rejects invalid email formats', () => {});
  it('requires password minimum 8 characters', () => {});
  it('sends confirmation email after registration', () => {});
});
```

### 3. 리팩토링 두려워하지 않기

**Green 상태에서는 자유롭게 리팩토링**

---

## 📚 다음 단계

### Rules 시스템 완성

- [Project Rules 가이드](./07-project-rules-guide.md)

### 실전 워크플로우

- [TDD Workflow](../05-practical-guide/19-tdd-workflow.md)
- [UI Workflow](../05-practical-guide/20-ui-workflow.md)

---

## 🔗 관련 문서

- [← Core Rules](./05-core-rules.md)
- [→ Project Rules 가이드](./07-project-rules-guide.md)
- [Kent Beck's Augmented Coding](https://tidyfirst.substack.com/p/augmented-coding-beyond-the-vibes)
- [README](../README.md) - Wiki 홈

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

