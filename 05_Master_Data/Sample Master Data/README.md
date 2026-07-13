# Sample Master Data — CSV Extracts

This folder holds the machine-readable master data of the TechMart implementation, published as **CSV** (instead of a binary `.xlsx`) so that it diffs, renders, and reviews cleanly on GitHub. Opening any file in Excel/LibreOffice reproduces the workbook experience.

| File | Content | Rows | Corresponds To |
|---|---|---|---|
| [materials.csv](materials.csv) | Full material catalogue with MRP & valuation data | 42 | LTMC "Product" load template / [Material Master.md](../Material%20Master.md) |
| [vendors.csv](vendors.csv) | Vendor register with FI + purchasing data | 16 | LTMC "Supplier" load template / [Vendor Master.md](../Vendor%20Master.md) |
| [purchasing_info_records.csv](purchasing_info_records.csv) | Vendor–material prices & conditions | 45 | LTMC "Purchasing info record" / [Purchasing Info Record.md](../Purchasing%20Info%20Record.md) |
| [source_list.csv](source_list.csv) | Allowed/fixed/blocked sources per material+plant | 20 | ME01 entries / [Source List.md](../Source%20List.md) |

**Data notes**

- Stock quantities are the 30-Apr-2026 snapshot used consistently across the repository's reports and examples.
- GSTIN/PAN/phone/email values are format-valid **sample data** created for this case study; vendor email domains use `-example.com` to make this unambiguous.
- Prices are net INR, excluding GST (tax code J5 = 18% input GST applies at PO/invoice).
- The dual-source rows for material 100020 and the blocked row for 100004+200013 are intentional — they demonstrate the sourcing policies described in [Source List.md](../Source%20List.md).
