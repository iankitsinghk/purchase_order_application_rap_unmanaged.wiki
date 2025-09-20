# Database Tables

## Table 1: ZVENDOR
| Field Name     | Key | Data Type  | Description            |
|----------------|-----|------------|------------------------|
| VENDOR_ID      | PK  | CHAR(10)   | Vendor Identifier      |
| NAME           |     | CHAR(50)   | Vendor Name            |
| ADDRESS        |     | CHAR(100)  | Vendor Address         |
| CITY           |     | CHAR(50)   | City                   |
| COUNTRY        |     | CHAR(3)    | Country Code           |
| CONTACT_PERSON |     | CHAR(50)   | Contact Person Name    |
| PHONE          |     | CHAR(15)   | Phone Number           |
| EMAIL          |     | CHAR(50)   | Email Address          |
| GST_NO         |     | CHAR(15)   | GST Number             |

---

## Table 2: ZMATERIAL
| Field Name     | Key | Data Type   | Description            |
|----------------|-----|-------------|------------------------|
| MATERIAL_CODE  | PK  | CHAR(10)    | Material Identifier    |
| DESCRIPTION    |     | CHAR(50)    | Material Description   |
| BASE_UNIT      |     | CHAR(3)     | Unit of Measure        |
| STANDARD_PRICE |     | CURR(13,2)  | Standard Price         |

---

## Table 3: ZPO_MASTER
| Field Name     | Key | Data Type   | Description               |
|----------------|-----|-------------|---------------------------|
| PO_ID          | PK  | CHAR(10)    | Purchase Order Number     |
| VENDOR_ID      | FK  | CHAR(10)    | Vendor ID                 |
| PO_DATE        |     | DATS        | PO Creation Date          |
| DELIVERY_DATE  |     | DATS        | Delivery Date             |
| CURRENCY       |     | CUKY        | Currency                  |
| TOTAL_AMOUNT   |     | CURR(15,2)  | Total PO Value            |
| STATUS         |     | CHAR(10)    | Status (NEW/APPROVED)     |
| CREATED_BY     |     | CHAR(12)    | User who created the PO   |
| APPROVED_BY    |     | CHAR(12)    | User who approved the PO  |
| APPROVAL_DATE  |     | DATS        | Approval Date             |

---

## Table 4: ZPO_ITEM
| Field Name     | Key | Data Type   | Description               |
|----------------|-----|-------------|---------------------------|
| ITEM_ID        | PK  | NUMC(5)     | Item Number               |
| PO_ID          | FK  | CHAR(10)    | Purchase Order Number     |
| MATERIAL_CODE  | FK  | CHAR(10)    | Material ID               |
| DESCRIPTION    |     | CHAR(50)    | Material Description      |
| QUANTITY       |     | DEC(13,3)   | Ordered Quantity          |
| UNIT           |     | CHAR(3)     | Unit of Measure           |
| PRICE          |     | CURR(15,2)  | Price per Unit            |
| ITEM_TOTAL     |     | CURR(15,2)  | Total Item Amount         |
| ITEM_STATUS    |     | CHAR(10)    | Status (NEW/APPROVED)     |
| DELIVERY_DATE  |     | DATS        | Delivery Date             |

---

## 📸 Service Binding Screenshot

![Schema](https://raw.githubusercontent.com/iAnkitSinghK/fleet-management-system-abap-rap-v1/main/src/assets/service_binding.png)
