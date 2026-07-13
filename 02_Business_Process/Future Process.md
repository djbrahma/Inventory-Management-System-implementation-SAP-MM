# Future (To-Be) Business Process

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Phase:** Explore — To-Be design (signed off 19-Dec-2025)
**Design authority:** SAP MM Functional Consultant + Business Process Owner (Head of Procurement)

---

## 1. Purpose

This document describes how procurement and inventory management work **after** the SAP MM implementation. It is written process-first (what happens, who does it) with the enabling SAP element named at each step. The corresponding transaction-level execution guides are in [07_Business_Process_Execution/](../07_Business_Process_Execution/).

**Design principles agreed with the business:**

1. **Standard SAP first** — no custom development where a standard function exists.
2. **One source of truth** — all stock and purchasing data lives in SAP; Excel is for analysis only.
3. **Post at the moment of movement** — goods are scanned/posted when they physically move, not later.
4. **No PO, no payment** — every invoice must reference a released PO and a goods receipt.
5. **System proposes, humans approve** — MRP proposes replenishment; buyers and approvers decide.

---

## 2. To-Be Procurement Process

### 2.1 Replenishment Procurement (MRP-Driven) — ~68% of volume

1. **MRP Live runs nightly per plant** (`MD01N`). For every reorder-point-planned material (MRP type `VB`), if available stock + open orders < reorder point, MRP creates a **Purchase Requisition** sized by lot-size rule `HB` (replenish to maximum stock).
2. **Buyer reviews the stock/requirements list** (`MD04`) each morning; exception messages highlight urgencies. The buyer checks proposed quantity and delivery date, then assigns the source — normally automatic because a **source list** fixes the vendor and an **info record** supplies the current price.
3. **Approval by release strategy.** PRs ≥ ₹1,00,000 enter the release workflow: Level 1 Warehouse/Department Manager, Level 2 Head of Procurement (≥ ₹5,00,000). Approvers release in `ME54N`/`ME55`; email notification is sent on each pending release.
4. **PO creation** (`ME21N`, or automatic conversion via `ME59N` for fixed-source materials). Price, terms, and delivery time default from the info record; no re-typing.
5. **PO release** (values ≥ ₹5,00,000, `ME29N`) and **automatic output**: the PO is rendered as a PDF form and emailed to the vendor's order desk; a copy archives automatically.

### 2.2 Ad-Hoc / New-Item Procurement — ~32% of volume

Identical from step 3 onward; steps 1–2 are replaced by a **manual PR** (`ME51N`) raised by the requesting department with material, quantity, and required date. If the material is new, the Master Data Analyst first creates it via the governed **material request process** (see §5).

### 2.3 To-Be Procurement Flow

```mermaid
flowchart TD
    subgraph DEMAND["Demand"]
        M1["Nightly MRP Live run (MD01N)<br/>reorder point breach → auto PR"]
        M2["Manual PR (ME51N)<br/>ad-hoc / new items"]
    end
    M1 --> R["Buyer reviews MD04<br/>checks qty, date, source"]
    M2 --> R
    R --> REL{"PR value<br/>≥ ₹1,00,000?"}
    REL -- "No" --> PO["Create PO — ME21N / ME59N<br/>price & terms from info record"]
    REL -- "Yes" --> A1["Level 1 release:<br/>Dept/Warehouse Manager (ME54N)"]
    A1 --> A2{"≥ ₹5,00,000?"}
    A2 -- "Yes" --> A3["Level 2 release:<br/>Head of Procurement"]
    A2 -- "No" --> PO
    A3 --> PO
    PO --> PREL{"PO ≥ ₹5,00,000?"}
    PREL -- "Yes" --> PR2["PO release ME29N"]
    PREL -- "No" --> OUT
    PR2 --> OUT["PO PDF emailed to vendor<br/>automatic output"]
    OUT --> GR["Goods Receipt MIGO (101)<br/>at receiving storage location"]
    GR --> IV["Invoice Verification MIRO<br/>3-way match"]
    IV --> PAY["Payment run F110<br/>per payment terms"]
```

---

## 3. To-Be Inventory Management

| Process | To-Be Design | SAP Element |
|---|---|---|
| Goods receipt | Posted at the dock at the moment of physical receipt; stock and FI update instantly; GR slip printed | `MIGO` mvt 101, output WE03 |
| Over-delivery control | Blocked beyond 5% tolerance (unlimited flag off) | PO item tolerance |
| Returns to vendor | Return delivery referencing original material document; credit memo expected flag | `MIGO` mvt 122 |
| Inter-plant transfer | Two-step stock transport order: issuing plant posts 351/641-style issue via STO (UB), stock visible "in transit", receiving plant posts 101 | STO type `UB`, mvt 351 + 101 |
| Intra-plant transfer | Storage-location transfer posting | `MIGO` mvt 311 |
| Goods issue to internal use | Cost-center-charged issue (e.g., demo units to sales) | `MIGO` mvt 201 |
| Customer dispatch (interim) | Until SD Phase 3, dispatches post as goods issue with delivery-challan reference | `MIGO` mvt 601-equivalent via 201/Z reason codes; legacy billing continues |
| Physical inventory | Cycle counting: A monthly, B quarterly, C half-yearly; variances posted same day | `MI01`/`MI04`/`MI07`, MI20 report |
| Opening stock | One-time cutover load per plant/SLoc | mvt 561 |

**Stock visibility rule:** any user with display roles can see live stock via `MB52`/`MMBE`; there is no longer a "call the warehouse to check" step.

---

## 4. To-Be Invoice Verification & Payment

1. Vendor emails invoice to a central AP mailbox; AP clerk enters it in `MIRO` referencing the PO.
2. System performs the **3-way match**: invoice price vs. PO price (tolerance key PP: ±2.5% or ₹500) and invoice quantity vs. received quantity (tolerance DQ: no positive variance).
3. In-tolerance invoices post immediately; deviations post **blocked for payment** and appear in `MRBR` for the AP supervisor, who resolves with the buyer (price) or warehouse (quantity).
4. Payment program `F110` picks due items per payment terms (`Z015`/`Z030`/`Z045`); early-payment discounts are taken automatically where offered.

---

## 5. Master Data Governance (New Process)

```mermaid
flowchart LR
    REQ["Requester fills<br/>Material/Vendor request form"] --> MDA["Master Data Analyst<br/>validates: no duplicate,<br/>correct group/UoM/valuation"]
    MDA --> CRE["Creates in DEV-tested template<br/>MM01 / BP in PRD"]
    CRE --> PIR["Buyer adds info record ME11<br/>+ source list ME01 if fixed vendor"]
    PIR --> OK["Material ready for procurement"]
```

- New materials and vendors are created **only** by the Master Data Analyst (segregation from buyers).
- Mandatory-field completeness is enforced by field-selection configuration; duplicates checked by description search and manufacturer part number.
- Vendors require GST + PAN + bank proof documents before activation.

---

## 6. Roles & Segregation of Duties

| Role | Can | Cannot |
|---|---|---|
| Storekeeper | MIGO (GR, transfers, PI counts), display stock | Create/change PO, post invoices |
| Buyer | ME51N/ME21N, info records, MD04 | Post goods movements, release own PRs ≥ ₹1 lakh, post invoices |
| Approver (Mgr / Proc Head) | ME54N/ME29N releases | Create PO (Head of Procurement excepted, monitored) |
| AP Clerk | MIRO, MRBR display | Goods movements, PO creation |
| AP Supervisor | MRBR release | MIRO entry for invoices they release (4-eyes) |
| Master Data Analyst | MM01/MM02, BP create/change | Purchasing documents, goods movements |

---

## 7. What Changes for Each Team (Change Impact)

| Team | Biggest Change | Benefit They Feel |
|---|---|---|
| Storekeepers | Post movements in real time at the dock | No more month-end reconciliation marathon |
| Buyers | Work from MD04 exception list, not emails | No duplicate ordering; prices auto-proposed |
| Approvers | Release in system (or email link), value-based rules | Clear queue; no lost email threads |
| AP team | Enter invoices against POs; system matches | Disputes drop; matching effort ↓ ~70% |
| Management | Live reports, monthly dashboard | Decisions on data, not estimates |

---

## 8. Interview Notes

- **Q: Why two-step STO instead of a one-step transfer (301)?** Two-step shows in-transit stock — exactly the visibility gap that caused As-Is transfer mismatches. 301 remains available for same-city urgent moves with explicit approval.
- **Q: Why does the buyer still review MRP proposals rather than full auto-PO?** During stabilization, human review catches master-data errors (bad reorder points) before they become purchase commitments. Auto-PO (`ME59N` in background) is the roadmap once data quality is proven — it was enabled for 12 stable A-class SKUs in May 2026.
- **Common mistake:** designing To-Be as "As-Is, but in SAP." The value comes from process redesign (reorder points, 3-way match, real-time posting) — SAP is the enforcement mechanism.
