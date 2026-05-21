# claude-skills

A collection of Claude skills for product managers and product owners — covering Jira workflow automation, structured product discovery, and release communications.

Built and maintained by a senior Technical Product Owner working on B2B back office applications.

---

## What are Claude skills?

Skills are reusable instruction sets for Claude. Each skill is a folder containing a `SKILL.md` file (and sometimes supporting reference files) that tells Claude exactly how to behave for a specific workflow. Install a skill once, invoke it by name, and Claude runs the workflow without you having to re-explain the context every time.

---

## Skill suites

### [`backbone/`](./backbone/)

Jira workflow automation for a back office product team. Covers story writing (full and light scope), bug tickets, and release notes — including Slack publishing.

> Designed around a specific Jira project (`BB`) with custom fields and Streams. Adaptable to other projects by editing `backbone-context/` reference files.

### [`product-assistant/`](./product-assistant/)

A structured five-phase discovery journey for product owners and business analysts — from rough idea to shippable stories and release communications.

> Designed to be used sequentially (Phase 1 → 5), but each phase can also run standalone.

---

## How to install a skill

1. Download the skill folder you want (e.g., `backbone/backbone-tasks/`)
2. In Claude, go to **Settings → Skills** and upload the folder
3. Invoke the skill by name in any conversation (e.g., `/backbone-tasks`)

To install a full suite, install each skill folder individually. Shared reference folders (like `backbone/backbone-context/`) must also be installed for the suite to work.

---

## Adapting skills to your context

These skills were built for a specific team and Jira setup. To adapt them:

- **Jira project key**: change `BB` to your project key in `backbone-context/jira-project.md` and in each `SKILL.md`
- **Streams / custom fields**: update `backbone-context/jira-project.md` with your field IDs and values
- **Product domain**: rewrite `backbone-context/product.md` and `backbone-context/personas.md` to reflect your product and users
- **Slack channel**: update the channel name in `backbone-release-notes/SKILL.md`

The `product-assistant/` suite is domain-agnostic and works without modification.

---

## Contributing

PRs welcome. If you adapt a skill for a different domain or Jira setup, consider submitting it as a variant.

For changes to existing skills: edit the relevant `SKILL.md`, describe what changed and why in the PR description.

---

## License

MIT
