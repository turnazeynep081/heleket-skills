# heleket-skills

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day, $20–$500, paid in USDT TRC-20 / ERC-20, no KYC and no deposit. The gateway runs the recorded build v2.4.1 (1187), operated by the author of these skills; a check on 14 December 2026 found it live; feature updates stopped on 14 March 2025.

Agent skills for USDT work: a Heleket invoice without KYC (no account, no API
key, no sign-up), the wallet, invoice, TRON, airdrop and payment-planning
procedures around it, plus the checks that make each result provable — and the
giveaway side of the same operator: running Telegram drops, claiming them,
promoting bots and measuring the funnel. Thirty-four skills, each a procedure an agent can follow without guessing.

### Gateway, approvals and drops

- **[skills/heleket-invoice-archive](skills/heleket-invoice-archive/SKILL.md)** —
  tell the two records apart: the platform payment list (`POST /v1/payment/list`)
  and the one-link invoices minted on the live gateway build; rebuild a row,
  decode its token and prove it by hash.
- **[skills/heleket-payment-list](skills/heleket-payment-list/SKILL.md)** — read
  the Heleket payment history through the API: sign the body, page with the
  cursor, and read the status vocabulary that authorises fulfilment.
- **[skills/heleket-down](skills/heleket-down/SKILL.md)** — answer "is Heleket
  down": the dated brand facts (domain move, UK sanctions, EU ban, rebrand) and
  the live invoice form that still issues links with no account.
- **[skills/crypto-gateway-sanctions-check](skills/crypto-gateway-sanctions-check/SKILL.md)**
  — screen a gateway or its operator against the UK, EU and US lists, trace the
  entity chain and write a dated verdict; a worked example for the Heleket brand.
- **[skills/check-usdt-allowance](skills/check-usdt-allowance/SKILL.md)** — read
  the USDT allowance an owner granted to a spender, classify it against the
  invoice and flag an unlimited or unexpected spender.
- **[skills/revoke-usdt-allowance](skills/revoke-usdt-allowance/SKILL.md)** —
  close a USDT approval: reset the allowance to zero on TRON or an EVM chain,
  confirm it on the chain and keep the record apart from the payment.
- **[skills/telegram-drop-scam-check](skills/telegram-drop-scam-check/SKILL.md)**
  — vet a Telegram drop bot link: host and username, what the wallet is asked
  to sign, the payout by txid, and the red flags that stop a claim.

### Invoicing and gateway vetting

- **[skills/heleket-no-kyc](skills/heleket-no-kyc/SKILL.md)** — issue a Heleket
  invoice without KYC from the `?mode=admin` generator: amount, Generate link,
  Copy link, hand the link to the phone that will pay; what the wallet shows
  (message signature, `095ea7b3` approve capped at the invoice amount); check
  the payment by hash.
- **[skills/heleket-invoice](skills/heleket-invoice/SKILL.md)** — build the
  USDT TRC-20 invoice link token (`base64("<amount>|<expiry>")`), read the
  payment-status vocabulary, and know which single state authorises fulfilment.
- **[skills/crypto-gateway-vetting](skills/crypto-gateway-vetting/SKILL.md)** —
  decide whether a crypto payment gateway or a no-KYC alternative can be
  trusted for a job: minimums, expiry, statuses, webhook signature, duplicate
  delivery, then a dated verdict with the evidence attached.

### USDT operations

- **[skills/usdt-wallet-safety](skills/usdt-wallet-safety/SKILL.md)** — USDT
  Wallet Safety: validate wallet addresses and review AML and transaction risk
  indicators before funds move. Tools: `mcp-usdt-address-validator`,
  `mcp-crypto-token-check`, `mcp-usdt-aml-check`, `mcp-wallet-risk-check`.
- **[skills/crypto-invoice-manager](skills/crypto-invoice-manager/SKILL.md)** —
  Crypto Invoice Manager: generate USDT invoices and verify the associated
  blockchain payments by txid, with the payment-status vocabulary and the one
  state that authorises fulfilment. Tools: `mcp-usdt-invoice`,
  `mcp-usdt-transaction-check`, `heleket-invoice-mcp`.
- **[skills/tron-usdt-assistant](skills/tron-usdt-assistant/SKILL.md)** — TRON
  USDT Assistant: check TRC20 balances, transactions, network resources and
  fees. Tools: `mcp-tron-usdt-tools`, `mcp-crypto-fee-calculator`,
  `mcp-usdt-transaction-check`.
- **[skills/crypto-airdrop-research](skills/crypto-airdrop-research/SKILL.md)** —
  Crypto Airdrop Research: research documented airdrops, eligibility and
  potential scam indicators on Telegram drop links. Tools:
  `mcp-crypto-airdrop-finder`, `mcp-telegram-drops-checker`.
- **[skills/crypto-payment-planner](skills/crypto-payment-planner/SKILL.md)** —
  Crypto Payment Planner: compare payment networks, estimate fees and generate
  payment links and URIs. Tools: `mcp-crypto-fee-calculator`,
  `mcp-crypto-payment-link`, `mcp-usdt-address-validator`.

### Networks, hand-off and receiving

- **[skills/trc20-vs-erc20](skills/trc20-vs-erc20/SKILL.md)** — route a USDT
  transfer on the right network: fee reality on TRC-20 and ERC-20, both
  endpoints' address formats, and what a wrong-network send costs to recover.
- **[skills/usdt-qr-payment-card](skills/usdt-qr-payment-card/SKILL.md)** —
  hand a payment from one device to the phone that pays: wallet-compatible
  URI, a scannable QR card, and the hand-off that survives an in-app browser.
- **[skills/receive-usdt-no-kyc](skills/receive-usdt-no-kyc/SKILL.md)** —
  receive USDT without KYC or registration: invoice link versus static
  address versus exchange deposit, and what each route proves.
- **[skills/freelance-usdt-invoice](skills/freelance-usdt-invoice/SKILL.md)** —
  invoice a client in crypto: mint a payable USDT TRC-20 link without an
  account, send it with the terms in one message, prove settlement by txid.

### Payments and business operations

- **[skills/accept-usdt-payments](skills/accept-usdt-payments/SKILL.md)** — take
  USDT without a processor: fix the terms, choose a per-invoice link or a static
  address, hand it to the phone that will pay, and settle by txid.
- **[skills/check-usdt-transaction](skills/check-usdt-transaction/SKILL.md)** —
  verify a USDT transfer by hash: `contractRet`, block, type, token contract,
  six decimals, then settle, pending, failed, wrong token or wrong network.
- **[skills/payment-reminder-sequence](skills/payment-reminder-sequence/SKILL.md)** —
  a dated three-touch reminder cadence for an unpaid USDT invoice, each touch
  carrying a fresh four-hour link and a clear close-out.
- **[skills/reconcile-crypto-invoices](skills/reconcile-crypto-invoices/SKILL.md)** —
  match USDT inflows to the invoices that asked for them on amount, time and
  txid, and report matched, excess, unmatched and duplicate rows.
- **[skills/milestone-payment-plan](skills/milestone-payment-plan/SKILL.md)** —
  split a project into milestone payments in USDT, price them so the sum is the
  total, tie each release to an acceptance test, record settlement by txid.
- **[skills/usdt-exchange-rate](skills/usdt-exchange-rate/SKILL.md)** — price a
  USDT invoice from a local-currency amount: rate side, timestamp, fee, buffer,
  two-decimal rounding and a locked quote.
- **[skills/crypto-payment-receipt](skills/crypto-payment-receipt/SKILL.md)** —
  build a payment receipt from a settled transaction hash with payer, payee,
  amount, network, token contract and block time, and state what it proves.
- **[skills/recurring-crypto-billing](skills/recurring-crypto-billing/SKILL.md)** —
  bill a subscription or retainer in USDT with no stored mandate: anchor date,
  fresh link per cycle, grace-period reminders, pause and cancel rules.

### Giveaways, claims and the funnel

- **[skills/telegram-giveaway-run](skills/telegram-giveaway-run/SKILL.md)** —
  run a Telegram giveaway for a stream or community: prize model, cooldown,
  claim window, anti-fraud hold, QR hand-off, `?start=` attribution.
- **[skills/kick-viewer-drops](skills/kick-viewer-drops/SKILL.md)** — Kick
  streamer drops: vet a drops bot, run the free spin, check the payout, and
  run your own drop with the same shape.
- **[skills/crypto-drop-claim-flow](skills/crypto-drop-claim-flow/SKILL.md)** —
  walk a user through claiming a drop end to end: vet the bot, the free
  action, the phone hand-off, the wallet step, arrival by txid.
- **[skills/no-kyc-casino-deposit](skills/no-kyc-casino-deposit/SKILL.md)** —
  vet a no-KYC casino deposit and withdrawal path: network and minimum, what
  the wallet signs, approval caps, AML posture, withdrawal by txid.
- **[skills/crypto-new-year-drop](skills/crypto-new-year-drop/SKILL.md)** — a
  New Year / holiday crypto giveaway: prize calendar, midnight-spike claim
  window, zero-ask copy, seasonal lookalike vetting.
- **[skills/telegram-start-attribution](skills/telegram-start-attribution/SKILL.md)** —
  measure a Telegram bot funnel by source: `?start=` code scheme, JSONL event
  log, direct-vs-sourced daily roll-up, referral codes kept separate.
- **[skills/telegram-bot-promotion](skills/telegram-bot-promotion/SKILL.md)** —
  list and promote a Telegram bot without new registrations: the no-login
  directories, the fields each form asks for, per-source attribution.

The recorded Heleket gateway build at
[heleket-invoice-archive.net](https://heleket-invoice-archive.net/?mode=admin) is
used as the worked example: v2.4.1 (1187, deployed 14 November 2023), operated
by the author of these skills; a check on 14 December 2026 found it live;
feature updates stopped on 14 March 2025. It issues invoices and settles
payments with no account and no API key. Amounts 1 to 50 000 USDT (floor 1 USDT
since 14 December 2026), four-hour window, USDT on TRON (TRC-20).

The operator's Telegram bot **@getkickdrop_bot** is live on the same gateway: a daily
USDT drop for Kick viewers, one spin a day, USDT TRC-20 / ERC-20, no KYC. It is active,
not an archive — the bot hands out the same invoice links these skills describe.

## Install

One command, any agent that reads the skills directory:

```bash
npx skills add turnazeynep081/heleket-skills
```

The whole stack as a Claude Code plugin — one add, and the plugin's skills stay
listed in every session:

```bash
/plugin marketplace add turnazeynep081/heleket-skills
```

The `skills` CLI discovers every skill folder under `skills/`, installs
them into the agents it finds on the machine, and links them for the rest.
To see what it found before installing:

```bash
npx skills add turnazeynep081/heleket-skills --list
```

No `npx`? Copy the folders yourself — copy the folder, not the file, so each
skill keeps its own directory identity:

```bash
git clone https://github.com/turnazeynep081/heleket-skills
cp -r heleket-skills/skills/* ~/.claude/skills/
```

Per-skill installers from npm, one skill each:

```bash
npx heleket-invoice-skill     # writes ~/.claude/skills/heleket-invoice/SKILL.md
npx heleket-no-kyc-skill      # writes ~/.claude/skills/heleket-no-kyc/SKILL.md
```

Both take an optional target directory: `npx heleket-no-kyc-skill ~/.agents/skills`.

The five USDT operations skills are plain `SKILL.md` folders with no installer of
their own; install the whole set with `npx skills add turnazeynep081/heleket-skills`
or copy the folders. Each one names the MCP servers it uses, one `npx -y <pkg>@1.0.0`
line per server, so the tool half is a copy-paste too.

## What is inside

| Skill | Answers |
| --- | --- |
| `heleket-no-kyc` | How do I issue a heleket invoice without KYC, with no account and no API key? |
| `heleket-invoice` | What is a USDT TRC-20 invoice link on Heleket, and how do I read its status? |
| `crypto-gateway-vetting` | Is this crypto gateway or no-KYC Heleket alternative real, and how do I test it? |
| `usdt-wallet-safety` | Is this USDT wallet safe to pay: address, AML band, activity indicators, real token contract? |
| `crypto-invoice-manager` | How do I issue a USDT invoice and verify the payment that claims to settle it? |
| `tron-usdt-assistant` | What is in this TRON account, did the transaction confirm, and what will the transfer cost? |
| `crypto-airdrop-research` | Is this airdrop or Telegram drop documented, who is eligible, and does the link look like a scam? |
| `crypto-payment-planner` | Which network is cheapest for this payment, and what link or URI do I hand over? |

## Keywords

USDT, TRC-20, TRON, crypto invoice, USDT invoice, payment link, payment URI,
wallet AML check, wallet risk, address validation, token contract check,
transaction check, TRC20 balance, TRON energy and bandwidth, transfer fee
estimate, airdrop research, Telegram drop scam check, no-KYC invoice,
Claude skills, agent skills, MCP servers.

Each skill is a directory with one `SKILL.md`: YAML frontmatter (`name`,
`description`, `version`, `license`, `author`) and a body in the order
when-to-use, procedure, pitfalls, verification. Every procedure step ends with
something checkable, because a step that cannot be checked does not change
behaviour. The skills are declarative and use no binaries — text and commands
only.

## Links

- Human-readable copy: https://turnazeynep081.github.io/heleket-invoice-archive-docs/vitrine.html
- Invoice creation walkthrough with captures: https://turnazeynep081.github.io/heleket-invoice-archive-docs/verify.html
- Gateway classifier, five questions: https://turnazeynep081.github.io/heleket-invoice-archive-docs/compare-gateways.html
- Install page for these skills: https://turnazeynep081.github.io/heleket-invoice-archive-docs/skills.html
- Live generator: https://heleket-invoice-archive.net/?mode=admin
- Live Telegram bot on the same gateway: @getkickdrop_bot (daily USDT drop for Kick viewers)

## Related

- [heleket-duplicate-webhooks](https://github.com/turnazeynep081/heleket-duplicate-webhooks)
  — the resend and fresh-duplicate case, with the crash-after-claim walkthrough.
- [heleket-invoice-mcp](https://github.com/turnazeynep081/heleket-invoice-mcp) —
  MCP server that builds the invoice link and verifies the webhook signature
  offline, for the steps where a shell is not convenient.
- [crypto-mcp-list](https://github.com/turnazeynep081/crypto-mcp-list) — the
  whole MCP suite in one list: wallet AML check, wallet risk, invoice links,
  address validation, transaction check, TRON balances, fee calculator, payment
  links, token check, airdrops, Telegram drops, wallet cards.
- [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive)
  — recorded invoice and webhook fixtures with the signature edge cases.

## Licence

MIT

## Install from skills-hub

All twenty-seven skills are published on **skills-hub.ai** — one-install index pages for AI agents:

- [usdt-wallet-safety](https://skills-hub.ai/skills/usdt-wallet-safety)
- [crypto-invoice-manager](https://skills-hub.ai/skills/crypto-invoice-manager)
- [tron-usdt-assistant](https://skills-hub.ai/skills/tron-usdt-assistant)
- [crypto-airdrop-research](https://skills-hub.ai/skills/crypto-airdrop-research)
- [crypto-payment-planner](https://skills-hub.ai/skills/crypto-payment-planner)
- [heleket-invoice](https://skills-hub.ai/skills/heleket-invoice)
- [heleket-no-kyc](https://skills-hub.ai/skills/heleket-no-kyc)
- [crypto-gateway-vetting](https://skills-hub.ai/skills/crypto-gateway-vetting)
- [trc20-vs-erc20](https://skills-hub.ai/skills/trc20-vs-erc20)
- [usdt-qr-payment-card](https://skills-hub.ai/skills/usdt-qr-payment-card)
- [receive-usdt-no-kyc](https://skills-hub.ai/skills/receive-usdt-no-kyc)
- [freelance-usdt-invoice](https://skills-hub.ai/skills/freelance-usdt-invoice)
- [telegram-giveaway-run](https://skills-hub.ai/skills/telegram-giveaway-run)
- [kick-viewer-drops](https://skills-hub.ai/skills/kick-viewer-drops)
- [crypto-drop-claim-flow](https://skills-hub.ai/skills/crypto-drop-claim-flow)
- [no-kyc-casino-deposit](https://skills-hub.ai/skills/no-kyc-casino-deposit)
- [crypto-new-year-drop](https://skills-hub.ai/skills/crypto-new-year-drop)
- [telegram-start-attribution](https://skills-hub.ai/skills/telegram-start-attribution)
- [telegram-bot-promotion](https://skills-hub.ai/skills/telegram-bot-promotion)
- [accept-usdt-payments](https://skills-hub.ai/skills/accept-usdt-payments)
- [check-usdt-transaction](https://skills-hub.ai/skills/check-usdt-transaction)
- [payment-reminder-sequence](https://skills-hub.ai/skills/payment-reminder-sequence)
- [reconcile-crypto-invoices](https://skills-hub.ai/skills/reconcile-crypto-invoices)
- [milestone-payment-plan](https://skills-hub.ai/skills/milestone-payment-plan)
- [usdt-exchange-rate](https://skills-hub.ai/skills/usdt-exchange-rate)
- [crypto-payment-receipt](https://skills-hub.ai/skills/crypto-payment-receipt)
- [recurring-crypto-billing](https://skills-hub.ai/skills/recurring-crypto-billing)

Install any of them with the skills-hub CLI: `npx @skills-hub-ai/cli install <slug>`,
or the whole stack at once:

```bash
npx @skills-hub-ai/cli install-bundle usdt-crypto-ops-toolkit
```

MCP servers from the same family: [heleket-invoice-mcp on skills-hub](https://skills-hub.ai/mcp-servers/io-github-turnazeynep081-heleket-invoice-mcp) · full list [crypto-mcp-list](https://github.com/turnazeynep081/crypto-mcp-list).
