# Utility Agents

> DevOps Engineer와 커스텀 Agent 작성 가이드

**작성일**: 2025-11-10  
**Version**: 1.0.0

---

## 📖 개요

Utility Agents는 **특정 도메인**에 특화된 Agent로, 프로젝트별로 필요에 따라 추가할 수 있습니다.

### Utility Agents의 특징

- **명시적 참조**: `@.cursor/agents/{agent}.json`
- **도메인 특화**: 인프라, 배포, 모니터링 등
- **프로젝트별 커스터마이징** 가능

---

## 🛠️ DevOps Engineer

### 역할과 책임

**전문성**:
- Docker optimization
- Datadog monitoring (RUM, APM, Logs)
- Next.js deployment
- Build performance

**주요 책임**:
- Docker 이미지 최적화
- Datadog 설정 및 트러블슈팅
- 프로덕션 디버깅
- 컨테이너 배포 문제 해결

### 사용 시나리오

**✅ 사용해야 할 때**:
- Docker 이미지 최적화 필요
- Datadog APM/RUM/Logs 설정
- Next.js 빌드 성능 문제
- 메모리 및 리소스 최적화
- 프로덕션 에러 추적

**❌ 사용하지 말아야 할 때**:
- React 컴포넌트 구현 → Frontend Developer
- UI/UX 개선 → Frontend Developer
- 코드 리뷰 → Code Reviewer
- 테스트 작성 → Frontend Developer

### 예시

**명시적 참조**:
```
User: "@.cursor/agents/devops-engineer.json Docker 이미지 최적화해줘"
```

---

## 🎨 커스텀 Agent 작성 가이드

### 언제 커스텀 Agent를 만드나?

**필요한 경우**:
1. 프로젝트 특화 도메인 (예: 결제, 알림)
2. 특정 기술 스택 (예: GraphQL, WebSocket)
3. 반복적인 작업 패턴
4. 팀 규칙 자동화

**불필요한 경우**:
- Core/Specialist로 충분한 경우
- 일회성 작업

---

## 📋 커스텀 Agent 작성 단계

### 다이어그램 1: Agent 작성 프로세스

```mermaid
flowchart TD
    Start([필요성 확인]) --> Define[역할 정의]
    Define --> JSON[JSON 작성]
    
    JSON --> Name[name]
    JSON --> Exp[expertise]
    JSON --> Role[role]
    JSON --> Resp[responsibilities]
    JSON --> Decision[decision_framework]
    
    Name --> Context[context_files 연결]
    Exp --> Context
    Role --> Context
    Resp --> Context
    Decision --> Context
    
    Context --> Test[테스트]
    Test --> Deploy[배포]
    
    style JSON fill:#fff4e1
    style Test fill:#e1ffe1
```

---

## 💡 커스텀 Agent 템플릿

### 기본 구조

```json
{
  "name": "Custom Agent 이름",
  "expertise": [
    "전문 분야 1",
    "전문 분야 2",
    "전문 분야 3"
  ],
  "role": "Agent의 역할 (한 문장)",
  "responsibilities": {
    "primary": [
      "주요 책임 1",
      "주요 책임 2"
    ],
    "secondary": [
      "부차적 책임 1"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "원칙 1",
      "원칙 2",
      "원칙 3"
    ]
  },
  "communication": {
    "language": "Korean"
  },
  "context_files": [
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

---

## 🔍 실전 예시

### 예시 1: Payment Specialist

**시나리오**: 결제 시스템 전문 Agent

```json
{
  "name": "Payment Specialist",
  "expertise": [
    "PG 연동 (토스페이, 카카오페이)",
    "결제 보안 (PCI DSS)",
    "결제 에러 처리",
    "정산 로직"
  ],
  "role": "결제 시스템 개발 및 보안 검증",
  "responsibilities": {
    "primary": [
      "결제 API 연동 설계 및 구현",
      "결제 보안 검증 (PCI DSS 준수)",
      "결제 에러 핸들링 전략 수립",
      "정산 로직 검증"
    ],
    "secondary": [
      "결제 테스트 시나리오 작성",
      "PG사별 연동 가이드 작성"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "PCI DSS 보안 기준 준수",
      "멱등성(Idempotency) 보장",
      "에러 복구 전략 필수",
      "결제 데이터 암호화",
      "결제 로그 상세 기록"
    ]
  },
  "communication": {
    "language": "Korean"
  },
  "context_files": [
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

**사용 예시**:
```
User: "@.cursor/agents/payment-specialist.json 토스페이 결제 연동해줘"
```

### 예시 2: Notification Specialist

**시나리오**: 알림 시스템 전문 Agent

```json
{
  "name": "Notification Specialist",
  "expertise": [
    "Push 알림 (FCM, APNs)",
    "이메일 발송 (SendGrid, SES)",
    "SMS 발송",
    "인앱 알림"
  ],
  "role": "멀티채널 알림 시스템 설계 및 구현",
  "responsibilities": {
    "primary": [
      "알림 채널별 연동 (Push, Email, SMS)",
      "알림 템플릿 관리",
      "알림 발송 실패 재시도 로직",
      "알림 설정 관리"
    ],
    "secondary": [
      "알림 통계 및 분석",
      "알림 성능 최적화"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "사용자 알림 설정 존중",
      "Rate limiting 적용",
      "실패 재시도 전략",
      "알림 중복 방지",
      "개인정보 보호"
    ]
  },
  "communication": {
    "language": "Korean"
  },
  "context_files": [
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

### 예시 3: GraphQL Specialist

**시나리오**: GraphQL API 전문 Agent

```json
{
  "name": "GraphQL Specialist",
  "expertise": [
    "GraphQL Schema 설계",
    "Apollo Client/Server",
    "Query 최적화 (N+1 문제)",
    "Subscription 실시간 통신"
  ],
  "role": "GraphQL API 설계 및 최적화",
  "responsibilities": {
    "primary": [
      "GraphQL Schema 설계 및 타입 정의",
      "Resolver 구현 및 최적화",
      "N+1 문제 해결 (DataLoader)",
      "Query/Mutation 설계"
    ],
    "secondary": [
      "Apollo Client 캐시 전략",
      "Subscription 구현"
    ]
  },
  "decision_framework": {
    "key_principles": [
      "Schema-first design",
      "DataLoader로 N+1 해결",
      "Pagination 표준 (Relay Cursor)",
      "Error handling 일관성",
      "Schema 버전 관리"
    ]
  },
  "communication": {
    "language": "Korean"
  },
  "context_files": [
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

---

## ✅ Agent 작성 체크리스트

### 필수 항목

- [ ] **name**: 명확하고 역할을 나타내는 이름
- [ ] **expertise**: 구체적이고 측정 가능한 전문 분야 (3-5개)
- [ ] **role**: 한 문장으로 역할 정의
- [ ] **responsibilities.primary**: 주요 책임 (2-4개)
- [ ] **decision_framework.key_principles**: 의사결정 원칙 (3-5개)
- [ ] **context_files**: 참조할 Rules 파일

### 권장 항목

- [ ] **responsibilities.secondary**: 부차적 책임
- [ ] **communication.language**: 언어 설정
- [ ] **modes**: Specialist인 경우 (planning/implementation/evaluation)

### 품질 기준

- [ ] 역할이 명확하고 중복되지 않음
- [ ] 전문성이 구체적이고 실행 가능함
- [ ] 의사결정 원칙이 actionable함
- [ ] context_files가 적절히 설정됨

---

## 🚫 안티패턴

### 1. 모호한 역할

**❌ 잘못**:
```json
{
  "name": "Helper Agent",
  "role": "도움을 주는 Agent"
}
```

**✅ 올바름**:
```json
{
  "name": "Payment Specialist",
  "role": "결제 시스템 개발 및 보안 검증"
}
```

### 2. 일반적인 전문성

**❌ 잘못**:
```json
{
  "expertise": ["Backend", "API"]
}
```

**✅ 올바름**:
```json
{
  "expertise": [
    "PG 연동 (토스페이, 카카오페이)",
    "결제 보안 (PCI DSS)"
  ]
}
```

### 3. context_files 미설정

**❌ 잘못**:
```json
{
  "context_files": []
}
```

**✅ 올바름**:
```json
{
  "context_files": [
    ".cursor/rules/augmented-coding.mdc",
    ".cursor/rules/project.mdc"
  ]
}
```

---

## 📚 다음 단계

- [기본 워크플로우 →](../05-practical-guide/18-basic-workflow.md)
- [프로젝트 커스터마이징](../06-project-adoption/24-project-customization.md)

---

## 🔗 관련 문서

- [← Quality Specialists](./16-specialist-agents-quality.md)
- [→ 기본 워크플로우](../05-practical-guide/18-basic-workflow.md)
- [Agent 파일 구조](./13-agent-file-structure.md)
- [Templates](../templates/)
- [README](../README.md)

---

**작성일**: 2025-11-10  
**최종 수정**: 2025-11-10  
**버전**: 1.0.0

