---
name: system-snapshot-artefact
description: >
  Defines the schema for codebase snapshot files saved to jira-tasks/<KEY>/snapshot.md.
  Records only interfaces, type signatures, constructors, and patterns — no implementation bodies.
  Written by system-scanner. Consumed by architect instead of direct code reading.
---

# Skill: System Snapshot Artifact Format

Schema for saving a focused codebase snapshot as a local artifact.
Written by `system-scanner` agent. Consumed by `architect` agent instead of direct code reading.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/snapshot.md`

---

## Artifact schema

```markdown
# Snapshot: <ISSUE-KEY>

## Complexity estimate

**<S | M | L | XL>** — <one sentence justification based on findings>

---

## Affected layers

<Layers identified as relevant to this ticket:>
- `<layer>` — <why it is relevant>

---

## Existing interfaces

<Interfaces the ticket may need to implement, extend, or depend on.>

### `<InterfaceName>` — `<package path>`

```
type InterfaceName interface {
    MethodName(paramType) returnType
    MethodName(paramType) (returnType, error)
}
```

<One line: what this interface represents and why it is relevant.>

---

## Existing types

<Struct types the ticket will interact with.>

### `<TypeName>` — `<package path>`

```
type TypeName struct {
    FieldName FieldType
    …
}
```

Constructor: `NewTypeName(params) (*TypeName, error)` — <when it returns an error>

<One line: what this type represents and why it is relevant.>

---

## Patterns observed

<Conventions in the affected code that the architect should follow.>

| Pattern | Example location | Description |
|---------|-----------------|-------------|
| Error wrapping | `internal/service/session.go` | `fmt.Errorf("MethodName: %w", err)` |
| Constructor injection | `internal/service/` | All deps passed as interface params |
| <other pattern> | <file> | <description> |

---

## Recent changes (git log)

<Last 5–10 commits touching the affected area.>

- `<hash>` <date>: <commit message>

<Write "None" if no recent changes in the affected area.>
```

---

## Rules

1. Record only declarations — no function bodies, no implementation logic.
2. Interface and struct definitions must be exact (copy from source) — do not paraphrase.
3. Constructor signatures must include parameter types and return types.
4. Patterns section must reference actual file locations — not assumptions.
5. Complexity estimate must be justified by findings, not by ticket description.
6. Separate every section with `---`.
7. Only include types and interfaces that are relevant to the ticket scope.
