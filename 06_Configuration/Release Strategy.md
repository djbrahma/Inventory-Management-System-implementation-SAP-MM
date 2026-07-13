# Configuration — Release Strategy (PR & PO Approval)

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transport series:** CFG-REL-* (S4DK9000xx)
**Business requirement:** BR-PR-02 — purchases ≥ ₹1,00,000 need managerial approval; ≥ ₹5,00,000 additionally the Head of Procurement.

---

## 1. Concept

The release (approval) strategy is SAP's built-in workflow for purchasing documents. It uses the **classification system**: characteristics describe document attributes (value, type…), a class groups them, and strategies define who releases in which sequence when the attributes match. TechMart uses **item-wise PR release** and **header-level PO release** (POs release at header by SAP design).

```mermaid
flowchart LR
    A["Characteristics<br/>(what to evaluate)"] --> B["Class ZMM_REL<br/>(032)"]
    B --> C["Release Groups<br/>P1 (PR) · P2 (PO)"]
    C --> D["Release Codes<br/>01 Manager · 02 Proc Head"]
    D --> E["Release Strategies<br/>S1 / S2 (PR) · Q1 (PO)"]
    E --> F["Classification values<br/>(₹ thresholds)"]
    F --> G["Release Indicators<br/>X blocked → G released"]
```

---

## 2. Characteristics (CT04)

| Characteristic | Table Field (via SAP structure) | Data Type | Used For |
|---|---|---|---|
| `ZMM_PR_VALUE` | CEBAN-GSWRT (item value) | CURR INR | PR item value threshold |
| `ZMM_PR_DOCTYPE` | CEBAN-BSART | CHAR | Restrict to NB |
| `ZMM_PO_VALUE` | CEKKO-GNETW (total net order value) | CURR INR | PO value threshold |
| `ZMM_PO_DOCTYPE` | CEKKO-BSART | CHAR | NB (UB STOs exempt — internal moves) |

*(Communication structures CEBAN/CEKKO are the interview keyword: release strategy characteristics must reference their fields.)*

## 3. Classes (CL02)

| Class | Type | Characteristics |
|---|---|---|
| `ZMM_REL_PR` | 032 | ZMM_PR_VALUE, ZMM_PR_DOCTYPE |
| `ZMM_REL_PO` | 032 | ZMM_PO_VALUE, ZMM_PO_DOCTYPE |

## 4. Release Groups, Codes, Indicators

- **IMG:** Purchasing → Purchase Requisition → Release Procedure → Procedure with Classification (and the same under Purchase Order)

| Object | Value | Description |
|---|---|---|
| Release group (PR) | `P1` → class ZMM_REL_PR | Item-wise release ✔ |
| Release group (PO) | `P2` → class ZMM_REL_PO | |
| Release code | `01` | Department/Warehouse Manager |
| Release code | `02` | Head of Procurement |
| Release indicator | `X` | Blocked — no follow-on documents |
| Release indicator | `1` | Partially released (after code 01 in S2) |
| Release indicator | `G` | Released — PO creation / output allowed |

**Changeability:** indicator X/1 set to "changeable, new strategy determination on change" (value/qty change after release ⇒ re-approval — tested TC-REL-004).

## 5. Strategies & Thresholds

### 5.1 PR Strategies (group P1)

| Strategy | Trigger (classification) | Sequence | Effect |
|---|---|---|---|
| *(none)* | item value < ₹1,00,000 | — | Auto-released on save |
| `S1` | ₹1,00,000 ≤ value < ₹5,00,000, type NB | 01 | One approval |
| `S2` | value ≥ ₹5,00,000, type NB | 01 → 02 (prerequisite: 01 first) | Two sequential approvals |

### 5.2 PO Strategy (group P2)

| Strategy | Trigger | Sequence | Effect |
|---|---|---|---|
| `Q1` | net value ≥ ₹5,00,000, type NB | 02 | Head of Procurement releases in ME29N before output |

### 5.3 Golden-Thread Determination Example

PR 0010000458, item ₹16,25,000, type NB → class values match S2 → indicator X. After Manager (01) release: indicator 1. After Proc Head (02): indicator G → convertible. The resulting PO 4500000123 (₹16,25,000 ≥ ₹5,00,000) → strategy Q1 → ME29N release by Proc Head → output triggers.

---

## 6. Who Holds Which Code (Authorization M_EINK_FRG)

| Role | Release Code | Users |
|---|---|---|
| Z_MM_REL_L1 | P1/01 | 5 warehouse managers + 2 department heads |
| Z_MM_REL_L2 | P1/02 + P2/02 | Head of Procurement (+ CFO as substitute) |

Substitution: HR-maintained substitute activated during leave (prevented two stalled approvals during Diwali-planning leave in May 2026).

**Notification (WRICEF E-01):** on strategy assignment, a workflow step emails the pending approver a direct ME54N/ME29N link; daily reminder digest for items pending > 24h.

---

## 7. Verification Matrix (from UAT)

| Test | Document Value | Expected | Result |
|---|---|---|---|
| TC-REL-001 | PR ₹85,000 | No strategy, auto-released | ✔ |
| TC-REL-002 | PR ₹2,40,000 | S1, blocked until code 01 | ✔ |
| TC-REL-003 | PR ₹16,25,000 | S2, sequential 01→02, 02 impossible before 01 | ✔ |
| TC-REL-004 | Released PR qty +40% | Strategy re-determined, back to X | ✔ |
| TC-REL-005 | PO ₹7,80,000 | Q1 blocks output until ME29N | ✔ |

---

## 8. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Characteristic bound to wrong field (EBAN instead of CEBAN) | Strategy never determined — silent | Always CEBAN/CEKKO structures; test every threshold boundary |
| Gaps/overlaps in value intervals | Documents skip approval or match two strategies | Contiguous intervals: <1L / 1–5L / ≥5L, boundary tests in UAT |
| Overall-release PRs with mixed-value items | Highest item forces whole PR through senior approval | Item-wise release chosen deliberately |
| Release codes assigned to people, not roles | Joiner/leaver churn breaks approvals | PFCG roles + HR substitution |
| Forgetting indicator changeability config | Post-release edits sneak through without re-approval | "Changeable + re-determination" set and tested |
| No OMGQCK-style consistency check after transport | Strategy works in DEV, dead in QAS (class transport gap) | Classification data (CL24N values) verified in every system after import |

---

## 9. Interview Q&A

**Q: Describe the objects of a classification-based release strategy in order.**
Characteristics (on CEBAN/CEKKO fields) → class type 032 → release group (binds class to PR/PO) → release codes → strategies with prerequisites → classification values → release indicators. Exactly §1's diagram — draw it.

**Q: PR release vs. PO release — where does each act?**
PR: item-level (or overall), gates conversion to PO. PO: **header-level only**, gates output/legal commitment to the vendor. TechMart uses both: PR for internal demand control, PO as final commercial control.

**Q: What happens when a released PO is changed?**
If the changed value crosses into (or within) a strategy and indicators are set changeable, the release resets and output is blocked until re-released; version management records the change. Demonstrated in TC-REL-004's PO variant.

**Q: Why not SAP Business Workflow / flexible workflow for approvals?**
Classic classification strategy met the two-level value requirement with zero custom flow logic, is transparent to auditors (T16FS tables), and the support market knows it cold. Flexible workflow is the noted successor at the next release upgrade (AD-04).
