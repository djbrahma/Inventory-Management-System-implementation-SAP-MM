# Project Objectives

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Document Version:** 1.0 (Approved by Steering Committee, 28-Nov-2025)

---

## 1. Purpose

This document states the **measurable objectives** the project must achieve. Objectives differ from scope: scope says what will be built; objectives say what the business will gain and how success will be measured. Each objective is SMART — Specific, Measurable, Achievable, Relevant, Time-bound — and is tracked in [Success Metrics.md](Success%20Metrics.md).

---

## 2. Strategic Objective

> **Establish a single, real-time, auditable system of record for procurement and inventory across all five TechMart warehouses, enabling the company to double its distribution volume over three years without proportionally increasing back-office headcount.**

---

## 3. Primary Objectives

### O1 — Automate the Procure-to-Pay Cycle

| Aspect | Detail |
|---|---|
| **Statement** | Replace email/Excel-based purchasing with system-driven PR → approval → PO → GR → invoice → payment |
| **Baseline** | PR-to-PO cycle: 6.5 days average; 100% manual document creation |
| **Target** | PR-to-PO cycle ≤ 1.5 days; ≥ 60% of replenishment PRs generated automatically by MRP |
| **Measured by** | Cycle-time report (EBAN creation date vs. EKKO creation date), 8 weeks post-go-live |
| **SAP enablers** | ME51N, release strategy, ME21N with info-record price defaulting, MRP type VB |

### O2 — Achieve Inventory Record Accuracy ≥ 99%

| Aspect | Detail |
|---|---|
| **Statement** | System stock must match physical stock at all five plants |
| **Baseline** | ~88% accuracy (12% deviation found in Sept-2025 sample count) |
| **Target** | ≥ 99% record accuracy by value within 8 weeks of go-live |
| **Measured by** | Cycle count variance reports (MI20) |
| **SAP enablers** | Real-time MIGO postings, movement-type discipline, cycle counting |

### O3 — Eliminate Duplicate and Maverick Purchasing

| Aspect | Detail |
|---|---|
| **Statement** | Every purchase must flow through an approved PO to an approved vendor at an agreed price |
| **Baseline** | 14 duplicate POs/quarter; ~₹18 lakh duplicate spend in FY 2024-25; untracked ad-hoc purchases |
| **Target** | Zero duplicate POs; 100% of purchases via released POs; 95% price compliance to info records |
| **SAP enablers** | Open-PO visibility (ME2M/MD04), source lists, info records, release strategy |

### O4 — Enforce 3-Way Match Before Payment

| Aspect | Detail |
|---|---|
| **Statement** | No vendor invoice is paid unless it matches PO price and received quantity within tolerance |
| **Baseline** | 9% of invoices paid with mismatches; recovery efforts cost ~₹6 lakh/year |
| **Target** | Invoice mismatch leakage < 1.5%; 100% of deviations blocked and reviewed |
| **SAP enablers** | MIRO, tolerance keys PP/DQ, MRBR blocked-invoice workflow |

### O5 — Prevent Stock-Outs on Fast-Moving Items

| Aspect | Detail |
|---|---|
| **Statement** | Reorder proposals must be raised automatically before stock runs out |
| **Baseline** | 47 stock-out events/quarter on A-class SKUs |
| **Target** | ≤ 10 stock-out events/quarter; automatic PR for 100% of MRP-planned materials below reorder point |
| **SAP enablers** | Reorder-point planning (VB), safety stock, MRP Live daily run, MD04 monitoring |

### O6 — Real-Time Management Visibility

| Aspect | Detail |
|---|---|
| **Statement** | Management must see stock value, open spend, and vendor performance on demand — not at month-end |
| **Baseline** | 8-day month-end reconciliation to produce a stock report |
| **Target** | Live reports (MB52, ME2N) available to management in < 1 minute; monthly dashboard published on working day 1 |
| **SAP enablers** | Standard MM reporting, Fiori dashboard |

---

## 4. Secondary Objectives

| ID | Objective | Target |
|---|---|---|
| S1 | Build internal SAP competency | 2 trained key users per plant + 1 central MM power user by go-live |
| S2 | Clean master data foundation | 100% of migrated materials/vendors pass data quality validation |
| S3 | Audit readiness | Every stock/purchase document traceable to user, date, reference (statutory audit FY 2026-27 with zero inventory qualifications) |
| S4 | Vendor relationship data | Vendor scorecards for top 10 vendors from Q1 FY 2026-27 |

---

## 5. Objectives → Benefits Map

```mermaid
flowchart LR
    O1[O1 P2P Automation] --> B1[Lower processing cost<br/>faster fulfilment]
    O2[O2 Inventory Accuracy] --> B2[Fewer lost sales<br/>lower buffer stock]
    O3[O3 No Duplicate POs] --> B3[Direct spend saving<br/>~₹18 lakh/yr]
    O4[O4 3-Way Match] --> B4[Leakage prevention<br/>~₹6 lakh/yr]
    O5[O5 No Stock-Outs] --> B5[Revenue protection<br/>customer retention]
    O6[O6 Live Visibility] --> B6[Faster decisions<br/>audit readiness]
    B1 & B2 & B3 & B4 & B5 & B6 --> ROI[Business Case ROI:<br/>payback < 22 months]
```

---

## 6. What This Project Does NOT Aim to Do

Being explicit prevents mismatched expectations:

- It does **not** automate sales/billing (Phase 3 — SD).
- It does **not** optimize warehouse internal logistics (bins, picking paths) — Phase 2 WM/EWM.
- It does **not** reduce warehouse headcount; it redirects effort from reconciliation to service.

---

## 7. Interview Notes

- **Q: How were objectives validated?** Each has a baseline measured during the Explore phase (Sept–Dec 2025 data), a numeric target, a measurement method, and an owner. Post-go-live results are in [Success Metrics.md](Success%20Metrics.md).
- **Q: Why is "≥60% of PRs auto-generated" a good target rather than 100%?** New/one-off purchases (e.g., a new product line) legitimately start as manual PRs. Forcing 100% MRP coverage would require planning data for items with no consumption history — bad practice.
- **Common mistake:** writing objectives like "implement SAP MM successfully". That is an activity, not an objective — it has no baseline, target, or measure.
