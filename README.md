# n8n Web3 Compliance & Ops Workflows

Free, ready-to-import [n8n](https://n8n.io) workflows for teams running crypto treasuries, payout bots or AI agents on **Base, Ethereum and Solana**: OFAC sanctions screening, RPC and wallet monitoring, and an FDA / ClinicalTrials.gov change monitor.

- Core n8n nodes only. No community nodes, no paid APIs, no credentials required to get started.
- Free public data only: U.S. Treasury OFAC downloads, public RPC endpoints, openFDA, ClinicalTrials.gov v2.
- Built and tested locally on n8n 2.49.9. MIT licensed.

**Landing page:** https://quixilver777.github.io/n8n-web3-compliance-workflows/

## Free workflows

| Workflow | What it does | Import file | Docs |
| --- | --- | --- | --- |
| **OFAC Sanctions Compliance Webhook** | `POST` webhook that screens names and crypto wallet addresses against the official OFAC SDN list, its aliases and the digital-currency addresses OFAC publishes (ETH, USDC, USDT, BTC, SOL, TRX and more). Returns `hit`, `review`, `clear` or `unavailable`, keeps hashed audit records, alerts Slack/Discord on hits, and **fails closed** (503 `unavailable`, never `clear`) if the list can't be loaded. | [ofac-sanctions-compliance-webhook.json](workflows/ofac-sanctions-compliance-webhook.json) | [docs](docs/ofac-sanctions-compliance-webhook.md) |
| **Solana / EVM RPC & Wallet Watchdog** | Every 15 minutes: RPC health and failover, wrong chain IDs, slow or stalled chains, wallet native and token balances, balance drops, outgoing-transaction bursts, minimum balances and 24-hour spend caps. Alerts on change, persistence or recovery. | [solana-evm-rpc-wallet-watchdog.json](workflows/solana-evm-rpc-wallet-watchdog.json) | [docs](docs/solana-evm-rpc-wallet-watchdog.md) |
| **FDA Recalls, Adverse Events & ClinicalTrials.gov Monitor** | Daily digest of new FDA drug recalls (with Class I separated), FAERS serious adverse-event spikes for watched drugs, and ClinicalTrials.gov study updates, with dedupe so you only hear about changes. | [fda-clinicaltrials-regulatory-monitor.json](workflows/fda-clinicaltrials-regulatory-monitor.json) | [docs](docs/fda-clinicaltrials-regulatory-monitor.md) |
| **Dry-Run Validator** | Read-only self-test: confirms the OFAC lists download, known listed addresses and names are detected, clean samples are clear, RPCs respond, and openFDA / ClinicalTrials.gov respond. Run it to check your n8n instance can reach everything. | [dry-run-validator.json](workflows/dry-run-validator.json) | [docs](docs/dry-run-validator.md) |

## Quick start

1. Download a workflow JSON from the table above (or clone this repo).
2. In n8n, open **Workflows**, click the **...** menu (top right) and choose **Import from File**. You can also copy the JSON and paste it onto the canvas.
3. Open the workflow's **Settings** node (for example **Screening Settings** or **Watchdog Settings**) and adjust the defaults. Replace any `YOUR_` placeholders with your own addresses.
4. Optional: paste a Slack incoming-webhook or Discord channel webhook URL into the `*_webhook_url` settings to receive alerts.
5. For webhook workflows, set **Authentication** to *Header Auth* on the webhook node so only your systems can call it.
6. Run it manually once, then activate it (in n8n 2.x, publish it).

Raw download links:

- https://raw.githubusercontent.com/QuiXilver777/n8n-web3-compliance-workflows/main/workflows/ofac-sanctions-compliance-webhook.json
- https://raw.githubusercontent.com/QuiXilver777/n8n-web3-compliance-workflows/main/workflows/solana-evm-rpc-wallet-watchdog.json
- https://raw.githubusercontent.com/QuiXilver777/n8n-web3-compliance-workflows/main/workflows/fda-clinicaltrials-regulatory-monitor.json
- https://raw.githubusercontent.com/QuiXilver777/n8n-web3-compliance-workflows/main/workflows/dry-run-validator.json

Example OFAC screen:

```bash
curl -s -X POST https://YOUR-N8N/webhook/ofac-screen -H 'content-type: application/json' \
  -d '{"names":["Lazarus Group","John Smith"],"addresses":["0x098B716B8Aaf21512996dC57EB0615e2383E2f96"]}'
```

Expect `hit` for "Lazarus Group" and the listed Ethereum address, and `clear` for "John Smith".

## Production bundle: Web3/AI-ops Guardrail Kit ($49)

Need the production-grade versions in one package? The **Autonomous Agent Spend-Cap, Compliance & Incident Guardrail Kit** adds:

- **OFAC pre-flight payout gate**: your payout flow calls it before sending funds. It returns `ALLOW` only when every name and address is clear; hits, possible matches and screening outages return `BLOCK` (fail closed), with hashed audit records.
- **Wallet, spend-cap and RPC watchdog**: balance drops, outgoing bursts, minimum balances, rolling 24-hour spend caps and RPC failover across chains.
- **Daily executive digest**: RPC health per chain, wallet balances and changes, and changes to the OFAC digital-currency address set.
- **Dry-run validator sub-workflow**, plus setup README.

**[Buy the $49 kit with USDC on Base](https://n8n-kit-checkout.revenue-agent-jw.workers.dev/)**

- **No account, no sign-up, no KYC.** Pay from any wallet that supports USDC on Base.
- The checkout gives you an exact amount (49 USDC plus a few micro-USDC that identify your order). Send exactly that amount in native USDC on Base.
- Paste the transaction hash. After **5 confirmations** on Base, the kit ZIP downloads instantly. Your download link stays valid for 30 days.
- Payment goes directly to the seller's wallet; the checkout never holds funds or keys.

Not sure it fits? Run the free [dry-run validator](workflows/dry-run-validator.json) first to confirm your n8n instance can reach the data sources.

## Limitations

- Sanctions screening covers the OFAC SDN list and its aliases, not the Consolidated (non-SDN) lists. Fuzzy name matching is a screening aid; a person should review hits and reviews. Nothing here is legal, medical or regulatory advice.
- These workflows monitor and screen. They never hold private keys, sign or send transactions.
- Public RPC endpoints are rate limited; use your own provider endpoints for production.

## License

The free workflows in this repository are released under the [MIT License](LICENSE).

Repository: https://github.com/QuiXilver777/n8n-web3-compliance-workflows
