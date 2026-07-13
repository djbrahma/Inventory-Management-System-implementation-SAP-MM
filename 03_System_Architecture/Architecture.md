# Solution Architecture

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Author:** SAP S/4HANA Solution Architect
**Document Version:** 1.3 (Final)

---

## 1. Purpose

This document describes the technical solution architecture: the platform choice, the layers of the system, integration points, security model, and the architectural decisions with their rationale. It is the reference for Basis, security, and future enhancement teams.

---

## 2. Platform Decision

| Option Considered | Verdict | Rationale |
|---|---|---|
| **SAP S/4HANA 2023 On-Premise** | ✅ Selected | Full MM scope incl. classic release strategy & flexible IMG config; client owns data center capacity; predictable licensing; local partner support |
| SAP S/4HANA Cloud (Public) | ❌ Rejected | Fit-to-standard constraints on release strategy classification and custom forms; quarterly forced upgrades exceed current IT maturity |
| SAP Business One | ❌ Rejected | Insufficient multi-plant MRP and purchasing-org modeling for planned growth |
| Continue Excel + custom app | ❌ Rejected | Root cause of current problems; no audit trail; no integration |

**Sizing (from SAP Quick Sizer inputs):** 45 named users (~30 concurrent), ~350 POs and ~1,100 goods movements per month, 5-year data growth < 400 GB → single scale-up HANA node per system, 256 GB RAM production.

---

## 3. Architecture Layers

```mermaid
flowchart TB
    subgraph L1["1 · Presentation Layer"]
        FLP["SAP Fiori Launchpad<br/>(HTTPS, desktop & tablet)"]
        SGUI["SAP GUI 8.0 for Windows<br/>(power users: MM consultants, key users)"]
    end

    subgraph L2["2 · Gateway / UI Services"]
        GW["Embedded SAP Gateway (OData)<br/>Fiori front-end server co-deployed"]
    end

    subgraph L3["3 · Application Layer — SAP S/4HANA 2023 FPS01"]
        direction LR
        PUR["MM-PUR<br/>Purchasing"]
        IM["MM-IM<br/>Inventory Mgmt"]
        LIV["MM-IV<br/>Invoice Verification"]
        MRP["PP-MRP<br/>MRP Live"]
        FI["FI-GL / FI-AP"]
        BRF["BRF+ Output Mgmt<br/>Adobe Forms"]
    end

    subgraph L4["4 · Database Layer"]
        HANA[("SAP HANA 2.0 SPS07<br/>256 GB · single node<br/>row+column store")]
    end

    subgraph L5["5 · Infrastructure"]
        DC["Primary DC: Bhubaneswar (colocation)<br/>DR: Hyderabad (async replication)"]
        NET["MPLS + broadband backup<br/>to all 5 warehouses"]
        MAIL["SMTP relay<br/>(PO output, notifications)"]
    end

    L1 --> L2 --> L3 --> L4
    L3 --- MAIL
    L4 --- DC
    L1 --- NET
```

### Layer Notes

- **Presentation:** Fiori Launchpad is the default entry point for all 45 users; SAP GUI restricted to ~8 power users (IMG access, complex corrections). Both over HTTPS/SNC.
- **Gateway:** embedded deployment (no separate front-end server) — appropriate for this user count and reduces landscape footprint.
- **Application:** single S/4HANA instance carries MM and the FI foundation; MRP Live executes in HANA (no classic MRP performance batch windows).
- **Database:** HANA system replication (async) to the DR node in Hyderabad; RPO ≤ 4 hours met with log shipping every 15 minutes (comfortably better than requirement).

---

## 4. Integration Architecture

| # | Integration | Direction | Mechanism | Frequency |
|---|---|---|---|---|
| 1 | PO to vendors | Outbound | BRF+ output → Adobe Form PDF → SMTP email | Event (PO release) |
| 2 | Release notifications | Outbound | Business workflow email step | Event |
| 3 | Payment file to house bank | Outbound | F110 → DME file → bank portal upload (manual, Phase 1) | Weekly |
| 4 | Legacy billing app | None (co-existence) | Stock issue posted in SAP with challan number reference text; no interface built | — |
| 5 | Master data migration | Inbound (one-time) | Migration Cockpit (LTMC) staging tables | Cutover only |

**Deliberate simplicity:** Phase 1 has no middleware (no PI/PO/CPI). All integrations are native S/4 mechanisms. The legacy billing co-existence is procedural (challan number cross-reference), accepted by audit until SD replaces billing in Phase 3.

---

## 5. Security & Authorization Architecture

### 5.1 Role Design (PFCG)

| Role | ID | Key Authorizations |
|---|---|---|
| Storekeeper | Z_MM_STORE_TM## | MIGO (101/102/122/201/301/311/561 per plant), MI01–MI07, MB52 display; **plant-restricted** via auth object M_MSEG_WWA |
| Buyer | Z_MM_BUYER_T0# | ME51N/ME21N/ME11/ME01, MD04; **purchasing-group-restricted** (M_BEST_EKG) |
| Approver L1 | Z_MM_REL_L1 | ME54N/ME55 release code 01 (M_EINK_FRG) |
| Approver L2 | Z_MM_REL_L2 | ME54N/ME28/ME29N release code 02 |
| AP Clerk | Z_FI_AP_CLERK | MIRO, MIR4; no MRBR release |
| AP Supervisor | Z_FI_AP_SUP | MRBR, FBL1N |
| Master Data Analyst | Z_MM_MDM | MM01/MM02, BP, mass maintenance |
| MM Display (management) | Z_MM_DISPLAY | All MM display transactions + reports |

### 5.2 Segregation of Duties Matrix (enforced by role assignment)

| Conflict | Prevented By |
|---|---|
| Create PO + post GR | Buyer roles exclude MIGO; storekeeper roles exclude ME21N |
| Post GR + post invoice | Warehouse vs. AP role separation |
| Enter invoice + release blocked invoice | Clerk vs. supervisor split |
| Create vendor + create PO for that vendor | MDM role excludes purchasing documents |
| Release own PR | Release codes assigned to manager positions, not requesters |

---

## 6. Key Architectural Decisions (ADR Summary)

| # | Decision | Alternatives | Rationale |
|---|---|---|---|
| AD-01 | Single company code TM01 | Company code per region | One legal entity; regional analysis handled by plants/profit centers |
| AD-02 | Plants = physical warehouses (5) | Single plant + storage locations | Independent valuation view, MRP per warehouse, inter-plant STO visibility |
| AD-03 | Moving average price (V) for HAWA | Standard price (S) | Trading business with volatile purchase prices; stock value should track actual cost |
| AD-04 | Classic release strategy (classification) | Flexible workflow (Fiori) | On-premise classic approach is robust, well-known to support market, meets 2-level requirement; revisit at next upgrade |
| AD-05 | Embedded gateway, no separate Fiori FES | Hub deployment | 45 users; landscape simplicity beats isolation benefits at this scale |
| AD-06 | MRP Live nightly + on-demand | Classic MRP batch | S/4 native, faster, allows intraday re-run for urgencies |
| AD-07 | No middleware Phase 1 | CPI for vendor integration | Vendor count (16) and volume don't justify it; Business Network on Phase-2 roadmap |
| AD-08 | Business Partner (CVI-consistent) from day 1 | — (mandatory in S/4) | No legacy LFA1-only patterns permitted in custom code |

---

## 7. Performance & Availability

| Requirement | Design Response | Measured (Go-Live + 8 wks) |
|---|---|---|
| GR posting < 3 s | HANA-native MATDOC inserts, no batch locks | avg 0.8 s |
| Availability 06:00–22:00 × 7 | Maintenance windows Sun 22:30–02:00; HANA replication to DR | 99.7% |
| MRP for 5 plants | MRP Live | 4 min for all plants (nightly 01:00) |
| Month-end MMPV period close | Automated job day-1 00:15 | < 1 min |
| Concurrent 30 users | 2 app-server work-process profiles tuned | peak 34 users, no queuing |

---

## 8. Interview Notes

- **Q: Why on-premise rather than public cloud in 2026?** Not dogma — fit: classic release strategy flexibility, custom Adobe form freedom, client's existing colocation investment, and IT team maturity. The architect must defend the choice against the cloud default, and the ADR table is that defense.
- **Q: What is MATDOC?** The S/4HANA universal material document table replacing MKPF/MSEG (which survive as compatibility views). Stock quantities are computed on-the-fly from MATDOC instead of updated in aggregate tables (MARD locks disappear) — that is why concurrent MIGO postings scale.
- **Common mistake:** designing security last. The SoD matrix here was drafted in Explore, because release strategy design (who approves) and role design (who executes) must agree with each other from the start.
