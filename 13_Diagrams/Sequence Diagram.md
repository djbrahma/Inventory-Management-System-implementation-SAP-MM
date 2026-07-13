# Sequence Diagrams — Runtime Interactions

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Purpose:** time-ordered interaction views of the golden-thread cycle — who/what calls whom, in what order, with which documents returned. Complements the static [ER model](ER%20Diagram.md) and the [use cases](Use%20Case%20Diagram.md).

---

## 1. Full P2P Cycle (Happy Path)

```mermaid
sequenceDiagram
    autonumber
    participant MRP as MRP Live (job)
    participant SAP as S/4HANA MM
    participant WM as Warehouse Mgr (L1)
    participant PH as Proc. Head (L2)
    participant CVT as ME59N (job)
    participant OUT as Output Mgmt
    participant V as Vendor (Dell)
    participant SK as Storekeeper
    participant FI as FI (auto)
    participant AP as AP Clerk

    MRP->>SAP: check TM20/100001: avail 6 < ROP 15
    SAP-->>MRP: create PR 0010000458 (25 EA, source 200001)
    SAP->>WM: email: release pending (code 01)
    WM->>SAP: ME54N release 01
    SAP->>PH: email: release pending (code 02)
    PH->>SAP: ME54N release 02 → PR released (G)
    CVT->>SAP: convert sourced released PRs
    SAP-->>CVT: PO 4500000123 (price from PIR 5300000012)
    SAP->>PH: PO ≥ ₹5L → release Q1 pending
    PH->>SAP: ME29N release
    SAP->>OUT: trigger PO_MAIL
    OUT->>V: PDF PO by email (archived via GOS)
    V-->>SAP: acknowledgment AB (25 EA, 16.03)
    V->>SK: physical delivery + delivery note DL-88671
    SK->>SAP: MIGO 101 vs PO (25 EA, MW01)
    SAP->>FI: Dr Stock 16,25,000 / Cr GR-IR 16,25,000
    SAP-->>SK: material doc 5000000891 + GR slip
    V->>AP: tax invoice INV-BLR-45812
    AP->>SAP: MIRO vs PO (GR-based proposal 25)
    SAP->>SAP: 3-way match: price ✓ qty ✓
    SAP->>FI: Dr GR-IR + GST / Cr Vendor 19,17,500
    SAP-->>AP: invoice doc 5105600234 (unblocked, due 17.04)
    Note over SAP,FI: F110 on 15.04 pays and clears the open item
```

---

## 2. Exception Sequence — Damaged Goods + Blocked Invoice (UAT-08)

```mermaid
sequenceDiagram
    autonumber
    participant SK as Storekeeper
    participant SAP as S/4HANA MM
    participant FI as FI (auto)
    participant AP as AP Clerk
    participant AS as AP Supervisor
    participant BY as Buyer
    participant V as Vendor

    SK->>SAP: MIGO 122 ref. doc 5000000891 (3 EA, reason 01 damaged)
    SAP->>FI: Cr Stock 1,95,000 / Dr GR-IR 1,95,000
    SAP-->>SK: return doc 5000000902 (slip for pickup)
    V->>AP: invoice for full 25 EA (billed before learning of return)
    AP->>SAP: MIRO vs PO — proposal shows net received 22
    AP->>SAP: posts per vendor bill (25)
    SAP->>SAP: DQ check: billed 25 > received 22
    SAP-->>AP: posted BLOCKED (payment block R)
    SAP->>AS: appears in MRBR queue
    AS->>BY: variance 3 EA — investigate
    BY->>V: dispute: 3 units returned, credit note requested
    V-->>AP: credit note for 3 EA
    AP->>SAP: MIRO credit memo 5105600251
    SAP->>FI: Dr Vendor / Cr GR-IR + GST reversal
    AS->>SAP: MRBR release (balances now square)
    Note over SAP: GR/IR for PO = 0 → clean reconciliation
```

---

## 3. Release Re-Determination Sequence (TC-REL-004)

```mermaid
sequenceDiagram
    autonumber
    participant BY as Buyer
    participant SAP as S/4HANA
    participant WM as Approver L1
    participant PH as Approver L2

    BY->>SAP: ME51N save PR ₹2,40,000
    SAP->>SAP: classify → strategy S1, indicator X
    WM->>SAP: release 01 → indicator G
    BY->>SAP: ME52N change qty +40% (value ₹3,36,000)
    SAP->>SAP: re-classification triggered (changeability config)
    SAP-->>BY: indicator reset to X — "release(s) reset"
    SAP->>WM: new release notification
    WM->>SAP: release 01 again → G
    Note over SAP: value still < ₹5L → S1 sufficient;<br/>had it crossed ₹5L, strategy S2 (L2 required) would apply
```

---

## 4. Nightly Automation Timeline

```mermaid
sequenceDiagram
    autonumber
    participant SCH as Job Scheduler
    participant MRP as ZMRP_LIVE_ALL
    participant CVT as ZME59N_TMCP
    participant REM as ZREL_REMINDER
    participant BY as Buyers (08:00)

    SCH->>MRP: 01:00 trigger
    MRP->>MRP: plan 5 plants (≈4 min)
    MRP-->>SCH: PRs created, exceptions logged
    SCH->>CVT: 07:30 trigger
    CVT->>CVT: convert sourced+released PRs (auto-PO SKUs)
    CVT-->>SCH: POs created, skip log written
    SCH->>REM: 08:00 trigger
    REM-->>BY: pending-release digest + conversion log
    BY->>BY: MD04/MD06 review; act on exceptions only
```

---

## Interview Q&A

**Q: Why sequence diagrams when flowcharts already exist?** Flowcharts show decision logic; sequences show *timing, direction, and document returns* — e.g., that the DQ block is raised by the system between AP's post and the supervisor's queue, or that FI postings are synchronous with MIGO/MIRO (no batch delay).
**Q: Which message in §1 is a legal commitment?** #12 — the PDF PO leaving output management to the vendor. Everything before it is internal; that's exactly why the Q1 release (#10) precedes it.
**Q: Where would ERS change diagram §1?** Messages 18–22 collapse: settlement is generated from the GR itself (no vendor invoice entry) — planned Phase 2 for top OEMs.
