# 세팅

AI에게 이 문서를 보여 주고 세팅을 요청할 수 있다.

1. 원하는 위치에 클론한다(`main`). 갱신은 `git pull`.
2. 전역 지침(AGENTS.md):
   - `templates/AGENTS.global.md`를 사용하는 CLI의 전역 지침 경로에 두고 파일 내부의 `{{...}}`를 채운다.
   - 여러 CLI를 쓰면 원본 한 곳만 두고(예: .codex/AGENTS.md) 나머지는 `@<원본 경로>` 가져오기로, 미지원 시 심링크로 연결한다.
3. 프로젝트: 에이전트에게 "init-rules 적용해 줘"라고 요청한다(`RULE-INIT`).
