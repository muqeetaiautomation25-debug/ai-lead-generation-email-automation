# AI Lead Generation & Automated Email Follow-Up System

An end-to-end n8n automation project that captures business inquiries, uses an AI model to qualify submitted leads, routes each lead into a Hot, Warm, or Cold communication path, sends automated email communication, and maintains lead records in Google Sheets.

> **Evidence and privacy notice:** The supplied screenshots are original working evidence and may display personal email addresses, phone numbers, names, inbox details, or other identifying information. Review and redact every screenshot before publishing this repository publicly. Do not upload credentials, API keys, OAuth tokens, webhook secrets, private workflow URLs, or unredacted customer information.

## Project at a glance

| Area | Implementation evidenced in this project |
|---|---|
| Workflow orchestration | n8n |
| Lead intake | n8n form trigger |
| Data preparation | Edit Fields |
| Initial lead record | Google Sheets — Append Row |
| AI model | Google Gemini 3.1 Flash Lite |
| AI qualification | Structured lead score, temperature, buying intent, reason, and recommended action |
| Output processing | Parse AI Qualification |
| CRM update | Google Sheets — Update Row |
| Lead routing | n8n Switch node |
| Segments | Hot, Warm, and Cold |
| Email delivery | Gmail integration |
| Follow-up orchestration | Branch-specific workflow sequences with wait/check steps visible in the workflow evidence |
| CRM | Google Sheets spreadsheet named **AI Lead Management**, tab **Lead** |

## Business problem

Businesses receive inquiries through forms and other channels, but manually reviewing every inquiry, deciding its priority, replying consistently, remembering follow-ups, and maintaining CRM records can consume time and create inconsistent handling.

This project demonstrates an automated process for turning a submitted inquiry into a qualified, categorized, tracked lead. The AI analyzes the submitted business message and returns qualification information. n8n then stores the result, routes the lead according to its temperature, and starts the corresponding email communication path.

## Solution

1. Capture a prospect's contact and inquiry details through an n8n form.
2. Prepare the submitted fields for downstream processing.
3. Create an initial lead record in Google Sheets.
4. Send the lead information to Google Gemini 3.1 Flash Lite for qualification.
5. Parse the model response into structured fields.
6. Update the lead's CRM record with qualification results.
7. Use a Switch node to route the lead to Hot, Warm, or Cold.
8. Run the matching email communication and follow-up sequence.
9. Maintain lead and follow-up tracking fields in the Google Sheets CRM.

## Workflow architecture

```mermaid
flowchart TD
    A["Lead Capture Form"] --> B["Edit Fields"]
    B --> C["Append Row in Google Sheets"]
    C --> D["Message a Model — Gemini 3.1 Flash Lite"]
    D --> E["Parse AI Qualification"]
    E --> F["Update Row in Google Sheets"]
    F --> G{"Switch: Lead Temperature"}
    G -->|"Hot"| H["Hot Lead Email Sequence"]
    G -->|"Warm"| I["Warm Lead Email Sequence"]
    G -->|"Cold"| J["Cold Lead Email Sequence"]
    H --> K["Email / Wait / Check / CRM tracking"]
    I --> K
    J --> K
```

The branch-level evidence shows separate Hot, Warm, and Cold paths. Each path contains Gmail, Google Sheets, wait, and message-checking steps. Refer to the workflow screenshots for the exact node layout in the tested n8n version.

## AI lead qualification

The AI qualification output evidenced in the screenshots includes:

- `lead_score` — a numerical qualification score.
- `lead_temperature` — Hot, Warm, or Cold.
- `buying_intent` — High, Medium, or Low.
- `reason` — an explanation for the classification.
- `recommended_action` — a suggested next step.

### Demonstrated qualification examples

| Test case | Score | Temperature | Buying intent | Evidence-based interpretation |
|---|---:|---|---|---|
| Hot | 100 | Hot | High | The inquiry described an approved $5,000 budget, an urgent need, immediate implementation readiness, and a request for a discovery call. |
| Warm | 65 | Warm | Medium | The prospect was evaluating providers, had budget under consideration, and described a 2–3 month implementation horizon. |
| Cold | 15 | Cold | Low | The prospect was researching, had no approved budget, and had no specific implementation timeline. |

These are observed test outputs, not universal scoring thresholds. The project documentation does not claim that every score in a particular numerical range must map to a specific temperature unless the actual prompt/configuration explicitly defines that rule.

## Lead routing

The Switch node evaluates the parsed lead temperature and routes the record to one of three named outputs:

| Switch output | Matching value | Purpose |
|---|---|---|
| Hot Lead | `Hot` | Route high-intent inquiries to the Hot communication sequence. |
| Warm Lead | `Warm` | Route prospects who are interested but still evaluating. |
| Cold Lead | `Cold` | Route early-stage or low-intent inquiries to the Cold communication sequence. |

The evidence folder contains execution screenshots for all three branches.

## Email automation and follow-up

Each temperature has its own branch-level email workflow. The supplied workflow screenshots show Gmail send steps, Google Sheets update steps, Wait nodes, and message-checking steps. The evidence set also includes sent and received email screenshots for the test paths.

The intended communication strategy is:

- **Hot:** respond to an urgent, high-intent inquiry and continue the configured follow-up process.
- **Warm:** provide relevant information and continue communication while the prospect evaluates the solution.
- **Cold:** maintain a lighter-touch communication path for a prospect who is researching and not ready to buy.

The exact email copy, wait durations, stop conditions, and reply-handling behavior should be read from the actual n8n node configuration before changing or reproducing the workflow. Screenshots demonstrate tested messages and execution; they do not by themselves establish every possible scheduling or exception rule.

## Google Sheets CRM

The project uses a Google Sheets spreadsheet named **AI Lead Management**, with a **Lead** tab. The supplied CRM screenshots show lead records and qualification fields, including lead ID, contact details, company, service, inquiry message, score, and temperature.

The workflow context also includes tracking fields such as:

- Lead ID
- Lead Score
- Lead Temperature
- Buying Intent
- Status
- Follow Up Count
- First Email Sent
- Last Contacted
- Name
- Phone
- Email
- Company
- Service
- Message
- Replied

Field availability does not automatically mean every field is updated at every stage; verify the relevant node mappings and execution history when deploying the workflow in another account.

## Test evidence

Three distinct test scenarios are documented:

| Test | Submitted scenario | Observed AI result | Routing evidence |
|---|---|---|---|
| Hot | Approved budget, urgent requirement, immediate readiness | 100 / Hot / High | Hot branch execution screenshot |
| Warm | Evaluating providers, budget under consideration, 2–3 month timeline | 65 / Warm / Medium | Warm branch execution screenshot |
| Cold | Research only, no approved budget or defined timeline | 15 / Cold / Low | Cold branch execution screenshot |

The screenshots also include form submissions, AI qualification outputs, sent and received email evidence, workflow execution views, and CRM records.

## Repository Contents

### Documentation

| Document | Description |
|---|---|
| [Project Overview](docs/PROJECT-OVERVIEW.md) | Project purpose, business problem, solution, and key capabilities. |
| [Workflow Architecture](docs/WORKFLOW-ARCHITECTURE.md) | Workflow structure, nodes, routing, and automation flow. |
| [AI Qualification Logic](docs/AI-QUALIFICATION-LOGIC.md) | AI lead scoring, qualification fields, and Hot/Warm/Cold classification. |
| [Email Automation](docs/EMAIL-AUTOMATION.md) | Automated email communication and follow-up process. |
| [CRM Documentation](docs/CRM-DOCUMENTATION.md) | Google Sheets CRM structure and lead tracking fields. |
| [Testing Results](docs/TESTING-RESULTS.md) | Test scenarios and observed Hot, Warm, and Cold lead results. |
| [Setup Guide](docs/SETUP-GUIDE.md) | Project setup and configuration guidance. |
| [Security Policy](SECURITY.md) | Security practices and sensitive information handling. |

### Workflow Evidence

All 35 project screenshots are organized into the following categories:

| Evidence Category | Screenshots |
|---|---|
| [Workflow Architecture](screenshots/workflow/) | Overall n8n workflow structure and automation connections. |
| [AI Qualification](screenshots/ai-qualification/) | AI qualification and structured output evidence. |
| [Forms](screenshots/forms/) | Lead form and submission evidence. |
| [CRM](screenshots/crm/) | Google Sheets CRM and lead records. |
| [Hot Lead](screenshots/hot-lead/) | Hot lead routing and follow-up evidence. |
| [Warm Lead](screenshots/warm-lead/) | Warm lead routing and follow-up evidence. |
| [Cold Lead](screenshots/cold-lead/) | Cold lead routing and follow-up evidence. |
| [Email Evidence](screenshots/email-evidence/) | Automated email communication evidence. |

### Workflow Evidence

All project screenshots are available in the [screenshots](screenshots/) folder.

- AI Qualification screenshots
- Cold Lead workflow screenshots
- CRM screenshots
- Email evidence screenshots
- Form submission screenshots
- Hot Lead workflow screenshots
- Warm Lead workflow screenshots
- Workflow architecture screenshots

## Technology stack

- n8n — workflow automation and orchestration.
- Google Gemini 3.1 Flash Lite — AI lead qualification model evidenced in the screenshots.
- Google Sheets — lead storage and CRM tracking.
- Gmail — outbound email communication and inbox verification.
- n8n Switch, Wait, and other workflow nodes — routing and sequence orchestration.

## Business use cases

This pattern can be adapted for:

- Real estate agencies qualifying property inquiries.
- Digital marketing agencies qualifying service requests.
- IT and software companies qualifying project inquiries.
- AI automation agencies managing chatbot, automation, and lead-generation inquiries.
- Consultants organizing discovery-call requests.

These are potential application areas; the supplied tests demonstrate the workflow using sample business inquiries, not a production deployment for each industry.

## Current scope and limitations

- The demonstrated workflow starts with a submitted form; it is not, by itself, a lead-scraping or prospect-discovery engine.
- AI classification depends on the prompt, model response, and input quality.
- Gmail and Google Sheets require valid account credentials and permissions.
- Follow-up timing and reply/stop behavior depend on the configured nodes and should be reviewed before production use.
- The screenshots document test executions. They do not establish production uptime, deliverability rates, conversion lift, or guaranteed sales results.
- No demonstration video is included in this evidence package.

## Future improvements

Potential next steps include duplicate-lead detection, stronger validation and error handling, reply-aware follow-up suppression, a dedicated CRM integration, sales-team notifications, analytics dashboards, and additional lead intake channels.

## Security

See [SECURITY.md](SECURITY.md) before publishing. Redact personal information from all screenshots and never commit credentials or secret URLs.

## Author

**Abdul Muqeet Khan**  
AI Automation Developer

- Portfolio: https://muqeetaiautomation25-debug.github.io/-abdul-muqeet-portfolio/
- GitHub: https://github.com/muqeetaiautomation25-debug
- LinkedIn: https://www.linkedin.com/in/abdulmuqeetkhan25

