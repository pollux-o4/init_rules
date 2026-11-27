# 설정 가이드 (사람용)

규칙을 적용하는 작업과는 관계가 없으므로 에이전트는 이 폴더를 읽지 않는다.

## 1. 저장소 준비

- 위치: `~/.codex/init-rules` · 작업 브랜치: `dev` · `main`은 `origin/main`을 추적
- 원격 저장소는 공개 상태이므로 개인 경로·비밀값·개인 데이터를 넣지 않는다.

## 2. 전역 지침 연결

- `templates/AGENTS.global.md`를 복사해 `~/.codex/AGENTS.md`로 둔다. `{{...}}` 자리는 개인 값으로 채운다.
- Claude Code: `~/.claude/CLAUDE.md`에 `@~/.codex/AGENTS.md` 한 줄로 가져온다.
- 개인 값이 들어간 전역 지침은 이 저장소에 커밋하지 않는다.

## 3. 프로젝트 적용

- 프로젝트 루트에 `.init_rules/`로 `RULE-*.md`를 복사한다. 참조는 경로가 아닌 RULE ID로 한다(`RULE-CORE` 지침 계층).
- `templates/AGENTS.project.md`로 프로젝트 `AGENTS.md`를 만들고, 필요한 문서 템플릿만 `docs/` 아래에 복사한다.

## 4. 확인

- `rg -n '\{\{' AGENTS.md` 결과 없음 (빈칸이 모두 채워짐)
- `rg --files .init_rules | rg RULE-CORE` 로 ID 탐색 가능
