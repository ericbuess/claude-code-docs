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

# VS Code extension settings and shortcuts

> Reference for Claude Code VS Code extension settings, commands, and shortcuts, plus using the CLI with VS Code and uninstalling.

This page covers the settings, commands, and keyboard shortcuts for the [VS Code extension](https://code.claude.com/docs/en/vs-code.md), and how to use it with the Claude Code CLI. To open the extension's settings, press `Cmd+,` (Mac) or `Ctrl+,` (Windows/Linux) in VS Code and search for "Claude Code".

Permission rules, hooks, and environment variables are [Claude Code settings](https://code.claude.com/docs/en/settings.md) that the extension shares with the CLI. Set them in `~/.claude/settings.json`, [share them with your team](https://code.claude.com/docs/en/settings.md#share-settings-with-your-team), or set them for an organization with [managed settings](https://code.claude.com/docs/en/managed-settings.md).

## Change common settings

You can change the VS Code extension's design, location, and font, and what it sends or suggests.

### Turn the New Look setting on or off

The **New Look** setting changes the design of the [chat panel](https://code.claude.com/docs/en/vs-code-guide.md#use-the-chat-panel) and the [sessions list](https://code.claude.com/docs/en/vs-code-guide.md#resume-past-conversations). It's on by default if you first installed the VS Code extension at version 2.1.339 or later in an up-to-date VS Code desktop app.

To check which design a window shows, type `/` in the [prompt box](https://code.claude.com/docs/en/vs-code-guide.md#use-the-prompt-box). If you see a **Turn off new look** entry, that window has New Look on.

To turn the setting on or off, follow these steps with version 2.1.333 or later of the VS Code extension:

**1. Open the New Look setting**

Open the [**New Look** setting](vscode://settings/claudeCode.newLook), or search VS Code's settings for `claudeCode.newLook`. Then select the **User** tab.

**2. Turn the setting on or off**

Check or uncheck the box. Before v2.1.335, select **On** (`true`) or **Off** (`false`) from the setting's dropdown.

**3. Reload the window**

Run **Developer: Reload Window** from the Command Palette in each open window. The chat panel and the sessions list then show the design you chose. If you checked the box and the design doesn't change, update VS Code and the extension, then reload again.

#### Controls that depend on the New Look setting

The following table shows common tasks whose controls differ with the **New Look** setting on and off:

| Task | Setting on | Setting off |
| :- | :- | :- |
| Open past conversations from a conversation's editor tab | **Session history** button | **Session history** button, or the [sessions list](https://code.claude.com/docs/en/vs-code-guide.md#resume-past-conversations) if the button is missing |
| Compact the conversation from the [context indicator](https://code.claude.com/docs/en/vs-code-guide.md#prompt-box-indicators) | Click the indicator, then click **Compact** | Click the indicator |
| Add a session to a [group](https://code.claude.com/docs/en/vs-code-guide.md#organize-sessions-into-groups) from the session's right-click menu | **Move to Group...** | **Add to group** or **New group from session** |
| Configure a plugin from its row in [`/plugins`](https://code.claude.com/docs/en/plugins/install#manage-plugins-in-vs-code) | **More actions > Configure options** | Gear icon |
| Uninstall a plugin from its row in `/plugins` | **More actions > Uninstall** | Trash icon |

### Choose where the chat panel opens

To choose where the chat panel opens, run one of these commands from the Command Palette:

* **Claude Code: Open in Side Bar**: keep it visible while you work
* **Claude Code: Open in New Tab**: open a new conversation as a tab beside your files

Claude Code then opens in that place by default.

When a conversation's tab opens in a new editor group, the VS Code extension locks that group, so files you open go to another group. To stop the extension from locking new groups, turn off the [`lockEditorGroups` setting](#appearance-settings). Groups that are already locked stay locked until you unlock them.

### Change the chat panel's font

To change the chat panel's font, search VS Code's settings for `chat font`. The chat font settings also style VS Code's built-in chat.

The following table shows what each font setting changes:

| Setting | Applies to |
| - | - |
| [`chat.fontSize`](vscode://settings/chat.fontSize) | Size of the conversation text and the prompt box, in pixels. Code blocks and tool output scale with it. Requires VS Code 1.104 or later |
| [`chat.fontFamily`](vscode://settings/chat.fontFamily) | Font of the conversation text and the prompt box. Requires VS Code 1.104 or later |
| [`chat.editor.fontSize`](vscode://settings/chat.editor.fontSize) | Size of diffs, in pixels. With the [**New Look** setting](#turn-the-new-look-on-or-off) on, a size you set here also applies to code blocks and tool output. Requires Claude Code v2.1.300 or later |
| [`chat.editor.fontFamily`](vscode://settings/chat.editor.fontFamily) | Font of code blocks and tool output |

### Keep selections in excluded or gitignored files out of your messages

By default, the VS Code extension adds the text you select to your message in the chat panel. For these files, it adds at most the file's path, not the selected text:

* Files inside your workspace that match your `files.exclude` or `search.exclude` settings
* Files git ignores, as long as VS Code's `search.useIgnoreFiles` setting and the extension's [`respectGitIgnore` setting](#extension-settings) are both on, which is the default

This filter covers the chat panel only. When you run the [Claude Code CLI](#run-cli-in-vs-code) in VS Code's integrated terminal, Claude can receive text you select in these files. To keep a file's contents from Claude there, add a [`Read` deny rule](https://code.claude.com/docs/en/permissions#read-and-edit).

### Use or turn off suggested prompts

After Claude replies, the chat panel can show a suggested next prompt as gray italic text in the empty prompt box. Each suggestion uses a [short background request](https://code.claude.com/docs/en/interactive-mode.md#prompt-suggestions) that counts toward your plan's usage limits or API costs.

To use a suggestion, press `Tab`, then send it. To turn suggestions off for new and reopened sessions, uncheck the [`promptSuggestions` setting](#appearance-settings). The setting requires Claude Code v2.1.326 or later.

## VS Code extension settings

To change a Claude Code extension setting, search VS Code's settings for its full name. Each full name starts with `claudeCode.`, as in `claudeCode.useTerminal`. The **Minimum version** columns on this page refer to the extension's version.

### Permission and context settings

These settings control when Claude asks for approval and how it works with your editor's files:

| Setting | Default | Description | Minimum version |
| :- | :- | :- | :- |
| `initialPermissionMode` | - | The [permission mode new conversations start in](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes): `default`, `plan`, `acceptEdits`, or `bypassPermissions`, which needs `allowDangerouslySkipPermissions` on. The `default` value and its alias `manual` select **Manual** mode | - |
| `allowDangerouslySkipPermissions` | `false` | Adds Bypass permissions to the mode selector. Use it only in sandboxes with no internet access. | - |
| `attachOpenFile` | `true` | Add the path of the file that is open in the editor to your messages. When off, the path is added only along with text you select | v2.1.271 |
| `attachSelection` | `true` | Add the text you select in the editor to your messages and show it in the prompt box. When off, you can still [add a selection as an @-mention](https://code.claude.com/docs/en/vs-code-guide.md#add-context-to-a-prompt) | v2.1.300 |
| `respectGitIgnore` | `true` | Exclude files that match `.gitignore` patterns from @-mention suggestions for workspace-relative paths and from [selection context in the chat panel](#selected-text-from-excluded-or-ignored-files) | - |
| `autosave` | `true` | Auto-save files before the Read, Edit, and Write tools run | - |
| `showFixActions` | `true` | Show **Fix with Claude Code** on editor errors, warnings, and failed tests. Selecting it puts a fix request in the prompt box | v2.1.331 |

On v2.1.225 or later, VS Code reads `initialPermissionMode` from your user settings and ignores workspace values. In a WSL, SSH, or dev container window, set it in VS Code's remote settings.

### Appearance settings

These settings control where Claude opens and what the chat panel shows:

| Setting | Default | Description | Minimum version |
| :- | :- | :- | :- |
| `newLook` | [Varies by install](#turn-the-new-look-on-or-off) | Switch the design of the chat panel and the sessions list. Requires a window reload | v2.1.333 |
| `useTerminal` | `false` | Launch Claude in terminal mode instead of the chat panel | - |
| `preferredLocation` | `panel` | Where Claude opens: `sidebar` or `panel` (editor tab) | - |
| `lockEditorGroups` | `true` | [Lock the editor groups Claude starts for its tabs](#choose-where-claude-lives), so files you open while a Claude tab is focused go to another group | v2.1.274 |
| `openSessionsInActiveGroup` | `false` | When no editor group has Claude tabs, use the active group for tabs you open from the sessions list | v2.1.335 |
| `focusView` | `false` | Hide tool calls, tool results, and thinking behind expandable rows. On v2.1.225 or later, Claude's latest to-do list stays visible | v2.1.221 |
| `scrollToBottomOnSend` | `true` | Scroll the conversation to the bottom when you send a message. When off, the conversation stays where you left it | v2.1.275 |
| `pinPrompt` | `true` | Keep your message pinned at the top while you scroll through Claude's reply | v2.1.330 |
| `showMessageTimestamps` | `true` | Show when each message was sent. With the [**New Look** setting](#turn-the-new-look-on-or-off) on, most timestamps appear on hover | v2.1.284 |
| `promptSuggestions` | `true` | Show a [suggested next prompt](#use-or-turn-off-suggested-prompts) in the prompt box after Claude replies | v2.1.326 |
| `contextUsageThreshold` | `50` | Show the context indicator when context usage exceeds this percentage | v2.1.330 |
| `spinnerVerbs` | `{"mode": "append", "verbs": []}` | Set the verbs the conversation spinner rotates through while a turn runs, with the same `mode` and `verbs` fields as the CLI's [`spinnerVerbs`](https://code.claude.com/docs/en/settings-reference#spinnerverbs). | - |
| `hideOnboarding` | `false` | Hide the onboarding checklist (graduation cap icon) | - |

### Keyboard and session settings

These settings control keyboard shortcuts, notifications, and what happens to idle or interrupted sessions:

| Setting | Default | Description | Minimum version |
| :- | :- | :- | :- |
| `useCtrlEnterToSend` | `false` | Use Ctrl/Cmd+Enter instead of Enter to send prompts | - |
| `escapeStopsClaude` | `true` | Stop Claude mid-turn with `Esc`. When off, click **Stop** instead. `Esc` still closes menus and declines permission requests and questions | v2.1.330 |
| `enableNewConversationShortcut` | `false` | Enable Cmd/Ctrl+N to start a new conversation | - |
| `enableReopenClosedSessionShortcut` | `true` | Use Cmd/Ctrl+Shift+T to [reopen the most recently closed Claude session tab](#vs-code-commands-and-shortcuts). | - |
| `archiveInactiveSessions` | `14` | [Archive a session automatically](https://code.claude.com/docs/en/vs-code-guide.md#archive-or-restore-a-session) after this many days without activity: `1`, `2`, `7`, or `14`. Set `0` to turn it off | v2.1.265 |
| `continueAfterReload` | `true` | After a window reload, Claude [continues the step that was interrupted](https://code.claude.com/docs/en/vs-code-guide.md#continue-conversations-after-a-reload) in the restored session | v2.1.274 |
| `systemNotifications` | `false` | Get a notification from your operating system when Claude finishes or needs your answer while you're in another window. Requires the [**New Look** setting](#turn-the-new-look-on-or-off) to be on | v2.1.354 |

### Startup settings

These settings control how the VS Code extension starts Claude Code:

| Setting | Default | Description |
| :- | :- | :- |
| `environmentVariables` | `[]` | Set environment variables for chat panel sessions, as a list of objects with `name` and `value` fields |
| `usePythonEnvironment` | `true` | Activate the workspace's Python environment when running Claude. Requires the Python extension. |
| `disableLoginPrompt` | `false` | Skip authentication prompts (for third-party provider setups) |
| `claudeProcessWrapper` | - | Executable used to launch the Claude process. The bundled binary path is passed as the first argument when present. Set this to a separately installed `claude` binary if the extension build doesn't include one for your platform. |

If you set the [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) variable in the `environmentVariables` setting, use an absolute path. The extension doesn't expand `~` and ignores a relative value.

#### Run your own Claude Code binary

To run your own `claude` binary in the chat panel when the VS Code extension bundles one, set `claudeProcessWrapper` to a binary from Claude Code v2.1.339 or later. Setting it also changes other behavior. For example, conversations can start in a different [permission mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes), and [terminal and tab access](https://code.claude.com/docs/en/vs-code-troubleshooting.md#troubleshoot-access-to-your-terminal-and-tabs) is unavailable.

An earlier binary reads the bundled binary path as a prompt and can fail with `unknown option` errors. To use an earlier binary on macOS or Linux, set `claudeProcessWrapper` to an executable shell script that drops its first argument and passes the rest to that binary.

## Use the prompt box's command menu

To run a command or change how Claude Code is set up, type `/` in the [prompt box](https://code.claude.com/docs/en/vs-code-guide.md#use-the-prompt-box) and select an entry from the command menu. Entries with a terminal icon open in VS Code's integrated terminal.

This table lists some of the entries that let you customize Claude Code, with the VS Code extension version each requires:

| Entry | What you can do | Minimum version |
| :- | :- | :- |
| **Slash commands** | Browse, filter, and run commands such as `/usage` or [`/remote-control`](https://code.claude.com/docs/en/remote-control) | v2.1.257 |
| `/skills` | Change a [skill's visibility](https://code.claude.com/docs/en/skills.md#override-skill-visibility-from-settings) | v2.1.280 |
| **Instructions** | Open or create the [CLAUDE.md files](https://code.claude.com/docs/en/memory.md#claude-md-files) Claude reads | v2.1.274 |
| **Memory** | Turn [auto memory](https://code.claude.com/docs/en/memory.md#auto-memory) on or off. While it's on, read, edit, or delete saved memories | v2.1.274, or v2.1.275 to read, edit, or delete |
| **Output styles** | Pick an [output style](https://code.claude.com/docs/en/output-styles.md) or build a custom one | v2.1.257, or v2.1.261 to build |
| **Permissions** | View the session's Allow, Ask, and Deny [permission rules](https://code.claude.com/docs/en/permissions.md). Add or remove rules in your user, project, or local settings. You can't edit rules from other sources, such as managed settings or approvals made for this session only | v2.1.269 |
| **Hooks** | View the session's [hooks](https://code.claude.com/docs/en/hooks.md) by event. Add, edit, or remove hooks saved in your user, project, and local settings files. You can't edit hooks from other sources, such as managed settings or plugins | v2.1.269 |
| **Sandbox** | See whether Claude's Bash commands run [sandboxed](https://code.claude.com/docs/en/sandboxing.md), switch the sandbox mode, and add [excluded commands](https://code.claude.com/docs/en/settings-reference.md#sandbox-excludedcommands) | v2.1.280 |
| **Enable Remote Control for all sessions** | [Connect sessions to Remote Control automatically](https://code.claude.com/docs/en/remote-control.md#enable-remote-control-for-all-sessions). The change also applies to sessions already open in VS Code, and turning it off disconnects them | v2.1.203, or v2.1.261 for sessions in your other VS Code windows |

## VS Code commands and shortcuts

These tables list common commands, their keyboard shortcuts, and the VS Code extension version each requires. To run most commands by name, open the Command Palette with `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux), then type "Claude Code". If a shortcut requires Claude to be focused, run the **Focus Input** command from the editor to move focus to the [prompt box](https://code.claude.com/docs/en/vs-code-guide.md#use-the-prompt-box) before you press the shortcut.

### Commands to open and navigate Claude Code

These commands open Claude Code, move your focus, or change the view:

| Command | Shortcut | Description | Minimum version |
| :- | :- | :- | :- |
| Focus Input | `Cmd+Esc` (Mac) / `Alt+Y` (Windows) / `Ctrl+Esc` (Linux) | Toggle focus between editor and Claude | - |
| Open in New Tab | `Cmd+Shift+Esc` (Mac) / `Shift+Alt+Y` (Windows) / `Ctrl+Shift+Esc` (Linux) | Open a new conversation as an editor tab | - |
| Open in New Window | - | Open a new conversation in a separate window | - |
| Open in Side Bar | - | Open Claude in the sidebar. To prefill a new conversation on Claude Code v2.1.330 or later, bind a key to `claude-vscode.sidebar.open` with `"args": { "prompt": "Review this file" }` | - |
| Open in Terminal | - | Open Claude in [terminal mode](#switch-to-terminal-mode) | - |
| Focus Last Message | - | Move keyboard focus to the chat panel's newest message or a waiting permission prompt | v2.1.268 |
| Go to Previous Prompt, Go to Next Prompt | `Cmd+Option+Up`, `Cmd+Option+Down` (Mac) / `Ctrl+Alt+Up`, `Ctrl+Alt+Down` (Windows/Linux) | Scroll the conversation to your previous or next prompt. The shortcuts require Claude to be focused. Requires Claude Code v2.1.339 or later with the [**New Look** setting](#turn-the-new-look-on-or-off) on | v2.1.339 |
| Toggle Focus View | `Ctrl+Option+F` (Mac) / `Ctrl+Alt+F` (Windows/Linux) | Hide or show tool activity in the conversation. The shortcut requires a visible chat panel | v2.1.221 |

On Windows, `Alt+Y` and `Shift+Alt+Y` require extension version 2.1.335 or later. If your VS Code window on Windows is connected to WSL, an SSH host, or a dev container, use `Alt+Y` and `Shift+Alt+Y` there too.

### Commands for prompts and edits

These commands add to your prompt or act on Claude's edits:

| Command | Shortcut | Description | Minimum version |
| :- | :- | :- | :- |
| Insert @-Mention Reference | `Option+K` (Mac) / `Alt+K` (Windows/Linux) | Insert a reference to the current file and selection (requires editor to be focused) | - |
| Add Cell to Chat | - | Add a notebook cell, its text output or error, and an @-mention of the notebook to the prompt box | v2.1.331 |
| Resolve Merge Conflicts | - | Put a conflict-resolution request in the prompt box. Click this command's button in a conflicted file's **Editor Toolbar** or on Source Control's **Merge Changes** | v2.1.331 |
| `claude-vscode.toggleDictation` | `Cmd+D` (Mac) / `Ctrl+D` (Windows/Linux) | Start or stop [voice dictation](https://code.claude.com/docs/en/voice-dictation.md). The shortcut requires Claude to be focused. This command isn't in the Command Palette | - |
| Accept Change at Cursor | - | Accept the change at the cursor while [reviewing a proposed edit](https://code.claude.com/docs/en/vs-code-guide.md#review-a-proposed-edit) one change at a time | v2.1.275 |
| Reject Change at Cursor | - | Revert the change at the cursor while reviewing a proposed edit one change at a time | v2.1.275 |
| Review Session Changes | - | Open a read-only diff tab of the files Claude edited in this session. The tab omits some files, such as those changed only by shell commands. Not available in [terminal mode](#switch-to-terminal-mode). Requires Claude Code v2.1.334 or later | v2.1.334 |

### Commands for sessions, logs, and sign-out

These commands manage your sessions and the VS Code extension:

| Command | Shortcut | Description | Minimum version |
| :- | :- | :- | :- |
| New Session | `Cmd+N` (Mac) / `Ctrl+N` (Windows/Linux) | Start a new conversation. Requires Claude to be focused and `enableNewConversationShortcut` set to `true` | - |
| Reopen Closed Session | `Cmd+Shift+T` (Mac) / `Ctrl+Shift+T` (Windows/Linux) | Reopen the Claude session tab you last closed. If the last tab you closed was a file, the shortcut reopens that file | - |
| Next Session, Previous Session | - | Switch to the session below or above the current session in [Session history](https://code.claude.com/docs/en/vs-code-guide.md#resume-past-conversations). Requires Claude Code v2.1.339 or later with the [**New Look** setting](#turn-the-new-look-on-or-off) on | v2.1.339 |
| Rename Session Tab | - | Rename the session in the active Claude tab | v2.1.257 |
| Add Session Tab to Group | - | Add the session in the active Claude tab to a [session group](https://code.claude.com/docs/en/vs-code-guide.md#organize-sessions-into-groups) you pick or create | v2.1.257 |
| Mark Session as Unread | - | Mark the session in the active Claude tab as unread in the sessions list | v2.1.257 |
| Show Logs | - | View extension debug logs | - |
| Logout | - | Sign out of your Anthropic account | - |

## Use a screen reader

The chat panel works with screen readers without any setup, on VS Code extension version 2.1.236 or later. For the terminal interface, turn on the Claude Code CLI's separate [screen reader mode](https://code.claude.com/docs/en/accessibility.md).

Your screen reader announces these events in the chat panel:

* **Replies**: each reply once it's complete, with code blocks summarized as a line count
* **Requests**: permission prompts, questions from Claude, and plans ready for your review
* **Status changes**: for example, when Claude starts working, is ready for input, or queues your message
* **Errors and consent prompts**: errors in the conversation, the [usage-credits consent prompt](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits), and the [flagged-request prompt](https://code.claude.com/docs/en/model-config.md#ask-before-switching)

### Move through a conversation with a screen reader

You can move through the conversation in these ways:

* **Jump between turns**: use heading navigation. Each prompt and its reply has a hidden heading labeled with the prompt that started it.
* **Read at your own pace**: press `Tab` until focus reaches the conversation.
* **Go to the newest message or a waiting permission prompt**: run **Claude Code: Focus Last Message** from the Command Palette.

### Use the keyboard to change where an approval is saved

Some permission prompt options save your approval, and the option's label says where, such as "all projects" or "this session". To change that from the keyboard, focus the option and press the `Left` or `Right` arrow key. Requires Claude Code v2.1.268 or later.

## Connect the Claude Code CLI, scripts, and links to VS Code

You can connect the Claude Code CLI to VS Code or open a conversation from a script or link.

### VS Code extension vs. Claude Code CLI

Claude Code also comes as a command-line interface (CLI) that you run in a terminal. The VS Code extension and the CLI share your conversation history and [Claude Code settings](https://code.claude.com/docs/en/settings.md), so you can start a task in one and continue it in the other.

Some [commands](https://code.claude.com/docs/en/commands.md) and the [`!` shell shortcut](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix) are available only in the CLI. To use them, [run the CLI in VS Code's terminal](#run-cli-in-vs-code).

### Run the Claude Code CLI with VS Code

The VS Code extension's copy of Claude Code is for the chat panel and doesn't add the `claude` command to your terminal. To run `claude` in any terminal, including VS Code's, install the [standalone CLI](https://code.claude.com/docs/en/setup.md). If your shell still can't find the command, [verify your PATH](https://code.claude.com/docs/en/troubleshoot-install.md#verify-your-path).

When the CLI is connected to the extension, diffs open in the editor and Claude can read VS Code's errors and warnings. How you connect depends on the terminal:

* **VS Code's integrated terminal**: with the extension installed, open the terminal with `` Ctrl+` ``, and run `claude`. The CLI connects automatically.
* **An external terminal**: run `claude` in the folder that's open in VS Code, type `/ide`, and select VS Code.

If you type `/ide` and see `No available IDEs detected`, check that the extension is installed and that the folder where you ran `claude` is open in VS Code.

#### Continue a chat panel conversation in the CLI

To continue a [chat panel](https://code.claude.com/docs/en/vs-code-guide.md#use-the-chat-panel) conversation in the CLI, run `claude --resume` in the folder where you started the conversation, then select the conversation.

#### Switch to terminal mode

You can have the [Claude icon](https://code.claude.com/docs/en/vs-code.md#get-started) in the editor open the CLI instead of the chat panel. To set this up, open the [**Use Terminal** setting](vscode://settings/claudeCode.useTerminal), or search VS Code's settings for `claudeCode.useTerminal`, and check the box. Requires the [standalone CLI](https://code.claude.com/docs/en/setup.md).

### How the Claude Code CLI connects to VS Code

The CLI connects to VS Code through a local [MCP](https://code.claude.com/docs/en/mcp.md) server named `ide`, which the VS Code extension runs. You don't configure it, so it's hidden from `/mcp`. To review it, see [what the CLI sends](#editor-context-the-cli-sends) and [how the connection is secured](#ide-server-connection-security). If your organization allowlists MCP tools with a [`PreToolUse` hook](https://code.claude.com/docs/en/hooks#pretooluse), account for [this server's tools](#ide-server-tools) in the hook.

#### Editor context the CLI sends

While the CLI is connected, it sends your editor selection and the active file's path with each prompt. The CLI's transcript shows `⧉ Selected N lines from <file>` when a selection is included. You can limit what it sends:

* **All files**: turn off both the [**Attach Selection** and **Attach Open File** settings](https://code.claude.com/docs/en/vs-code-guide.md#keep-your-selection-and-open-file-out-of-your-messages).
* **Sensitive files**: to exclude a sensitive file such as `.env`, add a [`Read` deny rule](https://code.claude.com/docs/en/permissions#read-and-edit) for its path. A matching deny rule prevents both the selected text and the open-file notice for that file from reaching Claude.

#### Connection security for the IDE MCP server

**Transport and authentication.** The server binds to `127.0.0.1` on a random port in the range 10000–65535, and the port is not configurable. The transport and the auth token work as follows:

* **Transport**: unencrypted `ws://`. Because the socket is loopback-only, any process that could capture the traffic can also read the token from the lock file, so TLS would not add protection.
* **Auth token**: each extension activation generates a fresh random auth token and writes it to a lock file at `~/.claude/ide/<port>.lock`. The CLI must present the token as the `X-Claude-Code-Ide-Authorization` header to connect.
* **Lock file permissions**: on macOS and Linux, the lock file has `0600` permissions, so only the user running VS Code can read it. If you start VS Code with `CLAUDE_CONFIG_DIR` in its environment, the lock file is written to `$CLAUDE_CONFIG_DIR/ide/` instead.

#### Tools on the IDE MCP server

**Tools exposed to the model.** Only two of the server's tools are visible to the model. The CLI filters out the rest before the tool list reaches Claude.

| Tool name (as seen by hooks) | What it does | Read-only |
| - | - | - |
| `mcp__ide__getDiagnostics` | Returns language-server diagnostics: the errors and warnings in VS Code's Problems panel. Optionally scoped to one file. | Yes |
| `mcp__ide__executeCode` | Runs Python code in the active Jupyter notebook's kernel. You [confirm each run](#confirm-notebook-cell-runs). | No |

The `mcp__ide__executeCode` tool needs an active notebook, a Python kernel, and the Jupyter extension, `ms-toolsai.jupyter`.

#### Match the VS Code diagnostics tools in hooks and permission rules

Claude reads VS Code's errors and warnings with a different tool in the CLI and in the chat panel. To cover both in a hook or permission rule, name `mcp__ide__getDiagnostics` for the CLI and `mcp__claude-vscode__getDiagnostics` for the chat panel. The chat panel's tool requires Claude Code v2.1.285 or later.

This `~/.claude/settings.json` example blocks both diagnostics tools with [deny rules](https://code.claude.com/docs/en/permissions.md#mcp):

```json theme={null}
{
  "permissions": {
    "deny": [
      "mcp__ide__getDiagnostics",
      "mcp__claude-vscode__getDiagnostics"
    ]
  }
}
```

#### Confirm Jupyter notebook cell runs

**Jupyter execution always asks first.** `mcp__ide__executeCode` can't run anything silently. Each call goes through these steps:

1. The code appears as a new cell at the end of the active notebook.
2. A Quick Pick menu asks you to select **Execute** or **Cancel**. If you cancel or press `Esc`, nothing runs.

The Quick Pick confirmation is separate from `PreToolUse` hooks. An allowlist entry for `mcp__ide__executeCode` lets Claude *propose* running a cell; the Quick Pick inside VS Code is what lets it *actually* run.

### Open a Claude Code tab from other tools

To open a Claude Code tab from a shell alias or script, open the URL `vscode://anthropic.claude-code/open`. The tab opens in the focused VS Code window, and VS Code starts first if it isn't running.

These commands open the URL from your shell:

> [tab] macOS
>
> ```bash theme={null}
> open "vscode://anthropic.claude-code/open"
> ```

> [tab] Linux
>
> ```bash theme={null}
> xdg-open "vscode://anthropic.claude-code/open"
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Start-Process "vscode://anthropic.claude-code/open"
> ```

> [tab] Windows CMD
>
> ```cmd theme={null}
> start "" "vscode://anthropic.claude-code/open"
> ```

The URL takes two optional query parameters:

| Parameter | Description |
| - | - |
| `prompt` | Text to pre-fill in the prompt box. Must be URL-encoded. The prompt is pre-filled but not submitted automatically. |
| `session` | [ID of a session](https://code.claude.com/docs/en/headless.md#continue-conversations) to resume, from the folder open in VS Code. If the session isn't found, a fresh conversation starts. |

For example, this URL opens a tab with "review my changes" in the prompt box:

```text theme={null}
vscode://anthropic.claude-code/open?prompt=review%20my%20changes
```

### Share a plugin install link

To send someone straight to installing a specific [plugin](https://code.claude.com/docs/en/plugins/overview.md), give them the VS Code extension's `install-plugin` URL. Opening it launches or focuses VS Code, opens the chat panel, and opens the plugins dialog on that plugin's scope choice. Nothing installs until the person picks a scope. If the plugin's marketplace isn't configured in their Claude Code yet, the dialog first asks them to add it.

This example links to the `code-review` plugin in Anthropic's official marketplace. Replace the `plugin` and `marketplace` values with your plugin's:

```text theme={null}
vscode://anthropic.claude-code/install-plugin?plugin=code-review&marketplace=anthropics/claude-plugins-official
```

The `install-plugin` URL takes these query parameters:

| Parameter | Description |
| - | - |
| `plugin` | The plugin's name as its marketplace lists it. Required. |
| `marketplace` | The marketplace's [source](https://code.claude.com/docs/en/plugins/install.md#add-a-marketplace): a GitHub `owner/repo`, an `https://` URL, or a git SSH address such as `git@github.com:owner/repo.git`. Defaults to `anthropics/claude-plugins-official` when omitted. |

If a link fails with `Invalid plugin installation URL`, check that you set the `marketplace` parameter to the marketplace's source, because the marketplace's name isn't accepted. To pin a marketplace outside the `anthropics` GitHub organization to a branch or tag, add `%23` and the branch or tag name to the end of the `marketplace` value.

On GitHub, put the URL in a code block, because [the link renders as plain text](https://code.claude.com/docs/en/deep-links.md#the-link-renders-as-plain-text-instead-of-being-clickable) there.

## Disable or uninstall the VS Code extension

To turn the Claude Code extension off or remove it, open VS Code's Extensions view, select **Claude Code**, and choose an action:

* **Disable**: turn the extension off and keep it installed. To turn it off for the current workspace, select **Disable (Workspace)** from the **Disable** button's dropdown.
* **Uninstall**: remove the extension. Afterward, you can [remove the data it leaves](https://code.claude.com/docs/en/vs-code-troubleshooting.md#remove-leftover-data) and [keep the Claude Code CLI from reinstalling it](https://code.claude.com/docs/en/vs-code-troubleshooting.md#an-uninstalled-extension-comes-back).

## Related resources

* [CLI reference](https://code.claude.com/docs/en/cli-reference.md): commands and flags for `claude`
* [Launch sessions from links](https://code.claude.com/docs/en/deep-links.md): open a terminal session from a `claude-cli://` link
