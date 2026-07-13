# Business Requirements Document (BRD)

| | |
|---|---|
| **Project** | Inventory Management System using SAP MM |
| **Client** | TechMart Pvt Ltd |
| **Document ID** | TM-SAP-BRD-001 |
| **Version** | 1.1 (Final) |
| **Prepared by** | Enterprise Business Analyst |
| **Reviewed by** | SAP MM Functional Consultant · Solution Architect |
| **Approved by** | Head of Procurement (BPO) · CFO · CEO (Sponsor) |
| **Approval date** | 19-Dec-2025 |

---

## 1. Executive Summary

TechMart Pvt Ltd, a computer-hardware distribution company operating five warehouses across India, runs procurement and inventory on spreadsheets, email, and a legacy billing tool. Quantified consequences include a 6.5-day purchase cycle, 12% inventory record deviation, ₹18 lakh/year duplicate purchasing, and 9% of vendor invoices paid with errors. This BRD defines the business requirements for implementing **SAP S/4HANA Materials Management** to establish a single, real-time, controlled procure-to-pay and inventory platform. The requirements herein were gathered through site walkthroughs, workshops, and volumetric analysis between 17-Nov-2025 and 12-Dec-2025, and are traced through design, configuration, and testing via the RTM (§8).

## 2. Business Background & Problem Statement

*(Consolidates the analysis maintained in [01_Project_Overview](../01_Project_Overview/Business%20Requirements.md) and [02_Business_Process/Current Process.md](../02_Business_Process/Current%20Process.md).)*

TechMart purchases IT hardware from 16 vendors and distributes to wholesalers, retailers, educational institutions, and corporates. Five warehouses (Bhubaneswar HQ, Bengaluru, Hyderabad, Pune, Kolkata) operate independent records. The measured problem baseline:

| # | Problem | Baseline Measurement | Annual Impact |
|---|---|---|---|
| P1 | Manual, slow procurement | PR-to-PO 6.5 days | Lost sales, expediting |
| P2 | Duplicate purchase orders | 14/quarter | ₹18,00,000 |
| P3 | Inventory record mismatch | 12% deviation | ₹14,44,000 emergency premiums |
| P4 | Invoice errors paid | 9% of invoices | ₹5–6,00,000 leakage |
| P5 | Stock-outs on fast movers | 47/quarter | Revenue + customer risk |
| P6 | Month-end reconciliation | 8 days × 4 staff | ₹8,10,000 effort |
| P7 | Untracked vendor returns | — | ₹3,20,000 unclaimed credits |
| P8 | Dead stock invisible | ₹28,00,000 locked | Carrying cost |

## 3. Project Objectives

Measured objectives with owners and targets are maintained in [Objectives.md](../01_Project_Overview/Objectives.md); headline targets: PR-to-PO ≤ 1.5 days · inventory accuracy ≥ 99% · zero duplicate POs · invoice leakage < 1.5% · stock-outs ≤ 10/quarter · live reporting.

## 4. Scope

**In scope:** enterprise structure (1 company code, 5 plants, 25 SLocs, 3 POrgs, 3 PGroups); material & vendor master; info records & source lists; PR/PO with 2-level value-based release; goods receipt/issue/transfer/returns; STO between plants; physical inventory (cycle counting); logistics invoice verification with tolerances; MRP reorder-point planning; operational & management reporting; data migration; training.

**Out of scope (Phase 2/3):** SD, WM/EWM, QM, Ariba/Business Network, consignment/subcontracting, service procurement, batch/serial management. Full statement with rationale: [Project Scope.md](../01_Project_Overview/Project%20Scope.md).

## 5. Stakeholders

Register with roles, influence, and engagement model: [Stakeholders.md](../01_Project_Overview/Stakeholders.md). Business sign-off authorities: Head of Procurement (P2P), Finance Controller (invoice-to-pay), warehouse managers (inventory operations).

## 6. Business Requirements Catalogue

Requirement IDs, priorities (MoSCoW), and full statements are maintained in the working catalogue: [Business Requirements.md](../01_Project_Overview/Business%20Requirements.md). The catalogue comprises:

| Area | IDs | Must | Should | Could |
|---|---|---|---|---|
| Master data | BR-MD-01…06 | 4 | 1 | 1 |
| Procurement | BR-PR-01…07 | 5 | 2 | 0 |
| Inventory | BR-IN-01…07 | 5 | 1 | 1 |
| Invoice & payment | BR-IV-01…04 | 4 | 0 | 0 |
| Reporting | BR-RP-01…06 | 4 | 2 | 0 |
| **Total 30** | | **22** | 6 | 2 |

### Representative Requirement Statements (verbatim from workshops)

- **BR-PR-02 (M):** "Purchase requests of ₹1,00,000 or more must be approved by the responsible manager before ordering; ₹5,00,000 or more must additionally be approved by the Head of Procurement. No purchase may be placed without the required approvals."
- **BR-IN-04 (M):** "When warehouse stock of an item falls below its agreed reorder level, the system must automatically propose a replenishment purchase sized to restore the agreed maximum stock."
- **BR-IV-01 (M):** "No vendor invoice may be paid unless it matches the purchase order price and the received quantity within agreed tolerances (3-way match)."

## 7. Business Rules

| ID | Rule |
|---|---|
| RUL-01 | Every receipt of goods must reference a purchase order; unreferenced receipts are prohibited |
| RUL-02 | Approval thresholds: ≥ ₹1,00,000 manager; ≥ ₹5,00,000 + Head of Procurement (documents in INR net) |
| RUL-03 | Invoice tolerances: price ±2.5% or ₹500; quantity: no billing above received; small differences ≤ ₹50 auto-post |
| RUL-04 | Brand-restricted items (Dell/HP/Lenovo/Cisco/Samsung lines) purchasable only from the authorized vendor |
| RUL-05 | Payment terms: Z015/Z030/Z045 as contracted per vendor; no ad-hoc terms on documents |
| RUL-06 | Physical counting: A items monthly, B quarterly, C half-yearly; annual statutory count 31-Mar |
| RUL-07 | Returns to vendor must carry a reason code and reference the original receipt |
| RUL-08 | Duplicate SKU/vendor creation prevented via single gatekeeper (Master Data Analyst) and mandatory identifier checks |

## 8. Requirement Traceability Matrix (RTM) — Summary

Full RTM (requirement → FSD section → config object → test case → UAT script) is maintained in the [FSD](FSD.md) §9. Coverage at UAT exit: **22/22 Must = 100% delivered & tested; 6/6 Should delivered; 2 Could deferred to Phase 2 by CCB decision** (serial numbers, WM bins).

## 9. Non-Functional Requirements

NFR-01…06 (availability 06:00–22:00×7 ≥99%, GR posting <3s, SoD, audit trail, INR/EN, RPO ≤4h) — statements and verification results in [Business Requirements.md](../01_Project_Overview/Business%20Requirements.md) §4 and [Architecture.md](../03_System_Architecture/Architecture.md) §7.

## 10. Assumptions, Constraints, Dependencies

Assumptions A1–A5 (licensing, SME availability, data cleansing by client, FI workstream readiness, network) and constraints C1–C4 (fiscal-year go-live 01-Apr-2026, WRICEF cap 8, no warehouse shutdown, Diwali freeze) per [Project Scope.md](../01_Project_Overview/Project%20Scope.md) §6–7. Dependency: FI chart of accounts YTIN and company code base config delivered by FI workstream before Realize week 2 (met).

## 11. Acceptance Criteria & Sign-Off

The solution is accepted when: (a) all Must requirements pass UAT on migrated data; (b) cutover reconciliation of opening stock within ±0.5% by value (achieved ±0.1%); (c) KPI measurement plan in place. UAT sign-off record: [UAT.md](../09_Testing/UAT.md) §4 — **GO recommended 20-Mar-2026, Steering Committee GO 23-Mar-2026.**

## 12. Document Control

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9 | 05-Dec-2025 | BA | Draft for playback workshop |
| 1.0 | 12-Dec-2025 | BA | Workshop corrections; volumetrics finalized |
| 1.1 | 19-Dec-2025 | BA | CCB: STO requirement added (BR-PR-06 scope note); **approved baseline** |
