# User Manual — SAP MM at TechMart

| | |
|---|---|
| **Audience** | All TechMart SAP users (storekeepers, buyers, approvers, AP, master data) |
| **Document ID** | TM-SAP-UM-001 · Version 1.2 (post-hypercare) |
| **Author** | Technical Writer, with key-user review |
| **Format note** | Each chapter = one task, written for the person doing it. Keep the Quick Reference Card (last page) at your desk. |

---

## 1. Logging In

### Fiori Launchpad (everyone)
1. Open the browser link `https://fiori.techmart.example` (bookmarked on your desktop as **SAP TechMart**).
2. Sign in with your **Windows username/password** (single sign-on; if prompted again, press *Log On with Windows*).
3. Your homepage shows only the tiles for your role (e.g., storekeepers see *Post Goods Receipt*, *Stock Overview*).
4. **Forgot password?** It is your Windows password — call IT helpdesk ext. 1200.

### SAP GUI (power users only)
1. Open **SAP Logon 8.0** → entry *S4P Production*.
2. Client `300`, your user ID, password → Enter.
3. Never share credentials — every posting is recorded under your name (audit).

---

## 2. Creating a Material (Master Data Analyst)

**Before you start:** approved *Material Request Form* with manufacturer part number; you checked for duplicates (search MM60 by description AND MPN).

1. `MM01` → Material type `HAWA` (trading) or `ERSA` (spare part). Leave the number field **empty**.
2. Select views: Basic 1, Purchasing, MRP 1, MRP 2, Plant/Storage 1, Accounting 1.
3. Org levels: the requesting plant + storage location `MW01` (or `SP01` for ERSA).
4. Fill using the request form — pattern for description: `Brand Model KeySpec` (≤40 chars). Mandatory: material group, purchasing group, MRP data (from the form's agreed reorder/max), valuation class `3100`/`3040`, price control `V` + quotation price.
5. **Save** and note the number (e.g., 100037). Reply it on the request ticket.
6. **Then:** create the info record (chapter 4 sidebar) or hand to the buyer; extend to other plants only when they will stock it.

*Full walkthrough with example: [Create Material guide](../07_Business_Process_Execution/Create%20Material.md).*

---

## 3. Creating a Vendor (Master Data Analyst)

**Before you start:** onboarding pack complete — GST certificate, PAN, cancelled cheque, signed agreement. Bank details must be verified by AP supervisor **before** you save (4-eyes rule).

1. `BP` → Create **Organization**, grouping `TMVN`.
2. Role *Business Partner (Gen.)*: name (as per GST certificate!), address, search term, order email/phone; Identification tab → GSTIN + PAN; Payment tab → bank details (with AP supervisor watching).
3. Switch role to *FI Vendor (FLVN00)*, company code `TM01`: reconciliation account `2110000`, payment terms per agreement.
4. Switch role to *Supplier (FLVN01)*, POrg `TMCP` (plus zones if instructed): currency INR, terms, **GR-based IV must stay ticked**.
5. Save, note the number (2000xx), close the ticket. Buyer creates prices (ME11) next.

---

## 4. Raising a Purchase Requisition (Any Authorized Requester / Buyer)

**When?** MRP covers routine refills automatically. Raise a manual PR for: new items, projects, quantities beyond normal coverage.

1. `ME51N` → type `NB`.
2. Item row: material number (use F4 search by description), quantity, delivery date (be realistic — the system warns if inside the vendor's lead time), plant, storage location `MW01`.
3. Check the **Valuation** tab shows a sensible price (it defaults — if zero, tell the buyer; don't guess).
4. **Source of supply** tab → *Assign Source* (usually finds the fixed vendor automatically).
5. Item text: why you need it (approvers read this!).
6. Save. Note the PR number (00100xxxxx). If ≥ ₹1 lakh it now waits for approval — your approver gets an email.

**Track it:** `ME53N` → Release Strategy tab shows who still needs to approve.

---

## 5. Approving (Managers / Head of Procurement)

1. Click the link in the notification email, or open `ME54N` (single) / `ME55` (your whole queue, release code 01 or 02).
2. Read the item + text; check the justification (for stock items the MD04 coverage is one click away — ask a buyer to walk you through it once).
3. **Release** (green flag) or **Reject** with a note. Don't sit on it — pending >24 h triggers reminders, >48 h escalates.
4. POs ≥ ₹5 lakh need your release too: `ME29N` from the email link.

---

## 6. Creating a Purchase Order (Buyers)

**Routine path (most days):** the 07:30 auto-job converts approved, sourced PRs itself. Your morning job is `MD04` (your materials) + the conversion log — fix what it flags.

**Manual path:**
1. `ME21N`, type `NB`. Document overview on → *My Purchase Requisitions* → drag the released PR into the cart.
2. Verify: vendor, price (came from the info record — **never** overtype without a written quotation), delivery date, plant/SLoc.
3. Delivery instruction text if needed. **Check** then **Save**.
4. ≥ ₹5 lakh → ask the Head of Procurement to release (they get an email). The PO emails itself to the vendor after release — check the *Messages* status on the PO if the vendor claims non-receipt (chapter 10).

**Inter-warehouse stock:** same screen, type `UB`, *supplying plant* instead of vendor. The warehouse posts 351 on dispatch and the receiving plant posts a normal GR.

---

## 7. Posting a Goods Receipt (Storekeepers)

**At the dock, while the truck waits:**
1. `MIGO` → *Goods Receipt* + *Purchase Order* → type/scan the PO number from the delivery note → Enter.
2. Compare **physically**: count cartons/units vs. delivery note vs. proposed quantity. Enter what you actually counted.
3. Header: delivery note number (mandatory), today's date.
4. Item: storage location `MW01`, tick *Item OK*.
5. **Check** → **Post**. The GR slip prints — sign it, staple to the delivery note, file in the day folder.

**Rules that protect you:**
- More arrived than ordered? You can receive max +5%. Beyond that, refuse the excess and tell your buyer.
- Damage visible? Receive into *Blocked* stock or receive OK qty only — then chapter 8.
- **Never** post before goods physically arrive, never after the truck leaves with a promise.

---

## 8. Returning Goods to a Vendor (Storekeepers)

1. Find the GR document: `MB51` (material + date) or from the PO's history tab.
2. `MIGO` → *Return Delivery* + *Material Document* → enter the GR document number.
3. Enter the return quantity, **reason code** (pick honestly — damaged / wrong item / short-ship / quality; these feed vendor report cards).
4. Post; the return slip travels with the pickup. AP handles the credit note — attach the slip copy to the ticket.

---

## 9. Entering an Invoice (AP Clerks)

1. `MIRO`, company `TM01`.
2. Basic data from the paper/PDF invoice: date, **reference = vendor's invoice number exactly** (duplicates are auto-caught), gross amount, tax code `J5` (18% GST) with *Calculate tax* ticked.
3. PO reference: the PO number from the invoice. The lines propose **received** quantities/prices.
4. Balance must be **0.00 green**. If red: re-check gross vs. tax vs. lines — don't force it.
5. **Simulate** (see the postings), then **Post**.
6. If it posts **blocked** (variance message): normal! It goes to your supervisor's MRBR queue — attach the invoice scan to the ticket and move on. Never chase the vendor to "match our number" — the block process decides.

---

## 10. Reports Everyone Uses

| Question | Open This | Tips |
|---|---|---|
| "How much stock do we have?" | `MB52` (layout /TMOPS) or Fiori *Warehouse Stock* | Filter your plant; value column is month-end truth |
| "Where is material X across plants?" | `MMBE` | Includes on-order and in-transit |
| "What moved yesterday?" | `MB51` | Filter movement type: 101 receipts, 122 returns… |
| "Which POs are still undelivered?" | `ME2N` variant TM_OPEN_GR | Sort by days overdue |
| "Did my PR become a PO?" | `ME53N` → status tab | PO number appears on the item |
| "Why hasn't the vendor been paid?" | Ask AP to check `FBL1N` / MRBR | Usually a block doing its job |
| "Is the dashboard number real?" | Click the tile — it opens the source report | Same tables, same truth |

---

## 11. Common Errors — What They Mean, What To Do

| Message | Meaning | Do This |
|---|---|---|
| *Material not maintained in plant …* | Item not set up for your plant | Ticket to Master Data with material + plant |
| *Purchasing organization not responsible for plant* | Wrong POrg picked | Use your default (TMCP/TMEP/TMSP per your team) |
| *Vendor not created for purchasing organization* | Vendor needs extension | Ticket to Master Data |
| *Source not included in list…* | That brand must be bought from the authorized vendor | Use the fixed source; policy question → Procurement Head |
| *PR/PO has not been released* | Approval pending | Check release tab; nudge the approver, not IT |
| *Posting only possible in periods…* | Date in a closed month | Use today's date; month-close questions → Finance |
| *Deficit of PU GR quantity* | Returning/canceling more than that document had | Pick the correct material document |
| Balance not zero in MIRO | Amount/tax/lines disagree | Recheck gross incl. GST and tax code |
| *Check if invoice already entered* | Same vendor invoice reference exists | Verify — it usually IS a duplicate |

## 12. Troubleshooting & Support Path

1. **Try the manual chapter** for your task (2 minutes).
2. **Plant key user** (your trained colleague) — solves 80% on the spot.
3. **IT Helpdesk ext. 1200 / helpdesk@techmart.example** — quote transaction, exact message, document numbers, screenshot.
4. Sev guide: business stopped = call; single document stuck = ticket; question = key user.

## 13. FAQs

**Q: The system's stock says 12 but the shelf has 11.** Tell your key user the same day — a recount + difference posting (MI-process) fixes the books honestly. Never "adjust" by posting a fake movement.
**Q: Can I change a PO after the vendor confirmed?** Buyers can (ME22N), but big changes reset approvals and re-send output — coordinate with the vendor.
**Q: The vendor emailed a price increase — do I change the PO?** No. Forward to the buyer; prices change via the info record with a signed quotation.
**Q: I posted the wrong quantity in MIGO.** Same day, tell your key user: a cancellation (102) reverses cleanly. It's a 2-minute fix and nobody is in trouble — hiding it is the problem.
**Q: Why can't I just receive goods without a PO like before?** Because that's how ₹18 lakh of duplicates and unmatched invoices happened. The PO reference protects you and the company.
**Q: Fiori tile missing?** Role issue — helpdesk with your user ID and the tile name.

---

## 14. Quick Reference Card (Print Me)

| Task | T-Code / Tile |
|---|---|
| Stock check | MB52 / MMBE |
| Receive goods | MIGO (GR + PO) |
| Return to vendor | MIGO (Return + Mat. Doc) |
| Move stock in plant | MIGO (Transfer 311) |
| Raise request | ME51N |
| Approve | ME54N / ME55 · PO: ME29N |
| Create order | ME21N |
| My open orders | ME2N (TM_OPEN_GR) |
| Enter invoice | MIRO |
| Blocked invoices | MRBR (supervisor) |
| Movement history | MB51 |
| Helpdesk | ext. 1200 |
