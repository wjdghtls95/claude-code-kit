# claude-code-kit

[English](README.md) | [한국어](README.ko.md)

일상적인 개발을 위한 가드레일과 워크플로를 담은 작은 Claude Code 플러그인 모음입니다. 각 플러그인은 `plugins/` 아래 자기 폴더에 있고 따로 설치할 수 있습니다.

## 설치

```
/plugin marketplace add wjdghtls95/claude-code-kit
/plugin install <플러그인 이름>@claude-code-kit
```

## 플러그인

| 플러그인 | 하는 일 | 문서 |
|----------|---------|------|
| `quality-guard` | 소스 파일을 수정하기 전에 티어를 선언하게 하고, 위험한 변경에는 6라운드 프로토콜을 거치게 하고, 테스트를 먼저 쓰게 하고, 린트로 검사하는 TypeScript 코드 기준을 제공합니다 | [README](plugins/quality-guard/README.ko.md) |
| `code-review` | 알맞은 리뷰 수준을 고르고, 네 리뷰어의 PR 리뷰를 돌리고, UI가 어떻게 보이는지 검사하고, 프로젝트 REVIEW.md를 관리합니다. 읽기 전용 리뷰어 에이전트 포함 | [README](plugins/code-review/README.ko.md) |
| `git-workflow` | git 전달 과정: ship(커밋, 푸시, PR), land(머지와 정리), 브랜치 점검, 안전한 git 규칙, 기본 규칙 | [README](plugins/git-workflow/README.ko.md) |
| `session-handoff` | 진행 기록 파일로 작업을 다음 세션에 넘깁니다: 마무리, 이어서 시작, 다음 할 일 확인 | [README](plugins/session-handoff/README.ko.md) |
| `lookup` | 작업 중 검색을 제대로: 내 프로젝트에 설치된 버전에 맞는 코드, 날짜를 확인한 1차 자료의 정보, Claude가 실제로 쓰게 하는 알림 포함 | [README](plugins/lookup/README.ko.md) |
| `read-doc` | 문서를 주면 핵심(문서 속 위치와 함께)과 할 일을 먼저 알려 줍니다: 기획서, 회의록, 견적서, 계약서, 보고서, 요청 | [README](plugins/read-doc/README.ko.md) |
| `decision-log` | 결정, 열린 토픽, 미룬 작업, 교훈이 사라지지 않게 합니다: 토픽 추적, 고도화 목록, 패턴 수집, 결정 조회 | [README](plugins/decision-log/README.ko.md) |

플러그인은 하나씩 추가됩니다.

## 공통 설정

프로젝트 파일을 읽거나 쓰는 플러그인은 프로젝트 루트의 선택 파일 `.claude-kit.json`을 찾습니다. 모든 키는 선택이고, 파일이 없어도 플러그인은 동작합니다.

```json
{
  "progress_file": "docs/progress/current.md",
  "decisions_dir": "docs/decisions",
  "enhancement_file": "docs/enhancement-list.md",
  "design_system_file": "docs/DESIGN_SYSTEM.md"
}
```

스킬이 읽어야 할 파일이 없으면 그 단계를 건너뛰고 한 줄로 알린 뒤 계속합니다(그 파일이 일의 전부인 스킬은 알리고 멈춥니다). 스킬은 자기 일에 해당하는 파일(예: 고도화 목록, 패턴 파일, `INDEX.md`, `REVIEW.md`, 요청받은 진행 기록 항목)만 쓰고, 무엇을 어디에 썼는지 한 줄로 알립니다. 진행 기록 파일은 요청하지 않으면 만들지 않습니다.

## 필요한 것

훅이 들어 있는 플러그인은 `PATH`에 `python3`가 필요합니다. 훅은 표준 라이브러리만 사용합니다.

## 개발

```
python3 -m unittest discover -s tests -v
claude plugin validate . --strict
claude plugin validate ./plugins/quality-guard --strict
claude plugin validate ./plugins/decision-log --strict
claude plugin validate ./plugins/code-review --strict
claude plugin validate ./plugins/git-workflow --strict
claude plugin validate ./plugins/session-handoff --strict
claude plugin validate ./plugins/lookup --strict
claude plugin validate ./plugins/read-doc --strict
```

## 보안

취약점은 공개하지 말고 비공개로 알려 주세요. [SECURITY.md](SECURITY.md)를 참고하세요.

## 라이선스

MIT, [LICENSE](LICENSE)를 참고하세요.
