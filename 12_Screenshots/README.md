# Screen Mockups — Read Me

This folder contains **simulated SAP screen mockups** for the key transactions of the TechMart implementation. They are hand-built SVG illustrations (they render natively on GitHub), each carrying a visible *"SIMULATED SCREEN MOCKUP"* banner — they are **not** captures of a live SAP system, and every value on them matches the golden-thread scenario and data used consistently across this repository.

| File | Screen Depicted | Shows |
|---|---|---|
| [MM01.svg](MM01.svg) | Create Material (MM01) | Material 100037 Logitech C920: Basic Data view, org levels, key values of all views, success message |
| [BP.svg](BP.svg) | Business Partner (BP) | Vendor 200008 TP-Link, Supplier role FLVN01/TMCP: terms, GR-based IV flag, control data |
| [ME51N.svg](ME51N.svg) | Create Purchase Requisition | PR 0010000458: item grid, valuation, fixed source, release strategy S2 pending |
| [ME21N.svg](ME21N.svg) | Create Purchase Order | PO 4500000123: PR reference, conditions from info record, invoice tab, Q1 release pending, output target |
| [MIGO.svg](MIGO.svg) | Goods Receipt (MIGO 101) | GR for PO 4500000123: item OK, resulting material + accounting documents, MAP effect |
| [MIRO.svg](MIRO.svg) | Invoice Verification (MIRO) | Invoice 5105600234: basic data, zero balance, GR-based proposal, posting simulation, clean 3-way match |
| [Dashboard.svg](Dashboard.svg) | Fiori Procurement Dashboard (WRICEF R-01) | KPI cards, spend trend, vendor OTIF, stock by plant, low-stock alerts — per the [widget spec](../08_Reports/Dashboard%20Mockups.md) |

**Why mockups instead of real screenshots?** This is a portfolio case study: publishing real client-system captures would be a confidentiality breach on a genuine project, and fabricating "real" screenshots would be dishonest. Labeled mockups demonstrate the same knowledge — screen layout, field-level values, document flow, and accounting effects — while staying transparent about what they are.

**Reproducing real screenshots:** if you rebuild the scenario on your own practice system (see [Installation Guide, Part B](../10_Project_Documents/Installation%20Guide.md)), you can replace these SVGs with your own genuine captures — keep the same filenames and the README links in the repository will keep working (update the extension references from `.svg` to `.png` in this README and the root README table).
