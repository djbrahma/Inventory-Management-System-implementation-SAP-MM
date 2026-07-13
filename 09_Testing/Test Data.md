# Test Data Catalogue

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Systems:** S4D.110 (unit) · S4Q.200 (integration/UAT — migrated-data copies)
**Principle:** test data is *designed*, versioned, and reset-able — never "whatever was left from yesterday".

---

## 1. Naming & Isolation Conventions

| Convention | Rule |
|---|---|
| Test materials | Created in 1001xx block, description prefix `TST-` in unit client; UAT uses real migrated materials |
| Test vendors | 2001xx block, names prefixed `TST-` |
| Test users | `TSTBUYER1`, `TSTSTORE1`, `TSTAPCLERK`, `TSTAPSUP`, `TSTMGR1`, `TSTPROCHD` — one per role, matching PFCG roles exactly |
| Documents | Item text starts `[TC-xxx]` so evidence screenshots trace to cases |
| Reset | Unit client D110 rebuilt from D100 after each sprint; Q200 stock corrections via inventory docs only (no deletions) |

---

## 2. Master Data Sets

### TD-MAT — Materials

| Set | Material | Description | Type/Group | Plant(s) | Key Values |
|---|---|---|---|---|---|
| TD-MAT-01 | 100101 | TST-Laptop A (Latitude clone) | HAWA/LAPT | TM20 (+TM30 for extension test) | MAP ₹65,000 · ROP 15 · Max 31 · SS 5 · PDT 14 |
| TD-MAT-02 | 100102 | TST-Adapter 65W | ERSA/ACCS | TM10 | Val. class 3040 check |
| TD-MAT-03 | 100103 | TST-Switch B (source-list-required) | HAWA/NETW | TM20 | Flag on, no ME01 entries initially |
| TD-MAT-04 | 100104 | TST-Mouse C (rounding) | HAWA/MOUS | TM10 | Rounding profile ×20 |

### TD-VEN — Vendors

| Set | Vendor | Name | Roles | Key Values |
|---|---|---|---|---|
| TD-VEN-01 | 200101 | TST-Alpha Distributors | 000000+FLVN00+FLVN01(TMCP) | Z030 · GR-IV ✔ · email to test mailbox `po-test@techmart.example` |
| TD-VEN-02 | 200102 | TST-Beta Components | FLVN01 TMCP only initially | For POrg-extension error case |
| TD-VEN-03 | 200103 | TST-Gamma (blocked) | All roles + source-list block entry | Blocked-vendor scenarios |

### TD-PIR / TD-SL

| Set | Content |
|---|---|
| TD-PIR-01 | PIR 200101+100101 TMCP/TM20: ₹65,000, PDT 14, validity current quarter, tax J5 |
| TD-PIR-02 | PIR with validity ended yesterday (expiry behavior) |
| TD-SL-01 | Source list 100101/TM20: fixed 200101, MRP indicator 1 |
| TD-SL-02 | 100103/TM20: intentionally empty (requirement-flag error case) |

---

## 3. Release-Strategy Value Sets (Boundary Design)

| Set | PR/PO Value | Expected Strategy |
|---|---|---|
| TD-REL-A | ₹85,000 | none (auto-release) |
| TD-REL-B | ₹2,40,000 | S1 |
| TD-REL-C | ₹16,25,000 | S2 |
| TD-REL-D | ₹99,999 · ₹1,00,000 · ₹4,99,999 · ₹5,00,000 | none · S1 · S1 · S2 (exact boundaries) |
| TD-REL-E | PO ₹7,80,000 | Q1 |

Boundary testing of TD-REL-D is what caught defect D-005 (interval overlap at exactly ₹5,00,000) — the classic off-by-inclusive error.

---

## 4. Transactional Scenario Data

| Set | Purpose | Content |
|---|---|---|
| TD-MRP-01 | ROP breach | 100101/TM20 stock adjusted to 6 EA (below ROP 15) via 561/562 in unit client |
| TD-STO-01 | Two-step STO | 10 × 100104 available at TM10/MW01; UB order TM10→TM50 |
| TD-PI-01 | Physical inventory | Count sheet: 100104 book 96 count 98 (+2); 100102 book 66 count 65 (−1) |
| TD-IV-05 | PRD split test | GR 20 @ ₹100; issue 15 (stock 5 remains); invoice @ ₹110 → ₹50 to stock, ₹150 to PRD |
| IT-SC-01 | Golden thread | Full chain per [End-to-End Scenario](../07_Business_Process_Execution/End-to-End%20Scenario.md) with TST- objects in cycle 1, migrated real data in UAT |

---

## 5. UAT Data Approach (Q200)

- Master data = **real migrated data** (the same LTMC loads rehearsed for cutover) — UAT doubles as migration validation.
- Opening stock = trial-load of the Feb-2026 physical sample counts.
- Each UAT script names its exact materials/vendors (see [UAT.md](UAT.md)) — no improvisation, so results are comparable across testers.
- GST numbers, bank details masked per data-protection policy (masking script run post-refresh).

---

## 6. Interview Notes

- **Q: Why design boundary-value sets explicitly?** Release strategies, tolerances, and number ranges fail at edges, not midpoints. TD-REL-D found the only config defect that would have leaked spend approval.
- **Q: How do you keep tests repeatable when documents can't be deleted in SAP?** Fresh document chains per run (new PR→PO→GR), stock reset by compensating movements, client rebuilds between sprints; never edit old documents to "reuse" them.
- **Q: Why run UAT on migrated data instead of clean test data?** It validates the migration itself and surfaces real-data surprises (odd UoMs, long names, missing GSTINs) before cutover — half of UAT's value.
