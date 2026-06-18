# scenario-brief adopts the กสทช.-ภาค TTX run-of-show structure, kept as a projected briefing

**Status:** accepted

`scenario-brief/index.html` was originally derived from the ปภ.-format 6-scenario MSEL
(`scenarios/korat-flood-wipha-ttx-msel.md`). After reading the authentic กสทช. ภาค 2 TTX
run-of-show (`_raw/กสทช./v2 กสทช. ภาค 2_TTX_อุบลราชธานี_2569.pdf`), we restructured the brief to the
real กสทช. shape — **3 สถานการณ์หลัก** (เตรียมพร้อม → ประกาศแจ้งเตือน/วิกฤต with numbered
**สถานการณ์ย่อย 2-1…2-5** + ★ **สถานการณ์แทรก** → ฟื้นฟู → สรุปผลการฝึก/AAR) — and adopted its concrete
question style: message **authentication** · contact **channel** · send **cadence**, the
**แม่ข่าย→ลูกข่าย** relay, and **One Message ครั้งที่ 1/2**. กสทช. stays the anchor (~38% of หน่วยหลัก, spread
across ภาค + ศูนย์สายลม + ส่วนกลาง rather than one desk). The genre is unchanged: it remains a **projected
group SITREP briefing**, not a Controller-timed run-of-show.

## Considered options

- **Convert the brief into a full Controller/Facilitator timed run-of-show** — rejected. CONTEXT.md
  (`รูปแบบการส่งมอบการฝึก`) deliberately keeps "group SITREP briefing (projected)" and "live
  run-of-show" as **distinct** delivery modes; collapsing them would erase that boundary. The
  run-of-show genre keeps its own home (`scenarios/…-runofshow.md`).
- **Stay faithful to the ปภ. 6-scenario MSEL** — rejected. Its คำถามการฝึก were ปภ./จังหวัด-centric
  (จัดตั้ง ศบก., หอเตือนภัย, ระบายน้ำ) and only loosely tied to กสทช. The กสทช. template's
  authentication/channel/cadence probes are sharper and put กสทช. on the anchor the project requires.
- **Copy the อุบล template 1:1** — rejected. We consolidated its 7 sub-injects to 5, kept Korat/วิภา/
  ลำตะคอง geography, and added our own ★ curveballs. The goal was to *raise* quality, not transcribe.

## Consequences

- The brief intentionally **no longer mirrors its source MSEL** 1:1. New domain vocabulary
  (สถานการณ์หลัก/ย่อย, สถานการณ์แทรก, แม่ข่าย/ลูกข่าย, One Page, Controller ≠ Facilitator) is recorded in
  `CONTEXT.md`.
- A **walkie-talkie radio-play layer** is the planned next quality upgrade but is **deferred** by user
  decision. The data model leaves room for a per-inject radio-play card (call signs / channel / message /
  authentication challenge); until built, the brief stays a discussion tool.
- **ชลประทาน/โครงการลำตะคอง** and **ศูนย์นเรนทร 1669** are intentionally excluded — *not invited* to this
  drill. Do not re-add them as participating seats (or the 1669 hotline) without a new decision.
- **ตำรวจภูธรภาค 3** owns the public-order โจทย์ (จราจร/เส้นทางอพยพ on ข่ายราชการ 161.200) per
  `scenarios/korat-ttx-participation-seating.md`; the generic "ตำรวจ" label is retired in the brief.

> Note: `docs/adr/0001`–`0004` are referenced in CONTEXT.md and `journal/` (event-sourced /
> canned-drill decisions) but were never filed as standalone files; this is the first ADR committed to
> `docs/adr/`. Numbered 0005 to avoid colliding with those reserved numbers.
