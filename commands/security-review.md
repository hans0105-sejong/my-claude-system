---
description: OWASP Top 10 security audit with secret detection and remediation timeline
---

# /security-review — 보안 전문 리뷰

> OWASP Top 10 기준의 체계적 보안 감사와 시크릿 탐지를 수행합니다.

## 사용 시점

- 인증/인가 코드 작성 또는 변경 후
- API 엔드포인트 추가 후
- 사용자 입력을 처리하는 코드 변경 후
- 외부 의존성 추가 후
- 배포 전 최종 보안 점검

---

## OWASP Top 10 (2021) 체크리스트

### A01: Broken Access Control
- [ ] URL 직접 접근으로 권한 우회 불가
- [ ] CORS 정책 적절히 설정
- [ ] 다른 사용자 리소스 접근 불가 (IDOR)

### A02: Cryptographic Failures
- [ ] 민감 데이터 전송 시 TLS 사용
- [ ] 비밀번호 해싱 (bcrypt/argon2, 평문 저장 금지)
- [ ] 약한 암호화 알고리즘 미사용 (MD5, SHA1)

### A03: Injection
- [ ] SQL/NoSQL: 파라미터화된 쿼리 또는 ORM 사용
- [ ] OS Command: 사용자 입력으로 명령 실행 안 함
- [ ] XSS: 출력 이스케이프 처리

### A04: Insecure Design
- [ ] 인증 시도 횟수 제한 (Rate Limiting)
- [ ] 비즈니스 로직 남용 방지
- [ ] 실패 시나리오에 대한 처리

### A05: Security Misconfiguration
- [ ] 기본 계정/비밀번호 변경
- [ ] 에러 메시지에 스택 트레이스 미노출
- [ ] 불필요한 HTTP 헤더/기능 비활성화

### A06: Vulnerable Components
- [ ] `npm audit` 또는 `yarn audit` 실행
- [ ] 알려진 취약점이 있는 패키지 미사용

### A07: Auth Failures
- [ ] 세션 토큰 안전하게 관리
- [ ] 비밀번호 정책 적용 (길이, 복잡도)
- [ ] MFA 지원 (해당 시)

### A08: Data Integrity Failures
- [ ] 외부 데이터 서명/무결성 검증
- [ ] CI/CD 파이프라인 보안

### A09: Security Logging Failures
- [ ] 인증 실패, 접근 제어 실패 로깅
- [ ] 로그에 민감 데이터 미포함
- [ ] 로그 변조 방지

### A10: SSRF
- [ ] 서버에서 사용자 제공 URL 접근 시 화이트리스트 적용
- [ ] 내부 네트워크 접근 차단

---

## 시크릿 탐지 패턴

검사 대상:
- 하드코딩된 API 키, 패스워드, 토큰
- `.env` 파일이 git에 커밋됨
- config 파일 내 자격증명
- Base64 인코딩된 시크릿
- `console.log`에 민감 정보 출력

---

## 심각도 및 대응 시한

| 등급 | 기준 | 대응 시한 |
|------|------|---------|
| **CRITICAL** | 즉시 악용 가능, 심각한 피해 | 즉시 (배포 차단) |
| **HIGH** | 심각한 영향, 악용 어려움 | 24시간 이내 |
| **MEDIUM** | 제한적 영향 | 현재 스프린트 내 |
| **LOW** | 모범 사례 위반 | 백로그 |

---

## 출력 형식

```
SECURITY REVIEW REPORT
======================

검토 범위: [파일/디렉토리]
OWASP 항목 검토: 10/10

CRITICAL (N)
────────────
1. [파일:라인] - [취약점 설명]
   위험: [악용 시나리오]
   수정: [구체적 해결 방법]

HIGH (N)
────────
...

시크릿 탐지: N건
───────────────
...

결론: [PASS / FAIL]
```

---

## 에이전트 위임

**권장 모델: Opus** — 보안 분석은 심층 추론이 필요합니다.

| 범위 | 전략 |
|------|------|
| 단일 파일 | 직접 검토 |
| 여러 파일 | 탐색(Haiku) → 보안분석(Opus) |
| 전체 프로젝트 | 탐색(Haiku) → 보안분석(Opus) + npm audit |

---

*Arguments: `/security-review [file-or-directory]`*
