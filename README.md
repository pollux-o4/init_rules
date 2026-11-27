# 전역 프로젝트 규칙

같은 폴더에서 RULE ID로 담당 파일을 찾는다.

## 규칙 · 어떻게 하는가

- RULE-CORE: 계층화·ID·검색·SSoT
- RULE-ADR: 관심사별 결정·상태·대체 이력
- RULE-SPEC: 동작·데이터·품질 계약
- RULE-TEST: 명세 ID와 테스트 대응
- RULE-OPS: 운영 안내·진입점·C4
- RULE-TRB: 트러블슈팅 제안 조건·승인·배치

## 템플릿 · `templates/`

- `AGENTS.global.md`: 전역 지침 · 무엇을 해야 하는가
- `AGENTS.project.md`: 프로젝트 지침 · 진입점과 프로젝트 값
- 관심사별 문서: `decisions/` · `specs/` · `troubleshooting/`
- `{{...}}`: 프로젝트 적용 시 채울 자리

## 프로젝트 적용

사용자에게 먼저 제안하고 승인 후 진행한다.

- 이미 연결된 프로젝트에서 `.init_rules/`가 비어 있으면: 프로젝트의 1회 세팅 명령을 제안한다. 없으면 기존 실행기로 묶어 만들 것을 제안한다.
- 연결되지 않은 프로젝트:

1. 프로젝트 루트에 submodule로 연결하고 출시 태그에 고정한다.
   - `git submodule add https://github.com/pollux-o4/init_rules .init_rules`
   - `git -C .init_rules checkout v<버전>` 후 `.init_rules`를 커밋한다.
   - 갱신: `git submodule update --remote .init_rules` 후 변경 내용을 확인하고 커밋한다.
2. `templates/AGENTS.project.md`로 프로젝트 `AGENTS.md`를 작성한다. 프로젝트 고유 규칙은 `.init_rules/`가 아닌 `AGENTS.md`에 둔다.
3. 필요한 문서 템플릿만 `docs/` 아래에 복사한다.
4. 확인: `rg -n '\{\{' AGENTS.md` 결과 없음 · `rg --files .init_rules | rg RULE-CORE`로 ID 탐색 가능

## 저장소 관리 · `maintenance/`

- github init 설정 · repo 유지보수 안내 · 규칙 적용 작업에서는 읽지 않음
