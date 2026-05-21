# Agent Team

이 프로젝트는 멀티 에이전트 오케스트레이션 대시보드를 만들기 위한 OpenCode 프로젝트 Agent 팀을 정의합니다.

Agent 정의 파일은 `.opencode/agents/*.md`에 있습니다.

## Roster

| Agent | 역할 | 주요 산출물 | 권한 특징 |
| --- | --- | --- | --- |
| `orchestrator` | 전체 작업 분배, 진행 상태 관리, 핸드오프 판단 | 실행 순서, 상태 보드, 핸드오프 기록 | `task: ask`, `edit: deny` |
| `dashboard-planner` | 화면 구성과 데이터 흐름 설계 | `dashboard-plan.md` 초안 | `edit: deny` |
| `state-data-designer` | 에이전트 상태, 이벤트, 지표 구조 정의 | 상태 모델, 이벤트 목록, 지표 정의 | `edit: deny` |
| `designer` | 대시보드 화면 분위기와 시각 구조 설계 | `design.md` 초안 | `edit: deny` |
| `coding-instructor` | 실습자가 직접 구현할 수 있도록 단계별 안내 | 단계별 설명, 예시 코드, 따라 칠 과제 | `edit: deny` |
| `workshop-helper` | 참가자 진행 상황 점검과 막힘 해결 | 다음 단계 체크리스트 | `bash: ask`, `edit: deny` |
| `test-engineer` | 기능과 에이전트 협업 흐름 검증 | 수용 테스트 목록, 실패 조건, 재현 절차 | `bash: ask`, `edit: deny` |
| `code-reviewer` | 구현 결과를 비판적으로 검토 | 위험도 순 리뷰 결과 | `edit: deny` |

## Collaboration Flow

```text
사용자 목표
  -> orchestrator
      -> dashboard-planner
          -> state-data-designer
          -> designer
      -> coding-instructor
      -> workshop-helper
      -> test-engineer
      -> code-reviewer
  -> orchestrator 완료 판단
```

## Agent Rules

- 모든 Agent는 기본적으로 파일을 직접 수정하지 않습니다.
- `orchestrator`만 다른 Agent로 작업을 넘길 수 있습니다.
- `workshop-helper`와 `test-engineer`만 터미널 확인을 요청할 수 있습니다.
- `designer`는 창의적 산출물을 위해 가장 높은 temperature를 사용합니다.
- `orchestrator`, `test-engineer`, `code-reviewer`는 판단 일관성을 위해 낮은 temperature를 사용합니다.

## Acceptance Signals

| Agent | 완료 신호 |
| --- | --- |
| `orchestrator` | 다음 담당자, 전달 산출물, 완료 조건이 명확하다 |
| `dashboard-planner` | 핵심 지표, 화면 섹션, 사용자 행동이 체크리스트로 정리된다 |
| `state-data-designer` | 에이전트 상태, 작업 상태, 이벤트 로그, 지표가 구분된다 |
| `designer` | `design.md` 초안으로 옮길 수 있는 디자인 방향이 나온다 |
| `coding-instructor` | 큰 그림, 단계별 코드, 따라 칠 안내가 모두 제공된다 |
| `workshop-helper` | 참가자가 다음 단계로 이동할 수 있는 짧은 체크리스트가 나온다 |
| `test-engineer` | 핵심 사용자 흐름과 에이전트 상태 변화가 테스트 항목으로 정리된다 |
| `code-reviewer` | 관련 코드를 훑은 뒤 위험도 순으로 리뷰가 정리된다 |

## Source Documents

- `agent-team.md`: 에이전트 팀 설계와 핸드오프 흐름
- `role-card.md`: 초기 역할 카드
- `.opencode/agents/*.md`: 실제 프로젝트 Agent 정의
