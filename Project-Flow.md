# Project Flow – Purchase Order Management App (RAP Unmanaged)

## 1. Database Layer
- Create custom transparent tables:
  - `ZVENDOR` → Vendor master data
  - `ZMATERIAL` → Material master data
  - `ZPO_MASTER` → Purchase Order Header
  - `ZPO_ITEM` → Purchase Order Items
- Establish relationships:
  - Vendor (1:N) → PO Master
  - PO Master (1:N) → PO Items
  - Material (1:N) → PO Items

---

## 2. CDS Layer
- **Interface Views**
  - Define `ZI_PO_MASTER` (root entity) with composition to `ZI_PO_ITEM`.
  - Define `ZI_PO_ITEM`, `ZI_VENDOR`, and `ZI_MATERIAL`.
  - Add associations between entities (Vendor ↔ PO, Material ↔ Item).
- **Projection Views**
  - Expose `ZC_PO_MASTER`, `ZC_PO_ITEM`, `ZC_VENDOR`, `ZC_MATERIAL`.
- **Service Definition & Binding**
  - Define OData V4 service (`Z_PO_SERVICE`) and bind it for UI exposure.

---

## 3. Behavior Layer
- **Behavior Definition**
  - Draft-enabled unmanaged implementation.
  - Actions:
    - `approve` (Master & Item)
    - `downloadForm` (generate PDF using Smart Form/Adobe Form)
  - Validations:
    - Prevent changes after approval
    - Ensure mandatory fields are filled
  - Determinations:
    - Auto-calculate totals
    - Auto-populate created_by, approved_by, and dates
- **Behavior Implementation**
  - Implement approval workflow logic.
  - Lock records after approval.
  - Call Smart Form/Adobe Form function modules for PDF generation.

---

## 4. Business Rules
- **Item Total** = Quantity × Price
- **PO Total** = Sum of all item totals
- **Approval Workflow**
  - Approve at item level → update only that item.
  - Approve at master level → approve all items and header.
- Once approved → **status locked** (read-only).

---

## 5. UI Layer (Fiori Elements App)
- **PO Master List Page**
  - Create and view Purchase Orders
  - Actions: Approve, Download
- **PO Item Object Page**
  - Manage items for each PO
  - Actions: Approve (individual item), Download
- **Read-only behavior** once status = Approved

---

## 6. Output / PDF Generation
- On action **DownloadForm**:
  - RAP action calls backend utility.
  - Smart Form/Adobe Form generates PDF in memory (XSTRING).
  - Media entity returns PDF to UI.
  - User downloads or views PO as PDF.

---

## 7. End-to-End Flow Summary
1. **User creates PO (Draft Mode).**
2. **Adds items** to the PO.
3. **Saves PO** → validations & determinations applied.
4. **Approves** PO (Master or Item level).
5. **Status locked** → no further edits allowed.
6. **Download Form** → generates official PO PDF document.
