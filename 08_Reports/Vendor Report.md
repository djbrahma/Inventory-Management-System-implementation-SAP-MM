# Vendor Performance Report & Scorecards

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Audience:** Procurement Head (monthly), vendor business reviews (quarterly)
**Sources:** ME6H/ME65 (vendor evaluation), ME2L, MB51 (122 reasons), MRBR history

---

## 1. Why Vendor Performance Measurement Matters

The As-Is world had **no data** to challenge vendors: 31% late deliveries were anecdotes, not leverage. Post-SAP, every PO line carries promised vs. actual delivery, every return carries a reason code, and every invoice carries variance history — turning quarterly vendor meetings into fact-based negotiations. The Feb-2026 renegotiation (backed by the first consolidated volume data) cut top-12 SKU prices by 3.7%.

---

## 2. Scoring Model

| Criterion | Weight | Source & Formula |
|---|---|---|
| **On-Time Delivery** | 40% | GR posting date ≤ statistical delivery date (EKET/EKBE); % of lines |
| **In-Full / Quality** | 30% | 1 − (122-returned qty ÷ received qty), reason-weighted (damage counts 2×) |
| **Price Adherence** | 20% | Invoice lines without PP block ÷ total lines (MRBR history) |
| **Responsiveness** | 10% | Order acknowledgments within 48h ÷ POs requiring ack |

**Rating bands:** A ≥ 93.5 · B 85–93.4 · C < 85 (C triggers development plan or source review).

---

## 3. Vendor Scorecard — April–May 2026 (Actuals)

| Vendor | OTD % | In-Full % | Price Adh. % | Resp. % | **Composite** | Rating | Trend |
|---|---|---|---|---|---|---|---|
| 200001 Dell India | 97.2 | 98.9 | 99.1 | 100 | **98.1** | A | ▲ |
| 200010 Kingston | 96.9 | 99.4 | 98.8 | 95 | **97.8** | A | ▬ |
| 200004 Logitech | 96.1 | 99.0 | 97.5 | 98 | **97.2** | A | ▲ |
| 200002 HP India | 95.8 | 97.6 | 98.2 | 96 | **96.9** | A | ▬ |
| 200008 TP-Link | 95.2 | 98.1 | 96.9 | 92 | **96.2** | A | ▲ |
| 200011 WD | 94.1 | 98.4 | 97.0 | 90 | **95.6** | A | ▬ |
| 200005 Samsung | 94.7 | 97.2 | 95.8 | 94 | **95.5** | A | ▼ |
| 200014 Epson | 93.8 | 97.0 | 96.1 | 91 | **94.9** | A | ▬ |
| 200003 Lenovo | 93.4 | 96.8 | 94.9 | 88 | **94.2** | A | ▼ |
| 200016 APC | 92.7 | 96.5 | 95.2 | 85 | **93.4** | B | ▬ |
| 200006 Canon | 92.3 | 95.9 | 94.0 | 87 | **93.0** | B | ▲ |
| 200015 D-Link | 91.2 | 96.2 | 93.8 | 84 | **92.3** | B | ▬ |
| 200007 Cisco | 91.8 | 97.8 | 92.5 | 80 | **92.2** | B | ▼ |
| 200009 Asus | 90.6 | 94.1 | 93.2 | 82 | **91.0** | B | ▲ |
| 200012 Seagate | 89.7 | 95.5 | 92.8 | 78 | **90.6** | B | ▬ |
| 200013 Acer | 88.4 | 91.2* | 92.1 | 75 | **88.3** | B− | ▼ |

\* Acer in-full score reflects the Q1 quality dispute (blocked in source list for 100004 until CAPA closes — see [Source List.md](../05_Master_Data/Source%20List.md)).

### Return Reasons Pareto (all vendors, Apr–May)

| Reason Code | Qty | Share |
|---|---|---|
| 01 Damaged in transit | 41 | 46% |
| 02 Wrong item shipped | 22 | 25% |
| 03 Short-ship (carton variance) | 15 | 17% |
| 04 Quality/DOA | 11 | 12% |

Action from Pareto: packaging clause added to Dell/HP CIP terms; DOA units < 0.4% (industry-acceptable).

---

## 4. Delivery Lead-Time Analysis

| Vendor | Promised (PIR) | Actual Median | Actual P90 | Verdict |
|---|---|---|---|---|
| Dell | 14 | 12 | 15 | Reliable; PIR kept at 14 |
| Cisco | 21 | 20 | 29 | P90 tail long — safety stock for 100028 raised 1→2 |
| Kingston | 8 | 7 | 9 | Excellent |
| Seagate | 10 | 11 | 16 | PIR adjusted to 12; scorecard discussion held |

Lead-time truth feeding back into PIRs/MRP is the **closed loop** that keeps reorder automation honest.

---

## 5. Quarterly Vendor Business Review Pack (Standard Agenda)

1. Scorecard & trend (this report)
2. Spend & share of wallet (ME2L pack)
3. Returns Pareto & CAPA status
4. Blocked-invoice log (price discipline)
5. Next-quarter volume forecast (MRP projection) → price/terms negotiation

---

## 6. Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Scoring on PO-requested date when vendor confirmed later | Punishes honest confirmations | Statistical delivery date basis, updated at confirmation |
| Blaming vendors for warehouse GR posting delays | False lates | Real-time dock posting SOP; GR date = physical date |
| One composite number without drill-down | Vendor disputes stall | Every score traceable to document lists (EKBE/MB51 extracts) |
| Ignoring small vendors | Tail risk unmanaged | All 16 scored; C band triggers action regardless of size |

---

## 7. Interview Questions

1. **How does standard SAP vendor evaluation (ME61/ME6H) work?** — Main criteria (price, quality, delivery, service) with subcriteria, weighted per POrg config; scores semi-automatic from PO history (on-time %, qty reliability) plus manual entries; ME6H shows ranking. TechMart wraps it with the custom composite above for management readability.
2. **Which movement data feeds "quality" without QM?** — 122 returns with mandatory reason codes (MB51 filtered by movement+reason) — a pragmatic Phase-1 proxy until QM inspection lots arrive.
3. **A vendor challenges their OTIF — how do you evidence it?** — EKBE line-level extract: PO item, stat. delivery date, GR date/qty per line; the dispute usually dissolves at line 3.
