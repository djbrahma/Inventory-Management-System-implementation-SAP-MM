# Execution Guide — Goods Receipt & Goods Movements (MIGO)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Role:** Storekeeper (Z_MM_STORE_TM##) — plant-restricted
**Mockup:** [12_Screenshots/MIGO.svg](../12_Screenshots/MIGO.svg)

---

## 1. Transaction Overview

**MIGO** is the single transaction for all goods movements — the action + reference combination defines what happens:

| Action | Reference | Movement | TechMart Use |
|---|---|---|---|
| Goods Receipt | Purchase Order | 101 | Vendor delivery receipt |
| Goods Receipt | Purchase Order (STO) | 101 | Receiving leg of inter-plant transfer |
| Return Delivery | Material Document | 122 | Send goods back to vendor |
| Cancellation | Material Document | 102/… | Reverse an erroneous posting |
| Goods Issue | Cost Center | 201 | Demo units, internal consumption |
| Transfer Posting | Plant/SLoc | 301/311/344 | Transfers & stock-type changes |
| Goods Receipt | Other | 561 | Cutover opening stock (migration role only) |

Reporting companions: MB51 (movement history), MB52 (stock), MMBE (overview), MB5T (in transit), MB03 (display material doc).

---

## 2. Worked Example — GR for PO 4500000123 (Golden Thread)

**Physical event:** 18-Mar-2026, Dell truck at TM20 Dock 2 with 25 cartons + delivery note DL-88671.

### Step-by-Step (MIGO)

1. Combination: **Goods Receipt + Purchase Order**, number `4500000123` → Enter. Items populate with open quantities.
2. Header: Document date = delivery note date `18.03.2026`; Posting date `18.03.2026`; "Delivery note" field = `DL-88671`; Header text = truck/seal no.
3. Item detail check:
   - Quantity in delivery note: `25 EA` (open qty 25 — full delivery)
   - Where tab: Plant `TM20`, SLoc `MW01`, Stock type `Unrestricted`
   - Movement type `101`
4. Physical count confirms 25 cartons, no visible damage → tick **Item OK**.
5. **Check** → green; **Post** → *"Material document 5000000891 posted"*; GR slip (WE03) prints at dock printer, signed and stapled to the delivery note.

### System Effects

| Effect | Detail |
|---|---|
| Stock | TM20/MW01 unrestricted +25 EA (MATDOC) |
| Valuation | Stock value +₹16,25,000; MAP recalculated (was ₹64,822 → now ₹64,927 blended) |
| FI document | Dr 1310000 Stock ₹16,25,000 / Cr 2151000 GR/IR ₹16,25,000 |
| PO update | EKBE history +GR; open qty 0; "delivery completed" set |
| MRP | MD04 receipt element disappears (stock covers) |
| Vendor scorecard | Delivery 12 days vs. 14 promised → on-time credit |

---

## 3. Exception Playbook

### 3.1 Over-Delivery (vendor ships 27)
GR quantity capped by open qty + 5% tolerance = 26. Enter 25 (or 26 with buyer's nod); excess refused at dock, noted on the delivery note copy. *Never* park excess in a corner "for later" — that is exactly the As-Is shrinkage pattern.

### 3.2 Transit Damage Found After Unpacking (3 units)
1. MIGO **Return Delivery + Material Document** `5000000891`, item qty `3`, movement `122`, reason code `01 Damaged in transit`.
2. Post → stock −3, Cr Stock / Dr GR/IR ₹1,95,000; return slip accompanies the pickup.
3. Buyer notifies Dell; credit memo processed in MIRO when received (or replacement delivery GRs against the reopened PO quantity).

### 3.3 Wrong Posting (user entered 15 instead of 25)
Same-day: MIGO **Cancellation + Material Document** → movement 102 reverses in full; re-post correctly. Never "adjust" with a 561 or PI difference — reversal keeps the audit trail honest.

### 3.4 GR Before PO Release
Impossible by design: unreleased POs (Q1) reject GR — "Purchase order has not been released." Escalate for release; no workarounds.

---

## 4. Required Inputs

| Field | Rule |
|---|---|
| PO / material doc reference | Mandatory — 501 (no-PO receipt) is locked |
| Delivery note number | Mandatory header field (vendor paper trail) |
| Posting date | = physical receipt date; only current/previous period (MMRV) |
| Quantity | Physically counted, not copied blindly from delivery note |
| SLoc & stock type | MW01 default; blocked stock for visible-damage receipts |
| Reason code | Mandatory for 122/701/702 |

## 5. Common Errors & Resolutions

| Error | Cause | Resolution |
|---|---|---|
| "PO 45… contains no items" in MIGO | All items delivered-complete or deleted | Verify PO history; possible duplicate delivery attempt |
| "Posting only possible in periods 2026/01 and 2025/12" | Posting date in closed period | Correct date; period shift is MMPV-controlled, not ad hoc |
| "Deficit of PU GR quantity 25 EA" on 122 | Return qty exceeds received qty on that doc | Reference the correct material document/items |
| Qty > open PO qty rejected | Over-delivery beyond 5% | Receive within tolerance; buyer decides on excess |
| "Movement type 501 not allowed" | Policy lock working | Route through a PO — no exceptions |
| GR slip didn't print | Output WE03/printer issue | Re-issue from MB03 output; log ticket — never skip the paper trail |

## 6. Interview Questions on MIGO

1. **Accounting entries at 101 for a PO item with MAP control?** — Dr Stock (BSX) at PO price × qty; Cr GR/IR (WRX). MAP recalculates as (old value + GR value)/(old qty + GR qty).
2. **102 vs. 122 — both reduce stock; difference?** — 102 = cancellation of your own posting error (reverses the document). 122 = return to vendor of genuinely received goods (business event, reason-coded, drives vendor credit).
3. **What is a movement type technically?** — A 3-digit key controlling direction (receipt/issue), stock type effects, screen fields, value strings (→ OBYC keys), and reversal linkage. The control heart of MM-IM.
4. **How is the GR/IR account affected across the P2P cycle?** — Credited at GR, debited at IV; per-PO balance zero when matched. Residuals analyzed with MB5S, cleared with MR11 (e.g., final short-delivery write-offs).
5. **Why post GR at the dock in real time?** — Stock accuracy (the 99.2% KPI), instant ATP visibility for sales, and 3-way match readiness — the invoice can arrive the same day.
