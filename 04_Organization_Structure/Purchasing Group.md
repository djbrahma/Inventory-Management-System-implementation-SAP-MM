# Purchasing Groups

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Config reference:** [06_Configuration/Purchasing Configuration.md](../06_Configuration/Purchasing%20Configuration.md)

---

## 1. What Is a Purchasing Group?

A **purchasing group** (PGr, German: *Einkäufergruppe*) is a buyer or team of buyers responsible for specific materials or procurement activities day to day. Unlike the purchasing organization (a structural, legally responsible unit), the purchasing group is **operational**: it is the "who actually processes this" field.

Key facts every consultant should state precisely:

- The purchasing group is **not assigned to any other org unit** — not to the POrg, not to the plant. It is a free-standing key (table `T024`), which is exactly why it's flexible.
- It appears on PRs (item), POs (header), info records, and the material master (Purchasing view, `MARC-EKGRP`) — from where it defaults into requisitions.
- It is the main **workload-routing and reporting** dimension for buyers, and the contact (name/phone) printed on the PO form.

---

## 2. TechMart's Purchasing Groups

Groups are organized by **product category** (not by region — regions are covered by POrgs):

| PGr | Name | Buyer Team (contact on PO form) | Responsible Material Groups |
|---|---|---|---|
| `T01` | Hardware Team | R. Iyer (+91 674 298 1101, hardware.proc@techmart.example) | LAPT Laptops, DESK Desktops, MONI Monitors, STOR Storage, MEMR Memory |
| `T02` | Networking Team | S. Banerjee (+91 674 298 1102, network.proc@techmart.example) | NETW Routers & Switches, WEBC Webcams/Conferencing |
| `T03` | Office Equipment Team | F. D'Souza (+91 674 298 1103, office.proc@techmart.example) | PRNT Printers, KEYB Keyboards, MOUS Mice, ACCS Accessories, POWR UPS & Power |

### Routing Logic

```mermaid
flowchart LR
    MM["Material Master<br/>Purchasing view: EKGRP"] -->|defaults into| PR["PR item<br/>(ME51N / MRP)"]
    PR -->|carried into| PO["PO header"]
    PO --> WL["Buyer worklist:<br/>ME55 / ME5A / MD04 filtered by PGr"]
    PO --> FRM["PO form footer:<br/>'Your contact: Hardware Team,<br/>R. Iyer, +91 674 298 1101'"]
    PO --> RPT["Spend & workload reporting<br/>ME2N by EKGRP"]
```

Because the group defaults from the material master, an MRP-generated PR for a Cisco switch automatically lands in the Networking Team's worklist without human routing — a small design choice that removed the As-Is "forward the email to the right buyer" step.

---

## 3. Purchasing Group vs. Purchasing Organization

| Aspect | Purchasing Organization | Purchasing Group |
|---|---|---|
| Nature | Structural, legal responsibility | Operational, buyer identity |
| Assigned to | Company code and plants | Nothing (free-standing) |
| Negotiates prices | Yes (conditions keyed to it) | No (executes within negotiated frame) |
| On documents | PO header (org level) | PR item / PO header (processor) |
| Auth object | M_BEST_EKO | M_BEST_EKG |
| TechMart values | TMCP, TMEP, TMSP | T01, T02, T03 |

A useful one-liner for interviews: **"The POrg owns the vendor relationship; the PGr owns the shopping cart."**

---

## 4. Workload & Reporting by Group (Apr–May 2026)

| PGr | POs Processed | Lines | Spend | Avg. Touch Time per PO |
|---|---|---|---|---|
| T01 Hardware | 388 | 1,102 | ₹18.9 Cr | 6 min (auto-sourced) |
| T02 Networking | 141 | 356 | ₹4.1 Cr | 9 min |
| T03 Office Equipment | 152 | 501 | ₹1.7 Cr | 7 min |

Workload balance is reviewed monthly; material-group responsibility can be reassigned by changing `EKGRP` on the affected materials via mass maintenance (`MM17`) — no configuration change needed.

---

## 5. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Creating a PGr per individual person's name | Org churn every time staff changes | Name groups by function (team), keep contact data updated in T024 |
| Using PGr to model regions AND categories | Ambiguous routing, double-counted reporting | One dimension per concept: region → POrg, category → PGr |
| Leaving EKGRP blank in material master | MRP PRs land unrouted; manual triage returns | EKGRP is a mandatory field in TechMart's material-master field selection |
| No authorization check on PGr | Any buyer processes any PO; accountability lost | M_BEST_EKG restricted per team |

---

## 6. Interview Q&A

**Q: Is the purchasing group assigned to the purchasing organization?**
No — a classic trick question. `T024` entries are independent; any group can appear with any POrg on a document. Discipline comes from authorizations and material-master defaulting, not structural assignment.

**Q: Where does the purchasing group default from on a PR?**
Material master Purchasing view (`MARC-EKGRP`) for the plant. It can be overridden manually if authorized.

**Q: How would you rebalance buyer workload discovered to be uneven?**
Move material groups between PGrs: mass-change `EKGRP` on materials (MM17), update T024 contacts — zero IMG transport needed, effective for all future documents.
