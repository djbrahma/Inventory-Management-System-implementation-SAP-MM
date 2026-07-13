# Purchasing Organizations

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Config reference:** [06_Configuration/Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md)

---

## 1. What Is a Purchasing Organization?

A **purchasing organization** (POrg, German: *Einkaufsorganisation*) is the unit that **negotiates purchase conditions with vendors and is legally responsible for purchasing documents**. It determines:

- which vendors and prices are available (vendor purchasing views `LFM1` and info records `EINE` are POrg-specific),
- who issues POs (every PO header carries exactly one POrg),
- the level at which purchasing statistics and vendor evaluation are aggregated.

---

## 2. TechMart's Hybrid Model: Central + Zonal

| POrg | Name | Assigned Plants | Mandate |
|---|---|---|---|
| `TMCP` | TechMart Central Procurement | TM10, TM20, TM30, TM40, TM50 (all) | National OEM contracts (Dell, HP, Lenovo, Samsung, Cisco…); all A-class categories; any purchase ≥ ₹5,00,000 |
| `TMEP` | East Zone Procurement | TM10, TM50 | Regional/local vendors, consumables, urgent buys < ₹5,00,000 for east plants |
| `TMSP` | South Zone Procurement | TM20, TM30 | Same mandate for south plants |

**Why hybrid?**

- **Central (TMCP):** volume bundling across 5 plants gives negotiation leverage with OEM distributors — the baseline analysis showed 5 separately negotiated prices for the same Logitech mouse differing by 11%.
- **Zonal (TMEP/TMSP):** regional vendors (packaging, local cables/accessories, urgent top-ups) are better handled by buyers who know the local market and language, with shorter approval paths.
- TM40 Pune runs through TMCP alone until west-zone volume justifies a TMWP.

### Assignment Diagram

```mermaid
flowchart TB
    CC["Company Code TM01"]
    TMCP["TMCP — Central Procurement<br/>(assigned to company code TM01)"]
    TMEP["TMEP — East Zone"]
    TMSP["TMSP — South Zone"]

    TMCP -.->|serves| TM10["TM10"] & TM20["TM20"] & TM30["TM30"] & TM40["TM40"] & TM50["TM50"]
    TMEP -.->|serves| TM10 & TM50
    TMSP -.->|serves| TM20 & TM30
    CC --- TM10 & TM20 & TM30 & TM40 & TM50
```

| Assignment | Transaction | Note |
|---|---|---|
| POrg → Company Code | OX01 assignment (all three → TM01) | Company-code-specific POrgs (simplest legal setup) |
| POrg → Plants | Assignment table (OMKI path) | As per matrix above |
| Reference POrg | Not used in Phase 1 | Candidate if contract sharing between zones is needed later |

---

## 3. Operating Rules (Business Policy Enforced by Data)

| Rule | Enforcement |
|---|---|
| OEM laptops/desktops/networking bought only centrally | Info records + source lists exist only under TMCP for those materials; zonal buyers get "no source found" |
| Zonal purchases capped at ₹5,00,000 | Release strategy level 2 (Head of Procurement, a TMCP role) triggers at that value regardless of POrg |
| Vendor must be extended to a POrg before use | BP purchasing view (FLVN01) per POrg — Dell exists under TMCP only; local courier exists under TMEP only |
| Prices negotiated per POrg | Info record conditions are keyed on POrg (EINE-EKORG) |

---

## 4. What Data Hangs Off the POrg?

| Object | POrg Dependency | Example |
|---|---|---|
| Vendor purchasing data (LFM1) | Order currency, payment terms default, minimum order value, salesperson contacts — per POrg | Dell India under TMCP: INR, Z030, min ₹50,000 |
| Purchasing info record (EINE) | Net price, delivery time, tolerances — per POrg | 100001+200001 under TMCP: ₹65,000, 14 days |
| Source list | Per plant, entries reference the fixed POrg implicitly via vendor | 100001 @ TM20 fixed to 200001 |
| Release strategy for POs | Characteristic ZMM_PO_EKORG optionally included | Not restricted by POrg at TechMart (value-only rules) |
| Vendor evaluation (ME61) | Scores per POrg | Dell OTIF 97 under TMCP |
| Authorization | M_BEST_EKO (POrg in PO) restricts buyers | Zonal buyers hold TMEP/TMSP only |

---

## 5. Volumetrics & Result After Go-Live

| POrg | POs Apr–May 2026 | Spend Share | Avg. PO Value |
|---|---|---|---|
| TMCP | 412 | 78% | ₹3,86,000 |
| TMSP | 148 | 13% | ₹1,79,000 |
| TMEP | 121 | 9% | ₹1,52,000 |

Central bundling renegotiation (Feb-2026, using consolidated volume data for the first time) achieved an average **3.7% price reduction** on the top 12 SKUs — one of the earliest quantified project benefits.

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| One POrg per plant "for reporting" | Fragmented negotiation power (the exact As-Is problem); vendor master maintained N times | Reporting comes from plant on the PO line; POrg count should follow negotiation responsibility |
| Cross-company POrg where unnecessary | Extra complexity in vendor company-code data | Company-specific POrg for a single-entity client |
| Forgetting plant–POrg assignment | ME21N error "Purchasing organization not responsible for plant" | Assignment matrix part of enterprise-structure checklist |
| Vendor not extended to zonal POrg | "Vendor not created for purchasing org" at PO entry | Extension step in vendor-onboarding SOP |

---

## 7. Interview Q&A

**Q: Explain the types of purchasing organization setups.**
(1) Plant-specific (one POrg per plant), (2) cross-plant company-specific (one POrg, many plants of one company code — TechMart's TMCP/TMEP/TMSP pattern), (3) cross-company (POrg not assigned to any company code, serving plants of several company codes — used in group purchasing). TechMart uses cross-plant company-specific POrgs in a hybrid central+zonal model.

**Q: A buyer gets "POrg not responsible for plant" — what do you check?**
The POrg–plant assignment in enterprise structure, then whether the buyer picked the right POrg for that plant, then vendor extension to that POrg.

**Q: What is a reference purchasing organization?**
A POrg whose contracts/conditions other POrgs may access — lets central frame contracts be used by zonal POrgs. Evaluated and deferred at TechMart (zonal POrgs don't buy OEM items in Phase 1).
