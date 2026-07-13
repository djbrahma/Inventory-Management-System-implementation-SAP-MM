# Execution Guide — Purchase Order (ME21N / ME22N / ME23N / ME2N)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Role:** Buyer (Z_MM_BUYER_T0#); release via ME29N (Head of Procurement)
**Mockup:** [12_Screenshots/ME21N.svg](../12_Screenshots/ME21N.svg)

---

## 1. Transaction Overview

| T-Code | Purpose | Notes |
|---|---|---|
| **ME21N** | Create PO | Reference PR via document overview; doc types NB / UB (STO) |
| **ME22N** | Change PO | Version-managed; release resets on value change |
| **ME23N** | Display PO | Incl. PO history tab (EKBE) & release strategy |
| ME29N | Release PO | Header-level, code 02, ≥ ₹5,00,000 |
| ME28 | Collective PO release | |
| **ME2N** | PO list by number | Open-GR via selection parameter `WE101` |
| ME2L / ME2M | PO list by vendor / material | Spend & duplicate checks |
| ME59N | Automatic PR→PO conversion | Batch 07:30 daily for flagged SKUs |
| ME9F-successor (output) | PO output monitor | BRF+ output queue |

**A PO is a legal commitment** to the vendor — which is why output waits for release.

---

## 2. Worked Example — PO 4500000123 (Golden Thread)

**Input:** fully released PR 0010000458 (25 × material 100001, TM20, fixed source Dell 200001).

### Step-by-Step (ME21N)

1. Order type `NB Standard PO`; Document overview ON → selection variant "My Purchase Requisitions" → PR 0010000458.
2. **Drag PR item → shopping cart.** System populates:
   - Vendor `200001 Dell India Pvt Ltd` (from source)
   - Org data: POrg `TMCP`, PGr `T01`, CoCd `TM01`
   - Item: 100001, 25 EA, plant TM20, SLoc MW01
   - **Conditions from PIR 5300000012:** PB00 ₹66,500, RA01 −₹1,500 → net ₹65,000/EA; item value ₹16,25,000
   - Delivery date recalculated: order date 04.03 + 14 days = 18.03.2026
   - Payment terms Z030, Incoterms CIP Bengaluru (vendor master)
   - Invoice tab: GR-based IV ✔, tax code J5 (18% input GST)
   - Confirmations tab: acknowledgment required
3. Header text: delivery instructions ("Dock 2, weekdays 09:00–17:00, carton-level packing list required").
4. **Check** — messages clean; release strategy preview: Q1 (₹16,25,000 ≥ ₹5,00,000).
5. **Save** → *"Standard PO 4500000123 created"*; status "Blocked for output" pending release.

### Release & Output

- Head of Procurement: ME29N → release code 02 → indicator G.
- BRF+ output: form `ZMM_PO_FORM_TM` rendered → PDF emailed to `orders.india@dell-example.com`; archived via GOS. Output record visible on the PO (header → messages).

### PO Content Snapshot

| Item | Material | Description | Qty | Net Price | Value |
|---|---|---|---|---|---|
| 10 | 100001 | Dell Latitude 5440 (i5/16GB/512GB) | 25 EA | ₹65,000 | ₹16,25,000 |
| | | **GST 18% (J5)** | | | ₹2,92,500 |
| | | **Gross total** | | | **₹19,17,500** |

---

## 3. Variant — Stock Transport Order (UB)

For inter-plant replenishment (e.g., TM10 → TM50, 10 × material 100030):

1. ME21N, order type `UB Stock Transport Order`; **Supplying plant** `TM10` (field replaces vendor).
2. Item: material, qty, receiving plant TM50, SLoc MW01.
3. No price conditions (internal transfer at supplying-plant MAP); freight FRB1 possible.
4. Follow-on: MIGO **351** (issue at TM10, stock → in transit) → truck → MIGO **101** vs. STO at TM50. In-transit visible in MB5T. No PO release (UB exempt by strategy design), no MIRO.

---

## 4. Monitoring Open POs (ME2N)

Daily buyer routine:

| Selection | Purpose |
|---|---|
| Selection parameter `WE101` (open GR) + PGr | What's still undelivered — expediting list |
| `RECHNUNG` (open invoices) | GR done, invoice missing — month-end GR/IR accrual review with FI |
| Delivery date ≤ today + open | Overdue lines → vendor chase, feeds OTIF scorecard |

---

## 5. Common Errors & Resolutions

| Error | Cause | Resolution |
|---|---|---|
| "Purchasing organization TMEP not responsible for plant TM20" | Wrong POrg/plant pair | Use TMCP or TMSP; check assignment matrix |
| "Vendor 200005 not created for purchasing org TMSP" | Missing FLVN01 extension | BP extension by MDA |
| "Source not included in list despite source list requirement" (06 720) | Vendor differs from source list | Use fixed source, or governance-approved ME01 change |
| "Net price must be greater than 0" | No PIR and no manual price | Maintain ME11 or enter quoted price with reference |
| PO saved but no email to vendor | Not released (Q1) or output channel issue | ME29N release; check output monitor/SCOT |
| ME22N qty increase silently blocked from output | Release reset by change (by design) | Re-release in ME29N — audit trail via version management |

---

## 6. Interview Questions on POs

1. **What data flows into a PO automatically and from where?** — Vendor data (terms, incoterms, currency: LFM1/LFB1), price conditions (PIR/EINE), material data (description, UoM, groups: MARA/MARC), tax code (PIR/condition technique), delivery date (lead-time scheduling), release strategy (classification on CEKKO).
2. **Why is PO release header-level while PR release can be item-level?** — SAP design: the PO is one legal document to one vendor; you commit to all of it or none. PRs are internal and may mix unrelated demands.
3. **How does the system prevent ordering the same demand twice?** — The PR consumed by a PO is closed (EBAN-EBELN link); MD04 shows the open PO as expected receipt; ME2M reveals existing open POs per material. Process rule: check MD04 before manual POs.
4. **Difference between NB and UB documents in follow-on flow?** — NB: vendor, price conditions, GR 101 + MIRO. UB: supplying plant, no vendor invoice, movements 351+101 (two-step), value at supplying MAP, no LIV.
5. **A vendor confirms 15 of 25 units for the date — how do you record it?** — Confirmations tab (order acknowledgment with confirmed qty/date); MD04 reflects the split; expediting list drives the chase for the remainder.
