# Requirements: KAN-11

## Functional requirements

1. The system must provide a README.md template for **service** repositories, containing sections: overview, installation, usage, configuration, contributing, changelog.
2. The system must provide a README.md template for **library** repositories, containing sections: overview, installation, usage, configuration, contributing, changelog.
3. The system must provide a README.md template for **tool** repositories, containing sections: overview, installation, usage, configuration, contributing, changelog.
4. Each README.md template must contain placeholder markers and inline instructions explaining what content should replace each placeholder.
5. The system must provide a `docs/` folder structure template with documentation files covering: architecture overview, API reference (where applicable), configuration guide, contributing guide, and changelog.
6. The `docs/` template structure must be usable across all three repository types (service, library, tool) with type-specific guidance notes where content differs.
7. Each template file must include a header comment or section explaining how to adapt it to a specific project.
8. All templates must be stored in a location that makes them easy to copy into a new repository.

---

## Definition of Done

- README.md templates exist for all three repository types: service, library, tool.
- Each template covers all mandatory sections: overview, installation, usage, configuration, contributing, changelog.
- A `docs/` folder template structure exists with at least: architecture, configuration, contributing, and changelog documents.
- All templates contain placeholders with descriptive instructions (e.g., `[PROJECT_NAME]`, `<!-- Describe your service here -->`).
- Templates have been reviewed and accepted by Стас Майковский.

---

## Out of scope

- Filling templates with content specific to any existing project — reason: per ticket definition, only reusable templates are in scope, not project-specific documentation.
- Automatic documentation generation from code (e.g., godoc, sphinx) — reason: explicitly excluded in ticket description.
- CI/CD pipeline documentation sections — reason: not mentioned in ticket requirements; assumed out of scope unless stakeholder specifies otherwise.

---

## Clarifications

| Question | Answer | Impact |
|----------|--------|--------|
| Should templates include CI/CD pipeline documentation sections? | Assumed NO — not mentioned in ticket scope | CI/CD sections are excluded from templates |
| What markdown style guide should be followed? | Assumed: standard GitHub-flavored Markdown (GFM) | Templates use GFM syntax (fenced code blocks, checkboxes, tables) |
| Are there tooling requirements for documentation generation or validation? | Assumed NO — plain markdown files only | Templates are static .md files, no tooling required |
| Should templates include version management strategies in changelog section? | Assumed: minimal — Keep a Changelog format reference only | Changelog section includes a brief note on Keep a Changelog convention |
| What's the expected timeline for team review? | Not specified — non-blocking; delivery triggers review | No deadline impact on implementation |

---

## Blockers

None

