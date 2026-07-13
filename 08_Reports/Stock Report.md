# Stock Reports (MB52 · MMBE · MB5B)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Audience:** Warehouse managers (daily), Finance (month-end), Management (on demand)

---

## 1. Report Family Overview

| Report | T-Code | Question It Answers | Frequency at TechMart |
|---|---|---|---|
| Warehouse Stock | **MB52** | "What is on hand, where, and what is it worth — right now?" | Daily ops + month-end valuation |
| Stock Overview | **MMBE** | "Where is this one material across the company?" | Ad hoc (sales queries, buyers) |
| Stock on Posting Date | **MB5B** | "What was stock on date X / how did it move in a period?" | Audit, month-comparisons, stock-out analysis |
| Stock in Transit | MB5T | "What is between plants right now?" | STO monitoring |

---

## 2. MB52 — Warehouse Stock Report

**Selection used for the daily ops variant `TM_DAILY`:** Plant TM10–TM50; SLoc all; material group optional; "Display negative stocks only" off (none exist); layout `/TMOPS` (plant → SLoc → material, value columns on).

### Sample Output (30-Apr-2026 snapshot, extract — Plant TM20)

| Material | Description | SLoc | Unrestricted | In QI | Blocked | Value (₹) |
|---|---|---|---|---|---|---|
| 100001 | Dell Latitude 5440 | MW01 | 27 | 0 | 0 | 17,54,055 |
| 100002 | HP ProBook 450 G10 | MW01 | 19 | 0 | 0 | 11,11,500 |
| 100007 | HP Pro Tower 290 G9 | MW01 | 14 | 0 | 0 | 6,37,000 |
| 100009 | Dell P2422H Monitor | MW01 | 40 | 0 | 0 | 5,40,000 |
| 100009 | Dell P2422H Monitor | FG01 | 4 | 0 | 0 | 54,000 |
| 100012 | Samsung 32" Curved | MW01 | 11 | 0 | 0 | 2,36,500 |
| 100017 | Logitech M185 Mouse | MW01 | 187 | 0 | 0 | 1,48,665 |
| 100019 | Samsung 870 EVO SSD | MW01 | 104 | 0 | 0 | 3,95,200 |
| 100020 | WD SN580 1TB | MW01 | 73 | 0 | 0 | 4,08,800 |
| 100028 | Cisco Catalyst 1300 | MW01 | 6 | 0 | 0 | 3,48,000 |
| 100036 | Logitech C270 | MW01 | 63 | 0 | 0 | 1,10,250 |
| 100037 | Logitech C920 | MW01 | 28 | 0 | 0 | 1,73,600 |
| 100039 | APC BR1000VA | MW01 | 21 | 0 | 0 | 1,99,500 |
| … | | | | | | |
| **Plant TM20 total** | | | | | | **₹2.41 Cr** |

### Company Totals by Plant (same snapshot)

| Plant | Stock Value | Share | Δ vs. Cutover (01-Apr) |
|---|---|---|---|
| TM10 Bhubaneswar | ₹2.86 Cr | 32% | −1.4% |
| TM20 Bengaluru | ₹2.41 Cr | 27% | +0.6% |
| TM30 Hyderabad | ₹1.58 Cr | 18% | −2.1% |
| TM40 Pune | ₹1.06 Cr | 12% | +0.3% |
| TM50 Kolkata | ₹0.98 Cr | 11% | −0.9% |
| **Total** | **₹8.89 Cr** | 100% | −0.8% |

Month-end use: MB52 grand total reconciles to GL accounts 1310000+1340000 (balance from FS10N/FAGLL03) — the half-day close that replaced the 8-day marathon.

---

## 3. MMBE — Stock Overview (Single Material Drill)

Layout: client → company → plant → SLoc rows; columns per stock type, incl. on-order (open POs) and in-transit. Example for material 100001 in [Storage Location.md §5](../04_Organization_Structure/Storage%20Location.md) — used by sales daily to promise availability ("check MMBE before committing").

---

## 4. MB5B — Stock on Posting Date

**Use case (real, Apr-2026):** verify the stock-out KPI — for each A-class SKU, days with zero closing stock. Selection: material list (A-class), plant, period 01.04–30.04, "valuated stock" category. Output per material: opening, receipts, issues, closing per day → 9 stock-out SKU-days counted (target ≤ 10 met).

**Audit use:** statutory auditors received MB5B 31-03 vs. 01-04 to tie cutover stock to the first S/4 balance — zero variance.

---

## 5. Practical Tips, Mistakes, Best Practices

| Tip / Mistake | Detail |
|---|---|
| Save layouts, don't retrain columns daily | `/TMOPS` (ops) and `/TMFIN` (valuation) layouts transported as part of go-live package |
| MB52 shows SLoc "value" but valuation is plant-level | Values are MAP allocations — never audit SLoc "value" independently |
| Don't use MB52 for historical questions | It is *now-only*; history = MB5B |
| Special stock blind spot | Selection must include special stock indicators if consignment (Phase 2) arrives |
| RT01 stock in sales availability | Excluded from MRP by design; sales checks unrestricted MW01/FG01 only |

---

## 6. Interview Questions

1. **MB52 vs. MMBE vs. MB5B in one line each?** — MB52: mass stock+value list now; MMBE: one material, all levels, incl. inbound; MB5B: stock reconstructed for any date/period from movements.
2. **How do you reconcile MM stock to FI at month-end?** — MB52 totals by valuation class ↔ GL stock accounts (BSX targets); differences investigated via MB51 vs. FAGLL03 postings (should be zero with automatic account determination and no direct GL postings to stock accounts — those are locked "post automatically only").
3. **Why can MB5B differ from an old MB52 screenshot?** — Back-dated postings into the open previous period (MMRV) legally change reconstructed history; the screenshot was point-in-time truth.
