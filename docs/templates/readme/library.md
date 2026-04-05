# [LIBRARY_NAME]

<!-- Replace [LIBRARY_NAME] with the name of your library, e.g. "go-retry" -->

## Overview

<!-- Describe what problem this library solves, who should use it, and what it is NOT.
Example: "go-retry provides a simple, configurable retry mechanism for Go functions with support for exponential backoff and jitter." -->

[SHORT_DESCRIPTION]

**Language:** [e.g. Go 1.22]
**Module path:** `[MODULE_PATH, e.g. github.com/org/library-name]`
**License:** [LICENSE, e.g. MIT]
**Status:** [Stable | Beta | Experimental]

---

## Installation

<!-- Show the exact command to add this library to a Go project (or equivalent for other languages).
Include version pinning instructions. -->

```bash
go get [MODULE_PATH]@[VERSION]
```

### Requirements

- [Prerequisite, e.g. Go >= 1.21]

---

## Usage

<!-- Provide a minimal, working code example that demonstrates the primary use case.
Prefer self-contained examples that compile without extra setup. -->

### Quick start

```go
import "[MODULE_PATH]"

// [USAGE_EXAMPLE]
// Replace this block with a real, compilable example showing the most common use case.
```

### Common patterns

<!-- Add 2–3 additional examples for common scenarios.
Each example should be concise and focused on one feature. -->

#### [Pattern 1 — e.g. With options]

```go
// [EXAMPLE_CODE]
```

#### [Pattern 2 — e.g. Error handling]

```go
// [EXAMPLE_CODE]
```

---

## Configuration

<!-- Document all options, constructors, or configuration structs.
For Go: list exported types and their fields.
For config structs, include field name, type, description, and default. -->

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `[OptionName]` | `[type]` | [What it controls] | [default] |

---

## API Reference

<!-- Summarise the public API: exported functions, types, and methods.
Keep it brief — link to generated godoc if available. -->

### `[FunctionName](params) returnType`

<!-- Describe what this function does, its parameters, and return values. -->

[DESCRIPTION]

<!-- Repeat for each exported symbol that a user of the library will interact with. -->

---

## Contributing

<!-- Explain how to contribute: run tests, style guide, PR process. -->

### Development setup

```bash
# Clone the repository
git clone [REPO_URL]
cd [LIBRARY_DIRECTORY]

# Run tests
[TEST_COMMAND, e.g. go test ./...]

# Run linter
[LINT_COMMAND, e.g. golangci-lint run ./...]
```

### Submitting changes

- Open an issue before starting significant work.
- Follow branch naming: `<type>/<ISSUE-KEY>-<short-description>`.
- Add or update tests for any changed behaviour.
- All CI checks must pass before review.

---

## Changelog

<!-- Record notable changes per release using [Keep a Changelog](https://keepachangelog.com/) format.
Sections: Added, Changed, Deprecated, Removed, Fixed, Security. -->

### [Unreleased]

- [No changes yet]

### [1.0.0] — [YYYY-MM-DD]

#### Added
- Initial release

<!-- Add new entries at the top under [Unreleased]. Move to a versioned section on release. -->
