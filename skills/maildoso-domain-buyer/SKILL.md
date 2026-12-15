---
name: maildoso-domain-buyer
description: Find, check and register cold email sending domains in Maildoso through the Maildoso MCP server — generate name ideas from the user's brand, check which names are free and which mailbox providers (Maildoso SMTP, Google Workspace) accept them, register the chosen ones within the plan's limit and point them to the user's main website. Use when the user wants new sending domains, asks for domain name ideas for cold email, or wants to register domains in Maildoso.
license: MIT
compatibility: Requires the Maildoso MCP server (https://mcp.maildoso.com/mcp) connected in the AI client.
metadata:
  author: Maildoso
  version: "1.1"
---

# Maildoso domain buyer

Help the user pick sending domains that look like their brand, check them, and register them in Maildoso. Registering a domain uses the user's plan, so nothing is registered without the user's explicit yes on the final list.

**Run it when** the user wants new sending domains, domain name ideas for cold email, or to register or connect domains in Maildoso.

**It returns** a table of checked names (availability, provider eligibility, redirect), then the result of each registration and the domains' setup status.

## Safety rules

- Before any tool call that changes account data, show the exact list of changes (what, where, how many) and wait for the user's explicit yes. A yes covers only the list you showed.
- If a write call returns an error or times out, read the current state again before doing anything else; part of the operation may already have happened. Never resend the whole request blindly; send only what is still missing, after a new confirmation.
- Never ask for passwords, API keys or tokens in the chat, and never print them. Tool responses can contain mailbox credentials; leave them out of every answer and table.

## Before you start

Confirm the Maildoso MCP tools are available (for example `get_user_stats`). If they are not, stop and point the user to the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api). The server URL is `https://mcp.maildoso.com/mcp`. Use the client's supported sign-in or token setup; never ask the user to paste a token into chat.

## Step 1. Brief

Ask for:

1. The main brand or website (for example `acme.com`) — sending domains should be recognisably related to it, but never the main domain itself.
2. How many domains they need. If they do not know, offer the `maildoso-infrastructure-planner` skill first.
3. Which mailbox type they plan to use on these domains: Maildoso SMTP, Google Workspace, or both.

## Step 2. Check the limit

Call `get_user_stats` and report the remaining purchase slots as `max(0, domains.total - domains.in_use)`. If the user wants more domains than the plan has free, say so before generating names. Domains connected from another registrar do not count toward the plan's domain limit ([bring your own domains](https://help.maildoso.ai/en/articles/14166520-bring-your-own-domains-connecting-domains-you-already-own-godaddy-squarespace-spaceship-cloudflare)); do not apply the purchase quota to them.

## Step 3. Generate and search names

Suggest names close to the brand: prefixes and suffixes such as `get`, `try`, `hello`, `team`, `mail`, `hq`, or the brand with another common zone such as `.co`, `.io` or `.net`. Avoid hyphens, numbers and names that could be confused with another company.

Call `search_domains` with `domains` as a list of candidates (`add_variations` is an optional number from 0 to 100). Keep only rows with `status: "success"` and `available: "yes"`; availability can also depend on Maildoso's price limits. Exclude the user's main domain from returned variations as well. Leave out these unsupported TLDs: `.ca`, `.app`, `.cloud`, `.site`, `.tech`, `.xyz`, `.eu`, `.us`, `.fr`, `.nl`.

## Step 4. Check providers

Call `check_provider_availability` with `domains` set to the available names. Keep names compatible with the intended provider; if the user wants both providers, plan which domains to use for each. `MAILDOSO` is always `true` in this check; it does not imply the name is available for purchase. `GOOGLE` is the Google Workspace eligibility result.

## Step 5. Confirm the list

Show the final list in a table (name, availability, provider eligibility and redirect URL, if any). Ask the user to confirm the exact names and redirect settings before registering them. Use the main website as the suggested redirect.

## Step 6. Register

1. Call `create_user_domains` with only the confirmed names in `domains`. Pass `redirect_to` as a list in the same order, using `null` where no redirect was confirmed, or omit it if there are no redirects.
2. Read the `results` array. Report `result: "success"` as registration initiated and `result: "failure"` with the returned message. Never treat an accepted request as completed registration, or resend a failed domain automatically.
3. Use `list_user_domains` to check `domain_status`, filtering by the returned IDs when available. Track individual domains rather than polling `task_id`. For a purchased standard domain, `READY` means mailbox creation can begin; report any setup still in progress.

## Connecting a domain the user already owns

If the user wants to use a domain they bought elsewhere:

1. Warn that switching nameservers to Maildoso replaces the domain's DNS and can break existing email and websites. Domains registered through Cloudflare are not supported. Continue only after the user confirms the exact domains, that they are not in use, the provider for each and any redirect settings.
2. Call `create_external_domains` with `domains` and `providers` in matching order (`maildoso` or `google`) and any confirmed `redirect_to` values. Report failures from `results`; success starts setup or indicates that a domain is already configured.
3. For domains being set up, call `list_user_domains` with the successful IDs to read each domain's `name_servers` and status. If `name_servers` is empty, say they are pending and check again later. Once assigned, show the exact nameservers per domain, ask the user to set them at their registrar within 24 hours, and use `list_user_domains` to check for `ACTIVE`.

If a registration call returns an error or times out, call `list_user_domains` with the requested names before anything else: some domains may already be registered. Report what exists, and offer to register only the missing names after a new confirmation.

Do not quote prices; send the user to https://maildoso.ai/pricing.

## Sources

- [Setting up domains and mailboxes](https://help.maildoso.ai/en/articles/14166643-setting-up-domains-and-mailboxes)
- [Bring your own domains](https://help.maildoso.ai/en/articles/14166520-bring-your-own-domains-connecting-domains-you-already-own-godaddy-squarespace-spaceship-cloudflare)
- [Domain status glossary](https://help.maildoso.ai/en/articles/16431127-domain-status-glossary-what-your-domain-s-status-means)
- [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api)
