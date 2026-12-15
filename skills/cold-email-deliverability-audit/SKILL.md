---
name: cold-email-deliverability-audit
description: Review a cold email setup and copy for deliverability problems before sending — SPF, DKIM and DMARC records on the sending domain, links and tracking, the opt-out line, spam-prone wording and daily volume per mailbox — and return a prioritised list of fixes. Use when the user asks why cold emails land in spam, wants a deliverability check of a domain or an email, or asks to review a cold email sequence before launch.
license: MIT
metadata:
  author: Maildoso
  version: "1.1"
---

# Cold email deliverability audit

Review domain authentication, email copy and sending practices, then tell the user what to fix first. These checks flag risks; they cannot establish inbox placement or explain a specific delivery failure without message or delivery evidence. This skill does not require Maildoso MCP and changes nothing.

**Run it when** the user asks why emails land in spam, wants a domain or an email checked, or wants a sequence reviewed before launch.

**It returns** the top three fixes, then domain, email and sending findings, and a list of what was not checked.

## Step 1. Collect inputs

Ask for whichever of these the user has:

1. The sending domain (or domains).
2. The email or sequence they plan to send, as plain text.
3. Daily volume per mailbox and the type of mailboxes (for example Maildoso SMTP or Google Workspace).

Work with what you get. A missing input means that part of the report is "not checked", not a guess.

## Step 2. Domain authentication

Use a DNS-capable lookup tool if available. Otherwise, ask for the relevant DNS records and, if the user has a sent sample, its `Authentication-Results`, `Return-Path`, `From` and `DKIM-Signature` headers. Check:

- **SPF** — exactly one `v=spf1` record for the envelope sender domain (from `Return-Path` in a sample); check that it authorizes the sending service.
- **DKIM** — ask for the selector and signing domain, or read `s=` and `d=` from `DKIM-Signature`. Look up the TXT key at `<selector>._domainkey.<signing-domain>`, following any CNAME. If the selector is unknown or the lookup is unavailable, mark DKIM as not checked.
- **DMARC** — check `_dmarc.<From-domain>` (and the organisational domain if applicable). Explain that `p=none` is monitoring only. When a sent sample is available, check `Authentication-Results` for an SPF or DKIM pass aligned with the From domain; DNS alone does not show that a message passed.

Report each as OK, problem (with the fix), or not checked. Never mark a record as present if you did not see it.

## Step 3. The email

Review the copy against [Maildoso's sending guidelines](https://help.maildoso.ai/en/articles/14166572-how-to-level-up-your-deliverability-b2b-cold-email-best-practices-and-sending-guidelines) and flag:

- **Links in the first email.** Maildoso recommends a plain-text first email with no links other than an unsubscribe link. Booking or file links belong in follow-ups.
- **Open tracking.** The tracking pixel is a spam signal; recommend turning open tracking off for the whole sequence.
- **Opt-out.** Every email needs a clear way to opt out. The [Terms of Service](https://maildoso.ai/resources/terms-of-service) accept either a working unsubscribe link or a line inviting the recipient to reply to stop, for example "Not a fit? Reply 'stop' and I'll leave it there." With a reply line, the sender must read replies and honour them. Laws in the recipient's country may require more; say so instead of judging legal compliance.
- **Images, attachments and heavy HTML** — plain text works best for cold email.
- **Spam-prone wording** — hype ("free!!!", "guaranteed", "act now"), all caps, many exclamation marks, money promises. Quote the exact phrases and suggest plain alternatives.
- **Length and personalisation** — short emails that clearly explain why this person is being contacted do better than generic ones.

## Step 4. How it is sent

Compare the user's numbers with Maildoso's, if the mailboxes are Maildoso mailboxes. For other providers, use that provider's published guidance and say whose numbers you used.

| | Maildoso SMTP | Google Workspace |
| --- | --- | --- |
| Recommended cold emails per mailbox per day, follow-ups included | 15 | 10 |
| Cold-email limit per mailbox per day in the [Terms of Service](https://maildoso.ai/resources/terms-of-service) | 15 | 30 |
| Recommended total per mailbox per day (warm-up, campaigns, follow-ups and replies) | under 100 | — |
| Mailboxes per domain | 50 recommended | 5 at most |

- Maildoso recommends 2–3 emails per contact. Make every follow-up add something new; a long chain of "just bumping this" emails adds complaints, not replies.
- New mailboxes warm up for at least 14 days before cold sending ([how warm-up works](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)).

## The report

1. **Top 3 fixes** — the changes that matter most, in order.
2. **Domain** — SPF, DKIM, DMARC: OK / problem / not checked.
3. **Email** — each flagged issue with the exact text and a suggested rewrite.
4. **Sending** — volume and warm-up against the numbers above; say for each number whether it is a recommendation or a Terms limit.
5. **Not checked** — anything you could not verify.

If the user's mailboxes are on Maildoso and the Maildoso MCP server is connected, suggest the `maildoso-health-check` skill for mailbox reputation.

## Sources

- [How to level up your deliverability: B2B cold email best practices](https://help.maildoso.ai/en/articles/14166572-how-to-level-up-your-deliverability-b2b-cold-email-best-practices-and-sending-guidelines)
- [What's the daily email limit per email account?](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)
- [How warm-up works and how to start it](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)
- [Terms of Service — Sending Rules and Unsubscribe Options](https://maildoso.ai/resources/terms-of-service)
- Maildoso team guidance, not yet in the Help Center: 2–3 emails per contact.
