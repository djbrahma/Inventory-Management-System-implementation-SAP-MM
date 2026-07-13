# Procurement Dashboard — Fiori-Style Design (Widget by Widget)

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Deliverable:** WRICEF R-01 — SAPUI5 analytical dashboard on the Fiori Launchpad
**Visual mockup:** [12_Screenshots/Dashboard.svg](../12_Screenshots/Dashboard.svg)
**Users:** CFO, Head of Procurement, plant managers (role-filtered)

---

## 1. Design Principles

- **Answer first, drill second:** every tile states a number and its health; every tile navigates to the underlying SAP report (MB52, ME2N, MRBR…) — no dead-end pretty pictures.
- **Live CDS views, no exports:** data read via OData from CDS views over EKKO/EKPO/EKBE/MATDOC/RBKP — the dashboard can never disagree with the transactions.
- **Role-filtered:** a plant manager sees TM30 by default; CFO sees company-wide.
- **Refresh:** tiles refresh on load + 15-min auto; month widgets close with MMPV.

## 2. Layout (Desktop 12-Column Grid)

```
┌────────────┬────────────┬────────────┬────────────┐
│ KPI 1      │ KPI 2      │ KPI 3      │ KPI 4      │  Row 1 — KPI cards
│ Stock ₹    │ Open POs   │ Blocked    │ PR Cycle   │
│ 8.89 Cr    │ 47 / 9 red │ Inv: 3     │ 1.2 days   │
├────────────┴────────────┼────────────┴────────────┤
│ W5 Monthly Spend Trend  │ W6 Top Vendors + OTIF   │  Row 2 — analytics
│ (12-mo column chart)    │ (bar + rating chips)    │
├─────────────────────────┼─────────────────────────┤
│ W7 Stock by Plant       │ W8 Low-Stock Alerts     │  Row 3 — inventory
│ (stacked bar by group)  │ (threshold table)       │
├─────────────────────────┼─────────────────────────┤
│ W9 Warehouse Utilization│ W10 Recent POs          │  Row 4 — ops
│ (bullet per plant)      │ (live document feed)    │
└─────────────────────────┴─────────────────────────┘
```

---

## 3. Widget Specifications

### W1 — KPI Card: Total Stock Value
- **Value:** ₹8.89 Cr · trend arrow vs. prior month (−0.8%) · sparkline 6 months
- **Health rule:** amber if > budgeted stock ceiling (₹9.5 Cr), red > ₹10 Cr
- **Source:** CDS on MATDOC/MBEW aggregates | **Drill:** MB52 `/TMFIN`

### W2 — KPI Card: Open Purchase Orders
- **Value:** 47 open · sub-badge "9 overdue" in red
- **Health rule:** red badge when overdue > 10% of open
- **Source:** EKPO/EKET open-GR logic (WE101 equivalent) | **Drill:** ME2N variant TM_OPEN_GR

### W3 — KPI Card: Blocked Invoices
- **Value:** 3 blocked · aging chips (1× >5 days)
- **Health rule:** red if any > 5 days
- **Source:** RBKP payment-block R | **Drill:** MRBR

### W4 — KPI Card: PR→PO Cycle Time
- **Value:** 1.2 days (30-day rolling) · target line 1.5
- **Source:** EBAN↔EKKO timestamps | **Drill:** ME5A aging list

### W5 — Monthly Purchase Trend (Column + Line)
- 12-month net spend columns by month; line = PO count; annotation on renegotiation month (Feb-2026)
- **Interaction:** click month → spend-by-group donut for that month
- **Source:** EKKO/EKPO by calendar month

### W6 — Vendor Analytics (Top 8 by Spend)
- Horizontal bars = spend share; right-aligned chips = OTIF % colored by rating band (A green/B amber/C red)
- **Interaction:** click vendor → scorecard page ([Vendor Report](Vendor%20Report.md) data)
- **Source:** EKBE + scorecard composite

### W7 — Inventory by Plant (Stacked Bars)
- One bar per plant TM10–TM50, stacked by material group value; toggle: value/quantity
- **Drill:** MB52 filtered to plant

### W8 — Low-Stock Alerts (Threshold Table)
- Rows where available ≤ ROP: material, plant, available vs. ROP, coverage days, replenishment status (PR/PO/none — "none" rows glow red)
- **Business rule:** a red "none" row is an SLA breach — MRP should have covered it; escalates to MDA data check
- **Drill:** MD04 material/plant

### W9 — Warehouse Utilization (Bullet Bars)
- Per plant: stock value vs. plant ceiling (from capacity plan); >90% amber, >100% red
- Used monthly for STO rebalancing decisions

### W10 — Recent Purchase Orders (Feed)
- Last 15 POs: number, vendor, value, release status icon, GR status
- **Drill:** ME23N document

---

## 4. Mobile Behavior

Cards stack single-column in priority order W3 → W8 → W2 → W1 (exception-first for a phone glance); charts degrade to summary numbers with "view on desktop" hint below 480 px.

## 5. Authorization Matrix

| Role | Default Filter | Hidden Widgets |
|---|---|---|
| CFO / Program sponsor | Company | — |
| Head of Procurement | Company | W9 |
| Plant manager | Own plant | W5 company trend (sees plant trend) |
| Buyer | Own PGr | W1, W9 |

## 6. Interview Questions

1. **How does a Fiori analytical app get MM data technically?** — CDS views (annotated with @Analytics) exposed as OData services, consumed by SAPUI5/smart controls; authority checks via DCL on the CDS view.
2. **Why drill from tiles into standard transactions rather than rebuild lists in UI5?** — Standard reports are already correct, authorized, and maintained; the dashboard adds glanceability, not a parallel truth.
3. **How do you keep a dashboard trusted?** — Same source tables as transactions (no extracts), visible refresh timestamp, and every number clickable to its evidence.
