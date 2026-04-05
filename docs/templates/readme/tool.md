# [TOOL_NAME]

<!-- Replace [TOOL_NAME] with the name of your CLI tool or utility, e.g. "db-migrator" -->

## Overview

<!-- Describe what this tool does, when to use it, and what it is NOT.
Example: "db-migrator is a CLI tool for applying and rolling back database schema migrations in PostgreSQL environments." -->

[SHORT_DESCRIPTION]

**Language/Runtime:** [e.g. Go 1.22]
**Platform:** [e.g. Linux, macOS, Windows]
**Status:** [Stable | Beta | Experimental]

---

## Installation

<!-- Provide all supported installation methods.
Include pre-built binary download, package manager, and build-from-source instructions. -->

### Pre-built binary

```bash
# Download the latest release binary
[DOWNLOAD_COMMAND, e.g. curl -L https://github.com/org/tool/releases/latest/download/tool-linux-amd64 -o tool]
chmod +x [BINARY_NAME]
sudo mv [BINARY_NAME] /usr/local/bin/
```

### Build from source

```bash
git clone [REPO_URL]
cd [TOOL_DIRECTORY]
go build -o [BINARY_NAME] ./cmd/[TOOL_NAME]
```

### Requirements

- [Prerequisite, e.g. Go >= 1.22 (build from source only)]

---

## Usage

<!-- Show the primary command invocation with the most common flags.
Then document all commands and flags in a structured way. -->

### Basic usage

```bash
[BINARY_NAME] [COMMAND] [FLAGS]
```

### Commands

<!-- List each subcommand with a short description.
If the tool has no subcommands, document the flags directly. -->

| Command | Description |
|---------|-------------|
| `[command-1]` | [What it does] |
| `[command-2]` | [What it does] |

### Flags

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--[flag-1]` | `-[f]` | [What it controls] | [default] |
| `--[flag-2]` | `-[g]` | [What it controls] | [default] |

### Examples

```bash
# [Example 1 — most common use case]
[BINARY_NAME] [EXAMPLE_COMMAND_1]

# [Example 2 — another typical use case]
[BINARY_NAME] [EXAMPLE_COMMAND_2]
```

---

## Configuration

<!-- Document configuration files, environment variables, or config flags.
Specify where the tool looks for a config file, its format, and all supported options. -->

### Config file

Default location: `[CONFIG_FILE_PATH, e.g. ~/.toolname/config.yaml]`

```yaml
# [CONFIG_KEY]: [description]
[CONFIG_KEY]: [EXAMPLE_VALUE]
```

### Environment variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `[ENV_VAR_1]` | [What it controls] | Yes / No | [default or —] |

---

## Contributing

<!-- Explain how to set up a development environment and submit contributions. -->

### Development setup

```bash
git clone [REPO_URL]
cd [TOOL_DIRECTORY]

# Run tests
[TEST_COMMAND, e.g. go test ./...]

# Run linter
[LINT_COMMAND, e.g. golangci-lint run ./...]

# Build locally
go build -o [BINARY_NAME] ./cmd/[TOOL_NAME]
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
