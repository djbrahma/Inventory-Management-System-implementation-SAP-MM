# Use Case Diagram — System Actors & Capabilities

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Notation:** UML use-case semantics rendered in Mermaid (actors left/right, use cases center, includes/extends noted).

---

## 1. Actor Catalogue

| Actor | Type | Description |
|---|---|---|
| Storekeeper | Human (18 users) | Dock and warehouse operations per plant |
| Buyer | Human (8) | Purchasing execution per category team |
| Approver L1 (Warehouse/Dept Manager) | Human (7) | First release level |
| Approver L2 (Head of Procurement) | Human (1+sub) | Second release level, PO release |
| AP Clerk / AP Supervisor | Human (2/1) | Invoice entry / block release |
| Master Data Analyst | Human (1) | Materials, vendors, governance |
| Management (CFO, plant mgrs) | Human | Reporting & dashboard consumers |
| **MRP Job** | System | Nightly planning run |
| **ME59N Job** | System | Auto PR→PO conversion |
| **Output Manager** | System | PO PDF email, GR slips |
| Vendor | External | Receives POs, ships, invoices |

---

## 2. Use Case Diagram

```mermaid
flowchart LR
    SK(["🧑‍🏭 Storekeeper"])
    BY(["🧑‍💼 Buyer"])
    A1(["👔 Approver L1"])
    A2(["👔 Approver L2"])
    AP(["🧾 AP Clerk"])
    AS(["🧾 AP Supervisor"])
    MD(["🗂️ Master Data Analyst"])
    MG(["📊 Management"])
    MRP[["⚙️ MRP Job"]]
    A59[["⚙️ ME59N Job"]]
    OUT[["⚙️ Output Manager"]]
    VN(["🚚 Vendor"])

    subgraph S["SAP MM System — TechMart"]
        UC1(("Maintain material<br/>master"))
        UC2(("Maintain vendor BP"))
        UC3(("Maintain info records<br/>& source lists"))
        UC4(("Create purchase<br/>requisition"))
        UC5(("Generate replenishment<br/>PRs (reorder point)"))
        UC6(("Release PR<br/>(value-based)"))
        UC7(("Create purchase<br/>order"))
        UC8(("Auto-convert<br/>PR → PO"))
        UC9(("Release PO<br/>≥ ₹5L"))
        UC10(("Transmit PO<br/>PDF to vendor"))
        UC11(("Post goods receipt"))
        UC12(("Return goods<br/>to vendor"))
        UC13(("Transfer stock<br/>(311/STO)"))
        UC14(("Count physical<br/>inventory"))
        UC15(("Verify invoice<br/>3-way match"))
        UC16(("Release blocked<br/>invoice"))
        UC17(("Run stock &<br/>purchase reports"))
        UC18(("View dashboard"))
    end

    MD --- UC1 & UC2
    BY --- UC3 & UC4 & UC7 & UC17
    SK --- UC11 & UC12 & UC13 & UC14
    A1 --- UC6
    A2 --- UC6 & UC9
    AP --- UC15
    AS --- UC16
    MG --- UC17 & UC18
    MRP --- UC5
    A59 --- UC8
    OUT --- UC10
    UC10 --- VN
    VN --- UC11
    VN -.->|"invoice"| UC15
```

---

## 3. Key Use Case Specifications (Condensed)

### UC6 — Release Purchase Requisition
- **Actors:** Approver L1/L2 · **Trigger:** strategy S1/S2 assigned on save
- **Precondition:** approver holds release code (01/02) via PFCG role
- **Main flow:** open ME54N (from email link) → review item + justification → release → indicator advances (X→1→G)
- **Extensions:** *Reject* → requester notified, item closed/corrected; *Change after release* → strategy re-determined (re-approval)
- **Postcondition:** fully released PR available for PO conversion

### UC11 — Post Goods Receipt
- **Actor:** Storekeeper · **Trigger:** physical delivery at dock
- **Preconditions:** released PO exists; posting period open; storekeeper authorized for plant
- **Main flow:** MIGO GR+PO → verify counted qty vs. proposal → post 101 → slip prints
- **Extensions:** over-delivery > 5% blocked (UC11-E1); visible damage → blocked stock (E2); wrong PO → refuse delivery (E3)
- **Postconditions:** stock + FI updated; EKBE history; MRP sees receipt

### UC15 — Verify Invoice
- **Actor:** AP Clerk · **Trigger:** vendor invoice received
- **Main flow:** MIRO → PO reference proposal (GR-based) → balance zero → simulate → post
- **Extensions:** price/qty variance → posts blocked → UC16; duplicate reference → rejected
- **Postcondition:** vendor open item with due date (or blocked item in MRBR)

### UC5 — Generate Replenishment PRs (System)
- **Actor:** MRP Job · **Trigger:** 01:00 schedule
- **Main flow:** per plant, for VB materials: if available + on-order < ROP → PR sized to max (HB), source from EORD
- **Postcondition:** sourced PRs in buyers' MD04; exceptions in MD06

---

## 4. Traceability: Use Cases → Roles → Tests

| Use Case | PFCG Role | Verified By |
|---|---|---|
| UC1/UC2/UC3 | Z_MM_MDM / buyer roles | TC-MM-*, TC-BP-*, TC-PIR-*, TC-SL-* |
| UC4/UC7 | Z_MM_BUYER_T0# | TC-PR-*, TC-PO-* |
| UC5/UC8 | (batch user) | TC-MRP-*, TC-PO-006 |
| UC6/UC9 | Z_MM_REL_L1/L2 | TC-REL-* |
| UC10 | (output) | TC-PO-003/004 |
| UC11–UC14 | Z_MM_STORE_TM## | TC-GR-*, TC-STO-*, TC-TRF-*, TC-PI-* |
| UC15/UC16 | Z_FI_AP_CLERK / _SUP | TC-IV-* |
| UC17/UC18 | Z_MM_DISPLAY | TC-RPT-001 |

---

## 5. Interview Q&A

**Q: Why include system jobs as actors?** Because they hold authorizations, initiate use cases, and fail independently — modeling them makes the automation boundary explicit (who acts when no human clicks).
**Q: Where does segregation of duties appear in a use-case model?** In the actor–use-case assignments: no actor line connects Buyer to UC11 or Storekeeper to UC7 — the diagram *is* the SoD statement, enforced by the role column in §4.
