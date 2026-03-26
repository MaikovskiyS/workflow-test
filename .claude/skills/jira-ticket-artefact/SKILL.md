---
name: jira-ticket-artefact
description: >
  Defines the schema for Jira issue artifact files saved to jira-tasks/<KEY>/overview.md.
  Specifies required sections, field formats, and filling rules.
  Use when writing or validating a Jira ticket artifact produced by the jira-reader agent.
---

# Skill: Jira Ticket Artifact Format

Unified format for saving Jira ticket context as a file artifact.
Used by `jira-reader` agent. Consumed by `researcher`, `architect`, and `planner` agents.

---

## Artifact location

Save to: `jira-tasks/<ISSUE-KEY>/overview.md`

Example: `jira-tasks/KAN-123/overview.md`

Create the directory if it does not exist.

---

## Artifact schema

```markdown
# <ISSUE-KEY> — <summary>

## Meta

| Field        | Value                                       |
|--------------|---------------------------------------------|
| Type         | Story \| Bug \| Task \| Sub-task \| Epic   |
| Priority     | Critical \| High \| Medium \| Low \| None  |
| Status       | <current status>                            |
| Assignee     | <display name or Unassigned>                |
| Reporter     | <display name>                              |
| Sprint       | <sprint name or ->                          |
| Epic         | <EPIC-KEY>: <epic summary> or -             |
| Labels       | <comma-separated or ->                      |
| Components   | <comma-separated or ->                      |
| Story Points | <number or ->                               |
| Created      | <YYYY-MM-DD>                                |
| Updated      | <YYYY-MM-DD>                                |

---

## Summary

<Issue summary text.>

---

## Description

<Full issue description. Preserve all formatting, headings, lists. If empty — write "No description.">

---

## Subtasks

<List subtasks as:>
- [ ] <SUB-KEY>: <summary> (`<status>`)

<If none — write "None">

---

## Linked Issues (internal)

<List internal Jira links as:>
- <link-type> → <ISSUE-KEY>: <summary> (`<status>`)

<link-type examples: "is blocked by", "blocks", "relates to", "duplicates">
<If none — write "None">

---

## Remote Links

<List remote links (external URLs, Confluence pages, etc.) as:>
- <title>: <url>

<If none — write "None">

---

## Epic Context

<If the issue belongs to an Epic: epic key, summary, status, and list of sibling child issues.>
<If none — write "None">

---

## Comments (last 5)

<Include up to 5 most recent comments. Format each as:>
> **<author>** (<YYYY-MM-DD>): <comment body, truncated to 300 chars if longer>

<If no comments — write "None">

---

## Planner Notes

**Scope signal:** <one sentence: what this ticket is asking to change and where>

**Ambiguities:**

- <unclear requirement or missing detail>
- <...>

<Write "None" if everything is clear.>

**External dependencies:**

- <other teams, services, or tickets this depends on>

<Write "None" if independent.>

**Risk flags:**

- <proto change? Redis schema? public API? data exposure?>

<Write "None" if no flags.>
```

---

## Rules for filling the artifact

1. Never truncate `Description` — paste it in full.
2. If a field is absent in Jira — use `-` (not "N/A", not empty).
3. Planner Notes must always be filled — never skip, never leave as template text.
4. For `Scope signal`: one sentence max, format — `"Add X to Y in Z layer"`.
5. Separate every section with `---`.
6. If the ticket is an Epic — list its child issues in `## Epic Context` using the same format as Subtasks.
