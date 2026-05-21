# Story template

The canonical 6-section template for full-scope Backbone stories. Used by `backbone-full-story` and `product-assistant-phase4`.

## Template

Use this exactly. Do not add, remove, or rename sections.

```
[Story title — action-oriented, sentence case]


1. The "Big Picture" Goal
[What this story achieves at a product/feature level. 2–4 bullets or 2–3 sentences.]

2. User Persona & Action:
As a: [persona]
I want to: [action]
So that: [outcome]

3. State/Data Requirements:
- [What data must exist, be loaded, or be validated for this story to work]

4. Backend (BE) & API Requirements:
- [Endpoints, logic, rules, data processing the backend must handle]

5. Frontend (UI/UX) Requirements:
- [What the user sees and interacts with — field names, states, error messages, layout notes]

6. The "Specific Constraints":
- [Edge cases, error states, permissions, performance limits, audit requirements, out-of-scope boundaries]
```

## Writing principles

- **One story = one logical unit of work.** Not one per UI element. Not one per endpoint.
- **Always include at least one negative/error case** in section 6.
- **Be specific about field names, states, and error messages** in section 5 — vague UI descriptions create rework.
- **Flag assumptions explicitly** with `⚠ Assumption:` inline whenever something has been inferred rather than stated.
- **Do not pad.** If a section has nothing meaningful (e.g., a purely frontend story with no new API), say so directly: `- No new BE requirements — uses existing [endpoint name].`
- **Persona** in section 2 comes from `personas.md`. Use the most specific match.

## When to use this template

- Full-scope stories (new reports, new features, multi-page or multi-persona work) — use this template.
- Light stories (2–3 fields, single validations, copy tweaks) — use the lighter template in `backbone-light-story` instead, not this one.
- Bugs — use the bug template in `backbone-bugs`, not this one.
