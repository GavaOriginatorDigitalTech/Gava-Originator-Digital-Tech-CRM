# Salesforce CRM Build — Development Log

**Project:** Gava Originator Digital Tech  
**Build session documented:** 14 December 2026  
**Documentation status:** Written from the Salesforce setup details and confirmations supplied during the build. It is not an independent audit of the live org.

## 1. Objective

Configure Salesforce as a practical enquiry and sales-management CRM for Gava Originator Digital Tech. The initial focus is on capturing potential customers (Leads), understanding which Gava service they need, recording their requirements and identifying how they contacted the business.

The longer-term direction includes Accounts, Contacts, Opportunities, Quotes, follow-up activities, reporting and a possible connection to the Gava website. Those later stages are not represented as completed.

## 2. Environment and boundaries

- Salesforce edition: Developer Edition.
- Org name displayed in Salesforce Setup: **Gava Originator Agency**.
- One active user was confirmed during the setup review: the primary System Administrator.
- Locale and currency context shown during setup: English (South Africa), ZAR, South Africa Standard Time.
- The org is being used for learning and prototyping. It must not be treated as a production-ready deployment merely because configuration changes can be made in it.

This document intentionally excludes real customer contact information and does not use the sample customer record as a Gava customer.

## 3. Lead object — Gava custom fields

Four custom fields were created on the standard Lead object.

### 3.1 Service Interested In

- **Field type:** Picklist
- **API name:** `Service_Interested_In__c`
- **Values:** Web & Applications; CRM Systems; Automation; Creative & Branding; Data & Reporting; Personal Digital Profiles; Other.
- **Restricted picklist:** Enabled.
- **Required:** No.
- **Description:** Identifies the Gava Originator Digital Tech service that a potential customer is interested in. This helps the business understand customer needs and follow up with the right service information.
- **Help Text:** At the time of the field review, Help Text was blank. Suggested text was prepared but was not confirmed as saved: “Select the Gava service the potential customer is interested in. Choose Other if their request does not match the listed services.”

**Reason:** Use a controlled list so enquiries can be categorised consistently and reported on.

### 3.2 Estimated Budget

- **Field type:** Currency (16,2).
- **Description:** The estimated amount the potential customer is willing to spend on Gava's services. Used to help prepare suitable quotations and proposals.
- **Help Text:** Enter the customer's estimated budget in South African Rand (ZAR).

**Reason:** Capture an indicative customer budget without treating it as an agreed price or approved quotation.

### 3.3 Project Requirements

- **Field type:** Long Text Area (32,000 characters).
- **Description:** Records the potential customer's project needs, expectations and requested digital solutions. Helps Gava understand the work required before preparing a quotation.
- **Help Text:** Describe what the customer needs, including any important project details.

**Reason:** Provide space for the enquiry details that do not fit into a picklist or short text field.

### 3.4 Preferred Contact Method

- **Field type:** Picklist.
- **Values:** Phone; Email; WhatsApp.
- **Description:** Records the customer's preferred communication method so Gava can contact them through their preferred channel.
- **Help Text:** Select how the customer prefers to be contacted.

**Reason:** Make the preferred follow-up channel visible to the person handling the enquiry.

## 4. Lead page layout

A section named **Gava Service Requirements** was added to the **Lead (Sales) Layout**.

The section contains the four Gava custom fields:
- Service Interested In
- Estimated Budget
- Preferred Contact Method
- Project Requirements

The fields were arranged in a two-column layout. The Lead (Sales) Layout was then assigned to the **System Administrator** profile. A Lead record was opened afterwards and the four custom fields were visible, providing a basic check that the layout assignment worked.

The layout list showed the Lead (Sales) Layout modified by the administrator on 14 December 2026. This confirms the configuration was saved according to the Salesforce screen information supplied during the session.

Other Lead layouts were not treated as the primary working layout.

## 5. Lead Source configuration

The standard Lead Source picklist was reviewed and updated.

### Active values confirmed after the changes

- Web
- Phone Inquiry
- Partner Referral
- Other
- WhatsApp
- Social Media
- Email Inquiry

### Change made

- Added: WhatsApp
- Added: Social Media
- Added: Email Inquiry
- Deactivated: Purchased List

Purchased List was deactivated, not deleted, to avoid unnecessarily removing a standard picklist value from the configuration history.

The existing Web and Partner Referral labels were retained rather than renamed.

**Lead Source description added:**

> Records how a potential customer discovered or contacted Gava Originator Digital Tech. This information helps track enquiry channels and evaluate which sources generate business opportunities.

**Reason:** Capture the channels through which prospective customers reach Gava and support later source reporting.

## 6. Lead Status review

The standard Lead Status values were reviewed. The four active values were retained:

| Status | Intended use in the Gava enquiry process |
|---|---|
| Open - Not Contacted | New enquiry that has not yet received a response |
| Working - Contacted | Enquiry is being discussed or qualified |
| Closed - Converted | Lead has been converted to the relevant Salesforce records |
| Closed - Not Converted | Enquiry will not proceed |

No Lead Status values were added, deleted or renamed during this review. The standard converted status was retained.

## 7. Standard Lead fields reviewed

The following standard fields were inspected and left unchanged:

- **Company:** Standard Lead company field; retain Salesforce's standard behaviour.
- **Email:** Standard Email field; not made mandatory because an enquiry may use another contact channel.
- **Phone:** Standard Phone field; not made mandatory for the same reason.
- **Name:** Standard Salutation, First Name and Last Name fields were reviewed. No duplicate custom name fields were created.

**Reason:** Prefer standard Salesforce fields where they already meet the business requirement. Avoid duplicate fields and unnecessary changes to standard behaviour.

## 8. Work completed

| Area | Result |
|---|---|
| Org and user review | Developer Edition and one active System Administrator user confirmed |
| Custom Lead fields | Four Gava enquiry fields created |
| Lead page layout | Gava Service Requirements section added to Lead (Sales) Layout |
| Layout assignment | Lead (Sales) Layout assigned to System Administrator |
| Layout verification | Custom fields observed on a Lead record |
| Lead Source | Three values added; Purchased List deactivated; description added |
| Lead Status | Four standard active values reviewed and retained |
| Standard fields | Company, Email, Phone and Name reviewed; no unnecessary changes |

## 9. Outstanding checks and next steps

These are planned or pending, not completed:

1. Decide whether to add the suggested Help Text to Service Interested In and save it.
2. Review field-level security for all four custom fields. Confirm visibility and edit access deliberately; do not assume page layout placement alone controls field access.
3. Test creating and editing Leads using fictional test data.
4. Check whether the fields appear and behave as expected on the relevant Lightning record pages and on mobile if mobile use is in scope.
5. Review the Account and Contact data model.
6. Review Opportunities and the Quotes feature and define how Gava will use them.
7. Configure follow-up activities and a basic enquiry-handling process.
8. Build reports and dashboards after the data fields and process are stable.
9. Review sharing, permissions, privacy, retention and production licensing before real customer data is introduced.
10. Consider website form integration only after the CRM structure and security are ready.

## 10. Design decisions and rationale

- Use standard Salesforce objects and fields where suitable.
- Use a restricted picklist for Service Interested In to support consistent categorisation.
- Keep Estimated Budget separate from an actual quote or agreed price.
- Keep contact fields optional where another channel may be used.
- Preserve standard Lead Status values unless a clear process requirement justifies a change.
- Deactivate rather than delete an unwanted standard Lead Source value.
- Build and verify one primary layout before changing other layouts.
- Do not connect the public website before the CRM structure, access model and data handling are reviewed.

## 11. Evidence notes

The configuration details in this log are based on Salesforce page information and confirmations supplied during the build session.

If recreated Salesforce interface images are added to this repository, they must be captioned **Illustrative mockup — not an actual Salesforce screenshot**. They can help explain the intended configuration, but they do not prove that a particular setting exists in the live org.

Genuine screenshots may be added only after checking that they contain no customer personal information, credentials, session data or other confidential information.
