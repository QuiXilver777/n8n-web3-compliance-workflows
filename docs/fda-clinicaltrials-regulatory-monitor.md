# FDA Recalls, Adverse Events and ClinicalTrials.gov Change Monitor

Produces one daily structured digest of what changed in three free public sources:

- FDA drug recall enforcement reports (openFDA).
- Serious adverse-event report counts from FAERS via openFDA, for each watched drug.
- Study updates from the ClinicalTrials.gov v2 API, for each watched search.

Built for regulatory, pharmacovigilance and clinical-ops teams, and for AI agents that track drug and trial news.

Uses core n8n nodes and free public APIs only. No community nodes, no paid APIs, no credentials.

File: `fda-clinicaltrials-regulatory-monitor.json`

## What it does

Runs daily at 07:00 (instance timezone) and on demand with **Run Manually**.

- **Recalls**: lists new recalls in the last `recall_lookback_days` (14), separates Class I (most serious), and matches your `watch_terms` against products and firms.
- **Adverse events**: for each watched drug, compares serious-report counts in the latest `adverse_event_window_days` (30) of FAERS data with the 30 days before. Flags a spike when the ratio reaches `adverse_event_spike_ratio` (1.5) and there are at least `adverse_event_min_reports` (20). FAERS is published with a lag of about one to three months, so the window is based on the latest data actually available.
- **Trials**: reports studies posted or updated within `trial_lookback_days` (7) for each `trial_queries` search, including status and whether results were posted.
- Skips items already reported, using workflow static data.
- Outputs a JSON digest plus readable text. Sends to Slack, Discord and/or a generic webhook only when there are new items, spikes or source errors, unless `send_digest_when_no_changes` is true.

## Setup

1. Import the workflow.
2. Open **Monitor Settings**. Set `watch_terms` (comma-separated drugs, products or firms) and `trial_queries` (comma-separated ClinicalTrials.gov searches).
3. Optional delivery: fill `slack_alert_webhook_url`, `discord_alert_webhook_url` and/or `generic_digest_webhook_url` (HTTPS only).
4. Turn sections off with `enable_recalls`, `enable_adverse_events` or `enable_trials` if not needed.
5. Run manually once, then activate (in n8n 2.x, publish).

## Output

`Digest Output` contains `digest` (JSON: recalls with class and watched matches, adverse-event comparisons and spikes, trial updates, source errors, `sendDigest`) and `text` (readable summary).

## Limitations

- openFDA and FAERS data are for research and monitoring, not for clinical decisions. This is not medical or regulatory advice.
- Adverse-event report counts do not prove a drug caused an event.

## Local test results (n8n 2.49.9)

First run: 33 new recalls (1 Class I) and 28 semaglutide trial updates. Second run: 0 new, `sendDigest` false. With watch terms cefdinir and cefadroxil: 45 recalls, 11 watched matches, 1 adverse-event spike. Validator: PASS.
