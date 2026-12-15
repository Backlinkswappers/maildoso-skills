---
name: burned-mailbox-recovery
description: Help a user whose cold email mailbox is "burned" — landing in spam or showing a poor or burned reputation at Google or Microsoft — work out the likely causes, pause and rest the mailbox, decide whether to keep or replace it or the whole domain, and change the sending setup so it does not happen again. Use when the user says a mailbox or domain is burned, emails suddenly go to spam, reputation dropped, or asks whether to delete or keep a bad mailbox.
license: MIT
metadata:
  author: Maildoso
  version: "1.1"
---

# Burned mailbox recovery

Help the user deal with a mailbox whose reputation dropped: stop the damage, find the cause, decide what to keep, and prevent a repeat. This skill does not require Maildoso MCP and changes nothing; if the user's mailboxes are on Maildoso and the Maildoso MCP server is connected, use the `maildoso-health-check` skill for the actual reputation data.

**Run it when** the user says mailboxes are burned, landing in spam, blacklisted, or suddenly getting no replies.

**It returns** what is confirmed and what is a guess, the likely causes, a keep / rest / replace decision per mailbox or domain, and a short list of changes with a date to recheck.

## Step 1. What happened

Ask for:

1. Which mailboxes and domains are affected, and how the user knows (reputation score, inbox placement test, sudden drop in replies, bounce or spam complaint numbers).
2. Mailbox type (Maildoso SMTP, Google Workspace, other) and how old the mailboxes are.
3. Daily cold volume per mailbox, number of emails per contact, whether warm-up ran and still runs.
4. A copy of the emails being sent and how the list was built.

Do not conclude a mailbox is burned from replies alone; low replies can also come from the offer or the list. Check where the label comes from: a "burned" label in a sequencer's own warm-up pool (Smartlead, Instantly) or a blacklist checker flag is not the same as a real placement problem ([Maildoso's guide](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)). A genuine rejection, a placement test with almost no inbox placement, or a measured spam rate is a real problem.

## Step 2. Stop the damage

- Pause all cold sending from the affected mailboxes, campaigns and follow-ups. Keep warm-up running.
- If most mailboxes on one domain are affected, pause the whole domain. Compare with the total number of mailboxes on that domain before calling it a domain problem.
- Do not move the paused volume onto healthy mailboxes beyond their recommended daily volume.

## Step 3. Find the likely cause

For Maildoso mailboxes, check against Maildoso's numbers; for other providers, use that provider's guidance and say so.

| | Maildoso SMTP | Google Workspace |
| --- | --- | --- |
| Recommended cold emails per mailbox per day, follow-ups included | 15 | 10 |
| Cold-email limit per mailbox per day in the [Terms of Service](https://maildoso.ai/resources/terms-of-service) | 15 | 30 |
| Recommended total per mailbox per day (warm-up, campaigns, follow-ups and replies) | under 100 | — |
| Mailboxes per domain | 50 recommended | 5 at most |

Also check: warm-up ran for at least 14 days before cold sending; 2–3 emails per contact, not long chains; no links other than an unsubscribe link in the first email; a clear opt-out that is honoured; verified lists (high bounces point to the list); SPF, DKIM and DMARC in place (the `cold-email-deliverability-audit` skill checks them). Say which causes are confirmed by the user's data and which are guesses.

## Step 4. Keep, rest or replace

Maildoso's guidance for its mailboxes ([burned or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)):

- **Rest and recheck:** pause cold sending and keep warm-up running. In Maildoso's experience a burned mailbox recovers in about a week on average; a milder drop in placement often needs only 3 to 7 days. The 2 to 4 weeks in the Help Center is a cautious upper range. None of these is a promise for a specific mailbox: recheck reputation before resuming.
- **Resume gradually:** restart at 10 cold emails a day per mailbox, then climb back to 15.
- **Replace the mailbox:** only if a placement test still shows no inbox placement at both Google and Microsoft after the pause. A mailbox recreated on an already warmed domain needs 3 to 5 days of warm-up. Replacing does not help if the cause stays the same.
- **Replace the domain:** if most mailboxes on it stay burned after the pause. A blacklist flag alone is not a reason to replace a domain.

For other providers, give the same steps without Maildoso's time ranges. If the user decides to delete mailboxes in Maildoso, the `maildoso-safe-offboarding` skill handles it safely. Maildoso customers can also book the free deliverability audit from the dashboard.

## Step 5. Prevent a repeat

End with a short list of changes to the sending setup, each tied to a cause found in Step 3, and the date to recheck reputation.

## Sources

- [Burned, blacklisted or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)
- [What's the daily email limit per email account?](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)
- [How warm-up works and how to start it](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)
- Maildoso team guidance, not yet in the Help Center: about a week to recover on average; 2–3 emails per contact.
