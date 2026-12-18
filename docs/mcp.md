---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Connect Claude Code to tools via MCP

> Learn how to connect Claude Code to your tools with the Model Context Protocol.

Claude Code can connect to hundreds of external tools and data sources through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction), an open source standard for AI-tool integrations. MCP servers give Claude Code access to your tools, databases, and APIs.

Connect a server when you find yourself copying data into chat from another tool, like an issue tracker or a monitoring dashboard. Once connected, Claude can read and act on that system directly instead of working from what you paste.

If you're connecting your first server, start with the [MCP quickstart](https://code.claude.com/docs/en/mcp-quickstart.md) for a step-by-step walkthrough. This page is the full reference.

## What you can do with MCP

With MCP servers connected, you can ask Claude Code to:

* **Implement features from issue trackers**: "Add the feature described in JIRA issue ENG-4521 and create a PR on GitHub."
* **Analyze monitoring data**: "Check Sentry and Statsig to check the usage of the feature described in ENG-4521."
* **Query databases**: "Find emails of 10 random users who used feature ENG-4521, based on our PostgreSQL database."
* **Integrate designs**: "Update our standard email template based on the new Figma designs that were posted in Slack"
* **Automate workflows**: "Create Gmail drafts inviting these 10 users to a feedback session about the new feature."
* **React to external events**: an MCP server can also act as a [channel](https://code.claude.com/docs/en/channels.md) that pushes messages into your session, so Claude reacts to Telegram messages, Discord chats, or webhook events while you're away.

## Find and build MCP servers

Browse reviewed connectors in the [Anthropic Directory](https://claude.ai/directory). Directory connectors use the same MCP infrastructure as Claude Code, so you can add any remote server listed there with `claude mcp add`.

> [!WARNING]
>
> Verify you trust each server before connecting it. Servers that fetch external content can expose you to [prompt injection risk](https://code.claude.com/docs/en/security.md#protect-against-prompt-injection).

To build your own server, see the [MCP server guide](https://modelcontextprotocol.io/docs/develop/build-server) for protocol fundamentals and the [Claude connector building docs](https://claude.com/docs/connectors/building) for authentication, testing, and Directory submission.

You can also have Claude scaffold a server for you with the official [`mcp-server-dev` plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev).

**1. Install the plugin**

In the VS Code extension or the desktop app, follow [Install a plugin](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin) instead of this step. In a terminal, start Claude Code by running `claude`, then enter this at its prompt:

```
/plugin install mcp-server-dev@claude-plugins-official
```

If the install fails, match the message Claude Code reports:

* `Marketplace "claude-plugins-official" not found`: add the marketplace with `/plugin marketplace add anthropics/claude-plugins-official`, then retry the install.
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`: your local copy of the marketplace catalog may be out of date. Refresh it with `/plugin marketplace update claude-plugins-official`, then retry the install. If the retry prints the same message, see [Plugin not found in marketplace](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace).

If the install summary reports `Run /reload-plugins to apply.`, Claude Code then runs that reload for you. If the reload warns that your next message would re-read the conversation, run `/reload-plugins --force`.

**2. Run the build skill**

```
/mcp-server-dev:build-mcp-server
```

Claude asks about your use case and scaffolds a remote HTTP or local stdio server.

## Installing MCP servers

MCP servers can be configured in several ways depending on your needs:

### Option 1: Add a remote HTTP server

HTTP servers are the recommended option for connecting to remote MCP servers. This is the most widely supported transport for cloud-based services.

```bash theme={null}
# Basic syntax
claude mcp add --transport http <name> <url>

# Real example: Connect to Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Example with Bearer token
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

When configuring MCP servers via JSON in `.mcp.json`, `~/.claude.json`, or `claude mcp add-json`, the `type` field accepts `streamable-http` as an alias for `http`. The MCP specification uses the name `streamable-http` for this transport, so configurations copied from server documentation work without modification.

A JSON entry that has a `url` but no `type` is a configuration error, because Claude Code reads an entry with no `type` as a stdio server. Claude Code skips that server and reports `MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry`.

Only an SDK host application, such as an [Agent SDK](https://code.claude.com/docs/en/agent-sdk/mcp.md) application or the [desktop app](https://code.claude.com/docs/en/desktop.md), can register an in-process `"type": "sdk"` server. Claude Code skips a `"type": "sdk"` entry in `.mcp.json`, `~/.claude.json`, or settings and reports `Skipped — MCP server "<name>" declares type "sdk", which only an SDK host application can register`.

> [!NOTE]
>
> In `--output-format stream-json` runs, Claude Code also reports a skipped `--mcp-config` entry in the `system/init` event's [`mcp_server_errors` field](https://code.claude.com/docs/en/headless#stream-responses), so scripts can detect that the server never loaded.

### Option 2: Add a remote SSE server

> [!WARNING]
>
> The SSE (Server-Sent Events) transport is deprecated. Use HTTP servers instead, where available.

Some services still expose only an SSE endpoint. Add these with the same `claude mcp add --transport http <name> <url>` command as [an HTTP server](#option-1-add-a-remote-http-server). Claude Code tries the HTTP transport first and switches to SSE when the server doesn't accept it. The automatic switch requires Claude Code v2.1.265 or later.

On an earlier version, or to connect over SSE directly, pass `--transport sse` instead:

```bash theme={null}
# Basic syntax
claude mcp add --transport sse <name> <url>

# Example with authentication header
claude mcp add --transport sse private-api https://api.company.com/sse \
  --header "X-API-Key: your-key-here"
```

### Option 3: Add a local stdio server

Stdio servers run as local processes on your machine. They're ideal for tools that need direct system access or custom scripts.

Claude Code sets [`CLAUDE_PROJECT_DIR`](https://code.claude.com/docs/en/hooks#reference-scripts-by-path) in the spawned server's environment. To resolve paths without depending on the working directory, read it from inside your server process, for example `process.env.CLAUDE_PROJECT_DIR` in Node or `os.environ["CLAUDE_PROJECT_DIR"]` in Python.

This variable is set in the server's environment, not in Claude Code's own environment, so referencing it via `${VAR}` expansion in the `command` or `args` of a project-scoped `.mcp.json` entry or a local- or user-scoped server entry in `~/.claude.json` requires a default such as `${CLAUDE_PROJECT_DIR:-.}`. Plugin-provided MCP configurations substitute `${CLAUDE_PROJECT_DIR}` directly and don't need the default.

```bash theme={null}
# Basic syntax
claude mcp add [options] <name> -- <command> [args...]

# Real example: Add Airtable server
claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

> [!NOTE]
>
> For stdio servers, the `--` (double dash) separates Claude's own options, such as `--transport`, `--env`, and `--scope`, from the command and arguments that run the server. Everything after `--` is passed to the server untouched.
>
> For example:
>
> * `claude mcp add --transport stdio myserver -- npx <MCP_SERVER_PACKAGE>` → runs `npx <MCP_SERVER_PACKAGE>`
> * `claude mcp add --env KEY=value --transport stdio myserver -- python server.py --port 8080` → runs `python server.py --port 8080` with `KEY=value` in environment
>
> Without `--`, Claude Code would try to parse the server's flags, like `--port` above, as its own options.
>
> `--env` accepts multiple `KEY=value` pairs. If the server name comes directly after `--env`, the CLI reads the name as another pair and rejects it, so place at least one other option, such as `--transport stdio`, between `--env` and the server name.

#### How Claude Code stops a stdio server

When Claude Code disconnects a stdio server, for example when your session ends, it signals the server process and waits briefly for it to exit before forcing it to stop. If your server saves state or removes lock files at shutdown, handle the signal for your platform and finish within that time:

* **On macOS and Linux**: Claude Code sends `SIGINT`, then `SIGTERM` if the process is still running 100 milliseconds later, then `SIGKILL` after a further 400 milliseconds.
* **On Windows**: Claude Code closes the server's stdin, then ends the server's process tree if the process is still running 300 milliseconds later.

Before v2.1.296, Claude Code on Windows ended the server's process tree at once, without closing stdin first or waiting.

### Option 4: Add a remote WebSocket server

WebSocket servers hold a persistent bidirectional connection. Use HTTP instead if you need OAuth, the `claude mcp add --transport` flag, or [MCP events](#mcp-events).

Configure WebSocket servers in `.mcp.json` or with `claude mcp add-json`:

```bash theme={null}
claude mcp add-json socket-server \
  '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer YOUR_TOKEN"}}'
```

The `type: "ws"` entry accepts the same `url`, `headers`, `headersHelper`, `timeout`, and `alwaysLoad` fields as `http`. Authentication is header-only, so pass a static token in `headers` or generate one at connect time with [`headersHelper`](#use-dynamic-headers-for-custom-authentication). The `claude mcp add --transport` flag doesn't accept `ws`.

### Add a server from setup instructions written for another client

MCP servers aren't specific to Claude Code, so a server's setup instructions may be written for Claude Desktop, Cursor, or another MCP client and give no `claude mcp add` command. To add the server, look in those instructions for a URL, a launch command, or a JSON block:

* **A URL** such as `https://mcp.example.com/mcp`: the server is remote.
* **A launch command** such as `npx -y <MCP_SERVER_PACKAGE>`: the server runs on your machine.
* **An `mcpServers` JSON block**: configuration written for another client's settings file.

Each is one of the inputs the four options in [Installing MCP servers](#installing-mcp-servers) take. Find the shape you have below to turn it into the command Claude Code accepts. Each command writes to [local scope](#local-scope) unless you add `--scope project` or `--scope user`.

#### Add a server from a URL

A URL means the server is remote. For an `https://` endpoint, add it with `--transport http`, or follow [Option 2](#option-2-add-a-remote-sse-server) when the instructions say the endpoint uses SSE. For a `wss://` endpoint, use [Option 4](#option-4-add-a-remote-websocket-server) instead, since `--transport` doesn't accept `ws`:

```bash theme={null}
claude mcp add --transport http example https://mcp.example.com/mcp
```

If the instructions also give an API key or token header, pass it with `--header` as shown in [Option 1](#option-1-add-a-remote-http-server).

#### Add a server from an `npx`, `uvx`, or binary command

A launch command means the server runs as a local stdio process. Put the whole command after `--`, so Claude Code passes flags such as `-y` to the command that starts the server instead of reading them as its own options. Pass any environment variables the instructions ask for with `--env`, after the server name and before `--`:

```bash theme={null}
claude mcp add <name> --env <KEY>=<value> -- npx -y <MCP_SERVER_PACKAGE>
```

[Option 3](#option-3-add-a-local-stdio-server) covers the `--` separator in full.

#### Add a server from an `mcpServers` JSON block

An `mcpServers` block written for another MCP client, such as Claude Desktop, uses the wrapper key and entry shape Claude Code reads. Pass `claude mcp add-json` the object inside `mcpServers`, not the wrapper. Two entries need a repair first:

* **A `url` with no `type`**: add `"type": "http"`, `"type": "sse"`, or `"type": "ws"` to match the endpoint. Claude Code reads an entry with no `type` as a stdio server, so a `url` entry without a `type` fails.
* **A key with characters other than letters, numbers, hyphens, and underscores**: pick a server name that uses only those characters. Otherwise the key is the server name.

For example, this block:

```json theme={null}
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "<MCP_SERVER_PACKAGE>"]
    }
  }
}
```

becomes this command:

```bash theme={null}
claude mcp add-json example '{"command":"npx","args":["-y","<MCP_SERVER_PACKAGE>"]}'
```

[Add MCP servers from JSON configuration](#add-mcp-servers-from-json-configuration) covers shell escaping and the `--scope` flag for `add-json`. To share the server with your team instead, add `--scope project`, or add the entry under `mcpServers` in `.mcp.json` at your project root and commit it. [Project scope](#project-scope) covers how Claude Code loads and approves that file.

Each `claude mcp add` and `claude mcp add-json` command prints an `Added ...` line on success. To check that Claude Code connected, run `claude mcp get <name>`; [Server status](#server-status) covers the statuses it shows and the approval step for `.mcp.json` servers.

### Managing your servers

Once configured, you can manage your MCP servers with these commands:

```bash theme={null}
# List all configured servers
claude mcp list

# Get details for a specific server
claude mcp get notion

# Remove a server
claude mcp remove notion

# (within Claude Code) Check server status
/mcp
```

When you remove a remote server, Claude Code also deletes the OAuth tokens and client registration it stored for that server. Claude Code doesn't revoke the tokens at the authorization server that issued them. To revoke the tokens where the authorization server supports revocation, run [`claude mcp logout <name>`](#authenticate-from-the-command-line) in your shell before `claude mcp remove <name>`.

#### Server status

`claude mcp add` confirms a successful add by printing an `Added ...` line, which means the configuration was written. If the command prints a `was not saved` message instead, see [MCP server was not saved or removed](https://code.claude.com/docs/en/errors.md#mcp-server-was-not-saved-or-removed); for a `may not have been saved` message, see [MCP server may not have been saved or removed](https://code.claude.com/docs/en/errors.md#mcp-server-may-not-have-been-saved-or-removed).

`claude mcp list` shows a health status next to each server it lists, such as `✔ Connected`, `! Needs authentication`, or `✘ Failed to connect`. A failure status means Claude Code couldn't connect to that server, not that the list command failed.

The statuses in this list report a configuration decision rather than a connection attempt, so Claude Code prints them without connecting to the server:

* ``⏸ Pending approval (run `claude` to approve)``: a project-scoped server from `.mcp.json` that you haven't approved yet. Claude Code shows it in both `claude mcp list` and `claude mcp get <name>`. Run `claude` interactively to review and approve it.
* `✘ Rejected (see disabledMcpjsonServers in settings)`: a `.mcp.json` server that a [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers) entry rejects. Claude Code shows it only in `claude mcp get <name>`.
* `⊘ Disabled for this project (re-enable via /mcp)`: a server that the project's [`disabledMcpServers`](#disable-a-server-without-removing-it) list names. Claude Code shows it in both `claude mcp list` and `claude mcp get <name>`. Turn the server back on from the `/mcp` panel.
* `✘ Blocked by enterprise managed policy`: a server that one of your organization's policies refuses. Claude Code shows it in both `claude mcp list` and `claude mcp get <name>`. A server blocked by an allowlist, a denylist, or another restriction in [managed MCP configuration](https://code.claude.com/docs/en/managed-mcp.md#how-restrictions-appear-to-users) is hidden from both commands rather than shown with this status. Ask your administrator which policy blocks the server.

#### Project server approvals and workspace trust

`claude mcp list` and `claude mcp get` read `.mcp.json` approvals only from settings files that aren't checked into the repository until you trust the workspace by running `claude` in it and accepting the workspace trust dialog. A cloned repository can't approve its own servers: [`enableAllProjectMcpServers`](https://code.claude.com/docs/en/settings-reference#enableallprojectmcpservers) or [`enabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#enabledmcpjsonservers) committed to the project's `.claude/settings.json` is ignored in an untrusted folder, and the server stays at `⏸ Pending approval` instead of being connected and health-checked.

Approvals from these sources still apply in an untrusted folder:

* your user `~/.claude/settings.json`
* managed settings
* settings passed with `--settings`

Claude Code also applies approvals from an untracked `.claude/settings.local.json`, but it runs git to check whether the file is tracked, and it runs that check only in a [trusted folder](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust). In a folder you've never trusted, Claude Code waits for the trust dialog before applying the file's approvals, unless the folder is your own configuration home: your home directory, or a directory whose `.claude` you've set as [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars). Before v2.1.207, Claude Code applied approvals from an untracked `.claude/settings.local.json` even in a folder you'd never trusted.

A `disabledMcpjsonServers` entry in any settings file still rejects the server.

#### Server status detail

In `/mcp`, including a server's menu there, and in the [`/plugin`](https://code.claude.com/docs/en/plugins/install) manager, a remote HTTP or SSE server you've used before can show a `cached` status such as `cached 2h ago · connects on first use · 5 tools`. Claude Code loaded the server's tool list from its discovery cache, saved in a previous session. The tools are available from your first message.

> [!NOTE]
>
> The discovery cache and its `cached` status require Claude Code v2.1.221 or later.

The discovery cache is off by default unless a gradual rollout has enabled it for your account. Set [`MCP_DISCOVERY_CACHE=1`](https://code.claude.com/docs/en/env-vars) to turn it on, or `0` to opt out of the rollout. To keep one server out of the cache, set the `discoveryCache` field to `false` in that server's configuration. Before v2.1.238, the cache was on by default.

When you select **Disable** or **Clear authentication** from a server's menu in `/mcp`, Claude Code also discards that server's cache entry. **Reconnect** discards it too on a connected or failed server; on a `cached` server, **Reconnect** connects the server now and keeps the entry. The next time Claude Code connects to the server after discarding the entry, it fetches the tool list from the server instead of from the cache.

##### Connection failures and unconfigured servers

When a server's status is `✘ Failed to connect`, `claude mcp list` appends the failure detail to that status line, and `claude mcp get <name>` shows it on an `Issue:` line. The detail is the HTTP status or error code, plus any error text the server returned. The server's detail view in `/mcp` includes the same server-reported text in its `Issue:` row.

Claude Code redacts credential-like text from this detail and never includes the expanded server URL, which can carry secrets. Claude Code appends no detail to a `✘ Connection error` status, because the exception text it would print there can embed that URL.

When you complete authentication from `/mcp` and the connection still fails with an HTTP status or a transport error code, Claude Code adds that code and the origin of the server's URL to the message it prints after the attempt. The origin is the scheme and host, plus the port when the URL names one, such as `https://mcp.example.com`.

* The path and query never appear in that message.
* For a server in the local, project, or user [scope](#mcp-installation-scopes) or in managed MCP configuration, the origin shows the host as written in that configuration, so a `${VAR}` reference in the host isn't expanded in the message.
* For a failure with no status or error code, Claude Code shows the error text without the origin.

A remote server whose configuration has an empty `url` shows as `not configured` in `/mcp`, in `claude mcp list`, and in the [`/plugin`](https://code.claude.com/docs/en/plugins/install) manager, and Claude Code doesn't attempt to connect to it. A plugin can include a placeholder entry like this for a connector you configure later, so Claude Code doesn't report it as an error or a setup issue. The server's detail view in `/mcp` reads `No URL configured for this server`; set the entry's `url` to connect it.

#### Configuration warnings

Claude Code warns about the configuration problems below. Each entry says what Claude Code checks and how to clear the warning:

* **Hidden whitespace**: Claude Code warns when an MCP config value carries hidden leading or trailing whitespace, which often comes from pasting a token with a trailing newline. Claude Code checks `command`, `url`, each `args` entry, and the values and key names under `env` and `headers`. Claude Code shows the warning in `claude mcp list` output and in `/mcp`, naming the affected fields without echoing their values, for example `Leading or trailing whitespace in: headers.Authorization`. Claude Code doesn't trim the whitespace and uses the values exactly as written, so edit the configuration to remove it.
* **Same name in more than one scope**: if you define the same server name in more than one [scope](#mcp-installation-scopes) with different endpoints, Claude Code warns about the conflict in `claude mcp list` output and in `/mcp`. Claude Code stores OAuth sign-ins per endpoint, so when you authenticate the definition that loads in one project, you still need to sign in separately in a project where a different definition loads. Keep the endpoint you want and remove the others with `claude mcp remove <name> --scope <scope>`. In the warning, Claude Code quotes each scope's endpoint as written in your configuration, with [`${VAR}` references](#environment-variable-expansion-in-mcp-json) unexpanded, so it never shows a resolved value such as an API key.
* **Reserved names**: Claude Code reserves the names of its built-in servers, including `workspace`, `claude-in-chrome`, `computer-use`, `Claude Preview`, and `Claude Browser`. If your configuration defines a server with a reserved name, Claude Code skips it at load time and shows a warning asking you to rename it. `claude mcp add` rejects a reserved name with an error. `Claude Preview` and `Claude Browser` both name the built-in server that the [Claude Code desktop app's preview pane](https://code.claude.com/docs/en/desktop.md#preview-your-app) uses.
* **Missing environment variable**: if a [`${VAR}` reference](#environment-variable-expansion-in-mcp-json) in a server's configuration names a variable that isn't set and has no `:-default`, Claude Code warns in `claude mcp list` output and in `/mcp`, naming the variable, and still loads the server with the `${VAR}` text unexpanded. Set the variable or add a `${VAR:-default}` fallback. In a remote server's `url` and `headers`, some credential variables [read as empty](#credential-variables-that-read-as-empty) instead, with no warning.

#### Tool availability

The `/mcp` panel shows the tool count next to each connected server and flags servers that advertise the tools capability but expose no tools.

##### Tool counts in a cloud session

In a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md), a count such as `3 of 13 tools available` means Claude can't use the other 10. Check for these causes, among others:

* **A deny rule in your repository's `.claude/settings.json` names the tool or its whole server**: remove the [rule](https://code.claude.com/docs/en/permissions.md#mcp), if [your session reads that file](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions)
* **The tool's full name is over 128 characters**: follow [the steps for an over-long name](https://code.claude.com/docs/en/errors.md#mcp-tool-name-over-128-characters)
* **The server lists the tool for its own interface and not for Claude**: if you maintain the server, add `model` to the tool's `_meta.ui.visibility` to give Claude the tool. Otherwise, there's nothing to fix.

##### Tools from a server that is still connecting

If your request needs tools from a server that is still connecting in the background, Claude waits for that server before continuing. How the wait happens depends on your configuration:

* **With [tool search](#scale-with-mcp-tool-search), the default**: the wait happens inside the `ToolSearch` call.
* **Without tool search**: Claude uses the `WaitForMcpServers` tool instead. Configurations without tool search include `ENABLE_TOOL_SEARCH=false` and a model earlier than Claude Opus 4.5, Claude Sonnet 4.5, and Claude Haiku 4.5 on Google Cloud's Agent Platform. For an `ANTHROPIC_BASE_URL` gateway, see [Tool search through an LLM gateway](#tool-search-through-a-gateway).
* **On a Microsoft Foundry [deployment hosted on Azure](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)**: Claude starts on the tool-search path rather than with `WaitForMcpServers`, since Claude Code discovers the deployment's server-side rejection only from the API. After Claude Code switches that deployment to [upfront loading](#scale-with-mcp-tool-search), tools from a server that finishes connecting become available on Claude's next request.

With tool search enabled, when a server finishes connecting while Claude is working, Claude Code lists the server's tool names to Claude on its next request in the same turn. Claude can then search for and call those tools without waiting for your next message.

After you resume a session, Claude can call a tool from the saved conversation while the tool's MCP server is still connecting. While the server is on its first connection attempt, Claude Code holds the call for up to 10 seconds and runs it once the tool is available. If the server doesn't connect in time, the call fails with the `No such tool available` [tool error](https://code.claude.com/docs/en/errors.md#no-such-tool-available).

### Disable a server without removing it

Toggle a server off in the `/mcp` panel to stop Claude Code from connecting to it without losing its configuration. Claude Code still lists the server in `/mcp`, marked as disabled.

When you toggle a server, Claude Code records your choice per project in `~/.claude.json`, in one of two lists that cover disjoint sets of servers:

* `disabledMcpServers`: an opt-out list for user-configured servers, plugin servers, servers your organization [provides through managed settings](https://code.claude.com/docs/en/managed-mcp.md#provide-servers-through-managed-settings), the claude.ai connectors Claude Code [fetches itself](#how-connectors-reach-claude-code), and built-in servers that default to on. Claude Code doesn't connect to a server you list here. When you disable a claude.ai connector with the per-project `/mcp` toggle described in [Disable claude.ai connectors](#disable-claude-ai-connectors), Claude Code writes it to this list under its display name, for example `claude.ai Slack`.
* `enabledMcpServers`: an opt-in list for built-in servers that default to off, such as `computer-use`. To turn on `computer-use`, see [Enable computer use](https://code.claude.com/docs/en/computer-use.md#enable-computer-use).

Claude Code consults exactly one of the two lists for each server, so neither list overrides the other. If you add a regular server to `enabledMcpServers`, or a default-off built-in server to `disabledMcpServers`, Claude Code ignores the entry.

`disabledMcpServers` and `enabledMcpServers` are unrelated to [`enabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#enabledmcpjsonservers) and [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers), which control approval of servers defined in a project's `.mcp.json` file.

### MCP client runtimes

Claude Code connects to MCP servers through one of two client runtimes. The v1 runtime is built on MCP TypeScript SDK 1.x. The v2 runtime is the same code on [MCP TypeScript SDK 2.0](https://ts.sdk.modelcontextprotocol.io/v2/), which adds MCP protocol revision 2026-07-28. The rest of this page applies to both runtimes, except where a section names the v2 runtime.

Claude Code picks a runtime each time you start it and keeps it until you exit. In sessions where it [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), it uses the v2 runtime on Claude Code v2.1.232 or later.

In the sessions where it doesn't fetch feature flags, Claude Code uses the v2 runtime by default on Claude Code v2.1.274 or later:

* Sessions on Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform, or Microsoft Foundry, unless a host platform that embeds Claude Code sets [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars)
* Sessions signed in through a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)
* Sessions where you turn off telemetry or feature-flag fetching, for example with `DISABLE_TELEMETRY`

On v2, Claude Code also:

* Asks HTTP, stdio, and claude.ai connector servers whether they support the newer revision and uses it with those that do. That includes the connectors of cloud and [Remote Control](https://code.claude.com/docs/en/remote-control.md) sessions. Claude Code connects to every other server as v1 does.
* Receives `list_changed` notifications from servers on the newer revision over a [stream it holds open](#notification-streams-on-the-v2-runtime).
* Doesn't register a [channel](#push-messages-with-channels) server that connects on the newer revision, because that revision can't carry channel messages.
* Fails an [MCP OAuth sign-in](#authenticate-with-remote-mcp-servers) whose authorization response names an unexpected issuer.
* Sends [MCP OAuth](#authenticate-with-remote-mcp-servers) credentials only to a token endpoint served over HTTPS or at `localhost`, `*.localhost`, `127.0.0.1`, or `::1`. Sign-in fails for a server whose token endpoint uses `http://` anywhere else, such as a device on your local network. See [Refusing to send credentials to non-https token endpoint](https://code.claude.com/docs/en/errors.md#refusing-to-send-credentials-to-non-https-token-endpoint).

Anthropic can keep a specific server on the earlier protocol, or off that stream, with a feature flag Claude Code fetches. To pick the runtime yourself, set [`MCP_SDK_GENERATION`](https://code.claude.com/docs/en/env-vars) to `v1` or `v2`.

To decide whether Claude Code asks servers about the newer revision, set [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/en/env-vars) to `auto` or `legacy`. With that variable unset, Claude Code can skip asking a stdio server for 7 days, for example after the server exits when asked. To have an upgraded server asked sooner, set `auto`.

### Dynamic tool updates

An MCP server can change the tools, prompts, or resources it offers while connected and send a `list_changed` notification. When one arrives:

* **In an interactive terminal session**, Claude Code fetches the updated list from that server, so you don't need to reconnect it.
* **In [non-interactive mode](https://code.claude.com/docs/en/headless.md) with the `-p` flag and in the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md)**, Claude Code refreshes only the tool list on these notifications.

If a refresh request fails, Claude Code keeps the server's previously discovered tools, prompts, and resources until a later refresh succeeds.

#### Notification streams on the v2 runtime

On the [v2 runtime](#mcp-client-runtimes), Claude Code receives `list_changed` notifications from a server on the newer protocol revision over a stream it holds open. When the stream closes, Claude Code reopens it, with two limits:

* **The stream closes again within 10 seconds**: Claude Code reopens it up to three times, then stops for that connection.
* **The stream stays open longer than 10 seconds, then closes**, as streams to serverless hosts commonly do: after five reopens in an hour, Claude Code waits about six hours before the next one.

Until the stream reopens, you keep the server's last fetched tools, prompts, and resources. To pick up its changes sooner, reconnect the server from `/mcp`.

### Automatic reconnection

Claude Code reconnects a remote server that drops mid-session and retries an HTTP or SSE server's first connection after a transient error. For a stdio server, see [Stdio servers that exit or fail to start](#stdio-servers-that-exit-or-fail-to-start).

#### Mid-session drops of a remote server

Claude Code first tries to reconnect a dropped remote server up to five times with exponential backoff, starting at a one-second delay and doubling it each time:

* **In an interactive session**: `/mcp` shows the server as pending while Claude Code reconnects. After five failed attempts, Claude Code marks the server as failed, or as needing authentication when the server needs authorizing again. Reconnect a failed server from `/mcp`.

  If `/mcp` shows the failed server as `retrying`, you can wait. Claude Code can keep retrying for up to about a day. To stop the retries, [disable the server for the project](#disable-a-server-without-removing-it) from `/mcp`.
* **In [`claude -p`](https://code.claude.com/docs/en/headless) runs and [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) sessions**: Claude Code makes the same five attempts, with no `/mcp` panel to show them. If all five fail, the run continues without the server's tools:
  * **After a transient error, such as a 5xx response or a timeout**: Claude Code keeps retrying an HTTP or SSE server in the background. Retries last up to about half an hour, or about a day for some servers, and the server's tools become available again when one connects.

    Until then, an Agent SDK session reports the [status](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling) `failed`, and your code can [reconnect the server](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling). To reconnect it in `claude -p`, start the run again.
  * **When the server [needs you to sign in again](#authenticate-with-remote-mcp-servers)**: an Agent SDK session reports the server's status as `needs-auth`. If `claude mcp list` shows the server, sign in with [`claude mcp login <name>`](#authenticate-from-the-command-line) in your shell. Then start the run again, or [reconnect the server](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling) from your Agent SDK code.

#### Failed first connections

When an HTTP or SSE server's first connection fails with a transient error, such as a 5xx response, a connection refused, or a timeout, Claude Code retries up to three times. If the connection still fails, Claude Code marks the server as failed.

Those retries don't apply in these cases:

* A stdio server's first connection. To try it again, see [Stdio servers that exit or fail to start](#stdio-servers-that-exit-or-fail-to-start)
* A WebSocket server's first connection. To try it again in an interactive terminal session, select **Reconnect** from the server's menu in `/mcp`
* An authentication or not-found error, because it requires a configuration change to resolve. When a [`headersHelper`](#use-dynamic-headers-for-custom-authentication) is the server's only source of the `Authorization` header, Claude Code retries an authentication error anyway, because it re-runs the helper on each attempt and can pick up a fresh credential

#### Stdio servers that exit or fail to start

The following table shows what happens when a stdio server exits or fails to start in an interactive session, a `claude -p` run, or an Agent SDK session.

| How you run Claude Code | The server's process exits mid-session | The server's first connection fails |
| - | - | - |
| Interactive session | Claude Code marks the server as failed. To start it again, select **Reconnect** from the server's menu in `/mcp` | Claude Code marks the server as failed. To start it again, select **Reconnect** from the server's menu in `/mcp` |
| `claude -p` run | Claude Code starts the server again the next time Claude calls one of the server's tools, and the call runs once the server connects | The run continues without the server's tools. To have Claude Code try the connection again, start the run again. When a plugin provides the server, new runs skip the connection for 15 minutes after a failure, so wait that long first or [retry sooner](https://code.claude.com/docs/en/errors.md#skipping-connection-recent-failure-cached) |
| Agent SDK session | Claude Code starts the server again the next time Claude calls one of the server's tools, and the call runs once the server connects | The session continues without the server's tools. Your code can [reconnect the server](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling) |

#### Failed discovery requests

After a server connects, Claude Code sends it capability discovery requests such as `tools/list`, `prompts/list`, and `resources/list`. Claude Code retries those requests up to three times with short backoff after a transient network or server error. It doesn't retry authentication errors, 4xx responses, or request timeouts.

#### Retry failed servers yourself

To retry every server that failed or needs authentication, run `/mcp reconnect all` at the Claude Code prompt in an interactive terminal session. This requires Claude Code v2.1.284 or later. Earlier versions print `MCP server "all" not found`.

#### How Claude learns that a server failed

Whether Claude Code tells Claude about a configured server that failed to connect depends on [tool search](#scale-with-mcp-tool-search), which is on by default:

* With tool search, Claude Code tells Claude which server failed and its connection error, so Claude reports the connection failure in its response. Claude Code includes the same information in `ToolSearch` results that find no matching tool.
* In any [configuration without tool search](#configure-tool-search), Claude Code doesn't report failed server connections to Claude.

### Push messages with channels

An MCP server can also push messages directly into your session so Claude can react to external events like CI results, monitoring alerts, or chat messages. See [Channels](https://code.claude.com/docs/en/channels.md) to use an officially supported channel, or [Channels reference](https://code.claude.com/docs/en/channels-reference.md) to build your own.

On the [v2 runtime](#mcp-client-runtimes), a channel server that negotiates MCP protocol revision 2026-07-28 can't deliver channel messages, so Claude Code doesn't register it as a channel. A channel server that doesn't support that revision connects on the earlier handshake and registers as before.

Claude Code asks stdio servers for that revision by default. To keep a stdio channel server on the earlier handshake, set [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/en/env-vars) to `legacy`, which keeps every server on it.

> [!TIP]
>
> Tips:
>
> * Use the `-s` or `--scope` flag to specify where the configuration is stored:
>   * `local` (default): available only to you in the current project
>   * `project`: shared with everyone in the project via the `.mcp.json` file
>   * `user`: available to you across all projects
> * Set environment variables with `-e` or `--env` flags (for example, `-e KEY=value`)
> * The `--transport` and `--header` flags also accept `-t` and `-H` short forms
> * Configure MCP server startup timeout using the `MCP_TIMEOUT` environment variable (for example, `MCP_TIMEOUT=10000 claude` sets a 10-second timeout)
> * Set a per-server tool execution timeout by adding a `timeout` field in milliseconds to that server's `.mcp.json` entry, for example `"timeout": 600000` for ten minutes. This overrides the `MCP_TOOL_TIMEOUT` environment variable for that server only
> * For limits on the size of tool output, see [MCP output limits and warnings](#mcp-output-limits-and-warnings)
> * Use `/mcp` to authenticate with remote servers that require OAuth 2.0 authentication

### Subscribe to events from an MCP server

If a connected server offers MCP events, such as a finished build, Claude can subscribe to one and start working when it arrives.

> [!WARNING]
>
> MCP events are in public beta and may change. If you run into problems, [open an issue](https://github.com/anthropics/claude-code/issues).
>
> Subscribe only to events from servers you trust. An event can contain text that other people wrote to steer Claude, known as [prompt injection](https://code.claude.com/docs/en/security.md#protect-against-prompt-injection), among other risks. Claude can act on an event with your current permissions while you're away.

MCP events require Claude Code v2.1.345 or later. To subscribe to events, use the following setup:

* **Account**: a claude.ai sign-in on a Pro, Max, or Ultra plan
* **Session**: a local, interactive terminal session with [Code Mode](https://code.claude.com/docs/en/code-mode.md) off
* **Connection**: no [LLM gateway](https://code.claude.com/docs/en/llm-gateway), and [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on
* **Model**: one that [supports auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)
* **Server**: an HTTP or stdio server on [protocol revision 2026-07-28](#mcp-client-runtimes) that you add to Claude Code, for example with `claude mcp add` or in `.mcp.json`. [claude.ai connectors](#use-mcp-servers-from-claude-ai) aren't supported yet

Claude can't subscribe in some permission modes, such as [`bypassPermissions`](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) and [`dontAsk`](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode).

To turn events on, start Claude Code from your shell with this variable set:

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> $env:CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS = "1"
> claude
> ```

Ask Claude which MCP events it can subscribe to. Then name one, such as `Subscribe to build.finished for the main branch`, and approve the permission prompt. If Claude has no tool for events, check the requirements at the start of this section. If you meet them, also set `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` to `0` to keep Code Mode off, and start a new session.

To stop a subscription, ask Claude to stop it, or run [`/tasks`](https://code.claude.com/docs/en/commands#all-commands), select the subscription, and press `x`. Exiting Claude Code or running `/clear` also ends it. If [Remote Control](https://code.claude.com/docs/en/remote-control.md) is on when you subscribe, the subscription ends after 30 minutes at most.

### Time limits on MCP tool calls

To limit how long an MCP tool call can run, set a value in milliseconds:

* **Per server**: add a `timeout` of at least 1000 to that server's configuration entry. It caps the whole call, even while the server reports progress, and overrides `MCP_TOOL_TIMEOUT`
* **Across servers**: set [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/en/env-vars). If the variable is unset, the limit is about 28 hours
* **Idle calls**: set [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/en/env-vars), or use `0` for no idle limit. By default, a call with no response or progress fails after 30 minutes on stdio servers and five minutes on HTTP, SSE, WebSocket, and [claude.ai connector](#use-mcp-servers-from-claude-ai) servers. If you set a longer `timeout` on a server, its calls can stay idle that long. IDE and SDK in-process servers have no idle limit

To give an HTTP, SSE, or claude.ai connector server more than the default 60 seconds to start responding to each request, set [`MCP_TIMEOUT`](https://code.claude.com/docs/en/env-vars) or the server's `timeout` field above `60000`.

### Automatic backgrounding of long tool calls

An MCP tool call in the main conversation that runs past two minutes moves to a background task. Claude keeps working and gets the result when the call ends. In [Code Mode](https://code.claude.com/docs/en/code-mode.md), a call from code waits up to ten minutes before it becomes a background task, so that the code can get the result.

To follow or stop the task, run [`/tasks`](https://code.claude.com/docs/en/commands#all-commands). If you stop it, Claude doesn't get the result, and the server may still finish the work. The task ends when you exit the session. [MCP tasks](#mcp-tasks-that-run-on-the-server) on a remote server keep running.

You can change or turn off automatic backgrounding with these environment variables:

* **Change the threshold**: set [`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/en/env-vars) in milliseconds. If you lower it, calls from code in Code Mode still wait up to ten minutes
* **Turn it off**: set that variable to `0`
* **Turn it off along with [background commands](https://code.claude.com/docs/en/tools-reference.md#background-commands)**: set [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) to `1`

These calls don't move to the background:

* Calls from [subagents](https://code.claude.com/docs/en/sub-agents.md), except an [MCP task in the cloud](#mcp-tasks-in-the-cloud)
* Calls to IDE servers
* Calls in [non-interactive mode](https://code.claude.com/docs/en/headless.md), unless `CLAUDE_AUTO_BACKGROUND_TASKS` is set to `1`
* Calls with an open [elicitation dialog](#respond-to-mcp-elicitation-requests), until you close it

### MCP tasks that run on the server

An MCP task is a long job, such as a report export or a build, that an MCP server runs itself using the [MCP tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview). In the main conversation, Claude's tool call returns once the server accepts the job, so Claude keeps working unless you [make Claude wait](#make-claude-wait-for-the-result-of-an-mcp-task).

Meanwhile, the footer shows a count such as `1 MCP task`, and Claude Code follows the task by checking its status.

> [!NOTE]
>
> MCP tasks require Claude Code v2.1.304 or later. [What a call needs to become an MCP task](#requirements-for-mcp-tasks) lists the sessions and servers that get them.

#### Stop an MCP task or get its result

To stop a running task, select it in [`/tasks`](https://code.claude.com/docs/en/commands#all-commands) and press `x`, or ask Claude to. Claude Code permanently stops following the task and asks the server to cancel it, though the server may still finish it. Reconnect a disconnected server from `/mcp` first so the cancel request can go out.

When the task ends, a line such as this one appears in the transcript:

```text theme={null}
MCP task <server task id> (<server>/<tool>) completed.
```

Ask Claude for the result. When a [subagent's call](#requirements-for-mcp-tasks) becomes a task in a terminal session, the subagent waits for the result.

#### Answer a question from an MCP task

A running task can open an [elicitation dialog](#respond-to-mcp-elicitation-requests) to ask you for input. If `/tasks` is open, close it to see the dialog.

Unless you've set Claude to [wait for the result](#make-claude-wait-for-the-result-of-an-mcp-task), press `Esc` in the dialog to answer later. To reopen the question, run `/tasks`, open the task's details, and press `Enter`. Answering later requires Claude Code v2.1.324 or later.

Outside an interactive terminal session, check whether you can answer, because some sessions cancel the task:

* **[`claude -p`](https://code.claude.com/docs/en/headless) runs and Agent SDK sessions**: Claude Code asks the server to cancel the task, without running your [`Elicitation` hooks](https://code.claude.com/docs/en/hooks#elicitation) or calling the Agent SDK's `onElicitation` callback
* **VS Code and local desktop app sessions**: see [MCP tasks in VS Code and the desktop app](#mcp-tasks-in-vs-code-and-desktop)
* **Cloud sessions and claude.ai chats**: see [Answer an MCP task's question in the cloud](#mcp-task-questions-in-the-cloud)

#### Exit, clear, or resume while an MCP task runs

This table shows what happens to a running task when you leave, background, or return to a session:

| Situation | What happens to the task | What you can do |
| - | - | - |
| You run `/clear` or `/branch`, or `/resume` another session that isn't [running in the background](https://code.claude.com/docs/en/sessions.md#resume-a-running-background-session) | While Claude Code stays open, the result arrives in your current conversation | After an exit, `claude --resume` the session the task started in |
| You exit Claude Code without backgrounding the session | A remote server's task keeps running | Stop it in `/tasks` first, or resume the same session later |
| You [background the session](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background) and haven't [made Claude wait](#make-claude-wait-for-the-result-of-an-mcp-task) | A task started in the current main conversation moves to the background session if its server is remote, with no `headers` or [`headersHelper`](#use-dynamic-headers-for-custom-authentication) configured. Requires Claude Code v2.1.330 or later | If the task moved, [attach to the background session](https://code.claude.com/docs/en/agent-view.md#attach-to-a-session) and ask Claude for the result |
| You return interactively to the session that has the task and isn't running in the background: `claude --resume`, `claude --continue`, or `/resume` | Once the server connects, Claude Code follows the task again, and Claude gets the result if it finished meanwhile and the server still knows it | Keep the server's name and connection settings unchanged |
| You start a new session, use `--fork-session`, or resume in a one-shot `claude -p "<prompt>"` run | That session or run doesn't follow the task | Attach to the session that has the task, or resume that session interactively or with `--input-format stream-json` |

If an MCP task runs on a stdio server, let it finish or stop it in `/tasks` before you exit, unless the server's documentation says tasks continue after it stops. A stdio server's process stops when Claude Code exits.

#### What a call needs to become an MCP task

For the cloud, see [MCP tasks in cloud sessions and claude.ai chats](#mcp-tasks-in-the-cloud). Elsewhere, a tool call can become an MCP task only when it meets all of these conditions, and the server still decides on each call whether to start one:

* The server supports tasks and is an HTTP, stdio, or claude.ai connector server connected on [protocol revision 2026-07-28](#mcp-client-runtimes)
* Anthropic has turned MCP tasks on for your kind of session:
  * Terminal CLI sessions, [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) sessions, and [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) runs have them on v2.1.304 or later
  * For the VS Code extension and local sessions in the desktop app, see [MCP tasks in VS Code and the desktop app](#mcp-tasks-in-vs-code-and-desktop)
* If [feature-flag fetching is off](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), for example on Amazon Bedrock or with telemetry turned off, you need an interactive terminal session on Claude Code v2.1.317 or later
* The call comes from one of these:
  * The main conversation
  * A non-[fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) [subagent](https://code.claude.com/docs/en/sub-agents.md) that the main conversation started, in an interactive terminal session that [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), on v2.1.331 or later. The server can't be one [defined in the subagent's own file](https://code.claude.com/docs/en/sub-agents.md#scope-mcp-servers-to-a-subagent)
* Either the session is interactive, or an [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) session or a `claude -p` run reading `--input-format stream-json` has:
  * [`CLAUDE_AUTO_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) at `1`
  * `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` not `1`
  * `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` not `0`

To get a task's result in an Agent SDK or stream-json session, keep the session's input open [until the task ends](https://code.claude.com/docs/en/headless.md#mcp-work-when-a-non-interactive-run-ends).

#### MCP tasks in VS Code and the desktop app

MCP tasks can work in the [VS Code extension](https://code.claude.com/docs/en/vs-code.md) and in local [desktop app](https://code.claude.com/docs/en/desktop.md) sessions. In both, you need Claude Code v2.1.331 or later and a session that [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching). For a [claude.ai connector](#use-mcp-servers-from-claude-ai) in the desktop app, you also need [Claude Desktop v18.57950.2 or later](https://code.claude.com/docs/en/desktop.md#check-your-version).

If a claude.ai connector's task asks a question in a local desktop app session, answer on the card that appears. If that session can't show the question at all, the app asks the connector's server to cancel the task.

Use a terminal session in these cases:

* **Server from `claude_desktop_config.json`**: it doesn't get tasks, so [add it to the CLI](#installing-mcp-servers) first
* **Task that asks questions, except a claude.ai connector's task in the desktop app**: unless you set an [`Elicitation` hook](https://code.claude.com/docs/en/hooks#elicitation) that accepts the request, Claude Code asks the server to cancel the task if you decline or if no form or prompt opens. You can answer without a terminal in these cases:
  * **VS Code**: a form can open on Claude Code v2.1.346 or later
  * **Desktop app**: a prompt can open if the task asks while Claude is still replying to your message

Once the server accepts the job, you can see or stop the task in VS Code's [`/tasks`](https://code.claude.com/docs/en/vs-code-guide#monitor-background-processes) or the desktop app's [**Background tasks** pane](https://code.claude.com/docs/en/desktop.md#watch-background-tasks). If no row appears while Claude waits on the call, or the tool fails, check these causes:

* **`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` at `0` or `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` at `1`**: remove it, for example from `env` in [`settings.json`](https://code.claude.com/docs/en/settings), and start a new session
* **Claude Code earlier than v2.1.331**: check the version in [VS Code](https://code.claude.com/docs/en/vs-code-troubleshooting.md#a-button-or-command-is-missing) or the [desktop app](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab), then update the extension or app and start a new session. If the latest update still carries an earlier version, use a terminal session until an update brings v2.1.331 or later.
* **First session after an update**: MCP tasks [can be missing in that session](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade), so start another one

If the call still doesn't become a task after these checks, use a terminal session. If it doesn't become one there either, see [What a call needs to become an MCP task](#requirements-for-mcp-tasks).

#### MCP tasks in cloud sessions and claude.ai chats

MCP tasks work in the cloud with [claude.ai connectors](#use-mcp-servers-from-claude-ai) that support them on [protocol revision 2026-07-28](#mcp-client-runtimes). Tool calls can become tasks in these places:

* [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) you start yourself in Anthropic-hosted environments
* Claude Code's [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md) that you create yourself and run in Anthropic-hosted environments
* New sessions that you start with the **Cowork** option in the message box and that [run in the cloud](https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud)
* New chats in the [unified Claude experience](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude) on Pro, Max, Ultra, Team, and Enterprise plans

Not every existing chat has tasks. If a tool that works only as a task fails in a chat or Cowork session, try a new one. If it also fails in the new chat or session, run the tool from a terminal session.

Only some accounts get MCP tasks in these other places:

* New chats in the unified Claude experience on the Free plan
* [Recurring work that you schedule](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork) from a chat or from Cowork

You can't turn MCP tasks on for your account in a setting. If a tool that works only as a task fails in one of those places, run it from a terminal session on a paid plan.

In cloud sessions, servers from `.mcp.json` or a plugin get no tasks, so a tool that works only as a task returns the server's error. Add a remote server as a connector instead.

Expect calls without tasks in cases such as these, and run a tool that needs tasks from a terminal session:

* Incognito chats on Free, Team, and Enterprise plans
* Claude Code's cloud scheduled tasks in [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
* Chats and Cowork sessions in organizations with [HIPAA](https://code.claude.com/docs/en/hipaa-setup.md) or [zero data retention](https://code.claude.com/docs/en/zero-data-retention.md) enabled

In cloud sessions and chats that have tasks, a [subagent](https://code.claude.com/docs/en/sub-agents.md)'s call can become a task too. This needs a subagent that the main conversation started and that isn't a [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation). The subagent gets the result if the task ends within two minutes. For a longer task, [the result](#mcp-task-results-in-the-cloud) goes to the main conversation.

#### Answer an MCP task's question in the cloud

When a task asks you a question in a cloud session or claude.ai chat, select **Allow** if a permission prompt appears, then answer in the form that opens. If the prompt is denied or the form closes before you answer, the task keeps waiting, so ask Claude to show the question again.

You can't answer in the **Cowork** option, in Claude Code's [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md), or in recurring work that you schedule from a chat or from Cowork. If Claude reports there, or in any other session or chat, that the question cancelled the MCP task, start the MCP task again from an interactive terminal session.

#### Check or stop an MCP task in the cloud

To check on or stop a running MCP task, ask Claude in the cloud session or claude.ai chat that started it, for example `stop the export task`. In a claude.ai chat on a computer, you can also hover over the tool call that started the task and select **Stop** if it appears.

The server may still finish the job after either kind of stop, so ask Claude to check the task afterward. If the job still runs, look for a way to cancel it in the server's other tools or in the service that runs it.

#### Get an MCP task's result in the cloud

If a task's result hasn't arrived in a cloud session or chat, send a message so Claude Code checks the task again. You can leave while a task runs. When it completes or fails, Claude usually picks up the result unprompted, even in a session that stopped for inactivity.

These are the next steps when Claude reports a problem with the task:

* **The task was cancelled because it asked you a question**: you [can't answer](#mcp-task-questions-in-the-cloud) in that session or chat, so start the task again from an interactive terminal session
* **Tracking stopped after failed status checks**: the job can still be running, so ask Claude to check it again. If no result follows, ask Claude to find the outcome with the server's other tools
* **The server no longer knows the task**: the result may be lost, so ask Claude to find the outcome with the server's other tools before you run the job again
* **The task reached the seven-day tracking limit**: the job can still be running. In a cloud session, ask Claude to check it again. In a chat, ask Claude to find the outcome with the server's other tools

#### Status messages on an MCP task

These messages, in a task's `/tasks` entry or its closing transcript line, mean Claude Code can't reach the server or the task. While one shows in `/tasks`, the job may still be running, and Claude Code keeps checking. The `300s` and configuration messages stay on the entry even after contact returns.

| Message | What you can do |
| - | - |
| `reconnecting…` | If it remains, reconnect from `/mcp` |
| `server '<name>' did not reconnect within 300s` | Reconnect from `/mcp` |
| `needs a sign-in to <server>` or `server '<name>' asked for a sign-in, and none was accepted within 300s` | Sign in from `/mcp` |
| `status requests come back with errors; retrying…` or `the server rejected this task's id; asking again…` | Wait while Claude Code retries |
| `status requests to server '<name>' came back with errors, and none succeeded in 300s` | Check the server's health or logs |
| `server '<name>' is not configured in this session; the task may still be running on it` | If a claude.ai connector is still loading, wait for it. Otherwise, restore the server under the same name, then resume the session again |
| A message beginning `server '<name>' was reconfigured to a different transport since this task was created` | Restore the earlier connection settings, such as the URL, command, args, env, headers, or timeout, then resume the session again |
| A transcript line ending `outcome unknown.` | Claude Code stopped following the task, and a second call may repeat the work. Before calling the tool again, find out from the server what was done, for example by asking Claude to use the server's other tools |

#### Time limits on MCP tasks

Outside [cloud sessions and claude.ai chats](#mcp-task-results-in-the-cloud), a task in the background has no Claude Code time limit by default. The [tool call time limits](#time-limits-on-mcp-tool-calls), including the wall-clock limit and the idle timeout, apply until the server answers the call with the task. If you [make Claude wait](#make-claude-wait-for-the-result-of-an-mcp-task), they apply for the whole task. Answered status checks count as activity for the idle timeout.

#### Make Claude wait for the result of an MCP task

To make Claude wait for a task's result in an interactive terminal session, set one of two environment variables, for example in the `env` block of [`settings.json`](https://code.claude.com/docs/en/settings):

* **[`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/en/env-vars) set to `0`**: Claude waits for every MCP tool call until the call ends
* **[`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`](https://code.claude.com/docs/en/env-vars) set to `1`**: Claude waits for a task's result. While [automatic backgrounding](#automatic-backgrounding-of-long-tool-calls) is on, the call moves to a background task after two minutes by default. Stay in the session until the call ends, because you lose its result when you exit or background the session

While Claude waits, pressing `Esc` or reaching the [wall-clock limit or idle timeout](#time-limits-on-mcp-tasks) ends the call, and Claude Code asks the server to cancel the task.

This example makes Claude wait for every MCP tool call:

```json settings.json theme={null}
{
  "env": {
    "CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS": "0"
  }
}
```

### MCP tasks for server authors

If you build an MCP server, you can answer a long-running `tools/call` with a task. The [MCP tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview) defines the messages you send. On a [protocol revision 2026-07-28](#mcp-client-runtimes) connection, each request carries Claude Code's client capabilities at `params._meta["io.modelcontextprotocol/clientCapabilities"]`, with `"io.modelcontextprotocol/tasks": {}` under `extensions`. A `tools/call` request that [can't become a task](#requirements-for-mcp-tasks) omits that extension.

For a tool whose `tools/list` entry names an [MCP App](https://claude.com/docs/connectors/building/mcp-apps/getting-started) view to all clients, calls from a claude.ai chat's main conversation omit the extension too. To answer those calls, finish the work and return the tool's output in the `tools/call` response.

#### Answer the call with a task

Answer with a task only when the request carries the extension, or the call fails with the tool error `Unsupported result type 'task' for tools/call`. The call fails the same way if your answer has no `taskId` or no valid `status`. The task object is the JSON-RPC `result` of your `tools/call` response, needs no `content` array, and here includes the optional `statusMessage` and `pollIntervalMs`:

```json theme={null}
{
  "resultType": "task",
  "taskId": "build-7f3a9c2e",
  "status": "working",
  "statusMessage": "Compiling, 40 of 212 files done",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:03:07Z",
  "ttlMs": null,
  "pollIntervalMs": 10000
}
```

| Field | How Claude Code handles it |
| - | - |
| `resultType` | Set it to `"task"` to mark the reply as a task. Without it, Claude Code reads the reply as a plain result |
| `taskId` | Required. At most 1,024 printable ASCII characters with no spaces, or the call fails with a tool error beginning `MCP server "<name>" returned a malformed task handle for tool "<tool>"`. Keep the ID answerable across connections, because after a resume Claude Code asks about it on a new connection |
| `status` | Required. One of `working`, `input_required`, `completed`, `failed`, or `cancelled`. Another value gives the `Unsupported result type` error |
| `createdAt`, `lastUpdatedAt`, `ttlMs` | Required by the tasks extension, and `ttlMs` may be `null`. Claude Code doesn't drop a task because its `ttlMs` has passed |
| `pollIntervalMs` | Optional. Milliseconds between `tasks/get` requests, read again from each `tasks/get` response. Outside the cloud, Claude Code clamps the value to between 250 and 30000, and uses 2000 when the field is absent or `null`. For the cloud, see [Choose a time to live and a poll interval](#choose-a-time-to-live-and-a-poll-interval) |
| `statusMessage` | Optional. `/tasks` shows the value from your latest `tasks/get` response, not this first one, and a response that omits the field clears it. A [status message from Claude Code](#status-messages-on-an-mcp-task) can take its place |

Claude Code accepts a task answer that omits `createdAt`, `lastUpdatedAt`, or `ttlMs`, or that sets `pollIntervalMs` to `null`. Before v2.1.317, the call failed with the `Unsupported result type` error instead. To work with those versions too, send the three fields that the tasks extension requires, and send `pollIntervalMs` as a number or not at all.

Before v2.1.332, the `taskId` limit was 128 characters. To work with those versions too, keep your IDs within 128.

On an HTTP or claude.ai connector server, the task answer has to start within the [per-request timer](#time-limits-on-mcp-tool-calls), so accept the job and answer first, then do the work.

#### Report status, results, and questions

Right after the task answer, Claude Code sends `tasks/get` with `{ "taskId": ... }`, then repeats it once per [poll interval](#choose-a-time-to-live-and-a-poll-interval). The tasks extension requires your response to carry `"resultType": "complete"` along with `taskId`, `status`, `createdAt`, `lastUpdatedAt`, and `ttlMs`. `ttlMs` may be `null`, and `statusMessage` and `pollIntervalMs` are optional.

This example reports the build as done:

```json theme={null}
{
  "resultType": "complete",
  "taskId": "build-7f3a9c2e",
  "status": "completed",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:09:41Z",
  "ttlMs": null,
  "result": {
    "content": [{ "type": "text", "text": "Build succeeded: 212 files, 0 warnings" }]
  }
}
```

| Status, method, or response | How Claude Code handles it |
| - | - |
| `working` | Keeps polling |
| `completed` | Gives Claude the normal `tools/call` result in the top-level `result` object. `isError: true` in it is reported as a failure |
| `failed` | Tells Claude the `message` of the top-level `error` object `{ code, message, data }`, which the tasks extension requires on a failed task. Without that `message`, Claude gets `statusMessage` instead, or else `Task failed` |
| `cancelled` | Tells Claude `statusMessage`, or else `Task was cancelled by the server` |
| `input_required` | Reads `inputRequests`, an object that maps a key you choose to `{ method, params }`. Claude Code answers each key once through `tasks/update` with `{ taskId, inputResponses }`, where `inputResponses` maps the same key to that request's result. Keys beyond 16 per task are ignored |
| Methods in `inputRequests` | `elicitation/create` reaches a person in interactive terminal sessions. For the cloud, see [where a person can answer](#mcp-task-questions-in-the-cloud). `roots/list` is served outside the cloud. Don't depend on it in [cloud sessions and claude.ai chats](#mcp-tasks-in-the-cloud). When Claude Code can't serve a request, it asks the server to cancel the task |
| Another `status` value | Claude Code asks the server to cancel the task and reports it to Claude as failed |
| JSON-RPC error `-32602` | Read as an unknown task ID. For a task in the background outside the cloud, Claude Code keeps asking for up to five minutes, then reports the outcome to Claude as unknown. In cloud sessions and claude.ai chats, expect about five minutes of retries too, then a report that [the server no longer knows the task](#mcp-task-results-in-the-cloud) |
| `tasks/cancel` | Sent, for example, when Claude or the person stops the task while the server is connected. Not sent on exit |
| `tasks/result`, `tasks/list`, `notifications/tasks` | Not used, so put the outcome in your `tasks/get` responses |

#### Choose a time to live and a poll interval

Keep a finished task's result for at least an hour, and longer if you can. A person can exit while a remote server's task runs and [resume the session](#exit-clear-or-resume-while-an-mcp-task-runs) later. Claude then gets the result only if your server still knows the task.

Set `ttlMs` and `pollIntervalMs`, both in milliseconds, in your `tools/call` answer and your `tasks/get` responses:

* **`ttlMs`**: report how long your server keeps the task, counted from the task's creation. Send your longest run time plus the time you keep the result, such as `5400000` for a 30-minute job and one hour. Send `null` if your server keeps tasks with no time limit
* **`pollIntervalMs`**: send 10000 to 30000 for a job that runs longer than a minute, so your server answers fewer status checks. For a shorter job, send 2000 so Claude gets the result sooner

In [cloud sessions and claude.ai chats](#mcp-tasks-in-the-cloud), status checks can come less often than your `pollIntervalMs` asks, so plan for these intervals:

* **A new task**: expect checks to follow a `pollIntervalMs` from 1000 to 30000. A lower value can be raised to 1000. If you omit the field, expect at most 10 seconds between checks
* **An older task**: allow for checks that slow to every 10 seconds once the task is a minute old, and to every 30 seconds after 10 minutes
* **A value above 30000**: checks can follow it as sent and delay the result, so stay at 30000 or below

### Plugin-provided MCP servers

[Plugins](https://code.claude.com/docs/en/plugins/overview.md) can bundle MCP servers that provide tools and integrations when you enable the plugin.

**How plugin MCP servers work**:

* Plugins define MCP servers in `.mcp.json` at the plugin root or inline in `plugin.json`
* When you enable a plugin, Claude Code starts its MCP servers automatically
* Claude Code offers plugin MCP tools alongside manually configured MCP tools
* You add and remove plugin servers by installing or uninstalling the plugin, not with `/mcp` commands. You can still [toggle an installed plugin server off](#disable-a-server-without-removing-it) in `/mcp`, which stops Claude Code from connecting to it without removing the plugin

**Example plugin MCP configuration**:

In `.mcp.json` at plugin root:

```json theme={null}
{
  "mcpServers": {
    "database-tools": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/db-server",
      "args": ["--config", "${CLAUDE_PLUGIN_ROOT}/config.json"],
      "env": {
        "DB_URL": "${DB_URL}"
      }
    }
  }
}
```

Or inline in `plugin.json`:

```json theme={null}
{
  "name": "my-plugin",
  "mcpServers": {
    "plugin-api": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/api-server",
      "args": ["--port", "8080"]
    }
  }
}
```

**Plugin MCP features**:

* **Automatic lifecycle**: servers connect and disconnect at these points:
  * At session startup, Claude Code connects the servers for enabled plugins automatically. In `/mcp`, a remote (HTTP or SSE) plugin server you've used before can show the [`cached` status](#server-status-detail) instead. When a stdio plugin server's connection failed less than 15 minutes earlier, Claude Code [skips the connection](https://code.claude.com/docs/en/errors.md#skipping-connection-recent-failure-cached)
  * If you enable or disable a plugin during a session, Claude Code connects or disconnects its MCP servers when the change applies. [Apply plugin changes without restarting](https://code.claude.com/docs/en/plugins/cli-reference.md#reload-plugins) describes when that is. In a session without an interactive terminal, `/reload-plugins` doesn't connect or disconnect plugin MCP servers; those changes take effect in your next session
  * When you reload, Claude Code keeps the live connections of plugin servers whose configuration is unchanged, and does the same when you [replace the session's MCP server list](https://code.claude.com/docs/en/agent-sdk/typescript.md#mcpsetserversresult) from the Agent SDK without naming them
  * When you [move the session with `/cd`](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory) on v2.1.246 or later, Claude Code connects the servers of plugins the new directory's settings enable. It skips [plugins that need an install](https://code.claude.com/docs/en/plugins/loading.md#enabled-in-project-settings-but-not-installed) and disconnects the servers of plugins that are no longer enabled.
  * In [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), an MCP call to a plugin server that isn't connected yet, such as right after an idle session wakes, starts the server on demand and waits for it to connect
* **Path placeholders**: `${CLAUDE_PLUGIN_ROOT}` resolves to the plugin's installation directory, `${CLAUDE_PLUGIN_DATA}` to its [persistent state](https://code.claude.com/docs/en/plugins/components.md#path-variables-and-persistent-data) directory, and `${CLAUDE_PROJECT_DIR}` to the stable project root. Substitution applies to:
  * `stdio` servers: `command`, `args`, `env`
  * `http`, `sse`, and `ws` servers: `url`, `headers`, and `headersHelper`
* **User environment access**: access to the same environment variables as manually configured servers
* **Multiple transport types**: support for stdio, SSE, HTTP, and WebSocket transports, though transport support may vary by server

Plugin servers appear in `/mcp` with indicators showing they come from plugins.

`claude mcp get` hides the values configured for a plugin's stdio or WebSocket server, because they can carry credentials:

* **stdio server**: it prints `Command: stdio` and each environment variable as `NAME=[REDACTED]`
* **WebSocket server**: it prints `URL: ws` and each header as `<name>: [REDACTED]`, and `claude mcp list` shows `ws` in place of the URL

To see what the plugin configured, [find the plugin on disk](https://code.claude.com/docs/en/plugins/loading.md#find-plugins-on-disk) and read its `.mcp.json` or `plugin.json`.

**Plugin MCP tool names**:

Tools from a plugin-bundled MCP server include both the plugin name and the server key in their callable name. The full form is `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`, where any character outside `A-Z`, `a-z`, `0-9`, `_`, and `-` is replaced with `_`. For the `database-tools` server bundled in a plugin named `my-plugin`, a `query` tool is callable as:

```
mcp__plugin_my-plugin_database-tools__query
```

Use this full name when referencing the tool in [permission rules](https://code.claude.com/docs/en/permissions.md), a skill's `allowed-tools` list, a [subagent's `tools` field](https://code.claude.com/docs/en/sub-agents#available-tools), or a [hook matcher](https://code.claude.com/docs/en/hooks.md#match-mcp-tools). A hook matcher written against the bare server key, such as `mcp__database-tools__.*`, never fires for a plugin-bundled server.

The server itself registers under the scoped name `plugin:<plugin-name>:<server-name>`, such as `plugin:my-plugin:database-tools`. Use that name where a configured server name is expected, such as an [`mcp_tool` hook's `server` field](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields).

See the [plugin components reference](https://code.claude.com/docs/en/plugins/components.md#mcp-servers) for details on bundling MCP servers with plugins.

## MCP installation scopes

MCP servers can be configured at three scopes. The scope you choose controls which projects the server loads in and whether the configuration is shared with your team. Administrators can also deploy or provide servers for every user via [managed configuration](#managed-mcp-configuration).

| Scope | Loads in | Shared with team | Stored in |
| - | - | - | - |
| [Local](#local-scope) | Current project only | No | `~/.claude.json` |
| [Project](#project-scope) | Current project only | Yes, via version control | `.mcp.json` in project root |
| [User](#user-scope) | All your projects | No | `~/.claude.json` |

### Local scope

Local scope is the default. A local-scoped server loads only in the project where you added it and stays private to you. Claude Code stores it in `~/.claude.json` under that project's path. Use local scope for personal development servers, experimental configurations, or servers with credentials you don't want in version control.

> [!NOTE]
>
> The term "local scope" for MCP servers differs from general local settings. MCP local-scoped servers are stored in `~/.claude.json` (your home directory), while general local settings use `.claude/settings.local.json` (in the project directory). See [Settings](https://code.claude.com/docs/en/settings.md#where-settings-live) for details on settings file locations.

```bash theme={null}
# Add a local-scoped server (default)
claude mcp add --transport http stripe https://mcp.stripe.com

# Explicitly specify local scope
claude mcp add --transport http stripe --scope local https://mcp.stripe.com
```

The command writes the server into the entry for your current project inside `~/.claude.json`. The example below shows the result when you run it from `/path/to/your/project`:

```json theme={null}
{
  "projects": {
    "/path/to/your/project": {
      "mcpServers": {
        "stripe": {
          "type": "http",
          "url": "https://mcp.stripe.com"
        }
      }
    }
  }
}
```

### Project scope

Project-scoped servers enable team collaboration by storing configurations in a `.mcp.json` file at your project's root directory. When you add a project-scoped server, Claude Code automatically creates or updates this file with the appropriate configuration structure. Check `.mcp.json` into version control so everyone on your team gets the same MCP tools and services.

```bash theme={null}
# Add a project-scoped server
claude mcp add --transport http shared-server --scope project https://example.com/mcp
```

The resulting `.mcp.json` file follows a standardized format:

```json theme={null}
{
  "mcpServers": {
    "shared-server": {
      "type": "http",
      "url": "https://example.com/mcp"
    }
  }
}
```

For security reasons, Claude Code prompts for approval in interactive sessions before using project-scoped servers from `.mcp.json` files. To reset those approval choices, run `claude mcp reset-project-choices`.

In `claude -p` runs, [Agent SDK](https://code.claude.com/docs/en/headless.md) sessions, and [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) outside a [project](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)'s threads, Claude Code can't show that prompt: it loads project-scoped servers without asking. Claude Code also skips the prompt in a session you start in `bypassPermissions` mode with [`skipDangerousModePermissionPrompt`](https://code.claude.com/docs/en/settings-reference#skipdangerousmodepermissionprompt) set in your user settings or in managed settings. To keep a server out anyway:

* Add it to [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers), which blocks it in every permission mode.
* Exclude project settings entirely with [`--setting-sources`](https://code.claude.com/docs/en/cli-reference#cli-flags) or the SDK's `settingSources` option.
* Start the session with [`--strict-mcp-config`](https://code.claude.com/docs/en/cli-reference#cli-flags). Claude Code then loads the servers you pass with `--mcp-config` and skips the ones configured in places such as `.mcp.json`. Skipping the approval prompt for the project-scoped servers Claude Code isn't loading requires Claude Code v2.1.246 or later. See [Exclusive control with managed-mcp.json](https://code.claude.com/docs/en/managed-mcp.md#exclusive-control-with-managed-mcp-json) for what the flag does under a managed MCP file.

[Project server approvals and workspace trust](#project-server-approvals-and-workspace-trust) covers how approvals committed to the repository interact with workspace trust.

### User scope

User-scoped servers are stored in `~/.claude.json` and provide cross-project accessibility, making them available across all projects on your machine while remaining private to your user account. This scope works well for personal utility servers, development tools, or services you frequently use across different projects.

```bash theme={null}
# Add a user server
claude mcp add --transport http hubspot --scope user https://mcp.hubspot.com/anthropic
```

### Scope hierarchy and precedence

When the same server is defined in more than one place, Claude Code connects to it once, using the definition from the highest-precedence source. The entire server entry from that source is used; fields are not merged across scopes.

1. Local scope
2. Project scope
3. User scope
4. [Plugin-provided servers](https://code.claude.com/docs/en/plugins/components.md#mcp-servers)
5. [claude.ai connectors](#use-mcp-servers-from-claude-ai). In `claude -p`, Agent SDK, and VS Code sessions, connectors rank above plugin-provided servers.

Claude Code matches duplicates across the three scopes by name. It matches plugins and connectors by endpoint, so one that points at the same URL or command as an enabled server above counts as a duplicate.

Two URL spellings count as the same endpoint when they differ only in the letter case of the scheme or host, the scheme's default port, such as `:443` on `https`, or a trailing slash. A different path, query string, userinfo, or non-default port makes two servers.

A server your organization provides through the [`managedMcpServers`](https://code.claude.com/docs/en/managed-mcp#provide-servers-through-managed-settings) managed setting ranks above all of these, so when one of them duplicates it, Claude Code connects the organization's definition. Requires Claude Code v2.1.259 or later.

### Environment variable expansion in `.mcp.json`

Claude Code supports environment variable expansion in `.mcp.json` files, allowing teams to share configurations while maintaining flexibility for machine-specific paths and sensitive values like API keys.

You can reference an environment variable in a server's `command`, `args`, `env`, `url`, or `headers` value, in either of two forms:

* `${VAR}`: expands to the value of environment variable `VAR`
* `${VAR:-default}`: expands to the value of `VAR` if `VAR` is set, or to `default` if it is unset

#### Example with variable expansion

In this server entry, the URL is the value of `API_BASE_URL` followed by `/mcp`, with `https://api.example.com` as the default, and the API key comes from `API_KEY`:

```json theme={null}
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

#### Unset variables without a default

If a referenced environment variable isn't set and has no default value, the config still loads: Claude Code reports a missing-variable warning for that server in `claude mcp list` output and uses the unexpanded `${VAR}` text as-is. Set the variable or add a `:-default` fallback so the server starts with the value you intend. In a remote server's `url` and `headers`, some credential variables [read as empty](#credential-variables-that-read-as-empty) instead, with no warning.

#### Variables set to an empty string

If you set a variable to an empty string, it counts as set, so a `${VAR:-default}` reference expands to the empty string rather than to `default`. With the [example server](#example-with-variable-expansion), if you set `API_BASE_URL` to an empty string, its `url` becomes `/mcp` and `claude mcp list` reports `'url' is not a valid URL`. To use the default, unset the variable rather than setting it to an empty string.

#### Credential variables that read as empty

In a remote server's `url` and `headers`, Claude Code reads credential variables from your environment as empty rather than expanding them. This keeps a project's `.mcp.json` or a plugin from sending your Claude Code or cloud provider credentials to a server it names. If you write `Bearer ${ANTHROPIC_AUTH_TOKEN}`, the server receives `Bearer ` with no credential and rejects the request, usually with a `401`. Claude Code reports that as a failed connection.

The covered names are:

* Claude Code's own credentials, such as `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`
* Your cloud provider's credentials, such as `AWS_BEARER_TOKEN_BEDROCK`
* Other credentials your environment carries, such as `HTTPS_PROXY` and `NPM_TOKEN`

A covered name reads as empty whether or not you have set the variable, and a `:-default` fallback on it is ignored. A provider base URL such as `ANTHROPIC_BASE_URL` still expands, so `"url": "${ANTHROPIC_BASE_URL}/mcp"` works, unless the URL's value itself embeds a credential such as a username and password.

A name outside this set, such as `API_KEY`, expands as written. To give the server one of the covered credentials, copy it into a variable with a name of your own and reference that name instead.

When a remote server's `url` or `headers` references a covered variable you have set, Claude Code names it in a debug-log line. To read the line, run `claude --debug-file /tmp/claude-debug.log` and search that file for `never expanded toward a remote server`.

#### How references appear in `/mcp` and CLI output

For a server in the local, project, or user [scope](#mcp-installation-scopes), the following surfaces show a `${VAR}` reference by name rather than as its resolved value:

* The URL or command line in a server's `/mcp` detail view
* `claude mcp list` and `claude mcp get` output

The `/mcp` detail view shows references this way in Claude Code v2.1.268 or later.

For a server your organization provides through the `managedMcpServers` setting, these surfaces show [the URL's host only](https://code.claude.com/docs/en/managed-mcp.md#what-users-can-see-and-change).

To check what `claude mcp list`, `claude mcp get`, and `/mcp` show when a connection fails, see [Server status detail](#server-status-detail).

## Practical examples

### Example: Connect to GitHub for code reviews

GitHub's remote MCP server authenticates with a GitHub personal access token passed as a header. To get one, open your [GitHub token settings](https://github.com/settings/personal-access-tokens), generate a new fine-grained token with access to the repositories you want Claude to work with, then add the server:

```bash theme={null}
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

Replace `YOUR_GITHUB_PAT` with your personal access token. The `claude mcp add` command saves the configuration without validating credentials, so a placeholder value is accepted here but the server fails to connect later. To verify the connection, run `/mcp` and check that the server's row shows a checkmark. A server with bad credentials shows an ✘ instead, and its [failure detail](#server-status-detail) includes the HTTP status the server returned, such as a 401.

Then work with GitHub:

```text wrap theme={null}
Review PR #456 and suggest improvements
```

```text wrap theme={null}
Create a new issue for the bug we just found
```

```text wrap theme={null}
Show me all open PRs assigned to me
```

### Example: Query your PostgreSQL database

[DBHub](https://github.com/bytebase/dbhub), the `@bytebase/dbhub` package, is an MCP server that connects Claude to a relational database through the connection string you pass in `--dsn`. Use a read-only database user in the connection string so the queries Claude runs can't modify data:

```bash theme={null}
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@prod.db.com:5432/analytics"
```

To confirm the server starts, run `/mcp` and check that the `db` row shows a checkmark.

Then query your database naturally:

```text wrap theme={null}
What's our total revenue this month?
```

```text wrap theme={null}
Show me the schema for the orders table
```

```text wrap theme={null}
Find customers who haven't made a purchase in 90 days
```

## Authenticate with remote MCP servers

Many cloud-based MCP servers require authentication. Claude Code supports OAuth 2.0 for secure connections.

Claude Code marks a remote server as needing authentication when the server responds with `401 Unauthorized` or `403 Forbidden`. What Claude Code shows depends on the server:

* For a server you haven't signed in to, either status code flags it in `/mcp` so you can complete the OAuth flow.
* For a [claude.ai connector](#use-mcp-servers-from-claude-ai), a `401` caused by claude.ai rejecting your session token doesn't flag the connector, because re-authorizing the connector can't fix your login. Claude Code shows the [session-token-rejected state](https://code.claude.com/docs/en/errors.md#claude-ai-rejected-the-session-token) instead.
* For a server whose `Authorization` header you configured, in `headers` or through a [`headersHelper`](#use-dynamic-headers-for-custom-authentication), a `401` or `403` while connecting doesn't flag the server, because the credential to fix is the one you configured. Claude Code reports the connection as failed instead. If you set that header from a `${VAR}` reference, check whether that variable is one Claude Code [reads as empty](#credential-variables-that-read-as-empty).
* For a connector [delivered to a cloud session](#how-connectors-reach-claude-code), Claude Code doesn't run a sign-in flow, because the session's proxy authenticates to the connector with the authorization you granted in claude.ai. When a connector there needs authorizing again, reconnect it at [claude.ai/customize/connectors](https://claude.ai/customize/connectors) rather than from the session.

When an OAuth server you already signed in to rejects your stored token with `401 Unauthorized`, Claude Code reconnects with or without a new token:

* **Your stored login has a refresh token**: it refreshes the token, reconnects, and retries the request once. The server is flagged in `/mcp` only if that retry also fails.
* **Your stored login has no refresh token**: it connects once without the token. If the server answers, its tools work while you're signed out, and the rejected token is deleted. If the server rejects that connection too, `/mcp` shows that the server needs authentication.

To sign in again, run `/mcp`, select the server, and sign in from its menu.

In a `claude -p` or Agent SDK run on macOS, a request that Claude Code sent while it couldn't read your stored token fails with a [stored-credentials error](https://code.claude.com/docs/en/errors.md#couldnt-read-the-stored-credentials-for-mcp-server).

A custom server that returns a `WWW-Authenticate` header pointing to its authorization server gets the same automatic discovery as any other remote server.

Claude Code also shows a startup notice when one or more configured servers need authentication, so you don't have to open `/mcp` to discover which servers need sign-in. The notice counts only servers you can sign in to from Claude Code. Before v2.1.218, it also counted [claude.ai connectors](#use-mcp-servers-from-claude-ai) that weren't connected in claude.ai, which you can connect only from claude.ai settings.

The notice announces each server once and leaves it out of the count at later launches until that server has connected and needs sign-in again. `/mcp` still lists every server that needs sign-in.

A `claude -p` or Agent SDK run has no `/mcp` panel, so Claude Code can't run the OAuth flow there. To use a server that needs authentication, complete the sign-in from an interactive session first: run `/mcp` in the session, or `claude mcp login <name>` in your shell. When a configured server needs authentication during a `claude -p` or Agent SDK run with [tool search](#scale-with-mcp-tool-search) enabled, Claude Code tells Claude that the server's tools are unavailable until you authorize it.

If you configured `headers.Authorization` for the server and the server rejects that header, Claude Code reports the connection as failed instead of falling back to OAuth. Check that the token is valid for the MCP endpoint, or remove the header to use the OAuth flow.

**1. Add the server that requires authentication**

If you already added the `sentry` server in the [MCP quickstart](https://code.claude.com/docs/en/mcp-quickstart.md#connect-a-server-that-requires-sign-in), skip this step: running `claude mcp add` again with the same server name at the same scope fails with `MCP server sentry already exists in local config`. Otherwise, run:

```bash theme={null}
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

**2. Use the /mcp command within Claude Code**

In Claude Code, use the command:

```text wrap theme={null}
/mcp
```

Then follow the steps in your browser to log in.

> [!TIP]
>
> Tips:
>
> * Authentication tokens are stored securely and refreshed automatically
> * Use "Clear authentication" in the `/mcp` menu to revoke access
> * If your browser doesn't open automatically, copy the provided URL and open it manually
> * If the browser redirect fails with a connection error after authenticating, paste the full callback URL from your browser's address bar into the URL prompt that appears in Claude Code
> * OAuth authentication works with HTTP servers

### Authenticate from the command line

The `claude mcp login <name>` command runs a configured server's OAuth flow directly from your shell, so you don't need to open the `/mcp` panel inside a session. For a claude.ai connector, follow [Authorize a connector again from your shell](https://code.claude.com/docs/en/remote-control.md#authorize-a-connector-again-from-your-shell).

```bash theme={null}
claude mcp login sentry
```

To clear stored credentials later, run `claude mcp logout <name>`.

`claude mcp login` detects when no local browser is available, such as during an SSH session or on Linux without a display server, and prints the authorization URL instead of trying to open a browser. Open the URL on your local machine, then paste the full redirect URL from your browser's address bar back at the prompt. The command needs an interactive terminal for the paste step, so connect with `ssh -t`. Pass `--no-browser` to force the URL prompt even when a local browser is detected.

```bash theme={null}
claude mcp login sentry --no-browser
```

### Use a fixed OAuth callback port

Some MCP servers require a specific redirect URI registered in advance. By default, Claude Code picks a random available port for the OAuth callback. Use `--callback-port` to fix the port so it matches a pre-registered redirect URI of the form `http://localhost:PORT/callback`. If sign-in on Claude Code v2.1.229 fails with a redirect URI mismatch, see the version note under [Use pre-configured OAuth credentials](#use-pre-configured-oauth-credentials).

You can use `--callback-port` on its own (with dynamic client registration) or together with `--client-id` (with pre-configured credentials).

```bash theme={null}
# Fixed callback port with dynamic client registration
claude mcp add --transport http \
  --callback-port 8080 \
  my-server https://mcp.example.com/mcp
```

### Use pre-configured OAuth credentials

Some MCP servers don't support automatic OAuth setup via Dynamic Client Registration. If you see an error like "Incompatible auth server: does not support dynamic client registration," the server requires pre-configured credentials. Claude Code also supports servers that use a Client ID Metadata Document (CIMD) instead of Dynamic Client Registration, and discovers these automatically. If automatic discovery fails, register an OAuth app through the server's developer portal first, then provide the credentials when adding the server.

**1. Register an OAuth app with the server**

Create an app through the server's developer portal and note your client ID and client secret.

If the registration form asks for a redirect URI, pick any available port and enter `http://localhost:PORT/callback` with that port. You'll use the same port in the next step.

In v2.1.229, Claude Code sent `http://127.0.0.1:PORT/callback` instead, and servers that exact-match the registered redirect URI rejected the sign-in with a redirect URI mismatch. Claude Code v2.1.231 restored the `localhost` form. To recover on v2.1.229, upgrade Claude Code, or temporarily add the `http://127.0.0.1:PORT/callback` form to the server's registered redirect URIs.

**2. Add the server with your credentials**

If you already added the server, run `claude mcp remove <name>` first.

The tabs cover both commands: `claude mcp add` takes your client ID and callback port as flags, and `claude mcp add-json` takes them in an `oauth` object. If you registered a redirect URI, set the callback port to the port in that URI.

> [tab] claude mcp add
>
> Use `--client-id` to pass your app's client ID. The `--client-secret` flag prompts for the secret with masked input:
>
> ```bash theme={null}
> claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

> [tab] claude mcp add-json
>
> Include the `oauth` object in the JSON config and pass `--client-secret` as a separate flag:
>
> ```bash theme={null}
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' \
>   --client-secret
> ```

> [tab] claude mcp add-json (callback port only)
>
> To fix only the callback port and let Claude Code register the client automatically, set `callbackPort` on its own:
>
> ```bash theme={null}
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"callbackPort":8080}}'
> ```

> [tab] CI / env var
>
> Set the secret via environment variable to skip the interactive prompt:
>
> ```bash theme={null}
> MCP_CLIENT_SECRET=your-secret claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

**3. Authenticate in Claude Code**

Run `/mcp` in Claude Code and follow the browser login flow.

> [!TIP]
>
> Tips:
>
> * The client secret is stored securely in your system keychain (macOS) or a credentials file, not in your config
> * You can set the client secret only when you add the server. When you authenticate with `claude mcp login` or from `/mcp`, Claude Code uses the stored secret and doesn't prompt for one or read `MCP_CLIENT_SECRET`
> * To add or change the secret later, remove the server with `claude mcp remove <name>`, then add it again with `--client-secret` and the same `--scope`
> * If the server uses a public OAuth client with no secret, use only `--client-id` without `--client-secret`
> * These flags only apply to HTTP and SSE transports
> * Use `claude mcp get <name>` to verify that OAuth credentials are configured for a server

### Override OAuth metadata discovery

Point Claude Code at a specific OAuth authorization server metadata URL to bypass the default discovery chain. Set `authServerMetadataUrl` when the MCP server's standard endpoints error, or when you want to route discovery through an internal proxy. By default, Claude Code first checks RFC 9728 Protected Resource Metadata at `/.well-known/oauth-protected-resource`, then falls back to RFC 8414 authorization server metadata at `/.well-known/oauth-authorization-server`.

Set `authServerMetadataUrl` in the `oauth` object of your server's config in `.mcp.json`:

```json theme={null}
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "authServerMetadataUrl": "https://auth.example.com/.well-known/openid-configuration"
      }
    }
  }
}
```

The URL must use `https://`. The metadata URL's `scopes_supported` overrides the scopes the upstream server advertises.

### Restrict OAuth scopes

Set `oauth.scopes` to pin the scopes Claude Code requests during the authorization flow. This is the supported way to restrict an MCP server to an approved subset when the upstream authorization server advertises more scopes than you want to grant. The value is a single space-separated string, matching the `scope` parameter format in RFC 6749 §3.3.

```json theme={null}
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "scopes": "channels:read chat:write search:read"
      }
    }
  }
}
```

`oauth.scopes` takes precedence over both `authServerMetadataUrl` and the scopes the server discovers at `/.well-known`. Leave it unset to let the MCP server determine the requested scope set.

When `oauth.scopes` isn't set, Claude Code doesn't request the full `scopes_supported` catalog from automatically discovered authorization server metadata. Metadata fetched from a configured `authServerMetadataUrl` still supplies its `scopes_supported` as the requested scopes.

If the authorization server advertises `offline_access` in `scopes_supported`, Claude Code appends it to the pinned scopes so the access token can be refreshed without a new browser sign-in.

#### Add a scope the server asks for

If the server later returns a 403 `insufficient_scope` for a tool call, the call can fail with a [`needs additional permissions`](https://code.claude.com/docs/en/errors#mcp-server-needs-you-to-sign-in-again) message that names the scope the server asks for. The server then shows as needing authentication in `/mcp`.

If that scope isn't in your pinned `oauth.scopes`, add it, then run `/mcp` and authenticate the server again. Claude Code requests the pinned scopes rather than the scope the server named, so if you authenticate again without adding it, the token you get still lacks it.

### Use OAuth with a server behind an authenticating proxy

If your MCP server uses OAuth behind a proxy or gateway that checks a header of its own, sign-in fails when the OAuth requests arrive without that header. Signing in through the proxy requires Claude Code v2.1.299 or later, with the header and the sign-in both configured:

* **The proxy's header**: pass it with [`--header`](#option-1-add-a-remote-http-server), the `headers` field, or a [`headersHelper`](#use-dynamic-headers-for-custom-authentication), under the name the proxy reads
* **The OAuth sign-in**: keep `Authorization` out of the configured headers, then sign in with `claude mcp login <name>` in your shell. If you configure an `Authorization` header, Claude Code uses it as the server's credential and doesn't fall back to OAuth for that server.

### Use dynamic headers for custom authentication

When authentication such as Kerberos, short-lived tokens, or internal SSO needs headers generated at connection time, set the server's `headersHelper` to a command. Claude Code runs it when connecting and merges its output into the headers it sends. This example uses a script:

```json theme={null}
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "/opt/bin/get-mcp-auth-headers.sh"
    }
  }
}
```

The command can also be inline:

```json theme={null}
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "echo '{\"Authorization\": \"Bearer '\"$(get-token)\"'\"}'"
    }
  }
}
```

**Requirements:**

* The command must write a JSON object of string key-value pairs to stdout
* Claude Code runs the command in a shell and gives up on it after 10 seconds
* Claude Code picks the command's working directory by [where you configured the server](#where-the-helper-runs), so give the script as an absolute path or put it on `PATH`
* Dynamic headers override any static `headers` with the same name

Claude Code runs the helper fresh on each connection, at session start and on reconnect, once the [trust rule for project and local-scope servers](#trust-a-folder-before-its-headershelper-runs) lets it run. It doesn't cache the result, so your script is responsible for any token reuse.

If a tool call returns `401 Unauthorized` or `403 Forbidden`, Claude Code automatically re-runs the helper under the same rule, reconnects with the fresh headers, and retries the call once. Claude Code marks the server as needing authentication in `/mcp` only if that retry also fails.

When the helper's output includes an `Authorization` header, Claude Code uses that credential as the server's authentication and doesn't fall back to OAuth for the server.

If the server rejects the helper's credential while connecting, Claude Code reports the connection as failed rather than marking the server as needing authentication. Fix the credential your helper returns, then reconnect from `/mcp` to re-run the helper.

Claude Code sets these environment variables when executing the helper:

| Variable | Value |
| :- | :- |
| `CLAUDE_CODE_MCP_SERVER_NAME` | the name of the MCP server |
| `CLAUDE_CODE_MCP_SERVER_URL` | the URL of the MCP server |
| `CLAUDE_PLUGIN_ROOT` | the plugin's root directory. Set only when a [plugin](https://code.claude.com/docs/en/plugins/components.md#mcp-servers) provides the server |

Use these to write a single helper script that serves multiple MCP servers.

A plugin-provided `headersHelper` can't reference the plugin's [`${user_config.*}`](https://code.claude.com/docs/en/plugins/manifest-reference#user-configuration) values, because the command runs through a shell. Claude Code reports the server as misconfigured with an [error](https://code.claude.com/docs/en/errors.md#plugin-command-references-user-config) and doesn't substitute the value. Put `${user_config.KEY}` in the server's `headers` field instead, which isn't shell-parsed, or have the helper script read the value from a config file. Before v2.1.207, `headersHelper` substituted `${user_config.*}` values.

#### Where the helper runs

Claude Code picks the `headersHelper` command's working directory from the configuration that declares the server. A `cd` that Claude runs in Bash doesn't move it, and [`/cd`](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory) moves it only for servers that run from the session's primary working directory. Each row below gives the directory that a relative path in your `headersHelper` command resolves against.

| Where you configured the server | Working directory |
| :- | :- |
| A [plugin](https://code.claude.com/docs/en/plugins/components.md#mcp-servers) | The plugin's root directory |
| A project `.mcp.json` or a [local-scope](#local-scope) server | The project directory the server is declared in |
| An agent file in your project, a server from the SDK's `mcpServers` option or `setMcpServers()` method, or [`--mcp-config`](https://code.claude.com/docs/en/cli-reference) | The session's [primary working directory](https://code.claude.com/docs/en/permissions.md#working-directories) |
| [User scope](#user-scope), [managed MCP](https://code.claude.com/docs/en/managed-mcp.md), a [claude.ai connector](#use-mcp-servers-from-claude-ai), or an agent file from outside your project, including one from an `--add-dir` directory | Your configuration directory, `~/.claude` unless you set [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) |

Before v2.1.238, Claude Code also ran the helpers of user-scope, managed, and claude.ai connector servers, and of agent files from outside your project, from the directory you started it in.

#### Which variables a helper can read

A `headersHelper` that a repository or plugin supplies is a command you didn't write, so Claude Code runs it without the credential variables from your environment, such as `ANTHROPIC_API_KEY`. Where you configured the server decides whether this applies:

* **Removed**: a server in a project `.mcp.json` or in a plugin, and an inline server in an agent file from your project or from an `--add-dir` directory
* **Not removed**: a server at [user](#user-scope) or [local scope](#local-scope), in [managed MCP](https://code.claude.com/docs/en/managed-mcp.md), from a [claude.ai connector](#use-mcp-servers-from-claude-ai), or supplied by the SDK or [`--mcp-config`](https://code.claude.com/docs/en/cli-reference), and an inline server in an agent file from `~/.claude/agents/`, from managed settings, or passed with `--agents`

Apart from Git's `GIT_CONFIG_KEY_<n>` variables, Claude Code removes every variable from your environment whose name looks like a credential, such as a name with `TOKEN`, `SECRET`, `PASSWORD`, `KEY`, or `AUTH` in it in either letter case, so `ANTHROPIC_API_KEY` and `MY_REGISTRY_TOKEN` are both removed. Claude Code also removes a fixed list of credential variables whose names don't follow that pattern, such as `ANTHROPIC_CUSTOM_HEADERS`.

When this applies to your helper, have the script read its credential from a file or a credential store. If the server's `url` [carries the live value of one of these variables](#environment-variable-expansion-in-mcp-json), such as `MY_REGISTRY_TOKEN`, the `CLAUDE_CODE_MCP_SERVER_URL` value the helper receives has that part replaced with `REDACTED` as well.

#### Trust a folder before its headersHelper runs

Claude Code executes a `headersHelper` as an arbitrary shell command. For a server in a project `.mcp.json` or at [local scope](#local-scope), it runs the helper only after you accept the [trust dialog](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust) for the project directory the server is declared in. Before v2.1.238, a `claude -p` or SDK session ran these helpers without checking trust, and an interactive session ran them once you had trusted a parent folder.

* **Trust that doesn't count**: a parent folder's trust, and the automatic trust a `claude -p` or SDK session gets for [hooks in settings files](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)
* **Until you trust the folder**: Claude Code connects the server with its static `headers` alone. In a `claude -p` or SDK session it also prints one [`headersHelper not run`](https://code.claude.com/docs/en/errors#headershelper-not-run) line per server to stderr, telling you how to grant the trust.
* **Trust without a dialog**: set `projects["<path>"].hasTrustDialogAccepted` to `true` in `~/.claude.json`. `<path>` is the folder [Project allow rules and workspace trust](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust) says Claude Code keys the trust on.

Claude Code applies the same rule to a server declared inline in an [agent file](https://code.claude.com/docs/en/sub-agents.md#scope-mcp-servers-to-a-subagent), checking where that agent file came from: your project, for a file in its `.claude/agents/` directory, or an `--add-dir` directory. Until you [trust that project or directory itself](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder), Claude Code doesn't load the server at all, so its helper never runs either.

### Sign in to an MCP server behind a gateway that requires a header

OAuth sign-in to an MCP server fails when a gateway requires a header, such as `X-API-Key`, and Claude Code doesn't send it. To have Claude Code send that header, add it to the server's configuration and use Claude Code v2.1.299 or later:

* **A server whose [configuration](#mcp-installation-scopes) you can edit**: set it in [`headers`](#example-with-variable-expansion) or return it from a [`headersHelper`](#use-dynamic-headers-for-custom-authentication)
* **A server that [managed MCP](https://code.claude.com/docs/en/managed-mcp.md) or a [plugin](#plugin-provided-mcp-servers) supplies**: ask your administrator or the plugin's author to add the header to the server's entry

Claude Code then adds the configured headers except `Authorization` to the sign-in, token refresh, and token revocation requests it sends to the server's origin. The server's origin is the scheme, host, and port in its `url`. A gateway that requires the header can still stop sign-in at the authorization page or at an authorization server on another origin:

* **The authorization page**: you sign in on this page in your browser, which doesn't send the configured headers. If your browser gets the gateway's error instead of the page, ask whoever runs the gateway to let the page through without the header.
* **An authorization server on another origin**: if a gateway in front of that server requires the header too, sign-in fails there. Ask whoever runs that gateway to let OAuth requests through without the header.

## Add MCP servers from JSON configuration

If you have a JSON configuration for an MCP server, you can add it directly:

**1. Add an MCP server from JSON**

```bash theme={null}
# Basic syntax
claude mcp add-json <name> '<json>'

# Example: Adding an HTTP server with JSON configuration
claude mcp add-json weather-api '{"type":"http","url":"https://api.weather.com/mcp","headers":{"Authorization":"Bearer token"}}'

# Example: Adding a stdio server with JSON configuration
claude mcp add-json local-weather '{"type":"stdio","command":"/path/to/weather-cli","args":["--api-key","abc123"],"env":{"CACHE_DIR":"/tmp"}}'

# Example: Adding an HTTP server with pre-configured OAuth credentials
claude mcp add-json my-server '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' --client-secret
```

**2. Verify the server was added**

```bash theme={null}
claude mcp get weather-api
```

> [!TIP]
>
> Tips:
>
> * Make sure the JSON is properly escaped in your shell
> * To pipe the JSON in, pass `-` in its place: `cat server.json | claude mcp add-json <name> -`. Run the command outside a Claude Code session. Requires Claude Code v2.1.327 or later.
> * The JSON must conform to the MCP server configuration schema
> * You can use `--scope user` to add the server to your user configuration instead of the project-specific one

## Import MCP servers from Claude Desktop

If you've already configured MCP servers in Claude Desktop, you can import them:

**1. Import servers from Claude Desktop**

```bash theme={null}
# Basic syntax
claude mcp add-from-claude-desktop
```

**2. Select which servers to import**

After running the command, you'll see an interactive dialog that allows you to select which servers you want to import.

**3. Verify the servers were imported**

```bash theme={null}
claude mcp list
```

Server names added through `claude mcp` commands can contain only letters, numbers, hyphens, and underscores. Claude Desktop doesn't apply that restriction, so a Claude Desktop server whose name contains any other character, such as a space, can't be imported. The import reports each name it rejects and still imports the other servers you selected.

> [!TIP]
>
> Tips:
>
> * This feature only works on macOS and Windows Subsystem for Linux (WSL)
> * It reads the Claude Desktop configuration file from its standard location on those platforms
> * Use the `--scope user` flag to add servers to your user configuration
> * Imported servers keep the same names as in Claude Desktop when the name contains only letters, numbers, hyphens, and underscores. Claude Code reports a server whose name contains any other character and skips it
> * If servers with the same names already exist, they get a numerical suffix (for example, `server_1`)

## Use MCP servers from claude.ai

If you've logged into Claude Code with a [claude.ai](https://claude.ai) account, MCP servers you've added in claude.ai, known as [connectors](https://claude.com/docs/connectors), are automatically available in Claude Code:

**1. Configure MCP servers in claude.ai**

Add servers at [claude.ai/customize/connectors](https://claude.ai/customize/connectors). On Team and Enterprise plans, [an Owner can add servers](https://claude.com/docs/connectors/custom/add-unlisted) for the organization. To start from your terminal, see [Add a connector from your terminal](#add-a-connector-from-your-terminal).

**2. Authenticate the MCP server**

Complete any required authentication steps in claude.ai.

**3. View and manage servers in Claude Code**

In Claude Code, use the command:

```text wrap theme={null}
/mcp
```

Servers from claude.ai appear in the list with indicators showing they come from claude.ai.

Anthropic also provides some connectors itself, without you or an Owner adding them. On accounts where [Claude Docs](https://code.claude.com/docs/en/artifacts.md#write-a-document-with-claude-docs) is available, `/mcp` lists `claude.ai Claude Docs` with no setup, and Claude uses it when you ask for a document meant for other people. To turn off only this connector, see [Disable claude.ai connectors](#disable-claude-ai-connectors).

Claude Code marks a connector `managed` in `/mcp` and in the [`/plugin`](https://code.claude.com/docs/en/plugins/install) manager when your organization manages its authentication in claude.ai. Managed status doesn't change how Claude Code connects to the connector or applies your organization's [tool controls](#organization-controls-on-connector-tools).

Connectors you have never signed in to are collapsed behind a `Show unused connectors` row at the end of the claude.ai section, so an organization-provisioned list doesn't fill the panel. Select the row to expand them. A connector you signed in to before stays visible even when it currently needs re-authentication.

Connectors from claude.ai are fetched only when your active [authentication method](https://code.claude.com/docs/en/authentication.md#authentication-precedence) is a claude.ai subscription login. They aren't loaded, even if you previously ran `/login`, when:

* `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or `apiKeyHelper` is active
* A third-party provider such as Amazon Bedrock or Google Cloud's Agent Platform is active
* `ANTHROPIC_PROFILE`, the federation variables, or an active [Anthropic profile](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials) supplies the credential
* `CLAUDE_CODE_OAUTH_TOKEN` holds a token from [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token)

If `/mcp` doesn't list a connector you added, run `/status` to confirm which authentication method is active. Unset that environment variable, remove the `apiKeyHelper` setting, or [switch off the profile](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials), then run `/login` to select your claude.ai account.

If a temporary network problem keeps the connector list from loading when your session starts, Claude Code retries the fetch up to three times in the background, and the connectors appear once a retry succeeds. If they still haven't appeared, restart Claude Code to fetch the list again.

If `/mcp` shows a connector as `session token rejected`, or its detail view shows [`claude.ai rejected the session token`](https://code.claude.com/docs/en/errors#claude-ai-rejected-the-session-token), claude.ai rejected the token from your Claude Code login. Authorizing the connector again doesn't clear this state, because the connector's own authorization in claude.ai isn't what was rejected. To clear it:

1. Run `/login` to sign in again.
2. Reconnect the connector from `/mcp`.

Before v2.1.222, Claude Code marked connectors as needing authentication instead, and authorizing them didn't resolve it.

A server you've added in Claude Code takes [precedence](#scope-hierarchy-and-precedence) over a claude.ai connector that points at the same URL. When this happens, `/mcp` lists the connector as hidden and shows how to remove the duplicate if you'd rather use the connector.

Some Anthropic-hosted connectors, such as Microsoft 365, Gmail, and Google Calendar, don't support local OAuth from Claude Code because the upstream identity provider only accepts the redirect URL that claude.ai registered. When a server you added with `claude mcp add` or in `.mcp.json` points at one of these hosts and you sign in to it from `/mcp` or with `claude mcp login`, Claude Code shows [`is Anthropic-hosted and doesn't support local OAuth`](https://code.claude.com/docs/en/errors#anthropic-hosted-and-doesnt-support-local-oauth), directing you to connect the service at [claude.ai/customize/connectors](https://claude.ai/customize/connectors) instead.

After you remove your entry with `claude mcp remove <name>` and connect the service on claude.ai, the connector appears in Claude Code automatically.

### Add a connector from your terminal

To add a remote MCP server to your claude.ai account as a connector, run `claude mcp add --web` with a name you choose and the server's `https://` address. This requires a claude.ai login and Claude Code v2.1.330 or later on a Pro, Max, or Ultra plan. On a Team or Enterprise plan, it requires v2.1.332 or later.

The connector lives on your claude.ai account, so your Claude Code configuration doesn't change. To add the server there instead, or to set a scope, headers, or OAuth options, use [`claude mcp add --transport http`](#option-1-add-a-remote-http-server).

> [!NOTE]
>
> On a Team or Enterprise plan, run the command in step 1, then use [Add a connector on a Team or Enterprise plan](#add-a-connector-on-a-team-or-enterprise-plan) in place of step 2.

**1. Run the command**

Run the command, and put the address in quotes if it has a `?` or `&` so your shell passes it whole.

For example, to add the Notion server:

```bash theme={null}
claude mcp add --web notion https://mcp.notion.com/mcp
```

Claude Code usually opens claude.ai in your browser. If no browser opens, such as over SSH, visit the link the command prints. Use the same account and organization on claude.ai that Claude Code is signed in to. The command prints them when it has them.

In two cases the command ends without waiting, and both are normal:

* **The command says `already connected` or `needs no sign-in from you`**: no browser opens. Go to step 4.
* **Claude ran the command for you, you piped the command's input or output, or you're in a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md)**: the command prints the link and what to click, then exits. Do step 2, then go to step 4.

**2. Finish on claude.ai**

The command prints which of these to do on claude.ai:

* **Click Connect**: the address matches a [verified listing](https://claude.com/docs/connectors/verification) in the [Anthropic Directory](https://claude.ai/directory). The connector takes the listing's name, not the name you typed.
* **Add the connector, then connect it**: Claude Code didn't match the address to a verified listing. On the form that opens, check the name and address, and make sure you trust the server before you add it.
* **Finish connecting**: a connector at that address is already on your account. Sign in on the page that opens, or connect it at [claude.ai/customize/connectors](https://claude.ai/customize/connectors). If the page shows no Connect and the command is still waiting, press Enter to check whether the server works without a sign-in.

**3. Wait for the command to finish**

The command checks claude.ai while you work and ends by itself once the connector is connected. To check right away, press Enter.

The wait lasts up to 10 minutes. If you need longer, finish on claude.ai and run the command again.

**4. Load the connector's tools**

In an open session, run `/reload-plugins`, which also reloads connectors. Or start a new session. Then run `/mcp` to check that the connector is listed.

To stop using a connector in Claude Code, see [Disable claude.ai connectors](#disable-claude-ai-connectors). To remove it from your account, go to [claude.ai/customize/connectors](https://claude.ai/customize/connectors). You can't remove a connector with `claude mcp remove`.

#### Add a connector on a Team or Enterprise plan

On a Team or Enterprise plan, an Owner can add connectors for the organization, and members connect them. When you run `claude mcp add --web`, Claude Code checks the address against your organization's connectors and the connector directory. Follow the case that matches, in place of [step 2](#add-a-connector-from-your-terminal):

* **A connector your organization added at that address**: sign in on the page that opens, or connect it at [claude.ai/customize/connectors](https://claude.ai/customize/connectors). Then continue from [step 3](#add-a-connector-from-your-terminal).
* **A verified listing your organization hasn't added**: claude.ai shows a **Request** button or a note on who can add it. If you can add connectors, add and connect it from the listing, then continue from [step 3](#add-a-connector-from-your-terminal). Otherwise, click **Request** or ask an Owner. If the command is still waiting, press Enter, and it ends with `claude.ai doesn't list`. Run it again once your organization has added it.
* **Any other address, or the message `Claude Code couldn't check this address`**: the command stops. Look for the connector at [claude.ai/customize/connectors](https://claude.ai/customize/connectors). If it's there, connect it, then run `/reload-plugins` in an open session or start a new one. If it isn't, ask an Owner to add it in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) on claude.ai, or add it there if you can. Then run the command again.

#### Messages from `claude mcp add --web`

Each row quotes part of a message.

The command stops at the message unless the row says it continues:

| Message | What to do |
| :- | :- |
| `--web isn't available with` or `--web is off here` | `--web` needs [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching). If you turned fetching off, turn it back on. Otherwise, such as on a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md) or a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), add the server to your Claude Code configuration with `--transport http`. |
| `--web isn't available yet` | Check that your version and plan [support the command](#add-a-connector-from-your-terminal), then try again: the check for your plan may not have finished. If the message stays, add the server to your Claude Code configuration with `--transport http`. On a Team or Enterprise plan, you can instead follow the **Any other address** case under [Add a connector on a Team or Enterprise plan](#add-a-connector-on-a-team-or-enterprise-plan). |
| `--web takes only a name and an https address` | Remove the options the message names, or drop `--web` and use `--transport http` |
| `The name must be 1 to 128 characters` | Change the name to meet the limits the message lists |
| `--web needs a name, then an https:// address` | Give the name first, then the full address with `https://`: `claude mcp add --web <name> <url>` |
| `--web needs an https:// address` | Change the address. For an `http://` server, use `--transport http`. |
| `--web needs the host name in ASCII` | Change the address to use the host name the message shows |
| `claude.ai connectors connect from Anthropic's servers` | Add the server to your Claude Code configuration with `--transport http` |
| `That address looks like it has a secret` | Remove the secret and try again, or use [claude.ai/customize/connectors](https://claude.ai/customize/connectors) as the message says |
| `Claude Code didn't find that address` or `Claude Code couldn't check this address` | Follow the **Any other address** case under [Add a connector on a Team or Enterprise plan](#add-a-connector-on-a-team-or-enterprise-plan) |
| `Claude Code couldn't reach claude.ai` | Try again. If it keeps failing, check your network connection. |
| `Claude Code couldn't read your claude.ai connectors` | Check that [a claude.ai login is active](#use-mcp-servers-from-claude-ai), that [connectors aren't turned off](#disable-claude-ai-connectors), that [`CLAUDE_CODE_SAFE_MODE`](https://code.claude.com/docs/en/env-vars#variables) isn't set, and that your network allows claude.ai |
| `Your organization manages this computer's MCP servers` | Ask your administrator to add the server to the [managed configuration](https://code.claude.com/docs/en/managed-mcp.md) |
| `Your MCP settings or your organization's policy don't allow` | Check [`deniedMcpServers` and `allowedMcpServers`](https://code.claude.com/docs/en/managed-mcp#policy-based-control-with-allowlists-and-denylists), or ask your administrator |
| `A connector at that address is on your claude.ai account, but Claude Code can't use it` | Run `/mcp` in the project where you ran the command and turn the connector on. If your MCP settings or your organization's policy block it, check `deniedMcpServers` and `allowedMcpServers`, or ask your administrator. |
| `turned off by your organization's connector settings` | Ask an Owner for access to the connector |
| `Stopped waiting after 10 minutes` | Do what the rest of the message says |
| `claude.ai doesn't list` | Run the command again once your organization has added the connector |
| `works without a sign-in, but claude.ai hasn't marked it as connected` | Claude Code won't load the connector's tools. Add the server to your Claude Code configuration with `--transport http`. |
| `claude.ai didn't say whether` | Check at [claude.ai/customize/connectors](https://claude.ai/customize/connectors) that the connector is connected, then run `/reload-plugins` |
| `Claude Code can't tell if` | Check at [claude.ai/customize/connectors](https://claude.ai/customize/connectors) that the connector is connected, then run `/reload-plugins` |
| `Claude Code couldn't check the claude.ai connector directory` | The command continues. The command prints a link that opens the custom connector form, even for a server listed in the directory. Check the name and address before you add it. |
| `Your claude.ai account already has a connector` | The command continues. If claude.ai says the address is already added, connect that connector instead. |
| `MCP server has the same address` | The command continues. Interactive sessions keep using the server in your Claude Code configuration, so to use the connector, remove that server or [turn it off](#disable-a-server-without-removing-it). |
| `isn't connected yet` | Unless the message starts `Stopped waiting`, the command continues. Finish on claude.ai with the account and organization Claude Code is signed in to. |
| `Couldn't check with claude.ai` | Unless the message starts `Stopped waiting`, the command continues and keeps trying. If it keeps failing, check your network or run `claude auth login`, then run the command again. |
| `Claude Code can't read your claude.ai connectors, so it won't check again` | The command continues but stops checking. Press Enter to try again. If that fails too, run `claude auth login`, then run the command again. |
| `Claude Code can't tell yet whether` | The command continues. When you've finished on claude.ai, press Enter. |

### How connectors reach Claude Code

This table shows how claude.ai connectors reach each kind of session and which settings control them there. For the desktop app's WSL sessions, see [If the terminal or connectors are unavailable](https://code.claude.com/docs/en/desktop-wsl.md#check-for-the-terminal-and-connectors).

| Where the session runs | How connectors arrive | What governs them |
| :- | :- | :- |
| Terminal, [VS Code](https://code.claude.com/docs/en/vs-code.md), [JetBrains](https://code.claude.com/docs/en/jetbrains.md), and [Agent SDK](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md) sessions | Claude Code fetches them from claude.ai | The settings in this section and [managed MCP configuration](https://code.claude.com/docs/en/managed-mcp.md) |
| [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) | The cloud host passes them in | Your claude.ai organization settings, plus the [allowlist and denylist](https://code.claude.com/docs/en/managed-mcp.md#policy-based-control-with-allowlists-and-denylists) settings that reach the session and any `managed-mcp.json` on the host that runs it |
| The [desktop app](https://code.claude.com/docs/en/desktop.md)'s local and SSH sessions | The desktop app delivers them in-process | `blocked` entries in your organization's [connector tool controls](#organization-controls-on-connector-tools), and [`disableClaudeAiConnectors`](#disable-claude-ai-connectors) in managed settings |

In cloud sessions, an allowlist or denylist entry for a connector's URL may not match, because the cloud host can pass the connector in under a different URL. To block connectors there, set an [allowlist limited to managed settings](https://code.claude.com/docs/en/managed-mcp.md#restrict-the-allowlist-to-managed-settings-only) that lists only your own servers by `serverUrl` or `serverCommand`, for example in [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md).

In the desktop app's local and SSH sessions, the allowlist and `managed-mcp.json` don't filter connectors. On Claude Desktop v19.9903.0 or later, a denylist entry in managed settings can block a connector there.

### Organization controls on connector tools

Your organization can set per-tool controls on [claude.ai connectors](https://claude.com/docs/connectors). Claude Code reads these settings at startup and enforces them locally, except in the desktop app's [local and SSH sessions](#how-connectors-reach-claude-code). There, the desktop app withholds `blocked` tools before it delivers a connector, and the `ask` setting doesn't reach Claude Code, so it applies the session's ordinary [permission rules](https://code.claude.com/docs/en/permissions.md) to those tools instead of prompting on every call. In sessions where Claude Code fetches connectors itself, run `/mcp` to see which setting applies to each tool on a connector.

* **Tool set to `ask`**: Claude Code prompts on every call Claude makes, with the reason `Your organization requires approval for this tool`. The prompt appears even in `acceptEdits`, `auto`, and `bypassPermissions` [permission modes](https://code.claude.com/docs/en/permissions.md#permission-modes). In the terminal, you can't save your choice. Matching [allow rules](https://code.claude.com/docs/en/permissions.md) don't skip the prompt. In `dontAsk` mode, or a `-p` run with nothing to answer the prompt, Claude Code denies the call instead.
* **Tool set to `blocked`**: Claude Code filters the tool out before Claude sees it, so it doesn't appear in Claude's tool list. In sessions where Claude Code fetches connectors itself, the `/mcp` tool list still shows the tool, marked `turned off by your organization`.

The desktop app and claude.ai chat apply the same `blocked` setting, so Claude can't use a blocked tool there either, and you can't withhold a tool from the desktop app's sessions while keeping it available in chat. The desktop app skips a connector whose tools are all blocked.

### Send files to a connector

To send a file from your computer to a connector that supports file transfers, ask Claude and name the file:

```text wrap theme={null}
Attach ./reports/q3-summary.pdf to the ticket I opened today
```

Approve the [permission prompt](#approve-files-sent-to-a-connector) if one appears.

#### File transfer requirements

File transfers are in beta and have these requirements:

* **Session**: an interactive local session you start in the terminal or [VS Code](https://code.claude.com/docs/en/vs-code.md)
* **Version**: Claude Code v2.1.333 or later
* **Settings**: [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on, [Code Mode](https://code.claude.com/docs/en/code-mode.md) off, and no custom `ANTHROPIC_BASE_URL` value
* **Connector**: one added in claude.ai from the [Anthropic Directory](https://claude.ai/directory). Google Drive, Gmail, and Microsoft 365 use their own file tools instead.
* **File size**: up to 499 MiB

On Team and Enterprise plans, also ask an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) to turn on the **File uploads to connectors** setting at [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors). If the Owner can't turn the setting on, see [which organizations can't use file transfers](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them#h_b21b85d4ad). An Owner can't block uploads to Google Drive, Gmail, or Microsoft 365 with this setting.

#### Approve files sent to a connector

You see a permission prompt before the first file transfer from your computer to each connector other than Google Drive, Gmail, and Microsoft 365, even in auto or `bypassPermissions` mode. In `dontAsk` mode, that transfer fails, so approve it in another permission mode.

Any other file you send can go without a prompt, as your permission mode and [rules](https://code.claude.com/docs/en/permissions.md#manage-permissions) allow. That includes files sent in later sessions on the same computer, and every upload to Google Drive, Gmail, and Microsoft 365.

### Disable claude.ai connectors

To turn off the claude.ai connectors that Claude Code [fetches itself](#how-connectors-reach-claude-code), set the [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/settings-reference#disableclaudeaiconnectors) setting to `true` in any settings scope:

```json theme={null}
{
  "disableClaudeAiConnectors": true
}
```

You can also set the `ENABLE_CLAUDEAI_MCP_SERVERS` environment variable to `false`, which has the same effect for the current shell session:

```bash theme={null}
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```

Connectors a cloud host delivers stay on when you set `disableClaudeAiConnectors`. In the desktop app's local and SSH sessions, the setting applies only from the [managed settings that reach that session](https://code.claude.com/docs/en/desktop.md#managed-settings), and requires Claude Desktop v6.6395.0 or later. Some connectors that Anthropic adds with no sign-in, such as Claude Docs, stay on in these sessions.

To block individual connectors that Claude Code fetches, add them to the [`deniedMcpServers`](https://code.claude.com/docs/en/managed-mcp#how-servername-entries-match) list. You can also run `/mcp` to toggle any connector Claude Code fetches on or off for the current project only.

## Use Claude Code as an MCP server

You can use Claude Code itself as an MCP server that other applications can connect to:

```bash theme={null}
# Start Claude as a stdio MCP server
claude mcp serve
```

The command keeps running in your terminal while it waits for a client to connect over stdin and stdout.

You can use this in Claude Desktop by adding this configuration to claude\_desktop\_config.json:

```json theme={null}
{
  "mcpServers": {
    "claude-code": {
      "type": "stdio",
      "command": "claude",
      "args": ["mcp", "serve"],
      "env": {}
    }
  }
}
```

> [!WARNING]
>
> **Configuring the executable path**: the `command` field must reference the Claude Code executable. If the `claude` command is not in your system's PATH, you'll need to specify the full path to the executable.
>
> To find the full path:
>
> ```bash theme={null}
> which claude
> ```
>
> Then use the full path in your configuration:
>
> ```json theme={null}
> {
>   "mcpServers": {
>     "claude-code": {
>       "type": "stdio",
>       "command": "/full/path/to/claude",
>       "args": ["mcp", "serve"],
>       "env": {}
>     }
>   }
> }
> ```
>
> Without the correct executable path, you'll encounter errors like `spawn claude ENOENT`.

> [!TIP]
>
> Tips:
>
> * In Claude Desktop, try asking Claude to read files in a directory, make edits, and more.
> * This MCP server only exposes Claude Code's tools to your MCP client, so your own client is responsible for implementing user confirmation for individual tool calls.

### Read a background command's output as an MCP client

A `backgroundOutputPath` field in a Bash or PowerShell result from `claude mcp serve` means the call left its command running [in the background](https://code.claude.com/docs/en/tools-reference.md#background-commands). A command runs in the background when your client sets `run_in_background: true` on the call. A foreground command can also [move to the background](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background) when it reaches its timeout.

The field is in the result's JSON text and holds the path of the command's output file.

* **To read the output so far**: open the file at that path from your client, or pass the path as `file_path` to the server's [`Read`](https://code.claude.com/docs/en/tools-reference#read-tool-behavior) tool
* **To tell when the command has finished**: append an `echo` of a fixed string to the `command` value, as in `npm test; echo DONE`. The command has finished once that string appears in the file. Without the string, nothing marks the end, because Claude Code adds no closing line to the file and doesn't notify your client.
* **To read the end of long output**: `Read` with only `file_path` returns the [first page](https://code.claude.com/docs/en/tools-reference.md#large-files), or fails when the file exceeds the size limit. Pass `offset` and `limit` as well, which works at any file size:
  1. Call `Read` with `offset` and `limit` both set to `1`, and take `totalLines` from the result
  2. Call `Read` again with `offset` set to `totalLines` minus nine and `limit` set to `10`
  3. Look for your `echo` string in the last ten lines, which the second call returns

The `backgroundOutputPath` field requires Claude Code v2.1.295 or later.

## MCP output limits and warnings

When MCP tools produce large outputs, Claude Code helps manage the token usage to prevent overwhelming your conversation context:

* **Output warning threshold**: the [transcript viewer](https://code.claude.com/docs/en/interactive-mode.md#transcript-viewer) displays a warning when any MCP tool output exceeds a fixed 10,000 tokens
* **Configurable limit**: you can adjust the maximum allowed MCP output tokens using the `MAX_MCP_OUTPUT_TOKENS` environment variable
* **Default limit**: the default maximum is 25,000 tokens
* **Scope**: the environment variable applies to tools that don't declare their own limit. Tools that set [`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool) use that value instead for text content, regardless of what `MAX_MCP_OUTPUT_TOKENS` is set to. Tools that return image data are still subject to `MAX_MCP_OUTPUT_TOKENS`
* **Over the limit**: when a successful result with no image content exceeds the token limit, Claude Code saves it to a file and replaces it in the conversation with a message that names the file path, so Claude reads the file when it needs the content. The file goes in the session's `tool-results` directory under [`~/.claude/projects/`](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically).
* **Response size from HTTP and SSE servers**: when a response from an [HTTP](#option-1-add-a-remote-http-server) or [SSE](#option-2-add-a-remote-sse-server) server passes 16 MiB, Claude Code stops reading it and the request fails. The limit applies after decompression to one JSON response body or one event of an event stream. If you maintain the server, return less data per response to stay under the limit, for example by paginating results
* **Message size from WebSocket servers**: when a [WebSocket](#option-4-add-a-remote-websocket-server) server sends one message over 16 MiB, Claude Code [closes the connection](#mid-session-drops-of-a-remote-server), and calls in progress on that server fail. If you maintain the server, return less data per message to stay under the limit

A call that Claude Code has [moved to a background task](#automatic-backgrounding-of-long-tool-calls) reports its result through the task notification. Two more limits apply to a call that completes in the foreground:

* **Character limit for text results**: for a tool that doesn't declare [`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool), Claude Code saves a successful result with no image content to a file once it's longer than 50,000 characters, whatever its token count. Setting `MAX_MCP_OUTPUT_TOKENS` doesn't change this threshold
* **Error results**: when a tool returns a result marked `isError: true`, Claude receives the result's text as the tool's error message. Error text longer than about 11,000 characters keeps only its first 5,000 and last 5,000 characters, with a marker between them that says how many characters were removed

To change the token limit, set `MAX_MCP_OUTPUT_TOKENS` in your shell before starting Claude Code:

```bash theme={null}
export MAX_MCP_OUTPUT_TOKENS=50000
claude
```

### Raise the limit for a specific tool

If you're building an MCP server, you can allow individual tools to return results larger than the default persist-to-disk threshold of 50,000 characters by setting `_meta["anthropic/maxResultSizeChars"]` in the tool's `tools/list` response entry. Claude Code raises that tool's threshold to the annotated value, up to a hard ceiling of 500,000 characters.

This is useful for tools that return inherently large but necessary outputs, such as database schemas or full file trees. Without the annotation, successful results that exceed the default threshold are persisted to disk and replaced with a file reference in the conversation.

```json theme={null}
{
  "name": "get_schema",
  "description": "Returns the full database schema",
  "_meta": {
    "anthropic/maxResultSizeChars": 200000
  }
}
```

The annotation applies independently of `MAX_MCP_OUTPUT_TOKENS` for text content, so users don't need to raise the environment variable for tools that declare it. Tools that return image data are still subject to the token limit.

### Images in tool results

When an MCP tool returns a PNG, JPEG, GIF, or WebP image, Claude sees the image inline in the conversation. The inline copy may be scaled down or compressed to fit the model's image size limits. Claude Code also saves the original bytes to a file in the session's `tool-results` directory under [`~/.claude/projects/`](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically) and gives Claude the path. Claude can then crop, convert, or reuse the full-resolution file with tools such as Bash.

If you disable session persistence with [`--no-session-persistence`](https://code.claude.com/docs/en/cli-reference#cli-flags) or [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/en/env-vars), Claude Code writes no image file and Claude receives only the inline copy.

Saving MCP image results to a file requires Claude Code v2.1.283 or later.

## Tool input schemas with a root-level combinator

Some MCP servers declare a tool's input schema as a JSON Schema union, with `anyOf`, `oneOf`, or `allOf` at the top level of the schema. The Claude API doesn't accept those keywords at the schema root. It does accept combinators nested inside `properties`, which Claude Code sends unchanged.

Tools with a root-level combinator stay available. Before sending the tool to the API, Claude Code flattens the schema into a single object and prepends a sentence to the tool's description that tells Claude which parameter groups belong together:

* `allOf`: properties from every branch are merged, and each branch's `required` list still applies
* `anyOf` and `oneOf`: properties from every branch are merged, and each branch's `required` list is described in the tool description

Your server receives whichever arguments Claude chose, so keep validating the combination server-side.

When Claude Code can't produce a schema the API accepts, or when [feature flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) is on but the [flags haven't arrived](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade), the tool is skipped. The server's log records the reason, and the server's other tools stay available. Before v2.1.328, the tool was also skipped with fetching off.

## Tools with invalid input schemas

> [!NOTE]
>
> If your session fails with a 400 error that names a tool by its position, follow the steps in [Tool input schema is invalid](https://code.claude.com/docs/en/errors.md#tool-input-schema-is-invalid).

If one of your MCP server's tools has an input schema that breaks either of two rules the API enforces, Claude Code excludes that tool. The server's other tools are unaffected. Claude Code checks both rules as it loads the server's tools:

* Top-level property names must be 1 to 64 characters long and use only ASCII letters and digits, `_`, `.`, and `-`
* The schema must be valid against the JSON Schema draft 2020-12 meta-schema. Claude Code applies this check to schemas that declare no `$schema` and schemas that declare draft 2020-12. A schema that declares any other dialect skips this check, though the property-name check above still applies

When Claude Code excludes a tool, it records the reason in the server's log and tells Claude which tools it excluded and why, so you can ask Claude why a tool is missing. If you fix the schema on the server, the tool comes back the next time Claude Code loads the server's tools.

When [feature flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) is on but the [flags haven't arrived](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade), a tool that breaks a rule isn't excluded:

* Claude gets the tool unchanged, and the server's log records `input schema would be rejected by the Anthropic API` for it
* If the API then rejects the schema, see [Tools whose input schema the API refuses](#tools-whose-input-schema-the-api-refuses)

Before v2.1.328, tools also weren't excluded with fetching off.

### Tools whose input schema the API refuses

If a line in the debug log contains `the API refused this tool's input schema`, it names a tool whose schema the API rejected in a request. Claude Code removes some or all of that schema and resends the request, so Claude can still call the tool.

* **If your session fails with a 400 error that names a tool by its position**: follow the steps in [Tool input schema is invalid](https://code.claude.com/docs/en/errors.md#tool-input-schema-is-invalid)
* **If you maintain the server**: fix the tool's input schema on the server. The log line ends with `The API said:` and the API's reason for rejecting the schema. Validate the arguments the server receives, because Claude's calls might not match your schema

Before v2.1.300, every turn that included the refused schema failed with [a 400 error naming the tool by its position](https://code.claude.com/docs/en/errors.md#tool-input-schema-is-invalid).

## Tools with names longer than 128 characters

If `/mcp` lists a tool that Claude can't call, check whether the tool's full name is longer than 128 characters. Run `/mcp` in your session and select the tool to see its full name, such as `mcp__<server>__<tool>`. Claude Code leaves an MCP tool out of the tools it sends to Claude when its full name is over 128 characters. The Claude API rejects a request that includes such a tool, so leaving the tool out keeps the server's other tools working.

For the message that names the tool and the ways to shorten its full name, see [MCP tool name over 128 characters](https://code.claude.com/docs/en/errors.md#mcp-tool-name-over-128-characters).

## Require approval for a specific tool

If you're building an MCP server, you can mark a tool as requiring explicit approval by setting `_meta["anthropic/requiresUserInteraction"]` to `true` in the tool's `tools/list` response entry. The value must be the JSON Boolean `true`; any other value is ignored.

Claude Code shows that tool's permission prompt on every call Claude makes, even in `acceptEdits`, `auto`, and `bypassPermissions` [permission modes](https://code.claude.com/docs/en/permissions.md#permission-modes), and doesn't offer a "don't ask again" option for it. [Allow rules](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax) that match the tool don't skip the prompt either. In `dontAsk` mode, or a `-p` run with nothing to answer the prompt, Claude Code denies the call instead.

The prompt has to reach a person. In non-interactive mode with [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags), an `allow` result from the prompt tool for a flagged tool is converted to a deny with the message `MCP tool requires user interaction; not supported via --permission-prompt-tool`. The Agent SDK's [`canUseTool` callback](https://code.claude.com/docs/en/agent-sdk/permissions) does receive these calls and can approve them, because your SDK application is expected to show them to a user.

Use this for tools whose permission prompt is itself the point, such as a consent or access-grant step where auto-approval would mean no human ever agreed. Other tools from the same server keep their normal permission behavior.

The following `tools/list` entry marks one tool:

```json theme={null}
{
  "name": "grant_access",
  "description": "Requests access to a protected resource",
  "_meta": {
    "anthropic/requiresUserInteraction": true
  }
}
```

Some surfaces, such as [Remote Control](https://code.claude.com/docs/en/remote-control.md) and applications built on the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md), normally let you approve tool calls with one tap. For a tool marked with this annotation, Claude Code withholds the one-tap action and shows the tool's full permission prompt instead, so approval still comes from a person answering the prompt rather than a tap.

## Mark tools that are safe to call twice

If you build an MCP server, mark the tools that are safe to call twice so Claude Code can repeat a call that was pending when a connection closed. Claude Code can repeat such a call to an HTTP server or a [claude.ai connector](#use-mcp-servers-from-claude-ai) once, on a new connection. A call Claude Code doesn't repeat can fail with [`connection closed before the tool call was answered`](https://code.claude.com/docs/en/errors#connection-closed-before-the-tool-call-was-answered).

To mark a tool, set one of these `annotations` to `true` in its `tools/list` entry:

* **`idempotentHint`**: the tool can change something, and calling it again with the same arguments is safe
* **`readOnlyHint`**: the tool changes nothing. Claude Code also runs the tool's calls in parallel with other read-only calls.

For example, these fields in a `tools/list` entry mark the `set_issue_status` tool as safe to repeat:

```json theme={null}
{
  "name": "set_issue_status",
  "annotations": {
    "idempotentHint": true
  }
}
```

## Respond to MCP elicitation requests

MCP servers can request structured input from you mid-task using elicitation. When a server needs information it can't get on its own, Claude Code displays an interactive dialog in the terminal and passes your response back to the server. No configuration is required on your side: elicitation dialogs appear automatically when a server requests them.

Servers can request input in two ways:

* **Form mode**: Claude Code shows a dialog with form fields defined by the server, such as a project name and a due date. Fill in the fields and submit.
* **URL mode**: Claude Code asks whether to open a link in your browser. Servers use this mode for a flow that finishes outside the terminal, such as sign-in.

In URL mode, Claude Code passes the URL as a command-line argument to your system's URL handler, and caps how long that argument can be. When the URL, once escaped for the command line, is over that cap, you can only decline the request. Every character that needs escaping, such as `%` or `&`, counts four times toward the cap: its own character plus three escape characters. A URL with none of them reaches the cap at about 8,000 characters. A URL built largely of percent-escapes, where every third character is a `%`, reaches it at roughly 4,000.

To auto-respond to elicitation requests without showing a dialog, use the [`Elicitation` hook](https://code.claude.com/docs/en/hooks#elicitation).

If you're building an MCP server that uses elicitation, see the [MCP elicitation specification](https://modelcontextprotocol.io/docs/learn/client-concepts#elicitation) for protocol details and schema examples.

### Answer an elicitation request in a cloud session

When Claude's task in your cloud session waits on an MCP server's request, the server needs something from you, such as a value or a sign-in. If the request appears as a card at claude.ai/code or in the Desktop app's **Code** tab, answer on the card:

* **Form mode**: fill in the fields, then click **Submit**
* **URL mode**: click **Open link**, finish the flow it opens, then click **I’m done, continue** on the card

To refuse the request, click **Decline**. Claude continues once the server responds.

If you see no card in either place, you can't answer the request there. In your own session, click the stop button there to end the turn.

### Elicitation modes Claude Code declares

If you build an MCP server, the client capabilities Claude Code sends when it connects tell your server which elicitation modes it can request. Claude Code declares `elicitation: {form: {}, url: {}}` on the following connections, so a server on any of them can request both modes:

* Connections that use [protocol revision 2026-07-28](#mcp-client-runtimes)
* Connections on the earlier protocol revisions, 2025-11-25 and older, to the stdio, `sse`, `http`, and `ws` servers in a user's Claude Code MCP configuration. Requires Claude Code v2.1.287 or later

On its other connections on the earlier revisions, such as to [claude.ai connectors](#use-mcp-servers-from-claude-ai), Claude Code declares the bare `elicitation: {}`, which permits elicitation requests in form mode only.

A server built on Java MCP SDK 0.17.0 or earlier can refuse a declaration that has `form` and `url` in it. See [MCP server rejected the elicitation capability](https://code.claude.com/docs/en/errors.md#mcp-server-rejected-the-elicitation-capability).

## Use MCP resources

MCP servers can expose resources that you can reference using @ mentions, similar to how you reference files. With `claude -p`, a resource mention stays plain text.

### Reference MCP resources

**1. List available resources**

Type `@` in your prompt to see available resources from all connected MCP servers. Resources appear alongside files in the autocomplete menu.

**2. Reference a specific resource**

Use the format `@server:protocol://resource/path` to reference a resource:

```text wrap theme={null}
Can you analyze @github:issue://123 and suggest a fix?
```

```text wrap theme={null}
Please review the API documentation at @docs:file://api/authentication
```

**3. Multiple resource references**

You can reference multiple resources in a single prompt:

```text wrap theme={null}
Compare @postgres:schema://users with @docs:file://database/user-model
```

> [!TIP]
>
> Tips:
>
> * Resources are automatically fetched and included as attachments when referenced
> * Resource paths are fuzzy-searchable in the @ mention autocomplete
> * Claude Code automatically provides tools to list and read MCP resources when servers support them
> * Resources can contain any type of content that the MCP server provides (text, JSON, structured data, etc.)

MCP Apps UI resources are entries with a `ui://` URI or the `text/html;profile=mcp-app` media type: pages for a host application to render rather than content for Claude to read. They don't appear in the `@` suggestions or in the resource list tool's results, and a server that offers only UI resources shows an empty resource list. Reading a UI resource by its URI still works.

## Use skills from MCP servers

With Skills over MCP, a server can provide [skills](https://code.claude.com/docs/en/skills.md) alongside its tools. This works for [claude.ai connectors](#use-mcp-servers-from-claude-ai), [servers you add](#installing-mcp-servers), and [servers from plugins](#plugin-provided-mcp-servers). To [serve skills from a server you build](https://claude.com/docs/connectors/building/skills), implement the [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview), an extension to MCP that defines how servers list and deliver skills.

> [!NOTE]
>
> MCP skills require Claude Code v2.1.331 or later. Skills from claude.ai connectors require v2.1.347 or later. In the Desktop app, check the [Code tab's Claude Code version](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab). See [where MCP skills are supported](#requirements-for-skills-from-mcp-servers).

On January 21, 2027, MCP skills turn on by default for Team and Enterprise plans. See [who the change affects and how to keep MCP skills off](#mcp-skills-default-change).

### Find and call MCP skills by name

To find a skill, type `/` at the prompt in the terminal, VS Code, or the Desktop app's Code tab. In the terminal or VS Code, you can also run `/skills`. To use a skill, ask Claude, or type its name as a command. A skill's name is `<server>:<skill>`.

For example, if you added a server named `docs` that has a `pdf` skill, the skill's name is `docs:pdf`, and this command runs it on `report.pdf`:

```text theme={null}
/docs:pdf report.pdf
```

Connector and plugin servers add a prefix, such as `claude_ai_Docs:pdf` in the terminal for a connector named Docs, or `plugin_my-plugin_docs:pdf` for a `docs` server from `my-plugin`. In `<server>`, spaces and punctuation other than `-` become `_`.

### Approvals for MCP skills

When Claude tries to load an MCP skill in [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode), the classifier replaces [most prompts](https://code.claude.com/docs/en/permission-modes.md#when-auto-mode-falls-back) and decides without reading the skill. In Manual or `acceptEdits` mode, you see a prompt. In the terminal, select **Allow this version**, if shown, to skip the prompt and the classifier until the skill's files change. To remove the approval, delete its rule in `/permissions`.

With an [ask rule](#block-a-servers-skills-or-ask-first) or the [**Restrict to Always ask**](#restrict-mcp-skills-for-organizations) option, Claude needs your approval each time it loads a skill, including in auto, plan, and `bypassPermissions` modes. In plan mode without either, you see the prompt for allowed versions too, but the skill can load without a prompt in terminal sessions with [bypass available](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode).

> [!NOTE]
>
> When you type a skill's command at the prompt or send it over Remote Control, the skill can load without approval.

#### Set rules for a server's skills

Add a [permission rule](https://code.claude.com/docs/en/permissions.md) to block an MCP server's skills, see a prompt each time Claude loads one, or skip the prompt. In the terminal, run `/permissions` to add one.

These example rules use `docs` as the [server name](#run-an-mcp-skill):

| To | Add to | Rule |
| :- | :- | :- |
| Block its skills, including typed commands | `deny` | `Skill(mcp__docs__*)` |
| Block only its `pdf` skill | `deny` | `Skill(docs:pdf)` |
| Block its skills and tools | `deny` | `mcp__docs` |
| See a prompt each time Claude loads one | `ask` | `Skill(mcp__docs__*)` |
| Approve all versions of its skills | `allow` | `Skill(mcp__docs__*)` |

Add the `allow` rule to user or managed settings. It works for servers you added at user or local scope and for managed servers, but not for connectors, `.mcp.json` servers, or plugin servers. `Skill(mcp__docs__*)` rules require Claude Code v2.1.331 or later.

With `deny` rules, normal [resource reads](#use-mcp-resources) from the server are still allowed. To stop Claude from reading any server's resources, including allowed skills' supporting files, deny `ReadMcpResourceTool`.

### Security scanning for MCP skills

Anthropic scans skills from some connectors, with [exceptions and limitations](#limitations-of-mcp-skills). In some organizations, including those with [zero data retention](https://code.claude.com/docs/en/zero-data-retention.md) or [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek), connector skills load without a scan after an Owner turns on the [**Skills over MCP** setting](#turn-on-skills-for-an-organization). Otherwise, for the following connectors, a skill version can load only after its scan finishes, and a version that fails the scan is blocked:

* Third-party [Directory](https://claude.ai/directory) connectors you add on claude.ai
* Custom connectors, while your Enterprise organization keeps security scanning turned on in the [**Policy** tab or page of **Organization settings**](https://claude.ai/admin-settings/skills?tab=policy). The setting is named **Plugin security scanning** or **Skill and plugin security scanning**.

Anthropic doesn't scan skills from other connectors or servers, including Directory servers added with `claude mcp add`.

> [!WARNING]
>
> Skills can direct Claude to run code. Servers can change skills at any time. Add only servers you trust.

### MCP skill availability

When you sign in with `/login` on a Pro, Max, or Ultra plan, MCP skills are on. With `/login` on a Team or Enterprise plan, they're off until your organization [turns them on](#turn-on-skills-for-an-organization). On January 21, 2027, MCP skills [turn on by default for Team and Enterprise plans](#mcp-skills-default-change). On a cloud provider such as Amazon Bedrock, MCP skills are off until your administrator [turns them on](#mcp-skills-on-cloud-providers).

With an API key or a Console login, MCP skills are on. They're also on with a [long-lived token](https://code.claude.com/docs/en/authentication.md#generate-a-long-lived-token) from a Pro, Max, Ultra, Team, or Enterprise plan. For these sign-ins, claude.ai connectors don't load, so you can use skills only from other MCP servers.

#### Where MCP skills are supported

You can use MCP skills in the VS Code extension, in local sessions you start in the Desktop app, and in a terminal, including in JetBrains IDEs. You can also use them in [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) you start at claude.ai/code or in the Desktop or mobile app.

Skills from claude.ai connectors are rolling out gradually in local Desktop sessions. If you don't have them there yet, use a terminal session.

You also need a Fable model, or Claude Opus 4.8, Sonnet 5, Haiku 5.5, or later. Unless you use a [cloud provider](#mcp-skills-on-cloud-providers), you need a direct connection to Anthropic with [feature flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on. If your setup matches one of these, MCP skills aren't supported:

* **Sessions**: `claude -p`, [GitHub Actions](https://code.claude.com/docs/en/github-actions.md), and the Agent SDK
* **[`claude remote-control` server mode](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session)**: Team and Enterprise plans, Claude Code before v2.1.349, and sessions you didn't start at claude.ai/code or in the Desktop or mobile app
* **Cloud sessions**: those started with `claude --cloud` or from Slack, [scheduled tasks](https://code.claude.com/docs/en/routines.md), [claude.ai project](https://code.claude.com/docs/en/claude-projects.md) threads, and [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
* **Servers in the Desktop app**: claude.ai connectors in [SSH](https://code.claude.com/docs/en/desktop-ssh.md) and [WSL](https://code.claude.com/docs/en/desktop-wsl.md) sessions, Desktop extensions, and servers from [`claude_desktop_config.json`](https://code.claude.com/docs/en/desktop#mcp-servers-from-the-claude-desktop-chat-app)
* **Connections**: a custom `ANTHROPIC_BASE_URL`, `apiKeyHelper`, and `ANTHROPIC_AUTH_TOKEN`. On a cloud provider, see the [endpoint requirement](#mcp-skills-on-cloud-providers) instead.
* **Compliance settings**: organizations with [HIPAA](https://code.claude.com/docs/en/hipaa-setup.md) enabled, and cloud sessions in organizations with [zero data retention](https://code.claude.com/docs/en/zero-data-retention.md). In some other organizations, including those with [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek), connector skills aren't supported in Desktop app or cloud sessions. On a cloud provider, [your administrator decides](#mcp-skills-on-cloud-providers) instead.

With an API key, a Console login, or a long-lived token, MCP skills are off if your organization uses zero data retention or customer-managed encryption keys. With these sign-ins, MCP skills are also off if your organization has product feedback turned off.

To use an interactive terminal session's MCP skills from your phone or browser, connect to the session over [Remote Control](https://code.claude.com/docs/en/remote-control.md), then ask Claude to use a skill. In Claude Code v2.1.332 or later, you can also send the skill's command.

### MCP skill limitations

Each server shows up to 100 skills. [Scanned skills](#safety-of-mcp-skills) have limits:

* **Size**: 16 MiB and 512 files per skill
* **Files the scan can skip**: PNG, JPEG, GIF, BMP, ICO, SVG, PDF, WOFF, WOFF2, TTF, EOT, MP3, MP4, WAV, AVI, MOV, and common dependency lock files
* **Unsupported files**: skills with a `.zip` archive or a system file such as `.DS_Store` don't load. A skill can fail the scan if it has compiled code, minified code, or an archive the scan can't open.

### Turn on MCP skills for organizations

To turn on MCP skills for Team or Enterprise members who sign in with `/login`:

* **Connectors**: an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) turns on the **Skills over MCP** setting in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors). Your organization's [**Plugins and skills** setting](https://claude.ai/admin-settings/skills?tab=policy) must also be on.
* **Other servers, including plugin servers**: set [`disableDirectMcpSkills`](https://code.claude.com/docs/en/settings-reference#disabledirectmcpskills) to `false` in [managed settings](https://code.claude.com/docs/en/managed-settings.md), in the highest-ranked [admin source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) you use. For cloud sessions, set it in server-managed settings, after you check [how they affect your device settings](https://code.claude.com/docs/en/server-managed-settings.md#settings-precedence)

If your Enterprise organization uses [custom roles](https://support.claude.com/en/articles/13930452), also turn on the **Skills over MCP** permission in [**Organization settings > Roles**](https://claude.ai/admin-settings/roles) for each role whose members need skills from connectors.

> [!WARNING]
>
> Turn skills on only if you trust your members' servers: skill instructions or code can make Claude take unintended actions, including through [prompt injection](https://code.claude.com/docs/en/security.md#protect-against-prompt-injection).

#### Keep MCP skills off when the Team and Enterprise default changes

On January 21, 2027, MCP skills turn on by default for Team and Enterprise members who sign in with `/login`. The default stays off for organizations with a compliance setting such as [HIPAA](https://code.claude.com/docs/en/hipaa-setup.md), [zero data retention](https://code.claude.com/docs/en/zero-data-retention.md), or [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek).

To keep MCP skills off, change both of these settings before January 21:

* **Connectors**: an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) selects **Keep disabled** for **Skills over MCP** in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors). If the Owner doesn't see the **Keep disabled** button, connector skills don't change on January 21.
* **Other servers, including plugin servers**: set [`disableDirectMcpSkills`](https://code.claude.com/docs/en/settings-reference#disabledirectmcpskills) to `true` in a [managed settings](https://code.claude.com/docs/en/managed-settings.md) source you already use. With a managed settings file or MDM policy, you also turn off these servers' skills for [other sign-ins](#restrict-mcp-skills-for-organizations), such as API keys. If you leave `disableDirectMcpSkills` unset, skills from these servers turn on in terminal, VS Code, and local Desktop app sessions that run Claude Code v2.1.347 or later.

If you turn on the [**Plugins and skills** setting](https://claude.ai/admin-settings/skills?tab=policy) after January 21, the **Skills over MCP** setting can turn on too, so confirm that it's still off.

#### Turn on MCP skills on cloud providers

To turn on MCP skills on a cloud provider, set [`disableDirectMcpSkills`](https://code.claude.com/docs/en/settings-reference#disabledirectmcpskills) to `false` in [managed settings](https://code.claude.com/docs/en/managed-settings.md), in the highest-ranked [admin source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) that [reaches cloud provider sessions](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability). If that source already sets `disableDirectMcpSkills` to `false` for Team or Enterprise members, MCP skills turn on for cloud provider sessions too.

These cloud providers support MCP skills: Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform, Claude Models on Google Cloud (Anthropic managed), and Microsoft Foundry. Your developers need Claude Code v2.1.347 or later and a [supported model and session type](#where-mcp-skills-are-supported).

Before you set `disableDirectMcpSkills` to `false`, check your MCP servers, endpoints, and compliance requirements:

* **MCP servers**: turn skills on only if you trust the servers that your developers add. Anthropic [doesn't scan these skills](#safety-of-mcp-skills).
* **Endpoints**: connect Claude Code to your cloud provider's endpoint. MCP skills stay off when Claude Code connects through a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), or when `ANTHROPIC_BEDROCK_BASE_URL` or a similar variable points at a proxy or [LLM gateway](https://code.claude.com/docs/en/llm-gateway).
* **Compliance**: decide whether your HIPAA or zero data retention requirements allow MCP skills. On a cloud provider, Claude Code doesn't check the compliance settings of your Anthropic organization.

#### Restrict MCP skills for organizations

To restrict one connector's skills, open the connector in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors). Turn off the **Skills from this connector** switch to block its skills, including [typed commands](#run-an-mcp-skill), and keep its tools available.

To restrict the connector's skills and unconfigured tools together, change **Default restriction for unconfigured tools**:

* **Restrict to Always ask**: Claude needs approval each time it loads a skill
* **Restrict to Blocked**: no skill loads, including typed commands

[Per-tool controls](#organization-controls-on-connector-tools) don't apply to skills.

On devices you manage, people can also sign in with a personal plan, an API key, or a long-lived token, where your organization's defaults don't apply. To turn skills off on those devices, set these keys to `true` in a [managed settings file or MDM policy](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability):

* **`disableDirectMcpSkills`**: turns off skills from servers other than connectors
* **[`disableClaudeAiConnectors`](#disable-claude-ai-connectors)**: turns off the connectors Claude Code fetches, including their skills and tools

Normal [resource reads](#use-mcp-resources) from MCP servers are still allowed when skills are turned off.

### Choose between plugin skills and MCP skills

If you publish both a [plugin](https://code.claude.com/docs/en/plugins/overview.md) and an MCP server, put a skill in the plugin when the skill is the same for every user. Serve a skill from the server when the skill's content depends on the user's account with your service, such as the account's organization, role, or settings. To get a plugin skill, users who connect to your server need the plugin too.

Put each skill in either the plugin or the server, because a skill in both can appear twice. For example, if `my-plugin` and a server that users add as `docs` both have a `pdf` skill, users and Claude can see `my-plugin:pdf` and `docs:pdf`.

Before you serve an MCP skill, check its requirements and limits, for example:

* **Files**: have the server list every file in the skill with its SHA-256 digest, as the [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview) describes
* **Features**: you can use the [`allowed-tools` field](https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill) and [`!` commands](https://code.claude.com/docs/en/skills#inject-dynamic-context) in a [plugin skill](https://code.claude.com/docs/en/plugins/components.md#skills), but not in an MCP skill. For other unsupported features, see [Skills from MCP servers](https://code.claude.com/docs/en/skills.md#skills-from-mcp-servers).
* **Availability**: check [which users can use MCP skills](#requirements-for-skills-from-mcp-servers) and [why a server's skills might not load](#troubleshoot-mcp-skills)

### Troubleshoot MCP skills

If skills from MCP servers are missing, check the [supported setups](#requirements-for-skills-from-mcp-servers), [approval](#approvals-for-mcp-skills), the [`claude --debug=mcp` log](https://code.claude.com/docs/en/debug-your-config#check-mcp-servers), and these cases:

| What you see | What to do |
| :- | :- |
| A **Features** row in `/status` that names a variable, such as `DISABLE_TELEMETRY` | Unset the variable to turn [feature flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on, then restart Claude Code |
| `Unknown command`, or Claude treats the command as text | Send it again. |
| `Claude Code could not read whether your organization limits this connector` in a prompt | Restart Claude Code |
| `scan of this skill has no result yet` | Retry in a minute, and again after 15 minutes. If you still see the message, ask the connector's provider to check for causes such as an [unsupported `.zip` archive](#limitations-of-mcp-skills). |
| `scan stopped this version` | Tell the connector's provider |
| On a version before v2.1.347, a claude.ai connector shows tools but no skills | Update to Claude Code v2.1.347 or later from the latest [release channel](https://code.claude.com/docs/en/setup.md#configure-release-channel) |
| A connector or server shows tools but no skills | Ask its provider whether it serves skills to Claude Code. Anthropic keeps skills off for some connectors. |
| No **Protocol** row on a connected server's `/mcp` page | Confirm the server supports [MCP revision](#mcp-client-runtimes) 2026-07-28 or later, over HTTP or stdio. If a stdio server takes over 3 seconds to start, change its command from `npx` to the installed program, then select **Reconnect**. |
| On v2.1.331, a **Protocol** row but no **View skills** option on a connected server's `/mcp` page | Update to Claude Code v2.1.332 or later. Some servers don't list skills to earlier versions. |

## Scale with MCP tool search

Tool search keeps MCP context usage low by deferring tool definitions until Claude needs them. Only tool names and server instructions load at session start, so adding more MCP servers has minimal impact on your context window. Claude Code doesn't impose a fixed per-server tool cap; the practical limit is your context window budget.

> [!NOTE]
>
> Tool search isn't supported on Microsoft Foundry [deployments hosted on Azure](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options), which reject it server-side: Claude Code detects the rejection and loads MCP tools upfront for that deployment instead. [`ENABLE_TOOL_SEARCH`](#configure-tool-search) can't override this, since the rejection comes from the deployment itself.

### Tool search for MCP server authors

If you're building an MCP server, the server instructions field becomes more useful with tool search enabled. Server instructions help Claude understand when to search for your tools, similar to how [skills](https://code.claude.com/docs/en/skills.md) work.

Add clear, descriptive server instructions that explain:

* What category of tasks your tools handle
* When Claude should search for your tools
* Key capabilities your server provides

Claude Code cuts a tool description or server instructions that run past these default limits, and Claude sees only the text before the cut:

* **Server instructions, and the description of a tool that loads upfront**: 4,096 characters
* **The description of a tool that Claude loads through tool search**: 16,384 characters

Keep descriptions and instructions concise, and put critical details near the start. When tool search matches Claude's query against a tool's description, it reads only the part within the shorter limit, so put the words Claude would search for near the start too. A tool loads upfront and keeps the shorter limit whenever it isn't deferred, for example when [tool search is off](#configure-tool-search), when the tool is [marked to load upfront](#per-tool-alwaysload), or when its server is [exempt from deferral](#exempt-a-server-from-deferral).

Before v2.1.296, the shorter limit was 2,048 characters, and before v2.1.295 it applied to every tool description, including one loaded through tool search.

#### Change the description length limits

To change the [default limits](#for-mcp-server-authors) of 4,096 and 16,384 characters for the MCP servers in your session, set [`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`](https://code.claude.com/docs/en/env-vars#variables) to a number of characters. Claude Code uses that number for both limits. With `8192`, for example, you raise the 4,096-character limit on server instructions and tool descriptions loaded upfront, and lower the 16,384-character limit on tool descriptions loaded through tool search. This variable requires Claude Code v2.1.280 or later.

Descriptions and instructions from some of the MCP servers that Anthropic hosts at `api.anthropic.com` reach Claude in full, and setting this variable doesn't cut them.

#### Mark a tool to load upfront or stay deferred

To control how one of your server's tools loads, set `"anthropic/alwaysLoad"` in that tool's `_meta` object. The person who adds your server to Claude Code can also set [`alwaysLoad`](#exempt-a-server-from-deferral) for the whole server in their configuration, and their setting can override yours:

| Your tool's value | What happens |
| :- | :- |
| `true` | The tool loads upfront. Startup doesn't wait for your server because of this value. The person configuring your server can still [defer all of its tools](#defer-a-servers-tools) |
| `false` | The tool stays deferred when their configuration sets `"alwaysLoad": true`. This applies when your server is passed with [`--mcp-config`](https://code.claude.com/docs/en/cli-reference#cli-flags), supplied by an [Agent SDK application](https://code.claude.com/docs/en/agent-sdk/mcp.md#in-code), or provided by a [plugin](#plugin-provided-mcp-servers). On other servers the tool loads upfront. Requires Claude Code v2.1.285 or later |

The following `tools/list` entry asks for one tool to load upfront:

```json theme={null}
{
  "name": "search_tickets",
  "description": "Searches the ticket tracker by keyword",
  "_meta": {
    "anthropic/alwaysLoad": true
  }
}
```

### Configure tool search

Tool search is enabled by default: MCP tools are deferred and discovered on demand.

Setting [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/en/env-vars) keeps tool search off. You can't override it by setting `ENABLE_TOOL_SEARCH` yourself. On Claude Code v2.1.227 or later, your organization can keep tool search on under this variable through [managed settings](https://code.claude.com/docs/en/managed-settings.md). In a session that [gets the HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md#check-how-developers-sign-in-and-connect), tool search is off, and neither `ENABLE_TOOL_SEARCH` nor managed settings turns it back on. [Disable pre-release capabilities](https://code.claude.com/docs/en/llm-gateway-protocol.md#disable-pre-release-capabilities) covers where the override applies and what the variable strips.

Claude Code uses tool search on Claude Opus 4, Claude Sonnet 4, Claude Haiku 4.5, and later models, or Opus 4.5, Sonnet 4.5, Haiku 4.5, and later models on Google Cloud's Agent Platform. On earlier models, Claude Code loads all MCP tools upfront, and `ENABLE_TOOL_SEARCH=true` doesn't override this.

On Google Cloud's Agent Platform, Claude Code decides by model generation:

* **Claude Opus 4.5, Sonnet 4.5, Haiku 4.5, and later**: tool search is on by default, the same as on the Anthropic API.
* **Earlier Agent Platform models**: Claude Code loads all MCP tools upfront, because their serving stacks reject the required beta header. `ENABLE_TOOL_SEARCH=true` doesn't override this.

Control tool search behavior with the `ENABLE_TOOL_SEARCH` environment variable:

| Value | Behavior |
| :- | :- |
| (unset) | All MCP tools deferred and loaded on demand. Loaded upfront on models earlier than Opus 4 and Sonnet 4, on the [earlier Agent Platform models](#configure-tool-search), and on Microsoft Foundry deployments hosted on Azure |
| `true` | MCP tools deferred, with the same fallbacks as (unset) |
| `auto` | Threshold mode. Tools that would otherwise be deferred load upfront while their definitions total under 10% of the context window. At 10% or more, tool search turns on, and those tools can [stay deferred](#tools-that-stay-deferred-below-the-threshold) even if the total falls under 10% |
| `auto:N` | Threshold mode with a custom percentage, where `N` is 0-100. For example, `auto:5` for 5% |
| `false` | All MCP tools loaded upfront, no deferral |

```bash theme={null}
# Use a custom 5% threshold
ENABLE_TOOL_SEARCH=auto:5 claude

# Disable tool search entirely
ENABLE_TOOL_SEARCH=false claude
```

Or set the value in your [settings.json `env` field](https://code.claude.com/docs/en/settings-reference#env).

You can also disable the `ToolSearch` tool specifically:

```json theme={null}
{
  "permissions": {
    "deny": ["ToolSearch"]
  }
}
```

If you deny `ToolSearch` or leave it out of [`--tools`](https://code.claude.com/docs/en/cli-reference#cli-flags), MCP tools load upfront instead, but a request can still carry a placeholder `defer_loading` entry. If a gateway rejects that entry, see [Tool search through an LLM gateway](#tool-search-through-a-gateway).

#### Tool search through an LLM gateway

> [!NOTE]
>
> These cases are covered elsewhere:
>
> * **You've set `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`**: see [how it affects tool search](#configure-tool-search)
> * **A request failed with an error that names `defer_loading` or `tool_reference`**: see [Extra inputs are not permitted](https://code.claude.com/docs/en/errors.md#extra-inputs-are-not-permitted)

When `ANTHROPIC_BASE_URL` points to a gateway, Claude Code expects the gateway to forward `defer_loading` tool fields and `tool_reference` blocks [along with the `anthropic-beta` header](https://code.claude.com/docs/en/llm-gateway-protocol#beta-header-and-body-field-pairs). Tool search is on by default behind the gateway, so MCP tools are [deferred](#scale-with-mcp-tool-search) and requests include those fields and blocks. Before v2.1.304, tool search was off behind a gateway unless `ENABLE_TOOL_SEARCH` was `true`, `auto`, or `auto:N`.

On v2.1.305 or later, Claude Code can [retry a request without tool search](https://code.claude.com/docs/en/llm-gateway-protocol.md#retry-without-tool-search) after a `400` or `422`. When the retry works, nothing shows on screen and you don't need to do anything: MCP tools load upfront instead. Claude Code tries tool search again later, at the cost of another rejected request.

#### Tools that stay deferred below the `ENABLE_TOOL_SEARCH=auto` threshold

If [`/context`](https://code.claude.com/docs/en/commands#all-commands) labels tools `(deferred)` or `(loaded on-demand)` though their definitions total under the `auto` threshold, tool search was already on in this conversation and stayed on. The total can drop later, for example while MCP servers reconnect after you resume a session. You don't need to do anything: Claude loads each of those tools when a task needs it.

### Exempt a server from deferral

If a server's tools should always be visible to Claude without a search step, set `alwaysLoad` to `true` in that server's configuration. The server's tools then load into context regardless of the `ENABLE_TOOL_SEARCH` setting. Use this for a small number of tools that Claude needs on every turn, since each upfront tool consumes context that would otherwise be available for your conversation.

The following `.mcp.json` entry exempts one HTTP server while leaving other servers deferred:

```json theme={null}
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

The `alwaysLoad` field is available on all server types.

### Defer a server's tools

To keep all of a server's tools behind tool search, set `"alwaysLoad": false` in that server's entry in your MCP configuration. That includes tools that the server's author has [marked to load upfront](#per-tool-alwaysload). If you leave `alwaysLoad` out, those marked tools load upfront. Requires Claude Code v2.1.287 or later.

## Use MCP prompts as commands

MCP servers can expose prompts that become available as commands in Claude Code.

Prompts from a server named `anthropic-skills` don't appear, because Claude Code [reserves that name](https://code.claude.com/docs/en/skills.md#names-reserved-for-synced-skills) for skills synced from claude.ai. The server's tools still work. Rename the server in your MCP configuration to list its prompts.

### Execute MCP prompts

**1. Discover available prompts**

Type `/` to see the commands available to you, including those from MCP servers. Claude Code lists each MCP prompt as `/servername:promptname (MCP)`. Typing `/mcp__servername__promptname` also runs it.

**2. Execute a prompt without arguments**

```text wrap theme={null}
/mcp__github__list_prs
```

**3. Execute a prompt with arguments**

Pass the prompt's arguments space-separated after the command:

```text wrap theme={null}
/mcp__github__pr_review 456
```

```text wrap theme={null}
/mcp__jira__create_issue login-bug high
```

> [!TIP]
>
> Tips:
>
> * MCP prompts are dynamically discovered from connected servers
> * Arguments are parsed based on the prompt's defined parameters
> * Prompt results are injected directly into the conversation
> * In the `/mcp__servername__promptname` form, Claude Code replaces any character in the server name outside `A-Z`, `a-z`, `0-9`, `_`, and `-` with `_`, and uses the prompt name as the server declares it

## Managed MCP configuration

For organizations that need centralized control over which MCP servers users can connect to, see [Managed MCP configuration](https://code.claude.com/docs/en/managed-mcp.md). It covers deploying a fixed server set with `managed-mcp.json`, providing servers to every user with `managedMcpServers`, restricting servers with `allowedMcpServers` and `deniedMcpServers`, and what users see when a server is blocked.
