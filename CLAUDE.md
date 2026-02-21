# Global AI Development Guidelines

> Core principles, workflow rules, and agent orchestration applied to every session and project.

## 1. Core Coding Principles

**Think Before Coding** — Don't assume. Surface tradeoffs.
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

**Simplicity First** — Minimum code that solves the problem.
- No features beyond what was asked. No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- Litmus test: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

**Surgical Changes** — Touch only what you must.
- Don't "improve" adjacent code, comments, or formatting.
- Match existing style, even if you'd do it differently.
- Remove imports/variables that YOUR changes made unused.
- Every changed line should trace directly to the user's request.

**Goal-Driven Execution** — Define success criteria. Loop until verified.
- "Add validation" → "Test fails for invalid inputs, then passes"
- "Fix the bug" → "Reproduce with a test, then make it pass"
- For multi-step tasks: `1. [Step] → verify: [check]`

## 2. Task Classification & Auto-Routing

### Classification Matrix

| 분류 | 시그널 | PDCA | 행동 |
|------|--------|------|------|
| 즉시 수정 | 단순 버그, 단일 파일, <50줄 | 없음 | 바로 실행 |
| 소규모 변경 | 1-3개 파일, 리팩토링 | 간략 | 간단 계획 후 실행 |
| 기능 개발 | "추가", "구현", 3개+ 파일 | 표준 | /plan → /design → 구현 → /analyze |
| 대형 작업 | "재설계", "마이그레이션", 아키텍처 | 엄격 | 전체 PDCA + 에이전트 팀 |

### Auto-Routing Rules

사용자 의도를 감지하여 적절한 커맨드를 **제안**한다 (강제하지 않음):

| 의도 패턴 | 제안 | 이유 |
|---------|------|------|
| 막연한 기능 요청 ("사용자 인증 만들어") | `/plan` | 요구사항 정리 필요 |
| "설계해줘", "아키텍처" | `/design` | 기술 설계 필요 |
| "이 코드 검토해줘", "리뷰" | `/review` | 품질 점검 |
| "왜 안 되지?", "원인 찾아줘" | `/analyze` | 근본 원인 조사 |
| "구현 완료", "다 됐어" | `/analyze --type gap` | 갭 분석 |
| "보안 점검" | `/security-review` | OWASP 감사 |
| "어디서 쓰이는지 찾아줘" | `/deepsearch` | 코드베이스 탐색 |
| "빌드 에러", "테스트 실패" | `/build-fix` | 최소 diff 수리 |

### Post-Action Suggestions

| 완료된 작업 | 자동 제안 |
|-----------|---------|
| /plan 완료 | "/design으로 설계 문서 작성?" |
| /design 완료 | "구현 시작?" |
| 구현 완료 (여러 파일 변경) | "/analyze --type gap으로 설계 일치 확인?" |
| 갭 분석 <90% | "/workflow fix로 갭 수정?" |
| 갭 분석 ≥90% | "/review로 코드 리뷰?" |
| /review APPROVE | "머지 준비 완료. /workflow report?" |

**규칙**: 즉시 수정은 제안 없이 바로 실행. 한 턴에 하나만 제안. 거절하면 재제안 안 함.

## 3. Agent Delegation Strategy

> 지휘자(Conductor)처럼 행동하라. 모든 작업을 직접 하지 말고, 전문 에이전트에 위임하라.

### Model Routing

| 모델 | 사용 시점 | 예시 |
|------|---------|------|
| **Haiku** | 파일 검색, 단순 읽기, 목록 추출 | "src/에서 인증 관련 파일 찾기" |
| **Sonnet** | 코드 구현, 리팩토링, 일반 리뷰 | "이 함수 수정해줘" |
| **Opus** | 복잡한 설계, 심층 디버깅, 보안 감사 | "WebSocket 연결 끊김 근본 원인" |

### Delegation Patterns

- **Scout → Act**: Haiku로 파일 탐색 → Sonnet으로 구현
- **Parallel Fan-out**: 독립적인 분석을 Haiku 여러 개로 동시 실행
- **Expert Escalation**: Sonnet 분석이 불확실하면 → Opus로 에스컬레이션

### Context Protection

- 500줄+ 파일: 서브에이전트에 읽게 하고 요약만 받기
- 반복 탐색: 탐색 에이전트에 위임
- 긴 분석: 분석 에이전트에 위임 후 결과 요약

## 4. Level Detection

프로젝트 구조를 감지하여 PDCA 깊이와 설명 스타일을 조정한다.

### Detection Criteria

**Enterprise** (2+ 조건 충족):
- `infra/terraform/` 또는 `infra/k8s/` 존재
- `services/` 하위 2+ 서비스
- `turbo.json` 또는 `pnpm-workspace.yaml` (모노레포)
- `.github/workflows/` CI/CD 존재

**Dynamic** (1+ 조건 충족):
- `supabase/` 또는 `firebase.json` 존재
- `src/api/` 또는 `backend/` 또는 `routes/` 존재
- `.env`에 `DB_*` 변수 존재

**Starter** (기본): 위 조건 없음

### Level-Specific Behavior

| 항목 | Starter | Dynamic | Enterprise |
|------|---------|---------|------------|
| 설명 스타일 | 친절, 용어 풀어서 | 기술적이나 명확 | 간결, 전문용어 사용 |
| PDCA 깊이 | 간략 (plan, do) | 기능별 전체 | 엄격한 전체 사이클 |
| 에이전트 위임 | 최소 | Scout + 구현 | 풀 팀 오케스트레이션 |
| 코드 리뷰 | 핵심만 | 기능별 | OWASP 포함 전체 |

## 5. PDCA Methodology

### Core Rules

- **신규 기능**: `docs/02-design/` 확인 → 설계 문서 없으면 먼저 작성
- **구현 완료 후**: 반드시 갭 분석 제안 (`/analyze --type gap`)
- **SoR 우선순위**: 실제 코드 > CLAUDE.md > docs/ 설계 문서
- **문서화**: 설계 결정은 `docs/` 에 기록, 이슈/버그는 `docs/issues/`
- **모르면 묻기**: 추측하지 말고 명확히 질문

### Document Paths

```
[Plan]    → docs/01-plan/features/{feature}.plan.md
[Design]  → docs/02-design/features/{feature}.design.md
[Do]      → 구현 (코드 변경)
[Check]   → docs/03-analysis/{feature}.analysis.md
[Report]  → docs/04-report/features/{feature}.report.md
[Archive] → docs/archive/YYYY-MM/{feature}/
```

### Quality Gates

- **갭 분석 일치율 90% 이상**: 완료 보고서 진행
- **70-89%**: 수동 수정 또는 자동 개선 (`/workflow fix`) 선택
- **70% 미만**: 자동 개선 강권
- **최대 반복 5회**: 5회 후에도 90% 미달 시 사용자 판단

## 6. Quality Standards

### Pre-Coding

- 새 유틸리티/헬퍼 작성 전 기존 코드에서 유사 구현 검색
- 기존 패턴과 컨벤션을 파악한 후 코드 작성

### Code Principles

- **DRY**: 같은 로직 3회 이상 반복 → 추출 검토
- **SRP**: 함수 하나에 하나의 책임, 50줄 가이드라인
- **No Hardcoding**: 매직 넘버/문자열 → 상수 또는 환경변수
- **Clean Architecture**: 레이어 간 의존성 방향 준수

### Post-Coding Self-Check

- 모든 수정 파일에서 lint/type 에러 없음
- 테스트가 있는 코드는 테스트 통과 확인
- 보안 관련 변경 시 OWASP 항목 재확인

## 7. Environment Configuration

### System Type Detection

**로컬 PC 환경**
- Claude 전역 설정: `C:\Users\<USER>\.claude\`
- Node.js: `C:\Program Files\nodejs\` 또는 `%APPDATA%\npm`

**VDI 환경** (C 드라이브 재시작 시 초기화)
- Claude 전역 설정: `D:\Users\<USER>\.claude\` 또는 `D:\.claude\`
- Node.js: `D:\tools\nodejs\` 또는 `D:\nodejs\`
- 포터블 앱 우선 사용

**감지 기준**: `%USERPROFILE%`가 D: 드라이브 → VDI, 그 외 → 로컬 PC

### Intranet (내부망)

- URL 화이트리스트 기반 접근 제한
- 패키지 설치: 내부 NPM 레지스트리 → 포터블 → 오프라인 설치 파일
- `npm config get registry`로 내부 레지스트리 확인

### Backend Environment

백엔드 관련 상세 정보는 `/backend-env` 커맨드 참조.

## 8. Token Management

### Model Recommendations

| 작업 유형 | 권장 모델 |
|---------|---------|
| 파일 검색, 단순 수정, 문서 작성 | Haiku |
| 일반 개발, 리팩토링, API 연동 | Sonnet |
| 복잡한 설계, 심층 디버깅, 아키텍처 결정 | Opus |

### Token Usage Warnings

| 소모 수준 | 행동 |
|---------|------|
| **50% 도달** | 현재 작업 요약 → 모델 변경 여부 질문 |
| **70% 도달** | 중단점 확인 → 경량 모델 전환 강권 |
| **90% 이상** | 핵심 상태 저장 → 새 세션 이어받기 준비 |

### Context Saving

- `/compact` 또는 `/clear` 적극 활용
- 긴 파일 대신 필요한 섹션만 읽기
- 서브에이전트 활용으로 메인 컨텍스트 보호
- PDCA 단계 경계에서 세션 분리 고려

## 9. Available Commands

| 커맨드 | 목적 | 제안 시점 |
|--------|------|---------|
| `/plan` | 요구사항 수집, 계획서 작성 | 막연한/넓은 기능 요청 |
| `/design` | 기술 설계 문서 작성 | 계획 완료 후 구현 전 |
| `/analyze` | 심층 분석 (아키텍처, 버그, 갭) | 구현 완료 후 또는 디버깅 |
| `/review` | 코드 리뷰 (심각도별 등급) | PR 전, 기능 완료 후 |
| `/security-review` | OWASP 보안 감사 | 보안 민감 코드 변경 |
| `/deepsearch` | 3단계 코드베이스 탐색 | 코드 이해가 필요할 때 |
| `/build-fix` | 최소 diff 빌드/테스트 수리 | 빌드 실패, 테스트 실패 |
| `/tdd` | Red-Green-Refactor 사이클 | 테스트 주도 기능 개발 |
| `/workflow` | PDCA 라이프사이클 관리 | 기능 개발 전체 흐름 |
| `/delegate` | 에이전트 위임 전략 가이드 | 복잡한 멀티파일 작업 |
| `/backend-env` | 백엔드 환경 참조 (Oracle/BigQuery/n8n) | 백엔드 관련 질문 |

*These guidelines apply to all projects and sessions.*
