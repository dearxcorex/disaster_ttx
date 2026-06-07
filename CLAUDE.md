# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**disaster-ttx** is a standalone project for designing **Table-Top Exercise (TTX / การฝึกบนโต๊ะ)** disaster-preparedness drills, written **Thai-first** from **กสทช. (NBTC)'s perspective**, where every agency in the drill room participates. It was split out of an Obsidian wiki vault (`../dear_wiki/`) once it grew too big to stay co-located. There is no build step or test suite — the deliverables are Markdown TTX documents plus one self-contained web game.

Read **`CONTEXT.md`** first — it is the domain glossary (PPDR, Radio Quiet Zone / เขตคุมคลื่นชั่วคราว, agency roster, CBS chain). Do not re-derive the domain.

## Layout

- **`scenarios/`** — the TTX documents (the product):
  - `korat-flood-ttx.md` — the game's canned MSEL (drives `event-rpg/`).
  - `korat-flood-ttx-nbtc-situation.md`, `korat-quake-ttx-nbtc-situation.md`, `chiangmai-quake-rqz-ttx-nbtc-situation.md` — กสทช-perspective "สถานการณ์สมมุติ" docs (one 4-block + ⑤ participation cast per situation, + a participation matrix appendix).
  - `korat-flood-ttx 2.md` — a stray duplicate; safe to delete.
- **`event-rpg/`** — a single self-contained 8-bit/NES-style pixel-dashboard web game (`index.html`). An AI facilitator bot ("AGENT-9") runs the TTX role-play. **No build/server** — `open event-rpg/index.html`. The bot calls the Anthropic Messages API **directly from the browser** (key pasted into a `localStorage` settings box). The system prompt constrains the model to strict per-turn JSON; if you change the turn contract, update `systemPrompt()`, `parseTurn()`, `applyTurn()`, and `renderDialogue()` together. **Do not deploy publicly with a key embedded.**
- **`_raw/`** — ground-truth sources the docs are distilled from: `ปภ.` (Thai DDPM TTX methodology) and `กสทช.` (NBTC emergency-telecom regs: PPDR, Radio Quiet Zone). Some PDFs are scanned — read with the `Read` tool's `pages:` range.
- **`concepts/tabletop-exercise-ttx.md`** — the TTX explainer (what a TTX is, 3-phase model, MSEL, AAR).
- **`journal/`** — dated playthrough logs of the canned drill.

## Conventions

- **Thai-first** for all scenario content and game UI.
- Per TTX situation: the **4-block + ⑤ ผู้ร่วมปฏิบัติ** format (① เหตุการณ์ ② ภารกิจ กสทช. ③ คำถามการฝึก ④ แนวทางปฏิบัติ ⑤ ผู้ร่วมปฏิบัติ), then a **Participation Matrix** (every agency × every situation; each agency acts ≥1 — verify with grep).
- **กสทช. is the anchor** (② block); other agencies are supporting cast (⑤). The canonical agency roster lives in `event-rpg/index.html` `SEATS`.
- **Terminology, load-bearing:** "**Radio Quiet Zone**" = the real radio-astronomy protection regulation (TNRO observatory, Chiang Mai). The disaster-drill radio-silence tactic is "**เขตคุมคลื่นชั่วคราว**". Keep them distinct — do not collapse one into the other.
- Run any Python in a uv venv.

## Agent skills

### Issue tracker

Issues live as GitHub issues in `dearxcorex/disaster_ttx` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `CONTEXT.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
