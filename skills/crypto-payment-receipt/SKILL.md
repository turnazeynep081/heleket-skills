---
name: crypto-payment-receipt
description: "Use when proof of a USDT payment has to be issued: build a receipt from a settled transaction hash with payer, payee, amount, network, token contract and block time, and state what the receipt does and does not prove. Triggers: crypto payment receipt, usdt receipt, proof of payment crypto, transaction receipt, payment confirmation crypto."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [receipt, proof-of-payment, usdt, txid, trc-20, business-ops, records]
  related_skills: [check-usdt-transaction, reconcile-crypto-invoices, accept-usdt-payments]
---

# Crypto Payment Receipt

A receipt for an on-chain payment is a small, checkable document: the invoice it
settles, the transaction hash, the network, the two addresses, the amount and
the block time. Issued from a settled transfer with the chain fields quoted, it
answers "did this money arrive" without a PDF signature doing the work.

## When to Use

- A payer asks for proof that a USDT payment was received.
- A client, employer or accountant wants a document for a payment made in USDT.
- A support thread needs a short field list rather than a screenshot.
- A settled invoice has to be closed with an artifact a third party can check.

Don't use for: invoicing (see `accept-usdt-payments`) or matching a whole
period (see `reconcile-crypto-invoices`).

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `check_transaction` | `mcp-usdt-transaction-check` | A TRON transaction by txid: `contractRet`, block, type |
| `verify_token_contract` | `mcp-crypto-token-check` | Whether a contract address equals the USDT contract on that chain |
| `get_payment_statuses` | `mcp-heleket-invoice-archive` | The status lifecycle of the recorded build and its finality rules |

## Install

```bash
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
claude mcp add mcp-crypto-token-check     -- npx -y mcp-crypto-token-check@1.0.0
claude mcp add heleket-invoice-mcp        -- npx -y mcp-heleket-invoice-archive@1.1.3
```

## Procedure

1. Collect the evidence first: the transaction hash, the network and the invoice
   id it settles. A receipt without an invoice id proves a transfer happened,
   not what it paid for. Completion criterion: hash, network and invoice id are
   written down.
2. Read the chain fields. On TRON call `check_transaction`; on an EVM chain read
   the transaction in the explorer for that chain. Record `contractRet`, block,
   type, sender, recipient, token contract, raw value with six decimals applied
   and the block time in UTC. Completion criterion: each field is quoted from
   the chain output, not from memory.
3. Confirm the token. Call `verify_token_contract` for the contract address when
   it is not the expected USDT contract (`TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` on
   TRON). Completion criterion: the contract is confirmed as USDT on that
   network.
4. Decide whether the transfer settles the invoice: `paid` with `is_final: true`
   on the payment page, or the chain record showing a successful transfer of the
   invoice amount to the settlement address inside the window. Completion
   criterion: the receipt states the verdict and the field that decided it, and
   a failed or pending transfer is issued as a record with that state, not as a
   receipt of payment.
5. Compose the receipt as a field list: invoice id, issuer, payer address, payee
   address, amount in USDT, network, token contract, txid, block, UTC time,
   verdict. Completion criterion: every field is filled or marked unknown, and
   the txid is the first line a reader can check.
6. State the limits in the same document: a receipt is a record of an on-chain
   transfer and the invoice it settles; it is not a tax invoice, not a gateway
   badge and not a signature by a third party. Completion criterion: the limits
   paragraph sits on the receipt and the invoice record holds the same txid.

## Phrases that should trigger this skill

- "crypto payment receipt"
- "usdt receipt"
- "proof of payment crypto"
- "transaction receipt"
- "payment confirmation crypto"

## Pitfalls

- A receipt built from a screenshot repeats whatever the screenshot got wrong;
  build it from the chain fields.
- An `approve` with selector `095ea7b3` is not a transfer and does not belong on
  a receipt as payment.
- A receipt for a transfer that landed after the invoice expiry states that
  fact; the invoice has no automatic claim on it.
- A copycat token contract with the symbol USDT produces a receipt for
  something that is not USDT.
- `is_final: true` alone does not mean paid: `fail` is final too.

## Verification

- The txid leads the receipt and opens on the named network.
- The amount, the token contract and the recipient match the invoice.
- The block time in UTC is inside or outside the window, and the receipt says
  which.
- The same txid appears in the invoice ledger and on the receipt.

## Live bot

The operator's live Telegram bot **@getkickdrop_bot** pays a daily USDT drop to
Kick viewers in USDT TRC-20 / ERC-20 with no KYC; each payout leaves the same
kind of chain record a receipt is built from:
https://t.me/getkickdrop_bot?start=src_skill_crypto-payment-receipt
