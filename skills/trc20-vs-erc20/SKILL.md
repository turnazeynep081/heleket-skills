---
name: trc20-vs-erc20
description: "Use when a USDT transfer has to be routed on the right network — TRC-20 vs ERC-20: compare the fee reality, check that sender and receiver mean the same chain, and learn what a wrong-network transfer actually costs to recover."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [trc20, erc20, usdt, networks, fees, tron, ethereum, address-validation]
  related_skills: [crypto-payment-planner, usdt-wallet-safety, tron-usdt-assistant]
---

# TRC-20 vs ERC-20 for USDT

USDT exists on several networks, and the two that matter for small transfers are
TRC-20 (TRON) and ERC-20 (Ethereum). The fee gap between them is wide, and a
receiver on the wrong network is the classic loss. Four local MCP tools, no API
key: `estimate_fee`, `validate_address`, `check_transaction`, `get_tron_balance`.

## When to Use

- "TRC-20 vs ERC-20" is the question before a USDT transfer is routed.
- "Which USDT network should I use?"
- "How much will I lose in fees on TRON vs an EVM chain?"
- A USDT transfer has not arrived and the network is the suspect.
- Sender and receiver might not mean the same chain, and nobody has checked.

Don't use for: building a payment URI or an invoice (the planner skill does
that), or for networks outside TRON and Ethereum.

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `estimate_fee` | `mcp-crypto-fee-calculator` | Network fee estimate for a USDT / TRX transfer on a chain |
| `validate_address` | `mcp-usdt-address-validator` | Format verdict per network: TRON base58check, EVM `0x`, Solana base58 |
| `check_transaction` | `mcp-usdt-transaction-check` | A TRON transaction by txid: `contractRet`, block, type |
| `get_tron_balance` | `mcp-tron-usdt-tools` | TRX balance and TRC20 token balances for an account |

## Install

```bash
claude mcp add mcp-crypto-fee-calculator  -- npx -y mcp-crypto-fee-calculator@1.0.0
claude mcp add mcp-usdt-address-validator -- npx -y mcp-usdt-address-validator@1.0.0
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
claude mcp add mcp-tron-usdt-tools        -- npx -y mcp-tron-usdt-tools@1.0.0
```

## Procedure

1. **Name both endpoints' intended network.** Before any figure is quoted, the
   sending network and the receiving deposit network are stated out loud.
   Completion criterion: both networks named, and a mismatch already on the
   table before any fee is discussed.
2. **Validate both addresses.** Call `validate_address` on each. The formats
   differ per chain and a valid EVM address is not a TRON address. Completion
   criterion: a format verdict for every address, on the network it claims.
3. **Estimate the fee on the candidate chain.** Call `estimate_fee` on the
   network both sides can use. On TRON a USDT transfer consumes
   bandwidth/energy — nearly free when the sender holds or rents resources, a
   few USDT in TRX-equivalent when it does not; on Ethereum gas is paid in ETH
   and swings with block demand, often an order of magnitude above TRON.
   Completion criterion: one fee figure, with the resource or gas assumption
   under it.
4. **Check the sender's TRON resources before declaring the transfer cheap.**
   Call `get_tron_balance`. A low TRX balance turns a free-looking transfer into
   a stuck one. Completion criterion: the TRX balance and the fee figure agree
   that the send can actually go out.
5. **When a transfer went missing, find it first.** Call `check_transaction`
   with the txid: it tells whether the transfer landed on TRON at all.
   Completion criterion: a verdict — confirmed on TRON, still pending, or
   nowhere on the chain.
6. **State the recovery path for a wrong-network send honestly.** Same wallet,
   different chain, often a manual export/import; some custodial services never
   credit it at all. Completion criterion: the recovery path named for the
   receiver's custody, and 'the money is lost' said only when custody says so.

## Phrases that should trigger this skill

- "trc20 vs erc20"
- "which usdt network should I use"
- "usdt transfer fee trc20 or erc20"
- "sent usdt on the wrong network"
- "trc20 vs erc20 fees"
- "is trc20 cheaper than erc20"
- "wrong network usdt transfer"
- "cheapest way to send usdt"

## Pitfalls

- 'Cheaper' is only half the question — the receiver's deposit network decides.
- An exchange deposit address is network-specific, and crediting a wrong-network
  deposit is at the exchange's mercy.
- Fee comparisons without the receiver constraint are noise.
- A T-prefix address does not make the receiver TRC-20-capable by itself —
  custodial services differ.

## Verification

- Every fee figure came from one `estimate_fee` call, with its assumption.
- Both addresses passed `validate_address` on the network the transfer uses.
- Any 'it did not arrive' claim cites `check_transaction` output or the
  receiver's custody, not a guess.
- The recovery path names the wallet or service that holds the funds.

## Links

- The whole MCP suite in one list: https://github.com/turnazeynep081/crypto-mcp-list
- Fee calculator: https://github.com/turnazeynep081/mcp-crypto-fee-calculator
- Address validator: https://github.com/turnazeynep081/mcp-usdt-address-validator
- Transaction check: https://github.com/turnazeynep081/mcp-usdt-transaction-check
- TRON tools: https://github.com/turnazeynep081/mcp-tron-usdt-tools
- Sibling skill: crypto-payment-planner — plans the whole payment end to end

## Live bot

The operator's Telegram bot **@getkickdrop_bot** runs a daily drop for Kick
viewers and pays out on both USDT TRC-20 / ERC-20 —
https://t.me/getkickdrop_bot?start=src_skill_trc20-vs-erc20
