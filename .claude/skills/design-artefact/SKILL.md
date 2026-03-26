---
name: design-artefact
description: >
  Defines the schema for technical design files saved to jira-tasks/<KEY>/design.md.
  Describes affected components with responsibilities and layer placement (no code, no file paths),
  inter-component dependencies, design decisions with rationale, risks, invariants, and open questions.
  Written by architect. Consumed by planner and task-reviewer.
---

# Skill: Design Artifact Format

Schema for saving a technical design as a local artifact.
Written by `architect` agent. Consumed by `planner` and `task-reviewer` agents.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/design.md`

---

## Artifact schema

```markdown
# Design: <ISSUE-KEY>

## Affected components

Describes every component that is created, extended, or reused as a dependency.
No file paths. No method signatures. One responsibility per row.

| Component | Layer | Status | Responsibility |
|-----------|-------|--------|----------------|
| `ComponentName` | service / repository / handler / pkg | created / extended / reused | one sentence — what it does |

<Rows for all components involved. "reused" means consumed as a dependency without modification.>

---

## Dependencies

Lists directed dependencies between components introduced or changed by this ticket.
Used by planner to determine stage ordering.

| From | To | Why |
|------|----|-----|
| `ComponentA` | `ComponentB` | reason A needs B |

<Write "None" if no new cross-component dependencies are introduced.>

---

## Design decisions

| Decision | Chosen | Rejected | Reason |
|----------|--------|----------|--------|
| <what was decided> | <chosen approach> | <alternative considered> | <why chosen wins> |

<At least one row required. If only one option was viable — state why alternatives were not considered.>

---

## Risks

Flags that must be resolved or explicitly accepted before implementation starts.

| Risk | Kind | Impact |
|------|------|--------|
| <what could go wrong or requires special care> | proto / redis-key / public-interface / new-dep / schema | <who or what is affected> |

<Write "None" if no risks identified. Kind values: proto (buf generate required, clients affected),
redis-key (new key pattern, check Lua conflicts), public-interface (all callers must be updated),
new-dep (must be discussed before adding), schema (DB or proto schema change).>

---

## Invariants

Conditions that must hold — violations are bugs:
- <specific, checkable invariant>

<Write "None" if no invariants beyond standard project conventions.>

---

## Open questions

Design decisions that cannot be made without a product or infrastructure decision:
- <question — what needs to be decided and by whom>

<Write "None" if all design decisions are resolved.>

---

## What NOT to do

- <anti-pattern specific to this task> — <reason>
```

---

## Rules

1. No file paths anywhere in the artifact — where code lives is an implementation decision.
2. No method signatures, constructor parameters, or Go syntax anywhere in the artifact.
3. Every component in "Affected components" must map to at least one requirement.
4. "Dependencies" must reflect all new cross-component dependencies — planner uses this to order stages.
5. Design decisions table must have at least one row.
6. Invariants must be specific and checkable — not vague ("must be fast", "should be correct").
7. Risks section is mandatory — if no risks, write "None" explicitly.
8. Open questions are blockers — if any exist, architect must report them before planner proceeds.
9. Separate every section with `---`.
