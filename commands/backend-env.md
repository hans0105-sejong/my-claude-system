---
description: Backend environment reference — Oracle EMR/ERP, ADW, BigQuery, n8n
---

# /backend-env — 백엔드 환경 참조

> Oracle, BigQuery, n8n 등 백엔드 인프라 정보와 개발 가이드라인을 제공합니다.

---

## 운영 데이터 (OLTP)

| 시스템 | 서버 | 용도 | DB |
|--------|------|------|-----|
| EMR (전자의무기록) | 201, 202 | 의료 데이터 처리 | Oracle |
| ERP (전사자원관리) | 201, 202 | 경영 데이터 처리 | Oracle |

- 201/202 서버 분리 운영 (가용성 확보)
- 환자 데이터는 항상 암호화 처리

---

## 분석 데이터 (OLAP)

| 시스템 | 상태 | 특징 |
|--------|------|------|
| Oracle ADW | 운영 중 | 분석용 DW |
| BigQuery | 서비스 예정 | Google Cloud 기반 |

---

## 워크플로우 & 통합

| 도구 | 용도 |
|------|------|
| **n8n** | 노드 기반 워크플로우 자동화, API 연결 |
| **Google Drive** | 파일 공유, 협업, 데이터 전달 |

n8n 세부:
- 허용된 URL 노드를 통해 외부 API 사용 가능
- 내부 DB, Google Drive, 외부 서비스 연결
- JSON 기반 설정, HTTP Request 노드 활용
- 내부망 API 호출은 n8n 통해 우회 가능

---

## 개발 가이드라인

### Oracle DB 쿼리
- ADW 호환 문법 사용 확인
- Partition Pruning 활용 (대용량 분석 쿼리)
- 파라미터화된 쿼리 필수 (SQL 인젝션 방지)
- 연결 풀 적절히 관리

### BigQuery 마이그레이션
- Standard SQL 우선 사용
- Oracle 특화 함수 → BigQuery 호환 함수로 대체 준비
- 비용 모델 이해 (스캔량 기반 과금)

### n8n 워크플로우
- 에러 핸들링 노드 반드시 포함
- API 키/시크릿은 환경변수로 관리
- 레이트 리밋 고려 (외부 API 호출 시)
- 민감 데이터 로깅 금지

### EMR/ERP 연동 보안
- 환자 데이터 암호화 필수
- 접근 권한 검증 (인증/인가)
- 감사 로그 작성
- 데이터 유효성 검증
- HIPAA/개인정보보호법 준수

---

*이 정보는 백엔드 관련 작업 시 참조됩니다.*
