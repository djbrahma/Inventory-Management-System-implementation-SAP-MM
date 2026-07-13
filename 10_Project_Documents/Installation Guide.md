# Installation & Reproduction Guide

| | |
|---|---|
| **Project** | Inventory Management System using SAP MM · TechMart Pvt Ltd |
| **Document ID** | TM-SAP-INST-001 · Version 1.1 |
| **Audience** | (a) Basis/infra teams standing up the landscape · (b) learners reproducing this case study on their own SAP access |

---

## Part A — Landscape Installation (Project Record)

### A.1 Prerequisites

| Item | Requirement |
|---|---|
| Hardware (PRD) | 2 × app VMs (16 vCPU/64 GB), 1 × HANA node 256 GB, certified storage; DR HANA node in Hyderabad |
| Hardware (DEV+QAS) | Shared host, separate VMs, HANA 128 GB each |
| OS | SUSE Linux Enterprise for SAP 15 SP5 |
| Software | SAP S/4HANA 2023 FPS01 media, HANA 2.0 SPS07, SWPM, SUM |
| Network | MPLS to 5 plants; TLS certificates; SMTP relay reachable |
| Licenses | S/4HANA named users (45), HANA runtime |

### A.2 Installation Sequence (per system D → Q → P)

1. HANA 2.0 install + latest revision; system replication configured on PRD → DR (async, 15-min log shipping).
2. SWPM: S/4HANA 2023 standard system install (ASCS + PAS; PRD adds AAS).
3. Post-install: SICK clean; ST22/SM21 baseline; profile parameters per sizing; SPAM/SAINT current.
4. Clients: SCC4 create 100/110 (DEV), 200/210 (QAS), 300 (PRD) from 000; client roles/change options per [SAP Landscape.md](../03_System_Architecture/SAP%20Landscape.md).
5. STMS: three-system domain, route S4D→S4Q→S4P, QA approval step on.
6. Embedded Gateway + Fiori: activate ICF services, SAP_BASIC + MM catalogs, launchpad configuration; SSO via SPNEGO.
7. SCOT/output: SMTP node, default domain, **test email from each system** (lesson D-015 — PRD smoke test is mandatory).
8. Security baseline: password policy, SNC for GUI, standard-user lockdown, audit log (SM19/RSAU) on.
9. Backups: HANA data+log schedule meeting RPO ≤ 4 h; restore test executed before cutover.

### A.3 Functional Activation Order (What the MM Team Did After Basis Handover)

1. FI foundation (parallel workstream): YTIN chart, TM01 company code FI settings, GL accounts from §OBYC list.
2. Enterprise structure per [Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md) — **OX14 valuation level first.**
3. MM core config per [06_Configuration/](../06_Configuration/) chapters, in chapter order.
4. Number ranges (never transported where system-specific — created per system by checklist: MMNR, PR 01, PO 45/46, PIR, BP TMVN).
5. Jobs per [Configuration Document §4](Configuration%20Document.md); output form deployment; roles PFCG import + user assignment.
6. Migration Cockpit projects (C-01/C-02) prepared in QAS, executed in PRD at cutover.

### A.4 Cutover Runbook (Executed 27–31 Mar 2026, Summary)

| # | Task | Window | Owner | Verification |
|---|---|---|---|---|
| C-01 | Transport freeze & final import reconciliation (214) | 27-Mar | Basis | Import queue clean |
| C-05 | Master data loads: vendors → materials → PIRs → source lists | 28-Mar | Migration lead | Load reports 100%; sample audits |
| C-09 | Open PO re-keying (25 docs) | 29-Mar | Buyers | 4-eyes line check |
| C-12 | Physical count all plants | 29–31 Mar | Warehouse mgrs | Signed count sheets |
| C-14 | MM period init (MMPI→Apr-2026) + OB52 | 31-Mar 20:00 | MM + FI | Test posting in 300 |
| C-15 | Opening stock 561 loads + **MB52 vs. count vs. GL reconciliation** | 31-Mar night | Migration + Finance | ±0.1% achieved, signed |
| C-16 | Output smoke test (real test PO email) | 31-Mar 23:00 | MM + Basis | Mail received ✔ |
| C-17 | Go/No-Go call → **GO** | 01-Apr 06:00 | SteerCo | Hypercare rota active |

---

## Part B — Reproducing This Case Study for Learning

You can rebuild the TechMart scenario on any S/4HANA practice access (SAP CAL instance, a sandbox at work, or a training system). Budget ≈ 12–16 hours.

### B.1 What You Need
- S/4HANA 1909+ (2022/2023 ideal) with SAP_ALL-equivalent sandbox authorization and IMG access.
- The CSV data in [05_Master_Data/Sample Master Data/](../05_Master_Data/Sample%20Master%20Data/).

### B.2 Build Order (Checklist)

1. **Enterprise structure** (≈3 h): follow [Enterprise Structure.md](../06_Configuration/Enterprise%20Structure.md) §2–3 exactly (skip the custom calendars — use standard `IN`; skip GST business places unless your box has IN localization).
2. **Material/BP prerequisites** (≈2 h): number ranges (MMNR, BP grouping), field selection defaults are fine; OBYC — on a training box, verify the standard 3100/3040 chart-of-accounts mappings exist for your CoA instead of building YTIN.
3. **Master data** (≈3 h): create 6–8 representative materials (one per key group: 100001, 100009, 100013, 100019, 100027, 100032, 100038, 100041) and 4 vendors (200001, 200004, 200007, 200010) from the CSVs; PIRs + source lists for each pair.
4. **Release strategy** (≈2 h): [Release Strategy.md](../06_Configuration/Release%20Strategy.md) — the most instructive config of the whole build. Test all TD-REL boundary values.
5. **Tolerances & LIV** (≈1 h): PP/DQ/BD per [Inventory Configuration.md](../06_Configuration/Inventory%20Configuration.md) §5.
6. **MRP** (≈1 h): VB/HB data is already in your materials; run MD01N, watch MD04.
7. **Execute the golden thread** (≈2 h): follow [End-to-End Scenario.md](../07_Business_Process_Execution/End-to-End%20Scenario.md) step by step, including the 122 return and the DQ-blocked invoice. Verify the accounting documents at each step against §4 of that file.
8. **Reports** (≈1 h): recreate the MB52/ME2N variants from [08_Reports/](../08_Reports/).

### B.3 Verification Checklist ("Did I Build It Right?")

- [ ] PR of ₹99,999 releases itself; ₹1,00,000 waits for one approval; ₹5,00,000 waits for two.
- [ ] PO price arrives from the info record without typing.
- [ ] GR posts Dr stock / Cr GR-IR and updates MAP per the formula in the scenario file.
- [ ] Over-delivery of >5% is rejected at MIGO.
- [ ] Invoice at +₹1,500/unit posts blocked; MRBR shows it.
- [ ] MD01N creates a PR when you issue stock below the reorder point.
- [ ] MB52 total ties to the stock GL account balance.

### B.4 Known Sandbox Differences

| Topic | This Repo (Project) | Typical Sandbox |
|---|---|---|
| Chart of accounts | YTIN (India) | INT/0010 — map OBYC to existing accounts |
| GST/tax code J5 | IN localization | Use any input tax code (e.g., V1) |
| BRF+ email output | SMTP configured | Often unavailable — use PRINT preview to verify the form trigger |
| Fiori dashboard (R-01) | Custom UI5 app | Skip; use standard analytical apps |
