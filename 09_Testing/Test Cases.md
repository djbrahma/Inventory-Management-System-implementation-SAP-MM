# Test Case Repository (54 Cases)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**System:** S4Q.200 (integration & UAT), S4D.110 (unit)
**Test data:** [Test Data.md](Test%20Data.md) · UAT results: [UAT.md](UAT.md) · Defects: [Bug Log.md](Bug%20Log.md)

---

## 1. Test Strategy Summary

| Level | Scope | Executed By | Cycle |
|---|---|---|---|
| Unit (TC-CFG, per-transaction) | Single config object / transaction | MM consultants | Realize sprints |
| Integration (TC-* chains, IT-SC scenarios) | Cross-module document chains incl. FI postings | Consultants + key users | 09–27 Feb 2026 (2 cycles) |
| UAT | Business scripts on migrated data | Business key users | 02–20 Mar 2026 |
| Regression (post-fix) | Impacted chains re-run | QA engineer | Continuous |

**Conventions:** Priority H/M/L = business criticality; Severity (on failure) 1–4; Status is the final state after cycle 2 / regression. Every case cites the requirement it verifies (RTM link).

---

## 2. Master Data (10 cases)

| ID | Module | Objective | Key Steps | Input (Test Data) | Expected Result | Actual Result | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-MM-001 | Material | Create HAWA material with all views | MM01 full view set | TD-MAT-01 (Latitude 5440 clone) | Material in range 100001+, MARA/MARC/MBEW created | As expected — 100101 created | H | — | ✅ Pass |
| TC-MM-002 | Material | Mandatory-field enforcement | MM01 omit material group | TD-MAT-01 minus group | Save blocked with required-field error | Blocked correctly | H | — | ✅ Pass |
| TC-MM-003 | Material | Extend material to second plant | MM01 extend 100101 → TM30 | Views: Purch/MRP/Acct | MARC/MBEW for TM30 created; TM20 untouched | As expected | H | — | ✅ Pass |
| TC-MM-004 | Material | ERSA valuation class control | MM01 ERSA item | TD-MAT-02 adapter | Only 3040 selectable (acct cat. ref.) | As expected | M | — | ✅ Pass |
| TC-MM-005 | Material | Mass ROP change | MM17 on 5 materials | ROP +20% list | MARC updated, change docs logged | As expected | M | — | ✅ Pass |
| TC-BP-001 | Vendor | Create BP with 3 roles | BP create org, roles 000000/FLVN00/FLVN01 | TD-VEN-01 | BP 200101; LFA1/LFB1/LFM1 synced (CVI) | As expected | H | — | ✅ Pass |
| TC-BP-002 | Vendor | PO blocked for missing POrg extension | ME21N with vendor lacking TMSP data | TD-VEN-01, POrg TMSP | Error "vendor not created for POrg" | As expected | H | — | ✅ Pass |
| TC-BP-003 | Vendor | GR-based IV default flows to PO | BP flag on → ME21N | TD-VEN-01 | PO item invoice tab: GR-based IV ✔ preselected | As expected | H | — | ✅ Pass |
| TC-PIR-001 | Info Record | PIR price adopted on PO | ME11 then ME21N | TD-PIR-01 ₹65,000 | PO net price ₹65,000 without manual entry | As expected | H | — | ✅ Pass |
| TC-PIR-002 | Info Record | Expired conditions handling | PIR validity ended | Validity to yesterday | Warning; last-PO price proposed | As expected (see D-014 doc fix) | M | — | ✅ Pass |

## 3. Source List & Sourcing (4 cases)

| ID | Module | Objective | Key Steps | Input | Expected Result | Actual Result | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-SL-001 | Sourcing | Fixed source auto-assigned to PR | ME51N for source-listed material | 100101/TM20 | Source 200101 assigned automatically | As expected | H | — | ✅ Pass |
| TC-SL-002 | Sourcing | MRP indicator passes source to auto-PR | MD01N run | TD-MRP-01 stock < ROP | MRP PR carries vendor; ME59N eligible | **Cycle 1 FAIL** (flag missing) → fixed → Pass | H | 2 | ✅ Pass |
| TC-SL-003 | Sourcing | Blocked vendor rejected on PO | ME21N with blocked vendor | 100004-clone + blocked entry | Hard error 06 720 | As expected | H | — | ✅ Pass |
| TC-SL-004 | Sourcing | Source-list requirement enforcement | Flagged material, no entries | TD-MAT-03 | PO blocked until ME01 maintained | As expected | M | — | ✅ Pass |

## 4. Purchase Requisition & Release (8 cases)

| ID | Module | Objective | Key Steps | Input | Expected Result | Actual Result | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-PR-001 | PR | Manual PR with source & valuation | ME51N | 25 EA TD-MAT-01 | PR value ₹16.25L; source assigned | As expected | H | — | ✅ Pass |
| TC-PR-002 | PR | Delivery-date lead-time warning | Date inside lead time | +5 days | Warning 06 060, saveable | As expected | L | — | ✅ Pass |
| TC-PR-003 | PR | Partial PO conversion tracks open qty | ME21N adopt 10 of 25 | PR from TC-PR-001 | EBAN open qty 15; second PO possible | As expected | M | — | ✅ Pass |
| TC-REL-001 | Release | Below-threshold auto-release | PR ₹85,000 | TD-REL-A | No strategy; immediately convertible | As expected | H | — | ✅ Pass |
| TC-REL-002 | Release | S1 single-level at ₹2.4L | ME51N + ME54N code 01 | TD-REL-B | Blocked → released by 01 only | As expected | H | — | ✅ Pass |
| TC-REL-003 | Release | S2 sequence enforcement | Attempt code 02 before 01 | TD-REL-C ₹16.25L | 02 rejected until 01 done; then G | As expected | H | — | ✅ Pass |
| TC-REL-004 | Release | Re-determination on change | Released PR qty +40% | TD-REL-B | Strategy resets to X; re-approval required | As expected | H | — | ✅ Pass |
| TC-REL-005 | Release | Boundary values (₹1,00,000 / ₹5,00,000 exact) | 3 PRs at 99,999/1,00,000/5,00,000 | TD-REL-D | none / S1 / S2 respectively | **Cycle 1 FAIL** at 5,00,000 (interval overlap) → config fix → Pass | H | 2 | ✅ Pass |

## 5. Purchase Order (7 cases)

| ID | Module | Objective | Key Steps | Input | Expected Result | Actual Result | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-PO-001 | PO | Create PO referencing PR | ME21N doc overview | Released TC-PR-001 | All data inherited; PR closed for adopted qty | As expected | H | — | ✅ Pass |
| TC-PO-002 | PO | POrg–plant responsibility check | TMEP + TM20 | — | Hard error | As expected | H | — | ✅ Pass |
| TC-PO-003 | PO | PO release Q1 gates output | ME21N ₹7.8L, check output queue | TD-REL-E | No output until ME29N | As expected | H | — | ✅ Pass |
| TC-PO-004 | PO | PDF output content & email | Release → output | TD-VEN-01 email | Correct form: GSTIN block, INR words, T&C; mail logged | Cycle 1: amount-in-words defect (D-003) → Pass | H | 3 | ✅ Pass |
| TC-PO-005 | PO | ME22N change resets release | Qty +10 after release | TC-PO-003 PO | Strategy re-determined; output blocked | As expected | H | — | ✅ Pass |
| TC-PO-006 | PO | ME59N auto-conversion | Batch run | Sourced released MRP PRs | POs created touchless; log clean | As expected | H | — | ✅ Pass |
| TC-PO-007 | PO | Open-PO visibility prevents duplicates | ME2M + MD04 check | Open PO on 100101 | Coverage visible; SOP checkpoint demonstrable | As expected | M | — | ✅ Pass |

## 6. STO / Transfers (3 cases)

| ID | Module | Objective | Key Steps | Input | Expected | Actual | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-STO-001 | STO | Two-step UB flow with in-transit | ME21N UB → MIGO 351 → MB5T → MIGO 101 | TD-STO-01 TM10→TM50 | In-transit visible between steps; final stock at TM50 | As expected | H | — | ✅ Pass |
| TC-STO-002 | STO | STO exempt from PO release | UB ₹6L | — | No Q1 strategy (doc type filter) | As expected | M | — | ✅ Pass |
| TC-TRF-001 | Transfer | 311 SLoc move, no FI doc | MIGO 311 MW01→FG01 | 10 × TD-MAT-01 | Quantity moves; no accounting document | As expected | M | — | ✅ Pass |

## 7. Goods Receipt & Inventory (9 cases)

| ID | Module | Objective | Key Steps | Input | Expected | Actual | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-GR-001 | GR | GR against PO: stock+FI+history | MIGO 101 | TC-PO-001 PO | Mat+FI docs; Dr 1310000/Cr 2151000; EKBE updated | As expected | H | — | ✅ Pass |
| TC-GR-002 | GR | MAP recalculation | GR at different price | ₹66,000 PO | MAP blended exactly | As expected | H | — | ✅ Pass |
| TC-GR-003 | GR | Over-delivery tolerance 5% | GR 27 vs. PO 25 | — | Rejected; 26 accepted max | As expected | H | — | ✅ Pass |
| TC-GR-004 | GR | Return to vendor 122 with reason | MIGO 122 ref. mat doc | 3 EA, reason 01 | Stock −3; Cr stock/Dr GR-IR; reason mandatory | As expected | H | — | ✅ Pass |
| TC-GR-005 | GR | Cancellation 102 full reversal | MIGO cancel | TC-GR-001 doc | Mirror document; stock/FI restored | As expected | H | — | ✅ Pass |
| TC-GR-006 | GR | 501 locked by policy | MIGO others 501 | any | Movement not permitted (auth/config) | As expected | H | — | ✅ Pass |
| TC-GR-007 | GR | Posting-period control | Posting date in closed period | 2 months back | Rejected MMRV rule | As expected | M | — | ✅ Pass |
| TC-GR-008 | GR | GR blocked for unreleased PO | MIGO on Q1-pending PO | TC-PO-003 pre-release | Error: PO not released | As expected | H | — | ✅ Pass |
| TC-PI-001 | Phys. Inv | Count & difference posting | MI01→MI04→MI07 | TD-PI-01 variance +2/−1 | 701/702 docs; GBB-INV postings; MI20 reflects | As expected | H | — | ✅ Pass |

## 8. Invoice Verification (8 cases)

| ID | Module | Objective | Key Steps | Input | Expected | Actual | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-IV-001 | LIV | Clean 3-way match posts unblocked | MIRO vs. TC-GR-001 | Invoice = PO ₹ & GR qty | Posted; GR/IR zero; due date per Z030 | As expected | H | — | ✅ Pass |
| TC-IV-002 | LIV | Price variance blocks (PP) | Invoice +₹1,500/EA | > 2.5% | Posted blocked R; MRBR lists it | As expected | H | — | ✅ Pass |
| TC-IV-003 | LIV | Quantity over-billing blocks (DQ) | Invoice 25 vs. GR 22 | forced qty | Blocked; released only after credit/GR | As expected | H | — | ✅ Pass |
| TC-IV-004 | LIV | GR-based IV prevents pre-GR invoice | MIRO before GR | fresh PO | No proposal; cannot post | As expected | H | — | ✅ Pass |
| TC-IV-005 | LIV | Price difference with consumed stock → PRD | Invoice variance, stock partially issued | TD-IV-05 | Split: stock coverage portion to 1310000, rest to 5440000 | As expected | M | — | ✅ Pass |
| TC-IV-006 | LIV | Duplicate invoice check | Same reference twice | INV-TST-77 | Warning/block per config | As expected | H | — | ✅ Pass |
| TC-IV-007 | LIV | Credit memo for 122 return | MIRO credit memo | TC-GR-004 return | Dr vendor/Cr GR-IR; GR/IR zero | As expected | H | — | ✅ Pass |
| TC-IV-008 | LIV | Small difference auto-post (BD) | Invoice +₹40 | — | Posts unblocked; diff to small-diff account | As expected | L | — | ✅ Pass |

## 9. MRP (3 cases)

| ID | Module | Objective | Key Steps | Input | Expected | Actual | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-MRP-001 | MRP | ROP breach creates PR sized to max | MD01N | TD-MRP-01: stock 6 < ROP 15, max 31 | PR for 25 EA | As expected | H | — | ✅ Pass |
| TC-MRP-002 | MRP | Open PO suppresses new proposal | Existing PO covers | stock 6 + PO 25 | No new PR | As expected | H | — | ✅ Pass |
| TC-MRP-003 | MRP | RT01 exclusion from availability | Returns stock only | 10 EA in RT01 | MRP still proposes (RT01 excluded) | **Cycle 1 FAIL** (indicator missing on MARD) → fixed → Pass | M | 3 | ✅ Pass |

## 10. Authorization & Reports (2 cases)

| ID | Module | Objective | Key Steps | Input | Expected | Actual | Prio | Sev | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-AUT-001 | Security | SoD: buyer cannot MIGO; storekeeper cannot ME21N; clerk cannot MRBR-release | Attempt matrix | 4 test users | All denials correct (S_TCODE/M_* objects) | Cycle 1: storekeeper had ME21N display→create gap (D-007) → Pass | H | 2 | ✅ Pass |
| TC-RPT-001 | Reporting | MB52/MMBE/MB5B/ME2N consistency | Post known movements, compare | IT-SC-01 data | All reports agree with document trail | As expected | M | — | ✅ Pass |

---

## 11. Summary Statistics

| Metric | Value |
|---|---|
| Total test cases | **54** |
| Passed final | 54 (100%) |
| Failed in cycle 1 → fixed | 5 (TC-SL-002, TC-REL-005, TC-PO-004, TC-MRP-003, TC-AUT-001) |
| Requirements covered (Must) | 100% (RTM in FSD) |
| Integration scenarios | IT-SC-01 golden thread (10 assertions), IT-SC-02 STO chain, IT-SC-03 month-end close |

**Interview note:** the healthiest sign in this repository is *which* cases failed first time — boundary values, an MRP indicator, an authorization gap, a form defect. Exactly the classes of defect real projects find; anyone claiming a zero-defect cycle 1 hasn't tested.
