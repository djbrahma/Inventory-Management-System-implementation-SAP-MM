# Speaker Notes, Talking Points & Q&A Preparation

**Companion to:** [Presentation Outline.md](Presentation%20Outline.md) · Timing plan: 20 min (≈80 s/slide) + 10 min Q&A

---

## Per-Slide Notes

**Slide 1 (30 s).** One sentence and move: "This is a complete SAP MM implementation case study — I'll show you the problem, the design decisions, one real document chain, and the measured results." Do not read the footer; it's there for the panel to absorb.

**Slide 2 (90 s).** Lead with money, not features: "Manual procurement wasn't an inconvenience — it was costing roughly fifty lakh a year, measured line by line." Point at two numbers max (duplicate POs, accuracy). *Talking point:* every number here was baselined in the Explore phase — that's what makes slide 13 credible.

**Slide 3 (60 s).** One breath on architecture, then the punchline: "93% fit-to-standard — we solved this with configuration and process design, not custom code." If the panel is technical, name the stack (2023 FPS01, HANA, embedded gateway); if functional, skip it.

**Slide 4 (45 s).** Emphasize the *out* column as a strength: "Knowing what NOT to build kept 20 weeks honest. Serials and bins were real requests — deferred with owners and dates, not lost."

**Slide 5 (2 min — slow down).** This is the interview-differentiator slide. Walk the diagram bottom-up: SLoc template → plant=warehouse rationale (valuation, MRP, GSTIN) → hybrid POrg model. *Expected interruption:* "Why not one plant with five storage locations?" — answer: valuation and MRP are plant-level; five independent warehouses need five planning/valuation units, and state-wise GST seals it.

**Slide 6 (75 s).** The sentence that lands: "Buyers do not type prices — info records do. That single design choice delivered 97% price compliance." Mention the ±0.1% migration reconciliation as evidence of data discipline.

**Slide 7 (90 s).** Trace one arrow end to end with a finger. Name the thresholds aloud (₹1 lakh, ₹5 lakh) — panels test whether you own the numbers. *Talking point:* the 07:30 auto-PO job — "for stable SKUs, the first human touch is the storekeeper at the dock."

**Slide 8 (2.5 min — the centerpiece).** Tell it as a story with the damaged laptops as the twist: "...and Dell had already invoiced all 25 — so the system blocked payment on quantity variance. That block *is* the project: the old process would have paid it." Quote the accounting entries from memory (Dr Stock/Cr GR-IR; Dr GR-IR/Cr Vendor). Practice this slide most.

**Slide 9 (60 s).** Frame as leak→plug pairs; let the table do the work. *Talking point if asked how controls were enforced:* config where possible (tolerances, source lists), roles for SoD, process SOPs only where config can't reach.

**Slide 10 (60 s).** "Every dashboard tile opens the SAP report it came from — the dashboard can't disagree with the system, so people trust it." Mention the −3.7% renegotiation as reporting-turned-into-money.

**Slide 11 (60 s).** Say the counterintuitive part proudly: "Five test cases failed in cycle one — boundary values, an authorization gap, a form bug. That's what testing is for; all fixed, none reopened."

**Slide 12 (60 s).** The Sev-1 story, briefly: detected day 2 via a vendor call, SMTP config divergence, fixed in 4 hours, and permanently prevented with an output smoke test in the cutover checklist. Shows ownership without drama.

**Slide 13 (90 s).** Pause. Read three rows slowly. Then: "≈ fifty lakh recurring, payback under 22 months — and the CFO signs these numbers because the baselines were measured, not remembered."

**Slide 14 (45 s).** Pick lessons 1 and 2 to speak; the rest are for readers.

**Slide 15 (30 s).** End forward-looking, invite questions, hand them the repo link.

---

## Expected Questions & Prepared Answers

**Q1. Walk me through the accounting at goods receipt and invoice.**
GR: Dr Stock (BSX) at PO price × qty, Cr GR/IR (WRX). Invoice: Dr GR/IR + Dr GST input, Cr Vendor. Payment: Dr Vendor, Cr Bank. GR/IR zero = clean 3-way match; residuals reviewed via MB5S, cleared with MR11.

**Q2. Why moving average price and not standard?**
Trading business — stock value should track actual purchase cost, which fluctuates. Standard price suits manufacturing where you cost production against a stable benchmark and analyze variances via PRD.

**Q3. How exactly does your release strategy work?**
Classification-based: characteristics on CEBAN/CEKKO value fields, class 032, release groups P1/P2, codes 01 (manager) and 02 (Head of Procurement), strategies S1 (₹1–5L, one level) and S2 (≥₹5L, sequential two levels), PO strategy Q1 at header. Changes after release re-trigger determination. Boundary at exactly ₹5,00,000 was our best-caught defect.

**Q4. What was the hardest problem in the project?**
Honest answer with arc: MRP data quality. First QAS parallel run produced noisy proposals because legacy consumption history was dirty; we cleansed 12 months of data, seeded ROPs by formula, re-ran for four weeks, and only then trusted automation — 68% auto-PR rate followed.

**Q5. What would you do differently?**
Output smoke test in PRD from day one (the Sev-1); involve AP in tolerance design a week earlier (their sample invoices refined PP/DQ faster than workshops); start key-user recruitment in Explore, not Realize.

**Q6. How did you handle resistance from warehouse staff?**
Design walkthroughs at their sites, champions with status, dock-side posting made *easier* than the old paper trail, and a benefit they felt personally — no month-end reconciliation weekends. Adoption hit 93% of trained users transacting weekly.

**Q7. Where does this design break at 10× volume?**
Storage-location-level inventory becomes the constraint → WM/EWM (planned trigger: ~600 pick lines/day at Bhubaneswar). Manual MRBR review would need ERS + invoice automation. Landscape itself scales (HANA sizing headroom ~4×).

**Q8. Is this a real project?**
Direct answer: "It's a complete simulated implementation — a fictional client, but every artifact is built to delivery standard: config with IMG paths, 54 executed-style test cases, reconciliations, and internally consistent documents. Ask me anything from any layer of it." Confidence, no hedging.

**Q9. What's in the 8 WRICEF objects?**
2 forms (PO PDF, GR/count-sheet), 2 enhancements (release notifications, STO UoM check), 2 reports (dashboard, ROP recalibration), 2 conversions (LTMC aids, 561 loader). Everything else: standard.

**Q10. How do you monitor the system day 2?**
Daily: MD04/MD06 exceptions, MRBR queue, output monitor, job log review. Weekly: open-PO aging, GR/IR (MB5S). Monthly: MMPV auto-close, MB52↔GL reconciliation, KPI dashboard. Quarterly: cycle counts, ABC re-class, ROP review, SoD scan.

---

## Delivery Reminders

- Numbers from memory: 6.5→1.2 days · 88→99.2% · 14→0 · 9%→1.4% · ₹1L/₹5L thresholds · 54 cases · 18 defects · ±0.1%.
- If demoing the repo live: README → org diagram → End-to-End Scenario → Test Cases — that path answers 80% of panels.
- If asked something unbuilt (e.g., consignment): "Out of scope Phase 1 — here's how I'd design it" and give the 30-second sketch. Never bluff a config path.
