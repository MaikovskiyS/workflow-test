# Contributing to [PROJECT_NAME]

<!-- Replace [PROJECT_NAME] with the name of your project.
This document explains how to set up a development environment,
run checks, and submit contributions. -->

## Getting started

<!-- Describe how to fork/clone and set up the repository for development. -->

```bash
# Fork the repository on GitHub, then clone your fork
git clone [YOUR_FORK_URL]
cd [REPOSITORY_DIRECTORY]

# Install dependencies
[DEPENDENCY_INSTALL_COMMAND, e.g. go mod download]

# Verify everything works
[VERIFY_COMMAND, e.g. go build ./... && go test ./...]
```

---

## Development workflow

### Branch naming

Create a branch from `main` following this convention:

```
<type>/<ISSUE-KEY>-<short-description>
```

Types:
- `feat` — new feature
- `fix` — bug fix
- `refactor` — code change without behaviour change
- `chore` — build, tooling, dependency update
- `docs` — documentation only

Example: `feat/KAN-42-add-retry-logic`

### Making changes

1. Create a branch from the latest `main`.
2. Make your changes in the smallest logical increments.
3. Add or update tests for any behaviour that changes.
4. Run all checks locally (see below) before pushing.

---

## Checks

<!-- Document all checks that must pass before a PR is ready for review.
Include exact commands so developers can reproduce CI locally. -->

Run these commands before pushing:

```bash
# Build
[BUILD_COMMAND, e.g. go build ./...]

# Tests
[TEST_COMMAND, e.g. go test ./...]

# Linter
[LINT_COMMAND, e.g. golangci-lint run ./...]

# [Any additional check — e.g. go vet ./...]
[ADDITIONAL_CHECK_COMMAND]
```

All commands must exit with code 0.

---

## Pull requests

### Before opening a PR

- [ ] All checks pass locally.
- [ ] New behaviour is covered by tests.
- [ ] Documentation is updated if applicable.
- [ ] Commit messages are descriptive.

### PR description

Include in the PR description:
- The issue key this PR addresses (e.g. `Closes KAN-42`)
- A brief summary of what changed and why
- Any testing or verification steps a reviewer should perform

### Review process

- At least one approval is required before merging.
- Resolve all review comments before requesting re-review.
- Do not force-push after review has started.

---

## Coding standards

<!-- Document the key conventions for this project.
Refer to external style guides where possible to avoid duplication. -->

- [CODING_STANDARD_1, e.g. Follow Effective Go: https://go.dev/doc/effective_go]
- [CODING_STANDARD_2, e.g. Use table-driven tests with t.Parallel()]
- [CODING_STANDARD_3, e.g. Wrap errors with fmt.Errorf("context: %w", err)]

---

## Reporting issues

<!-- Explain how to report bugs, request features, or ask questions. -->

- Use [GitHub Issues]([REPO_URL]/issues) to report bugs or request features.
- Before opening an issue, search existing issues to avoid duplicates.
- For bugs: include steps to reproduce, expected behaviour, and actual behaviour.
- For features: describe the problem you are trying to solve, not just the solution.

---

## Adapting this template

<!-- Service, library, and tool repositories all use this template without major modifications.
Adjust the "Checks" section to match the actual commands for your project.
Remove sections that do not apply (e.g. remove "Reporting issues" for internal-only projects). -->
