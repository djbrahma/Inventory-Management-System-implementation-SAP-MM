# Configuration — Materials Management Core (Master Data & Valuation)

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transport series:** CFG-MM-* (S4DK9000xx)

---

## 1. Purpose

Configuration record for material-master control and MM–FI account determination: material types, number ranges, field selection, material groups, and OBYC. These settings decide *what a material is allowed to be* and *which GL account every movement hits*.

---

## 2. Material Types

- **IMG:** Logistics-General → Material Master → Basic Settings → Material Types → Define Attributes of Material Types | **T-code:** OMS2

| Material Type | Source | Changes Made |
|---|---|---|
| `HAWA` Trading Goods | Standard, adjusted | Views allowed: Basic, Purchasing, MRP, Plant/Storage, Accounting (Sales views prepared, hidden until SD Phase 3); qty/value updating ✔ in valuation area TM* |
| `ERSA` Spare Parts | Standard, adjusted | Same view set; used for service consumables (adapters, cables) |

**Quantity/value updating:** both types update quantity **and** value in all five valuation areas — TechMart owns and values all stock. (No UNBW/NLAG usage in Phase 1; consumables purchased ad hoc are account-assigned K on the PO instead.)

### Account Category Reference

- **IMG:** … → Account Category Reference | HAWA → ACR `0005` → valuation class **3100**; ERSA → ACR `0003` → valuation class **3040** (OMSK: valuation classes checked/confirmed standard).

## 3. Material Number Ranges

- **IMG:** Material Master → Basic Settings → Define Number Ranges for Material Type | **T-code:** MMNR

| Range | From–To | Type | Assigned To |
|---|---|---|---|
| 01 | 100001–199999 | **Internal** | HAWA, ERSA |

- **Why internal:** system-assigned IDs kill the As-Is "creative naming" problem; human-readable identity lives in description + manufacturer part number field.

## 4. Field Selection (Making Governance Enforceable)

- **IMG:** Material Master → Field Selection → Maintain Field Selection for Data Screens | **T-code:** OMS9 (field references per material type/transaction)

| Field | Setting for HAWA/ERSA | Reason |
|---|---|---|
| Material group | **Required** | Spend analytics + PGr routing |
| Base UoM | Required (system) | — |
| Purchasing group (plant) | **Required** | Auto-routing of PRs |
| Valuation class / price control | **Required** | Clean FI determination |
| Manufacturer part number | Optional → used in duplicate check SOP | Governance |
| Old material number | **Display-suppressed** | Prevents legacy-code shadow systems |

## 5. Material Groups

- **IMG:** Logistics-General → Material Master → Settings for Key Fields → Define Material Groups | **T-code:** OMSF
- 12 groups created: LAPT, DESK, MONI, STOR, MEMR, NETW, WEBC, PRNT, KEYB, MOUS, POWR, ACCS (descriptions per [Material Master.md](../05_Master_Data/Material%20Master.md) §2).

## 6. Automatic Account Determination (OBYC) — the MM-FI Heart

- **IMG:** MM → Valuation and Account Assignment → Account Determination → Account Determination Without Wizard → Configure Automatic Postings | **T-code:** OBYC
- **Prereqs:** valuation grouping code TM01 (OMWD); valuation classes 3100/3040; chart YTIN.

| Transaction Key | Meaning | Val. Class | GL Account | Account Name |
|---|---|---|---|---|
| **BSX** | Inventory posting (stock) | 3100 | 1310000 | Stock — Trading Goods |
| **BSX** | | 3040 | 1340000 | Stock — Spare Parts |
| **WRX** | GR/IR clearing | (all) | 2151000 | GR/IR Clearing — Goods |
| **GBB-BSA** | Initial stock entry (561) | 3100/3040 | 3900000 | Initial Stock Offset |
| **GBB-VBR** | Consumption (201 to cost center) | 3100/3040 | 5410000 | Internal Consumption |
| **GBB-INV** | PI gains/losses (701/702) | 3100/3040 | 5420000 / 5420100 | Inventory Differences |
| **GBB-ZOB** | GR without PO (501 — blocked by policy, account kept for safety) | all | 5430000 | Misc. Goods Receipts |
| **PRD** | Price differences | 3100/3040 | 5440000 | Purchase Price Differences |
| **UMB** | Revaluation gains/losses | all | 5450000 | Stock Revaluation |
| **FR1** | Freight clearing (FRB1 condition) | all | 2152000 | Freight Clearing |

**Simulation evidence:** OMWB simulation for plant TM20 / material 100001 / movement 101 archived with transport S4DK900067 — shows BSX 1310000 / WRX 2151000 resolution.

### How Determination Resolves (Interview Gold)

```mermaid
flowchart LR
    A["Movement type 101<br/>(value string WE01)"] --> B["Transaction key BSX/WRX"]
    C["Plant TM20 → val. area<br/>→ grouping code TM01"] --> D["OBYC rule:<br/>chart YTIN + grouping + val.class"]
    E["Material 100001<br/>val. class 3100"] --> D
    B --> D
    D --> F["GL: BSX→1310000<br/>WRX→2151000"]
```

## 7. Material Master Defaults & Misc.

| Setting | T-code/IMG | Value |
|---|---|---|
| Screen sequence & order of main/additional screens | OMT3 | Standard 21 sequence retained |
| Units of measure | CUNI | EA, M active; CAR (carton) as alternative unit where used |
| Industry sectors | OMS3 | `M` Mechanical/Trade default |
| Material master mandatory plant data check | OMSA-series | Maintenance statuses aligned to view set |

## 8. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Editing standard material types directly without documenting | Upgrade comparison pain | Changes minimal + recorded here; copies (ZHAW) rejected as unnecessary |
| OBYC maintained per plant (no grouping code) | 5× account entries, drift between plants | OMWD grouping first — single rule set |
| Missing GBB modifier accounts | Movement fails at posting with M8/KI errors in production | OMWB simulation for every movement type in scope during unit test (TC-CFG-003) |
| Allowing external material numbers "temporarily" | Legacy naming chaos returns | Internal-only range; exceptions refused |

## 9. Interview Q&A

**Q: Walk through what happens in OBYC when a GR posts.**
Movement 101 → value string WE01 → transaction keys BSX (stock side) and WRX (clearing side). System reads chart of accounts + valuation grouping code + valuation class → GL accounts. §6 diagram is the answer drawn.

**Q: Difference between valuation class and material type?**
Material type controls behavior (views, number range, qty/value updating, screens). Valuation class controls only FI account determination and is assigned in Accounting 1, restricted by the material type's account category reference.

**Q: Why does TechMart post GBB-VBR on movement 201?**
201 is a goods issue to a cost center: stock (BSX) credits, consumption expense (GBB with modifier VBR) debits, cost center from the document is charged.
