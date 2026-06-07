# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

**This repo is single-context:** one `CONTEXT.md` at the root. There is no `CONTEXT-MAP.md`.

## Before exploring, read these

- **`CONTEXT.md`** at the repo root — the domain glossary (TTX, PPDR, Radio Quiet Zone / เขตคุมคลื่นชั่วคราว, agency roster, CBS chain). Read it first; don't re-derive the domain.
- **`docs/adr/`** — read ADRs that touch the area you're about to work in. (None exist yet; `/grill-with-docs` creates them lazily as decisions get resolved.)

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The producer skill (`/grill-with-docs`) creates them lazily when terms or decisions actually get resolved.

## File structure

Single-context repo (this one):

```
/
├── CONTEXT.md
├── docs/adr/            ← created lazily by /grill-with-docs
└── scenarios/ · event-rpg/ · _raw/ · concepts/ · journal/
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `CONTEXT.md`. Don't drift to synonyms the glossary explicitly avoids.

In particular, keep load-bearing terms distinct: **"Radio Quiet Zone"** (the radio-astronomy protection regulation) vs **"เขตคุมคลื่นชั่วคราว"** (the disaster-drill radio-silence tactic). Do not collapse one into the other.

If the concept you need isn't in the glossary yet, that's a signal — either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/grill-with-docs`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (…) — but worth reopening because…_
