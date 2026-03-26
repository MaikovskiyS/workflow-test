---
name: complexity-rules
description: >
  Defines S/M/L/XL complexity criteria for implementation tasks.
  Applied by system-scanner after reading the codebase — estimate must be based on actual findings,
  not on ticket description. Load this skill before producing a complexity estimate.
---

# Skill: Complexity Rules

Criteria for estimating implementation complexity.
Applied by `system-scanner` after scanning the codebase. Based on findings, not ticket description.

---

## Complexity levels

### S — Small

All of the following:
- 1–3 files touched
- Single layer affected (e.g. only service, or only repository)
- No proto or schema changes
- No new interfaces defined
- No new external dependencies
- Existing patterns can be followed exactly

Examples: adding a config field, fixing an error message, adding a single method to an existing service.

---

### M — Medium

One or more of the following:
- 4–7 files touched
- 2 layers affected
- New struct or type introduced (no new interface)
- Minor Redis key addition (no Lua script changes)
- Tests require new mocks but existing mockery setup is used

Examples: adding a new feature to an existing service with repository changes, adding a new gRPC method that calls existing service logic.

---

### L — Large

One or more of the following:
- 8–15 files touched
- 3+ layers affected
- New interface defined
- Proto change required (buf generate, client impact)
- New Lua script or significant Redis key pattern change
- DI wiring changes in `cmd/`
- Requires design review before implementation

Examples: adding a new domain entity with full service/repository/handler stack, changing a public interface used by multiple callers.

---

### XL — Extra Large

One or more of the following:
- 15+ files touched
- Cross-cutting concern affecting multiple subsystems
- Multiple new interfaces defined
- Breaking change to public API
- Significant architectural change
- Multiple proto changes
- Requires splitting into multiple PRs

Examples: replacing an entire subsystem, adding a new integration with an external service, refactoring the session model.

---

## Rules

1. Base the estimate on actual files found during scanning — not on what the ticket says.
2. When in doubt between two levels — choose the higher one.
3. A single proto change automatically makes the ticket at least L.
4. Complexity drives architect skip (S → skip architect) and PR breakdown (L/XL → required).
5. Record the justification in snapshot.md alongside the estimate.
