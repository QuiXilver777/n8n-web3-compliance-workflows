# OFAC Sanctions Compliance Webhook

Screens names and crypto wallet addresses against the official U.S. Treasury OFAC Specially Designated Nationals (SDN) list, including OFAC aliases and the digital-currency addresses OFAC publishes in SDN remarks (ETH, USDC, USDT, BTC, SOL, TRX and others). Built for crypto, payments and AI-agent teams that check counterparties before paying, onboarding or releasing funds.

Uses core n8n nodes and the free official OFAC downloads only. No community nodes, no paid APIs, no credentials.

File: `ofac-sanctions-compliance-webhook.json`

## What it does

1. Accepts `POST /webhook/ofac-screen` with JSON such as `{"names":["Example Ltd"],"addresses":["0x..."],"reference":"payout-123"}`.
2. Validates the request. Invalid requests get HTTP 400 with an example body.
3. Keeps a parsed SDN plus alias index in workflow static data (fresh for `cache_max_age_hours`, default 12), so most calls skip the roughly 7 MB download. If a refresh fails it falls back to a cached copy up to `stale_cache_max_age_hours` (default 72) old.
4. Matches addresses exactly (EVM addresses ignore case). Normalizes names and compares them with every primary name and alias using token-level fuzzy matching: score at or above `hit_threshold` (0.92) is a hit, at or above `review_threshold` (0.84) is a review.
5. Returns JSON with overall `status` of `hit`, `review`, `clear` or `unavailable`, per-item candidates with SDN IDs, sanctions programs and OFAC detail links, and a hashed audit record.
6. Fails closed: if no usable list is available the result is `unavailable` (HTTP 503), never `clear`.
7. Posts hits, reviews and unavailable results to Slack and/or Discord incoming webhooks when configured. Clear results send nothing.
8. Keeps up to `audit_log_max_records` (default 1,000) audit records with SHA-256 IDs in workflow static data.

## Setup

1. Import the workflow into n8n.
2. Open the **Screening Settings** node. The defaults work as-is.
3. Optional alerts: paste a Slack incoming-webhook URL into `slack_alert_webhook_url` and/or a Discord channel webhook URL into `discord_alert_webhook_url`. Leave unused ones empty. URLs must start with `https://`.
4. Protect the webhook: on the **Screening Webhook** node set Authentication to Header Auth, otherwise anyone who finds the URL can screen through your instance.
5. Activate the workflow (in n8n 2.x, publish it), then call the production URL.

## Test

```bash
curl -s -X POST https://YOUR-N8N/webhook/ofac-screen -H 'content-type: application/json' \
  -d '{"names":["Lazarus Group","John Smith"],"addresses":["0x098B716B8Aaf21512996dC57EB0615e2383E2f96"]}'
```

Expect `hit` for "Lazarus Group" and the listed Ethereum address, and `clear` for "John Smith". The first call downloads and indexes the lists (about 10 seconds); later calls use the cache.

## Customization

- `hit_threshold` / `review_threshold`: stricter or looser name matching.
- `max_candidates_per_item`, `max_names_per_request` (25), `max_addresses_per_request` (50).
- `alert_on_review`: set false to alert only on hits and outages.

## Limitations

- Covers the SDN list and its aliases only, not the Consolidated (non-SDN) lists.
- Fuzzy name matching is a screening aid. A person should review hits and reviews. This is not legal advice.
- Workflow static data is written at the end of an execution, so many overlapping calls can race on the audit log.

## Local test results (n8n 2.49.9)

Lazarus Group: hit. John Smith: clear. "Putin": review. Listed Lazarus ETH address (lowercase): hit. Listed Solana address: hit. Burn address: clear. Garantex: hit. Invalid body: HTTP 400. Bad SDN URL with no cache: HTTP 503 `unavailable`. Slack and Discord alerts received for hits and reviews. Validator: PASS.
