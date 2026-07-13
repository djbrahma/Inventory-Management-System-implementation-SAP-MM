# Scenario-Based Interview Questions (with Model Answers)

**Format:** realistic situations an MM consultant faces; each answer shows the *diagnostic path*, not just the fix — that's what panels score. All scenarios are answerable from this repository's implementation.

---

## Procurement Scenarios

### S1. A buyer says: "My PR won't convert to a PO — the system refuses the vendor."
**Model answer (diagnostic order):** (1) ME53N — is the PR fully released (indicator G)? Blocked PRs can't convert. (2) Source list check ME03 for material+plant: is the vendor allowed/fixed, validity current, not blocked? Error 06 720 means source-list requirement is doing its job. (3) Vendor extended to the POrg (FLVN01)? (4) POrg responsible for the plant (assignment)? Most cases at TechMart were (2) — buyers attempting non-authorized vendors for brand-restricted items, which is policy, not a defect.

### S2. "The same requirement got ordered twice — two POs to two vendors. How do you prevent recurrence?"
Check how it happened: manual PO created without referencing the PR (the PR stayed open, MRP saw no coverage from a mis-dated PO, or buyer bypassed MD04). Fixes: process rule *always convert from the PR* (link closes it via EBAN-EBELN); MD04 check before manual POs; ME2M open-PO review; for MRP materials verify the first PO's delivery date lands inside the shortage horizon. TechMart went from 14 duplicates/quarter to zero with exactly these controls.

### S3. "Head of Procurement is on leave; POs above ₹5 lakh are piling up unreleased."
Immediate: activate the HR substitution (substitute inherits release code 02) — designed in, not improvised. If no substitute maintained: emergency role assignment via documented firefighter process with post-review. Never bypass by ME22N-ing values under the threshold — that's an audit finding, and the changeability config would re-trigger anyway on correction.

### S4. "A vendor claims they never received PO 4500000531."
ME23N → Messages/output status: was output created, to which email, success or error? Check output log/SCOT for send failure (our D-015 pattern), verify the vendor's order email in the BP. Re-send output; if the address was stale, fix BP + resend. Evidence trail ends the "we never got it" dispute in minutes.

### S5. "Business wants to buy from a new vendor TODAY for an urgent need; no master data exists."
Path with controls intact: MDA fast-tracks BP creation (docs can follow within 48h per SOP for genuine urgency, bank data still 4-eyes), buyer creates PO with manual price + quotation email attached, GR-based IV stays on. What you refuse: 501-style receipt without PO, or paying an invoice with no PO. Urgency changes sequence speed, never the control set.

---

## Inventory Scenarios

### S6. "MB52 shows 27 laptops; the shelf has 24. Storekeeper wants to 'correct' stock."
Never "correct" via 561/502-style entries. Path: same-day recount → check MB51 for un-posted physical events (dispatch posted late? transfer half-posted?) → if genuinely unexplained, physical inventory document (MI01/MI04/MI07) posts the difference to GBB-INV with an audit trail, and the variance feeds shrinkage analysis. The 3-unit gap at TechMart in week 2 turned out to be an unposted 311 to FG01 — process coaching, not shrinkage.

### S7. "A truck arrives with 30 units against a PO for 25. The driver won't wait."
MIGO caps at 26 (5% tolerance). Receive 25 (or 26 with buyer's confirmation), refuse the rest on the delivery note copy with driver signature. The excess is the vendor's logistics problem — accepting it "informally" recreates the untracked-stock world. If the buyer genuinely wants the extra 4: PO change first (re-release if threshold crossed), then receive.

### S8. "Month-end: MB52 total doesn't tie to the stock GL account."
Should be structurally impossible (stock accounts post automatically only) — so check: (1) direct FI postings to 1310000 (account's "post automatically" flag slipped?), (2) timing — movements posted after the GL extract (re-run both as of the same timestamp), (3) valuation-class layout mismatches (comparing wrong account subset — use /TMFIN layout). At TechMart the one occurrence was (2): a 21:58 GR between two report runs.

### S9. "Stock shows in-transit for 12 days between TM10 and TM50; truck arrived a week ago."
MB5T identifies the STO; receiving plant never posted the 101 (paper delivery note sat in a tray). Post the receipt with actual date (period rules permitting), coach the dock-side-posting SOP, and add the in-transit aging line to the weekly ops review — which is exactly why two-step STO was chosen: the gap is *visible*.

### S10. "Cycle count posts a large negative difference on a high-value item; warehouse manager wants it quietly booked."
Post the difference honestly (MI07, within their authorization limit — large values escalate by design), then root-cause: MB51 full movement audit, check for unposted returns/dispatches, review access logs. Quiet booking without investigation is exactly what inventory fraud looks like; the tolerance-by-role design exists for this conversation.

---

## Invoice & Finance Scenarios

### S11. "AP posted an invoice; it's blocked; vendor is threatening to stop supply."
MRBR shows block reason. Price block: compare invoice vs. PO vs. info record — if the vendor raised prices unilaterally, that's a buyer negotiation, not an AP release; if our PO price was stale, correct PO → release. Quantity block: check GR completeness (dock delay?) or short-shipment credit path. Communicate the *reason and path* to the vendor same-day — blocks with silence damage relationships; blocks with process protect them.

### S12. "The GR/IR account balance keeps growing."
MB5S by age: (a) GR-no-invoice items — vendors slow to bill (accrual at close, chase list), (b) invoice-no-GR — shouldn't exist with GR-based IV; investigate exceptions, (c) residues from returns/price changes → credit memos or MR11 write-offs with FI agreement. Assign owners per bucket; TechMart reviews weekly, clears monthly.

### S13. "Vendor billed at ₹66,500 against PO price ₹65,000 and says 'prices went up March 1'."
Invoice posts blocked (PP). Contract truth: PIR validity said ₹65,000 through July — vendor honors PO price, credit note requested. If a genuine agreed increase existed but wasn't maintained: buyer updates PIR (ME12, quotation attached) for *future* POs; existing PO stands at order price unless commercially renegotiated. The system defends whichever truth is documented.

### S14. "Duplicate payment risk: same invoice arrived by email and courier, entered twice by two clerks."
Second entry hits the duplicate check (reference+date+amount+vendor) — warning/block per config. If reference was typo-varied and both posted: MR8M one document before payment run; if already paid, vendor recovery + RCA on the reference-entry SOP. Prevention layers: duplicate check config, single AP mailbox intake, reference-verbatim rule.

---

## MRP & Master Data Scenarios

### S15. "MRP created a PR for 400 keyboards; normal order is 40."
Check the inputs it obeyed: MD04 for the demand spike (fat-finger issue posting? duplicated STO demand?), MARC for a mangled ROP/max (400 vs 40 typo in MM17 mass change?), lot-size HB math. Fix the data, delete/adjust the PR item, and — the lesson — buyer review of MRP output (our design) is the net that catches it before commitment.

### S16. "A new material never triggers MRP although stock hit zero."
MRP type ND (new items start unplanned by policy — promotion to VB is the quarterly review) or missing plant extension/MRP views, or SLoc stock sitting in an excluded location. MD04 header shows the MRP type instantly.

### S17. "Two material numbers turn out to be the same physical SKU (legacy duplicate that survived cleansing)."
Pick the survivor (the one with richer history), block the duplicate for purchasing/postings, transfer stock via 309/311-type posting with documentation, repoint open documents, flag duplicate for deletion (MM06), merge notes in both records, and RCA the duplicate-check miss (MPN was blank on one — validation script extended; this is literally hypercare finding class D-016's cousin).

### S18. "Warehouse manager wants reorder points doubled 'to be safe' after one stock-out."
Data conversation, not authority conversation: pull the stock-out's cause (MB5B — was it a demand spike or a vendor delay?), show the carrying-cost of doubling (₹ value of extra 15 units × 12%), and adjust the *right* lever — safety stock for variability, ROP for lead-time change, or vendor OTIF action if Cisco's P90 tail is the culprit (it was; safety stock on 100028 went 1→2, not double).

---

## Project & Design Scenarios

### S19. "Client insists on a custom approval app instead of standard release strategy."
Fit-to-standard discipline: demonstrate classic strategy + Fiori ME54N/ME29N apps against their actual approval matrix; cost the custom path honestly (build + lifetime upgrades + audit unfamiliarity); reserve development for genuine gaps. TechMart's matrix fit standard 100% — the ask dissolved in the demo (this is CCB story OP-03).

### S20. "Mid-UAT, the CFO asks to add a third approval level for capex-like items."
Change control, not heroics: CR with impact (config S3 strategy addition, classification values, role, tests TD-REL extension, training delta ≈ 3 days), CCB decision. Technically easy — which is exactly why the CCB must decide scope, not the consultant's enthusiasm. (TechMart's real CCB deferred an equivalent to Phase 2.)

### S21. "You inherit this system post-go-live. What do you check in week 1?"
Ops heartbeat: job log (MRP/ME59N/MMPV), MD06 exception volume trend, MRBR aging, MB5S GR/IR aging, output monitor, failed-movement log, open transports vs. PRD, and the top-10 hypercare ticket themes. Then read the as-built [Configuration Document](../10_Project_Documents/Configuration%20Document.md) — this repository *is* that handover.
