# init-rules

AI 에이전트가 여러 프로젝트에서 같은 기준으로 작업하도록 하는 공통 규칙과 문서 템플릿.

## 사용

1. 원하는 위치에 클론한다(`main`). 갱신은 `git pull`.
2. AI에게 "init-rules 전역 지침 세팅해 줘", 프로젝트에서는 "init-rules 적용해 줘"라고 요청한다. 절차: `RULE-INIT`

## 구성

- `rules/`: 에이전트가 따르는 규칙 · 진입점 `rules/README.md`
- `templates/`: 전역·프로젝트 지침과 관심사별 문서 양식
- `guide/`: 이 저장소의 개발 환경 설정 `SETUP.md` · 유지보수 `MAINTAINING.md`
