# Project Presentation — Print Version

**Inventory Management System using SAP MM · TechMart Pvt Ltd**
Print-ready one-page-per-slide rendition of the 15-slide deck. Full slide content: [11_Presentation/Presentation Outline.md](../11_Presentation/Presentation%20Outline.md) · Speaker notes & Q&A: [Speaker Notes.md](../11_Presentation/Speaker%20Notes.md).

---

## 1 · Title
**Inventory Management System using SAP MM** — end-to-end S/4HANA implementation case study. TechMart Pvt Ltd, computer hardware distribution. *1 company code · 5 plants · 3 purchasing orgs · 42 materials · 16 vendors · go-live 01-Apr-2026.*

## 2 · The Business & Its Problem
Five warehouses on Excel + email: ₹18L/yr duplicate POs, 12% inventory deviation, 9% invoice mismatches, 47 stock-outs/quarter, 8-day month-end closes. Measured, not anecdotal.

## 3 · The Solution in One Picture
S/4HANA 2023 + MM with FI integration; Fiori UX; SAP Activate in 20 weeks; 93% fit-to-standard, 8 WRICEF objects.

## 4 · Scope on a Page
In: enterprise structure, master data, PR/PO with 2-level release, GR/returns/STO, physical inventory, 3-way-match LIV, reorder-point MRP, reporting, migration, training. Out (Phase 2/3): SD, WM/EWM, QM, Ariba, serials.

## 5 · Enterprise Structure Design
TM01 → plants TM10–TM50 (each = warehouse: own MAP, MRP, GSTIN) → 5 identical storage locations each. Hybrid purchasing: TMCP central (78% of spend) + TMEP/TMSP zonal. Category-based buyer groups T01–T03.

## 6 · Master Data Foundation
42 materials / 12 groups, internal numbering, gatekeeper governance; 16 BP vendors with GR-based IV defaults; 45 info records ("nobody types prices"); source lists enforcing brand authorization. Migration reconciled to ±0.1%.

## 7 · The Procure-to-Pay Flow
MRP (68% of PRs) → value-based release ₹1L/₹5L → PO priced from info records → auto PDF to vendor → dock-side MIGO → 3-way match MIRO → F110. Touchless auto-PO for 12 stable SKUs.

## 8 · The Golden Thread (Demo Storyline)
PR 0010000458 → double release → PO 4500000123 (25 Dell laptops, ₹16.25L) → GR 5000000891 → 3 damaged returned (122) → invoice blocked on quantity → credit memo → GR/IR = 0 → paid day 30. Every step auditable.

## 9 · Controls That Stop the Leaks
Duplicate POs → open-PO visibility; habit approvals → release strategy; invoice errors → PP/DQ tolerances + MRBR; grey sourcing → source lists; untracked returns → reason-coded 122 + credit chase.

## 10 · Reporting & Dashboard
Live MB52/MB51/ME2N variants + Fiori KPI dashboard on CDS views — every tile drills to its source report. Vendor scorecards → fact-based negotiation (−3.7% on top SKUs).

## 11 · Quality Evidence
54 test cases, 2 integration cycles, 12 UAT scripts on migrated data; 18 defects closed, 0 reopened; boundary testing caught the one approval-bypass bug pre-UAT.

## 12 · Cutover & Go-Live
5-day runbook, ±0.1% stock reconciliation, output smoke test, GO on schedule; hypercare 46→7 tickets/week; single Sev-1 fixed in 4 hours and checklist-proofed.

## 13 · Results (Baseline → +8 Weeks)
PR→PO 6.5→**1.2 days** · accuracy 88→**99.2%** · duplicates 14→**0** · invoice mismatch 9→**1.4%** · stock-outs 47→**9** · close 8→**0.5 days**. ≈ ₹50.8L annual benefit, payback < 22 months.

## 14 · Lessons Learned
Boundary-test every threshold · smoke-test PRD outputs · champions halve hypercare · MRP needs cleansed history · train the expectation gaps UAT reveals.

## 15 · Roadmap & Close
Phase 2: WM/EWM, Business Network, serials, ERS. Phase 3: SD, consignment, SAC forecasting. One system of record, measured results, auditable end to end.
