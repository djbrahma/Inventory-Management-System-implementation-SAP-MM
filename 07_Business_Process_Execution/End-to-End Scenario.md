# End-to-End Scenario — The Golden Thread, Fully Executed

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Scope:** one complete P2P cycle with every document, screen, table, and accounting entry — the scenario used for integration test IT-SC-01 and UAT demo day.

---

## 1. Business Story

XYZ Corp (a Bengaluru IT-services client) orders 25 Dell Latitude 5440 laptops for an office rollout. TM20's stock (6 EA) is below both the demand and the reorder point (15). The system replenishes via the full automated chain; three units arrive damaged, exercising the exception paths too.

**Cast:** MRP (nightly job) · Ravi (TM20 storekeeper) · Priya N. (buyer, T01) · Deepa Nair (TM20 warehouse manager, release 01) · Amit Khandelwal (Head of Procurement, release 02) · Kavita (AP clerk) · Meera Joshi (AP supervisor).

---

## 2. Timeline of Documents

| # | Date (2026) | Event | Transaction | Document | Value |
|---|---|---|---|---|---|
| 1 | 02.03 01:00 | MRP Live detects shortfall at TM20 | MD01N | PR **0010000458** (25 EA) | ₹16,25,000 |
| 2 | 02.03 09:20 | L1 release | ME54N | PR ind. X→1 | |
| 3 | 02.03 14:05 | L2 release | ME54N | PR ind. 1→G | |
| 4 | 03.03 07:30 | Auto-conversion | ME59N | PO **4500000123** | ₹16,25,000 net |
| 5 | 03.03 10:40 | PO release | ME29N | ind. G; output sent | ₹19,17,500 gross |
| 6 | 04.03 | Dell acknowledges, promises 16.03 | ME22N confirmations | AB confirmation | |
| 7 | 18.03 11:15 | Goods receipt 25 EA | MIGO 101 | Mat doc **5000000891** + FI doc 5000000891/TM01 | ₹16,25,000 |
| 8 | 18.03 16:30 | 3 units transit-damaged (found at unboxing) | MIGO 122 ref. 5000000891 | Mat doc **5000000902** | −₹1,95,000 |
| 9 | 19.03 12:10 | Invoice entry (25 units billed) | MIRO | Inv **5105600234** posted **blocked** (DQ: billed 25, net received 22) | ₹19,17,500 |
| 10 | 24.03 | Dell credit note for 3 units | MIRO credit memo | **5105600251** | −₹2,30,100 |
| 11 | 24.03 14:00 | Block released after credit balances | MRBR | payment block removed | |
| 12 | 15.04 | Payment run | F110 | clearing doc | net ₹16,87,400 |

*(Step 9 deliberately shows the realistic case: vendor bills the shipped 25 before learning of the return; DQ block + credit memo resolve it — this exact flow was UAT script UAT-08.)*

---

## 3. Stock & Value Ledger Through the Scenario (Material 100001 @ TM20)

| After Step | Unrestricted Qty | Stock Value | MAP | GR/IR Balance (PO 123) | Vendor Open Items |
|---|---|---|---|---|---|
| Start | 6 | ₹3,88,932 | 64,822 | 0 | 0 |
| 7 (GR 25) | 31 | ₹20,13,932 | 64,965* | −16,25,000 | 0 |
| 8 (return 3) | 28 | ₹18,19,022 | 64,965 | −14,30,000 | 0 |
| 9 (invoice 25, blocked) | 28 | ₹18,19,022 | 64,965 | +1,95,000 | −19,17,500 (blocked) |
| 10 (credit 3) | 28 | ₹18,19,022 | 64,965 | 0 | −16,87,400 |
| 12 (payment) | 28 | ₹18,19,022 | 64,965 | 0 | 0 |

\* MAP blend: (3,88,932 + 16,25,000) ÷ 31 = 64,965.

**Teaching point:** the GR/IR account tells the story — credit at GR, reduced by the return, over-debited by the 25-unit invoice, squared by the credit memo. Zero at the end = clean 3-way reconciliation.

---

## 4. Complete Accounting Trail

| Step | Doc | Dr | Cr |
|---|---|---|---|
| GR 101 | 5000000891 | Stock (1310000) 16,25,000 | GR/IR (2151000) 16,25,000 |
| Return 122 | 5000000902 | GR/IR 1,95,000 | Stock 1,95,000 |
| Invoice | 5105600234 | GR/IR 16,25,000 · GST input (1710000) 2,92,500 | Vendor 200001 19,17,500 |
| Credit memo | 5105600251 | Vendor 2,30,100 | GR/IR 1,95,000 · GST input 35,100 |
| Payment F110 | 2000000517 | Vendor 16,87,400 | Bank clearing 16,87,400 |

---

## 5. Where to See Everything (Audit Walk)

| Question | Transaction / View |
|---|---|
| Full document flow of the PO | ME23N → PO history tab (EKBE): GR, return, invoice, credit |
| Why was the PR created? | ME53N → creation indicator B (MRP), MD04 history |
| Who approved what, when? | ME53N/ME23N release strategy tab + change docs |
| Movement history of 100001 | MB51 (docs 5000000891, 5000000902) |
| Current stock | MMBE / MB52 |
| Invoice & block history | MIR4 5105600234, MRBR log |
| Vendor balance | FBL1N vendor 200001 |
| The email actually sent to Dell | PO output record + GOS attachment (PDF archived) |

---

## 6. Integration-Test Assertions (IT-SC-01, All Passed)

1. MRP proposal quantity = max stock − available (31 − 6 = 25). ✔
2. Strategy S2 sequence enforced (02 impossible before 01). ✔
3. ME59N conversion touchless with source + PIR. ✔
4. PO output only after ME29N release. ✔
5. GR posts BSX/WRX correctly per OBYC simulation. ✔
6. MAP recalculation formula verified to the paisa. ✔
7. DQ block fired on step 9; release impossible for entering clerk. ✔
8. Credit memo re-balanced GR/IR to zero. ✔
9. F110 selected the net amount on the due date. ✔
10. All documents interlinked (document flow complete). ✔

---

## 7. Interview Narration (60-Second Version)

> "Let me walk one real cycle: MRP found Bengaluru below reorder point and created a requisition for 25 laptops overnight. It carried a fixed Dell source, went through our two-level value release, and auto-converted to a PO priced from the info record — nobody typed a price. The PO released and emailed itself to Dell as PDF. At the dock, the storekeeper posted the receipt in MIGO — stock and FI updated in the same second, Dr Stock, Cr GR/IR. Three damaged units went back with movement 122. Dell had already billed all 25, so the invoice blocked on quantity variance — exactly as designed — and the credit note cleared it. GR/IR netted to zero, payment ran on day 30. Every step is one document chain you can audit from MD04 to the bank clearing."
