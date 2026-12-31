---
title: "Setup and User Guide — Incoming Invoice AI"
permalink: /en/help/setup-guide/
---

# FXI Incoming Invoice AI — Setup and User Guide

[Deutsche Fassung]({{ site.baseurl }}/help/setup-guide/)

**Publisher:** fx-its (Marco Frerix)  
**Contact:** support@fx-its.de  
**Last updated:** 2026-12-30  
**Applies to:** FXI Incoming Invoice AI 1.0

This guide takes you from the Azure resource to the first purchase invoice. Sections 1 to 4 are for administrators, sections 5 to 8 for users in accounts payable. No programming skills are needed.

## What the app does

FXI Incoming Invoice AI reads vendor invoices attached as files to the **Incoming Document** using Azure AI Document Intelligence, shows the result for review and creates an **unposted purchase invoice** from it. The app never posts. The extracted values are suggestions that you check.

1. You release an incoming document for AI extraction (status **Ready**).
2. A job queue entry sends the file to your Azure resource (status **Sent**).
3. A second entry fetches the result (status **Response Received**).
4. You check the recognized values.
5. You create the purchase invoice (status **Document Created**) or, if you switch on automatic creation, a third entry does it.

The analysis is asynchronous. The app asks for the result at a fixed interval (default: every 5 minutes). No inbound connection to your Business Central is needed.

Structured e-invoices (XRechnung, ZUGFeRD, Factur-X) that the app recognizes are **not** sent to the AI service (section [5.7](#e-rechnung)).

<a id="voraussetzungen"></a>
## 1. Prerequisites

| Prerequisite | Detail |
|---|---|
| Business Central | Online (SaaS), version 27.0 or later |
| FXI Core | Free library app by fx-its, version 1.0.0.7 or later. It provides connection, sign-in, secret storage and activity log and is a required dependency of the app |
| AI service | An Azure AI Document Intelligence resource that you operate yourself (sections 2 and 3). Microsoft bills the Azure costs directly to you |
| Azure rights | Creating the resource and assigning the role requires sufficient rights in Azure (usually owner of the resource group); the app registration requires the right to register applications in Microsoft Entra ID |
| Files | PDF, PNG, JPG/JPEG or TIF/TIFF (section [8](#grenzen)) |

### Permissions

| Permission set | Assign to | What it allows |
|---|---|---|
| FXI Incoming Invoice AI - User | Users in accounts payable | Release documents, view results, create purchase invoices. No right to delete results. Includes FXI Core User |
| FXI Incoming Invoice AI - Admin | Whoever sets up and operates the app | Everything in "User", plus setup and reset. Includes FXI Core Admin |
| FXI Core Integration | The user the job queue entries run under, if not an administrator | Use the connection to the service without seeing or changing credentials |

In the German user interface the two app sets are shown as "FXNA Inv. AI Benutzer" and "FXNA Inv. AI Administrator".

Job queue entries run under the user who creates them. **Create Job Queue Entries** requires the app's Admin set. If a dedicated technical user is to run the entries, that user creates them and needs this set. To create purchase invoices, users also need the usual Business Central permissions for purchase documents and incoming documents. The app does not grant these.

### Allow outgoing calls

Business Central lets extensions call external services only after an administrator allows it. Open **Extension Management**, select the extension, choose **Configure**, and switch on **Allow HttpClient Requests**. The calls are made by FXI Core. Switch the setting on for FXI Core and for FXI Incoming Invoice AI.

<a id="azure-ressource"></a>
## 2. Create the Azure resource

1. In the Azure portal, search for **Document Intelligence** and choose **Create**.
2. Select subscription and resource group.
3. **Region:** The invoice is processed and temporarily stored in the region of the resource. We recommend **Germany West Central**. Check in the Microsoft documentation that the `prebuilt-invoice` model is available there, otherwise choose another region in the EU.
4. **Name:** It becomes part of your resource's address and must be globally unique.
5. **Pricing tier:** **Free (F0)** is enough for trying it out; use **Standard (S0)** for production.

| | Free (F0) | Standard (S0) |
|---|---|---|
| File size per analysis | up to 4 MB | up to 500 MB |
| Pages per analysis | first 2 only | up to 2,000 |
| Analyze requests per second | 1 | 15 (default value) |

Values as stated in the Microsoft documentation on Document Intelligence service limits, as of 2026-12-30. Microsoft may change them. Usage is billed directly to you at Microsoft's prices.

After deployment, open **Keys and Endpoint** and note the **endpoint**, of the form `https://<resourcename>.cognitiveservices.azure.com/`. You do not need the key.

> **Network:** The calls come from Microsoft's Business Central service, not from your company network. Do not restrict the resource to your IP addresses or to private endpoints.

<a id="authentifizierung"></a>
## 3. Set up sign-in (Microsoft Entra ID)

The app supports **OAuth 2.0 client credentials** only, with an app registration in your Microsoft Entra ID directory. Signing in with the service's resource key is not supported.

> Entra ID sign-in works only with the custom subdomain endpoint `https://<resourcename>.cognitiveservices.azure.com/`, not with regional endpoints (`https://<region>.api.cognitive.microsoft.com/`).

### 3.1 Create the app registration

1. In the Azure portal open **Microsoft Entra ID** > **App registrations** > **New registration**.
2. Enter a name, for example `Business Central Incoming Invoice AI`, and choose **Accounts in this organizational directory only**. No redirect URI is needed.
3. Note the **Application (client) ID** and the **Directory (tenant) ID**.
4. Under **Certificates & secrets** create a **new client secret** and copy the **Value** (not the secret ID) immediately. It is shown only once.
5. Note the expiry date. An expired secret prevents sign-in.
6. No API permissions are needed. Access comes from the role assignment on the resource.

### 3.2 Assign the role on the resource

1. Open the Document Intelligence resource > **Access control (IAM)** > **Add** > **Add role assignment**.
2. Select the role **Cognitive Services User** and, as member, the app registration (service principal).
3. Save. The assignment can take a few minutes to take effect.

### 3.3 Values for Business Central

| Value | Source |
|---|---|
| Endpoint URL | Resource, Keys and Endpoint |
| Client ID | App registration, Application ID |
| Client secret | App registration, value of the secret |
| Token URL | `https://login.microsoftonline.com/<Directory-ID>/oauth2/v2.0/token` |
| Scope | `https://cognitiveservices.azure.com/.default` |

<a id="einrichtung"></a>
## 4. Set up in Business Central

Search for **Incoming Invoice AI Setup**. The page is also listed in **Manual Setup** under the Purchasing category (**Set up Incoming Invoice AI**).

<a id="endpunkt"></a>
### 4.1 Create the endpoint

The endpoint describes where the app sends to and how it signs in. Create it in the **Endpoints** section of the setup page.

| Field | Value |
|---|---|
| Code | any, for example `INVOICE-AI` |
| Description | for example `Azure Document Intelligence` |
| Endpoint URL | the endpoint from section 2, without a path, starting with `https://` |
| Transport Type | HTTP |
| HTTP Timeout (ms) | 30000 |
| Authentication Type | OAuth 2.0 |
| OAuth Auth Type | Client Credentials |
| Client ID | the application ID |
| Token URL | see 3.3 |

Then, in this order:

1. **Set Client Secret:** enter the value of the secret. FXI Core stores it in Business Central's protected storage (Isolated Storage), not in a table.
2. **Edit Token Request Body:** enter

```
{% raw %}grant_type=client_credentials&client_id={{client_id}}&client_secret={{client_secret}}&scope=https%3A%2F%2Fcognitiveservices.azure.com%2F.default{% endraw %}
```

The values in double curly braces are placeholders that FXI Core replaces when it requests the token. Do not write the secret into the text.

**After every change to the endpoint, check yourself that the endpoint URL and token URL are correct.** Changes made on the endpoint page count as confirmed, and the credentials are sent to the new target from then on. If you change the authentication type, FXI Core deletes the client secret. You need **Confirm Target** only if FXI Core refuses to send because the target was changed outside this page, for example by a configuration package.

Test the connection with the action at the top of the app's setup page (4.3), not with the action of the same name in the Endpoints section.

<a id="einrichtungsfelder"></a>
### 4.2 Fields of the setup page

| Field | Meaning | Default |
|---|---|---|
| **Enabled** | Main switch. Switch it on once the endpoint is set up | off |
| **Endpoint Code** | The endpoint from 4.1. Only endpoints with OAuth 2.0 can be selected | empty |
| **Model Id** | Analysis model of the service. Do not change it: the mapping of values is made for `prebuilt-invoice` | `prebuilt-invoice` |
| **API Version** | Version of the service interface | `2024-11-30` |
| **Polling Interval (Min.)** | Interval of the job queue runs. After changing it, run **Create Job Queue Entries** | 5 |
| **Result Timeout (Hours)** | After this many hours without a result the document changes to Error. Azure keeps results for 24 hours after completion, a higher value does not help | 24 |
| **Skip structured e-invoices** | Recognized structured e-invoices are not sent to the AI service (5.7) | on |
| **Default G/L Account No.** | Account for lines where neither text-to-account mapping nor vendor history yields an account. Must be an unblocked posting account that allows direct posting | empty |
| **Confidence Threshold** | Threshold in percent for automatic creation, applies to the result and to every line. 0 acts as 80 | 80 |
| **Amount Tolerance** | Permitted deviation in the amount checks, in document currency, meant for rounding differences. 0 acts as 0.05. The page warns for values above 1 | 0.05 |
| **Auto Create Invoice** | Create purchase invoices automatically (5.5) | off |
| **History Depth** | Number of the vendor's latest posted purchase invoice lines used to determine the G/L account | 20 |
| **Copy History Dimensions** | For dimensions without a default value, copies the dimensions of the history line | off |

No credentials are stored on this page; they belong to the endpoint.

<a id="verbindung-testen"></a>
### 4.3 Test the connection

Select the endpoint code and choose **Test Connection**. The test sends no invoice. It calls the service's information address with the stored credentials and also works while the app is not yet enabled. It requires the app's Admin permission set. The message distinguishes:

| Result | Meaning |
|---|---|
| The service answered and accepted the request (status 200) | Address and sign-in are fine |
| No answer | Check the address, network restrictions of the resource and permission for outgoing calls |
| Status 401 or 403 | Sign-in rejected: check credentials and role assignment |
| Status 400 or 404 | Check endpoint URL or API version |
| Status 408, 429 or 500 and above | Problem at the service, test again later |
| Other status | Address reachable, but credentials not confirmed |
| "Failed to acquire OAuth token" | Check client secret, client ID, token URL, token request body and permission for outgoing calls |

<a id="job-queue"></a>
### 4.4 Create the job queue entries

Enable the app and choose **Create Job Queue Entries**. The app creates recurring entries:

| Entry | Task |
|---|---|
| FXI Incoming Invoice AI - Submit | Sends released documents |
| FXI Incoming Invoice AI - Fetch Result | Fetches results of sent documents |
| FXI Incoming Invoice AI - Create Purchase Invoices | Creates invoices, only if **Auto Create Invoice** is on |

The entries run under your user. Check on the **Job Queue Entries** page that they are ready. After changing the polling interval, run the action again.

<a id="aktivitaetsprotokoll"></a>
### 4.5 Activity log

The calls to the service are listed in the **Activity Log** of FXI Core, reachable from the setup page, with time, user, method, HTTP status, duration, error text and reference (document entry number or request ID). The source code is `FXNA-INVAI`.

By default the invoice is **not** in the log, as long as **Store Payloads** in the FXI Core setup is off. Keep it off in production. Remove old entries with **Purge**; this does not happen automatically.

<a id="alltag"></a>
## 5. Daily work

### 5.1 Release a document for AI extraction

1. Record the invoice as an **Incoming Document**. The file must be attached as the **main attachment**.
2. On the document card or in the list, choose **Release for AI**.
3. The document changes to **Ready** and is sent with the next run.

Documents in status **Not Processed** or **Error** can be released. Releasing from **Error** starts a new analysis.

The fields are on the document card in the **AI Extraction** group: AI Status, AI Request Id, timestamps and AI Error Message.

### 5.2 Track the status

The list of incoming documents shows **AI Status**, **AI Sent At** and **AI Error Message**. In the **Accountant** role center, the **AI Incoming Invoices** section shows the tiles **Ready for AI**, **Sent to AI**, **Response Received**, **To Review** and **AI Errors**. Choosing a tile opens the documents.

<a id="extraktion"></a>
### 5.3 Check the extraction

Once a result is available, open it with **Show Extraction**. The **Incoming Invoice Extraction** page shows vendor (name, VAT registration no., IBAN as read), document data (invoice number, document date, due date, order number), currency and amounts, lines and the confidence values of the service. Values below the confidence threshold are marked. **Open Incoming Document** takes you back to the file.

The values are as read by the service and can be wrong. Compare especially vendor, invoice number, date and amounts with the invoice. The only value you can change on this page is the **matched vendor no.**

**Document date warning:** If the document date is more than one month after or more than one year before the work date, the page shows "Check the document date: it is far from the work date and may have been read incorrectly." You can still create the invoice manually; it is not created automatically for such documents.

A new run overwrites the result; there is one result per document.

<a id="einkaufsrechnung"></a>
### 5.4 Create the purchase invoice

On the extraction page choose **Create Purchase Invoice**. The app checks, among other things:

- **Vendor:** matched by VAT registration no., then IBAN, then name, only if there is exactly one hit; blocked vendors do not count. A vendor number you entered takes precedence.
- **Invoice number:** must have been read and must not already exist for the vendor (open or posted).
- **Amounts:** amount excluding VAT plus VAT must equal the amount including VAT within the amount tolerance.
- **Currency:** must exist in Business Central.
- **VAT:** Business Central calculates it from the posting groups. If it deviates by more than the tolerance, no invoice is created; read and calculated amounts are shown in the extraction. If no VAT was read and the total matches, manual creation creates the invoice and sets the VAT check result to **VAT Not Stated**. Check the VAT before posting.

If the invoice passes, an **unposted purchase invoice** is created with one G/L account line per recognized line and a link to the incoming document. If quantity and price do not yield the line amount (for example with a line discount), the app uses quantity 1 with the line amount and appends the quantity and price read to the description. The app derives nothing from the tax rate on the invoice.

**G/L account per line,** the first step with a hit wins:

1. Business Central **Text-to-Account Mapping**; vendor-specific mappings come first.
2. **Vendor history:** the most frequent G/L account in this vendor's latest posted purchase invoice lines (History Depth).
3. **Default G/L Account No.**

In the purchase invoice, the column **AI Account Source** shows the origin (Mapping, History, Fallback). Check lines marked Fallback especially carefully.

Responsibility for content, account assignment, input VAT deduction and posting stays with you.

#### Documents to review

If a check stops the creation, the document stays in **Response Received**. The **Incoming Invoice Extractions** list has the views **To Review** and **Without Invoice**.

For amount deviations (amount check, VAT check, VAT not read) that are justified, choose **Create Despite Deviation**. The app shows read and calculated amounts and asks for confirmation. User, time, deviation and amounts are recorded under **Approved Deviation**. Other reasons, such as a duplicate invoice number, cannot be approved.

If the service read the invoice number or currency wrongly or not at all, create the invoice from the incoming document with the standard Business Central functions and enter the vendor invoice number right away.

### 5.5 Automatic creation

With **Auto Create Invoice** on, the job queue creates invoices for documents with a response whose confidence, overall and on every line, is at least the threshold. The same checks apply; other documents appear under **To Review**. Nothing is posted. Start with manual creation and switch on automation only once the results for your vendors are reliable.

If you delete a created, unposted invoice, the document returns to **Response Received** with the reason "Purchase invoice deleted". The job does not create it again; you can do so manually. Documents stopped by the amount or VAT check are handed back after correction with **Release for Automatic Creation** in the **Incoming Invoice Extractions** list. The job retries documents with other reasons, such as a missing vendor, by itself. Exceptions are deleted invoices, low confidence and an implausible document date.

### 5.6 Analyze again or reset

- **Analyze again:** release documents in **Error** once more (not for e-invoices).
- **Reset AI:** sets the document back to **Not Processed** and deletes request ID, timestamps, error message and result. Administrators only, with confirmation. Blocked if the document is posted or a purchase invoice exists for it.
- **Delete the document:** deleting the incoming document also deletes its stored result, including the record of an approved deviation.

<a id="e-rechnung"></a>
### 5.7 XRechnung and ZUGFeRD

Before sending, the app checks all attachments of the document:

| Case | Recognition |
|---|---|
| Structured XML invoice | XML in UBL format (invoice or credit note) or CII |
| ZUGFeRD or Factur-X | PDF with an embedded file `factur-x.xml`, `zugferd-invoice.xml` or `xrechnung.xml` |

A recognized e-invoice is **not** sent to the AI service. The document changes to **Error** with the note "Structured e-invoice". This is not a defect: record the invoice with the e-document import of Business Central. Do not release the document again, it will be stopped again.

Recognition is not guaranteed. If a file cannot be checked or an attachment is larger than 25 MB, the document takes the normal route through the AI service. **Skip structured e-invoices** (4.2) controls the check.

<a id="status"></a>
## 6. Status model

| AI Status | Meaning | Next step |
|---|---|---|
| **Not Processed** | The app has not touched the document | **Release for AI** |
| **Ready** | Waiting to be sent | Run of the Submit entry |
| **Sent** | The file is at the service | Run of the Fetch Result entry |
| **Response Received** | A result is available | Check, create the invoice |
| **Document Created** | The purchase invoice exists, unposted | Check and post |
| **Error** | A step failed, reason in **AI Error Message** | Fix the cause, release again |

A failed check during invoice creation does not set the Error status: the document stays in **Response Received**.

<a id="fehlerbehebung"></a>
## 7. Troubleshooting

The message is on the document in **AI Error Message**. Details of the calls are in the activity log.

### Sending and fetching

The app retries brief disturbances (no answer, status 408, 429 or 500 and above) itself when sending: the document stays in **Ready** and changes to **Error** only after five failed attempts. When fetching, it stays in **Sent** until the result timeout.

| Message | Action |
|---|---|
| Setup missing or switched off, endpoint missing or unsuitable | Complete the setup (4.1, 4.2), release again. If the app is switched off or the endpoint unusable, sent documents also change to Error |
| No main attachment, main attachment has no content | Attach the file as main attachment |
| Unsupported file type | Provide PDF, PNG, JPG or TIFF |
| Structured e-invoice | Use the e-document import (5.7) |
| Sign-in to the AI service failed or the service is not available | If it repeats, run **Test Connection**; check client secret (expiry), client ID and token URL |
| Service not reachable | Check endpoint URL, network restrictions of the resource and permission for outgoing calls |
| Authentication failed (HTTP 401/403) | Check the role **Cognitive Services User** on exactly this resource and the subdomain endpoint |
| Endpoint, model or result not found (HTTP 404) | Check endpoint URL, Model Id and API Version |
| Request rejected by service (HTTP 400) | Check the file (damaged, password-protected, unreadable) |
| Document too large | Reduce the file or use pricing tier S0 |
| Rate limited, Service error | Release again later; if frequent, check the pricing tier |
| Result expired or unknown | Release again |
| Result not received within … hours | Check the job queue, release again |
| Analysis failed, no invoice in the result | Check that the file is readable, release again |
| Inconsistent state | Release the document again |

### Creating the purchase invoice

| Reason | Action |
|---|---|
| Vendor not matched, Vendor ambiguous | Check master data or enter the matched vendor no. in the extraction |
| Duplicate vendor invoice no. | Check for double entry |
| Vendor invoice no. missing | Create the invoice from the incoming document with standard functions |
| Amount check failed | Compare amounts. With pricing tier F0 the service reads only the first two pages, so lines or totals of longer invoices are missing; use **Create Despite Deviation** if justified, or enter manually |
| VAT check failed | Check lines, G/L account and VAT posting groups |
| VAT not read | Check VAT and create manually |
| Approval no longer applies | Values changed: check and approve again |
| Unknown currency | Create the currency |
| Default G/L account missing | Enter the account in the setup |
| Confidence below threshold | Check and create manually |
| Purchase invoice deleted | Create manually if needed |
| Not ready for creation | Check the status of the document |
| Implausible document date | Compare the date with the invoice and create manually |
| Document creation failed | Common causes: missing exchange rate or missing VAT posting setup. The app does not show the cause; creating the invoice with the standard functions shows the message |

### If nothing happens

1. Is **Enabled** on and **Endpoint Code** filled in?
2. Are the job queue entries running, and does their user have the required permissions?
3. What does **Test Connection** report?
4. What does the activity log show?

<a id="grenzen"></a>
## 8. Limits

- The app is meant for **incoming invoices** and creates purchase invoices only, no credit memos.
- Only the **main attachment** is sent to the AI service.
- File types: PDF, PNG, JPG/JPEG, TIF/TIFF.
- File size and number of pages are limited by the service and your pricing tier (section 2). Tier F0 rejects files over 4 MB and reads only the first two pages. Use S0 for production.
- Images must be between 50 x 50 and 10,000 x 10,000 pixels; PDF files must not be password-protected.
- One invoice per file.
- Supported languages and countries depend on Microsoft's `prebuilt-invoice` model.
- No item matching: lines are created as G/L account lines.
- The reasons why no invoice was created are stored in the language of the user who triggered the step.
- Business Central Online only.
- **Results are suggestions.** Even a high confidence value does not guarantee a correct value. Nothing is posted automatically.

## More information

- [Privacy Statement]({{ site.baseurl }}/en/legal/privacy-statement/)
- [End User License Agreement (EULA)]({{ site.baseurl }}/en/legal/eula/)
- [Support]({{ site.baseurl }}/en/support/) — please do not send invoices or invoice contents by e-mail.
