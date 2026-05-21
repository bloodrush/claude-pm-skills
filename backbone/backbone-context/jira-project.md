# Jira project — Backbone (BB)

## Core fields

- **Project Key**: `BB`
- **Default Issue Type for stories**: `Story`
- **Default Issue Type for bugs**: `Bug`
- **Subtask Type**: `Sub-task`
- **Status used for release notes**: `Ready for deploy`

## Mandatory custom field — Stream

The Stream field is **mandatory** on every issue and is restricted to exactly one of:

1. **Configurations**
2. **Core**
3. **FMS**

- Field internal ID: `customfield_15270`
- Value object structure (not a plain string — must be set as `{ "value": "Core" }` or equivalent)
- Case-sensitive match in JQL — use the exact casing above

### Stream handling rules

- If the user provides a Stream, accept only an exact match (case-insensitive comparison is fine; normalize to canonical casing)
- If the user does NOT provide a Stream, ask: *"Which Stream? (Configurations / Core / FMS)"*
- Do not proceed with issue creation until a valid Stream is confirmed

### Common Stream presets

- **Back Office** = `Configurations` + `Core`
- **Studio** = `FMS`

## Dependencies custom field

- Field name: `Dependencies`
- Field internal ID: `customfield_15311`
- Type: comma-separated text (e.g., `api-gateway, games, fe-configurations`)
- Filled in by devs at merge time
- **Important**: This field is **only returned via individual `get_issue` calls**, not in batch JQL search results
- For Stories, the effective dependency set is the **union** of the parent's value and every subtask's value (BE and FE subtasks may list different services — that is expected, not a discrepancy)
- For Bugs (no subtasks), the effective set is just the bug's own field

## Priorities

Available values, lowest to highest: `Lowest`, `Low`, `Medium`, `High`, `Highest`.

- Default when not specified by the user: `Medium`
- Always confirm before creating: *"I'll set Priority to Medium unless you'd like something different?"*

## Description format

Jira descriptions on this instance use **wiki markup**, NOT Markdown. Headings, bold, lists, code blocks all use the wiki-markup syntax. Do not paste Markdown directly into the description field.

## Subtask conventions

When subtasks are created from a Story:

- **Backend subtask** — Summary: `[BE] {Story Title}`
- **Frontend subtask** — Summary: `[FE] {Story Title}`
- Both inherit Stream and Priority from the parent
- Both are linked to the parent via the standard subtask relationship

Bugs do **not** get subtasks by default. Only add them if the user explicitly asks.

## Instance details

- Jira URL: `https://jira.amusnet.net/` (self-hosted)
- Auth: Personal Access Token via `JIRA_PAT` (plain text, not base64)
