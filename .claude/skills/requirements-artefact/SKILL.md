---
name: requirements-artefact
description: >
  Defines the schema for requirements files saved to jira-tasks/<KEY>/requirements.md.
  Contains only textual analysis of the ticket — no code context, no complexity estimates.
  Written by requirements-analyst. Consumed by system-scanner and architect.
---

# Skill: Requirements Artifact Format

Schema for saving clarified requirements as a local artifact.
Written by `requirements-analyst` agent. Consumed by `system-scanner` and `architect` agents.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/requirements.md`

---

## Artifact schema

```markdown
# Requirements: <ISSUE-KEY>

## Functional requirements

<Numbered list of what the system must do. Each item is a testable statement.>

1. <The system must ...>
2. <The system must ...>

---

## Definition of Done

<How to verify the ticket is complete. Taken from the ticket or clarified with the user.>

- <verifiable condition>
- <verifiable condition>

---

## Out of scope

<What explicitly must NOT be done as part of this ticket.>

- <item> — <reason it is excluded>

<Write "None" if nothing is explicitly excluded.>

---

## Clarifications

<Questions asked and answers received during analysis. One row per clarification.>

| Question | Answer | Impact |
|----------|--------|--------|
| <what was unclear> | <answer from user or ticket> | <how it affects requirements> |

<Write "None" if no clarifications were needed.>

---

## Blockers

<External dependencies that must be resolved before implementation can start.>

- <What is needed> — owner: <who>, blocks: <what it prevents>

<Write "None" if no blockers.>
```

---

## Rules

1. Requirements must be functional — describe behaviour, not implementation.
2. Each requirement must be independently testable.
3. Out of scope must have a reason — do not list items without explaining why they are excluded.
4. Clarifications must record both the question and the answer — not just the conclusion.
5. Blockers must name an owner — "TBD" is not acceptable.
6. Separate every section with `---`.
7. Do not include code, file paths, or technical implementation details.
