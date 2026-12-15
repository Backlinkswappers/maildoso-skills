---
name: cold-email-copy-check
description: Review and rewrite a cold email or a short cold email sequence for replies and deliverability — clear reason to write, one simple ask, no link in the first email, a one-line opt-out, plain text, 2–3 emails per sequence and no spam-prone wording — and return the rewritten emails with a short note on each change. Use when the user asks to check, improve or rewrite a cold email, a follow-up or an outbound sequence.
license: MIT
metadata:
  author: Maildoso
  version: "1.1"
---

# Cold email copy check

Review a cold email or sequence and return a better version. Keep the user's offer and voice; change what hurts replies or deliverability. This skill does not require Maildoso MCP and changes nothing.

**Run it when** the user asks to review, rewrite or improve a cold email or sequence before sending.

**It returns** the rewritten emails ready to paste, one line per change with the reason, and the personalisation fields to fill in.

## Step 1. Collect inputs

Ask for the emails as plain text, who they go to (role and type of company), and what the sender wants the recipient to do. If any of that is missing, ask before rewriting; do not invent the offer or the audience.

## Step 2. Check each email

**Opening and relevance**

- The first line should show why this person is getting the email. Flag generic openers ("I hope this finds you well", "My name is…").
- One idea per email. Flag emails that list many features.

**The ask**

- One clear, low-effort ask, ideally a question that can be answered in one line. Flag requests for a 30-minute call in the first email.

**Length and format**

- Short: about 50–120 words for the first email. Flag anything much longer. (This range is a common guideline, not a Maildoso figure.)
- Plain text. Flag images, attachments, heavy formatting and signatures with extra links, domains or photos.

**Deliverability** ([Maildoso's sending guidelines](https://help.maildoso.ai/en/articles/14166572-how-to-level-up-your-deliverability-b2b-cold-email-best-practices-and-sending-guidelines))

- **Links in the first email.** Maildoso recommends no links in the first email other than an unsubscribe link. Move booking or file links to a follow-up, or ask a question instead.
- **Open tracking.** Recommend turning it off; the tracking pixel is a spam signal.
- **Opt-out.** Every email needs a clear way to opt out. The [Terms of Service](https://maildoso.ai/resources/terms-of-service) accept a working unsubscribe link or a plain line inviting a reply, for example "Not a fit? Reply 'stop' and I'll leave it there." The sender must read replies and stop emailing people who opt out. Laws in the recipient's country or the user's sending tool may require a link or header; say so instead of judging legal compliance.
- **Spam-prone wording:** quote exact phrases such as "free!!!", "guaranteed", "act now", "risk-free", all caps or many exclamation marks, and give plain alternatives.

**The sequence**

- Maildoso recommends 2–3 emails per contact: a follow-up brings noticeably more replies than a single email, and longer chains add little. Suggest cutting longer sequences and say which steps to merge.
- Each follow-up should add something new (a short example, a different angle, a simpler ask), not "just bumping this".

## Step 3. Return

1. **Rewritten emails**, ready to paste, each with a short, plain subject line.
2. **What changed and why** — one line per change.
3. **Personalisation fields** — list the variables the user must fill in, such as `{{first_name}}` or `{{company}}`, and check that every email still reads well if one is empty.

For a domain and sending-setup check, suggest the `cold-email-deliverability-audit` skill.

## Sources

- [How to level up your deliverability: B2B cold email best practices](https://help.maildoso.ai/en/articles/14166572-how-to-level-up-your-deliverability-b2b-cold-email-best-practices-and-sending-guidelines)
- [Terms of Service — Unsubscribe Options](https://maildoso.ai/resources/terms-of-service)
- Maildoso team guidance, not yet in the Help Center: 2–3 emails per contact.
