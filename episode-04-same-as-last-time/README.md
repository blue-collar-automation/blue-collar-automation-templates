# Setup Guide - Episode 04: Same as Last Time, Need It ASAP

Demo business: Tallow Creek Welding & Fab (fictional welding and fab shop). Every customer name, job, rate and price in these files is made up for demonstration.

Cost: zero. n8n self-hosted is free under its Sustainable Use License for your own use.

## Files in this pack

| File | What it is |
|---|---|
| n8n-tallow-creek-draft-quote-demo-blueprint-v1.1.json | Importable n8n workflow, 6 nodes, blueprint v1.1 |
| test-payloads-v1.1.json | The 30 demo requests used in the test run |
| test-results-v1.1.json | The responses from that run in local n8n 2.50.18 |
| README.md | This setup guide |

## What the workflow does

A customer request and the shop's own entries arrive together. The workflow holds the price when the request points back to an earlier job ("Same as last time", "Same as before", "Repeat of the last job" and similar wordings) until someone at the shop confirms which job it was, whether anything changed, and who confirmed it. It also holds requests that are missing customer details or the shop's numbers, and odd values such as a quantity written as words. When the request is ready, it builds a draft quote only from numbers the shop entered. Every draft is marked for shop review and is not sent.

Known limit: it only catches the wordings it was given. A customer who writes "the usual" can slip past. It does not look up earlier jobs, read texts or drawings, send quotes, or save anything between runs.

## How the workflow works

1. Job Request Webhook (POST, path tallow-creek-draft-quote) takes in the request and the shop's entries.
2. Check Request and Shop Numbers (Code) checks the request, the earlier-job confirmation and the shop's numbers.
3. Build Draft Quote (Code) builds the draft from the numbers the shop entered, or returns a hold that lists what is missing.
4. Rejected? (IF) sends a malformed request to Return Rejected.
5. Return Draft or Hold sends back the draft, or the hold.

## Setup

1. Start n8n locally, for example with Docker or Node.js.
2. In n8n: Workflows, Import from File, pick "n8n-tallow-creek-draft-quote-demo-blueprint-v1.1.json".
3. No credentials are needed. The workflow does not connect to email, Google Sheets or an AI service.
4. Activate the workflow, or use the test URL while the editor is open.
5. Send one of the requests in test-payloads-v1.1.json as the JSON body of a POST to the webhook path tallow-creek-draft-quote.
6. Compare the response with the matching entry in test-results-v1.1.json.

## Test run

The blueprint was imported into a real local n8n 2.50.18 and run with the 30 requests in test-payloads-v1.1.json. Nothing was sent to anyone. Results:

- Complete requests came back as drafts marked for shop review.
- Requests missing customer details came back held, needs customer info.
- Requests missing the shop's numbers came back held, needs shop numbers. A blank was not treated as zero.
- Odd values came back held, with the bad value written out.
- A malformed request with no request object was rejected.
- "Same as last time" and the other earlier-job wordings came back held, earlier job not confirmed, until the shop confirmed the job.
- Ordinary wording such as "last month we moved" went through as a draft.

Node versions can differ between n8n releases, so do a test run after importing.

## Fictional demo disclaimer

Tallow Creek Welding & Fab is a made-up shop. All customers, jobs, rates and prices are made-up demo data. This is a workflow demo, not engineering, code or pricing advice. A person at the shop should check every draft before anything goes to a customer.
