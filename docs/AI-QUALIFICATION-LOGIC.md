# AI Qualification Logic

## Model

The supplied n8n screenshots show **Google Gemini 3.1 Flash Lite** in the Message a Model node.

## Purpose

The model reviews the prospect's company/service context and free-text inquiry, then returns a lead assessment for downstream routing.

## Observed structured output

The AI output screenshots show these fields:

| Field | Meaning |
|---|---|
| `lead_score` | Numeric assessment of the lead |
| `lead_temperature` | Hot, Warm, or Cold category |
| `buying_intent` | High, Medium, or Low intent |
| `reason` | Explanation supporting the classification |
| `recommended_action` | Suggested next action for handling the lead |

The Parse AI Qualification stage makes the output available as structured fields for the CRM and Switch node.

## Observed test cases

### Hot
- Score: 100
- Temperature: Hot
- Buying intent: High
- Input described an urgent lead-generation requirement, an approved $5,000 budget, immediate implementation readiness, and a request for a discovery call.

### Warm
- Score: 65
- Temperature: Warm
- Buying intent: Medium
- Input described evaluation of providers, budget under consideration, and an expected 2–3 month implementation window.

### Cold
- Score: 15
- Temperature: Cold
- Buying intent: Low
- Input described general research, no approved budget, and no defined implementation timeline.

## Important scoring note

These are three observed model outputs. They do not establish universal score cutoffs. Do not infer a fixed scoring formula or thresholds from only these examples. To document exact scoring rules, inspect and include the complete prompt and any parser schema from the live workflow.

## Routing dependency

The Switch stage depends on the parsed lead-temperature value. The comparison values are exact strings:
- `Hot`
- `Warm`
- `Cold`

The routing expression must reference the field that is actually present in the Switch node's incoming item. Verify the field name and evaluated expression preview during setup.

## AI limitations

- Classification quality depends on the quality and completeness of the form submission.
- Model responses can vary.
- A model-generated score is an assessment, not a verified probability of conversion.
- High-priority leads should remain reviewable by a human sales owner.
