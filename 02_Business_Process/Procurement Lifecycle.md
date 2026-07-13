# Procurement Lifecycle (Procure-to-Pay)

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Audience:** Business users, new team members, interviewers

---

## 1. Purpose

This document explains the complete **Procure-to-Pay (P2P) lifecycle** as implemented at TechMart — every stage, the responsible role, the SAP transaction, the documents created, and the financial impact. A single real example (the "golden thread" used throughout this repository) runs through all stages.

---

## 2. Lifecycle Overview

```mermaid
flowchart TD
    S1["STAGE 1<br/>Demand / Requirement<br/>MRP or manual"] --> S2["STAGE 2<br/>Purchase Requisition<br/>ME51N · doc 0010000458"]
    S2 --> S3["STAGE 3<br/>PR Approval<br/>ME54N · strategy S2"]
    S3 --> S4["STAGE 4<br/>Source & Price Determination<br/>Source list + Info record"]
    S4 --> S5["STAGE 5<br/>Purchase Order<br/>ME21N · doc 4500000123"]
    S5 --> S6["STAGE 6<br/>PO Release & Output<br/>ME29N · PDF to vendor"]
    S6 --> S7["STAGE 7<br/>Vendor Fulfilment<br/>confirmation · shipping"]
    S7 --> S8["STAGE 8<br/>Goods Receipt<br/>MIGO 101 · doc 5000000891"]
    S8 --> S9["STAGE 9<br/>Invoice Verification<br/>MIRO · doc 5105600234"]
    S9 --> S10["STAGE 10<br/>Payment<br/>F110 · per terms Z030"]
    S10 --> S11["STAGE 11<br/>Analysis & Vendor Evaluation<br/>ME6H · dashboards"]
```

---

## 3. The Golden-Thread Example

**Scenario:** Bengaluru plant (TM20) needs 25 Dell Latitude 5440 laptops (material `100001`) after a corporate client order draws stock below the reorder point.

| Parameter | Value |
|---|---|
| Material | `100001` — Dell Latitude 5440 Laptop (i5/16GB/512GB) |
| Plant / SLoc | `TM20` Bengaluru / `MW01` Main Warehouse |
| Vendor | `200001` — Dell India Pvt Ltd (fixed source) |
| Info record price | ₹65,000/unit (net, excl. GST) |
| Quantity | 25 EA → PR value ₹16,25,000 |
| Payment terms | `Z030` — Net 30 days |
| Planned delivery time | 14 days |

---

## 4. Stage-by-Stage Detail

### Stage 1 — Demand Identification

- **Trigger:** Nightly MRP Live run at TM20 finds: stock 6 EA + open orders 0 < reorder point 15 EA.
- **System action:** MRP creates PR `0010000458` for 25 EA (lot size HB replenishes to maximum stock 31, rounded per rounding profile).
- **Who:** No human — this is the automation replacing the As-Is "storekeeper notices empty shelf".
- **Alternative path:** a manual PR via ME51N for ad-hoc needs.

### Stage 2 — Purchase Requisition

- **Document:** PR `0010000458`, type NB, item 10: material 100001, 25 EA, delivery date 04-Mar-2026, plant TM20.
- **Data source:** valuation price from material master feeds the PR value → ₹16,25,000.
- **Table footprint:** header/items in `EBAN`.
- **Control:** PR value ≥ ₹1,00,000 → release strategy `S2` triggered (two levels, since it also exceeds ₹5,00,000).

### Stage 3 — PR Approval

- **Level 1:** Bengaluru Warehouse Manager reviews in ME54N — checks the demand basis (MD04 shows the client order draw-down) → releases.
- **Level 2:** Head of Procurement reviews value and vendor commitment → releases.
- **Result:** release indicator moves to "released for PO"; full log stored on the document.
- **Cycle time:** 0.4 days (vs. 6.5 days As-Is).

### Stage 4 — Source & Price Determination

- **Source list** (ME01) fixes vendor 200001 Dell India for material 100001 at plant TM20 — Dell laptops may only be bought from the authorized distributor channel.
- **Info record** (ME11) supplies: net price ₹65,000, planned delivery 14 days, minimum order 5 EA, tax code input GST 18%.
- Because the source is fixed and valid, the PR is flagged for automatic PO conversion.

### Stage 5 — Purchase Order Creation

- **Document:** PO `4500000123`, type NB, purchasing org `TMCP`, purchasing group `T01` (Hardware Team), company code TM01.
- Created via ME21N referencing PR 0010000458 (or by ME59N in background for auto-convert materials). Price, terms, delivery time default from the info record — the buyer adds nothing manually except a delivery instruction text.
- **Table footprint:** `EKKO` (header), `EKPO` (items), `EKET` (schedule lines).
- **Commitment:** PO value ₹16,25,000 + GST 18% = ₹19,17,500 gross.

### Stage 6 — PO Release & Output

- PO ≥ ₹5,00,000 → PO release strategy → Head of Procurement releases in ME29N.
- On final release, output management renders the PO on the TechMart PDF form and emails it to `orders.india@dell-example.com`; the output record and PDF are archived.

### Stage 7 — Vendor Fulfilment

- Dell confirms by email with expected ship date; the buyer records the confirmation (order acknowledgment) on the PO.
- The confirmed delivery date updates `EKET`; MD04 now shows the incoming receipt — visible to anyone checking availability, which is what prevents duplicate ordering.

### Stage 8 — Goods Receipt

- 18-Mar-2026: 25 cartons arrive at TM20 dock. Storekeeper posts **MIGO → Goods Receipt → Purchase Order 4500000123**, verifies quantity 25 EA, storage location MW01, and posts movement type **101**.
- **Documents created:** material document `5000000891` (stock) + accounting document (FI).
- **Accounting entry:**

| Posting | Account | Debit | Credit |
|---|---|---|---|
| 89 | Stock — Trading Goods (BSX) | ₹16,25,000 | |
| 96 | GR/IR Clearing (WRX) | | ₹16,25,000 |

- **Stock effect:** TM20/MW01 unrestricted stock +25 EA; moving average price updated; PO open quantity → 0; PO history (`EKBE`) updated.

### Stage 9 — Invoice Verification

- Dell's invoice (₹16,25,000 + ₹2,92,500 GST = ₹19,17,500) is entered in **MIRO** against PO 4500000123.
- **3-way match:** invoice price = PO price ✔; invoice qty 25 = GR qty 25 ✔ → posts unblocked as invoice document `5105600234`.
- **Accounting entry:**

| Posting | Account | Debit | Credit |
|---|---|---|---|
| 86 | GR/IR Clearing (WRX) | ₹16,25,000 | |
| 40 | GST Input Credit | ₹2,92,500 | |
| 31 | Vendor 200001 Dell India | | ₹19,17,500 |

- GR/IR account nets to zero for this PO — the sign of a clean 3-way match.

### Stage 10 — Payment

- Terms Z030 → baseline date 18-Mar-2026 + 30 days → due 17-Apr-2026.
- Payment run **F110** on 15-Apr-2026 selects the open item, pays by NEFT, clears the vendor open item.

### Stage 11 — Analysis

- The PO lines feed vendor evaluation (`ME6H`): Dell scores on-time (delivered day 12 of 14) and in-full → OTIF credit.
- Spend appears in the monthly procurement dashboard under vendor 200001 / material group LAPT.

---

## 5. Documents & Tables Created Along the Lifecycle

| Stage | Document | Number Range | Key Tables |
|---|---|---|---|
| PR | Purchase Requisition | 0010000000–0019999999 | EBAN |
| PO | Purchase Order | 4500000000–4599999999 | EKKO, EKPO, EKET, EKBE |
| GR | Material Document | 5000000000–5099999999 | MATDOC (S/4), MSEG/MKPF compat. views |
| GR | Accounting Document | 50xxxxxxx (FI) | BKPF, BSEG / ACDOCA |
| IV | Invoice Document | 5105600000–5105699999 | RBKP, RSEG |
| Payment | Payment Document | F110 run | BKPF, BSEG / ACDOCA |

---

## 6. Exception Paths (What If…)

| Exception | Handling |
|---|---|
| Vendor ships 27 instead of 25 | GR of 27 fails: over-delivery tolerance 5% allows max 26. Storekeeper receives 25 (or 26 with buyer approval); excess refused at dock |
| 3 laptops damaged in transit | GR 25, then return delivery MIGO 122 for 3 EA referencing doc 5000000891; credit memo processed in MIRO |
| Dell invoices ₹66,500/unit | Price variance > tolerance PP → invoice posts blocked; MRBR review; buyer disputes with Dell or price corrected |
| Requirement disappears (client cancels) | PR: reject/delete item (ME52N). PO already sent: buyer requests cancellation, PO item deleted/locked (ME22N); if goods shipped, GR then 122 return |
| Wrong GR quantity posted | Same-day: MIGO cancel (mvt 102) referencing material doc; repost correctly |

---

## 7. Interview Notes

- **Q: Walk me through P2P with accounting entries.** Use Stage 8/9 above: GR → Dr Stock, Cr GR/IR; IV → Dr GR/IR + Dr GST, Cr Vendor; Payment → Dr Vendor, Cr Bank. Interviewers almost always ask exactly this.
- **Q: What is the GR/IR account and why is it needed?** A clearing bridge between goods receipt (logistics event) and invoice receipt (finance event) that rarely happen simultaneously. Balances mean "goods received, not yet invoiced" (credit) or "invoiced, not yet received" (debit); reviewed with MB5S and cleared via MR11 when residual.
- **Q: Where does the price on a PO come from?** Priority: manually entered > info record > last PO (if info record update indicator set). At TechMart, info records are mandatory for repeat purchases — that is what makes 97% price compliance possible.
