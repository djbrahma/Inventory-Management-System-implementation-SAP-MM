# Risk Register (RAID — Risks, Assumptions, Issues, Dependencies)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Owner:** Program Manager · Reviewed weekly (PM sync) and fortnightly (SteerCo)
**Scoring:** Probability × Impact, each 1–5 → exposure 1–25. Response: Avoid / Mitigate / Transfer / Accept.

---

## 1. Risk Register (Final State at Closure)

| ID | Risk | P | I | Exp. | Response & Actions | Owner | Outcome |
|---|---|---|---|---|---|---|---|
| R-01 | Legacy master data too dirty to migrate (duplicate SKUs, missing attributes) | 4 | 5 | **20** | Mitigate: cleansing started week 2 (not at cutover); templates + validation scripts; weekly quality dashboard; client data stewards named per plant | Data Lead | Materialized partially → Issue I-02; contained; final loads 100% validated |
| R-02 | Business SMEs unavailable (warehouses can't spare staff) | 3 | 4 | 12 | Mitigate: SME calendar agreed at kick-off; sessions at plant sites; deputies named | PM | Two workshop slips only; absorbed |
| R-03 | MRP proposals wrong at go-live (bad ROPs) destroy buyer trust | 3 | 4 | 12 | Mitigate: ROP formula from 12-mo cleansed history; 4-week parallel run in QAS; buyer review before activation | MM Lead | Worked — 68% auto-PR adoption |
| R-04 | Release-strategy misconfig lets spend bypass approval | 2 | 5 | 10 | Mitigate: boundary-value test set (TD-REL-D) mandatory; BPO review of matrix | MM Lead | Materialized in test (D-005) — caught exactly as designed |
| R-05 | Cutover stock count inaccurate → wrong opening balances | 2 | 5 | 10 | Mitigate: count rehearsal in Feb; double-count for A items; ±0.5% acceptance gate | Warehouse Mgrs | ±0.1% achieved |
| R-06 | Fiscal-year go-live missed → 12-month delay of clean cutover | 2 | 5 | 10 | Avoid: backwards planning, in-phase buffers, scope freeze post-FSD | PM | Go-live on date |
| R-07 | Key consultant attrition mid-project | 2 | 4 | 8 | Mitigate: paired working, config documented as-built weekly (not at end) | PM | Did not materialize |
| R-08 | FI workstream late (chart of accounts, GL accounts for OBYC) | 3 | 3 | 9 | Mitigate: joint FI-MM plan; OBYC account list needed by Realize wk 2 | Architect | Materialized mildly (M4 +4d) |
| R-09 | Users revert to Excel after go-live (adoption failure) | 3 | 4 | 12 | Mitigate: champion model, dock-side process design, no parallel Excel permitted after wk 2, adoption KPI tracked | Change Lead | 93% weekly-active adoption |
| R-10 | Vendor non-cooperation with new PO format/email flow | 2 | 3 | 6 | Mitigate: vendor letter + sample PO in Feb; order-desk emails verified | Proc. Head | One vendor (Seagate) needed follow-up; resolved |
| R-11 | Network instability at remote plants during MIGO peak | 2 | 4 | 8 | Mitigate: MPLS + broadband backup; latency test per plant in Jan | IT Mgr | Materialized as UAT finding (Kolkata QoS) — fixed pre-go-live |
| R-12 | Peak-season (year-end) order surge during cutover freeze | 3 | 3 | 9 | Accept + plan: 5-day freeze window only; pre-orders placed before freeze; emergency manual protocol documented | Proc. Head | No business loss recorded |

### Heat Map (Closure View)

```mermaid
quadrantChart
    title Risk Exposure (Probability vs Impact)
    x-axis Low Impact --> High Impact
    y-axis Low Probability --> High Probability
    quadrant-1 Watch Closely
    quadrant-2 Monitor
    quadrant-3 Accept
    quadrant-4 Mitigate Hard
    R-01 Data quality: [0.9, 0.75]
    R-04 Release bypass: [0.9, 0.35]
    R-05 Count accuracy: [0.9, 0.3]
    R-06 Date miss: [0.9, 0.32]
    R-03 MRP trust: [0.72, 0.55]
    R-09 Adoption: [0.7, 0.55]
    R-02 SME availability: [0.7, 0.5]
    R-08 FI dependency: [0.55, 0.5]
    R-11 Network: [0.7, 0.35]
    R-12 Season surge: [0.55, 0.5]
    R-10 Vendors: [0.5, 0.32]
    R-07 Attrition: [0.7, 0.3]
```

---

## 2. Issues Log (Materialized Items)

| ID | Issue (from Risk) | Raised | Resolution | Closed |
|---|---|---|---|---|
| I-01 | OBYC GL account list delayed by FI workstream (R-08) | 26-Jan | Escalated at SteerCo; interim mapping on reference accounts; final accounts imported 06-Feb | 06-Feb |
| I-02 | 9% of legacy material rows failed validation (missing UoM/attributes) (R-01) | 09-Feb | Data stewards completed attributes; re-validation clean | 20-Feb |
| I-03 | Kolkata evening bandwidth degradation (R-11) | 11-Mar (UAT-04) | QoS rule prioritizing SAP traffic; verified under load | 18-Mar |
| I-04 | PO output failure in PRD (post-cutover) | 02-Apr | See D-015; SMTP fix + checklist addition | 02-Apr |

## 3. Dependencies

| ID | Dependency | On | Needed By | Status |
|---|---|---|---|---|
| DEP-01 | Chart of accounts + GL accounts | FI workstream | Realize wk 2 | Met (late, contained) |
| DEP-02 | HANA infrastructure & licenses | TechMart IT + vendor | Prepare exit | Met |
| DEP-03 | Cleansed legacy data | TechMart data stewards | 20-Feb | Met after I-02 |
| DEP-04 | GSTIN registrations per plant | Finance/legal | Config wk 4 | Met |
| DEP-05 | Vendor order-desk emails verified | Procurement | Output config | Met |

---

## 4. Interview Q&A

**Q: What was your highest risk and how did you treat it?** R-01 data quality (exposure 20): mitigation started in week 2, not at migration time — cleansing templates, named client stewards, weekly quality dashboard, and validation gates. It still partially materialized (9% failure rate on first pass), which is why early start mattered: there were six weeks of runway to fix it.
**Q: Give an example of a risk that materialized exactly as planned for.** R-04: the boundary-value test suite existed *because* release-bypass was on the register — and it caught D-005 (₹5,00,000 misrouting) in integration test rather than in production spend.
**Q: How is a RAID log different from a risk register?** RAID adds Assumptions (validated or converted to risks), Issues (risks that happened — different management: containment, not probability), and Dependencies (external commitments tracked to dates). This document shows all four because interviewers often probe the distinction.
