# Workflow Architecture

## High-level flow

```mermaid
flowchart TD
    A["Lead Capture Form"] --> B["Edit Fields"]
    B --> C["Append Row in Sheet"]
    C --> D["Message a Model — Gemini 3.1 Flash Lite"]
    D --> E["Parse AI Qualification"]
    E --> F["Update Row in Sheet"]
    F --> G{"Switch: Lead Temperature"}
    G -->|"Hot"| H["Hot Lead Sequence"]
    G -->|"Warm"| I["Warm Lead Sequence"]
    G -->|"Cold"| J["Cold Lead Sequence"]
```

## Main intake and qualification path

### 1. Lead Capture Form
Collects the prospect's submitted details. The evidence shows fields for name, phone, email, company, requested service, and a free-text inquiry/message.

### 2. Edit Fields
Prepares and maps incoming form values into a consistent structure for the downstream workflow.

### 3. Append Row in Sheet
Creates an initial lead row in the Google Sheets CRM. The AI qualification stage receives the newly captured lead information.

### 4. Message a Model
The screenshots identify the model as **Gemini 3.1 Flash Lite**, accessed through a Google Gemini (PaLM) API credential in n8n. The model analyzes the inquiry and returns a structured textual result.

### 5. Parse AI Qualification
Processes the model response into fields used by the CRM update and routing stages. Observed output keys include `lead_score`, `lead_temperature`, `buying_intent`, `reason`, and `recommended_action`.

### 6. Update Row in Sheet
Updates the lead's CRM record with the AI qualification information. The workflow context includes fields for score, temperature, intent, status, follow-up count, email tracking, and contact information.

### 7. Switch
Routes the item based on its lead temperature:
- `Hot` → Hot Lead output.
- `Warm` → Warm Lead output.
- `Cold` → Cold Lead output.

## Branch-level sequence

The full workflow screenshots show three separate branch rows/paths. The visible node pattern includes Gmail send operations, Google Sheets update operations, Wait nodes, and message retrieval/checking steps, followed by additional conditional routing and email/CRM actions.

The exact node names, number of follow-up cycles, wait durations, message-search filters, and exit conditions should be verified in the live n8n editor before cloning or modifying the workflow. The evidence images are a visual record, not a substitute for the node parameter configuration.

## Data movement

| Stage | Data or result |
|---|---|
| Form | Contact details and inquiry message |
| Edit Fields | Mapped/normalized lead fields |
| Append Row | Initial CRM record |
| Gemini model | Qualification assessment |
| Parse node | Structured qualification values |
| Update Row | Updated CRM lead record |
| Switch | Hot/Warm/Cold route |
| Branch nodes | Email and follow-up processing |
| Google Sheets | Lead and communication tracking |

## Operational dependencies

- n8n instance and workflow activation/configuration.
- Google Gemini API credential and model access.
- Google Sheets account access to the CRM spreadsheet.
- Gmail credential with permission to send and read/check relevant messages.
- Correct column mapping and stable lead identifier.
- Correct Switch comparison values and incoming field names.

## Reliability considerations

Before production deployment:
- Validate required form fields.
- Handle empty or malformed model output.
- Confirm the Switch receives the parsed temperature field.
- Confirm each branch receives exactly the intended lead.
- Avoid duplicate sends on workflow re-execution.
- Review wait durations and follow-up stop conditions.
- Add explicit error handling and execution monitoring.
