---
title: "Privacy Statement — Incoming Invoice AI"
permalink: /en/legal/privacy-statement/
---

# Privacy Statement — Incoming Invoice AI

[Deutsche Fassung]({{ site.baseurl }}/legal/privacy-statement/)

**Publisher:** fx-its (Marco Frerix)  
**Contact:** support@fx-its.de  
**Last updated:** 2026-12-30

---

## 1. Overview

FXI Incoming Invoice AI is a Microsoft Dynamics 365 Business Central extension that extracts incoming invoices with Azure AI Document Intelligence and proposes unposted purchase invoices from them. The customer operates the Azure resource itself. This statement also covers FXI Core, the library extension installed with it as a dependency. It explains which data are processed, where they go and which rights data subjects have under the GDPR.

## 2. Controller and Processor

Two roles have to be told apart.

**Customer data.** For personal data processed with the app, the controller is the organization that installs and operates the extension in its Business Central environment. fx-its does not access data in that environment. Should fx-its access it in the course of support, this happens only as a processor under a data processing agreement in accordance with Article 28 GDPR, to be concluded before access.

**Diagnostics telemetry, support, sales contacts and documentation website.** For the telemetry described in Section 5 and for the personal data described in Section 6 (support requests, enquiries through AppSource "Contact me", offers and contracts, visits to this documentation website), the controller is:

fx-its — Marco Frerix  
Arlberger Straße 32, 47249 Duisburg, Germany  
E-mail: support@fx-its.de

## 3. Data Processed by the Extension

- **Incoming documents:** the attachments (invoice files) and fields of the app such as AI status, request ID, timestamps and error message.
- **Extraction result:** vendor name, VAT registration number and IBAN, invoice and order number, dates, currency, amounts, invoice lines, confidence values and the assignment to vendor, G/L account and purchase invoice.
- **Record of approved deviations:** user, time, deviation and amounts.
- **Purchase invoices:** unposted standard documents of Business Central.
- **Setup and credentials:** endpoint address and client ID; the client secret is kept in Business Central's protected storage (Isolated Storage).
- **Activity log (FXI Core):** time, user, method, HTTP status, duration, error text and reference per call. Request and response contents are stored only if the customer switches on **Store Payloads** (off by default).

These data stay in the customer's Business Central environment, except for the transfer described in Section 5, including the technical telemetry. The app posts nothing; the extracted values are suggestions that a user checks.

## 4. Data Retention

All stored data are in the customer's Business Central environment. The stored result remains until the incoming document is deleted or reset by an administrator. Incoming documents, attachments and purchase invoices follow the customer's own policies; the app sets no deletion periods for them. Activity log entries remain until a user runs **Purge**, which deletes entries older than the configured retention period (default 30 days). For storage at the Azure service see Section 5, for telemetry Section 5, for data from support and sales Section 6.

## 5. Data Sharing, Third-Party Transfers and Telemetry

**To your own Azure resource.** The app's main transfer goes to the Azure AI Document Intelligence resource that you operate in your own Azure subscription and enter as the endpoint:

- **Sent** are the file of the main attachment of the released incoming document, in full and therefore with everything on it (for example names, addresses, contact persons, tax numbers and bank details), plus the model ID and API version. The app sends no master data.
- **Sign-in:** beforehand, FXI Core obtains an access token from Microsoft Entra ID with your app registration.
- **Returned** is the analysis result, which the app stores in your environment.
- **When:** only for documents a user has released for AI. Recognized structured e-invoices are not sent; recognition is not guaranteed. **Test Connection** sends no invoice.

According to Microsoft, the invoice is processed in the region of your resource; input data and result are stored there temporarily and encrypted, deleted automatically 24 hours after the analysis completes and not used for any other purpose ([Microsoft documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/document-intelligence/data-privacy-security), as of 2026-12-30). The app does not request earlier deletion. Your agreements with Microsoft, including data processing terms, govern this service; fx-its is not involved. You choose the region and thereby any third-country relation.

**To fx-its** the app sends neither invoice files nor extracted data.

**Telemetry.** The Business Central platform sends technical telemetry about this extension (errors, installation and upgrade events and technical execution data including tenant and environment identifiers) to an fx-its Application Insights resource in the Azure region Germany West Central (Microsoft as processor). FXI Incoming Invoice AI and FXI Core raise no telemetry events of their own. Invoice files and extracted invoice data are not part of the telemetry. Purpose: error analysis, stability and support. Retention: 30 days, after which the data is deleted.

## 6. Support, Sales Contacts and Documentation Website

**Support requests.** When you write to support@fx-its.de or open a request in the ticket portal, we process your name, e-mail address, organization, the content of your request and any attachments, as well as the history of the request. Every support e-mail is logged as a request in our ticket system, Jira Service Management, operated by Atlassian (Atlassian Pty Ltd and Atlassian US, Inc.) as our processor. Our e-mail is provided by Microsoft 365 (Microsoft Ireland Operations Limited) as our processor. Purpose: handling your request and providing the support owed under the contract.

**Enquiries through "Contact me".** When you press "Contact me" on the AppSource listing of FXI Incoming Invoice AI, Microsoft passes the contact details you entered there to us through Microsoft Partner Center (source of these data, Article 14(2)(f) GDPR) — typically name, e-mail address, phone number, organization, country and job title. Purpose: answering your enquiry and sending you an offer. We process offers, order confirmations and invoices in our offer and accounting software; its provider acts as our processor.

**Documentation website.** This documentation website is hosted on GitHub Pages by GitHub, Inc. When you open a page, GitHub processes your IP address and technical request data (server log) to deliver the page and to protect its service; fx-its has no access to these logs. The website sets no cookies of its own and uses no analytics or tracking.

**Transfers to third countries.** Atlassian, Microsoft and GitHub may process data in the USA and other countries outside the EU/EEA. Atlassian, Microsoft and GitHub (as a Microsoft subsidiary) are certified under the EU-U.S. Data Privacy Framework, for which the European Commission has adopted an adequacy decision (Article 45 GDPR); in addition, their data processing agreements contain the EU Standard Contractual Clauses (Article 46(2)(c) GDPR), which also cover transfers to countries without an adequacy decision.

**Retention.**

- Enquiries that do not lead to a contract: deleted six months after the last contact.
- Support requests: deleted three years after the end of the calendar year in which the request was closed (the regular limitation period, Section 195 BGB), unless they are needed longer to assert or defend legal claims or are business letters that must be retained under Section 257 HGB (for example a notice of defect or a termination), which are retained for six years.
- Offers, order confirmations, invoices and other business letters: retained for the statutory periods of Section 257 HGB and Section 147 AO (six years for business letters, eight years for accounting vouchers such as invoices), then deleted.
- Website server logs: retained by GitHub under its own policies; fx-its does not store them.

**Provision of data and automated decisions.** You are not obliged to provide personal data. Without your contact details and the content of your request, however, we cannot answer an enquiry, send an offer or handle a support request, and without the data needed for the contract we cannot conclude it. fx-its makes no decisions based solely on automated processing, including profiling (Article 22 GDPR).

## 7. Legal Bases

- **Article 6(1)(b) GDPR** (performance of a contract and pre-contractual measures at your request): handling of support requests, answering enquiries through "Contact me", offers, order processing and communication with you about the use of the Software.
- **Article 6(1)(c) GDPR** (legal obligation): retention of business letters and accounting records under Section 257 HGB and Section 147 AO.
- **Article 6(1)(f) GDPR** (legitimate interests): diagnostics telemetry — our interest is the stable operation of the app, the analysis of errors and effective support; support requests from persons who are not themselves our contractual partner (for example employees of a customer) — our interest is handling the request of the customer they act for; delivery and security of the documentation website.

Customer data processed with the extension is processed by the customer on its own legal basis as controller.

## 8. Security Measures

- Access to the data of the app is controlled by Business Central permission sets.
- Sign-in to the AI service uses OAuth 2.0; the client secret is kept in Isolated Storage.
- Storing request and response contents in the log is off by default.
- Source code is not exposed in the distributed symbol file (`resourceExposurePolicy` is restricted).

## 9. GDPR Rights

Data subjects whose personal data is processed with the app may exercise their rights (access, rectification, erasure, restriction of processing, portability, objection) by contacting the data controller — i.e., the organization that operates the Business Central environment. fx-its is not in a position to respond to such requests directly unless contracted as a processor; fx-its will forward requests it receives to the customer where this is possible.

For data that fx-its processes as controller (Section 2), you can exercise these rights towards fx-its via support@fx-its.de. You have the right to object to processing based on Article 6(1)(f) GDPR on grounds relating to your particular situation.

## 10. Right to Lodge a Complaint

You have the right to lodge a complaint with a data protection supervisory authority. The authority responsible for fx-its is: Landesbeauftragte für Datenschutz und Informationsfreiheit Nordrhein-Westfalen (LDI NRW), https://www.ldi.nrw.de.

## 11. Changes to This Statement

fx-its may update this privacy statement. The current version is always available at <https://mfr-fx.github.io/FXN_IncomingInvoice-docs/en/legal/privacy-statement/>.

## 12. Contact

Questions about this privacy statement:  
**fx-its** — support@fx-its.de
