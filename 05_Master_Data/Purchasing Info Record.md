# Purchasing Info Records

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transactions:** ME11 (create), ME12 (change), ME13 (display), ME1M (by material), ME1L (by vendor)
**Machine-readable extract:** [Sample Master Data/purchasing_info_records.csv](Sample%20Master%20Data/purchasing_info_records.csv)

---

## 1. What Is a Purchasing Info Record?

A purchasing info record (PIR) links **one material to one vendor** at purchasing-organization (and optionally plant) level, storing the negotiated purchasing relationship: price, conditions, delivery time, tolerances, and texts. It is the reason a TechMart buyer never types a price into a PO.

| Aspect | Detail |
|---|---|
| Key | Vendor + Material + POrg (+ Plant) — info category **Standard** |
| Tables | `EINA` (general: vendor+material), `EINE` (POrg data: price, conditions) |
| Number range | 5300000000–5399999999 (internal) |
| Price basis | Condition records (PB00 gross, RA01 discounts, FRB1 freight) with validity periods |
| Feeds | PO price determination, PR valuation, source determination, ME59N auto-PO |

---

## 2. TechMart's PIR Policy

1. **Mandatory for every repeat-purchase material–vendor pair** — 58 PIRs live at go-live (the CSV extract lists all).
2. Prices maintained **net of GST** (tax via tax code at PO/invoice), validity-dated, updated only from a signed vendor quotation or rate contract.
3. **"No info record, no auto-source":** ME59N conversion only works where PIR + source list exist — deliberate control.
4. `InfoUpdate` flag on PO items is **off** — POs must not silently overwrite negotiated PIR prices; price changes go through ME12 with the quotation reference in the header text.
5. Quarterly price review per vendor; ME1L printout is the input to negotiation meetings.

---

## 3. Specimen Info Record (Golden Thread)

**PIR 5300000012 — Vendor 200001 Dell India + Material 100001 Latitude 5440 + POrg TMCP + Plant TM20**

### General Data (EINA)
| Field | Value |
|---|---|
| Vendor material number | LAT5440-IN-16512 |
| Reminder/expediting | 3 / 7 / 12 days (dunning of overdue confirmations) |
| Order unit | EA |
| Origin | IN |

### Purchasing Org Data 1 (EINE)
| Field | Value |
|---|---|
| Net price | ₹65,000.00 / 1 EA |
| Price valid | 01.02.2026 – 31.07.2026 |
| Planned delivery time | 14 days |
| Standard quantity | 10 EA |
| Minimum quantity | 5 EA |
| Under/over-delivery tolerance | 0% / 5% |
| Tax code | J5 (GST 18% input, deductible) |
| Incoterms | CIP Bengaluru |

### Conditions (validity 01.02.2026–31.07.2026)
| Condition | Description | Value |
|---|---|---|
| PB00 | Gross price | ₹66,500.00 |
| RA01 | Volume discount | −2.26% (₹1,500) |
| **Effective net** | | **₹65,000.00** |
| FRB1 | Freight | ₹0 (CIP — vendor pays) |

### Price History Snapshot (order price history in PIR)
| Date | PO | Price |
|---|---|---|
| 04.02.2026 | 4500000031 | ₹66,200 |
| 18.02.2026 | 4500000067 | ₹65,000 (renegotiated) |
| 04.03.2026 | 4500000123 | ₹65,000 |

---

## 4. How the PIR Enters Price Determination

```mermaid
flowchart LR
    A["PO item entered<br/>(vendor + material + POrg + plant)"] --> B{"Valid PIR<br/>conditions?"}
    B -- "Yes" --> C["Adopt PIR conditions<br/>PB00/RA01 → net price"]
    B -- "Expired conditions" --> D{"Last PO<br/>price exists?"}
    D -- "Yes" --> E["Propose last PO price<br/>(warning issued)"]
    D -- "No" --> F["Buyer must enter price manually<br/>(logged for review)"]
    C --> G["Buyer may NOT change price<br/>below tolerance without<br/>quotation ref. (process rule)"]
```

Post-go-live measurement: **97.3% of PO lines priced straight from valid PIR conditions** (the price-compliance KPI in [Success Metrics](../01_Project_Overview/Success%20Metrics.md)).

---

## 5. PIR vs. Contract vs. Source List (Disambiguation)

| Object | What It Stores | When TechMart Uses It |
|---|---|---|
| **Info record** | The relationship + current price/conditions per vendor-material | Always (baseline for all repeat buys) |
| **Contract (ME31K)** | A commitment: target qty/value with release orders against it | Phase 2 — planned for Dell/HP annual volume deals |
| **Scheduling agreement** | Delivery schedule lines against one document | Not used (volumes don't justify) |
| **Source list (ME01)** | Which vendor(s) are allowed/fixed per material+plant+period | A-class brand-authorized items |

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Letting InfoUpdate write PO prices back to PIR | Negotiated price silently replaced by a one-off expedite premium | InfoUpdate off; ME12 changes only with quotation reference |
| No validity dates on conditions | Stale prices adopted forever | Validity aligned to quotation period; expiry report ME1E-style check quarterly |
| PIR at POrg level only (no plant) when freight differs by region | Wrong landed cost at distant plants | Plant-specific EINE where conditions genuinely differ (used for TM50 freight-inclusive items) |
| Deleting PIRs to "clean up" | Loses order price history used in negotiations | Flag for deletion instead; history retained |

---

## 7. Interview Q&A

**Q: What are the info record categories?**
Standard, subcontracting, pipeline, consignment. TechMart uses Standard only (others out of scope).

**Q: Price priority on a PO?**
Manually entered condition > valid PIR conditions > last PO price (if proposed) — and if nothing exists, the buyer must type a price. Governance decides how free that manual entry is.

**Q: EINA vs. EINE?**
EINA is client-level general data for the vendor-material pair (one record); EINE is the POrg/plant-level purchasing data (price, delivery time) — one EINA can have several EINE children (e.g., TMCP and TMEP with different freight).

**Q: How do PIRs support source determination?**
ME57/automatic sourcing reads valid PIRs (and source lists/quota) to propose vendors for a PR. A PR with a unique valid fixed source converts touchlessly via ME59N.
