# Current (As-Is) Business Process

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Phase:** Explore — As-Is documentation
**Source:** Process walkthroughs at all 5 warehouses + procurement deep-dive workshops (Nov–Dec 2025)

---

## 1. Purpose

Before designing anything in SAP, the implementation team documented how TechMart actually works today — not how policy says it should work. The As-Is process reveals where time, money, and accuracy are lost, and provides the baseline for every KPI in [Success Metrics](../01_Project_Overview/Success%20Metrics.md).

---

## 2. As-Is Procurement Process (Pre-SAP)

### 2.1 Process Narrative

1. **Demand identification (manual, reactive).** A storekeeper notices a shelf running low — or worse, a customer order fails — and phones or WhatsApps the warehouse manager. There are no reorder points; "low" is a judgment call.
2. **Purchase request by email.** The warehouse manager emails the central procurement team at Bhubaneswar HQ with a free-text list: item names (no codes), rough quantities, and urgency remarks. Item naming is inconsistent — "Dell 5440", "Latitude 14", and "DL-LAT-5440" may be the same laptop.
3. **Approval by forwarded email.** For larger purchases the buyer forwards the email to the Head of Procurement, who replies "approved" — or doesn't, and the thread stalls. There is no value-based rule; approval is by habit and hierarchy.
4. **Vendor selection from memory.** The buyer calls two or three vendors for quotes, negotiates by phone, and records the agreed price nowhere except the eventual PO document.
5. **PO typed in Word.** The buyer copies a previous PO file, edits item lines, and assigns the next number from a shared Excel register (`PO_Register_FY25.xlsx`). Register conflicts happen when two buyers open it simultaneously — the direct cause of duplicate PO numbers.
6. **PO sent by email; no confirmation tracking.** Vendor acknowledgements arrive (or not) by email; nobody tracks promised dates systematically.
7. **Goods arrive; paper GRN.** The storekeeper checks cartons against the printed PO, signs a paper Goods Received Note, and updates a warehouse-local Excel stock sheet — sometimes the same day, sometimes days later.
8. **Invoice to Accounts by courier/scan.** The AP clerk manually compares invoice ↔ PO Word file ↔ scanned GRN. With ~350 invoices/month this matching is sampled, not complete.
9. **Payment.** Payments are batched weekly; due dates tracked in another Excel sheet. Early-payment discounts are routinely missed.

### 2.2 As-Is Flow Diagram

```mermaid
flowchart TD
    A["Storekeeper notices low stock<br/>(no reorder points)"] -->|Phone / WhatsApp| B["Warehouse Manager"]
    B -->|Free-text email| C["Buyer at HQ"]
    C -->|Forwarded email| D{"Head of Procurement<br/>approves?"}
    D -- "No reply (stalls)" --> C
    D -- "Approved" --> E["Buyer calls vendors for quotes"]
    E --> F["PO typed in MS Word<br/>number from shared Excel register"]
    F -->|Email| G["Vendor"]
    G -->|Delivery| H["Storekeeper checks vs printed PO<br/>signs paper GRN"]
    H --> I["Updates local Excel stock sheet<br/>(delay: 0–4 days)"]
    G -->|Invoice by courier| J["AP Clerk"]
    J --> K["Manual match: invoice vs Word PO vs scanned GRN<br/>(sampled, not complete)"]
    K --> L["Payment batch (weekly)<br/>due dates in Excel"]

    style A fill:#ffe0e0
    style F fill:#ffe0e0
    style I fill:#ffe0e0
    style K fill:#ffe0e0
```

*(Red-shaded steps are the primary failure points.)*

---

## 3. As-Is Inventory Management

| Aspect | Current Practice | Consequence |
|---|---|---|
| Stock records | One Excel workbook per warehouse, maintained by storekeepers | 5 disconnected versions of the truth |
| Stock updates | After physical movement, when time permits | Records lag reality by 0–4 days |
| Inter-warehouse transfers | Phone request + delivery challan; sender deducts, receiver adds — independently | Transfers "in transit" invisible; frequent mismatches |
| Returns to vendor | Ad-hoc; noted in remarks column | Credit notes not tracked; ~₹3.2 lakh unclaimed in FY 24-25 |
| Stock valuation | Year-end only, at latest purchase price | No monthly inventory value for management |
| Physical count | Annual, warehouse closed for 2 days | 12% average deviation found in Sept-2025 sample |
| Slow movers | Not identified | Dead stock accumulates (est. ₹28 lakh at count) |

---

## 4. Quantified Pain Points (Baseline Measurements)

| # | Pain Point | Measurement (Explore phase) | Annual Cost Impact (est.) |
|---|---|---|---|
| 1 | Slow procurement | PR-to-PO 6.5 days avg.; urgent orders bypass process | Lost sales + expediting |
| 2 | Duplicate POs | 14/quarter; ₹18 lakh duplicate spend FY 24-25 | ₹18,00,000 |
| 3 | Inventory inaccuracy | 12% record deviation | Emergency buys ₹14.4 lakh premium |
| 4 | Invoice errors | 9% paid with mismatch | ₹5–6 lakh leakage |
| 5 | Missed discounts | 60% of early-payment discounts missed | ₹2.1 lakh |
| 6 | Reconciliation effort | 8 working days × 4 staff monthly | ₹8.1 lakh |
| 7 | Unclaimed vendor credits | Returns not tracked | ₹3.2 lakh |
| 8 | Dead stock | No slow-mover visibility | ₹28 lakh locked capital |

---

## 5. Root-Cause Analysis

```mermaid
flowchart LR
    RC1["No single item/vendor<br/>master data"] --> P["Procurement & inventory<br/>failures"]
    RC2["No system-enforced<br/>approval rules"] --> P
    RC3["Stock updated after the fact,<br/>not at the moment of movement"] --> P
    RC4["No linkage between<br/>PO, receipt and invoice"] --> P
    RC5["Five disconnected<br/>warehouse records"] --> P
```

Every root cause maps to a core SAP MM capability — which is precisely why an ERP (rather than better spreadsheets) was the recommendation. The mapping is made explicit in [As-Is_vs_To-Be.md](As-Is_vs_To-Be.md).

---

## 6. Interview Notes

- **Q: How do you document an As-Is process?** Walk the physical process at the site (follow a real PO from request to payment), interview the doers not just managers, collect artifacts (the actual Excel register, a real GRN), and quantify volumes and failure rates.
- **Q: Why quantify pain points?** Baselines make the business case auditable and make post-go-live success provable. "Procurement is slow" is an opinion; "PR-to-PO averages 6.5 days" is a baseline.
- **Common mistake:** documenting the org chart's official process instead of the workarounds people actually use. The workarounds are where the risk lives.
