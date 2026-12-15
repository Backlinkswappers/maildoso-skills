---
name: maildoso-master-inbox
description: Set up a Maildoso Master Inbox through the Maildoso MCP server — create one forwarding address, attach the user's cold email mailboxes to it so all replies arrive in one place, and add filters that keep automated warm-up emails from tools such as Instantly, Smartlead or lemwarm out of it. Use when the user wants all replies in one inbox, asks how to forward Maildoso mailboxes, or gets flooded with warm-up emails in their inbox.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.1"
---

# Set up a Maildoso Master Inbox

Collect the replies from many sending mailboxes into one inbox and keep warm-up traffic out of it.

**Run it when** the user wants one inbox for all replies, asks to set up or fix forwarding, or sees warm-up emails among real replies.

**It returns** what is already set up, the confirmed changes, and at the end the forwarding address, how many mailboxes are attached and which warm-up tools are filtered.

## Safety rules

- Before any tool call that changes account data, show the exact list of changes (what, where, how many) and wait for the user's explicit yes. A yes covers only the list you showed.
- If a write call returns an error or times out, read the current state again before doing anything else; part of the operation may already have happened. Never resend the whole request blindly; send only what is still missing, after a new confirmation.
- Never ask for passwords, API keys or tokens in the chat, and never print them. Tool responses can contain mailbox credentials; leave them out of every answer and table.

## Before you start

Confirm the Maildoso MCP tools are available (for example `get_user_stats`). If they are not, stop and point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). The server URL is `https://mcp.maildoso.com/mcp`. Use the client's supported sign-in or token setup; never ask the user to paste a token into chat.

## Step 1. Look at what exists

1. Call `list_forwarding_accounts` to see existing forwarding addresses and which mailboxes are attached to each.
2. Call `list_warmup_services` to see which warm-up tools are already filtered.

Tell the user what is already set up before proposing changes.

## Step 2. Choose the forwarding address

Two kinds exist ([forwarding addresses and the Master Inbox](https://help.maildoso.ai/en/articles/14166580-forwarding-addresses-and-the-master-inbox-smtp-vs-google-workspace-missing-replies-other-tools)):

- **Master Inbox on Maildoso** (`MASTER`, default): a new mailbox `username@maildoso.email` with a generated password.
- **The user's own address** (`EXTERNAL`): any address the user already reads. It can be attached only to Google Workspace mailboxes; Maildoso SMTP mailboxes cannot forward to it.

If the user has Maildoso SMTP mailboxes, recommend a `MASTER` address. Ask for the username and, optionally, a first and last name. After confirmation, call `create_forwarding_account`. An address the user already has is rejected, which makes retrying safe.

Do not print the password from the response. Tell the user where to find the login details: Master Inbox page in the Maildoso dashboard → click the row to expand it.

## Step 3. Attach mailboxes

Ask which mailboxes to attach: all of them, the ones on certain domains, or a list. Find their IDs with `lookup_email_accounts` (`short: true`, `domains_ids` or `keyword`). Show the list with the count and ask for confirmation.

Call `update_forwarding_accounts` with pairs of `email_id` and `forward_id`. Per the MCP tool description, the whole request is rejected if one pair is not allowed (for example a Maildoso SMTP mailbox paired with an `EXTERNAL` address); fix that pair and send again after confirmation. After an error or timeout, call `list_forwarding_accounts` and compare the attached mailboxes with the request before resending anything.

## Step 4. Keep warm-up emails out

Ask which warm-up tools the user runs on these mailboxes. Supported `system_id` values: `instantly`, `smartlead`, `lemwarm`, `trulyinbox`, `allegrow`, `supersend`, `manyreach`, `nureply`, `mailivery` and `custom`.

- For each tool, ask for the tag or keyword that tool adds to its warm-up emails and pass it in `warmup_meta.warmup_exclude`. Use `create_warmup_services` for new tools and `update_warmup_services` (with `warmup_id`) to change existing ones; each tool can be added only once.
- **Smartlead** also needs a Smartlead API key. Do not ask for it in the chat. Ask the user to set up the Smartlead filter in the Maildoso dashboard instead: Master Inbox → Set Up WarmUp filters → Smartlead ([warm-up filters](https://help.maildoso.ai/en/articles/14166602-warmup-filters)).
- To stop filtering a tool, `delete_warmup_service` after confirmation.

Filters only change what is forwarded to the Master Inbox; filtered warm-up emails stay in the individual mailbox.

## Step 5. Check

Call `list_forwarding_accounts` and `list_warmup_services` again and report: the forwarding address, how many mailboxes are attached, and which warm-up tools are filtered.

Detaching all mailboxes or deleting a forwarding address stops forwarding; the mailboxes themselves are kept. Ask before doing either.

## Sources

- [Forwarding addresses and the Master Inbox](https://help.maildoso.ai/en/articles/14166580-forwarding-addresses-and-the-master-inbox-smtp-vs-google-workspace-missing-replies-other-tools)
- [How to connect and view Master Inbox emails](https://help.maildoso.ai/en/articles/14166593-how-to-connect-and-view-master-inbox-emails)
- [Warmup filters](https://help.maildoso.ai/en/articles/14166602-warmup-filters)
