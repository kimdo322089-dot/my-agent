# 01. Claude Code 에이전트(서브에이전트) 파일 형식

출처: https://code.claude.com/docs/en/sub-agents (2026-12-11 확인, 요약 정리)

## 파일 위치와 우선순위
| 위치 | 적용 범위 | 우선순위 |
|---|---|---|
| `.claude/agents/` | 이 프로젝트(폴더) | 높음 |
| `~/.claude/agents/` | 내 컴퓨터의 모든 프로젝트 | 낮음 |

- 이름이 같으면 우선순위가 높은 쪽이 쓰여요.
- 에이전트를 구분하는 건 파일 이름이 아니라 `name` 값이에요.
- 파일을 고치면 재시작 없이 몇 초 안에 반영돼요.

## 파일 구조
마크다운 파일 맨 위에 `---`로 감싼 설정(YAML)을 쓰고, 그 아래에 에이전트에게 줄 지시문을 써요.

```markdown
---
name: 에이전트-이름          # 필수, ':' 사용 불가
description: 언제 이 에이전트를 써야 하는지  # 필수
tools: Read, Write, Glob    # 선택, 생략하면 쓸 수 있는 도구를 전부 물려받음
model: inherit              # 선택: sonnet / opus / haiku / inherit
---

여기부터 지시문(시스템 프롬프트)
```

자주 쓰는 선택 항목: `disallowedTools`, `maxTurns`, `effort`, `color`, `omitClaudeMd`(true면 CLAUDE.md를 안 읽음).
철자가 틀린 항목은 오류 없이 무시되니 주의해요.

## 작동 방식
- 에이전트는 **자기만의 새 대화창**에서 시작해요. 원래 대화 내용과 앞서 읽은 파일을 모르고, 지시문, Claude가 넘긴 작업 메시지, CLAUDE.md만 받아요.
  → 그래서 지시문에 규칙을 **전부** 적어야 해요.
- Claude는 `description`을 보고 언제 맡길지 정해요. 구체적으로 적을수록 정확하게 불러요.
- 직접 부르는 방법: "shorts-camera-director 에이전트로 이 대본 컷 나눠줘" 또는 `@agent-shorts-camera-director`.

## 공식 문서의 권장 사항
- 에이전트 하나에는 일을 하나만 맡겨요.
- 도구는 꼭 필요한 것만 줘요.
- 프로젝트 에이전트는 git에 함께 올려 관리해요.
