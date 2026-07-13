# Process Flow Diagrams — Consolidated

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Purpose:** the complete set of operational flows on one page — the "wall poster" version. Role-annotated BPMN versions live in [02_Business_Process/BPMN Diagram.md](../02_Business_Process/BPMN%20Diagram.md).

---

## 1. Master Flow — Procure-to-Pay

```mermaid
flowchart LR
    A["Demand<br/>MRP nightly (68%)<br/>or manual ME51N"] --> B["PR<br/>0010xxxxxx"]
    B --> C{"≥ ₹1L?"}
    C -- no --> E["Source assigned<br/>(list + info record)"]
    C -- yes --> D["Release S1/S2<br/>ME54N (1–2 levels)"]
    D --> E
    E --> F["PO 45xxxxxxxx<br/>ME21N / ME59N auto"]
    F --> G{"≥ ₹5L?"}
    G -- yes --> H["PO release Q1<br/>ME29N"]
    G -- no --> I
    H --> I["Output: PDF → vendor email"]
    I --> J["GR MIGO 101<br/>Dr Stock / Cr GR-IR"]
    J --> K["IV MIRO 3-way match<br/>Dr GR-IR+GST / Cr Vendor"]
    K --> L["Payment F110<br/>per terms"]
```

## 2. Inventory Movement Flows

```mermaid
flowchart TD
    subgraph IN["Inbound"]
        V["Vendor"] -->|"101 GR"| MW["MW01 Main Warehouse"]
        MW -->|"122 return<br/>(reason coded)"| V
    end
    subgraph INTERNAL["Within Plant"]
        MW -->|"311"| FG["FG01 Finished Goods"]
        FG -->|"311"| DS["DS01 Dispatch"]
        RT["RT01 Returns<br/>(MRP-excluded)"] -->|"311 after inspection"| MW
        MW -->|"344"| BL["Blocked stock<br/>(damage claims)"]
    end
    subgraph OUT["Outbound / Consumption"]
        DS -->|"GI (challan ref.)"| CUST["Customer"]
        CUST -->|"customer return"| RT
        SP["SP01 Spare Parts"] -->|"201 to cost center"| SVC["Service team"]
    end
    subgraph XPLANT["Between Plants"]
        MW -->|"351 STO issue"| TRANS["In Transit<br/>(MB5T)"]
        TRANS -->|"101 STO receipt"| MW2["Receiving plant MW01"]
    end
```

## 3. MRP Replenishment Loop (Daily Rhythm)

```mermaid
flowchart LR
    A["01:00 MRP Live<br/>all plants (4 min)"] --> B["Auto PRs for<br/>ROP breaches<br/>(lot size HB → max)"]
    B --> C["07:30 ME59N<br/>auto-PO for<br/>flagged SKUs"]
    C --> D["08:00 buyer reviews<br/>MD04/MD06 exceptions<br/>+ conversion log"]
    D --> E["Deliveries arrive<br/>per lead time"]
    E --> F["Dock GR updates<br/>stock same second"]
    F --> A
    D -.->|"data smells:<br/>wrong ROP, missing PIR"| G["MDA fixes master data<br/>quarterly ZROP_REVIEW"]
    G -.-> A
```

## 4. Exception Flows (The Ones That Earn Their Keep)

```mermaid
flowchart TD
    subgraph OVR["Over-Delivery"]
        A1["Truck brings 27 vs PO 25"] --> A2{"≤ +5%?"}
        A2 -- yes --> A3["GR up to 26 with buyer OK"]
        A2 -- no --> A4["Excess refused at dock"]
    end
    subgraph DMG["Damage"]
        B1["Damage at unboxing"] --> B2["122 return<br/>reason 01"]
        B2 --> B3["Vendor credit memo<br/>in MIRO"]
    end
    subgraph BLK["Invoice Variance"]
        C1["Price/qty outside<br/>tolerance PP/DQ"] --> C2["Posts BLOCKED (R)"]
        C2 --> C3["MRBR daily review"]
        C3 --> C4["Credit note / PO fix /<br/>documented release"]
    end
    subgraph ERR["Posting Error"]
        D1["Wrong MIGO qty"] --> D2["Same-day 102<br/>cancellation"]
        D2 --> D3["Repost correct —<br/>audit trail intact"]
    end
```

## 5. Month-End Close Flow (MM Side)

```mermaid
flowchart LR
    A["Day-1 00:15<br/>MMPV period shift<br/>(auto job)"] --> B["MB5S GR/IR review<br/>aged items → MR11 decisions"]
    B --> C["MB52 /TMFIN totals<br/>vs GL 1310000/1340000"]
    C --> D{"Difference?"}
    D -- no --> E["Close sign-off<br/>(0.5 day total)"]
    D -- yes --> F["MB51 vs FAGLL03<br/>trace — should never happen<br/>(stock accts auto-post only)"]
    F --> E
    E --> G["KPI dashboard published<br/>working day 1"]
```

---

## Interview Q&A

**Q: Which flow would you draw first in an interview?** §1 — then annotate value thresholds and the two accounting entries verbally; that covers 80% of "explain P2P".
**Q: Why is the MRP loop drawn as a circle?** Because the GR closes the data loop that makes tomorrow's MRP right — replenishment automation is a feedback system, not a batch job.
**Q: What makes §4 worth showing a hiring manager?** Happy paths don't differentiate candidates; controlled exception handling (tolerances, blocks, reversals with audit trail) is where MM knowledge is actually tested.
