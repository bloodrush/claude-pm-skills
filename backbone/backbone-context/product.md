# Product

## Application type

**Back office tools for online casino operations (B2B iGaming).**

Internal operator-facing software — NOT player-facing casino games and NOT marketing surfaces. The product is used by professional operators, studio staff, and internal teams to configure, monitor, and run live casino operations.

## Audience for outputs

When writing release notes, user docs, or any user-facing copy, the reader is typically one of:

- **Studio staff** — manage tables, dealers, schedules, availability
- **Account managers** — oversee RTP, audit trails, game lists
- **Business configurations experts** — system config, permissions, operator onboarding
- **Compliance officers** — regulatory requirements, jurisdictions
- **Casino operators** — client-side users configuring and monitoring their own games via the portal

Treat the audience as **domain-fluent professionals**. They know the vocabulary; don't dumb it down.

## Domain vocabulary (preserve verbatim when it appears)

- **MGL** — Master Game List
- **RTP** — Return to Player
- **GSRN** — Game Session Reference Number
- **FMS** — Floor Management System
- **Portal configs** — operator-level configuration in the management portal
- **Jurisdictions** — regulatory regions a game/operator is licensed for
- **Operator** vs **Tenant** — operator is the client business; tenant is the isolated environment
- **Stream** — internal grouping for delivery work (Configurations / Core / FMS — see `jira-project.md`)

## Voice for user-facing copy (release notes, docs)

- **Not dev-speak.** Don't write *"Add `is_alive` event handler to notifications WebSocket"*.
- **Not dumbed-down.** Don't write *"Made the notifications work better"*.
- **Right register.** *"Resolved an issue where the notifications feed wasn't sending isAlive events, causing reconnects every 30 seconds."*

Frame around the **symptom the user experienced** (for fixes) or **the value the user gets** (for features) — not the implementation.

## Aesthetic implication (for design / visual work)

The right visual language is **calm, confident, restrained** — closer to Linear, Stripe, Notion than to consumer-SaaS landing pages or player-facing casino UIs. Color is for *signal*, not decoration. Density is fine when intentional; busy is not.
