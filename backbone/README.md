# Backbone Skills

Jira workflow automation for a back office product team. This suite covers the full ticket lifecycle — from writing stories and bugs to generating release notes and publishing to Slack.

---

## Skills in this suite

| Skill | What it does |
|---|---|
| [`backbone-tasks`](./backbone-tasks/) | **Entry point.** Describe work in plain language — it decides whether to route to full story, light story, or bug. |
| [`backbone-tasks-full-story`](./backbone-tasks-full-story/) | Writes full-scope Jira stories for new features, new capabilities, and multi-component work. Auto-generates BE + FE subtasks. |
| [`backbone-tasks-light-story`](./backbone-tasks-light-story/) | Writes lightweight stories for small, surgical changes — new fields, filters, permission tweaks, copy changes. |
| [`backbone-tasks-bugs`](./backbone-tasks-bugs/) | Writes Bug tickets using a structured template (Environment / Steps / Data / Expected / Actual). |
| [`backbone-release-notes`](./backbone-release-notes/) | Generates dual-format release notes (Confluence table + Slack post) from tickets in "Ready for deploy". Includes pre-flight checks and a Slack deeplink for one-click publishing. |
| [`backbone-context`](./backbone-context/) | Shared reference files (product domain, personas, Jira config, story template). Not invoked directly — loaded by other skills. |

---

## How the suite is structured

```
backbone/
├── backbone-tasks/              ← start here for story/bug writing
│   └── SKILL.md
├── backbone-tasks-full-story/
│   └── SKILL.md
├── backbone-tasks-light-story/
│   └── SKILL.md
├── backbone-tasks-bugs/
│   └── SKILL.md
├── backbone-release-notes/
│   └── SKILL.md
└── backbone-context/            ← shared reference, not invoked directly
    ├── SKILL.md
    ├── feature-domains.md
    ├── jira-project.md
    ├── personas.md
    ├── product.md
    ├── role.md
    └── story-template.md
```

---

## Typical workflows

**Writing a new story**
> Invoke `/backbone-tasks` and describe the work. The router decides full vs light scope and hands off automatically.

**Reporting a bug**
> Invoke `/backbone-tasks` and paste your bug report (or use the template format). Routes to `backbone-tasks-bugs` automatically.

**Generating release notes**
> Invoke `/backbone-release-notes`. The skill prompts for scope (which Streams), runs pre-flight checks, fetches Jira, and produces Confluence + Slack formats with a one-click publish link.

---

## Adapting to your project

All project-specific configuration lives in `backbone-context/`:

- **`jira-project.md`** — project key, Stream field ID and values, Priority values, subtask type
- **`product.md`** — domain description, audience, vocabulary
- **`personas.md`** — the recurring user roles in your product
- **`feature-domains.md`** — the main problem areas / modules
- **`story-template.md`** — the canonical section structure for stories

Edit those files and the skills adapt automatically. No changes needed to individual `SKILL.md` files for most customizations.

For the release notes Slack channel, edit `backbone-release-notes/SKILL.md` and update the channel name directly.

---

## Installation order

Install these folders in any order, but install **all of them** — the child skills (`backbone-tasks-full-story`, etc.) and `backbone-release-notes` depend on `backbone-context/` being present.

1. `backbone-context/`
2. `backbone-tasks-full-story/`
3. `backbone-tasks-light-story/`
4. `backbone-tasks-bugs/`
5. `backbone-tasks/`
6. `backbone-release-notes/`
