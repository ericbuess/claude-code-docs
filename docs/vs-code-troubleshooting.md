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

# Troubleshoot the VS Code extension

> Fix the Claude Code VS Code extension when you can't install it, start it, or sign in, or when a button, shortcut, or conversation is missing.

If the [VS Code extension](https://code.claude.com/docs/en/vs-code.md) isn't working, first update it in VS Code's Extensions view. Then open the Command Palette with `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux) and run **Developer: Reload Window**.

## Look up an error message

The following table links messages and symptoms to their fixes:

| What you see | Where to go |
| - | - |
| `API Error: 403 Request not allowed` after you sign in | [403 Forbidden after login](https://code.claude.com/docs/en/troubleshoot-install.md#403-forbidden-after-login) |
| `Not logged in · Please run /login` | [The chat panel asks you to sign in](#the-panel-asks-you-to-sign-in) |
| You're asked to sign in again after you already signed in | [Not logged in or token expired](https://code.claude.com/docs/en/troubleshoot-install.md#not-logged-in-or-token-expired) |
| A message that ends with `managed by your organization and must be completed in the terminal.` | [Sign in to a Claude apps gateway](https://code.claude.com/docs/en/vs-code.md#sign-in-to-a-claude-apps-gateway) |
| Cloud provider credentials work in your terminal but not in the VS Code extension | [Bedrock, Agent Platform, or Foundry credentials not loading](https://code.claude.com/docs/en/troubleshoot-install.md#bedrock-agent-platform-or-foundry-credentials-not-loading) |
| `SSL certificate verification failed` or `Self-signed certificate detected` | [SSL certificate errors](https://code.claude.com/docs/en/errors.md#ssl-certificate-errors) |
| `Claude Code process exited with code 1`, or another code | [Claude Code process exited with code N](https://code.claude.com/docs/en/errors.md#claude-code-process-exited-with-code-n) |
| `Claude Code didn’t finish starting in time` / `Claude Code did not finish starting` / `Subprocess initialization did not complete within 60000ms` | [Subprocess initialization did not complete within 60000ms](https://code.claude.com/docs/en/errors.md#subprocess-initialization-did-not-complete-within-60000ms) |
| `Could not locate the Claude CLI on PATH` | [Could not locate the Claude CLI on PATH](https://code.claude.com/docs/en/errors.md#could-not-locate-the-claude-cli-on-path) |
| `The connection to Claude Code ended. Your message may not have been processed` / `The connection to Claude Code ended before this message completed` | [The connection to Claude Code ended](https://code.claude.com/docs/en/errors.md#the-connection-to-claude-code-ended-before-this-message-completed) |
| `The Claude Code program for this computer, the <build> build, could not be found` / `Claude Code couldn’t start. The program for this computer, the <build> build, couldn’t be found` | [The Claude Code program for this computer could not be found](https://code.claude.com/docs/en/errors.md#the-claude-code-program-for-this-computer-could-not-be-found) |
| `Couldn’t set the model: Settings file is not valid JSON` / `Failed to set model: Settings file is not valid JSON` | [Fix a broken settings file](https://code.claude.com/docs/en/settings.md#fix-a-broken-settings-file) |
| A notice about removed invisible characters when you send a message | Nothing was sent. The cleaned text is back in the prompt box. See [Invisible characters in prompts](https://code.claude.com/docs/en/interactive-mode.md#invisible-characters-in-prompts) |
| `Removed 3 invisible characters from the pasted text`, or another count | The text went in without those characters. See [Invisible characters in prompts](https://code.claude.com/docs/en/interactive-mode.md#invisible-characters-in-prompts) |
| `The usage fix wasn’t fully sent. Open usage and try again.` after Remote Control connected | [Disconnect Remote Control](https://code.claude.com/docs/en/remote-control.md#check-connection-status), then try again |
| `Claude Code couldn’t load` | [The chat panel is blank or couldn't load](#the-chat-panel-is-blank-or-couldn’t-load) |
| `This session is still open somewhere else` | [A conversation is still open somewhere else](#the-conversation-is-still-open-somewhere-else) |
| `was not reopened` / `Something went wrong` | [A conversation freezes or was not reopened](#a-conversation-was-not-reopened) |
| `Dictation error:` / `Couldn’t load cloud sessions` / `Cloud sessions could not be loaded` behind a proxy | [Dictation or the Cloud tab fails behind a TLS-inspecting proxy](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| `Feedback is turned off by your organization's policy or this environment's settings.` | [Feedback is turned off](#feedback-is-turned-off) |
| `claude` isn't found in VS Code's integrated terminal | [Run the Claude Code CLI with VS Code](https://code.claude.com/docs/en/vs-code-settings.md#run-cli-in-vs-code) |

## A button or command is missing

If you can't find a button or command, check whether it needs the [**New Look** setting](https://code.claude.com/docs/en/vs-code-settings.md#turn-the-new-look-on-or-off) or [changes with that setting](https://code.claude.com/docs/en/vs-code-settings.md#differences-with-new-look-off). Also update the VS Code extension in the Extensions view, because features and [commands](https://code.claude.com/docs/en/vs-code-settings.md#vs-code-commands-and-shortcuts) have minimum versions. The extension's version number matches the version of Claude Code it bundles.

## Fix install, startup, and sign-in problems

These problems can keep you from installing the VS Code extension, opening the [chat panel](https://code.claude.com/docs/en/vs-code-guide.md#use-the-chat-panel), or starting a conversation.

### You can't install the VS Code extension

If an [install link](https://code.claude.com/docs/en/vs-code.md#install-the-extension) doesn't open your editor, allow your browser to open it when asked. You can also press `Cmd+Shift+X` (Mac) or `Ctrl+Shift+X` (Windows/Linux) in the editor and search for "Claude Code".

If the Claude Code extension isn't listed, download the `.vsix` file for your platform from [Open VSX](https://open-vsx.org/extension/Anthropic/claude-code). Then run **Extensions: Install from VSIX** from the Command Palette.

### Claude icon not visible

If you don't see the [Claude icon](https://code.claude.com/docs/en/vs-code.md#get-started) at the top right of the editor or in the Activity Bar on the left, try these checks:

* **Open a file**: the editor's icon appears while a file is open
* **Check workspace trust**: The VS Code extension doesn't work in [Restricted Mode](https://code.visualstudio.com/docs/editor/workspace-trust). If you trust the folder, run **Workspaces: Manage Workspace Trust** from the Command Palette.
* **Check your VS Code version**: open VS Code's **About** dialog and confirm it's 1.94.0 or later
* **Check for conflicts**: temporarily turn off other AI extensions

You can also [open the chat panel from the Status Bar or Command Palette](https://code.claude.com/docs/en/vs-code-guide.md#other-ways-to-open-claude-code).

### The chat panel is blank or couldn't load

If the chat panel opens empty, update the VS Code extension to v2.1.309 or later and run **Developer: Reload Window** from the Command Palette. If you then see a `Claude Code couldn’t load` notice, try the steps in the notice.

If the chat panel still doesn't load, run **Claude Code: Show Logs** from the Command Palette and copy the log. Remove anything private from it, then [report the issue](https://github.com/anthropics/claude-code/issues) on the public tracker.

### The chat panel asks you to sign in

An unexpected request to sign in has a different fix in each of these cases:

* **You see `Not logged in · Please run /login`**: sign in on the screen that opens automatically. If no screen opens, run **Developer: Reload Window** from the Command Palette.
* **You set `ANTHROPIC_API_KEY` in your shell**: sign in with your Claude account. To use the key instead, follow these steps:
  1. Install the [standalone CLI](https://code.claude.com/docs/en/setup.md).
  2. Run `claude` in that shell and [approve the key](https://code.claude.com/docs/en/authentication.md#authentication-precedence).
  3. Quit VS Code and start it from that shell with `code .` so it inherits the variable.

### Claude doesn't respond

If Claude doesn't respond to a prompt, install the [standalone CLI](https://code.claude.com/docs/en/setup.md) and run `claude` in your terminal to look for a more detailed error. Then [report the problem](#report-a-problem).

## Fix session problems

These problems appear when you resume a conversation, reload the window, or run [subagents](https://code.claude.com/docs/en/sub-agents.md). For a conversation you can't find, see [Find a missing session](https://code.claude.com/docs/en/vs-code-guide.md#find-a-missing-session).

### A conversation is still open somewhere else

If you see `This session is still open somewhere else` in place of the prompt box, another Claude Code process has the conversation open. Using a conversation in two places can mix up its messages, so make sure the other process has ended before you click **Open here anyway**:

* **You have it open elsewhere**: exit `claude` in the terminal where it's running, or close the conversation in the other VS Code window.
* **You have nothing else open**: wait about 10 minutes. A process from before the VS Code extension restarted usually ends within that time.

### A resumed conversation is blank at first

When you [resume a past conversation](https://code.claude.com/docs/en/vs-code-guide.md#resume-past-conversations) or one [comes back after a reload](https://code.claude.com/docs/en/vs-code-guide.md#continue-conversations-after-a-reload), its messages can stay blank while the conversation's Claude Code process starts. After about a second, `Waiting for your plugins…` or `Starting Claude Code…` appears in the empty space.

Wait for the messages. They appear once the process is ready, or after 20 seconds if starting takes longer.

### A conversation freezes or was not reopened

If you see `was not reopened` in a notice after a reload, the conversation failed to finish opening twice in a row, so a new chat opened. The conversation is unchanged. To try again, click **Open it anyway**.

If the chat panel freezes or shows `Something went wrong` while a conversation loads, run **Developer: Reload Window** from the Command Palette. On VS Code extension version 2.1.301 or later, a new chat opens after the conversation fails to load twice.

### Plan mode is off after you resume

If [plan mode](https://code.claude.com/docs/en/vs-code-guide.md#review-a-plan) is off after you resume a conversation and you want to keep planning, [switch the permission mode](https://code.claude.com/docs/en/vs-code-guide.md#switch-permission-modes) to **Plan** before you send your next message.

When the conversation you resume ended in plan mode, Claude Code restores plan mode. Requires Claude Code v2.1.246 or later. In the following cases, Claude Code restores plan mode only if you switched to plan mode in version 2.1.335 or later of the VS Code extension:

* The extension [chooses the starting permission mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes) from the `claudeCode.initialPermissionMode` setting or from the permission mode you selected in an earlier conversation
* You configured the `claudeCode.claudeProcessWrapper` setting
* A [deny rule](https://code.claude.com/docs/en/permissions.md#manage-permissions) removes the [`ExitPlanMode`](https://code.claude.com/docs/en/tools-reference) tool
* The [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) setting is on

### Run in background is missing under a subagent

You see the **Run in background** action as soon as Claude starts waiting for a [subagent](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background) it spawned from the main conversation. Under a command, the action appears after about two seconds.

By default in VS Code, most subagents don't show this action. To see why for one subagent, check which agent it branches from in the [agent map](https://code.claude.com/docs/en/vs-code-guide.md#monitor-background-processes):

* **The main agent**: the subagent started in the background, so Claude isn't waiting for it and you can keep working as you are. To have Claude wait for subagents instead, see [Let Claude wait for a subagent](https://code.claude.com/docs/en/sub-agents.md#let-claude-wait-for-a-subagent).
* **Another subagent**: the action appears only for subagents the main agent spawned. To end a [nested subagent](https://code.claude.com/docs/en/sub-agents.md#let-subagents-spawn-their-own-subagents) early, click its row in the map, then click **Stop agent** on its card. A subagent waiting for it then continues.

## Claude can't see your terminal commands or open tabs

If Claude can't [see your terminal commands or open tabs](https://code.claude.com/docs/en/vs-code-guide.md#let-claude-read-your-terminal-commands-and-open-tabs) from the chat panel, check for these common causes:

* **No shell integration**: Claude looks up commands through VS Code's [shell integration](https://code.visualstudio.com/docs/terminal/shell-integration), which isn't available in Command Prompt or in Windows PowerShell under its default execution policy. For terminals without it, [include the output with `@terminal`](https://code.claude.com/docs/en/vs-code-guide#add-context-to-a-prompt).
* **Attach Open File is off**: Claude can't list your tabs while the [Attach Open File setting](https://code.claude.com/docs/en/vs-code-guide.md#keep-your-selection-and-open-file-out-of-your-messages) is off
* **You use a third-party provider or turned off telemetry**: terminal and tab access is unavailable on Amazon Bedrock and in [other sessions that skip feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)
* **A process wrapper is set**: terminal and tab access is unavailable when you set the [`claudeProcessWrapper` extension setting](https://code.claude.com/docs/en/vs-code-settings#startup-settings)

## Fix keyboard shortcuts

A shortcut can fail when your operating system or Claude Code already uses its keys.

### Cmd+Esc does nothing on macOS

On macOS Tahoe and later, the system's Game Overlay uses `Cmd+Esc` by default, so VS Code doesn't receive it. To free the shortcut, go to **System Settings > Keyboard > Keyboard Shortcuts > Game Controllers** and uncheck **Game Overlay**.

Alternatively, rebind the VS Code extension to a different key: open the VS Code [Keyboard Shortcuts editor](https://code.visualstudio.com/docs/configure/keybindings) (`Cmd+K Cmd+S`), search for `Claude Code: Focus Input`, and assign a new binding. If the command appears more than once in the results, assign the same keybinding to each row.

### Ctrl+J adds a new line in the prompt box

To stop `Ctrl+J` from adding a line, [unbind the key](https://code.claude.com/docs/en/keybindings.md#unbind-default-shortcuts) in `~/.claude/keybindings.json`, then run **Developer: Reload Window** from the Command Palette. Requires VS Code extension version 2.1.309 or later. If you set the [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) variable, `keybindings.json` is in that directory.

If you already have the file, add the `"ctrl+j": null` line to the `bindings` object of the entry whose `context` field is `Chat`. If the file has no `Chat` entry, add one.

This example is a whole `keybindings.json` file that unbinds `Ctrl+J`:

```json theme={null}
{
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+j": null
      }
    }
  ]
}
```

If `Ctrl+J` still adds a line, run **Claude Code: Show Logs**. If the log includes `Ctrl+J in the chat input still inserts a newline`, fix the problem that message names.

## Dictation or the Cloud tab fails behind a TLS-inspecting proxy

If your network's proxy inspects TLS traffic, [voice dictation](https://code.claude.com/docs/en/voice-dictation.md) and the [**Cloud** tab](https://code.claude.com/docs/en/vs-code-guide.md#resume-cloud-sessions-from-claude-ai) can fail until Claude Code trusts the proxy's certificate. You see messages such as these:

* **Dictation**: `Dictation error: Couldn’t connect to the speech service`, or `Dictation error: WebSocket error:` on earlier versions. To confirm the cause, run **Claude Code: Show Logs** from the Command Palette. Check the newest `WebSocket error` line for a certificate error such as `unable to get local issuer certificate`.
* **Cloud tab**: `Couldn’t load cloud sessions`, `Cloud sessions could not be loaded`, or `Cloud sessions could not be read right now`. You might also see `Your organization's policy could not be checked`. Earlier versions show `Remote server is not connected`.
* **Extension log**, which **Claude Code: Show Logs** opens: `an authority that Claude Code does not trust`

To trust the certificate, follow these steps with VS Code extension version 2.1.307 or later:

**1. Get the certificate**

Ask your IT team for the proxy's root CA certificate as a PEM file.

**2. Point Claude Code at the certificate**

In the `env` block of `~/.claude/settings.json`, set the [`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/en/network-config#custom-ca-certificates) variable to the file's full path, without `~`. On Windows, double each backslash, as in `C:\\certs\\example-ca.pem`.

If your window is connected to WSL, an SSH host, or a dev container, put the certificate file and the setting on that system.

```json ~/.claude/settings.json theme={null}
{
  "env": {
    "NODE_EXTRA_CA_CERTS": "/etc/ssl/certs/example-ca.pem"
  }
}
```

**3. Try again**

Run **Developer: Reload Window**, then start a recording or open the [**Cloud** tab](https://code.claude.com/docs/en/vs-code-guide.md#resume-cloud-sessions-from-claude-ai). Click **Reconnect** if it appears.

If the error returns, run **Claude Code: Show Logs** and search for `NODE_EXTRA_CA_CERTS`. If Claude Code can't use the certificate file, the matching line gives the reason.

## Math in a response shows as code instead of an equation

If a response shows LaTeX code such as `\frac{a}{b}` instead of an equation, check that the VS Code extension is version 2.1.301 or later. Then ask Claude to send the formula again by itself as a `$$` block.

## VS Code extension returns after an uninstall

The [Claude Code CLI](https://code.claude.com/docs/en/vs-code-settings.md#run-cli-in-vs-code) reinstalls the VS Code extension when you run `/ide` from an external terminal while VS Code is running. Before v2.1.318, starting `claude` in the integrated terminal also reinstalled it.

To stop the CLI from reinstalling the extension, set the [`autoInstallIdeExtension`](https://code.claude.com/docs/en/settings-reference#autoinstallideextension) key to `false` in `~/.claude.json`, then [uninstall the extension](https://code.claude.com/docs/en/vs-code-settings.md#uninstall-the-extension) again.

## Remove data after you uninstall the VS Code extension

Uninstalling the extension leaves Claude Code's data on your computer, including:

* Sessions in `~/.claude/projects`, which the CLI also reads. To delete one project's sessions and related local data, run [`claude purge`](https://code.claude.com/docs/en/claude-directory#clear-local-data), which needs the [standalone CLI](https://code.claude.com/docs/en/setup.md).
* Settings in `~/.claude/settings.json`, which the CLI also reads. To remove a setting, delete its key from that file.
* `claudeCode.*` settings in your VS Code user settings. To remove them, run **Preferences: Open User Settings (JSON)** from the Command Palette and delete the `claudeCode.*` lines.
* Your saved [login](https://code.claude.com/docs/en/authentication.md#credential-management), which the CLI also uses. To remove it, type `/logout` in the prompt box before you uninstall, or run `claude auth logout` from the standalone CLI at any time. When you log out, you also lose saved MCP server logins and plugin secrets.

To remove your [bookmarks](https://code.claude.com/docs/en/vs-code-guide.md#work-with-responses) and each session's saved permission mode, delete the extension's storage directory for your platform.

These commands delete the directory for a local VS Code window:

> [tab] macOS
>
> ```bash theme={null}
> rm -rf ~/Library/"Application Support"/Code/User/globalStorage/anthropic.claude-code
> ```

> [tab] Linux
>
> ```bash theme={null}
> rm -rf ~/.config/Code/User/globalStorage/anthropic.claude-code
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Remove-Item -Recurse -Force "$env:APPDATA\Code\User\globalStorage\anthropic.claude-code"
> ```

## Report a problem

To report a bug, click `/` in the prompt box and click **Report a problem** in the [command menu](https://code.claude.com/docs/en/vs-code-settings.md#command-menu). You can also type `/bug` or `/feedback` with an optional description that prefills the report. When you submit the report and you're signed in to Anthropic on a first-party connection, Claude Code sends it to Anthropic. Requires Claude Code v2.1.229 or later.

On a third-party provider, or without Anthropic credentials, nothing is sent. The report dialog says so before you write. Submitting saves the report as a [local archive under `~/.claude/feedback-bundles/`](https://code.claude.com/docs/en/data-usage#telemetry-services) with known API key and token patterns redacted. Saving the report on your computer requires Claude Code v2.1.284 or later. Send the archive to your Anthropic account representative or attach it to a support request.

### Feedback is turned off

If your organization's policy turns product feedback off, **Report a problem** doesn't appear in the [command menu](https://code.claude.com/docs/en/vs-code-settings.md#command-menu). The `/bug` and `/feedback` commands show a `Feedback is turned off by your organization's policy or this environment's settings.` notice instead of opening the report. With Claude Code v2.1.284 or later, if you set the `DISABLE_FEEDBACK_COMMAND` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` environment variable, feedback is also turned off and opening the report shows that notice instead.

## Related resources

* [Troubleshoot installation and login](https://code.claude.com/docs/en/troubleshoot-install.md): install and sign-in errors
* [Error reference](https://code.claude.com/docs/en/errors.md): other error messages
* [GitHub issues](https://github.com/anthropics/claude-code/issues): search for or file a bug
