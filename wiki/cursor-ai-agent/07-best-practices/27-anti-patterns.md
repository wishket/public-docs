# 안티패턴

> 피해야 할 패턴과 흔한 실수

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent 시스템 사용 시 피해야 할 패턴과 올바른 대안을 제시합니다.

---

## 🚫 Mode 안티패턴

### 다이어그램 1: 잘못된 Mode 사용

```mermaid
flowchart TD
    Wrong1[❌ PLAN 건너뛰기] --> Issue1[요구사항 불명확]
    Wrong2[❌ EVAL 자동 기대] --> Issue2[개선 기회 놓침]
    Wrong3[❌ ACT 반복 없이] --> Issue3[품질 저하]
    
    style Wrong1 fill:#ffe1e1
    style Wrong2 fill:#ffe1e1
    style Wrong3 fill:#ffe1e1
```

### 다이어그램 2: 올바른 Mode 사용

```mermaid
flowchart TD
    Right1[✅ PLAN 먼저] --> Good1[명확한 계획]
    Right2[✅ EVAL 선택적] --> Good2[품질 개선]
    Right3[✅ 반복 개선] --> Good3[고품질 코드]
    
    style Right1 fill:#e1ffe1
    style Right2 fill:#e1ffe1
    style Right3 fill:#e1ffe1
```

---

## ❌ Mode 잘못된 패턴

### 1. PLAN 건너뛰기

**잘못**:
```
User: "ACT"  (PLAN 없이)
```

**올바름**:
```
User: "기능 요청"
System: PLAN 출력
User: "ACT"
```

### 2. EVAL 자동 실행 기대

**잘못**:
```
ACT 완료 → EVAL 자동 실행 기대
```

**올바름**:
```
ACT 완료 → PLAN 복귀 → User: "EVAL" (명시적)
```

### 3. PLAN 미확인

**잘못**:
```
PLAN 출력 → 읽지 않고 바로 ACT
```

**올바름**:
```
PLAN 출력 → 검토 → 필요시 수정 요청 → ACT
```

---

## ❌ Todo 안티패턴

### 1. todo_write 미사용

**잘못**:
```markdown
## Todo
- 구현할 것들...
```

**올바름**:
```markdown
## Todo List
[todo_write 도구로 생성된 리스트]
```

### 2. 모호한 Todo

**잘못**:
```
- [ ] 테스트 작성
- [ ] 구현
```

**올바름**:
```
- [ ] newsletter API 테스트 작성 (Red)
- [ ] newsletter API 구현 (Green)
- [ ] 이메일 검증 로직 리팩토링
```

---

## ❌ Agent 안티패턴

### 1. Agent 직접 호출

**잘못**:
```
@.cursor/agents/frontend-developer.json으로 구현해
```

**올바름**:
```
"기능 요청" → Frontend Developer 자동 활성화
```

### 2. Specialist 직접 참조

**잘못**:
```
@.cursor/agents/architecture-specialist.json으로 평가해
```

**올바름**:
```
"EVAL" → Code Reviewer가 Architecture Specialist 참조
```

### 3. context_files 미설정

**잘못**:
```json
{
  "context_files": []
}
```

**올바름**:
```json
{
  "context_files": [
    ".cursor/rules/core.mdc",
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

---

## ❌ TDD 안티패턴

### 1. 구현 먼저

**잘못**:
```
구현 → 테스트
```

**올바름**:
```
테스트 (Red) → 구현 (Green) → 리팩토링
```

### 2. Refactor 생략

**잘못**:
```
Red → Green → 다음 기능
```

**올바름**:
```
Red → Green → Refactor → 다음 기능
```

### 3. 복잡한 첫 구현

**잘못**:
```typescript
// Green 단계에서 과도한 최적화
export const api = async (data) => {
  // 복잡한 로직, 에러 처리, 캐싱...
};
```

**올바름**:
```typescript
// Green: 최소 구현
export const api = async (data) => {
  return await fetch('/api', { body: data });
};

// Refactor: 그 다음 개선
```

---

## ❌ 품질 안티패턴

### 1. TypeScript any

**잘못**:
```typescript
const data: any = await api();
```

**올바름**:
```typescript
const data: ApiResponse = await api();
```

### 2. 테스트 생략

**잘못**:
```
구현만 하고 테스트 없음
```

**올바름**:
```
TDD (core) 또는 Test-After (UI)
```

### 3. 품질 검증 생략

**잘못**:
```
구현 → 바로 완료
```

**올바름**:
```
구현 → TypeScript → Tests → ESLint → 완료
```

---

## ❌ EVAL 안티패턴

### 1. 증거 없는 주장

**잘못**:
```markdown
- 성능이 안 좋을 수 있습니다
```

**올바름**:
```markdown
- Bundle size 2.3MB (> 2MB)
  - 증거: [Web.dev](https://...)
```

### 2. Risk Level 미분류

**잘못**:
```markdown
## 개선 사항
- 문제 1
- 문제 2
```

**올바름**:
```markdown
**🔴 Critical:**
- 문제 1

**High:**
- 문제 2
```

---

## ❌ 프로젝트 안티패턴

### 1. project.mdc 미작성

**잘못**:
```
복잡한 프로젝트인데 project.mdc 없음
```

**올바름**:
```
project.mdc로 도메인 명확히 정의
```

### 2. 프로젝트 정보 누락

**잘못**:
```markdown
## Domain Models
- 엔티티들...
```

**올바름**:
```markdown
## Domain Models
### Product
- 목적: 상품 관리
- API: GET /api/products
```

---

## 📚 다음 단계

- [FAQ →](./28-faq.md)
- [Troubleshooting](./29-troubleshooting.md)

---

## 🔗 관련 문서

- [← Best Practices](./26-best-practices.md)
- [→ FAQ](./28-faq.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

