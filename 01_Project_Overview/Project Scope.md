# Project Scope Document

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Document Version:** 1.2 (Final, signed off 12-Dec-2025)
**Author:** Project Management Office
**Status:** Approved

---

## 1. Purpose of This Document

The Project Scope Document defines exactly **what the project will and will not deliver**. It is the contractual boundary agreed between TechMart Pvt Ltd (the business) and the implementation team before the Realize phase begins. Every change request raised later in the project is evaluated against this document.

**Why it matters in a real implementation:** scope creep is the most common cause of SAP project overruns. A signed scope document protects both parties — the client knows what they are paying for, and the delivery team has a defensible baseline for change control.

---

## 2. Project Background

TechMart Pvt Ltd is a computer hardware distribution company headquartered in Bhubaneswar, Odisha, with warehouses in Bhubaneswar, Bengaluru, Hyderabad, Pune, and Kolkata. The company purchases IT hardware (laptops, desktops, monitors, networking devices, printers, storage, memory, and accessories) from 15+ OEM and distributor vendors and supplies wholesalers, retailers, educational institutions, and corporate clients across India.

Procurement and inventory are currently managed through Excel spreadsheets, email approvals, and a legacy desktop billing application. Management has approved the implementation of **SAP S/4HANA with the Materials Management (MM) module** to centralize and automate the procure-to-pay cycle and inventory management.

---

## 3. In Scope

### 3.1 Organizational Scope

| Element | Detail |
|---|---|
| Company Code | `TM01` — TechMart Pvt Ltd (INR, Fiscal Year Variant V3 April–March) |
| Plants | `TM10` Bhubaneswar, `TM20` Bengaluru, `TM30` Hyderabad, `TM40` Pune, `TM50` Kolkata |
| Storage Locations | 5 per plant: `MW01` Main Warehouse, `FG01` Finished Goods, `RT01` Returns, `SP01` Spare Parts, `DS01` Dispatch Area |
| Purchasing Organizations | `TMCP` Central Procurement, `TMEP` East Zone, `TMSP` South Zone |
| Purchasing Groups | `T01` Hardware Team, `T02` Networking Team, `T03` Office Equipment Team |

### 3.2 Functional Scope (SAP MM)

| # | Process Area | Scope Detail |
|---|---|---|
| 1 | **Material Master** | Material types HAWA (trading goods) and ERSA (spare parts); views: Basic Data, Purchasing, MRP 1–2, Plant/Storage, Accounting 1; ~40 materials at go-live |
| 2 | **Vendor Master (Business Partner)** | BP roles FLVN00 (FI Vendor) and FLVN01 (Purchasing Vendor); 16 vendors at go-live |
| 3 | **Purchasing Info Records & Source Lists** | Standard info records for all material–vendor combinations; source lists with fixed vendors for A-class items |
| 4 | **Purchase Requisitions** | Manual (ME51N) and MRP-generated; document type NB |
| 5 | **Release Strategy** | PR release: 2-level above ₹1,00,000; PO release: 2-level above ₹5,00,000; classification-based (CL20N/CL24N) |
| 6 | **Purchase Orders** | Standard POs (NB), stock transport orders (UB) between plants; PO output via email (PDF) |
| 7 | **Goods Receipt** | MIGO against PO (mvt 101), return to vendor (122), GR reversal (102) |
| 8 | **Inventory Management** | Goods issue (201/601), plant-to-plant transfer (301), SLoc transfer (311), initial stock load (561) |
| 9 | **Physical Inventory** | Annual + cycle counting (MI01/MI04/MI07) |
| 10 | **Logistics Invoice Verification** | 3-way match via MIRO, tolerance keys, blocked invoice release (MRBR) |
| 11 | **MRP** | Reorder-point planning (MRP type VB), lot size HB (replenish to max), MRP Live run per plant |
| 12 | **Reporting** | MB52, MB51, MB5B, MMBE, ME2N/ME2L/ME2M, vendor evaluation (ME6H), plus Fiori dashboard |

### 3.3 Integration Scope

| Integration | Detail |
|---|---|
| MM → FI | Automatic account determination (OBYC): stock account BSX, GR/IR clearing WRX, offsets GBB, price differences PRD |
| MM → FI-AP | Invoice posting to vendor open items, payment run F110 (executed by FI team; configuration in FI scope) |
| Output Management | PO forms via BRF+ output, emailed to vendor as PDF |

### 3.4 Data Migration Scope

| Object | Method | Volume |
|---|---|---|
| Material Master | Migration Cockpit (LTMC template) | 40+ records |
| Vendor / Business Partner | Migration Cockpit | 16 records |
| Purchasing Info Records | Migration Cockpit | ~60 records |
| Opening Stock | MIGO 561 per plant/SLoc | ~180 stock lines |
| Open POs | Manual re-creation in ME21N during cutover | ~25 documents |

### 3.5 Training & Documentation Scope

- End-user training for 45 users across 5 plants (2 rounds, train-the-trainer model)
- User Manual, Quick Reference Cards, Configuration Document, BRD, FSD
- UAT support and hypercare (8 weeks post-go-live)

---

## 4. Out of Scope

Explicitly excluded from this phase (candidates for Phase 2/3):

| # | Item | Reason |
|---|---|---|
| 1 | SAP SD (Sales & Distribution) | Sales continues on the legacy billing tool until Phase 3 |
| 2 | SAP WM / EWM (bin-level warehouse management) | Storage-location-level stock is sufficient for current volumes |
| 3 | Quality Management (QM) inspection lots | Vendor returns handled via mvt 122 without QM |
| 4 | Ariba / SAP Business Network | Vendor collaboration by email in Phase 1 |
| 5 | Consignment, subcontracting, pipeline procurement | No current business requirement |
| 6 | Service procurement (service entry sheets) | Services purchased are immaterial in value |
| 7 | Batch management / serial numbers | Serial capture deferred to Phase 2 (needed for warranty tracking) |
| 8 | HR/payroll, production planning (PP) | Not applicable to a distribution business |
| 9 | Custom ABAP developments beyond forms and 2 reports | Standard-first policy; WRICEF list capped at 8 objects |

---

## 5. Deliverables

| # | Deliverable | Owner | Phase |
|---|---|---|---|
| 1 | Business Requirements Document (BRD) | Business Analyst | Explore |
| 2 | Functional Specification Document (FSD) | MM Consultant | Explore |
| 3 | Configured DEV/QAS/PRD systems | MM Consultant + Basis | Realize |
| 4 | Configuration Document | MM Consultant | Realize |
| 5 | Unit / Integration / UAT test results | QA + Business | Realize |
| 6 | Migrated master data + opening stock | Data Migration Lead | Deploy |
| 7 | User Manual + training completion | Technical Writer + Trainers | Deploy |
| 8 | Cutover plan + go-live | PMO | Deploy |
| 9 | Hypercare report + transition to support | PMO | Run |

---

## 6. Assumptions

1. SAP S/4HANA 2023 licenses and HANA infrastructure are procured by TechMart before the Realize phase.
2. Business SMEs (one per plant) are available at least 50% during Explore and UAT.
3. Legacy data will be cleansed by TechMart staff using templates provided by the project team.
4. FI module base configuration (chart of accounts YTIN, company code TM01) is completed in a parallel FI workstream and available by Realize week 2.
5. Network connectivity between all five warehouses and the data center meets SAP GUI/Fiori latency requirements.

---

## 7. Constraints

1. Go-live must align with the fiscal year start — **01-Apr-2026** — to avoid mid-year valuation complexities.
2. Budget cap: as per SOW; custom development limited to 8 WRICEF objects.
3. Warehouse operations cannot stop: cutover stock counting must complete within the 29–31 March window.
4. Peak season (Diwali, Oct–Nov) blocks any major system change; project start was therefore scheduled for 17-Nov-2025.

---

## 8. Scope Change Control

Any scope change follows this process:

```mermaid
flowchart LR
    A[Change Request raised] --> B[BA assesses business impact]
    B --> C[MM Consultant assesses effort/config impact]
    C --> D{CCB Review<br/>weekly}
    D -- Approved --> E[Scope baseline updated<br/>plan re-estimated]
    D -- Rejected --> F[Logged and closed]
    D -- Deferred --> G[Phase 2 backlog]
```

During the project, 11 change requests were raised; 4 approved (e.g., adding stock transport orders between plants), 5 deferred to Phase 2 (e.g., serial number management), 2 rejected.

---

## 9. Recruiter / Interviewer Notes

- **Why plants map to warehouses (not offices):** in SAP MM, a plant is where stock is valuated and MRP runs. TechMart's five warehouses each need independent stock visibility and reorder planning, so each is a plant.
- **Why 3 purchasing organizations:** central negotiation power for national OEM contracts (TMCP) plus zonal responsiveness for local/regional purchases (TMEP/TMSP). This is a classic hybrid procurement model — a frequent interview topic.
- **Why go-live on April 1:** aligning with the Indian fiscal year (V3) means opening balances load cleanly and the first MM period matches FI period 1 — avoiding mid-year MMPV/period-shift complications.

**Common interview question from this document:** *"How do you control scope creep in an SAP implementation?"* → Signed scope baseline, a weekly Change Control Board, impact assessment on every CR, and a standard-first / minimal-WRICEF policy.
