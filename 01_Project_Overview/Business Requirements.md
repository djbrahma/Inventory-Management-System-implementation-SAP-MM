# Business Requirements Summary

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Document Version:** 1.1 (Final)
**Related document:** The full formal BRD with sign-offs is in [10_Project_Documents/BRD.md](../10_Project_Documents/BRD.md). This file is the working summary used by the functional team.

---

## 1. Purpose

This document captures **what the business needs**, in business language, before any SAP design decisions are made. Each requirement carries an ID that is traced through the FSD, configuration, and test cases — the requirement traceability matrix (RTM) guarantees nothing agreed with the business is silently dropped.

---

## 2. Requirement Gathering Approach

| Activity | Participants | Output |
|---|---|---|
| Kick-off workshop (Bhubaneswar HQ) | CEO, CFO, Head of Procurement, 5 warehouse managers | Vision, pain points, KPI baseline |
| Process walkthroughs (each warehouse, 1 day) | Warehouse managers, storekeepers | As-Is process maps, volumetrics |
| Procurement deep-dive (2 days) | Procurement team (8 buyers) | PR/PO workflows, approval matrix, vendor list |
| Finance workshop (1 day) | AP team, Finance Controller | Invoice matching rules, payment terms, GL mapping |
| Requirement playback session | All stakeholders | Signed requirement list (this document) |

**Volumetrics captured:** ~350 POs/month, ~40 active SKU families (≈420 sellable SKUs, 40 modeled in Phase 1 pilot scope), ~1,100 goods movements/month, 16 active vendors, 5 warehouses, 45 system users.

---

## 3. Business Requirements

Priority: **M** = Must have (go-live blocker), **S** = Should have, **C** = Could have (Phase 2 candidate).

### 3.1 Master Data (BR-MD)

| ID | Requirement | Priority |
|---|---|---|
| BR-MD-01 | Single central catalogue of all traded materials with unique IDs, replacing per-warehouse Excel sheets | M |
| BR-MD-02 | Each material must carry category, unit of measure, purchase price, reorder level, and maximum stock per warehouse | M |
| BR-MD-03 | Single vendor register with GST, PAN, bank details, payment terms, and delivery lead time | M |
| BR-MD-04 | Approved price lists per vendor–material combination, automatically proposed on purchase orders | M |
| BR-MD-05 | Restrict laptop/desktop purchases of key brands to authorized distributors only | S |
| BR-MD-06 | Serial number capture at goods receipt for warranty tracking | C (Phase 2) |

### 3.2 Procurement (BR-PR)

| ID | Requirement | Priority |
|---|---|---|
| BR-PR-01 | Any warehouse or department can raise a purchase request in the system (no more emails) | M |
| BR-PR-02 | Purchase requests above ₹1,00,000 require managerial approval before ordering; above ₹5,00,000 the Procurement Head must also approve | M |
| BR-PR-03 | Purchase orders must be numbered automatically and sent to vendors as PDF by email | M |
| BR-PR-04 | The system must prevent duplicate ordering by showing open POs per material | M |
| BR-PR-05 | Buyers must see vendor-wise price history before ordering | S |
| BR-PR-06 | Stock replenishment between warehouses must be a tracked document, not a phone call | M |
| BR-PR-07 | Quarterly vendor performance scorecard (delivery timeliness, quantity reliability) | S |

### 3.3 Inventory (BR-IN)

| ID | Requirement | Priority |
|---|---|---|
| BR-IN-01 | Real-time stock visibility per warehouse and storage area, valued in INR | M |
| BR-IN-02 | Goods receipt must check received quantity against the PO and flag over-delivery | M |
| BR-IN-03 | Damaged/wrong items must be returnable to vendor with a tracked document | M |
| BR-IN-04 | Automatic purchase proposals when stock falls below reorder level | M |
| BR-IN-05 | Physical stock counting with variance posting and audit trail | M |
| BR-IN-06 | Identify slow-moving stock (no sales in 90+ days) for clearance decisions | S |
| BR-IN-07 | Bin-level put-away and picking | C (Phase 2 — WM) |

### 3.4 Invoice & Payments (BR-IV)

| ID | Requirement | Priority |
|---|---|---|
| BR-IV-01 | Vendor invoices must be matched against PO price and received quantity before payment (3-way match) | M |
| BR-IV-02 | Invoices deviating beyond tolerance (price ±2.5% or ₹500; quantity: any excess over GR) must be blocked for review | M |
| BR-IV-03 | GST input credit fields captured at invoice entry | M |
| BR-IV-04 | Payment due dates derived automatically from vendor payment terms | M |

### 3.5 Reporting (BR-RP)

| ID | Requirement | Priority |
|---|---|---|
| BR-RP-01 | Current stock report by warehouse, category, and value | M |
| BR-RP-02 | Open/pending PO report with expected delivery dates | M |
| BR-RP-03 | Monthly purchase spend by vendor and category | M |
| BR-RP-04 | Goods movement history per material (who/when/where) | M |
| BR-RP-05 | Management dashboard: spend trend, top vendors, low-stock alerts, warehouse utilization | S |
| BR-RP-06 | Inventory aging and fast/slow mover analysis | S |

---

## 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | System available 06:00–22:00 IST, 7 days a week (warehouse operating hours); ≥99% availability |
| NFR-02 | Goods receipt posting response time < 3 seconds |
| NFR-03 | Role-based access: storekeepers cannot create POs; buyers cannot post goods receipts (segregation of duties) |
| NFR-04 | Complete audit trail on all stock and purchasing documents |
| NFR-05 | All values in INR; UI in English; date format DD.MM.YYYY |
| NFR-06 | Daily backups; recovery point objective ≤ 4 hours |

---

## 5. Requirement-to-Solution Traceability (Extract)

| Requirement | SAP Solution Element | Verified By Test Case |
|---|---|---|
| BR-MD-01/02 | Material Master (HAWA), MRP 1 view reorder data | TC-MM-001…008 |
| BR-MD-03 | Business Partner (FLVN00 + FLVN01) | TC-BP-001…004 |
| BR-MD-04 | Purchasing Info Records (ME11) | TC-PIR-001…003 |
| BR-MD-05 | Source List with fixed vendor + blocking (ME01) | TC-SL-001/002 |
| BR-PR-02 | Release strategy with classification (2 levels) | TC-REL-001…005 |
| BR-PR-03 | PO number range 45xxxxxxxx + BRF+ email output | TC-PO-004 |
| BR-PR-04 | ME2M open PO check, MD04 visibility | TC-PO-007 |
| BR-PR-06 | Stock Transport Order (UB) + mvt 301/101 | TC-STO-001/002 |
| BR-IN-02 | GR against PO with over-delivery tolerance check | TC-GR-003 |
| BR-IN-04 | MRP type VB, reorder point, MRP Live run | TC-MRP-001…003 |
| BR-IV-01/02 | MIRO 3-way match + tolerance keys PP/DQ + MRBR | TC-IV-001…006 |

The full RTM is maintained in the [FSD](../10_Project_Documents/FSD.md).

---

## 6. Interview Notes

- **Q: How do you distinguish a business requirement from a functional specification?** A business requirement states a business need in business language ("purchases above ₹1 lakh need approval"); the functional spec states the SAP realization ("release strategy S1 with classification characteristics ZMM_PR_VALUE using CEKKO-GNETW"). This document is deliberately SAP-free except in the traceability section.
- **Q: What is a traceability matrix and why keep one?** A mapping from requirement → design → configuration → test case, ensuring every requirement is built and tested, and every configuration item has a business justification. Auditors and steering committees ask for it.
- **Common mistake:** gathering requirements as a list of transaction codes users want. Requirements must describe outcomes; the consultant chooses the transactions.
