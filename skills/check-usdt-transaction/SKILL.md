---
name: check-usdt-transaction
description: "Use when a USDT transfer has to be checked against the blockchain: verify a transaction hash on TRON or an EVM chain, read contractRet, block and type, and decide whether the transfer settles an invoice. Triggers: check usdt transaction, usdt transaction hash, verify usdt payment, did my usdt arrive, trc20 transaction status, usdt txid check."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [usdt, transaction, trc-20, txid, verification, settlement, tron]
  related_skills: [crypto-invoice-manager, accept-usdt-payments, trc20-vs-erc20]
---

# Check a USDT Transaction

A payment claim becomes a fact only when the transaction hash is read on the
chain that carried it. This skill turns a txid into a verdict: settled, pending,
failed, wrong token or wrong network, with the fields quoted from the chain
rather than from a screenshot.

## When to Use

- A payer says "I paid" and the receipt has to be verified by txid.
- A payment is pending, late or short and the status vocabulary is unclear.
- An invoice needs the one state that authorises fulfilment.
- A handler has to decide between fulfil, hold and wait.

Don't use for: broadcasting a transaction, reading exchange books, or pricing a
payment (see `crypto-payment-planner`).

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `check_transaction` | `mcp-usdt-transaction-check` | A TRON transaction by txid: `contractRet`, block, type |
| `get_payment_statuses` | `mcp-heleket-invoice-archive` | The status lifecycle of the recorded build and its finality rules |
| `verify_token_contract` | `mcp-crypto-token-check` | Whether a contract address equals the USDT contract on that chain |

## Install

```bash
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
claude mcp add heleket-invoice-mcp        -- npx -y mcp-heleket-invoice-archive@1.1.3
claude mcp add mcp-crypto-token-check     -- npx -y mcp-crypto-token-check@1.0.0
```

## Procedure

1. Identify the network and the hash. A transaction hash is 64 hex characters;
   the network comes from the invoice or from the address form (TRON base58check
   `T...` versus EVM `0x...`). Completion criterion: network and txid are both
   written down before anything is read.
2. Read the chain record. Call `check_transaction` on TRON; on an EVM chain open
   the transaction in the explorer for that chain. Completion criterion:
   `contractRet`, block and type are quoted from the tool or the explorer.
3. Read the transfer itself: token contract, amount, sender, recipient. On TRON
   the USDT contract is `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`; call
   `verify_token_contract` when the contract is not the one you expect. USDT has
   six decimals, so 1 000 000 raw units is 1.00 USDT. Completion criterion: the
   contract, the amount and the recipient address are all matched.
4. Match against the invoice: amount, network, payee address and time inside the
   window. An invoice link carries a four-hour window; a transfer that lands
   later still reaches an address but the invoice has no claim on it. Completion
   criterion: each of the four fields is listed as matched or mismatched, and a
   transfer after the window is marked late rather than matched.
5. Classify the row. Settled: `paid` with `is_final: true` and the chain record
   matching. Pending: no block yet. Failed: `contractRet` not successful.
   Wrong token: a copycat contract. Wrong network: the funds are on a chain
   the invoice did not name. Completion criterion: one class is chosen and the
   field that decided it is named.
6. Record the verdict with the txid, the block and the class in the invoice
   ledger. Completion criterion: the ledger row holds the txid and the quoted
   fields, not a summary sentence.

## Phrases that should trigger this skill

- "check usdt transaction"
- "usdt transaction hash"
- "verify usdt payment"
- "did my usdt arrive"
- "trc20 transaction status"
- "usdt txid check"

## Pitfalls

- A screenshot, an approval or a success screen on its own is not payment
  evidence; the incoming transfer is.
- An `approve` with selector `095ea7b3` is not a payment: it is capped at the
  invoice amount and moves nothing until the gateway executes the transfer.
- A token with the symbol USDT and different decimals or a different contract is
  a copycat; compare the contract address.
- `is_final: true` with `fail` ships nothing; `wrong_amount_waiting` waits for a
  correcting transfer and never resolves on its own.
- Anything after the expiry window needs a manual decision by txid.

## Verification

- The txid, network, block and `contractRet` are quoted from the tool output.
- The recipient address equals the settlement address on the invoice.
- The token contract equals the USDT contract on the named network.
- The ledger row carries the txid and the classification.

## Live bot

The operator's live Telegram bot **@getkickdrop_bot** pays its daily drop in
USDT TRC-20 / ERC-20 and every payout is checkable the same way by hash:
https://t.me/getkickdrop_bot?start=src_skill_check-usdt-transaction
