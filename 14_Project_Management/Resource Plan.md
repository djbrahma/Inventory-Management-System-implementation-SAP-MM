# Resource Plan & Staffing Model

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Duration:** 20 weeks + 8 weeks hypercare · Peak team size: 14 (9 SI + 5 client-dedicated)

---

## 1. Team Structure & Allocation by Phase (FTE)

| Role | Org | Prepare (2w) | Explore (6w) | Realize (8w) | Deploy (4w) | Hypercare (8w) |
|---|---|---|---|---|---|---|
| Program/Project Manager | SI | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| Solution Architect | SI | 1.0 | 0.8 | 0.5 | 0.5 | 0.2 |
| MM Functional Lead | SI | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 |
| MM Functional Consultant | SI | — | 1.0 | 1.0 | 1.0 | 0.5 |
| ABAP Consultant | SI | — | 0.3 | 1.0 | 0.5 | 0.3 |
| Fiori/UI5 Consultant | SI | — | 0.2 | 1.0 | 0.5 | 0.2 |
| Basis Consultant | SI | 1.0 | 0.3 | 0.5 | 1.0 | 0.3 |
| Data Migration Lead | SI | — | 0.5 | 1.0 | 1.0 | 0.2 |
| QA / Test Engineer | SI | — | 0.3 | 1.0 | 1.0 | 0.3 |
| Technical Writer / Trainer | SI | — | 0.2 | 0.8 | 1.0 | 0.3 |
| Business Analyst | Client | 1.0 | 1.0 | 0.5 | 0.5 | 0.2 |
| Business Process Owner (Proc. Head) | Client | 0.3 | 0.5 | 0.3 | 0.5 | 0.3 |
| Master Data Analyst (new hire) | Client | — | 0.5 | 1.0 | 1.0 | 1.0 |
| Key Users (2 × 5 plants) | Client | — | 0.2 | 0.3 | 0.8 | 0.5 |
| **Total FTE** | | **4.8** | **7.8** | **10.9** | **11.3** | **5.8** |

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Staffing Intensity Across Phases
    section FTE ramp
    Prepare (4.8 FTE)   :2025-11-17, 14d
    Explore (7.8 FTE)   :2025-12-01, 45d
    Realize (10.9 FTE)  :2026-01-05, 55d
    Deploy (11.3 FTE)   :2026-03-02, 30d
    Hypercare (5.8 FTE) :2026-04-01, 60d
```

---

## 2. Sourcing & Location Model

| Aspect | Decision | Rationale |
|---|---|---|
| SI team location | Hybrid: Explore + Deploy onsite (Bhubaneswar/plants), Realize 60% remote | Workshops and cutover need presence; config doesn't |
| Client MDA | **Permanent hire, started in Explore** | Master data governance must outlive the project |
| Key users | Seconded 20–80% by phase, backfilled with temps in warehouses during Deploy | Adoption engine; warehouses kept running |
| ABAP/Fiori | Shared SI resources, peak-loaded in Realize | 8 WRICEF objects don't justify full-time full-duration |
| Training delivery | Train-the-trainer: SI trains 10 key users; key users train 45 end users | Sustainability + local language delivery |

## 3. Skill Matrix & Coverage (SI Core)

| Skill | Primary | Backup | Note |
|---|---|---|---|
| MM purchasing config | MM Lead | MM Consultant | Paired on release strategy |
| MM inventory/LIV config | MM Consultant | MM Lead | |
| OBYC / FI integration | MM Lead | FI workstream consultant | Joint sessions (DEP-01) |
| Migration Cockpit | Data Lead | MM Consultant | |
| Adobe Forms / BRF+ output | ABAP | Fiori consultant | D-003/D-009 fixes |
| CDS/OData/UI5 | Fiori | ABAP | Dashboard R-01 |
| Transports/clients/roles | Basis | Architect | |

**Coverage rule:** no single point of failure — every critical skill has a named backup who co-worked at least one deliverable (mitigates risk R-07).

## 4. Client Effort Commitments (Agreed at Kick-off)

| Group | Commitment | Actual |
|---|---|---|
| SMEs per plant | 50% during Explore + UAT weeks | Met (2 slips, rescheduled) |
| Data stewards | 5 × 0.5 FTE Jan–Feb for cleansing | Exceeded after I-02 (0.8 FTE Feb) |
| AP team | Finance workshops + UAT-08/09 + tolerance design | Met |
| Management | SteerCo attendance, decision SLAs (5 working days) | Met — no decision aged > 5 days |

## 5. Budget View (Effort Distribution)

| Category | Share of Effort |
|---|---|
| Functional (MM + BA) | 38% |
| Technical (ABAP, Fiori, Basis) | 24% |
| Testing & data migration | 18% |
| PM & architecture | 12% |
| Training & documentation | 8% |

*(Financial values are commercial-in-confidence in a real engagement; effort shares are the portfolio-relevant fact.)*

---

## 6. Interview Q&A

**Q: Why hire the Master Data Analyst during the project instead of after?** Governance is a role, not a document. Hiring in Explore meant the MDA co-designed the rules they now enforce, executed the migration loads, and owned data quality from day 1 — the single best sustainability decision of the project.
**Q: How did you keep warehouses running while their best people did UAT?** Phase-scoped secondment percentages agreed at kick-off, temp backfill funded by the project during Deploy, and UAT sessions run at plant sites in half-day blocks rather than full-week offsites.
**Q: What does a 60%-remote Realize phase require to work?** Daily stand-ups, a written design-decision log (not hallway decisions), transport discipline, and the paired-working rule so knowledge never lives in one head.
