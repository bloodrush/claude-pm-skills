---
name: backbone-context
description: "Shared reference files for Backbone (BB) skills — role framing, product/domain context, personas, feature domains, Jira project config, and the canonical story template. This skill is a passive container; it does not auto-trigger. Other skills (backbone-full-story, backbone-light-story, backbone-bugs, backbone-release-notes, brainstorm-features) load specific files from this folder by explicit path."
---

# Backbone Context

Shared reference files used across the Backbone skills. This skill itself does nothing — it just holds the source-of-truth files that other skills pull in.

## Files in this folder

- `role.md` — solo technical Product Owner framing (Backbone skills only)
- `product.md` — application type, audience, domain vocabulary
- `personas.md` — the five recurring user personas
- `feature-domains.md` — common problem areas in the domain
- `jira-project.md` — BB project key, Streams, Priorities, Subtask Type
- `story-template.md` — the canonical 6-section story template

## How to use these from another skill

In the calling skill's `SKILL.md`, add an explicit load step near the top, e.g.:

> **Step 0 — Load shared context.** Before doing anything else, read in full:
> - `/mnt/skills/user/backbone-context/product.md`
> - `/mnt/skills/user/backbone-context/personas.md`
> - `/mnt/skills/user/backbone-context/jira-project.md`

Only load the files the skill actually needs — don't pull all six by default.

## Maintenance

When any of these facts change (new persona, new Stream value, story template update), edit the file here. All skills that reference it pick up the change automatically on next run.
