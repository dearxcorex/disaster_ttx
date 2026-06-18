# Context — NBTC EOC Disaster-Drill TTX (`event-rpg/`)

A glossary for the Table-Top Exercise (TTX) simulator in `event-rpg/`. Terms only — no
implementation details. The exercise rehearses **keeping public communications alive**
(CBS/EWS, broadcast radio, mobile networks, spectrum) during a multi-agency disaster response,
set in นครราชสีมา (Korat).

## Roles

- **NBTC Director / ผอ. กสทช.** — the *human player* (the trainee). Plays the **central
  coordinator and chair** of the table: convenes and tasks every agency, and makes the
  communications/spectrum command decisions. **Co-head** of the drill alongside ปภ.
  (See [[co-head]].) This is the seat that "brings everyone together."

- **ปภ. (DDPM) / `ddpm`** — the **incident commander** and **co-head** of the drill: owns the
  scenario timeline (MSEL), assesses severity (ระดับ 1–4), runs the incident command post, and
  escalates. Authority split: ปภ. leads *incident command*; ผอ. กสทช. leads *communications &
  spectrum*. <a id="co-head"></a>

- **AGENT-9** — the AI **facilitator / controller** of the exercise. Neutral. Presents each round's
  pre-authored situation (inject) and voices from the canned scenario, directs the decision question
  to the Director, and runs the round loop — but makes **no in-world command decision** and does
  **not** grade. **Not** a participant or a coordinator. (In the **live** กสทช.-ภาค run-of-show these
  two functions are **separate humans**: **ผู้ควบคุมการฝึก (Controller)** voices the situation/injects
  and probes each desk, while **วิทยากรกระบวนการ (Facilitator)** hands out the One Page/One Message and
  shepherds the process. AGENT-9 collapses both into one AI role.)

- **กสทช. ส่วนภูมิภาค / `nbtc_region`** — an AI **stakeholder seat**: on-site spectrum/licensing
  authority. Allocates emergency channels, prevents interference. **Distinct from the player** —
  it does not chair or coordinate; it answers to the Director like any other agency.

- **Evaluator / ผู้ประเมิน** — the in-world **scorer** role, independent of AGENT-9 and the agencies.
  In the canned drill the verdicts and meter deltas are **pre-authored** into the scenario's COA menu
  (the anchored **O1–O4 rubric** is the hidden sheet behind that authoring); resolving a round is a
  **lookup**, not a fresh judgment. Returns ✓ met / ⚠ partial / ✗ gap and reveals expected-vs-actual
  only in the AAR. (A live grade happens **only** when the Director types an `"อื่น ๆ"` free-text
  action.)

- **Stakeholder seats** — the AI-played agencies at the table (e.g. `telco`, `swt`, `pr_prov`,
  `ham_cb`, `relief`, `local_agencies`, `radio_local`, `sailom`, plus `nbtc_region`). They answer
  from their mandate and are tasked/convened by the Director.

### New seats (grounded in real Korat flood response)

- **กองทัพภาคที่ 2 / ทภ.2 (`army2`)** — Royal Thai Army 2nd Area, HQ ค่ายสุรนารี in นครราชสีมา;
  covers all NE Thailand. Provides backup comms (มทบ./ศูนย์รับ-ส่งข่าวสาร), manpower, heavy assets,
  mobile PR teams. A *support* seat — not a chair.
- **สาธารณสุขจังหวัด / รพ.มหาราชนครราชสีมา (`health`)** — provincial public health + the real
  provincial hospital. Owns *medical comms continuity* and casualty coordination; a priority
  consumer of restored critical links.
- **ศูนย์เตือนภัยพิบัติแห่งชาติ / NDWC (`ndwc`)** — sits **under ปภ.** Analyzes hazard data and
  **originates the official warning decision/content**, then hands it to กสทช. for delivery.
- **สำนักงาน กสทช. (ส่วนกลาง/HQ) (`nbtc_hq`)** — national NBTC office: national spectrum/policy,
  EWS-over-digital-TV, coordinates operators nationwide. Distinct from `nbtc_region` (on-site) and
  `sailom` (monitoring).

### Warning chain (the real ownership split)

- **Warning decision** — *what to warn and when* — originates with **NDWC / ปภ.** (incident
  command side).
- **Warning delivery** — *pushing it to the public* via **CBS** (mobile, telco-executed),
  **EWS-over-TV** (กสทช. digital-TV network), **บังคับ Re-broadcast** (radio, see below), and
  **SMS** — owned by **กสทช.**
- **บังคับ Re-broadcast / เชื่อมสัญญาณ** — the **radio** delivery channel and the analog of EWS-over-TV:
  in a crisis every licensed station drops its own programming and **relays a single signal**. The
  ownership splits three ways — **ปภ. (กอ.ปภ.จ.)** authors the message and is the **Sender**;
  **สวท.จังหวัด (relay origin / สถานีต้นทาง)** is the signal source all stations link to; **กสทช.** is the
  broadcast regulator that **mandates** the forced relay (compels every licensee) + deconflicts/grants
  temporary spectrum + checks compliance. กสทช. is *not* the message owner — same shape as CBS, only the
  channel differs (CBS = mobile, telco is the "pipe"; radio = สวท. origin + กสทช. compels). Drives
  `scenarios/korat-flood-radio-onemessage-sop.md`.
- **แม่ข่าย / ลูกข่าย (สถานีลูกข่าย · สถานีหลัก)** — the concrete unit of บังคับ Re-broadcast: **สวท.**
  is the **แม่ข่าย / สถานีต้นทาง**; it notifies its **ลูกข่าย** (the licensed relay stations) to link to
  the single signal. In a real run the One Message is broadcast in waves — **ครั้งที่ 1** (initial
  warning) then **ครั้งที่ 2** (escalation/evacuation). The drill's authentic ความคาดหวัง hang on this
  link: *how does a ลูกข่าย know the message is genuine and from สวท.? via which channel? how many
  times?* — i.e. **message authentication · contact channel · send cadence**.
- **One Message (วิทยุกระจายเสียง)** — the single authoritative **7-field broadcast script** ปภ. issues for
  radio: ① date/time ② hazard+level ③ broadcast text (always wrapped "นี่คือการฝึกซ้อม…" in a drill)
  ④ area + stations ⑤ repeat count ⑥ Sender ⑦ coordinator+phone. The radio counterpart of a CBS/EWS
  inject; authored once per escalation step (เฝ้าระวัง → วิกฤต/บังคับ Re-broadcast → ยกเลิก).
- **One Page** — a **one-page situation brief** (not a broadcast script) handed to each กิจการ at an
  inject so every desk works from the same facts. Distinct from **One Message** (the 7-field script that
  goes *on air*): One Page = shared situational summary for the room; One Message = the public broadcast.
- This split is the real-world "ไร้เจ้าภาพ" (no-owner) gap that stalled Thai CBS for ~3 years; the
  drill deliberately exercises the ปภ.↔กสทช. handoff. The two **drill heads** map onto it:
  ปภ. = warning decision/incident command; ผอ. กสทช. = warning delivery/comms & spectrum.

- **กสทช. liaison / ผู้แทน กสทช. ใน ศบก.จังหวัด** (a.k.a. **ผู้ประสานคลื่น กสทช.** — same role, the term
  the scenario docs use at table level) — the *integration mechanism* that puts กสทช. in
  the room: a กสทช.ภาค/เขต representative seated in the **provincial ศบก.** from the moment it is
  stood up (not summoned later when lines fail), bringing the **ผังข่ายสื่อสาร** + emergency
  frequencies and owning the warning-delivery handoff. In the live run-of-show this scales to **one
  ผู้ประสานคลื่น per net table** (เคลียร์–กันชน–จัดสรร คลื่นของข่ายนั้นกับฮับ). The real-world doctrine answer
  to "how does กสทช. become *involved when a real situation happens*", applied in
  `scenarios/korat-flood-2553-live-ttx-runofshow.md` (§2.2).

## Key terms

- **Drill head / เจ้าภาพ** — a *chair* of the table. There are **two heads**: ผอ. กสทช. (comms/
  spectrum) and ปภ. (incident command). Distinct from **AGENT-9** (facilitator, runs the
  mechanics) and from being the message **owner** (see below).
- **Message owner** — the single source for *public messaging* (doctrine: ประชาสัมพันธ์จังหวัด).
  Not the same as a drill head.
- **Central coordinator** — the convening function of the table: pulling the right agencies
  together for each inject. Held by the **NBTC Director** (the player), not a separate role. "Bring
  everyone together" = this.
- **ข่าย / radio net** — a group of agencies that share an **assigned radio frequency** in the real
  NBTC emergency-comms plan (ผังข่ายสื่อสาร): ข่ายราชการ 161.200 · ข่ายวิทยุสมัครเล่น (AR) 145.000 ·
  ข่ายประชาชน (CB) 245.000/245.500/78.500 · ข่ายมูลนิธิ 168.275. All nets connect to the operational
  hub **กอปภ.จังหวัด** (the Provincial DPM Command). **กสทช.** is the authority that **allocates and
  deconflicts** these frequencies (the spectrum role) — distinct from กอปภ. (operational command).
- **กอปภ.จังหวัด (Provincial DPM Command)** — the central node every radio net reports to; the
  operational coordination hub. Run by ปภ. Distinct from `nbtc_region`/HQ (spectrum authority).
- **Tasking order** — a Director action that directs *one or more* agencies to do a specific thing
  with a deadline (e.g. "telco + กฟภ. + ศูนย์สายลม: restore the รพ. link in 30 min"). Stronger than
  a single **probe**; the tasked agencies report back as a group and the Evaluator scores the
  **joint** action. This is the mechanic behind "coordinate / control all players."
- **Course-of-action (COA) menu / เมนูทางเลือก** — at each Director decision point, the facilitator
  offers **3–4 realistic options** (grounded in real Thai/Korat doctrine) plus an **"อื่นๆ
  (พิมพ์เอง)"** free-text escape. The trainee *picks or types*; the Evaluator scores the choice. A
  training scaffold that shows the real option space. **Note:** the drill is already
  *human-in-the-loop* (the human decides every round) — the COA menu is decision **scaffolding**,
  not the addition of HITL. One option carries the expected COA; the rest are plausible-but-weaker
  distractors (never reveal which is "right" before the AAR). In the **canned drill** the options and
  the hidden "best" (`bestIndex`) are **pre-authored per round** in the scenario file
  (`scenarios/korat-flood-ttx.md`), each carrying hidden quality + meter deltas + AAR feedback.
- **ผู้เล่น (Player) vs ผู้ร่วมปฏิบัติ — load-bearing, context-split** (resolves
  [#3](https://github.com/dearxcorex/disaster_ttx/issues/3)). The two are **not** synonyms; pick by
  context:
  - **ผู้เล่น (Player)** — the *role-play* sense: people steering the **`event-rpg/` web game**, and
    the **generic TTX role model** in `concepts/tabletop-exercise-ttx.md` (Controller / **Players** /
    Evaluator). Stays in English-aligned game/academic contexts.
  - **ผู้ร่วมปฏิบัติ** — the **~135 real people** seated at the radio-net tables in the **live
    exercise** (`scenarios/…-runofshow.md`). Use this for the real-world drill.
  - **Rule:** do **not** call live provincial officials "ผู้เล่น" in run-of-show / situation docs;
    do **not** call event-rpg actors "ผู้ร่วมปฏิบัติ". **ผู้ฝึกซ้อม** (ปภ.'s generic term) is
    **avoided** here in favour of this sharper split. (The run-of-show already states this reservation
    inline.)

## ฐานอำนาจตามกฎหมาย (PPDR) & นิยามคลื่นความถี่

Grounded in **ประกาศ กสทช. เรื่อง หลักเกณฑ์การใช้คลื่นความถี่เพื่อสนับสนุนภารกิจป้องกันและบรรเทา
สาธารณภัยฯ (PPDR, 2560)** and **ประกาศ กสทช. เรื่อง Radio Quiet Zone (2568)**.

- **PPDR (Public Protection and Disaster Relief)** — the กสทช. regulation that is the legal basis for
  every emergency frequency the drills use. It classifies agencies into **กลุ่ม 6.1** (ภารกิจโดยตรง:
  ปภ. · กรมการปกครอง/DOPA · อปท.+สถานีดับเพลิง · สำนักงานตำรวจแห่งชาติ), **กลุ่ม 6.2** (เครือข่าย
  บรรเทาฯ: มูลนิธิ/สมาคมสาธารณกุศล · สพฉ.+สภากาชาด+รพ. · กองบัญชาการกองทัพไทย/ทบ.ทร.ทอ.), and
  **ข้อ 7** (สนับสนุน+แจ้งข่าวประชาสัมพันธ์: telco แบบสอง/สาม · ผู้ได้รับใบอนุญาตกระจายเสียง/โทรทัศน์ ·
  สถานี FM/AM · เครือข่ายวิทยุสื่อมวลชน). These map directly onto the room's nets.
- **PPDR shared-use frequencies** — VHF/FM **161.200** (ช่องเรียกขาน/แจ้งเหตุฉุกเฉิน) · **145.000** ·
  CB **245.000/245.500/78.5** · มูลนิธิ **161.225** + ข่ายสาธารณกุศล **168.275, 168.475/173.475,
  168.875/173.875**; HF/SSB **4.866** ฯลฯ; UHF **449.025/444.025**. Used *shared* (no single agency
  owns one) per PPDR หมวด 2.
- **PPDR broadband network / 800 MHz** — the **National Mobile Broadband Network for PPDR** on
  814–824/859–869 MHz (FDD), run via a **Central Control Center**, supporting **Dynamic priority
  access** (the network can rank users so emergency traffic pre-empts). This is the real mechanism
  behind "load management / keep emergency lines clear / prioritize the critical link".
- **CBC (Cell Broadcast Centre)** — the **telco-side** system that *distributes* a CBS message out to the
  cell towers. The "pipe": it executes, it does not decide or own the message. Pairs with **CBE** (the
  ปภ.-side entity that composes and *sends* CBS). So the CBS chain is **ปภ./CBE → telco/CBC → handsets**;
  กสทช. is not in it (it funds + keeps the network alive).
- **COW (Cell on Wheels)** — a **mobile base-station vehicle** rolled in to restore mobile coverage where
  towers are flooded/powerless. One of กสทช./telco's network-resilience levers (with roaming + backup
  power) that keeps the network CBS rides on from going dark.
- **เขตคุมคลื่นชั่วคราว (รอบจุดปฏิบัติการ)** — an *operational* radio-silence/clearing measure around a
  rescue site (e.g. so **USAR / Urban Search and Rescue** teams can hear trapped victims), enacted via PPDR shared-use coordination +
  Dynamic priority access. **NOT** the same as the regulatory Radio Quiet Zone below — earlier drafts
  wrongly called this "Quiet Zone".
- **Radio Quiet Zone (RQZ)** — a **permanent radio-astronomy protection zone** under the 2568 ประกาศ,
  protecting the **Thai National Radio Astronomy Observatory (TNRO)** at อ.ดอยสะเก็ด **จ.เชียงใหม่**:
  a **3 km พื้นที่ควบคุม** (no new radio stations) + **20 km พื้นที่ประสานงาน** (stations only within
  ITU-R RA.769 interference thresholds), coordinated by **สดร./NARIT** (ผู้ประสานงานพื้นที่). A
  spectrum-management concept, unrelated to disaster radio-silence. Drives
  `scenarios/chiangmai-quake-rqz-ttx-nbtc-situation.md`.

## Canned-drill terms

These describe the **canned (Director-led) drill**, where each round is read from a hand-authored
scenario file instead of generated live. (See ADR 0004, which supersedes the emergent ADR 0003.)

- **Canned scenario / MSEL** — the hand-authored Master Scenario Events List
  (`scenarios/korat-flood-ttx.md`): every round's inject, severity/phase, voices, and fixed COA menu,
  authored once and replayed at ~0 live-token cost. The single source of truth for what happens.
- **Inject** — a round's single **official situation** (1–2 Thai sentences), read verbatim from the
  scenario file. Always framed to require a กสทช. decision (the **กสทช. hook**: warning routing /
  spectrum / เขตคุมคลื่นชั่วคราว / critical-link prioritization).
- **สถานการณ์หลัก / สถานการณ์ย่อย** — the authentic กสทช.-ภาค TTX structures a flood drill as **3
  สถานการณ์หลัก** (① เริ่มต้นฤดูฝน/เตรียมพร้อม → ② ประกาศแจ้งเตือน/วิกฤต → ③ ฟื้นฟูและเยียวยา), with the
  crisis exploded into numbered **สถานการณ์ย่อย** (2-1, 2-2, …). Maps onto the hazard-clock phases;
  shapes `scenario-brief/` (group SITREP briefing).
- **สถานการณ์แทรก** — a mid-scenario **curveball complication** injected to escalate a สถานการณ์ย่อย
  (e.g. the warning doesn't reach no-signal/เปราะบาง groups · power cut kills a comms site · ศบก.
  TRUNK/VHF goes down → fail over to a backup net). A *sub-type* used inside the run; **not** a synonym
  for the game's **Inject** (which = every round's official situation). Marked ★ in the brief.
- **Voices** — the 3–5 short in-character agency lines pre-written for a round (a กสทช. seat always
  among them); shown on the dashboard to motivate the COA options. Flavor, not graded.
- **Hazard clock** — the **ปภ. / NDWC** severity arc (เฝ้าระวัง → ผลกระทบ → ตอบสนอง → ฟื้นฟู → ปิด
  สถานการณ์), now **authored as fixed text** in each round header so it cannot drift. Bounds the
  drill: it ends at the final round when severity is back at ระดับ 1 and the Director calls all-clear.
- **AAR assembly** — building the debrief **deterministically** from the path the Director walked
  (the chosen options' pre-written feedback + each round's hidden `bestIndex`), with no end-of-game
  model call. The reveal of the hidden sheet.

## รูปแบบการส่งมอบการฝึก (TTX delivery modes)

The same scenario material can be delivered to a learner two ways. They are distinct modes — keep
them (and their actor-word) separate.

- **Facilitated role-play** — the **`event-rpg/`** mode: an AI facilitator (**AGENT-9**) drives the
  scenario **one round at a time**, the actor makes a single command decision per round, and the
  system returns graded feedback. The actor here is the **ผู้เล่น (Player)** (see [[ผู้เล่น vs
  ผู้ร่วมปฏิบัติ — the load-bearing split in Key terms]]). Live, interactive, AI-in-the-loop.
- **Read-and-plan (self-study)** — the **อ่านสถานการณ์แล้ววางแผนเอง** mode: the learner reads a
  realistic situation **brief** (EOC style) **one โจทย์ at a time**, drafts their own response plan,
  then reveals the pre-authored **เฉลย/ความคาดหวัง** to self-check. **No AI, no role-play** — driven
  entirely by a โจทย์+เฉลย document (e.g. `scenarios/korat-flood-cbs-broadcast-workflow.md`). The
  actor here is the **ผู้เข้ารับการฝึก** (ปภ.'s term in the source MSELs) — *not* "ผู้เล่น" (that is
  the game) and *not* "ผู้ร่วมปฏิบัติ" (those are the ~135 people in the live run-of-show).
- **Group SITREP briefing (projected)** — the **บรีฟสถานการณ์ร่วม** mode: a realistic official
  **รายงานสถานการณ์ (SITREP)** — report header + narrative + impact-data — **projected to the whole TTX
  room**. The facilitator walks สถานการณ์ 1→N and the **ผู้ร่วมปฏิบัติ** discuss the **broad,
  multi-agency** คำถามการฝึก together, with the **แนวทาง/ความคาดหวัง shown openly** (it *guides* the
  discussion — it is **not** a hidden-answer quiz). Actor = **ผู้ร่วมปฏิบัติ** (the live room). Sourced
  from the ปภ.-format MSEL (`scenarios/korat-flood-wipha-ttx-msel.md`); drives `scenario-brief/`.
  Distinct from read-and-plan (individual, hidden-then-reveal, comms-narrow) and from the game.
- **เฉลย/ความคาดหวัง (answer key / แนวทาง)** — the pre-authored expected coverage for a โจทย์, phrased
  ปภ.-style ("…**สามารถอธิบาย**…"). In facilitated role-play it is the hidden COA rubric; in read-and-plan
  it is revealed *after* the learner drafts a plan; in the group SITREP briefing it is **shown openly** as
  แนวทาง for the room's discussion.
