---
title: "Support — Incoming Invoice AI"
permalink: /en/support/
---

# Support — Incoming Invoice AI

[Deutsche Fassung]({{ site.baseurl }}/support/)

**Publisher:** fx-its (Marco Frerix)  
**Support email:** support@fx-its.de  
**Support portal:** https://fx-its.atlassian.net/servicedesk/customer/portal/1  
**Documentation:** https://mfr-fx.github.io/FXN_IncomingInvoice-docs/en/help/  
**Last updated:** 2026-12-30

---

## How to Get Support

### Step 1 — Check the documentation

Before contacting support:

- Read the [Setup and User Guide]({{ site.baseurl }}/en/help/setup-guide/), including its [troubleshooting section]({{ site.baseurl }}/en/help/setup-guide/#fehlerbehebung).

### Step 2 — Email support

Send an email to **support@fx-its.de** with the subject line `[Incoming Invoice AI] <brief description>` and include:

- Incoming Invoice AI version (visible in the Extension Management page in Business Central)
- Business Central version (Help → About)
- Environment type (production or sandbox)
- Which area is affected (setup, sending, fetching, extraction, purchase invoice)
- Steps to reproduce the issue
- What you expected to happen
- What actually happened
- AI Status of the document, AI Error Message and time

Do **not** send invoices or invoice contents by e-mail.

Incomplete reports will be asked to provide the missing information before investigation begins.

Every email to this address is logged as a request in our ticket system (Jira Service Management).

### Step 3 — Ticket portal

As an alternative to email, open a request in the ticket portal: https://fx-its.atlassian.net/servicedesk/customer/portal/1

On your first request you create an account with your email address; afterwards you can follow all your requests there. Requests from the portal and from email (Step 2) are handled the same way.

---

## Response Times

| Issue type | Target first response |
|------------|----------------------|
| Support / configuration question | 5 business days |
| Feature request | Reviewed, no guaranteed timeline |

These response times are targets for support requests. Defects in Incoming Invoice AI (extension not loading, documented feature broken, data loss risk) are handled under [Warranty]({{ site.baseurl }}/en/warranty/). For customers with active support agreements, different SLAs apply.

## Included Support and Services

Each license includes **2 hours of support per contract year** through the portal or by email: configuration questions, analysis of errors and help with the documented features. Bug fixes in Incoming Invoice AI itself never count against these hours.

Beyond the included hours, support is billed at **120 EUR per hour**, either per request after your confirmation or as a prepaid hour contingent. Setting up the Azure resource and the app for you is a separate service, offered on request and billed by effort at the same rate. Unused included hours do not carry over to the next contract year. All prices are net prices plus statutory VAT (19 % for customers in Germany); business customers in other EU member states with a VAT ID: reverse charge; outside the EU: no German VAT.

---

## Defects

Defects in Incoming Invoice AI are remedied for the entire term of your license, not only for a limited period, and never count against your support hours — see [Warranty]({{ site.baseurl }}/en/warranty/). The response times above apply to support requests; for defects, the target times on the Warranty page apply.

---

## Security Vulnerabilities

Report security vulnerabilities like any other request — by email to **support@fx-its.de** (Step 2) or in the [ticket portal](https://fx-its.atlassian.net/servicedesk/customer/portal/1) (Step 3). Keep the report confidential: do not copy anyone else on the email, keep the portal request private (do not share it with your organization or add participants), and do not disclose details publicly until a fix is available or we have agreed on a disclosure date. A request handled this way is visible only to you and to us.

**Subject line (email) / Summary (portal):** `[Incoming Invoice AI] Security: <brief description>`

---

## Out of Scope

The following are outside the support scope:

- Custom AL code written by the customer or third parties
- Issues caused by third-party extensions conflicting with Incoming Invoice AI
- Business Central platform and Azure service bugs (report these to Microsoft)
- Azure costs, quotas and your Azure subscription
- Consulting, implementation, or project services (contact support@fx-its.de for a separate engagement)
