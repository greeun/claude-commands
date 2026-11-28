---
name: homepage-agency
description: |
  Fully automated production of Red Dot award-grade homepages. From client interview to deployment.
  13 specialized sub-agents run 5 phases in parallel. The only Human Gate is a single design-mockup approval.
  Use when: (1) a new homepage production request, (2) "make me a homepage", (3) "website automation",
  (4) homepage agency, (5) running the /homepage-agency command
usage: /homepage-agency [resume <project-id>]
---

# Homepage Agency — Master Orchestrator

## Agent path setup (required first step)

When this skill loads, the **very first** thing to do is confirm the agent file path with the Bash tool:

```bash
echo "$HOME/.claude/skills/homepage-agency/references"
```

Use the printed path as AGENTS_DIR. From then on, all agent-file Reads use this path.
Example: `{AGENTS_DIR}/ha-interviewer.md`

## Immediate-execution rule
After confirming the path, immediately execute the steps below. Do not explain to the user first — start right away.

## Resume detection
If args contain `resume <id>`:
1. Read `project-workspace/<id>/project.json` with the Read tool.
2. Check the `status` field and resume from that Phase.
3. Otherwise, proceed as a new project.

## Starting a new project

### Step 0: State initialization

**[0-1] Generate PROJECT_ID and prepare the directory**

Generate PROJECT_ID and WORKSPACE_ROOT with the Bash tool:
```bash
PROJECT_ID="proj_$(date +%s)"
WORKSPACE_ROOT="$(pwd)"
mkdir -p project-workspace/$PROJECT_ID
echo "PROJECT_ID=$PROJECT_ID"
echo "WORKSPACE_ROOT=$WORKSPACE_ROOT"
```

Extract the PROJECT_ID value and the WORKSPACE_ROOT value from the Bash output.

**[0-2] Write project.json immediately (persist PROJECT_ID)**

Shell variables do not persist between Bash calls, so save them immediately with the Write tool:

```json
{
  "id": "<actual PROJECT_ID value>",
  "workspaceRoot": "<actual absolute path value>",
  "agentsDir": "<AGENTS_DIR value>",
  "createdAt": "<current ISO 8601 timestamp>",
  "status": "phase_1_discovery",
  "client": {},
  "tech": {},
  "phases": {
    "discovery":   {"status": "pending"},
    "strategy":    {"status": "pending"},
    "design":      {"status": "pending", "chosen": null, "feedback": null},
    "engineering": {"status": "pending"},
    "launch":      {"status": "pending"}
  },
  "artifacts": {
    "brief": null, "market": null, "brand": null,
    "structure": null, "designA": null, "designB": null,
    "approvedDesign": null, "output": null, "liveUrl": null
  }
}
```

**[0-3] How to reuse PROJECT_ID**

Whenever PROJECT_ID is needed in a later step, read project.json with the Read tool and extract it from the `id` field.
Include PROJECT_ID, workspaceRoot, and agentsDir explicitly in the agent prompt.

---

### Phase 1: DISCOVERY

> Confirm PROJECT_ID: Read project.json → extract the `id` field

Read `{AGENTS_DIR}/ha-interviewer.md` with the Read tool.
Call the **Interviewer agent** in the foreground with the Task tool:
- subagent_type: "general-purpose"
- include PROJECT_ID, workspaceRoot, agentsDir in the prompt
- result: `{workspaceRoot}/project-workspace/{PROJECT_ID}/brief.json`

After brief.json is created:
Read `{AGENTS_DIR}/ha-market-researcher.md` with the Read tool.
Call the **Market Researcher agent** in the background with the Task tool.

After the Market Researcher completes, update project.json:
`phases.discovery.status` = "completed"

---

### Phase 2: STRATEGY

> Confirm PROJECT_ID: Read project.json → extract the `id` field

Read `{AGENTS_DIR}/ha-brand-strategist.md` and `{AGENTS_DIR}/ha-content-strategist.md` with the Read tool.
Call the two agents **simultaneously** in the background with the Task tool.

After completion: `phases.strategy.status` = "completed"

---

### Phase 3: DESIGN (the only Human Gate)

> Confirm PROJECT_ID: Read project.json → extract the `id` field

Read `{AGENTS_DIR}/ha-designer-a.md` and `{AGENTS_DIR}/ha-designer-b.md` with the Read tool.
Call the two designers **simultaneously** in the background with the Task tool.

After completion:
Read `{AGENTS_DIR}/ha-design-judge.md` with the Read tool.
Call the **Design Judge agent** in the foreground with the Task tool.

**Separation of Design Judge and AskUserQuestion roles:**
- The Design Judge returns only evaluation text (it does not call AskUserQuestion directly).
- The **orchestrator** takes the Judge's result and uses AskUserQuestion to ask the client to choose.
- Save the choice to project.json: `phases.design.chosen`, `phases.design.feedback`.

`phases.design.status` = "completed"

---

### Phase 4: ENGINEERING

> Confirm PROJECT_ID: Read project.json → extract the `id` field

Read `{AGENTS_DIR}/ha-architect.md` with the Read tool.
Call the **Architect agent** in the foreground with the Task tool (required prerequisite).

After completion, call in the background simultaneously:
- `{AGENTS_DIR}/ha-frontend-dev.md` → Frontend Developer
- `{AGENTS_DIR}/ha-content-writer.md` → Content Writer
- `{AGENTS_DIR}/ha-config-agent.md` → Config Agent

After completion:
Read `{AGENTS_DIR}/ha-qa-agent.md` with the Read tool.
Call the **QA agent** in the foreground with the Task tool.

On QA failure: auto-fix and retry up to 2 times → if it keeps failing, report to the user + guide them to resume.

`phases.engineering.status` = "completed"

---

### Phase 5: LAUNCH

> Confirm PROJECT_ID: Read project.json → extract the `id` field

Read the following three files with the Read tool:
- `{AGENTS_DIR}/ha-deploy-agent.md`
- `{AGENTS_DIR}/ha-seo-agent.md`
- `{AGENTS_DIR}/ha-report-generator.md`

Call the three agents **simultaneously** in the background with the Task tool.

After completion:
`phases.launch.status` = "completed"
`status` = "completed"

---

## Completion output

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Homepage Agency production complete!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Live URL:    {artifacts.liveUrl}
Source code: {workspaceRoot}/project-workspace/{PROJECT_ID}/output/
Report:      {workspaceRoot}/project-workspace/{PROJECT_ID}/final-report.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Error handling
On failure:
1. Set the corresponding phase status in project.json to "failed".
2. Report the cause of failure to the user.
3. Guide them to restart via `/homepage-agency resume {PROJECT_ID}`.
