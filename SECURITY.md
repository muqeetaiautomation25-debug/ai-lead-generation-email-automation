# Security and Safe Publishing

## Important: review the evidence before making this repository public

The original screenshots supplied for this project may show personal email addresses, phone numbers, names, inbox content, Google account details, spreadsheet records, or other identifying information.

Before publishing:
- Replace personal names and contact details with synthetic examples or blur them.
- Hide email addresses in Gmail headers, message recipients, and inbox sidebars.
- Hide phone numbers and email addresses in Google Sheets.
- Remove private customer message content where it identifies a person or organization.
- Hide Google account avatars and account identifiers if they identify a private account.
- Check every image at full resolution, not only the thumbnail.
- Do not publish a screenshot if you are unsure whether it contains private information.

## Never commit

- API keys or access tokens.
- OAuth client secrets or refresh tokens.
- Passwords.
- n8n credential exports.
- Webhook secrets or private production webhook URLs.
- Private customer databases or unredacted CRM exports.
- Session cookies or browser profile data.

## Workflow export

If adding an n8n JSON export:
1. Remove credential values and sensitive IDs.
2. Replace private webhook URLs with placeholders.
3. Review every node parameter for secrets or personal data.
4. Test that the sanitized export does not contain live credentials.
5. Document that users must configure their own credentials.

## Public repository recommendation

Only commit screenshots after they have been reviewed and redacted. Keep original evidence in private local storage. Public evidence should use synthetic sample data wherever possible.
