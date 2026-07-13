# Organization Structure — Complete Diagrams

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Companion files:** [Company Code](Company%20Code.md) · [Plant](Plant.md) · [Storage Location](Storage%20Location.md) · [Purchasing Organization](Purchasing%20Organization.md) · [Purchasing Group](Purchasing%20Group.md)

---

## 1. Purpose

One-page visual reference of the complete SAP organizational structure — the diagram every interviewer asks you to draw first. Print-friendly, used on slide 5 of the [project presentation](../11_Presentation/Presentation%20Outline.md).

---

## 2. Master Hierarchy (Full Structure)

```mermaid
flowchart TB
    CLIENT["🌐 Client 300 — S4P Production"]
    CC["🏢 Company Code TM01<br/>TechMart Pvt Ltd<br/>INR · Fiscal V3 (Apr–Mar) · CoA YTIN"]

    CLIENT --> CC

    CC --> TM10["🏭 Plant TM10<br/>Bhubaneswar (HQ)"]
    CC --> TM20["🏭 Plant TM20<br/>Bengaluru"]
    CC --> TM30["🏭 Plant TM30<br/>Hyderabad"]
    CC --> TM40["🏭 Plant TM40<br/>Pune"]
    CC --> TM50["🏭 Plant TM50<br/>Kolkata"]

    TM10 --> S1["📦 MW01 · FG01 · RT01 · SP01 · DS01"]
    TM20 --> S2["📦 MW01 · FG01 · RT01 · SP01 · DS01"]
    TM30 --> S3["📦 MW01 · FG01 · RT01 · SP01 · DS01"]
    TM40 --> S4["📦 MW01 · FG01 · RT01 · SP01 · DS01"]
    TM50 --> S5["📦 MW01 · FG01 · RT01 · SP01 · DS01"]
```

---

## 3. Purchasing Structure Overlay

```mermaid
flowchart TB
    subgraph ORGS["Purchasing Organizations (negotiation & legal responsibility)"]
        TMCP["🛒 TMCP — Central Procurement<br/>national OEM contracts · all plants"]
        TMEP["🛒 TMEP — East Zone<br/>regional buys · TM10 + TM50"]
        TMSP["🛒 TMSP — South Zone<br/>regional buys · TM20 + TM30"]
    end

    subgraph GRPS["Purchasing Groups (operational buyer teams — category-based)"]
        T01["👥 T01 Hardware Team<br/>laptops · desktops · monitors · storage · memory"]
        T02["👥 T02 Networking Team<br/>routers · switches · conferencing"]
        T03["👥 T03 Office Equipment Team<br/>printers · peripherals · UPS · accessories"]
    end

    CC["Company Code TM01"]
    TMCP & TMEP & TMSP --> CC

    TMCP -.-> TM10["TM10"] & TM20["TM20"] & TM30["TM30"] & TM40["TM40"] & TM50["TM50"]
    TMEP -.-> TM10 & TM50
    TMSP -.-> TM20 & TM30

    GRPS ~~~ ORGS
```

*Purchasing groups are deliberately drawn unattached — they are free-standing (table T024) and combine with any POrg on a document.*

---

## 4. Geographic View

```mermaid
flowchart TB
    subgraph EAST["East Zone (POrg TMEP + TMCP)"]
        TM10["TM10 Bhubaneswar<br/>HQ + national buffer<br/>GSTIN: OD"]
        TM50["TM50 Kolkata<br/>GSTIN: WB"]
    end
    subgraph SOUTH["South Zone (POrg TMSP + TMCP)"]
        TM20["TM20 Bengaluru<br/>largest volume<br/>GSTIN: KA"]
        TM30["TM30 Hyderabad<br/>GSTIN: TS"]
    end
    subgraph WEST["West Zone (TMCP only)"]
        TM40["TM40 Pune<br/>GSTIN: MH"]
    end
    TM10 -- "STO replenishment" --> TM50
    TM10 -- "STO" --> TM40
    TM20 -- "STO" --> TM30
```

---

## 5. Element Summary Table

| Level | Element | Count | Key Codes | Defined In (IMG) |
|---|---|---|---|---|
| 1 | Client | 1 | 300 | Basis |
| 2 | Company Code | 1 | TM01 | OX02 |
| 3 | Plant | 5 | TM10–TM50 | OX10 |
| 4 | Storage Location | 25 | MW01, FG01, RT01, SP01, DS01 (×5 plants) | OX09 |
| — | Purchasing Organization | 3 | TMCP, TMEP, TMSP | OX08 |
| — | Purchasing Group | 3 | T01, T02, T03 | OME4 |

| Assignment | Transaction |
|---|---|
| Plant → Company Code | OX18 |
| POrg → Company Code | OX01 |
| POrg → Plant | OMKI path (Assign POrg to plant) |

---

## 6. Design Decisions Recap (Why This Shape?)

1. **One company code** — one legal entity; branches are plants, not companies.
2. **Plant = warehouse** — each needs its own valuation (MAP), MRP, and GSTIN.
3. **Identical SLoc template per plant** — training portability + clean cross-plant reporting.
4. **Hybrid POrg model** — central leverage for OEM spend (78% of value) + zonal agility for local spend.
5. **Category-based purchasing groups** — auto-routing of PRs from the material master; region is already handled by POrg, so groups stay category-pure.

---

## 7. Interview Q&A

**Q: Draw and explain your project's org structure.**
Draw §2 top-down, then overlay §3. Speak the assignments: "five plants under one company code (OX18); three POrgs assigned to the company code (OX01) and to their plants; purchasing groups free-standing."

**Q: Which decisions here are hard to reverse later?**
Valuation level (plant), company code currency/fiscal variant, and the plant granularity itself. SLocs and PGrs are cheap to change; POrgs moderately so.

**Q: How would this structure absorb a sixth warehouse (e.g., Delhi)?**
New plant TM60 (copy of reference plant), assign to TM01 and TMCP (plus a future TMNP north POrg if volume justifies), extend the 5-SLoc template, extend materials via plant-extension checklist, add GSTIN business place. Estimated effort: 3 consultant-days plus master-data extension — the structure scales by design.
