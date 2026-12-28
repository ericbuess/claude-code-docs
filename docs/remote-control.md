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

# Continue local sessions from any device with Remote Control

> Continue a local Claude Code session from your phone, tablet, or any browser using Remote Control. Works with claude.ai/code and the Claude mobile app.

Remote Control connects [claude.ai/code](https://claude.ai/code) or the Claude app for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) and [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) to a Claude Code session running on your machine. Start a task at your desk, then pick it up from your phone on the couch or a browser on another computer.

When you start a Remote Control session on your machine, Claude keeps running locally the entire time, so your code execution and filesystem access stay on your machine. With Remote Control you can:

* **Use your full local environment remotely**: your filesystem, [MCP servers](https://code.claude.com/docs/en/mcp.md), tools, and project configuration all stay available. At claude.ai/code, typing `@` autocompletes file paths from your local project.
* **Work from both surfaces at once**: the conversation and the progress of [subagents](https://code.claude.com/docs/en/sub-agents.md) and [dynamic workflows](https://code.claude.com/docs/en/workflows.md) stay in sync across all connected devices, so you can send messages from your terminal, browser, and phone interchangeably.
* **Send images and files from your phone or browser**: attach a photo or file in the Claude app or at claude.ai/code, with or without a caption. Claude sees attached photos directly as part of your message. Claude Code downloads other files to your machine and passes them to Claude as `@` file references.
* **Survive interruptions**: if your laptop sleeps or your network drops, Claude Code reconnects automatically when your machine comes back online, except in the cases under [Limitations](#limitations).

Unlike [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), which run on cloud infrastructure, Remote Control sessions run directly on your machine and interact with your local filesystem. The web and mobile interfaces are a window into that local session, so your computer has to stay on and the `claude` process has to keep running.

> [!NOTE]
>
> Remote Control is a Claude Code feature. For conversations in other Claude products, see the [Claude Help Center](https://support.claude.com).

## Requirements

Before using Remote Control, confirm that your environment meets these conditions:

* **Subscription**: available on Pro, Max, Ultra, Team, and Enterprise plans. API keys are not supported. On Team and Enterprise, an Owner must first enable the Remote Control toggle in [Claude Code admin settings](https://claude.ai/admin-settings/claude-code).
* **Custom roles**: if your Enterprise organization manages your access with [custom roles](https://support.claude.com/en/articles/13930452), your roles must give you both the cloud sessions permission and the **Claude Code remote control** permission. If either is missing, `/remote-control` shows [`Remote Control is disabled by your organization's policy`](#remote-control-is-disabled-by-your-organizations-policy). Ask an Owner to check your roles and add what's missing at [**Organization settings > Roles**](https://claude.ai/admin-settings/roles).
* **Authentication**: run `claude` and use `/login` to sign in through claude.ai if you haven't already. Without an eligible login, `claude remote-control` exits with an error, while `claude --remote-control` starts an interactive session with Remote Control off.
* **API endpoint**: not available in any of these configurations:
  * You use Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry.
  * You point [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/env-vars) at a host other than `api.anthropic.com`, such as an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) or proxy. Unset the variable to use Remote Control.
  * You sign in through an enterprise [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway).
* **Feature-flag evaluation**: if you set an [environment variable that turns off feature-flag evaluation](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), whether Remote Control is available depends on which one:
  * If you set `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or [`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`](https://code.claude.com/docs/en/env-vars#variables), Remote Control is unavailable. Unset the variable wherever it's set, in your shell environment or in the `env` block of a [`settings.json` file](https://code.claude.com/docs/en/settings-reference#all-settings), to use Remote Control.
  * If you set only `DISABLE_TELEMETRY` or `DO_NOT_TRACK`, Remote Control stays available unless your organization requires [Trusted Devices](#trusted-devices). If it does, unset the variable to use Remote Control. Using Remote Control with either variable set requires Claude Code v2.1.283 or later, or v2.1.304 or later in the Claude Desktop app.
* **Workspace trust**: in a directory you haven't trusted yet, `claude remote-control` prints what trusting it turns on and asks `Trust <directory>? [y/N]` before it starts. Answering `y` saves the choice, except in your home directory. When its standard input or output isn't a terminal, the command can't ask and exits with a [`Workspace not trusted`](https://code.claude.com/docs/en/errors#workspace-not-trusted-when-starting-remote-control) error.

## Start a Remote Control session

You can start a Remote Control session from the CLI, the [Claude Desktop app](https://code.claude.com/docs/en/desktop.md), or the VS Code extension. The CLI offers three invocation modes; the Desktop app and VS Code use the `/remote-control` command.

> [tab] Server mode
>
> In your project directory, run:
>
> ```bash theme={null}
> claude remote-control
> ```
>
> `claude rc` is an alias for this command.
>
> Until you accept Remote Control's one-time confirmation, `claude remote-control` explains what it does and asks `Enable Remote Control? (y/n)` before starting the server. Answer `y` to accept and start the server. If you decline, Claude Code exits without starting the server and asks again the next time you run the command.
>
> The process stays running in your terminal in server mode, waiting for remote connections. It displays a URL you can use to [connect from another device](#connect-from-another-device), and you can press spacebar to show a QR code for quick access from your phone. While a remote session is active, the terminal shows connection status and tool activity.
>
> Pass any of these flags after `remote-control`:
>
> | Flag | Description |
> | - | - |
> | `--name "My Project"` | Set a custom session title visible in the session list at claude.ai/code. |
> | `--remote-control-session-name-prefix <prefix>` | Prefix for auto-generated session names when no explicit name is set. Defaults to your machine's hostname, producing names like `myhost-graceful-unicorn`. Set `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` for the same effect. |
> | `-c`, `--continue` | Bring back the session that the last server in this directory started with, instead of creating a new one. See [Resume sessions after stopping the server](#resume-sessions-after-stopping-the-server). Can't be combined with `--session-id`, `--spawn`, `--capacity`, or `--create-session-in-dir`. Requires Claude Code v2.1.200 or later. |
> | `--session-id <id>` | Bring back one session by its ID. See [Resume sessions after stopping the server](#resume-sessions-after-stopping-the-server). Can't be combined with `--continue`, `--spawn`, `--capacity`, or `--create-session-in-dir`. Requires Claude Code v2.1.200 or later. |
> | `--spawn <mode>` | How the server creates sessions. • `same-dir` (default when no mode is saved): sessions share one copy of your files, so their edits can conflict. • `worktree`: each on-demand session gets its own [git worktree](https://code.claude.com/docs/en/worktrees.md). Requires a git repository or a [`WorktreeCreate` hook](https://code.claude.com/docs/en/hooks#worktreecreate). • `session`: single-session mode. Serves exactly one session and rejects additional connections. Set at startup only. To save a default, see [Set the default spawn mode](#set-the-default-spawn-mode-for-a-project). |
> | `--capacity <N>` | Maximum number of concurrent sessions. Default is 32. Cannot be used with `--spawn=session`. |
> | `--[no-]create-session-in-dir` | Pre-create one session in the current directory when the server starts, so you have somewhere to type immediately. In `worktree` mode this session stays in the current directory while on-demand sessions get isolated worktrees. On by default. If you pass `--no-create-session-in-dir` to start with none, Claude Code archives the server's sessions when you stop it, so there's nothing to [resume](#resume-sessions-after-stopping-the-server). |
> | `--permission-mode <mode>` | Set the starting [permission mode](https://code.claude.com/docs/en/permission-modes.md), such as `acceptEdits`. Accepts `manual` as an alias for `default`; an unrecognized mode stops the server at startup and lists the valid modes. To set a project thread's permission mode, see [Run a thread on your own computer](https://code.claude.com/docs/en/claude-projects.md#run-a-thread-on-your-own-computer). |
> | `--settings <file>` | Apply a JSON settings file to the server's sessions, at the same [precedence](https://code.claude.com/docs/en/settings.md#settings-precedence) as `claude --settings`. Give a file path, not a JSON string. Requires Claude Code v2.1.321 or later. |
> | `--chrome` / `--no-chrome` | Turn [Chrome integration](https://code.claude.com/docs/en/chrome.md) on or off in the sessions the server creates, so Claude can use Chrome on your machine while you work from another device. Without either flag, the session the server pre-creates and any session you start yourself from claude.ai/code or the Claude app begin with Chrome off, even if you [enabled Chrome by default](https://code.claude.com/docs/en/chrome.md#enable-chrome-by-default). A session the server starts for one of your [project](https://code.claude.com/docs/en/claude-projects.md) threads follows that setting instead, except in `bypassPermissions` mode. Requires Claude Code v2.1.273 or later. |
> | `-d`, `--debug[=<filter>]` | Turn on debug logging for the server, optionally filtered by category. Pass a filter only in the `=` form, such as `--debug=api,hooks`. Requires Claude Code v2.1.282 or later. |
> | `--debug-file <path>` | Write debug logs to the given file. |
> | `--verbose` | Show detailed connection and session logs. |
> | `--sandbox`, `--no-sandbox` | Removed in v2.1.300. If you pass either flag, the server [exits with an error](https://code.claude.com/docs/en/errors.md#sandbox-is-not-supported-by-claude-remote-control) instead of starting. |
>
> If you pass a global `claude` flag before `remote-control`, or a wrapper script adds one, Claude Code doesn't carry the flag over to the sessions the server creates. The server still starts with some flags, such as `--verbose` or `--model`. With any other flag, the server [doesn't start](https://code.claude.com/docs/en/errors.md#not-carried-over-to-the-sessions-remote-control-starts). To pass a settings file, put `--settings` after `remote-control`.
>
> To sandbox the sessions the server starts, turn on [sandboxing](https://code.claude.com/docs/en/sandboxing.md) in a settings file.
>
> To print the `remote-control` flags in your terminal, run `claude remote-control --help`. Before v2.1.302, without an eligible sign-in the command returned one of the errors under [Troubleshooting](#troubleshooting) instead.

> [tab] Interactive session
>
> To start a normal interactive Claude Code session with Remote Control enabled, use the `--remote-control` flag (or `--rc`):
>
> ```bash theme={null}
> claude --remote-control
> ```
>
> Optionally pass a name for the session:
>
> ```bash theme={null}
> claude --remote-control "My Project"
> ```
>
> You can type messages locally while the session is also available remotely.

> [tab] From an existing session
>
> If you're already in a Claude Code session and want to continue it remotely, use the `/remote-control` (or `/rc`) command:
>
> ```text theme={null}
> /remote-control
> ```
>
> Pass a name as an argument to set a custom session title:
>
> ```text theme={null}
> /remote-control My Project
> ```
>
> This starts a Remote Control session that carries over your current conversation history.
>
> Until you accept Remote Control's one-time confirmation, a dialog appears before `/remote-control` connects. Select **Enable Remote Control** to accept and connect. If you select **Never mind** or press Esc, Claude Code doesn't connect and asks again the next time you run `/remote-control`.
>
> The `--verbose` flag is not available with this command.

> [tab] VS Code
>
> In the [Claude Code VS Code extension](https://code.claude.com/docs/en/vs-code.md), type `/remote-control` or `/rc` in the prompt box.
>
> ```text theme={null}
> /remote-control
> ```
>
> While Remote Control is on, Claude Code shows a **Remote Control** indicator in the prompt box footer. Once the session connects, click the indicator to go directly to the session, or find it in the session list at [claude.ai/code](https://claude.ai/code). Claude Code also posts the session URL in the conversation. To disconnect, run `/remote-control` again.
>
> Unlike the CLI, the VS Code command does not accept a name argument or display a QR code. The session title is derived from your conversation history or first prompt.

> [tab] Desktop app
>
> In a local session in the [Claude Desktop app's](https://code.claude.com/docs/en/desktop.md) Code tab, type `/remote-control` or `/rc` in the prompt box.
>
> ```text theme={null}
> /remote-control
> ```
>
> Once the session connects, find it in the session list at [claude.ai/code](https://claude.ai/code). To disconnect, run `/remote-control` again.
>
> To turn Remote Control on for every session by default instead, see [Enable Remote Control for all sessions](#enable-remote-control-for-all-sessions).

### Check connection status

While Remote Control is connected, an interactive terminal session shows an `/rc` indicator that links to the session on claude.ai. Look for it in the footer. In [fullscreen rendering](https://code.claude.com/docs/en/fullscreen.md), scroll to the top of the conversation to find it. The indicator is hidden when the terminal is too narrow to fit it.

To see the session URL and a QR code for [connecting from another device](#connect-from-another-device), run `/remote-control` again to open the status panel. The panel also lets you disconnect Remote Control while your local session keeps running.

If the connection fails in an interactive session, the indicator changes to show the failure, and Claude Code shows the reason in a notification and adds it to the conversation. Run `/remote-control` to reconnect, unless the reason says the session changed somewhere else:

* **Another connection took over this session**: another device or Claude Code session has it now. Run `/remote-control` only if you want to take it back.
* **This session was ended or archived from another device or app**: run `/remote-control` only if you want the session back. Claude Code reopens an archived session.
* **The server no longer reports this session**: it may have been deleted from another device or app.

If `/remote-control` opens a dialog that says `Remote Control isn't connected.`, follow the step the dialog gives, such as running `/login` or selecting **Continue** and trying again.

### Start a new session from your phone or browser

To start a session on your computer from your phone or browser, first make a folder on that computer available:

* **Desktop app**: set the [Remote Control dropdown](https://code.claude.com/docs/en/desktop.md#choose-what-remote-control-does) to **Continue and start new sessions** or **Only start new sessions**. If you don't see the dropdown, use the terminal. If your folder isn't in the **Folders** list in Desktop's settings and you [trust it](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust), add the folder to the list. When you add a folder, Desktop marks it as trusted. Leave the app open.
* **Terminal**: run `claude remote-control` in the folder and leave it running.

With the computer awake, pick the folder on your other device and send your first message:

* **At [claude.ai/code](https://claude.ai/code)**: open the [environment selector](https://code.claude.com/docs/en/cloud-environments.md#configure-your-environment) and select your computer or folder under **Remote Control**, or your computer under **Other machines**. If you selected a computer, click the folder shown beside the selector to choose a different folder.
* **In the Claude app**: open the **Code** tab, tap your computer in the **Devices** list, and choose the folder.

### Connect from another device

Once a Remote Control session is active, you have a few ways to connect from another device:

* **Open the URL Claude Code displays** in any browser to go to [claude.ai/code](https://claude.ai/code).
* **Scan the QR code** shown alongside the URL to open it in the Claude app. With `claude remote-control`, press spacebar to toggle the QR code display.
* **Open [claude.ai/code](https://claude.ai/code) or the Claude app** and find the session by name in the session list. In the Claude mobile app, open the [Code tab](https://code.claude.com/docs/en/mobile.md#get-the-app) to reach the session list.

When you connect, the device shows any subagents and workflows the session already has running in the background. Stop one of them from the device, and Claude Code stops that task on your machine.

The remote session title is chosen in this order:

1. The name you passed to `--name`, `--remote-control`, or `/remote-control`
2. The title you set with `/rename`
3. The last meaningful message in existing conversation history
4. An auto-generated name like `myhost-graceful-unicorn`, where `myhost` is your machine's hostname or the prefix you set with `--remote-control-session-name-prefix`

If you didn't set an explicit name, Claude Code updates the title to reflect your prompt once you send one. When you rename a session from claude.ai or the Claude app, Claude Code also updates the local title shown in `claude --resume`.

If you don't have the Claude app yet, run `/mobile` inside Claude Code to show a QR code for [claude.ai/mobile](https://claude.ai/mobile), which opens the right app store for your phone.

### What connected devices see

A connected device shows the conversation in your terminal as it happens. These cases go beyond ordinary messages:

* **Compaction and `/clear`**: while Claude Code [compacts the conversation](https://code.claude.com/docs/en/context-window.md#what-survives-compaction), connected devices show the progress and then where the conversation was compacted. When you run `/clear`, the conversation resets on connected devices too.
* **Disconnecting after `/resume` or `/teleport`**: if the connected session has a [share link](https://code.claude.com/docs/en/share-sessions.md), or Claude Code can't check for one, Remote Control disconnects when either command opens another conversation. People with the link would otherwise see that conversation. To connect the new conversation, run `/remote-control` in your terminal. The share link check requires Claude Code v2.1.324 or later.
* **Switching conversations with `/resume`**: the connected device doesn't receive the switched-to conversation's title or earlier history, but new messages in both directions go to and from whichever conversation is open in your terminal. To work on the original conversation from the device again, run `/resume` in your terminal and switch back to it.
* **Pulling a session with `/teleport`**: when you pull a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md#from-cloud-to-terminal) into your terminal with `/teleport`, the connected device doesn't receive the pulled conversation's earlier history. New messages in both directions go to and from the pulled conversation, which is now the one open in your terminal.
* **Messages from your other sessions**: with [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md), the same connection carries messages between your own sessions on different machines.
* **Diff of your changes**: when the session's directory is in a git repository, a connected device's diff pane shows your changes. On a branch that split from the repository's default branch and has commits ahead of it, the pane shows the changes since the split, including your uncommitted edits. On the default branch itself, or on a branch that isn't ahead of it, the pane shows only your uncommitted changes.
* **Model**: when you pick a [model](https://code.claude.com/docs/en/model-config.md) from a connected device, Claude Code runs the session on that model. Requires Claude Code v2.1.238 or later. A model you pick from the device's model control applies to the current session only. When you send `/model <name>` from the device to an interactive session, Claude Code also sets your default for new sessions.
* **Effort level**: when you set the [effort level](https://code.claude.com/docs/en/model-config.md#adjust-effort-level) from a connected device, with `/effort` or the device's effort control, Claude Code applies it to the session on your machine. If you pinned a level with `CLAUDE_CODE_EFFORT_LEVEL`, the session keeps that level. Picking a level from the effort control requires Claude Code v2.1.234 or later on your machine.
* **Reconnecting after a connection failure**: run `/remote-control` to reconnect. If compaction rewrote the conversation or you switched conversations with `/resume` in the meantime, Claude Code archives the server session it was using. You can still find that session among your [archived sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md#find-an-archived-session) at claude.ai/code.

### Fork a session from your browser

To try a different direction without interrupting a session, open it at [claude.ai/code](https://claude.ai/code) and select **Fork** in the session's menu, or fork from an earlier message in the transcript. The fork opens as a new session in your session list and continues the conversation from that point while the original keeps running. Forking requires Claude Code v2.1.277 or later on your machine.

A `claude remote-control` server started with `--spawn session` has room only for its one session, so it can't run a fork.

Claude Code declines the fork in cases such as these:

* The session is busy. Fork when it's idle.
* The session is hosted by the VS Code extension or another app built on the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md).

### Enable Remote Control for all sessions

To auto-connect every interactive session to Remote Control, run `/config` inside Claude Code and set the **Enable Remote Control for all sessions** option to one of three values:

* **`on`**: connect automatically when an interactive session starts.
* **`off`**: turn auto-connect off in your user settings.
* **`default`**: clear your choice and follow your organization's admin default if one is set, otherwise Claude Code's own default. When the default that applies to you is on, Claude Code asks you in a terminal session before it turns auto-connect on. If you set `DISABLE_TELEMETRY` or `DO_NOT_TRACK`, see [Auto-connect with `DISABLE_TELEMETRY` or `DO_NOT_TRACK` set](#auto-connect-with-disable-telemetry-or-do-not-track).

The VS Code extension and the Desktop app also have an auto-connect setting:

* **VS Code extension**: **Enable Remote Control for all sessions** in the [command menu's](https://code.claude.com/docs/en/vs-code-settings.md#command-menu) Settings section.
* **Desktop app**: see [Control which sessions appear on your other devices](https://code.claude.com/docs/en/desktop.md#control-which-sessions-appear-on-your-other-devices).

To turn auto-connect on from settings instead, set [`remoteControlAtStartup`](https://code.claude.com/docs/en/settings-reference#remotecontrolatstartup) to `true`. For terminal sessions, the result depends on where you set the key:

* **User settings** (`~/.claude/settings.json`): auto-connect turns on unless a [higher-precedence source](https://code.claude.com/docs/en/settings.md#settings-precedence) sets `false`.
* **[MDM policy or managed settings file that Claude Code applies](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)**: auto-connect turns on, even for developers who chose `off`.
* **[Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md)**: if an administrator sets `true` only in these settings, developers who chose `off` keep auto-connect off. Before it turns auto-connect on, Claude Code asks developers who haven't chosen `on` or `off`. Requires Claude Code v2.1.339 or later.
* **Project or local settings** (`.claude/settings.json`, `.claude/settings.local.json`): Claude Code ignores a `true`, so you can't use a checked-in file to turn on Remote Control for everyone who opens the repository. It honors a `false` and turns auto-connect off for that repository, even over a managed `true`.

Auto-connect signs in with your own claude.ai account, so a session it starts appears only in your own account's Claude apps and grants no one else access.

#### Auto-connect with `DISABLE_TELEMETRY` or `DO_NOT_TRACK` set

With only `DISABLE_TELEMETRY` or `DO_NOT_TRACK` set, your sessions don't auto-connect through your organization's admin default or Claude Code's own default. If something else makes Remote Control unavailable for you, such as [`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`](https://code.claude.com/docs/en/env-vars#variables) or an LLM gateway, start with [Requirements](#requirements) instead.

Before you turn auto-connect on with only `DISABLE_TELEMETRY` or `DO_NOT_TRACK` set, confirm that your Claude Code version meets the [requirement for these variables](#requirements). Then check whether your organization requires [Trusted Devices](#trusted-devices):

* **Not required**: turn on **Enable Remote Control for all sessions** in `/config`.
* **Required**: Remote Control isn't available while `DISABLE_TELEMETRY` or `DO_NOT_TRACK` is set. Unset whichever of the two variables you set. If your sessions still don't auto-connect, turn on **Enable Remote Control for all sessions** in `/config`.

### Resume sessions after stopping the server

When you stop `claude remote-control` with Ctrl+C, the sessions it was serving stop responding from your phone or browser. As long as you weren't running another `claude remote-control` in the same directory and didn't start this one with `--no-create-session-in-dir`, Claude Code doesn't archive them. To bring them back, run one of these commands in the same directory:

* **`claude remote-control`**: brings back every session the server was serving.
* **`claude remote-control --continue`**: brings back only the session the server started with, and exits when that session ends. If this directory has no record, Claude Code uses the newest one from this repository's other git worktrees.
* **`claude remote-control --session-id <id>`**: brings back only the session whose ID you pass, and exits when that session ends. The ID is the part of the session's URL at claude.ai/code between `/code/` and any `?`.

These commands work for about four hours after the server stopped. After that, run `claude remote-control` to start a new session. If you archived a session in the meantime, `--continue` and `--session-id` unarchive it on Claude Code v2.1.228 or later.

To bring back a session you left connected with `claude --remote-control` or `/remote-control`, resume the conversation where you started it:

* **Desktop app or VS Code**: if Remote Control is off after you resume, run `/remote-control` to reattach the conversation to its existing claude.ai session.
* **Terminal**: run `claude --continue` or `claude --resume`. For the permission mode that the resumed conversation starts in, see [permission mode on resume](https://code.claude.com/docs/en/sessions.md#permission-mode-on-resume). If Remote Control doesn't reconnect, see [Couldn't reconnect to your Remote Control session](#couldnt-reconnect-to-your-remote-control-session).

If you resume the conversation in a second terminal while the first still has Remote Control on, you see a `Remote Control not started here` notice. Run `/remote-control` in the second terminal to move Remote Control to it.

### Set the default spawn mode for a project

If `claude remote-control` prints a `Spawn mode` line with `saved for this folder` at startup, the server is starting in a spawn mode saved earlier for this project.

The saved mode comes from a choice you made in your own terminal. If `claude remote-control` asked `Spawn mode for this project:` there, Claude Code kept what you answered: `1` for `same-dir` or `2` for `worktree`. If you pressed `w` while it ran, Claude Code kept the mode you switched to, even on a run you started with `--spawn same-dir` or `--spawn worktree`.

* While the server runs in `same-dir` or `worktree` mode, press `w` in the server's terminal to switch to the other one. Switching requires a git repository or a `WorktreeCreate` hook.
* To use a different mode for one run, pass `--spawn <mode>`.

## Connection and security

Your local Claude Code session makes outbound HTTPS requests only and never opens inbound ports on your machine. When you start Remote Control, it registers with the Anthropic API and polls for work. When you connect from another device, the server routes messages between the web or mobile client and your local session over a streaming connection.

Messages on that connection travel through the Anthropic API over TLS, the same transport security as any Claude Code session. The connection uses multiple short-lived credentials, each scoped to a single purpose and expiring independently.

While Remote Control is connected, the session transcript, including your messages, Claude's responses, and tool activity, is stored on Anthropic servers. The stored transcript keeps the conversation in sync across your devices and lets the session reconnect after a network drop. Execution and filesystem access stay on your machine, and stored transcripts are retained under the [Data usage](https://code.claude.com/docs/en/data-usage.md) policy.

### Remote Control availability

Organizations with [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention.md) enabled can't enable Remote Control. Organizations with the [HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md) applied can enable it once they have the [unified HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration). To turn Remote Control off, use the [`disableRemoteControl`](https://code.claude.com/docs/en/settings-reference#disableremotecontrol) setting.

## Trusted Devices

> [!NOTE]
>
> Trusted Devices is available on Pro, Max, Ultra, Team, and Enterprise plans and is off by default. On Team and Enterprise plans, an Owner turns it on for the organization. On Pro, Max, and Ultra plans, you turn on **Require trusted devices** yourself in your settings, on the Cowork or Account page.

Trusted Devices requires a verified device before you can view or steer Remote Control sessions from claude.ai, the Claude mobile apps, or Claude Desktop. The requirement applies to each member of your organization, or you alone on a Pro, Max, or Ultra plan.

When the setting is on, interacting with a Remote Control session requires both of the following:

* **An enrolled device**: each browser, phone, or desktop app a member uses for Remote Control enrolls its own credential.
* **A recent sign-in**: the member's sign-in must be no more than 18 hours old, unless claude.ai accepts a [device-bound sign-in](#device-bound-sign-ins). To refresh their sign-in, members can sign in again or confirm presence with Face ID, Touch ID, Windows Hello, or a passkey. To confirm in a browser or the desktop app, they need a [passkey on their account](https://claude.ai/settings/account#passkey) that works on that device.

Biometric checks run on the device through the operating system or browser, the same mechanism as passkey sign-in. Anthropic never receives or stores fingerprints, face data, or any other biometric information. Only the device's public key and basic metadata such as display name, platform, and enrollment time are stored.

The setting applies to Remote Control in Claude Code and to Computer access in [Cowork](https://claude.com/docs/cowork/overview). This page covers the Claude Code side. Regular Claude chat, Claude Code in the terminal, and API usage are unaffected.

### Enable Trusted Devices for a Team or Enterprise organization

An Owner can require trusted devices for every member of a Team or Enterprise organization with the **Require trusted devices** toggle. Before you turn it on, tell members how it affects their Remote Control sessions:

* **New sessions**: members need an [enrolled browser, phone, or desktop app](#what-members-see) to connect to a session that starts after the toggle is on.
* **Running sessions**: sessions that were already running aren't fully protected, and they can disconnect from Remote Control. Members who see the `Trusted devices now required` message [start a new Remote Control session](#trusted-devices-now-required).

After you tell members, go to [**Organization settings > Capabilities > Remote sessions**](https://claude.ai/admin-settings/capabilities) and turn on the **Require trusted devices** toggle.

### What members see

If claude.ai accepts a browser's [device-bound sign-in](#device-bound-sign-ins), the member might not be prompted in that browser.

* **First use on each device**: the member might be prompted to sign in again through your normal flow, including SSO if configured. That sign-in enrolls the device.
* **Day to day**: members with an enrolled device and a recent sign-in see no verification prompts. When the sign-in ages past 18 hours, the next Remote Control interaction shows a single Face ID, Touch ID, Windows Hello, or passkey prompt. In a browser or the desktop app, members without a passkey that works there sign in again instead. On a phone, members without biometrics also sign in again.
* **No platform authenticator**: in Claude Desktop, members without Face ID, Touch ID, or Windows Hello sign in again when prompted. In a browser, they can sign in again or use a hardware security key they already [added as a passkey](https://claude.ai/settings/account#passkey).
* **Enrollment without asking**: Claude Desktop and the mobile apps can enroll the device when the member signs in. A browser can enroll when the member opens a Remote Control session within minutes of signing in.
* **Enrollment email**: when a device enrolls, the member gets an email with the subject `Security alert: new trusted device added to your Claude account`. If the sign-in wasn't theirs, they should [revoke the device](#revoke-a-lost-or-stolen-device). Some browsers with a [device-bound sign-in](#device-bound-sign-ins) don't trigger the email.
* **In the terminal**: the machine running Claude Code receives its own credential automatically when the developer signs in to the CLI.

### Device-bound sign-ins

Some browsers, such as Chrome, can tie a sign-in to a key stored on the computer, using Device Bound Session Credentials (DBSC). If claude.ai accepts that key for Trusted Devices, the member might not be prompted to sign in or enroll while the browser keeps proving it has the key:

* **Recent sign-in**: the member can keep working past 18 hours without confirming presence. The key doesn't show who is using the computer.
* **Enrollment**: the browser can enroll in the background for that sign-in. A browser enrolled this way might not appear in the member's [**Trusted devices** list](#manage-enrolled-devices) or trigger an enrollment email.

To end access for a browser enrolled in the background, the member logs it out from the **Where you're logged in** list in [account settings](https://claude.ai/settings/account).

### Manage enrolled devices

Members can review and revoke their own devices from account settings.

Open [claude.ai/settings/account](https://claude.ai/settings/account#trusted-devices) and find the **Trusted devices** section to see enrolled devices with their name, platform, and enrollment date. Removing a device revokes its credential immediately, and the device can re-enroll later. Credentials also expire on their own if not renewed, so an unused device drops off the trusted list automatically.

#### Revoke a lost or stolen device

For a lost or stolen device, the member selects **Log out of all devices** in [account settings](https://claude.ai/settings/account). They then sign in again and remove the device from the **Trusted devices** section if it's still listed.

If the member cannot sign in, an admin can use **Sign out everywhere** in the admin console to revoke every session and enrolled device for that member. The member then re-enrolls the devices they still have.

## Remote Control vs cloud sessions

Remote Control and [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) both use the claude.ai/code interface. The key difference is where the session runs: Remote Control executes on your machine, so your local MCP servers, tools, and project configuration stay available. A cloud session executes on cloud infrastructure, Anthropic-managed by default.

Use Remote Control when you're in the middle of local work and want to keep going from another device. Use a cloud session when you want to start a task without any local setup, work on a repo you don't have cloned, or run multiple tasks in parallel. A [project](https://code.claude.com/docs/en/claude-projects.md) combines the two: its threads run in the cloud, and it uses Remote Control to [run a thread on your computer](https://code.claude.com/docs/en/claude-projects.md#run-a-thread-on-your-own-computer) when you ask for one there.

Claude Code offers several ways to work when you're not at your terminal. They differ in what triggers the work, where Claude runs, and how much you need to set up.

| | Trigger | Claude runs on | Setup | Best for |
| :- | :- | :- | :- | :- |
| [Remote Control](https://code.claude.com/docs/en/remote-control.md) | Start or drive a session from [claude.ai/code](https://claude.ai/code) or the Claude mobile app | Your machine (CLI, Desktop, or VS Code) | Run [`claude remote-control` or `/remote-control`](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session) | Steering in-progress work from another device |
| [Channels](https://code.claude.com/docs/en/channels.md) | Push events from a chat app like Telegram or Discord, or your own server | Your machine (CLI) | [Install a channel plugin](https://code.claude.com/docs/en/channels.md#quickstart) or [build your own](https://code.claude.com/docs/en/channels-reference.md) | Reacting to external events like CI failures or chat messages |
| [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) | Start a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) and pick your organization's environment | Your organization's infrastructure | [Deploy runners](https://code.claude.com/docs/en/self-hosted-environments-quickstart.md), on Team and Enterprise plans | Cloud sessions that must run inside your network |
| [SSH sessions](https://code.claude.com/docs/en/desktop-ssh.md) | Start a session from the **Code** tab in [Claude Desktop](https://code.claude.com/docs/en/desktop.md) and pick your remote machine | A machine that you can log in to with `ssh`, such as a dev box or a cloud VM | [Add an SSH connection](https://code.claude.com/docs/en/desktop-ssh.md#connect-to-a-remote-machine-and-start-a-session) | Code on a remote machine, or tasks that [can keep running](https://code.claude.com/docs/en/desktop-ssh.md#leave-a-task-running) after you close your laptop |
| [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks.md) | Set a schedule | [CLI](https://code.claude.com/docs/en/scheduled-tasks.md), [Desktop](https://code.claude.com/docs/en/desktop-scheduled-tasks.md), or [cloud](https://code.claude.com/docs/en/routines.md) | Pick a frequency | Recurring automation like daily reviews |

## Mobile push notifications

When Remote Control is active, Claude can send push notifications to your phone.

A push can arrive when a long-running task finishes or when Claude needs a decision from you. You can also request a push in your prompt, for example `notify me when the tests finish`. Beyond the two on/off toggles below, there is no per-event configuration.

To set up mobile push notifications:

**1. Install the Claude mobile app**

Download the Claude app for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) or [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude).

**2. Sign in with your Claude Code account**

Use the same account and organization you use for Claude Code in the terminal.

**3. Allow notifications**

Accept the notification permission prompt from the operating system.

**4. Enable push in Claude Code**

In your terminal, run `/config` and enable **Push when Claude decides** for proactive notifications, **Push when actions required** for permission prompts and questions, or both.

If notifications don't arrive:

* If `/config` shows **No mobile registered**, open the Claude app on your phone so it can refresh its push token. The warning clears the next time Remote Control connects.
* On iOS, Focus modes and notification summaries can suppress or delay pushes. Check Settings → Notifications → Claude.
* On Android, aggressive battery optimization can delay delivery. Exempt the Claude app from battery optimization in system settings.

While you type in the connected terminal, Claude Code skips mobile push notifications. Outside server mode, set the [`CLAUDE_CLIENT_PRESENCE_FILE`](https://code.claude.com/docs/en/env-vars) variable to a marker file path to skip pushes for permission prompts and questions any time you are at the machine. Configure a screen-lock listener or similar tool to create the file when your screen unlocks and delete it when your screen locks.

## Limitations

* **One remote session per interactive process**: outside of server mode, each Claude Code instance supports one remote session at a time. Use [server mode](#start-a-remote-control-session) to run multiple concurrent sessions from a single process.
* **Local process must keep running**: Remote Control runs as a local process. If you close the terminal, quit the Desktop app or VS Code that runs the session on your machine, or otherwise stop the `claude` process, the session goes offline until you [bring it back](#resume-sessions-after-stopping-the-server). If you run `claude` from a terminal on a remote machine, start it inside `tmux` or `screen` to keep the session running after you disconnect from SSH.
* **Crashed sessions in server mode**: if a session served by `claude remote-control` crashes, send it a message from a connected device. Claude Code serves it again. Requires Claude Code v2.1.238 or later. If you started the server with `--spawn=session`, `--continue`, or `--session-id`, the server exits instead, so [restart it](#resume-sessions-after-stopping-the-server).
* **HTTP 403 refusals on a connected session**: once an interactive session is connected, Claude Code keeps retrying for up to three minutes when something between your machine and Anthropic's servers answers with HTTP 403, as can happen after a VPN or network change. If the refusals last longer, Claude Code disconnects, and the reason names what refused: a network edge, or a proxy, VPN, or firewall on your own network.
* **Extended network outage**: if your machine is awake but can't reach the network, what you do next depends on the mode:
  * **Server mode**: Claude Code gives up after roughly 10 minutes and the `claude remote-control` process exits. To restart the server, see [Resume sessions after stopping the server](#resume-sessions-after-stopping-the-server).
  * **Interactive session**: keep working locally. Until your terminal shows a Remote Control failure, Claude Code keeps retrying and reconnects on its own when the network returns. If your terminal shows a failure, wait until the network is back, then follow [the steps to reconnect after a failure](#session-ended-elsewhere).
* **Attachments that don't download**: if a file you attach from your phone or browser can't be downloaded to your machine, Claude still receives your message and the files that were downloaded. In place of the missing files, Claude Code adds a note such as `[1 of 3 attachments did not arrive]` to the message.
* **Presence heartbeats failing**: if an interactive session disconnects with `could not reach the Remote Control server for about 30 minutes`, run `/remote-control` to reconnect.
* **Forwarded dialogs expire**: Claude Code keeps forwarded permission prompts and `AskUserQuestion` questions open until you answer them. Some other forwarded dialogs, such as the model-choice prompt shown after a safety refusal, close after five minutes by default, and Claude Code continues with the dialog's no-action default. Set [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) to adjust or disable the deadline. Requires Claude Code v2.1.224 or later.
* **Unanswered Fable usage-credits prompts can end the turn**: the [consent prompt](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits) can close at the [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) deadline. Claude Code then [ends the turn](https://code.claude.com/docs/en/errors.md#the-prompt-to-confirm-went-unanswered) without sending the request.
* **Some commands are local-only**: commands such as `/resume` and `/claude-api` don't work when you type them from mobile or web. Claude can still [load the `/claude-api` skill automatically](https://code.claude.com/docs/en/skills#work-on-claude-api-projects) there. The following work from mobile and web:
  * Text-output commands: `/compact`, `/clear`, `/context`, `/usage`, `/exit`, `/usage-credits`, `/recap`, and `/reload-plugins`. The `/exit` and `/reload-plugins` commands work only when the session runs in an interactive terminal.
  * `/model`, `/effort`, `/fast`, `/color`, and `/rename`: pass the value as an argument, for example `/model sonnet` or `/effort high`. From mobile and web, `/model` and `/effort` take the argument in place of the terminal picker or slider.
  * `/fast on`: if the session runs in server mode or the Desktop app, use the **Fast mode** switch in the model menu at claude.ai/code instead. Check the [cost](https://code.claude.com/docs/en/fast-mode.md#understand-the-cost-tradeoff) first, since the switch applies right away. The switch requires the session to run Claude Code v2.1.340 or later.
  * `/mcp`: from the mobile app, returns a text summary of server status instead of opening the picker. On the web, `/mcp` on its own opens a directory of [claude.ai connectors](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) instead of returning the summary. The `reconnect`, `enable`, and `disable` [subcommands](https://code.claude.com/docs/en/commands.md#all-commands) work from both when the session runs in an interactive terminal. `/mcp reconnect` with no server name retries every server that has failed or needs authentication. To authorize a claude.ai connector without the picker, see [Authorize a connector again from your shell](#authorize-a-connector-again-from-your-shell).
  * `/config`: from the mobile app, pass `key=value` to set a setting, or run it with no argument to list the keys you can set. On the web, `/config` opens **Settings > Code** instead.
  * If you're a Team or Enterprise member without billing access, `/usage-credits` from mobile or web doesn't send a [usage-credits request to your admin](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription). Sending requires a confirmation that appears only in the interactive CLI, so the command tells you to run it there instead.
  * `/autocompact`, from v2.1.221: pass the window size as an argument, for example `/autocompact 500k`. With no argument, it prints the current window size as text instead of opening the dialog the command shows in a terminal session.
  * `/advisor`, from v2.1.260: pass the model as an argument, for example `/advisor opus`, or pass `off` to turn the advisor off. Both forms apply to the current session only and leave your saved default unchanged. With no argument, it prints the current advisor as text instead of opening the picker.
  * `/output-style`, from v2.1.269: pass the style name as an argument, for example `/output-style concise`, or run it with no argument to list the styles. From mobile and web, you can list and select only [built-in styles](https://code.claude.com/docs/en/output-styles.md#built-in-output-styles). To use a [custom style](https://code.claude.com/docs/en/output-styles.md#create-a-custom-output-style), select it in the session itself.
  * `/focus`, from v2.1.281: pass `on` or `off` as an argument, for example `/focus on`, or run it with no argument to toggle the [focus view](https://code.claude.com/docs/en/commands.md#all-commands). Both forms apply to the current session only and leave your saved selection unchanged.
  * `/plan` and `/subtask`, from v2.1.345 with [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on: pass the task as an argument, for example `/plan fix the auth bug`.
  * [`/autofix-pr`](https://code.claude.com/docs/en/claude-code-on-the-web#auto-fix-pull-requests), from v2.1.345 with feature-flag fetching on: select **Start auto-fix** when the app asks, then give your instructions in the cloud session that starts.
  * [`/ultrareview`](https://code.claude.com/docs/en/ultrareview), from v2.1.345 with feature-flag fetching on: select **Run ultrareview** when Claude Code asks.

## Authorize a connector again from your shell

When a claude.ai connector needs authentication in a session you drive over Remote Control, the `/mcp` panel isn't available from the mobile app or the web. Get the authorization link from a terminal on the machine where the session runs, then open the link on the device you're using. You can't run the command from the mobile app or the web. A line you send from there that starts with `!` goes to Claude as a message and doesn't run in [shell mode](https://code.claude.com/docs/en/interactive-mode.md#shell-mode-with-prefix).

**1. Get the authorization link**

In a terminal on the machine where the session runs, such as over SSH, run `claude mcp login` with the connector's name in quotes. A connector's name starts with `claude.ai`, such as `claude.ai Slack` for the Slack connector. The following command gets the link for the Slack connector:

```bash theme={null}
claude mcp login "claude.ai Slack" --no-browser
```

The command prints a claude.ai link and exits. Open the link in your browser and finish authorizing on claude.ai. `--no-browser` keeps the command from opening a browser on that machine, which might not be the device you're using.

**2. Use the connector in a session**

Start a new session, or reconnect the connector in the session that's already running:

* **New session**: a session you start after authorizing connects to the connector without any further step.
* **Running session**: run `/mcp reconnect` with the same name and no quotes, at the Claude Code prompt or from the mobile app or the web. To check that your session accepts the command from there, see the `/mcp` entry under [which commands work from mobile and web](#limitations).

The following command reconnects the Slack connector:

```text theme={null}
/mcp reconnect claude.ai Slack
```

In the terminal, Claude Code says it reconnected to `claude.ai Slack`. From the mobile app or the web, the reply is `Reconnected "claude.ai Slack".`

## Troubleshooting

### "Remote Control disconnected" or "Can't reach"

At [claude.ai/code](https://claude.ai/code) or in the Desktop app, **Remote Control disconnected** or a **Can't reach** message means your browser or app lost contact with Claude Code on your computer. Neither message tells you whether Claude or a subagent you were watching is still working on your computer. On that computer, check the state Claude Code is in and follow the matching step to reconnect:

* **An interactive session shows `Remote Control disconnected`**: follow [the reconnect steps for the reason that line gives](#session-ended-elsewhere)
* **Claude Code is running and shows no failure**: an interactive session reconnects by itself once the machine is awake and online, so you don't need to act. If you used `claude remote-control`, see **Extended network outage** under [Limitations](#limitations)
* **Claude Code isn't running**: [start it again and bring the session back](#resume-sessions-after-stopping-the-server)

### "Remote Control requires a claude.ai subscription"

You're not signed in with a claude.ai account, or another credential is taking precedence over your login. The message takes one of these forms:

* Signed out, from `/remote-control`: `Remote Control requires a claude.ai subscription.` or `/remote-control requires a claude.ai subscription.`
* Signed out, from `claude remote-control`: `You must be logged in to use Remote Control. Remote Control is only available with claude.ai subscriptions.`
* Signed in, but an API key or token is in use: `Remote Control requires claude.ai subscription auth.` followed by the credential in use, such as `ANTHROPIC_API_KEY is set, so this session is using API-key auth`. An `apiKeyHelper` setting and `ANTHROPIC_AUTH_TOKEN` are named the same way.

In your shell, run `claude auth login`. If the message names another credential, remove it and restart Claude Code:

* **`ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN`**: remove it wherever it's set, in your shell environment or the [`env` block](https://code.claude.com/docs/en/settings-reference#env) of a settings file
* **`apiKeyHelper`**: remove that setting

### "Remote Control requires a full-scope login token"

You're authenticated with a long-lived token from `claude setup-token` or the `CLAUDE_CODE_OAUTH_TOKEN` environment variable. These tokens can't establish Remote Control sessions. Remove `CLAUDE_CODE_OAUTH_TOKEN` from your shell environment or the `env` block of your [settings file](https://code.claude.com/docs/en/settings-reference.md#env), run `claude auth login`, then restart Claude Code.

### "Unable to determine your organization for Remote Control eligibility"

Your cached account information is stale or incomplete. Run `claude auth login` to refresh it.

### "Remote Control isn't enabled for this account"

Claude Code checked Remote Control availability for the account you're signed in with and the check came back off. The usual cause is cached entitlements that are out of date after a plan change. Run `claude auth logout` then `claude auth login` to refresh them, and update Claude Code if you're on an old version.

Run `claude doctor` to see which individual eligibility check failed.

Before v2.1.239, this message read "Remote Control is not yet enabled for your account".

### "Couldn't verify Remote Control eligibility"

Claude Code could not reach the feature-flag service to check whether Remote Control is enabled for your account, typically because you are offline or a proxy is blocking the request. Retry once you have network access, or run `claude doctor` for details. The related message "Couldn't verify your organization's Remote Control policy" means Claude Code hit an error reading that policy, and has the same fix.

### "Remote Control requires feature-flag evaluation"

An [environment variable](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) that turns off feature-flag evaluation is set, and the full message names the variable Claude Code found. On versions before 2.1.154, the same configuration produces "Remote Control is not yet enabled for your account" instead. What to do depends on the variable the message names:

* **`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`, or `DISABLE_GROWTHBOOK`**: unset the variable wherever it's set, in your shell environment or in the `env` block of a [`settings.json` file](https://code.claude.com/docs/en/settings-reference#all-settings).
* **`DISABLE_TELEMETRY` or `DO_NOT_TRACK`**: on a Pro, Max, Ultra, Team, or Enterprise plan with `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` and `DISABLE_GROWTHBOOK` unset, Remote Control stays available with these variables set, unless your organization requires [Trusted Devices](#trusted-devices). If it does, unset the variable wherever it's set to use Remote Control. On v2.1.154 through v2.1.282, you see this message with either variable set, so update Claude Code to a version that meets the [requirement for these variables](#requirements).

### "Remote Control is only available when using Claude via api.anthropic.com"

The session isn't talking to the Anthropic API directly, which Remote Control requires. This happens on Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry. It also happens when [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/env-vars) points at a host other than `api.anthropic.com`, such as an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) or proxy, even if you sign in with claude.ai. See the [error reference](https://code.claude.com/docs/en/errors.md#remote-control-requires-the-anthropic-api) for the full cause list.

The message names what routed the session away from the Anthropic API, such as `CLAUDE_CODE_USE_BEDROCK` or a custom `ANTHROPIC_BASE_URL`. If you have an eligible claude.ai login, unset the named variable, remove it from the `env` key in [settings](https://code.claude.com/docs/en/settings.md) if you set it there, and restart the session.

### "Remote Control is disabled by your organization's policy"

A policy blocks Remote Control. Check these causes in order:

* **The error mentions `disableRemoteControl`**: remove the key from your settings files. If it's in [managed settings](https://code.claude.com/docs/en/managed-settings.md), ask your administrator. Changing your sign-in or the organization toggle won't help.
* **Your claude.ai plan is Pro, Max, or Ultra**: Claude Code is still signed in under a Team or Enterprise organization from an earlier login, so it checks that organization's Remote Control policy. Run `/status` to see which plan and organization your sign-in uses. Run `claude auth logout` then `claude auth login` to sign in again under your current plan.
* **The message doesn't say to contact your organization admin**: with the [HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md) applied, Remote Control is off by default, and an Owner can turn it on once the unified HIPAA configuration is applied. Before v2.1.267, this case showed "Remote Control isn't available for your organization due to its compliance policy" instead.
  * **To check**: run `/status` and look for `HIPAA` on the `Organization configuration` line
  * **To turn it on**: ask an Owner to follow [Cloud sessions and Remote Control under the HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration), then restart Claude Code
* **Remote Control works for others in your organization but not for you**: if your Enterprise organization manages your access with [custom roles](https://support.claude.com/en/articles/13930452), your roles can be the cause. Remote Control needs both the cloud sessions permission and the **Claude Code remote control** permission. Ask an Owner to check whether your roles include both and add what's missing at [**Organization settings > Roles**](https://claude.ai/admin-settings/roles).
* **An Owner sees a [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention.md) banner in [admin settings](https://claude.ai/admin-settings/claude-code)**: Remote Control isn't available for your organization, and an Owner can't turn it on.
* **Otherwise, an Owner hasn't enabled it for your organization**: Remote Control is off by default on Team and Enterprise plans. An Owner can enable it at [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) by turning on the **Remote Control** toggle. This toggle is a server-side organization setting.

Before v2.1.281, this message also appeared when Claude Code hadn't loaded your organization's policy on this machine, for example after starting offline. Later versions report that state as [`Couldn't verify your organization's policy for remote control`](#couldnt-verify-your-organizations-policy-for-remote-control) instead.

### "Remote Control was turned off by your organization's policy"

Your organization's policy stopped allowing Remote Control while a session was connected, so Claude Code disconnected it. What happens to the session depends on how you started Remote Control:

* **With `/remote-control`, `claude --remote-control`, or [auto-connect](#enable-remote-control-for-all-sessions)**: the session keeps running without Remote Control, and Claude Code archives it at claude.ai
* **With `claude remote-control`**: the server stops and archives the sessions it was serving, then exits

To find one of these sessions again, open your [archived sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md#find-an-archived-session) at claude.ai/code.

Remote Control doesn't reconnect on its own. To turn it back on after your organization allows it again, run `/remote-control` in the session or `claude remote-control` in your shell. Either command can fail with [`Remote Control is disabled by your organization's policy`](#remote-control-is-disabled-by-your-organizations-policy) until Claude Code on this machine has fetched the changed policy. An open session fetches it about once an hour.

### "Couldn't verify your organization's policy for remote control"

Claude Code couldn't fetch your organization's policy and has no saved copy on this machine to use instead, so it keeps Remote Control off until it can confirm that your organization allows it. This usually happens when you start Claude Code offline or before a VPN connects, or when a proxy interferes with the request. On a slow connection it can also appear while the first request is still in flight.

The message takes one of these forms:

* From `/remote-control` or `claude remote-control`: `Couldn't verify your organization's policy for remote control.` followed by what to do next
* From [auto-connect](#enable-remote-control-for-all-sessions) when a session starts: `couldn't verify your organization's policy — check your network connection and try again`, prefixed with `Remote Control failed` in the notification and `Remote Control disconnected` in the conversation. The session then leaves Remote Control off.

Restore your network connection first. Restart Claude Code if the message says to, then run `/remote-control` or run the command again. If the message keeps appearing, run `claude doctor` and read its `Organization policy` line, which says why the policy didn't load.

Before v2.1.281, this state showed `Remote Control is disabled by your organization's policy` instead.

### "Remote credentials fetch failed"

Claude Code couldn't obtain a short-lived credential from the Anthropic API to establish the connection. To see the full error, start a session from your shell with a debug log, then search the log for `code-session`:

```bash theme={null}
claude --remote-control --debug-file claude-debug.log
```

Common causes:

* Network or proxy issue: a firewall or proxy may be blocking the outbound HTTPS request. Remote Control requires access to the Anthropic API on port 443.
* Session creation failed: if you also see `Session creation failed — see debug log`, the failure happened earlier in setup. Run the same search to find the error.

### "working folder not found"

In the terminal running [`claude remote-control`](#start-a-remote-control-session), `Session failed: working folder not found:` followed by a quoted path means a session couldn't start because no folder exists at that path.

* **The server is still running**: restore the folder and start the session again, or stop the server
* **The server has exited**: run `claude remote-control` again from a folder that exists

Before v2.1.318, a session that failed this way showed `Session failed: spawn error:` and an `ENOENT` message that named a program file instead of the missing folder.

### "The program file this Remote Control started from is gone"

This warning in the terminal running [`claude remote-control`](#start-a-remote-control-session) means the program file the server started from is missing, and new sessions run the newer version that replaced it. To move the server to that version too, stop it and run `claude remote-control` again. If Claude Code is installed on network storage, restart the server now and follow [Install on network storage](https://code.claude.com/docs/en/setup.md#install-on-network-storage). Otherwise, new sessions start without a restart.

When the program file is gone and Claude Code finds no newer version to run, new sessions fail. The terminal shows an error such as `Session failed: program not found:`, or `Session failed: spawn error:` with `ENOENT`. Stop the server, [install Claude Code](https://code.claude.com/docs/en/setup.md#install-claude-code) again if `claude` doesn't run in your shell, and run `claude remote-control` again. Before v2.1.318, new sessions failed this way even with a newer version installed.

### "Couldn't reconnect to your Remote Control session"

When you resume a conversation with `claude --resume` or `claude --continue`, Claude Code reconnects to the Remote Control session recorded in that conversation. This message means the reconnection failed for a reason that may be temporary, such as a network interruption or a server error, so Claude Code can't confirm whether the remote session still exists.

The full message looks like this:

```text theme={null}
Couldn't reconnect to your Remote Control session. Retry, or start a fresh session without --resume.
```

Run `/remote-control` to retry the connection, or start a new session with `claude --remote-control` to create a new Remote Control session. Your local session keeps running without Remote Control in the meantime.

If the server reports that the previous session is gone, you don't see this message. Claude Code starts a new session in its place or shows [`Previous session is unavailable — run /remote-control to start a new one`](#previous-session-is-unavailable).

### "Previous session is unavailable — run /remote-control to start a new one"

Claude Code couldn't bring back the previous Remote Control session and stopped instead of starting a new one on its own. You can see this message after you resume a conversation with `claude --resume` or `claude --continue`, or after Claude Code [reconnects on its own following a disconnect](https://code.claude.com/docs/en/errors.md#remote-control-couldnt-refresh-your-login).

Run `/remote-control` to start a new Remote Control session under the current login; your local session keeps running without Remote Control in the meantime. The related message `Remote Control could not verify the signed-in account — run /remote-control to reconnect` has the same fix. If you run `/remote-control` after `Previous session is unavailable` without restarting Claude Code first, Claude Code leaves the conversation's earlier messages out of the new session.

### "Remote Control got an unexpected server response"

The Remote Control server accepted a request but replied in a form this version of Claude Code couldn't read, while creating the remote session or fetching its credentials. Exit Claude Code, run `claude update`, and resume the conversation with `claude --continue`. Then run `/remote-control` to reconnect.

### "Trusted devices now required — run /remote-control to start a new session"

This message means your Remote Control session started without the [Trusted Devices](#trusted-devices) requirement, and the requirement now applies to you. Your local session keeps running without Remote Control.

If you set `DISABLE_TELEMETRY` or `DO_NOT_TRACK`, check the [Remote Control requirement for these variables](#requirements) before you start a new session. At the Claude Code prompt in your terminal, run `/remote-control` to start a new Remote Control session. Then [open the new session](#connect-from-another-device) from your phone or browser. The new session has a different URL, and your phone or browser might not show the conversation's earlier messages.

### "Your organization requires Trusted Devices for Remote Control, but this device is not enrolled"

Your organization has [Trusted Devices](#trusted-devices) enabled and this machine has not enrolled yet. Run `/login` in Claude Code. Enrollment happens as part of sign-in.

### "session expired for trusted-device check"

Your sign-in is more than 18 hours old. Run `/login` in Claude Code, or confirm with Face ID, Touch ID, Windows Hello, or a passkey when claude.ai or the mobile app prompts you. See [Trusted Devices](#trusted-devices).

## Related resources

* [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md): run sessions in the cloud instead of your machine, configured through [cloud environments](https://code.claude.com/docs/en/cloud-environments.md)
* [Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md): let Claude message your sessions on other machines or your [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md)
* [Channels](https://code.claude.com/docs/en/channels.md): forward Telegram, Discord, or iMessage into a session so Claude reacts to messages while you're away
* [Authentication](https://code.claude.com/docs/en/authentication.md): set up `/login` and manage credentials for claude.ai
* [CLI reference](https://code.claude.com/docs/en/cli-reference.md): full list of flags and commands including `claude remote-control`
* [Security](https://code.claude.com/docs/en/security.md): how Remote Control sessions fit into the Claude Code security model
* [Data usage](https://code.claude.com/docs/en/data-usage.md): what data flows through the Anthropic API during local, Remote Control, and cloud sessions
