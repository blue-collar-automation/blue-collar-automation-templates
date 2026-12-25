# Blue Collar Automation Templates

Free, downloadable workflow templates from **Blue Collar Automation** ([@bluecollarautomation](https://www.youtube.com/@bluecollarautomation)).

Practical automations for trades and service businesses: missed calls, quote requests, follow-ups and the admin work in between.

## Episode 1: Missed-Call Text-Back and Quote Intake

Watch the walkthrough: [Episode 1: Missed-Call Text-Back System](https://youtu.be/DVhJILM2J2c)

When a call is missed, this workflow writes a text-back that points the caller to a quote request form. When a quote request comes in, it matches the request to a price book, flags urgent jobs (like no heat or a leak) for the office, and logs a confirmation reply.

Files in [episode-01-missed-call-text-back/](episode-01-missed-call-text-back/):

| File | What it is |
|---|---|
| n8n-redline-missed-call-demo-blueprint.json | Importable n8n workflow (10 nodes) |
| redline-demo-crm-template.xlsx | Demo CRM spreadsheet with tabs Leads, Price Book, Message Log and Quote Requests |
| BUILD-SHEET.md | Step-by-step setup notes, test payloads and how each node works |

### Fictional demo disclaimer

The demo business, **Redline Mechanical & Heating**, is fictional. Every customer name, phone number (555-01xx), email address (example.com), postal code and price in these files is made up for demonstration. Nothing here sends real text messages: outgoing messages are logged with the status "SIMULATED - not sent (demo)". Swap in your own business name, services and prices before using it for real, and follow the texting and consent rules that apply where you operate.

### Quick import: Google Sheets

1. Download episode-01-missed-call-text-back/redline-demo-crm-template.xlsx.
2. In Google Drive, choose New, then File upload, and pick the file.
3. Open the uploaded file and choose File, then Save as Google Sheets.
4. Copy the sheet ID from the URL (the long string between /d/ and /edit).

### Quick import: n8n

1. Download episode-01-missed-call-text-back/n8n-redline-missed-call-demo-blueprint.json.
2. In n8n, open Workflows, choose Import from File, and pick the JSON.
3. In each of the 5 Google Sheets nodes, replace GOOGLE-SHEET-ID-GOES-HERE with your sheet ID and connect your Google Sheets credential. Check that each node points at the right tab (Message Log, Price Book or Quote Requests).
4. Open the Quote Form node, copy its Production URL, and paste it into the Build Text-Back code in place of https://QUOTE-FORM-LINK-GOES-HERE.
5. Run a test with the sample payloads in BUILD-SHEET.md, then clear the test rows from Message Log and Quote Requests.

The workflow was imported into a real local n8n 2.50.18 and run with test webhook and form submissions. The webhook, form, both Code nodes and the urgent/routine routing ran correctly after three bugs found in that test were fixed (see BUILD-SHEET.md). The 5 Google Sheets nodes still need your own Google Sheets credential and sheet ID, and writing to a real Google Sheet was not tested. Node versions can differ between n8n releases, so do a test run after importing.

## Episode 4: Same as Last Time, Need It ASAP

When a customer writes "Same as last time, need it ASAP", this workflow holds the price until someone at the shop confirms which earlier job it was and whether anything changed. It also holds requests that are missing details or the shop's numbers, and builds a draft quote only from numbers the shop entered. A person checks every draft.

Files in [episode-04-same-as-last-time/](episode-04-same-as-last-time/):

| File | What it is |
|---|---|
| n8n-tallow-creek-draft-quote-demo-blueprint-v1.1.json | Importable n8n workflow (6 nodes), blueprint v1.1 |
| test-payloads-v1.1.json | The 30 demo requests used in the test run |
| test-results-v1.1.json | The responses from that run in local n8n 2.50.18 |
| README.md | Setup notes, how each node works, and the test run |

The demo business, **Tallow Creek Welding & Fab**, is fictional. Every customer, job, rate and price in these files is made up for demonstration. No credentials are needed. Known limit: the workflow only catches the wordings it was given, so a customer who writes "the usual" can slip past.

## License

Released under the [MIT License](LICENSE).
