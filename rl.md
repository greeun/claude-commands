---
description: rl — list remaining work planned in THIS session only (read-only). Use when the user asks "잔여 작업은?", "이 세션에서 계획된 잔여 작업은?", "남은 작업은?", "남은 거 뭐야", "진행 상황 알려줘", "어디까지 했어?", "현황".
argument-hint: [--all]
---

# /rl — remaining work in this session

Read-only: list items planned in this conversation that are not finished. Do
not edit, run, or start anything. Answer in Korean.

- Sources: this session's task list, approved plans, announced next steps,
  promised follow-ups (and the compaction summary, if any). Ignore memory,
  CLAUDE.md, trackers, code TODOs, git history, other sessions. No new ideas.
- Count an item as done only with evidence in this session.
- `$ARGUMENTS` = `--all`: also list done/cancelled items briefly at the end.

Output a table `# | 상태(진행 중/대기/차단됨) | 작업 | 남은 일·차단 사유`,
then one line `다음에 할 일: ...`. If nothing remains, say so in one sentence.
