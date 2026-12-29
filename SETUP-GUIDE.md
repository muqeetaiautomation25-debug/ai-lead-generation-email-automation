# Setup Guide

This is a high-level recreation checklist. Exact node parameters, prompt text, sheet mappings, Gmail queries, and wait durations must be copied from the original n8n workflow configuration; they cannot be reconstructed completely from screenshots alone.

## Prerequisites

- An n8n instance.
- Google Gemini API access for the model used in the workflow.
- Google Sheets access.
- Gmail access and the required n8n credential.
- A Google spreadsheet prepared with the expected Lead tab and column headers.

## Implementation sequence

1. Create an n8n form trigger with fields for name, phone, email, company, service, and inquiry message.
2. Add Edit Fields to map and normalize the form data.
3. Configure Google Sheets Append Row to create the initial lead record.
4. Configure the Gemini model node using the approved credential and model.
5. Use the actual qualification prompt to request structured output fields.
6. Parse the model response with the configured parser.
7. Configure Google Sheets Update Row to update the correct lead record.
8. Configure the Switch node to compare the parsed lead temperature against `Hot`, `Warm`, and `Cold`.
9. Connect the three outputs to their respective email communication paths.
10. Configure Gmail, Wait, message-checking, and Google Sheets update steps according to the original workflow.
11. Test each path using safe test inboxes and synthetic data.
12. Review executions and CRM updates before activating the workflow for real prospects.

## Important configuration checks

- The Switch must receive the intended field from the parsed/updated item.
- The compared strings must match exactly.
- The Update Row operation must target the correct lead row.
- Gmail credentials must have the required permissions.
- Wait and reply-check logic must be tested end to end.
- Prevent duplicate emails on manual re-execution.

## Deployment note

Do not import or deploy a workflow JSON unless its credentials, webhook URLs, IDs, and account-specific references have been reviewed and configured for the destination environment.
