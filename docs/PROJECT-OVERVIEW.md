# Project Overview

## Project title

**AI Lead Generation & Automated Email Follow-Up System**

## Summary

This project demonstrates an n8n-based lead intake, AI qualification, segmented email communication, and Google Sheets CRM workflow. A prospect submits a form. The workflow prepares the submitted data, creates an initial CRM record, asks Google Gemini 3.1 Flash Lite to assess the inquiry, parses the model output, updates the lead record, and routes the lead to a Hot, Warm, or Cold email path.

## Business problem

Manual lead handling creates operational friction:

- New inquiries may wait for manual review.
- Sales staff must interpret each message and decide its priority.
- Different intent levels may receive the same response process.
- Follow-up activity can be difficult to track consistently.
- CRM records may be incomplete or updated late.

The workflow addresses these operational tasks by connecting form intake, AI-assisted qualification, routing, email steps, and CRM updates.

## Objectives

1. Capture lead contact and service-request information.
2. Convert free-text inquiries into structured qualification data.
3. Categorize leads into Hot, Warm, and Cold groups.
4. Route each lead to a matching communication sequence.
5. Keep lead and follow-up information in a central Google Sheets record.
6. Provide test evidence for the three classification paths.

## Intended users

- Small and medium-sized businesses receiving service inquiries.
- Sales and business-development teams.
- Agencies handling inbound leads.
- Consultants who need a lightweight lead qualification process.

## Use cases

### Real estate
Capture property inquiries, classify buyer intent, and route the inquiry to a suitable follow-up path.

### Digital marketing and creative agencies
Qualify requests for marketing, lead-generation, and campaign services.

### IT and software companies
Organize software project inquiries by urgency and readiness.

### AI automation agencies
Qualify requests for chatbots, workflow automation, lead-generation automation, and related services.

These are adaptation scenarios. They should not be presented as separate deployed integrations unless separately implemented and tested.

## Scope

### Included
- Form-based lead intake.
- Data preparation in n8n.
- Initial Google Sheets record creation.
- AI-assisted qualification using Gemini 3.1 Flash Lite.
- Structured qualification output parsing.
- Google Sheets record update.
- Hot, Warm, and Cold Switch routing.
- Gmail communication paths and follow-up steps.
- CRM tracking fields.
- Evidence screenshots for all three test categories.

### Not claimed
- Automated web scraping or prospect discovery.
- Guaranteed lead generation, conversion, or revenue.
- Production-grade SLA or uptime.
- A live integration with every CRM platform.
- WhatsApp or voice outreach.
- A demonstration video.

## Success evidence

The supplied evidence includes:
- Form submissions for Hot, Warm, and Cold scenarios.
- AI outputs with score, temperature, and buying intent.
- Successful branch execution screenshots.
- Email send and inbox-receipt screenshots.
- Google Sheets CRM screenshots.

## Business value

The design reduces repetitive manual triage and provides a consistent process for organizing and responding to inbound inquiries. Actual time savings, conversion improvement, and revenue impact have not been measured in the supplied evidence.
