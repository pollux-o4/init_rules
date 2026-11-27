# 유지보수 가이드

## 준비

- 훅 연결: `git config core.hooksPath .githooks` (커밋 형식·비밀값 검사)
- 원격 저장소는 공개 상태이므로 개인 경로·비밀값·개인 데이터를 넣지 않는다.

## 변경 위치

| 바꿀 내용                | 수정할 곳                     |
| ------------------------ | ----------------------------- |
| 해야 할 행동(의무·금지)  | `templates/AGENTS.global.md`  |
| 수행 방법·양식           | `rules/`                      |
| 프로젝트 값·진입점 틀    | `templates/AGENTS.project.md` |
| 문서 양식                | `templates/<관심사>/`         |

- 같은 문장은 한 층에만 둔다. RULE을 추가하거나 이름을 바꾸면 `rules/README.md` 목록도 함께 고친다.

## 작성 기준

- 널리 알려진 원칙이 있으면 이름으로 대체하고 출처 이름을 붙인다. 예: Nielsen, Nygard, Cowan, Simon Brown
- 원칙 이름으로 담기지 않는 고유 조건만 문장으로 남긴다.
- 자연스러운 공문서체를 쓰고 자명한 문장은 넣지 않는다.

## 전파

1. 이 저장소의 `dev`에서 수정하고 커밋한다.
2. 전역 지침에 해당하면 `~/.codex/AGENTS.md`에도 반영한다.

## 브랜치·출시

- `dev`: 작업 이력 · `main`: 출시 이력·기본 브랜치. 두 브랜치만 상시 유지한다.
- 출시: `dev→main` squash 병합 하나가 곧 출시이며, 병합 후 `v<버전>` 태그를 단다.
  - 제목: `release: init-rules <버전>` · 본문: 사용자가 체감하는 변경을 명사형 종결로 한 줄씩 적는다.
- 동기화: 출시 뒤 `main`을 `dev`에 병합한다.
- 기능·실험은 단기 브랜치에서 작업해 `dev`에 병합하고, 병합 후 브랜치를 지운다. 체크포인트는 태그로 남긴다.

## 커밋 메시지

- 형식: `type(scope): 한국어 설명` · 설명은 명사형으로 끝낸다(개조식).
  - 예: `docs(rules): 승인 조건 명시`
- type: feat · fix · docs · refactor · test · chore · ci · perf · release
- 강제: `.githooks/commit-msg`(형식) · `.githooks/pre-commit`(gitleaks 비밀값 검사)

## 공개 전 점검

- `rg -n '/home/|@gmail|token|secret' .` 결과 없음
- 푸시는 사용자가 결정할 때만 한다.
