# Purchase Reports (ME2N · ME2L · ME2M · Spend Analysis)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Audience:** Buyers (daily), Procurement Head (weekly), CFO (monthly)

---

## 1. Report Family

| Report | T-Code | Question Answered |
|---|---|---|
| POs by document | **ME2N** | "Which POs are open / overdue / awaiting GR or invoice?" |
| POs by vendor | **ME2L** | "What did we order from Dell this quarter?" |
| POs by material | **ME2M** | "Who did we buy laptops from, at what prices?" (duplicate-order check) |
| PRs list | ME5A | Requisition pipeline & approval aging |
| General analyses | ME80FN | Flexible document analysis with drilldown |
| Spend/dashboard | Fiori analytical app (custom, WRICEF R-01) | Monthly management pack |

**Selection parameters that matter (interview favorite):** `WE101` = open goods receipt · `RECHNUNG` = invoice expected/open — these turn ME2N from a list into an operations tool.

---

## 2. Pending (Open) Purchase Orders — ME2N + WE101

**Daily expediting variant `TM_OPEN_GR`:** selection parameter WE101, PGr T01–T03, delivery date ≤ today+7.

### Sample Output (05-May-2026, extract)

| PO | Vendor | Material | Ordered | Received | Open | Delivery Date | Days Overdue | Buyer Action |
|---|---|---|---|---|---|---|---|---|
| 4500000482 | 200007 Cisco | 100028 Catalyst 1300 | 4 | 0 | 4 | 28.04.2026 | 7 | Escalated — Cisco confirms 09.05 |
| 4500000517 | 200003 Lenovo | 100003 ThinkPad E14 | 15 | 10 | 5 | 02.05.2026 | 3 | Partial received; balance in transit |
| 4500000523 | 200009 Asus | 100004 VivoBook 15 | 20 | 0 | 20 | 04.05.2026 | 1 | Reminder 1 sent (auto, per value key TM1) |
| 4500000531 | 200006 Canon | 100032 PIXMA G3010 | 12 | 0 | 12 | 06.05.2026 | 0 | On track |
| 4500000535 | 200016 APC | 100038 BX600C UPS | 40 | 0 | 40 | 07.05.2026 | 0 | On track |

**KPI extracted weekly:** overdue open lines ÷ total open lines → vendor OTIF input; also drives the Low-Stock risk report cross-check.

---

## 3. Purchase History / Spend — ME2L & Monthly Pack

### Spend by Vendor (April 2026)

| Vendor | POs | Spend (net ₹) | Share | vs. Mar |
|---|---|---|---|---|
| 200001 Dell India | 38 | 92,40,000 | 29.5% | +4% |
| 200002 HP India | 29 | 61,10,000 | 19.5% | +1% |
| 200003 Lenovo | 18 | 38,90,000 | 12.4% | −6% |
| 200005 Samsung | 16 | 24,60,000 | 7.9% | +2% |
| 200007 Cisco | 6 | 21,75,000 | 6.9% | +11% |
| 200004 Logitech | 21 | 14,30,000 | 4.6% | −2% |
| 200010 Kingston | 14 | 12,85,000 | 4.1% | +3% |
| Others (9) | 47 | 47,10,000 | 15.1% | — |
| **Total** | **189** | **₹3,13,00,000** | 100% | +1.8% |

### Spend by Material Group (April 2026)

| Group | Spend (₹) | Share |
|---|---|---|
| LAPT Laptops | 1,32,50,000 | 42.3% |
| DESK Desktops | 44,20,000 | 14.1% |
| MONI Monitors | 33,80,000 | 10.8% |
| NETW Networking | 29,90,000 | 9.6% |
| STOR Storage | 24,70,000 | 7.9% |
| PRNT Printers | 18,60,000 | 5.9% |
| Others | 29,30,000 | 9.4% |

---

## 4. PR Pipeline & Approval Aging (ME5A)

Weekly governance check: PRs in status "blocked" by age bucket.

| Age Pending Approval | Count (w/e 08-May) | Action |
|---|---|---|
| < 24 h | 11 | Normal |
| 24–48 h | 3 | Reminder digest (auto) |
| > 48 h | 1 | PM escalation to approver's manager |

Approval cycle time (creation→final release) averaged **0.6 days** in April — the release-notification WRICEF earning its keep.

---

## 5. Duplicate-Order Guard (ME2M Routine)

Before converting any manual PR, buyers run ME2M for the material with "open POs only": existing open coverage + MD04 receipts view = no duplicate commitments. April–May audit: **zero duplicate POs** (was 14/quarter As-Is).

---

## 6. Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Judging vendor delay from PO delivery date alone | Confirmed-date changes invisible | Compare against confirmation (AB) dates; OTIF uses stat. delivery date vs. GR posting |
| Spend reports on gross values | GST inflates comparisons | Net values standard in all packs |
| Exporting to Excel and "fixing" numbers | Shadow truth returns | Layouts + Fiori dashboard are the single source; exports read-only |
| Ignoring `Delivery completed` flags | Phantom open POs pollute expediting list | Flag discipline at GR; weekly ME2N hygiene review |

---

## 7. Interview Questions

1. **How do you list POs with pending goods receipt?** — ME2N with selection parameter WE101 (or ME2M/ME2L variants); Fiori "Monitor Purchase Order Items" app equivalently.
2. **Where does spend-by-vendor data physically come from?** — EKKO/EKPO (+EKBE for received/invoiced values), aggregated by LIFNR; the Fiori app reads a CDS view on the same tables.
3. **A PO shows open quantity but the vendor says it delivered everything — top 3 causes?** — GR posted to wrong PO/item; under-delivery within tolerance without "delivery completed" flag; return 122 reopened the quantity.
