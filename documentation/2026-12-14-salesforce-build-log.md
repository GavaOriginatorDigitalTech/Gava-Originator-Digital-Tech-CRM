# My Salesforce Build Notes

**Project:** Gava Originator Digital Tech  
**Date:** 14 December 2026

## Why I started this

I am learning Salesforce Administration and wanted to practise by building a CRM for Gava Originator Digital Tech.

My goal is to learn how to capture enquiries and keep customer information organised. I am a beginner, so I am building the system one step at a time.

## My Salesforce environment

- I am using Salesforce Developer Edition.
- The org name shown in Setup is **Gava Originator Agency**.
- One active System Administrator user was confirmed during my setup review.
- The language and region settings shown were English (South Africa), South African Rand (ZAR) and South Africa Standard Time.

This is a practice project. I have not made it ready for real business use.

## What I worked on

### 1. I added four fields to Leads

A Lead is a person or business that may be interested in Gava's services.

I added these fields:

| Field | What I use it for |
|---|---|
| Service Interested In | Shows which Gava service the person wants |
| Estimated Budget | Records the budget the person expects to spend |
| Project Requirements | Gives space to explain what the person needs |
| Preferred Contact Method | Records whether they prefer Phone, Email or WhatsApp |

For **Service Interested In**, I added these choices:
- Web & Applications
- CRM Systems
- Automation
- Creative & Branding
- Data & Reporting
- Personal Digital Profiles
- Other

I made this a restricted picklist so users choose from the options instead of entering different versions of the same service.

### 2. I changed the Lead page layout

I added a section called **Gava Service Requirements** to the **Lead (Sales) Layout**.

I placed my four new fields in that section. I assigned the layout to the System Administrator profile and opened a Lead record to check that the fields were showing.

This was a useful first check. I still need to test the fields properly.

### 3. I updated Lead Source

Lead Source helps me record how someone heard about or contacted Gava.

I added:
- WhatsApp
- Social Media
- Email Inquiry

I also deactivated **Purchased List** because it is not a source I plan to use.

The active choices I confirmed were:
- Web
- Phone Inquiry
- Partner Referral
- Other
- WhatsApp
- Social Media
- Email Inquiry

I added a description to explain what the field is for.

### 4. I reviewed Lead Status

I checked the standard Lead Status choices and kept them as they were:
- Open - Not Contacted
- Working - Contacted
- Closed - Converted
- Closed - Not Converted

I did not change these options.

### 5. I checked some standard Lead fields

I reviewed Company, Email, Phone and Name. I kept the standard Salesforce fields instead of creating extra fields that do the same job.

## What I have completed

- [x] Created four Gava fields on Lead.
- [x] Added the fields to the Lead (Sales) Layout.
- [x] Assigned the layout to the System Administrator profile.
- [x] Checked that the fields appeared on a Lead record.
- [x] Added three Lead Source choices.
- [x] Deactivated Purchased List.
- [x] Reviewed the standard Lead Status choices.
- [x] Reviewed some standard Lead fields.

## What I still need to do

- [ ] Decide whether to add the suggested Help Text to Service Interested In. I have not confirmed that it was saved.
- [ ] Check who can see and edit the four new fields.
- [ ] Practise creating and editing Leads with fictional test information.
- [ ] Learn how Accounts and Contacts should be used.
- [ ] Learn how Opportunities and Quotes work.
- [ ] Set up follow-up tasks.
- [ ] Learn to create reports and dashboards.
- [ ] Review security and privacy before using real customer information.
- [ ] Consider connecting the Gava website later.

## What I learned

This session helped me practise adding fields, choosing field types, changing a page layout and updating picklist options.

I am still learning where Salesforce settings are and how the different parts work together. I will keep testing each change instead of assuming it works.

## Evidence note

The notes above are based on the Salesforce screens and details I shared during the build. Any recreated images are examples only. They are not actual screenshots from my Salesforce account and should not be used as proof of live settings.
