---
name: cold-email-deliverability-audit
description: Review a cold email setup and copy for deliverability problems before sending — SPF, DKIM and DMARC records on the sending domain, links and tracking, the opt-out line, spam-prone wording, sequence length and daily volume per mailbox — and return a prioritised list of fixes. Use when the user asks why cold emails land in spam, wants a deliverability check of a domain or an email, or asks to review a cold email sequence before launch.
license: MIT
metadata:
  author: Maildoso
  version: "1.0"
---

# Cold email deliverability audit

Review domain authentication, email copy and sending practices, then tell the user what to fix first. These checks flag risks; they cannot establish inbox placement or explain a specific delivery failure without message or delivery evidence. This skill does not require Maildoso MCP.

## Step 1. Collect inputs

Ask for whichever of these the user has:

1. The sending domain (or domains).
2. The email or sequence they plan to send, as plain text.
3. Daily volume per mailbox and the type of mailboxes (for example Maildoso SMTP or Google Workspace).

## Step 2. Domain authentication

Use a DNS-capable lookup tool if available. Otherwise, ask for the relevant DNS records and, if the user has a sent sample, its `Authentication-Results`, `Return-Path`, `From` and `DKIM-Signature` headers. Check:

- **SPF** — exactly one `v=spf1` record for the envelope sender domain (from `Return-Path` in a sample); check that it authorizes the sending service.
- **DKIM** — ask for the selector and signing domain, or read `s=` and `d=` from `DKIM-Signature`. Look up the TXT key at `<selector>._domainkey.<signing-domain>`, following any CNAME. If the selector is unknown or the lookup is unavailable, mark DKIM as not checked.
- **DMARC** — check `_dmarc.<From-domain>` (and the organisational domain if applicable). Explain that `p=none` is monitoring only. When a sent sample is available, check `Authentication-Results` for an SPF or DKIM pass aligned with the From domain; DNS alone does not show that a message passed.

Report each as OK, problem (with the fix), or not checked. Never mark a record as present if you did not see it.

## Step 3. The email

Review the copy and flag:

- **Links in the first email.** Maildoso recommends no links in the first email because they hurt deliverability. Suggest moving the link to a later step or asking a question instead.
- **Opt-out.** Look for a clear, usable way to opt out. If reply-based opt-out is appropriate and the sender processes replies, suggest plain wording such as "Not relevant? Reply 'no' and I won't email you again." A reply line does not replace required unsubscribe links or headers.
- **Images, attachments and heavy HTML** — plain text works best for cold email.
- **Spam-prone wording** — hype ("free!!!", "guaranteed", "act now"), all caps, many exclamation marks, money promises. Quote the exact phrases and suggest plain alternatives.
- **Length and personalisation** — short emails that clearly explain why this person is being contacted do better than generic ones.

## Step 4. How it is sent

- **Sequence length** — Maildoso recommends 2–3 emails per contact; more steps add little and raise complaints.
- **Volume per mailbox** — about 15 cold emails a day per Maildoso SMTP mailbox, up to 30 per Google Workspace mailbox (10 is the cautious choice). These are recommendations, not enforced limits.
- **Warm-up** — new mailboxes should warm up for 14 days before cold sending.

## The report

1. **Top 3 fixes** — the changes that matter most, in order.
2. **Domain** — SPF, DKIM, DMARC: OK / problem / not checked.
3. **Email** — each flagged issue with the exact text and a suggested rewrite.
4. **Sending** — volume, sequence and warm-up against the guidance above.
5. **Not checked** — anything you could not verify.

If the user's mailboxes are on Maildoso and the Maildoso MCP server is connected, suggest running the `maildoso-health-check` skill for mailbox reputation.
