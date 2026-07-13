# 100 SAP MM Interview Questions & Answers

**Organized:** Beginner (1–35) · Intermediate (36–70) · Advanced (71–100)
**Convention:** answers are deliberately compact — the model answer you *speak*, with repository cross-references where this project is the evidence. Scenario drills: [Scenario Based Questions.md](Scenario%20Based%20Questions.md).

---

## Beginner (1–35)

**1. What is SAP MM and where does it sit in S/4HANA?**
Materials Management — the logistics module covering procurement (MM-PUR), inventory management (MM-IM), and invoice verification (MM-IV), tightly integrated with FI (valuation, payables) and feeding SD/PP.

**2. What is the procure-to-pay (P2P) cycle?**
Demand → PR → approval → PO → GR → invoice verification → payment. Golden-thread walkthrough with documents and postings: [End-to-End Scenario](../07_Business_Process_Execution/End-to-End%20Scenario.md).

**3. Company code vs. plant?**
Company code = legal/financial entity producing a balance sheet; plant = logistics unit where stock is quantified, valuated (typically) and planned. TechMart: 1 company code, 5 plants ([why](../04_Organization_Structure/Company%20Code.md)).

**4. What is a storage location?**
A quantity-only subdivision of a plant (no separate valuation, no own MRP by default). TechMart runs an identical 5-SLoc template per plant.

**5. What is a purchasing organization?**
The unit that negotiates conditions and is legally responsible for purchasing documents; vendor prices/data are keyed to it. Can be plant-specific, company-wide, or cross-company.

**6. What is a purchasing group?**
The operational buyer (team) processing documents — free-standing (assigned to nothing), used for routing, contacts on the PO form, and reporting.

**7. Difference between purchasing org and purchasing group in one line?**
POrg owns the vendor relationship; PGr owns the shopping cart.

**8. What is a material master and why "views"?**
The central record per article; views (Basic, Purchasing, MRP, Accounting…) separate ownership and org level — Basic is client-wide, Purchasing/MRP per plant, Accounting per valuation area.

**9. Name common material types and when you'd use them.**
ROH raw materials, HALB semi-finished, FERT finished (in-house), HAWA trading goods, ERSA spares, NLAG non-stock, DIEN services. Distributors like TechMart live on HAWA (+ERSA).

**10. What is a vendor master in S/4HANA?**
A Business Partner (transaction BP) with roles — general data, FI vendor (per company code: recon account, terms), supplier (per POrg: currency, terms, GR-IV flag). XK01 is deprecated; CVI syncs LFA1/LFB1/LFM1.

**11. What is a purchase requisition?**
An internal, non-binding request to procure — from users (ME51N) or MRP; becomes binding only when converted to a PO.

**12. What is a purchase order?**
The legal external commitment to a vendor: header (vendor, org data, terms) + items (material, qty, price, plant) + schedule lines.

**13. What is a goods receipt and its immediate effects?**
MIGO 101 against PO: stock quantity up, stock value up at PO price, FI document (Dr Stock/Cr GR-IR), PO history updated, MRP sees the receipt.

**14. What is invoice verification?**
MIRO matching invoice ↔ PO price ↔ GR quantity (3-way match); in-tolerance posts payable, deviations post blocked for review (MRBR).

**15. What is a movement type?**
A 3-digit key controlling a goods movement's direction, stock/value effect, screen behavior, and GL determination (via value strings). Examples: 101 GR, 102 reversal, 122 return, 201 GI to cost center, 311 SLoc transfer, 561 initial load.

**16. Difference between MB52, MMBE, MB51?**
MB52 = current stock list with values (many materials); MMBE = one material's stock across org levels incl. on-order; MB51 = movement document history.

**17. What is MRP?**
Material Requirements Planning — compares demand vs. supply and creates procurement proposals. TechMart uses consumption-based reorder-point planning (type VB) with MRP Live.

**18. What is a reorder point?**
The stock level that triggers replenishment: avg daily demand × lead time + safety stock. Maintained per material/plant (MRP 1 view).

**19. What is safety stock?**
Buffer against demand/lead-time variability; TechMart sizes it as Z × σ(demand) × √(lead time) at 95% service for A items.

**20. What is a purchasing info record?**
The vendor-material relationship at POrg level: negotiated price/conditions with validity, lead time, tolerances (tables EINA/EINE). It's why buyers don't type prices.

**21. What is a source list?**
Allowed/fixed/blocked vendors per material+plant+period (EORD); enforces sourcing policy and enables automatic source assignment for MRP PRs.

**22. What is a quota arrangement?**
Percentage split of demand across multiple valid sources over time — not used at TechMart Phase 1 (source lists suffice).

**23. What are payment terms?**
Cash-discount/due-date rules (e.g., Z030 = net 30) defaulting from vendor master to PO to invoice, driving F110 payment timing.

**24. What is a release strategy?**
SAP's approval workflow for PRs/POs based on classification (value, doc type…); defines who approves in which order. TechMart: 2 levels at ₹1L/₹5L ([full config](../06_Configuration/Release%20Strategy.md)).

**25. PR release vs. PO release?**
PR: item-level possible, gates conversion. PO: header-level only, gates output/commitment.

**26. What is stock transfer vs. transfer posting?**
Stock transfer moves goods physically (301 plant-to-plant, 311 SLoc-to-SLoc, STO with 351+101); transfer posting changes stock category/status (e.g., 344 unrestricted→blocked) possibly without physical movement.

**27. What are the three stock types?**
Unrestricted (usable), quality inspection (held for checking), blocked (rejected/unavailable). Movements can post to any; transfers switch between them.

**28. What is a stock transport order?**
A PO (type UB) whose "vendor" is a supplying plant; two-step flow shows in-transit stock (MB5T); no vendor invoice.

**29. What is physical inventory in SAP?**
Count processes reconciling book vs. physical stock: create doc (MI01), enter count (MI04), post differences (MI07 → movements 701/702). TechMart uses ABC cycle counting.

**30. What is the GR/IR account?**
The clearing account bridging goods receipt (credit) and invoice receipt (debit); per-PO balance zero when matched; monitored via MB5S, maintained via MR11.

**31. What is MIGO's design principle?**
One transaction for all goods movements via action (GR, return, cancel, transfer…) + reference (PO, material doc, others) combinations.

**32. What is a material document vs. accounting document?**
Material document records the quantity movement (MATDOC); the accounting document records the value effect (ACDOCA); MIGO creates both where value changes (311 creates no FI doc).

**33. What is a one-time vendor?**
An account group (CPD-style) for genuine one-off suppliers — address entered at document time, no full master data.

**34. What does "delivery completed" indicator do?**
Closes the PO item for further GR expectations — removes it from open-PO reports and MD04 even if under-delivered within tolerance.

**35. Which fiscal year variant suits India and why?**
V3 (April–March + 4 special periods) matching the statutory year; TechMart went live 01-Apr for clean period-1 alignment.

---

## Intermediate (36–70)

**36. Explain automatic account determination (OBYC) end to end.**
Movement type → value string → transaction keys (BSX stock, WRX GR/IR, GBB offsets, PRD price diff); system resolves GL via chart of accounts + valuation grouping code + valuation class. Worked mapping: [MM Configuration §6](../06_Configuration/Material%20Management%20Configuration.md).

**37. What is a valuation class and how does it connect material to GL?**
Accounting-1 attribute (allowed values via the material type's account category reference) that OBYC uses to pick accounts — 3100 → stock GL 1310000 at TechMart.

**38. Moving average (V) vs. standard price (S) — mechanics and use.**
V: MAP = total value/total qty, recalculated at GR/IV; actual-cost tracking for trading/raw materials. S: fixed price, differences post to PRD; used for manufactured goods with cost rollups.

**39. What happens to MAP when the invoice price differs from the PO price?**
If stock coverage ≥ invoiced qty, the difference adjusts stock value (MAP moves); shortfall portion posts to PRD. Tested in TC-IV-005.

**40. Explain GR-based invoice verification and why mandate it.**
Flag (vendor→PO item) making invoice lines reference GRs: quantity ceiling = received, invoice impossible before GR. It's the enforcement backbone of TechMart's 3-way match.

**41. Which tolerance keys matter at invoice and what do they do?**
PP price variance (block beyond ±2.5%/₹500 at TechMart), DQ quantity over-billing (block), BD small differences (auto-post ≤ ₹50). Config: [Inventory Configuration §5](../06_Configuration/Inventory%20Configuration.md).

**42. How are blocked invoices processed?**
Payment block R set at posting; MRBR lists by block reason; resolution = credit memo / PO correction / documented manual release — segregated from the entering clerk.

**43. Walk through the accounting entries of the full P2P cycle.**
GR: Dr Stock, Cr GR/IR. IV: Dr GR/IR + Dr GST input, Cr Vendor. Payment: Dr Vendor, Cr Bank. Return 122 mirrors GR; credit memo mirrors IV.

**44. How does the release strategy technically determine?**
Document values fill communication structure CEBAN/CEKKO → classified against class (type 032) characteristics → matching strategy from the release group applies its code sequence and indicators.

**45. What resets a release?**
Value/quantity changes when indicators are configured "changeable with re-determination" — deliberate at TechMart (TC-REL-004).

**46. Difference between contract and scheduling agreement?**
Contract: outline commitment (target qty/value), release orders against it. Scheduling agreement: one document with delivery schedule lines. Both are outline agreements (ME31K/ME31L family).

**47. What is ME59N and its prerequisites?**
Automatic PR→PO conversion: released PR + assigned (fixed) source + valid info record + AutoPO flags on material and vendor.

**48. How does source determination sequence work?**
Quota arrangement → source list (fixed/allowed/blocked) → info records; "source list required" makes an entry mandatory. Flow diagram: [Source List §4](../05_Master_Data/Source%20List.md).

**49. What is a purchasing value key?**
Material-master key defaulting reminder/expediting days and delivery tolerances into info records/POs — TM1 at TechMart (3/7/12 days, 0/5%).

**50. Explain lot-sizing procedure HB and alternatives.**
HB replenishes to maximum stock at reorder breach (min/max policy). Alternatives: EX exact, FX fixed, TB daily, WB weekly — chosen per demand pattern.

**51. Classic MRP vs. MRP Live?**
MRP Live executes planning in HANA (set-based), dramatically faster (4 min for TechMart's 5 plants), enabling intraday runs; planning logic for standard cases equivalent.

**52. What are MRP exception messages?**
Planner alerts (e.g., 96 below safety, 10/15 reschedule) surfaced in MD04/MD06 — TechMart's buyers work the exception list, not the full stock list.

**53. How do you exclude storage-location stock from MRP and why would you?**
MRP indicator on the MARD (SLoc MRP data): TechMart excludes RT01 so uninspected returns don't suppress replenishment (defect D-016 was this flag missing on one record).

**54. What is a factory calendar's role in MM?**
Working-day arithmetic for delivery-date scheduling; plant-specific holiday calendars (Z1–Z5) prevent MRP from scheduling receipts on regional holidays.

**55. Number ranges: internal vs. external — trade-offs?**
Internal: system-assigned, collision-free, no semantic games (TechMart everywhere). External: human-meaningful but invites the legacy-code chaos that caused duplicate SKUs.

**56. What is the business place in Indian localization?**
GST registration unit (GSTIN) mapped per plant/state; drives tax determination and GST reporting — TM01 holds 5 GSTINs.

**57. How is GST handled on a TechMart PO/invoice?**
Tax code J5 (18% input) from info record/PO; MIRO computes and posts GST input credit line; timing discipline matters for GSTR alignment.

**58. What is MMPV/MMRV and what goes wrong around periods?**
MMPV shifts the MM posting period monthly; MMRV allows posting to the previous period. Classic error "posting only possible in periods…" = date outside the open window.

**59. What is MR11 for?**
GR/IR maintenance: writes off residual balances where no further GR/invoice will come (e.g., accepted short deliveries) — month-end hygiene after MB5S review.

**60. How do you cancel wrongly posted documents?**
GR: MIGO cancellation (102) referencing the material doc. Invoice: MR8M (creates reversal; FI clearing follows). Never "fix" via unrelated compensating movements — audit trail.

**61. Over/under-delivery tolerances — where set, where enforced?**
Set in info record/purchasing value key, copied to PO item, enforced at MIGO (TechMart: 0% under tracked as open, 5% over hard-capped).

**62. What are partner functions on a vendor?**
Roles like ordering address (OA), invoicing party (PI), goods supplier (GS) allowing document flows through different entities of one supplier group.

**63. What is ERS (Evaluated Receipt Settlement)?**
Self-billing: system generates the invoice from GR × PO price — no vendor invoice entry; needs pristine price/tax data. TechMart Phase-2 candidate for top OEMs.

**64. How is vendor evaluation configured (ME61/ME6H)?**
Main criteria (price/quality/delivery/service) with weights per POrg; scores semi-automatic from document history. TechMart overlays a composite scorecard ([Vendor Report](../08_Reports/Vendor%20Report.md)).

**65. What is the difference between planned and unplanned delivery costs?**
Planned: conditions on the PO (FRB1 freight) accrued at GR to clearing accounts. Unplanned: only known at invoice, entered in MIRO (distributed or separate line per config).

**66. What is a material ledger and is it mandatory in S/4?**
Actual costing/multi-currency valuation layer; the *ledger* is mandatory in S/4HANA (stock values in ACDOCA), actual costing remains optional — TechMart runs without actual costing.

**67. Consignment procurement in one paragraph?**
Vendor stock at your site, unowned until withdrawal (mvt 411 K); liability settles via MRKO, price from consignment info record. Out of TechMart Phase 1 scope.

**68. Subcontracting in one paragraph?**
You send components (541) to a vendor who returns processed material (101 with 543 consumption); BOM drives component determination; charges = service price. Not used by a pure distributor.

**69. How do authorizations control MM operationally?**
Objects like M_MSEG_WWA (movements per plant), M_BEST_EKG/EKO (PO by group/org), M_EINK_FRG (release codes) — the technical skeleton of SoD ([role design](../03_System_Architecture/Architecture.md)).

**70. What reporting answers "what did we buy from X last quarter"?**
ME2L (vendor), ME2M (material), ME80FN general analysis, or CDS/embedded analytics — plus TechMart's spend pack ([Purchase Report](../08_Reports/Purchase%20Report.md)).

---

## Advanced (71–100)

**71. MKPF/MSEG vs. MATDOC — what changed in S/4 and why does it matter?**
Goods movements now write the single MATDOC table; MKPF/MSEG became compatibility views and aggregate stock tables became projections. Removes aggregate locking → concurrent MIGO scales; custom code reading MSEG still works but shouldn't be written new.

**72. Where do stock quantities "live" in S/4HANA?**
Computed on-the-fly from MATDOC (plus reference snapshots); MARD-LABST etc. are compatibility projections, not maintained aggregates.

**73. Design question: one plant with 5 SLocs vs. 5 plants — decision criteria?**
Separate valuation (MAP), independent MRP, inter-site transfer visibility, statutory registrations (GSTIN), and P&L analysis per site ⇒ plants. Only intra-site zoning ⇒ SLocs. TechMart chose 5 plants on all five criteria.

**74. Why is the valuation-level decision (OX14) effectively irreversible?**
All valuation data (MBEW keys), account determination, and open documents are built on it; SAP offers conversion only as a service project. It's configured before any material exists.

**75. Explain the full technical chain from movement type to GL account.**
Movement type → value string (e.g., WE01) → posting transaction keys (BSX/WRX/GBB+modifier/PRD) → OBYC rules keyed by chart of accounts + valuation grouping code (OMWD) + valuation class → GL. Debug via OMWB simulation.

**76. GBB account modifiers — name the ones that matter.**
VBR consumption (201), BSA initial stock (561), INV inventory differences (701/702), VAX/VAY sales-side issues, ZOB GR without PO, VKA sales order stock. TechMart's live set: [MM Configuration §6](../06_Configuration/Material%20Management%20Configuration.md).

**77. An invoice posts to PRD although stock exists — why might that be?**
Stock coverage below invoiced quantity at posting time (issues between GR and IV), price control S (always PRD), or negative stock coverage situations — check MBEW qty vs. RSEG qty timing.

**78. How would you design release strategy for a 4-level, multi-dimensional approval (value + material group + plant)?**
Additional characteristics on CEBAN/CEKKO (WGBEZ/WERKS), strategies per combination, prerequisites matrix for sequence, and workflow for role resolution — while warning: each dimension multiplies strategies; keep the matrix maintainable (TechMart deliberately stayed value-only).

**79. Classic release strategy vs. flexible workflow in S/4 — trade-offs?**
Classic: classification-driven, transparent tables (T16FS), mature, GUI-centric. Flexible workflow: Fiori-native, runtime-configurable teams, better delegation UX, but younger tooling. TechMart chose classic (AD-04) with an upgrade note.

**80. How does the system prevent paying for goods never received — list every layer.**
GR-based IV (no invoice before GR), DQ tolerance (no qty above GR), 3-way match price control (PP), duplicate invoice check, payment block workflow (MRBR), SoD (entry ≠ release), and GR/IR reconciliation (MB5S) as detective control.

**81. Cutover: how do you migrate open POs and why not load history?**
Re-create open POs (or load via API) with remaining quantities; history stays in the legacy archive because migrated documents would need consistent FI/stock history behind them — cost/benefit almost never justifies it. TechMart re-keyed 25 open POs with 4-eyes verification.

**82. How do you value opening stock at cutover?**
561 loads at defined value (last purchase price / audited valuation); the offset GBB-BSA books against an initial-entry account; reconcile MB52 ↔ count sheets ↔ FI stock accounts before declaring go-live (±0.1% at TechMart).

**83. What's your month-end MM close checklist?**
MMPV shift; MMRV window policy; MB5S GR/IR aging → MR11 decisions; MB52↔GL reconciliation by valuation class; blocked invoice sweep; MD04 hygiene (stale receipts); dashboard publication.

**84. LTMC/Migration Cockpit vs. LSMW in S/4?**
Migration Cockpit (staging tables/templates, S/4-native objects) is the supported path; LSMW is legacy/unsupported-ish for S/4 targets. TechMart: Cockpit for masters, MIGO-based loader for stock.

**85. How do CDS views expose MM data, and give examples?**
VDM views (I_PurchaseOrder, I_PurchaseOrderItem, I_MaterialStock) with associations and annotations feed Fiori/embedded analytics via OData; TechMart's dashboard reads custom Z-CDS built on these ([Dashboard spec](../08_Reports/Dashboard%20Mockups.md)).

**86. Where would you put a custom validation on goods movements, and what's the risk?**
BAdIs (e.g., MB_DOCUMENT_BADI / enhancement spots) — never in field exits hacks; risk is breaking posting performance/atomicity (keep checks fast, no external calls). TechMart's only movement-adjacent code is the STO UoM check (E-02).

**87. How does the system behave if OBYC is missing an account for a movement?**
Posting terminates with account-determination error (M8/KI class) at the exact user moment — why OMWB simulation of every in-scope movement is a unit-test gate (TC-CFG discipline).

**88. Explain in-transit stock accounting for two-step STO between plants of one company code.**
Issue 351: stock leaves supplying plant into "in transit" at supplying plant's MAP (valuated, visible MB5T); receipt 101 brings it into receiving plant; MAP differences post as price differences/UMB where applicable — one company code means no intercompany billing.

**89. What are the classic causes of GR/IR balances that never clear?**
Under-delivery without "delivery completed", price changes between GR and IV, returns after invoice, currency/rounding residue, duplicate GR with single invoice. Detective: MB5S; corrective: complete flags, credit memos, MR11.

**90. How do you performance-protect a high-volume MIGO environment?**
S/4 already removed aggregate locks (MATDOC); remaining care: lean output determination, no synchronous custom checks/calls in posting BAdIs, number-range buffering awareness, and archiving strategy for MATDOC growth.

**91. Design a vendor-return process where the invoice was already paid.**
122 return (reason-coded) → request credit note → MIRO credit memo (Dr vendor) → F110 nets against next payments or refund handling; if vendor refuses, dispute case with EKBE/MB51 evidence. Governance: returns SLA in vendor scorecard.

**92. What is split valuation and when would TechMart need it?**
Multiple valuation types (e.g., new vs. refurbished) per material with separate MAPs under one material number. Trigger: TechMart's Phase-3 refurbished-hardware line.

**93. Batch management vs. serial numbers for hardware distribution?**
Batch = lot-level control (mfg date, firmware lot); serial = unit-level identity (warranty). Warranty tracking wants serials at GR/GI — TechMart Phase-2 with scanning hardware.

**94. How would you integrate a vendor punch-out/marketplace (Ariba) later?**
Business Network integration: PO/order-confirmation/ASN/invoice cXML flows replacing email PDF; MM stays the system of record; touchless IV rate rises. Positioned Phase 2 in the [roadmap](../01_Project_Overview/Objectives.md).

**95. What breaks functionally if two plants shared one GSTIN incorrectly?**
Tax determination on interstate vs. intrastate flows misclassifies (IGST vs. CGST/SGST), e-invoicing/GSTR mismatches follow — why business place per state/plant is non-negotiable in India.

**96. How do you test authorization design, not just function?**
Negative testing per role (attempt matrix — TC-AUT-001), SoD rule scan against role assignments, and quarterly re-certification; a role test that only proves *allowed* actions is half a test.

**97. A buyer demands a price change on a released PO the vendor already confirmed — walk the control path.**
ME22N change → release re-determination (value change) → re-approval → new output version to vendor; info record deliberately untouched unless the negotiated price truly changed (then ME12 with quotation reference).

**98. How do you keep MRP master data honest at scale?**
Closed loop: lead-time actuals vs. PIR (vendor report §4), quarterly ZROP_REVIEW recalibration, exception-message triage discipline, ABC re-classification (MIBC), and a data-smell dashboard (lesson D-05).

**99. Which three configuration objects would you check first on a strange GL posting from MIGO?**
Movement type's value string/account modification (OMJJ), OBYC entry for the derived transaction key + valuation class, and the material's valuation class/price control (MBEW) — in that order, with OMWB simulation reproducing it.

**100. What makes this portfolio project defensible in a technical interview?**
Every claim has an artifact: config with IMG paths and transports, document chains with numbers and postings, test cases with failures and fixes, reconciled cutover, and measured KPIs — ask any question from layers 01–14 and the answer is written down and internally consistent.
