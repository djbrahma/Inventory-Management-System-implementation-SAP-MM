# User Acceptance Testing (UAT) — Plan, Scripts & Sign-Off

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Window:** 02–20 Mar 2026 · System S4Q.200 (migrated data) · War-room: Bhubaneswar HQ + remote plant sessions

---

## 1. UAT Charter

**Purpose:** the business — not consultants — confirms the system supports their daily work end-to-end on realistic data. UAT exit is the **go/no-go input** for cutover.

| Role | People |
|---|---|
| UAT Lead | Amit Khandelwal (Head of Procurement, BPO) |
| Testers | 2 key users per plant (10), 3 buyers, 2 AP staff, 1 MDA |
| Support (no keyboard!) | MM consultants, QA engineer |
| Defect triage board | UAT Lead + PM + MM Lead, daily 17:00 |

**Entry criteria (all met 28-Feb):** integration cycles complete, Sev-1/2 defects closed, migrated master data loaded & reconciled, UAT scripts approved, testers trained on navigation basics.

**Exit criteria:** 100% scripts executed; no open Sev-1/2; Sev-3 with agreed workarounds only; business sign-off per process area.

---

## 2. UAT Scripts & Results

| Script | Business Scenario (tester narrative) | Plant/Role | Cases Touched | Result |
|---|---|---|---|---|
| UAT-01 | "Onboard a new accessory SKU and buy it for the first time" — request form → MM01 → ME11 → PR → PO → GR | MDA + T03 buyer | TC-MM-001/2, TC-PIR-001 | ✅ Pass |
| UAT-02 | "Replenish a fast mover automatically" — force stock below ROP, overnight MRP, morning MD04 review, auto-PO | TM20 buyer | TC-MRP-001, TC-PO-006 | ✅ Pass |
| UAT-03 | "Approve a big purchase from your phone/desk" — S2 two-level release incl. rejection round | Deepa Nair + Amit K. | TC-REL-002/3 | ✅ Pass (D-011 raised: email link opened GUI not Fiori — Sev-4, cosmetic, fixed) |
| UAT-04 | "Receive a normal Dell delivery at the dock" incl. GR slip print | TM20 storekeeper | TC-GR-001 | ✅ Pass |
| UAT-05 | "The truck brought more than ordered" — over-delivery refusal | TM10 storekeeper | TC-GR-003 | ✅ Pass |
| UAT-06 | "Three laptops are damaged" — 122 return + credit memo chase | TM20 + AP | TC-GR-004, TC-IV-007 | ✅ Pass |
| UAT-07 | "Move stock Bhubaneswar → Kolkata" — STO with in-transit check | TM10/TM50 | TC-STO-001 | ✅ Pass |
| UAT-08 | "Vendor bills before the credit note" — DQ block, MRBR resolution | AP clerk + supervisor | TC-IV-002/3 | ✅ Pass |
| UAT-09 | "Month-end: prove stock to Finance" — MB52 vs. GL reconciliation walk | Finance Controller | TC-RPT-001 | ✅ Pass |
| UAT-10 | "Quarterly count without closing the warehouse" — cycle count with variances | TM30 | TC-PI-001 | ✅ Pass (D-012: count sheet layout print margin — Sev-4, fixed) |
| UAT-11 | "New vendor from paperwork to first PO in one day" | MDA + buyer | TC-BP-001/2/3 | ✅ Pass |
| UAT-12 | "Try to break the rules" — SoD attempts, 501 attempt, closed-period post | QA-guided all roles | TC-AUT-001, TC-GR-006/7 | ✅ Pass |

**Execution stats:** 12 scripts × 2 rounds = 24 runs; 41 observations logged; 9 became defects (see [Bug Log](Bug%20Log.md)), 32 were training/expectation items → absorbed into the [User Manual](../10_Project_Documents/User%20Manual.md) FAQ.

---

## 3. Notable UAT Findings (What the Business Caught That Consultants Didn't)

1. **GR slip needed carton count line** — storekeepers reconcile cartons, not units, at the dock (D-009, form change).
2. **Buyers wanted PIR price visibility on the PR** before approval — solved with layout variant training, not development.
3. **Kolkata bandwidth dip at 18:00** made MIGO sluggish — infra fix (QoS rule) before go-live rather than a software defect.
4. **Reason-code descriptions** were IT-speak; reworded with warehouse vocabulary (D-013).

This section exists because *UAT that finds nothing is UAT that tested nothing.*

---

## 4. Sign-Off Record

| Process Area | Signatory (Role) | Date | Verdict |
|---|---|---|---|
| Master data & sourcing | MDA + Head of Procurement | 18-Mar-2026 | Accepted |
| Procure-to-receive | Warehouse managers (5 plants) | 19-Mar-2026 | Accepted |
| Invoice-to-pay | Finance Controller | 19-Mar-2026 | Accepted |
| Reporting & month-end | Finance Controller + CFO | 20-Mar-2026 | Accepted |
| Security/SoD | IT Manager | 20-Mar-2026 | Accepted |
| **Overall UAT** | **Head of Procurement (BPO)** | **20-Mar-2026** | **GO recommended** |

Steering Committee reviewed on 23-Mar-2026 → **GO decision** for 01-Apr-2026.

---

## 5. Interview Notes

- **Q: Who writes UAT scripts?** Business scenarios drafted by the BA with key users, in *business language* ("receive a Dell delivery"), mapped by QA to the technical case repository. Users must recognize their own workday in the scripts.
- **Q: What's the difference between a UAT defect and a training issue?** If the system contradicts the agreed design → defect. If it behaves as designed but surprises the user → training/change-management item. Triage board decides daily; both get fixed, in different backlogs.
- **Q: Would you go live with open defects?** Sev-3/4 with documented workarounds and owner/dates — yes (we did: 2 items). Open Sev-1/2 — never.
