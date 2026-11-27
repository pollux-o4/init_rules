# RULE-INIT · 적용 절차

- 사용자에게 먼저 제안하고 승인 후 진행한다.
- 전역 지침
  - `templates/AGENTS.global.md`를 사용자가 정한 전역 경로에 두고 `{{...}}`를 개인 값으로 채운다.
  - 여러 CLI를 쓰면 원본 한 곳만 두고 나머지는 `@<원본 경로>` 가져오기로, 미지원 시 심링크로 연결한다.
  - 개인 값이 들어간 전역 지침은 init-rules 저장소에 커밋하지 않는다.
- 프로젝트
  1. `ln -s <init-rules 원본 경로> .init_rules` · `.gitignore`에 `.init_rules` 추가
  2. `templates/AGENTS.project.md`로 프로젝트 `AGENTS.md` 작성 · 프로젝트 고유 규칙은 `AGENTS.md`에만 둔다.
  3. 필요한 문서 템플릿만 `docs/` 아래에 복사한다.
- 확인: `rg -n '\{\{' AGENTS.md` 결과 없음 · `rg --files .init_rules/ | rg RULE-CORE` 탐색 가능 · `git check-ignore .init_rules` 통과
