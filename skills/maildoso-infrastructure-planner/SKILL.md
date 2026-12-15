---
name: maildoso-infrastructure-planner
description: Plan how many sending domains and mailboxes a cold email program needs on Maildoso for a target daily volume, with the math shown, a warm-up timeline and, when the Maildoso MCP server is connected, a check against what the user's plan has left. Use when the user asks how many mailboxes or domains they need, how to scale cold email to a given volume, or how to split volume between Maildoso SMTP and Google Workspace mailboxes.
license: MIT
compatibility: Works on its own. With the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected it also reads the user's current limits.
metadata:
  author: Maildoso
  version: "1.1"
---

# Maildoso infrastructure planner

Turn a sending goal into a concrete setup: how many mailboxes, how many domains, which mailbox type, and when the user can start sending. Always show the calculation so the user can check it. This skill only reads data; it never buys, registers or creates anything.

**Run it when** the user asks how many mailboxes or domains they need, how to reach a daily or monthly volume, or how to split volume between mailbox types.

**It returns** the inputs and assumptions, the calculation per mailbox type, a one-line setup, the warm-up and launch dates, and what the account has left (or "not checked").

## Step 1. Get the inputs

Ask only for what is missing:

1. **Target volume** — total cold emails per sending day, including follow-ups. If the input is contacts per month, multiply by planned emails per contact (Maildoso recommends 2–3; use the user's number if they give one) and divide by sending days per month (ask; default to 22 working days and disclose the assumption). Round up; if the schedule has heavier days, size for the peak rather than the monthly average.
2. **Mailbox type** — Maildoso SMTP, Google Workspace, or a mix. If the user has no preference, plan with SMTP and show Google Workspace as an alternative.
3. **Start date** — when they want to begin cold sending.
4. **Domains** — new domains, domains already in the account, or Maildoso [pre-warmed domains](https://help.maildoso.ai/en/articles/18296734-pre-warmed-domains-beta-what-they-are-pricing-and-how-to-get-them).

If the volume or the mailbox type is missing and the user does not answer, stop and say what is needed; do not guess a volume.

## Step 2. Apply Maildoso's numbers

| | Maildoso SMTP | Google Workspace |
| --- | --- | --- |
| Recommended cold emails per mailbox per day, follow-ups included | 15 | 10 |
| Cold-email limit per mailbox per day in the [Terms of Service](https://maildoso.ai/resources/terms-of-service) | 15 | 30 |
| Recommended total per mailbox per day (warm-up, campaigns, follow-ups and replies) | under 100 | — |
| Mailboxes per domain | 50 recommended | 5 at most |

Keep the three kinds of numbers apart when you talk to the user:

- **Recommendation** — Maildoso's advice ([daily limits](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account), [setting up domains and mailboxes](https://help.maildoso.ai/en/articles/14166643-setting-up-domains-and-mailboxes)).
- **Terms limit** — what the Terms of Service allow. Maildoso's servers do not block sending above it, but the Sending Rules are conditions of the Deliverability Guarantee and of prorated refunds.
- **Plan limit** — the domain and mailbox slots in the user's subscription. Read them with `get_user_stats`; for a domain's own mailbox cap use `accounts_limit` from `list_user_domains` when present. An unknown cap is not an unlimited cap.

Plan with the recommended numbers, never with the Terms ceiling. For SMTP mailboxes, the 50-per-domain figure is a recommendation; use a lower density if the user prefers, and say which one you used.

## Step 3. Calculate

```
working mailboxes = ceil(daily volume / recommended emails per mailbox per day)
reserve mailboxes = ceil(working mailboxes × reserve rate)
total mailboxes   = working mailboxes + reserve mailboxes
new domains       = ceil(total mailboxes / planned mailboxes per domain)
```

The reserve (about 10–20%) is a planning assumption, not a Maildoso rule; label it as such. When mixing providers, split daily volume first, then size mailboxes, reserves and domains for each provider separately. If the user plans to create mailboxes on existing domains, subtract only confirmed spare capacity for the matching provider before sizing new domains.

Example for a new SMTP setup: 1,500 emails a day at 15 per mailbox need 100 working mailboxes. A 15% reserve brings the total to 115. At the recommended 50 mailboxes per domain the plan needs `ceil(115 / 50) = 3` domains; at a more conservative 25 per domain it needs 5. The same volume on Google Workspace at the recommended 10 a day needs 150 working mailboxes and, at 5 per domain, at least 30 domains before the reserve.

## Step 4. Timeline

The Terms of Service require at least 14 days of warm-up for new mailboxes before cold campaigns ([how warm-up works](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)). Count back 14 days from the target launch and allow time for provisioning before warm-up. Mailboxes on pre-warmed domains can start on the day they are created, within the per-mailbox limits. If new mailboxes will not be ready in time, propose moving the launch, or starting at a lower volume using mailboxes that have already warmed up.

## Step 5. Check the account (only with the Maildoso MCP server)

If the Maildoso MCP tools are available, call `get_user_stats` and compare the required new resources with `max(0, total - in_use)` for `domains`, `maildoso_accounts` and `google_accounts`. Include the reserve in the mailbox requirement. Report available slots and any shortfall for each resource. Domains the user connects from another registrar do not use the plan's domain slots; the mailboxes on them do.

When reusing existing domains, use `list_user_domains` to check their status, provider, `linked_accounts` and `accounts_limit`. Count spare capacity only on suitable domains with a known cap, and note any capacity you could not verify. Plan quota and mailbox capacity on each domain are separate checks.

If the tools are unavailable or a check fails, say what could not be verified and finish the plan without it. For optional setup, point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). Never ask for a token in the chat.

Do not quote prices. Prices change; send the user to https://maildoso.ai/pricing.

## The answer

1. The inputs you used, including any assumption.
2. The calculation for each mailbox type.
3. A one-line setup with working and reserve mailboxes, the domain count, and the mailbox density used.
4. The warm-up date and the earliest cold-sending date.
5. What the account has left (or "not checked").

If the user wants to go ahead, offer the `maildoso-domain-buyer` skill to find and register the domains.

## Sources

- [What's the daily email limit per email account?](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)
- [Setting up domains and mailboxes](https://help.maildoso.ai/en/articles/14166643-setting-up-domains-and-mailboxes)
- [How warm-up works and how to start it](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)
- [Terms of Service — Sending Rules](https://maildoso.ai/resources/terms-of-service)
- Maildoso team guidance, not yet in the Help Center: 2–3 emails per contact.
