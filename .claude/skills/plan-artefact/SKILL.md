---
name: plan-artefact
description: >
  Defines the schema for implementation plan files written to jira-tasks/<KEY>/plan.md.
  A static specification file with stages, files, acceptance criteria, and PR breakdown for L/XL.
  No code, no stage files, no progress state. Runtime state is tracked in progress.md.
  Use when the planner agent writes or a developer validates a decomposed implementation plan.
---

# Skill: Plan Artifact Format

Schema for saving a decomposed implementation plan as a static specification file.
Written by `planner` agent. Consumed by developers, implementation agents, and `task-reviewer` agent.
Runtime progress is tracked separately in `progress.md` — do not add checkboxes or state to this file.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/plan.md`

No stage files are created — everything is in plan.md.

---

## plan.md schema

```markdown
# Plan: <ISSUE-KEY> — <summary>

## Overview

<One paragraph: what the ticket asks for, which layers are affected, and why.>

## Scope

- **Layers touched:** <e.g. service, repository, grpchandler, config, cmd/main>
- **Risk flags:** <proto change | Redis schema | breaking change | new external dependency | None>
- **Complexity:** S | M | L | XL

## Stages

### Stage 1: <name>
- Depends on: None
- Files: `path/to/file.go` (modify), `path/to/new.go` (create)
- Acceptance: <one verifiable check — e.g. "`go build ./...` passes" or "X behaviour confirmed by reading code">

### Stage 2: <name>
- Depends on: Stage 1
- Files: `path/to/file.go` (modify)
- Acceptance: <verifiable check>

…

## PR breakdown

> Include this section only for **L** or **XL** complexity. Omit entirely for S or M — single PR is assumed.

Each PR must be independently reviewable and mergeable.
PR grouping is driven by risks from design.md: a `proto` or `public-interface` risk always requires its own PR.

### PR 1 — <short name>

- Stages: Stage 1
- Reason: <why these stages are isolated — e.g. "proto change requires separate buf generate and client updates">

### PR 2 — <short name>

- Stages: Stage 2, Stage 3, Stage 4
- Reason: <e.g. "remaining stages have no external impact, reviewable atomically">

## What NOT to touch

<Files, packages, or layers explicitly out of scope. "None" if no restrictions.>

## Blockers

<Decisions that must be made before starting, with owner.
"None" if all ambiguities are resolved.>

- <What decision is needed — who must make it>

## Definition of Done

- All stages complete (tracked in progress.md)
- `go build ./...` passes
- `go vet ./...` passes
- `golangci-lint run ./...` passes
- Tests written for new logic (table-driven, t.Parallel())
- PR description references <ISSUE-KEY>
```

---

## Rules

1. Each stage is a checklist item — no steps, no code, no field names.
2. Files listed in a stage must be the actual files touched — not layer names.
3. Acceptance criterion must be verifiable without running the implementation.
4. Stages must be ordered by layer dependency (lower layers first).
5. Trivial changes (1–2 lines) must be merged into an adjacent stage — no single-line stages.
6. Blockers section must name an owner for each decision. "TBD" is not acceptable.
7. Every stage must declare `Depends on` — write "None" for stages with no prerequisite. Multiple dependencies are comma-separated: `Stage 1, Stage 2`.
8. PR breakdown is mandatory for L/XL and must be omitted for S/M — do not write a placeholder.
9. Any stage touching a `proto` or `public-interface` risk (from design.md) must be in its own PR.
10. Each PR in the breakdown must contain at least one full stage — no partial stages split across PRs.
