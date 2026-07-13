# Configuration — Enterprise Structure

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**System/Client:** S4D.100 (golden config) → transported to S4Q.200 → S4P.300
**Transport series:** S4DK9000xx (CFG-ES-*)

---

## 1. Purpose

Step-by-step record of the enterprise-structure configuration — the foundation every other setting depends on. Format per item: IMG path, transaction, entries made, and rationale. This file is the auditable answer to "show me exactly what you configured."

> **IMG root:** `SPRO → SAP Reference IMG → Enterprise Structure`

---

## 2. Definition Steps

### 2.1 Define Company (Consolidation Unit)

- **IMG:** Enterprise Structure → Definition → Financial Accounting → Define company
- **Entry:** Company `TMGROUP` — TechMart Group, Bhubaneswar, IN, INR
- **Why:** future-proofing for group consolidation; costs nothing now.

### 2.2 Define Company Code

- **IMG:** … → Financial Accounting → Edit, Copy, Delete, Check Company Code | **T-code:** OX02
- **Method:** copied from template `0001`, then edited (copying brings dependent FI settings safely).

| Field | Value |
|---|---|
| Company Code | TM01 |
| Name | TechMart Pvt Ltd |
| City / Country | Bhubaneswar / IN |
| Currency / Language | INR / EN |

- **Related FI-workstream settings (recorded for completeness):** fiscal year variant V3 (OB29/OB37), posting period variant TM01 (OBBO/OBBP), chart of accounts YTIN (OB13/OB62).

### 2.3 Define Valuation Level ⚠️ (irreversible)

- **IMG:** Enterprise Structure → Definition → Logistics-General → Define valuation level | **T-code:** OX14
- **Entry:** Valuation level = **Plant**
- **Why:** per-plant moving average price and plant-level margin analysis; standard for multi-site logistics. *Set before any material master exists — practically irreversible afterwards.*

### 2.4 Define Plants

- **IMG:** … → Logistics-General → Define, copy, delete, check plant | **T-code:** OX10 (copied from reference plant, then addresses edited)

| Plant | Name | City | Factory Calendar |
|---|---|---|---|
| TM10 | TechMart Bhubaneswar | Bhubaneswar | Z1 (IN + Odisha holidays) |
| TM20 | TechMart Bengaluru | Bengaluru | Z2 (IN + Karnataka holidays) |
| TM30 | TechMart Hyderabad | Hyderabad | Z3 (IN + Telangana holidays) |
| TM40 | TechMart Pune | Pune | Z4 (IN + Maharashtra holidays) |
| TM50 | TechMart Kolkata | Kolkata | Z5 (IN + West Bengal holidays) |

- Custom calendars Z1–Z5 defined in SCAL (regional holidays affect MRP delivery scheduling).

### 2.5 Define Storage Locations

- **IMG:** Enterprise Structure → Definition → Materials Management → Maintain storage location | **T-code:** OX09
- **Entries:** for **each** plant TM10–TM50: `MW01` Main Warehouse, `FG01` Finished Goods, `RT01` Returns Warehouse, `SP01` Spare Parts, `DS01` Dispatch Area (25 total; identical template — training portability and clean reporting).

### 2.6 Define Purchasing Organizations

- **IMG:** … → Materials Management → Maintain purchasing organization | **T-code:** OX08

| POrg | Description |
|---|---|
| TMCP | TechMart Central Procurement |
| TMEP | TechMart East Zone Procurement |
| TMSP | TechMart South Zone Procurement |

### 2.7 Define Purchasing Groups

- **IMG:** Materials Management → Purchasing → Create Purchasing Groups | **T-code:** OME4 *(note: PGr definition sits under MM-Purchasing IMG, not Enterprise Structure — a favorite interview trap)*

| PGr | Description | Phone | Email |
|---|---|---|---|
| T01 | Hardware Team | +91 674 298 1101 | hardware.proc@techmart.example |
| T02 | Networking Team | +91 674 298 1102 | network.proc@techmart.example |
| T03 | Office Equipment Team | +91 674 298 1103 | office.proc@techmart.example |

---

## 3. Assignment Steps

### 3.1 Assign Company Code to Company
- **IMG:** Enterprise Structure → Assignment → Financial Accounting | TM01 → TMGROUP

### 3.2 Assign Plants to Company Code
- **T-code:** OX18 | TM10, TM20, TM30, TM40, TM50 → **TM01**

### 3.3 Assign Purchasing Organizations to Company Code
- **T-code:** OX01 | TMCP, TMEP, TMSP → **TM01** (company-specific POrgs)

### 3.4 Assign Purchasing Organizations to Plants
- **IMG:** … Assignment → Materials Management → Assign purchasing organization to plant

| POrg | Plants |
|---|---|
| TMCP | TM10, TM20, TM30, TM40, TM50 |
| TMEP | TM10, TM50 |
| TMSP | TM20, TM30 |

### 3.5 Consistency Check
- **IMG:** Enterprise Structure → Consistency Check — run clean (no unassigned units) before transport release. Evidence archived with transport S4DK900021.

---

## 4. Follow-On Structural Settings (MM-Critical)

| Setting | T-code | Entry | Why |
|---|---|---|---|
| Grouping valuation areas | OMWD | All five plants → valuation grouping code `TM01` | One OBYC account set for all plants — 5× less account maintenance |
| Initialize MM period | OMSY / MMPI | TM01 → 2026 period 01 (April) at cutover | Enables goods movements; aligned to V3 fiscal start |
| Plant parameters (inventory mgmt) | OMJJ-related plant params | Created per plant (copy reference) | Prerequisite for movement-type behavior per plant |
| MRP activation per plant | OMDU | All plants activated | Prerequisite for MRP Live |
| Business place (GST) per plant | India localization IMG | 1 GSTIN per state/plant | Statutory tax determination |

---

## 5. Configuration Sequence Dependency

```mermaid
flowchart LR
    A["OX14 Valuation level<br/>(FIRST — irreversible)"] --> B["OX02 Company code"]
    B --> C["OX10 Plants"]
    C --> D["OX09 Storage locations"]
    B --> E["OX08 Purchasing orgs"]
    C --> F["OX18 Plant→CoCd"]
    E --> G["OX01 POrg→CoCd"]
    F --> H["POrg→Plant assignment"]
    G --> H
    D --> I["OMWD valuation grouping"]
    I --> J["OBYC account determination<br/>(see MM Configuration doc)"]
    H --> K["OMSY period init →<br/>master data → transactions"]
```

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Defining plants before the valuation-level decision | Conversion project if wrong level chosen | OX14 first, documented sign-off |
| Creating org units by "New Entries" instead of copy | Missing dependent table entries → obscure downstream errors | Always copy from SAP reference units (0001) |
| Skipping the consistency check | Broken assignments surface later as cryptic PO errors | Check before every enterprise-structure transport |
| Hard-coding org units in custom code | Breaks when structure grows (plant TM60) | All 8 WRICEF objects reviewed for org-unit parameterization |

---

## 7. Interview Q&A

**Q: In what order do you configure enterprise structure and why?**
Valuation level → company code → plants → storage locations → POrgs → assignments → consistency check. Valuation level first because it's effectively irreversible; assignments last because they need both sides defined.

**Q: Why copy company code 0001 instead of creating fresh?**
Copying replicates ~200 dependent entries (posting variants, field status, etc.) consistently; creating fresh leaves orphan gaps that surface as runtime errors weeks later.

**Q: Where are purchasing groups assigned in the enterprise structure?**
Nowhere — they're defined under Purchasing IMG (OME4) and are free-standing. Interviewers use this to separate memorized answers from understood ones.
