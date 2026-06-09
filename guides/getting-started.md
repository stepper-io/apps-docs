---
title: Getting Started
slug: guides/getting-started
summary: Install the stpr-apps CLI, log in, scaffold your first app, and wire the MCP server into your editor.
category: getting-started
---

# Getting Started

Everything you need before authoring: install the CLI, authenticate,
scaffold a starter app, and connect the bundled MCP server to your
editor.

## When to use

Once, before your first app. Skip to [App structure](./app-structure.md)
if `stpr-apps` is already installed, you're logged in, and your editor's
MCP client is wired up.

## Prerequisites

- **Node.js 20 or later.** The CLI declares `engines.node >=20`.
- **A Stepper account** with access to <https://app.stepper.io>.

## 1. Install the CLI

```sh
npm install -g @stepper-io/apps
```

This installs the `stpr-apps` command globally. Verify:

```sh
stpr-apps --version
```

## 2. Log in

1. Open the private-apps page in the Stepper UI:
   <https://app.stepper.io/private-apps>.
2. Generate an access token.
3. Log in from the terminal:

```sh
stpr-apps login
```

Paste the token when prompted (input is masked). The CLI validates the
token against the API immediately and rejects invalid tokens before
saving.

**Non-interactive / CI:**

```sh
stpr-apps login --token <token>
```

**Where credentials live:**

- macOS / Linux: `~/.config/stepper/credentials.json`
- Windows: `%APPDATA%\Stepper\credentials.json`

The file is written with `0600` permissions (owner read/write only).

**Verify and clear:**

```sh
stpr-apps whoami    # show the authenticated user and team
stpr-apps logout    # delete stored credentials
```

## 3. Scaffold an app

```sh
stpr-apps init <key>
```

Generates a starter skeleton in `<cwd>/<key>/` with a single placeholder
action, and registers the app with the platform. `<key>` must be a
URL-safe slug (`/^[a-z0-9][a-z0-9-]*$/`) — see
[naming conventions](./app-structure.md#naming-conventions).

Optional flags:

- `--name <name>` — display name (defaults to `<key>`).
- `--description <description>` — short summary shown in the UI.
- `--icon <url>` — public URL to a 64×64 icon.
- `--env KEY=VALUE` — seed initial environment variables (repeatable).

## 4. Set up the MCP server

The same operations the CLI exposes are also available as `apps_*` MCP
tools (`apps_push`, `apps_test_run`, `apps_promote`, `apps_set_env`,
`apps_authoring_guide`, …). Point your editor's MCP client at the
bundled server so an agent can push, test, and promote on your behalf.

**Authentication is shared.** The MCP server reads the same
`credentials.json` written by `stpr-apps login` — no extra env vars
required. Run `stpr-apps login` once and both surfaces are ready.

**Launch command:** `stpr-apps mcp` (speaks MCP over stdio). You won't
normally run this yourself — your editor spawns it via `npx`.

Use the one-command install for your editor below — the manual JSON
snippet is kept as a fallback for each. You can also run
`stpr-apps mcp --print-config --client <claude-desktop|cursor|vscode>`
to print the snippet (and Cursor's one-click link) on demand.

### Claude Code / Claude Desktop / Continue.dev

**Claude Code — one command:**

```sh
claude mcp add stepper-apps -- npx -y @stepper-io/apps mcp
```

Add `-s user` to make it available in every project instead of just the
current one; verify with `claude mcp list`.

**Manual (Claude Desktop / Continue.dev, or Claude Code by hand).** Merge
this block into the config file:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "stepper-apps": {
      "command": "npx",
      "args": ["-y", "@stepper-io/apps", "mcp"]
    }
  }
}
```

Claude Code also accepts a per-project `.mcp.json` at your repo root
with the same shape — useful if you want the server scoped to one
workspace.

### Cursor

**Option A — one-click install.** Open this link; Cursor prompts to add
the server:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=stepper-apps&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBzdGVwcGVyLWlvL2FwcHMiLCJtY3AiXX0=
```

`stpr-apps mcp --print-config --client cursor` prints this same link.

**Option B — edit `~/.cursor/mcp.json` by hand:**

```json
{
  "mcpServers": {
    "stepper-apps": {
      "command": "npx",
      "args": ["-y", "@stepper-io/apps", "mcp"]
    }
  }
}
```

Cursor surfaces MCP tools and prompts but not resources — use the
`apps_authoring_guide` tool to fetch bundled docs from inside the agent.

### VS Code (GitHub Copilot)

**One command:**

```sh
code --add-mcp '{"name":"stepper-apps","command":"npx","args":["-y","@stepper-io/apps","mcp"],"type":"stdio"}'
```

**Manual.** Config file: `.vscode/mcp.json` (workspace) or user settings.

```json
{
  "servers": {
    "stepper-apps": {
      "command": "npx",
      "args": ["-y", "@stepper-io/apps", "mcp"],
      "type": "stdio"
    }
  }
}
```

You can also add it via the command palette: **MCP: Add Server**.

## CLI command overview

A quick map of what's available. Each command has a `--help` for full
flags; deeper guides cover workflows in detail.

**Auth**

- `login` / `logout` / `whoami`

**App lifecycle**

- `init <key>` — scaffold and register a new app.
- `push [key]` — bundle the local app and upload it as a new draft
  version. See [Testing](./testing.md).
- `promote [key] --ver <version>` — promote a draft to live. See
  [Publishing](./publishing.md).
- `list` — list your team's apps.
- `info [key]` — show app details and version history.
- `delete [key]` — delete an app (only if no workflow uses it).

**Test surface** — iterate on a draft version without promoting. See
[Testing](./testing.md).

- `dev status` — show bundle hash, env, connections, recent logs.
- `dev connections list|create` — manage test connections.
- `dev params action|trigger` — fetch parameter schemas.
- `dev options action|trigger` — resolve dynamic dropdown options.
- `dev test action|trigger` — invoke actions or poll trigger samples.
- `dev logs` — tail recent test executions.

**Environment variables** — see
[Environment variables](./environment-variables.md).

- `env list` / `env set` / `env put` / `env unset`

**MCP**

- `mcp` — launch the bundled MCP server (stdio).
- `mcp --print-config --client <claude-desktop|cursor|vscode>` — print
  an install snippet.

## Next steps

- [App structure](./app-structure.md) — layout, naming, the `index.ts`
  entry point.
- [Testing](./testing.md) — the build loop: push, connect, test, iterate.
- [Publishing](./publishing.md) — promote a draft to live.
