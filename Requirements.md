# Requirements

## Functional Requirements

### PO Master Management
- Create, update, and view purchase orders.  
- Link each PO to a Vendor.  

### PO Item Management
- Add multiple items under a PO.  
- Each item linked to a Material.  

### Approval Workflow
- Approve at **Item level** or **Master level**.  
- Once approved → **status locked** (no further changes).  

### Business Rules
- Auto-calculate item total (**Quantity × Price**).  
- Auto-calculate PO total (**Σ Item Totals**).  
- Auto-populate dates, `created_by`, `approved_by` fields.  

### PDF Download
- Generate and download approved POs (Master or Item) as PDF.  
