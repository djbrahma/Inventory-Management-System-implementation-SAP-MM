# Execution Guide — Purchase Requisition (ME51N / ME52N / ME53N)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Roles:** Any authorized requester (manual PR); system (MRP PRs); approvers via ME54N/ME55
**Mockup:** [12_Screenshots/ME51N.svg](../12_Screenshots/ME51N.svg)

---

## 1. Transaction Overview

| T-Code | Purpose | Notes |
|---|---|---|
| **ME51N** | Create PR | Single-screen (header/items/details); doc type NB |
| **ME52N** | Change PR | Blocked for released items unless reset |
| **ME53N** | Display PR | Incl. release status tab |
| ME54N | Release PR (individual) | Approvers |
| ME55 | Collective release | Approver worklist by release code |
| ME5A | PR list | Reporting/monitoring |
| MD04 | Stock/requirements list | Where MRP-created PRs surface |

**A PR is an internal document** — no legal commitment; it authorizes purchasing to act, nothing more. ~68% of TechMart PRs come from MRP; this guide's example is the manual path.

---

## 2. Worked Example — Manual PR (Golden Thread Variant)

**Scenario (manual variant of PR 0010000458):** Bengaluru warehouse expects a corporate order of 25 Dell Latitude 5440; buyer raises the PR manually because the client wants confirmed allocation beyond current MRP coverage.

### Step-by-Step (ME51N)

1. Document type: `NB Purchase Requisition` (default).
2. Item 10 entry:
   - Material: `100001` → description, UoM auto-fill
   - Quantity: `25 EA`
   - Delivery date: `04.03.2026` (system validates against lead time — warning if < 14 days + GR time)
   - Plant: `TM20`, Storage location: `MW01`
   - Purchasing group: `T01` (defaulted from material)
3. **Valuation tab:** price ₹65,000 defaults from valuation/PIR → item value ₹16,25,000.
4. **Source of supply tab:** "Assign source" → fixed source `200001 Dell India` found (source list) — assigned; PIR 5300000012 linked.
5. Item text: "Allocation for XYZ Corp rollout, ref. quote TMQ-2026-118."
6. **Check** (release strategy preview shows S2 will apply) → **Save** → *"Purchase requisition 0010000458 created"*.

### What Happens Next

| Event | Where Visible |
|---|---|
| Release strategy S2 assigned, status Blocked | ME53N Release Strategy tab: codes 01, 02 pending |
| Email to Level-1 approver | WRICEF E-01 notification |
| Appears in MD04 for 100001/TM20 as `PurRqs` | Buyers see demand instantly — duplicate ordering prevented |
| After both releases: "Released for PO" | ME57/ME59N pick it up |

---

## 3. Approval Execution (ME54N)

1. Approver opens ME54N (or email link), reviews item, checks MD04 justification.
2. Clicks the release button for their code (01) → indicator moves X → 1 (S2 partial).
3. Head of Procurement repeats with code 02 → indicator G.
4. **Rejection path:** "Refuse" sets rejection indicator; requester notified; item closed or corrected & re-submitted (strategy redetermines).

---

## 4. Required Inputs

| Field | Required | Source/Rule |
|---|---|---|
| Material | ✔ (stock items) | Text-only items need acct assignment K + material group |
| Quantity / UoM | ✔ | Order-unit conversion via PIR if different |
| Delivery date | ✔ | ≥ today + planned delivery + GR time (else warning) |
| Plant / SLoc | ✔ / recommended | Determines MRP, valuation, GST place |
| Acct assignment | Only non-stock (K cost center, A asset) | Stock PRs stay blank (posting to inventory) |

## 5. Common Errors & Resolutions

| Error | Cause | Resolution |
|---|---|---|
| "Material 100001 not maintained in plant TM40" | Material not extended | MM01 extension by MDA |
| "No source found" on assign | No valid source list/PIR | Buyer creates ME11/ME01 per policy, or manual vendor at PO with justification |
| Delivery date warning 06 060 | Date inside lead time | Accept only with expedite note; MRP dates never overridden silently |
| ME52N locked: "Purchase requisition is already released" | Item released | Reset release (auth-restricted), change, re-approve |
| PR ignored by ME59N | Missing MRP indicator on source list or AutoPO flags | Check EORD MRP flag, material/vendor AutoPO |

## 6. Interview Questions on PRs

1. **PR vs. PO — the one-line answer:** PR = internal intent (no commitment); PO = external legal commitment. Approval of the PR is the demand control; release of the PO is the spend control.
2. **How does a PR created by MRP differ from a manual one?** — Creation indicator (EBAN-ESTKZ = B), source pre-assigned (source list MRP flag), quantities/dates from lot-size logic; equal thereafter.
3. **Item-wise vs. overall release?** — TechMart uses item-wise: mixed-value PRs release per item; overall release forces whole-document approval (config on doc type).
4. **Can a PR be converted partially?** — Yes: PO adopts partial quantity; EBAN tracks open PR quantity; remaining can convert later or be closed.
5. **Where do you see all open PRs pending approval for one approver?** — ME55 by release group/code, or ME5A with release-status filter (plus the daily digest email at TechMart).
