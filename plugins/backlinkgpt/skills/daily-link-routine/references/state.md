# State between runs

A scheduled run starts with no memory. Everything it must know lives in BacklinkGPT, so the routine works in a cloud task, a chat app or a container with no disk, and two platforms can share one workspace.

## Where each kind of fact goes

| Fact | Tool | Why there |
| --- | --- | --- |
| A date something must happen ("nudge if silent by", "check placement on", "invoice expected") | `create_reminder` on the engagement or conversation; `list_reminders` with `due: true` each run; `update_reminder` done or snoozed | Shows up in `get_agent_status` and on the thread in `list_replies_waiting` |
| Deal terms, price, invoice, payment, walk-away for one thread | `update_deal` (and `set_deal_stage`); read with `list_deals`, `get_deal` | BacklinkGPT checks placement after a payment and reads it in reports |
| A fact about one engagement ("they only swap with DR 60+", "editor on leave until March") | `add_engagement_note` | Travels with the engagement |
| A label to filter by (`paid`, `swap`, `big-site`, `waiting:user`) | `set_engagement_tags`; `list_engagements` with `tag` | One call finds them all |
| Text reused in many messages (stats line) | `set_snippet` | Updates every waiting message at send time |
| Everything else the routine needs | `set_agent_state` / `get_agent_state` | Any JSON, versioned |

Never keep in agent state what one of the other tools holds: two copies drift.

## Agent state keys (namespace `routine`)

| Key | Value |
| --- | --- |
| `run:<YYYY-MM-DD>:<mode>` | `{ "startedAt": "...", "status": "running" or "done", "spend": 1.84 }`. Written with `expectedVersion: 0`: the write that succeeds owns the run, a refused one means another run already has it |
| `cursor` | the `list_events` cursor of the last run |
| `needs-you` | `{ "reportDate": "...", "items": [{ "n": "LB1", "kind": "reply", "site": "...", "contact": "...", "engagementId": "...", "conversationId": "...", "attemptId": null, "proposedAction": "...", "draft": { "subject": "...", "body": "..." }, "status": "open" }] }` |
| `next-up` | a short list of what the next run must do first |
| `sources` | per sourcing channel, the last 30 days: contacted, replied, won, spend. The weekly report updates it and sourcing follows it |
| `verdicts` | park and close decisions with one-line reasons ("parked: only swaps with DR 60+"), so later runs don't argue them again |

Always write with the `version` you read (`expectedVersion`), so two runs never overwrite each other. A refused write means someone changed it meanwhile: read again, merge, write again. One value holds at most 64 KB; split big lists by month (`sources:2026-12`). `list_agent_state` shows the keys, `delete_agent_state` removes one.

## What is true

- `get_engagement` (real send times, touch count, conversation ids) and `get_conversation_thread` beat any note. A held draft may already have gone out through the app.
- A "waiting on them" item is never carried forward from state: read the newest message date on the thread every run.
- A thread the user answered from their own mailbox only exists in BacklinkGPT once logged (`record_manual_touch`), or pulled with `sync_mailbox_thread` when that mailbox is connected.
