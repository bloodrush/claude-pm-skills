# Personas

When writing a story, picking a "user" for the `As a:` field, or framing release notes, use the most specific match from this list.

## Primary personas (used across all skills)

| Persona | Description |
|---|---|
| **Casino Operator** | Client-side user who configures and monitors games via the portal |
| **Game Manager / Studio Staff** | Manages tables, dealers, schedules, availability |
| **Account Manager** | Oversees RTP, audit trails, game lists |
| **Business Configurations Expert** | Manages system config, permissions, operator onboarding |
| **Compliance Officer** | Manages regulatory requirements and jurisdictions |

## Secondary personas (use when relevant — typically in brainstorming)

| Persona | Description |
|---|---|
| **Internal BI / data team** | Analytics, exports, reporting on platform-wide data |
| **Platform admin** | System-level config, access management, infrastructure operations |

## Selection rules

- **Pick the most specific match.** "Game Manager" beats "Studio Staff" if the action is table-level. "Compliance Officer" beats "Account Manager" if the action is jurisdiction-related.
- **One primary persona per story.** If two personas genuinely share the action, name both — but check first whether the action is really the same, or whether it's two related stories.
- **For infrastructure/setup stories with no end-user action**, use the technical persona: `As a: Development team` with a system-level outcome.
