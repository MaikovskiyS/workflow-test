# Architecture: [PROJECT_NAME]

<!-- Replace [PROJECT_NAME] with the name of your project.
This document describes the high-level architecture of the project.
Adapt sections marked with "service" / "library" / "tool" notes to your repository type. -->

## Overview

<!-- Describe the overall architecture in 2–4 sentences.
What is the system's purpose? What are its main architectural goals?
For a SERVICE: describe how it fits into the broader platform.
For a LIBRARY: describe its design philosophy and intended usage pattern.
For a TOOL: describe what it automates and how it is invoked. -->

[ARCHITECTURE_OVERVIEW]

---

## Components

<!-- List the main components (packages, layers, subsystems) and describe their responsibilities.
Each component entry should answer: what does it do, and what does it NOT do.

For a SERVICE: use layers such as handler/transport, service/business-logic, repository/storage.
For a LIBRARY: describe exported packages and internal helpers.
For a TOOL: describe CLI entry point, processing pipeline, output stages. -->

### [Component 1 — e.g. Handler / CLI]

**Responsibility:** [What this component is responsible for]
**Location:** `[package path or directory]`
**Depends on:** [Component 2]

### [Component 2 — e.g. Service / Core]

**Responsibility:** [What this component is responsible for]
**Location:** `[package path or directory]`
**Depends on:** [Component 3]

### [Component 3 — e.g. Repository / Storage / Output]

**Responsibility:** [What this component is responsible for]
**Location:** `[package path or directory]`
**Depends on:** None

<!-- Add or remove components as needed. Keep the dependency direction clear: top → bottom. -->

---

## Data flow

<!-- Describe how data moves through the system, from input to output.
Use a numbered list or a text-based diagram.

For a SERVICE: trace a typical request from client → handler → service → repository → response.
For a LIBRARY: show how a caller invokes the library and what is returned.
For a TOOL: trace CLI invocation → parsing → processing → output. -->

```
[Step 1] → [Step 2] → [Step 3] → [Output]
```

[DESCRIPTION_OF_DATA_FLOW]

---

## External dependencies

<!-- List external systems, services, or libraries this project depends on.
For each, describe the integration point and protocol. -->

| Dependency | Type | Purpose | Protocol/Interface |
|------------|------|---------|-------------------|
| [Dependency 1] | [database / API / library / tool] | [Why it is needed] | [REST / gRPC / SDK / CLI] |

<!-- Write "None" if there are no external dependencies. -->

---

## Key design decisions

<!-- Document decisions that shaped the architecture and explain why alternatives were rejected.
This section is most valuable for non-obvious choices. -->

### [Decision 1 — e.g. Why PostgreSQL over Redis]

**Decision:** [What was decided]
**Rationale:** [Why this approach was chosen]
**Alternatives considered:** [What else was evaluated and why it was not chosen]

<!-- Add one entry per significant decision. Remove this section if no notable decisions exist. -->

---

## Constraints and trade-offs

<!-- List known limitations, trade-offs, or areas of technical debt that affect the architecture.
This helps future maintainers understand why the system looks the way it does. -->

- [Constraint 1 — e.g. "Does not support horizontal scaling without sticky sessions — accepted for initial release"]
- [Constraint 2 — e.g. "No caching layer — acceptable given current throughput requirements"]

<!-- Write "None" if no notable constraints. -->

---

## Adapting this template

<!-- Service repositories: fill all sections; pay special attention to Data flow and External dependencies.
Library repositories: focus on Components (packages) and Key design decisions; remove External dependencies if not applicable.
Tool repositories: focus on Data flow (CLI pipeline) and Constraints; remove Components if the tool is simple. -->
