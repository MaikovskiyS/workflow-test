# Plan: KAN-11 — README and docs/ template creation

## Overview

This ticket requires creating reusable, standardised documentation templates for three repository types (service, library, tool). Templates include README.md files and a docs/ folder structure with individual documentation pages. All output is static markdown — no code changes, no external dependencies. The task is self-contained within a new `docs/templates/` directory.

## Scope

- **Layers touched:** documentation (`docs/templates/`)
- **Risk flags:** None
- **Complexity:** S

## Stages

### Stage 1: README templates for all three repository types
- Depends on: None
- Files: `docs/templates/readme/service.md` (create), `docs/templates/readme/library.md` (create), `docs/templates/readme/tool.md` (create)
- Acceptance: All three files exist; each contains sections — overview, installation, usage, configuration, contributing, changelog; each contains placeholder markers (e.g. `[PROJECT_NAME]`) and inline instructions explaining what to fill in.

### Stage 2: docs/ folder structure templates
- Depends on: Stage 1
- Files: `docs/templates/docs/architecture.md` (create), `docs/templates/docs/configuration.md` (create), `docs/templates/docs/contributing.md` (create), `docs/templates/docs/changelog.md` (create)
- Acceptance: All four files exist; each file contains a clear section structure with placeholders and adaptation instructions for service/library/tool context.

### Stage 3: Template usage guide (index)
- Depends on: Stage 2
- Files: `docs/templates/README.md` (create)
- Acceptance: File exists; it lists all available templates with brief descriptions and instructions on how to copy and use them in a new project.

## What NOT to touch

- `README.md` (root) — out of scope; existing stub is not part of this ticket
- Any source code files — documentation-only task
- `.claude/`, `agents-docs/`, `task-creator/` — tooling directories, not in scope

## Blockers

None

## Definition of Done

- All stages complete (tracked in progress.md)
- README.md templates exist for service, library, and tool repository types
- All README templates contain mandatory sections: overview, installation, usage, configuration, contributing, changelog
- docs/ folder template exists with: architecture, configuration, contributing, changelog documents
- All templates contain placeholders with descriptive instructions
- Template usage guide (index) exists at `docs/templates/README.md`
- PR description references KAN-11
