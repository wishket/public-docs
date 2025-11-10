# FAQ

> 자주 묻는 질문과 답변

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 일반

### Q1: Cursor AI Agent 시스템이 무엇인가요?

**A**: Rules, Modes, Agents로 구성된 AI 페어 프로그래밍 시스템입니다. PLAN/ACT/EVAL 워크플로우로 체계적인 개발을 지원합니다.

---

### Q2: 기존 프로젝트에 적용 가능한가요?

**A**: 네. `.cursor` 디렉토리를 생성하고 Rules와 Agents를 설정하면 즉시 사용 가능합니다.

---

### Q3: 어떤 프로젝트에 적합한가요?

**A**: 모든 프로젝트에 적용 가능하지만, 특히 다음 경우 효과적입니다:
- 복잡한 비즈니스 로직
- 높은 품질 요구사항
- TDD 적용 프로젝트
- 팀 협업 프로젝트

---

## 🎯 Modes

### Q4: PLAN을 건너뛰고 바로 ACT 가능한가요?

**A**: 권장하지 않습니다. PLAN 없이 ACT하면 요구사항이 불명확해집니다. 간단한 경우도 PLAN 먼저 하는 것이 좋습니다.

---

### Q5: EVAL은 언제 사용하나요?

**A**: 선택적입니다. 다음 경우 사용:
- ✅ 복잡한 기능
- ✅ 품질 중요
- ✅ 학습 목적
- ⚪ 간단한 기능은 생략 가능

---

### Q6: ACT 후 자동으로 EVAL이 실행되나요?

**A**: 아니요. EVAL은 명시적으로 요청해야 합니다 (`EVAL` 입력).

---

## 🤖 Agents

### Q7: Agent를 직접 호출해야 하나요?

**A**: 아니요. Core Agents (Frontend Developer, Code Reviewer)는 자동으로 활성화됩니다. Utility Agents만 명시적 참조가 필요합니다.

---

###Q8: Specialist Agents는 어떻게 사용하나요?

**A**: 직접 호출하지 않습니다. Core Agents가 필요에 따라 자동으로 참조합니다.

---

### Q9: 커스텀 Agent를 만들 수 있나요?

**A**: 네. JSON 형식으로 작성하여 `.cursor/agents/`에 추가하면 됩니다. [가이드 참조](../04-agent-system/17-utility-agents.md)

---

## 📝 TDD

### Q10: 모든 코드를 TDD로 작성해야 하나요?

**A**: 아니요. 선택적입니다:
- **TDD (Test-First)**: Core logic (entities, utils, hooks)
- **Test-After**: UI components (features, widgets)

---

### Q11: UI도 TDD로 개발 가능한가요?

**A**: 가능하지만 권장하지 않습니다. UI는 Test-After가 더 효율적입니다.

---

### Q12: Refactor 단계를 생략해도 되나요?

**A**: 안 됩니다. Refactor는 TDD의 핵심입니다. 중복 제거, 구조 개선을 통해 코드 품질을 높입니다.

---

## 🔧 설정

### Q13: 필수 파일은 무엇인가요?

**A**: 
- `.cursor/rules/core.mdc` (필수)
- `.cursor/rules/augmented-coding.mdc` (필수)
- `.cursor/agents/frontend-developer.json` (필수)
- `.cursor/agents/code-reviewer.json` (필수)
- `.cursor/rules/project.mdc` (권장)

---

### Q14: project.mdc는 꼭 필요한가요?

**A**: 복잡한 프로젝트에서는 필수입니다. 도메인 모델, API, 외부 서비스를 명확히 정의하면 Agent가 더 정확하게 작동합니다.

---

### Q15: Agent의 context_files는 무엇인가요?

**A**: Agent가 참조할 Rules 파일입니다. 최소한 `core.mdc`와 `augmented-coding.mdc`는 포함해야 합니다.

---

## ⚡ 성능

### Q16: EVAL이 느린데 어떻게 하나요?

**A**: 웹 검색이 포함되어 시간이 걸립니다. 간단한 기능은 EVAL을 생략하세요.

---

### Q17: todo_write가 느린가요?

**A**: 아니요. 빠르게 실행됩니다. Todo 리스트 관리에 필수입니다.

---

## 🐛 문제 해결

### Q18: Agent가 활성화되지 않아요

**A**: 
1. Cursor 재시작
2. `.cursor/rules/core.mdc` 확인
3. Agent 활성화 규칙 확인

[Troubleshooting 참조](./29-troubleshooting.md)

---

### Q19: PLAN이 부정확해요

**A**:
1. `project.mdc`로 도메인 정의
2. 더 구체적인 요청
3. PLAN 수정 요청

---

### Q20: 테스트가 실패해요

**A**:
1. TDD Cycle 확인 (Red → Green → Refactor)
2. 테스트 먼저 작성했는지 확인
3. 에러 메시지 확인

---

## 📚 학습

### Q21: 어디서부터 시작하나요?

**A**:
1. [시스템 소개](../01-system-overview/01-introduction.md)
2. [기본 워크플로우](../05-practical-guide/18-basic-workflow.md)
3. [초기 셋업](../06-project-adoption/23-initial-setup.md)

---

### Q22: 예제가 있나요?

**A**: 네. 각 워크플로우 문서에 실전 예시가 포함되어 있습니다:
- [TDD 워크플로우](../05-practical-guide/19-tdd-workflow.md)
- [UI 워크플로우](../05-practical-guide/20-ui-workflow.md)
- [Code Review](../05-practical-guide/21-code-review-workflow.md)

---

## 🔗 관련 문서

- [← 안티패턴](./27-anti-patterns.md)
- [→ Troubleshooting](./29-troubleshooting.md)
- [Best Practices](./26-best-practices.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

