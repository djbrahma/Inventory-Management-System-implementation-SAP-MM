# SAP System Landscape

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Owner:** Basis Consultant / Solution Architect

---

## 1. Purpose

This document describes the SAP system landscape: the three-system transport track, system roles, client strategy, transport management, and refresh policy. Every configuration change in this repository travelled this path — nothing is ever changed directly in production.

---

## 2. Three-System Landscape

```mermaid
flowchart LR
    subgraph DEV["S4D — Development"]
        D100["Client 100<br/>Golden Config<br/>(config only, no test data)"]
        D110["Client 110<br/>Unit Test / Sandbox<br/>(config + test data)"]
    end
    subgraph QAS["S4Q — Quality Assurance"]
        Q200["Client 200<br/>Integration Test & UAT<br/>(migrated master data copies)"]
        Q210["Client 210<br/>Training<br/>(training users & exercises)"]
    end
    subgraph PRD["S4P — Production"]
        P300["Client 300<br/>Live Business"]
    end

    D100 -- "Transport (STMS)<br/>workbench + customizing" --> Q200
    Q200 -- "Approved transports<br/>after UAT sign-off" --> P300
    D100 -.->|"client copy SCC1<br/>(within DEV)"| D110
    Q200 -.->|"client copy"| Q210
```

| System | SID | Client | Role | Data |
|---|---|---|---|---|
| Development | S4D | 100 | Golden configuration client — all IMG changes originate here | No transactional data |
| Development | S4D | 110 | Unit test / sandbox | Consultant-created test data |
| Quality | S4Q | 200 | Integration test + UAT | Masked copies of migrated master data; UAT scenarios |
| Quality | S4Q | 210 | Training | Training material data (TRN-prefixed) |
| Production | S4P | 300 | Live operations | Real business data |

---

## 3. Technical Stack per System

| Component | DEV (S4D) | QAS (S4Q) | PRD (S4P) |
|---|---|---|---|
| SAP S/4HANA | 2023 FPS01 | 2023 FPS01 | 2023 FPS01 |
| HANA DB | 2.0 SPS07, 128 GB | 2.0 SPS07, 128 GB | 2.0 SPS07, 256 GB + DR replica (Hyderabad) |
| OS | SUSE Linux Enterprise 15 SP5 | same | same |
| App servers | 1 (central) | 1 | 2 (central + dialog instance) |
| Fiori | Embedded gateway | Embedded | Embedded |
| Location | Bhubaneswar colocation | Bhubaneswar colocation | Bhubaneswar colocation; DR Hyderabad |

---

## 4. Transport Management (STMS)

### 4.1 Transport Route

`S4D.100 → S4Q.200 → S4P.300` — single linear route, consolidation at QAS.

### 4.2 Transport Governance

| Rule | Detail |
|---|---|
| Naming convention | `S4DK9xxxxx: <WRICEF-ID / Config-ID> — <short description>` e.g. `S4DK900142: CFG-REL-01 PR release strategy characteristics` |
| Bundling | One logical change = one transport; no "mixed bag" transports |
| Import to QAS | Daily 18:00, by Basis on request from consultant |
| Import to PRD | Twice weekly (Tue/Thu 21:00) during Realize; import freeze from cutover-minus-5-days except emergency |
| Emergency transports | PM + BPO approval, documented in transport log |
| Sequence protection | Import all, in export order; return codes checked (0/4 accepted, 8+ investigated) |

### 4.3 Production Change Policy

- **No SCC4/SE06 openings in PRD.** Production client is locked against customizing changes ("no changes to repository & cross-client customizing").
- Current-setting exceptions (e.g., exchange rates, posting period open MMPV) are executed as business-as-usual operations, not transports.
- All 214 transports of the project are logged in the cutover workbook; final PRD import reconciliation was clean (no missing/failed transports).

---

## 5. Client Copy & Refresh Strategy

| Activity | Frequency | Notes |
|---|---|---|
| Q200 refresh from P300 | On demand (none needed pre-go-live; first post-go-live refresh Jun-2026) | Master + transactional copy, then data masking of vendor bank details |
| D110 rebuild from D100 | After major config milestones | Keeps unit-test client aligned with golden config |
| Q210 training reset | Before each training round | Training exercise data reloaded by script |

---

## 6. User & Access Distribution

| System.Client | Who Has Access | Change Authority |
|---|---|---|
| S4D.100 | MM/FI/ABAP consultants, architect | Full IMG + workbench |
| S4D.110 | Consultants | Test execution |
| S4Q.200 | Consultants, key users, QA engineer, BPO | Test execution only — no IMG |
| S4Q.210 | Trainers + trainees | Exercise transactions only |
| S4P.300 | Business users per PFCG roles; consultants display-only post-hypercare | Operations only; changes via transport |

---

## 7. Environments Through the Project Timeline

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Landscape Usage Across SAP Activate Phases
    section DEV S4D
    Install & baseline config           :2025-12-01, 30d
    Iterative configuration (sprints)   :2026-01-01, 45d
    section QAS S4Q
    Install & first transports          :2026-01-15, 15d
    Integration testing                 :2026-02-09, 20d
    UAT                                 :2026-03-02, 15d
    Training (client 210)               :2026-03-09, 15d
    section PRD S4P
    Install & config import             :2026-02-23, 14d
    Cutover & data load                 :2026-03-27, 5d
    Go-live & hypercare                 :milestone, 2026-04-01, 0d
```

---

## 8. Interview Notes

- **Q: Why is configuration never done directly in QAS or PRD?** Consistency: the golden client is the single origin of truth; transports guarantee identical, ordered, auditable replication. A change made directly in QAS would be overwritten by the next transport or, worse, never reach PRD.
- **Q: What is the difference between customizing and workbench transports?** Customizing = client-specific configuration (most IMG settings, e.g., purchasing document types). Workbench = cross-client repository objects (ABAP code, forms, CDS views). Both travel via STMS; workbench objects affect every client of the target system immediately.
- **Q: What happens if a transport is imported out of sequence?** Later-created objects can arrive before their prerequisites (RC-8 errors) or older versions can overwrite newer ones. Hence "import all in export order" and return-code checking.
- **Common mistake:** using the training client for UAT. Training data churn invalidates UAT evidence; keep clients purpose-pure.
