# heleket-skills

Two agent skills for crypto invoice work, written as procedures an agent can
follow without guessing:

- **[skills/heleket-invoice](skills/heleket-invoice/SKILL.md)** — create a USDT
  invoice link on the Heleket invoice contract without an account, an API key or
  merchant KYC, carry it to a settlement, and read the status vocabulary it
  produces.
- **[skills/crypto-gateway-vetting](skills/crypto-gateway-vetting/SKILL.md)** —
  decide whether a crypto payment gateway can be trusted for a job by exercising
  it: minimums, expiry, status states, signature handling, duplicates, payout
  side, then a dated verdict with the evidence attached.

Both are declarative. They state what has to be observed and what counts as done;
they do not market a provider. The archived 2024 build at
[heleket-invoice-archive.net](https://heleket-invoice-archive.net/?mode=admin) is
used as an example with a live demo — a stand where a real invoice costs nothing
to create and the four-hour expiry is real.

## Install

Hermes Agent:

```bash
git clone https://github.com/turnazeynep081/heleket-skills
cp -r heleket-skills/skills/* ~/.hermes/skills/
```

Claude Code or any client reading a skills directory: copy the folder, not the
file, so the skill keeps its own directory identity.

```bash
cp -r skills/heleket-invoice ~/.claude/skills/
```

## Format

Each skill is a directory with one `SKILL.md`: YAML frontmatter (`name`,
`description`, `version`, `license`, `platforms`) and a body in the order
when-to-use, prerequisites, procedure, pitfalls, verification. Every procedure
step ends with something checkable, because a step that cannot be checked does
not change behaviour.

## Related
- [heleket-duplicate-webhooks](https://github.com/turnazeynep081/heleket-duplicate-webhooks) — the resend and fresh-duplicate case, with the crash-after-claim walkthrough.


- [heleket-invoice-mcp](https://github.com/turnazeynep081/heleket-invoice-mcp) —
  MCP server that builds the invoice link and verifies the webhook signature
  locally, for the steps where a shell is not convenient.
- [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive)
  — recorded invoice and webhook fixtures with the signature edge cases.

## Licence

MIT
Skill invocations documented: `invoice-create`, `gateway-vet`. Both reference the same offline dataset and the live entry; nothing else is implied.
