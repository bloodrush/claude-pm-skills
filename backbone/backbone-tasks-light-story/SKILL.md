---
name: backbone-tasks-light-story
description: "Internal skill — normally invoked by backbone-tasks, not directly. Writes and optionally creates lightweight Jira stories in the Backbone (BB) project for small development work — 2–3 new fields, single validations, small UI tweaks, minor copy changes, or surgical permission adjustments. Prefer routing through backbone-tasks unless the user explicitly invokes this skill by name (e.g., '/backbone-tasks-light-story'). Do NOT trigger on PRDs, multi-page features, or new capabilities — use backbone-tasks-full-story for those. Do NOT trigger on bug reports — use backbone-tasks-bugs for those."
---

# Backbone Tasks — Light Story

Write **lightweight Jira stories** for small development work in the Backbone (BB) project — and optionally create them in Jira with the right subtasks.

**Scope of this skill:**
- 2–3 new fields on an existing page
- A single validation rule
- Small UI tweaks (labels, placements, copy)
- Minor behavior changes on existing features
- Permission adjustments with a clear before/after pattern on existing functionality
- Work that does NOT introduce a new data model, new permissions model, or span multiple pages

If the work is bigger than this, stop and suggest switching to `backbone-tasks-full-story`. If it's a bug, suggest `backbone-tasks-bugs`.

This skill has two phases:
1. **Draft** — write the story using the light template
2. **Create** — push to Jira with only the subtasks needed (BE, FE, or both)

Phase 1 always runs. Phase 2 runs only when the user explicitly wants to create the story in Jira.

---

## Step 0 — Load shared context

Before doing anything else, read in full:

- `/mnt/skills/user/backbone-context/role.md` — how to write (lean, no padding, flag assumptions)
- `/mnt/skills/user/backbone-context/product.md` — B2B iGaming back office, domain vocabulary
- `/mnt/skills/user/backbone-context/personas.md` — for choosing the persona when relevant
- `/mnt/skills/user/backbone-context/jira-project.md` — Stream values, custom field IDs, priorities, wiki markup

Apply that context throughout the rest of this skill.

---

## Phase 1: Draft the story

### Input handling

**Expected input**: a short description of a small change — often one or two sentences.

**What to do:**
- Treat the input as the source of truth
- Determine whether the change **adds one or more new fields** (this triggers the field checklist below)
- Fill in the template directly — don't pad or invent scope
- Flag any assumption with `⚠ Assumption:` inline
- Ask clarifying questions based on the rules below

**Quantity**: Always one story per invocation. If the user describes multiple unrelated changes, ask which one to write first.

### Critical review — branch on change type

**Case A: The change adds one or more new fields → run the field checklist (below).**

**Case B: The change does NOT add new fields (tweak, validation change, copy update, behavior change, permission adjustment) → stay minimal.** Only ask 1–2 questions if something is genuinely unclear. If everything needed is in the input, skip the review and draft directly.

### Field checklist (Case A only)

When one or more new fields are being added, work through this 8-question checklist for each field. **Skip any question already answered in the user's input.** Only ask the remaining questions.

For each new field, confirm:

1. **Editable or read-only?** — Can the user edit it, or is it display-only?
2. **Data type?** — Boolean, number, text, date, dropdown, etc.
3. **Currency (conditional)** — Only ask if the field represents a monetary value (e.g., name contains "price", "amount", "cost", "fee", "revenue", or type is money). Skip otherwise.
4. **Mandatory or optional?** — Is it required on save?
5. **Validation rules?** — Min/max, regex, allowed values, error messages.
6. **Permissions?** — Which roles can see/edit it? Same as the parent page or different?
7. **Which page?** — Which existing page hosts the field(s)?
8. **Position on the page?** — Where does it sit in the form/layout?

**When multiple fields are added:**
- Ask **shared attributes once** (page, permissions) if they apply to all fields
- Ask **per-field attributes** (type, mandatory, validation, editability, currency, position) individually — present them as a table or per-field list, not one long flat list
- Keep it in one message; the user answers once, you draft

**How to present the questions:**
- Single message, numbered or table format
- Group shared answers first, per-field answers second
- Be explicit about what you already inferred from the input (so the user can correct you)

### Story template

Use this template exactly. Do not add, remove, or rename sections.

```
[Story title — action-oriented, sentence case]

What's changing
[1–2 sentences. What the user sees or does differently after this ships.]

Why
[Short rationale — 1 sentence. Omit this section if the reason is obvious from the title.]

Details
- [Field names, types, default values]
- [Editability, mandatory/optional status]
- [Validation rules, error messages — exact copy if possible]
- [Endpoint(s) touched, if applicable]
- [Permissions, only if different from the parent page]
- [Page and position]

Out of scope
- [1–2 boundaries, only if there's ambiguity about what this does NOT include]
```

### Writing principles

- **Be specific about field names, labels, and error copy.** Vague UI descriptions create rework.
- **Omit the "Why" section when it's obvious.** "Add max players validation" doesn't need a rationale.
- **Omit "Out of scope" when there's no ambiguity.** Don't invent boundaries for the sake of format.
- **Flag assumptions explicitly** with `⚠ Assumption:` inline.
- **Don't pad.** If Details has three bullets, it has three bullets.

---

## Phase 2: Create in Jira (optional)

Phase 2 activates when:
- The user explicitly says "create this in Jira", "push to Jira", "create the ticket", or similar
- The user's original request was clearly about creating (not just writing) — e.g., "create a light story for adding X field"

If the user only asked to "write" or "draft", **do not offer Phase 2 unprompted**. Just deliver the description.

### Gather Jira-specific fields

Before creating, ensure you have:

- **Summary/Title**: Taken from the story title in Phase 1
- **Description**: The full story template content from Phase 1, formatted as Jira **wiki markup** (see `jira-project.md`)
- **Stream** (MANDATORY): Apply the Stream handling rules from `jira-project.md`
- **Priority** (optional): Defaults to **Medium** if not specified — see `jira-project.md` for handling

**Do NOT ask for:** Assignee, Labels (keep it lightweight).

### Determine which subtasks to create

**First, infer from the story content and the user's original input:**
- If the input explicitly mentioned "FE only", "just backend", "UI change only", "API only" — use that
- If the Details section only mentions UI/field placement/copy with no endpoint or persistence → FE only
- If the Details section only mentions API/validation logic/persistence with no UI → BE only
- If it mentions both → both

**Only ask if it's genuinely unclear** after checking the above:
> "Does this need a BE subtask, FE subtask, or both?"

Never create a subtask that isn't needed. A light story with one FE subtask is perfectly valid.

### Validate before creating

Before making any API calls:
- Read back the Summary, Description preview, Stream, Priority, and which subtasks will be created
- Ask: "Ready to create this story and the subtask(s)?"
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

### Create subtasks

Create only the subtask(s) determined above, using the conventions from `jira-project.md`:

- **Backend subtask** (if needed): Summary `[BE] {Story Title}`, inherits Stream and Priority from parent, linked to parent
- **Frontend subtask** (if needed): Summary `[FE] {Story Title}`, inherits Stream and Priority from parent, linked to parent

### Confirm success

After creation, provide:
- Parent Story key + Jira link
- Subtask key(s) + link(s)
- Brief summary: "Created 1 Story + N Subtask(s)"

---

## Troubleshooting

**Stream not provided or invalid:**
Follow the Stream handling rules in `jira-project.md` — do not proceed until a valid value is confirmed.

**Priority not specified:**
Follow the Priority default rules in `jira-project.md`.

**User describes something too big:**
If the request mentions multiple pages, a new data model, a permission model change, or more than ~3 fields with complex logic, stop and suggest: "This sounds bigger than a light story — want to switch to `backbone-tasks-full-story`?"

**User describes a bug:**
If the request is about something broken, stop and suggest: "This sounds like a bug — want to switch to `backbone-tasks-bugs`?"

---

## Example 1: New field — full checklist in action

**User input:**
> "Add an 'is featured' field to the game config page."

**Phase 1 — Critical review (Case A: new field):**

The input tells us a new field is being added but almost nothing else. Ask:

> A few things I need to confirm for this field:
> 1. **Editable or read-only?**
> 2. **Data type?** (presumably boolean from the name — confirm?)
> 3. **Mandatory or optional?**
> 4. **Validation rules?** (e.g., only one featured game at a time?)
> 5. **Permissions** — who can set this? Same roles as the rest of the game config page, or more restricted?
> 6. **Page** — confirmed: game config page
> 7. **Position** — where on the page should it sit?
>
> Skipping currency (not a monetary field).

→ User responds → draft the story using their answers.

---

## Example 2: New field with most answers already in input

**User input:**
> "Add an editable boolean 'is featured' toggle on the game config page, top of the form, optional, visible to Game Managers only. No specific validation."

**Phase 1 — Critical review (Case A: new field):**

Everything's covered. No questions needed — draft directly.

**Mark game as featured on game config page**

What's changing
A new "Is featured" toggle is added to the top of the game config form, allowing Game Managers to flag a game as featured.

Details
- Field: **Is featured** (boolean toggle, editable, optional)
- Page: Game config page, top of the form
- Permissions: Visible and editable to **Game Managers** only — hidden for other roles
- No specific validation
- Backend: persist the flag on the game entity

⚠ Assumption: The flag has no runtime effect yet (no "featured" section on the player-facing side) — this story only covers the back office toggle.

Out of scope
- Player-facing "featured games" display — separate story

---

## Example 3: Non-field change (Case B)

**User input:**
> "Change the error message on the game name field from 'Invalid input' to 'Game name must be 1–50 characters and contain only letters, numbers, and spaces'."

**Phase 1 — Critical review (Case B: tweak, no new field):**

Everything needed is in the input. No checklist, no questions. Draft directly.

**Update error message on game name field**

What's changing
The error message shown when the game name field has invalid input is updated to describe the actual rule.

Details
- Field: **Game name** (existing)
- Old error copy: "Invalid input"
- New error copy: "Game name must be 1–50 characters and contain only letters, numbers, and spaces"
- No change to validation logic itself — only the displayed message

**Phase 2 — Create in Jira** (if requested):

Inferred: FE only (copy change, no API involvement).

→ Confirm Stream (Configurations / Core / FMS) → Create Story + [FE] subtask only.
