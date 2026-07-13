# Data Flow — Documents, Tables, and Value Flow

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Audience:** Technical consultants, ABAP developers, integration designers, interviewers

---

## 1. Purpose

This document traces **how data flows** through the system in the procure-to-pay cycle: which master data feeds which transactional document, which tables are written at each step, and how quantity and value flow in parallel (logistics vs. accounting). This is the technical counterpart to the business-level [Procurement Lifecycle](../02_Business_Process/Procurement%20Lifecycle.md).

---

## 2. Master Data → Transaction Data Feed

```mermaid
flowchart LR
    subgraph MASTER["Master Data (relatively static)"]
        MAT["Material Master<br/>MARA · MARC · MARD · MBEW"]
        VEN["Business Partner / Vendor<br/>BUT000 · LFA1 · LFB1 · LFM1"]
        INF["Info Record<br/>EINA · EINE"]
        SRL["Source List<br/>EORD"]
    end

    subgraph TXN["Transactional Documents"]
        PR["PR — EBAN"]
        PO["PO — EKKO/EKPO/EKET"]
        MD["Material Doc — MATDOC"]
        IV["Invoice — RBKP/RSEG"]
        FI["Accounting — BKPF/ACDOCA"]
    end

    MAT -- "description, UoM, MRP data,<br/>valuation class, MAP" --> PR
    MAT --> PO
    SRL -- "fixed vendor per<br/>material+plant" --> PO
    INF -- "net price, lead time,<br/>tax code, tolerances" --> PO
    VEN -- "address, payment terms,<br/>currency, reconciliation acct" --> PO
    PR -- "adopted qty/date" --> PO
    PO -- "open qty, price basis" --> MD
    MD -- "GR qty & value (EKBE)" --> IV
    PO -- "PO price" --> IV
    MD -- "auto posting" --> FI
    IV -- "auto posting" --> FI
```

**Principle:** transactional documents copy from master data at creation time (they don't re-read later). Changing an info record price does **not** change existing POs — a frequent user misunderstanding addressed in training.

---

## 3. Document Chain with Table Writes

| Step | Transaction | Documents Created | Tables Written | Key Fields Carried Forward |
|---|---|---|---|---|
| 1. PR | ME51N / MRP | PR 0010000458 | `EBAN` (+`EBKN` if account-assigned) | Material, qty, delivery date, plant |
| 2. Release | ME54N | — (status change) | `EBAN` (FRGKZ/FRGZU), change docs `CDHDR/CDPOS` | Release indicator |
| 3. PO | ME21N | PO 4500000123 | `EKKO`, `EKPO`, `EKET`, `EKKN`, index `EBAN-EBELN` backlink | PR number on PO item; price from `EINE` |
| 4. PO release | ME29N | — | `EKKO` (FRGKE), `CDHDR/CDPOS` | |
| 5. Output | auto | PDF + email log | `NAST`-successor (BRF+ output tables), archive link | PO number on form |
| 6. GR | MIGO | Mat doc 5000000891 + FI doc | `MATDOC` (MKPF/MSEG as views), `EKBE` (PO history), `MBEW` (MAP/stock value), `ACDOCA` | PO number, mvt 101, batch/SLoc |
| 7. IV | MIRO | Invoice 5105600234 + FI doc | `RBKP`, `RSEG`, `EKBE`, `ACDOCA`, vendor open item | PO + GR reference (GR-based IV) |
| 8. Payment | F110 | Payment doc | `ACDOCA` (clearing), `REGUH/REGUP` (payment run) | Invoice cleared |

---

## 4. Quantity Flow vs. Value Flow

The same physical event drives two parallel flows — understanding this duality is the heart of MM-FI integration:

```mermaid
flowchart TD
    subgraph QTY["Quantity Flow (Logistics)"]
        Q1["PO open qty 25 EA"] --> Q2["GR 101: +25 EA unrestricted<br/>TM20/MW01 · open qty → 0"]
        Q2 --> Q3["Available for MRP,<br/>transfer, issue"]
    end
    subgraph VAL["Value Flow (Accounting)"]
        V1["PO commitment ₹16,25,000<br/>(no FI posting yet)"] --> V2["GR: Dr Stock 16,25,000<br/>Cr GR/IR 16,25,000"]
        V2 --> V3["IV: Dr GR/IR 16,25,000 + GST<br/>Cr Vendor 19,17,500"]
        V3 --> V4["F110: Dr Vendor<br/>Cr Bank"]
    end
    Q2 -. "same MIGO posting<br/>creates both" .- V2
```

**Moving average price (MAP) mechanics:** at GR, stock value increases by GR qty × PO price, and MAP = total value ÷ total qty. If the invoice later differs in price, the difference posts to stock (if quantity still covers) or to the price-difference account PRD (if stock has been consumed) — tested in TC-IV-005.

---

## 5. Status & Control Data Flow

| Control | Carried By | Effect Downstream |
|---|---|---|
| Release status | EBAN-FRGZU / EKKO-FRGZU | PR can't convert / PO can't output until released |
| Deletion indicator | EBAN-LOEKZ / EKPO-LOEKZ | Item excluded from MRP, GR, IV |
| "Delivery completed" flag | EKPO-ELIKZ | PO line leaves open-PO reports & MD04 |
| "Final invoice" flag | EKPO-EREKZ | GR/IR expected balance cleared |
| Payment block | RBKP/vendor item BSEG-ZLSPR | F110 skips item until released (MRBR) |
| Posting period | MARV (MM) + FI periods | MIGO/MIRO only in open period; MMPV shifts monthly |

---

## 6. Data Flow at Cutover (One-Time)

```mermaid
flowchart LR
    XLS["Cleansed legacy Excel<br/>(materials, vendors, prices, stock)"] --> TPL["LTMC templates<br/>validated offline"]
    TPL --> STG["Migration Cockpit staging"]
    STG --> S4["S4P client 300<br/>MM01-equivalent / BP / ME11 loads"]
    CNT["Physical count sheets<br/>29–31 Mar 2026"] --> M561["MIGO 561 opening stock<br/>per plant/SLoc, valued at last purchase price"]
    S4 --> M561
    M561 --> REC["Reconciliation:<br/>MB52 total vs count sheets vs FI stock accounts<br/>(±0.1% achieved)"]
```

---

## 7. Interview Notes

- **Q: An invoice posts before the goods receipt — what happens?** With GR-based IV flagged (TechMart standard), MIRO cannot post before GR. Without it, IV would post Dr GR/IR, and the GR later clears it — but quantity variances become harder to catch; that's why GR-based IV was mandated for all stock materials.
- **Q: Where do you see the full history of a PO?** Table `EKBE` (PO history) — every GR, IV, and delivery-cost posting per item; in the UI, the "Purchase Order History" tab of ME23N.
- **Q: MKPF/MSEG vs MATDOC?** In S/4HANA, goods movements write the single MATDOC table; MKPF/MSEG exist as compatibility views for legacy code. Aggregate stock tables (e.g., MARD quantity buckets) became projections — eliminating locking contention on high-volume postings.
- **Common mistake:** assuming PO prices update when the info record changes. Documents snapshot master data at creation; only new documents see new prices.
