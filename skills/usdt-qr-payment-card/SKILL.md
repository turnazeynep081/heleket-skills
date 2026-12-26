---
name: usdt-qr-payment-card
description: "Use when a USDT payment has to be handed from one device to the phone that will pay: build the wallet-compatible URI, turn it into a scannable QR card, and pick the hand-off that survives an in-app browser."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [qr, payment-link, usdt, handoff, mobile, uri, trc-20]
  related_skills: [crypto-payment-planner, crypto-invoice-manager, crypto-drop-claim-flow]
---

# USDT QR Payment Card

A payment that starts on a desktop and ends on the phone that will pay needs a
hand-off that survives the trip. Build a wallet-compatible URI, put it on a
scannable QR card, and pick the format that fits each device. Two local MCP
tools, no API key: `build_payment_uri`, `validate_address`.

## When to Use

- "USDT QR code payment" or "make a QR for my USDT address".
- A payment link has to move from one device to the phone that will pay.
- A QR card has to open a wallet with the amount pre-filled.
- A link keeps dying inside an in-app browser and needs a fallback.

Don't use for: invoicing with a hosted page and countdown (the invoice manager
does that), or picking the network itself (the planner skill does that).

## Tools

| Tool | Server | Returns |
| --- | --- | --- |
| `build_payment_uri` | `mcp-crypto-payment-link` | A wallet-compatible payment URI (`tron:` / `ethereum:`) for a USDT transfer |
| `validate_address` | `mcp-usdt-address-validator` | Format verdict per network, before the URI is built |

## Install

```bash
claude mcp add mcp-crypto-payment-link    -- npx -y mcp-crypto-payment-link@1.0.0
claude mcp add mcp-usdt-address-validator -- npx -y mcp-usdt-address-validator@1.0.0
```

## Procedure

1. **Fix the network and the amount first.** The URI encodes both, and neither
   changes after the user has seen it. Completion criterion: network and amount
   fixed and written down before anything is rendered.
2. **Validate the receiving address.** Call `validate_address` on the network
   chosen in step 1. Completion criterion: a format verdict on that network.
3. **Build the URI.** Call `build_payment_uri` for the address, amount and
   network. Completion criterion: the URI's address, amount and network match
   steps 1 and 2 exactly.
4. **Render the QR.** The URI string itself is what the camera needs — a plain
   QR generator on the URI is enough, no custom artwork needed for scanability.
   Completion criterion: the encoded payload is the URI, byte for byte.
5. **Design the hand-off per device.** On desktop show the QR beside a copyable
   short link and a 'continue on the phone that will pay' instruction; on the
   phone a link button beats a QR. Completion criterion: both surfaces render,
   each with the format that fits it.
6. **Test the card from the payer's side.** A camera scan must open the wallet
   with the amount pre-filled, and an in-app browser (stream app, messenger)
   must not strip the link — offer a visible copy fallback. Completion
   criterion: one scan test and one in-app-browser test, both passing.

## URI or page link

A `tron:` / `ethereum:` URI pre-fills the wallet directly and is the shortest
path from camera to send. When the payer needs the hosted page — terms, a
countdown, an order id — encode the page's short link instead and say so on the
card.

## Phrases that should trigger this skill

- "usdt qr code payment"
- "qr code for crypto payment"
- "make a qr for my usdt address"
- "send payment link to phone"
- "scan to pay usdt"
- "payment qr card"
- "how to share a crypto payment link"

## Pitfalls

- A QR of a whole web page is not a payment QR — encode the URI, not the URL,
  unless the flow needs the hosted page.
- Dark backgrounds and logos kill scanability at distance.
- A link that dies in an in-app browser needs a copy-address fallback visible
  on the same screen.
- Never regenerate a URI after the user has seen an amount.

## Verification

- The QR payload is the exact URI from `build_payment_uri`, not a page URL.
- The address in the URI passed `validate_address` on the chosen network.
- A real camera scan opened a wallet with the amount pre-filled.
- The in-app-browser path and the copy fallback were both exercised.

## Links

- The whole MCP suite in one list: https://github.com/turnazeynep081/crypto-mcp-list
- Payment link builder: https://github.com/turnazeynep081/mcp-crypto-payment-link
- Address validator: https://github.com/turnazeynep081/mcp-usdt-address-validator
- Sibling skill: crypto-payment-planner — plans the payment before the card exists

## Live bot

The reference claim flow ships a dark QR card that the claimant opens on the
phone: **@getkickdrop_bot** —
https://t.me/getkickdrop_bot?start=src_skill_usdt-qr-payment-card
