---
description: patrol — read-only sweep of recent Claude Code sessions (ast) and git worktrees; report sessions waiting for the user, finished-but-unmerged work, and stale worktrees. Use when the user asks "세션 순찰", "세션 현황", "대기 중인 세션", "막힌 세션", "정리 안 된 워크트리". Pairs with /loop for periodic runs.
argument-hint: [days=2] [--all-devices]
---

# /patrol — session and worktree sweep

Read-only. Do not edit files, merge, remove worktrees, mark sessions done,
or message other sessions. Report in Korean.

Arguments: `$ARGUMENTS`
- First number = look-back window in days (default `2`).
- `--all-devices`: include sessions last active on other machines in the
  session table (worktree checks still run only for this machine).

## Steps

1. **Collect sessions**
   - `command ast list --days <N> --json --limit 200` (use `command ast`;
     the bare alias opens the TUI). If `ast` is missing, say so and stop.
   - Drop this session (`$CLAUDE_CODE_SESSION_ID`) and sessions with
     `origin` = `agent`.
   - Unless `--all-devices`, keep only sessions whose `device` is this
     machine (`hostname -s`, compare case-insensitively by prefix).

2. **Classify sessions** (one row each, most urgent first)
   - `대기`: `status` = `waiting` — the session is blocked on the user.
   - `작업 중`: `status` = `working`.
   - `미완료`: `status` in `idle` / `ended` and `isDone` = false, with
     activity in the window. These are candidates that were left open.
   - Skip `done`.

3. **Check worktrees** (this machine only)
   - For each distinct `cwd` among the kept sessions that is inside a git
     repository, resolve the main repository with
     `git -C <cwd> rev-parse --path-format=absolute --git-common-dir`.
   - For each main repository, run `git worktree list --porcelain` once.
   - For every linked worktree (not the main one), record: path, branch,
     uncommitted change count (`git -C <wt> status --porcelain | wc -l`),
     last commit age, and whether the branch is merged into the base
     branch (`develop` if it exists, else `main`):
     `git -C <main> merge-base --is-ancestor <branch> <base>`.
   - Flag: `병합됨·미정리` (merged but worktree still present),
     `미커밋` (dirty), `오래됨` (no commit for more than 3 days).

4. **Report**
   - Table 1 `세션`: `상태 | 기기 | 마지막 활동 | 세션 | 프로젝트 | 요약(40자)`.
     Show at most 15 rows; say how many were omitted.
   - Table 2 `워크트리`: `표시 | 저장소 | 브랜치 | 미커밋 | 마지막 커밋`.
     Only rows with at least one flag.
   - Then `권장 조치:` for the items that need action, with concrete commands the user can
     run, e.g. `ast resume <id>` for a waiting session, or "해당 세션에서
     /rw 실행" for a merged-but-present worktree. Never run them yourself.
   - If nothing needs attention, answer in one sentence.

## Rules

- Never call `ast done`, `ast rm`, `git worktree remove`, `git branch -d`,
  or anything that writes.
- A worktree that belongs to a live session (`isLive` = true and same cwd)
  is reported, never suggested for removal.
- This command runs often, so keep the report scannable: what needs the user
  first, and no detail that does not change what they would do next.
