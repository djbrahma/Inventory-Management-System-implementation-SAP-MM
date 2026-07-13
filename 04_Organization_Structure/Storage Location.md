# Storage Locations

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Config reference:** [06_Configuration/Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md)

---

## 1. What Is a Storage Location?

A **storage location** (SLoc, German: *Lagerort*) is a physical or logical subdivision of a plant where stock **quantities** are tracked. Key properties:

- Stock is managed **by quantity** per SLoc; **valuation stays at plant level** (all SLocs of a plant share the material's MAP).
- Goods movements always specify plant + storage location.
- Storage locations enable operational separation (receiving vs. dispatch vs. returns) without the complexity of a warehouse-management system.

Storage locations are the right tool **below** the plant and **above** bin management (WM/EWM — Phase 2).

---

## 2. TechMart's Storage Location Model

The same five-SLoc template is deployed at **every plant** — deliberate standardization so staff transferring between sites need no retraining and reports aggregate cleanly.

| SLoc | Name | Purpose | Typical Movements |
|---|---|---|---|
| `MW01` | Main Warehouse | Bulk storage; default receiving location for vendor GRs | 101 (GR), 311 (to FG01/DS01), 561 (opening load) |
| `FG01` | Finished Goods | Sale-ready, picked/kitted stock staged for customer orders | 311 (from MW01), issue to dispatch |
| `RT01` | Returns Warehouse | Customer returns & vendor-return staging; quarantine area | 122 (return to vendor), 311, blocked-stock postings |
| `SP01` | Spare Parts | Components & service parts (ERSA materials): adapters, batteries, cables | 101, 201 (issue to service cost center) |
| `DS01` | Dispatch Area | Outbound staging; goods leave the books from here | 311 (from FG01), goods issue |

Full 25-combination matrix (5 plants × 5 SLocs) is configured; naming identical across plants.

### Physical Flow Within a Plant

```mermaid
flowchart LR
    V["Vendor delivery"] -->|"MIGO 101"| MW01["MW01<br/>Main Warehouse"]
    MW01 -->|"311"| FG01["FG01<br/>Finished Goods"]
    FG01 -->|"311"| DS01["DS01<br/>Dispatch Area"]
    DS01 -->|"Goods issue<br/>(challan ref.)"| C["Customer"]
    C -->|"customer return"| RT01["RT01<br/>Returns"]
    RT01 -->|"122 return<br/>to vendor"| V2["Vendor"]
    RT01 -->|"restock 311<br/>after inspection"| MW01
    MW01 -->|"101 (ERSA)"| SP01["SP01<br/>Spare Parts"]
    SP01 -->|"201 to cost center"| SVC["Service team"]
```

---

## 3. Configuration & Control Settings

| Setting | Value | Where |
|---|---|---|
| Define storage locations | 25 combinations | OX09 (per plant) |
| Default receiving SLoc on PO | MW01 proposed via material master (MARC-LGPRO logic n/a for HAWA; entered on PO item, defaulted by info record/user parameter) | — |
| Automatic SLoc creation at GR | **Off** — SLoc must exist before posting | OMB2/OMB3 |
| Negative stocks | **Not allowed** at any SLoc | OMJ1 |
| Physical inventory | Allowed at every SLoc; cycle counting active in MW01/FG01/SP01 | MICN/OMCO |
| Storage-location MRP | Not used (SLoc stock included in plant MRP; RT01 stock **excluded** via SLoc MRP indicator) | MARC/MARD view |

**Design detail worth noting:** `RT01` is excluded from MRP availability (MRP indicator "exclude storage location stock") so that un-inspected returns don't suppress replenishment of sellable stock — a subtle setting that fixed a real As-Is problem where returned defective units masked shortages.

---

## 4. Stock Types at Each Storage Location

Every SLoc can hold stock in three states — a core MM concept:

| Stock Type | Meaning | TechMart Usage |
|---|---|---|
| **Unrestricted** | Freely usable | Normal sellable stock (MW01, FG01, DS01, SP01) |
| **Quality Inspection** | Held for checking; not available | Used procedurally in RT01 for customer returns pending inspection |
| **Blocked** | Rejected/damaged; unavailable | Transit-damage cases pending vendor claim in RT01 |

Movements between stock types (e.g., 344 unrestricted→blocked) are part of the returns procedure in the [User Manual](../10_Project_Documents/User%20Manual.md).

---

## 5. Example: Stock Overview After the Golden-Thread GR

`MMBE` for material 100001 (Dell Latitude 5440), after GR of PO 4500000123:

| Org Level | Unrestricted | In QI | Blocked | In Transit |
|---|---|---|---|---|
| Company TM01 (total) | 74 EA | 0 | 1 EA | 5 EA |
| Plant TM10 | 22 EA | 0 | 0 | — |
| · TM10/MW01 | 18 EA | 0 | 0 | |
| · TM10/FG01 | 4 EA | 0 | 0 | |
| Plant TM20 | 31 EA | 0 | 1 EA | — |
| · TM20/MW01 | 27 EA | 0 | 0 | |
| · TM20/FG01 | 4 EA | 0 | 0 | |
| · TM20/RT01 | 0 | 0 | 1 EA | |
| Plant TM30 | 12 EA | — | — | 5 EA (STO from TM20) |
| Plant TM40 | 5 EA | 0 | 0 | |
| Plant TM50 | 4 EA | 0 | 0 | |

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Creating a storage location per rack/shelf | SLoc sprawl; users pick wrong ones; that granularity belongs to WM bins | Keep SLocs functional (receive/store/stage/return), not spatial |
| Different SLoc codes per plant for the same function | Reports need mapping tables; training per site | One standard template across plants |
| Allowing negative stocks "to keep work moving" | Corrupted stock integrity, audit findings | Fix process timing instead; negatives off |
| Valuating stock differently per SLoc (expecting it) | Impossible — valuation is at plant level | If value separation is needed, that's a plant or split-valuation discussion |

---

## 7. Interview Q&A

**Q: Is stock valued at storage-location level?**
No — quantity only. Value (MAP × total plant quantity) exists at the valuation area = plant. MB52 shows SLoc lines valued by allocating the plant MAP.

**Q: How do you move stock between storage locations, and is FI touched?**
Movement type 311 (one-step) via MIGO. **No accounting document** is created — same plant, same valuation, so value doesn't move, only quantity location.

**Q: When would you introduce WM/EWM instead of more storage locations?**
When you need bin-level put-away/picking strategies, RF-guided work, or wave picking. TechMart's Phase-2 trigger: Bhubaneswar exceeding ~600 daily pick lines.
