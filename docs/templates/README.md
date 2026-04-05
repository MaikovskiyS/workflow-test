# Documentation Templates

This directory contains reusable documentation templates for different repository types.
Copy the relevant files into a new repository and replace placeholders with project-specific content.

---

## Available templates

### README templates

Located in `readme/`. These are the top-level `README.md` files for each repository type.

| File | For repository type | When to use |
|------|---------------------|-------------|
| `readme/service.md` | Service | A deployable application that serves requests (HTTP, gRPC, worker, etc.) |
| `readme/library.md` | Library | A reusable package imported by other projects |
| `readme/tool.md` | Tool | A CLI utility or standalone executable used by developers or operators |

### docs/ templates

Located in `docs/`. These are the individual documentation pages that live inside a project's `docs/` folder.

| File | Purpose |
|------|---------|
| `docs/architecture.md` | High-level system design: components, data flow, design decisions |
| `docs/configuration.md` | All configuration options: environment variables, config files, secrets |
| `docs/contributing.md` | Development setup, branch naming, PR process, coding standards |
| `docs/changelog.md` | Release history following Keep a Changelog format |

---

## How to use

### Starting a new repository

1. Copy the appropriate README template to your repository root and rename it to `README.md`:

```bash
# For a service repository:
cp docs/templates/readme/service.md /path/to/your-repo/README.md

# For a library repository:
cp docs/templates/readme/library.md /path/to/your-repo/README.md

# For a tool repository:
cp docs/templates/readme/tool.md /path/to/your-repo/README.md
```

2. Create a `docs/` folder in your repository and copy the docs templates:

```bash
mkdir -p /path/to/your-repo/docs

cp docs/templates/docs/architecture.md /path/to/your-repo/docs/architecture.md
cp docs/templates/docs/configuration.md /path/to/your-repo/docs/configuration.md
cp docs/templates/docs/contributing.md /path/to/your-repo/docs/contributing.md
cp docs/templates/docs/changelog.md /path/to/your-repo/docs/changelog.md
```

3. Open each file and replace all placeholders (text in `[BRACKETS]`) with project-specific content.
4. Read all HTML comment blocks (`<!-- ... -->`) — they explain what to write in each section. Remove comments after filling in the content.
5. Delete sections that do not apply to your project type (see "Adapting this template" notes in each file).

### Updating an existing repository

If your repository already has documentation, use these templates as a checklist:
- Compare your existing `README.md` sections against the relevant template.
- Add missing sections (e.g. Configuration, Contributing) by copying from the template.
- Update `docs/` with any missing pages.

---

## Placeholder conventions

All placeholders follow the `[PLACEHOLDER_NAME]` format. Search for `[` in any template file to find all placeholders that need to be replaced.

Common placeholders:

| Placeholder | Replace with |
|-------------|-------------|
| `[PROJECT_NAME]` | The name of your project |
| `[REPO_URL]` | Full URL to the GitHub repository |
| `[TEAM_NAME]` | Your team name |
| `[YYYY-MM-DD]` | The actual date in ISO format |
| `[ENV_VAR_*]` | The actual environment variable name |

---

## Template maintenance

If you improve a template (fix a missing section, add a useful example, clarify instructions), update the file in this directory so all future projects benefit from the improvement.

When updating a template, do not fill in project-specific values — keep all content generic and placeholder-based.
