# Configuration — Purchasing

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transport series:** CFG-PUR-* (S4DK9000xx)

---

## 1. Purpose

Configuration record for purchasing documents: document types, number ranges, screen/field control, tolerances, texts, output, and default parameters. (Release strategy has its own document: [Release Strategy.md](Release%20Strategy.md).)

> **IMG root:** `Materials Management → Purchasing`

---

## 2. Document Types & Number Ranges

### 2.1 Purchase Requisition

- **IMG:** Purchasing → Purchase Requisition → Define Number Ranges / Define Document Types

| Doc Type | Usage | Number Range | Interval | Internal |
|---|---|---|---|---|
| `NB` Standard PR | All requisitions (manual + MRP) | 01 | 0010000000–0019999999 | ✔ |

- Item interval 10; overall-release flag **off** (item-wise release chosen — mixed-value PRs release per item).
- Field selection key NBB: delivery date, plant, material **required**; account assignment fields per category.

### 2.2 Purchase Order

- **IMG:** Purchasing → Purchase Order → Define Number Ranges / Define Document Types

| Doc Type | Usage | Number Range | Interval | Internal |
|---|---|---|---|---|
| `NB` Standard PO | Vendor purchases | 45 | 4500000000–4599999999 | ✔ |
| `UB` Stock Transport Order | Inter-plant transfers | 46 | 4600000000–4699999999 | ✔ |

- Linkage: PR type NB → allowed follow-on PO types NB/UB (item category blank/U).
- **UB specifics:** supplying plant instead of vendor; two-step movement 351→101; delivery costs (freight FRB1) allowed.

### 2.3 Screen/Field Control per Document Type

| Field | NB PO Setting | Why |
|---|---|---|
| Payment terms | Display (from vendor) | Buyers must not trade terms away |
| Price/conditions | Optional entry but monitored | Manual price entry logged; PIR expected |
| GR-based IV flag | Defaulted X from vendor LFM1 | 3-way match backbone |
| "Unlimited over-delivery" | **Suppressed** | Tolerance discipline |
| Acknowledgment required | Optional, set for OEM vendors | Confirmation tracking |

---

## 3. Purchase Order Tolerances

- **IMG:** Purchasing → Purchase Order → Set Tolerance Limits for Price Variance | **Keys PE/SE**

| Key | Check | Limit | Effect |
|---|---|---|---|
| PE | PO price vs. info record/valuation price | Warning at ±10% | Catches fat-finger prices at PO entry |
| SE | Maximum cash discount | 5% | Guards terms integrity |

**Delivery tolerances** live on the PO item (defaulted from PIR: under 0% / over 5%) — enforced at MIGO, tested in TC-GR-003.

---

## 4. Texts, Output & Forms

### 4.1 Text Types & Copying
- Header text "Delivery instructions" + item text "Warranty terms"; copying rules: PIR item text → PO item (editable).

### 4.2 Output (BRF+ Output Management, S/4 style)

| Aspect | Setting |
|---|---|
| Output type | PURCHASE_ORDER / PO_MAIL |
| Determination | BRF+ decision table: doc type NB + released → channel EMAIL |
| Receiver | Vendor BP order email (see vendors.csv) |
| Form | Custom Adobe Form `ZMM_PO_FORM_TM` (WRICEF F-01): TechMart logo, GSTIN block per plant, INR amounts in words, T&C annex |
| Fallback | PRINT channel at plant office printer |
| Archive | Copy to attachment service (GOS) automatically |

**Hypercare note:** the only Sev-1 of the project (go-live day 2) was SCOT SMTP node misconfiguration in PRD — emails queued unsent; fixed in 4 hours; postmortem added an output smoke test to the cutover checklist.

---

## 5. Purchasing Value Keys & Vendor Defaults

- **IMG:** Purchasing → Material Master → Define Purchasing Value Keys | Key `TM1`: reminder 3/7/12 days, over-delivery 5%, under 0%, order ack required — assigned in material Purchasing view, defaulted into PIRs/POs.
- Vendor master defaults (LFM1): GR-based IV ✔, ack required for OEMs, minimum PO value warning (₹50,000 OEM / ₹10,000 components).

---

## 6. Source Determination & Auto-PO Settings

| Setting | Where | Value |
|---|---|---|
| Source list requirement per plant | IMG: Source List → Define at plant level | **Off globally**; controlled per material (Purchasing view flag) — surgical, not blanket |
| Automatic PO from PR (ME59N) | Material master AutoPO ✔ + vendor AutoPO ✔ + valid PIR + fixed source | Enabled for 12 A-class SKUs (Dell/HP/Logitech/Kingston) |
| ME59N batch job | Daily 07:30 per POrg TMCP | Converts sourced, released PRs; log reviewed by buyers |

---

## 7. Parameter Defaults for Users (Ease + Control)

| Parameter ID | Value | Users |
|---|---|---|
| EKO (POrg) | TMCP/TMEP/TMSP | Per buyer team |
| EKG (PGr) | T01/T02/T03 | Per buyer team |
| WRK (Plant) | User's plant | All plant users |
| LAG (SLoc) | MW01 | Storekeepers |

---

## 8. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| External PO number ranges "so numbers match the old register" | Perpetuates the Excel register; collision risk | Internal only; legacy cross-reference kept in header text during transition |
| One document type for POs and STOs | UB-specific logic (supplying plant, no vendor) forced into NB via user exits | Standard NB/UB split |
| Turning on source-list requirement plant-wide day 1 | Every C-item purchase blocks on missing source lists | Per-material flag, A-class first |
| No PO output fallback channel | Single email failure stops vendor communication (see Sev-1) | EMAIL + PRINT fallback + output monitor in daily ops |

---

## 9. Interview Q&A

**Q: What controls whether a PR can be converted to a PO of a given type?**
The PR–PO document type linkage config plus item category compatibility; release status (fully released); and authorization M_BEST_BSA for the doc type.

**Q: How does automatic PO creation work end-to-end?**
MRP creates PR with source (source list MRP indicator) → PR auto-released or released via strategy → ME59N job selects PRs flagged for auto-PO where material+vendor allow it and a valid PIR supplies price → PO created, released (if below release threshold), output sent. Human touch: zero for stable SKUs.

**Q: PE tolerance vs. invoice tolerance PP — difference?**
PE guards the **PO price vs. expected price** at order entry (buyer error). PP guards **invoice price vs. PO price** at MIRO (vendor billing error). Different failure modes, different documents.
