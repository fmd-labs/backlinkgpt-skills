# BacklinkGPT

Connect Claude, Codex or Hermes to your BacklinkGPT workspace to research link opportunities, review outreach and track backlinks. Ten skills cover setup, daily work, finding and assessing prospects, writing pitches, handling replies and deals, link swaps, verification, AI visibility and reporting.

**Who runs this, and what it costs.** FMD Labs runs [BacklinkGPT](https://backlinkgpt.com) and publishes this plugin. The skills lead to that paid service: they work with a BacklinkGPT account and its hosted server. It is free to start. The app, the MCP server, prospect memory, draft checks, Search Console and Bing data and these skills cost nothing. You pay per use for the SEO data tools, AI visibility answers and connected senders, from your workspace's balance. Every paid tool quotes its price first. [Prices](https://backlinkgpt.com/pricing).

## Connect

### Claude

Add BacklinkGPT, connect it, sign in and choose one workspace. In Claude Code, open `/mcp`, choose BacklinkGPT and sign in. The [setup guide](https://backlinkgpt.com/docs/mcp-server) covers other ways to connect. The plugin includes the remote server and all ten skills. Adding the same server twice can duplicate tools.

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

## What the tools can do in your name

Claude, Codex or Hermes can call these tools once you connect and approve access. Tools that send, delete or overwrite are marked as destructive, so your client can ask you first. Keep its permission prompts on.

- **Send email and LinkedIn messages.** `create_engagement`, `batch_create_engagements`, `queue_touch`, `batch_queue_touches` and `set_follow_up_steps` queue messages that go out as written, without another review in BacklinkGPT. `approve_attempt` and `send_attempt` release a waiting message. `update_attempt`, `reschedule_attempt` and `set_snippet` change messages that are about to go out. `reply_to_conversation` sends a reply at once or at a set time. `create_link_swap` can save a reply that goes out once both links are live, also when `check_link_swap` or `agree_link_swap` finds them live. `update_sender` sends a test email to check a new sender address. Sent messages can't be recalled.
- **LinkedIn runs through your own account.** If you connect a LinkedIn profile in the BacklinkGPT app, invitations and messages are sent from it through an account-connection provider, not through LinkedIn's official API. This is optional. Without a connected profile nothing is sent there.
- **Limits on sending.** Daily limits per sender, warm-up, a minimum time between messages and send windows apply to queued messages. Replies from `reply_to_conversation`, sent at once or at a set time, skip these four. Do-not-contact lists and a check of the text apply to both.
- **Stop and delete.** `stop_engagement`, `stop_outreach`, `reject_attempt`, `cancel_attempt` and `cancel_link_swap` end outreach, a message or a swap. So can `set_reply_state` (marking a thread done), `take_over_engagement` (it voids unsent drafts), `review_prospect` and `batch_set_prospect_verdicts` (dropping a page), `update_target_page` (turning a page off), and `create_competitor` and `update_competitor` (blocking one). `delete_contact`, `delete_backlink`, `delete_competitor`, `delete_exclusion`, `delete_engagement_note`, `delete_snippet`, `delete_agent_state` and `delete_event_subscription` delete records. `set_search_property` deletes the old property's stored search history when you switch. Marking someone as do not contact with `update_contact` or `stop_outreach` is permanent.
- **Change settings and access.** `update_cadence_policy` changes send limits and whether drafts wait for approval. `update_sender_warmup` can skip the warm-up, so senders go straight to their full daily limit. `update_workspace_profile` saves your standing approvals. `create_organization` adds a child workspace. `create_event_subscription` sends workspace events, contact details included, to a web address you name. `update_event_subscription` can resume that, and `test_event_subscription` and `redeliver_event_subscription` send an event right away.
- **Spend money.** Research tools and AI visibility runs are paid from your BacklinkGPT balance, or in credits on an older subscription. Backlink checks cost money on a pay-as-you-go workspace. They quote a price and run only when called again with `confirm: true`. `update_ai_visibility_settings` can turn on paid scheduled runs. `create_topup_checkout`, where the client has it, makes a checkout link: nothing is charged until you pay there yourself. `update_deal` records payments to publishers and never makes them.
- **Work on a schedule, only if you set it up.** The plugin creates no jobs by itself. If you ask for scheduled runs, they start as drafts only. A separate run mode can send pitches and follow-ups within limits you approve beforehand. It is off until you switch it on, and your client's permission prompts still apply.

The ten skills are files in this plugin.

## Business contacts and removal requests

BacklinkGPT finds people’s names, job titles, work email addresses and professional profile URLs on public websites, author and imprint pages, public search results and public professional profiles. We also use licensed business contact and site metrics providers. An email verification provider checks deliverability before sending. Workspace members can add contacts and import their own conversations.

For prospect discovery and relevant, low-volume business outreach about a specific page, FMD Labs GmbH and its customers rely on legitimate interests under Article 6(1)(f) GDPR.

If you are listed, email [hello@backlinkgpt.com](mailto:hello@backlinkgpt.com) to object or request removal of your contact data. You can also unsubscribe from an outreach email to stop future outreach. We retain a minimal suppression record to honor your opt-out.

## Data and optional services

The plugin declares one remote MCP server at `https://backlinkgpt.com/api/mcp`. We keep prospect data while the outreach and conversation are active, then for a limited time to prevent duplicate contact. You can request deletion at any time. Workspace records such as deal notes follow the contract retention terms in our privacy policy. Imported messages are visible to other members of the selected workspace.

Some workflows can use additional services you authorize separately. Research can send queries and public URLs to your search or SEO provider. You can import selected conversations from Slack, WhatsApp, X or an export. If you choose delivery outside this chat, your email provider or a messaging service such as Slack, Telegram, Discord or Signal receives the report. Check the destination and who can see it before scheduling delivery.

[Documentation](https://backlinkgpt.com/docs/mcp-server) · [Privacy](https://backlinkgpt.com/legal/privacy) · [Terms](https://backlinkgpt.com/legal/terms)
