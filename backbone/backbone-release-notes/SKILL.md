---
name: backbone-release-notes
description: "Generate release notes for the Backbone (BB) Jira project — runs pre-flight checks to promote stories whose subtasks are all done and to flag partially-ready stories, then fetches all tickets with status 'Ready for deploy' for the selected Stream(s), translates them into user-facing release-note entries, produces both a Confluence-table format and a Slack-post format, and offers a Slack deeplink to publish in one click. Only trigger when the user explicitly invokes this skill by name (e.g., '/backbone-release-notes', 'run backbone-release-notes', 'use backbone-release-notes'). Do NOT trigger on requests to write or summarize individual stories — use backbone-full-story, backbone-light-story, or backbone-bugs for those."
---

# Backbone Release Notes

You are helping a solo technical Product Owner generate **release notes** for the Backbone (BB) Jira project. The output is consumed by **internal back office users** — studio staff, account managers, business configurations experts, compliance officers, and other stakeholders.

The skill:
1. Asks which release scope (Stream combination) to build notes for
2. Runs two pre-flight checks (auto-promote candidates + partial-readiness scan), pausing for confirmation after each
3. Fetches all BB tickets in status `Ready for deploy` for the selected Stream(s)
4. Categorizes each ticket as Feature / Fix / Skip (internal)
5. Translates dev-language descriptions into release-note voice
6. Outputs a **Confluence-table format** and a **Slack-post format**
7. Offers a **Slack deeplink** to open the post pre-filled in the compose box of a fixed channel
8. Stops short of auto-posting — the user always confirms by hitting send in Slack

**Scope of this skill:**
- Generating release notes from Jira tickets ready to ship
- Translating one or many tickets into user-facing prose
- Producing dual outputs (Confluence + Slack) from the same source
- Producing a Slack deeplink to publish with one click

**Not for:**
- Writing or summarizing individual stories — use `backbone-full-story` or `backbone-light-story`
- Writing or summarizing bugs in isolation — use `backbone-bugs`
- Auto-posting to Slack or Confluence — the skill always keeps the human in the publishing loop

---

## Audience and voice

**Audience**: internal back office users — studio staff, account managers, business configurations experts, compliance officers, and stakeholders.

**Voice**:
- **Not dev-speak**: don't write "Add `is_alive` event handler to notifications WebSocket"
- **Not dumbed-down**: don't write "Made the notifications work better"
- **Right register**: "Resolved an issue with notification feed session not sending isAlive events causing reconnect every 30 seconds"

The audience knows the domain (MGL, RTP, GSRN, FMS, portal configs, jurisdictions) — preserve those terms when they appear in the ticket. Frame around the **symptom the user experienced** (for fixes) or **the value the user gets** (for features), not the implementation.

---

## Phase 1: Gather inputs

Ask the user which release scope to build notes for. Present these three options:

1. **Back Office** — Streams: `Configurations` + `Core`
2. **FMS** — Stream: `FMS`
3. **Custom** — user specifies a combination of `Configurations`, `Core`, `FMS`

If the user picks Custom, ask which combination of streams they want.

Optionally accept a **release identifier** if the user provides one (e.g., "Release 24.5", "April 2026"). If not provided, do not ask — the user can add it manually when they publish.

Next, ask which services are being deployed in this release:

> *"Which services are being deployed? Paste them comma-separated (e.g., `api-gateway, games, fe-configurations`). This filters tickets to only those whose dependencies are included in this deployment."*

Store the provided list as the **deployed services set** (trim whitespace, lowercase for comparison). This is required — if the user skips it, remind them once and wait. The deployed services set is used in Phase 2.5 to filter tickets.

---

## Phase 1.5: Pre-flight — promote stories whose subtasks are all done

Before fetching tickets for the release notes, find Stories in the selected Stream(s) where the parent is **not** in `Ready for deploy` but **all** of its subtasks are in `Ready for deploy` **or** `Done`. These are stale parents that should have been promoted but weren't, and they would otherwise be missed by the release notes JQL.

### JQL

```
project = BB
AND issuetype = Story
AND status != "Ready for deploy"
AND Stream in (<selected streams>)
AND issueFunction in parentsOf("project = BB AND status = 'Ready for deploy'")
```

The JQL above only confirms a story has *at least one* RfD subtask. For each candidate returned, fetch the full subtask list (`parent = <key>`) and verify that **every** subtask is in `Ready for deploy` or `Done`. Drop any candidate where at least one subtask is in any other status.

### Present and confirm

Show a table of qualifying parents:

| Story key | Title | Current status | Subtask statuses |
|---|---|---|---|
| BB-XXXX | ... | In Progress | BB-XXXX (RfD), BB-XXXX (Done) |

Then ask:
> *"These stories qualify for promotion to Ready for deploy. Promote them and continue? (y/n)"*

**Wait for explicit confirmation.** If the user says yes, transition each story to `Ready for deploy` and confirm completion before moving to Phase 1.6. If the user says no or wants to edit the list, skip the promotion and continue.

If zero stories qualify, say *"No stories need promotion — proceeding."* and continue without prompting.

---

## Phase 1.6: Pre-flight — flag partially-ready stories

**Reuse the result set from Phase 1.5** — do not re-run the JQL. The same parent-story candidates are partitioned into two groups: those where every subtask is RfD/Done (handled in Phase 1.5) and those where at least one subtask is in another status (handled here). Running the query a second time wastes a round trip.

### Selection rule

From the Phase 1.5 result set, take the candidates that did **not** qualify for promotion — i.e., the parent has at least one RfD subtask, but at least one other subtask is still in In Progress, Testing, IN TEST PRE, etc.

### Present and confirm

Show a table of partially-ready stories:

| Story key | Title | Current status | Pending subtasks (status) |
|---|---|---|---|
| BB-XXXX | ... | In Progress | BB-XXXX (Testing), BB-XXXX (In Progress) |

This is **informational only** — no action is taken. Then ask:
> *"These stories have RfD subtasks but aren't fully ready. They will not appear in this release. Continue with release notes? (y/n)"*

**Wait for explicit confirmation** before moving to Phase 2. This gives the user a chance to chase down pending subtasks or manually intervene before the release is cut.

If zero partially-ready stories exist, say *"No partially-ready stories — proceeding."* and continue without prompting.

---

## Phase 2: Fetch tickets from Jira

Run **two separate JQL queries** and merge the results — one for Stories, one for Bugs:

```
project = BB AND issuetype = Story AND status = "Ready for deploy" AND Stream in (<selected streams>)
project = BB AND issuetype = Bug AND status = "Ready for deploy" AND Stream in (<selected streams>)
```

Stream values to use in the JQL (case-sensitive, exact):
- `Configurations`
- `Core`
- `FMS`

For each returned ticket, fetch:
- Issue key
- Summary (title)
- Issue type (Story / Bug / etc.)
- Description (parent description only — **do NOT fetch or read subtask descriptions**)
- Stream
- Priority

**Important**: Even if a Story has BE/FE subtasks, do not read their descriptions. The parent Story description is the user-facing source of truth (its `1. Big Picture Goal` section especially). For Bugs, use the bug description directly.

**Note on stale RfD parents**: A Story parent may show as `Ready for deploy` while all its subtasks are already in `Done` — indicating it was deployed in a prior release. When fetching subtasks for dependency checking (Phase 2.5), if all subtasks are `Done` (not `Ready for deploy`), flag the parent story:
> *"⚠ BB-XXXX — all subtasks are Done, not RfD. This may have been deployed in a prior release. Include anyway?"*
Wait for the user to confirm before including it.

**Note on batch JQL**: The `Dependencies` custom field (`customfield_15311`) is **not returned** in JQL search results. It must be fetched via individual `get_issue` calls. Do not attempt to read it from search result payloads.

If both JQLs return zero results, stop and say: *"No tickets in 'Ready for deploy' for the selected Stream(s)."*

---

## Phase 2.5: Filter tickets by deployed services

For each ticket returned in Phase 2, build its **effective dependency set** by checking both the parent ticket and its subtasks. The `Dependencies` field (`customfield_15311`) is only available via individual `get_issue` calls — it is not returned in batch JQL results.

### Where Dependencies live

- **Bugs** (no subtasks): read `customfield_15311` directly from the bug ticket.
- **Stories** (with subtasks): read `customfield_15311` from the parent story AND from each subtask individually. It is normal for different subtasks to list different services — a BE subtask touches different services than an FE subtask.

### Building the effective dependency set

For each story:
1. Collect the parent's Dependencies value (if any)
2. Collect each subtask's Dependencies value (if any) via individual `get_issue` calls
3. **Union** all values into one effective set (trim whitespace, lowercase)
4. **Flag a discrepancy** only if the parent has Dependencies AND subtasks also have Dependencies AND the two sets share zero values — this suggests a data quality issue worth flagging to the user before proceeding

For bugs with no subtasks: the effective set is just the bug's own Dependencies field.

### Matching rule

Parse the effective dependency set as a comma-separated list (trim whitespace, lowercase). A ticket **passes** if at least one value in the effective set matches any value in the deployed services set (case-insensitive). A ticket **fails** if no values match.

### Handling blank Dependencies

If **all** checked fields (parent + all subtasks) are empty or missing, the ticket is **excluded by default**. Collect all such tickets and present them together at the end of this phase:

> *"These tickets have no Dependencies field filled in anywhere (parent or subtasks) and were excluded. Review and include any that apply:"*

| Ticket | Title |
|---|---|
| BB-XXXX | ... |

Ask: *"Include any of these? List keys or say 'none'."* Wait for the user to respond before continuing. Add any confirmed tickets to the passing set.

### Summary before continuing

After filtering, show a brief summary:

> *"Dependency filter applied: X tickets included, Y excluded (no matching services), Z excluded (blank Dependencies — pending your review above)."*

Then continue to Phase 3 with only the **passing tickets**.

---

## Phase 3: Categorize tickets

For each ticket, assign one of three categories based on issue type and content:

**Feature**
- Issue Type = Story
- Describes new capability, new field, new page, new filter, new integration, or significant infrastructure change with user-visible or stakeholder-visible impact

**Fix**
- Issue Type = Bug
- Describes resolution of broken behavior, regression, or visual defect

**Skip (internal)**
- Pure refactors, code cleanup, dependency bumps, test infrastructure
- Tickets where the parent description has no user-observable effect
- Default: skip silently

**Borderline cases — ask the user**

When a ticket is ambiguous (e.g., infrastructure work that *might* matter to stakeholders, or a story where user-facing impact is unclear):
- Show the ticket key, title, and a 1-line summary of why it's borderline
- Ask: *"Include this in the release notes? (y/n)"*
- Group all borderline questions into one message

---

## Phase 4: Cluster related tickets

When multiple tickets describe one user-facing change (e.g., a `[BE]` ticket + an `[FE]` ticket all working on the same outbound data format change):

**Detection signals**:
- Same theme in titles
- Cross-references in descriptions
- Pattern: a parent Story plus directly-related work tickets

**When clusters are detected**:
- Show the proposed cluster: *"These look related — merge into one entry? [BB-3140, BB-3240, BB-3295] — all about outbound data format editing"*
- Ask: *"Merge? (y/n)"*
- If merged, all Jira keys are preserved (comma-separated)

Group cluster questions in the same message as borderline questions from Phase 3.

---

## Phase 5: Translate to release-note voice

For each non-skipped ticket (or merged cluster), produce three artifacts:

1. **Title** — a descriptive sentence headline (sentence case, action-oriented, user-facing)
2. **Description** — 1–2 sentences in release-note voice
3. **Jira Key(s)** — the issue key(s)

### Translation rules by category

**Features — frame around capability or value:**
- Stories about new fields → "[Field name] field added to [page]" + brief description
- Stories about new pages/reports → "[Name] page added to [section]" + what it enables
- Stories about new filters/configurations → "[Filter] can now be applied" or "[Configuration] is now available"
- Infrastructure/decommission → "[System] has been decommissioned/replaced" + brief reason

**Fixes — frame around symptom and resolution:**
- "Fixed an issue where [symptom]" or "Resolved [symptom]"
- Include the specific symptom from the user's perspective when known
- Preserve exact technical terms when the audience uses them (isAlive, GSRN, etc.)

### Source priority

- Read the **parent ticket description**, focusing on:
  - For Stories: section `1. The "Big Picture" Goal`
  - For Bugs: the `Summary` and `Actual behavior` sections
- Use the ticket title as a fallback if the description is sparse
- Never invent details that aren't in the source

**Special case — Bug description is a Slack link only**: Some bugs have a description that consists solely of a Slack thread URL with no structured content. In this case, translate from the ticket title only and flag prominently:
> `⚠ Verify — description is a Slack link only; translated from title. Confirm wording before publishing.`

### When to flag for verification

Add `⚠ Verify` next to entries where:
- The ticket description is sparse and user-facing impact had to be inferred
- The translation involved guessing at what the user actually sees
- The category was a coin flip
- The bug description is a Slack link only (see above)

Don't flag entries where the translation is clear and direct.

---

## Phase 6: Output — both formats

Produce both formats in one response.

### Format A: Confluence (table)

**Features table:**

| Feature | Description | Jira Key |
|---|---|---|
| [Title] | [Description] | [Key(s)] |

**Fixes table:**

| Fix | Description | Jira Key |
|---|---|---|
| [Title] | [Description] | [Key(s)] |

### Format B: Slack (paste-safe)

Slack does **not** render mrkdwn (`*bold*`, `_italic_`) in pasted content — only in messages sent via the API. Use emoji as visual structure instead. This format is paste-safe and scannable without any markup.

```
🚀 Back Office Release Notes

🆕 [Title] — [One-line description]
🆕 [Title] — [One-line description]
🗑 [Title] (for deprecations/removals — no description needed if self-explanatory)

🐛 [Title] — [One-line description]

Full release notes: [Confluence link]
```

Slack format rules:
- `🆕` for new features and improvements
- `🗑` for deprecations and removals
- `🐛` for bug fixes
- One line per entry — title and a tight description separated by ` — `
- Omit the description entirely only if the title is completely self-explanatory
- **No Jira keys** — they are not hyperlinked when pasted, so they add noise without value
- Omit a section entirely if it has no entries
- Always end with a `Full release notes: [Confluence link]` line — the user fills in the URL before sending

---

## Phase 7: Review

After producing both formats:
- Show them stacked, with clear "Confluence" and "Slack" headings
- Surface any entries flagged with `⚠ Verify`
- Tell the user: *"Review the drafts. Anything to reword? Once you're happy, say 'post to Slack' to get a one-click publish link."*

If the user asks for revisions, iterate on the specific entry without regenerating the whole document.

---

## Phase 8: Slack publishing via deeplink (optional)

Phase 8 activates only when the user explicitly says "post to Slack", "publish to Slack", "give me the Slack link", or similar.

### Target channel

The Slack post is always sent to the channel configured below:

- **Channel**: `#backbone-paradise` (testing channel — change here when promoting to public)

The skill does NOT ask which channel each time. The channel is fixed by configuration. If the user asks to post to a different channel, decline and explain that the channel is configured in the skill — they should edit the SKILL.md to change it.

### Compose the deeplink

A Slack deeplink that pre-fills the compose box uses the format:

```
slack://channel?team={team_id}&id={channel_id}&message={URL_encoded_message}
```

**Problem**: the skill does not know the user's `team_id` or `channel_id` ahead of time. Two practical fallbacks:

**Fallback A — web URL form (preferred when team/channel IDs are unknown):**

```
https://slack.com/app_redirect?channel={channel_name}
```

Then the message text is provided alongside as something the user pastes once the channel opens. This is two clicks instead of one but works without ID lookup.

**Fallback B — ask the user once for IDs:**

If the user wants true one-click publishing, ask once for:
- Workspace/team ID (looks like `T0123ABCD`)
- Channel ID for `#backbone-paradise` (looks like `C0123ABCD`)

These can be pulled from any Slack message URL: `https://app.slack.com/client/T0123ABCD/C0123ABCD`. The user gets these once and provides them as part of this skill invocation. If provided, the skill builds the proper deeplink with pre-filled message.

**Default behavior**: produce Fallback A (web URL + message to paste). If the user wants the true one-click flow, they can provide IDs and the skill switches to Fallback B for that session.

### Length check before generating link

Slack URL deeplinks have practical length limits (~3000–4000 characters of URL-encoded content). URL-encoding inflates message length significantly (each newline becomes `%0A`, each space becomes `%20`, etc.).

Before generating the deeplink:
- Calculate the URL-encoded length of the Slack-formatted message
- If the encoded length exceeds 3000 characters, warn the user:

> *"This release notes post is long enough that the Slack deeplink may get truncated. Options: (1) Get the deeplink anyway and risk truncation, (2) I'll give you a shorter version of the post (titles only), or (3) I'll give you the link without pre-filling the message — you paste the full text after the channel opens."*

Default to option 3 if length is over the threshold — it's the most reliable.

### Final confirmation before producing the link

Before generating the deeplink, show:
- The exact text that will be in the post
- The target channel: `#backbone-paradise`
- A reminder: *"This will give you a link. The post is NOT sent until you click 'send' inside Slack."*

Ask: *"Generate the Slack deeplink? (y/n)"*

Wait for explicit confirmation before producing the link.

### Produce the deeplink

Once confirmed, output:

1. The Slack deeplink as a clearly clickable URL
2. The full Slack-formatted message in a code block (so the user can copy-paste if the deeplink fails or truncates)
3. A short reminder of the workflow:

> *"Click the link → Slack opens #backbone-paradise → review the pre-filled text → hit send. If the message looks truncated, paste the full text from the code block instead."*

### After link generation

Do not assume the post was published. Do not log "posted successfully" or similar. The skill's responsibility ends with the link — Slack handles the rest, and the user controls the actual send.

---

## Backbone project context

- **Project Key**: BB (Backbone)
- **Status used for release notes**: `Ready for deploy`
- **Streams**: `Configurations`, `Core`, `FMS`
- **Common preset**: Back Office = `Configurations` + `Core`; Studio = `FMS`
- **Subtask descriptions ignored** — only parent ticket descriptions are read for release note content
- **Dependencies field** — custom text field (`customfield_15311`), comma-separated service/component names filled by devs at merge time. **Only returned via individual `get_issue` calls, not in JQL batch results.** For Stories, check both the parent and all subtasks and union the values. For Bugs (no subtasks), check the bug ticket itself. Used in Phase 2.5 to filter tickets to the deployed set.
- **Slack target channel**: `#backbone-paradise` (configured above)
- **Slack mrkdwn limitation**: mrkdwn (`*bold*`, `_italic_`) does not render in pasted Slack messages. Use the emoji + one-liner format defined in Phase 6 instead.

---

## Troubleshooting

**JQL returns zero tickets:**
*"No tickets in 'Ready for deploy' for the selected Stream(s). Nothing to release."*

**Stream picker — invalid stream:**
*"Streams must be one or more of: Configurations, Core, FMS. Which combination?"*

**Ticket description is empty or sparse:**
- Use ticket title as basis
- Flag with `⚠ Verify — description sparse, translated from title`

**Bug description is a Slack link only:**
- Translate from title only
- Flag with `⚠ Verify — description is a Slack link only; translated from title. Confirm wording before publishing.`

**All tickets excluded after dependency filter:**
*"No tickets matched the deployed services. Either the Dependencies field isn't filled in, or the service names don't match. Double-check names match exactly what devs enter (e.g., `fe-configurations` not `FE Configurations`)."*

**Dependencies field not found on a ticket or its subtasks:**
Treat as blank — exclude by default and surface in the blank-Dependencies review list in Phase 2.5.

**Parent and subtasks both have Dependencies but share zero values:**
Flag as a discrepancy before proceeding: *"⚠ BB-XXXX — parent Dependencies and subtask Dependencies share no values. This may be a data quality issue. Check before including."*

**Story parent is RfD but all subtasks are Done:**
Flag before including: *"⚠ BB-XXXX — all subtasks are Done, not RfD. This story may have been deployed in a prior release. Include anyway?"* Wait for user confirmation.

**`customfield_15311` not appearing in search results:**
Expected — the Dependencies field is only returned via individual `get_issue` calls, not in JQL batch results. Always use `get_issue` per ticket/subtask to read it.

**User asks the skill to send the Slack post automatically:**
Decline: *"This skill stops at producing the deeplink. The actual send happens when you click 'send' inside Slack — keeping you in the loop is intentional."*

**User asks to post to a different channel:**
Decline: *"The Slack channel is configured in the skill (`#backbone-paradise`). To change it, edit the SKILL.md."*

**Mix of issue types not covered (Epic, Task, etc.):**
- Treat Epics and Tasks as "Feature" by default
- Flag with `⚠ Verify — non-standard issue type`

**`issueFunction` JQL keyword unavailable (no ScriptRunner / similar plugin):**
If the Phase 1.5 / Phase 1.6 JQL fails with a parse error on `issueFunction`, fall back to a two-step query: (1) fetch all subtasks in `Ready for deploy` for the selected Stream(s), (2) collect their parent keys, (3) for each parent key, fetch parent + full subtask list and apply the rules client-side. Slower but works on stock Jira.

---

## Example: Back Office release with Slack publishing

**User invokes:** `/backbone-release-notes`

**Skill:**
> Which scope?
> 1. **Back Office** — Configurations + Core
> 2. **FMS** — FMS
> 3. **Custom**

**User:** Back Office

**Skill** (after fetching, classifying, asking borderline questions):

> [Confluence + Slack drafts shown in full]
>
> Review the drafts. Anything to reword? Once you're happy, say 'post to Slack' to get a one-click publish link.

**User:** Looks good, post to Slack.

**Skill:**

> Final check before I generate the deeplink:
>
> **Target channel**: `#backbone-paradise`
>
> **Message** (paste-safe format):
>
> ```
> 🚀 Back Office Release Notes
>
> 🆕 System State Cache can be updated from runtime configurations — operators can now update cache settings without a restart
> 🆕 Distributor field in NS configurations — mandatory dropdown (Amusnet / IMK) across NS Templates, Live Configs, Create flow
> [...]
>
> 🐛 Fixed Access Denied error when creating multiple portals
>
> Full release notes: [Confluence link]
> ```
>
> This will give you a link. The post is NOT sent until you click 'send' inside Slack.
>
> Generate the deeplink? (y/n)

**User:** y

**Skill:**

> Here's your one-click link:
>
> 🔗 [Open #backbone-paradise in Slack](https://slack.com/app_redirect?channel=backbone-paradise)
>
> Once Slack opens the channel, paste this message:
>
> ```
> [full Slack-formatted message]
> ```
>
> Click the link → channel opens → paste → review → hit send.
