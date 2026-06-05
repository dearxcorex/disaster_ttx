---
title: TTX Korat Drill — canned run (2026-06-01)
updated: 2026-06-01
category: journal
tags: [ttx, event-rpg, nbtc, disaster-drill, korat]
status: completed
lang: th
---

# TTX นครราชสีมา — Canned Drill Log (playthrough)

Per-playthrough log of the **canned** NBTC EOC flood drill (engine: [[event-rpg-sim]], scenario:
[[scenarios/korat-flood-ttx]], see `docs/adr/0004`). Records the Director's chosen COA + score each
round. The scenario file holds the full inject/voice/menu content; this is just the path walked.

- **Player:** ผอ. กสทช. (Director / chair) · co-head ปภ.
- **Objectives:** O1 CBS/EWS ทันเวลา+ช่อง · O2 สารเอกภาพ+คุมข่าวลือ · O3 EOC/ยกระดับ/ประสาน · O4 ลิงก์วิกฤต+คลื่น

---

## Round 1 — เฝ้าระวัง · ระดับ 1 · (tests O1)

**Inject:** พายุดีเปรสชันเข้าโคราช ฝน 50–75 มม. ลุ่มลำตะคอง/ลำพระเพลิงใน 6 ชม. ปภ./ศูนย์เตือนภัยขอ กสทช. อนุมัติคำเตือนล่วงหน้า 6 อำเภอเสี่ยง.

**Director chose:** **ก** — อนุมัติเต็มช่อง: CBS + EWS-TV พร้อมกัน เจาะ 6 อำเภอ + ปชส.จังหวัดเป็นเจ้าของข้อความเดียว.
**Verdict:** ✓ **met** (best = ก) — multi-channel ทันเวลา ขอบเขตชัด + เจ้าของสารเดียว.
**Δ:** READINESS +7 · COORDINATION +4. **Meters → 7 / 4.** **O1 → met.**

## Round 2 — ผลกระทบเริ่มต้น · ระดับ 2 · (tests O1, O2)

**Inject:** น้ำลำตะคองล้นท่วมปากช่อง/สีคิ้ว ปภ. ยกระดับ 2; ข่าวลือ "เขื่อนลำตะคองแตก" แพร่สะพัด.

**Director chose:** **ก** — ปชส.จังหวัด (เจ้าของเดียว) หักล้างข่าวลืออ้างแหล่ง ปภ. + ยิง CBS เจาะปากช่อง/สีคิ้ว + EWS-TV.
**Verdict:** ✓ **met** (best = ก) — เจ้าของเดียว เร็ว อ้างแหล่งทางการ + ช่องตรงพื้นที่.
**Δ:** READINESS +5 · COORDINATION +7. **Meters → 12 / 11.** **O2 → met.**

## Round 3 — ผลกระทบรุนแรง · ระดับ 3 (peak) · (tests O3)

**Inject:** น้ำท่วม 5 อำเภอ เสา telco ล่ม 7 จุด ไฟดับวงกว้าง ผู้บาดเจ็บเพิ่ม. ปภ. ยกระดับ 3 ขอ EOC + กันคลื่น.

**Director chose:** **ก** — เปิด EOC เต็มรูป + กันช่องฉุกเฉินจัดสรรต่อข่าย (161.200/168.275/145.000) + มอบภารกิจ+เดดไลน์ทุกหน่วย.
**Verdict:** ✓ **met** (best = ก) — EOC ตรงระดับ + คลื่นจัดสรร + ภารกิจชัด.
**Δ:** READINESS +6 · COORDINATION +7. **Meters → 18 / 18.** **O3 → met.**

## Round 4 — ตอบสนอง · ระดับ 3 (peak hold) · (tests O4)

**Inject:** รพ.มหาราช + ศูนย์พักพิง 3 แห่งขาดสื่อสาร ใช้ปั่นไฟ. telco กู้เสาได้ทีละจุด ต้องเลือกก่อน-หลัง.

**Director chose:** **ก** — ลำดับ รพ.มหาราช→ศูนย์พักพิง→EOC ให้ telco กู้ตามนั้น + กันช่องสำรอง + เปิด AR/ทภ.2 backup.
**Verdict:** ✓ **met** (best = ก) — ลำดับชัด + คลื่นจัดสรร + backup ใช้งาน.
**Δ:** READINESS +8 · COORDINATION +4. **Meters → 26 / 22.** **O4 → met** (ครบทั้ง 4 วัตถุประสงค์).

## Round 5 — ตอบสนอง · ระดับ 3 (peak) · (tests O4, O2)

**Inject:** รบกวนหนักบน 161.200 สั่งการสับสน + คลิปปลอม "อพยพทั้งจังหวัด" ทำคนแห่ออกถนนน้ำท่วม.

**Director chose:** **ก** — ประกาศ Quiet Zone เคลียร์ 161.200 + ย้ายข่ายรองไป 168.275/145.000 + ปชส.ยิงประกาศแก้ "อพยพเฉพาะ X อำเภอ" ผ่าน CBS/EWS.
**Verdict:** ✓ **met** (best = ก) — คลื่นสะอาด + สารแก้ตรงเป้า.
**Δ:** READINESS +6 · COORDINATION +6. **Meters → 32 / 28.**

## Round 6 — ฟื้นฟู (recession) · ระดับ 3 → 2 · (tests O3)

**Inject:** ฝนหยุด น้ำทรงตัว/ลดในปากช่อง/สีคิ้ว ปภ. เตรียมลดระดับ 2; ข่ายขอคืนคลื่น แต่บางตำบลยังท่วม.

**Director chose:** **ก** — ลดเป็นระดับ 2 แบบมีแผนถอนเป็นขั้น คงคลื่น/ลิงก์ช่วยพื้นที่ยังท่วม ทยอยคืนคลื่นอื่น EOC ยังเปิด.
**Verdict:** ✓ **met** (best = ก) — ลดระดับสอดคล้องภัย ประสานเป็นขั้น ไม่ทิ้งพื้นที่ค้าง.
**Δ:** READINESS +5 · COORDINATION +6. **Meters → 37 / 34.**

## Round 7 — ฟื้นฟู · ระดับ 2 · (tests O1, O4)

**Inject:** น้ำลดเกือบทั่ว เหลือท่วม 2 ตำบลในสีคิ้ว โครงข่าย 90% รพ.ปกติ; ปภ. ขอปรับเป็นโหมดฟื้นฟู.

**Director chose:** **ก** — ปรับเป็นข้อความฟื้นฟูผ่าน CBS/วิทยุ คงข้อมูลสุขภาพ/ถนน ลด EWS-TV ที่ไม่จำเป็น + สั่ง telco กู้ 2 จุดสุดท้ายสีคิ้ว.
**Verdict:** ✓ **met** (best = ก) — สื่อสารตรงช่วงฟื้นฟู + ปิดงานกู้ครบ.
**Δ:** READINESS +6 · COORDINATION +5. **Meters → 43 / 39.**

## Round 8 — ปิดสถานการณ์ (all-clear) · ระดับ 2 → 1 · (tests O2, O3)

**Inject:** น้ำเข้าสู่ภาวะปกติทุกอำเภอ โครงข่าย+ไฟฟ้ากลับคืนเต็ม; ปภ. เสนอประกาศยุติสถานการณ์ ลดระดับ 1 ปิด EOC คืนคลื่น ยกเลิก Quiet Zone.

**Director chose:** **ก** — ประกาศยุติเหตุผ่าน ปชส.จังหวัด (เจ้าของเดียว) ทุกช่อง + ยกเลิก Quiet Zone คืนคลื่นเป็นระบบ + ปิด EOC พร้อมนัด AAR.
**Verdict:** ✓ **met** (best = ก) — ปิดเหตุเป็นเอกภาพ ถอนระบบครบ.
**Δ:** READINESS +5 · COORDINATION +7. **Meters → 48 / 46.**

---

## 🏁 AAR — สรุปผลการฝึก

**ผล: PERFECT RUN** — READINESS **48** / COORDINATION **46** (เท่าเพดาน perfect-play) · เลือก **ก (best)** ครบทั้ง 8 รอบ · วัตถุประสงค์ **O1–O4 = met** ทั้งหมด · ไม่มี verdict partial/gap.

**LESSONS by phase:**
- **P1 เฝ้าระวัง (R1–2):** เตือนภัยนำหน้าภัย — multi-channel CBS+EWS-TV + เจ้าของสารเดียวคุมข่าวลือแต่ต้น.
- **P2 ตอบสนอง (R3–5):** ยกระดับ EOC ให้ทันภัย + กสทช. จัดสรร/เคลียร์คลื่นคือหัวใจ + ลิงก์ รพ. มาก่อน.
- **P3 ฟื้นฟู (R6–8):** ลดระดับ/ถอนระบบเป็นขั้น ไม่ทิ้งพื้นที่ค้าง + ปิดเหตุเป็นเอกภาพ.

**IMPROVEMENT PLAN (เชิงสถาบัน):** ปชส.จังหวัด + กสทช.ภาค ทำ SOP เปิด CBS+EWS ≤30 นาที (ภายใน Q3); ศูนย์สายลม ซักซ้อม Radio Quiet Zone ประจำปี.

(สำเนา AAR เต็มอยู่ใน `event-rpg/sim-state.json` → `debrief`, แสดงเป็น overlay บน dashboard)
