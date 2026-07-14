# Inventory Management System using SAP MM

**An end-to-end SAP S/4HANA Materials Management implementation case study for TechMart Digital Systems Pvt Ltd — a pan-India computer hardware distribution company.**

![SAP](https://img.shields.io/badge/SAP-S%2F4HANA%202023-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![Module](https://img.shields.io/badge/Module-MM%20(Materials%20Management)-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Go--Live%20Complete-brightgreen?style=flat-square)
![Docs](https://img.shields.io/badge/Documentation-Complete-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

> **About this repository:** This is a complete, self-contained implementation case study built to demonstrate real-world SAP MM consulting skills. It simulates a full project lifecycle — requirements, design, configuration, master data, process execution, testing, training, and go-live — for a realistic (fictional) client, **TechMart Pvt Ltd**. Every document is written to the standard of an enterprise implementation deliverable, and all business data (org structure, materials, vendors, purchase documents) is internally consistent across the entire repository.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Solution](#3-solution)
4. [Architecture](#4-architecture)
5. [SAP Modules & Components](#5-sap-modules--components)
6. [Tech Stack](#6-tech-stack)
7. [Key Features](#7-key-features)
8. [Repository Structure](#8-repository-structure)
9. [Procurement Flow (Procure-to-Pay)](#9-procurement-flow-procure-to-pay)
10. [SAP Transactions Used](#10-sap-transactions-used)
11. [Screenshots](#11-screenshots)
12. [Reports & Dashboard](#12-reports--dashboard)
13. [Learning Outcomes](#13-learning-outcomes)
14. [Future Scope](#14-future-scope)
15. [Resume Highlights](#15-resume-highlights)
16. [ATS Keywords](#16-ats-keywords)
17. [How to Navigate This Repository](#17-how-to-navigate-this-repository)
18. [License](#18-license)
19. [Author](#19-author)

---

## 1. Project Overview

| Attribute | Detail |
|---|---|
| **Project Name** | Inventory Management System using SAP MM |
| **Client** | TechMart Pvt Ltd (fictional case-study client) |
| **Industry** | Computer Hardware & IT Equipment Distribution |
| **SAP Product** | SAP S/4HANA 2023 (On-Premise), SAP Fiori Launchpad |
| **Primary Module** | MM — Materials Management |
| **Integrated Modules** | FI (Invoice Verification & Payments), WM-lite (Storage Locations), Fiori Analytics |
| **Methodology** | SAP Activate (Discover → Prepare → Explore → Realize → Deploy → Run) |
| **Duration** | 20 weeks (Kick-off: 17-Nov-2025, Go-Live: 01-Apr-2026, Hypercare until 31-May-2026) |
| **Scope** | 1 company code, 5 plants, 25 storage locations, 3 purchasing organizations, 40+ materials, 16 vendors |

TechMart Pvt Ltd distributes laptops, desktops, monitors, networking equipment, printers, storage devices, memory, and IT accessories to wholesalers, retailers, educational institutions, and corporate clients across India. This project replaced its spreadsheet-driven procurement and inventory operations with a fully configured SAP MM solution covering the complete **Procure-to-Pay (P2P)** cycle.

---

## 2. Business Problem

Before this implementation, TechMart ran procurement and inventory on Excel sheets, emails, and a legacy desktop billing tool. This caused measurable business pain:

| # | Problem | Business Impact |
|---|---|---|
| 1 | **Manual procurement** — PRs raised over email, POs typed in Word | Average PR-to-PO cycle time of 6.5 days |
| 2 | **Inventory mismatch** — physical stock vs. records deviation of ~12% | Lost sales, emergency purchases at premium prices |
| 3 | **Duplicate purchase orders** — no visibility of open POs | ₹18 lakh of duplicate ordering identified in FY 2024-25 |
| 4 | **Vendor delays** — no lead-time tracking or vendor scorecards | 31% of deliveries late; no data to renegotiate contracts |
| 5 | **Invoice errors** — manual 3-way matching on paper | 9% of invoices paid with price/quantity mismatches |
| 6 | **Stock shortages** — no reorder points | 47 stock-out events per quarter on fast-moving SKUs |
| 7 | **No centralized ERP** — 5 warehouses with independent records | Month-end stock reconciliation took 8 working days |

*(Full details: [01_Project_Overview/Business Requirements.md](01_Project_Overview/Business%20Requirements.md) and [02_Business_Process/Current Process.md](02_Business_Process/Current%20Process.md))*

---

## 3. Solution

A single SAP S/4HANA instance with the MM module configured for TechMart's five-plant distribution network:

- **Enterprise Structure** — company code `TM01`, plants `TM10`–`TM50`, 5 storage locations per plant, 3 purchasing organizations, 3 purchasing groups.
- **Master Data Governance** — 40+ materials (HAWA/ERSA), 16 vendor business partners, purchasing info records, and source lists as the single source of truth.
- **Automated Procurement** — MRP-driven reorder-point planning generates PRs automatically; two-level release strategy enforces approval control; POs transmitted to vendors by email output.
- **Real-Time Inventory** — goods receipts, transfers, and issues posted via `MIGO` update stock and FI in real time; physical inventory cycle counting replaces annual stock-takes.
- **3-Way Match Invoice Verification** — `MIRO` matches invoice ↔ PO ↔ GR automatically, blocking price/quantity deviations beyond tolerance.
- **Reporting & Analytics** — standard MM reports (`MB52`, `MB51`, `ME2N`, `MB5B`) plus a Fiori-style procurement dashboard with KPIs, vendor scorecards, and low-stock alerts.

**Measured outcomes (baseline → 8 weeks post-go-live):**

| KPI | Before | After | Improvement |
|---|---|---|---|
| PR-to-PO cycle time | 6.5 days | 1.2 days | **−81%** |
| Inventory record accuracy | 88% | 99.2% | **+11.2 pts** |
| Duplicate POs per quarter | 14 | 0 | **−100%** |
| Invoice mismatch rate | 9% | 1.4% | **−84%** |
| Stock-out events per quarter | 47 | 9 | **−81%** |
| Month-end stock reconciliation | 8 days | 0.5 day | **−94%** |

---

## 4. Architecture

```mermaid
flowchart TB
    subgraph Users["User Access Layer"]
        FIORI["SAP Fiori Launchpad<br/>(Browser / Mobile)"]
        GUI["SAP GUI 8.0<br/>(Power Users)"]
    end

    subgraph APP["SAP S/4HANA 2023 Application Layer"]
        MM["MM — Materials Management<br/>Purchasing · Inventory · Invoice Verification"]
        FI["FI — Financial Accounting<br/>GL · AP · Payments"]
        MRP["MRP Live<br/>Reorder-Point Planning"]
        OUT["Output Management<br/>PO Email / PDF Forms"]
    end

    subgraph DB["Database Layer"]
        HANA[("SAP HANA 2.0<br/>In-Memory Database")]
    end

    subgraph EXT["External Parties"]
        VEND["Vendors<br/>(Dell, HP, Lenovo, Cisco …)"]
        BANK["House Bank<br/>(Payment Files)"]
    end

    FIORI --> APP
    GUI --> APP
    MM <--> FI
    MRP --> MM
    MM --> OUT
    OUT -- "PO via Email (PDF)" --> VEND
    FI -- "Payment Run F110" --> BANK
    APP <--> HANA
```

The landscape follows a standard three-system transport track: **DEV (S4D) → QAS (S4Q) → PRD (S4P)**. Full details in [03_System_Architecture/](03_System_Architecture/).

---

## 5. SAP Modules & Components

| Module / Component | Usage in This Project |
|---|---|
| **MM-PUR** (Purchasing) | PRs, POs, RFQs, info records, source lists, release strategy |
| **MM-IM** (Inventory Management) | Goods receipts, goods issues, stock transfers, physical inventory |
| **MM-IV / LIV** (Logistics Invoice Verification) | 3-way match, tolerance keys, invoice blocking, GR/IR clearing |
| **MM-CBP / MRP** | Reorder-point planning (MRP type VB), automatic PR creation |
| **FI-AP** (Accounts Payable) | Vendor open items, payment run integration |
| **FI-GL** (General Ledger) | Automatic account determination (OBYC: BSX, WRX, GBB, PRD) |
| **BP** (Business Partner) | Vendor master with FI + Purchasing roles (S/4HANA mandatory BP model) |
| **Fiori** | Launchpad, analytical apps, procurement dashboard |

---

## 6. Tech Stack

| Layer | Technology |
|---|---|
| ERP Core | SAP S/4HANA 2023 FPS01 (On-Premise) |
| Database | SAP HANA 2.0 SPS07 |
| Front End | SAP Fiori Launchpad (SAPUI5 1.120), SAP GUI 8.0 for Windows |
| Forms & Output | Adobe Forms via BRF+ Output Management |
| Reporting | Embedded Analytics (CDS Views), classic MM list reports |
| Documentation | Markdown, Mermaid diagrams, CSV master data extracts |
| Project Method | SAP Activate, JIRA-style RAID tracking |

---

## 7. Key Features

- ✅ Complete **enterprise structure** design for a 5-plant, 3-zone distribution network
- ✅ **40+ materials** across 12 product categories with reorder points, safety stock, and valuation data
- ✅ **16 vendor business partners** with payment terms, lead times, and performance ratings
- ✅ **Two-level PR/PO release strategy** based on value thresholds (₹1,00,000 / ₹5,00,000)
- ✅ **Automatic PO creation** from approved PRs with source determination
- ✅ **MRP reorder-point planning** replacing manual stock monitoring
- ✅ **3-way match invoice verification** with tolerance-based blocking
- ✅ **Movement-type-driven inventory** postings (101, 102, 122, 201, 301, 311, 561, 601)
- ✅ **10 operational reports** + Fiori-style management dashboard
- ✅ **54 documented test cases**, UAT sign-off, and bug log
- ✅ Full document set: BRD, FSD, configuration document, user manual, training deck

---

## 8. Repository Structure

```
Inventory-Management-System-SAP-MM/
├── README.md                        ← You are here
├── LICENSE
├── .gitignore
├── 01_Project_Overview/             ← Scope, requirements, objectives, stakeholders, KPIs
├── 02_Business_Process/             ← As-Is / To-Be analysis, procurement lifecycle, BPMN
├── 03_System_Architecture/          ← Landscape, architecture & data-flow diagrams
├── 04_Organization_Structure/       ← Company code, plants, storage locations, POrg, PGroups
├── 05_Master_Data/                  ← Material master, vendor master, info records, source lists + CSV data
├── 06_Configuration/                ← IMG configuration: enterprise structure, purchasing, inventory, release strategy
├── 07_Business_Process_Execution/   ← Step-by-step execution of every P2P transaction
├── 08_Reports/                      ← Stock, purchase, vendor, inventory reports + dashboard design
├── 09_Testing/                      ← 54 test cases, test data, UAT results, bug log
├── 10_Project_Documents/            ← BRD, FSD, configuration document, user manual, installation guide
├── 11_Presentation/                 ← 15-slide project presentation with speaker notes
├── 12_Screenshots/                  ← Simulated SAP screen mockups (SVG) for key transactions
├── 13_Diagrams/                     ← ER, process flow, use case, sequence, class diagrams (Mermaid)
├── 14_Project_Management/           ← Timeline, risk register, resource plan, lessons learned
├── 15_Interview_Preparation/        ← 100+ SAP MM interview questions with answers
└── docs/                            ← Print-ready consolidated documents (architecture, presentation, user guide)
```

---

## 9. Procurement Flow (Procure-to-Pay)

```mermaid
flowchart LR
    A["1️⃣ Purchase Requisition<br/>ME51N<br/>Demand identified"] --> B["2️⃣ PR Approval<br/>ME54N/ME55<br/>Release strategy"]
    B --> C["3️⃣ Purchase Order<br/>ME21N<br/>PO to vendor"]
    C --> D["4️⃣ PO Output<br/>Email/PDF<br/>Vendor confirms"]
    D --> E["5️⃣ Goods Receipt<br/>MIGO (101)<br/>Stock + FI updated"]
    E --> F["6️⃣ Invoice Verification<br/>MIRO<br/>3-way match"]
    F --> G["7️⃣ Payment<br/>F110<br/>Vendor paid"]
```

**Worked example running through the entire repository** (same document numbers everywhere):

| Step | Document | Number | Content |
|---|---|---|---|
| PR | Purchase Requisition | `0010000458` | 25 × Dell Latitude 5440 laptops for Bengaluru plant |
| Approval | Release | Strategy `S2` (2-level) | Value ₹16,25,000 → Manager + Procurement Head |
| PO | Purchase Order | `4500000123` | Vendor 200001 Dell India, ₹65,000/unit, delivery 14 days |
| GR | Material Document | `5000000891` | Movement type 101 into TM20 / MW01 |
| IV | Invoice Document | `5105600234` | 3-way match passed, posted to FI |
| Payment | Payment Run | `F110` 15-Apr-2026 | Net 30 days per terms `Z030` |

Every stage is explained with accounting entries and table-level effects in [07_Business_Process_Execution/End-to-End Scenario.md](07_Business_Process_Execution/End-to-End%20Scenario.md).

---

## 10. SAP Transactions Used

| T-Code | Description | Documented In |
|---|---|---|
| `MM01` / `MM02` / `MM03` | Create / Change / Display Material | [07 › Create Material.md](07_Business_Process_Execution/Create%20Material.md) |
| `BP` | Business Partner (Vendor) | [07 › Create Vendor.md](07_Business_Process_Execution/Create%20Vendor.md) |
| `ME11` / `ME12` / `ME13` | Purchasing Info Record | [05 › Purchasing Info Record.md](05_Master_Data/Purchasing%20Info%20Record.md) |
| `ME01` | Source List | [05 › Source List.md](05_Master_Data/Source%20List.md) |
| `ME51N` / `ME52N` / `ME53N` | Create / Change / Display PR | [07 › Purchase Requisition.md](07_Business_Process_Execution/Purchase%20Requisition.md) |
| `ME54N` / `ME55` | Release PR (individual / collective) | [06 › Release Strategy.md](06_Configuration/Release%20Strategy.md) |
| `ME21N` / `ME22N` / `ME23N` | Create / Change / Display PO | [07 › Purchase Order.md](07_Business_Process_Execution/Purchase%20Order.md) |
| `ME29N` / `ME28` | Release PO | [06 › Release Strategy.md](06_Configuration/Release%20Strategy.md) |
| `ME2N` / `ME2L` / `ME2M` | PO lists (by number / vendor / material) | [08 › Purchase Report.md](08_Reports/Purchase%20Report.md) |
| `MIGO` | Goods Movement (GR, GI, transfer, cancel) | [07 › Goods Receipt.md](07_Business_Process_Execution/Goods%20Receipt.md) |
| `MIRO` / `MRBR` | Invoice Verification / Release Blocked Invoices | [07 › Invoice Verification.md](07_Business_Process_Execution/Invoice%20Verification.md) |
| `MB52` | Warehouse Stock (current stock overview) | [08 › Stock Report.md](08_Reports/Stock%20Report.md) |
| `MB51` | Material Document List (movement history) | [08 › Inventory Report.md](08_Reports/Inventory%20Report.md) |
| `MB5B` | Stock on Posting Date (period stock) | [08 › Stock Report.md](08_Reports/Stock%20Report.md) |
| `MMBE` | Stock Overview (single material) | [08 › Stock Report.md](08_Reports/Stock%20Report.md) |
| `MD01N` / `MD04` | MRP Run / Stock-Requirements List | [06 › Inventory Configuration.md](06_Configuration/Inventory%20Configuration.md) |

---

## 11. Screenshots

Simulated SAP screen mockups (SVG, render directly on GitHub) for the key transactions are in [12_Screenshots/](12_Screenshots/):

| Screen | File |
|---|---|
| Material Master creation | [MM01.svg](12_Screenshots/MM01.svg) |
| Vendor Business Partner | [BP.svg](12_Screenshots/BP.svg) |
| Purchase Requisition | [ME51N.svg](12_Screenshots/ME51N.svg) |
| Purchase Order | [ME21N.svg](12_Screenshots/ME21N.svg) |
| Goods Receipt | [MIGO.svg](12_Screenshots/MIGO.svg) |
| Invoice Verification | [MIRO.svg](12_Screenshots/MIRO.svg) |
| Procurement Dashboard | [Dashboard.svg](12_Screenshots/Dashboard.svg) |

---

## 12. Reports & Dashboard

Ten operational and management reports are fully designed with sample data:

1. **Stock Availability Report** (MB52/MMBE) — plant/storage-location stock with valuation
2. **Vendor Performance Report** — OTIF %, lead-time adherence, rejection rate, vendor rating
3. **Purchase History Report** (ME2L/ME80FN) — spend by vendor, material, plant
4. **Pending Purchase Orders** (ME2N with selection parameter WE101) — open GR quantities
5. **Goods Receipt Summary** (MB51, movement 101/102/122)
6. **Monthly Procurement Dashboard** — Fiori-style KPI board
7. **Inventory Aging Report** — stock age buckets (0–30 / 31–60 / 61–90 / 90+ days)
8. **Slow-Moving Inventory** (MC46 logic) — no consumption in 90+ days
9. **Fast-Moving Inventory** — top movers by issue quantity
10. **Reorder Report** (MD04 logic) — items at/below reorder point

See [08_Reports/](08_Reports/) — including the widget-by-widget [Dashboard Mockups.md](08_Reports/Dashboard%20Mockups.md).

---

## 13. Learning Outcomes

Working through this project demonstrates the ability to:

1. **Translate business pain into an SAP solution design** — from As-Is process mapping to a To-Be blueprint with measurable KPIs.
2. **Design an SAP enterprise structure** — company code, plant, storage location, purchasing organization/group assignments and the reasoning behind each choice.
3. **Configure core MM** — material types, number ranges, purchasing document types, release strategies with classification, tolerance keys, automatic account determination (OBYC), and plant parameters for MRP.
4. **Govern master data** — material master views, the S/4HANA Business Partner model, info records, and source lists.
5. **Execute the full P2P cycle** — with the exact accounting entries at GR (Stock ↔ GR/IR) and IV (GR/IR ↔ Vendor).
6. **Test like a consultant** — unit, integration, UAT test cases with defect management.
7. **Deliver enterprise documentation** — BRD, FSD, configuration document, user manual, cutover and training material.

---

## 14. Future Scope

| Phase | Enhancement |
|---|---|
| Phase 2 (Q3 FY26-27) | SAP WM/EWM for bin-level warehouse management in Bhubaneswar & Bengaluru |
| Phase 2 | Ariba Network / SAP Business Network for supplier collaboration and PO acknowledgements |
| Phase 3 | SD module integration — automate the sales side (order-to-cash) and enable ATP checks |
| Phase 3 | Consignment and scheduling agreements for high-volume vendors (Dell, HP) |
| Phase 3 | Predictive MRP and demand forecasting with SAP Analytics Cloud |
| Continuous | Barcode/RFID-enabled MIGO via Fiori mobile apps for warehouse staff |

---

## 15. Resume Highlights

> - Implemented an Inventory Management System using **SAP MM (S/4HANA 2023)** to automate procurement cycles and enterprise supply-chain workflows for a multi-plant hardware distribution business.
> - Designed the enterprise structure (1 company code, 5 plants, 25 storage locations, 3 purchasing organizations) and configured **Material Master, Business Partner (Vendor), Purchase Requisitions, Purchase Orders, Release Strategies, Goods Receipt, Logistics Invoice Verification, and MRP reorder-point planning**.
> - Reduced PR-to-PO cycle time by **81%**, eliminated duplicate purchase orders, improved inventory record accuracy from 88% to **99.2%**, and cut invoice mismatches by **84%** through 3-way match automation.
> - Authored complete implementation documentation: BRD, FSD, configuration guide, 54 test cases, UAT scripts, user manual, and cutover plan.

---

## 16. ATS Keywords

`SAP MM` · `SAP S/4HANA` · `Materials Management` · `Procure-to-Pay` · `P2P` · `Purchase Requisition` · `Purchase Order` · `Goods Receipt` · `Invoice Verification` · `MIRO` · `MIGO` · `ME21N` · `ME51N` · `Material Master` · `Vendor Master` · `Business Partner` · `Release Strategy` · `MRP` · `Reorder Point Planning` · `Inventory Management` · `Physical Inventory` · `3-Way Match` · `GR/IR` · `OBYC` · `Account Determination` · `Purchasing Info Record` · `Source List` · `Stock Transfer` · `Movement Types` · `SAP Fiori` · `SAP Activate` · `BRD` · `FSD` · `UAT` · `Cutover` · `Master Data Governance` · `Supply Chain` · `ERP Implementation`

---

## 17. How to Navigate This Repository

**If you are a recruiter (5 minutes):** read this README, then skim [11_Presentation/Presentation Outline.md](11_Presentation/Presentation%20Outline.md) and the [Dashboard mockup](12_Screenshots/Dashboard.svg).

**If you are a hiring manager (20 minutes):** add [02_Business_Process/As-Is_vs_To-Be.md](02_Business_Process/As-Is_vs_To-Be.md), [04_Organization_Structure/Organization Diagram.md](04_Organization_Structure/Organization%20Diagram.md), and [07_Business_Process_Execution/End-to-End Scenario.md](07_Business_Process_Execution/End-to-End%20Scenario.md).

**If you are a technical interviewer:** the [06_Configuration/](06_Configuration/) folder contains IMG-path-level configuration detail, and [15_Interview_Preparation/](15_Interview_Preparation/) contains the question bank this project is designed to answer.

**To reproduce the setup on your own system:** follow [10_Project_Documents/Installation Guide.md](10_Project_Documents/Installation%20Guide.md).

---

## 18. License

This repository is released under the [MIT License](LICENSE). TechMart Pvt Ltd is a fictional company created for this case study; any resemblance to a real company is coincidental. Vendor brand names (Dell, HP, Lenovo, etc.) are used illustratively as realistic supplier examples and remain trademarks of their respective owners.

---

## 19. Author

**Jack** — SAP MM / S/4HANA Consultant (Portfolio Project)

- 📧 itzjack202@gmail.com
- 💼 Open to SAP MM Functional Consultant / ERP Analyst roles
- 🗂️ This repository: complete P2P implementation case study, 70+ documents, 100% original content

*If this repository helped you prepare for an SAP MM role, a ⭐ is appreciated.*
