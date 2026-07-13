# Functional Specification Document (FSD)

| | |
|---|---|
| **Project** | Inventory Management System using SAP MM |
| **Client** | TechMart Pvt Ltd |
| **Document ID** | TM-SAP-FSD-001 |
| **Version** | 1.3 (Final) |
| **Prepared by** | SAP MM Functional Consultant (Lead) |
| **Reviewed by** | Solution Architect · Business Analyst · ABAP Lead |
| **Approved by** | Head of Procurement (BPO) |
| **Approval date** | 16-Jan-2026 |

---

## 1. Purpose & Position in the Document Chain

The FSD translates the approved [BRD](BRD.md) into the **SAP functional design**: org structure values, master-data design, process designs with transaction flows, configuration decisions, and specifications for all custom objects (WRICEF). Detailed IMG-level settings live in the [Configuration Document](Configuration%20Document.md); this document explains *what and why*, the configuration document records *exactly how*.

```mermaid
flowchart LR
    BRD["BRD<br/>business language"] --> FSD["FSD<br/>SAP functional design"] --> CFG["Configuration Document<br/>IMG record"] --> TST["Test cases<br/>evidence"]
```

## 2. Solution Overview

Single S/4HANA 2023 instance; MM-PUR/MM-IM/MM-IV with FI integration; Fiori launchpad UX; MRP Live for reorder-point planning; classic classification-based release strategies; BRF+ output for PO emailing. Landscape S4D→S4Q→S4P ([SAP Landscape](../03_System_Architecture/SAP%20Landscape.md)).

## 3. Organizational Structure Design (Values)

Full design & rationale: [04_Organization_Structure/](../04_Organization_Structure/Organization%20Diagram.md). Values: company code **TM01** (INR, V3); plants **TM10/TM20/TM30/TM40/TM50**; SLocs **MW01/FG01/RT01/SP01/DS01** ×5; POrgs **TMCP** (all plants) / **TMEP** (TM10, TM50) / **TMSP** (TM20, TM30); PGroups **T01/T02/T03** (category-based).

## 4. Master Data Design

| Object | Design Decisions (summary) | Detail |
|---|---|---|
| Material | HAWA/ERSA; internal 100001+; MAP (V); val. classes 3100/3040; 12 material groups; VB/HB planning for A/B items | [Material Master](../05_Master_Data/Material%20Master.md) |
| Vendor (BP) | Grouping TMVN internal 200001+; roles 000000+FLVN00+FLVN01; GR-based IV mandatory default; recon 2110000 | [Vendor Master](../05_Master_Data/Vendor%20Master.md) |
| Info records | Mandatory for repeat buys; net INR; validity-dated; InfoUpdate off | [Purchasing Info Record](../05_Master_Data/Purchasing%20Info%20Record.md) |
| Source lists | Fixed sources for brand-restricted; MRP indicator for auto-sourcing; annual validity heartbeat | [Source List](../05_Master_Data/Source%20List.md) |

## 5. Process Designs (Functional Flows)

Each To-Be process with roles, transactions, and exception paths is specified in [02_Business_Process/Future Process.md](../02_Business_Process/Future%20Process.md) and executed step-by-step in [07_Business_Process_Execution/](../07_Business_Process_Execution/End-to-End%20Scenario.md). Design highlights:

| Process | Key Functional Decisions |
|---|---|
| Replenishment | MRP type VB + lot size HB; nightly MRP Live; buyer reviews MD04; ME59N auto-PO for stable SKUs |
| Approval | PR item-wise release; strategies none/S1/S2 at <1L / 1–5L / ≥5L; PO header release Q1 ≥5L; re-determination on change |
| Ordering | NB with PIR price adoption; UB STO for inter-plant; PO email PDF on release |
| Receiving | MIGO 101 dock-side; 5% over-delivery tolerance; 122 returns with reason codes; 501 locked |
| Invoice | GR-based IV; tolerances PP ±2.5%/₹500, DQ zero-positive, BD ₹50; MRBR daily |
| Counting | Cycle counting A/B/C + statutory annual |

## 6. WRICEF Inventory (All Custom Objects)

| ID | Type | Object | Specification Summary | Status |
|---|---|---|---|---|
| F-01 | Form | `ZMM_PO_FORM_TM` PO PDF (Adobe) | TechMart branding; plant GSTIN block; INR amount-in-words; T&C annex; carton line (D-009) | Live |
| F-02 | Form | GR/count-sheet print adjustments | WE03 slip + MI count sheet layouts | Live |
| E-01 | Enhancement | Release notification | Email + Fiori deep link on strategy assignment; 24h reminder digest | Live |
| E-02 | Enhancement | STO UoM validation exit | Blocks unit-switch over-issue (D-008) | Live |
| R-01 | Report/App | Procurement dashboard (UI5 + CDS) | Widget spec: [Dashboard Mockups](../08_Reports/Dashboard%20Mockups.md) | Live |
| R-02 | Report | `ZMM_ROP_REVIEW` reorder-point recalibration proposals | Quarterly; formula per [Inventory Configuration](../06_Configuration/Inventory%20Configuration.md) §6.3; outputs MM17-ready file | Live |
| C-01 | Conversion | LTMC migration objects (materials, BPs, PIRs) | Load + validation + reconciliation reports | Retired post-cutover |
| C-02 | Conversion | Opening stock 561 load assist | Count-sheet → MIGO batch input with checksum | Retired post-cutover |

**WRICEF discipline:** cap of 8 honored; every object has a business-owner-signed justification and a standard-SAP-rejection note (why standard couldn't do it).

## 7. Authorization Concept (Functional View)

Role matrix and SoD conflicts: [Architecture.md §5](../03_System_Architecture/Architecture.md). Functionally binding rules: buyers ≠ goods movements; warehouse ≠ purchasing documents; invoice entry ≠ block release; master data ≠ transactions; release codes via manager roles with HR substitution.

## 8. Data Migration Design

| Object | Source | Method | Volume | Validation |
|---|---|---|---|---|
| Materials | Cleansed catalogue workbook | LTMC Product | 42 | Field-completeness script; duplicate MPN check |
| Vendors | Onboarding files | LTMC Supplier | 16 | GSTIN/PAN format & uniqueness |
| Info records | Signed price lists | LTMC | 45 | Price vs. quotation sample audit |
| Source lists | Policy matrix | ME05 + curation | 20 entries | Fixed-flag review |
| Opening stock | Physical count 29–31 Mar | MIGO 561 (C-02) | ~180 lines | MB52 vs. count sheets vs. FI (±0.1% achieved) |
| Open POs | PO register | Manual re-key (25 docs) | 25 | Line-by-line 4-eyes check |

## 9. Requirement Traceability Matrix (RTM)

| BRD Req | FSD Section | Config Reference | Test Case(s) | UAT Script | Status |
|---|---|---|---|---|---|
| BR-MD-01/02 | §4 Material | Config Doc §2–3 | TC-MM-001…005 | UAT-01 | ✅ |
| BR-MD-03 | §4 Vendor | Config Doc §2 (BP) | TC-BP-001…003 | UAT-11 | ✅ |
| BR-MD-04 | §4 PIR | Config Doc §4 | TC-PIR-001/002 | UAT-01 | ✅ |
| BR-MD-05 | §4 Source list | Config Doc §4 | TC-SL-001…004 | UAT-01 | ✅ |
| BR-PR-01 | §5 Ordering | Config Doc §4 | TC-PR-001…003 | UAT-01/02 | ✅ |
| BR-PR-02 | §5 Approval | Config Doc §6 (release) | TC-REL-001…005 | UAT-03 | ✅ |
| BR-PR-03 | §6 F-01 output | Config Doc §4.4 | TC-PO-003/004 | UAT-02 | ✅ |
| BR-PR-04 | §5 Ordering | — (process+MD04) | TC-PO-007 | UAT-02 | ✅ |
| BR-PR-05 | §4 PIR history | — | TC-PIR-001 | UAT-01 | ✅ |
| BR-PR-06 | §5 STO | Config Doc §4.2 (UB) | TC-STO-001/002 | UAT-07 | ✅ |
| BR-PR-07 | §6 R-01 + ME6H | Config Doc §7 | TC-RPT-001 | UAT-09 | ✅ |
| BR-IN-01 | §5 Receiving/reports | Config Doc §5 | TC-GR-001, TC-RPT-001 | UAT-04/09 | ✅ |
| BR-IN-02 | §5 tolerances | Config Doc §5 | TC-GR-003 | UAT-05 | ✅ |
| BR-IN-03 | §5 returns | Config Doc §5 (122) | TC-GR-004 | UAT-06 | ✅ |
| BR-IN-04 | §5 replenishment | Config Doc §8 (MRP) | TC-MRP-001…003 | UAT-02 | ✅ |
| BR-IN-05 | §5 counting | Config Doc §5.4 | TC-PI-001 | UAT-10 | ✅ |
| BR-IN-06 | §6 R-01/reports | — | TC-RPT-001 | UAT-09 | ✅ |
| BR-IV-01/02 | §5 invoice | Config Doc §5.5 | TC-IV-001…008 | UAT-08 | ✅ |
| BR-IV-03 | §5 invoice (GST) | Config Doc §5.5 (J5) | TC-IV-001, D-010 | UAT-08 | ✅ |
| BR-IV-04 | §4 vendor terms | — (master data) | TC-IV-001 | UAT-08 | ✅ |
| BR-RP-01…04 | §5 reports | Config Doc §7 layouts | TC-RPT-001 | UAT-09 | ✅ |
| BR-RP-05/06 | §6 R-01 | Dashboard spec | dashboard review | UAT-09 | ✅ |
| BR-MD-06, BR-IN-07 | — deferred Phase 2 (CCB 09-Jan-2026) | — | — | — | ⏸ Deferred |

## 10. Open Points & Decisions Log (Closed at v1.3)

| # | Point | Decision | Date |
|---|---|---|---|
| OP-01 | One-step (301) vs two-step STO | Two-step UB standard; 301 restricted to same-city urgencies with approval | 08-Jan-2026 |
| OP-02 | ERS for OEM vendors | Deferred Phase 2 (vendor readiness) | 09-Jan-2026 |
| OP-03 | Release via flexible workflow vs classic | Classic classification (AD-04) | 09-Jan-2026 |
| OP-04 | Sales-side goods issue interim | 201-based challan-referenced issue until SD Phase 3 | 12-Jan-2026 |

## 11. Document Control

| Version | Date | Change |
|---|---|---|
| 1.0 | 05-Jan-2026 | First complete draft post fit-gap |
| 1.1 | 09-Jan-2026 | CCB decisions OP-01…03 |
| 1.2 | 12-Jan-2026 | OP-04; WRICEF list frozen |
| 1.3 | 16-Jan-2026 | **Approved baseline** for Realize |
