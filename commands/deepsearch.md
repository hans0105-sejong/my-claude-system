---
description: Systematic 3-phase codebase exploration — broad search, deep dive, synthesize
---

# /deepsearch — 3단계 코드베이스 탐색

> 코드베이스 전체에서 특정 개념, 패턴, 구현을 체계적으로 탐색하고 구조화된 결과를 반환합니다.

## 사용 시점

- "X가 어디서 쓰이는지 전부 찾아줘"
- 새 프로젝트/코드베이스를 처음 파악할 때
- 기존 구현 패턴을 이해한 후 변경해야 할 때
- 의존성 영향 범위를 파악해야 할 때

## 사용하지 않을 때

- 특정 파일 하나만 찾기 → Glob 직접 사용
- 특정 문자열 검색 → Grep 직접 사용
- 코드 변경이 목적 → 탐색 후 구현으로 전환

---

## 3단계 프로세스

### Phase 1: 광범위 탐색 (Broad)

**목적**: 관련 파일을 최대한 넓게 발견

- Glob으로 파일 패턴 매칭 (이름, 확장자, 폴더)
- Grep으로 키워드 검색 (정확한 이름 + 변형 + 약어)
- 일반적인 위치 확인: `src/`, `lib/`, `utils/`, `config/`

**예시**: "인증" 탐색 시
- `auth`, `authentication`, `login`, `session`, `jwt`, `token`
- `src/auth/`, `middleware/auth`, `utils/auth`

### Phase 2: 심층 분석 (Deep Dive)

**목적**: 발견된 파일의 내부 구조와 연결 관계 파악

- Phase 1에서 찾은 주요 파일 읽기
- import/export 추적 (의존성 체인)
- 호출 관계 매핑 (누가 이 함수를 호출하는가?)
- 데이터 흐름 추적 (데이터가 어디서 어디로 흐르는가?)

### Phase 3: 종합 (Synthesize)

**목적**: 탐색 결과를 구조화된 정보로 정리

---

## 출력 형식

```
## 탐색 결과: <검색 대상>

### Primary Locations (핵심 구현)
- `파일경로:라인` — 역할 설명
- `파일경로:라인` — 역할 설명

### Related Files (관련 파일)
- `파일경로` — 관계 (imports, depends on, used by)
- `파일경로` — 관계

### Usage Patterns (사용 패턴)
- 패턴 1: [설명] (파일:라인 예시)
- 패턴 2: [설명] (파일:라인 예시)

### Key Insights (핵심 인사이트)
- 인사이트 1: [발견 사항]
- 인사이트 2: [주의할 점]

### Entry Points (진입점)
- `파일:라인` — 외부 입력이 처음 도달하는 곳
```

---

## 에이전트 위임

| 단계 | 모델 | 이유 |
|------|------|------|
| Phase 1 (파일 발견) | Haiku (병렬 2-3개) | 빠른 탐색 |
| Phase 2 (파일 읽기/분석) | Sonnet | 코드 이해 |
| Phase 3 (종합) | 직접 또는 Sonnet | 결과 정리 |

**소규모 코드베이스** (파일 50개 미만): Phase 1-2 직접 수행
**대규모 코드베이스**: Phase 1을 병렬 Haiku 에이전트로 위임

---

*Arguments: `/deepsearch <search-target-description>`*
