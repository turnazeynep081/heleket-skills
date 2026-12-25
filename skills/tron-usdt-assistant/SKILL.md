---
name: tron-usdt-assistant
description: "Use when a TRON wallet has to be read: TRC20 USDT balances, account resources, a transaction by txid, and what a transfer will cost in bandwidth and energy."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [tron, trc20, usdt, balances, fees, resources, transaction-check, mcp]
  related_skills: [crypto-invoice-manager, usdt-wallet-safety, crypto-payment-planner]
---

# TRON USDT Assistant

Read a TRON account and answer the three questions people actually ask: how
much USDT and TRX does it hold, did this transaction go through, and what will
the transfer cost. Three local MCP tools, no API key — TRON reads use the public
TronGrid endpoint.

## When to Use

- "What is the USDT balance of this TRC20 address?"
- "Did this TRON transaction confirm?"
- "How much TRX do I need to send USDT?"
- A TRON account shows zero and the reason is that it was never activated.
- A payout has to be sized after the network fee is known.

Don't use for: TRON staking strategy, energy-market trading, or anything needing
a signed transaction — these tools read, they do not broadcast.

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `get_tron_balance` | `mcp-tron-usdt-tools` | TRX balance and TRC20 token balances for an account |
| `check_transaction` | `mcp-usdt-transaction-check` | A transaction by txid: `contractRet`, block, type |
| `estimate_fee` | `mcp-crypto-fee-calculator` | The network fee estimate for a USDT / TRX transfer on a chain |

## Install

```bash
claude mcp add mcp-tron-usdt-tools        -- npx -y mcp-tron-usdt-tools@1.0.0
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
claude mcp add mcp-crypto-fee-calculator  -- npx -y mcp-crypto-fee-calculator@1.0.0
```

## Procedure

1. **Normalise the address.** TRON addresses are base58check and start with `T`.
   Completion criterion: the address you pass is a 34-character `T...` address;
   a `0x` address is an EVM form and needs its hex-to-base58 conversion first.
2. **Read the account.** Call `get_tron_balance`. Completion criterion: the
   response carries the TRX balance and the TRC20 list. Two facts to keep
   separate: an account that was never activated, and an activated account with
   a zero USDT balance.
3. **Check the spendable side, not just the USDT.** TRC20 transfers cost
   bandwidth and energy. An account holding USDT but no TRX and no staked
   resources cannot move it. Completion criterion: the TRX balance and resource
   position are both read before promising a transfer.
4. **Price the transfer.** Call `estimate_fee` for USDT on TRON. Completion
   criterion: the estimate is quoted as a range or as fee plus the resource that
   covers it, so the payer knows whether to hold TRX or stake.
5. **Check any txid you were given.** Call `check_transaction` with the txid.
   Completion criterion: `contractRet` and the block are reported; a pending or
   unknown txid is a fact to state, not to smooth over.
6. **Answer with the numbers attached.** Balance, fee estimate and transaction
   outcome each cite the tool that produced them. Completion criterion: no
   figure in your answer was computed by hand.

## TRON facts worth keeping straight

- Bandwidth is consumed per transaction; energy covers contract execution.
  Delegated or staked resources change the cost, not the amount transferred.
- The USDT TRC20 contract is fixed per network. If a token claims to be USDT,
  confirm the contract address rather than the symbol.
- A TRON transaction has a `contractRet`; success there is the chain-level
  outcome, not the business outcome.

## Phrases that should trigger this skill

- "check my TRON wallet balance"
- "how much USDT is in this TRC20 address"
- "did this TRON transaction go through"
- "how much TRX to send USDT"
- "estimate the TRON network fee"
- "is this TRC20 account activated"
- "TRON energy cost for a USDT transfer"
- "look up this TronScan hash"

## Pitfalls

- USDT balance is not spendable USDT without TRX or staked resources for the fee.
- A never-activated TRON account returns nothing until it is funded — that is
  not an RPC failure.
- The fee estimate depends on whether the sender has energy. Quote the resource
  assumption next to the number.
- A txid that returns no result is not a failed transaction; it may be
  unconfirmed, mistyped, or from another chain.
- Do not paginate TRC20 lists by hand; read exactly what the tool returned.

## Verification

- Every number in your reply traces to one tool call.
- The address family was checked before the balance lookup (`T...` = TRON).
- The transaction outcome quotes `contractRet` verbatim.
- The fee answer names the resource assumption it was estimated under.

## Links

- The whole MCP suite in one list: https://github.com/turnazeynep081/crypto-mcp-list
- TRON tools: https://github.com/turnazeynep081/mcp-tron-usdt-tools
- Transaction check: https://github.com/turnazeynep081/mcp-usdt-transaction-check
- Fee calculator: https://github.com/turnazeynep081/mcp-crypto-fee-calculator

## Live bot

The operator's Telegram bot **@getkickdrop_bot** runs on the same USDT stack: a
daily drop for Kick viewers (USDT TRC-20 / ERC-20, no KYC) and a free wallet
check — https://t.me/getkickdrop_bot?start=src_skill_tron-usdt-assistant
