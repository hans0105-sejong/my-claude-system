---
description: PDCA workflow management — Plan, Design, Do, Check, Act cycle for any feature
---

# /workflow — PDCA 워크플로우 관리

> 기능 개발의 전체 사이클을 계획→설계→구현→검증→개선 단계로 관리합니다.

## 사용법

```
/workflow plan <feature>       기능의 계획 문서 작성
/workflow design <feature>     설계 문서 작성
/workflow do <feature>         구현 가이드 제공
/workflow check <feature>      설계-구현 갭 분석 (Check)
/workflow fix <feature>        갭 기반 자동 개선 (Act)
/workflow report <feature>     완료 보고서 생성
/workflow status               현재 워크플로우 상태 확인
/workflow next                 다음 단계 안내
/workflow archive <feature>    완료된 문서 아카이브
```

---

## 단계별 상세 가이드

### plan — 계획 단계

1. `docs/01-plan/features/<feature>.plan.md` 존재 여부 확인
2. 없으면 아래 템플릿으로 생성, 있으면 내용 표시 후 수정 제안

**계획 문서 구조:**
```markdown
# <feature> 계획서

## 개요
- 목적:
- 배경:
- 범위:

## 요구사항
- FR-01: (기능 요구사항)
- NFR-01: (비기능 요구사항)

## 성공 기준 (검증 가능해야 함)
- [ ] 기준 1
- [ ] 기준 2

## 위험 요소
| 위험 | 영향 | 완화 방안 |
|------|------|---------|

## 일정
| 단계 | 예상 기간 |
|------|---------|
```

---

### design — 설계 단계

**전제**: 계획 문서가 존재해야 함

1. `docs/02-design/features/<feature>.design.md` 생성
2. 계획 문서의 요구사항을 바탕으로 기술 설계 작성

**설계 문서 구조:**
```markdown
# <feature> 설계서

## 아키텍처 개요
(다이어그램 또는 설명)

## 데이터 모델
(테이블/엔티티 정의)

## API 설계
| Method | Endpoint | 설명 |
|--------|----------|------|

## 컴포넌트 구조
(파일/모듈 목록과 역할)

## 구현 순서
1. 단계 1 (검증 기준 포함)
2. 단계 2 (검증 기준 포함)

## 외부 의존성
(DB, API, 라이브러리)
```

---

### do — 구현 단계

**전제**: 설계 문서가 존재해야 함

설계 문서의 구현 순서를 따라 가이드 제공:
- 구현 순서 체크리스트 제시
- 핵심 파일/컴포넌트 목록
- 의존성 설치 명령

**구현 완료 후**: 반드시 `/workflow check <feature>` 실행 제안

---

### check — 검증 단계 (갭 분석)

설계 문서와 실제 구현 코드를 비교하여 갭을 식별합니다.

**분석 프로세스:**
1. `docs/02-design/features/<feature>.design.md` 읽기
2. 관련 구현 파일 탐색 및 읽기
3. 각 설계 항목의 구현 여부 확인
4. 일치율(Match Rate) 계산

**갭 분석 보고서 구조:**
```
# <feature> 갭 분석

## 일치율: XX%

## 구현된 항목 ✅
- 항목 1: 파일:라인
- 항목 2: 파일:라인

## 미구현 항목 ❌
- 항목 3: 이유/메모
- 항목 4: 이유/메모

## 부분 구현 ⚠️
- 항목 5: 현재 상태 vs 설계 요구사항

## 권장 조치
```

**결과 기준:**
- **90% 이상**: `/workflow report` 진행 권장
- **70-89%**: 수동 수정 또는 `/workflow fix` 선택 제안
- **70% 미만**: `/workflow fix` 자동 개선 강권

---

### fix — 개선 단계 (자동)

갭 분석 결과를 바탕으로 미구현 항목을 자동으로 코드에 반영합니다.

**규칙:**
- 최대 5회 반복
- 매 반복 후 check 재실행
- 90% 도달 시 자동 중지
- 설계 변경이 필요한 경우 사용자에게 확인

---

### report — 완료 보고서

**전제**: 일치율 90% 이상 달성

`docs/04-report/features/<feature>.report.md` 생성:

```markdown
# <feature> 완료 보고서

## 요약
- 기간:
- 최종 일치율: XX%
- 반복 횟수:

## 구현 내용
(주요 변경사항 목록)

## 학습 포인트
(이번 작업에서 배운 것)

## 후속 작업
(미해결 또는 개선 필요 항목)
```

---

### status — 현재 상태

`.workflow-status.json` 을 읽어 현재 진행 중인 기능과 단계 표시:

```
📊 워크플로우 상태
─────────────────────
기능: user-authentication
단계: Check (갭 분석)
일치율: 85%
반복: 2/5
─────────────────────
[Plan] ✅ → [Design] ✅ → [Do] ✅ → [Check] 🔄 → [Act] ⏳
```

---

### next — 다음 단계 안내

현재 상태를 확인하고 다음에 해야 할 작업을 안내합니다:

| 현재 단계 | 다음 단계 | 명령 |
|---------|---------|------|
| 없음 | Plan | `/workflow plan <feature>` |
| plan | design | `/workflow design <feature>` |
| design | do | 구현 시작 안내 |
| do | check | `/workflow check <feature>` |
| check (<90%) | fix | `/workflow fix <feature>` |
| check (≥90%) | report | `/workflow report <feature>` |
| report | archive | `/workflow archive <feature>` |

---

## 문서 경로 규칙

```
docs/
├── 01-plan/features/<feature>.plan.md
├── 02-design/features/<feature>.design.md
├── 03-analysis/<feature>.analysis.md
├── 04-report/features/<feature>.report.md
└── archive/YYYY-MM/<feature>/
```

## 토큰 절약 팁

- 각 단계는 별도 세션으로 분리 가능
- `check` 단계에서 파일이 많으면 도메인별로 분할 분석
- 문서는 간결하게 유지 (불필요한 중복 제거)

---

*Arguments: `/workflow <action> [feature-name]`*
