# Execution Guide — Create Material (MM01 / MM02 / MM03)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Role:** Master Data Analyst (role Z_MM_MDM)
**Mockup:** [12_Screenshots/MM01.svg](../12_Screenshots/MM01.svg)

---

## 1. Transaction Overview

| T-Code | Purpose | Business Use at TechMart |
|---|---|---|
| **MM01** | Create material (or extend to new plant/SLoc/views) | New SKU onboarding after approved request form |
| **MM02** | Change material | Reorder-point updates, description corrections, purchasing-group moves |
| **MM03** | Display material | Reference lookup by any user |
| MM04 | Display changes | Audit of who changed what |
| MM06 | Flag for deletion | SKU end-of-life |
| MM17 | Mass change | Quarterly ROP recalibration |
| MM60 | Materials list | Catalogue extracts |

---

## 2. Worked Example — Creating Material 100037 (Logitech C920 Webcam)

**Business trigger:** the Networking Team adds the C920 Pro to the conferencing portfolio; request form MD-REQ-2026-041 approved (no duplicate found — MPN `960-000998` checked).

### Step-by-Step (MM01)

1. **Initial screen**
   - Industry Sector: `M` Mechanical/Trade (defaulted, hidden by transaction variant)
   - Material Type: `HAWA` Trading goods
   - Material number: *left blank* — internal assignment
2. **Select Views:** Basic Data 1, Purchasing, MRP 1, MRP 2, Plant Data/Storage 1, Accounting 1
3. **Organizational Levels:** Plant `TM20`, Storage Location `MW01`
4. **Basic Data 1:** Description `Logitech C920 Pro HD Webcam`; Base UoM `EA`; Material Group `WEBC`; Gross/net weight 0.26/0.16 kg; EAN as per carton.
5. **Purchasing:** Purchasing Group `T02`; Purchasing value key `TM1`; **Source list flag: off** (dual sourcing allowed for accessories); AutoPO: off (new item — no history).
6. **MRP 1:** MRP Type `VB`; Reorder point `20`; MRP controller `002`; Lot size `HB`; Max stock `50`.
7. **MRP 2:** Procurement type `F`; Planned delivery time `10`; GR processing `1`; Safety stock `6`.
8. **Plant/Storage 1:** no special settings (no batch/serial Phase 1).
9. **Accounting 1:** Valuation class `3100`; Price control `V`; Moving price `6,200.00` (initial from quotation), per 1 EA.
10. **Save** → message: *"Material 100037 created"*.

### Immediately After (the part beginners forget)

| Follow-Up | Transaction | Why |
|---|---|---|
| Info record with Logitech | ME11 (PIR 5300000023) | Price determination for POs |
| Extend to TM10 if east stock planned | MM01 (extend views to TM10) | Otherwise TM10 documents fail |
| First PR/PO test in QAS-mirror | — | MDA runbook step |

---

## 3. Required Inputs (Field Reference)

| Field | View | Required? | TechMart Rule |
|---|---|---|---|
| Description | Basic 1 | ✔ | `<Brand> <Model> <Key spec>` pattern, ≤ 40 chars |
| Base UoM | Basic 1 | ✔ | EA (M for cable) — never changed after creation |
| Material group | Basic 1 | ✔ (field selection) | One of the 12 groups |
| Purchasing group | Purchasing | ✔ | Routes PRs to buyer team |
| MRP type + ROP + Max | MRP 1 | ✔ for planned items; `ND` for new/C items | Seeded by formula, buyer-agreed |
| Valuation class | Accounting 1 | ✔ | 3100 HAWA / 3040 ERSA |
| Price control + price | Accounting 1 | ✔ | V + initial quotation price |

## 4. Expected Output & Verification

- Material number from range 100001–199999; MARA/MARC/MARD/MBEW records created (verify: MM03 all views, or SE16N spot-check in DEV only).
- MM60 shows the material under its group; MD04 shows an empty stock/requirements list for the plant.

## 5. Common Errors & Resolutions

| Error / Symptom | Cause | Resolution |
|---|---|---|
| "The material type HAWA is not defined for internal number assignment" | Number range config missing (fresh system) | MMNR interval + assignment (config, not user issue) |
| "Valuation area TM20 not yet productive" | MM period not initialized | OMSY/MMPI (cutover checklist item C-14) |
| Required-field error on save | Field selection enforcement working | Complete the field — do not seek an override |
| Material created but PO fails "not maintained in plant TM30" | Created only for TM20 | MM01 extend to TM30 (views re-selected for new plant) |
| Duplicate SKU discovered later | Request-form duplicate check skipped | Flag duplicate via MM06, merge stock by 311/transfer, RCA in MDM log |

## 6. Interview Questions on MM01

1. **What are the organizational levels of each material master view?** — Basic (client), Purchasing/MRP (plant), Storage (plant+SLoc), Accounting (valuation area = plant).
2. **Extend vs. create?** — Same MM01 transaction: existing material + new org levels/views creates only the missing MARC/MARD/MBEW records.
3. **Can you change base UoM after postings exist?** — Practically no (stock, open docs block it); use alternative UoMs instead. Get it right at creation.
4. **How do you prevent duplicate materials organizationally and technically?** — Single creation role, request form with MPN duplicate check, field-selection-mandatory attributes, and internal numbering removing "creative" codes.
5. **Why might MRP type be ND for a brand-new item?** — No consumption history to justify a reorder point; run manually until history accrues, then promote to VB in the quarterly ABC review.
