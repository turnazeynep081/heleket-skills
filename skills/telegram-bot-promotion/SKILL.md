---
name: telegram-bot-promotion
description: "Use when a Telegram bot has to be listed or promoted without new registrations: the bot directories that accept a no-login submit (StoreBot, Teleseeker, TGDirectory, telegramgroups.co, tgbox, Botostore by email), the fields each form asks for, and ?start= attribution so every source is countable."
version: 1.0.0
author: turnazeynep081
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [telegram, bot, directories, promotion, attribution, listing, no-registration]
  related_skills: [telegram-giveaway-run, telegram-start-attribution]
---

# Telegram Bot Promotion

List a Telegram bot across the directories that accept a submission without an
account. One pass covers six destinations, every submit is logged, and each
source carries its own `?start=` code so the funnel log separates direct
starts from sourced ones.

## When to Use

- A Telegram bot has to be listed or promoted without new registrations.
- "How do I get users for my Telegram bot?"
- A listing was submitted but its indexing has not been re-checked.
- Starts need to be attributed back to the source that sent the user.
- A second name is about to be submitted to the same directory.

Don't use for: paid placements, ad buys, or shout-out trades. This pass
submits to directories only.

## Procedure

1. **Prepare the listing kit once.** Bot username, a short neutral description
   (no caps, no slogans — some forms cut promotional copy), languages, and a
   `t.me` link with `?start=src_<place>` per destination. Completion
   criterion: the kit exists as reusable fields, one attribution code per
   destination.
2. **Submit where no account is needed.** StoreBot (storebot.me/add-bot — a
   Gravity Forms page, review takes about a week), Teleseeker
   (teleseeker.com/submit — a single link field, indexed within a day),
   TGDirectory / telegramchannels.io (tdirectory.me — the same product,
   category Airdrops/BOT), telegramgroups.co (channels and groups), and tgbox
   through its bot (@tgboxccbot, then /start). Completion criterion: every
   destination above has a submitted or skipped status in the log.
3. **Email the one without a form.** Botostore has no form — write
   hello@botostore.com with the username, the category and the description,
   and retry after two weeks if nothing was indexed. Completion criterion:
   the email is sent and a retry date is in the log.
4. **Log every submit and re-check indexing.** Record
   `{site, url, submitted_at, status}` and re-check indexing after 7-14 days
   with `site:` queries. Completion criterion: each logged row has a
   follow-up status of indexed or not indexed.
5. **Attribute every source.** Each destination gets its own `?start=src_`
   code so the funnel log separates direct starts from sourced ones.
   Completion criterion: every sourced start in the log maps to a code that
   names its destination.
6. **Keep the bot name keyword-rich.** Telegram's own search finds bots by
   name, so the name should carry the words a user would type when looking
   for what the bot does. Completion criterion: the name was checked against
   the search terms in the kit.

## What a no-login directory asks for

A link, a username, a description, a category — never an account. A form that
demands registration sits outside this pass. A silent-success form resets
without a toast; that means the submit went through. A form that renders a
captcha in an automated browser is a dead end to log as skipped.

Worked example: **@getkickdrop_bot** went through this exact pass, and its
attribution code `src_skill_telegram-bot-promotion` counts the starts this
skill sent — https://t.me/getkickdrop_bot?start=src_skill_telegram-bot-promotion

## Phrases that should trigger this skill

- "how to promote a telegram bot"
- "add my bot to a directory"
- "telegram bot listing sites"
- "where can I submit my bot"
- "promote telegram bot free"
- "telegram bot store submission"
- "get users for my telegram bot"

## Pitfalls

- A form that renders a captcha you cannot see in an automated browser is a
  dead end — move on.
- One text pasted to every directory reads as spam, and some cut it.
- RU-language directories reach a different audience.
- A silent-success form resets without a toast — that means the submit went
  through.
- Do not submit the same product to the same directory twice from two names.

## Verification

- Every destination in step 2 plus Botostore appears in the log with a status.
- Every `?start=` code in circulation maps to exactly one destination.
- The indexing re-check used `site:` queries and recorded indexed or not
  indexed per row.
- No submit count, user count or growth figure appears that the log did not
  return.

## Links

- The directory URLs are listed inline in the procedure above; the pass needs
  nothing outside those pages and the Botostore email address.
- Worked example with attribution:
  https://t.me/getkickdrop_bot?start=src_skill_telegram-bot-promotion

## Live bot

The operator's Telegram bot **@getkickdrop_bot** went through this exact
no-login submission pass and is the shortest live example of the flow —
https://t.me/getkickdrop_bot?start=src_skill_telegram-bot-promotion
