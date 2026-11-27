# RULE-INIT · 프로젝트 적용

- 사용자에게 먼저 제안하고 승인 후 진행한다.
  1. `ln -s <init-rules 원본 경로> .init_rules` · `.gitignore`에 `.init_rules` 추가
  2. `templates/AGENTS.project.md`로 프로젝트 `AGENTS.md` 작성 · 프로젝트 고유 규칙은 `AGENTS.md`에만 둔다.
  3. 필요한 문서 템플릿만 `docs/` 아래에 복사한다.
- 확인: `rg -n '\{\{' AGENTS.md` 결과 없음 · `rg --files .init_rules/ | rg RULE-CORE` 탐색 가능 · `git check-ignore .init_rules` 통과
