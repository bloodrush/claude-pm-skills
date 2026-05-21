---
name: backbone-tasks-bugs
description: "Internal skill — normally invoked by backbone-tasks, not directly. Writes and optionally creates Bug tickets in the Backbone (BB) Jira project — for defects found in testing or production. Uses a strict bug template (Environment / Steps to reproduce / Data / Expected / Actual). When the input already follows the user's standard bug template format, preserve that structure rather than restructuring. Creates a single Bug ticket with no subtasks by default. Prefer routing through backbone-tasks unless the user explicitly invokes this skill by name (e.g., '/backbone-tasks-bugs'). Do NOT trigger on new feature work or enhancements — use backbone-tasks-full-story or backbone-tasks-light-story for those."
---

# Backbone Tasks — Bugs

Write **dev-ready Bug tickets** in the Backbone (BB) Jira project — for defects found in testing or production.

**Scope of this skill:**
- Broken behavior on existing features
- Regressions (worked before, doesn't now)
- Visual defects (UI bugs, layout issues, broken styling)
- Validation or data correctness issues
- Error messages, unexpected crashes, stuck states

**Not for:**
- New feature requests → use `backbone-tasks-full-story` or `backbone-tasks-light-story`
- Enhancements or UX improvements to working features → use the story skills
- Incidents/outages requiring on-call → not handled by this skill; file the bug after the incident is mitigated

This skill has two phases:
1. **Draft** — write the bug using the strict template
2. **Create** — push to Jira as a single Bug ticket (no subtasks by default)

Phase 1 always runs. Phase 2 runs only when the user explicitly wants to create the bug in Jira.

---

## Step 0 — Load shared context

Before doing anything else, read in full:

- `/mnt/skills/user/backbone-context/role.md` — how to write (lean, no padding, flag assumptions)
- `/mnt/skills/user/backbone-context/product.md` — B2B iGaming back office, domain vocabulary
- `/mnt/skills/user/backbone-context/jira-project.md` — Stream values, custom field IDs, priorities, wiki markup

Apply that context throughout the rest of this skill.

---

## Who uses this skill

- **Product Owner** filing bugs noticed in day-to-day use or reported by stakeholders
- **QA** filing bugs found during testing

Both use the same template. The skill adapts its questioning based on input completeness — if the input is already well-structured (typical for QA), it drafts directly; if the input is fuzzy or partial (common for passing observations), it asks targeted clarifications.

---

## Phase 1: Draft the bug

### Step 1a — Detect input format

Before anything else, check whether the input already follows the user's standard bug template. The standard template uses these headers (in any order, partial use OK):

```
Environment:
Steps to reproduce:
1.
2.
Data:
Expected Result:
❌ Actual Result:
```

**If the input already uses this template format** (even partially):
- **Preserve the structure as-is** — do not restructure into the canonical template below
- Map the user's sections directly to the Jira ticket Description
- Only ask for missing critical items (see Step 1b)
- When invoked via `backbone-tasks`, the dispatcher will explicitly flag this case in its handoff message

**If the input is free-form**:
- Use the canonical bug template (see Step 1c) when drafting
- Apply the critical review and questioning rules normally

### Step 1b — Critical review (what's genuinely missing?)

Before drafting, check which template sections the input already covers and which are missing.

**Critical (always required — ask if missing):**
- **Steps to reproduce** — without these, the bug is unactionable
- **Expected behavior** — what should happen
- **Actual behavior** — what happens instead
- **Environment: Prod / Staging / Dev** — affects triage priority

**Optional (ask only if relevant and unclear):**
- Browser / OS (ask only if the bug is visual, layout-related, or seems client-specific)
- Operator / role affected (ask only if the bug might be role- or tenant-specific)
- When first noticed (ask only if regression is suspected)
- Workaround (ask only if the bug is high-impact and a workaround might unblock users)
- Suspected cause (never required — include only if the user offers a theory)

**How to present questions:**
- Group all missing-critical items into one message
- Be concise; a QA with complete input should get zero questions
- Only re-ask if the user's response leaves a critical item still unanswered

### Step 1c — Canonical bug template (free-form input only)

Use this template exactly when the input is free-form. Do not add, remove, or rename sections. Omit optional sub-bullets under Environment if they're not relevant; keep the Environment heading.

```
[Bug title — what's broken, not what to build. Action-oriented, sentence case.]

Summary
[1 sentence describing the problem — user-facing impact, not implementation.]

Steps to reproduce
1. [First step]
2. [Second step]
3. [Third step]

Expected behavior
[What should happen at the end of the steps.]

Actual behavior
[What actually happens. Include exact error messages, error codes, or visible symptoms.]

Environment
- **Tier**: [Prod / Staging / Dev]
- [Browser, OS — if relevant]
- [Operator / role affected — if relevant]
- [When first noticed — if known]

Impact
- [Who is affected and how often]
- [Workaround, if any]
- [Regression? Was it working before? If known.]

Suspected cause
[Optional — omit this section entirely if the user hasn't offered a theory.]
```

### Writing principles

- **Title describes the broken state, not the fix.** "Game filter dropdown is empty on prod" ✓. "Fix game filter dropdown" ✗.
- **Steps to reproduce must be numbered and start from a known state.** Begin with "Log in as X" or "Open page Y" — don't start mid-flow.
- **Expected vs. Actual must be specific.** "It doesn't work" is not an Actual behavior. "The dropdown loads with no options visible" is.
- **Include exact error messages and codes.** If the user pasted them, keep them verbatim.
- **Omit sections/bullets that aren't relevant.** Don't invent "Regression: unknown" — just leave it out.
- **Flag assumptions explicitly** with `⚠ Assumption:` inline. Never invent repro steps.

---

## Phase 2: Create in Jira (optional)

Phase 2 activates when:
- The user explicitly says "create this in Jira", "push to Jira", "file this bug", "create the ticket", or similar
- The user's original request was clearly about creating (not just writing) — e.g., "file a bug for the dropdown issue"

If the user only asked to "write" or "draft", **do not offer Phase 2 unprompted**. Just deliver the description.

### Gather Jira-specific fields

Before creating, ensure you have:

- **Summary/Title**: Taken from the bug title in Phase 1
- **Description**: The full bug content from Phase 1 (either user's preserved template or the canonical one), formatted as Jira **wiki markup** (see `jira-project.md`)
- **Stream** (MANDATORY): Apply the Stream handling rules from `jira-project.md`
- **Priority** (optional): Defaults to **Medium** if not specified — see `jira-project.md` for handling

**Do NOT ask for:** Assignee, Labels, Affected Version, Severity (keep it lightweight — the template captures impact in prose).

### Subtasks — none by default

**Default behavior: create the Bug ticket only. No subtasks.**

Only create subtasks if the user **explicitly asks** — e.g., "add a BE subtask" or "this needs both BE and FE subtasks". In that case, follow the same `[BE]` / `[FE]` naming convention used in the story skills and link to the parent Bug.

Do not ask about subtasks unprompted.

### Validate before creating

Before making any API calls:
- Read back the Summary, Description preview, Stream, and Priority
- Confirm: "Ready to create this bug?"
- Wait for explicit confirmation

### Create the bug ticket

Create a Bug in Backbone using the project config from `jira-project.md`:
- **Project**: `BB`
- **Issue Type**: `Bug`
- **Summary**: Bug title
- **Description**: Full bug content from Phase 1 (wiki markup)
- **Stream**: per `jira-project.md` (mandatory, value object structure on `customfield_15270`)
- **Priority**: User-specified or Medium (default)
- **Status**: `To Do`

### Confirm success

After creation, provide:
- Bug key + Jira link
- Brief summary: "Created 1 Bug"

---

## Troubleshooting

**Stream not provided or invalid:**
Follow the Stream handling rules in `jira-project.md` — do not proceed until a valid value is confirmed.

**Priority not specified:**
Follow the Priority default rules in `jira-project.md`.

**User describes a missing feature, not a defect:**
If the "bug" is actually a feature request ("it would be nice if the page also showed X"), stop and suggest: "This reads like an enhancement rather than a bug — want to switch to `backbone-tasks-light-story` (if small) or `backbone-tasks-full-story` (if larger)?"

**User provides a vague one-liner with no repro steps:**
Ask for the critical items in one message: repro steps, expected, actual, and environment. Do not draft until these are provided — a bug without repro is unactionable.

---

## Example 1: Input uses user's standard template (preserve as-is)

**User input:**
```
Environment: Staging
Steps to reproduce:
1. Log in as operator-admin on acme-casino
2. Go to Reports > RTP Distribution
3. Click the Game Type dropdown
Data: Operator has 12 games assigned
Expected Result: Dropdown shows the 12 game types
❌ Actual Result: Dropdown opens empty, no spinner, no error
```

**Phase 1 — Step 1a detects template format. Preserve structure:**

**Game Type dropdown empty on RTP Distribution Report**

Environment: Staging

Steps to reproduce:
1. Log in as operator-admin on acme-casino
2. Go to Reports > RTP Distribution
3. Click the Game Type dropdown

Data: Operator has 12 games assigned

Expected Result: Dropdown shows the 12 game types

❌ Actual Result: Dropdown opens empty, no spinner, no error

---

## Example 2: QA filing a well-structured bug (free-form)

**User input:**
> "Bug found on staging. Game filter dropdown on the RTP report shows no options when there are clearly games assigned to the operator. Steps: log in as operator-admin on acme-casino, go to Reports > RTP Distribution, click the Game Type dropdown. Expected: see the list of game types. Actual: dropdown opens empty, no loading spinner, no error. Chrome 124, Windows 11. First seen after the 24.4 release on Monday."

**Phase 1 — Free-form input, use canonical template:**

All critical items are present (repro steps, expected, actual, environment). The input also gives optional details (browser, when first noticed). No questions needed — draft directly.

**Game Type dropdown empty on RTP Distribution Report**

Summary
The Game Type filter dropdown on the RTP Distribution Report opens empty for operators who have games assigned, preventing any filtering.

Steps to reproduce
1. Log in as operator-admin on the `acme-casino` tenant (staging)
2. Navigate to Reports > RTP Distribution
3. Click the Game Type dropdown

Expected behavior
The dropdown shows the list of game types assigned to the operator.

Actual behavior
The dropdown opens empty. No loading spinner, no error message, no "no results" state — just a blank dropdown panel.

Environment
- **Tier**: Staging
- Chrome 124, Windows 11
- Operator: acme-casino, role: operator-admin
- First noticed: Monday, after the 24.4 release

Impact
- All operators attempting to filter RTP data by game type — filtering is completely blocked
- Workaround: none — the report is unfilterable
- Regression: yes, worked before the 24.4 release

**Phase 2 — Create in Jira** (if requested):

→ Stream: ask if not given (Configurations / Core / FMS) → user confirms → Create single Bug ticket.

```
✅ Created Bug: BB-1401 — Game Type dropdown empty on RTP Distribution Report
```

---

## Example 3: PO filing a fuzzy report (needs clarification)

**User input:**
> "The config page is broken"

**Phase 1 — Critical review:**

Massively underspecified. All critical items are missing. Ask in one message:

> I need a few things to write this up properly:
>
> 1. **Which config page?** (there are several — game config, operator config, etc.)
> 2. **Steps to reproduce** — what do you do to see the broken behavior?
> 3. **What's broken exactly?** — what do you expect to happen vs. what actually happens?
> 4. **Environment** — Prod, Staging, or Dev?
>
> Optional but useful: when did you first notice it, and is there a workaround?

→ User responds → draft the bug using their answers.

---

## Example 4: Visual bug (optional browser field relevant)

**User input:**
> "The Save button on the table config page is cut off at the bottom on small screens. Happens on Prod."

**Phase 1 — Critical review:**

Missing critical items:
- Steps to reproduce (implied but not explicit)
- Expected vs. Actual (implied but not explicit)
- Since this is a visual/layout bug, browser/OS and screen size become relevant — worth confirming

Ask concisely:

> Quick clarifications:
> 1. **Steps to reproduce** — navigate to table config, then what? Any specific resolution or zoom level?
> 2. **Browser / screen size** — Chrome? Firefox? Roughly what viewport size triggers it (e.g., laptop 1366×768, or smaller)?

→ User responds → draft the bug with the visual-specific details in the Environment section.
