---
name: crypto-invoice-manager
description: "Use when a crypto invoice has to be issued, then matched to the payment that settles it: generate a USDT invoice link, read the payment-status vocabulary, and verify the TRON transaction by txid."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [usdt, invoice, payment-link, transaction-check, trc-20, heleket, mcp]
  related_skills: [usdt-wallet-safety, tron-usdt-assistant, crypto-payment-planner]
---

# Crypto Invoice Manager

Issue a USDT invoice, hand over the link, and close the loop by checking the
blockchain transaction that claims to have paid it. Three local MCP tools, no
account and no API key: `generate_invoice`, `create_invoice`, `check_transaction`.

## When to Use

- The user needs a payable USDT link for an amount, with no merchant account.
- A payer says "I paid" and the payment has to be verified by txid.
- A payout or billing record needs the invoice, the txid and the final status
  stored together.
- A handler has to decide whether to fulfil, hold or wait.

Don't use for: recurring subscriptions with stored merchant objects, fiat
settlement, or refunding on-chain without a settlement record to refund against.

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `generate_invoice` | `mcp-usdt-invoice` | A ready USDT invoice link for a network and amount, with amount and expiry validation |
| `create_invoice` | `mcp-heleket-invoice-archive` (repo `heleket-invoice-mcp`) | `https://heleket-invoice-archive.net/?<token>` where the token is `base64url("amount|expiresAt")`, expiry four hours out, 1 to 50 000 USDT, two decimals |
| `get_payment_statuses` | `mcp-heleket-invoice-archive` | The status lifecycle of the recorded build and its finality rules |
| `check_transaction` | `mcp-usdt-transaction-check` | A TRON transaction by txid: `contractRet`, block, type |

## Install

```bash
claude mcp add mcp-usdt-invoice           -- npx -y mcp-usdt-invoice@1.0.0
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
claude mcp add heleket-invoice-mcp        -- npx -y mcp-heleket-invoice-archive@1.1.3
```

The third server is the repository `heleket-invoice-mcp`; its npm package is
named `mcp-heleket-invoice-archive`.

## Procedure

1. **Fix the invoice inputs.** Amount, network and a reference of your own
   (order id). Amount: at least 1.00 and at most 50 000.00, at most two decimal
   places for the Heleket link scheme. Completion criterion: all three written
   down before a link exists, because the token carries only the amount and the
   expiry.
2. **Generate the link.** Call `generate_invoice` for a generic USDT invoice, or
   `create_invoice` for the Heleket-scheme link. Completion criterion: a link
   whose amount parses back to the amount you fixed, and an expiry in the future.
3. **Hand it over for the phone that will pay.** Payment links are opened on the
   device holding the wallet; a desktop browser needs an extension and adds
   friction. Completion criterion: the payer confirms the page shows the amount
   and the network.
4. **Read the status vocabulary before acting on it.** Call
   `get_payment_statuses` when the status is unclear. `paid` with
   `is_final: true` is the only fulfilment trigger. `is_final: true` alone means
   the process ended, not that it succeeded: a final `fail` ships nothing.
   `wrong_amount_waiting` waits for a correcting transfer, a refund of the
   difference, or a cancellation — none of them happens on its own.
5. **Verify the blockchain side.** Given a txid, call `check_transaction`.
   Completion criterion: the returned `contractRet` and block confirm the
   transfer; a missing txid proves neither success nor failure.
6. **Match amount, network and recipient.** The txid must pay the invoice amount
   on the invoice network to the settlement address. A transaction that succeeds
   on chain but pays a different address settles nothing.
7. **Record the triple.** Store token, order id and txid with the final status
   line, so a late or short payment can be matched by hand later. Completion
   criterion: one row per invoice, the three identifiers in it.

## Status vocabulary

`wait`, `process`, `check`, `wrong_amount_waiting`, `paid`, `fail`, `cancel`,
`system_fail`. Fulfilment on `paid` with `is_final: true` only. Everything else
is parked, including the two final states `fail` and `cancel`.

## Phrases that should trigger this skill

- "create a USDT invoice"
- "send me a crypto payment link"
- "generate an invoice for 50 USDT"
- "did this USDT payment arrive"
- "verify this transaction hash"
- "the customer says they paid"
- "check if this invoice is paid"
- "crypto invoice without KYC"

## Pitfalls

- The invoice token carries no network, no order id and no callback. Lose them
  and the invoice cannot be reconciled.
- Two decimal places is a hard rule for the Heleket scheme: `50.555` is rejected.
- A payment that arrives after expiry still reaches a blockchain address, but the
  invoice has no claim on it. Recovery is manual, by txid.
- Do not resend funds to details from an expired invoice — the address may have
  been reissued.
- A `contractRet` of success is the TRON-level outcome of the transaction; it
  does not by itself mean the invoice amount reached the invoice address.

## Verification

- Decode the link token and compare amount and expiry against your inputs.
- `check_transaction` output names the txid you were given, not a similar one.
- Your fulfilment answer quotes the status line, e.g. `paid` + `is_final: true`.
- The stored record holds token, order id, txid and status together.

## Links

- The whole MCP suite in one list: https://github.com/turnazeynep081/crypto-mcp-list
- Invoice MCP: https://github.com/turnazeynep081/mcp-usdt-invoice
- Transaction check: https://github.com/turnazeynep081/mcp-usdt-transaction-check
- Heleket invoice MCP: https://github.com/turnazeynep081/heleket-invoice-mcp
- Invoice scheme and statuses: https://github.com/turnazeynep081/heleket-invoice

## Live bot

The operator's Telegram bot **@getkickdrop_bot** hands out ready invoice links
and runs a daily USDT drop for Kick viewers (USDT TRC-20 / ERC-20, no KYC) —
https://t.me/getkickdrop_bot?start=src_skill_crypto-invoice-manager
