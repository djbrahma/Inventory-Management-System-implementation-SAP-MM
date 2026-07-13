# Entity-Relationship Diagram — MM Data Model

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Scope:** the SAP tables actually used by this implementation, with their real key relationships — the map an ABAP developer or analyst needs before writing a query or CDS view.

---

## 1. Master Data Model

```mermaid
erDiagram
    MARA ||--o{ MARC : "extended to plant"
    MARC ||--o{ MARD : "storage location data"
    MARA ||--o{ MBEW : "valuation (per plant)"
    MARA ||--o{ EINA : "info record general"
    BUT000 ||--|| LFA1 : "CVI sync (general)"
    BUT000 ||--o{ LFB1 : "company code data"
    BUT000 ||--o{ LFM1 : "purchasing org data"
    LFA1 ||--o{ EINA : "vendor side"
    EINA ||--o{ EINE : "POrg conditions"
    MARC ||--o{ EORD : "source list entries"
    LFA1 ||--o{ EORD : "allowed/fixed vendor"

    MARA {
        string MATNR PK "Material 100001"
        string MAKTX "Description"
        string MTART "Type HAWA/ERSA"
        string MATKL "Group LAPT..."
        string MEINS "Base UoM EA"
    }
    MARC {
        string MATNR PK
        string WERKS PK "Plant TM10-TM50"
        string EKGRP "PGr T01-T03"
        string DISMM "MRP type VB"
        decimal MINBE "Reorder point"
        decimal MABST "Max stock"
    }
    MARD {
        string MATNR PK
        string WERKS PK
        string LGORT PK "SLoc MW01..."
        decimal LABST "Unrestricted qty"
    }
    MBEW {
        string MATNR PK
        string BWKEY PK "Valuation area = plant"
        string BKLAS "Val class 3100/3040"
        string VPRSV "Price ctrl V"
        decimal VERPR "Moving avg price"
        decimal SALK3 "Stock value"
    }
    BUT000 {
        string PARTNER PK "BP 200001"
        string NAME_ORG1 "Dell India Pvt Ltd"
        string BU_GROUP "Grouping TMVN"
    }
    LFB1 {
        string LIFNR PK
        string BUKRS PK "TM01"
        string AKONT "Recon 2110000"
        string ZTERM "Terms Z030"
    }
    LFM1 {
        string LIFNR PK
        string EKORG PK "TMCP/TMEP/TMSP"
        string WAERS "INR"
        string WEBRE "GR-based IV X"
    }
    EINA {
        string INFNR PK "5300000012"
        string MATNR FK
        string LIFNR FK
    }
    EINE {
        string INFNR PK
        string EKORG PK
        string WERKS PK "optional plant"
        decimal NETPR "Net price 65000"
        int APLFZ "Pl. deliv. 14 d"
    }
    EORD {
        string MATNR PK
        string WERKS PK
        string ZEORD PK "Seq no"
        string LIFNR FK
        string FLIFN "Fixed X"
        string NOTKZ "Blocked"
    }
```

---

## 2. Transactional Data Model (P2P Document Chain)

```mermaid
erDiagram
    EBAN ||--o{ EKPO : "converted to PO item"
    EKKO ||--|{ EKPO : "header-items"
    EKPO ||--|{ EKET : "schedule lines"
    EKPO ||--o{ EKBE : "PO history"
    EKPO ||--o{ MATDOC : "GR/return lines"
    MATDOC ||--o{ ACDOCA : "FI journal (GR)"
    EKPO ||--o{ RSEG : "invoice items"
    RBKP ||--|{ RSEG : "header-items"
    RBKP ||--o{ ACDOCA : "FI journal (IV)"
    T16FS ||--o{ EBAN : "PR release strategy"
    T16FS ||--o{ EKKO : "PO release strategy"

    EBAN {
        string BANFN PK "PR 0010000458"
        string BNFPO PK "Item 10"
        string MATNR FK
        string WERKS FK
        decimal MENGE "Qty 25"
        string FRGZU "Release status"
        string ESTKZ "Creation ind B=MRP"
        string EBELN "Follow-on PO"
    }
    EKKO {
        string EBELN PK "PO 4500000123"
        string BSART "Type NB/UB"
        string LIFNR FK "Vendor"
        string EKORG "TMCP"
        string EKGRP "T01"
        string FRGKE "Release ind"
    }
    EKPO {
        string EBELN PK
        string EBELP PK "Item 10"
        string MATNR FK
        decimal NETPR "65000"
        decimal MENGE "25"
        string ELIKZ "Deliv complete"
        string WEBRE "GR-based IV"
    }
    EKET {
        string EBELN PK
        string EBELP PK
        string ETENR PK
        date EINDT "Deliv date 18.03"
    }
    EKBE {
        string EBELN PK
        string EBELP PK
        string VGABE PK "1=GR 2=IV"
        string BELNR "Doc 5000000891"
        decimal MENGE
    }
    MATDOC {
        string MBLNR PK "5000000891"
        string ZEILE PK
        string BWART "Mvt 101/122"
        string MATNR FK
        string WERKS FK
        string LGORT FK
        decimal MENGE
    }
    RBKP {
        string BELNR PK "5105600234"
        string XBLNR "Ref INV-BLR-45812"
        string ZLSPR "Pmt block R"
    }
    RSEG {
        string BELNR PK
        string BUZEI PK
        string EBELN FK
        decimal WRBTR "Amount"
    }
    ACDOCA {
        string BELNR PK
        string RACCT "GL 1310000/2151000"
        decimal HSL "Amount"
    }
    T16FS {
        string FRGGR PK "Group P1/P2"
        string FRGSX PK "Strategy S1/S2/Q1"
    }
```

---

## 3. Reading the Model — Practical Notes

| Relationship | Business Meaning |
|---|---|
| MARA 1:N MARC | One material, different reorder points per plant (the "extension" concept) |
| MBEW keyed by BWKEY | Valuation-at-plant decision (OX14) visible in the data model itself |
| EINA/EINE split | Vendor-material pair once; prices per POrg — why zonal orgs can price differently |
| EBAN.EBELN backlink | How the system knows a PR is "used up" (duplicate-PO prevention) |
| EKBE per EKPO | Complete GR/IV audit trail per PO line — vendor-dispute evidence |
| MATDOC (S/4) | Single journal for all movements; MKPF/MSEG remain as compatibility views |
| ACDOCA | The Universal Journal — both MIGO and MIRO postings land here |

**Query example used in the project (spend by vendor, CDS-style pseudo-SQL):**
```sql
SELECT l.name_org1, SUM(p.netwr)
FROM ekko h JOIN ekpo p ON p.ebeln = h.ebeln
JOIN but000 l ON l.partner = h.lifnr
WHERE h.bsart = 'NB' AND h.aedat BETWEEN '20260401' AND '20260430'
GROUP BY l.name_org1 ORDER BY 2 DESC;
```

---

## 4. Interview Q&A

**Q: Which tables hold a purchase order?** EKKO (header), EKPO (items), EKET (schedule lines), EKKN (account assignment), EKBE (history). PR = EBAN. Info record = EINA/EINE. Source list = EORD.

**Q: Where is stock quantity stored in S/4HANA?** Computed from MATDOC (the material ledger of movements); MARD/MARC quantity fields are compatibility projections — this removed aggregate-table locking.

**Q: How would you find all POs still awaiting GR for a vendor?** EKPO where LOEKZ blank and ELIKZ blank, joined to EKBE aggregated GR qty < EKPO.MENGE, filtered by EKKO.LIFNR — functionally what ME2L/WE101 does.
