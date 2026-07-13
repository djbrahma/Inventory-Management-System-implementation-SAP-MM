# Stakeholder Register & Engagement Plan

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Document Version:** 1.1
**Owner:** Project Management Office

---

## 1. Purpose

This register identifies every person and group with influence over — or affected by — the SAP MM implementation, their role, interest, influence, and how the project engages them. Stakeholder mismanagement (especially of warehouse end users) is a leading cause of ERP adoption failure; this document is the mitigation.

---

## 2. Governance Structure

```mermaid
flowchart TB
    SC["Steering Committee<br/>CEO · CFO · Head of Procurement · Program Manager<br/><i>meets fortnightly</i>"]
    PM["Project Management<br/>Program Manager (TechMart) + Project Manager (SI)<br/><i>daily stand-up, weekly status</i>"]
    FW["Functional Workstream<br/>SAP MM Consultant · Business Analyst<br/>Procurement & Warehouse SMEs"]
    TW["Technical Workstream<br/>Solution Architect · ABAP Consultant<br/>Fiori Consultant · Basis/Infra"]
    DW["Data & Testing Workstream<br/>Data Migration Lead · QA Engineer<br/>Key Users"]
    CW["Change & Training<br/>Technical Writer · Trainers<br/>Plant Champions"]

    SC --> PM
    PM --> FW
    PM --> TW
    PM --> DW
    PM --> CW
```

---

## 3. Stakeholder Register

### 3.1 TechMart (Client) Stakeholders

| # | Name | Role | Project Responsibility | Interest | Influence | Engagement |
|---|---|---|---|---|---|---|
| 1 | Rajesh Mohanty | CEO & Sponsor | Owns business case; final escalation point; chairs Steering Committee | High | High | Fortnightly SteerCo; monthly 1:1 with PM |
| 2 | Priya Venkatesan | CFO | Approves budget; owns FI integration decisions; invoice/payment policy | High | High | SteerCo; finance workshop sign-offs |
| 3 | Amit Khandelwal | Head of Procurement (Business Process Owner) | Owns To-Be P2P design; approves release strategy matrix; UAT sign-off for purchasing | High | High | Weekly design reviews; UAT lead |
| 4 | Sunita Rath | Warehouse Manager, Bhubaneswar (TM10) | Plant SME; owns inventory process design; cutover stock count lead | High | Medium | Design workshops; plant champion |
| 5 | Karthik Reddy | Warehouse Manager, Hyderabad (TM30) | Plant SME; returns-process design | High | Medium | Design workshops; UAT tester |
| 6 | Deepa Nair | Warehouse Manager, Bengaluru (TM20) | Plant SME; STO process design | High | Medium | Design workshops; UAT tester |
| 7 | Vikram Kulkarni | Warehouse Manager, Pune (TM40) | Plant SME | Medium | Medium | Training champion |
| 8 | Anirban Sen | Warehouse Manager, Kolkata (TM50) | Plant SME | Medium | Medium | Training champion |
| 9 | Meera Joshi | Finance Controller / AP Lead | 3-way match rules; tolerance limits; GL account mapping (with FI consultant) | High | Medium | Finance workshops; UAT for MIRO |
| 10 | Procurement Buyers (8) | End users | Master data validation; UAT; adopt ME51N/ME21N | High | Low | Training rounds 1 & 2; feedback surveys |
| 11 | Storekeepers (18) | End users | Adopt MIGO, physical inventory | High | Low | Hands-on training; quick reference cards |
| 12 | IT Manager (TechMart) | Internal IT | Infrastructure, network, printer/email setup, future L1 support | Medium | Medium | Weekly tech sync |

### 3.2 Implementation Team (System Integrator)

| # | Role | Key Responsibilities |
|---|---|---|
| 13 | Program/Project Manager | Plan, RAID log, status reporting, cutover command |
| 14 | SAP S/4HANA Solution Architect | Landscape design, integration decisions, standards governance |
| 15 | SAP MM Functional Consultant (Lead) | Blueprint, IMG configuration, FSDs, key-user enablement |
| 16 | SAP MM Functional Consultant (Support) | Master data templates, test execution, documentation |
| 17 | SAP ABAP Consultant | Forms (PO PDF), 2 custom reports, migration programs, user-exits |
| 18 | SAP Fiori/UI5 Consultant | Launchpad setup, catalogs/groups, dashboard app |
| 19 | Basis Consultant | System install, transports (STMS), roles/authorizations (PFCG) |
| 20 | Data Migration Lead | LTMC templates, load rehearsals, reconciliation reports |
| 21 | QA / Test Engineer | Test strategy, test case repository, defect management |
| 22 | Technical Writer | User manual, configuration document, training decks |

### 3.3 External Stakeholders

| # | Stakeholder | Interest in Project | Engagement |
|---|---|---|---|
| 23 | Vendors (Dell India, HP India, Lenovo, Cisco, etc.) | Will receive system-generated PDF POs; must confirm new PO format and email IDs | Vendor communication letter (Feb-2026); PO format sample shared |
| 24 | Statutory Auditors | Inventory valuation method and audit trail | Walkthrough of valuation & document flow in Mar-2026 |
| 25 | GST Consultants | Tax fields on invoices | Review of MIRO tax capture |

---

## 4. Power / Interest Grid

```mermaid
quadrantChart
    title Stakeholder Power vs Interest
    x-axis Low Interest --> High Interest
    y-axis Low Power --> High Power
    quadrant-1 Manage Closely
    quadrant-2 Keep Satisfied
    quadrant-3 Monitor
    quadrant-4 Keep Informed
    CEO Sponsor: [0.9, 0.95]
    CFO: [0.8, 0.9]
    Head of Procurement: [0.95, 0.8]
    Finance Controller: [0.75, 0.6]
    Warehouse Managers: [0.85, 0.55]
    IT Manager: [0.5, 0.5]
    Buyers and Storekeepers: [0.9, 0.25]
    Vendors: [0.4, 0.2]
    Auditors: [0.3, 0.45]
```

---

## 5. Communication Plan

| Communication | Audience | Frequency | Owner | Channel |
|---|---|---|---|---|
| Steering Committee deck | SteerCo | Fortnightly | PM | Meeting + minutes |
| Project status report | All leads | Weekly (Fri) | PM | Email + dashboard |
| Design decision log | Functional team + BPO | Continuous | MM Consultant | Shared tracker |
| Plant readiness bulletin | All warehouse staff | Fortnightly from Feb-2026 | Change lead | Notice board + WhatsApp group |
| Cutover war-room updates | Cutover team | 3× daily during cutover | PM | War-room board |
| Hypercare ticket summary | SteerCo + BPO | Weekly (Apr–May 2026) | Support lead | Email |

---

## 6. Key User (Champion) Model

Each plant nominated 2 key users who: attended design playbacks, executed UAT scripts, received train-the-trainer sessions, and now act as first-line support. This model reduced hypercare tickets by an estimated 40% versus consultant-only support and is the single most repeatable success factor from this project (see [Lessons Learned](../14_Project_Management/Lessons%20Learned.md)).

---

## 7. Interview Notes

- **Q: Who signs off UAT — the consultant or the business?** Always the business process owner (here, Head of Procurement for P2P and Finance Controller for LIV). Consultants support; owners accept.
- **Q: How do you handle a resistant warehouse team?** Involve them early (design walkthroughs at their site), give champions status, show wins that matter to them (no more month-end reconciliation weekends), and train hands-on with their own data.
- **Common mistake:** treating IT as the customer. The procurement and warehouse teams are the customer; IT is a delivery partner.
