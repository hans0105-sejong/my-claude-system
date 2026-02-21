---
description: Comprehensive code review for quality, security, and maintainability with severity ratings
---

# /review — 코드 리뷰

> 보안, 품질, 성능, 유지보수성을 심각도 등급별로 검토하고 구체적인 개선 방안을 제시합니다.

## 사용 시점

- PR 머지 전 최종 점검
- 주요 기능 구현 완료 후
- 보안에 민감한 코드 변경 후
- 리팩토링 전 현황 파악

## 범위 지정

```bash
/review                    # git diff 기반 변경된 파일만
/review src/auth/          # 특정 디렉토리
/review src/api/users.ts   # 특정 파일
/review --security         # 보안 중심 집중 검토
/review --quick            # 빠른 검토 (CRITICAL/HIGH만)
```

---

## 검토 항목

### 보안 (Security)

- [ ] API 키, 비밀번호 하드코딩 없음
- [ ] 모든 사용자 입력 검증/살균 처리
- [ ] SQL/NoSQL 인젝션 방지 (파라미터화된 쿼리)
- [ ] XSS 방지 (출력 이스케이프)
- [ ] CSRF 보호 (상태 변경 작업)
- [ ] 인증/권한 검사 적절히 적용

### 코드 품질 (Code Quality)

- [ ] 함수 길이 50줄 이내 (가이드라인)
- [ ] 복잡도 10 이하 (사이클로매틱)
- [ ] 깊은 중첩 없음 (4레벨 이하)
- [ ] DRY 원칙 준수 (중복 로직 없음)
- [ ] 명확하고 설명적인 네이밍
- [ ] 에러 처리 적절히 존재

### 성능 (Performance)

- [ ] N+1 쿼리 패턴 없음
- [ ] 적절한 캐싱 활용
- [ ] 효율적인 알고리즘 (O(n²) 불필요 사용 없음)
- [ ] 불필요한 리렌더링 없음 (React/Vue)

### 유지보수성 (Maintainability)

- [ ] 공개 API 문서화
- [ ] 테스트 코드 존재 (핵심 경로)
- [ ] 주석 처리된 죽은 코드 없음
- [ ] 단일 책임 원칙 준수

---

## 심각도 기준

| 등급 | 기준 | 조치 |
|------|------|------|
| **CRITICAL** | 보안 취약점, 데이터 손실 위험 | 머지 전 반드시 수정 |
| **HIGH** | 버그, 주요 코드 스멜 | 머지 전 수정 권장 |
| **MEDIUM** | 마이너 이슈 | 가능하면 수정 |
| **LOW** | 스타일/제안 | 고려 사항 |

---

## 출력 형식

```
CODE REVIEW REPORT
==================

검토 파일: 8개
총 이슈: 15개

CRITICAL (0)
────────────
(없음)

HIGH (3)
────────
1. src/api/auth.ts:42
   이슈: 사용자 입력이 SQL 쿼리에 직접 사용됨
   위험: SQL 인젝션 취약점
   수정: 파라미터화된 쿼리 사용

2. src/utils/upload.ts:89
   이슈: 파일 확장자 검증 없음
   위험: 악성 파일 업로드 가능
   수정: 허용 확장자 화이트리스트 적용

MEDIUM (7)
──────────
...

LOW (5)
───────
...

결론: REQUEST CHANGES
CRITICAL/HIGH 이슈 해결 후 재검토 필요
```

---

## 승인 기준

| 결론 | 조건 |
|------|------|
| **APPROVE** | CRITICAL/HIGH 없음, MEDIUM 이하만 |
| **REQUEST CHANGES** | CRITICAL 또는 HIGH 존재 |
| **COMMENT** | LOW/MEDIUM만, 차단 이슈 없음 |

---

## 보안 집중 검토 (`--security`)

보안 항목만 집중 검토:

**OWASP Top 10 체크:**
1. Broken Access Control
2. Cryptographic Failures
3. Injection
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable Components
7. Authentication Failures
8. Integrity Failures
9. Security Logging Failures
10. SSRF

---

## 모델 위임 가이드

| 검토 유형 | 권장 모델 | 이유 |
|---------|---------|------|
| 일반 코드 리뷰 | Sonnet | 균형 잡힌 분석 |
| 보안 집중 검토 | Opus | 심층 보안 추론 필요 |
| 스타일/포맷 | Haiku | 빠르고 단순 |

---

*Arguments: `/review [--security] [--quick] [file-or-directory]`*
