# Track Greenhouse and Lever job changes

Turn public job boards into a hiring digest. See new roles, reopened listings and changes without reading unchanged postings again.

[Open JobBatch on Apify](https://apify.com/obliging_marshland/job-batch) · [n8n workflow](workflow.json) · [Example input](input.json)

**[Tutorial · How to monitor Greenhouse and Lever job postings with Python](TUTORIAL.md)**

## Try it offline

Download and extract this repository. Open a terminal in its folder and run the following command with Python 3.9 or newer. No packages, credentials or network connection are required.

```sh
python3 example.py
```

Open `report.csv` in your spreadsheet app. Each run replaces this file. The bundled sample is fictional and its links are placeholders.

| status | board | title | location | previousTitle | url |
| --- | --- | --- | --- | --- | --- |
| new | greenhouse/example | Data analyst | London |  | https://example.org/jobs/2 |
| updated | greenhouse/example | Product lead | London |  | https://example.org/jobs/1 |

## Run with your data

1. Edit **boards, watchlist, mode** in `input.json`. Run once for a baseline. Reuse the same watchlist for later scans. A baseline row is an existing role. Avoid overlapping runs. Missing listings need confirmation before removal.
2. Check [current pricing](https://apify.com/obliging_marshland/job-batch/pricing). Cedar Finch operates JobBatch. Live requests use your own Apify credits. Only send data you have permission to process.
3. Set `APIFY_TOKEN` through your local environment or secret manager. Keep it out of files and command history. Run once with the following command.

```sh
python3 example.py --live
```

If the request times out, check your Apify runs before retrying. An empty result produces a CSV with column headers only.

## Use n8n instead

Import [workflow.json](workflow.json) from file. Edit **Choose company boards** in n8n separately from the Python input. In the HTTP Request node select a Header Auth credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`. Replace the placeholder inside the credential only.

Run manually and download the CSV from the final node. No schedule is enabled. No community nodes are required. Keep live outputs private.

MIT licensed integration examples · Cedar Finch
