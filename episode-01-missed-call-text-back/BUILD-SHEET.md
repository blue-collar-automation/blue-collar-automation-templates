# Setup Guide - Episode 01: Redline Missed-Call Text-Back and Quote Intake

Demo business: Redline Mechanical & Heating (fictional HVAC company). All names, phone numbers (555-01xx), emails (example.com) and prices are made up.

Cost: zero. n8n self-hosted is free under its Sustainable Use License for your own use, and Google Sheets is free.

## Files in this pack

| File | What it is |
|---|---|
| n8n-redline-missed-call-demo-blueprint.json | Importable n8n workflow, 10 nodes |
| redline-demo-crm-template.xlsx | Demo CRM with tabs Leads (12 fictional leads), Price Book (7 services), Message Log (empty), Quote Requests (empty). Upload to Google Drive and open as Google Sheets. |
| BUILD-SHEET.md | This setup guide |

## Setup (about 20 to 30 minutes)

1. Start n8n locally, for example with Docker or Node.js.
2. Upload "redline-demo-crm-template.xlsx" to Google Drive and open it with Google Sheets. Copy the sheet ID from its URL.
3. In n8n: Workflows, Import from File, pick "n8n-redline-missed-call-demo-blueprint.json".
4. In each of the 5 Google Sheets nodes, replace GOOGLE-SHEET-ID-GOES-HERE with your sheet ID and connect a Google Sheets credential. Check each node points at the right tab (Message Log, Price Book, Quote Requests).
5. Open the Quote Form node, copy its Production URL, and paste it into the Build Text-Back code in place of https://QUOTE-FORM-LINK-GOES-HERE.
6. Do one dry run of both flows (below), then clear the test rows from Message Log and Quote Requests.

## How the workflow works

Top row, missed-call text-back:
1. Missed Call Webhook (POST, path redline-missed-call) receives the missed call data.
2. Build Text-Back (Code) writes: "Hi {first name}, this is Redline Mechanical & Heating. Sorry we missed your call. To get a quote fast, send us the details here: {form link} . Reply STOP to opt out."
3. Log Text-Back appends the message to Message Log with status "SIMULATED - not sent (demo)".

Bottom row, quote intake:
1. Quote Form (n8n Form trigger) collects lead_id, customer_name, phone, email, service_type, urgency, description.
2. Get Price Book reads the Price Book tab.
3. Sort and Draft Quote (Code) picks the service (from the dropdown, or from keywords in the description), flags urgent requests (urgency = urgent, or words like no heat, leak, gas smell), and writes a draft quote summary from the price book.
4. Save Quote Request appends to Quote Requests with status "draft - needs office review".
5. Urgent? (IF) sends urgent requests to Office Alert (urgent), which logs an office alert in Message Log.
6. Log Customer Reply logs the confirmation message for every request.

## Try it

Missed call test payload (send to the webhook test URL with any HTTP client, or use n8n's "listen for test event"):

    {"lead_id":"L-1001","caller_name":"Jordan Sample","phone":"555-0101","urgency":""}

Urgent quote form: customer_name Casey Example, phone 555-0102, service_type furnace_no_heat, urgency urgent, description "Furnace blowing cold air since last night, house at 14C".

Routine quote form: customer_name Riley Demo, phone 555-0104, service_type ac_install, urgency routine, description "Want a quote to install central AC before summer, 1,400 sq ft bungalow".

## Make alternative (if you prefer not to use n8n)

The same flow can be built in Make's free plan: Custom webhook, then Set variable or Text parser for the message, then Google Sheets Add a Row; for intake, a webhook or Google Forms response trigger, Google Sheets Search Rows on the price book, a Router for urgent vs routine, and Google Sheets Add a Row for each log. The n8n blueprint is the primary version for Episode 1.

## Notes and limits

- The blueprint JSON parses, has 10 nodes, and every connection points to a node that exists.
- Both Code nodes were tested offline against the demo data:
  - 5 missed calls produced personalized text-backs (Jordan, Morgan, Quinn, Skyler, Parker).
  - 7 web-form leads were sorted correctly; the leaking water heater (L-1007) was flagged urgent by keyword; extra edge cases (no service picked, unknown request) fell back to keyword match or "other".
- Import and execution check (2026-12-22): the blueprint was imported into a real local n8n 2.50.18 (Node.js 24) with n8n import:workflow and through the editor's import path. It imported with no errors, and all node types and type versions (Webhook 2, Code 2, Google Sheets 4.5, Form Trigger 2.2, IF 2.2) are valid in that release.
- The first version had three bugs that only showed up when running it in n8n, and all three are fixed in this file:
  1. The Webhook node puts the posted JSON under body, so Build Text-Back always wrote "Hi there" and logged an empty lead_id. It now reads the posted body.
  2. Sort and Draft Quote read its input items, which are the 7 Price Book rows, instead of the form submission. Every quote request produced 7 rows with blank customer details, all marked routine. It now reads the Quote Form data.
  3. The Google Sheets Append Row nodes (version 4.5) need a filled columns.schema. With an empty schema, n8n stops with a "columns.schema is required" error. The schema is now filled with the tab's column names. Also, an Append Row node passes on only the columns it wrote, which dropped customer_reply and office_alert. The Urgent? check, Office Alert and Log Customer Reply now read those values straight from Sort and Draft Quote.
- What ran live in n8n 2.50.18: the Missed Call Webhook (real HTTP POST to the test URL), the Quote Form (real form page load and submission), both Code nodes, and the Urgent? routing. To run past the Google Sheets nodes without Google credentials, the 5 Google Sheets nodes were swapped in a separate test copy for stand-ins: the Price Book read became a Code node holding the demo Price Book rows, and each Append Row became an Edit Fields (Set) node with the same column mappings that outputs only the written columns, the same way Append Row does. The shipped file itself is unchanged apart from the fixes above.
- Still needs your own Google Sheets credential and sheet ID: the 5 Google Sheets nodes. They were checked for valid parameters, but writing to and reading from a real Google Sheet was not tested. There is no Twilio node in this workflow, and no text messages are sent.
- The timestamp column is not filled by the workflow, so it stays blank unless you add a formula or value for it.
- Node versions can differ between n8n releases, so do the dry run in step 6. If a Google Sheets node shows a version warning, re-select the document and tab in that node.
- No real text messages are sent. This is a demo.
