# My Claude System - Setup Guide

## 구성 파일

```
my-claude-system/
├── CLAUDE.md              # 전역 지침 (9개 섹션)
├── SETUP.md               # 이 파일
├── commands/              # 11개 슬래시 커맨드
│   ├── plan.md            # /plan - 전략적 계획 수립
│   ├── design.md          # /design - 기술 설계 문서
│   ├── analyze.md         # /analyze - 심층 분석
│   ├── review.md          # /review - 코드 리뷰
│   ├── security-review.md # /security-review - OWASP 보안 감사
│   ├── deepsearch.md      # /deepsearch - 3단계 코드 탐색
│   ├── build-fix.md       # /build-fix - 빌드 에러 수리
│   ├── tdd.md             # /tdd - 테스트 주도 개발
│   ├── workflow.md        # /workflow - PDCA 라이프사이클
│   ├── delegate.md        # /delegate - 에이전트 위임
│   └── backend-env.md     # /backend-env - 백엔드 환경 참조
```

## 설치 방법

### Windows (로컬 PC)

```powershell
# 1. 기존 CLAUDE.md 백업
copy %USERPROFILE%\.claude\CLAUDE.md %USERPROFILE%\.claude\CLAUDE.md.backup

# 2. CLAUDE.md 복사
copy CLAUDE.md %USERPROFILE%\.claude\CLAUDE.md

# 3. commands 폴더 복사
xcopy /E /I /Y commands %USERPROFILE%\.claude\commands
```

### Windows (VDI 환경 - D 드라이브)

```powershell
# 1. 기존 CLAUDE.md 백업
copy D:\Users\%USERNAME%\.claude\CLAUDE.md D:\Users\%USERNAME%\.claude\CLAUDE.md.backup

# 2. CLAUDE.md 복사
copy CLAUDE.md D:\Users\%USERNAME%\.claude\CLAUDE.md

# 3. commands 폴더 복사
xcopy /E /I /Y commands D:\Users\%USERNAME%\.claude\commands
```

### Bash (Git Bash / WSL)

```bash
# 1. 기존 CLAUDE.md 백업
cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.backup

# 2. 전체 복사
cp CLAUDE.md ~/.claude/CLAUDE.md
cp commands/*.md ~/.claude/commands/
```

## 설치 후 확인

Claude Code에서 아래 커맨드들이 자동완성되는지 확인:
- `/plan`, `/design`, `/analyze`, `/review`
- `/security-review`, `/deepsearch`, `/build-fix`, `/tdd`
- `/workflow`, `/delegate`, `/backend-env`

## 주의사항

- `backend-env.md`는 Oracle/BigQuery/n8n 환경에 특화되어 있음. 다른 환경이면 수정 필요.
- VDI 환경에서는 C 드라이브 초기화 시 재설치 필요 → D 드라이브에 설치 권장.
- 기존에 bkit, karpathy-skills 플러그인이 없어도 독립적으로 작동함.

## 버전

- 생성일: 2026-02-21
- 기반: andrej-karpathy-skills + bkit-claude-code v1.5.4 + oh-my-claudecode v4.2.11
