# Connecting an agent to BacklinkGPT

MCP URL: `https://backlinkgpt.com/api/mcp` (streamable HTTP).

Three ways to connect:

- **OAuth** (default). The user signs in, picks the workspace on the consent screen, and approves. No key is pasted anywhere. Dynamic client registration is supported, so client ID and secret stay empty.
- **auth.md** (to sign the user up, or reach a workspace, without a browser on your side). Follow https://backlinkgpt.com/auth.md: you register with the user's email, the user opens the link you show, signs in or creates the account, enters your 6-digit code and picks or creates the workspace, and you receive a token for the MCP server. Its access token lasts 60 minutes and there is no refresh token: exchange the identity assertion auth.md returns for a fresh one. The assertion itself expires after 30 days, and then the user claims the connection again with a new code. For anything that runs on a schedule, switch to an API key once the workspace is set up.
- **API key**. For agents that run unattended or must switch between several workspaces (one key per workspace). Owners and admins create keys at https://backlinkgpt.com/app/api/keys. Send it as `Authorization: Bearer <key>` or `x-api-key: <key>`. The key acts as the member who created it.

Reading and writing the workspace's own data is free; metered tools are paid from the workspace's balance and quote first.

The same key works for the REST API at `https://backlinkgpt.com/api/v1` (`x-api-key` header, reference at https://backlinkgpt.com/api/v1/docs).

After connecting, call `get_workspace_status`. If it answers, the connection works.

## Claude (web and desktop)

Settings, Connectors, Add custom connector. Name: BacklinkGPT. URL: the MCP URL. Leave the advanced OAuth fields empty. Click Connect and approve in the browser.

Skills: the agent can fetch them with `list_skills` and `get_skill`, or the user uploads a skill folder as a zip under Settings, Capabilities, Skills.

## ChatGPT

Install the BacklinkGPT app from the ChatGPT apps directory once it is listed. Until then: Settings, Apps and Connectors, turn on Developer mode under Advanced settings, Create, paste the MCP URL, authentication OAuth, client ID and secret empty.

Skills: ask ChatGPT to load them with `get_skill` ("use the BacklinkGPT setup skill").

## Claude Code

```bash
claude mcp add --transport http backlinkgpt https://backlinkgpt.com/api/mcp
```

Run `/mcp`, pick `backlinkgpt`, sign in. Then the skills: `npx skills add fmd-labs/backlinkgpt-skills -g -a claude-code --skill '*' -y` (into `~/.claude/skills`).

Or, instead of both, install the plugin, which brings the skills and the server config. Pick one route: the plugin adds its own copy of the server, so with `claude mcp add` as well the agent sees two BacklinkGPT servers.

```bash
claude plugin marketplace add https://github.com/fmd-labs/backlinkgpt-skills
claude plugin install backlinkgpt@backlinkgpt-skills
```

Headless (routines on a server, CI): add the server with a header instead of OAuth.

```bash
claude mcp add --transport http backlinkgpt https://backlinkgpt.com/api/mcp \
  --header "x-api-key: $BACKLINKGPT_API_KEY"
```

## Codex

The plugin brings the skills and the server config:

```bash
codex plugin marketplace add https://github.com/fmd-labs/backlinkgpt-skills
codex plugin add backlinkgpt@backlinkgpt-skills
```

Start a new session, then `codex mcp login backlinkgpt`. Or add only the server:

```toml
# ~/.codex/config.toml
[mcp_servers.backlinkgpt]
url = "https://backlinkgpt.com/api/mcp"
```

```bash
codex mcp login backlinkgpt
```

Headless: replace the login with a key from the environment.

```toml
[mcp_servers.backlinkgpt]
url = "https://backlinkgpt.com/api/mcp"
bearer_token_env_var = "BACKLINKGPT_API_KEY"
```

Skills: `npx skills add fmd-labs/backlinkgpt-skills -g -a codex --skill '*' -y` (into `~/.agents/skills`).

## Gemini and Grok

Gemini app: Settings, Connected Apps, Add a custom app, paste the MCP URL, sign in. Grok: grok.com/connectors, New Connector, Custom, paste the MCP URL, sign in. Skills come through `get_skill`.

## Hermes

```bash
hermes mcp add backlinkgpt --url https://backlinkgpt.com/api/mcp --auth oauth
hermes mcp login backlinkgpt
```

Or in `~/.hermes/config.yaml` (per profile: the profile's own config):

```yaml
mcp_servers:
  backlinkgpt:
    url: https://backlinkgpt.com/api/mcp
    auth: oauth
```

For cron jobs, a workspace API key in the profile's secret store is more robust than OAuth: send it as `Authorization: Bearer <key>` in the server's headers. Skills: `npx skills add fmd-labs/backlinkgpt-skills -g -a hermes-agent --skill '*' -y` (into `~/.hermes/skills`), or `hermes skills install` per skill. Restart the gateway so it picks up the server, then call `get_workspace_status`.

## OpenClaw

```bash
openclaw mcp add backlinkgpt --url https://backlinkgpt.com/api/mcp --transport streamable-http --auth oauth
openclaw mcp login backlinkgpt
```

Skills: `npx skills add fmd-labs/backlinkgpt-skills -g -a openclaw --skill '*' -y` (into `~/.openclaw/skills`), then start a new session so the skills load.

## Headless agents without a browser

When the user has no account yet, or there is no browser on your side, sign in through https://backlinkgpt.com/auth.md: give the user the link and the 6-digit code and keep the identity assertion in the agent's secret store. An auth.md token does not belong in a static header: it lasts 60 minutes with no refresh (exchange the assertion for a fresh token before each run), and the assertion expires after 30 days (then the user claims again). Once the workspace is set up, ask the user for an API key and switch to it.

## Cursor, VS Code, others

Any client that supports remote HTTP MCP servers with OAuth works with the MCP URL. Clients without OAuth support can bridge with `npx mcp-remote https://backlinkgpt.com/api/mcp`, or send the API key as a header if the client allows custom headers.

## Revoking

OAuth clients and agents connected through auth.md: https://backlinkgpt.com/app/settings/security. API keys: pause or delete at https://backlinkgpt.com/app/api/keys when an agent retires.
