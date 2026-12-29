# Testing Results

## Test summary

The evidence package contains separate form, AI qualification, branch execution, email, and CRM screenshots for Hot, Warm, and Cold scenarios.

## Test 1 — Hot lead

### Input scenario
A prospect requested an AI lead-generation automation solution, described an urgent business requirement, an approved $5,000 budget, immediate implementation readiness, and asked to arrange a discovery call.

### Observed AI result
- Score: 100
- Temperature: Hot
- Buying intent: High

### Evidence
- Form submission: `screenshots/forms/`
- AI output: `screenshots/ai-qualification/`
- Branch execution: `screenshots/hot-lead/`
- Email evidence: `screenshots/hot-lead/` and `screenshots/email-evidence/`

## Test 2 — Warm lead

### Input scenario
A prospect was evaluating AI chatbot providers, had budget under consideration, wanted to discuss requirements internally, and expected a possible implementation within 2–3 months.

### Observed AI result
- Score: 65
- Temperature: Warm
- Buying intent: Medium

### Evidence
- Form submission: `screenshots/forms/`
- AI output: `screenshots/ai-qualification/`
- Branch execution: `screenshots/warm-lead/`
- Email evidence: `screenshots/warm-lead/`

## Test 3 — Cold lead

### Input scenario
A prospect was researching AI automation services without an approved budget or a specific implementation timeline.

### Observed AI result
- Score: 15
- Temperature: Cold
- Buying intent: Low

### Evidence
- Form submission: `screenshots/forms/`
- AI output: `screenshots/ai-qualification/`
- Branch execution: `screenshots/cold-lead/`
- Email evidence: `screenshots/cold-lead/`

## What the evidence demonstrates

- The form accepted the three test scenarios.
- The AI model returned distinct qualification results.
- The three temperature categories were represented in the test evidence.
- The branch workflows were executed.
- The evidence set includes email send/receipt captures.
- Google Sheets contains corresponding lead records.

## What was not measured

The screenshots do not establish:
- Lead-to-customer conversion rate.
- Revenue generated.
- Time saved compared with a manual process.
- Production uptime or reliability over time.
- Inbox placement across different email providers.
- Performance at high volume.

## Retesting checklist

- Submit one new test lead for each temperature.
- Confirm the AI output and parsed fields.
- Confirm the Switch routes exactly one item to the expected output.
- Confirm the matching branch starts.
- Confirm the initial email is sent.
- Confirm follow-up behavior matches the live node configuration.
- Confirm CRM fields update correctly.
- Check for duplicate sends after retries.
