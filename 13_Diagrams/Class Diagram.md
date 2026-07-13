# Class Diagram — Conceptual Object Model

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Purpose:** object-oriented view of the domain for developers (CDS view design, the dashboard app's model) and for explaining SAP MM to software engineers who think in classes. Table-level detail: [ER Diagram.md](ER%20Diagram.md).

---

## 1. Domain Class Model

```mermaid
classDiagram
    class Material {
        +String materialNumber
        +String description
        +MaterialType type «HAWA|ERSA»
        +MaterialGroup group
        +UnitOfMeasure baseUoM
        +getPlantData(plant) PlantMaterialData
    }
    class PlantMaterialData {
        +Plant plant
        +PurchasingGroup pGroup
        +MRPType mrpType «VB|ND»
        +Decimal reorderPoint
        +Decimal maxStock
        +Decimal safetyStock
        +Valuation valuation
        +checkReorder() Boolean
    }
    class Valuation {
        +ValuationClass valClass «3100|3040»
        +PriceControl priceControl «V»
        +Money movingAvgPrice
        +Decimal totalQty
        +Money totalValue
        +recalcMAP(grQty, grValue)
    }
    class StorageLocationStock {
        +StorageLocation sloc
        +Decimal unrestricted
        +Decimal inQualityInspection
        +Decimal blocked
    }
    class BusinessPartner {
        +String bpNumber
        +String name
        +TaxIds gstin_pan
        +List~BPRole~ roles
        +getPurchasingData(pOrg) SupplierData
    }
    class SupplierData {
        +PurchasingOrg pOrg
        +Currency orderCurrency
        +PaymentTerms terms
        +Boolean grBasedIV
        +Integer leadTimeDays
    }
    class InfoRecord {
        +Material material
        +BusinessPartner vendor
        +PurchasingOrg pOrg
        +Money netPrice
        +DateRange validity
        +Integer plannedDeliveryDays
        +isValid(date) Boolean
    }
    class SourceListEntry {
        +Material material
        +Plant plant
        +BusinessPartner vendor
        +Boolean fixed
        +Boolean blocked
        +MRPRelevance mrpIndicator
    }
    class PurchaseRequisition {
        +String number
        +List~PRItem~ items
        +ReleaseStatus releaseStatus
        +CreationIndicator origin «MRP|manual»
        +release(code)
        +convertToPO() PurchaseOrder
    }
    class PurchaseOrder {
        +String number
        +DocType type «NB|UB»
        +BusinessPartner vendor
        +PurchasingOrg pOrg
        +List~POItem~ items
        +ReleaseStatus releaseStatus
        +release(code)
        +output() PDFDocument
    }
    class POItem {
        +Material material
        +Decimal quantity
        +Money netPrice
        +Plant plant
        +StorageLocation sloc
        +Decimal openGRQty
        +Boolean deliveryCompleted
        +history() List~POHistoryRecord~
    }
    class GoodsMovement {
        +String docNumber
        +MovementType mvtType «101|102|122|201|301|311|351|561»
        +List~MovementLine~ lines
        +post() AccountingDocument
        +cancel() GoodsMovement
    }
    class Invoice {
        +String docNumber
        +String vendorReference
        +Money grossAmount
        +TaxCode taxCode
        +BlockStatus paymentBlock
        +threeWayMatch() MatchResult
        +post() AccountingDocument
    }
    class AccountingDocument {
        +String docNumber
        +List~JournalLine~ lines
        +balanceZero() Boolean
    }
    class ReleaseStrategy {
        +String strategyId «S1|S2|Q1»
        +List~ReleaseCode~ sequence
        +Money threshold
        +determine(docValue) ReleaseStrategy
        +redetermineOnChange()
    }

    Material "1" --> "0..5" PlantMaterialData : extended to
    PlantMaterialData "1" --> "1" Valuation
    PlantMaterialData "1" --> "0..5" StorageLocationStock
    BusinessPartner "1" --> "1..3" SupplierData : per POrg
    InfoRecord "many" --> "1" Material
    InfoRecord "many" --> "1" BusinessPartner
    SourceListEntry "many" --> "1" Material
    SourceListEntry "many" --> "1" BusinessPartner
    PurchaseRequisition "1" --> "1..n" PurchaseOrder : converts to
    PurchaseRequisition --> ReleaseStrategy : governed by
    PurchaseOrder --> ReleaseStrategy : governed by
    PurchaseOrder "1" *-- "1..n" POItem
    POItem --> InfoRecord : priced from
    POItem --> SourceListEntry : sourced via
    GoodsMovement "many" --> "1" POItem : references
    GoodsMovement --> AccountingDocument : creates
    GoodsMovement --> Valuation : updates MAP
    Invoice "many" --> "1" PurchaseOrder : verifies
    Invoice --> AccountingDocument : creates
```

---

## 2. Design Commentary (What This Model Teaches)

| Modeling Choice | SAP Reality It Encodes |
|---|---|
| `Material.getPlantData(plant)` returns optional data | Extension concept: MARC exists only where extended |
| `Valuation` composed inside `PlantMaterialData` | Valuation level = plant (OX14) baked into the object shape |
| `recalcMAP()` on Valuation, called by GoodsMovement | GR is what moves the moving average — not a nightly job |
| `ReleaseStrategy.redetermineOnChange()` | Changeability config: edits re-trigger approval |
| `Invoice.threeWayMatch()` returns a result, block is a state | Variances don't reject the invoice; they post it blocked — a state machine, not a validation error |
| `PurchaseOrder.output()` only after release | Legal-commitment gate in the object contract |
| Composition `PurchaseOrder *-- POItem` | Items cannot exist without their header (EKKO/EKPO) |

---

## 3. Where This Model Is Physically Used

- **Dashboard app (WRICEF R-01):** the UI5 model classes mirror `PurchaseOrder/POItem/Valuation` reading CDS views — this diagram was its design artifact.
- **CDS view design:** associations follow the arrows above (e.g., `I_PurchaseOrderItem` → info record price association).
- **Onboarding engineers:** non-SAP developers grasp MM in one session from this page + the sequence diagrams.

---

## 4. Interview Q&A

**Q: Is SAP MM object-oriented under the hood?** Classically no (procedural ABAP over relational tables), but S/4HANA's CDS/RAP layer exposes exactly this kind of entity model (`I_PurchaseOrder` etc.); the conceptual mapping is faithful.
**Q: Why does GoodsMovement reference POItem rather than PurchaseOrder?** Receipts happen per line (quantities, plants, and delivery-completed flags are item-level) — mirroring EKBE/MATDOC keys.
**Q: Which invariant in this model catches the most real-world bugs?** `AccountingDocument.balanceZero()` — every MIGO/MIRO posting must balance; if a custom enhancement ever breaks it, posting fails. Debits equal credits is the physics of the module.
