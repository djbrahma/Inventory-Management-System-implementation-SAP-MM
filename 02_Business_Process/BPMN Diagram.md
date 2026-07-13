# BPMN Process Diagrams — Procure-to-Pay

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Notation:** BPMN 2.0 conventions rendered in Mermaid (pools/lanes as subgraphs, gateways as diamonds, events as rounded nodes)

---

## 1. Purpose

BPMN (Business Process Model and Notation) is the standard language for describing business processes across business and IT. These diagrams were used in the Explore-phase playback sessions so that warehouse managers, buyers, and finance staff could validate the To-Be design without needing to understand SAP transactions.

**Reading guide:** each horizontal band ("lane") is a role. Diamonds are decision gateways. The process moves left→right through lanes as responsibility changes hands.

---

## 2. Level-1: End-to-End P2P (Collaboration View)

```mermaid
flowchart TB
    subgraph L1["🏭 Requesting Plant (Storekeeper / MRP)"]
        A(("Start:<br/>Stock below<br/>reorder point")) --> B["PR created<br/>(auto by MRP or ME51N)"]
    end

    subgraph L2["👔 Approvers (Manager → Procurement Head)"]
        C{"Value ≥ ₹1,00,000?"}
        D["Level-1 release<br/>ME54N"]
        E{"Value ≥ ₹5,00,000?"}
        F["Level-2 release<br/>ME54N"]
    end

    subgraph L3["🛒 Buyer (Purchasing Group T01/T02/T03)"]
        G["Assign source<br/>(source list / info record)"]
        H["Create PO ME21N<br/>(or auto ME59N)"]
        I{"PO ≥ ₹5,00,000?"}
        J["PO release ME29N"]
        K["PO PDF emailed<br/>to vendor"]
    end

    subgraph L4["🚚 Vendor"]
        L["Order confirmation"]
        M["Pick, pack, ship<br/>with delivery note + invoice"]
    end

    subgraph L5["📦 Receiving Warehouse"]
        N["Physical check<br/>vs delivery note"]
        O["MIGO GR mvt 101"]
        P{"Damage /<br/>excess?"}
        Q["Return delivery<br/>MIGO 122"]
    end

    subgraph L6["💰 Accounts Payable"]
        R["Enter invoice MIRO"]
        S{"3-way match<br/>in tolerance?"}
        T["Invoice posted<br/>(unblocked)"]
        U["Blocked for payment<br/>→ MRBR review"]
        V["Payment run F110"]
        W(("End:<br/>Vendor paid"))
    end

    B --> C
    C -- "No" --> G
    C -- "Yes" --> D --> E
    E -- "No" --> G
    E -- "Yes" --> F --> G
    G --> H --> I
    I -- "Yes" --> J --> K
    I -- "No" --> K
    K --> L --> M --> N
    N --> O --> P
    P -- "Yes" --> Q --> R
    P -- "No" --> R
    R --> S
    S -- "Yes" --> T --> V --> W
    S -- "No" --> U --> V
```

---

## 3. Level-2: PR Release Sub-Process

```mermaid
flowchart LR
    A(("PR saved")) --> B{"Release strategy<br/>determined?<br/>(class ZMM_REL_PR)"}
    B -- "No (value < ₹1L)" --> C["Status: released<br/>immediately"]
    B -- "Yes" --> D["Status: blocked<br/>Release indicator X"]
    D --> E["Email notification to<br/>Level-1 approver"]
    E --> F{"L1 decision<br/>ME54N"}
    F -- "Reject" --> G["Buyer/requester informed<br/>PR item rejected"]
    F -- "Release" --> H{"Strategy S2?<br/>(≥ ₹5,00,000)"}
    H -- "No (S1)" --> I["Fully released"]
    H -- "Yes" --> J["Email to Level-2<br/>(Head of Procurement)"]
    J --> K{"L2 decision"}
    K -- "Reject" --> G
    K -- "Release" --> I
    I --> L(("Ready for<br/>PO conversion"))
    G --> M(("End: demand<br/>re-evaluated"))
```

**Business rules:** a release can be revoked while the PO has not been created; any quantity/value change after release resets the strategy (re-approval required) — this is standard SAP behavior and was demonstrated in UAT test TC-REL-004.

---

## 4. Level-2: Goods Receipt Sub-Process

```mermaid
flowchart LR
    A(("Truck arrives<br/>at dock")) --> B["Match delivery note<br/>to open PO (MIGO)"]
    B --> C{"PO found &<br/>quantities plausible?"}
    C -- "No" --> D["Refuse / hold delivery<br/>contact buyer"]
    C -- "Yes" --> E["Physical count &<br/>damage inspection"]
    E --> F{"Qty within PO<br/>open qty + 5% tol.?"}
    F -- "No" --> G["Receive only PO qty<br/>excess refused at dock"]
    F -- "Yes" --> H["Post MIGO 101<br/>to SLoc MW01"]
    G --> H
    H --> I["Material doc + FI doc created<br/>GR slip printed (WE03)"]
    I --> J{"Damage found<br/>after unpacking?"}
    J -- "Yes" --> K["Return delivery MIGO 122<br/>ref. material document"]
    J -- "No" --> L(("Stock available<br/>for sale/transfer"))
    K --> M(("Await vendor<br/>credit / replacement"))
```

---

## 5. Level-2: Invoice Verification Sub-Process

```mermaid
flowchart LR
    A(("Invoice received<br/>in AP mailbox")) --> B["MIRO: enter against PO"]
    B --> C["System proposes<br/>GR-based quantities & PO prices"]
    C --> D{"Price variance<br/>≤ 2.5% / ₹500?"}
    D -- "No" --> E["Post BLOCKED<br/>(payment block R)"]
    D -- "Yes" --> F{"Qty ≤ received<br/>(GR-based IV)?"}
    F -- "No" --> E
    F -- "Yes" --> G["Post unblocked<br/>doc 5105xxxxxx"]
    E --> H["MRBR queue:<br/>AP supervisor + buyer review"]
    H --> I{"Resolution"}
    I -- "Vendor credit note" --> J["Credit memo in MIRO"]
    I -- "Price correct, PO wrong" --> K["PO price corrected ME22N<br/>block released"]
    I -- "Tolerance accepted" --> L["Manual release MRBR"]
    G --> M(("Due per payment terms<br/>→ F110"))
    J --> M
    K --> M
    L --> M
```

---

## 6. Level-2: Inter-Plant Stock Transfer (STO)

```mermaid
flowchart LR
    A(("Receiving plant<br/>needs stock")) --> B["STO created ME21N<br/>doc type UB<br/>supplying plant = TM10"]
    B --> C["Supplying plant picks stock"]
    C --> D["Goods issue MIGO 351<br/>against STO"]
    D --> E["Stock 'in transit'<br/>visible in MB5T"]
    E --> F["Truck transit<br/>1–3 days"]
    F --> G["Receiving plant<br/>MIGO GR 101 vs STO"]
    G --> H(("Stock available<br/>at receiving plant"))
```

---

## 7. BPMN Elements Used (Reference)

| BPMN Element | Meaning | Representation here |
|---|---|---|
| Pool / Lane | Organization / role responsible | Subgraph bands |
| Start / End Event | Process trigger / outcome | Rounded double nodes `(( ))` |
| Task | Unit of work | Rectangles |
| Exclusive Gateway (XOR) | One path chosen by condition | Diamonds `{ }` |
| Sequence Flow | Order of execution | Arrows |
| Message Flow | Communication across pools | Arrows crossing lanes (PO to vendor, invoice to AP) |

---

## 8. Interview Notes

- **Q: Why model in BPMN when you already have SAP process documentation?** BPMN is role-centric and SAP-agnostic: warehouse staff validated these diagrams without knowing what ME54N is. Design errors are cheapest to catch at the diagram stage.
- **Q: Where are the human hand-offs — and why do they matter?** Every lane crossing (PR→approval, PO→vendor, delivery→AP) is a delay and error hotspot. The To-Be design attacks exactly these: notifications at approval hand-offs, automatic PO output at the vendor hand-off, GR-based IV at the AP hand-off.
- **Common mistake:** modeling the happy path only. The gateways (over-delivery, damage, price variance) are where implementations fail in real life; UAT scripts were derived directly from these exception branches.
