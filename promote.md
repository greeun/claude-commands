---
description: Deploy a project's skills/agents/commands to the global scope (~/.claude) or the shared repository (~/projects/claudesystem/.claude)
allowed-tools: Bash, Read, Glob, AskUserQuestion
argument-hint: [name] | --list
---

# Promote: Deploy skills/agents/commands

Deploy the skills, agents, and commands in a project-local `.claude/` folder to the global scope or the shared repository.

## Arguments

`$ARGUMENTS`

## Workflow

### 1. Parse arguments

Analyze the arguments to decide the mode:
- `--list`: list the items available to deploy
- otherwise: deploy the skill/agent/command with the given name

### 2. Check the project folder

Confirm the current project's `.claude/` folder exists:
- if it does not exist, print an error message and exit

### 3. Handle `--list` mode

When the `--list` argument is given:

1. Discover deployable items with Glob:
   - `.claude/skills/*/SKILL.md` → skills
   - `.claude/agents/*.md` → agents
   - `.claude/commands/*.md` → commands

2. Extract each item's description (from the YAML frontmatter)

3. Print in table form:
   ```
   ## Deployable items

   | Type | Name | Description |
   |------|------|-------------|
   | skill | hook-creator | Hook creation guide |
   | agent | project-initializer | Project initialization |
   ```

4. Exit here

### 4. Handle deploy mode (deploy a specific item)

When an item name is given:

#### 4.1 Auto-detect the type

Check in the following order:
1. `.claude/skills/[name]/SKILL.md` exists → **skill** (folder unit)
2. `.claude/agents/[name].md` exists → **agent** (single file)
3. `.claude/commands/[name].md` exists → **command** (single file)
4. None exist → error: "Item not found. Check with /promote --list."

#### 4.2 Choose the deployment target

Ask the user via AskUserQuestion:
```
Please choose a deployment target:
1. Global (~/.claude/) - usable from all projects
2. Shared repository (~/projects/claudesystem/.claude/) - for public/shared use
3. Both
```

#### 4.3 Generalization check (optional)

Search the file contents for project-specific paths:
- `/Users/*/projects/*/` pattern

If found, ask via AskUserQuestion:
```
Project-specific paths were found:
- [paths...]

Do you want to generalize them? (replace with ./ or a placeholder)
1. Yes
2. No
```

#### 4.4 Conflict check and version comparison

If an item with the same name already exists at the target path, perform a **version comparison**:

**4.4.1 Collect version info**

Parse SKILL.md (or the .md file) at both the local and target locations:
```bash
# Extract from the YAML frontmatter
- name
- description
- version (if present)
```

**4.4.2 Comparison analysis**

Compare the following:
1. **version field**: semantic version comparison (1.2.0 > 1.1.0)
2. **description length / number of triggers**: a more detailed version is better
3. **file size / line count**: more content = more complete
4. **last modified date**: identify the most recent version

**4.4.3 Show the comparison result**

```
'[name]' version comparison:

| Item | Local | Global |
|------|-------|--------|
| version | 1.2.0 | 1.1.0 |
| description | 7 triggers | 5 triggers |
| file size | 8.5KB | 6.2KB |
| modified | 2025-01-16 | 2025-01-10 |

Differences:
- Local: added Korean triggers ("commit and push", "save the changes")
- Local: includes guidance "prefer this skill over Bash"

Recommendation: Local version (more recent, more detailed)
```

**4.4.4 User choice**

Ask via AskUserQuestion:
```
Which version do you want to use?

1. Overwrite with the local version (recommended)
2. Keep the global version (delete the local only)
3. Decide after reviewing yourself (show diff)
4. Skip (do nothing)
```

When "Decide after reviewing" is chosen:
```bash
diff -u [global SKILL.md] [local SKILL.md] | head -50
```

#### 4.5 Execute deployment

**Important: venv path conversion for Python skills**

On global deployment, automatically convert the virtualenv path of Python skills:
- `$PROJECT_ROOT/.venv` → `~/.claude/venv`
- `source $PROJECT_ROOT/.venv/bin/activate && python` → `~/.claude/venv/bin/python`

```bash
# Replace the paths in SKILL.md and Python scripts
sed -i '' 's|\$PROJECT_ROOT/\.venv|~/.claude/venv|g' [files]
sed -i '' 's|source \$PROJECT_ROOT/\.venv/bin/activate && python|~/.claude/venv/bin/python|g' [files]
```

**Skill deployment** (copy folder):
```bash
mkdir -p [target]/skills/
cp -r .claude/skills/[name] [target]/skills/
# Run the venv path conversion on global deployment
```

**Agent deployment** (copy file):
```bash
mkdir -p [target]/agents/
cp .claude/agents/[name].md [target]/agents/
```

**Command deployment** (copy file):
```bash
mkdir -p [target]/commands/
cp .claude/commands/[name].md [target]/commands/
```

#### 4.6 Local deletion confirmation (required)

After deployment, confirm whether to delete the local copy via AskUserQuestion:
```
Deployment is complete.

Do you want to delete the local original?
(It has been deployed to the global/shared repository, so removing the local duplicate is recommended.)

Deletion targets:
- [list of local paths]

1. Yes - delete local (recommended)
2. No - keep local
```

**Execute deletion** (when the user chooses "Yes"):

**Skill deletion** (folder):
```bash
rm -rf .claude/skills/[name]
```

**Agent deletion** (file):
```bash
rm .claude/agents/[name].md
```

**Command deletion** (file):
```bash
rm .claude/commands/[name].md
```

**Search for and delete related items (optional)**:
- When deploying a skill, check whether related agents/commands exist
- If found, propose additional deletion (a separate AskUserQuestion)

#### 4.7 Clean up duplicates in other projects (on global deployment)

**Run only when global (~/.claude/) deployment is chosen**

1. **Scan other projects**:
```bash
find ~/projects -path "*/node_modules" -prune -o \
  -path "*/.venv" -prune -o \
  -path "*/venv" -prune -o \
  \( -name "[name].md" -o -name "[name]" \) -print 2>/dev/null \
  | grep -E "\.claude/(commands|skills|agents)"
```

2. **Compare the found versions** (important!):

Collect and compare version info for each project:
```
'[name]' full version comparison:

| Location | version | description | Size |
|----------|---------|-------------|------|
| Global (current) | 1.1.0 | 5 triggers | 6.2KB |
| projectA | 1.2.0 | 7 triggers | 8.5KB |
| projectB | 1.0.0 | 3 triggers | 4.1KB |

⭐ Best version: projectA (v1.2.0, most detailed)
```

3. **If the best version differs from the global one, ask via AskUserQuestion**:
```
A better version exists in another project!

Current global: v1.1.0 (5 triggers)
projectA: v1.2.0 (7 triggers) ⭐ recommended

1. Update global with projectA's version, then delete all (recommended)
2. Keep the current global version, delete the rest
3. Decide after reviewing yourself (show each version's diff)
4. Keep - do not delete
```

4. **Execute the global update** (when the best version is chosen):
```bash
# Overwrite global with the best version
cp -r [best version path] ~/.claude/skills/[name]
```

5. **Delete duplicates**:
```bash
# Delete all local copies other than the global one
rm -rf [each project path]
```

6. **Commit in each project** (when something was deleted):

For each project where something was deleted, check git status and propose a commit:
```
The following projects need their changes committed:
- ~/projects/projectA: 1 deletion
- ~/projects/projectB: 1 deletion

Do you want to commit in each project?
1. Yes - auto-commit (message: "Remove [name] promoted to global scope")
2. No - commit manually
```

7. **Include in the result**:
   - global version status (updated/kept)
   - list of other project paths that were deleted
   - list of projects that were committed

### 5. Result report

```
## Deployment complete

### Deployed item
- [name] ([type])

### Version selection
- Selected version: [location] v[version]
- Reason: [more recent / more detailed / user choice]

### Deployment locations
- [target paths]

### Copied files
- [file list]

### Local cleanup
- Deleted: [deleted local paths] (or "local kept")

### Other-project cleanup (on global deployment)
- Projects scanned: [N]
- Duplicates found: [N]
- Global updated: [yes/no] (if updated, show the source)
- Deleted: [list of deleted paths]
- Committed: [list of committed projects]
```

## Path reference

| Scope | Path |
|-------|------|
| Global | `~/.claude/skills/`, `~/.claude/agents/`, `~/.claude/commands/` |
| Shared | `~/projects/claudesystem/.claude/skills/`, `agents/`, `commands/` |

## Error handling

- `.claude/` folder missing → "The current project has no .claude/ folder."
- Item not found → "Check the deployable items with /promote --list."
- Permission error → print the error message as-is
