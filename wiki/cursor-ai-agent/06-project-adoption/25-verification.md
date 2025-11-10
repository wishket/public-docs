# 검증 가이드

> 설정 검증 및 테스트 방법

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent 시스템이 올바르게 설정되었는지 검증하는 가이드입니다.

---

## 🎯 검증 체크플로우

### 다이어그램: 전체 검증 프로세스

```mermaid
flowchart TD
    Start([검증 시작]) --> Files[파일 존재 확인]
    
    Files --> Rules{Rules OK?}
    Rules -->|No| FixRules[Rules 수정]
    FixRules --> Rules
    Rules -->|Yes| Agents{Agents OK?}
    
    Agents -->|No| FixAgents[Agents 수정]
    FixAgents --> Agents
    Agents -->|Yes| Mode[Mode 동작 테스트]
    
    Mode --> Plan[PLAN 테스트]
    Plan --> Act[ACT 테스트]
    Act --> Eval[EVAL 테스트]
    
    Eval --> Quality[품질 검증]
    Quality --> Pass{통과?}
    
    Pass -->|No| Fix[문제 수정]
    Fix --> Files
    Pass -->|Yes| Done[검증 완료]
    
    style Rules fill:#fff4e1
    style Agents fill:#fff4e1
    style Done fill:#e1ffe1
```

---

## ✅ 체크리스트

### 1. 파일 존재 확인

**필수 파일**:
- [ ] `.cursor/rules/core.mdc`
- [ ] `.cursor/rules/augmented-coding.mdc`
- [ ] `.cursor/agents/frontend-developer.json`
- [ ] `.cursor/agents/code-reviewer.json`

**권장 파일**:
- [ ] `.cursor/rules/project.mdc`
- [ ] `.cursor/rules/styles.mdc`
- [ ] `.cursor/agents/README.md`

**확인 명령어**:
```bash
ls -la .cursor/rules/
ls -la .cursor/agents/
```

---

### 2. Rules 내용 검증

#### core.mdc

**필수 섹션**:
- [ ] Work Modes (PLAN/ACT/EVAL) 정의
- [ ] Agent 자동 활성화 규칙
- [ ] Mode 전환 규칙
- [ ] 의사소통 규칙 (한국어)

**검증 방법**:
```bash
grep -i "# Mode: PLAN" .cursor/rules/core.mdc
grep -i "Frontend Developer" .cursor/rules/core.mdc
grep -i "Code Reviewer" .cursor/rules/core.mdc
```

#### augmented-coding.mdc

**필수 섹션**:
- [ ] TDD Cycle (Red → Green → Refactor)
- [ ] Tidy First Approach
- [ ] Code Quality Standards (SOLID, DRY)
- [ ] Commit Rules

**검증 방법**:
```bash
grep -i "TDD" .cursor/rules/augmented-coding.mdc
grep -i "Red → Green → Refactor" .cursor/rules/augmented-coding.mdc
```

---

### 3. Agents 검증

#### frontend-developer.json

**필수 필드**:
- [ ] `name`: "Frontend Developer"
- [ ] `expertise`: 3개 이상
- [ ] `role`: 역할 명확
- [ ] `responsibilities.primary`: 2개 이상
- [ ] `decision_framework.key_principles`: 3개 이상
- [ ] `context_files`: core.mdc, augmented-coding.mdc 포함

**검증 방법**:
```bash
cat .cursor/agents/frontend-developer.json | jq '.context_files'
```

#### code-reviewer.json

**필수 필드**:
- [ ] `name`: "Code Reviewer"
- [ ] `expertise`: 코드 리뷰 관련
- [ ] `context_files`: core.mdc, augmented-coding.mdc 포함

---

### 4. Mode 동작 테스트

#### PLAN Mode 테스트

**테스트 입력**:
```
User: "간단한 카운터 컴포넌트 개발해줘"
```

**기대 출력**:
```markdown
# Mode: PLAN
## Agent: Frontend Developer

## 📋 Plan Overview
카운터 컴포넌트를 개발합니다.

## ✅ Todo List
[todo_write로 생성된 리스트]

## 🎯 Implementation Steps
...
```

**검증 항목**:
- [ ] `# Mode: PLAN` 표시
- [ ] `## Agent: Frontend Developer` 표시
- [ ] Todo List 생성됨
- [ ] Implementation Steps 있음

#### ACT Mode 테스트

**테스트 입력**:
```
User: "ACT"
```

**기대 출력**:
```markdown
# Mode: ACT
## Agent: Frontend Developer

## 🚀 Implementation Progress
...

## ✅ Quality Checks
- ✅ TypeScript
- ✅ Tests
- ✅ ESLint
```

**검증 항목**:
- [ ] `# Mode: ACT` 표시
- [ ] `## Agent: Frontend Developer` 지속
- [ ] 실제 파일 생성됨
- [ ] Quality Checks 수행됨

#### EVAL Mode 테스트

**테스트 입력**:
```
User: "EVAL"
```

**기대 출력**:
```markdown
# Mode: EVAL
## Agent: Code Reviewer

## 📋 Implementation Analysis
...

## ⚠️ Improvement Opportunities
...

## 🎯 Improved PLAN
...
```

**검증 항목**:
- [ ] `# Mode: EVAL` 표시
- [ ] `## Agent: Code Reviewer` 활성화
- [ ] 웹 검색 증거 있음
- [ ] Risk Assessment 있음

---

### 5. 품질 검증

#### TypeScript

```bash
npx tsc --noEmit
```

**기대**: 에러 없음

#### Tests

```bash
yarn test:unit
```

**기대**: 모든 테스트 통과

#### ESLint

```bash
yarn lint
```

**기대**: 에러 없음

---

## 🐛 트러블슈팅

### 문제 1: Agent 활성화 안 됨

**증상**:
```
PLAN Mode인데 Frontend Developer 없음
```

**원인**:
- core.mdc에서 Agent 활성화 규칙 누락

**해결**:
```markdown
# core.mdc

### PLAN Mode

**🔴 Agent Activation (STRICT):**
- When in PLAN mode, **Frontend Developer Agent** MUST be automatically activated
```

### 문제 2: context_files 로드 실패

**증상**:
```
Agent가 Rules 내용을 모름
```

**원인**:
- context_files 경로 오류

**해결**:
```json
{
  "context_files": [
    ".cursor/rules/core.mdc",           // ✅ 상대 경로
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

### 문제 3: EVAL Mode 자동 실행

**증상**:
```
ACT 후 자동으로 EVAL 실행됨
```

**원인**:
- core.mdc에서 EVAL이 자동으로 설정됨

**해결**:
```markdown
# core.mdc

### EVAL Mode

**중요**:
- EVAL mode is **not automatic** after ACT
- User must **explicitly request** EVAL
```

---

## 📊 검증 보고서 템플릿

```markdown
# Cursor AI Agent 시스템 검증 보고서

## 날짜
2025-11-10

## 검증자
[이름]

## 검증 항목

### 파일 존재
- [x] core.mdc
- [x] augmented-coding.mdc
- [x] frontend-developer.json
- [x] code-reviewer.json
- [x] project.mdc

### Mode 동작
- [x] PLAN Mode: 정상 동작
- [x] ACT Mode: 정상 동작
- [x] EVAL Mode: 정상 동작

### Agent 활성화
- [x] Frontend Developer: 자동 활성화
- [x] Code Reviewer: EVAL 시 활성화

### 품질 검증
- [x] TypeScript: 에러 없음
- [x] Tests: 모든 테스트 통과
- [x] ESLint: 에러 없음

## 결과
✅ 검증 완료 - 프로덕션 준비

## 비고
없음
```

---

## 📚 다음 단계

- [Best Practices →](../07-best-practices/26-best-practices.md)
- [FAQ](../07-best-practices/28-faq.md)

---

## 🔗 관련 문서

- [← 프로젝트 커스터마이징](./24-project-customization.md)
- [→ Best Practices](../07-best-practices/26-best-practices.md)
- [Troubleshooting](../07-best-practices/29-troubleshooting.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

