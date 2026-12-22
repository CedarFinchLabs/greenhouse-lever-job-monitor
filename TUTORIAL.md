# How to monitor Greenhouse and Lever job postings with Python

Our first scan across two public job boards returned 432 roles. Sending 432 “new job” alerts would have been a terrible first day for a recruiting team. All we knew was that those roles were visible when monitoring started.

This walkthrough builds a small hiring digest that stays quiet on the first scan and distinguishes an edit from a new opening.

## Run the offline example

You'll need Python 3.9 or newer. [Download the example ZIP](https://github.com/CedarFinchLabs/greenhouse-lever-job-monitor/archive/refs/heads/main.zip), extract it and open a terminal in the folder containing [example.py](https://github.com/CedarFinchLabs/greenhouse-lever-job-monitor/blob/main/example.py).

```sh
python3 example.py
```

This reads the fictional data in `sample.json` and writes `report.csv`. No API key, account or package installation is needed. Each run replaces that CSV.

## Decide what deserves an alert

Keep your initial inventory as a baseline. On later scans, identify a job by its board and posting ID. A title can change while the same job stays open.

The bundled sample represents a later scan. It has one unchanged role, one title update and one new posting. The code below adds a baseline row to make sure it will not trigger a notification.

Save this as `check.py` next to `example.py` and run `python3 check.py`.

```python
from example import load, report

rows = load(False) + [{"status": "baseline", "title": "Writer"}]
alerts = [r for r in report(rows)
          if r["status"] in {"new", "reopened", "updated"}]
for job in alerts:
    print(job["status"], job["title"])
assert [j["status"] for j in alerts] == ["new", "updated"]
```

### Expected output

```text
new Data analyst
updated Product lead
```

## Treat disappearances separately

If a board goes offline, do not mark every role closed. Keep the last successful snapshot. JobBatch waits for a posting to be missing on at least two successful checks at least six hours apart before reporting removal. Even then, a removed listing does not tell you whether anyone was hired.

When forwarding alerts to a shared channel, include the board, posting ID and new status. Keep a record of delivered changes so replaying the same export will not send duplicate messages.

## Try a live JobBatch export

Set `boards` to the company slugs you follow, such as `["greenhouse/figma", "lever/zoox"]`. Run with `mode` set to `all` once. For the next scan keep the same `watchlist` and change `mode` to `changes`. Check skipped boards before interpreting an empty report. The chart shows our initial inventory.

![432 baseline roles across Figma and Zoox with selected role groups](preview.png)

[Cedar Finch](https://github.com/CedarFinchLabs/greenhouse-lever-job-monitor) maintains [JobBatch on Apify](https://apify.com/obliging_marshland/job-batch). The offline exercises are free. The optional live request uses your own Apify credits. Check [current pricing](https://apify.com/obliging_marshland/job-batch/pricing) before running it.

Set `APIFY_TOKEN` in your environment using a secret manager, then run `python3 example.py --live`. Keep your token out of source files. The [n8n workflow](https://github.com/CedarFinchLabs/greenhouse-lever-job-monitor/blob/main/workflow.json) offers another route with its own inputs and credential. The offline checks above use the fixture even after a live export.

*Written with AI assistance. The offline Python examples were tested against the linked sample data.*
