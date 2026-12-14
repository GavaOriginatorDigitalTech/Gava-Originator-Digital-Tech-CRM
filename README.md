# Gava Originator Digital Tech — Salesforce CRM

A learning and development project documenting the design and configuration of a Salesforce CRM for Gava Originator Digital Tech.

## Project purpose

Build a practical CRM foundation to help Gava manage business enquiries and, as the system develops, customer relationships, service requirements, sales opportunities, quotations, follow-ups and reporting.

This repository records the requirements, configuration decisions, completed work, outstanding checks and visual evidence. It is also intended to demonstrate practical Salesforce Administrator skills.

## Current environment

- **Salesforce edition:** Developer Edition
- **Salesforce org name shown in Setup:** Gava Originator Agency
- **Primary administrator:** One active System Administrator user confirmed during the build
- **Build status:** Lead configuration in progress; this is not a production deployment.

Developer Edition is being used for learning and prototyping. Production suitability, licensing, security, privacy, backups and integrations must be assessed separately before real business use.

## Current progress

The Lead object has been configured with Gava-specific enquiry fields:

- Service Interested In
- Estimated Budget
- Project Requirements
- Preferred Contact Method

A **Gava Service Requirements** section was added to the **Lead (Sales) Layout**. That layout was assigned to the System Administrator profile and checked on a Lead record.

Lead Source was extended with WhatsApp, Social Media and Email Inquiry. Purchased List was deactivated rather than deleted. The standard Lead Status values were reviewed and retained.

See [the development log](documentation/2026-12-14-salesforce-build-log.md) for details and the outstanding work list.

## Repository structure

- `documentation/` — build log, configuration decisions and visual-evidence notes
- `CHANGELOG.md` — dated summary of repository and CRM build changes
- `screenshots/` — reserved for genuine, sanitised Salesforce screenshots when supplied

## Evidence and privacy

Any recreated interface visuals must be labelled **illustrative mockups**, not genuine screenshots or proof of live Salesforce configuration. Genuine screenshots should be reviewed and sanitised before publication.

Do not commit customer personal information, South African ID numbers, private contact details, passwords, access tokens, Salesforce session information, org secrets or confidential business data.

## Planned work

1. Complete the Help Text and field-level security checks for the custom Lead fields.
2. Test Lead creation and enquiry capture using fictional test data.
3. Review the Account, Contact, Opportunity and Quote configuration.
4. Define follow-up activities and a simple sales process.
5. Build useful reports and dashboards.
6. Review access, data protection and production licensing before any live deployment.
7. Consider connecting the Gava website enquiry forms only after the CRM foundation is stable.

## Scope

This repository documents the Gava Originator Digital Tech CRM project. Other client systems and unrelated CRM projects are outside this repository's scope.
