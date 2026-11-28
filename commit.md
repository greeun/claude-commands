---
description: Workflow to commit the changes worked on in the current session
---

# /commit

Workflow to commit the changes worked on in the current session.

## Steps

1. **Review changes**: Run `git diff` and `git status` to understand what changed.
2. **Write commit message**: Write a concise conventional commit message based on the diff.
   - feat: new feature
   - fix: bug fix
   - refactor: refactoring
   - chore: config/build
   - style: style change
3. **Stage**: Selectively `git add` only the files worked on in the current session.
4. **Commit**: Run `git commit -m "..."`.
   - Do not include a `Co-Authored-By` line.
5. **Print result**: Output the commit hash and a summary of the changes.

## Rules

- Do not run tests/type-check/lint. Commit even if there are errors.
- Only the work done in the current window (session) is a commit target. Do not stage changes from other sessions.
- If it is unclear which files are current-session changes, confirm with the user. `git add -A` / `git add .` are forbidden.
- Execute the steps in order without unnecessary confirmation questions.
- Do not stage sensitive files such as `.env`.
