# User Guide — Print Version (Quick Edition)

**Inventory Management System using SAP MM · TechMart Pvt Ltd**
Condensed, print-friendly edition of the full [User Manual](../10_Project_Documents/User%20Manual.md) — the desk copy. Task chapters below reference the full manual for screenshots and edge cases.

---

## Getting In
Fiori: `https://fiori.techmart.example`, Windows sign-on. GUI (power users): SAP Logon → S4P, client 300. Never share credentials. Helpdesk: ext. 1200.

## Daily Tasks by Role

### Storekeeper
- **Receive goods:** MIGO → Goods Receipt + Purchase Order → verify counted qty → SLoc MW01 → Post; slip prints, staple to delivery note. Over-delivery beyond +5% is refused at the dock.
- **Return to vendor:** MIGO → Return Delivery + Material Document → qty + honest reason code → Post.
- **Move stock:** MIGO Transfer 311 (MW01 → FG01/DS01).
- **Count stock:** count sheet from supervisor → MI04 entry; differences post via supervisor (MI07).
- **Golden rules:** post at the moment goods move; never post before arrival; wrong entry → same-day cancellation (102) via your key user.

### Buyer
- **Morning:** MD04/MD06 exceptions + 07:30 auto-PO log.
- **Manual PR:** ME51N (material, qty, realistic date, plant) → source assigns automatically → save; ≥ ₹1L waits for approval.
- **Manual PO:** ME21N → adopt released PR → verify price (from info record — never overtype without a quotation) → save; ≥ ₹5L needs Head-of-Procurement release.
- **Track:** ME2N variant TM_OPEN_GR for undelivered lines; chase overdue.
- **Price changes:** only via ME12 (info record) with signed quotation.

### Approver
- Email link or ME54N/ME55 (PRs), ME29N (POs). Read the justification, release or reject with a note — pending > 24 h reminds, > 48 h escalates.

### AP Clerk / Supervisor
- **Enter invoice:** MIRO → dates, vendor's reference exactly, gross amount, tax J5, PO number → balance must be green 0.00 → simulate → post.
- **Blocked invoice?** Normal — it goes to MRBR; supervisor + buyer resolve (credit note / PO fix / documented release). Never force a match.

### Master Data Analyst
- **New material:** MM01 after duplicate check (description + MPN) — pattern `Brand Model KeySpec`; then info record/source list with the buyer.
- **New vendor:** BP with three roles; bank details under 4-eyes; GR-based IV stays on.

## Reports Cheat Sheet

| Question | Transaction |
|---|---|
| Stock now (list/value) | MB52 |
| One material everywhere | MMBE |
| What moved | MB51 |
| Undelivered POs | ME2N (TM_OPEN_GR) |
| My PR's status | ME53N |
| Stock on a past date | MB5B |

## Ten Most Common Messages

| Message | Meaning → Action |
|---|---|
| Material not maintained in plant | Not extended → Master Data ticket |
| POrg not responsible for plant | Wrong POrg → use your team's default |
| Vendor not created for POrg | Extension needed → Master Data |
| Source not included in list | Brand-restricted → use the fixed vendor |
| Document has not been released | Approval pending → check release tab |
| Posting only possible in periods… | Closed month → use today's date |
| Deficit of PU GR quantity | Over-return attempt → pick right document |
| MIRO balance not zero | Amount/tax mismatch → recheck gross & tax code |
| Invoice already entered | Duplicate → verify before proceeding |
| PO contains no items (MIGO) | Already fully received → possible duplicate delivery |

## Support Path
1) This guide / full manual chapter → 2) plant key user → 3) helpdesk ext. 1200 (quote transaction, message, document numbers). Business stopped = phone, single stuck document = ticket.

---

*Full manual with step-by-step detail, FAQs and troubleshooting: [10_Project_Documents/User Manual.md](../10_Project_Documents/User%20Manual.md).*
