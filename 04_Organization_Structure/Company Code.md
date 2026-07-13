# Company Code — TM01

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Config reference:** [06_Configuration/Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md)

---

## 1. What Is a Company Code?

The **company code** (German: *Buchungskreis*) is the smallest organizational unit in SAP for which a **complete, self-contained set of financial statements** (balance sheet and P&L) can be produced. Every financially relevant posting in SAP — including every goods movement and vendor invoice from MM — lands in exactly one company code.

**In MM terms:** the company code is where stock *value* lives. Plants hold stock *quantity*; the valuation flows up to the company code's general ledger.

---

## 2. TechMart's Company Code Design

| Attribute | Value | Rationale |
|---|---|---|
| Company Code | `TM01` | Mnemonic for TechMart; single legal entity |
| Company Name | TechMart Pvt Ltd | Registered private limited company |
| City | Bhubaneswar | Registered office, Odisha |
| Country | IN (India) | |
| Currency | INR | Statutory reporting currency |
| Language | EN | Business language |
| Chart of Accounts | `YTIN` | India-localized operating chart (defined in FI workstream) |
| Fiscal Year Variant | `V3` | April–March with 4 special periods — Indian statutory year |
| Field Status Variant | `0001` (adapted) | Standard with GST field requirements |
| Posting Period Variant | `TM01` | Controlled jointly by FI (OB52) and MM (MMPV/MMRV) |
| Company (consolidation) | `TMGROUP` | Future-proofing for group reporting |

### Why only ONE company code?

TechMart is a **single legal entity** operating in five states through branch warehouses. Financial statements are produced once, for the whole company. Regional profitability analysis is achieved through **plants and profit centers**, not separate company codes.

A second company code becomes necessary only if TechMart incorporates a subsidiary (e.g., a services arm, or an overseas entity) — a scenario noted in the Phase-3 roadmap but out of scope now.

---

## 3. Position in the Organizational Hierarchy

```mermaid
flowchart TB
    CL["Client 300 (S4P)"] --> CC["Company Code TM01<br/>TechMart Pvt Ltd · INR · V3"]
    CC --> P1["Plant TM10<br/>Bhubaneswar"]
    CC --> P2["Plant TM20<br/>Bengaluru"]
    CC --> P3["Plant TM30<br/>Hyderabad"]
    CC --> P4["Plant TM40<br/>Pune"]
    CC --> P5["Plant TM50<br/>Kolkata"]
    POC["Purchasing Org TMCP<br/>(Central)"] -.->|assigned to| CC
```

---

## 4. MM-Relevant Company Code Settings

| Setting | Value | Where Configured | Effect on MM |
|---|---|---|---|
| Company code activation for materials management | Current period initialized (MMPI at cutover) | OMSY | Allows material postings; period control starts Apr-2026 = period 01 FY2026 |
| Posting periods (MM side) | Current + previous period open | MMRV | Late GRs postable to previous period during month-close window |
| Valuation level | **Plant** (set once, client-wide) | OX14 | Each plant carries its own moving average price per material |
| Valuation grouping code | `TM01` group | OMWD | All 5 plants share one OBYC account set — same GL accounts, simpler maintenance |
| GR/IR clearing account | 2151000 | OBYC-WRX | 3-way match bridge account |
| Stock account (trading goods, val. class 3100) | 1310000 | OBYC-BSX | Balance-sheet inventory account |

---

## 5. Company Code in Daily MM Documents

| Document | Where TM01 Appears | Determined By |
|---|---|---|
| Purchase Order | Header, org data tab | Via plant → company code assignment (or POrg default) |
| Goods Receipt FI document | Accounting document header | Plant TM20 belongs to TM01 |
| Vendor invoice (MIRO) | Company code entry field | User's default + PO reference |
| Vendor master | FI view (LFB1) per company code: reconciliation account 2110000, payment terms | BP role FLVN00 created for TM01 |

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Creating one company code per branch of the same legal entity | Fragmented financials, forced intercompany noise, consolidation overhead | Company code = legal entity; use plants for locations |
| Choosing calendar-year fiscal variant (K4) for an Indian entity | Statutory misalignment; year-end adjustments forever | V3 for India (Apr–Mar) |
| Forgetting OMSY initialization before cutover stock load | MIGO 561 fails with "period not open" | Initialize MM period as part of cutover checklist (it was: task C-14) |
| Setting valuation at company-code level | One MAP across all plants — masks regional cost differences and blocks plant-level margin analysis | Valuation level = plant (irreversible decision, made consciously) |

---

## 7. Interview Q&A

**Q: Can one company code have plants in different states with different GST registrations?**
Yes — GSTIN is maintained at business-place/plant level in Indian localization; the company code remains one legal entity. TechMart holds five GSTINs, one per state, all under TM01.

**Q: What links MM to the company code technically?**
The plant→company code assignment (OX18). Every stock posting derives its company code from the plant; the valuation area (= plant here) points to company-code GL accounts via OBYC.

**Q: Is the valuation-level decision reversible?**
Practically no (SAP supports conversion only via a service project). It is one of the first and most permanent configuration decisions — set to *plant* in almost every logistics-heavy implementation.
