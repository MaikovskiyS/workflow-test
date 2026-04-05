# Configuration: [PROJECT_NAME]

<!-- Replace [PROJECT_NAME] with the name of your project.
This document is the authoritative reference for all configuration options.
It should be kept up to date as options are added or removed.

Adapt sections to your repository type:
- SERVICE: document environment variables, config files, and secrets management.
- LIBRARY: document constructor options and functional options pattern (if applicable).
- TOOL: document config file format and CLI flags. -->

## Overview

<!-- Describe in 1–2 sentences how configuration is loaded.
Example: "Configuration is loaded from environment variables at startup. A .env file is supported for local development." -->

[CONFIGURATION_LOADING_DESCRIPTION]

---

## Environment variables

<!-- List all environment variables the project reads.
For each: name, description, required/optional, default value, and any constraints. -->

| Variable | Description | Required | Default | Constraints |
|----------|-------------|----------|---------|-------------|
| `[ENV_VAR_1]` | [What it controls] | Yes | — | [e.g. Must be a valid URL] |
| `[ENV_VAR_2]` | [What it controls] | No | `[default]` | [e.g. Integer, 1–3600] |
| `[ENV_VAR_3]` | [What it controls] | No | `[default]` | — |

<!-- Remove this section if the project uses no environment variables.
Add groups (e.g. "## Database", "## Auth") if there are many variables. -->

---

## Config file

<!-- Document the configuration file format, location, and all supported fields.
If there is no config file, remove this section. -->

**Default location:** `[CONFIG_FILE_PATH, e.g. config/config.yaml]`

**Format:** [YAML / TOML / JSON]

```yaml
# [Group name, e.g. server]
[key_group]:
  # [Description of field_1]
  [field_1]: [example_value]
  # [Description of field_2]
  [field_2]: [example_value]

# [Another group, e.g. database]
[another_group]:
  [field_3]: [example_value]
```

<!-- Replace yaml with the actual format. Add all top-level keys the project reads. -->

---

## Secrets management

<!-- Explain how secrets (passwords, API keys, tokens) are provided.
Do NOT document actual secret values — document only how they are injected. -->

Secrets are provided via:

- [ ] Environment variables (see table above)
- [ ] Vault / secret manager: [VAULT_PATH_OR_DESCRIPTION]
- [ ] Kubernetes secrets: [SECRET_NAME_OR_REFERENCE]
- [ ] Other: [DESCRIPTION]

<!-- Check all that apply. Remove entries that do not apply. -->

---

## Local development

<!-- Provide a minimal .env or config file example that works for local development.
Developers should be able to copy this and start working immediately. -->

```bash
# .env for local development — copy to .env and fill in your values

[ENV_VAR_1]=[example_local_value]
[ENV_VAR_2]=[example_local_value]
```

<!-- For a LIBRARY: replace this section with "Constructor options" showing default values.
For a TOOL: replace with an example config.yaml or CLI flags for local usage. -->

---

## Adapting this template

<!-- Service repositories: fill all sections; ensure secrets management section is complete.
Library repositories: replace "Environment variables" with "Constructor options" documenting the Options struct or functional options.
Tool repositories: focus on "Config file" and "Local development" sections; add a "CLI flags" section if needed. -->
