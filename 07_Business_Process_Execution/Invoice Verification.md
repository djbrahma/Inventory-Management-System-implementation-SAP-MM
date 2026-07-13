# Execution Guide — Logistics Invoice Verification (MIRO / MRBR)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Roles:** AP Clerk (Z_FI_AP_CLERK) enters; AP Supervisor (Z_FI_AP_SUP) releases blocks
**Mockup:** [12_Screenshots/MIRO.svg](../12_Screenshots/MIRO.svg)

---

## 1. Transaction Overview

| T-Code | Purpose |
|---|---|
| **MIRO** | Enter incoming invoice / credit memo against PO |
| MIR4 / MIR7 | Display / park invoice |
| **MRBR** | Release blocked invoices |
| MR8M | Cancel invoice document |
| MR11 | GR/IR account maintenance (residual clearing) |
| MB5S | GR/IR balances list |
| FBL1N | Vendor line items (payment status) |

**Logistics Invoice Verification (LIV)** performs the **3-way match**: PO (price basis) ↔ GR (quantity basis) ↔ Invoice. In-tolerance invoices post payable; deviations post **blocked** — payment stops, goods flow doesn't.

---

## 2. Worked Example — Invoice 5105600234 (Golden Thread, Clean Match)

**Input:** Dell tax invoice `INV-BLR-45812` dated 19.03.2026 for PO 4500000123: 25 units × ₹65,000 + 18% GST = ₹19,17,500.

### Step-by-Step (MIRO)

1. Company code `TM01`. Transaction: **Invoice**.
2. Basic data: Invoice date `19.03.2026`; Posting date `19.03.2026`; Reference `INV-BLR-45812` (duplicate-check key); Amount `19,17,500`; Currency INR; **Calculate tax ✔**, tax code `J5`.
3. PO reference tab: Purchase order `4500000123` → proposal line appears: 25 EA @ ₹65,000 = ₹16,25,000 (**GR-based IV: proposal = received quantity**).
4. Balance field shows `0.00`, traffic light green (gross − items − tax = 0).
5. **Simulate** → posting preview:

| PK | Account | Amount |
|---|---|---|
| 31 | 200001 Dell India | 19,17,500 − |
| 86 | 2151000 GR/IR clearing | 16,25,000 + |
| 40 | 1710000 GST Input Credit | 2,92,500 + |

6. **Post** → *"Document no. 5105600234 created"* — unblocked; due 17.04.2026 (baseline 18.03 + Z030).

---

## 3. Variance Scenarios

### 3.1 Price Variance → Block (tolerance PP)
Dell bills ₹66,500/unit (> +2.5%): entry posts but with **payment block R**; item appears in MRBR with variance ₹37,500. Resolution paths: vendor credit note (MIRO credit memo referencing PO) — the normal outcome; or PO price genuinely outdated → buyer corrects PO (ME22N) and supervisor releases; or accepted deviation (rare, documented) → manual release.

### 3.2 Quantity Variance → Block (DQ)
Invoice for 25, GR shows 22 (3 returned via 122): proposal shows 22; if AP forces 25, item blocks. Correct handling: post 22 now; credit memo/subsequent debit resolves the 3 with the vendor. Never pay unreceived quantity.

### 3.3 Small Difference → Auto-Post (BD)
₹40 rounding difference posts automatically to small-differences account — AP never chases paise.

### 3.4 Credit Memo (Return Follow-Up)
MIRO transaction type **Credit memo**, PO reference → return quantity proposal (122 history): Dr Vendor / Cr GR/IR + GST reversal. Closes the loop on the ₹3.2 lakh/yr unclaimed-credit leak.

---

## 4. Blocked-Invoice Release (MRBR)

Daily 11:00 run by AP Supervisor:

1. Selection: company TM01, blocking procedure "blocked due to variances".
2. List shows block reasons per line (price/qty), variance values, buyer responsible.
3. Supervisor + buyer resolve (per playbook above); release removes block → item joins next F110 run.
4. KPI: blocked > 5 days = escalation; hypercare exit value was 1 item.

**Segregation:** the clerk who entered cannot release their own blocks (role split — audit requirement).

---

## 5. Required Inputs

| Field | Rule |
|---|---|
| Reference (vendor invoice no.) | Mandatory; duplicate check key |
| Invoice/posting date | Statutory GST timing |
| Gross amount & tax code | From physical invoice; J5 default |
| PO number | Mandatory — FI-only invoices (FB60) restricted to non-PO spend categories |
| Quantity/amount per line | Only correct against proposal, never inflate |

## 6. Common Errors & Resolutions

| Error | Cause | Resolution |
|---|---|---|
| Balance not zero (red light) | Amount/tax mismatch vs. items | Verify gross incl. GST, tax code, item prices |
| "Check if invoice already entered under accounting doc…" | Duplicate reference | Genuine duplicate → discard; corrected resubmission → new reference suffix per SOP |
| No proposal quantities | GR not yet posted (GR-based IV) | Warehouse posts GR first — by design |
| Wrong vendor proposed | Alternative payee / partner functions | Verify partner tab in BP |
| Posted with wrong tax code | Manual override error | MR8M cancel + repost (GST compliance; never "adjust next month") |
| "Account 2151000 blocked for posting" | FI period/account status issue | Coordinate with FI close calendar |

## 7. Interview Questions on LIV

1. **Walk through the 3-way match with the accounts touched.** — PO price basis; GR quantity basis (Dr Stock/Cr GR-IR); invoice (Dr GR-IR + GST/Cr Vendor). Match in tolerance → payable; else payment block R.
2. **GR-based IV vs. PO-based IV?** — GR-based: invoice lines per GR, quantity ceiling = received; prevents invoice-before-delivery. PO-based: lines per PO item — permits pre-delivery invoicing (TechMart forbids it via vendor-master default).
3. **What do tolerance keys PP, DQ, BD do?** — PP price variance limits (block); DQ quantity over-billing (block); BD auto-posting of trivial differences. Values in [Inventory Configuration](../06_Configuration/Inventory%20Configuration.md) §5.
4. **When is MR11 used?** — Clearing stale GR/IR residuals where no more GR/invoice will come (e.g., final short delivery) — writes off against stock/price difference; month-end MB5S review feeds it.
5. **Invoice posts to the wrong month for GST — impact and prevention?** — Input-credit timing mismatch with GSTR filings; prevention: posting-date discipline + FI period control; correction only by MR8M + repost.
