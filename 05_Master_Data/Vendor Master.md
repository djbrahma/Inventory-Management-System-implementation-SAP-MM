# Vendor Master (Business Partner)

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transaction:** `BP` (S/4HANA — replaces XK01/MK01/FK01)
**Machine-readable extract:** [Sample Master Data/vendors.csv](Sample%20Master%20Data/vendors.csv)

---

## 1. The S/4HANA Business Partner Model

In S/4HANA the classic vendor transactions (XK01/XK02/XK03) are **obsolete**; vendors are created as **Business Partners** (transaction `BP`). One BP holds multiple **roles**, and Customer-Vendor Integration (CVI) synchronizes the BP into the classic tables that MM/FI programs still read:

| BP Role | Purpose | Data Maintained | Synced Table |
|---|---|---|---|
| `000000` BP General | Name, address, tax numbers, bank details | Central data | `BUT000`, `ADRC` |
| `FLVN00` FI Vendor | Company-code data: reconciliation account, payment terms (FI), payment methods | Per company code TM01 | `LFB1` |
| `FLVN01` Supplier (Purchasing) | POrg data: order currency, payment terms (purchasing), incoterms, minimum order value | Per POrg (TMCP/TMEP/TMSP) | `LFM1` |

**BP grouping/number range:** grouping `TMVN` → internal range **200001–299999**.

---

## 2. Vendor Register (16 Vendors)

All are India-registered supplier entities or authorized national distributors (case-study sample data; GSTIN/PAN are format-valid samples).

| Vendor | Name | City | GSTIN | PAN | Payment Terms | Currency | Lead Time (days) | OTIF % | Rating |
|---|---|---|---|---|---|---|---|---|---|
| 200001 | Dell India Pvt Ltd | Bengaluru | 29AAACD1234F1Z6 | AAACD1234F | Z030 Net 30 | INR | 14 | 97.2 | A |
| 200002 | HP India Sales Pvt Ltd | Gurugram | 06AAACH5678K1Z3 | AAACH5678K | Z030 Net 30 | INR | 12 | 95.8 | A |
| 200003 | Lenovo India Pvt Ltd | Mumbai | 27AAACL9012M1Z8 | AAACL9012M | Z030 Net 30 | INR | 15 | 93.4 | A |
| 200004 | Logitech Electronics India | Chennai | 33AAACL3456P1Z1 | AAACL3456P | Z045 Net 45 | INR | 10 | 96.1 | A |
| 200005 | Samsung India Electronics | Noida | 09AAACS7890R1Z4 | AAACS7890R | Z030 Net 30 | INR | 12 | 94.7 | A |
| 200006 | Canon India Pvt Ltd | Gurugram | 06AAACC2345T1Z9 | AAACC2345T | Z045 Net 45 | INR | 11 | 92.3 | B |
| 200007 | Cisco Systems India | Bengaluru | 29AAACC6789V1Z2 | AAACC6789V | Z045 Net 45 | INR | 21 | 91.8 | B |
| 200008 | TP-Link India Pvt Ltd | Mumbai | 27AAACT0123X1Z5 | AAACT0123X | Z030 Net 30 | INR | 9 | 95.2 | A |
| 200009 | Asus Technology India | Mumbai | 27AAACA4567Z1Z0 | AAACA4567Z | Z030 Net 30 | INR | 13 | 90.6 | B |
| 200010 | Kingston Technology India | New Delhi | 07AAACK8901B1Z7 | AAACK8901B | Z015 Net 15 | INR | 8 | 96.9 | A |
| 200011 | Western Digital India | Bengaluru | 29AAACW2345D1Z3 | AAACW2345D | Z030 Net 30 | INR | 10 | 94.1 | A |
| 200012 | Seagate Technology India | Pune | 27AAACS6789F1Z6 | AAACS6789F | Z030 Net 30 | INR | 10 | 89.7 | B |
| 200013 | Acer India Pvt Ltd | Bengaluru | 29AAACA0123H1Z9 | AAACA0123H | Z030 Net 30 | INR | 12 | 88.4 | B |
| 200014 | Epson India Pvt Ltd | Bengaluru | 29AAACE4567J1Z2 | AAACE4567J | Z045 Net 45 | INR | 11 | 93.8 | A |
| 200015 | D-Link India Ltd | Mumbai | 27AAACD8901L1Z5 | AAACD8901L | Z030 Net 30 | INR | 9 | 91.2 | B |
| 200016 | Schneider Electric IT Business (APC) | Bengaluru | 29AAACS2345N1Z8 | AAACS2345N | Z045 Net 45 | INR | 12 | 92.7 | B |

**Rating scale:** A ≥ 93.5 composite score, B 85–93.4, C < 85 (composite = 40% on-time + 30% in-full/quality + 20% price adherence + 10% responsiveness; method in [Vendor Report](../08_Reports/Vendor%20Report.md)).

### Contact & Address Specimen (Vendor 200001)

| Field | Value |
|---|---|
| Name | Dell India Pvt Ltd |
| Street/No. | Divyasree Greens, 12/1 Challaghatta | 
| City/PIN | Bengaluru 560071, Karnataka, IN |
| Order desk phone | +91 80 4029 4100 (sample) |
| Order email (PO output) | orders.india@dell-example.com |
| AP contact | ap.collections@dell-example.com |
| Bank | HDFC Bank, A/C ****4821, IFSC HDFC0000123 (sample) |

---

## 3. Company-Code Data (FLVN00, All Vendors → TM01)

| Field | Standard Value | Notes |
|---|---|---|
| Reconciliation account | 2110000 Domestic Trade Payables | One control account for all trade vendors |
| Payment methods | N (NEFT), R (RTGS ≥ ₹2,00,000) | |
| Payment terms (FI default) | Mirrors purchasing terms | Kept consistent deliberately |
| Duplicate invoice check | Active (company code + reference + date) | Fights the As-Is duplicate-payment risk |
| Withholding tax (TDS) | 194Q codes where applicable | Per India localization; finance-maintained |

---

## 4. Purchasing-Org Data (FLVN01)

| Field | Typical Value | Notes |
|---|---|---|
| Order currency | INR | |
| Terms of payment | Z015/Z030/Z045 per register | Defaults into POs |
| Incoterms | CIP destination city | Vendor delivers to plant dock |
| Minimum order value | ₹50,000 (OEMs), ₹10,000 (component vendors) | Warning at PO if below |
| GR-based invoice verification | **X (mandatory flag)** | Defaults into every PO item — the 3-way match backbone |
| Automatic PO allowed | X for 200001/200002/200004/200010 | Enables ME59N auto-conversion |
| Vendor salesperson / phone | Maintained | Prints on PO for escalation |

**POrg extensions:** all 16 vendors under TMCP; regional service/consumable vendors additionally under TMEP/TMSP as needed (e.g., 200015 D-Link under TMEP for Kolkata top-ups).

---

## 5. Creation Flow

```mermaid
flowchart LR
    A["Vendor onboarding form<br/>+ GST cert + PAN + cancelled cheque"] --> B["MDA validates docs,<br/>checks duplicates (name/GSTIN)"]
    B --> C["BP: create person/org<br/>role BP General — address, tax, bank"]
    C --> D["Extend role FLVN00<br/>company code TM01:<br/>recon acct, payment data"]
    D --> E["Extend role FLVN01<br/>POrg TMCP (+zones):<br/>currency, terms, GR-IV flag"]
    E --> F["Buyer creates info records ME11<br/>and source list ME01 if fixed"]
    F --> G["Vendor transactable"]
```

Segregation: the Master Data Analyst creates BPs but cannot create purchasing documents; buyers cannot create BPs. Bank-detail changes require a second-person review (audit requirement).

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Creating vendor in FI role only | PO fails: "vendor not created for purchasing org" | Onboarding SOP creates all three roles in sequence |
| Skipping GR-based IV flag | Invoices postable before receipt — 3-way match weakened | Flag set in POrg data; verified in TC-BP-003 |
| Free-form duplicate vendors ("Dell", "DELL India") | Split spend history, duplicate payments | GSTIN uniqueness check at onboarding |
| Bank details changed on a phone request | Classic payment-fraud vector | Documentary proof + 4-eyes rule + change log review |
| One-time purchases forced through full vendors | Master data bloat | One-time vendor account group (CPD) used for genuine one-offs |

---

## 7. Interview Q&A

**Q: How do you create a vendor in S/4HANA and what happened to XK01?**
Transaction `BP` with roles FLVN00 (FI) and FLVN01 (purchasing). XK01/MK01/FK01 are deprecated; CVI keeps LFA1/LFB1/LFM1 populated for program compatibility.

**Q: What is the reconciliation account?**
The GL control account (here 2110000) that aggregates all vendor sub-ledger postings into the balance sheet. Entered in FLVN00 company-code data; every MIRO credit to the vendor flows to it automatically.

**Q: Where do payment terms on a PO come from, and which apply at invoice?**
PO proposes terms from LFM1 (purchasing data). MIRO defaults from the PO. FI-side LFB1 terms apply for FI-only invoices (no PO). Keeping LFM1 and LFB1 aligned avoids disputes — a deliberate TechMart data rule.

**Q: How did you migrate vendors?**
Migration Cockpit (LTMC) "Supplier" object: staged central + company + purchasing data, validated GSTIN/PAN formats, loaded 16 records, reconciled field-by-field against the signed onboarding forms.
