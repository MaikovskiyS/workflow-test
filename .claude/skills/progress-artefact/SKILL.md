---
name: progress-artefact
description: >
  Defines the schema for implementation progress files written to jira-tasks/<KEY>/progress.md.
  A checklist tracking planning steps and per-stage runtime state.
  Initialised by planner. Updated by implementor and code-reviewer. Read by task-orchestrator for resume.
---

# Skill: Progress Artifact Format

Schema for tracking implementation state as a checklist.
Initialised by `planner`. Updated by `implementor` and `code-reviewer`. Read by `task-orchestrator` for resume.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/progress.md`

---

## Stage status values

| Status text | Checkbox | Set by | Meaning |
|-------------|----------|--------|---------|
| `pending` | `[ ]` | planner | Stage not started |
| `implementing` | `[ ]` | implementor (start of implementation) | In progress — if seen at resume, re-run |
| `implemented (YYYY-MM-DD)` | `[ ]` | implementor (after build checks pass) | Code written and verified |
| `GO (YYYY-MM-DD)` | `[x]` | code-reviewer | Reviewed, no blockers |
| `NEEDS_FIXES (YYYY-MM-DD)` | `[ ]` | code-reviewer | Reviewed, must-fix items remain |

---

## progress.md schema

```markdown
# Progress: <ISSUE-KEY>

## Phase 1 — planning

- [x] jira-reader
- [x] requirements-analyst
- [x] system-scanner
- [x] architect
- [x] planner
- [x] task-reviewer — GO

## Phase 2 — implementation

- [ ] Stage 1: <name> — pending
- [ ] Stage 2: <name> — pending
- [ ] Stage 3: <name> — pending

## Notes

<Any notable events: resume points, pre-existing lint issues discovered, dependency changes.
Write "None" if nothing to record.>
```

---

## Rules

1. Stage names must match exactly the names in plan.md.
2. Dates use ISO format: `YYYY-MM-DD`.
3. A stage is considered complete only when its checkbox is `[x]` (i.e. status `GO`).
4. Status `implementing` must be set before any file edits begin — enables interrupted-run detection.
5. On resume: if a stage shows `implementing`, treat it as `pending` and re-run from the start of that stage.
6. When updating a stage line — replace only that line. Do not touch other lines.
7. Planning steps in Phase 1 are checked off `[x]` when the agent completes successfully.
8. Architect row gets a note if skipped: `- [x] architect — skipped (S complexity)`.
