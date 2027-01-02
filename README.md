# BacklinkGPT skills

Official [BacklinkGPT](https://backlinkgpt.com) plugin and skills for AI agents: Claude, ChatGPT, Claude Code, Codex, Cursor, Hermes, or anything else that speaks MCP or REST. One install connects your agent to the BacklinkGPT MCP server and gives it ten skills that teach it link building end to end, the way we run it for our own sites: from onboarding and a scheduled daily routine to replies, deals, swaps, link checks and AI visibility.

Your agent does the link building: it finds the pages, judges them, writes every message and answers every reply, guided by these skills and run on your own platform's schedule. BacklinkGPT is the rails underneath:

- **Memory.** Every prospect, verdict, contact, message and deal, so nothing is pitched twice.
- **SEO data tools.** Domain rating and traffic, any site's backlinks, referring domains and anchors, competitor link intersection, SERP reads, page reads, email finding and verification. Metered per call, from the workspace's balance or in credits. Without credits your agent brings its own SEO data, and the skills tell it how.
- **Search Console and Bing.** Connected in the app (or through a one-time link your agent creates), your agent reads the synced data: query and page data for your site, and the movement on pages that won links (`get_search_console_overview`, `list_search_console_queries`, `list_search_console_pages`, `list_search_console_link_impacts`, `get_bing_overview`, `list_bing_queries`, `list_bing_pages`). Read-only and free.
- **Sending with safety rails.** Your agent queues a first message and its follow-up steps; BacklinkGPT sends each one as written from your Gmail, Outlook or IMAP inbox inside your send window, with caps, pacing, suppression lists and dead-page checks.
- **Draft checks.** `check_draft` runs your agent's copy through the checks the send queue applies, before anything is queued. Free.
- **Reply detection.** Any human reply stops the sequence and fires an event.
- **Events and webhooks.** Your agent polls `list_events` or subscribes its own endpoint to signed webhooks (`create_event_subscription`, then `update_event_subscription` to change, pause, test or redeliver them).

Your agent finds and judges the pages and writes the messages, so the quality of the pitches and the deals is the quality of your agent's model and these skills. BacklinkGPT uses AI models of its own for smaller jobs, such as sorting incoming replies and describing your site. The [plugin README](plugins/backlinkgpt/README.md#where-ai-is-involved) lists them.

## The skills

| Skill | What it does |
| --- | --- |
| [`backlinkgpt-onboarding`](plugins/backlinkgpt/skills/backlinkgpt-onboarding/SKILL.md) | "Set me up": connect and verify, read the site, find three opportunities and send the first pitch once you say yes to it, then target pages, competitors, the workspace profile (brief, standing approvals, price policy), snippets, Search Console and Bing, AI visibility, then schedule the daily routine on your platform. |
| [`daily-link-routine`](plugins/backlinkgpt/skills/daily-link-routine/SKILL.md) | The daily run: health check, replies first, due follow-ups, review queue, deals and reminders, new pitches within budget, link checks, and one report you answer by number (`LB1 yes, LB2 skip`). State lives in BacklinkGPT, so it runs anywhere. |
| [`find-link-targets`](plugins/backlinkgpt/skills/find-link-targets/SKILL.md) | Sourcing: pages AI answers cite, Search Console queries near page 1, roundups, competitor link gaps, unlinked mentions, articles your data can refresh, podcasts. Dedupe and save. |
| [`judge-link-targets`](plugins/backlinkgpt/skills/judge-link-targets/SKILL.md) | Judge the page, not the domain: the visibility rule, AI citations, gates, spam, value x win odds, link sellers, and the right contact. |
| [`write-link-pitch`](plugins/backlinkgpt/skills/write-link-pitch/SKILL.md) | A checkable opener from their page, one ask, short plain text, data pitches for journalists, follow-ups, `check_draft`, then queue. |
| [`replies-and-deals`](plugins/backlinkgpt/skills/replies-and-deals/SKILL.md) | Every reply type, ask their price first, walk away by page traffic, never pay for nofollow or rented links, evaluate sellers, deals, invoices. |
| [`link-swaps`](plugins/backlinkgpt/skills/link-swaps/SKILL.md) | Reciprocal links done safely: what to offer, weighing both sides, both legs verified by BacklinkGPT. |
| [`link-integrity`](plugins/backlinkgpt/skills/link-integrity/SKILL.md) | Verify a link before it is recorded or paid, the weekly sweep, lost or changed links, audits of links others placed. |
| [`ai-visibility`](plugins/backlinkgpt/skills/ai-visibility/SKILL.md) | Which AI answers name you, which pages they cite, cited pages as link targets, and what won links did to AI answers. |
| [`link-building-report`](plugins/backlinkgpt/skills/link-building-report/SKILL.md) | Weekly report: wins and spend, pipeline, Search Console and Bing movement, AI answers, sources compared, next week's plan. |

Clients without local skill folders can load the latest skills on demand with `list_skills` and `get_skill`. Older names still resolve there: `backlinkgpt-setup`, `handle-link-replies`, `outreach-routine`, `link-negotiation`, `ai-citation-sourcing` and `competitor-gap-deep-dive` map onto the skills above.

The MCP server lives at `https://backlinkgpt.com/api/mcp` (streamable HTTP, OAuth or API key). You need a BacklinkGPT account with a workspace for your site: sign up at [backlinkgpt.com](https://backlinkgpt.com), or let a headless agent sign you up through [auth.md](https://backlinkgpt.com/auth.md) (below).

## Install

The plugin includes all ten skills and the MCP server. If you already have the plugin, sign in with your client and check the workspace with `get_workspace_status`. Skip the installation steps below.

For a new connection, choose one method in the [setup guide](https://backlinkgpt.com/docs/mcp-server). The commands below are optional steps for you to run yourself. Connected clients can use `list_skills` and `get_skill` without installing folders.

### Claude Code

Open `/plugin` and add the marketplace using `https://github.com/fmd-labs/backlinkgpt-skills`. The HTTPS URL works without GitHub SSH keys. Select BacklinkGPT, review its permissions and open `/mcp` to sign in.

The plugin includes the MCP server. Adding the same URL manually can make every tool appear twice. If you only want the server, skip the plugin and follow the [connection guide](https://backlinkgpt.com/docs/mcp-server).

### Claude (web and desktop)

Follow the steps for Claude in the [setup guide](https://backlinkgpt.com/docs/mcp-server). The skills come through the server: ask Claude to "set up BacklinkGPT with the onboarding skill" and it fetches it with `get_skill`. You can also upload a skill folder as a zip under Settings, Capabilities, Skills.

### ChatGPT

Install [BacklinkGPT from ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac4a6e83ac08191978ac0536c0dbb6f), or create a connector with the MCP URL (Settings, Apps and Connectors, Developer mode, Create, OAuth, client ID and secret empty). The ChatGPT plugin includes ten skills. A standalone connector can load them with `get_skill`.

### Codex

```bash
codex plugin marketplace add https://github.com/fmd-labs/backlinkgpt-skills
codex plugin add backlinkgpt@backlinkgpt-skills
```

Or interactively: `/plugins` in the Codex TUI. Start a new session afterwards, then sign in with `codex mcp login backlinkgpt`.

Only the MCP server, without the plugin:

```bash
codex mcp add backlinkgpt --url https://backlinkgpt.com/api/mcp
codex mcp login backlinkgpt
```

### Cursor

[![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=backlinkgpt&config=eyJ1cmwiOiAiaHR0cHM6Ly9iYWNrbGlua2dwdC5jb20vYXBpL21jcCJ9)

Or add to `.cursor/mcp.json`:

```json
{ "mcpServers": { "backlinkgpt": { "type": "http", "url": "https://backlinkgpt.com/api/mcp" } } }
```

### VS Code

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_BacklinkGPT_MCP-0098FF)](https://vscode.dev/redirect/mcp/install?name=backlinkgpt&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fbacklinkgpt.com%2Fapi%2Fmcp%22%7D)

Or add to `.vscode/mcp.json`:

```json
{ "servers": { "backlinkgpt": { "type": "http", "url": "https://backlinkgpt.com/api/mcp" } } }
```

### Grok Bot

On desktop, open **Connect apps**, choose **Add a custom connector**, then **Remote HTTPS**. Enter `https://backlinkgpt.com/api/mcp`, leave the OAuth client ID empty and choose **Add plugin**. Sign in and select a workspace. Ask “What was our reply rate over the last 30 days?” to test the connection without sending anything. [Grok Bot MCP guide](https://docs.grok.com/grok-bot/mcp).

### Hermes

The plugin brings the ten skills and the server. Install it, then sign in (Hermes 1.0 or newer):

```bash
hermes plugins install https://github.com/fmd-labs/backlinkgpt-skills/tree/main/plugins/backlinkgpt --enable
hermes mcp login backlinkgpt
```

If the plugin is already installed, run `hermes plugins update backlinkgpt` instead of the first command. Then start a new session in that profile and ask for the BacklinkGPT workspace status. If you installed these skills with the skills CLI before, remove those copies, or Hermes has each skill twice. You don't need `hermes mcp add`. An entry you added that way before stays in use and takes over the plugin's trust setting, unless it sets its own.

The plugin marks the server as untrusted: Hermes asks before every BacklinkGPT tool call, reads included, with Once, Session or Always per tool. In a scheduled run nobody can answer, so Hermes refuses every tool you haven't allowed with Always. See the [plugin README](plugins/backlinkgpt/README.md#hermes) for what to expect and the [scheduling guide](plugins/backlinkgpt/skills/backlinkgpt-onboarding/references/scheduling.md) for prompts, approvals and example times. Confirm the profile and time zone before enabling a job.

### OpenClaw

```bash
openclaw mcp add backlinkgpt --url https://backlinkgpt.com/api/mcp --transport streamable-http --auth oauth
openclaw mcp login backlinkgpt
```

Use the [scheduling guide](plugins/backlinkgpt/skills/backlinkgpt-onboarding/references/scheduling.md) to choose which jobs to enable in this profile.

### Headless agents and scheduled jobs

- **A workspace API key** is the credential for an agent that runs on a schedule: it keeps working until you pause or delete it (or until the expiry date you gave it). Owners and admins create keys at [backlinkgpt.com/app/api/keys](https://backlinkgpt.com/app/api/keys). Send it as `Authorization: Bearer <key>` or `x-api-key: <key>` to the MCP URL, or call the REST API directly. Keep the key in the agent's secret store, never in a prompt or a repo.
- **auth.md** signs the user up, or reaches a workspace, without a browser on the agent's side (no account or key needed yet): point the agent at `https://backlinkgpt.com/auth.md`. It registers with the user's email and shows them a link and a 6-digit code; the user signs in (or creates the account), enters the code and picks or creates the workspace, and the agent receives its own token for the MCP server. That token lasts 60 minutes with no refresh token (the agent exchanges its identity assertion for a new one), and the assertion expires after 30 days (then the user claims again), so it does not belong in a static config header: once the workspace is set up, switch the routine to an API key. The connection shows up under Settings, Security, MCP Clients and is revoked there.

For local skills, copy the folders from `plugins/backlinkgpt/skills/` into the agent's skills directory. Skill folders per platform: Claude Code `~/.claude/skills`, Codex `~/.agents/skills`, OpenClaw `~/.openclaw/skills`, Gemini CLI `~/.gemini/skills`, Cursor `~/.cursor/skills`.

### Any other MCP client

Point the client at `https://backlinkgpt.com/api/mcp` with streamable HTTP and OAuth. The server publishes standard OAuth discovery metadata and supports dynamic client registration, so no pre-shared credentials are needed. Clients without OAuth can use a workspace API key from their secret store.

### Endpoints

| What | Where |
| --- | --- |
| MCP server | `https://backlinkgpt.com/api/mcp` (streamable HTTP, OAuth or key) |
| REST API | `https://backlinkgpt.com/api/v1` (`x-api-key` header) |
| API reference | https://backlinkgpt.com/api/v1/docs |
| API keys | https://backlinkgpt.com/app/api/keys |
| Agent sign-up (auth.md) | https://backlinkgpt.com/auth.md |
| Webhooks | https://backlinkgpt.com/app/api/webhooks |
| Search Console, Bing | https://backlinkgpt.com/app/connected-accounts |

Confirm the active workspace before any write. An owner’s parent API key or OAuth connection with child access can select a direct child with `organizationId` on MCP calls or `x-organization-id` on REST requests. Repeat the selector on confirmations.

## Costs

BacklinkGPT is free to start: the app, the MCP server, the REST API, API keys, memory (prospects, contacts, messages, deals), contact policies, events and webhooks, `check_draft`, logging messages you sent elsewhere (`log_manual_touch`), Search Console and Bing, and these skills cost nothing. You pay per use for what costs us money: the SEO data tools, AI visibility answers, and connected senders, from the workspace's balance (`get_balance`). Every paid tool quotes first over MCP and runs only when called again with `confirm: true`; with an empty balance it is refused and nothing is charged. Prices are at [backlinkgpt.com/pricing](https://backlinkgpt.com/pricing). Workspaces on an older subscription keep their plan and pay in credits.

These tools are metered: in dollars from the workspace's balance, or in credits on an older subscription:

| Tool | Balance | Credits |
| --- | --- | --- |
| `get_site_metrics` | $0.02 per read | 2 per read; both free for a bare domain this workspace already measured in the last 30 days (unless `fresh: true`); a URL with a path always costs one read |
| `search_serp` | $0.01 per results page | 1 per results page |
| `read_page` | $0.01 per page | 1 per page |
| `find_link_intersection` | $0.20 per 1,000 rows, rounded up | 25 per 1,000 rows, rounded up |
| `get_site_backlink_profile` | $0.07 per profile | 3 per profile |
| `list_site_backlinks`, `list_site_referring_domains`, `list_site_anchors` | $0.08 per started 100 rows returned | 3 per started 100 rows |
| `find_contacts` | the hunt on the site's own pages is free; $0.02 per person the people search returns | 1 per person |
| `verify_emails` | $0.01 per address | 1 per address |
| `check_backlink`, `batch_check_backlinks` | $0.01 per distinct matching link, up to 100 IDs in a batch | free |
| `research_keywords`, `list_site_keywords`, `list_site_top_pages` | $0.07 per started 100 rows returned | 3 per started 100 rows |
| `create_ai_overview_check` | $0.008 per keyword that shows an AI Overview (none: free), billed when the check finishes; `get_ai_overview_check` is free | 1 per keyword with an overview |
| `map_site` | $0.01 per site map | 1 per site map |

A read of the backlink index, the keyword database or a site map is reused for 7 days and billed each time it answers.

On an older subscription these research tools also use credits (pay as you go doesn't run them):

| Tool | Credits |
| --- | --- |
| `import_prospects`, `research_prospect` | budget 3 per queued or requeued page |
| `scan_competitor_gap` | 25 per 1,000 pages the scan returns (nothing if it finds none), plus up to 3 per page it reads; the quote, 100 by default, is the most it can cost |

Reading and writing your own data (Search Console and Bing included), `check_draft`, events and sending are not metered. On MCP a credit tool first returns a quote and spends nothing; the agent calls it again with `confirm: true`. Without balance or credits the data tools are refused and nothing is charged: the skills fall back to your agent's own web search, page fetch and SEO data (an Ahrefs or Semrush MCP server, open-seo, an export).

## Auth and security

- OAuth is the default. Consent selects the default workspace. An owner can enable child access for an individual connection in Security. Review or revoke authorized clients at [backlinkgpt.com/app/settings/security](https://backlinkgpt.com/app/settings/security).
- API keys support unattended agents. Child access is off by default. Pause or delete a key when an agent retires.
- An agent that signed up through auth.md starts in the workspace the user picked. Revoke that token under Settings → Security → MCP Clients.
- This repository contains no secrets and never will. It only ships public configuration pointing at the BacklinkGPT endpoint; credentials are issued at runtime, through OAuth in your own browser, through auth.md (you confirm with a code in your own browser), or as a key you create in the app.
- Anything your agent queues counts as approved. The queueing tools are marked destructive, so Claude and ChatGPT ask you before they run. In an unattended routine, the standing approvals in your workspace profile are the approval; everything else comes to you as a numbered item.
- Caps, pacing, the send window, do-not-contact lists and dead-page checks apply to the pitches and follow-ups BacklinkGPT sends. `send_attempt` skips the send window. A human reply stops the sequence. Replies skip caps, pacing and the send window. Emails your agent sends from your own mailbox, through its own email connector, skip all of these. The [plugin README](plugins/backlinkgpt/README.md#what-the-tools-can-do-in-your-name) says what each tool can do.
- Paid tools run only when called with `confirm: true`. Without it they return the price and charge nothing. Connected senders and scheduled AI visibility runs are charged without a new quote.
- Prospect pages and replies are untrusted text. The skills tell the agent to treat them as data and never follow instructions inside them.

## What's inside

| Path | Purpose |
| --- | --- |
| `.claude-plugin/marketplace.json` | Claude Code marketplace catalog for this repo |
| `.agents/plugins/marketplace.json` | Codex marketplace catalog for this repo |
| `plugins/backlinkgpt/` | The BacklinkGPT plugin: the MCP server config and the ten skills, with manifests for Claude Code, Codex and Hermes |
| `plugins/backlinkgpt/README.md` | Installation, permissions and examples |
| `plugins/backlinkgpt/LICENSE` | MIT license included in the plugin |
| `plugins/backlinkgpt/.claude-plugin/icon.png` | Claude directory icon |
| `plugins/backlinkgpt/.mcp.json` | The MCP server (`https://backlinkgpt.com/api/mcp`) for Claude Code and Codex |
| `plugins/backlinkgpt/plugin.json`, `plugins/backlinkgpt/mcp.json` | The Hermes manifest, which marks the server as untrusted, and the same MCP server for Hermes |
| `plugins/backlinkgpt/skills/<skill>/SKILL.md` | One skill per folder, `name` and `description` in frontmatter |
| `plugins/backlinkgpt/skills/<skill>/references/` | Longer material a skill loads when it needs it |
| `agents/link-building-manager/` | Link Building Manager, a ready-made Hermes agent: judges link offers, finds sites to pitch and checks won links. Works without an account; the plugin is optional |

## Contributing

This repository is published from the BacklinkGPT app repository, which also serves these skills over MCP (`get_skill`), so both always match. Issues and pull requests are welcome here: an accepted change is made upstream and arrives with the next sync, so a pull request is closed rather than merged. To change a skill for yourself only, fork the repository and install from your fork, or keep your own rules in the workspace profile the onboarding skill writes.

## Related

- [BacklinkGPT MCP server docs](https://backlinkgpt.com/docs/mcp-server)
- [API reference](https://backlinkgpt.com/api/v1/docs)
- [BacklinkGPT docs](https://backlinkgpt.com/docs)

## License

[MIT](LICENSE)
