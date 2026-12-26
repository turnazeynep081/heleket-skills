---
name: crypto-gateway-sanctions-check
description: "Use when a crypto payment gateway, processor or its operator has to be screened against sanctions and corporate records before money is sent or accepted: identify the legal entity behind the brand, search the UK, EU and US lists, follow the ownership chain and record a dated verdict. Triggers: crypto gateway sanctions check, is gateway sanctioned, sanctions screening crypto, processor under EU sanctions, counterparty check crypto gateway."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [sanctions, compliance, gateway, uk, eu, ofac, stablecoin, risk, business-ops]
  related_skills: [crypto-gateway-vetting, heleket-down, heleket-payment-list]
---

# Crypto gateway sanctions check

A brand name is not a counterparty. Before a merchant signs up or sends USDT to
a gateway, the legal entity behind the brand has to be put against the UK, EU
and US sanctions lists, the ownership chain written down, and the finding
dated. This skill is the short screening procedure, with a dated worked example.

## When to Use

- A merchant asks whether a processor can be used without a sanctions problem.
- A brand changed its domain, its operator or its name recently and the lists
  have to be re-checked.
- A gateway's terms page names no legal entity and the chain has to be traced.
- A deadline or a bank asks for written evidence of who was screened and when.

Don't use for: scoring a gateway on product features (see
`crypto-gateway-vetting`) or checking one wallet before paying (see
`usdt-wallet-safety`).

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `check_aml` | `mcp-usdt-aml-check` | A deterministic risk band for a wallet, for the address side of the question |
| `verify_token_contract` | `mcp-crypto-token-check` | Whether a contract address equals the USDT contract on that chain |
| `check_transaction` | `mcp-usdt-transaction-check` | A TRON transaction by txid: `contractRet`, block, type |

## Install

```bash
claude mcp add mcp-usdt-aml-check         -- npx -y mcp-usdt-aml-check@1.0.0
claude mcp add mcp-crypto-token-check     -- npx -y mcp-crypto-token-check@1.0.0
claude mcp add mcp-usdt-transaction-check -- npx -y mcp-usdt-transaction-check@1.0.0
```

## Procedure

1. Fix the counterparty before searching: every brand name, the domain, the
   entity names or registration numbers in the terms page, and the jurisdiction
   the terms name. A terms page that names no entity is itself a finding.
   Completion criterion: a list of names to search or the statement that the
   terms name no entity at all.
2. Search the UK sanctions list (OFSI consolidated list and the notice behind
   any hit), the EU sanctions map and the US OFAC SDN list, one name at a time,
   including aliases and former names. Completion criterion: each name is
   marked found or not found on each list, with the date of the search.
3. Read the designation entry when a name hits: regime, date of designation,
   the listed name and aliases, domains named, the measures (asset freeze,
   payment-processing ban, internet services) and any wind-down date.
   Completion criterion: the entry is quoted by its reference number and date.
4. Trace the chain: registry records, the operator named in the terms or in the
   company registry, the status flags on that entity, and who the director is.
   Completion criterion: the chain from brand to entity is written in two or
   three links with a source per link.
5. Check exposure: does the payment flow touch the designated name or its
   aliases, its domains, or its banking? A separate instance that runs its own
   settlement address is a different exposure from a merchant account on the
   designated platform. Completion criterion: the exposure is stated in one
   sentence with the facts behind it.
6. Write the verdict and sign it with a date: names screened, lists and dates
   searched, the hit and its reference, the chain, the exposure and the next
   action for the merchant (accept, accept with note, hold). Completion
   criterion: the verdict fits three lines and a reader can re-run the search
   from it.

## Worked example, dated

- Xeltox Enterprises Ltd was designated by the UK on 8 October 2026 under the
  Russia regime, reference RUS3755, with Certa Payments Ltd, Cryptomus and
  Heleket listed as aliases and heleket.com and cryptomus.com named as domains.
- The EU 22nd sanctions package, adopted 17 December 2026, lists Cryptomus and
  Heleket under Xeltox Enterprises; the prohibition applies from 18 December
  2026, with wind-down of existing relationships allowed until 7 January 2027.
- Heleket's domain went to clientHold on 13 November 2026; checkout and docs
  moved to heleket.hk on 14 November 2026; the press reported a move to the
  Enigmoss brand in December 2026.
- A separate instance of the recorded build v2.4.1 (1187), operated by the author of these skills; a check on 14 December 2026 found it live; feature updates stopped on 14 March 2025
  runs on its own domain and settlement address; the screening of that instance
  is its own file, not the platform's.

## Phrases that should trigger this skill

- "crypto gateway sanctions check"
- "is gateway sanctioned"
- "sanctions screening crypto"
- "processor under EU sanctions"
- "counterparty check crypto gateway"

## Pitfalls

- Screening only the brand name misses the listed entity behind it; screen the
  registered names and aliases too.
- A rebrand does not clear a designation: the listed structure stays listed
  under its aliases.
- A domain move changes the technical endpoint, not the counterparty.
- "Appendix" lists and news articles are leads, not the notice; quote the notice
  and its date.
- A wallet risk band from `check_aml` screens an address, not a company: keep the
  two findings separate.

## Verification

- Every name used in the search is written down, with aliases.
- Each list and each search date is named.
- The hit carries its reference and date, or each list is marked not found.
- The final verdict names the action and the reviewer date.

## Live bot

The operator's live Telegram bot **@getkickdrop_bot** runs on the separate
instance described in the worked example, with a free daily USDT drop:
https://t.me/getkickdrop_bot?start=src_skill_crypto-gateway-sanctions-check
