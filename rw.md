---
description: rw — merge the current worktree branch into its base branch, remove the worktree and branch, tidy this work's memory entries, then mark the session done (ast). Use when the user says "머지, 워크트리 정리", "브랜치, 워크트리 정리", "병합하고 정리", "develop에 병합해줘", "마무리해줘".
argument-hint: "[base-branch] [--squash] [--pr] [--no-push] [--keep-branch]"
---

# /rw — merge & remove worktree

Finish the work of the current session: merge the worktree branch into the
base branch, then clean up the worktree and the branch.

Arguments: `$ARGUMENTS`

- `base-branch`: branch to merge into. When empty, detect it (see step 2).
- `--squash`: merge with `--squash` and create a single commit.
- `--pr`: push the branch and open a pull request instead of merging locally.
- `--no-push`: do not push the base branch after merging.
- `--keep-branch`: remove the worktree but keep the local branch.

## Steps

1. **Verify the environment**
   - Run `git rev-parse --show-toplevel` and `git worktree list`.
   - Confirm the current directory is a linked worktree (not the main
     worktree). If it is the main worktree, stop and tell the user this
     command only runs inside a worktree.
   - Record: worktree path, current branch, main worktree path.

2. **Detect the base branch**
   - Use `$ARGUMENTS` when given.
   - Otherwise use the branch checked out in the main worktree, unless it is
     `main` or `master`; then use `develop` if it exists.
   - If the base is `main` or `master` (given or detected), or no base is
     found, stop and report it. Merging into `main` happens only in `/release`.
   - State the detected base branch to the user before proceeding.

3. **Check for uncommitted changes**
   - Run `git status --porcelain`.
   - If there are changes, run the `/commit` workflow first. If the user
     declines, stop.

4. **Pick the merge method** (no question in the normal case)
   - `--squash` → `squash`; `--pr` → `PR`; otherwise `merge` (`--no-ff`).
   - Do NOT ask the user which method to use. The default is `merge`, and
     the flags exist precisely so the user can choose otherwise up front.
   - Only ask when the run is actually blocked (see Rules): a merge conflict,
     a failed fast-forward, a dirty worktree the user has not committed, or a
     worktree that needs `--force` to remove.

5. **Update the base branch**
   - In the main worktree: `git fetch origin` and `git pull --ff-only`
     on the base branch. If the fast-forward fails, report it and stop.

6. **Merge**
   - `merge`: in the main worktree run `git merge --no-ff <branch>`.
   - `squash`: run `git merge --squash <branch>` then commit with a message
     that summarizes the branch's commits.
   - `PR`: `git push -u origin <branch>` then `gh pr create --base <base>
     --fill`. Print the PR URL. Do not remove the branch in step 8.
   - On a merge conflict: do not resolve it automatically. Print the
     conflicting files, leave the merge in progress, and stop.

7. **Push** (skip with `--no-push` or the `PR` method)
   - `git push origin <base>`.

8. **Clean up**
   - Leave the worktree directory first (`cd` to the main worktree, or use
     the ExitWorktree tool if available).
   - `git worktree remove <worktree-path>`. Use `--force` only after
     confirming with the user.
   - Unless `--keep-branch` or the `PR` method: `git branch -d <branch>`.
     If a remote branch exists and was merged, run
     `git push origin --delete <branch>`.
   - `git worktree prune`.

9. **Print result**
   - Base branch and merge commit hash (or PR URL).
   - Removed worktree path and branch name.
   - Output of `git worktree list` and `git status --short` for the base
     branch.

10. **Tidy memory** (global CLAUDE.md 「메모리 관리」)
    - Run only after the merge and cleanup succeeded (skip for `--pr`: the
      work is not merged yet).
    - Open `MEMORY.md` in the auto-memory directory and find entries that
      point to THIS session's work (same branch, feature, or plan).
    - In those files, delete progress state, remaining-work lists, and
      "waiting / not yet" statements that this merge resolved. Keep only
      conventions, pitfalls, and decision rationale that stay useful.
      Delete a file (and its `MEMORY.md` line) when nothing durable remains.
    - Do not record completion history or verification numbers.
    - Touch no entry about other work. If nothing matches, say so in one line.

11. **Mark the session done** (equivalent of the `done!` prompt hook)
    - Run this only after every step above succeeded. If any step stopped
      early (conflict, failed fast-forward, declined commit), skip it.
    - The session is still "working" while this command runs, so `--force`
      is required:
      ```bash
      command ast done --force "$CLAUDE_CODE_SESSION_ID"
      ```
    - Use `command ast` (not the shell alias, which opens the TUI). If `ast`
      is not installed or the variable is empty, print a notice and skip;
      never fail the command because of this step.

## Rules

- Never run `git push --force`, `git reset --hard`, or `git checkout -- .`.
- Never merge into `main` or `master`, and open no pull request against them.
- Never delete a branch that is not fully merged (`git branch -D` is
  forbidden without explicit user approval).
- Do not run tests or lint here; that is the job of `/release` or the
  session itself.
- When nothing blocks the run (clean worktree, base fast-forwards, merge
  applies cleanly, worktree removes without `--force`), run every step
  through to the end without asking anything. Do not ask to confirm the
  base branch, the merge method, the push, or the cleanup.
- Ask only when a step is genuinely blocked: uncommitted changes (offer
  `/commit`), a merge conflict, a failed fast-forward, or a worktree that
  needs `--force`. Then stop and report; never guess past the block.
