# AppSource listing (draft, English)

Draft, to be reviewed by the provider. Not part of the website. Listing type: "Contact me", no price in the text.

## Name

**FXI Incoming Invoice AI** (has to match the app name in the manifest)

## Search summary (max. 100 characters)

Extract vendor invoices with your own Azure AI, check them and create purchase invoices

## Description

**Extract incoming invoices inside Business Central**

FXI Incoming Invoice AI reads vendor invoices on incoming documents with Azure AI Document Intelligence. You check the recognized values and create an unposted purchase invoice from them. The results are suggestions; the app posts nothing.

**What the app does**

- Release individual incoming documents for AI; sending and fetching run in the background through the job queue
- Review page with vendor, document data, amounts, lines and confidence values
- Vendor matching by VAT registration number, IBAN or name
- G/L account suggestion per line from text-to-account mapping, vendor history or a default account
- Checks before creation: duplicate invoice number, amounts, currency, VAT
- Amount deviations only after an explicit, recorded approval
- Optional automatic creation of unposted purchase invoices above a confidence threshold
- Warning for an implausible document date
- Recognized e-invoices (XRechnung, ZUGFeRD, Factur-X) are not sent to the AI service
- Tiles in the Accountant role center

**Who it is for:** accounts payable and purchasing teams in companies using Business Central online.

**Your Azure resource, your data:** you operate the Azure AI Document Intelligence resource yourself. The invoice file goes from your Business Central to that resource. fx-its receives no invoice data.

**Price:** on request via "Contact me". Microsoft bills the Azure costs directly to you.

**Requirements:** Business Central online version 27 or later. Your own Azure AI Document Intelligence resource with an app registration in Microsoft Entra ID. The free FXI Core app by fx-its. Interface in English and German.

Documentation: https://mfr-fx.github.io/FXN_IncomingInvoice-docs/en/

## Categories (verify in Partner Center)

- Primary: Finance
- Secondary: Operations

## Search keywords (verify the permitted number in Partner Center)

- incoming invoice
- invoice recognition
- Document Intelligence
