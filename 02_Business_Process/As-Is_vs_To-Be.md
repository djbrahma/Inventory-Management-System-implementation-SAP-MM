# As-Is vs. To-Be — Gap Analysis

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Phase:** Explore — Fit-Gap workshop output (signed off 19-Dec-2025)

---

## 1. Purpose

This document places the current and future processes side by side, names the gap each change closes, and classifies how the gap is resolved (standard SAP configuration, master data, process change, or development). It is the bridge between the [Current Process](Current%20Process.md) and the [Future Process](Future%20Process.md), and the origin of the configuration backlog in [06_Configuration/](../06_Configuration/).

**Gap resolution legend:**
- **STD-CONF** — standard SAP, configuration only
- **MD** — resolved by master data discipline
- **PROC** — resolved by process/organizational change
- **DEV** — requires development (WRICEF)

---

## 2. Side-by-Side Comparison

### 2.1 Demand & Requisitioning

| Dimension | As-Is | To-Be | Gap Closed / Resolution |
|---|---|---|---|
| Demand detection | Storekeeper's judgment; reactive | Reorder points + safety stock per material/plant; MRP Live nightly | Stock-outs from late detection · **STD-CONF + MD** |
| Request medium | Free-text email / WhatsApp | PR (ME51N) or automatic MRP PR with material number, quantity, date | Ambiguous item identification · **STD-CONF** |
| Item identification | Inconsistent names across 5 warehouses | Single material master, one number per SKU | Duplicate/misordered items · **MD** |
| Requirement visibility | None (inbox-bound) | MD04 per plant — every open requirement visible | Lost/stalled requests · **STD-CONF** |

### 2.2 Approval

| Dimension | As-Is | To-Be | Gap Closed / Resolution |
|---|---|---|---|
| Approval rule | Habit-based email forwarding | Value-based release strategy: ≥₹1L two-level, ≥₹5L adds Head of Procurement; PO release ≥₹5L | Uncontrolled commitments · **STD-CONF** |
| Approval evidence | Email threads | Release log on the document (who/when), audit-proof | No audit trail · **STD-CONF** |
| Stalled approvals | Thread dies silently | Pending-release list (ME55) + email notification | Cycle-time loss · **STD-CONF + DEV (notification)** |

### 2.3 Ordering

| Dimension | As-Is | To-Be | Gap Closed / Resolution |
|---|---|---|---|
| PO creation | Word template, copied from last PO | ME21N with defaults from info record; ME59N auto-PO for fixed-source items | Typos, wrong prices · **STD-CONF + MD** |
| PO numbering | Shared Excel register | Number range 4500000000–4599999999, system-assigned | Duplicate numbers · **STD-CONF** |
| Duplicate order check | None | Open-PO visibility in MD04/ME2M at source assignment | ₹18 lakh/yr duplicate spend · **STD-CONF + PROC** |
| Price basis | Buyer memory / old PO | Info records (ME11) maintained per vendor-material; last-PO price history | Price inconsistency · **MD** |
| Vendor restriction | None | Source list with fixed/blocked vendors for A-class brands | Unauthorized sourcing · **MD** |
| PO transmission | Manual email with Word attachment | Automatic PDF output on release, archived copy | Missed/withheld POs · **STD-CONF + DEV (form)** |

### 2.4 Receiving & Inventory

| Dimension | As-Is | To-Be | Gap Closed / Resolution |
|---|---|---|---|
| Receipt recording | Paper GRN → Excel later (0–4 day lag) | MIGO 101 at dock, real-time stock + FI posting | Record lag, mismatch · **STD-CONF + PROC** |
| Receipt vs. order check | Visual against printed PO | System GR against PO; 5% over-delivery tolerance; under-delivery tracked as open qty | Over/short receipt leakage · **STD-CONF** |
| Returns to vendor | Remarks column in Excel | MIGO 122 return with document trail; credit memo tracked in MIRO | ₹3.2 lakh unclaimed credits · **STD-CONF** |
| Inter-warehouse transfer | Phone + challan; both sides post independently | Two-step STO (UB): in-transit stock visible | Transfer mismatches · **STD-CONF** |
| Stock records | 5 disconnected Excel workbooks | Single database; MB52/MMBE live by plant/SLoc | Five versions of truth · **STD-CONF** |
| Valuation | Year-end, latest price | Moving average price (V), revalued at every GR/invoice | No monthly stock value · **STD-CONF** |
| Physical inventory | Annual 2-day shutdown | Cycle counting (A monthly / B quarterly / C half-yearly), no shutdown | 12% deviation, disruption · **STD-CONF + PROC** |
| Slow-mover visibility | None | Aging + slow/fast mover reports | ₹28 lakh dead stock · **STD-CONF** |

### 2.5 Invoice & Payment

| Dimension | As-Is | To-Be | Gap Closed / Resolution |
|---|---|---|---|
| Matching | Manual, sampled | Automatic 3-way match in MIRO, 100% of invoices | 9% mismatch leakage · **STD-CONF** |
| Deviations | Paid, chased later | Blocked at posting; MRBR release workflow | Recovery cost · **STD-CONF** |
| Due-date tracking | Excel sheet | Payment terms on BP → automatic due dates → F110 | Missed discounts · **MD + STD-CONF** |
| GST capture | On paper invoice only | Tax code + GST fields at MIRO entry | Input-credit risk · **STD-CONF** |

---

## 3. Gap Resolution Summary

| Resolution Type | Count | Share | Comment |
|---|---|---|---|
| Standard configuration (STD-CONF) | 19 | 61% | Core strength of fit-to-standard approach |
| Master data (MD) | 6 | 19% | Governance process created (see To-Be §5) |
| Process/org change (PROC) | 4 | 13% | Training + role redesign |
| Development (DEV) | 2 | 7% | PO PDF form; release-notification email |

**Fit-to-standard score: 93% without custom code** — presented to the Steering Committee as validation of the "standard first" principle. The full WRICEF list (8 objects, including the 2 above plus migration aids, dashboard, and 2 custom reports) is in the [FSD](../10_Project_Documents/FSD.md).

---

## 4. Transformation at a Glance

```mermaid
flowchart LR
    subgraph ASIS["AS-IS (Excel + Email)"]
        direction TB
        A1["Reactive demand"] --> A2["Email requests"] --> A3["Habit approvals"] --> A4["Word POs"] --> A5["Paper GRN, late entry"] --> A6["Sampled matching"] --> A7["Excel due dates"]
    end
    subgraph TOBE["TO-BE (SAP S/4HANA MM)"]
        direction TB
        B1["MRP reorder points"] --> B2["PR ME51N / auto"] --> B3["Release strategy"] --> B4["PO ME21N + info records"] --> B5["Real-time MIGO"] --> B6["3-way match MIRO"] --> B7["F110 payments"]
    end
    ASIS ==>|"20-week implementation"| TOBE
```

---

## 5. Interview Notes

- **Q: What is a fit-gap (fit-to-standard) workshop?** The To-Be candidate process is demonstrated in a standard SAP sandbox; the business confirms "fit" or raises a "gap". Each gap is resolved preferentially by configuration → master data → process change → development, in that order. Development is the last resort because it adds cost, risk, and upgrade burden.
- **Q: Give an example where you pushed back on a development request.** The business asked for a custom duplicate-PO check report. Standard `ME2M` + MD04 source-assignment visibility plus a process rule (buyers check open POs before converting PRs) closed the gap with zero code.
- **Common mistake:** classifying process-discipline gaps as system gaps. "Storekeepers post GRs late" is not fixed by software alone — it needs the dock-side posting procedure and training (PROC), with the system merely making real-time posting easy.
