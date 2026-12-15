---
name: maildoso-connect-own-domain
description: Connect a domain the user already owns (bought at GoDaddy, Namecheap, Dynadot or another registrar) to Maildoso through the Maildoso MCP server — check that the domain is safe to hand over, add it with the right mailbox provider, show the nameservers to set at the registrar, and follow the setup until the domain is active or restart a failed setup. Use when the user wants to use their own domain for cold email in Maildoso, asks which nameservers to set, or has an external domain stuck in setup.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.1"
---

# Connect your own domain to Maildoso

Walk the user through connecting a domain they registered elsewhere. Connecting hands the domain's DNS to Maildoso, so the most important part of this skill is making sure the user understands that before anything changes.

**Run it when** the user wants to use a domain they already own with Maildoso, or asks how to point a domain's nameservers to Maildoso.

**It returns** the list of domains it connected or skipped and why, the exact nameservers to set for each domain, and each domain's current status.

## Safety rules

- Before any tool call that changes account data, show the exact list of changes (what, where, how many) and wait for the user's explicit yes. A yes covers only the list you showed.
- If a write call returns an error or times out, read the current state again before doing anything else; part of the operation may already have happened. Never resend the whole request blindly; send only what is still missing, after a new confirmation.
- Never ask for passwords, API keys or tokens in the chat, and never print them. Tool responses can contain mailbox credentials; leave them out of every answer and table.

## Before you start

Confirm the Maildoso MCP tools are available (for example `get_user_stats`). If they are not, stop and point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). The server URL is `https://mcp.maildoso.com/mcp`. Use the client's supported sign-in or token setup; never ask the user to paste a token into chat.

## Step 1. Check the domain is safe to connect

Ask for the domain names and, for each, confirm with the user ([bring your own domains](https://help.maildoso.ai/en/articles/14166520-bring-your-own-domains-connecting-domains-you-already-own-godaddy-squarespace-spaceship-cloudflare)):

1. **Nothing important runs on it.** Maildoso takes over the nameservers and rewrites the domain's DNS records. Any email, website or other service on the domain stops working. Never connect the user's main company domain.
2. **It is not registered through Cloudflare Registrar.** Those domains are not supported: the nameserver step cannot be completed.
3. **The user can change nameservers at the registrar** within the next 24 hours.

If any answer is no or unclear, stop for that domain and explain why.

## Step 2. Choose the provider and redirect

For each domain, ask which mailboxes will live on it: Maildoso SMTP (`maildoso`) or Google Workspace (`google`). Call `check_provider_availability` with the domains; if `GOOGLE` is false for a domain, it cannot get Google Workspace mailboxes.

Ask whether visitors to each domain should be redirected to the user's main website, and get the exact URL.

## Step 3. Limits

Connected domains do not count toward the plan's domain limit; the mailboxes created on them count toward the mailbox limit. If the user plans mailboxes right away, call `get_user_stats` and report the free mailbox slots (`max(0, total - in_use)`) for the chosen provider.

## Step 4. Confirm and connect

Show a table: domain, provider, redirect URL. Ask the user to confirm the exact list. Then call `create_external_domains` with `domains`, `providers` in the same order and `redirect_to` in the same order (`null` where there is no redirect).

Read `results`: report each `success` and each `failure` with its message. Do not resend a failed domain automatically. If the call errors or times out, call `list_user_domains` filtered by the domain names before doing anything else, and report which domains were added.

## Step 5. Nameservers

Call `list_user_domains` with the returned IDs and read `name_servers` for each domain.

- If `name_servers` is empty, the records are not assigned yet. Say so and check again later.
- Once assigned, show the exact nameservers per domain and ask the user to replace the existing nameservers at their registrar with these within 24 hours. After that window the records expire.

## Step 6. Follow the setup

After the user has changed the nameservers, check `list_user_domains` for `domain_status`. Explain the status with the [domain status glossary](https://help.maildoso.ai/en/articles/16431127-domain-status-glossary-what-your-domain-s-status-means). When the domain is `ACTIVE`, the user can create mailboxes (the `maildoso-bulk-mailboxes` skill helps with that).

- **Missed the 24-hour window:** per the MCP tool description, submitting the domain again with `create_external_domains` issues new nameservers. Ask before you do it and show the new nameservers.
- **Stuck status:** Maildoso's guidance is not to delete, re-add or re-register a domain to fix a status; stuck statuses are resolved by Maildoso. Suggest Maildoso support (live chat on maildoso.ai or the Maildoso Community on Slack) with the domain name. Offer `restart_domain_setup` only if support or the user asks for it, after confirmation.

Do not quote prices; send the user to https://maildoso.ai/pricing.

## Sources

- [Bring your own domains: connecting domains you already own](https://help.maildoso.ai/en/articles/14166520-bring-your-own-domains-connecting-domains-you-already-own-godaddy-squarespace-spaceship-cloudflare)
- [Domain status glossary](https://help.maildoso.ai/en/articles/16431127-domain-status-glossary-what-your-domain-s-status-means)
- [Setting up domains and mailboxes](https://help.maildoso.ai/en/articles/14166643-setting-up-domains-and-mailboxes)
