---
name: scope-boundary
description: >
  Defines scope enforcement rules for implementation stages.
  Shared expertise for implementor (what not to touch) and code-reviewer (what to flag).
  Load before writing or reviewing any stage to ensure consistent scope enforcement.
---

# Skill: Scope Boundary Rules

Rules that define what is in and out of scope for a single implementation stage.
Loaded by `implementor` before writing code and by `code-reviewer` before categorising issues.

---

## In scope

- Files explicitly listed in the stage's `Files:` section in plan.md
- Imports required by new code in those files
- Errors introduced by this stage's changes (fix them)

---

## Out of scope — do not touch

| Category | Rule |
|----------|------|
| Pre-existing issues | Linter warnings, style issues, or bugs in code not written for this ticket — note them, do not fix |
| Adjacent code | Functions, types, or files near the changed area but not in the stage file list |
| Future stages | Files listed in later plan stages — even if the current change logically implies them |
| Generated files | `*.pb.go`, `go.sum`, mock files (unless mockery is explicitly in the stage) |
| Refactoring | Do not clean up, rename, or reorganise anything beyond what the stage requires |

---

## For implementor

Before writing any line: verify the file is in the stage's `Files:` list.
If a necessary change is in a file not listed — stop and report it as a scope gap, do not silently expand.

## For code-reviewer

Pre-existing issues found during build checks: record separately under `### Pre-existing issues` in the review artifact — never categorise as must-fix or should-fix for this stage.

A change to a file outside the stage's `Files:` list is always must-fix (scope violation), regardless of whether the change is correct.

---

## Mechanical fix categories

Issues that `fix-handler` is authorised to correct automatically:

| Category | Example |
|----------|---------|
| Error not wrapped | `return err` → `return fmt.Errorf("OpName: %w", err)` |
| Missing `t.Parallel()` | Add `t.Parallel()` to test function or `t.Run` block |
| Wrong testify argument order | `assert.Equal(t, got, want)` → `assert.Equal(t, want, got)` |
| Unused import | Remove the import line |
| `require` vs `assert` misuse | Fatal assertion using `assert` → change to `require` |

Issues NOT handled by fix-handler (require implementor re-run):
- Wrong business logic
- Missing interface implementation
- Design contract violation
- Missing test for exported function
- Incorrect algorithm or data structure
