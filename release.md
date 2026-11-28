---
description: release — bump, docs update, commit, push, merge develop into main, push main
argument-hint: [patch|minor|major]
---

# /release — develop → main release workflow

Run the full release flow for this repo in one go. Bump type comes from
`$ARGUMENTS` (`patch` | `minor` | `major`); when empty, infer it from the
commits being released.

This command is project-agnostic: it detects the manifest, version
locations, and test runner from the repo instead of assuming any one
language or layout (see "Project detection" below).

## Project detection (do this first, reuse everywhere)

- **Manifest / version source of truth** — pick the first that exists:
  `pyproject.toml` (`version = "..."`), `package.json` (`"version"`),
  `Cargo.toml` (`version = "..."`), `composer.json`, `*.gemspec`,
  `build.gradle(.kts)`, `VERSION` / `version.txt`. This is the canonical
  current version.
- **Extra version locations** — find every other copy of the version so
  they don't drift. Grep the tree for the current version string and for
  `__version__`, `version:`, `"version"` declarations
  (e.g. `git grep -nE '__version__|"version"|^version' -- ':!*.lock'`).
  Record the full list; you'll bump all of them together.
- **Test runner** — pick from the manifest: `pyproject.toml`/`setup.py`
  → `pytest -q`; `package.json` → its `test` script (`npm test` /
  `pnpm test` / `yarn test`); `Cargo.toml` → `cargo test`;
  `go.mod` → `go test ./...`. If no test setup exists, skip the test
  gate and say so in the final report.
- **User-facing docs** — `README.md` plus whatever this repo keeps:
  `CHANGELOG.md`, `FEATURES.md`, and any in-app help / `--help` /
  status-bar / usage strings in source.

## Preconditions (abort with a clear message if violated)

0. Record the branch the command started on
   (`git branch --show-current`) — the flow must end back on it.
1. Current branch must be `develop` and the working tree clean.
   If there are uncommitted session changes, commit them first (follow the
   /commit conventions), then continue.
2. `git fetch origin` — if `origin/develop` has commits not in local
   `develop`, stop and ask the user to pull first.

## Steps

1. **Test gate** — run the detected test runner from the repo root BEFORE
   touching anything. Every test must pass; on any failure stop here and
   report the output — a red tree is not releasable, so no bump happens at
   all. (If no test runner was detected, note it and continue.)

2. **Bump**
   - Decide the new version: read the current one from the manifest;
     use the bump type from `$ARGUMENTS` if given, otherwise infer from
     `git log origin/main..HEAD --oneline` (any `feat:` → minor; only
     `fix:`/`chore:`/`docs:`/`refactor:` → patch; breaking change → ask
     the user before bumping major).
   - Bump every version location found in "Project detection" to the
     identical new version (the manifest plus each extra copy). They must
     all match exactly.
   - While here, verify user-facing changes in
     `git diff origin/main...HEAD --stat` are reflected in the docs found
     above (`README.md` only if install/usage changed; `CHANGELOG.md` /
     `FEATURES.md` and any in-app help/usage strings); fix if missed.

3. **Commit**
   - Re-run the test gate first: step 2 may edit importable source files,
     so validate the exact tree being committed. On failure fix the edits
     and re-run.
   - Stage only the bump + doc files touched above, then:
     `chore: bump version to X.Y.Z`
     (conventional message, no Co-Authored-By line, `git add -A`
     forbidden).

4. **Push** — `git push origin develop`.

5. **Merge into main** —
   ```
   git checkout main
   git merge develop        # fast-forward expected
   ```
   If main has diverged (merge is not a fast-forward), stop and ask the
   user instead of resolving on the spot.

6. **Push main** — `git push origin main`.

7. **Tag (only when needed)** — default is NO tag. Only when the user
   explicitly asks for one (or the repo's existing tags show a consistent
   `vX.Y.Z` convention you should keep): `git tag vX.Y.Z && git push
   origin vX.Y.Z` while still on `main`.

8. **Return to the starting branch** —
   `git checkout <starting branch>` (recorded in precondition 0), then
   report: the new version, the bump commit hash, the merge range
   (`old..new`), whether a tag was created, and confirm both `develop`
   and `main` were pushed.

## Rules

- Never commit directly on `main`; it only moves via the merge in step 5.
- If any step fails midway, stop and report — never force-push or reset.
- On success AND on abort, always end on the branch recorded in
  precondition 0 (check out back if the failure happened on `main`).
- Do not release from a branch other than `develop`.
