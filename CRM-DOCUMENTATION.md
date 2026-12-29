# Google Sheets CRM Documentation

## Spreadsheet

The supplied screenshots show a Google Sheets spreadsheet named **AI Lead Management** with a worksheet/tab named **Lead**.

## Purpose

The CRM acts as a central record for incoming inquiries and their AI qualification/communication status.

## Fields in workflow context

| Field | Purpose |
|---|---|
| Lead ID | Identifier used to associate a lead record |
| Lead Score | AI-generated numerical qualification score |
| Lead Temperature | Hot, Warm, or Cold classification |
| Buying Intent | High, Medium, or Low assessment |
| Status | Lead lifecycle/status field |
| Follow Up Count | Follow-up tracking field |
| First Email Sent | Initial email tracking field |
| Last Contacted | Most recent contact tracking field |
| Name | Prospect name |
| Phone | Prospect phone number |
| Email | Prospect email address |
| Company | Prospect company |
| Service | Requested service |
| Message | Original inquiry text |
| Replied | Reply tracking field |

The CRM screenshots visibly show lead rows and qualification values, including the Hot, Warm, and Cold test examples. The field list above reflects the workflow context; inspect the live sheet headers and node mappings before treating it as a definitive schema.

## Record lifecycle

1. A form submission is mapped into the workflow.
2. An initial row is appended to the Lead sheet.
3. AI qualification is generated and parsed.
4. The corresponding row is updated with qualification details.
5. Branch email steps can update communication tracking fields, depending on their configured mappings.

## Data quality recommendations

- Use a stable unique Lead ID.
- Keep email and phone fields consistently formatted.
- Validate required fields before appending a row.
- Avoid creating duplicate rows on workflow retries.
- Ensure Update Row uses the correct row identifier/lookup key.
- Keep column headers stable because n8n mappings may depend on them.
- Restrict spreadsheet sharing to authorized users.

## Privacy

Do not publish live customer data or unrestricted CRM screenshots. Use synthetic sample records or redact personal information before adding images to a public repository.
