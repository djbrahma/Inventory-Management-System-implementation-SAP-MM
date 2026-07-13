# Architecture Diagrams

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Companion to:** [Architecture.md](Architecture.md) (decisions & rationale) and [SAP Landscape.md](SAP%20Landscape.md) (transport track)

---

## 1. Purpose

This file collects the architecture views used in design reviews and the Steering Committee deck: the deployment view, the functional component view, the network view, and the module integration view. Each diagram answers one question; together they describe the whole solution.

---

## 2. Deployment View — "What runs where?"

```mermaid
flowchart TB
    subgraph SITES["TechMart Warehouse Sites"]
        direction LR
        W1["TM10 Bhubaneswar<br/>12 users · GUI+Fiori"]
        W2["TM20 Bengaluru<br/>9 users"]
        W3["TM30 Hyderabad<br/>8 users"]
        W4["TM40 Pune<br/>6 users"]
        W5["TM50 Kolkata<br/>6 users"]
        HQ["HQ Bhubaneswar<br/>Procurement + Finance<br/>14 users"]
    end

    subgraph WAN["Network"]
        MPLS["MPLS primary<br/>broadband VPN backup"]
    end

    subgraph DC["Primary Data Center — Bhubaneswar (colocation)"]
        subgraph PRD["Production S4P"]
            APP1["App Server 1<br/>(central services + dialog)"]
            APP2["App Server 2<br/>(dialog)"]
            HDB[("HANA 2.0<br/>256 GB")]
        end
        DEVQ["S4D + S4Q<br/>(shared hardware,<br/>separate VMs)"]
        SMTP["SMTP Relay"]
        PRT["Output server<br/>(GR slips, PO PDF)"]
    end

    subgraph DR["DR Site — Hyderabad"]
        DRDB[("HANA replica<br/>async, 15-min log shipping")]
    end

    SITES --> MPLS --> DC
    APP1 & APP2 --> HDB
    HDB -. "system replication" .-> DRDB
    APP1 --> SMTP
    APP1 --> PRT
```

---

## 3. Functional Component View — "What talks to what?"

```mermaid
flowchart LR
    subgraph MD["Master Data"]
        MAT["Material Master<br/>MARA/MARC/MARD/MBEW"]
        BPX["Business Partner<br/>BUT000 → LFA1/LFB1/LFM1"]
        PIR["Info Records EINA/EINE"]
        SRC["Source List EORD"]
    end

    subgraph PUR["Purchasing (MM-PUR)"]
        PRQ["Purchase Requisition<br/>EBAN"]
        REL["Release Strategy<br/>T16FS + classification"]
        POD["Purchase Order<br/>EKKO/EKPO/EKET"]
        OUT["Output Mgmt<br/>BRF+ → PDF → Email"]
    end

    subgraph INV["Inventory (MM-IM)"]
        GRM["Goods Movements<br/>MATDOC"]
        PIV["Physical Inventory<br/>IKPF/ISEG"]
    end

    subgraph FIN["Finance (FI)"]
        ACC["Account Determination<br/>OBYC: BSX/WRX/GBB/PRD"]
        LIV["Invoice Verification<br/>RBKP/RSEG"]
        AP["Accounts Payable<br/>ACDOCA open items"]
    end

    MRPL["MRP Live<br/>(HANA-native)"]

    MAT --> PRQ
    MAT --> MRPL
    MRPL -- "auto PR" --> PRQ
    BPX --> POD
    PIR -- "price, lead time" --> POD
    SRC -- "fixed vendor" --> POD
    PRQ --> REL --> POD --> OUT
    POD -- "GR vs PO" --> GRM
    GRM -- "Dr Stock / Cr GR-IR" --> ACC
    GRM --> PIV
    POD -- "3-way match basis" --> LIV
    GRM -- "GR qty" --> LIV
    LIV -- "Dr GR-IR / Cr Vendor" --> AP
```

---

## 4. Network / Access View — "How do users reach the system?"

```mermaid
flowchart LR
    U1["Warehouse users<br/>(Fiori: MIGO app, stock apps)"] -->|HTTPS 443| LB["Web Dispatcher"]
    U2["Buyers & AP<br/>(Fiori: ME21N/MIRO web GUI)"] -->|HTTPS 443| LB
    U3["Power users<br/>(SAP GUI 8.0)"] -->|"DIAG/SNC 32xx"| APP["S4P App Servers"]
    LB --> GW["Embedded Gateway<br/>(OData/ICF)"]
    GW --> APP
    APP --> DB[("HANA")]
    APP -->|"SMTP 587"| MX["Mail relay → vendors"]
    ADM["Basis admin"] -->|"VPN + jump host"| APP
```

**Security controls:** TLS everywhere; SNC for GUI; SSO via Active Directory (SPNEGO) for Fiori; firewall permits only 443 (users), 32xx (SNC GUI from office ranges), and admin ports from the jump host.

---

## 5. Module Integration View — "Where does MM touch FI?"

| Event | MM Action | FI Impact | Config Object |
|---|---|---|---|
| Goods receipt (101) | Stock ↑ at MAP | Dr Stock (BSX) / Cr GR/IR (WRX) | OBYC, valuation class 3100 |
| GR reversal (102) | Stock ↓ | Reverse of above | — |
| Return to vendor (122) | Stock ↓ | Cr Stock / Dr GR/IR | — |
| Invoice (MIRO) | PO history updated | Dr GR/IR + GST / Cr Vendor | OBYC WRX, tax config |
| Price variance at IV | — | Dr/Cr Price Difference (PRD) or stock (if coverage) | OBYC PRD |
| Goods issue to cost center (201) | Stock ↓ | Dr Expense (GBB-VBR) / Cr Stock | OBYC GBB |
| Initial stock load (561) | Stock ↑ | Dr Stock / Cr Initial-entry offset (GBB-BSA) | OBYC GBB |
| PI difference (701/702) | Stock ± | Dr/Cr Inventory gain/loss (GBB-INV) | OBYC GBB |

---

## 6. Diagram Inventory (Where to Find More)

| View | Location |
|---|---|
| Business process (BPMN) | [02_Business_Process/BPMN Diagram.md](../02_Business_Process/BPMN%20Diagram.md) |
| Org structure hierarchy | [04_Organization_Structure/Organization Diagram.md](../04_Organization_Structure/Organization%20Diagram.md) |
| Data flow (document chain) | [Data Flow.md](Data%20Flow.md) |
| ER model of MM tables | [13_Diagrams/ER Diagram.md](../13_Diagrams/ER%20Diagram.md) |
| Sequence diagrams (P2P runtime) | [13_Diagrams/Sequence Diagram.md](../13_Diagrams/Sequence%20Diagram.md) |
| Landscape/transport | [SAP Landscape.md](SAP%20Landscape.md) |

---

## 7. Interview Notes

- **Q: A recruiter asks "draw your project architecture" — what do you draw?** Start with the deployment view (§2): users → network → app servers → HANA → DR. Then, if the interviewer is functional, switch to the component view (§3) and walk the P2P arrows. Two diagrams, two audiences.
- **Q: Which OBYC transaction keys must an MM consultant know cold?** BSX (stock), WRX (GR/IR), GBB with its account modifiers (VBR consumption, BSA initial entry, INV PI differences, VAX/VAY sales), PRD (price differences). §5 is the practical map.
- **Common mistake:** presenting one mega-diagram with servers, tables, and processes mixed together. Separate views per question — that is what architecture frameworks (TOGAF, arc42) formalize.
