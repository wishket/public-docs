# Troubleshooting

> 문제 해결 및 디버깅 가이드

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Cursor AI Agent 시스템 사용 중 발생하는 문제 해결 방법입니다.

---

## 🚨 Agent 활성화 문제

### 다이어그램 1: Agent 활성화 문제 해결

```mermaid
flowchart TD
    Problem[Agent 활성화 실패] --> Check1{core.mdc<br/>존재?}
    
    Check1 -->|No| Fix1[core.mdc 생성]
    Check1 -->|Yes| Check2{Agent 규칙<br/>있음?}
    
    Check2 -->|No| Fix2[활성화 규칙 추가]
    Check2 -->|Yes| Check3{JSON<br/>올바름?}
    
    Check3 -->|No| Fix3[JSON 수정]
    Check3 -->|Yes| Fix4[Cursor 재시작]
    
    Fix1 --> Verify[검증]
    Fix2 --> Verify
    Fix3 --> Verify
    Fix4 --> Verify
    
    style Problem fill:#ffe1e1
    style Verify fill:#e1ffe1
```

### 문제 1: Frontend Developer 활성화 안 됨

**증상**:
```
PLAN Mode인데 Agent: Frontend Developer 없음
```

**원인**:
- `core.mdc`에 활성화 규칙 누락

**해결**:
```markdown
## PLAN Mode

**🔴 Agent Activation (STRICT):**
- When in PLAN mode, **Frontend Developer Agent** MUST be automatically activated
```

**검증**:
```
User: "기능 개발"
Expected: ## Agent: Frontend Developer
```

---

### 문제 2: Code Reviewer 활성화 안 됨

**증상**:
```
EVAL 입력했는데 Code Reviewer 없음
```

**원인**:
- `core.mdc`에 EVAL 규칙 누락

**해결**:
```markdown
## EVAL Mode

**🔴 Agent Activation (STRICT):**
- When user types `EVAL`, **Code Reviewer Agent** MUST be automatically activated
```

---

## 🔧 설정 문제

### 다이어그램 2: 일반적인 설정 문제

```mermaid
flowchart TD
    Start[문제 발생] --> Cat{문제 유형}
    
    Cat -->|파일 없음| File[파일 생성]
    Cat -->|경로 오류| Path[경로 수정]
    Cat -->|JSON 오류| JSON[JSON 검증]
    
    File --> Template[Template 사용]
    Path --> Relative[상대 경로 사용]
    JSON --> Lint[JSON Linter]
    
    Template --> Test[테스트]
    Relative --> Test
    Lint --> Test
    
    style Start fill:#fff4e1
    style Test fill:#e1ffe1
```

### 문제 3: context_files 로드 실패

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
    ".cursor/rules/core.mdc",             // ✅ 상대 경로
    ".cursor/rules/augmented-coding.mdc"
  ]
}
```

**검증**:
```bash
cat .cursor/agents/frontend-developer.json | jq '.context_files'
```

---

### 문제 4: JSON 파싱 에러

**증상**:
```
SyntaxError: Unexpected token in JSON
```

**원인**:
- 쉼표, 따옴표 오류

**해결**:
```bash
# JSON 검증
cat .cursor/agents/frontend-developer.json | jq '.'
```

**자동 수정**:
```bash
# Prettier로 자동 포맷
npx prettier --write .cursor/agents/*.json
```

---

## 🐛 Mode 문제

### 문제 5: EVAL 자동 실행됨

**증상**:
```
ACT 후 자동으로 EVAL 실행
```

**원인**:
- `core.mdc`에서 EVAL이 기본으로 설정됨

**해결**:
```markdown
## EVAL Mode

**중요**:
- EVAL mode is **not automatic** after ACT
- User must **explicitly request** EVAL by typing `EVAL`
```

---

### 문제 6: PLAN 없이 ACT 실행됨

**증상**:
```
PLAN 없이 ACT 바로 실행
```

**원인**:
- User가 PLAN 없이 ACT 입력

**해결**:
```
항상 PLAN 먼저 → 검토 → ACT
```

---

## 💻 TDD 문제

### 문제 7: 테스트가 통과하지 않음

**증상**:
```
yarn test:unit → FAIL
```

**해결 단계**:
1. **에러 메시지 확인**
   ```bash
   yarn test:unit --verbose
   ```

2. **테스트 파일 확인**
   - 올바른 경로
   - Import 문 확인

3. **구현 확인**
   - 함수 시그니처
   - 반환 타입

---

### 문제 8: Coverage 낮음

**증상**:
```
Test coverage: 60% (< 90% 목표)
```

**해결**:
1. **누락된 케이스 확인**
   ```bash
   yarn test:unit --coverage
   ```

2. **Edge cases 추가**
   - 에러 케이스
   - Boundary 값

---

## 🚀 성능 문제

### 문제 9: EVAL이 너무 느림

**증상**:
```
EVAL 실행 시 오래 걸림 (> 1분)
```

**원인**:
- 웹 검색 시간

**해결**:
- 간단한 기능은 EVAL 생략
- 복잡한 기능만 EVAL 사용

---

### 문제 10: todo_write 실행 실패

**증상**:
```
todo_write 도구 실행 안 됨
```

**해결**:
1. Cursor 재시작
2. 권한 확인
3. 수동 Todo 작성 (임시)

---

## 📊 디버깅 팁

### 1. 로그 확인

```bash
# Cursor 로그 확인 (macOS)
tail -f ~/Library/Application\ Support/Cursor/logs/main.log
```

### 2. Rules 검증

```bash
# core.mdc 필수 섹션 확인
grep -i "PLAN Mode" .cursor/rules/core.mdc
grep -i "ACT Mode" .cursor/rules/core.mdc
grep -i "EVAL Mode" .cursor/rules/core.mdc
```

### 3. Agent 검증

```bash
# JSON 유효성 검사
find .cursor/agents -name "*.json" -exec jq '.' {} \;
```

---

## 🔄 재설정

### 완전 재설정

```bash
# 1. 백업
mv .cursor .cursor.backup

# 2. 템플릿으로 재생성
cp -r cursor-ai-agent-wiki/templates/rules .cursor/rules
cp -r cursor-ai-agent-wiki/templates/agents .cursor/agents

# 3. 커스터마이징
# project.mdc, styles.mdc 편집

# 4. Cursor 재시작
```

---

## 📞 지원

### 커뮤니티

- GitHub Issues
- Discord
- Slack

### 문서

- [FAQ](./28-faq.md)
- [Best Practices](./26-best-practices.md)
- [Verification](../06-project-adoption/25-verification.md)

---

## 🔗 관련 문서

- [← FAQ](./28-faq.md)
- [→ References](../08-references/30-references.md)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

