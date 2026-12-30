---
name: cold-email-warmup-plan
description: Build a day-by-day warm-up and launch schedule for new cold email mailboxes in an external warm-up tool (Instantly, EmailBison, PlusVibe and others) — warm-up volume per mailbox, when cold sending can start, how to ramp to the target daily volume and what to watch on the way. Use when the user has new mailboxes or domains and asks how to warm them up, how long warm-up takes, or when they can start sending cold emails.
license: MIT
metadata:
  author: Maildoso
  version: "1.2"
---

# Cold email warm-up plan

Give the user a concrete schedule for warming up new mailboxes and starting cold sending. This skill does not require Maildoso MCP and changes nothing.

**Run it when** the user has new mailboxes, asks how long to warm up, what warm-up settings to use, or when they can start sending.

**It returns** a day-by-day table and three short notes: when the target is reached, what to watch, and what the numbers are based on.

## Step 1. Collect inputs

Ask for:

1. Number of mailboxes and their type: Maildoso SMTP, Google Workspace, or other.
2. The warm-up tool they use. Warm-up runs in that tool, not in Maildoso.
3. The start date and the cold email volume they want to reach per day in total.
4. Whether the domains are brand new, already warmed (mailboxes recreated on them), or Maildoso pre-warmed domains.

If the mailbox type or the tool is unknown, ask. For non-Maildoso mailboxes, use the tool's or provider's own published settings and say so; do not invent numbers.

## Step 2. Pick the tool

For Maildoso mailboxes, Maildoso recommends warming up in Instantly, EmailBison or PlusVibe. Do not use the built-in warm-up of Smartlead or Sendkit for Maildoso mailboxes; campaigns can still be sent from those tools, with warm-up running in a second tool ([how warm-up works](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)).

## Step 3. Warm-up phase

All numbers below are Maildoso's published recommendations for Maildoso mailboxes ([daily limits](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account), [how warm-up works](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)), except where marked as a Terms requirement.

- **Length:** at least 14 days before cold campaigns for new mailboxes (a requirement in the [Terms of Service](https://maildoso.ai/resources/terms-of-service)). Mailboxes recreated on an already warmed domain need 3–5 days ([burned or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)). New mailboxes on Maildoso pre-warmed domains may start cold campaigns on the day they are created, and must stay in warm-up while they send.
- **Maildoso SMTP mailboxes:** 80 warm-up emails per mailbox per day from day one in Instantly; 100 in EmailBison (its default cap is 50, so the user asks EmailBison support to raise it and turn off slow warm-up); 50 in PlusVibe; 60–80 in other tools. Turn slow ramp-up (increment per day) off. Reply rate about 45%. Keep the volume steady.
- **Google Workspace mailboxes:** start at 4–5 warm-up emails per day, increase by 5 per day until 25–30, then hold. 30% reply rate.
- **Other mailbox types:** use the warm-up tool's recommended settings for that provider.
- Keep warm-up running after cold sending starts.
- Write the settings in the tool's own terms and tell the user to check the exact field names in their tool.

## Step 4. Cold sending

| | Maildoso SMTP | Google Workspace |
| --- | --- | --- |
| Recommended cold emails per mailbox per day, follow-ups included | 15 | 10 |
| Cold-email limit per mailbox per day in the [Terms of Service](https://maildoso.ai/resources/terms-of-service) | 15 | 30 |
| Recommended total per mailbox per day (warm-up, campaigns, follow-ups and replies) | under 100 | — |
| Mailboxes per domain | 50 recommended | 5 at most |

- Follow-ups count inside the daily cold number, not on top of it.
- Keep each SMTP mailbox's total (warm-up, campaigns, follow-ups and replies) under 100 a day. With 80 warm-up and 15 campaign emails it is about 95. The EmailBison setup at 100 warm-up plus 15 campaign emails is about 115, which Maildoso says is expected and fine.
- A campaign ramp-up (5 a day in week 1, 10 in week 2, then 15) is optional for SMTP mailboxes when warm-up runs at the recommended volume.

Show the calculation: mailboxes × recommended emails per mailbox = daily cold capacity. If capacity is below the user's target, say how many more mailboxes they need, and suggest the `maildoso-infrastructure-planner` skill for the full plan. Never solve a shortfall by raising the volume per mailbox above the recommendation, and never plan above the Terms limit.

## Step 5. What to watch

- Bounce rate and spam complaints in the sequencer; pause a mailbox that shows a sudden jump.
- Mailbox reputation, if the tool or provider shows it. With Maildoso and the Maildoso MCP connected, the `maildoso-health-check` skill reads Google and Microsoft reputation scores.
- Warm-up emails should not land in the user's Master Inbox; with Maildoso, the `maildoso-master-inbox` skill sets up filters.

## The plan

Return a table with columns: date, day number, phase, warm-up emails per mailbox, cold emails per mailbox, total cold emails. Then three short notes: when the user reaches the target, what to watch, and what the numbers are based on (link the sources below).

## Sources

- [What's the daily email limit per email account?](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)
- [How warm-up works and how to start it](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)
- [Terms of Service — Sending Rules](https://maildoso.ai/resources/terms-of-service)
