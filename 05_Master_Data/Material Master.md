# Material Master

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transactions:** MM01 (create), MM02 (change), MM03 (display), MM17 (mass change), MM60 (list)
**Machine-readable extract:** [Sample Master Data/materials.csv](Sample%20Master%20Data/materials.csv)

---

## 1. What Is the Material Master?

The material master is the **central repository of every article TechMart buys, stocks, and sells**. Every MM transaction — PR, PO, goods movement, invoice, MRP run, stock report — reads from it. It is organized in **views**, each owned by a business function and stored at a specific organizational level:

| View | Org Level | Key Table | Owner at TechMart |
|---|---|---|---|
| Basic Data 1/2 | Client (global) | `MARA` | Master Data Analyst |
| Purchasing | Plant | `MARC` | Buyer team (via MDA) |
| MRP 1–4 | Plant | `MARC` | Buyer/planner |
| Plant Data / Storage | Plant + SLoc | `MARC`/`MARD` | Warehouse manager |
| Accounting 1 | Valuation area (= plant) | `MBEW` | Finance (via MDA) |

---

## 2. Design Decisions

| Decision | Value | Rationale |
|---|---|---|
| Material types | `HAWA` (trading goods) for all sellable items; `ERSA` (spare parts) for service consumables | TechMart trades — no manufacturing (no ROH/FERT needed) |
| Number range | 100001–199999, **internal** numbering | System-assigned, gap-free-enough, no user-invented codes (the As-Is root cause) |
| Industry sector | `M` Mechanical/Trade | Standard field-selection basis |
| Base unit of measure | `EA` (each) for units; `M` for cable | Simple; cartons handled as order-unit conversion in info records where relevant |
| Valuation class | `3100` for HAWA, `3040` for ERSA | Maps to GL 1310000 (trading stock) / 1340000 (spares) via OBYC BSX |
| Price control | `V` — moving average | Trading business; stock value follows actual purchase cost |
| MRP type | `VB` (manual reorder point) for A/B items; `ND` (no planning) for C items and new SKUs | Reorder automation where consumption history justifies it |
| Lot size | `HB` replenish to maximum stock | Simple min/max policy suits distribution |
| Material groups | 12 groups (below) | Spend analysis + purchasing-group routing |

### Material Groups

| Group | Description | Purchasing Group |
|---|---|---|
| `LAPT` | Laptops | T01 |
| `DESK` | Desktops | T01 |
| `MONI` | Monitors | T01 |
| `STOR` | Storage (SSD/HDD) | T01 |
| `MEMR` | Memory (RAM) | T01 |
| `NETW` | Networking | T02 |
| `WEBC` | Webcams & Conferencing | T02 |
| `PRNT` | Printers | T03 |
| `KEYB` | Keyboards | T03 |
| `MOUS` | Mice | T03 |
| `POWR` | UPS & Power | T03 |
| `ACCS` | Accessories & Spares | T03 |

---

## 3. Complete Material Catalogue (42 Materials)

Stock figures are the reference snapshot of **30-Apr-2026** at the material's primary stocking plant; reorder/max are plant-specific values shown for that plant. All prices are net purchase prices (MAP), INR.

### 3.1 Laptops (LAPT) — Type HAWA, Val. Class 3100, UoM EA

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100001 | Dell Latitude 5440 (i5/16GB/512GB) | 65,000 | TM20/MW01 | 200001 Dell India | 15 | 31 | 27 |
| 100002 | HP ProBook 450 G10 (i5/16GB/512GB) | 58,500 | TM20/MW01 | 200002 HP India | 12 | 28 | 19 |
| 100003 | Lenovo ThinkPad E14 Gen5 (i5/16GB/512GB) | 56,000 | TM10/MW01 | 200003 Lenovo India | 12 | 26 | 21 |
| 100004 | Asus VivoBook 15 (i3/8GB/512GB) | 42,000 | TM30/MW01 | 200009 Asus India | 10 | 24 | 8 |
| 100005 | Dell Inspiron 15 3530 (i5/8GB/512GB) | 48,000 | TM10/MW01 | 200001 Dell India | 14 | 30 | 22 |

### 3.2 Desktops (DESK)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100006 | Dell OptiPlex 3000 MT (i5/8GB/512GB) | 52,000 | TM10/MW01 | 200001 Dell India | 8 | 18 | 12 |
| 100007 | HP Pro Tower 290 G9 (i5/8GB/512GB) | 45,500 | TM20/MW01 | 200002 HP India | 8 | 18 | 14 |
| 100008 | Lenovo ThinkCentre neo 50t (i5/8GB/1TB) | 47,800 | TM50/MW01 | 200003 Lenovo India | 6 | 15 | 9 |

### 3.3 Monitors (MONI)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100009 | Dell P2422H 24" FHD IPS Monitor | 13,500 | TM20/MW01 | 200001 Dell India | 25 | 60 | 44 |
| 100010 | Samsung LF27T350 27" FHD Monitor | 11,800 | TM10/MW01 | 200005 Samsung India | 20 | 50 | 31 |
| 100011 | HP V24i G5 24" FHD Monitor | 9,800 | TM30/MW01 | 200002 HP India | 18 | 45 | 26 |
| 100012 | Samsung 32" Curved LC32R500 Monitor | 21,500 | TM20/MW01 | 200005 Samsung India | 8 | 20 | 11 |

### 3.4 Keyboards (KEYB)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100013 | Logitech K120 Wired Keyboard | 550 | TM10/MW01 | 200004 Logitech India | 150 | 400 | 288 |
| 100014 | Logitech MK270 Wireless Combo | 1,650 | TM10/MW01 | 200004 Logitech India | 80 | 200 | 134 |
| 100015 | Dell KB216 Wired Keyboard | 720 | TM40/MW01 | 200001 Dell India | 60 | 150 | 96 |

### 3.5 Mice (MOUS)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100016 | Logitech B100 Wired Mouse | 350 | TM10/MW01 | 200004 Logitech India | 200 | 500 | 371 |
| 100017 | Logitech M185 Wireless Mouse | 795 | TM20/MW01 | 200004 Logitech India | 120 | 300 | 187 |
| 100018 | HP X200 Wireless Mouse | 649 | TM30/MW01 | 200002 HP India | 80 | 200 | 62 |

### 3.6 Storage — SSD/HDD (STOR)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100019 | Samsung 870 EVO 500GB SATA SSD | 3,800 | TM20/MW01 | 200005 Samsung India | 60 | 150 | 104 |
| 100020 | WD Blue SN580 1TB NVMe SSD | 5,600 | TM20/MW01 | 200011 Western Digital India | 50 | 120 | 73 |
| 100021 | Kingston A400 480GB SATA SSD | 2,650 | TM10/MW01 | 200010 Kingston Technology | 80 | 200 | 141 |
| 100022 | Seagate Barracuda 2TB 7200rpm HDD | 4,900 | TM10/MW01 | 200012 Seagate India | 40 | 100 | 58 |
| 100023 | WD My Passport 1TB Portable HDD | 4,200 | TM50/MW01 | 200011 Western Digital India | 30 | 80 | 47 |

### 3.7 Memory — RAM (MEMR)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100024 | Kingston Fury Beast 8GB DDR4 3200 | 1,850 | TM10/MW01 | 200010 Kingston Technology | 100 | 250 | 163 |
| 100025 | Kingston Fury Beast 16GB DDR4 3200 | 3,500 | TM20/MW01 | 200010 Kingston Technology | 60 | 150 | 92 |
| 100026 | Samsung 8GB DDR4 3200 SODIMM | 1,750 | TM30/MW01 | 200005 Samsung India | 60 | 150 | 88 |

### 3.8 Networking (NETW)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100027 | TP-Link Archer C6 AC1200 Router | 2,650 | TM10/MW01 | 200008 TP-Link India | 50 | 120 | 84 |
| 100028 | Cisco Catalyst 1300 24-Port Switch | 58,000 | TM20/MW01 | 200007 Cisco Systems India | 4 | 10 | 6 |
| 100029 | TP-Link TL-SG108 8-Port Gigabit Switch | 2,150 | TM10/MW01 | 200008 TP-Link India | 40 | 100 | 67 |
| 100030 | D-Link DIR-825 AC1200 Router | 3,200 | TM50/MW01 | 200015 D-Link India | 30 | 75 | 41 |
| 100031 | Cisco CBS110 16-Port Switch | 9,800 | TM30/MW01 | 200007 Cisco Systems India | 6 | 15 | 9 |

### 3.9 Printers (PRNT)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100032 | Canon PIXMA G3010 Ink Tank AIO | 13,900 | TM10/MW01 | 200006 Canon India | 15 | 40 | 24 |
| 100033 | HP LaserJet M141w MFP | 16,500 | TM20/MW01 | 200002 HP India | 12 | 30 | 17 |
| 100034 | Epson EcoTank L3252 AIO | 13,200 | TM30/MW01 | 200014 Epson India | 12 | 30 | 19 |
| 100035 | Canon imageCLASS MF244dw Laser MFP | 24,500 | TM10/MW01 | 200006 Canon India | 6 | 15 | 8 |

### 3.10 Webcams & Conferencing (WEBC)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100036 | Logitech C270 HD Webcam | 1,750 | TM20/MW01 | 200004 Logitech India | 40 | 100 | 63 |
| 100037 | Logitech C920 Pro HD Webcam | 6,200 | TM20/MW01 | 200004 Logitech India | 20 | 50 | 28 |

### 3.11 UPS & Power (POWR)

| Material | Description | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|
| 100038 | APC BX600C-IN 600VA UPS | 2,850 | TM10/MW01 | 200016 Schneider Electric (APC) | 60 | 150 | 97 |
| 100039 | APC BR1000VA Back-UPS Pro | 9,500 | TM20/MW01 | 200016 Schneider Electric (APC) | 15 | 40 | 21 |

### 3.12 Accessories & Spares (ACCS) — incl. ERSA items

| Material | Description | Type | Val. Class | MAP (₹) | Primary Plant/SLoc | Fixed Vendor | Reorder | Max | Current Stock |
|---|---|---|---|---|---|---|---|---|---|
| 100040 | Dell Professional Backpack 15" | HAWA | 3100 | 2,100 | TM10/MW01 | 200001 Dell India | 40 | 100 | 71 |
| 100041 | Universal 65W USB-C Laptop Adapter | **ERSA** | **3040** | 1,450 | TM10/SP01 | 200013 Acer India | 50 | 120 | 66 |
| 100042 | Cat6 UTP Patch Cable 1m | **ERSA** | **3040** | 120 | TM10/SP01 | 200015 D-Link India | 300 | 800 | 512 |

**Catalogue totals:** 42 materials · 40 HAWA + 2 ERSA · total stock value at snapshot ≈ ₹8.9 Cr across all plants.

---

## 4. View-by-View Field Reference (Material 100001 as Specimen)

### Basic Data 1 (client level, MARA)
| Field | Value |
|---|---|
| Material | 100001 |
| Description | Dell Latitude 5440 (i5/16GB/512GB) |
| Base UoM | EA |
| Material Group | LAPT |
| Division | 00 |
| Gross/Net weight | 1.9 kg / 1.6 kg |
| EAN/UPC | 8901234100001 (sample) |

### Purchasing (plant TM20, MARC)
| Field | Value |
|---|---|
| Purchasing group | T01 |
| Order unit | EA (carton conversion in info record: 1 CAR = 5 EA for accessories only) |
| GR processing time | 1 day |
| Post to inspection stock | No |
| Source list requirement | **Yes** (brand-authorization control) |

### MRP 1 (plant TM20)
| Field | Value |
|---|---|
| MRP type | VB (manual reorder point) |
| Reorder point | 15 |
| MRP controller | 001 (plant buyer) |
| Lot size | HB (replenish to max) |
| Maximum stock level | 31 |

### MRP 2 (plant TM20)
| Field | Value |
|---|---|
| Procurement type | F (external) |
| Planned delivery time | 14 days |
| GR processing time | 1 day |
| Safety stock | 5 |

### Accounting 1 (valuation area TM20, MBEW)
| Field | Value |
|---|---|
| Valuation class | 3100 |
| Price control | V |
| Moving average price | 64,822.00 INR |
| Total stock / value | 27 EA / ₹17,50,194 |

---

## 5. Governance Rules

1. **Creation only by the Master Data Analyst** after a validated request form (duplicate check on description + manufacturer part number).
2. **Mandatory fields** enforced by field selection: material group, base UoM, purchasing group, valuation class, price control.
3. **Extension before use:** a material must be extended to a plant (MARC/MBEW) before any document can reference it there — the plant-extension checklist covers MRP data and reorder levels agreed with the local warehouse manager.
4. **Changes are logged** (change documents visible in MM04); price-control or valuation-class changes require Finance approval and stock-zero timing.
5. **Flag for deletion** (MM06) rather than reuse — material numbers are never recycled.

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| Creating duplicates with slightly different descriptions | Split stock/history for one real SKU — the As-Is disease | Duplicate check by manufacturer part number, one gatekeeper role |
| Wrong valuation class | Stock posts to wrong GL; painful reclassification | Valuation class defaulted from material-type account category reference; MDA validates |
| Setting reorder points by gut feel | MRP floods buyers with bad proposals; trust erodes | Initial ROP = (avg daily usage × lead time) + safety stock, reviewed quarterly (formula documented in Inventory Configuration) |
| Leaving MRP type ND on fast movers | No automatic replenishment — silent stock-outs return | Quarterly ABC review promotes stable SKUs to VB |
| Changing base UoM after transactions exist | Practically blocked/very disruptive | Get UoM right at creation; conversions via alternative UoM |

---

## 7. Interview Q&A

**Q: Which views of the material master did you use and at what org levels?**
Basic Data (client), Purchasing + MRP 1/2 (plant), Plant/Storage (plant+SLoc), Accounting 1 (valuation area = plant). No Sales views (SD out of scope Phase 1), no Work Scheduling (no manufacturing).

**Q: Why HAWA and not FERT/ROH?**
HAWA = trading goods procured externally and sold without transformation — exactly a distributor's model. FERT (finished, produced in-house) and ROH (raw material) imply manufacturing.

**Q: What happens technically when you "extend" a material to a new plant?**
New MARC (plant data) and MBEW (valuation) records are created; MARA is untouched. Until then, POs/GRs in that plant fail with "material not maintained".

**Q: Moving average vs. standard price — and why V here?**
V recalculates MAP at every GR/invoice (value tracks actual cost); S keeps a fixed standard with differences posting to PRD. Distributors with volatile buy prices use V; manufacturers costing production use S for finished goods.
