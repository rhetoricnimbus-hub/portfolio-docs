# Davar API Documentation

Davar extracts structured data from physical invoices and documents. Upload an image or PDF and receive clean, structured JSON — no manual data entry required.

---

## Overview

Davar is built for businesses dealing with high volumes of paper documents — invoices, receipts, purchase orders, and more. Instead of manually entering data, integrate Davar into your workflow and let it handle extraction automatically.

The API accepts image files (JPG, PNG) and PDFs, and returns structured JSON containing the key fields found in the document.

---

## Base URL

```
https://davar.p.rapidapi.com
```

> Davar is available via RapidAPI. All requests require a valid RapidAPI key in the request headers.

---

## Authentication

All API requests must include the following headers:

```
X-RapidAPI-Key: YOUR_API_KEY
X-RapidAPI-Host: davar.p.rapidapi.com
```

---

## Endpoints

### POST `/extract`

Upload a document and extract structured data from it. Accepts image files and PDFs.

---

## Request parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | File | Yes | The document to extract data from. Accepted formats: JPG, PNG, PDF. |

---

## Example request

```bash
curl -X POST https://davar.p.rapidapi.com/extract \
  -H "X-RapidAPI-Key: YOUR_API_KEY" \
  -H "X-RapidAPI-Host: davar.p.rapidapi.com" \
  -F "file=@invoice.jpg"
```

---

## Example response

```json
{
  "status": "success",
  "data": {
    "vendor_name": "Acme Supplies Pvt. Ltd.",
    "invoice_number": "INV-2024-00412",
    "date": "2024-11-15",
    "total_amount": "₹14,850.00",
    "line_items": [
      { "description": "Office Chair", "quantity": 3, "unit_price": "₹4,500.00" },
      { "description": "Desk Lamp", "quantity": 3, "unit_price": "₹450.00" }
    ]
  }
}
```

---

## Response fields

| Field | Type | Description |
|-------|------|-------------|
| `status` | String | Returns `success` on a successful extraction. |
| `vendor_name` | String | Name of the vendor or supplier on the document. |
| `invoice_number` | String | Unique invoice or document reference number. |
| `date` | String | Date on the document in YYYY-MM-DD format. |
| `total_amount` | String | Total amount due as shown on the document. |
| `line_items` | Array | Individual line items, each with description, quantity, and unit price. |

---

## Error handling

| Code | Message | Description |
|------|---------|-------------|
| 400 | Bad Request | The file format is unsupported or the request is malformed. |
| 401 | Unauthorized | Invalid or missing API key. |
| 500 | Server Error | An unexpected error occurred during extraction. |
