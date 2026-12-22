# 팀 공용 하네스

팀원과 AI 에이전트(Claude Code · Codex)가 코드 · 문서 · 회의에서 지킬 규칙과, 되돌릴 수 없는 실수를 자동으로 막는 설정을 모아 둔 저장소입니다. 규칙 본문은 [`AGENTS.md`](AGENTS.md)입니다.

## 서비스 저장소에 적용하기

1. 서비스 저장소의 최신 main에서 작업 브랜치를 만든다. 이 저장소를 수정해도 다른 저장소로 자동 복사되지 않는다.
2. 공통 `AGENTS.md`와 기존 파트 지침을 함께 유지한다. `CLAUDE.md` 첫 줄에서 `@AGENTS.md`로 같은 지침을 불러온다.
3. `.claude/settings.json`, `.claude/hooks/guard.mjs`, `.codex/config.toml`, `.github/tests/`, `.github/workflows/harness-checks.yml`, `.github/pull_request_template.md`의 변경을 대조한다. 로컬 개인 설정은 복사하지 않는다.
4. 기존 `.pre-commit-config.yaml`과 `.gitignore`에 빠진 규칙만 반영한다. 서비스별 빌드와 계약 검사, 기존 필수 검사와 main 보호를 유지한다. `harness.yml`은 서비스별 기존 브랜치 허용 범위가 다르므로 통째로 덮어쓰지 않는다. `names`의 4단계 번호·하위 번호와 공통 테스트를 대조한다.
5. 각 저장소에서 [공통 검사 사용법](AGENTS.md#공통-검사-사용법)을 따라 확인하고 PR을 열어 검토받는다. 새 검사는 우선 경고로 실행한다.

## 동작 확인

- Codex는 신뢰한 저장소에서 `/hooks`로 해당 명령을 확인할 수 있다. 변경된 훅은 다시 검토한다. Claude Code도 프로젝트 훅을 지원하는 버전에서 설정과 권한을 확인한다.
- 설치한 Git 훅은 커밋할 때 동작한다. 저장소에 파일만 복사한 다른 PC에서는 설치가 필요하다.
- GitHub에서는 기존 필수 검사와 별도로 `harness-checks` 작업 요약을 확인한다. 실패하거나 건너뛴 항목은 경고로 표시된다.

## 규칙 바꾸기

`AGENTS.md`를 고치는 PR + 팀장 승인. 워크스페이스 › 프로젝트 › 그라운드룰 「팀 규칙」도 같은 문장으로 맞춥니다.
