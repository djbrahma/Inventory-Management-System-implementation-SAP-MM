# Project Timeline — SAP Activate, 20 Weeks

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Method:** SAP Activate · Kick-off 17-Nov-2025 · Go-live 01-Apr-2026 · Hypercare exit 31-May-2026

---

## 1. Phase Plan (Gantt)

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title SAP MM Implementation — TechMart (SAP Activate)

    section Prepare
    Kick-off, team onboarding, governance     :p1, 2025-11-17, 10d
    Project standards, environments ordered   :p2, 2025-11-24, 10d

    section Explore
    As-Is walkthroughs (5 plants)             :e1, 2025-12-01, 10d
    Fit-to-standard workshops                 :e2, 2025-12-08, 12d
    BRD finalization & sign-off               :milestone, 2025-12-19, 0d
    To-Be design + org structure decisions    :e3, 2025-12-15, 10d
    FSD drafting                              :e4, 2025-12-22, 18d
    FSD approval                              :milestone, 2026-01-16, 0d

    section Realize
    DEV baseline config (sprints 1-2)         :r1, 2026-01-05, 20d
    WRICEF build (forms, jobs, dashboard)     :r2, 2026-01-19, 25d
    Master data templates & trial loads       :r3, 2026-01-26, 20d
    Integration test cycle 1                  :r4, 2026-02-09, 10d
    Integration test cycle 2                  :r5, 2026-02-23, 5d
    Config document & role build              :r6, 2026-02-16, 12d

    section Deploy
    UAT (migrated data)                       :d1, 2026-03-02, 15d
    UAT sign-off                              :milestone, 2026-03-20, 0d
    Training (2 rounds, 45 users)             :d2, 2026-03-09, 15d
    Cutover rehearsal                         :d3, 2026-03-16, 5d
    Cutover execution                         :d4, 2026-03-27, 5d
    GO-LIVE                                   :milestone, 2026-04-01, 0d

    section Run
    Hypercare (8 weeks)                       :h1, 2026-04-01, 60d
    KPI measurement & benefits report         :h2, 2026-05-18, 14d
    Project closure                           :milestone, 2026-06-05, 0d
```

---

## 2. Milestone Register

| # | Milestone | Planned | Actual | Status |
|---|---|---|---|---|
| M1 | Kick-off complete | 21-Nov-2025 | 21-Nov-2025 | ✅ |
| M2 | BRD signed | 19-Dec-2025 | 19-Dec-2025 | ✅ |
| M3 | FSD approved | 16-Jan-2026 | 16-Jan-2026 | ✅ |
| M4 | DEV config complete | 13-Feb-2026 | 17-Feb-2026 | ✅ (+4d, absorbed — see §4) |
| M5 | Integration test exit | 27-Feb-2026 | 27-Feb-2026 | ✅ |
| M6 | UAT sign-off | 20-Mar-2026 | 20-Mar-2026 | ✅ |
| M7 | Cutover complete / Go-live | 01-Apr-2026 | 01-Apr-2026 | ✅ on time |
| M8 | Hypercare exit / closure | 05-Jun-2026 | 05-Jun-2026 | ✅ |

---

## 3. Why These Dates (Constraint-Driven Planning)

- **Backwards from 01-Apr-2026:** fiscal-year alignment (V3) fixed go-live; everything was planned right-to-left from cutover.
- **Start after Diwali season:** Oct–Nov is peak trading; the business could not release SMEs earlier — kick-off 17-Nov.
- **UAT and training overlap deliberately:** training round 1 used UAT-stable scenarios in client 210 while UAT round 2 ran in 200 — compressing 6 weeks into 3 with different clients (see [SAP Landscape](../03_System_Architecture/SAP%20Landscape.md)).
- **Cutover across quarter-end weekend:** physical counting 29–31 Mar coincided with statutory year-end count — one count served both audit and migration.

## 4. Schedule Variances & Recovery

| Variance | Impact | Recovery |
|---|---|---|
| M4 +4 days (release strategy rework after D-005 boundary defect + OBYC account list late from FI) | DEV exit slip | Integration cycle 1 scope re-sequenced (master data cases first); no downstream slip |
| Training venue clash TM50 (week of 09-Mar) | 6 users untrained on schedule | Weekend session + travel of trainer; round 2 covered gaps |
| One UAT week lost to Holi holidays (plants at 50%) | Script throughput | Pre-planned: UAT window included 3 buffer days |

## 5. Weekly Cadence (How It Was Actually Run)

| Ritual | When | Content |
|---|---|---|
| Stand-up (15 min) | Daily 09:30 | Yesterday/today/blockers per workstream |
| PM + leads sync | Mon 11:00 | Plan vs. actual, RAID review |
| Design authority | Wed 15:00 | Open design decisions (log in FSD §10) |
| SteerCo | Alt. Thu 16:00 | Milestones, risks, decisions needed |
| Transport/import window | Tue+Thu 18:00 | QAS imports batched |

---

## 6. Interview Q&A

**Q: Why 20 weeks — isn't that fast for 5 plants?** Single module (MM+FI foundation), 93% fit-to-standard, one legal entity, identical plant template ×5, and a hard fiscal-year constraint. Multi-module or multi-entity scope would be 2–3× longer.
**Q: What was the critical path?** BRD → FSD → release-strategy + OBYC config → integration test → migrated-data UAT → cutover. Master data cleansing ran as a parallel near-critical path and was the most at-risk item (client-side effort).
**Q: How do you protect a fixed go-live date?** Plan backwards, buffer inside phases (not at the end), rehearse cutover, freeze scope after FSD (CCB for exceptions), and track the critical path weekly — the +4-day M4 slip was absorbed precisely because buffers lived inside Realize.
