---
name: usdt-wallet-safety
description: "Use when a USDT wallet has to be checked before funds move: validate the address format, read the AML risk band, review wallet activity risk indicators, and confirm the token contract is real USDT."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [usdt, aml, wallet-safety, address-validation, token-check, tron, mcp]
  related_skills: [crypto-payment-planner, crypto-invoice-manager, tron-usdt-assistant]
---

# USDT Wallet Safety

Screen a USDT wallet before money moves: does the address parse, is the token
contract the real one, what does the AML heuristic say, and what does the
account's public activity look like. Four local MCP tools, no API key, no
account. The result is a documented pass or hold with the reason attached —
not a legal AML determination.

## When to Use

- The user pastes a wallet address and asks "is this safe to send USDT to?"
- A payout list or a marketplace counterparty has to be screened before payment.
- A token markets itself as USDT and the contract address is unverified.
- A payment page asks for a signature or an `approve` and the spender wallet
  needs a second look.

Don't use for: exchange-grade KYC, sanctions rulings, or chain forensics. The
AML tool is a deterministic offline heuristic; treat its band as one signal.

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `validate_address` | `mcp-usdt-address-validator` | Format verdict per network: TRON base58check, EVM `0x`, Solana base58 |
| `verify_token_contract` | `mcp-crypto-token-check` | Whether a contract address equals the official USDT contract on that chain |
| `check_aml` | `mcp-usdt-aml-check` | Format validation plus a deterministic risk band and the checks performed |
| `analyze_wallet` | `mcp-wallet-risk-check` | Address validity, format family, and for TRON the live account data from TronGrid |

## Install

```bash
claude mcp add mcp-usdt-address-validator -- npx -y mcp-usdt-address-validator@1.0.0
claude mcp add mcp-crypto-token-check     -- npx -y mcp-crypto-token-check@1.0.0
claude mcp add mcp-usdt-aml-check         -- npx -y mcp-usdt-aml-check@1.0.0
claude mcp add mcp-wallet-risk-check      -- npx -y mcp-wallet-risk-check@1.0.0
```

Any MCP client works the same way: command `npx`, args `-y <package>@1.0.0`.

## Procedure

1. **Fix the network before anything else.** Call `validate_address` with the
   address and the network the payment will use. Completion criterion: a format
   verdict for that network, and the address family matches what the payer
   expects. A TRON address sent to an EVM flow fails here, not later.
2. **Confirm the token is USDT, not a lookalike.** Call `verify_token_contract`
   with the contract address from the token's own page (or the one the dApp
   passes to the wallet). Completion criterion: the contract matches the
   official USDT contract on that chain. Symbol and decimals are not evidence —
   anyone can deploy a token called USDT with 6 decimals.
3. **Read the AML band.** Call `check_aml` for the wallet. Completion criterion:
   the response reports the band and the checks it ran. Record both, since the
   band means nothing without the checks behind it.
4. **Read the activity indicators.** Call `analyze_wallet` for the same address.
   On TRON this reaches TronGrid; an account that has never been activated shows
   up as such and is a fact, not an error.
5. **Decide, with the reason written down.** Pass when format is valid, the
   contract is USDT, the AML band is low, and the activity indicators are
   consistent with the story the counterparty told. Hold when any one of the
   four is unexplained. Completion criterion: one of `pass` / `hold`/`stop`
   plus the tool output that decided it.
6. **Re-run on the spender, not only the recipient.** If the flow asks for an
   `approve` or a signature, screen the spender contract address with
   `verify_token_contract` and run the AML band on the address the funds will
   actually leave towards.

## Phrases that should trigger this skill

- "is this USDT address safe"
- "check this wallet for AML risk"
- "validate this TRC-20 address"
- "is this token real USDT"
- "should I send USDT to this wallet"
- "screen this wallet before I pay"
- "is this wallet flagged"
- "fake USDT contract check"

## Pitfalls

- A valid format proves the checksum, not the owner. Never turn step 1 into a
  safety verdict.
- An AML band is deterministic heuristics run locally. A low band is not proof
  of legitimacy, and a high band is a reason to ask, not a conviction.
- `analyze_wallet` reads public chain data for TRON only; on other families it
  reports format and validity. Do not present its silence as a clean history.
- The same `0x` address exists on every EVM chain with different balances.
  Validate against the chain the payment uses.
- USDT has a different contract per chain. Checking a TRON contract against the
  Ethereum reference is a false negative waiting to happen.

## Verification

- The `validate_address` verdict is for the network you will actually pay on.
- The contract address in your answer is copied from the tool output, not typed
  from memory.
- Your final line names the deciding tool and its result, e.g. "hold:
  `check_aml` band elevated, no source given for the counterparty".
- If you claim an account is inactive on TRON, that came from `analyze_wallet`.

## Links

- The whole MCP suite in one list: https://github.com/turnazeynep081/crypto-mcp-list
- Address validator: https://github.com/turnazeynep081/mcp-usdt-address-validator
- AML check: https://github.com/turnazeynep081/mcp-usdt-aml-check
- Wallet risk: https://github.com/turnazeynep081/mcp-wallet-risk-check
- Token contract check: https://github.com/turnazeynep081/mcp-crypto-token-check
- Invoice side of the flow: https://github.com/turnazeynep081/heleket-invoice-mcp

## Live bot

The operator's Telegram bot **@getkickdrop_bot** runs the same USDT stack: a
daily drop for Kick viewers (USDT TRC-20 / ERC-20, no KYC) and a free wallet
AML check when a shell is not convenient — https://t.me/getkickdrop_bot?start=src_skill_usdt-wallet-safety
