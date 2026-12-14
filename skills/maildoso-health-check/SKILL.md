---
name: maildoso-health-check
description: Audit the health of a Maildoso cold email setup through the Maildoso MCP server — burned or poor mailbox reputation at Google and Microsoft, suspended or failed mailboxes, domains stuck in setup, failed exports to sequencers such as Instantly or Smartlead — and turn it into a short report with a fix for each problem. Use when the user asks to check, audit or review their Maildoso mailboxes, domains or deliverability, asks why emails go to spam, or asks which mailboxes to pause or replace.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.0"
---

# Maildoso health check

Check a Maildoso account the way Maildoso's support team would, then tell the user what is wrong, how many mailboxes it affects, and what to do about each problem. This skill only reads data. It never deletes, pauses or creates anything.

## Before you start

Confirm the Maildoso MCP tools are available (for example `get_user_profile`). If they are not, stop and point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). The server URL is `https://mcp.maildoso.com/mcp`. Never ask the user to paste a token into chat.

Page through mailbox lookups with `limit` and `offset`, using `meta.current` and `meta.total` to advance and stop. Use only fields needed for the audit. Full lookup responses also include mailbox credentials: never repeat, export or include them in the report. If a page fails, mark that section as incomplete.

## Step 1. Account overview

1. Call `get_user_profile`. If `is_blocked` is true, report that first and tell the user to contact Maildoso support; the rest of the audit can still run.
2. Call `get_user_stats`. Report used vs. total for domains, Maildoso mailboxes and Google Workspace mailboxes (`available = total - in_use`).

## Step 2. Reputation

Call `lookup_email_accounts` with the `reputations` filter, one problem group at a time:

- `google:burned`, `microsoft:burned` — the mailbox has a burned reputation score at that provider; this does not measure where every live message landed.
- `google:poor`, `microsoft:poor` — the mailbox is at risk.

For each group, count the mailboxes and list their domains. Compare with the domain's total mailbox count before saying most are affected. Treat a cluster as a signal to investigate the domain, not proof of a domain-wide cause.

Mailboxes marked `unmeasured` have no score yet. Do not treat them as healthy or unhealthy.

## Step 3. Mailbox status

Call `lookup_email_accounts` with the `status` filter for the problem statuses below and explain each one in plain words:

| Status | What it means | What to do |
| --- | --- | --- |
| `failed` | Setup did not finish | Contact Maildoso support with the mailbox addresses |
| `pending`, `setup_awaiting`, `setup_processing` | Setup is pending or in progress | Show `created_at` if present; it gives the mailbox's age, not the time it entered this status |
| `suspended_domain_expired` | The domain expired, so the mailbox does not send | Renew the domain in the Maildoso dashboard |
| `suspended_prewarmed_domain_paused` | Over the pre-warmed domain limit | Get back within the limit of the plan |
| `suspended_technical_issue` | Suspended for another reason | Contact Maildoso support |
| `deletion_scheduled` | Scheduled for removal | Show `cancellation_at` as an estimate, if available |

## Step 4. Domains

Call `list_user_domains`. Show domains with a `domain_status` other than `ACTIVE` and include `status_updated_at` when present. Distinguish normal progress (`ORDERED`, `PROCESSING`, `READY`) from failures or expiration.

For an external domain waiting for nameservers, show `name_servers` if assigned and tell the user to check them at their registrar. If no records are assigned yet, say so. For a failed setup, recommend the appropriate fix or support; keep this audit read-only.

## Step 5. Sequencer exports

Page through `lookup_email_accounts` without a `sequencer_status` filter. That filter only checks a mailbox's latest export across all connections. Instead, inspect `exported_to_sequencers`, which contains the latest export per connection, and report entries with `status: "failed"`. Group by `sequencer_name` and `error_message`; if no message is available, say so. Count unique affected mailboxes separately from failed connections.

## Step 6. Sending setup

If the user tells you their daily volume or sequencer settings, compare them with Maildoso's guidance:

- Maildoso SMTP mailboxes: about 15 cold emails per mailbox per day.
- Google Workspace mailboxes: up to 30 emails per mailbox per day (10 is the cautious choice).
- New mailboxes: warm up for 14 days before cold sending.

These are sending recommendations. For mailbox capacity on an existing domain, use `accounts_limit` and `linked_accounts` from `list_user_domains` when available. An unknown cap is not an unlimited cap. Do not guess the user's volume; ask if it matters for the answer.

## The report

Write the report in this order, and keep it short:

1. **Summary** — one line per problem area with the number of affected mailboxes or domains, or "No problems found".
2. **Problems and fixes** — for each problem: what it is, which mailboxes or domains (list up to 10, then "and N more"), and the fix.
3. **What was not checked** — anything you could not read, for example because of a tool error.

For burned mailboxes, recommend pausing them in the sequencer. Only suggest shifting volume where healthy mailboxes have spare sending capacity. Recheck reputation before resuming; do not promise a recovery time. The detailed per-mailbox warm-up data is in the Insights tab of the Maildoso dashboard.

Never call tools that change account data as part of this skill. If the user asks to act on findings, treat that as a separate request.

Maildoso support is available in the live chat on maildoso.ai and in the Maildoso Community on Slack.
