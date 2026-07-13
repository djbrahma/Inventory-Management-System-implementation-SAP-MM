# Source List

**Project:** Inventory Management System using SAP MM
**Client:** TechMart Pvt Ltd
**Transactions:** ME01 (maintain), ME03 (display), ME04 (changes), ME0M (by material), ME06 (analyze), ME05 (generate)
**Machine-readable extract:** [Sample Master Data/source_list.csv](Sample%20Master%20Data/source_list.csv)

---

## 1. What Is a Source List?

The source list defines, per **material + plant + validity period**, which vendors are **allowed, fixed, or blocked** as supply sources. It is the enforcement mechanism for TechMart's brand-authorization policy ("Dell laptops only from the authorized Dell distribution channel") and the key that unlocks touchless PR→PO conversion.

| Aspect | Detail |
|---|---|
| Key | Material + Plant + validity from/to | 
| Table | `EORD` |
| Indicators | **Fixed** (default source), **Blocked** (must not be used), **MRP relevance** (source copied onto MRP-generated PRs) |
| Activation | "Source list required" per material (Purchasing view) — set for all A-class brand items |

---

## 2. TechMart's Sourcing Policy Encoded

| Policy Rule | Source-List Realization |
|---|---|
| OEM items only via the authorized vendor | Single fixed entry per material+plant; "source list required" flag on the material |
| MRP PRs must arrive pre-sourced | MRP indicator `1` on the fixed entry — EBAN carries the vendor, enabling ME59N |
| Grey-market vendor 200013 (Acer) blocked for laptops after quality dispute | Blocked entry 100004+TM30 for 200013, valid 01.04.2026–30.06.2026, pending CAPA review |
| Dual sourcing for storage media (price competition) | 100019–100023: two allowed entries (e.g., WD + distributor), none fixed → buyer chooses at conversion |
| Seasonal regional sourcing for accessories in east | ACCS items at TM50: TMEP-negotiated local vendor allowed alongside central source |

---

## 3. Specimen Entries

### Material 100001 (Dell Latitude 5440) at Plant TM20

| Valid From | Valid To | Vendor | POrg | Fixed | Blocked | MRP |
|---|---|---|---|---|---|---|
| 01.02.2026 | 31.12.2026 | 200001 Dell India | TMCP | **X** | — | 1 |

*Effect:* every PR for 100001 at TM20 is automatically assigned vendor 200001; ME21N refuses any other vendor ("Source not included in list despite source list requirement" — message 06 720).

### Material 100020 (WD Blue SN580 1TB) at Plant TM20 — dual source

| Valid From | Valid To | Vendor | POrg | Fixed | Blocked | MRP |
|---|---|---|---|---|---|---|
| 01.02.2026 | 31.12.2026 | 200011 Western Digital India | TMCP | — | — | 1 |
| 01.02.2026 | 31.12.2026 | 200010 Kingston Technology (distributor line) | TMCP | — | — | — |

*Effect:* both are legitimate; buyer picks per current price/stock; MRP proposes 200011.

### Blocked entry — Material 100004 (Asus VivoBook) at TM30

| Valid From | Valid To | Vendor | Fixed | Blocked |
|---|---|---|---|---|
| 01.04.2026 | 30.06.2026 | 200013 Acer India (alt. distributor) | — | **X** |

*Effect:* PO creation for 200013 fails hard during the dispute window; automatically lapses after 30.06.2026.

---

## 4. Source Determination Sequence (How SAP Picks a Vendor)

```mermaid
flowchart TD
    A["PR needs a source<br/>(manual ME57 or MRP)"] --> B{"Quota arrangement<br/>exists?"}
    B -- "Yes" --> Q["Quota decides split<br/>(not used at TechMart Phase 1)"]
    B -- "No" --> C{"Source list entry<br/>valid for material+plant?"}
    C -- "Fixed entry" --> D["Vendor assigned automatically"]
    C -- "Multiple allowed" --> E["Buyer selects from list"]
    C -- "None, but required flag set" --> F["ERROR: no source —<br/>PR cannot convert until<br/>source list maintained"]
    C -- "None, flag not set" --> G{"Valid info records?"}
    G -- "One" --> D2["Proposed"]
    G -- "Several" --> E2["Buyer selects"]
    G -- "None" --> H["Manual vendor entry on PO"]
    D --> I{"Auto-PO flags on<br/>material + vendor?"}
    I -- "Yes" --> J["ME59N converts PR→PO<br/>touchless"]
    I -- "No" --> K["Buyer converts in ME21N"]
```

---

## 5. Maintenance & Generation

- Manual maintenance: `ME01` by the responsible buyer (auth M_ORDR_EKO), with the MDA reviewing entries monthly (ME04 change docs).
- Mass generation: `ME05` was used once at cutover to generate source lists from all fixed-vendor info records, then curated manually (fixed flags set deliberately, never blanket).
- Validity discipline: entries end 31.12 of each year, forcing an annual sourcing review — a deliberate governance heartbeat.

---

## 6. Common Mistakes & Best Practices

| Mistake | Consequence | Best Practice |
|---|---|---|
| ME05 blanket generation with "fixed" for everything | Dual-source competition accidentally eliminated; prices creep | Generate as *allowed*, fix only per policy |
| "Source list required" without maintaining entries | Purchasing dead-stops with 06 720 errors | Flag and entries created together in the plant-extension checklist |
| Forgetting MRP indicator | MRP PRs arrive unsourced; ME59N silently skips them | Indicator `1` on every fixed MRP-relevant entry; tested in TC-SL-002 |
| Using source list to "hide" a vendor dispute informally | No audit trail | Blocked indicator with validity + reason in change docs — auditable and self-expiring |

---

## 7. Interview Q&A

**Q: Source list vs. quota arrangement?**
Source list = which vendors are permissible (and possibly one fixed). Quota = how demand splits across several valid sources over time (percentages). TechMart: source lists live, quotas deferred — dual-source items are low-volume enough for buyer judgment.

**Q: What does the MRP indicator on a source list entry do?**
Controls whether planning copies the source onto auto-created PRs (and, set to `2`, even schedules delivery via scheduling agreements). Without it, MRP PRs need manual sourcing — killing touchless conversion.

**Q: A buyer gets "Source not included in list despite source list requirement" — walk through your checks.**
ME03 for material+plant: does a valid entry exist for the attempted vendor? Right validity dates? Right POrg? Blocked flag? If policy genuinely allows the vendor, extend the source list (governance-approved), else the error is working as designed.
