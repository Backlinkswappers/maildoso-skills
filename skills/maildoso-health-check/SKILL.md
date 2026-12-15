---
name: maildoso-health-check
description: Audit the health of a Maildoso cold email setup through the Maildoso MCP server — burned or poor mailbox reputation at Google and Microsoft, suspended or failed mailboxes, domains stuck in setup, failed exports to sequencers such as Instantly or Smartlead — and turn it into a short report with a fix for each problem. Use when the user asks to check, audit or review their Maildoso mailboxes, domains or deliverability, asks why emails go to spam, or asks which mailboxes to pause or replace.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.1"
---

# Maildoso health check

Check a Maildoso account the way Maildoso's support team would, then tell the user what is wrong, how many mailboxes it affects, and what to do about each problem. This skill only reads data. It never deletes, pauses or creates anything.

**Run it when** the user asks to check, audit or review their Maildoso mailboxes, domains or deliverability, asks why emails go to spam, or asks which mailboxes to pause or replace.

**It returns** a short report: a summary line per problem area, each problem with the affected mailboxes or domains and the fix, and what could not be checked.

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

New mailboxes warm up for at least 14 days before cold sending ([how warm-up works](https://help.maildoso.ai/en/articles/15435524-how-warmup-works-and-how-to-start-it)).

In the report, say for each number whether it is a recommendation, a Terms limit or a plan limit. For mailbox capacity on an existing domain, use `accounts_limit` and `linked_accounts` from `list_user_domains` when available. An unknown cap is not an unlimited cap. Do not guess the user's volume; ask if it matters for the answer.

## The report

Write the report in this order, and keep it short:

1. **Summary** — one line per problem area with the number of affected mailboxes or domains, or "No problems found".
2. **Problems and fixes** — for each problem: what it is, which mailboxes or domains (list up to 10, then "and N more"), and the fix.
3. **What was not checked** — anything you could not read, for example because of a tool error.

For burned mailboxes, recommend pausing cold sending from them and keeping warm-up running, as described in [Maildoso's guide to burned or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds). A "burned" label inside a sequencer's own warm-up pool is not the same as the reputation score Maildoso reports; use the Maildoso score ([how reputation scores work](https://help.maildoso.ai/en/articles/15870067-mailbox-reputation-scores-google-score-microsoft-score-and-how-the-reputation-check-works)). Only suggest shifting volume where healthy mailboxes have spare sending capacity. Recheck reputation before resuming; do not promise a recovery time for a specific mailbox. The detailed per-mailbox warm-up data is in the Insights tab of the Maildoso dashboard.

Never call tools that change account data as part of this skill. If the user asks to act on findings, treat that as a separate request.

Maildoso support is available in the live chat on maildoso.ai and in the Maildoso Community on Slack.

## Sources

- [Mailbox reputation scores](https://help.maildoso.ai/en/articles/15870067-mailbox-reputation-scores-google-score-microsoft-score-and-how-the-reputation-check-works)
- [Mailbox statuses](https://help.maildoso.ai/en/articles/16202094-my-mailbox-shows-inactive-or-was-deactivated-what-each-mailbox-status-means) and [mailboxes stuck in setup](https://help.maildoso.ai/en/articles/15434859-mailboxes-show-failed-setup-awaiting-pending-or-already-exists-or-nothing-happened-after-creating-them)
- [Domain status glossary](https://help.maildoso.ai/en/articles/16431127-domain-status-glossary-what-your-domain-s-status-means)
- [Burned, blacklisted or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)
- [What's the daily email limit per email account?](https://help.maildoso.ai/en/articles/14166577-what-s-the-daily-email-limit-per-email-account)
