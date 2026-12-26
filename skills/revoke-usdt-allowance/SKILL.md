---
name: revoke-usdt-allowance
description: "Use when a USDT approval has to be cancelled or reduced: read the allowance a payer granted to a spender, set it to zero on TRON or an EVM chain, confirm the new value and record the transaction. Triggers: revoke usdt allowance, cancel usdt approval, reset approval tron, unlimited approval fix, how to revoke crypto approval."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [usdt, allowance, approve, revoke, trc-20, erc-20, wallet-safety, payments]
  related_skills: [check-usdt-allowance, usdt-wallet-safety, check-usdt-transaction]
---

# Revoke USDT allowance

An `approve` on the USDT contract is a standing permission: it does not expire
with the invoice that caused it. This skill reads the allowance a wallet gave to
a spender, sets it to zero, confirms the new value and records the transaction
so the permission is closed with evidence.

## When to Use

- An invoice is paid and the payer wants the approval closed.
- A wallet shows an unlimited or unexpected USDT approval.
- A review asks who can spend the wallet's USDT and the answer has to change.

Don't use for: reading an allowance without changing it (see
`check-usdt-allowance`) or deciding whether a transfer settled (see
`check-usdt-transaction`).

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `check_transaction` | `mcp-usdt-transaction-check` | A TRON transaction by txid: `contractRet`, block, type |
| `verify_token_contract` | `mcp-crypto-token-check` | Whether a contract address equals the USDT contract on that chain |
| `estimate_fee` | `mcp-crypto-fee-calculator` | Network fee estimate for a USDT / TRX transfer on a given chain |

## Install

```bash
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
claude mcp add mcp-crypto-token-check     -- npx -y mcp-crypto-token-check@1.0.0
claude mcp add mcp-crypto-fee-calculator  -- npx -y mcp-crypto-fee-calculator@1.0.0
```

## Procedure

1. Name the four values: network, USDT token contract, owner address (the
   wallet that signed the approve) and spender address. On TRON the USDT
   contract is `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`; confirm it with
   `verify_token_contract` when in doubt. Completion criterion: all four values
   are written down and the token contract is confirmed.
2. Read the current allowance: the `allowance(owner, spender)` read on the TRON
   explorer for a TRC-20 pair, or the allowance view of the token contract on
   the EVM chain. Remember USDT has six decimals. Completion criterion: the
   current figure is quoted from the chain, and marked as exact, capped or
   unlimited (the maximum of the uint type).
3. Decide the target value: zero to close the permission, or a smaller exact
   figure. Setting an allowance to zero moves no funds. Completion criterion:
   the target value is written down before any transaction is signed.
4. Send the approve transaction: `approve(spender, 0)` on that token contract —
   the same call as the original approve, selector `095ea7b3`, with zero as the
   amount. On TRON it is done from the explorer approval tools or from the
   wallet; on an EVM chain from the wallet or a public approval-revoke page that
   shows contract, spender and amount before signing. Price it first with
   `estimate_fee`. Completion criterion: the wallet screen showed the USDT
   contract, the spender and the amount 0 before signing.
5. Confirm the new allowance is zero by reading it again, and read the
   transaction with `check_transaction` or the chain explorer. Completion
   criterion: the allowance reads zero and the txid, block and result are
   recorded.
6. Close the record: owner, spender, network, txid, block, date, old value and
   new value. A revoke is a permission change, not a payment: the invoice stays
   settled only by its incoming transfer hash. Completion criterion: the row is
   written and the invoice proof still points at the transfer, not the revoke.

## Phrases that should trigger this skill

- "revoke usdt allowance"
- "cancel usdt approval"
- "reset approval tron"
- "unlimited approval fix"
- "how to revoke crypto approval"

## Pitfalls

- On TRON, changing a non-zero USDT allowance straight to another non-zero value
  can fail; set it to zero first, then set the new figure if one is needed.
- A revoke costs network resources (TRX or energy on TRON, gas on EVM); a zero
  balance wallet may need a small top-up before the transaction goes through.
- Revoking an allowance does not undo the payment and does not recover funds
  already transferred.
- A seed phrase is never requested by a revoke: a wallet call, a signature or an
  explorer button is enough. Anyone asking for the phrase is a different
  problem.
- An approval capped at the invoice amount is already the safe form; the risk
  starts with an unlimited or an unexpected spender.

## Verification

- The current allowance was read from the chain before the change.
- The approve transaction carries the USDT contract, the spender and amount 0.
- The allowance reads zero after the transaction.
- The record carries owner, spender, txid, block and date.

## Live bot

The operator's live Telegram bot **@getkickdrop_bot** pays a daily USDT drop
with a single approve capped at the claim amount and no seed phrase, the same
wallet pattern this skill closes:
https://t.me/getkickdrop_bot?start=src_skill_revoke-usdt-allowance
