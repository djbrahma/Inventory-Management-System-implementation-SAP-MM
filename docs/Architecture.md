# Solution Architecture — Consolidated Handover Document

**Inventory Management System using SAP MM · TechMart Pvt Ltd**
Print-ready consolidation of the architecture documentation set. Full working documents: [03_System_Architecture/](../03_System_Architecture/).

---

## 1. Executive Summary

TechMart Pvt Ltd implemented SAP S/4HANA 2023 (on-premise) with the Materials Management module to replace spreadsheet-driven procurement and inventory across five warehouses. The solution runs on a three-system landscape (DEV → QAS → PRD) on SAP HANA 2.0, fronted by the Fiori Launchpad, with asynchronous disaster-recovery replication to a secondary site. The design is 93% fit-to-standard with eight custom (WRICEF) objects.

## 2. Platform & Sizing

| Item | Decision |
|---|---|
| Product | SAP S/4HANA 2023 FPS01, on-premise |
| Database | SAP HANA 2.0 SPS07 — 256 GB (PRD), 128 GB (DEV/QAS) |
| OS | SUSE Linux Enterprise for SAP 15 SP5 |
| Users | 45 named / ~30 concurrent |
| Volume | ~350 POs and ~1,100 goods movements per month |
| DR | HANA system replication (async), Hyderabad site, RPO ≤ 4 h |
| Rejected alternatives | Public cloud S/4 (release-strategy & form constraints), Business One (multi-plant limits) |

## 3. Layered Architecture

```mermaid
flowchart TB
    U["Users — 5 warehouses + HQ<br/>Fiori Launchpad (all) · SAP GUI (power users)"] --> GW["Embedded Gateway (OData) · Web Dispatcher · TLS/SNC/SSO"]
    GW --> APP["S/4HANA Application Layer<br/>MM-PUR · MM-IM · MM-IV · MRP Live · FI-GL/AP · BRF+ Output"]
    APP --> DB[("HANA 2.0<br/>MATDOC · ACDOCA · CDS views")]
    APP -- "PO PDF email" --> V["Vendors"]
    APP -- "F110 DME" --> B["House Bank"]
    DB -. "async replication" .-> DR[("DR HANA — Hyderabad")]
```

## 4. Landscape & Transport Track

`S4D.100 (golden config) → S4Q.200 (integration/UAT) → S4P.300 (production)`, with unit-test client 110 and training client 210. 214 transports over the project, imported in export order, twice-weekly PRD windows, freeze from cutover-minus-5-days. Production is locked against direct changes.

## 5. Integration Points

| # | Integration | Mechanism |
|---|---|---|
| 1 | PO to vendors | BRF+ output → Adobe form PDF → SMTP (archive via GOS) |
| 2 | Approval notifications | Workflow email with Fiori deep links |
| 3 | Payments | F110 → DME file → bank portal |
| 4 | Migration (one-time) | Migration Cockpit staging + MIGO 561 loader |

No middleware in Phase 1 by design; SAP Business Network is the Phase-2 path.

## 6. Security & Segregation of Duties

Eight PFCG roles map one-to-one to business roles (storekeeper, buyer, approver L1/L2, AP clerk/supervisor, master data analyst, display). Enforced conflicts: purchasing ≠ goods movements ≠ invoice entry ≠ block release ≠ master data. Plant- and purchasing-group-level authorization restrictions; release codes held via manager roles with HR substitution; quarterly SoD scans.

## 7. Key Architecture Decisions (ADR Extract)

1. **Valuation at plant level** (OX14) — per-warehouse MAP and margin analysis; irreversible, decided first.
2. **Plants = warehouses** — independent MRP, valuation, GSTIN per state.
3. **Classic classification release strategy** over flexible workflow — robustness and auditability; revisit at next upgrade.
4. **Moving average price** for trading goods — stock value tracks actual cost.
5. **Embedded gateway** — landscape simplicity at 45 users.
6. **No middleware Phase 1** — volume doesn't justify it; native mechanisms suffice.

## 8. Performance & Operations (Measured)

| Requirement | Result (8 weeks post-go-live) |
|---|---|
| GR posting < 3 s | 0.8 s average |
| Availability 06:00–22:00 ×7 | 99.7% |
| MRP all plants | ~4 min nightly (MRP Live) |
| Month-end MM close | Automated MMPV + 0.5-day reconciliation |

Operational jobs: nightly MRP, 07:30 auto-PO conversion, hourly output retry, monthly period close — full schedule in the [Configuration Document](../10_Project_Documents/Configuration%20Document.md).

---

*Detailed diagrams (deployment, component, network, data flow) and the full decision rationale: [Architecture.md](../03_System_Architecture/Architecture.md), [Architecture Diagram.md](../03_System_Architecture/Architecture%20Diagram.md), [Data Flow.md](../03_System_Architecture/Data%20Flow.md), [SAP Landscape.md](../03_System_Architecture/SAP%20Landscape.md).*
