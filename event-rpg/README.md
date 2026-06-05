# NBTC EOC — Disaster Drill Dashboard 🕹️

An 8-bit (NES-style) **pixel EOC floor** that visualizes an autonomous **Table-Top Exercise (TTX)** for a disaster-preparedness drill at **NBTC (กสทช.)**. The screen is a small multi-agent "office floor": **AGENT-9** (facilitator) plus the **10 real นครราชสีมา TTX stakeholders** — local radio operators, สวท. Korat (Radio Thailand), Provincial PR, telecom operators (AWN/TUC/NT), amateur/CB radio (245 MHz), relief foundations, local agencies (PEA/hospital/Comms Region 4), the ปภ. office, the NBTC Regional Office, and the Sai Lom Center (NBTC HQ).

**You are the NBTC Director.** When a situation hits, the stakeholder agents **deliberate among themselves** and propose a collective decision; you **approve or override** it; the drill scores your **Readiness** and **Coordination** and moves on. You watch it all unfold live on the floor.

## Architecture — Claude Code is the engine, the browser is the dashboard

There is **no API key in the browser and no LLM call from this page.** Instead:

```
Claude Code (engine)                         Browser dashboard (this page, view-only)
 role-plays all 10 stakeholders     ──►  sim-state.json  ──►  floor: who's speaking (highlight+bob)
 runs the roundtable per situation       (written live)       right panel: live transcript
 proposes a decision, PAUSES                                  meters / phase / situation dots
 you approve/override in the chat                             banner: "Decision awaiting Director"
 scores → next situation                                      debrief (AAR) overlay at the end
```

The engine writes `event-rpg/sim-state.json`; the dashboard polls it ~1×/sec and renders whatever it sees.

## Run it

1. **Serve the dashboard** (a static server is required — `file://` can't read the JSON):
   ```
   cd event-rpg
   python3 -m http.server 8000
   ```
   Open <http://localhost:8000> and click **▶ OPEN DASHBOARD**. (The green dot top-right = engine link is live.)

2. **Start the engine** in Claude Code — run the **`event-rpg-sim`** skill ("run the drill" / `/event-rpg-sim`). It role-plays the stakeholders and writes the live state file.

3. **Watch & decide.** The floor lights up as each stakeholder speaks; at each situation the dashboard shows the **PROPOSED DECISION** and an *"awaiting Director"* banner, and Claude Code pauses asking you to **`approve`** or **`override: …`** in the chat. Repeat through situation 6 for the **After-Action Review** (สรุปผลการฝึก) with a grade.

- **Bilingual** — Thai (default) + English toggle, top-right.
- **Methodology** adapted from Thailand DDPM (ปภ.) TTX practice — 3 phases (แจ้งเตือน → เผชิญเหตุ → ฟื้นฟู), severity tiers ระดับ 1–4, MSEL injects.
- **Context** adapted to NBTC's mandate — Cell Broadcast (CBS), Emergency Warning System (EWS), Central/Field EOC, frequency coordination, network resilience.

## Files

- `index.html` — the dashboard (HTML + CSS + JS inline; polls `sim-state.json`, no network/LLM calls).
- `sim-state.json` — **runtime** state written by the engine (gitignored, regenerable). A sample ships so the dashboard has something to show before the first run.
- `README.md` — this file.
- The engine lives outside this folder as the Claude Code skill `.skills/event-rpg-sim/` (procedure + `reference/scenario.md` with the cast, personas, 6-situation MSEL, and scoring guidance).

## Source material

Distilled from `_raw/ปภ./` (DDPM TTX package) and `_raw/กสทช./` (NBTC disaster SOPs) in this vault, and `concepts/tabletop-exercise-ttx.md`.
