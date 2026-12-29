# PrintOps — AI Quotation & Lead Automation

An end-to-end **n8n** automation workflow for 3D printing businesses to automate customer enquiry intake, AI-powered specification extraction, dynamic quotation pricing, CRM logging in Google Sheets, and human-in-the-loop approval via Gmail.

---

## Table of Contents

- [Overview](#overview)
- [Workflow Architecture](#workflow-architecture)
- [Repository Structure](#repository-structure)
- [Pricing Logic](#pricing-logic)
- [Node-by-Node Walkthrough & Screenshots](#node-by-node-walkthrough--screenshots)
- [API Usage (Webhook)](#api-usage-webhook)
- [Setup & Installation](#setup--installation)
- [Google Sheets Schema](#google-sheets-schema)

---

## Overview

**PrintOps** streamlines the 3D printing quotation pipeline from initial customer enquiry to manager approval:

1. **Webhook Intake**: Captures incoming customer enquiries over HTTP `POST`.
2. **Input Validation**: Validates and standardizes customer details, material type, weight, and quantity.
3. **AI Extraction (Google Gemini)**: Calls the Gemini API (`gemini-3.8-flash`) to extract structured print specifications from natural-language text and validates the parsed JSON output.
4. **Pricing Engine**: Computes material cost, finishing cost, setup fee, and total quotation in **INR (`₹`)**.
5. **CRM Logging**: Appends the generated lead and quotation breakdown to **Google Sheets** (`PrintOps CRM` → `Quotations`).
6. **Human-in-the-Loop Approval**: Sends an interactive approval email via **Gmail** (`Send and Wait for Response`) with **Approve Quotation** / **Reject Quotation** actions.

---

## Workflow Architecture

```text
┌─────────────┐    ┌──────────────────────┐    ┌──────────────────────┐    ┌────────────────────────────────┐
│   Webhook   │───▶│  Code in JavaScript  │───▶│     HTTP Request     │───▶│ Gemini — AI extraction &       │
│  (POST)     │    │  (Validate & Clean)  │    │  (Gemini API Call)   │    │ parsing                        │
└─────────────┘    └──────────────────────┘    └──────────────────────┘    └───────────────┬────────────────┘
                                                                                           │
┌──────────────────────────────────────┐    ┌──────────────────────┐    ┌──────────────────▼──────────────┐
│  Send message and wait for response  │◀───│ Append row in sheet  │◀───│     Quotation Pricing Engine      │
│  (Gmail Approval Workflow)           │    │ (Google Sheets CRM)  │    │     (INR Cost Calculation)        │
└──────────────────────────────────────┘    └──────────────────────┘    └─────────────────────────────────┘
```

![Complete n8n Workflow](screenshots/01-complete-workflow.png)

---

## Repository Structure

```text
PrintOps-Automation/
│
├── README.md
├── .gitignore
├── workflow/
│   └── printops-workflow.json
│
└── screenshots/
    ├── 01-complete-workflow.png
    ├── 02-webhook-input.png
    ├── 03-data-processing.png
    ├── 03b-gemini-http-request.png
    ├── 04-ai-extraction.png
    ├── 05-pricing-engine.png
    ├── 06-google-sheets.png
    └── 07-human-approval.png
```

---

## Pricing Logic

The **Quotation Pricing Engine** node calculates costs in **INR (`₹`)** using the following configuration:

| Parameter | Options / Value | Rate |
| :--- | :--- | :--- |
| **Material** | `PLA` | `₹3` / gram |
| | `PETG` | `₹4` / gram |
| | `ABS` | `₹3.5` / gram |
| **Finishing** | `standard` *(default)* | `₹0` |
| | `smooth` | `₹200` |
| | `premium` | `₹350` |
| **Setup Fee** | Fixed per order | `₹150` |

**Formula:**

```text
material_cost  = weight_grams × quantity × material_rate
finishing_cost = finishing_rate
total_amount   = material_cost + finishing_cost + setup_fee
```

**Example (`5` × `100g` `PLA` parts, `standard` finishing):**
- `material_cost` = `100 × 5 × 3` = `₹1,500`
- `finishing_cost` = `₹0`
- `setup_fee` = `₹150`
- **`total_amount` = `₹1,650`**

---

## Node-by-Node Walkthrough & Screenshots

### 1. Webhook Input (`Webhook`)
Listens for `POST` requests on `/printops-enquiry` and receives the customer enquiry JSON payload.

![Webhook Input](screenshots/02-webhook-input.png)

---

### 2. Data Validation & Standardization (`Code in JavaScript`)
Normalizes `customer_name`, `email` (lowercase + regex validation), `requirement`, `material` (`PLA`, `PETG`, `ABS`), `weight_grams` (`> 0`), and `quantity` (positive integer), tagging the item with `validation_status: "VALID"` and `source: "webhook"`.

![Data Processing](screenshots/03-data-processing.png)

---

### 3. Gemini API Request (`HTTP Request`) & AI Extraction (`Gemini — AI extraction and parsing`)
Sends the enquiry text to Google's Gemini endpoint (`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent`) and parses the returned JSON to extract and validate `material`, `weight_grams`, and `quantity`, setting `ai_extraction_status: "SUCCESS"`.

![Gemini HTTP Request](screenshots/03b-gemini-http-request.png)

![AI Extraction and Parsing](screenshots/04-ai-extraction.png)

---

### 4. Quotation Pricing Engine (`Quotation Pricing Engine`)
Combines the validated customer details with the AI-extracted print parameters, generates a unique `lead_id` (`LEAD-<timestamp>`), computes the full cost breakdown in `INR`, and sets `quotation_status: "PENDING_APPROVAL"`.

![Quotation Pricing Engine](screenshots/05-pricing-engine.png)

---

### 5. Google Sheets CRM Logging (`Append row in sheet`)
Appends the quotation and lead details as a new row in the **Quotations** sheet inside the **PrintOps CRM** spreadsheet.

![Google Sheets Logging](screenshots/06-google-sheets.png)

---

### 6. Human-in-the-Loop Approval (`Send message and wait for response`)
Sends a formatted quotation review email via Gmail containing customer details, print specs, and itemized pricing, then pauses workflow execution until the reviewer clicks **Approve Quotation** or **Reject Quotation**.

![Human Approval via Gmail](screenshots/07-human-approval.png)

---

## API Usage (Webhook)

Send a `POST` request to your n8n webhook URL (`/webhook/printops-enquiry` for production or `/webhook-test/printops-enquiry` while testing):

```bash
curl -X POST https://<your-n8n-instance>/webhook/printops-enquiry \
  -H "Content-Type: application/json" \
  -d '{
    "customer_name": "Rahul Sharma",
    "email": "rahul@example.com",
    "requirement": "I need 5 custom PLA 3D printed parts",
    "material": "PLA",
    "weight_grams": 100,
    "quantity": 5
  }'
```

### Expected Pricing Output

```json
{
  "lead_id": "LEAD-1798533251050",
  "customer_name": "Rahul Sharma",
  "email": "rahul@example.com",
  "material": "PLA",
  "weight_grams": 100,
  "quantity": 5,
  "finishing": "standard",
  "material_cost": 1500,
  "finishing_cost": 0,
  "setup_fee": 150,
  "total_amount": 1650,
  "currency": "INR",
  "quotation_status": "PENDING_APPROVAL"
}
```

---

## Setup & Installation

### Prerequisites
- An **n8n** instance (n8n Cloud or self-hosted)
- **Google Gemini API** key
- **Google Sheets** account & spreadsheet
- **Gmail** account with OAuth2 configured in n8n

### Import & Configure

1. **Import the Workflow**:
   - Open your n8n dashboard → **Workflows** → **Import from File**.
   - Select [`workflow/printops-workflow.json`](workflow/printops-workflow.json).

2. **Configure Credentials**:
   - **HTTP Request** node: Set up **HTTP Header Auth** with your Gemini API key (`x-goog-api-key`).
   - **Append row in sheet** node: Connect your **Google Sheets OAuth2** credential and select your CRM spreadsheet and `Quotations` sheet.
   - **Send message and wait for response** node: Connect your **Gmail OAuth2** credential and update the **To** recipient email address.

3. **Activate**:
   - Save and toggle the workflow to **Active** to enable the production webhook URL.

---

## Google Sheets Schema

Create a sheet named `Quotations` with the following column headers:

| Column | Description |
| :--- | :--- |
| `Lead_ID` | Unique lead identifier (`LEAD-<timestamp>`) |
| `Customer_Name` | Validated customer name |
| `Email` | Normalized customer email address |
| `Material` | Print material (`PLA`, `PETG`, or `ABS`) |
| `Weight_Grams` | Weight per unit in grams |
| `Quantity` | Number of units requested |
| `Material_Cost` | Calculated material cost (INR) |
| `Finishing_Cost` | Calculated finishing cost (INR) |
| `Setup_Fee` | Fixed setup fee (INR) |
| `Total_Amount` | Total quotation amount (INR) |
| `Approval_Status` | Current quotation status (`PENDING_APPROVAL`) |
