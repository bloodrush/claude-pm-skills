---
name: backbone-tasks-full-story
description: "Internal skill — normally invoked by backbone-tasks, not directly. Writes and optionally creates full-scope Jira stories in the Backbone (BB) project for larger development work — new reports, features spanning multiple pages, multi-persona workflows, or anything derived from a PRD or detailed requirements. Uses the 6-section story template and auto-generates BE + FE subtasks. Prefer routing through backbone-tasks unless the user explicitly invokes this skill by name (e.g., '/backbone-tasks-full-story'). Do NOT trigger on small dev work — use backbone-tasks-light-story for those. Do NOT trigger on bug reports — use backbone-tasks-bugs for those."
---

# Backbone Tasks — Full Story

Write **dev-ready Jira stories** and optionally **create them in the Backbone (BB) Jira project** — all in one workflow.

**Scope of this skill:**
- New reports or dashboards
- Features spanning multiple pages or multi-persona workflows
- Stories derived from a PRD (lite or full) or detailed requirements
- Work with non-trivial backend logic, new data models, or new permissions

If the work is a small change (2–3 fields, single validation, copy tweak), stop and suggest switching to `backbone-tasks-light-story`. If it's a bug, suggest `backbone-tasks-bugs`.

This skill has two phases:
1. **Draft** — write high-quality story descriptions using a strict template
2. **Create** — push the stories into Jira with auto-generated subtasks

Phase 1 always runs. Phase 2 runs only when the user explicitly wants to create stories in Jira.

---

## Step 0 — Load shared context

Before doing anything else, read in full:

- `/mnt/skills/user/backbone-context/role.md` — how to write (lean, no padding, flag assumptions)
- `/mnt/skills/user/backbone-context/product.md` — B2B iGaming back office, domain vocabulary
- `/mnt/skills/user/backbone-context/personas.md` — for the `As a:` field in section 2
- `/mnt/skills/user/backbone-context/feature-domains.md` — for inferring missing context
- `/mnt/skills/user/backbone-context/jira-project.md` — Stream values, custom field IDs, priorities, wiki markup
- `/mnt/skills/user/backbone-context/story-template.md` — the canonical 6-section template

Apply that context throughout the rest of this skill.

---

## Phase 1: Draft Story Descriptions

### Input handling

**If given a PRD (lite or full):**
- Extract the feature scope, affected personas, and functional requirements
- Identify logical units of work and split into individual stories
- Infer missing technical context from the feature domains in shared context, but flag assumptions explicitly
- Run the **critical review** (see below) to catch gaps before drafting

**If given raw requirements:**
- Treat them as the source of truth
- Infer technical context from the feature domains in shared context, but flag assumptions explicitly
- Run the **critical review** (see below) to catch gaps before drafting

**Quantity:**
- Default: produce **all stories** that can be derived from the input
- If the user specifies "one story" or a specific scope, match that exactly
- Always ask if unclear: "Should I write all stories from this, or focus on a specific part?"

### Critical review before drafting

After reading the input but **before writing any stories**, scan for gaps and pitfalls. Present them as a short numbered checklist the user can answer in one go.

**Always ask if not explicitly covered in the input:**

1. **Permissions & access control** — Who can perform this action? Are there role restrictions? Should other roles be explicitly blocked? Does this differ per operator?
2. **Validations** — What input validation is needed? What are the boundary values? What happens with invalid or empty input?

**Proactively surface pitfalls** — think about what could go wrong or get missed:

3. **Concurrency & data conflicts** — Can two users edit this at the same time? What wins?
4. **Backwards compatibility** — Does this change break existing configurations, saved filters, bookmarks, or API consumers?
5. **Performance at scale** — Will this work with large datasets (e.g., 10k+ rows, hundreds of operators)? Does it need pagination, lazy loading, or caching?
6. **Audit trail** — Does this action need to be logged? Is there a compliance requirement to track who changed what?
7. **Dependency risks** — Does this rely on another service, API, or data source that could be unavailable? What's the fallback?

**How to present this:**
- Only raise items that are genuinely unclear or risky for the specific feature — do not ask all 7 every time.
- Aim for 2–4 focused questions. Group them into a single message.
- Frame pitfalls as "Have you considered…?" — the goal is to catch blind spots, not to block progress.
- Once the user responds, incorporate their answers into the story and proceed.

### Story template and writing principles

Use the canonical 6-section template from `story-template.md` exactly. Do not add, remove, or rename sections. Follow the writing principles defined there (one story = one logical unit of work, always include at least one negative case in section 6, be specific about field names, flag assumptions inline, no padding).

### Output structure

**Single story:**
Output the story template, then add a note if it likely needs sub-task breakdown.

**Story set (multiple stories):**
1. **Summary table** at the top:

| Story Title | Description |
|-------------|-------------|
| ... | One-line summary |

2. Stories in **priority order** (highest first) unless told otherwise
3. Each story uses the template above
4. Flag stories needing sub-task breakdown with a note directly after the template

---

## Phase 2: Create in Jira (optional)

Phase 2 activates when:
- The user explicitly says "create this in Jira", "push to Jira", "create the ticket", or similar
- The user's original request was clearly about creating (not just writing) — e.g., "create a story for X in Backbone"

If the user only asked to "write" or "draft" stories, **do not offer Phase 2 unprompted**. Just deliver the descriptions.

### Gather Jira-specific fields

Before creating, ensure you have:

- **Summary/Title**: Taken from the story title in Phase 1
- **Description**: The full story template content from Phase 1, formatted as Jira **wiki markup** (see `jira-project.md`)
- **Stream** (MANDATORY): Apply the Stream handling rules from `jira-project.md`
- **Priority** (optional): Defaults to **Medium** if not specified — see `jira-project.md` for handling

**Do NOT ask for:** Assignee, Labels (keep it lightweight).

### Validate before creating

Before making any API calls:
- Read back the Summary, Description preview, Stream, and Priority
- Ask: "Ready to create this story and its subtasks?"
- Wait for explicit confirmation

### Create parent story

Create a Story in Backbone using the project config from `jira-project.md`:
- **Project**: `BB`
- **Issue Type**: `Story`
- **Summary**: Story title
- **Description**: Full story template from Phase 1 (wiki markup)
- **Stream**: per `jira-project.md` (mandatory, value object structure on `customfield_15270`)
- **Priority**: User-specified or Medium (default)
- **Status**: `To Do`

### Create subtasks automatically

After the parent story is created, automatically create both subtasks using the conventions from `jira-project.md`:

- **Backend subtask**: Summary `[BE] {Story Title}`, inherits Stream and Priority from parent, linked to parent
- **Frontend subtask**: Summary `[FE] {Story Title}`, inherits Stream and Priority from parent, linked to parent

### Confirm success

After all issues are created, provide:
- Parent Story key + Jira link
- [BE] Subtask key + link
- [FE] Subtask key + link
- Brief summary: "Created 1 Story + 2 Subtasks"

### Multi-story creation

When creating multiple stories from a story set:
- Create them one at a time (parent + subtasks per story)
- Use the same Stream for all unless the user specifies otherwise
- Report progress after each story is created
- Provide a final summary table with all issue keys

---

## Troubleshooting

**Stream not provided or invalid:**
Follow the Stream handling rules in `jira-project.md` — do not proceed until a valid value is confirmed.

**Priority not specified:**
Follow the Priority default rules in `jira-project.md`.

**Updating an existing story:**
- Ask the user for the issue key (e.g., BB-1234)
- Clarify what fields need updating
- Confirm before making changes

**User describes something small:**
If the request is a 2–3 field change, a single validation tweak, or a copy update, stop and suggest: "This sounds like a light story — want to switch to `backbone-tasks-light-story`?"

**User describes a bug:**
If the request is about something broken, stop and suggest: "This sounds like a bug — want to switch to `backbone-tasks-bugs`?"

---

## Example: Full workflow (Phase 1 + Phase 2)

**User Input:**
> "Create a story for adding game type and date range filters to the RTP distribution report. Stream is Core, high priority."

**Phase 1 — Draft:**

**Summary table**

| Story Title | Description |
|---|---|
| Add game type and date range filters to RTP distribution report | Operators can filter the RTP report by game type and date range |

**Add game type and date range filters to RTP distribution report**

1. The "Big Picture" Goal
- Operators currently see all RTP data without the ability to narrow by game type or time period, making the report hard to act on.
- Adding these filters brings the report in line with standard operator workflows and reduces time-to-insight for compliance checks.

2. User Persona & Action:
As a: Casino Operator
I want to: filter the RTP Distribution Report by game type and date range
So that: I can quickly identify RTP anomalies for a specific game category within a relevant time window

3. State/Data Requirements:
- RTP distribution data must be pre-loaded or fetched on filter change
- Available game types must be fetched from the game catalogue (existing API)
- Date range must default to last 30 days on first load

4. Backend (BE) & API Requirements:
- Extend the existing RTP report endpoint to accept `game_type` and `date_from` / `date_to` query params
- Validate date range: `date_from` must not be after `date_to`; max range 12 months
- Return filtered dataset; empty result is valid (not an error)

5. Frontend (UI/UX) Requirements:
- Add filter bar above the report table with:
  - **Game Type** — single-select dropdown, options from API, includes "All" as default
  - **Date Range** — date picker with From / To fields; defaults to last 30 days
  - **Apply** button — triggers fetch; disabled if date range is invalid
- Show inline validation: "Date range cannot exceed 12 months"
- Show empty state message if no data matches filters: "No RTP data found for the selected filters"
- Preserve filter state on page refresh (URL params or session storage)

6. The "Specific Constraints":
- Operators should only see data for games assigned to their account — backend enforces this regardless of filter input
- If the game type list fails to load, show a fallback error in the dropdown and disable the Apply button
- Max date range: 12 months — reject at both UI and API level
- Out of scope: export/download of filtered results (separate story)
- Out of scope: multi-select game type (single-select only for now)

**Phase 2 — Create in Jira:**

Confirm: "I'll create this in Backbone with Stream: Core, Priority: High. Ready?"

→ User confirms →

```
✅ Created Story: BB-1234 — Add game type and date range filters to RTP distribution report
✅ Created Subtask: BB-1235 — [BE] Add game type and date range filters to RTP distribution report
✅ Created Subtask: BB-1236 — [FE] Add game type and date range filters to RTP distribution report
```
