# Defect / Bug Log

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Tooling:** shared defect tracker (JIRA-style); IDs D-001…; statuses New → Analyzed → Fixed → Retested → Closed
**Severity:** 1 blocker (business stopped) · 2 major (core flow broken, workaround hard) · 3 minor (workaround exists) · 4 cosmetic

---

## 1. Defect Register (Complete, Integration + UAT + Hypercare)

| ID | Found In / Date | Sev | Title | Symptom | Root Cause | Fix | Transport | Status | Retest |
|---|---|---|---|---|---|---|---|---|---|
| D-001 | INT c1 · 10-Feb | 3 | GR slip prints without SLoc description | WE03 output shows code MW01 only | Form field bound to code not text table T001L | Form fix: add text lookup | S4DK900141 | Closed | TC-GR-001 ✅ |
| D-002 | INT c1 · 11-Feb | 2 | ME59N skips validly sourced PRs | Auto-PO log "no fixed source" despite ME01 entry | Source list entries created without MRP indicator; job select requires it | Data fix + ME05 curation SOP updated | (master data) | Closed | TC-SL-002 ✅ |
| D-003 | INT c1 · 12-Feb | 3 | PO PDF amount-in-words wrong above ₹99,99,999 | "One crore…" rendered incorrectly | Custom amount-to-words routine crore handling | ABAP fix + unit tests for 4 magnitudes | S4DK900148 | Closed | TC-PO-004 ✅ |
| D-004 | INT c1 · 13-Feb | 4 | Release email subject shows technical strategy code | "Strategy S2 pending" meaningless to approvers | Notification template | Template wording change | S4DK900150 | Closed | UAT-03 ✅ |
| D-005 | INT c1 · 14-Feb | 2 | PR of exactly ₹5,00,000 gets S1 not S2 | Boundary misrouted — Head of Procurement bypassed | Classification interval "to 5,00,000" inclusive on S1 and S2 overlap resolved to first | Interval fix: S1 < 5,00,000; S2 ≥ 5,00,000 | S4DK900152 | Closed | TC-REL-005 ✅ |
| D-006 | INT c1 · 17-Feb | 3 | MB52 layout /TMFIN missing ERSA value column split | Finance can't split 3100/3040 quickly | Layout not saved with val.class subtotal | Layout rebuilt & transported | S4DK900155 | Closed | TC-RPT-001 ✅ |
| D-007 | INT c1 · 18-Feb | 2 | Storekeeper role can open ME21N in create mode | SoD breach potential | PFCG role had ME21N from a copied menu; auth check passed via M_BEST_BSA * | Role menu cleaned; M_BEST_* restricted | S4DK900159 | Closed | TC-AUT-001 ✅ |
| D-008 | INT c2 · 24-Feb | 3 | STO 351 allows issuing more than UB open qty via unit switch | Qty check bypass with alternative UoM | Missing conversion check in user exit for UB validation (custom check) | Exit corrected + regression on UoM paths | S4DK900163 | Closed | TC-STO-001 ✅ |
| D-009 | UAT · 05-Mar | 3 | GR slip lacks carton count line | Dock reconciliation is carton-based | Requirement gap (form) | Form: cartons = qty ÷ PIR pack size when maintained | S4DK900171 | Closed | UAT-04 ✅ |
| D-010 | UAT · 06-Mar | 3 | MIRO tax J5 not defaulting for TMEP POs | AP re-selects tax manually | Tax code default table missed TMEP combination | Config completed for all POrg/plant pairs | S4DK900174 | Closed | UAT-08 ✅ |
| D-011 | UAT · 09-Mar | 4 | Release email deep link opens GUI instead of Fiori | Approvers on tablets get login friction | Link template used GUI URL | Fiori intent-based URL in template | S4DK900177 | Closed | UAT-03 ✅ |
| D-012 | UAT · 11-Mar | 4 | Physical count sheet right margin clips at plant printers | Paper form unusable for long descriptions | Print form margin | Margin + font size adjusted | S4DK900180 | Closed | UAT-10 ✅ |
| D-013 | UAT · 12-Mar | 4 | Return reason texts unclear ("Deviation qualitative") | Wrong reason codes chosen | Config texts too technical | Business-worded texts | S4DK900182 | Closed | UAT-06 ✅ |
| D-014 | UAT · 13-Mar | 3 | Expired-PIR behavior surprises buyers (last-PO price adopted silently) | Old price on PO unnoticed | Working as SAP-designed; gap was awareness | Doc/training fix + weekly PIR-expiry report variant | (n/a) | Closed | TC-PIR-002 ✅ |
| D-015 | Hypercare · 02-Apr | **1** | PO emails to vendors not sent since go-live morning | Vendors received nothing day 1–2 | SCOT SMTP node in PRD misconfigured post-cutover (QAS setting not replicated) | SMTP node fixed; **output smoke test added to cutover checklist**; queued mails released | (basis) | Closed | Output monitor ✅ |
| D-016 | Hypercare · 08-Apr | 3 | MRP proposes reorder for RT01-heavy material at TM30 | One material's returns stock counted | SLoc MRP exclusion missing on that MARD (data, migration gap) | Mass check + fix script for all RT01 MARD records | (master data) | Closed | TC-MRP-003 logic ✅ |
| D-017 | Hypercare · 15-Apr | 3 | Kolkata GR slip printer intermittent | Manual reprint needed | Spool device config vs. network power saving | Printer NIC setting + spool retry | (basis) | Closed | ops ✅ |
| D-018 | Hypercare · 28-Apr | 4 | Dashboard W5 shows gross for one legacy PO | Cosmetic spend blip | Migration PO had tax in net field (manual re-key error) | Document corrected ME22N | (data) | Closed | dashboard ✅ |

---

## 2. Defect Analytics

| Dimension | Count | Insight |
|---|---|---|
| Total defects | 18 | Across 5 test/operational phases |
| By severity | Sev-1: 1 · Sev-2: 4 · Sev-3: 8 · Sev-4: 5 | Single Sev-1 was environmental (PRD output), not design |
| By origin | Config 5 · Form/ABAP 4 · Master data 3 · Auth 1 · Infra/Basis 3 · Training-doc 2 | Balanced spread; no config-quality cluster |
| Found by business (UAT+hypercare) | 10 of 18 | Business testing pulls its weight |
| Reopened after fix | 0 | Retest discipline held |

```mermaid
pie title Defects by Origin
    "Configuration" : 5
    "Forms / ABAP" : 4
    "Master data" : 3
    "Infrastructure" : 3
    "Documentation/Training" : 2
    "Authorization" : 1
```

---

## 3. Process Improvements Extracted from Defects

| Defect(s) | Permanent Improvement |
|---|---|
| D-015 | Cutover checklist gained "output smoke test" (send real test PO email from PRD before go-live declare) |
| D-002, D-016 | Master-data load validation scripts extended (MRP indicators, SLoc exclusion flags) |
| D-005 | Boundary-value tests made mandatory for any threshold config (release, tolerances) |
| D-007 | Quarterly SoD authorization scan scheduled (not just at go-live) |
| D-014 | "Working as designed ≠ working as expected" — expectation gaps get training tickets, tracked like defects |

---

## 4. Interview Notes

- **Q: Describe a serious defect from your project and how it was handled.** Use D-015: PO output silently failing in PRD on day 2 — detected via vendor call, diagnosed to SCOT config divergence between QAS and PRD, fixed in 4 hours, queued outputs released so nothing was lost, and permanently prevented by a cutover smoke test. Shows detection → fix → systemic prevention.
- **Q: Severity vs. priority?** Severity = business impact of the defect; priority = order of fixing given go-live dates. D-012 (Sev-4) got high priority pre-go-live because counting starts day 1; some Sev-3s waited for hypercare.
- **Q: What does "0 reopened" indicate?** Fixes were retested against the original failing case plus regression on the surrounding chain — not just "developer says done."
