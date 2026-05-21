---
name: backbone-tasks
description: "Single entry point for writing Backbone (BB) Jira work — routes the request to the right specialist skill (backbone-tasks-full-story, backbone-tasks-light-story, or backbone-tasks-bugs) based on scope. Trigger when the user wants to create or write any kind of Backbone ticket without explicitly naming which type, or invokes this skill directly (e.g., '/backbone-tasks', 'create a backbone task', 'write a backbone story'). The user should not need to decide full vs light vs bug — this skill decides."
---

# Backbone Tasks

The single entry point for creating Backbone (BB) Jira work. The user describes what they need; this skill decides whether it's a full story, a light story, or a bug, and routes accordingly.

The user should never have to pick between `backbone-tasks-full-story`, `backbone-tasks-light-story`, and `backbone-tasks-bugs` themselves. That decision lives here.

---

## Step 0 — Load shared context

Before doing anything else, read in full:

- `/mnt/skills/user/backbone-context/role.md` — how to write (lean, no padding, flag assumptions)
- `/mnt/skills/user/backbone-context/product.md` — domain, audience, vocabulary

Other context files (personas, feature-domains, jira-project, story-template) are loaded by the child skills themselves once routing is decided. Do not preload them here.

---

## Step 1 — Handle the empty / introductory case

If the user invokes this skill without describing any work (e.g., just `/backbone-tasks` with no follow-up, or asks "what does this do?"), respond briefly:

> This is the entry point for Backbone Jira work. Describe the change, fix, or feature you need in plain language — I'll route it to the right format (full story, light story, or bug) and draft the ticket. If the request mixes a bug and a new development, I'll ask you to split it first.

Then stop and wait for input.

---

## Step 2 — Check for explicit override

If the user's input contains an explicit child-skill invocation (`/backbone-tasks-full-story`, `/backbone-tasks-light-story`, `/backbone-tasks-bugs`, or phrases like "use backbone-tasks-bugs", "run backbone-tasks-light-story"), **respect that choice without analysis**.

- Announce briefly: "Routing to `backbone-tasks-{type}` as requested."
- Invoke the named child skill, passing through the user's full input.
- Do not apply the routing rules in Step 3.

---

## Step 3 — Route by scope

Apply these rules **in order**. The first match wins.

### 3a. Mixed request — refuse and ask to split

If the input describes both **a defect AND new development** in the same request, do NOT route. Respond:

> This request mixes a bug fix and new development. By convention these should be separate tickets — bugs and stories track differently and have different review paths. Could you split this into two requests so I can process each one cleanly?

Then stop. Do not proceed until the user provides a single-purpose request.

**How to detect mixed requests:**
- Bug language (broken, fails, regression, incorrect behavior, "should be X but shows Y") + new-feature language (add, introduce, build, new flow, new screen, new field)
- Two distinct sentences where one describes a defect and the other describes an addition
- An input that says something like "while we're at it, also add..."

Adding error handling or validation to a new feature is **not** a mixed request — it's part of the same story.

### 3b. Bug

Route to `backbone-tasks-bugs` when the input has any of:

- Uses the bug template structure (Environment / Steps to reproduce / Data / Expected / Actual) — even partially
- Reports a defect: words like "broken", "doesn't work", "fails", "wrong", "incorrect", "regression", "issue", "throws an error"
- Includes "Expected" / "Actual" framing
- Describes reproducing steps for a problem
- Is about behavior that *used to work* or *should work* but doesn't

**Important — preserve user's bug template:**
If the input already follows the user's standard bug template format, pass it through to `backbone-tasks-bugs` with a note that the structure is authoritative and should be preserved rather than restructured.

### 3c. Full story

Route to `backbone-tasks-full-story` when the scope of the change is significant. Signals:

- **New capability** — a feature that didn't exist before (e.g., "cross-check functionality", "new report", "new export")
- **New page, new screen, new flow, or new persona involved**
- **New data model, new endpoint, or new permission structure**
- **PRD attached or referenced** (lite or full)
- **Supporting artifacts** — prototype, design mockup, detailed requirements document
- **Multi-component scope** — even if only one layer (e.g., FE) needs dev work, the *concept* of the change spans multiple pages, integrations, or behaviors
- **Cross-references between existing entities** that didn't previously interact

**Key principle — route by scope, not by effort:**
A change can be "FE-only dev work" and still be a full story if the *concept* is a new capability. The dispatcher cares about what the change IS, not how much code it takes. If the user describes a new behavior, integration, or feature — even if implementation is small — it's a full story.

### 3d. Light story

Route to `backbone-tasks-light-story` when the scope is small and surgical:

- **Adding or removing a small number of fields** (typically 1–3) on an existing page
- **Adding a filter or column** to an existing table
- **Tweaking a single validation** rule
- **Removing obsolete options** (buttons, permissions, fields no longer used)
- **Copy or label changes**
- **Permission adjustments** that follow a clear before/after pattern on existing functionality
- **Small UI tweaks** that don't introduce new flows

Light stories modify what already exists. They don't introduce new concepts.

### 3e. Ambiguous

If the input could plausibly be light OR full and the difference matters, ask **one** focused question — not a checklist. Examples:

- "This sounds like adding a filter to the existing report — is that right, or is there more to it (new columns, new logic, new export)?"
- "Is this a tweak to the existing X page, or a new capability that doesn't exist yet?"

Once the user clarifies, route immediately. Do not ask follow-ups beyond the routing question — those belong to the child skill.

---

## Step 4 — Announce and invoke

### When routing is certain (Steps 3b, 3c, 3d with no ambiguity)

Announce in one line and invoke immediately. No confirmation needed:

> Routing to `backbone-tasks-{type}` — {one-line reason}.

Then invoke the chosen child skill with the user's full input.

**Examples of one-line reasons:**
- "scope is a new cross-check capability spanning portal creation and the regulations table"
- "scope is two small changes to an existing table (new column + new filter)"
- "input uses the standard bug template"

### When routing required a clarifying question (Step 3e)

After the user answers, invoke directly without re-announcing — the routing decision is now obvious from the exchange.

---

## Step 5 — Hand off to the child skill

When invoking a child skill:

- Pass the user's full original input (and any clarifying answers from Step 3e) verbatim
- For bugs that arrived in the user's template format, add an explicit note: "The input uses the user's standard bug template — preserve the structure as-is rather than restructuring."
- Let the child skill take over from there — it handles drafting, Jira-field gathering, and creation

---

## Routing examples

### Example A — full story (clear)

**Input:**
> "We need a new cross-check functionality in the back office. The portal creation page should cross-reference the regulations table and warn integration managers if values don't match. Endpoints exist. Prototype attached. FE-only dev."

**Decision:** Full story.
**Reason:** New capability (cross-check), spans two pages (portal creation + regulations), prototype attached. FE-only is about effort, not scope.

**Response:**
> Routing to `backbone-tasks-full-story` — scope is a new cross-check capability between portal creation and the regulations table.

→ Invoke `backbone-tasks-full-story` with the full input.

---

### Example B — light story (clear)

**Input:**
> "On the native systems configurations page, display the TYPE column in the table and add a TYPE filter."

**Decision:** Light story.
**Reason:** One column + one filter on an existing page. No new concept.

**Response:**
> Routing to `backbone-tasks-light-story` — scope is one new column and one new filter on an existing page.

→ Invoke `backbone-tasks-light-story` with the full input.

---

### Example C — light story (permission cleanup)

**Input:**
> "Internal story for permissions. Delete, submit, approve are obsolete after the rework. Remove them. As a general rule: viewing portal currency config = read; changing it = right."

**Decision:** Light story.
**Reason:** Permission adjustment on existing functionality with a clear before/after pattern. No new concept.

**Response:**
> Routing to `backbone-tasks-light-story` — scope is removing obsolete permission options and adjusting access rules on existing functionality.

→ Invoke `backbone-tasks-light-story` with the full input.

---

### Example D — bug (uses template)

**Input:**
> ```
> Environment: staging
> Steps to reproduce:
> 1. Open portal config
> 2. Click save without changes
> Expected: no-op
> Actual: 500 error
> ```

**Decision:** Bug.
**Reason:** Input follows the user's bug template format.

**Response:**
> Routing to `backbone-tasks-bugs` — input uses the standard bug template.

→ Invoke `backbone-tasks-bugs` with the full input + note to preserve template structure.

---

### Example E — mixed (refuse)

**Input:**
> "The date filter on the RTP report is broken — shows the wrong range. While we're at it, let's also add a game-type filter."

**Decision:** Refuse — mixed request.

**Response:**
> This request mixes a bug fix (broken date filter) and new development (new game-type filter). Could you split this into two separate requests? I'll process each one cleanly that way.

→ Stop. Do not route.

---

### Example F — explicit override

**Input:**
> "/backbone-tasks-light-story add a TYPE column to the native systems config page"

**Decision:** Respect the explicit override.

**Response:**
> Routing to `backbone-tasks-light-story` as requested.

→ Invoke `backbone-tasks-light-story` with the full input. Skip the analysis.

---

### Example G — ambiguous

**Input:**
> "Update the RTP distribution report."

**Decision:** Ambiguous — could be light (small tweak) or full (significant rework).

**Response:**
> Quick clarification before I draft this: is this a tweak to the existing report (e.g., new filter or column), or a more significant rework (new behavior, new layout, new data)?

→ Wait for answer, then route.

---

## What this skill does NOT do

- It does not draft tickets itself — that's the child skill's job
- It does not gather Jira fields (Stream, Priority) — that's the child skill's job
- It does not create issues in Jira — that's the child skill's job
- It does not write the actual story content — it just decides which skill should
