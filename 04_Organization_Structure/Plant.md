# Plants — TM10 to TM50

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Config reference:** [06_Configuration/Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md)

---

## 1. What Is a Plant?

A **plant** (German: *Werk*) is the central organizational unit of logistics in SAP. It is a place where **materials are stocked, valuated, and planned**. In MM the plant is:

- the level at which **stock quantity and value** are managed (valuation area = plant at TechMart),
- the level at which **MRP** runs and reorder points are defined,
- the delivering/receiving location on purchase orders and stock transfers,
- the holder of GST registration (business place) in Indian localization.

A plant is **not necessarily a factory** — for a distribution company like TechMart, every regional **warehouse** is a plant.

---

## 2. TechMart's Five Plants

| Plant | Name | Address | Zone | GSTIN (State) | Role in Network |
|---|---|---|---|---|---|
| `TM10` | TechMart Bhubaneswar (HQ) | Plot 45, Mancheswar Industrial Estate, Bhubaneswar, Odisha 751010 | East | 21AABCT1234E1Z5 (OD) | HQ warehouse; national buffer stock; central receiving for east; spare-parts hub |
| `TM20` | TechMart Bengaluru | 118/2, Peenya Industrial Area Phase II, Bengaluru, Karnataka 560058 | South | 29AABCT1234E1Z9 (KA) | Largest volume plant; corporate-client fulfilment |
| `TM30` | TechMart Hyderabad | Survey 67, Kukatpally Industrial Zone, Hyderabad, Telangana 500072 | South | 36AABCT1234E1ZC (TS) | South-central distribution; education-sector orders |
| `TM40` | TechMart Pune | Gat 220, Chakan MIDC Phase I, Pune, Maharashtra 410501 | West | 27AABCT1234E1Z2 (MH) | West-zone distribution |
| `TM50` | TechMart Kolkata | 14 Taratala Road, Kolkata, West Bengal 700088 | East | 19AABCT1234E1Z1 (WB) | East-zone retail/wholesale supply |

*(GSTINs are syntactically valid-format sample values for the case study.)*

### Volumetrics per Plant (Explore-phase baseline)

| Plant | Monthly Goods Movements | Avg. Stock Value | Staff (system users) | POs/month |
|---|---|---|---|---|
| TM10 | ~320 | ₹2.9 Cr | 12 | ~120 |
| TM20 | ~290 | ₹2.4 Cr | 9 | ~95 |
| TM30 | ~200 | ₹1.6 Cr | 8 | ~60 |
| TM40 | ~150 | ₹1.1 Cr | 6 | ~40 |
| TM50 | ~140 | ₹1.0 Cr | 6 | ~35 |

---

## 3. Plant Assignments

```mermaid
flowchart TB
    CC["Company Code TM01"]
    CC --> TM10["TM10 Bhubaneswar"]
    CC --> TM20["TM20 Bengaluru"]
    CC --> TM30["TM30 Hyderabad"]
    CC --> TM40["TM40 Pune"]
    CC --> TM50["TM50 Kolkata"]

    TMCP["POrg TMCP (Central)"] -.-> TM10 & TM20 & TM30 & TM40 & TM50
    TMEP["POrg TMEP (East)"] -.-> TM10 & TM50
    TMSP["POrg TMSP (South)"] -.-> TM20 & TM30
```

| Assignment | Config Transaction | Values |
|---|---|---|
| Plant → Company Code | OX18 | All five → TM01 |
| POrg → Plant | OMKI (assign POrg to plant) | TMCP → all; TMEP → TM10, TM50; TMSP → TM20, TM30 |
| Plant → Business Place (GST) | Indian localization | 1:1 per state |
| Factory calendar | Plant detail (OX10) | `IN` India calendar, plant-specific holidays (e.g., TM10 Rath Yatra, TM50 Durga Puja block) |

**Note:** TM40 Pune is served by TMCP only — west-zone volume doesn't yet justify a zonal purchasing organization; this is revisited annually.

---

## 4. Plant-Level Master Data & Control

Data maintained **per plant** in the material master (table `MARC`):

| Data | View | Example (Material 100001 @ TM20) |
|---|---|---|
| MRP type, reorder point, safety stock | MRP 1/2 | VB, 15 EA, 5 EA |
| Lot size, maximum stock | MRP 1 | HB, 31 EA |
| Planned delivery time | MRP 2 | 14 days |
| Purchasing group | Purchasing | T01 |
| Availability check group | MRP 3 | 01 (daily requirements) |
| Moving average price & stock value | Accounting 1 (`MBEW` per valuation area) | ₹64,822 / ₹9,72,330 |

This is why "extending a material to a plant" is a real activity: material 100001 exists once globally (`MARA`) but has five potential `MARC` records with different reorder points reflecting local demand.

---

## 5. Inter-Plant Relationships (Stock Transport)

```mermaid
flowchart LR
    TM10["TM10 Bhubaneswar<br/>national buffer"] -- "STO (UB)<br/>2-step 351→101" --> TM50["TM50 Kolkata"]
    TM10 -- "STO" --> TM20["TM20 Bengaluru"]
    TM20 -- "STO" --> TM30["TM30 Hyderabad"]
    TM10 -- "STO" --> TM40["TM40 Pune"]
```

Replenishment logic: OEM vendors deliver bulk to TM10 (east) or TM20 (south) under central contracts; regional plants replenish via stock transport orders. In-transit stock is visible via MB5T — closing the As-Is "invisible transfer" gap.

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Modeling warehouses as storage locations of one plant | One MAP and one MRP area for the whole country; no in-transit visibility; single GSTIN conflict | Warehouse with own P&L relevance, planning, and GST registration ⇒ plant |
| Copying plant TM10 settings blindly to new plants | Wrong calendars/GST data | Copy from reference plant, then verify address, calendar, business place |
| Forgetting to extend materials to a new plant | "Material not maintained in plant" errors on PO/GR | Plant-extension checklist in master data governance |
| One factory calendar nationwide | MRP schedules deliveries on regional holidays | Plant-specific holiday calendars |

---

## 7. Interview Q&A

**Q: What is the difference between plant and storage location?**
Plant = valuation + planning unit (quantity *and* value, MRP). Storage location = physical subdivision within a plant for quantity only (no separate valuation, no MRP by default). See [Storage Location.md](Storage%20Location.md).

**Q: Why is valuation at plant level important for TechMart?**
Freight and local costs differ by region; MAP per plant keeps each warehouse's stock value honest and enables plant-level margin analysis.

**Q: Can a plant belong to two company codes?**
No. A plant is assigned to exactly one company code. (A purchasing org, in contrast, can be cross-company.)

**Q: How does GST fit the plant concept?**
In Indian localization each state registration (GSTIN) maps to a business place tied to the plant; tax determination on POs/invoices uses the plant's region.
