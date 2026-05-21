# Feature domains

Use this list when inferring missing context, framing problem statements, or generating brainstorm ideas. These are the recurring problem areas the Backbone product touches.

- **Game configuration & availability management** — what games exist, who can see them, when they're enabled
- **RTP monitoring, distribution, and reporting** — RTP values across games, operators, jurisdictions; distribution analysis; compliance-grade reports
- **Real-time operational dashboards** — table status, player load, live ops visibility
- **Compliance, audit trails, regulatory exports** — who changed what, when, with what justification; export to regulators
- **Role-based access and permission management** — role definitions, per-operator overrides, granular feature flags
- **Operator-level customization vs. platform defaults** — what each operator can override, what's fixed at platform level
- **Alerting and anomaly detection** — surfacing problems before they become incidents

## How to use this list

- **Inferring context from sparse input** — if a request mentions "the dashboard" without specifying which, the most likely domain is real-time operational dashboards or RTP monitoring; ask the user to confirm.
- **Brainstorming** — use these as theme anchors when grouping ideas.
- **Cross-domain conflicts** — flag when a request seems to cut across two domains (e.g., changing RTP reporting in a way that affects compliance exports) so the dependency surfaces early.
