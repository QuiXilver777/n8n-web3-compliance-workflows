# Dry-Run Validator (free)

Read-only self-test that checks whether the data sources and screening logic used by the paid *Autonomous Agent Spend-Cap, Compliance & Incident Guardrail Kit* work from your own n8n instance. It never signs transactions, never sends alerts and stores nothing.

File: `dry-run-validator.json`

## Checks

1. The official OFAC SDN list and alias list download and parse, with entry counts.
2. Known listed crypto addresses (an Ethereum and a Solana address published by OFAC) are detected as hits, and a burn address is clear.
3. A known listed entity name is detected, and an ordinary name is clear.
4. Ethereum, Base and Solana public RPC endpoints respond, with latency.
5. openFDA and ClinicalTrials.gov v2 respond.

## Setup

Import, click **Run Dry-Run Validation**, and read **Validation Report**. Expect overall PASS. It can also be called from another workflow through **Called By Another Workflow**.

Local result (n8n 2.49.9): PASS, all checks passed.
