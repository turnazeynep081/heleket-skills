---
name: crypto-payment-planner
description: "Use when a crypto payment has to be planned before it is sent: compare network fees, pick the cheaper chain, validate the recipient address and build a wallet-compatible payment link or URI."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [usdt, fees, payment-link, payment-uri, network-comparison, address-validation, mcp]
  related_skills: [crypto-invoice-manager, usdt-wallet-safety, tron-usdt-assistant]
---

# Crypto Payment Planner

Decide how to pay before paying: what each network costs, which address form the
recipient actually gave, and what link or URI to hand to the wallet. Three local
MCP tools, no API key: `estimate_fee`, `validate_address`, `build_payment_uri`.

## When to Use

- "Which network is cheapest for this USDT payment?"
- "How much will I lose in fees on TRON vs an EVM chain?"
- A recipient address has to be validated against the chosen network.
- A payable link or a `tron:` / `ethereum:` URI is needed for a wallet.
- A fee quote has to be shown before the user commits.

Don't use for: broadcasting a transaction, quoting exchange withdrawal fees, or
picking a network by fee alone when the recipient only accepts one.

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `estimate_fee` | `mcp-crypto-fee-calculator` | Network fee estimate for a USDT / TRX transfer on a given chain |
| `validate_address` | `mcp-usdt-address-validator` | Format verdict: TRON base58check, EVM `0x`, Solana base58 |
| `build_payment_uri` | `mcp-crypto-payment-link` | A wallet-compatible payment URI (`tron:` / `ethereum:`) for a USDT transfer |

## Install

```bash
claude mcp add mcp-crypto-fee-calculator  -- npx -y mcp-crypto-fee-calculator@1.0.0
claude mcp add mcp-usdt-address-validator -- npx -y mcp-usdt-address-validator@1.0.0
claude mcp add mcp-crypto-payment-link    -- npx -y mcp-crypto-payment-link@1.0.0
```

## Procedure

1. **Fix amount and candidate networks.** The amount in USDT and the networks
   both sides can use. Completion criterion: a short list, because a network the
   recipient cannot receive on is not a candidate however cheap it is.
2. **Price each candidate.** Call `estimate_fee` once per network. Completion
   criterion: one fee figure per candidate, with the resource or gas assumption
   it was estimated under.
3. **Compare on what arrives, not on the headline fee.** Total cost = fee +
   any conversion or withdrawal charge the payer already knows about. Completion
   criterion: a ranked list, and the cheapest named together with its assumption.
4. **Validate the recipient on the chosen network.** Call `validate_address`
   with the address and that network. Completion criterion: a format verdict for
   the network you are recommending. Re-check after any network switch — the
   cheapest network is useless if the address form does not match it.
5. **Check that the amount survives the fee.** On a small payment the fee can be
   a large share of the value. Completion criterion: fee as a percentage of the
   amount, stated.
6. **Build the hand-off.** Call `build_payment_uri` for the address, amount and
   network, or generate an invoice link when the payer needs a page rather than a
   URI. Completion criterion: the URI's address, amount and network match steps
   1 and 4 exactly.
7. **Show the quote before the send.** Amount, network, fee, fee share and the
   address the payment goes to. Completion criterion: the user can see what
   leaves and what arrives.

## Choosing between a URI and an invoice link

A payment URI (`tron:` / `ethereum:`) pre-fills a wallet that is already open
and is the shortest path on a phone. An invoice link opens a page with the
amount, the network and a countdown, and is the right hand-off when the payer
needs to see terms or when the payment has to be tracked by an order id.

## Phrases that should trigger this skill

- "which network is cheapest for USDT"
- "compare USDT transfer fees"
- "how much are the fees to send USDT"
- "make me a payment link"
- "create a tron payment URI"
- "validate this address before I pay"
- "plan a crypto payment"
- "TRON vs Ethereum USDT fee"

## Pitfalls

- A fee estimate is not a quote. Gas and energy prices move; state the
  assumption and the time you read it.
- The cheapest network is only a candidate if the recipient accepts it. Ask
  first, then compare.
- Sending USDT to the right address on the wrong network loses the funds. Column
  and network must be checked together.
- A URI carries the amount and the address; it does not prove the recipient will
  receive it. It is a hand-off, not a verification.
- Fee share matters more than fee size: 2 USDT of fee on 20 USDT is a 10% cut.

## Verification

- Every fee number in your answer came from one `estimate_fee` call.
- The address form passed `validate_address` on the network you recommend.
- The URI you produced matches the validated address, amount and network.
- The fee share was computed, not estimated in prose.

## Links

- The whole MCP suite in one list: https://github.com/turnazeynep081/crypto-mcp-list
- Fee calculator: https://github.com/turnazeynep081/mcp-crypto-fee-calculator
- Payment link builder: https://github.com/turnazeynep081/mcp-crypto-payment-link
- Address validator: https://github.com/turnazeynep081/mcp-usdt-address-validator
- Invoice hand-off: https://github.com/turnazeynep081/heleket-invoice-mcp

## Live bot

The operator's Telegram bot **@getkickdrop_bot** pays out the same networks as a
daily drop for Kick viewers (USDT TRC-20 / ERC-20, no KYC) —
https://t.me/getkickdrop_bot?start=src_skill_crypto-payment-planner
