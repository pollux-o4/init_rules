# 설정 가이드 (사람용)

규칙을 적용하는 작업과는 관계가 없으므로 에이전트는 이 폴더를 읽지 않는다.

## 1. 저장소 준비

- 위치: `~/.codex/init-rules` · 작업 브랜치: `dev` · `main`은 `origin/main`을 추적
- 훅 연결: `git config core.hooksPath .githooks` (커밋 형식·비밀값 검사)
- 원격 저장소는 공개 상태이므로 개인 경로·비밀값·개인 데이터를 넣지 않는다.

## 2. 사용 방법

AI에게 다음과 같이 세팅을 요청할 수 있다.

1. 전역 지침 세팅
   - `templates/AGENTS.global.md`를 전역 경로에 두고 `{{...}}` 자리를 개인 값으로 채운다. 예: `~/.codex/AGENTS.md`
   - 여러 CLI를 쓰면 원본 한 곳만 두고 나머지는 연결한다.
     - `@` 가져오기 지원 시: `~/.claude/CLAUDE.md`에 `@~/.codex/AGENTS.md`
     - 미지원 시: 심볼릭 링크 `ln -s ~/.codex/AGENTS.md <CLI별 경로>`
   - 개인 값이 들어간 전역 지침은 이 저장소에 커밋하지 않는다.
2. 프로젝트 세팅
   - 프로젝트 루트에서 "init-rules 적용해 줘"라고 요청한다(README의 '프로젝트 적용' 절차).
