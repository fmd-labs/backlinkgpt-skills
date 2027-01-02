# BacklinkGPT

Connect Claude, Codex or Hermes to your BacklinkGPT workspace to research link opportunities, review outreach and track backlinks. Ten skills cover setup, daily work, finding and assessing prospects, writing pitches, handling replies and deals, link swaps, verification, AI visibility and reporting.

**Who runs this, and what it costs.** FMD Labs runs [BacklinkGPT](https://backlinkgpt.com) and publishes this plugin. The skills lead to that paid service: they work with a BacklinkGPT account and its hosted server. It is free to start. The app, the MCP server, prospect memory, draft checks, Search Console and Bing data and these skills cost nothing. You pay per use for the SEO data tools, AI visibility answers and connected senders, from your workspace's balance. Called without `confirm: true`, a paid tool returns its price and charges nothing. Two costs recur without a new quote: the fee for each connected sender, and AI visibility runs once you turn their schedule on. [Prices](https://backlinkgpt.com/pricing).

## Connect

### Claude

Add BacklinkGPT, connect it, sign in and choose one workspace. In Claude Code, open `/mcp`, choose BacklinkGPT and sign in. The [setup guide](https://backlinkgpt.com/docs/mcp-server) covers other ways to connect. The plugin includes the remote server and all ten skills. Adding the same server twice can duplicate tools.

### Hermes

Needs Hermes 1.0 or newer. The [setup guide](https://backlinkgpt.com/docs/mcp-server) has the steps for Hermes. The plugin brings the ten skills and the BacklinkGPT server. Sign in with `hermes mcp login backlinkgpt`, in the Hermes profile you want to use. It opens your browser, where you pick the workspace. Start a new session and ask "What is my BacklinkGPT workspace status?". If you installed these skills with the skills CLI before, remove those copies, or Hermes has each skill twice.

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

Claude, Codex or Hermes can call these tools once you connect and approve access. Tools that send messages or delete records are marked as destructive, and so are most that overwrite something, so your client can ask you first. Most tools that only spend money or add records are marked as writing, not as destructive. So are `update_sender_warmup` and `update_global_exclusion`. Keep your client's permission prompts on.

- **Send email and LinkedIn messages.** `create_engagement`, `batch_create_engagements`, `queue_touch`, `batch_queue_touches` and `set_follow_up_steps` queue messages that go out as written, without another review in BacklinkGPT. `approve_attempt` and `send_attempt` release a waiting message. Keeping a page again with `batch_set_prospect_verdicts` resumes the outreach that dropping it stopped, if that was in the last 14 days. `update_cadence_policy` can resume sending you paused. `update_attempt`, `reschedule_attempt` and `set_snippet` change messages that are about to go out. `reply_to_conversation` sends a reply at once or at a set time. `create_link_swap` can save a reply that goes out once both links are live, also when `check_link_swap` or `agree_link_swap` finds them live. `update_sender` sends a test email to check a new sender address. Sent messages can't be recalled.
- **Send from your own mailbox, through your client.** Without a connected sender, the skills can send an approved email through the email connector your client already has, for example Gmail. That happens only in a chat with you, never in a scheduled run, and after a yes to the exact message or under a standing approval you gave that names your own mailbox. BacklinkGPT doesn't see that mailbox, so its daily limits, send windows, do-not-contact refusals and address check don't run there, and the email carries no unsubscribe link. The skill tells your agent to check your do-not-contact records itself. The recipient, the full text and the replies are then stored in your workspace with `log_manual_touch`. If you don't want that, your agent gives you the text instead of sending it.
- **LinkedIn runs through your own account.** If you connect a LinkedIn profile in the BacklinkGPT app, invitations and messages are sent from it through an account-connection provider, not through LinkedIn's official API. This is optional. Without a connected profile nothing is sent there. `update_sender` can also switch on a cleanup that withdraws old invitations you sent yourself.
- **Limits on sending.** Daily limits per sender, warm-up, a minimum time between messages and send windows apply to queued messages. `send_attempt` sends an approved message right away and skips the send window. Replies from `reply_to_conversation`, sent at once or at a set time, skip these four. Do-not-contact lists and a check of the text apply to both. None of this covers emails sent from your own mailbox.
- **Open and click tracking.** Emails BacklinkGPT sends from a connected inbox, replies included, record whether the recipient opened them and clicked a link. The result is stored in your workspace. Our [privacy policy](https://backlinkgpt.com/legal/privacy) describes it, but the email itself neither mentions the tracking nor links to the policy. Check whether the law that applies to you asks for a notice or consent. Emails sent from your own mailbox through your client are not tracked by BacklinkGPT.
- **Stop and delete.** `stop_engagement`, `stop_outreach`, `reject_attempt`, `cancel_attempt` and `cancel_link_swap` end outreach, a message or a swap. So can `set_reply_state` (marking a thread done), `take_over_engagement` (it voids unsent drafts), `review_prospect` and `batch_set_prospect_verdicts` (dropping a page), `update_target_page` (turning a page off), and `create_competitor` and `update_competitor` (blocking one). `delete_contact`, `delete_backlink`, `delete_competitor`, `delete_exclusion`, `delete_engagement_note`, `delete_snippet`, `delete_agent_state` and `delete_event_subscription` delete records. `set_search_property` deletes the old property's stored search history when you switch. Marking someone as do not contact with `update_contact` or `stop_outreach` is permanent. `verify_emails` puts an undeliverable address on that list too.
- **Overwrite records.** `create_prospect` replaces an earlier verdict on a page. `log_backlink_checks` saves what your agent saw on a page in its own browser, and that can turn a link live or lost. `update_backlink`, `update_reminder`, `update_message_thread_link`, `set_engagement_tags` and `mark_attempt_sent` change existing records. `update_site_positioning` and `refresh_site_positioning` replace the description of your site. `create_message_import` adds and updates imported messages. `create_ai_visibility_brand`, `update_ai_visibility_brand`, `update_ai_visibility_domain_classes`, `batch_update_ai_visibility_prompts` and `import_ai_visibility_answers` change what AI visibility asks, counts and stores.
- **Change settings and access.** `update_cadence_policy` changes send limits and whether drafts wait for approval. `update_sender_warmup` can skip the warm-up, so senders go straight to their full daily limit. `update_workspace_profile` saves your standing approvals. `create_organization` adds a child workspace whose usage is paid from the parent's balance. `sync_mailbox_thread` copies the email thread with a contact from your connected mailbox into the workspace. `update_global_exclusion` can lift a built-in exclusion, so that site may be contacted again. `create_event_subscription` sends workspace events, contact details included, to a web address you name. `update_event_subscription` can resume that, and `test_event_subscription` and `redeliver_event_subscription` send an event right away.
- **Spend money.** Research tools and AI visibility runs are paid from your BacklinkGPT balance, or in credits on an older subscription. Backlink checks cost money on a pay-as-you-go workspace. They run only when called with `confirm: true`. `update_ai_visibility_settings` can turn on paid scheduled runs, which then run without asking again. Set `monthlyBudgetUsd` to cap them. `create_topup_checkout`, where the client has it, makes a checkout link: nothing is charged until you pay there yourself. `update_deal` records payments to publishers and never makes them.
- **Work on a schedule, only if you set it up.** The plugin creates no jobs by itself. If you ask for scheduled runs, they start without sending: they research, draft and report. A separate run mode can send pitches, follow-ups and simple replies, such as a thank-you or an answer about your site, within limits you approve beforehand. Standing approvals you save can go further, for example accepting a price up to your limit. It is off until you switch it on, and your client's permission prompts still apply.

The ten skills are files in this plugin.

## Where AI is involved

- **Your own agent writes the outreach.** Pitches, follow-ups and replies come from the AI model in Claude, Codex or Hermes.
- **BacklinkGPT also uses AI models**, run by FMD Labs through AI service providers. They sort incoming messages and read replies, with the conversation, shared links and attachments, to recognize answers such as an opt-out or a price. `refresh_site_positioning` has one write the description of your site. During setup one can save a first opportunity with a draft pitch, and `get_conversation` can still show a reply that BacklinkGPT suggested before mid-December 2026. It no longer writes new ones. Nothing these models write is sent unless you or your agent send it.
- **AI visibility shows other companies' AI answers**, for example from ChatGPT, Perplexity or Gemini. They can be wrong.

## Paid links and swaps

The skills can help you agree a link swap or a paid placement. You decide on prices and swaps, one by one or through a standing approval with a limit. Only you ever pay. Google's spam policies cover paid links that pass ranking credit and excessive link exchanges, so a site that uses them can lose rankings. Nothing the skills say is legal or tax advice.

## Business contacts and removal requests

BacklinkGPT finds people’s names, job titles, work email addresses and professional profile URLs on public websites, author and imprint pages, public search results and public professional profiles. We also use licensed business contact and site metrics providers. An email verification provider checks deliverability before BacklinkGPT sends a pitch or follow-up. Workspace members can add contacts and import their own conversations.

For prospect discovery and relevant, low-volume business outreach about a specific page, FMD Labs GmbH and its customers rely on legitimate interests under Article 6(1)(f) GDPR.

If you are listed, email [hello@backlinkgpt.com](mailto:hello@backlinkgpt.com) to object or request removal of your contact data. Pitches and follow-ups that BacklinkGPT sends by email carry an unsubscribe link that stops future outreach. If a message has no such link, reply that you don't want to be contacted, or write to us. We retain a minimal suppression record to honor your opt-out.

## Data and optional services

The plugin declares one remote MCP server at `https://backlinkgpt.com/api/mcp`. We keep prospect data while the outreach and conversation are active, then for a limited time to prevent duplicate contact. You can request deletion at any time. Workspace records such as deal notes follow the contract retention terms in our privacy policy. Imported messages are visible to other members of the selected workspace.

Some workflows can use additional services you authorize separately. Research sends search terms and public URLs to the search, SEO and AI providers BacklinkGPT uses, or to your own. Your agent can open publishers' public pages in its own browser to check a link. You can connect Search Console, Bing and PostHog in the BacklinkGPT app: it then reads your search data, and visits from sites that link to you. You can import selected conversations from Slack, WhatsApp, X or an export. BacklinkGPT doesn't tell the other people in a conversation that you imported or logged it. If you choose delivery outside this chat, your email provider or a messaging service such as Slack, Telegram, Discord or Signal receives the report. Check the destination and who can see it before scheduling delivery.

[Documentation](https://backlinkgpt.com/docs/mcp-server) · [Privacy](https://backlinkgpt.com/legal/privacy) · [Terms](https://backlinkgpt.com/legal/terms)
