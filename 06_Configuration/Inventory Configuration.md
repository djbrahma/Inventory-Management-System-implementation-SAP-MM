# Configuration — Inventory Management & MRP

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transport series:** CFG-IM-* / CFG-MRP-* (S4DK9000xx)

---

## 1. Purpose

Configuration record for goods movements, plant parameters, physical inventory, invoice-verification tolerances, and MRP. These settings govern the daily heartbeat of the warehouses.

> **IMG roots:** `Materials Management → Inventory Management and Physical Inventory` · `Production → MRP` (cross-used for consumption-based planning) · `Materials Management → Logistics Invoice Verification`

---

## 2. Movement Types in Scope

- **IMG:** Inventory Management → Movement Types → Copy, Change Movement Types | **T-code:** OMJJ

| Mvt | Usage at TechMart | FI Posting | Reversal |
|---|---|---|---|
| 101 | GR against PO / STO receipt | Dr BSX / Cr WRX (PO); no FI on STO receipt step | 102 |
| 122 | Return to vendor (ref. GR doc) | Cr BSX / Dr WRX | 123 |
| 201 | GI to cost center (demo units, internal use) | Dr GBB-VBR / Cr BSX | 202 |
| 301 | Plant-to-plant transfer, one-step (urgent, same-city only) | Value transfer between plants (MAP difference to UMB if any) | 302 |
| 311 | SLoc-to-SLoc transfer | none | 312 |
| 351 | GI against STO (two-step out) | In-transit valuation at supplying plant MAP | 352 |
| 344/343 | Unrestricted ↔ blocked (returns quarantine) | none | — |
| 561 | Initial stock load (cutover only) | Dr BSX / Cr GBB-BSA | 562 |
| 701/702 | PI difference gain/loss | GBB-INV | — |

**Policy locks implemented (OMJJ + authorization):**
- **501 (GR without PO) blocked** for all users — every receipt must trace to a PO; the account exists (GBB-ZOB) only as a safety net.
- 561 restricted to the migration role; disabled after hypercare.
- Reason codes **mandatory** for 122 (damaged / wrong item / short-ship / quality) and 701/702 — feeds vendor scorecards and shrinkage analysis.

---

## 3. Plant Parameters & Goods-Movement Control

| Setting | T-code/IMG | Value | Why |
|---|---|---|---|
| Negative stocks | OMJ1 | **Off** all plants/SLocs | Integrity over convenience |
| GR/GI slip printing | OMBR + output WE03 | Active, collective slip per MIGO doc, plant printers | Physical paper trail at dock |
| Missing-parts check | Off | Distribution model doesn't need it | |
| "Delivery completed" default | Auto if within under-delivery tolerance | Keeps open-PO reports honest |
| Posting periods (MM) | MMRV | Current + previous open | Late GRs during close window |
| Period close job | MMPV monthly, day-1 00:15 | Automated with alert on failure |
| Stock types allowed at GR | Unrestricted default; QI/blocked selectable | Returns quarantine uses blocked |

---

## 4. Physical Inventory Configuration

- **IMG:** Inventory Management and Physical Inventory → Physical Inventory

| Setting | Value |
|---|---|
| Cycle counting indicators (OMCO per plant) | A = monthly, B = quarterly, C = half-yearly, D = annual |
| CC indicator assignment | ABC by consumption value, MIBC run quarterly re-classifies |
| Freeze book inventory | ✔ allowed at count creation (MI01) |
| Tolerance per PI difference posting | Storekeeper ₹0 (no posting auth); supervisor ≤ ₹25,000/doc; plant manager unlimited (MI07 auth group) |
| Serial/batch in PI | n/a Phase 1 |

Annual full count remains statutory (31-Mar); cycle counting keeps intra-year accuracy (the 99.2% KPI evidence).

---

## 5. Logistics Invoice Verification Tolerances

- **IMG:** MM → Logistics Invoice Verification → Invoice Block → Set Tolerance Limits (company code TM01)

| Key | Meaning | Lower | Upper | Action on Breach |
|---|---|---|---|---|
| **PP** | Price variance (invoice vs. PO) | −2.5% / ₹500 abs | +2.5% / ₹500 abs | Item blocked (R) |
| **DQ** | Quantity variance (invoice vs. GR) | — | any positive | Blocked |
| **BD** | Small difference (auto-post) | ±₹50 | | Posts to small-diff account |
| ST | Date variance | not active | | — |

- **GR-based IV mandatory** (vendor LFM1 default) → invoice line proposal = GR quantities; invoice before GR impossible.
- Duplicate invoice check active (reference + date + amount + vendor).
- **MRBR** run daily by AP supervisor; release reasons logged. ERS (evaluated receipt settlement) evaluated, deferred to Phase 2 for top OEMs.

---

## 6. MRP Configuration (Consumption-Based Planning)

### 6.1 Activation & Scope
- MRP activated per plant (OMDU); **MRP Live** (`MD01N`) nightly 01:00 all plants; MRP areas not used Phase 1 (plant-level planning; RT01 excluded via SLoc MRP indicator on MARD).

### 6.2 Planning Parameters (standard objects used)

| Object | Value | Notes |
|---|---|---|
| MRP type | `VB` manual reorder point | ROP maintained per material/plant |
| Lot size | `HB` replenish to max | Max stock per material/plant |
| Rounding | Rounding profiles for carton-packed accessories (e.g., mice ×20) | Vendor pack sizes respected |
| Safety stock | Static per material/plant | Formula below |
| Scheduling | Planned delivery time (PIR/material) + GR processing 1 day + Z1–Z5 calendars | Regional holidays respected |
| MRP controllers | 001–005 = plant buyer per plant (OMD0) | Exception routing |
| Availability check group | 01 daily requirements | ATP basis for Phase 3 SD |

### 6.3 Reorder Point & Safety Stock Formula (Business Rule)

```
Safety stock = Z × σ(daily demand) × √(lead time days)      [Z = 1.65 → 95% service for A items]
Reorder point = (avg daily demand × lead time) + safety stock
Maximum stock = reorder point + economic review quantity (≈ 2–4 weeks of demand)
```

Applied per material from 12 months of cleansed legacy consumption; quarterly recalibration job (custom report ZMM_ROP_REVIEW, WRICEF R-02) proposes updates; buyer approves via MM17 mass change.

### 6.4 Exception Monitoring

| Exception Group | Example Messages | Daily Owner |
|---|---|---|
| Urgency | 96 stock fallen below safety | Plant buyer (MD06 filter) |
| Rescheduling | 10/15 bring forward/postpone | Buyer |
| Master data | 52 no BOM/source — here: missing PIR | MDA |

---

## 7. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Leaving 501/561 open after go-live | Untraceable stock appears; audit finding | Lock by role + date; 561 retired post-hypercare |
| Copying movement types and forgetting value strings | GL misposting | New Z-movements avoided entirely Phase 1 |
| Tolerances set to zero "for control" | Every trivial ₹10 rounding blocks an invoice; AP drowns | BD small-difference auto-post ±₹50; PP realistic at 2.5% |
| MRP live without cleansed consumption history | Garbage proposals destroy buyer trust week 1 | ROPs seeded from cleansed data + 4-week parallel run in QAS (rehearsal with real Feb-2026 demand) |
| No reason codes on returns/differences | Vendor scorecards and shrinkage analysis impossible | Mandatory reason codes 122/701/702 |

---

## 8. Interview Q&A

**Q: Why reorder-point planning (VB) and not forecast-based or MRP with demands?**
Distribution business with stable, independent item demand — consumption-based ROP is simple, transparent, and self-correcting quarterly. Forecast models (VV) are the roadmap for seasonal items once 24 months of clean history exists.

**Q: What exactly does MRP Live do differently from classic MRP?**
Runs planning in HANA (SQL-level set processing) rather than ABAP loops — full 5-plant run in ~4 minutes, enabling intraday re-runs for urgencies. Functionally, planning results are equivalent for VB/HB logic.

**Q: An invoice is blocked with key DQ — what happened and who fixes it?**
Invoice quantity exceeds received quantity (e.g., vendor bills 25, GR shows 22). AP supervisor sees it in MRBR; resolution is either missing GR posted (warehouse) or vendor credit note (buyer dispute). Never released "to keep vendor happy" — that's the leakage the project eliminated.
