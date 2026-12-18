# Scheduling the routine and installing the skills

Three jobs. Each one starts by loading its skill, reads the workspace profile and agent state from BacklinkGPT, and ends with the report. State lives in BacklinkGPT (`get_agent_state` / `set_agent_state`, reminders, deal records), so a job needs no files between runs and can move between platforms.

| Job | Default schedule | Prompt |
| --- | --- | --- |
| Daily run | Working days, 07:00 in the user's zone | Daily prompt below |
| Reply check | Working days, 12:00 and 16:00 | Reply prompt below |
| Weekly report | Mondays, 08:00 | Weekly prompt below |

Send times are the sender's local business hours; the job itself may run earlier.

## Prompts

Replace `<where>` with where the user reads the report (this chat, Slack, Telegram, email to the user).

Daily:

```text
Run my BacklinkGPT link building for today. Load the daily-link-routine skill (installed, or call get_skill with name daily-link-routine) and follow it in mode daily. My standing instructions are in get_workspace_profile; state is in get_agent_state. Post the report to <where>. Never pay, and never send anything my workspace profile does not approve.
```

Reply check:

```text
Run the daily-link-routine skill from BacklinkGPT in mode replies (load it with get_skill if it is not installed). Answer what my standing approvals cover, draft the rest for me, and post the report to <where>. If nothing needs me, output only [SILENT].
```

Weekly:

```text
Load the link-building-report skill from BacklinkGPT (get_skill if not installed) and write my weekly report for the last 7 days against the 7 before. Post it to <where>.
```

Answering a report: the user replies in the same chat or thread with the item numbers (`LB1 yes, LB2 skip`). A platform that starts each run in a fresh session finds the open items with `get_agent_state` (namespace `routine`, key `needs-you`), so the answer works there too.

## Per platform

Verified means checked against the platform's own docs or CLI help in December 2026. Platforms change fast: when a step fails, check the platform's current docs before improvising.

### Hermes (verified: CLI help)

- Skills: `~/.hermes/skills/<name>/` (a profile keeps its own under its home). Install with `npx skills add fmd-labs/backlinkgpt-skills -g -a hermes-agent --skill '*' -y`, or `hermes skills install <identifier-or-SKILL.md-url>` per skill.
- MCP: `hermes mcp add backlinkgpt --url https://backlinkgpt.com/api/mcp --auth oauth`, then `hermes mcp login backlinkgpt`. For unattended jobs prefer a workspace API key as a header from the profile's secrets.
- Jobs:

```bash
hermes cron create "0 7 * * 1-5" "<daily prompt>" --name backlinkgpt-daily --skill daily-link-routine --timezone Europe/Berlin --deliver telegram
hermes cron create "0 12,16 * * 1-5" "<reply prompt>" --name backlinkgpt-replies --skill daily-link-routine --timezone Europe/Berlin --deliver telegram
hermes cron create "0 8 * * 1" "<weekly prompt>" --name backlinkgpt-weekly --skill link-building-report --timezone Europe/Berlin --deliver telegram
```

- `--deliver` takes `origin`, `local`, `telegram`, `discord`, `signal` or `platform:chat_id`. `hermes cron list`, `hermes cron run <job>` for a test run, `hermes cron runs` for history. When the user widens a standing approval, update the job prompt too if it repeats the rule.

### Claude Code (verified: docs)

- Skills: `~/.claude/skills/<name>/` (user) or `.claude/skills/` in a repo. Install with `npx skills add fmd-labs/backlinkgpt-skills -g -a claude-code --skill '*' -y`, or the plugin (`claude plugin marketplace add https://github.com/fmd-labs/backlinkgpt-skills`, then `claude plugin install backlinkgpt@backlinkgpt-skills`; the plugin also adds the MCP server, so do not add it a second time).
- **Cloud scheduled tasks** (formerly routines; run with the laptop closed): `/schedule` in any session, for example `/schedule every weekday at 7:05, <daily prompt>`, or the web at claude.ai/code/routines. `/schedule list`, `/schedule update`, `/schedule run`. Minimum interval is one hour; a bare cron expression is in UTC unless it starts with `CRON_TZ=`. Pick a few minutes past the hour (7:05, not 7:00): runs on the hour can start late.
- Cloud tasks use the claude.ai connectors on the account, not servers added locally with `claude mcp add`: add BacklinkGPT as a connector at claude.ai (Settings, Connectors) or declare it in the repo's committed `.mcp.json`. Cloud tasks see skills committed to the repository; otherwise the prompt's `get_skill` fallback loads them.
- **`/loop`** repeats a prompt inside an open session (`/loop 4h <reply prompt>`), for a working session only.

### Claude desktop app (verified: docs)

The Code tab's sidebar has **Scheduled**: choose **Local** (runs on this machine while the app is open, with local MCP servers and skills) or **Cloud** (same as Claude Code cloud tasks above). Scheduled tasks in claude.ai chat and Cowork exist on some account types; where they show up, they use the account's connectors, and skills come through `get_skill`.

### Codex (verified: docs)

- Skills: `~/.agents/skills/<name>/` (user) or `.agents/skills/` in the repo. Install with `npx skills add fmd-labs/backlinkgpt-skills -g -a codex --skill '*' -y`, or the Codex plugin (`codex plugin marketplace add https://github.com/fmd-labs/backlinkgpt-skills`, then `codex plugin add backlinkgpt@backlinkgpt-skills`).
- **Automations** in the Codex app (the Automations tab, or ask in a thread "run this every weekday at 7"): a standalone automation starts a fresh run on its schedule; a custom schedule takes cron syntax. Refer to the skill in the prompt as `$daily-link-routine`. Project automations need the app running and the project on disk. Test the prompt once in a normal thread first.
- Headless: `codex exec "<daily prompt>"` from cron or launchd, with the MCP server configured with `bearer_token_env_var = "BACKLINKGPT_API_KEY"` (see `connect-clients.md`). Unverified: how a given Codex version approves MCP write tools in exec mode; run once by hand and check that `create_engagement` and `reply_to_conversation` are not silently declined.

### ChatGPT (partly verified)

- Skills: ChatGPT does not install skill folders; the prompts load them with `get_skill`.
- **Scheduled tasks** (the Scheduled page): one task per job, in a chat or project where the BacklinkGPT app or connector is enabled. Recurring tasks run at most hourly and the number of active tasks is limited.
- Unverified: whether a scheduled run may call BacklinkGPT tools that write (queue, send, reply) without someone confirming. Plan for read and draft only: the task reports, and the user answers the numbered items in the chat, where the agent then acts.

### OpenClaw (verified: docs, not run)

- Skills: `~/.openclaw/skills/<name>/` (shared), `<workspace>/skills/`, or `~/.agents/skills/`. Install with `npx skills add fmd-labs/backlinkgpt-skills -g -a openclaw --skill '*' -y`, then start a new session so the skills snapshot refreshes.
- MCP: `openclaw mcp add backlinkgpt --url https://backlinkgpt.com/api/mcp --transport streamable-http --auth oauth`, then `openclaw mcp login backlinkgpt`.
- Jobs:

```bash
openclaw cron add --name "backlinkgpt-daily" --cron "0 7 * * 1-5" --tz "Europe/Berlin" --session isolated --message "<daily prompt>"
openclaw cron add --name "backlinkgpt-replies" --cron "0 12,16 * * 1-5" --tz "Europe/Berlin" --session isolated --message "<reply prompt>"
openclaw cron add --name "backlinkgpt-weekly" --cron "0 8 * * 1" --tz "Europe/Berlin" --session isolated --message "<weekly prompt>"
```

Add `--announce --channel <channel> --to <target>` to deliver the report. `openclaw cron list`, `openclaw cron run <jobId>` to test.

### Gemini, Grok and other chat apps

Skills come through `get_skill`. Use the app's own scheduled actions if it has them; otherwise run the prompts by hand or from a machine with a headless CLI.

### Any machine: cron plus a headless CLI

```cron
CRON_TZ=Europe/Berlin
0 7 * * 1-5   claude -p "<daily prompt>" --allowedTools "mcp__backlinkgpt" >> ~/backlinkgpt-daily.log 2>&1
0 12,16 * * 1-5 codex exec "<reply prompt>" >> ~/backlinkgpt-replies.log 2>&1
```

Configure the MCP server once with a workspace API key from the environment (`claude mcp add --transport http backlinkgpt https://backlinkgpt.com/api/mcp --header "x-api-key: $BACKLINKGPT_API_KEY"`, or Codex's `bearer_token_env_var`). The report goes wherever the job sends it (a log, a webhook, an email through the user's own tool).

## Skill install paths at a glance

| Platform | User-wide skills folder | `npx skills` agent id |
| --- | --- | --- |
| Claude Code | `~/.claude/skills` | `claude-code` |
| Codex | `~/.agents/skills` | `codex` |
| Hermes | `~/.hermes/skills` | `hermes-agent` |
| OpenClaw | `~/.openclaw/skills` | `openclaw` |
| Gemini CLI | `~/.gemini/skills` | `gemini-cli` |
| Cursor | `~/.cursor/skills` | `cursor` |
| ChatGPT, Claude chat, Gemini app, Grok | none: `get_skill` | none |

`npx skills update` pulls newer versions later. An agent that cannot install anything loads the same skills with `list_skills` and `get_skill`, always the current version.

## Before turning a schedule on

1. Run each prompt once by hand on the platform and check that the run can call `get_workspace_status`. If it cannot, the BacklinkGPT connection is not available where the job runs.
2. Check that the report arrives where the user reads it.
3. For the first week, keep new pitches as drafts for the user's yes, even where a standing approval would allow sending.
