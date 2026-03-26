---
name: code-review-artefact
description: >
  Defines the schema for the single code review file saved to jira-tasks/<KEY>/code-review.md.
  All stage reviews are appended as sections to this one file.
  Records build/vet/test/lint results, design compliance, acceptance criteria, and categorised issues.
  Produces a GO / NEEDS_FIXES verdict per stage.
  Use when writing or validating a review produced by the code-reviewer agent.
---

# Skill: Code Review Artifact Format

Schema for saving all stage code reviews into a single accumulating file.
Written by `code-reviewer` agent (one section per stage, appended). Consumed by `fix-handler` and developers.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/code-review.md`

One file per ticket. Each stage review is a new `## Stage N` section appended to the file.
If the file does not exist — create it with the header first, then append the stage section.

---

## File header (written once on first review)

```markdown
# Code Review: <ISSUE-KEY>
```

---

## Per-stage section schema (appended for each reviewed stage)

```markdown
---

## Stage <N>: <stage name>

**Verdict: GO | NEEDS_FIXES**
**Date: <YYYY-MM-DD>**

### Build checks

| Check | Status | Output |
|-------|--------|--------|
| `go build ./...` | ✓ / ✗ | <first error line or "clean"> |
| `go vet ./...` | ✓ / ✗ | <first error line or "clean"> |
| `go test ./...` | ✓ / ✗ | <first failing test or "clean"> |
| `golangci-lint run ./...` | ✓ / ✗ | <first error line or "clean"> |

### Acceptance criteria

| Criterion | Status | Notes |
|-----------|--------|-------|
| <criterion text from plan.md> | ✓ / ✗ | <optional note> |

### Design compliance

| Component | Check | Status | Notes |
|-----------|-------|--------|-------|
| <component name> | <what was verified> | ✓ / ✗ / N/A | <note> |

<Write "N/A — no design.md" if design artifact does not exist.>

### Issues

**Must fix:**
- `path/to/file.go:line` [mechanical | non-mechanical]: <what is wrong and why it must be fixed>

**Should fix:**
- `path/to/file.go:line`: <what could be improved>

<Write "None" for either section if no issues of that severity.>

### Pre-existing issues

<Issues found in code not written for this stage. Never categorise as must-fix or should-fix.>
- `path/to/file.go:line`: <description>

<Write "None" if no pre-existing issues found.>
```

---

## Rules

1. Verdict is GO only if: all build checks pass, all acceptance criteria met, no must-fix issues.
2. Must-fix issues are: build failures, linter errors, missing tests, contract violations, acceptance criterion not met.
3. Should-fix issues are: style concerns, minor improvements that do not affect correctness.
4. Issues must reference exact file and line number — no vague feedback.
5. Acceptance criteria are taken verbatim from plan.md — do not paraphrase.
6. Each must-fix item must be tagged `[mechanical]` or `[non-mechanical]`.
7. Mechanical fixes: error wrapping, t.Parallel(), testify arg order, unused imports, assert→require.
8. Non-mechanical fixes: logic errors, missing tests, design violations, build failures.
9. Separate every stage section from the previous with `---`.
10. Pre-existing issues go in their own subsection — never in must-fix or should-fix.
