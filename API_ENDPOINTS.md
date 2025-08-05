
# Server-Side Processing Endpoints

## Import Processing
**POST** `/process-imports`

Process import items with approval/rejection workflow.

### Request Body:
```json
{
  "securityKey": "your_security_key",
  "taskCd": "import_task_code",
  "action": "approve|reject"
}
```

### Response:
```json
{
  "success": true,
  "results": [
    {
      "itemCd": "ITEM001",
      "status": "success|error",
      "message": "Import approved successfully"
    }
  ],
  "action": "approve"
}
```

### Prerequisites:
- All items must exist in the Items table with `zra_confirmation = 1`
- Import record must exist in ImportsData table with `status = 'pending'`

### Process Flow:
1. Validates all items exist in local database
2. Sends approval/rejection to VSDC imports endpoint
3. Updates local ImportsData status to 'approved'/'rejected'
4. If approved: Updates item stock quantities and sends to stock endpoints

---

## Purchase Processing
**POST** `/process-purchases`

Process purchase invoices with approval/rejection workflow.

### Request Body:
```json
{
  "securityKey": "your_security_key",
  "spplrInvcNo": "invoice_number",
  "action": "approve|reject"
}
```

### Response:
```json
{
  "success": true,
  "message": "Purchase invoice 12345 approved successfully",
  "action": "approve"
}
```

### Prerequisites:
- All items must exist in the Items table with `zra_confirmation = 1`
- Purchase record must exist in PurchasesData table with `status = 'pending'`

### Process Flow:
1. Validates all items exist in local database
2. Sends approval/rejection to VSDC purchase endpoint
3. Updates local PurchasesData status to 'approved'/'rejected'
4. If approved: Updates item stock quantities and sends to stock endpoints

---

## Stock Management Flow

For both imports and purchases, when approved:

1. **Local Stock Update**: Updates `currentStock` in Items table
2. **Stock Items Endpoint**: Sends transaction record to `/stock/saveStockItems`
3. **Stock Master Endpoint**: Sends updated quantities to `/stockMaster/saveStockMaster`

### Error Handling:
- Returns 400 if items don't exist: "Item ITEM001 does not exist. Create the item and submit to ZRA before processing."
- Returns 404 if record not found: "Import/Purchase not found or already processed"
- Returns 500 for database/communication errors

### Security:
- All requests require valid `securityKey` in payload
- Validates against configured security key in application settings
