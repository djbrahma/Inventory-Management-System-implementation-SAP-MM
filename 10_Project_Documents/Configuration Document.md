# Configuration Document (Consolidated IMG Record)

| | |
|---|---|
| **Project** | Inventory Management System using SAP MM · TechMart Pvt Ltd |
| **Document ID** | TM-SAP-CFG-001 · Version 2.0 (as-built, post-hypercare) |
| **Prepared by** | SAP MM Functional Consultant (Lead) |
| **Purpose** | Single as-built record of every configuration decision, with IMG paths, values, and transports — the handover document for the support organization |

> This consolidated document indexes and summarizes the detailed configuration chapters maintained in [06_Configuration/](../06_Configuration/). Where a chapter exists, this document gives the summary + transport references and links; settings not covered by a chapter (housekeeping, jobs, outputs) are recorded fully here.

---

## 1. Configuration Inventory & Transport Map

| # | Area | Key Objects | Detail Chapter | Main Transports |
|---|---|---|---|---|
| 1 | Enterprise structure | TM01; TM10–TM50; 25 SLocs; TMCP/TMEP/TMSP; T01–T03; OX14 plant valuation; OMWD grouping | [Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md) | S4DK900012–021 |
| 2 | Material master & valuation | HAWA/ERSA attributes; MMNR 100001+; OMS9 field selection; OMSF groups; **OBYC** account set | [Material Management Configuration.md](../06_Configuration/Material%20Management%20Configuration.md) | S4DK900055–070 |
| 3 | Business partner | Grouping TMVN 200001+; role config; CVI checks | §2 below | S4DK900072–075 |
| 4 | Purchasing | NB/UB doc types & ranges (45/46xx); PE/SE tolerances; value keys; texts; **BRF+ output + form F-01**; ME59N job | [Purchasing Configuration.md](../06_Configuration/Purchasing%20Configuration.md) | S4DK900080–110, 900148 |
| 5 | Inventory & LIV | Movement scope & locks (501/561); OMJ1 negatives off; OMBR slips; PI cycle counting; **PP/DQ/BD tolerances**; MRBR ops | [Inventory Configuration.md](../06_Configuration/Inventory%20Configuration.md) | S4DK900115–135 |
| 6 | Release strategy | Characteristics/class 032; groups P1/P2; codes 01/02; strategies S1/S2/Q1; indicator changeability | [Release Strategy.md](../06_Configuration/Release%20Strategy.md) | S4DK900140–152 |
| 7 | Reporting & layouts | MB52 `/TMOPS` `/TMFIN`; ME2N variants; ME6H weighting | §3 below | S4DK900155–158 |
| 8 | MRP | OMDU activation; controllers; MRP Live job | [Inventory Configuration.md §6](../06_Configuration/Inventory%20Configuration.md) | S4DK900120–124 |

Total project transports: **214** (config + workbench), reconciled at cutover with zero missing/failed imports.

---

## 2. Business Partner Configuration (Not Covered Elsewhere)

| Setting | IMG Path (Cross-Application Components → SAP Business Partner) | Value |
|---|---|---|
| BP grouping & number range | Business Partner → Basic Settings → Number Ranges and Groupings | `TMVN` → internal 200001–299999; `TMOT` one-time |
| Vendor account group mapping (CVI) | CVI → Business Partner Settings → Settings for Vendor Integration | TMVN → account group `TMVN` (copied KRED); TMOT → CPD |
| Field attributes | BP role FLVN01 field grouping | GSTIN/PAN visible-required for IN |
| Bank data 4-eyes | BP change sensitive fields | Bank details flagged sensitive → dual control (FI config) |

## 3. Report Variants, Layouts & Vendor Evaluation

| Object | Content |
|---|---|
| MB52 layout `/TMOPS` | Plant→SLoc→material, stock types, value column |
| MB52 layout `/TMFIN` | Valuation-class subtotals (D-006), GL reconciliation view |
| ME2N variants `TM_OPEN_GR`, `TM_OVERDUE` | WE101; date-based expediting |
| MB51 variant `TM_GR_MONTH` | 101/102/122 by plant |
| ME6H weighting (POrg TMCP) | Price 20 · Quality 30 · Delivery 40 · Service 10 (mirrors composite scorecard) |

## 4. Batch Jobs (SM36) — Operational Schedule

| Job | Program/Step | Schedule | On Failure |
|---|---|---|---|
| `ZMRP_LIVE_ALL` | MRP Live all plants | Daily 01:00 | Basis alert + buyer email |
| `ZME59N_TMCP` | Auto PR→PO conversion | Daily 07:30 | Log to buyers |
| `ZREL_REMINDER` | Release reminder digest (E-01) | Daily 08:00 | — |
| `ZMMPV_CLOSE` | MMPV period shift | Monthly day-1 00:15 | FI + MM leads paged |
| `ZOUT_RETRY` | Failed output retry + alert | Hourly | IT ops (post D-015) |
| `ZROP_REVIEW` | R-02 reorder-point proposals | Quarterly | MDA worklist |

## 5. Interfaces & Output (As-Built)

| Channel | Detail |
|---|---|
| PO email | BRF+ → Adobe form `ZMM_PO_FORM_TM` → SMTP relay; sender `purchasing@techmart.example`; archive via GOS; **smoke test in cutover checklist** |
| GR slip / count sheets | Local plant printers via spool; retry config after D-017 |
| Payment file | F110 DME → bank portal (FI-owned) |

## 6. Housekeeping & Period Control SOP

1. **Monthly:** MMPV auto job; OB52 FI periods by Finance; MB5S GR/IR review → MR11 clearing decisions; MB52↔GL reconciliation sign-off.
2. **Quarterly:** MIBC ABC re-classification; ZROP_REVIEW → MM17 updates; SoD authorization scan; source-list validity review.
3. **Yearly:** statutory full count (MI01 program 31-Mar); source list re-issue; vendor evaluation annual reset.

## 7. Support Handover Notes

- **Change policy:** all changes via S4D.100 + transport; emergency path documented in [SAP Landscape.md](../03_System_Architecture/SAP%20Landscape.md) §4.2.
- **Known behaviors (not defects):** expired-PIR last-PO-price adoption (D-014 training note); MB52 SLoc "values" are MAP allocations.
- **Top recurring user issues in hypercare** and their standard answers are folded into the [User Manual](User%20Manual.md) troubleshooting chapter.
- **Config ownership map:** enterprise structure & OBYC — MM lead only; tolerances — MM + FI jointly; layouts/variants — key users may adjust with MDA review.

## 8. Document Control

| Version | Date | Change |
|---|---|---|
| 1.0 | 27-Feb-2026 | Realize-complete baseline |
| 1.5 | 27-Mar-2026 | UAT-driven changes folded in (D-009…D-013) |
| 2.0 | 05-Jun-2026 | **As-built** incl. hypercare fixes (D-015…D-018); handed to support |
