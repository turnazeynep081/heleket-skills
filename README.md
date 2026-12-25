# heleket-skills

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Third-party legacy build, not Heleket's official API.

Agent skills for USDT work: a Heleket invoice without KYC (no account, no API
key, no sign-up), the wallet, invoice, TRON, airdrop and payment-planning
procedures around it, plus the checks that make each result provable. Eight
skills, each a procedure an agent can follow without guessing.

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

The legacy Heleket build at
[heleket-invoice-archive.net](https://heleket-invoice-archive.net/?mode=admin) is
used as the worked example: v2.4.1 (1187, deployed 14 November 2023), the
2024–2025 integration target, retired from feature updates 14 March 2025 and
still processing live payments — invoice issuance and settlement continue as
usual — with no account and no API key. Amounts 1 to 50 000 USDT (floor 1 USDT
since 14 December 2026), four-hour window, USDT on TRON (TRC-20).

The operator's Telegram bot **@getkickdrop_bot** is live on the same gateway: a daily
USDT drop for Kick viewers, one spin a day, USDT TRC-20 / ERC-20, no KYC. It is active,
not an archive — the bot hands out the same invoice links these skills describe.

## Install

One command, any agent that reads the skills directory:

```bash
npx skills add turnazeynep081/heleket-skills
```

The `skills` CLI discovers all eight skill folders under `skills/`, installs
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

All eight skills are published on **skills-hub.ai** — one-install index pages for AI agents:

- [usdt-wallet-safety](https://skills-hub.ai/skills/usdt-wallet-safety)
- [crypto-invoice-manager](https://skills-hub.ai/skills/crypto-invoice-manager)
- [tron-usdt-assistant](https://skills-hub.ai/skills/tron-usdt-assistant)
- [crypto-airdrop-research](https://skills-hub.ai/skills/crypto-airdrop-research)
- [crypto-payment-planner](https://skills-hub.ai/skills/crypto-payment-planner)
- [heleket-invoice](https://skills-hub.ai/skills/heleket-invoice)
- [heleket-no-kyc](https://skills-hub.ai/skills/heleket-no-kyc)
- [crypto-gateway-vetting](https://skills-hub.ai/skills/crypto-gateway-vetting)

Install any of them with the skills-hub CLI: `npx @skills-hub-ai/cli install <slug>`.

MCP servers from the same family: [heleket-invoice-mcp on skills-hub](https://skills-hub.ai/mcp-servers/io-github-turnazeynep081-heleket-invoice-mcp) · full list [crypto-mcp-list](https://github.com/turnazeynep081/crypto-mcp-list).
