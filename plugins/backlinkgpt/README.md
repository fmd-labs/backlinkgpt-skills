# BacklinkGPT

Connect Claude to your BacklinkGPT workspace to research link opportunities, review outreach and track backlinks. Ten skills cover setup, daily work, finding and assessing prospects, writing pitches, handling replies and deals, link swaps, verification, AI visibility and reporting.

## Connect

In Claude on the web or desktop, open BacklinkGPT in the plugin directory and choose Connect. Sign in to BacklinkGPT and select the workspace you want Claude to access.

To install directly in Claude Code, run these commands in your terminal.

```bash
claude plugin marketplace add https://github.com/fmd-labs/backlinkgpt-skills
claude plugin install backlinkgpt@backlinkgpt-skills
```

Then run `/mcp` in Claude Code, choose BacklinkGPT and sign in. The plugin includes the remote server configuration. Adding the same URL manually is unnecessary.

## Try it

- Show my outreach numbers for the last 30 days.
- Which prospects did we keep most recently, and why?
- Summarize the pending drafts without sending anything.

## Permissions and costs

Access follows your workspace permissions. Sending and scheduling can reach real people through connected accounts. Metered research uses your workspace balance or credits. Review the tool’s quote before confirming paid work.

## Data and optional services

The plugin declares one remote MCP server at `https://backlinkgpt.com/api/mcp`. BacklinkGPT can store contact names, email addresses, outreach history and deal notes for the duration of the service contract. Imported messages are visible to other members of the selected workspace.

Some workflows can use additional services you authorize separately. Research can send queries and public URLs to your search or SEO provider. You can import selected conversations from Slack, WhatsApp, X or an export. If you choose delivery outside this chat, your email provider or a messaging service such as Slack, Telegram, Discord or Signal receives the report. Check the destination and who can see it before scheduling delivery.

[Documentation](https://backlinkgpt.com/docs/mcp-server) · [Privacy](https://backlinkgpt.com/legal/privacy) · [Terms](https://backlinkgpt.com/legal/terms)
