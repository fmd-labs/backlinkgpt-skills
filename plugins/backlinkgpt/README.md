# BacklinkGPT

Connect Claude, Codex or Hermes to your BacklinkGPT workspace to research link opportunities, review outreach and track backlinks. Ten skills cover setup, daily work, finding and assessing prospects, writing pitches, handling replies and deals, link swaps, verification, AI visibility and reporting.

**Who runs this, and what it costs.** FMD Labs runs [BacklinkGPT](https://backlinkgpt.com) and publishes this plugin. The skills lead to that paid service: they work with a BacklinkGPT account and its hosted server. It is free to start. The app, the MCP server, prospect memory, draft checks, Search Console and Bing data and these skills cost nothing. You pay per use for the SEO data tools, AI visibility answers and connected senders, from your workspace's balance. Every paid tool quotes its price first. [Prices](https://backlinkgpt.com/pricing).

## Connect

### Claude

This is the full integration. The separate Claude Directory edition provides read-only reports and two reporting skills.

In Claude Code, use the [BacklinkGPT setup guide](https://backlinkgpt.com/docs/mcp-server) to choose your installation method. If you already have this plugin, open `/mcp`, choose BacklinkGPT and sign in. The plugin includes the remote server and all ten skills. Adding the same server twice can duplicate tools.

### Hermes

Needs Hermes 1.0 or newer. In a terminal, in the Hermes profile you want to use:

```bash
hermes plugins install https://github.com/fmd-labs/backlinkgpt-skills/tree/main/plugins/backlinkgpt --enable
hermes mcp login backlinkgpt
```

The first command installs the ten skills and the BacklinkGPT server. If the plugin is already installed, run `hermes plugins update backlinkgpt` instead. The second opens the sign-in in your browser, where you pick the workspace. Start a new session and ask "What is my BacklinkGPT workspace status?". If you installed these skills with the skills CLI before, remove those copies, or Hermes has each skill twice.

You don't need `hermes mcp add`. If you added BacklinkGPT that way before, Hermes keeps using your entry and applies this plugin's trust setting to it, unless the entry sets its own.

What to expect in Hermes:

- **It asks before every BacklinkGPT tool call, reads included.** The plugin marks the server as untrusted, because its tools can send messages, spend balance and delete records. Hermes then ignores the server's read-only labels.
- **You answer per tool**: Once, Session or Always. The terminal calls Always "Add to permanent allowlist". It is saved in the profile and also covers later scheduled runs.
- **Where nobody can answer, an unapproved tool is refused.** That includes scheduled (cron) runs. Before you schedule a job, run its prompt in a chat in the same profile and choose Always only for the free reads and `set_agent_state`, which saves the routine's notes. Keep Once for everything that sends, spends, deletes or changes records. The scheduled run then reads, drafts and reports. Sending stays in the chat with you.
- **Updating from a version before 0.7.0**: jobs you already scheduled need these approvals too, and they can no longer send on their own.

The [scheduling guide](skills/backlinkgpt-onboarding/references/scheduling.md) has the prompts and the full list.

## Try it

- Show my BacklinkGPT outreach numbers for the last 30 days.
- Which prospects did we keep most recently in BacklinkGPT, and why?
- Summarize the pending BacklinkGPT drafts without sending anything.

## Permissions and costs

Access follows your workspace permissions. The full server can change sending policies and workspace access, create and delete records, import conversations, and queue and send email and LinkedIn messages through connected accounts. Sending and scheduling can reach real people through connected accounts. Metered research uses your workspace balance or credits. Review the tool’s quote before confirming paid work.

## Business contacts and removal requests

BacklinkGPT finds people’s names, job titles, work email addresses and professional profile URLs on public websites, author and imprint pages, public search results and public professional profiles. We also use licensed business contact and site metrics providers. An email verification provider checks deliverability before sending. Workspace members can add contacts and import their own conversations.

For prospect discovery and relevant, low-volume business outreach about a specific page, FMD Labs GmbH and its customers rely on legitimate interests under Article 6(1)(f) GDPR.

If you are listed, email [hello@backlinkgpt.com](mailto:hello@backlinkgpt.com) to object or request removal of your contact data. You can also unsubscribe from an outreach email to stop future outreach. We retain a minimal suppression record to honor your opt-out.

## Data and optional services

The plugin declares one remote MCP server at `https://backlinkgpt.com/api/mcp`. We keep prospect data while the outreach and conversation are active, then for a limited time to prevent duplicate contact. You can request deletion at any time. Workspace records such as deal notes follow the contract retention terms in our privacy policy. Imported messages are visible to other members of the selected workspace.

Some workflows can use additional services you authorize separately. Research can send queries and public URLs to your search or SEO provider. You can import selected conversations from Slack, WhatsApp, X or an export. If you choose delivery outside this chat, your email provider or a messaging service such as Slack, Telegram, Discord or Signal receives the report. Check the destination and who can see it before scheduling delivery.

[Documentation](https://backlinkgpt.com/docs/mcp-server) · [Privacy](https://backlinkgpt.com/legal/privacy) · [Terms](https://backlinkgpt.com/legal/terms)
