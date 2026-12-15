---
name: maildoso-bulk-mailboxes
description: Create many Maildoso mailboxes at once through the Maildoso MCP server from a list or CSV of sender names — pick the domains, split the mailboxes evenly across them, build addresses that look like real people, check the plan and per-domain limits and each domain's providers before sending one request, and report which mailboxes are active. Use when the user wants to create mailboxes in bulk, add senders to new domains, or upload a CSV of names to Maildoso.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.1"
---

# Create Maildoso mailboxes in bulk

Turn a list of sender names into mailboxes spread across the user's domains. Maildoso rejects the whole request if a single address is invalid, so the work is in checking everything first and sending one clean request.

**Run it when** the user wants to create many mailboxes at once, has a list or CSV of sender names, or asks to fill their domains with mailboxes.

**It returns** the confirmed list with totals per domain before creating anything, then how many mailboxes are `active`, still in setup or `failed`, and the next steps.

## Safety rules

- Before any tool call that changes account data, show the exact list of changes (what, where, how many) and wait for the user's explicit yes. A yes covers only the list you showed.
- If a write call returns an error or times out, read the current state again before doing anything else; part of the operation may already have happened. Never resend the whole request blindly; send only what is still missing, after a new confirmation.
- Never ask for passwords, API keys or tokens in the chat, and never print them. Tool responses can contain mailbox credentials; leave them out of every answer and table.

## Before you start

Confirm the Maildoso MCP tools are available (for example `get_user_stats`). If they are not, stop and point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). The server URL is `https://mcp.maildoso.com/mcp`. Use the client's supported sign-in or token setup; never ask the user to paste a token into chat.

## Step 1. Brief

Ask for:

1. **Sender names** — a list or CSV with first and last names (and, optionally, the exact address they want). Use real-looking names of people who represent the user's company.
2. **Mailbox type** — Maildoso SMTP (`maildoso`) or Google Workspace (`google`).
3. **How many mailboxes** — total, or per sender.
4. **Which domains** — or let the skill pick from the user's active domains.

If names or the mailbox type are missing, ask; do not invent sender names.

## Step 2. Check limits and domains

1. Call `get_user_stats`. Mailboxes left = `max(0, total - in_use)` for `maildoso_accounts` or `google_accounts`. This is the plan limit. If the request needs more, say so and stop or reduce the plan with the user.
2. Call `list_user_domains`. Use only domains with `domain_status` `ACTIVE` (or `READY` for a newly purchased domain) whose `available_providers` include the chosen provider.
3. For each domain, free places = `accounts_limit - linked_accounts` when both are present. If `accounts_limit` is missing, do not assume there is no limit; stay within Maildoso's numbers: 50 Maildoso SMTP mailboxes per domain is the recommendation, 5 Google Workspace mailboxes per domain is the maximum ([setting up domains and mailboxes](https://help.maildoso.ai/en/articles/14166643-setting-up-domains-and-mailboxes), [daily limits](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)).

## Step 3. Build the list

- Split mailboxes evenly across the chosen domains rather than filling one domain first.
- Build addresses from the names, for example `firstname@`, `firstname.lastname@`, `f.lastname@`. Use only Latin letters, digits and `.`, `-`, `_`.
- Remove duplicates. Call `lookup_email_accounts` with `keyword` or `domains_ids` and `short: true` to make sure no address already exists.
- Leave `password` empty; Maildoso generates a strong password. Do not ask the user for one.

Show the final list as a table (address, first name, last name, domain, provider) with the totals per domain, and ask the user to confirm.

## Step 4. Create

Call `create_email_accounts` once with the confirmed `accounts` list.

- **Rejected request:** per the MCP tool description, a rejected request creates nothing. Read the error, fix the named addresses with the user and send the corrected list after a new confirmation.
- **Error or timeout without a clear rejection:** call `lookup_email_accounts` for the same domains before anything else. Report which addresses now exist and offer to create only the missing ones.

Mailboxes start in a setup status and usually become `active` within minutes. Check with `lookup_email_accounts` filtered by the new IDs or `status`, and report how many are `active`, still in setup, or `failed` ([mailboxes stuck in setup](https://help.maildoso.ai/en/articles/15434859-mailboxes-show-failed-setup-awaiting-pending-or-already-exists-or-nothing-happened-after-creating-them)). Never show passwords or connection details in the chat.

## Step 5. Next steps

- New mailboxes warm up for at least 14 days before cold sending ([how warm-up works](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)); the `cold-email-warmup-plan` skill builds the schedule.
- After warm-up: 15 cold emails per Maildoso SMTP mailbox per day (recommendation and Terms limit), 10 per Google Workspace mailbox (recommendation; the Terms limit is 30), follow-ups included ([daily limits](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)).
- To connect mailboxes to a sequencer, the user exports the login details from the Maildoso dashboard (Email accounts → Export accounts) or uses Maildoso's sequencer export; Google Workspace mailboxes connect through OAuth ([uploading mailboxes to a cold email tool](https://help.maildoso.ai/en/articles/14166556-how-do-i-upload-emails-to-my-cold-email-tool)). Do not copy credentials from tool responses into the chat.

Do not quote prices; send the user to https://maildoso.ai/pricing.

## Sources

- [Setting up domains and mailboxes](https://help.maildoso.ai/en/articles/14166643-setting-up-domains-and-mailboxes)
- [What's the daily email limit per email account?](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)
- [Mailboxes stuck in setup](https://help.maildoso.ai/en/articles/15434859-mailboxes-show-failed-setup-awaiting-pending-or-already-exists-or-nothing-happened-after-creating-them)
- [How do I upload emails to my cold email tool?](https://help.maildoso.ai/en/articles/14166556-how-do-i-upload-emails-to-my-cold-email-tool)
