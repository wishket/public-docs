# 시스템 소개 (Introduction)

> Cursor AI Agent System은 고품질 AI 생성 코드를 위한 체계적인 개발 환경입니다.

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent System은 AI Assistant와 협업하여 **고품질 코드**를 작성하기 위한 표준화된 프레임워크입니다.

### 핵심 질문에 대한 답

**Q: 이 시스템이 무엇인가요?**
- AI와 협업하여 코드를 작성하는 체계적인 방법론
- Rules, Modes, Agents라는 3가지 핵심 요소로 구성
- Kent Beck의 Augmented Coding 철학 기반

**Q: 왜 필요한가요?**
- AI가 생성한 코드의 품질을 보장
- 일관된 개발 프로세스 확립
- 테스트 커버리지와 코드 품질 기준 유지

**Q: 누가 사용하나요?**
- AI Assistant와 함께 개발하는 모든 개발자
- 코드 품질을 중요시하는 팀
- TDD를 실천하고자 하는 프로젝트

---

## 🎯 시스템이 해결하는 문제

### ❌ Before: Vibe Coding

#### 다이어그램 1: Vibe Coding 문제점

```mermaid
flowchart TD
    A[AI에게 요청] --> B[코드 생성]
    B --> C{동작하나?}
    C -->|No| D[에러 피드백]
    D --> A
    C -->|Yes| E[배포]
    E --> F[낮은 품질]
    F --> G[기술 부채 증가]
```

**문제점**:
1. **품질 무시**: 동작만 하면 OK
2. **테스트 부재**: 테스트 없이 배포
3. **일관성 부족**: 매번 다른 스타일
4. **유지보수 어려움**: 복잡도 증가
5. **기술 부채**: 지속적으로 누적

**실제 사례**:
```typescript
// Vibe Coding의 전형적인 결과
function getData(id: any) {  // any 타입 사용
  try {
    const data = fetch(`/api/${id}`)  // 에러 처리 부족
    return data
  } catch (e) {
    console.log(e)  // 의미없는 로그
  }
}
```

### ✅ After: Augmented Coding with System

#### 다이어그램 2: Augmented Coding 솔루션

```mermaid
flowchart TD
    A[PLAN Mode] --> B[명확한 계획]
    B --> C[ACT Mode]
    C --> D[TDD 사이클]
    D --> E[품질 검증]
    E --> F{기준 충족?}
    F -->|No| G[EVAL Mode]
    G --> H[개선안 도출]
    H --> C
    F -->|Yes| I[배포]
    I --> J[높은 품질]
    J --> K[유지보수 용이]
```

**해결책**:
1. **명확한 기준**: 90%+ 테스트 커버리지, 타입 안전성
2. **체계적 프로세스**: PLAN → ACT → EVAL
3. **일관된 품질**: Rules와 Agent로 표준화
4. **지속 가능**: 기술 부채 최소화
5. **효율성**: AI의 장점 + 사람의 판단

**개선된 코드**:
```typescript
// Augmented Coding의 결과
interface User {
  id: string;
  name: string;
}

async function fetchUser(id: string): Promise<User> {
  try {
    const response = await fetch(`/api/users/${id}`);
    
    if (!response.ok) {
      throw new Error(`Failed to fetch user: ${response.status}`);
    }
    
    return await response.json();
  } catch (error) {
    logger.error('Failed to fetch user', { id, error });
    throw error;
  }
}

// 테스트도 함께
describe('fetchUser', () => {
  it('successfully fetches user with valid id', async () => {
    // Test implementation
  });
  
  it('throws error when API fails', async () => {
    // Test implementation
  });
});
```

---

## 🏗️ 시스템 구성 요소

### 3가지 핵심 요소

#### 다이어그램 3: 시스템 구성

```mermaid
graph TD
    S[Cursor AI Agent System] --> R[Rules]
    S --> M[Modes]
    S --> A[Agents]
    
    R --> R1[개발 원칙]
    R --> R2[코드 품질 기준]
    
    M --> M1[PLAN]
    M --> M2[ACT]
    M --> M3[EVAL]
    
    A --> A1[Core Agents]
    A --> A2[Specialist Agents]
```

### 1. Rules: 개발 원칙

**역할**: AI Assistant에게 "어떻게" 개발할지 지시

**구성**:
- **Core Rules**: PLAN/ACT/EVAL Modes, Agent 활성화 규칙
- **Augmented Coding**: TDD, Tidy First, 코드 품질 기준
- **Project Rules**: 프로젝트 특화 규칙 (기술 스택, 구조 등)

**예시**:
```markdown
# core.mdc
- PLAN Mode에서 Frontend Developer Agent 자동 활성화
- ACT Mode에서 TDD Cycle 준수
- EVAL Mode에서 Code Reviewer Agent 자동 활성화
```

### 2. Modes: 작업 단계 구분

**역할**: 작업 흐름을 명확한 단계로 구분

**구성**:
- **PLAN**: 계획 수립, Todo 작성
- **ACT**: 구현 실행, TDD 사이클
- **EVAL**: 품질 평가, 개선안 제시 (선택적)

**흐름**:
```
PLAN → ACT → PLAN (기본)
PLAN → ACT → EVAL → ACT → PLAN (개선 반복)
```

### 3. Agents: 전문화된 역할

**역할**: 각 영역의 전문 지식 제공

**구성**:
- **Core Agents**: Frontend Developer, Code Reviewer (자동 활성화)
- **Specialist Agents**: Architecture, Performance, Security 등 (참조)
- **Utility Agents**: DevOps, Custom Agents (필요시)

---

## 💡 주요 이점

### 1. 코드 품질 보장

**Before**:
- 테스트 없음 또는 부족
- 타입 안전성 무시 (`any` 남용)
- 일관성 없는 코드 스타일

**After**:
- ✅ 90%+ 테스트 커버리지
- ✅ TypeScript strict mode
- ✅ 일관된 아키텍처 패턴

### 2. 효율적인 AI 협업

**Before**:
- AI에게 무작정 의존
- 에러를 반복해서 피드백
- 결과물 검증 어려움

**After**:
- ✅ 명확한 역할 분담 (PLAN/ACT/EVAL)
- ✅ 체계적인 피드백 루프
- ✅ 자동 품질 검증

### 3. 지속 가능한 개발

**Before**:
- 기술 부채 누적
- 유지보수 비용 증가
- 리팩토링 어려움

**After**:
- ✅ Clean Code 원칙 준수
- ✅ Tidy First Approach
- ✅ 지속적인 품질 개선

### 4. 학습 및 성장

**Before**:
- AI가 만든 코드를 이해 못함
- Best Practice 학습 부족
- 일관성 없는 성장

**After**:
- ✅ EVAL Mode로 코드 리뷰
- ✅ 웹 검색 기반 증거 학습
- ✅ 체계적인 Best Practice 습득

---

## 🎯 적용 대상

### ✅ 이 시스템이 적합한 경우

1. **AI와 협업하는 개발 프로젝트**
   - Cursor, GitHub Copilot 등 AI Assistant 사용
   - 코드 생성 자동화 활용

2. **코드 품질을 중요시하는 팀**
   - TDD 실천
   - 테스트 커버리지 목표 설정
   - 코드 리뷰 문화

3. **체계적인 프로세스를 원하는 프로젝트**
   - 일관된 개발 방법론
   - 명확한 품질 기준
   - 문서화 중요시

4. **장기 유지보수가 필요한 서비스**
   - 기술 부채 최소화
   - Clean Code 원칙
   - 확장 가능한 구조

### ❌ 이 시스템이 불필요한 경우

1. **일회성 프로토타입**
   - 빠른 검증만 필요
   - 품질보다 속도 우선

2. **단순한 스크립트**
   - 복잡도가 낮음
   - 유지보수 불필요

3. **AI를 사용하지 않는 프로젝트**
   - 순수 수동 개발
   - AI Assistant 미사용

---

## 📚 다음 단계

### 1단계: 핵심 개념 이해

**필수 읽기**:
- [핵심 개념 (Core Concepts)](./02-core-concepts.md)
- [시스템 아키텍처 (Architecture)](./03-architecture.md)

**예상 시간**: 30분

### 2단계: Rules 학습

**필수 읽기**:
- [Core Rules](../02-rules-system/05-core-rules.md)
- [Augmented Coding](../02-rules-system/06-augmented-coding.md)

**예상 시간**: 1시간

### 3단계: 실전 적용

**필수 읽기**:
- [초기 셋업](../06-project-adoption/23-initial-setup.md)
- [기본 워크플로우](../05-practical-guide/18-basic-workflow.md)

**예상 시간**: 1-2시간

---

## 🔗 관련 문서

- [README](../README.md) - Wiki 홈
- [핵심 개념](./02-core-concepts.md) - Rules, Modes, Agents 상세
- [시스템 아키텍처](./03-architecture.md) - 전체 구조
- [FAQ](../07-best-practices/28-faq.md) - 자주 묻는 질문

---

## 💭 마무리

Cursor AI Agent System은 **"AI와 함께 고품질 코드를 작성하는 방법"**을 제시합니다.

핵심은 단순합니다:
1. **Rules**: 명확한 기준 설정
2. **Modes**: 체계적인 프로세스
3. **Agents**: 전문화된 지원

이 세 가지 요소가 결합되어, **Vibe Coding에서 Augmented Coding으로** 전환할 수 있습니다.

**다음**: [핵심 개념](./02-core-concepts.md)에서 Rules, Modes, Agents를 상세히 알아보세요.

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

