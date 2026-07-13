# Project Presentation — 15 Slides (Full Content)

**Title:** Inventory Management System using SAP MM — TechMart Pvt Ltd
**Duration:** 20 min presentation + 10 min Q&A · **Audience:** interview panel / portfolio review
**Speaker notes & Q&A prep:** [Speaker Notes.md](Speaker%20Notes.md)

---

## Slide 1 — Title
**Inventory Management System using SAP MM**
End-to-end S/4HANA implementation case study · TechMart Pvt Ltd, computer hardware distribution
Presenter: Jack · SAP MM Consultant
*Footer: 1 company code · 5 plants · 3 purchasing orgs · 42 materials · 16 vendors · go-live 01-Apr-2026*

## Slide 2 — The Business & Its Problem
- TechMart: IT-hardware distributor; 5 warehouses (Bhubaneswar HQ, Bengaluru, Hyderabad, Pune, Kolkata); wholesale, retail, education & corporate channels
- Ran on Excel + email + a legacy billing tool
- **The bill for manual operations (measured, per year):**
  - ₹18L duplicate POs · ₹14.4L emergency-buy premiums · ₹5–6L invoice leakage · ₹8.1L reconciliation effort · ₹28L dead stock
  - PR→PO 6.5 days · inventory accuracy 88% · 47 stock-outs/quarter

## Slide 3 — The Solution in One Picture
*(Architecture diagram: users → Fiori/GUI → S/4HANA MM+FI → HANA; PO PDF → vendors; DR site)*
- SAP S/4HANA 2023 on-premise, MM module with FI integration
- SAP Activate, 20 weeks, fiscal-year-aligned go-live 01-Apr-2026
- 93% fit-to-standard — 8 WRICEF objects only

## Slide 4 — Scope on a Page
**In:** enterprise structure · material/vendor master · info records & source lists · PR/PO + 2-level release · GR/returns/transfers/STO · physical inventory · 3-way match LIV · MRP reorder-point · reporting & dashboard · migration & training
**Out (Phase 2/3):** SD · WM/EWM · QM · Ariba · consignment · serials

## Slide 5 — Enterprise Structure Design
*(Org diagram: TM01 → TM10–TM50 → 5 SLocs each; TMCP/TMEP/TMSP overlay; T01–T03)*
- Plant = warehouse: own valuation (MAP), own MRP, own GSTIN
- Hybrid procurement: central leverage (78% of spend) + zonal agility
- Category-based buyer groups → PRs auto-route from material master

## Slide 6 — Master Data Foundation
- 42 materials / 12 groups, internal numbering, governed creation (single gatekeeper + duplicate checks)
- 16 vendor business partners (S/4 BP model, 3 roles, GR-based IV default)
- 45 info records = "nobody types prices"; source lists enforce brand authorization
- Migration: LTMC + 561 opening stock, reconciled to ±0.1%

## Slide 7 — The Procure-to-Pay Flow
*(BPMN-style lane diagram: MRP/requester → approvers → buyer → vendor → warehouse → AP)*
- MRP proposes → value-based release (₹1L/₹5L, two levels) → PO from info record → PDF auto-emailed → dock-side MIGO → 3-way-match MIRO → F110
- 68% of replenishment PRs created by MRP; touchless auto-PO for 12 stable SKUs

## Slide 8 — Live Demo Storyline (Golden Thread)
25 Dell Latitude laptops for Bengaluru:
PR 0010000458 (MRP) → S2 double release → PO 4500000123 (₹16.25L) → GR 5000000891 (Dr Stock/Cr GR-IR) → 3 damaged units returned (122) → invoice blocked on quantity (DQ) → credit memo → GR/IR = 0 → paid day 30
*One chain, fully auditable — including the exception paths.*

## Slide 9 — Controls That Stop the Leaks
| Old leak | New control |
|---|---|
| Duplicate POs | Open-PO visibility (MD04/ME2M) + system numbering |
| Habit approvals | Classification release strategy, audit-logged |
| Invoice errors paid | Tolerances PP/DQ + MRBR blocked-invoice workflow |
| Untracked returns | 122 with reason codes + credit-memo chase |
| Grey sourcing | Source lists (fixed/blocked vendors) |

## Slide 10 — Reporting & Dashboard
*(Dashboard mockup: KPI cards, spend trend, vendor OTIF, low-stock alerts)*
- Operational: MB52/MMBE/MB51/MB5B/ME2N variants — live, drillable
- Management: Fiori dashboard on CDS views — every tile opens its source report
- Vendor scorecards: OTIF/in-full/price/responsiveness → fact-based negotiations (−3.7% on top SKUs)

## Slide 11 — Quality: How We Knew It Worked
- 54 test cases · 2 integration cycles · 12 UAT scripts on migrated data
- 18 defects found & closed, 0 reopened; boundary tests caught the one approval-bypass config bug before UAT
- UAT business sign-off 20-Mar → SteerCo GO 23-Mar

## Slide 12 — Cutover & Go-Live
- 5-day runbook: transports → master data → open POs → full count → 561 load → **±0.1% stock reconciliation** → output smoke test → GO
- Hypercare 8 weeks: 1 Sev-1 (PO email SMTP, fixed in 4h, checklist-proofed), tickets 46 → 7/week

## Slide 13 — Results (Baseline → +8 Weeks)
| KPI | Before | After |
|---|---|---|
| PR→PO cycle | 6.5 d | **1.2 d** |
| Inventory accuracy | 88% | **99.2%** |
| Duplicate POs/qtr | 14 | **0** |
| Invoice mismatch | 9% | **1.4%** |
| Stock-outs/qtr | 47 | **9** |
| Month-end recon | 8 d | **0.5 d** |
≈ ₹50.8L annual recurring benefit · payback < 22 months

## Slide 14 — Lessons Learned
1. Boundary-value testing of thresholds is non-negotiable (₹5,00,000 bug)
2. Smoke-test outputs in PRD before declaring go-live (SMTP Sev-1)
3. Key-user champions halve hypercare load
4. MRP is only as good as cleansed consumption history — parallel-run it
5. "Working as designed ≠ working as expected" — train the gaps you find in UAT

## Slide 15 — Roadmap & Close
- Phase 2: WM/EWM bins · Ariba/Business Network · serials for warranty · ERS
- Phase 3: SD order-to-cash · consignment · SAC forecasting
- **Close:** one system of record, measured business results, auditable end to end — questions welcome
*Repo: github.com/<user>/Inventory-Management-System-SAP-MM*
