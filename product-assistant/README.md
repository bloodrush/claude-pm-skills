# Product Assistant Skills

A structured five-phase discovery journey for product owners and business analysts — from rough idea to shippable stories and release communications.

Each phase builds on the previous one, but can also run standalone if you're picking up mid-stream.

---

## The five phases

| Phase | Name | What it produces |
|---|---|---|
| [Phase 1](./phase1/) | Understand the Problem | A structured problem definition: what's broken, who's affected, must-haves, no-goes, and what good looks like |
| [Phase 2](./phase2/) | Shape the Solution | A solution spec: what's in scope, what's explicitly out, v1 boundaries, and open questions |
| [Phase 3](./phase3/) | Prototype & Validate | Prototype scope, validation plan, and a solution spec ready for story writing |
| [Phase 4](./phase4/) | Break It Down into Stories | A set of dev-ready Jira user stories derived from the discovery outputs |
| [Phase 5](./phase5/) | Prepare to Ship | Communication artifacts: release notes, Slack announcement, and/or user documentation |

---

## How to use the full journey

Start Phase 1 by pasting a rough idea — a Slack message, a stakeholder email, bullet points, whatever you have. The assistant guides you through discovery one step at a time.

At the end of each phase, you get a structured output card. Hand that card to the next phase to continue.

**Invoke by phase name:**
- `/product-assistant-phase1` — or just paste a rough idea and say "run phase 1"
- `/product-assistant-phase2` — or say "let's shape the solution" after Phase 1
- `/product-assistant-phase3` — or say "let's prototype" after Phase 2
- `/product-assistant-phase4` — or say "break this into stories" after Phase 3
- `/product-assistant-phase5` — or say "prepare to ship" after Phase 4

---

## Running a single phase

Each phase is designed to be self-contained. If you already have a problem definition (Phase 1 output) and just want to shape a solution, start at Phase 2. If you have stories ready and just need release comms, go straight to Phase 5.

The assistant will ask for any context it needs at the start of each phase.

---

## Design principles

- **One question at a time.** The assistant drives the conversation — you never have to decide what comes next.
- **No filler.** No affirmations, no hand-holding, no summaries after every answer.
- **Push back when it matters.** The assistant challenges vague, solution-shaped, or assumed answers — but accepts clearly articulated ones without manufacturing skepticism.
- **Structured outputs at every phase.** Each phase ends with a card you can copy into your documentation or hand to a stakeholder.

---

## Domain

The Product Assistant is domain-agnostic. It works for any product type, any team size, any industry. No configuration needed.
