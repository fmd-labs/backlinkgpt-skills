---
name: link-building-report
description: Write a weekly or monthly link-building report from BacklinkGPT data. Use when the user asks "how is link building going", "weekly report", "what did we win", "what did we spend", "did our links help rankings or AI answers", "reply rate this month", or as the Monday job of the routine. Pulls get_outreach_kpis, list_backlinks, list_deals, get_authority_growth, get_source_report, Search Console and Bing (list_search_console_link_impacts), AI visibility (get_ai_visibility_overview, list_ai_visibility_link_impacts), then compares sources and sets next week's plan.
metadata:
  version: "3.1.0"
  updated: "2026-12-18"
---

# Link-building report

A report answers five questions in this order: what did we win and what did it cost, is the pipeline healthy, did any of it move search, did it move AI answers, and what changes next week. One screen, numbers first, no filler. Every page named in the report carries its full metrics (domain rating, site and page organic traffic, AI citations of that exact URL), or "not measured".

Default window: the last 7 days against the 7 before. Monthly: the last 28 days against the 28 before (Search Console works best on 28-day windows).

## 1. Gather

Reading your own data is free.

- `get_workspace_status`: the prospect pool and links won. `get_balance`: what the period's metered calls cost.
- `get_outreach_kpis` twice, once per window: messages sent, prospects contacted, replies, reply rate, bounces, engagements started, links won. LinkedIn adds invites sent and accepted; quote the accept rate as given.
- `list_backlinks` with `view: "won"` and `sinceDays`: links won in the window; with `view: "won"` alone, every won link for the totals (DR, followed share, target page, price where recorded). Without a view it is the whole backlink profile, links the crawler found included.
- `get_authority_growth`: domain rating, referring domains and organic traffic over the window, with the days won links went live.
- `check_backlink` on links won in the window and on links not checked in the last 30 days. Report each as live, lost, or unreachable. Unreachable means the page could not be read (blocked); it is not a lost link.
- `get_source_report`: per sourcing channel, the prospects kept, contacted, replied and won. Its channels are coarser than the sources you note in each rationale, so the source split below comes from your rationales and agent state.
- `list_inbox_items` with the `inbox` view: anything still unanswered, with how long it has waited.
- `list_deals`: every deal and its stage (negotiating, agreed, invoice received, paid, awaiting placement, live), with the agreed and paid amounts. Spend comes from here, never from summing stored backlink costs (they can be empty or placeholders). `unpaidOnly` and `placementPending` give what is owed each way.
- With a sender connected: `list_engagements` for live sequences, and `get_outreach_history` for what went out.
- Search Console and Bing, from the tools below (or an export the user shares when they aren't connected). Without either, leave the Search section out and say why.
- The Search Console and Bing tools (free). Only the site as a whole compares two windows: `get_search_console_overview` and `get_bing_overview` with `days` set to the window return it and the window before (the default window ends on the last day Search Console has finalized, `finalThrough`, or on Bing's newest stored day, since both run a few days behind; a Search Console site without recent impressions reads zeros, not an old busy period, and when the Bing overview has a `note`, pass it on: Bing has reported nothing for weeks). Pages come as their current numbers only: `list_search_console_pages` with `pageUrl` per target page (the stored last 28 days) and `list_bing_pages`. `list_search_console_queries` and `list_bing_queries` are the site's queries, not split by page: never present them as a target page's queries or a page's trend. The one per-page before and after is `list_search_console_link_impacts`, for what each won link did to its target page. Quote its `reading` as given: `measured` and `baseline_clipped` (a shorter baseline that won't fill in) are settled, `partial` will still move, and `low_volume`, `not_enough_data`, `no_search_data`, `before_history`, `not_tracked` and `too_early` are not results. Not connected: they say so in `connection.message` or `note`; pass it on.
- AI visibility, when set up: `get_ai_visibility_overview` for both windows (share of answers naming the brand, per engine, competitors' share), and `list_ai_visibility_link_impacts` for what won links did to the answers citing their pages. Quote its `reading` as given; `too_early` and `low_volume` are not results. Answers without a live web search are reported apart.
- Agent state (`get_agent_state`, namespace `routine`, key `sources`): which source each contacted prospect came from, and spend per source.

## 2. Read the numbers honestly

- **Reply rate** is per prospect contacted, counted once however many messages follow. Compare windows of equal length.
- **Search impact** lags. A new link usually shows in Search Console after 2 to 8 weeks, if at all. Report movement on the pages that won links, never claim a link caused it, and name other likely causes (a content update, seasonality, a Google update) when you know them.
- **One week is noisy.** With fewer than 20 prospects contacted, say the sample is small instead of drawing conclusions.
- **Lost links**: a link that disappears within weeks of a paid placement is a deal problem, not an SEO one. Flag it for the user with the thread, and whether payment went out.

## 3. Compare sources

Group the prospects contacted in the last 30 days by their source (`ai_citation`, `competitor_intersection`, `serp`, `resource_search`, `unlinked_mention`, `nofollow_upgrade`, `search_console`, `user`). For each: contacted, replied, won, spend. The source with the most replies and wins per dollar spent gets more of next week's budget; a source with 20+ contacts and no replies gets less. Write the new mix back with `set_agent_state` (key `sources`).

## 4. Write the report

```markdown
# Link building, <site>: week of <date>

**Won**: <n> links (<n> followed), <n> live in total. **Replies**: <n> (<rate>% of <n> contacted, <up/down> from <rate>%). **Spent**: <links paid> on links, <metered> on data.

## Wins
| Page | DR | Site/mo | Page/mo | AI citations | Target page | Followed | How (paid, swap, earned) | Price |
| ... |

## Pipeline
- Contacted: <n> new prospects, <n> follow-ups sent, <n> bounced
- Replies waiting: <n> (oldest <hours> h)
- Deals: <n> negotiating, <n> agreed, <n> awaiting placement, <n> paid and not live

## Search
Site: <clicks> clicks (<vs prev>), <impressions> impressions, average position <position>, <dates> (Search Console); Bing <clicks> clicks (<vs prev>).

| Target page | Clicks, last 28 days | Impressions | Avg position | Links won (all time) | Link impact (reading) |
| ... |
<one sentence on what moved, with the lag caveat when relevant>

## AI answers
Brand named in <x>% of answers (<vs prev>), <engines>. Links with an AI reading: <page: reading, lift>.

## What worked
<the source comparison in two lines>

## Needs you
- <payments to make, institutions or fees to decide, lost paid links, competitors to classify>

## Next week
- <sourcing mix, target pages to push, anything to change in the workspace profile>
```

Keep it under a page. Leave a section out when it has nothing in it. Numbers as they come from the tools, rounded sensibly; no estimates presented as data.

## 5. Deliver

In the chat, or by email to the user through their mail connector (only to the user, never to a third party). In a routine, the report is the run's summary. Save the source mix and the report date in agent state.
