# Execution Guide — Create Vendor (Business Partner, T-code BP)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Role:** Master Data Analyst (Z_MM_MDM); FI data reviewed by AP supervisor
**Mockup:** [12_Screenshots/BP.svg](../12_Screenshots/BP.svg)

---

## 1. Transaction Overview

In S/4HANA, **`BP` is the single transaction** for vendor (and customer) master data. Classic XK01/MK01/FK01 are deprecated. One partner, three roles for a supplier:

| Step | BP Role | Data Scope |
|---|---|---|
| 1 | `000000` Business Partner (General) | Name, address, GSTIN/PAN, bank details |
| 2 | `FLVN00` FI Vendor | Company-code data: reconciliation account, payment methods |
| 3 | `FLVN01` Supplier | Purchasing-org data: currency, terms, GR-IV flag |

Supporting: `BP` (change/display via same transaction), MK05/MK06-equivalents via purchasing block/deletion flags in BP, MASS for mass maintenance.

---

## 2. Worked Example — Creating Vendor 200008 (TP-Link India)

**Trigger:** onboarding pack complete — GST certificate, PAN, cancelled cheque, signed vendor agreement (VND-ONB-2026-08).

### Step-by-Step

1. **Start `BP` → Create Organization.** BP role: keep `000000` for the first pass. Grouping: `TMVN` (internal 200001–299999).
2. **Address:** Name `TP-Link India Pvt Ltd`; Search term `TPLINK`; Street/City `…, Mumbai 400059`, Region `27 Maharashtra`, Country `IN`; Language EN; order-desk email + phone (feeds PO output).
3. **Identification tab:** Tax Number 3 = GSTIN `27AAACT0123X1Z5`; PAN `AAACT0123X` (India localization fields).
4. **Payment transactions tab:** bank country IN, IFSC, account number from cancelled cheque — second person (AP supervisor) verifies before save (4-eyes SOP).
5. **Switch role → `FLVN00` FI Vendor (New).** Company code `TM01`:
   - Reconciliation account `2110000`
   - Payment terms `Z030`; payment methods `N` NEFT, `R` RTGS
   - Duplicate-invoice check: set by config (company-code level)
6. **Switch role → `FLVN01` Supplier.** Purchasing org `TMCP`:
   - Order currency `INR`; Terms `Z030`; Incoterms `CIP Mumbai`
   - Minimum order value `10,000`
   - **GR-based invoice verification ✔** (non-negotiable TechMart standard)
   - Confirmation control: order acknowledgment required
7. **Save** → *"Business partner 200008 created"* — CVI syncs LFA1/LFB1/LFM1 automatically.

### Verification

- BP display shows all three roles; XK03-style check via LFA1/LFM1 views (SE16N in DEV) or simply create a test PO in QAS.
- Vendor appears in ME1L (empty), F-44 vendor line display (empty), and PO vendor search help.

---

## 3. Required Inputs Checklist (SOP Form VND-ONB)

| Data | Source Document | Validated By |
|---|---|---|
| Legal name & address | GST certificate | MDA |
| GSTIN (format + state prefix) | GST certificate | MDA (portal verification) |
| PAN | PAN card | MDA |
| Bank account + IFSC | Cancelled cheque | AP supervisor (4-eyes) |
| Payment terms | Signed agreement | Procurement Head |
| Order email/phone | Vendor letterhead | Buyer |

## 4. Common Errors & Resolutions

| Error / Symptom | Cause | Resolution |
|---|---|---|
| PO error "Vendor 200008 not created for purchasing organization TMEP" | FLVN01 exists only for TMCP | Extend role FLVN01 to TMEP in BP |
| MIRO error "No reconciliation account" | FLVN00 skipped | Add FI role with recon account 2110000 |
| "Business partner grouping does not allow external number" | Number typed manually | Leave blank — internal grouping TMVN |
| Two BPs for the same legal entity | GSTIN duplicate check skipped | Block the newer BP (purchasing + posting block), migrate open items, RCA |
| Payment went to wrong account | Unverified bank change | 4-eyes SOP + change-log (BP relationship history) review; bank changes require documentary proof |

## 5. Blocks & Lifecycle

| Action | Where | Effect |
|---|---|---|
| Purchasing block | BP → supplier role, block per POrg/total | No new POs; existing GRs/IVs continue |
| Posting block | FI data | No invoice postings |
| Deletion flag | BP status | Archivable after retention; never reused numbers |
| One-time vendors | Account group CPD equivalent grouping `TMOT` | Genuine one-offs (e.g., a refund from a courier) without full master data |

## 6. Interview Questions on BP

1. **Why did SAP replace XK01 with BP?** — One partner model for customer+vendor (same legal entity can be both), role-based data, CVI keeps legacy tables in sync; mandatory in S/4HANA.
2. **A vendor is also a customer (buy-back of demo units) — how?** — Same BP, add customer roles (FLCU00/FLCU01); enables netting/clearing scenarios in FI.
3. **Which vendor field makes 3-way match effectively mandatory, and where?** — GR-based IV flag in purchasing data (LFM1-WEBRE), defaulting into every PO item.
4. **What is the reconciliation account and can it differ per vendor?** — GL control account in FLVN00 (LFB1-AKONT); yes — e.g., separate accounts for trade vs. expense vendors; TechMart uses one trade account 2110000.
5. **How do you block a vendor for new orders but let existing deliveries finish?** — Purchasing block at POrg level; do not set posting block until final invoices clear.
