---
name: maildoso-infrastructure-planner
description: Plan how many sending domains and mailboxes a cold email program needs on Maildoso for a target daily volume, with the math shown, a warm-up timeline and, when the Maildoso MCP server is connected, a check against what the user's plan has left. Use when the user asks how many mailboxes or domains they need, how to scale cold email to a given volume, or how to split volume between Maildoso SMTP and Google Workspace mailboxes.
license: MIT
compatibility: Works on its own. With the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected it also reads the user's current limits.
metadata:
  author: Maildoso
  version: "1.0"
---

# Maildoso infrastructure planner

Turn a sending goal into a concrete setup: how many mailboxes, how many domains, which mailbox type, and when the user can start sending. Always show the calculation so the user can check it.

## Step 1. Get the inputs

Ask only for what is missing:

1. **Target volume** — total cold emails per sending day, including follow-ups. If the input is contacts per month, multiply by planned emails per contact and divide by sending days per month (ask; default to 22 working days and disclose the assumption). Round up; if the schedule has heavier days, size for the peak rather than the monthly average.
2. **Mailbox type** — Maildoso SMTP, Google Workspace, or a mix. If the user has no preference, plan with SMTP and show Google Workspace as an alternative.
3. **Start date** — when they want to begin cold sending.

## Step 2. Apply Maildoso's guidance

| | Maildoso SMTP | Google Workspace |
| --- | --- | --- |
| Cold emails per mailbox per day | about 15 | up to 30 (10 is the cautious choice) |

These are sending recommendations. Mailbox capacity per domain depends on the vendor and domain type. For new domains, ask which mailbox density to plan around or show explicitly labelled estimates at different densities. Do not assume that a standard domain can hold 50 SMTP mailboxes or use a planning density as a verified cap.

## Step 3. Calculate

```
working mailboxes = ceil(daily volume / emails per mailbox per day)
reserve mailboxes = ceil(working mailboxes × reserve rate)
total mailboxes   = working mailboxes + reserve mailboxes
new domains       = ceil(total mailboxes / planned mailboxes per domain)
```

Use a reserve of about 10–20% if appropriate and label it as a planning assumption. When mixing providers, split daily volume first, then size mailboxes, reserves and domains for each provider separately. If the user plans to create mailboxes on existing domains, subtract only confirmed spare capacity for the matching provider before sizing new domains.

Example for a new SMTP setup: 1,500 emails a day at 15 per mailbox need 100 working mailboxes. A 15% reserve brings the total to 115. At an illustrative target of 4 mailboxes per domain, the plan needs `ceil(115 / 4) = 29` domains. The target of 4 is an assumption for this example.

## Step 4. Timeline

New mailboxes should warm up for 14 days before cold sending. Count back 14 days from the target launch and allow time for provisioning before warm-up. If new mailboxes will not be ready in time, propose moving the launch, or starting at a lower volume using mailboxes that have already warmed up.

## Step 5. Check the account (only with the Maildoso MCP server)

If the Maildoso MCP tools are available, call `get_user_stats` and compare the required new resources with `max(0, total - in_use)` for `domains`, `maildoso_accounts` and `google_accounts`. Include the reserve in the mailbox requirement. Report available slots and any shortfall for each resource.

When reusing existing domains, use `list_user_domains` to check their status, provider, `linked_accounts` and `accounts_limit`. Count spare capacity only on suitable domains with a known cap, and note any capacity you could not verify. Plan quota and mailbox capacity on each domain are separate checks.

If the tools are unavailable or a check fails, say what could not be verified. For optional setup, point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api).

Do not quote prices. Prices change; send the user to https://maildoso.ai/pricing.

## The answer

1. The inputs you used, including any assumption.
2. The calculation for each mailbox type.
3. A one-line setup with working and reserve mailboxes, the domain count, and the mailbox density used.
4. The warm-up date and the earliest cold-sending date.
5. What the account has left (or "not checked").

If the user wants to go ahead, offer the `maildoso-domain-buyer` skill to find and register the domains. Never buy, register or create anything from this skill.
