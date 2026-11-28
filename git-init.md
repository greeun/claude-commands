---
description: Analyze the project, write README (en/ko), create a GitHub repository, then commit & push
---

# /git-init

Workflow that analyzes the current project, writes a README for GitHub, creates a repository, and pushes.

## Steps

1. **Analyze project**: Analyze the current directory's structure, code, and config files (package.json, pyproject.toml, Cargo.toml, go.mod, etc.) to determine the project's purpose, tech stack, and installation/usage.
2. **Write README**:
   - `README.md` — write the English version.
   - `README.ko.md` — write the Korean version.
   - Sections to include: project title, description, key features, tech stack, installation, usage, license.
   - Include a language-switch link at the top of each README (English | 한국어).
3. **Git init**: If there is no `.git` directory, run `git init`.
4. **Create GitHub repository**: Run `gh repo create greeun/<repo-name> --public --source=. --remote=origin`.
   - Use the current directory name as `<repo-name>`. Confirm with the user before proceeding.
   - If an origin remote already exists, skip the repository creation step.
   - If the repository already exists, only set up the remote.
5. **Commit & Push**:
   - Stage all files: `git add -A`.
   - Commit: `git commit -m "Initial commit"` (or `Add README` if a commit already exists).
   - Push: `git push -u origin main` (or the current branch).

## Rules

- Always confirm the repository name with the user before proceeding.
- Check whether sensitive files such as `.env` and secret files are included in `.gitignore`. If not, warn the user.
- First verify that the `gh` CLI is authenticated. If unauthenticated, guide the user to `gh auth login`.
- Write README content based on actual code analysis. No guessing or false information.
- Show the commit contents to the user and get confirmation before pushing.
