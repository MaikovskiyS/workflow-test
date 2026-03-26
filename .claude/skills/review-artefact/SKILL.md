---
name: review-artefact
description: >
  Defines the schema for plan readiness review files saved to jira-tasks/<KEY>/task-review.md.
  Checks contracts, blocker resolution, design sufficiency, and plan completeness.
  Produces a GO / NO-GO verdict on whether a developer can start implementation.
  Use when writing or validating a review produced by the task-reviewer agent.
---

# Skill: Review Artifact Format

Schema for saving a task readiness review as a local artifact.
Written by `task-reviewer` agent. Consumed by developers and implementation agents.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/task-review.md`

---

## Artifact schema

```markdown
# Review: <ISSUE-KEY>

## Verdict

**GO | NO-GO**

<One sentence: why GO, or what must be resolved for NO-GO.>

---

## External contracts

| Contract | Status | Notes |
|----------|--------|-------|
| <API / schema / service name> | defined / partial / missing | <where documented or what is missing> |

<Write "None" if ticket has no external dependencies.>

---

## Blocker resolution

| Blocker | Status | Where addressed |
|---------|--------|-----------------|
| <blocker from requirements or overview> | resolved / deferred / ignored | <artifact and section> |

<Write "None" if no blockers in requirements.>

---

## Design sufficiency

| Check | Status | Notes |
|-------|--------|-------|
| All new components have responsibility and layer defined | ✓ / ✗ / N/A | |
| Dependencies section covers relationships needed for stage ordering | ✓ / ✗ / N/A | |
| All identified risks listed and mitigated or accepted | ✓ / ✗ / N/A | |
| Design decisions documented with rationale | ✓ / ✗ / N/A | |
| Open questions resolved or explicitly non-blocking | ✓ / ✗ / N/A | |

---

## Plan completeness

| Check | Status | Notes |
|-------|--------|-------|
| All requirements from requirements.md covered | ✓ / ✗ | |
| Stage sequence respects layer dependencies | ✓ / ✗ | |
| Stage ordering consistent with design.md Dependencies | ✓ / ✗ / N/A | |
| Each stage lists concrete files | ✓ / ✗ | |
| Each stage has a verifiable acceptance criterion | ✓ / ✗ | |
| Blockers in plan.md have named owners | ✓ / ✗ / N/A | |
| PR breakdown present for L/XL, absent for S/M | ✓ / ✗ / N/A | |
| proto/public-interface risk stages isolated in own PR | ✓ / ✗ / N/A | |

---

## Open items

<All unresolved decisions from design.md and plan.md, with the stage at which each becomes blocking.>

| Item | Source | Owner | Resolve before |
|------|--------|-------|----------------|
| <decision or question> | `design.md` § <section> / `plan.md` § Blockers | <who must decide> | Stage N / PR merge |

<Write "None" if all decisions are resolved.>

---

## Issues

### Critical (block implementation start)

- `<artifact>` § <Section>: <what is missing or unresolved and why it blocks start>

### Warnings (should address before PR)

- `<artifact>` § <Section>: <what could be improved>

<Write "None" for either section if no issues of that severity.>
```

---

## Rules

1. Verdict is GO only if: no critical issues, no unresolved blockers, no missing external contracts.
2. Critical issues are those that would block a developer from starting without asking questions.
3. Warnings are issues that reduce quality but do not prevent starting.
4. Issues must reference exact artifact and section — no vague feedback.
5. A single unresolved blocker or missing contract is sufficient for NO-GO.
6. Separate every section with `---`.
7. Do not evaluate solution correctness — only planning completeness.
