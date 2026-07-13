# Inventory Analysis Reports (Movements · Aging · Slow/Fast Movers · Reorder)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Audience:** Warehouse managers, buyers, Finance (provisioning), Management

---

## 1. Report Family

| Report | Basis | Question Answered |
|---|---|---|
| Goods Receipt Summary | **MB51** (mvt 101/102/122) | "What arrived, what bounced, per plant/period?" |
| Movement Audit | MB51 (all movements) | "Who moved what, when, with which reference?" |
| Inventory Aging | MB5B period logic + receipt dates | "How old is our stock?" |
| Slow-Moving Items | MC46 logic | "What hasn't moved in 90+ days?" |
| Fast movers | Consumption ranking (MC.9/MCBA-style totals) | "Top items by issue volume" |
| Reorder Status | MD04/MDO7 collective | "What is at/below reorder point right now?" |
| Physical Inventory Differences | MI20 | "Count accuracy per plant" |

---

## 2. Goods Receipt Summary (MB51 · April 2026)

Variant `TM_GR_MONTH`: movements 101/102/122, all plants, layout grouped by plant.

| Plant | 101 GR Docs | GR Value (₹) | 102 Reversals | 122 Returns | Return Value (₹) | Return Rate |
|---|---|---|---|---|---|---|
| TM10 | 118 | 96,20,000 | 2 | 9 | 2,84,000 | 2.9% |
| TM20 | 104 | 88,70,000 | 1 | 7 | 3,61,000* | 4.1% |
| TM30 | 71 | 54,30,000 | 1 | 4 | 1,12,000 | 2.1% |
| TM40 | 49 | 38,90,000 | 0 | 2 | 46,000 | 1.2% |
| TM50 | 46 | 35,10,000 | 1 | 3 | 87,000 | 2.5% |
| **Total** | **388** | **₹3,13,20,000** | 5 | 25 | ₹8,90,000 | 2.8% |

\* Includes the golden-thread 3-laptop transit damage (₹1,95,000).

Reversal rate (102) of ~1.3% of documents = healthy posting discipline (target < 2%).

---

## 3. Inventory Aging (30-Apr-2026)

Stock bucketed by last-receipt date (FIFO assumption per material/plant):

| Age Bucket | Value (₹) | Share | Assessment |
|---|---|---|---|
| 0–30 days | ₹5.58 Cr | 62.8% | Healthy — fast turnaround |
| 31–60 days | ₹2.01 Cr | 22.6% | Normal |
| 61–90 days | ₹0.86 Cr | 9.7% | Watch list |
| 90+ days | ₹0.44 Cr | 4.9% | Slow-mover review (below) |

Aging trend is the early warning for the dead-stock problem that had locked ₹28 lakh pre-SAP; the 90+ bucket is reviewed monthly with markdown/transfer decisions.

---

## 4. Slow-Moving Inventory (90+ Days No Consumption, 30-Apr)

| Material | Description | Plant | Stock | Value (₹) | Days Since Last Issue | Decision (May review) |
|---|---|---|---|---|---|---|
| 100012 | Samsung 32" Curved | TM40 | 6 | 1,29,000 | 104 | Transfer 4 → TM20 (demand exists) |
| 100030 | D-Link DIR-825 | TM30 | 14 | 44,800 | 98 | Bundle promo with switches |
| 100035 | Canon MF244dw | TM50 | 4 | 98,000 | 121 | Hold — institutional tender expected |
| 100023 | WD My Passport | TM40 | 11 | 46,200 | 95 | Clearance to retail channel |
| 100008 | ThinkCentre neo 50t | TM30 | 3 | 1,43,400 | 92 | Transfer → TM50 (fixed source plant) |
| **Total 90+** | | | | **₹4.4 lakh** | | vs. ₹28 lakh pre-SAP |

---

## 5. Fast-Moving Items (April Issues, Top 10 by Qty)

| Rank | Material | Description | Issued Qty | Turns (annualized) |
|---|---|---|---|---|
| 1 | 100016 | Logitech B100 Mouse | 412 | 13.3 |
| 2 | 100013 | Logitech K120 Keyboard | 356 | 14.8 |
| 3 | 100042 | Cat6 Patch Cable 1m | 344 | 8.1 |
| 4 | 100021 | Kingston A400 480GB | 187 | 15.9 |
| 5 | 100024 | Kingston Fury 8GB | 165 | 12.1 |
| 6 | 100017 | Logitech M185 | 158 | 10.1 |
| 7 | 100019 | Samsung 870 EVO | 139 | 16.0 |
| 8 | 100038 | APC BX600C UPS | 96 | 11.9 |
| 9 | 100009 | Dell P2422H | 88 | 24.0 |
| 10 | 100001 | Dell Latitude 5440 | 71 | 31.6 |

High-turn A items get monthly cycle counts and tightest ROP calibration — turns data also drives the Phase-2 auto-PO expansion list.

---

## 6. Reorder Status Report (MD07 Collective · 05-May-2026 07:45)

Traffic-light view per MRP controller:

| Material | Plant | Available | ROP | Coverage | Signal | Action State |
|---|---|---|---|---|---|---|
| 100004 | TM30 | 8 | 10 | 6 days | 🔴 | PR 0010000733 created by MRP, in release |
| 100018 | TM30 | 62 | 80 | 9 days | 🔴 | PO 4500000561 open, due 08.05 |
| 100028 | TM20 | 6 | 4 | ok | 🟢 | — |
| 100039 | TM20 | 21 | 15 | ok | 🟢 | — |
| 100030 | TM50 | 41 | 30 | ok | 🟡 trend | Slow-mover — ROP reduction proposed |

---

## 7. Physical Inventory Accuracy (MI20 Summary · April Cycle Counts)

| Plant | Items Counted | Variance Docs | Abs. Variance Value | Accuracy (value) |
|---|---|---|---|---|
| TM10 | 84 | 5 | ₹18,200 | 99.4% |
| TM20 | 78 | 4 | ₹21,700 | 99.1% |
| TM30 | 52 | 3 | ₹9,800 | 99.3% |
| TM40 | 41 | 2 | ₹6,100 | 99.2% |
| TM50 | 39 | 3 | ₹8,400 | 99.0% |
| **Company** | 294 | 17 | ₹64,200 | **99.2%** ✅ |

---

## 8. Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Aging from material-master "created on" dates | Nonsense ages | Receipt-date-based buckets (EKBE/MATDOC) |
| Slow-mover report without pending-demand check | Clearing stock a tender needs next month | Cross-check MD04 demands before markdown |
| Counting everything annually only | Year-long blind spots | ABC cycle counting (A monthly) |
| Treating 102 reversals as returns | Vendor scores corrupted | 102 ≠ 122 — separate columns everywhere |

---

## 9. Interview Questions

1. **How do you identify slow-moving stock in SAP?** — MC46 (days without consumption), or MB5B/consumption history logic; at TechMart wrapped in a monthly review with disposition decisions.
2. **What is inventory turns and why do buyers care?** — Annualized issues ÷ average stock; high turns justify tighter ROPs and auto-PO; low turns question the max-stock setting.
3. **MI20 shows a variance — walk the process.** — Recount if material, post difference MI07 (701/702 → GBB-INV), root-cause (posting discipline vs. shrinkage), feed systematic causes into process fixes; accuracy KPI tracks value-weighted result.
