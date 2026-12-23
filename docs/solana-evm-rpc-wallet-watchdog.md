# Solana / EVM RPC and Wallet Watchdog

Catches RPC outages and wallet anomalies on Solana and EVM chains (Ethereum, Base, and any EVM chain you add) before they cost money. Built for teams running treasuries, payout bots or AI agents.

Uses core n8n nodes and public RPC endpoints only. No community nodes, no paid APIs. Telegram is optional and needs credentials.

File: `solana-evm-rpc-wallet-watchdog.json`

## What it does

Every 15 minutes, and whenever you run it manually:

- Checks each chain's RPC endpoints in priority order: reachability, failover to a backup, slow responses (`slow_rpc_ms`), wrong chain ID, stalled head (`stalled_after_seconds`) and old blocks (`max_head_age_seconds`).
- Reads each watched wallet's native balance and configured token balances (for example USDC on Base).
- Compares with the previous run and flags balance drops above `balance_drop_alert_pct` (or a per-wallet `balanceDropAlertPct`), balances under a configured minimum, bursts of outgoing transactions (EVM nonce growth above `evm_outgoing_tx_burst`, Solana signatures above `solana_signature_burst`), and rolling 24-hour outflow above a spend cap.
- Outputs a JSON health report.
- Alerts only when the set of problems changes, persists past `realert_after_minutes`, or clears (recovery notice, if `send_recovery_notice` is true). Sends to Slack, Discord, a generic HTTPS webhook, and Telegram if enabled.

The first run saves a baseline; change detection starts on the second run. Placeholder addresses such as `YOUR_BASE_TREASURY_ADDRESS` are skipped.

## Setup

1. Import the workflow.
2. Open **Watchdog Settings**.
   - In `wallets_json`, replace every `YOUR_` placeholder with your wallet address. Adjust labels, tokens, thresholds and spend caps.
   - In `chains_json`, put your own RPC provider first for production; public endpoints are rate limited.
3. Optional alerts: fill `slack_alert_webhook_url`, `discord_alert_webhook_url` and/or `generic_alert_webhook_url` (HTTPS only). For Telegram, enable the disabled **Send Telegram Alert** node, connect Telegram credentials and set `telegram_chat_id`.
4. Run manually once to save the baseline, then activate (in n8n 2.x, publish).

## Customization

- Add chains by appending to `chains_json` with `type` `evm` or `solana`.
- Change the interval on the **Every 15 Minutes** trigger.
- Tune thresholds: `balance_drop_alert_pct`, burst limits, `slow_rpc_ms`, `realert_after_minutes`.

## Limitations

- Balance-drop and spend-cap detection compare balances between runs. It is a monitoring signal, not a full transaction ledger.
- It reads public chain data only. It never holds keys or signs transactions.
- Alert webhook URLs are secrets. Clear them before sharing or exporting the workflow.

## Local test results (n8n 2.49.9)

All three configured chains healthy (one public fallback returned an error and was correctly treated as a fallback). Real public wallets and USDC balances read correctly. Simulated prior balances produced balance-drop, EVM transaction-burst and Solana signature-burst issues, and the next run sent a recovery notice. Dead primary RPC produced a failover issue; all RPCs dead produced `rpc_all_down`; wrong chain ID, minimum balance, spend cap and unknown chain were detected. Validator: PASS.
