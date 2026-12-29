# Email Automation

## Overview

After the Switch node classifies a lead, the item enters one of three branch-specific communication paths: Hot, Warm, or Cold. The screenshots show Gmail operations, Google Sheets update steps, Wait nodes, and message retrieval/checking nodes in the branch sequences.

The evidence bundle includes sent-message and received-message screenshots for the tested paths.

## Communication strategy

### Hot path
Designed for an inquiry with urgent need, approved budget, high buying intent, and immediate readiness. The communication should acknowledge the stated requirement and guide the prospect toward the next conversation step.

### Warm path
Designed for a prospect who is interested but still comparing options or considering budget and timing. The communication should provide relevant information and support continued evaluation.

### Cold path
Designed for a prospect who is researching without a current approved budget or defined timeline. The communication should be informational and lower pressure.

## Evidence organization

- `screenshots/hot-lead/` — Hot branch execution and email evidence.
- `screenshots/warm-lead/` — Warm branch execution and email evidence.
- `screenshots/cold-lead/` — Cold branch execution and email evidence.
- `screenshots/email-evidence/` — Additional sent/received email captures.

## Follow-up process

The full workflow screenshots visibly include Wait nodes and message-checking/retrieval steps within the branch paths, alongside Gmail and Google Sheets actions. The supplied evidence also contains first/final follow-up screenshots for Warm and Cold and initial/follow-up screenshots for Hot or shared email evidence.

Before documenting exact timing or automation rules, inspect the live node settings for:
1. Wait duration and time unit.
2. Gmail search/query criteria.
3. Whether the process checks for a reply.
4. What happens when a reply is found.
5. What happens when no reply is found.
6. How follow-up count and last-contact fields are updated.
7. What condition ends the sequence.

Do not assume that a field named `Replied` automatically means reply detection and suppression are fully implemented. Confirm the actual IF/condition path and CRM update mapping.

## Email deliverability

The screenshots demonstrate email messages sent and received in the test inbox. This is evidence of those test deliveries only. It is not a deliverability guarantee for other inboxes or production campaigns.

## Production safeguards

- Use verified, permission-based recipient lists.
- Avoid sending repeated messages after a reply or opt-out.
- Keep follow-up frequency appropriate.
- Test email content and links before enabling a live workflow.
- Monitor Gmail sending limits and authentication.
- Record errors without exposing message contents or personal data in public logs.
