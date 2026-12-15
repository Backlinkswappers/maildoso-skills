---
name: maildoso-safe-offboarding
description: Safely delete Maildoso mailboxes or wind down a sending domain through the Maildoso MCP server — find exactly which mailboxes will go, warn that their messages are deleted for good, handle the Google Workspace rule that all mailboxes of a domain are deleted together at the end of the paid period, and check each mailbox's final status and date. Use when the user wants to delete mailboxes, remove burned mailboxes, stop using a domain, or reduce the number of mailboxes in Maildoso.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.1"
---

# Delete Maildoso mailboxes safely

Deleting mailboxes cannot be undone and removes all their messages. This skill makes sure the user deletes exactly what they mean to, in the way Maildoso accepts.

**Run it when** the user wants to delete mailboxes, remove burned mailboxes, stop using a domain, or reduce the number of mailboxes.

**It returns** the exact list to delete with counts per domain and provider before anything happens, then each mailbox's final status (`deleted` or `deletion_scheduled` with its date).

## Safety rules

- Before any tool call that changes account data, show the exact list of changes (what, where, how many) and wait for the user's explicit yes. A yes covers only the list you showed.
- If a write call returns an error or times out, read the current state again before doing anything else; part of the operation may already have happened. Never resend the whole request blindly; send only what is still missing, after a new confirmation.
- Never ask for passwords, API keys or tokens in the chat, and never print them. Tool responses can contain mailbox credentials; leave them out of every answer and table.

## Before you start

Confirm the Maildoso MCP tools are available (for example `get_user_stats`). If they are not, stop and point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). The server URL is `https://mcp.maildoso.com/mcp`. Use the client's supported sign-in or token setup; never ask the user to paste a token into chat.

## Step 1. Understand the goal

Ask what the user wants to achieve:

- **Replace burned mailboxes** — Maildoso's guidance is to pause cold sending and keep warm-up running first; most low-reputation mailboxes recover, and a mailbox is permanently burned only if a placement test still shows no inbox placement at Google and Microsoft after the pause ([burned or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)). The `burned-mailbox-recovery` skill covers that decision.
- **Reduce the number of mailboxes** — which ones, and on which domains.
- **Stop using a domain** — all mailboxes on it.

## Step 2. Find the mailboxes

Use `lookup_email_accounts` with `domains_ids`, `keyword`, `reputations` or `status` to build the exact list. Leave out mailboxes already `deletion_scheduled` unless needed for the Google Workspace rule below.

Show a table: address, provider, domain, status, and whether the mailbox is still attached to a sequencer (`exported_to_sequencers`). Tell the user to stop any campaigns that use these mailboxes first.

## Step 3. Explain what will happen

Before asking for confirmation, say clearly:

1. **Messages are deleted for good.** Anything the user wants to keep must be saved first.
2. **Maildoso SMTP mailboxes** are deleted right away.
3. **Google Workspace mailboxes** are deleted by domain ([Google Workspace mailboxes](https://help.maildoso.ai/en/articles/16431131-google-workspace-mailboxes-buying-4-week-billing-forwarding-deleting-by-domain-changing-the-address)): one request must include every Google Workspace mailbox of that domain that is not already deleted or scheduled. They are scheduled for deletion at the end of the paid period and normally keep working until then; the date is an estimate and can change. Scheduling a mailbox does not by itself free its place in the Google Workspace limit.
4. After its Google Workspace mailboxes are deleted, a domain may stop offering Google Workspace for new mailboxes.

If the user wants to delete only some Google Workspace mailboxes of a domain, explain that this is not possible and offer to keep them all or delete them all.

## Step 4. Confirm

Show the final list with counts per domain and provider and ask the user to type an explicit yes. Do not delete without it.

## Step 5. Delete

Call `delete_email_accounts_by_ids` with `accounts_ids`.

- **409 `domain_mailboxes_incomplete`**: the request missed Google Workspace mailboxes of a domain. Normally nothing was changed, but if a mailbox was added to the domain during the request, some mailboxes may already be cancelled. Read all the domains and mailboxes of the request again with `lookup_email_accounts`, show the user the missing mailboxes from `detail.domains`, and send a revised list only after a new confirmation.
- **409 `mailboxes_in_setup`**: a Google Workspace mailbox of that domain is still being set up, so that domain's Google Workspace mailboxes were not scheduled; the other mailboxes in the request were processed. Wait until setup finishes, read the domain's mailboxes again and send its full set after a new confirmation.
- After any 409, read every domain and mailbox of the request again before reporting anything.

## Step 6. Report

For each mailbox, report `status`: `deleted` (removed now) or `deletion_scheduled` with `cancellation_at` as the expected date. Remind the user to remove these mailboxes from their sequencer.

If the deletion call times out or returns an error other than the ones above, call `lookup_email_accounts` for the same mailbox IDs before anything else and report what was deleted or scheduled. Never resend the full list blindly.

To delete a whole domain, including its Google Workspace mailboxes immediately, the user deletes the domain in the Maildoso dashboard; this skill does not delete domains.

## Sources

- [Google Workspace mailboxes: billing, forwarding, deleting by domain](https://help.maildoso.ai/en/articles/16431131-google-workspace-mailboxes-buying-4-week-billing-forwarding-deleting-by-domain-changing-the-address)
- [Burned, blacklisted or low-reputation mailboxes](https://help.maildoso.ai/en/articles/15849916-mailboxes-or-domains-show-as-burned-blacklisted-or-low-reputation-what-it-means-how-we-help-and-refunds)
- [Mailbox statuses](https://help.maildoso.ai/en/articles/16202094-my-mailbox-shows-inactive-or-was-deactivated-what-each-mailbox-status-means)
