# Maildoso Agent Skills

Eleven public [Agent Skills](https://agentskills.io/) for Maildoso users and cold email teams.

## Install

```sh
npx skills add Backlinkswappers/maildoso-skills
```

List the skills without installing or install just one:

```sh
npx skills add Backlinkswappers/maildoso-skills --list
npx skills add Backlinkswappers/maildoso-skills --skill maildoso-health-check
```

Installation is project-local by default. Add `-g` to install for your user across projects.

| Skill | What it does | Maildoso MCP |
| --- | --- | --- |
| [Burned mailbox recovery](skills/burned-mailbox-recovery/) | Separate real placement problems from labels, find the cause, rest or replace | Not required |
| [Cold email copy check](skills/cold-email-copy-check/) | Rewrite cold emails for replies and deliverability | Not required |
| [Cold email deliverability audit](skills/cold-email-deliverability-audit/) | Review DNS authentication, copy and sending practices | Not required |
| [Cold email warm-up plan](skills/cold-email-warmup-plan/) | Day-by-day warm-up and launch schedule with Maildoso settings | Not required |
| [Create Maildoso mailboxes in bulk](skills/maildoso-bulk-mailboxes/) | Turn a list of sender names into mailboxes across your domains | Required |
| [Connect your own domain](skills/maildoso-connect-own-domain/) | Connect a domain registered elsewhere and set its nameservers | Required |
| [Maildoso domain buyer](skills/maildoso-domain-buyer/) | Find, register and connect sending domains | Required |
| [Maildoso health check](skills/maildoso-health-check/) | Read mailbox reputation, statuses and sequencer export failures | Required |
| [Maildoso infrastructure planner](skills/maildoso-infrastructure-planner/) | Estimate domains, mailboxes and warm-up time | Optional quota and capacity checks |
| [Maildoso Master Inbox setup](skills/maildoso-master-inbox/) | Forward replies to one inbox and filter out warm-up emails | Required |
| [Delete Maildoso mailboxes safely](skills/maildoso-safe-offboarding/) | Delete mailboxes or wind down a domain without surprises | Required |

For account access, connect `https://mcp.maildoso.com/mcp` separately using the [Maildoso MCP setup guide](https://help.maildoso.ai/en/articles/16306972-ai-integrations-use-maildoso-in-chatgpt-claude-claude-code-codex-or-cursor-mcp-server-and-api).

These skills are available under the [MIT License](LICENSE).
