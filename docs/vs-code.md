> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Use Claude Code in VS Code

> Install and configure the Claude Code extension for VS Code. Get AI coding assistance with inline diffs, @-mentions, plan review, and keyboard shortcuts.

![VS Code editor with the Claude Code extension panel open on the right side, showing a conversation with Claude](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-extension-interface.jpg?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=fdfd3aa45138ec91397478cf79199b35)

The VS Code extension provides a native graphical interface for Claude Code, integrated directly into your IDE. This is the recommended way to use Claude Code in VS Code.

With the extension, you can:

* Review and edit Claude's plans before accepting them
* Auto-accept edits as they're made
* @-mention files with specific line ranges from your selection
* Access conversation history
* Open multiple conversations in separate tabs or windows

## Prerequisites

Before installing, make sure you have:

* VS Code 1.94.0 or later
* An Anthropic account: any paid Claude subscription (Pro, Max, Ultra, Team, or Enterprise) or a Claude Console account works, and no API key is required. You'll [sign in](https://code.claude.com/docs/en/authentication.md#log-in-to-claude-code) with this account when you first open the extension. For a provider like Amazon Bedrock or Google Cloud's Agent Platform, see [Use third-party providers](#use-third-party-providers). For a Claude apps gateway, see [Sign in to a Claude apps gateway](#sign-in-to-a-claude-apps-gateway).

> [!TIP]
>
> The extension bundles its own copy of the CLI (command-line interface) for the chat panel. To run `claude` in VS Code's integrated terminal, you also need the [standalone CLI install](https://code.claude.com/docs/en/setup.md). See [VS Code extension vs. Claude Code CLI](#vs-code-extension-vs-claude-code-cli) for details.

## Install the extension

Click the link for your IDE to install directly:

* [Install for VS Code](vscode:extension/anthropic.claude-code)
* [Install for Cursor](cursor:extension/anthropic.claude-code)

Or in VS Code, press `Cmd+Shift+X` (Mac) or `Ctrl+Shift+X` (Windows/Linux) to open the Extensions view, search for "Claude Code", and click **Install**.

> [!NOTE]
>
> Extension marketplaces are third-party software, which Anthropic doesn't endorse, maintain, or audit. Anthropic submits extensions for publication to the Visual Studio Marketplace and Open VSX Registry.

The extension's version number is the Claude Code version it bundles. For example, a feature that requires Claude Code v2.1.286 or later needs version 2.1.286 or later of the extension, which the Extensions view shows.

Claude Code also runs in other editors and containers:

* **Other VS Code forks**: the extension also installs in forks like Devin Desktop or Kiro. Search for "Claude Code" in the editor's Extensions view, or install from the [Open VSX Registry](https://open-vsx.org/extension/Anthropic/claude-code).
* **Editors that can't install the extension**: [install the CLI](https://code.claude.com/docs/en/quickstart.md) and run `claude` in the editor's integrated terminal instead. The CLI works in any terminal.
* **Dev containers**: to run Claude Code inside a dev container, see [Development containers](https://code.claude.com/docs/en/devcontainer.md).

> [!NOTE]
>
> If the extension doesn't appear after installation, restart VS Code or run "Developer: Reload Window" from the Command Palette.

## Get started

To start your first conversation with Claude in VS Code, follow these steps:

**1. Open the Claude Code panel**

Open a file, then click the Spark icon in the **Editor Toolbar** at the top-right corner of the editor.

![VS Code editor showing the Spark icon in the Editor Toolbar](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-editor-icon.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=ba48a59d51bace601160154f5ad9c43f)

**2. Sign in**

Choose a sign-in method on the screen that appears, then complete authorization in your browser.

To use your Console account [without creating an API key](https://code.claude.com/docs/en/authentication.md#sign-in-without-an-api-key), select the **Anthropic Console (no API key)** button if the screen offers it. Requires Claude Code v2.1.324 or later.

**3. Send a prompt**

Select any code you want to ask about, and Claude sees it automatically. Then type a question or task in the prompt box and press `Enter`.

This example asks about two selected lines, with an [@-mention](#automatic-context-from-your-selection-and-open-file) of them in the prompt:

![VS Code editor with lines 2-3 selected in a Python file, and the Claude Code panel showing a question about those lines with an @-mention reference](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-send-prompt.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=410d911568fce446c3efffbbbbd4ca4b)

**4. Review changes**

Check the [permission mode](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in) shown at the bottom of the prompt box:

* **Auto or Accept edits**: Claude edits [most files](https://code.claude.com/docs/en/permission-modes.md#protected-paths) in your workspace without asking.
* **Manual**: Claude shows a [diff of the proposed edit](#review-a-proposed-edit) and asks for permission. Accept it, reject it, or tell Claude what to do instead.

  ![VS Code showing a diff of Claude's proposed changes with a permission prompt asking whether to make the edit](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-edits.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=70102e023e5eff2f5279574f9d18f2fc)

For a guided tour of the basics, run **Claude Code: Open Walkthrough** from the Command Palette. If the panel shows a **Learn Claude Code** checklist, click **Show me** on an item to try it. To bring back a checklist you dismissed, uncheck **Hide Onboarding** in VS Code settings under **Extensions > Claude Code**.

For ideas on what to ask Claude, see [Common workflows](https://code.claude.com/docs/en/common-workflows.md).

### Other ways to open Claude Code

You can also open Claude Code from these places in VS Code, with or without a file open:

* **Activity Bar**: click the Spark icon in the left sidebar to open the sessions list. Click any session to open it in your [preferred location](#extension-settings), or start a new one.
* **Command Palette**: press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux), type "Claude Code", and select an option like **Open in New Tab**.
* **Status Bar**: click **Claude Code** in the bottom-right corner of the window.

![VS Code window with a Python file open, and Claude Code near the right end of the Status Bar at the bottom](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-status-bar.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=5ded3bac4d28ab565abafedfa08d7189)

### Review a proposed edit

When Claude asks for permission to edit a file, you can change the edit or reject parts of it in the diff before you accept it:

* **Edit the proposed content**: type in the diff view. When you accept the edit, Claude is told that you modified the content.
* **Review one change at a time**: use the **Accept this change** and **Reject this change** buttons under a change in the diff. Rejecting a change reverts it in the proposed content, and accepting marks it as reviewed. Requires Claude Code v2.1.275 or later.

The per-change actions are also in the editor's context menu and the Command Palette, as **Claude Code: Accept Change at Cursor** and **Claude Code: Reject Change at Cursor**. A diff with more than 100 changes opens without the per-change buttons.

To finish the review, select **Yes** in the permission prompt to apply the edit with your changes, or **No** to reject the whole edit.

## Use the prompt box

The prompt box supports several features:

* **Permission modes**: click the mode indicator at the bottom of the prompt box to switch permission modes. With Claude Code v2.1.283 or later, Auto is the built-in starting permission mode, and on earlier versions only on Pro, Max, Ultra, and Team plans. See [how the extension chooses the starting permission mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes) for what changes that, and every permission mode the indicator offers.
  * **Auto**: a classifier reviews most actions instead of asking you. See [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) for what it reviews and blocks.
  * **Manual**: Claude asks permission before file edits and most shell commands.
  * **Plan**: Claude describes what it will do and waits for approval before making changes. VS Code automatically opens the plan as a full Markdown document where you can add inline comments to give feedback before Claude begins.

    You can also type `/plan` in the prompt box. Requires Claude Code v2.1.280 or later.

    * `/plan`: switches to plan mode. If you're already in plan mode, shows the current plan instead.
    * `/plan` with a task, such as `/plan fix the auth bug`: switches to plan mode and starts planning that task.
    * `/plan open`: when you're already in plan mode, opens the plan file in the editor.
  * **Accept edits**: Claude edits [most files](https://code.claude.com/docs/en/permission-modes.md#protected-paths) in your workspace without asking.
* **Model**: select **Switch model** from the command menu to change the model mid-session. You can also click the model name at the bottom of the prompt box to open the same picker. With Claude Code v2.1.284 or later, typing `/model` on its own in the prompt box opens the picker too.

  When the current model supports [effort levels](https://code.claude.com/docs/en/model-config.md#adjust-effort-level), the picker also shows an **Effort** row and the model name button shows the selected level. When you pick a level other than `max`, Claude Code saves it for the current model as your default, under [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) in your user settings; `max` applies to the current session only. The model name button and the **Effort** row require Claude Code v2.1.257 or later.

  When [dynamic workflows](https://code.claude.com/docs/en/workflows.md) are enabled and the current model supports it, an **Ultracode** switch appears under the **Effort** row. Turn it on to have Claude plan a [workflow](https://code.claude.com/docs/en/workflows.md#let-claude-decide-with-ultracode) for each substantive task in this session, at the selected effort level. While it's on, the model name button shows `· Ultracode` after the level. The switch requires Claude Code v2.1.284 or later.
* **Command menu**: click `/` or type `/` to open the command menu. Options include attaching files and switching models.

  The Customize section includes entries such as MCP servers, commands, output styles, hooks, memory, instructions, permissions, and plugins. Items with a terminal icon open in the integrated terminal.

  * To browse commands such as `/usage` or [`/remote-control`](https://code.claude.com/docs/en/remote-control), select **Slash commands** in the Customize section. A dialog lists them with a filter box. Pick one to run it. Typing `/` in the prompt box still suggests commands inline. Requires Claude Code v2.1.257 or later.

    Typing `/skills` also opens this dialog. Each [skill](https://code.claude.com/docs/en/skills.md) row shows its [visibility](https://code.claude.com/docs/en/skills.md#override-skill-visibility-from-settings), such as **On** or **Name only**. Click the visibility to change it, except on rows marked **locked**, such as plugin skills. The `/skills` shortcut and the visibility controls require Claude Code v2.1.280 or later.
  * Select **Output styles** in the Customize section to pick an [output style](https://code.claude.com/docs/en/output-styles.md), including your custom styles. Requires Claude Code v2.1.257 or later.

    To create a custom style instead, select **Build a custom style** from the **Output styles** menu. Claude Code writes the [style file](https://code.claude.com/docs/en/output-styles.md#create-a-custom-output-style) for you at the project or user level. Requires Claude Code v2.1.261 or later.
  * Select **Hooks** in the Customize section to view the [hooks](https://code.claude.com/docs/en/hooks.md) loaded in the session, grouped by event. You can add, edit, or remove hooks saved in your user, project, and local settings files. Hooks from other sources, such as managed settings or plugins, are read-only. Requires Claude Code v2.1.269 or later.
  * Select **Permissions** in the Customize section to view the session's [permission rules](https://code.claude.com/docs/en/permissions.md), grouped into Allow, Ask, and Deny. You can add rules to your user, project, or local settings and remove rules saved there. Rules from other sources, such as managed settings or approvals made for this session only, are read-only. Requires Claude Code v2.1.269 or later.
  * Select **Memory** in the Customize section to turn [auto memory](https://code.claude.com/docs/en/memory.md#auto-memory) on or off. While it's on, you can also browse the memories Claude has saved and reveal the folders that store them in your file manager. Requires Claude Code v2.1.274 or later.

    Click a saved memory to read it in the dialog, where you can edit the text, delete the memory, or open its file in the editor. Viewing, editing, and deleting a memory in the dialog require Claude Code v2.1.275 or later.
  * Select **Instructions** in the Customize section to edit the [CLAUDE.md files](https://code.claude.com/docs/en/memory.md#claude-md-files) Claude reads. Pick a file to open it in the editor. If the file doesn't exist yet, Claude Code creates it first. Requires Claude Code v2.1.274 or later.
  * Select **Status** in the command menu, or type `/status`, to check the session's Claude Code version, account, model, and MCP server details. Requires Claude Code v2.1.280 or later.
  * Select **Sandbox** in the Customize section, or type `/sandbox`, to see whether Claude's Bash commands run [sandboxed](https://code.claude.com/docs/en/sandboxing.md). You can switch the sandbox mode and add [excluded commands](https://code.claude.com/docs/en/settings-reference.md#sandbox-excludedcommands) there. Requires Claude Code v2.1.280 or later.
  * Select **Claude in Chrome** in the command menu, or type `/chrome`, to check and manage the [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) connection. Both require signing in with a claude.ai account. Requires Claude Code v2.1.280 or later.
  * Select **Export session** in the command menu, or type `/export`, to copy the conversation as plain text or save it to a file. Add a file name, such as `/export notes.txt`, to skip the dialog and choose where to save the file. Requires Claude Code v2.1.280 or later.
  * The Settings section includes **Enable Remote Control for all sessions**, which sets [`remoteControlAtStartup`](https://code.claude.com/docs/en/settings-reference#remotecontrolatstartup) to control whether [new interactive sessions connect to Remote Control automatically](https://code.claude.com/docs/en/remote-control.md#enable-remote-control-for-all-sessions). Requires Claude Code v2.1.203 or later.

    When you turn the toggle on or off in a VS Code window, the change isn't limited to sessions you start afterwards. It also applies to the sessions already open in that VS Code window. If you turn it off, the open sessions disconnect. With Claude Code v2.1.261 or later, the change also reaches sessions open in your other VS Code windows.
  * The Settings section also includes **Focus view**, which hides tool calls, tool results, and thinking behind expandable rows, leaving your prompts and Claude's responses. Toggle it there, with `Ctrl+Option+F` (Mac) / `Ctrl+Alt+F` (Windows/Linux), or from the Command Palette with **Claude Code: Toggle Focus View**. The change applies to every open session and persists across sessions. Requires Claude Code v2.1.221 or later.

    Claude's latest to-do list stays visible, and so does the text a pending question from Claude is asking about; this requires Claude Code v2.1.225 or later. While Claude runs [subagents](https://code.claude.com/docs/en/sub-agents.md), live progress rows with their latest activity appear under the tool-call group that started them. This requires Claude Code v2.1.269 or later.
  * To sign out of your Anthropic account, select **Sign out** in the command menu, or type `/logout`. On a [third-party provider](#use-third-party-providers), the menu doesn't offer either. Requires Claude Code v2.1.277 or later.
  * To report a bug, click **Report a problem** at the bottom of the menu, or type `/bug` or `/feedback` with an optional description that prefills the report. When you submit the report and you're signed in to Anthropic on a first-party connection, Claude Code sends it to Anthropic. Requires Claude Code v2.1.229 or later.

    On a third-party provider, or without Anthropic credentials, nothing is sent. The dialog says so before you write. Submitting saves the report as a [local archive under `~/.claude/feedback-bundles/`](https://code.claude.com/docs/en/data-usage#telemetry-services) with known API key and token patterns redacted. Saving the report on your computer requires Claude Code v2.1.284 or later.

    After the report is saved, the confirmation names the file and includes a **Show folder** button. Send that file to your Anthropic account representative or attach it to a support request.

    If your organization's policy turns product feedback off, **Report a problem** doesn't appear in the menu, and `/bug` and `/feedback` show a `Feedback is turned off by your organization's policy or this environment's settings.` notice instead of opening the report. With Claude Code v2.1.284 or later, if you set the `DISABLE_FEEDBACK_COMMAND` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` environment variable, feedback is also turned off and opening the report shows that notice instead.
* **Side questions**: type `/btw` followed by a question to ask about your session [without adding to the conversation](https://code.claude.com/docs/en/interactive-mode.md#side-questions-with-%2Fbtw). The answer opens in a panel beside the chat, where you can ask follow-up questions. Requires Claude Code v2.1.227 or later.

  The thread survives window reloads. Claude Code keeps the newest 20 exchanges and expires stored threads on the [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) schedule, as long as Claude Code can [safely determine the retention period](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically). To clear a thread, click the trash icon in the panel.
* **Copy a response**: hover over a response and click **Copy response** to copy it to your clipboard, or type `/copy` to copy the latest response. `/copy 2` copies the second-to-last. Requires Claude Code v2.1.277 or later.
* **Bookmarks**: hover over a response and click **Bookmark response** to save it, or click **Remove bookmark** on a saved response to remove it.

  To review saved responses, open the Bookmarks panel. You can click the bookmark icon at the top of the Claude Code panel, select **Bookmarks** in the command menu, or type `/bookmarks`. Requires Claude Code v2.1.286 or later.
* **Files Claude sends you**: when the session is connected to [Remote Control](https://code.claude.com/docs/en/remote-control.md#start-a-remote-control-session) and Claude sends you files with the [`SendUserFile` tool](https://code.claude.com/docs/en/tools-reference), the conversation shows a row such as **Sent report.md, chart.png**. Click a file's name to open it in the editor. The row stays visible in Focus view. Requires Claude Code v2.1.295 or later.

  A file appears as a full path you can't click, such as `\\server\share\report.md`, when its path names a network host. Claude Code doesn't link that file because opening it would contact that host and, on Windows, [could send your Windows credentials to that host](https://code.claude.com/docs/en/permissions.md#read-only-commands).
* **Context indicator**: the prompt box shows how much of Claude's context window you're using once usage exceeds [`contextUsageThreshold`](#extension-settings), 50% by default. Claude automatically compacts when needed, or you can run `/compact` manually.
* **Prompt cache clock**: a clock icon in the prompt box estimates how much time the conversation's [prompt cache](https://code.claude.com/docs/en/prompt-caching.md) has left before it expires. It counts down from the cache's five-minute or one-hour [lifetime](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime), and each response that uses the cache restarts the countdown. Apart from compaction, the [actions that invalidate the cache](https://code.claude.com/docs/en/prompt-caching.md#actions-that-invalidate-the-cache) don't reset the clock.
  * With the [**New Look** setting](#turn-the-new-look-on-or-off) off, the icon shows the minutes left during the countdown, such as **12m**.
  * With the **New Look** setting on, the icon stays hidden during the countdown, so hover over the model name in the prompt box to see the minutes left. After you change the model, effort level, thinking, or fast mode, the countdown continues, but you don't see the minutes until the next response.
  * When the countdown runs out, or right after the conversation is [compacted](https://code.claude.com/docs/en/prompt-caching.md#compacting-the-conversation), you see the icon without minutes until the next response. After the countdown, the cache has likely expired, so the response to your next message can be slower and more expensive while the cache rebuilds. If the five-minute lifetime keeps running out between your messages, see [Choose the TTL yourself](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself).
* **Agent map**: when the conversation includes [subagents](https://code.claude.com/docs/en/sub-agents.md), an agent count such as **2 agents** appears at the bottom of the prompt box. Its dot shows whether any subagent is working or waiting for your permission.

  Click the agent count to open the agent map, which draws the conversation's subagents as a tree under the main agent, each with its status, elapsed time, and token count. Click a subagent to see its prompt and tool calls, open its read-only transcript, or stop it while it runs. Requires Claude Code v2.1.269 or later.

  The map also lists the session's other [background tasks](https://code.claude.com/docs/en/tools-reference.md#background-commands), such as background shell commands and [monitors](https://code.claude.com/docs/en/tools-reference.md#monitor-tool), below the agents. Click a row to open the task's card and stop it there.

  To open the map when no agent count is showing, such as when Claude has started a background shell but no subagents, type `/tasks` or `/workflows` in the prompt box. Background tasks in the map and the typed `/tasks` require Claude Code v2.1.277 or later. The typed `/workflows` requires Claude Code v2.1.330 or later.

  With Claude Code v2.1.286 or later, when you stop Claude, the current turn ends. Background agents keep running until they finish or you stop them from the map.
* **Extended thinking**: lets Claude spend more time reasoning through complex problems. To turn it off or back on, use the **Thinking** switch in the Model section of the command menu (`/`). On models where [thinking can't be turned off](https://code.claude.com/docs/en/model-config.md#extended-thinking), the menu has no **Thinking** switch and thinking stays on.

  A thinking block that shows only a label, such as `Thought for 12s`, has no text and doesn't open when you click it. To see thinking summaries, set [`showThinkingSummaries`](https://code.claude.com/docs/en/settings-reference#showthinkingsummaries) to `true` in `~/.claude/settings.json`, then run **Developer: Reload Window** from the Command Palette.

  Thinking blocks you already have stay empty. In responses after the reload, click a block or press `Ctrl+O` to expand them all.
* **Multi-line input**: press `Shift+Enter` to add a new line without sending. This also works in the "Other" free-text input of question dialogs.

### Use or turn off suggested prompts

After Claude replies, the panel can show a suggested next prompt as gray italic text in the empty prompt box. Each suggestion uses a [short background request](https://code.claude.com/docs/en/interactive-mode.md#prompt-suggestions) that counts toward your plan's usage limits or API costs.

* **Use the suggestion**: press `Tab` to turn it into editable text, then send it. Pressing `Enter` before you accept it doesn't send the suggestion.
* **Write your own prompt**: start typing, which hides the suggestion.

To turn suggestions off, set [`promptSuggestionEnabled`](https://code.claude.com/docs/en/settings-reference#promptsuggestionenabled) to `false` in `~/.claude/settings.json`. You stop seeing them in new conversations, or in open ones after you run **Developer: Reload Window** from the Command Palette. If you set [`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`](https://code.claude.com/docs/en/env-vars) to `true`, change it to `false` where you set it, or you keep seeing suggestions.

### Reference files and folders

Use @-mentions to give Claude context about specific files or folders. When you type `@` followed by a file or folder name, Claude reads that content and can answer questions about it or make changes to it. Claude Code supports fuzzy matching, so you can type partial names to find what you need:

```text wrap theme={null}
Explain the logic in @auth (fuzzy matches auth.js, AuthService.ts, etc.)
What's in @src/components/ (include a trailing slash for folders)
```

To @-mention files or folders from the Explorer, right-click them and select **Claude Code: Add to Chat**. Requires Claude Code v2.1.327 or later.

### Read specific pages of a PDF

For large PDFs, you can ask Claude to read specific pages instead of the whole file. Ask for a single page, a range like pages 1-10, or an open-ended range like page 3 onward. Reading specific pages requires [poppler-utils](https://code.claude.com/docs/en/tools-reference.md#read-tool-behavior) on the machine where Claude Code runs.

### Include terminal output in prompts

Reference terminal output in your prompts using `@terminal:name` where `name` is the terminal's title. This lets Claude see command output, error messages, or logs without copy-pasting.

### Attach images and files

* To attach an image, paste it from your clipboard into the prompt box.
* To attach files, hold `Shift` while dragging them into the prompt box.
* To remove an attachment from context, click the X on it.

### Paste text

Text you paste stays visible in the prompt box, rather than collapsing to a placeholder as it does [in the terminal](https://code.claude.com/docs/en/terminal-config.md#paste-large-content). In sessions where Claude Code [marks pasted text](https://code.claude.com/docs/en/terminal-config.md#how-claude-treats-pasted-text), Claude still sees a large paste as text you pasted rather than typed.

Claude Code also removes [invisible Unicode characters](https://code.claude.com/docs/en/interactive-mode.md#invisible-characters-in-prompts) from text you paste into the prompt box and from anything else you send:

* If a notice such as `Removed 3 invisible characters from the pasted text` appears when you paste, the text went in without those characters.
* If a notice about removed characters appears when you send, nothing was sent. The cleaned text is back in the prompt box. Send again to send the text as shown.

### Automatic context from your selection and open file

When you select text in the editor, Claude can see your highlighted code automatically. The prompt box footer shows how many lines are selected. Claude also sees which file you have open in the editor, even when nothing is selected, and the prompt box shows its name.

Press `Option+K` (Mac) / `Alt+K` (Windows/Linux) to insert an @-mention with the file path and line numbers, for example `@app.ts#5-10`.

#### Keep your selection and open file out of your messages

To stop selected text or your open file from going into your messages, turn off the matching setting in VS Code's settings:

* **Selected text**: turn off the [Attach Selection setting](vscode://settings/claudeCode.attachSelection). Requires Claude Code v2.1.300 or later. To drop one selection, click the **X** beside the line count. The count returns when you select different text.
* **Open file**: turn off the [Attach Open File setting](vscode://settings/claudeCode.attachOpenFile). Requires Claude Code v2.1.271 or later. The file stays out unless your message includes text you selected in it.

To add text as an @-mention with Attach Selection off, select it and press `Option+K` on Mac or `Alt+K` on Windows and Linux.

Both settings also apply when you run `claude` in VS Code's integrated terminal.

#### Selected text from excluded or ignored files

In the chat panel, the extension withholds selected text from some files:

* When the file is inside your workspace and matches your `files.exclude` or `search.exclude` settings, Claude receives at most the file's path and not the text you selected.
* The same applies to a file git ignores, as long as VS Code's `search.useIgnoreFiles` setting and the extension's [`respectGitIgnore` setting](#extension-settings) are both on, which is the default.

This filter covers the chat panel only. When Claude Code runs in the integrated terminal, Claude can receive text you select in these files. To keep a file's contents from Claude there, add a [`Read` deny rule](https://code.claude.com/docs/en/permissions#read-and-edit).

### Let Claude read your terminal commands and open tabs

In the chat panel, Claude can look up what you ran in VS Code's integrated terminal and which files you have open. For example, you can ask "why did my build fail?" without pasting the output. Requires extension version 2.1.339 or later.

Claude looks up your terminal commands and open tabs with two tools, which [aren't available in every session](#troubleshoot-access-to-your-terminal-and-tabs):

| Tool | What Claude receives |
| - | - |
| `mcp__claude-vscode__getTerminalCommands` | Recent commands started in a workspace folder, in terminals that are still open, with their exit codes and the end of their output |
| `mcp__claude-vscode__getOpenEditors` | The paths of the workspace files in your editor tabs, the line numbers in view, and which files have unsaved changes |

#### Control access to your terminal and tabs

To have Claude ask before it reads your terminal or lists your tabs, add an `ask` [permission rule](https://code.claude.com/docs/en/permissions.md#mcp) for the tool. To turn a tool off, add a `deny` rule.

With this `~/.claude/settings.json`, Claude asks before it reads your terminal and can't list your tabs:

```json theme={null}
{
  "permissions": {
    "ask": ["mcp__claude-vscode__getTerminalCommands"],
    "deny": ["mcp__claude-vscode__getOpenEditors"]
  }
}
```

Your active file and selection reach Claude separately from these tools. To stop that, [keep your selection and open file out of your messages](#keep-your-selection-and-open-file-out-of-your-messages).

#### When Claude asks to read your terminal or list your tabs

Without an `ask` or `deny` rule for the tool, whether Claude asks before it reads your terminal or lists your tabs depends on your [permission mode](https://code.claude.com/docs/en/permission-modes.md):

* **Manual or Accept edits**: Claude asks by default. The **Allow reading this terminal text?** prompt shows the text Claude would receive.
* **Auto, Plan, or Bypass permissions**: Claude might not ask. If you have a [`Read` deny rule](https://code.claude.com/docs/en/permissions#read-and-edit), it asks before it reads your terminal.

> [!WARNING]
>
> The `getTerminalCommands` tool masks likely secrets but can miss some. The text it reads can include file contents you printed in the terminal, even from a file that a `Read` rule denies.
>
> [Hooks](https://code.claude.com/docs/en/hooks.md) on the `Read` tool and the [sandbox](https://code.claude.com/docs/en/sandboxing.md) don't apply to that text. If you use them to hide files, [add an `ask` rule](#control-access-to-your-terminal-and-tabs) for `mcp__claude-vscode__getTerminalCommands`.

#### Troubleshoot access to your terminal and tabs

If Claude can't see your terminal commands or open tabs, check for these common causes:

* **No shell integration**: Claude can't look up commands in a terminal without VS Code's [shell integration](https://code.visualstudio.com/docs/terminal/shell-integration), such as Command Prompt or Windows PowerShell under its default execution policy. For those terminals, [include the output with `@terminal`](#include-terminal-output-in-prompts).
* **Attach Open File is off**: Claude can't list your tabs while the [Attach Open File setting](#keep-your-selection-and-open-file-out-of-your-messages) is off
* **No feature flags**: the `getTerminalCommands` and `getOpenEditors` tools are unavailable in a session that [doesn't fetch feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), such as one on Amazon Bedrock
* **A process wrapper is set**: both tools are unavailable when you set the [`claudeProcessWrapper` extension setting](#extension-settings)

### LaTeX math in responses

The chat panel shows LaTeX math in Claude's responses as typeset formulas. Math rendering requires Claude Code v2.1.301 or later. In [terminal mode](#switch-to-terminal-mode), math isn't typeset. The panel typesets both display math and inline math:

* **Display math**: a `$$ … $$` or `\[ … \]` block on a line or lines of its own, and a fenced code block with `math` as its language
* **Inline math**: `$…$` or `\(…\)` that opens and closes on the same line, such as `$E = mc^2$` or `\(a^2 + b^2 = c^2\)`

The panel tries to tell math apart from other uses of the same characters, so text such as `$HOME`, a price like `$5`, or `sed 's/\(foo\)/\1/'` isn't typeset. Neither is text inside a code span or inside any code block other than a fenced `math` block. If a formula shows as written when you expected it typeset, see [A formula shows as raw LaTeX](#a-formula-shows-as-raw-latex).

When you select and copy text that includes a typeset formula, you get the formula's TeX source in `$…$` or `$$…$$` delimiters rather than the drawn symbols. [**Copy response**](#use-the-prompt-box) and `/copy` give you the response as Claude wrote it, TeX source included.

### Mermaid diagrams in responses

To see `mermaid` code blocks in Claude's responses as diagrams in the chat panel, turn on the [**New Look** setting](#turn-the-new-look-on-or-off). Diagrams require version 2.1.334 or later of the extension.

If you see `This diagram couldn’t be drawn. Showing its source.`, ask Claude to fix or shorten the diagram, or to use another diagram type, such as a flowchart. In VS Code's screen reader mode, a `mermaid` code block shows its source until you click **Show diagram**.

### Resume past conversations

Click the **Session history** button at the top of the Claude Code panel to access your conversation history. You can search by keyword or browse by time.

Click any conversation to resume it. If the conversation is already open in another tab of the current window, clicking it switches to that tab. When a notice says the session is still open somewhere else, see [how to continue it in this window](#the-conversation-is-still-open-somewhere-else). If the conversation opens with no messages showing, see [why a resumed conversation is blank at first](#a-resumed-conversation-is-blank-at-first). For more on resuming sessions, see [Manage sessions](https://code.claude.com/docs/en/sessions.md).

* **Session titles**: new sessions receive AI-generated titles based on your first message.
* **Rename and archive**: hover over a session to reveal these actions. Rename to give it a descriptive title, or archive to move it to the **Archived sessions** group at the bottom of the list.
* **Conversations missing with [`claudeProcessWrapper`](#extension-settings) set**: update the extension to version 2.1.304 or later. The list then includes the conversations that were missing, along with sessions that `claude -p` or the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) started in this workspace.

By default, a session with no activity for 14 days moves to **Archived sessions** automatically, unless it is open, unread, or in a [group](#organize-sessions-into-groups). Automatic archiving requires Claude Code v2.1.265 or later. To change the period or turn it off, open the [Archive Inactive Sessions setting](vscode://settings/claudeCode.archiveInactiveSessions) and select a number of days or **Never**.

You can restore one archived session or all of them at once:

* **One session**: expand **Archived sessions** and click **Unarchive session**. With Claude Code v2.1.336 or later, you can also open the archived session and send a prompt to restore it.
* **Every archived session at once**: hover over the **Archived sessions** header in the sessions list in the Activity Bar and click its unarchive icon. Requires Claude Code v2.1.277 or later.

Before v2.1.257, the action was **Delete session**, which hid a session with no way to restore it. Sessions you deleted then appear under **Archived sessions** after you upgrade.

When the conversation you resume ended in plan mode, Claude Code restores plan mode. Requires Claude Code v2.1.246 or later. In the following cases, Claude Code restores plan mode only if you switched to plan mode in version 2.1.335 or later of the extension:

* The extension [chooses the starting permission mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes) from `claudeCode.initialPermissionMode` or a pick that carries over from an earlier conversation
* You have `claudeCode.claudeProcessWrapper` configured
* A [deny rule](https://code.claude.com/docs/en/permissions.md#manage-permissions) removes the [`ExitPlanMode`](https://code.claude.com/docs/en/tools-reference) tool
* [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) is on

#### The conversation is still open somewhere else

To continue in this window when a notice says the session is still open somewhere else, click **Open here anyway** after the step for your case:

* **You have nothing else open**: a Claude process from before the extension restarted may still have the conversation open. That process usually ends on its own within about 10 minutes, so wait that long and then click. If you click before it ends, the conversation is open in two places until it does.
* **You have the conversation open somewhere else**: close it there first, for example by exiting `claude` in a terminal or closing its tab in another VS Code window

When the conversation is still open in another Claude Code process, this notice appears in place of the prompt box:

```text theme={null}
This session is still open somewhere else. Using it in two places at once can mix up its messages. If the extension restarted recently, a Claude process from before the restart may still be finishing. It usually ends on its own within about 10 minutes. This notice stays until you choose Open here anyway.
```

With [`claudeProcessWrapper`](#extension-settings) set, the extension skips this check and opens the conversation directly.

### Resume cloud sessions from claude.ai

If you run [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), you can resume them directly in VS Code. This requires signing in with **Claude.ai Subscription**, not Anthropic Console.

**1. Open session history**

Click the **Session history** button at the top of the Claude Code panel.

**2. Select the Cloud tab**

Click the **Cloud** tab to see sessions from claude.ai. Before v2.1.333, click the **Web** tab.

**3. Select a session to resume**

Browse or search the sessions. Click one to continue the conversation locally.

> [!NOTE]
>
> When the folder you have open is a GitHub repository, the Cloud tab shows only sessions from that repository.
>
> When you resume a cloud session, the extension downloads a copy of the conversation history; changes don't sync back to claude.ai.

The Cloud tab also lists your [Remote Control](https://code.claude.com/docs/en/remote-control.md) sessions. If you click a Remote Control session that ran in the folder you have open, that local conversation opens, in its existing tab if it has one. If another Claude process might have the conversation open, you see a downloaded copy instead.

If any part of a conversation fails to download, an error appears and no copy is saved. Select the session again to retry. If you select a session that has no conversation to download yet, an error tells you where to continue it instead.

### Check account and usage

Run `/usage` to open the Account & usage dialog, which shows your signed-in account and your usage. The usage figures match how you signed in:

* **claude.ai plan**: usage bars for your plan's limits, such as the current session and the week.

  The dialog also breaks down what is contributing to your plan limits:

  * **Recommendations**: suggested changes, one per row, such as `Trim ~/code/api/CLAUDE.md · 49k tokens per request`
  * **Fix button**: to have Claude Code apply the recommendations it can, click the button under them, such as **Fix both**. To learn which rows the button acts on and what then happens in your session, see [Apply recommendations with the fix shortcut](https://code.claude.com/docs/en/costs.md#apply-recommendations-with-the-fix-shortcut). Requires Claude Code v2.1.305 or later.

    The button isn't shown while [Remote Control](https://code.claude.com/docs/en/remote-control.md) is connected. If a warning reads `The usage fix wasn’t fully sent. Open usage and try again.` after Remote Control connected, [disconnect Remote Control](https://code.claude.com/docs/en/remote-control.md#check-connection-status) before you try again.
  * **Attribution**: tables of how much usage came from each skill, subagent, plugin, and MCP server

  Use the Day and Week toggle to switch between the last 24 hours and the last 7 days. The figures are approximate and computed from local sessions on this machine, so usage from other devices or claude.ai is not included.
* **Other sign-ins**: when plan limits don't apply to your sign-in, such as on a [third-party provider](#use-third-party-providers) or with an API key, the Usage section shows the session's own cost and token usage instead. The CLI's `/usage` shows the same totals in its [Session block](https://code.claude.com/docs/en/costs.md#track-your-costs). The sessions list in the Activity Bar also shows the active session's totals under its **Account & usage** header. Requires Claude Code v2.1.277 or later.

For more on tracking and reducing usage, see [Track your costs](https://code.claude.com/docs/en/costs.md#track-your-costs).

### Rewind with checkpoints

[Checkpoints](https://code.claude.com/docs/en/checkpointing.md) track Claude's file edits so you can rewind to a previous state. Hover over a message, click its rewind button, then choose an option:

* **Fork session from here**: start a new conversation branch from this message while keeping all code changes intact
* **Rewind code to here**: revert file changes back to this point in the conversation while keeping the full conversation history
* **Fork session and rewind code**: start a new conversation branch and revert file changes to this point
* **Rewind session to here**: replace this session with a copy that ends before this message while keeping code changes intact. To read the later messages, open the original under [**Archived sessions**](#resume-past-conversations). Requires Claude Code v2.1.339 or later with the [**New Look** setting](#turn-the-new-look-on-or-off) on.

To fork from the latest message, type `/fork` in the prompt box once Claude finishes responding. Text you add, as in `/fork try the other approach`, waits unsent in the fork's prompt box. Requires Claude Code v2.1.330 or later.

For full details on how checkpoints work and their limitations, see [Checkpointing](https://code.claude.com/docs/en/checkpointing.md).

## Customize your workflow

You can reposition the Claude panel and change its font. You can also run multiple conversations, group or filter the sessions list, or switch to terminal mode.

### Choose where Claude lives

You can drag the Claude panel to reposition it anywhere in VS Code. Grab the panel's tab or title bar and drag it to:

* **Secondary sidebar**: the right side of the window. Keeps Claude visible while you code.
* **Primary sidebar**: the left sidebar with icons for Explorer, Search, etc.
* **Editor area**: opens Claude as a tab alongside your files. Useful for side tasks.

When Claude opens a tab in a new editor group, the extension locks that group. Files you open while the Claude tab is focused then go to another group instead of next to it.

To stop the extension from locking groups, turn off the [Lock Editor Groups setting](vscode://settings/claudeCode.lockEditorGroups). Groups that are already locked stay locked until you unlock them. The setting requires Claude Code v2.1.274 or later.

> [!TIP]
>
> Use the sidebar for your main Claude session and open additional tabs for side tasks. Claude remembers your preferred location. The Activity Bar sessions list icon is separate from the Claude panel. The sessions list is always visible in the Activity Bar, while the Claude panel icon only appears there when the panel is docked to the left sidebar.

### Change the font

The Claude panel uses VS Code's chat font settings, the same ones that style VS Code's built-in chat view. Open VS Code settings with `Cmd+,` on Mac or `Ctrl+,` on Windows and Linux, then search for `chat font`.

| Setting | Applies to |
| - | - |
| [`chat.fontSize`](vscode://settings/chat.fontSize) | Size of the conversation text and the prompt box, in pixels. Code blocks and tool output scale with it. Requires VS Code 1.104 or later |
| [`chat.fontFamily`](vscode://settings/chat.fontFamily) | Font of the conversation text and the prompt box. Requires VS Code 1.104 or later |
| [`chat.editor.fontSize`](vscode://settings/chat.editor.fontSize) | Size of diffs, in pixels. Requires Claude Code v2.1.300 or later |
| [`chat.editor.fontFamily`](vscode://settings/chat.editor.fontFamily) | Font of code blocks and tool output |

To scale all of VS Code along with the Claude panel, zoom the window with `Cmd+=` on Mac or `Ctrl+=` on Windows and Linux.

### Turn the New Look setting on or off

New Look is a redesign of the chat panel and the sessions list. It adds features such as [Mermaid diagrams](#mermaid-diagrams-in-responses) and [commands that step through your prompts and sessions](#vs-code-commands-and-shortcuts). If you install the extension for the first time at version 2.1.339 or later in desktop VS Code, New Look starts turned on. Otherwise, it's off by default.

To turn New Look on or off, change the **New Look** setting. Requires Claude Code v2.1.333 or later.

**1. Open the setting on the User tab**

Open the [New Look setting](vscode://settings/claudeCode.newLook), or search VS Code settings for `claudeCode.newLook`. Select the **User** tab, because the extension ignores the **Workspace** tab's value.

**2. Turn the setting on or off**

Check or uncheck the box. Before v2.1.335, select **On** (`true`) or **Off** (`false`) from the setting's dropdown.

**3. Reload the window**

Run **Developer: Reload Window** from the Command Palette in each open window. The chat panel and the sessions list then show the design you chose. If you checked the box and the design doesn't change, update VS Code and the extension, then reload again.

### Continue conversations after a reload

After you run **Developer: Reload Window** or restart VS Code, check where the conversation was open:

* **Editor tab**: the conversation comes back with its tab.
* **Sidebar**: the conversation comes back if you sent a message or Claude responded in it within the last 10 minutes. If it doesn't come back, resume the conversation from [Session history](#resume-past-conversations).

If a notice in place of the prompt box says the session is still open somewhere else, see [how to continue the conversation here](#the-conversation-is-still-open-somewhere-else). If the messages stay blank at first, see [why they're blank and when they appear](#a-resumed-conversation-is-blank-at-first).

#### Interrupted steps after a reload

If the reload interrupted Claude mid-step, Claude continues that step when the conversation comes back, and a notice in the chat marks the continuation. Requires Claude Code v2.1.274 or later. If the step was interrupted more than an hour ago or the session is open elsewhere, the conversation comes back idle instead.

If a notice in the chat says plan mode is now off, Claude didn't continue the interrupted step. To keep planning, select **Plan** in the mode indicator before you send your next message.

#### Turn off continuation after a reload

To stop Claude from continuing an interrupted step after a reload, open the [Continue After Reload setting](vscode://settings/claudeCode.continueAfterReload) and uncheck it.

If you set [`CLAUDE_CODE_RESUME_INTERRUPTED_TURN`](https://code.claude.com/docs/en/env-vars#variables) or any other `CLAUDE_CODE_RESUME_` variable in VS Code's environment or in the [`environmentVariables` setting](#extension-settings), it has no effect in the panel. That's because the extension removes those variables before it starts the panel's sessions.

#### A conversation was not reopened

After a reload, a new chat with a notice like this above its prompt box means the panel left your conversation closed because the conversation's last two opens didn't finish:

```text theme={null}
“Fix the login bug” was not reopened. It did not finish opening the last 2 times, and opening it again may stop Claude Code from responding here.
```

An open doesn't finish when the panel crashes or stops responding while loading the conversation, or when you reload or close the window within about three seconds of it opening. The conversation is unchanged and stays in [Session history](#resume-past-conversations).

* **To open it anyway**: click **Open it anyway** or pick the conversation from Session history. Once the conversation finishes opening, it [comes back after later reloads as usual](#continue-conversations-after-a-reload).
* **If the panel stops responding while the conversation loads**: reload the window. A new chat opens.
* **To leave it closed**: keep working in the new chat. The notice disappears once you send a prompt.

### Run multiple conversations

Use **Open in New Tab** or **Open in New Window** from the Command Palette to start additional conversations. Each conversation maintains its own history and context, allowing you to work on different tasks in parallel.

When using tabs, a small colored dot on the spark icon indicates status: blue means a permission request is pending, orange means Claude finished while the tab was hidden.

### Organize sessions into groups

In the sessions list in the Activity Bar, you can collect related sessions into named, collapsible groups. Requires Claude Code v2.1.229 or later.

* **Group or ungroup a session**: right-click a session to create a group from it, move it into an existing group, or remove it from its group. Each session belongs to one group at a time, so moving it into another group removes it from the first.
* **Move several sessions at once**: `Cmd`-click (Mac) / `Ctrl`-click (Windows/Linux) each session, or `Shift`-click to select a range, then right-click the selection.
* **Group a session from its tab**: run **Claude Code: Add Session Tab to Group** from the Command Palette, then pick or create a group. Requires Claude Code v2.1.257 or later.
* **Rename or delete a group**: right-click a group header. Deleting a group removes only the group, and its sessions return to the ungrouped list.

The extension saves groups per workspace folder, so they survive window reloads and appear in every window where you open the same folder. When you search the list, the extension shows matches in one flat list across all groups.

### Filter the sessions list

To narrow a long sessions list in the Activity Bar, use the filters at the top of the list. Requires Claude Code v2.1.271 or later. Archived sessions don't appear while a filter is on.

* **Active**: turn on this toggle to show only sessions that need your input, are working, or are unread, plus the session in the Claude tab you last focused. If you don't see the toggle, check **Active** in the **Filter by status** menu instead.
* **Filter by status**: click the funnel icon, then check **Needs input**, **Working**, or **Completed** to show sessions in any of those states. Check **Open** or **Closed** to narrow by whether a session is open. A session counts as open when it has a tab in this window or is running in another Claude Code process on this machine, such as in a terminal.

When **Active** is on and you check a status, **Open**, or **Closed**, the list also shows every session that matches your checks. The filters you set persist across window reloads.

### Switch to terminal mode

By default, the extension opens a graphical chat panel. If you prefer the CLI-style interface, open the [Use Terminal setting](vscode://settings/claudeCode.useTerminal) and check the box.

You can also press `Cmd+,` on Mac or `Ctrl+,` on Windows/Linux to open VS Code settings, go to **Extensions > Claude Code**, and check **Use Terminal**.

## Manage plugins

The VS Code extension includes a graphical interface for installing and managing [plugins](https://code.claude.com/docs/en/plugins/overview.md). Type `/plugins` in the prompt box to open the **Manage plugins** interface.

### Install plugins

To install plugins or turn them on and off, use the **Plugins** tab:

* **Installed plugins** appear at the top with toggle switches to enable or disable them.
  * If you turn off a plugin that your project's shared `.claude/settings.json` turns on, the extension asks first: **Disable for me** turns it off only for you, while **Disable for everyone** changes the shared file.
  * A plugin that failed to load shows a short reason on its row. Click the reason for what you can do about it, including copying the full error message to look up in [Troubleshoot plugins](https://code.claude.com/docs/en/plugins/troubleshooting.md).
* **Available plugins** from your configured marketplaces appear below
* Search to filter plugins by name or description
* Click **Install** on any available plugin

When you install a plugin, choose the installation scope:

* **Install for you**: available in all your projects (user scope)
* **Install for this project**: shared with project collaborators (project scope)
* **Install locally**: only for you, only in this repository (local scope)

Once the install finishes, a form asks for the plugin's required [configuration options](https://code.claude.com/docs/en/plugins/components.md#user-configuration) that aren't set yet and have no default. To set or change any option, click the gear icon on the plugin's row.

Sensitive text fields are masked, and a secret you saved earlier shows **(unchanged)**. Leave the field blank to keep the saved value. After you save changes in the form that the gear icon opens, the open sessions reload their plugins and the dialog shows **Restart Claude to apply plugin changes**.

### Uninstall plugins

Each installed row names the [scope](https://code.claude.com/docs/en/plugins/install.md#choose-an-install-scope) it's installed at. To uninstall that installation, click the row's trash icon. A dimmed trash icon marks a row you can't uninstall from this workspace, such as a plugin your organization manages or one installed for another project.

If you select **Uninstall for everyone** for a plugin your project turns on, the plugin's [data directory](https://code.claude.com/docs/en/plugins/cli-reference.md#what-an-uninstall-deletes-and-keeps) stays on disk.

### Share a plugin install link

To send someone straight to installing a specific plugin, give them the extension's `install-plugin` URL. Opening it launches or focuses VS Code, opens the Claude Code panel, and opens the **Manage plugins** dialog on that plugin's scope choice. Nothing installs until the person picks a scope. If the plugin's marketplace isn't configured in their Claude Code yet, the dialog first asks them to add it.

```text theme={null}
vscode://anthropic.claude-code/install-plugin?plugin=code-review&marketplace=anthropics/claude-plugins-official
```

The URL takes two query parameters:

| Parameter | Description |
| - | - |
| `plugin` | The plugin's name as its marketplace lists it. Required. |
| `marketplace` | The marketplace's [source](https://code.claude.com/docs/en/plugins/install.md#add-a-marketplace): a GitHub `owner/repo`, an `https://` URL, or a git SSH address such as `git@github.com:owner/repo.git`. Defaults to `anthropics/claude-plugins-official` when omitted. |

The extension checks both values before it opens anything:

* **Plugin name**: at most 100 characters, starting with an ASCII letter or digit and otherwise using only ASCII letters, digits, `.`, `_`, and `-`.
* **Marketplace source**: only the forms the `marketplace` parameter lists, so not a local path, an `http://` address, or the marketplace's name, such as `claude-plugins-official`. An `https://` URL can't contain a user name, password, or query string.
* **Git ref**: to pin the marketplace to a branch or tag, append the ref to the source after `%23`, the encoded form of `#`, as in `marketplace=owner/repo%23v1.0`. A link with an unencoded `#` fails. Marketplaces in the `anthropics` GitHub organization can't be pinned in a link.

Someone who opens a link that breaks these rules sees an error that starts with `Invalid plugin installation URL`. The Claude Code panel and the dialog don't open, and nothing installs. If your plugin's name or marketplace can't go in a link, tell people to add the marketplace in the **Marketplaces** tab and then install the plugin from the **Plugins** tab.

These cases end at a message in the dialog instead of the scope choice:

* **The marketplace doesn't list a plugin by that name**: the dialog reports that the plugin wasn't found. Check the `plugin` value against the marketplace's listing.
* **The plugin is already installed**: the dialog says so, and nothing changes.
* **A different marketplace with the same name is already added**: the dialog says the link's marketplace wasn't added, and nothing installs.

GitHub READMEs, issues, and some other Markdown hosts strip links whose scheme isn't `http` or `https`, so a `vscode://` link there renders as plain text. Put the URL in a code block on those hosts, as [The link renders as plain text instead of being clickable](https://code.claude.com/docs/en/deep-links.md#the-link-renders-as-plain-text-instead-of-being-clickable) describes for `claude-cli://` links.

### Manage marketplaces

Switch to the **Marketplaces** tab to add or remove plugin sources:

* Enter a GitHub repo, URL, or local path to add a new marketplace
* Click the refresh icon to update a marketplace's plugin list
* Click the trash icon to remove a marketplace. Before you confirm, check the plugins the dialog names, because removing the marketplace can [uninstall them](https://code.claude.com/docs/en/plugins/install.md#manage-marketplaces)

Plugin changes you make in the dialog apply right away to the Claude Code sessions open in that VS Code window.

If the session you opened the dialog from can't reload its plugins, the dialog offers to try again or to restart Claude in that session.

> [!NOTE]
>
> The extension manages plugins by running the same commands as the CLI. Plugins and marketplaces you configure in the extension are also available in the CLI, and vice versa.

For more about the plugin system, see [Plugins](https://code.claude.com/docs/en/plugins/overview.md) and [Plugin marketplaces](https://code.claude.com/docs/en/plugins/overview.md).

### Plugins that draw in the panel

A plugin that contains a [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) can draw in the chat panel. Drawing requires extension version 2.1.299 or later. A session that [doesn't fetch feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), such as one on Amazon Bedrock, needs 2.1.304 or later. From such a plugin you can see:

* A pane beside the conversation or above the prompt box
* A toast or a status line above the prompt box
* A message or a tool call drawn the plugin's own way

When a plugin you installed adds or changes something in the panel, a label names it, in phrases such as these:

* **From the token-chart plugin**: the plugin drew or printed this, or this card is the plugin asking you something
* **Edited by the token-chart plugin**: the plugin changed something Claude Code draws, such as a tool call
* **Prompt from the token-chart plugin**: the plugin sent this message on your behalf

To stop a plugin from drawing, turn the plugin off in the [plugin dialog](#install-plugins).

## Automate browser tasks with Chrome

Connect Claude to your Chrome browser to test web apps, debug with console logs, and automate browser workflows without leaving VS Code. This requires the [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) version 1.0.36 or later.

Type `@browser` in the prompt box followed by what you want Claude to do:

```text wrap theme={null}
@browser go to localhost:3000 and check the console for errors
```

You can also open the attachment menu to select specific browser tools like opening a new tab or reading page content.

Claude opens new tabs for browser tasks and shares your browser's login state, so it can access any site you're already signed into.

For more on working with the browser, see:

* [Enable Chrome by default](https://code.claude.com/docs/en/chrome.md#enable-chrome-by-default): have each session connect to your browser as it starts, without typing `@browser`
* [Permission prompts in VS Code sessions](https://code.claude.com/docs/en/chrome.md#permission-prompts-in-vs-code-sessions): when Claude Code asks you before a browser action
* [Use Claude Code with Chrome](https://code.claude.com/docs/en/chrome.md): setup instructions, the full list of capabilities, and troubleshooting

## Work with git

Claude Code integrates with git to help with version control workflows directly in VS Code. Ask Claude to commit changes, create pull requests, or work across branches. To start Claude in an isolated worktree with its own files and branch, see [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees.md).

### Create commits and pull requests

Claude can stage changes, write commit messages, and create pull requests based on your work:

```text wrap theme={null}
commit my changes with a descriptive message
create a pr for this feature
summarize the changes I've made to the auth module
```

When creating pull requests, Claude generates descriptions based on the actual code changes and can add context about testing or implementation decisions.

### Reopen a conversation that moved into a worktree

On a reopened conversation, the **This session is in worktree** banner means the conversation's working directory is the [worktree](https://code.claude.com/docs/en/worktrees.md) it names, not the folder this window has open. To open the worktree in a new VS Code window, click **Open worktree** on the banner.

A conversation moves into a worktree when, for example, you [ask Claude to work in one](https://code.claude.com/docs/en/worktrees.md#ask-claude-to-create-a-worktree). When you reopen it, or the panel [reopens it after a window reload](#continue-conversations-after-a-reload), it resumes in the worktree if Claude Code created the worktree under `.claude/worktrees/` and it still exists. Before Claude Code v2.1.300, an empty conversation opened instead. On those versions, update the extension.

## Work with Jupyter notebooks

Claude Code edits notebooks with the [NotebookEdit tool](https://code.claude.com/docs/en/tools-reference.md#notebookedit-tool-behavior).

### Re-run edited cells

When Claude replaces a code cell, it rewrites the cell's source in the file and clears the cell's saved output and execution count.

The edit doesn't require a kernel restart: NotebookEdit writes only the file and doesn't connect to your kernel. Re-run that cell, and any cells that use the functions or variables it defines.

### Save the notebook before an edit

Save the notebook before you ask for an edit; the extension's [`autosave` setting](#extension-settings) doesn't save before NotebookEdit.

## Run work in the background

Send a long-running command or subagent to the background, then check on it from the prompt box.

### Move a running command or subagent to the background

When a command or a [subagent](https://code.claude.com/docs/en/sub-agents.md) keeps Claude waiting longer than you want, click **Run in background** below its tool call in the conversation. Requires Claude Code v2.1.287 or later.

* **Timing**: the action appears once a command has run for about two seconds, or as soon as Claude starts waiting for a [subagent](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background) it spawned from the main conversation.
* **After you click**: Claude stops waiting and continues the turn. The command or subagent keeps running as a [background task](https://code.claude.com/docs/en/tools-reference.md#background-commands) that notifies Claude when done.

To check on the task or stop it in the meantime, type `/tasks` in the prompt box to open the [agent map](#use-the-prompt-box). A subagent keeps its place in the tree of agents there, and a command is listed below the agents with its [latest output on its card](#monitor-background-processes).

#### The Run in background action is missing under a subagent

By default in VS Code, most subagents don't show this action. To see why for one subagent, check which agent it branches from in the [agent map](#use-the-prompt-box):

* **The main agent**: the subagent started in the background, so Claude isn't waiting for it and you can keep working as you are. To have Claude wait for subagents instead, see [Let Claude wait for a subagent](https://code.claude.com/docs/en/sub-agents.md#let-claude-wait-for-a-subagent).
* **Another subagent**: the action appears only for subagents the main agent spawned. To end a [nested subagent](https://code.claude.com/docs/en/sub-agents.md#let-subagents-spawn-their-own-subagents) early, click its row in the map, then click **Stop agent** on its card. A subagent waiting for it then continues.

### Monitor background processes

Type `/tasks` in the prompt box to open the [agent map](#use-the-prompt-box), which lists the session's background tasks, such as a dev server Claude left running as a background shell command. Click a task to open its card, where you can stop it. Requires Claude Code v2.1.277 or later.

For a background shell command, or a [monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) that runs a command, the card also shows the command's latest output and refreshes it while the command runs.

#### See a background subagent's tool calls

When a subagent shows as one status line with no tool calls, type `/tasks` in the prompt box to open the [agent map](#use-the-prompt-box) and click the subagent there. The subagent is [running in the background](#the-run-in-background-action-is-missing-under-a-subagent), and its card shows its tool calls and a button that opens its transcript.

## VS Code commands and shortcuts

To open the Command Palette, press `Cmd+Shift+P` on Mac or `Ctrl+Shift+P` on Windows/Linux. Type "Claude Code" there to see the extension's Command Palette commands.

Some shortcuts depend on which panel is "focused" (receiving keyboard input). When your cursor is in a code file, the editor is focused. When your cursor is in Claude's prompt box, Claude is focused.

> [!NOTE]
>
> These are VS Code commands for controlling the extension. Not all built-in Claude Code commands are available in the extension. See [VS Code extension vs. Claude Code CLI](#vs-code-extension-vs-claude-code-cli) for details.

| Command | Shortcut | Description |
| - | - | - |
| Focus Input | `Cmd+Esc` (Mac) / `Alt+Y` (Windows) / `Ctrl+Esc` (Linux) | Toggle focus between editor and Claude. On Windows, check the [version requirement](#toggle-focus-and-open-tabs-on-windows) |
| Focus Last Message | - | Move keyboard focus to the newest message in the conversation, or to a waiting permission prompt, so you can read from there with the keyboard or a screen reader. Not available in [terminal mode](#switch-to-terminal-mode). Requires Claude Code v2.1.268 or later |
| Go to Previous Prompt, Go to Next Prompt | `Cmd+Option+Up`, `Cmd+Option+Down` (Mac) / `Ctrl+Alt+Up`, `Ctrl+Alt+Down` (Windows/Linux) | Scroll the conversation to your previous or next prompt. The shortcuts require Claude to be focused. Requires Claude Code v2.1.339 or later with the [**New Look** setting](#turn-the-new-look-on-or-off) on |
| Open in Side Bar | - | Open Claude in the sidebar. To prefill a new conversation on Claude Code v2.1.330 or later, bind a key to `claude-vscode.sidebar.open` with `"args": { "prompt": "Review this file" }` |
| Open in Terminal | - | Open Claude in terminal mode |
| Open in New Tab | `Cmd+Shift+Esc` (Mac) / `Shift+Alt+Y` (Windows) / `Ctrl+Shift+Esc` (Linux) | Open a new conversation as an editor tab. On Windows, check the [version requirement](#toggle-focus-and-open-tabs-on-windows) |
| Open in New Window | - | Open a new conversation in a separate window |
| New Session | `Cmd+N` (Mac) / `Ctrl+N` (Windows/Linux) | Start a new conversation. Requires Claude to be focused and `enableNewConversationShortcut` set to `true` |
| Reopen Closed Session | `Cmd+Shift+T` (Mac) / `Ctrl+Shift+T` (Windows/Linux) | Reopen the most recently closed Claude session tab. Falls through to VS Code's normal reopen-closed-editor when the last closed tab wasn't a Claude session. Disable with `enableReopenClosedSessionShortcut` |
| Next Session, Previous Session | - | Switch to the session below or above the current session in [Session history](#resume-past-conversations). Requires Claude Code v2.1.339 or later with the [**New Look** setting](#turn-the-new-look-on-or-off) on |
| Insert @-Mention Reference | `Option+K` (Mac) / `Alt+K` (Windows/Linux) | Insert a reference to the current file and selection (requires editor to be focused) |
| Add Cell to Chat | - | Add a notebook cell, its text output or error, and an @-mention of the notebook to the prompt box. Requires Claude Code v2.1.331 or later |
| Resolve Merge Conflicts | - | Put a conflict-resolution request in the prompt box. Click this command's button in a conflicted file's **Editor Toolbar** or on Source Control's **Merge Changes**. Requires Claude Code v2.1.331 or later |
| Review Session Changes | - | Open a read-only diff tab of the files Claude edited in this session. The tab omits some files, such as those changed only by shell commands. Not available in [terminal mode](#switch-to-terminal-mode). Requires Claude Code v2.1.334 or later |
| Accept Change at Cursor | - | Accept the change at the cursor while [reviewing a proposed edit](#get-started) one change at a time. Requires Claude Code v2.1.275 or later |
| Reject Change at Cursor | - | Revert the change at the cursor while reviewing a proposed edit one change at a time. Requires Claude Code v2.1.275 or later |
| Toggle Focus View | `Ctrl+Option+F` (Mac) / `Ctrl+Alt+F` (Windows/Linux) | Hide or show tool activity in the conversation. Works while a Claude panel or sidebar is visible. On Windows/Linux, `Ctrl+Alt+F` opens VS Code's Find instead while focus is in the Debug Console or a searchable list such as the Explorer. Focus an editor or the Claude panel and press it again. Requires Claude Code v2.1.221 or later |
| Rename Session Tab | - | Rename the session in the active Claude tab. Requires Claude Code v2.1.257 or later |
| Add Session Tab to Group | - | Add the session in the active Claude tab to a [session group](#organize-sessions-into-groups) you pick or create. Requires Claude Code v2.1.257 or later |
| Mark Session as Unread | - | Mark the session in the active Claude tab as unread in the sessions list. Requires Claude Code v2.1.257 or later |
| `claude-vscode.toggleDictation` | `Cmd+D` (Mac) / `Ctrl+D` (Windows/Linux) | Start or stop [voice dictation](https://code.claude.com/docs/en/voice-dictation.md). The shortcut requires Claude to be focused. This command isn't in the Command Palette |
| Show Logs | - | View extension debug logs |
| Logout | - | Sign out of your Anthropic account |

### Toggle focus and open tabs on Windows

To toggle focus with `Alt+Y` or open a new tab with `Shift+Alt+Y`, you need Claude Code v2.1.335 or later. If the Extensions view shows an earlier [extension version](#install-the-extension), update the extension there.

When VS Code on Windows connects to WSL, an SSH host, or a dev container, use the same two shortcuts.

### Launch a VS Code tab from other tools

The extension registers a URI handler at `vscode://anthropic.claude-code/open`. Use it to open a new Claude Code tab from your own tooling: a shell alias, a browser bookmarklet, or any script that can open a URL. If VS Code isn't already running, opening the URL launches it first. If VS Code is already running, the URL opens in whichever window is currently focused.

Invoke the handler with your operating system's URL opener.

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
>
> The `xdg-open` command comes from the `xdg-utils` package. If the shell reports it isn't found, see [xdg-open is not found on Linux](https://code.claude.com/docs/en/deep-links.md#xdg-open-is-not-found-on-linux).

> [tab] Windows
>
> In PowerShell:
>
> ```powershell theme={null}
> Start-Process "vscode://anthropic.claude-code/open"
> ```
>
> In `cmd.exe`, `start` treats its first quoted argument as a window title, so pass an empty title before the URL:
>
> ```cmd theme={null}
> start "" "vscode://anthropic.claude-code/open"
> ```

The handler accepts two optional query parameters:

| Parameter | Description |
| - | - |
| `prompt` | Text to pre-fill in the prompt box. Must be URL-encoded. The prompt is pre-filled but not submitted automatically. |
| `session` | ID of a session to resume, from the folder open in VS Code. With Claude Code v2.1.300 or later, a session from the main checkout or a [worktree](https://code.claude.com/docs/en/worktrees.md) of that folder's repository also resumes. If the session isn't found, a fresh conversation starts instead. If the session is already open in a tab, that tab is focused. To capture a session ID programmatically, see [Continue conversations](https://code.claude.com/docs/en/headless.md#continue-conversations). |

For example, to open a tab pre-filled with "review my changes":

```text theme={null}
vscode://anthropic.claude-code/open?prompt=review%20my%20changes
```

The extension also handles `vscode://anthropic.claude-code/install-plugin`, which [opens the plugin dialog on one plugin](#share-a-plugin-install-link). To launch a terminal session instead of a VS Code tab, use the CLI's `claude-cli://` handler. See [Launch sessions from links](https://code.claude.com/docs/en/deep-links.md).

## Configure settings

You configure the extension in VS Code's extension settings and the Claude Code settings file:

* **Extension settings** in VS Code: control the extension's behavior within VS Code. Open with `Cmd+,` (Mac) or `Ctrl+,` (Windows/Linux), then go to **Extensions > Claude Code**.
* **Claude Code settings** in `~/.claude/settings.json`: shared between the extension and CLI. Use it for allowed commands, environment variables, hooks, and MCP servers. With Claude Code v2.1.283 or later, you can also use it as one input to the permission mode conversations start in. On earlier versions, you can do this only on Pro, Max, Ultra, and Team plans. [Switch permission modes](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes) lists the order. See [Settings](https://code.claude.com/docs/en/settings.md) for details.

> [!TIP]
>
> Add `"$schema": "https://json.schemastore.org/claude-code-settings.json"` to your `settings.json` to get autocomplete and inline validation for all available settings directly in VS Code.

### Extension settings

VS Code reads `initialPermissionMode` from your user settings and ignores workspace values. Before v2.1.225, VS Code defaulted the setting to `default` and applied workspace values.

| Setting | Default | Description |
| - | - | - |
| `useTerminal` | `false` | Launch Claude in terminal mode instead of graphical panel |
| `initialPermissionMode` | - | Controls approval prompts for new conversations: `default`, `plan`, `acceptEdits`, or `bypassPermissions`. `manual` is an alias for `default` and selects the mode labeled **Manual** in the mode indicator. When you leave it unset, the extension chooses the starting permission mode as described in [Switch permission modes](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes). |
| `preferredLocation` | `panel` | Where Claude opens: `sidebar` (right) or `panel` (editor tab) |
| `lockEditorGroups` | `true` | [Lock the editor groups Claude starts for its tabs](#choose-where-claude-lives), so files you open while a Claude tab is focused go to another group. Requires Claude Code v2.1.274 or later |
| `openSessionsInActiveGroup` | `false` | When no editor group has Claude tabs, use the active group for tabs you open from the sessions list. Requires Claude Code v2.1.335 or later |
| `autosave` | `true` | Auto-save files before the Read, Edit, and Write tools run |
| `attachOpenFile` | `true` | Add the file that is open in the editor to your messages and show it in the prompt box. When off, the file is added only along with text you select. Requires Claude Code v2.1.271 or later |
| `attachSelection` | `true` | Add the text you select in the editor to your messages and show it in the prompt box. When off, you can still [add a selection as an @-mention](#automatic-context-from-your-selection-and-open-file). Requires Claude Code v2.1.300 or later |
| `showFixActions` | `true` | Show **Fix with Claude Code** on editor errors, warnings, and failed tests. Selecting it puts a fix request in the prompt box. Requires Claude Code v2.1.331 or later |
| `useCtrlEnterToSend` | `false` | Use Ctrl/Cmd+Enter instead of Enter to send prompts |
| `scrollToBottomOnSend` | `true` | Scroll the conversation to the bottom when you send a message. When off, the conversation stays where you left it. Requires Claude Code v2.1.275 or later |
| `pinPrompt` | `true` | Keep your message pinned at the top while you scroll through Claude's reply. Requires Claude Code v2.1.330 or later |
| `showMessageTimestamps` | `true` | Show when each message was sent. A date line marks where the day changes. Requires Claude Code v2.1.284 or later. Before v2.1.290, the default was `false` |
| `promptSuggestions` | `true` | Show a [suggested next prompt](#use-or-turn-off-suggested-prompts) in the chat panel's prompt box after Claude replies. Requires Claude Code v2.1.326 or later |
| `spinnerVerbs` | `{"mode": "append", "verbs": []}` | Set the verbs the conversation spinner rotates through while a turn runs, with the same `mode` and `verbs` fields as the CLI's [`spinnerVerbs`](https://code.claude.com/docs/en/settings-reference#spinnerverbs). |
| `escapeStopsClaude` | `true` | Stop Claude mid-turn with `Esc`. When off, click **Stop** instead. `Esc` still closes menus and declines permission requests and questions. Requires Claude Code v2.1.330 or later |
| `contextUsageThreshold` | `50` | Show the context indicator when context usage exceeds this percentage. Requires Claude Code v2.1.330 or later |
| `enableNewConversationShortcut` | `false` | Enable Cmd/Ctrl+N to start a new conversation |
| `enableReopenClosedSessionShortcut` | `true` | Use Cmd/Ctrl+Shift+T to [reopen the most recently closed Claude session tab](#vs-code-commands-and-shortcuts). |
| `archiveInactiveSessions` | `14` | [Archive a session automatically](#resume-past-conversations) after this many days without activity: `1`, `2`, `7`, or `14`. Set `0` to turn it off. Requires Claude Code v2.1.265 or later |
| `continueAfterReload` | `true` | After a window reload, Claude [continues the step that was interrupted](#continue-conversations-after-a-reload) in the restored session. Requires Claude Code v2.1.274 or later |
| `hideOnboarding` | `false` | Hide the onboarding checklist (graduation cap icon) |
| `focusView` | `false` | Hide tool calls, tool results, and thinking behind expandable rows, leaving your prompts and Claude's responses. Claude's latest to-do list stays visible; this requires Claude Code v2.1.225 or later. You can also toggle Focus view from the command menu. Requires Claude Code v2.1.221 or later |
| `newLook` | [Varies by install](#turn-the-new-look-on-or-off) | [Switch the design of the chat panel and the sessions list](#turn-the-new-look-on-or-off). Requires a window reload and Claude Code v2.1.333 or later |
| `respectGitIgnore` | `true` | Exclude files that match `.gitignore` patterns from @-mention suggestions for workspace-relative paths and from [selection context](#selected-text-from-excluded-or-ignored-files) |
| `usePythonEnvironment` | `true` | Activate the workspace's Python environment when running Claude. Requires the Python extension. |
| `environmentVariables` | `[]` | Set environment variables for the Claude process. Use Claude Code settings instead for shared config. A [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) entry applies only when its value is an absolute path; the extension doesn't expand `~` and ignores a relative value. |
| `disableLoginPrompt` | `false` | Skip authentication prompts (for third-party provider setups) |
| `allowDangerouslySkipPermissions` | `false` | Adds Bypass permissions to the mode selector. Use it only in sandboxes with no internet access. |
| `claudeProcessWrapper` | - | Executable used to launch the Claude process. The bundled binary path is passed as an argument when present. Set this to a separately installed `claude` binary if the extension build doesn't include one for your platform. |

## Use third-party providers

By default, Claude Code connects directly to Anthropic's API. If you use Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry to access Claude, configure the extension to use your provider instead:

**1. Disable login prompt**

Open the [Disable Login Prompt setting](vscode://settings/claudeCode.disableLoginPrompt) and check the box.

You can also press `Cmd+,` on Mac or `Ctrl+,` on Windows/Linux to open VS Code settings, search for "Claude Code login", and check **Disable Login Prompt**.

**2. Configure your provider**

Follow the setup guide for your provider:

* [Claude Code on Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)
* [Claude Code on Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md)
* [Claude Code on Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md)

Set provider variables such as `CLAUDE_CODE_USE_FOUNDRY` in the [`env`](https://code.claude.com/docs/en/settings-reference#env) block of `~/.claude/settings.json` so the VS Code extension and the CLI share them.

On a third-party provider, the extension doesn't offer features that require a claude.ai account, such as plan usage bars, [voice dictation](https://code.claude.com/docs/en/voice-dictation.md), and the Cloud tab for [cloud sessions](#resume-cloud-sessions-from-claude-ai). For what the Account & usage dialog shows on these sign-ins, see [Check account and usage](#check-account-and-usage).

A claude.ai sign-in left over from an earlier `/login` stays unused: the extension doesn't send it with any request.

## Sign in to a Claude apps gateway

Once your machine's settings [name the gateway](https://code.claude.com/docs/en/claude-apps-gateway#set-the-gateway-url), you can sign in to a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) from the Claude Code panel. Requires Claude Code v2.1.316 or later.

1. If the panel opens on a chat, type `/` in the prompt box and select **Sign in to Cloud gateway**. If that isn't listed, select **Switch account**.
2. On the sign-in screen, click **Cloud gateway**.
3. Compare the gateway URL and any certificate fingerprint you're shown with what your administrator published. If either differs, click **Cancel sign-in** and tell your administrator. Otherwise, click **Sign in** for the URL and **Yes, trust this gateway** for the fingerprint.
4. On the page that opens in your browser, check that the code matches the one in the panel. If it does, continue and sign in with your work account. If it doesn't, close the page and tell your administrator.

If the sign-in screen shows a message that ends with `managed by your organization and must be completed in the terminal.`, update the extension. If the message stays, or you'd rather not update, [install the CLI](https://code.claude.com/docs/en/setup.md), click **Run `claude` in terminal**, and run `/login` there.

## Use a screen reader

The extension's chat panel works with screen readers. You don't need to turn anything on: the extension announces conversation activity for every user, with no visual change. This is separate from the CLI's opt-in [screen reader mode](https://code.claude.com/docs/en/accessibility.md), which adapts the terminal interface.

Screen reader support in the chat panel requires Claude Code v2.1.236 or later.

During a conversation, the extension announces:

* **Claude's replies**: the extension announces each reply once, when it's complete, and stays silent while text streams in. Your screen reader reads code blocks as a line-count summary, reads links by their label, and reads tables cell by cell; the full reply stays readable in the transcript.
* **Permission requests and questions**: the extension announces a request when its permission prompt appears, naming the tool Claude wants to use. It announces in the same way when Claude asks you a question and when Claude finishes a plan and waits for your review.
* **Status changes**: the extension announces when Claude starts working, when Claude is ready for your input, and when Claude Code starts compacting the conversation. If you send a prompt while the session's [SessionStart](https://code.claude.com/docs/en/hooks.md#sessionstart) hooks are still running, your screen reader also says "Running start-up hooks."
* **Queued messages**: when you send a message while Claude is working, the extension announces "Message queued." for that message.
* **Errors and model prompts**: the extension announces errors in the conversation, and announces when the [usage-credits consent prompt](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits) or the [flagged-request prompt](https://code.claude.com/docs/en/model-config.md#ask-before-switching) appears.

While Claude works, your screen reader reads a text label in place of the progress spinner's animation.

### Use the chat panel from the keyboard

Each turn in the transcript starts with a visually hidden heading labeled with the prompt that started the turn. Use your screen reader's heading navigation to jump between turns.

Within a turn, your screen reader announces whose message you're on as you move through it:

* **Your messages**: "You"
* **Claude's messages**: "Claude"
* **Tool steps**: "Claude" plus the tool name, such as "Claude, Bash"
* **Thinking blocks**: "Claude, thinking"

Because the extension exposes the transcript as a labeled region, you can also move focus to the transcript itself with `Tab` and read it at your own pace. To move focus to the newest message or a waiting permission prompt instead, run **Claude Code: Focus Last Message** from the [Command Palette](#vs-code-commands-and-shortcuts).

When a permission prompt option saves a permission rule or directory access, its label names where the approval is saved, such as "all projects" or "this session". You can change the destination with the keyboard or a click:

* With that option focused, press the `Left` or `Right` arrow key. The extension announces each destination as you move to it. The arrow keys require Claude Code v2.1.268 or later.
* Click the destination in the label.

## VS Code extension vs. Claude Code CLI

Claude Code is available as both a VS Code extension (graphical panel) and a CLI (command-line interface in the terminal). Some features are only available in the CLI. If you need a CLI-only feature, run `claude` in VS Code's integrated terminal. This requires the [standalone CLI install](https://code.claude.com/docs/en/setup.md): the extension does not add `claude` to your PATH. See [Run CLI in VS Code](#run-cli-in-vs-code).

| Feature | CLI | VS Code Extension |
| - | - | - |
| Commands and skills | [All](https://code.claude.com/docs/en/commands.md) | Subset (type `/` to see available) |
| MCP server config | Yes | Yes: [add and manage servers](#connect-to-external-tools-with-mcp) with `/mcp` in the chat panel |
| Checkpoints | Yes | Yes |
| `!` Bash shortcut | Yes | No |

### Run CLI in VS Code

To use the CLI while staying in VS Code, press `` Ctrl+` `` on Windows/Linux or `` Cmd+` `` on Mac to open the integrated terminal, then run `claude`.

To get features like diff viewing and diagnostic sharing, connect the CLI to the extension from the integrated terminal or an external terminal:

* **Integrated terminal**: [install the extension](#install-the-extension), then start `claude`. The CLI connects automatically. Claude Code v2.1.318 or later doesn't install the extension for you, so until you install it, `/ide` reports "No available IDEs detected" and `/status` shows the IDE as "Not connected".
* **External terminal**: run `/ide` inside Claude Code to connect to VS Code. If VS Code is running without the extension, `/ide` installs it, unless you turned off [`autoInstallIdeExtension`](https://code.claude.com/docs/en/settings-reference#autoinstallideextension).

Installing the extension does not put `claude` on your shell PATH. The extension bundles a private copy of the CLI for its chat panel, but typing `claude` in a terminal requires the [standalone CLI install](https://code.claude.com/docs/en/setup.md). Run the install once and the commands on this page, including `claude mcp add` and `claude --resume`, work in any terminal. If `claude` is still not found after installing, [verify your PATH](https://code.claude.com/docs/en/troubleshoot-install.md#verify-your-path).

### Switch between extension and CLI

The extension and CLI share the same conversation history. To continue an extension conversation in the CLI, run `claude --resume` in the terminal. This opens an interactive picker where you can search for and select your conversation.

## Connect to external tools with MCP

MCP (Model Context Protocol) servers give Claude access to external tools, databases, and APIs.

To manage MCP servers without leaving VS Code, type `/mcp` in the chat panel. From the dialog that opens, you can:

* Add servers
* Remove servers saved at the local, user, or project [scope](https://code.claude.com/docs/en/mcp.md#mcp-installation-scopes)
* Enable or disable servers
* Reconnect to a server
* Manage OAuth authentication

Adding and removing servers in the dialog requires Claude Code v2.1.261 or later.

You can also run `claude mcp add` in VS Code's integrated terminal (`` Ctrl+` `` or `` Cmd+` ``). The dialog and the terminal command save to the same MCP configuration, and changes from either take effect in conversations you start afterwards. The example below adds GitHub's remote MCP server, which authenticates with a [personal access token](https://github.com/settings/personal-access-tokens) passed as a header:

```bash theme={null}
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

Replace `YOUR_GITHUB_PAT` with your personal access token. The `claude mcp add` command saves the configuration without validating credentials, so a placeholder value is accepted here but the server fails to connect later. To verify the connection, start a new conversation, type `/mcp`, and check that the server shows **Connected**. A server with bad credentials shows **Failed**.

Once configured, ask Claude to use the tools (for example, "Review PR #456").

> [!NOTE]
>
> To find servers to connect, see [Find and build MCP servers](https://code.claude.com/docs/en/mcp.md#find-and-build-mcp-servers).

## The built-in IDE MCP server

When the extension is active, it runs a local MCP server that the CLI connects to automatically. Through this server, the CLI:

* Opens diffs in VS Code's native diff viewer
* Reads your current selection for `@`-mentions
* Asks VS Code to execute cells when you're working in a Jupyter notebook

The server is named `ide` and is hidden from `/mcp` because there's nothing to configure. If your organization uses a `PreToolUse` hook to allowlist MCP tools, though, you'll need to know it exists.

**Selection and open-file context.** While connected, the CLI includes your current editor selection and the path of the active file as context on each prompt you send. The transcript shows a `⧉ Selected N lines from <file>` line when this happens. These cases change that context:

* **[Attach Selection setting](#keep-your-selection-and-open-file-out-of-your-messages) off**: the CLI doesn't include your selection as context.
* **Attach Open File setting off**: the CLI includes the active file's path only when it also includes a selection.
* **Queued messages**: if you [queue a message while Claude works](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works), it keeps the selection you had when you pressed `Enter`, whatever you select afterward.
* **Sensitive files**: to exclude a sensitive file such as `.env`, add a [`Read` deny rule](https://code.claude.com/docs/en/permissions#read-and-edit) for its path. A matching deny rule prevents both the selected text and the open-file notice for that file from reaching Claude.

**Transport and authentication.** The server binds to `127.0.0.1` on a random port in the range 10000–65535, and the port is not configurable. The transport and the auth token work as follows:

* **Transport**: unencrypted `ws://`. Because the socket is loopback-only, any process that could capture the traffic can also read the token from the lock file, so TLS would not add protection.
* **Auth token**: each extension activation generates a fresh random auth token and writes it to a lock file at `~/.claude/ide/<port>.lock`. The CLI must present the token as the `X-Claude-Code-Ide-Authorization` header to connect.
* **Lock file permissions**: the lock file has `0600` permissions in a `0700` directory, so only the user running VS Code can read it. If `CLAUDE_CONFIG_DIR` is set, the lock file is written to `$CLAUDE_CONFIG_DIR/ide/` instead.

**Tools exposed to the model.** Only two of the server's tools are visible to the model. The CLI filters out the rest before the tool list reaches Claude.

| Tool name (as seen by hooks) | What it does | Read-only |
| - | - | - |
| `mcp__ide__getDiagnostics` | Returns language-server diagnostics: the errors and warnings in VS Code's Problems panel. Optionally scoped to one file. | Yes |
| `mcp__ide__executeCode` | Runs Python code in the active Jupyter notebook's kernel. See confirmation flow below. | No |

**Diagnostics in the chat panel.** In the chat panel, with Claude Code v2.1.285 or later, Claude reads VS Code's Problems panel through a separate built-in server named `claude-vscode`. Claude can ask it for the current errors and warnings in one file, or in every file VS Code has diagnostics for.

Hooks and permission rules see the chat panel's diagnostics tool as `mcp__claude-vscode__getDiagnostics`. To cover diagnostics in both the CLI and the chat panel, name both `mcp__ide__getDiagnostics` and `mcp__claude-vscode__getDiagnostics` in your hook or rule.

This `settings.json` example blocks both tools by name with [deny rules](https://code.claude.com/docs/en/permissions.md#mcp):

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

**Jupyter execution always asks first.** `mcp__ide__executeCode` can't run anything silently. Each call goes through these steps:

1. The code is inserted as a new cell at the end of the active notebook.
2. VS Code scrolls the cell into view.
3. A native Quick Pick asks you to **Execute** or **Cancel**.

Cancelling, or dismissing the picker with `Esc`, returns an error to Claude and nothing runs. The tool also refuses outright when there's no active notebook, when the Jupyter extension (`ms-toolsai.jupyter`) isn't installed, or when the kernel isn't Python.

> [!NOTE]
>
> The Quick Pick confirmation is separate from `PreToolUse` hooks. An allowlist entry for `mcp__ide__executeCode` lets Claude *propose* running a cell; the Quick Pick inside VS Code is what lets it *actually* run.

## Fix common issues

Sign-in, network, and launch errors have their own entries on the install troubleshooting and error reference pages.

The following table links messages and symptoms to their entries:

| What you see | Where to go |
| - | - |
| `API Error: 403 Request not allowed` after you sign in | [403 Forbidden after login](https://code.claude.com/docs/en/troubleshoot-install.md#403-forbidden-after-login) |
| `Not logged in · Please run /login` | [The Claude Code panel asks you to sign in](#the-claude-code-panel-asks-you-to-sign-in) |
| You're asked to sign in again after you already signed in | [Not logged in or token expired](https://code.claude.com/docs/en/troubleshoot-install.md#not-logged-in-or-token-expired) |
| A message that ends with `managed by your organization and must be completed in the terminal.` | [Sign in to a Claude apps gateway](#sign-in-to-a-claude-apps-gateway) |
| Cloud provider credentials work in your terminal but not in the extension | [Bedrock, Agent Platform, or Foundry credentials not loading](https://code.claude.com/docs/en/troubleshoot-install.md#bedrock-agent-platform-or-foundry-credentials-not-loading) |
| `SSL certificate verification failed` or `Self-signed certificate detected` | [SSL certificate errors](https://code.claude.com/docs/en/errors.md#ssl-certificate-errors) |
| `Dictation error: Couldn’t connect to the speech service` behind a proxy | [Dictation or the Cloud tab fails behind a TLS-inspecting proxy](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| `Dictation error: WebSocket error:` followed by a certificate error such as `unable to get local issuer certificate` | [Dictation or the Cloud tab fails behind a TLS-inspecting proxy](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| On the Cloud tab behind a proxy: `Cloud sessions could not be loaded` / `Cloud sessions could not be read right now` / `Your organization's policy could not be checked` / `Couldn’t load cloud sessions` / `Remote server is not connected` | [Dictation or the Cloud tab fails behind a TLS-inspecting proxy](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| `Claude Code process exited with code 1`, or another code | [Claude Code process exited with code N](https://code.claude.com/docs/en/errors.md#claude-code-process-exited-with-code-n) |
| `Claude Code didn’t finish starting in time` / `Claude Code did not finish starting` / `Subprocess initialization did not complete within 60000ms` | [Subprocess initialization did not complete within 60000ms](https://code.claude.com/docs/en/errors.md#subprocess-initialization-did-not-complete-within-60000ms) |
| `Could not locate the Claude CLI on PATH` | [Could not locate the Claude CLI on PATH](https://code.claude.com/docs/en/errors.md#could-not-locate-the-claude-cli-on-path) |
| `The connection to Claude Code ended. Your message may not have been processed` / `The connection to Claude Code ended before this message completed` | [The connection to Claude Code ended](https://code.claude.com/docs/en/errors.md#the-connection-to-claude-code-ended-before-this-message-completed) |
| `The Claude Code program for this computer, the <build> build, could not be found` / `Claude Code couldn’t start. The program for this computer, the <build> build, couldn’t be found` | [The Claude Code program for this computer could not be found](https://code.claude.com/docs/en/errors.md#the-claude-code-program-for-this-computer-could-not-be-found) |
| `Couldn’t set the model: Settings file is not valid JSON` / `Failed to set model: Settings file is not valid JSON` | [Fix a broken settings file](https://code.claude.com/docs/en/settings.md#fix-a-broken-settings-file) |
| `claude` isn't found in VS Code's integrated terminal | [Run CLI in VS Code](#run-cli-in-vs-code) |

### Extension won't install

* Ensure you have a compatible version of VS Code (1.94.0 or later)
* Check that VS Code has permission to install extensions
* Try installing directly from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)

### The Claude Code panel asks you to sign in

The Claude Code panel can ask you to sign in after you've signed in, or when you have an API key set in your shell:

* **You see Not logged in · Please run /login**: the extension reopens the sign-in screen automatically. If it doesn't appear, run **Developer: Reload Window** from the Command Palette.
* **You set `ANTHROPIC_API_KEY` in your shell**: VS Code may not have inherited your shell environment. Launch VS Code from a terminal with `code .` so it inherits your environment variables, or sign in with your Claude account.

### Spark icon not visible

The Spark icon appears in the **Editor Toolbar** (top-right of editor) when you have a file open. If you don't see it:

1. **Open a file**: The icon requires a file to be open.
2. **Check VS Code version**: Requires 1.94.0 or later. Check under **Help > About**
3. **Restart VS Code**: Run "Developer: Reload Window" from the Command Palette
4. **Disable conflicting extensions**: Temporarily disable other AI extensions (Cline, Continue, etc.)
5. **Check workspace trust**: The extension doesn't work in Restricted Mode

To open Claude Code without the Editor Toolbar icon, use the [Status Bar, Activity Bar, or Command Palette](#other-ways-to-open-claude-code).

### Cmd+Esc does nothing on macOS

On macOS Tahoe and later, the system Game Overlay shortcut is bound to `Cmd+Esc` by default and intercepts the keypress before it reaches VS Code. To free the shortcut:

1. Open System Settings
2. Go to Keyboard, then Keyboard Shortcuts, then Game Controllers
3. Clear the Game Overlay checkbox

Alternatively, rebind the extension to a different key: open the VS Code [Keyboard Shortcuts editor](https://code.visualstudio.com/docs/configure/keybindings) (`Cmd+K Cmd+S`), search for `Claude Code: Focus Input`, and assign a new binding. If the command appears more than once in the results, assign the same keybinding to each row.

### Ctrl+J adds a new line in the prompt box

To stop `Ctrl+J` from adding a new line in the prompt box, [unbind the key](https://code.claude.com/docs/en/keybindings.md#unbind-default-shortcuts) in Claude Code's `keybindings.json` file. The extension reads this file in version 2.1.309 or later, so update an older extension in the Extensions view first.

This example is the whole file with the one entry that unbinds the key, `"ctrl+j": null` in a `Chat` block:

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

The file goes in your Claude Code configuration directory, which is `~/.claude` unless you moved it with `CLAUDE_CONFIG_DIR`. Create the file there, or update the file you already have:

* **No `keybindings.json` yet**: create it with exactly the content of the example
* **A `keybindings.json` with no `Chat` block**: add the example's `Chat` block to the top-level `bindings` array, at any position
* **A `Chat` block with no `"ctrl+j"` line**: add `"ctrl+j": null` to that block's `bindings`
* **A `Chat` block that already has a `"ctrl+j"` line**: change that line's value to `null`

After you save the file, pressing `Ctrl+J` in the prompt box adds no new line.

If `Ctrl+J` still adds a line in the prompt box, run these two commands from the Command Palette in order:

1. **Developer: Reload Window**, then press `Ctrl+J` in the prompt box again
2. **Claude Code: Show Logs**, then look for a warning that includes `Ctrl+J in the chat input still inserts a newline`. Correct the problem it reports in the file it names, save the file, and press `Ctrl+J` again.

If the log has no such warning, check that the file is in your Claude Code configuration directory and that its `Chat` block sets `"ctrl+j"` to `null`. [Report the issue](https://github.com/anthropics/claude-code/issues) if `Ctrl+J` still adds a line.

### The Claude Code panel is blank or couldn't load

If the Claude Code panel opens but shows nothing at all, not even the prompt box, update the extension to v2.1.309 or later in the Extensions view. Then run **Developer: Reload Window** from the Command Palette. If you then see a `Claude Code couldn’t load` notice, work through the steps it lists in order.

If the panel still doesn't load, open the extension's log and [report the issue](https://github.com/anthropics/claude-code/issues) with a copy of it:

* **Still blank on v2.1.309 or later**: open the log with **Claude Code: Show Logs** from the Command Palette
* **The notice's steps didn't help**: click **Show logs** in the notice to open the log

### A resumed conversation is blank at first

When you [resume a past conversation](#resume-past-conversations) or one [comes back after a reload](#continue-conversations-after-a-reload), its messages can stay blank while the conversation's Claude Code process starts. After about a second, `Waiting for your plugins…` or `Starting Claude Code…` appears in the empty space.

You don't need to do anything. The messages appear once the process has started and confirmed that no plugin needs to check them first, or after 20 seconds if starting takes longer.

### The panel stops responding each time a reload reopens a conversation

If the whole panel crashes, freezes, or shows only `Something went wrong` each time you reload and your conversation comes back, update the extension to v2.1.301 or later. Then reload the window or restart VS Code again. After the conversation fails to finish opening twice in a row, you get a new chat in its place, with a notice that [it was not reopened](#a-conversation-was-not-reopened).

### A formula shows as raw LaTeX

If none of the math in Claude's responses is typeset, check the extension's version in the Extensions view, because [math rendering](#latex-math-in-responses) requires version 2.1.301 or later. If you use [terminal mode](#switch-to-terminal-mode), which doesn't typeset math whatever the version, uncheck the [Use Terminal setting](vscode://settings/claudeCode.useTerminal) so that Claude Code opens in the chat panel instead.

If one formula shows as written while others near it are typeset, check it for these causes:

* **The formula is inline and the panel doesn't treat it as math**: ask Claude to send it again as a `$$` block on its own lines. The panel leaves an inline formula as written when the text between its `$…$` delimiters:
  * Is more than simple arithmetic yet has no character such as `=`, `+`, or `^` to mark it as math, as in `$O(n log n)$`
  * Starts with a digit and has no such character, as in `$30$` and `$1/N$`
  * Has spaces inside the dollar signs, as in `$ x^2 $`
  * Is longer than 1,024 characters on v2.1.339 or later, or 60 characters on earlier versions
  * Is split across two lines. A `\(…\)` formula split across two lines isn't typeset either.
* **The formula has a TeX syntax error**: ask Claude to rewrite it with the error corrected.
* **The formula defines a macro**: a formula with a macro definition such as `\newcommand` or `\def` shows as written. Ask Claude to rewrite it without the macro.
* **The formula contains an unescaped `%`**: ask Claude to rewrite it with `\%` for a percent sign.
* **The formula is too large**: a formula longer than 8,192 characters, or one whose typeset output would be far larger than its TeX source, shows as written. Ask Claude to split it into smaller formulas or to write it more compactly.
* **The formula follows a large amount of math**: within one block of text in a response, the panel typesets formulas in order up to a limit. A later formula that would go past the limit shows as written. Ask Claude to send the formula you need again by itself.

### Dictation or the Cloud tab fails behind a TLS-inspecting proxy

When dictation or the Cloud tab fails behind a TLS-inspecting proxy, set the [`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/en/network-config#custom-ca-certificates) variable in the `env` block of `~/.claude/settings.json`. Set the variable to the path of a PEM file with your proxy's root CA certificate, which your IT team can give you. Check the microphone button, the Cloud tab, or the logs for one of these messages:

* **Dictation**: the microphone button shows `Dictation error: Couldn’t connect to the speech service`. Run **Claude Code: Show Logs** from the [Command Palette](#vs-code-commands-and-shortcuts) and search the output for `Speech-to-text error`. If the newest matching line shows a certificate error such as `unable to get local issuer certificate`, add your proxy's CA certificate. Before v2.1.336, the button showed `Dictation error: WebSocket error:` followed by the error text.
* **[Cloud tab](#resume-cloud-sessions-from-claude-ai)**: you see a message such as `Cloud sessions could not be loaded`, `Cloud sessions could not be read right now`, or `Your organization's policy could not be checked`.
* **Log warning**: a warning naming `an authority that Claude Code does not trust` reports a certificate error. Behind a TLS-inspecting proxy, set `NODE_EXTRA_CA_CERTS` in `env` in `~/.claude/settings.json`. Versions before v2.1.309 don't log this warning.

#### Add your proxy's CA certificate

This fix requires extension version 2.1.307 or later, so update the extension first. Then set `NODE_EXTRA_CA_CERTS` to the certificate file's full path, written without `~`. For a Windows path, write each backslash twice in `settings.json`, as in `C:\\certs\\example-ca.pem`.

> [!NOTE]
>
> In a window connected to WSL, an SSH host, a dev container, or another system, save the certificate file and edit `~/.claude/settings.json` on that system, not on your local computer.

This example names a certificate file at the Linux or macOS path `/etc/ssl/certs/example-ca.pem`:

```json ~/.claude/settings.json theme={null}
{
  "env": {
    "NODE_EXTRA_CA_CERTS": "/etc/ssl/certs/example-ca.pem"
  }
}
```

Save `settings.json`, then retry the feature that failed:

* **Dictation**: start a recording.
* **Cloud tab**: run **Developer: Reload Window** from the Command Palette and open the tab. Then click **Reconnect** if you see it.

If the error comes back, run **Claude Code: Show Logs** and search the output for `NODE_EXTRA_CA_CERTS`. If Claude Code can't use your certificate file, read the reason on the matching line.

This table shows what to do for the places where you set `NODE_EXTRA_CA_CERTS`:

| Where you set it | What to do |
| - | - |
| The environment VS Code was started with | Correct or remove the value, then restart VS Code |
| `env` in `~/.claude/settings.json` | Correct the value or the file it names, then retry the feature that failed |
| VS Code's [`claudeCode.environmentVariables`](#extension-settings) setting, `~/.claude.json`, a project's `.claude/settings.json` or `.claude/settings.local.json`, or managed settings | Set the `NODE_EXTRA_CA_CERTS` variable in the `env` block of `~/.claude/settings.json` as well. Correct a wrong value in project settings too, and ask your administrator to correct one in managed settings |

### Claude Code never responds

If Claude Code isn't responding to your prompts:

1. **Check your internet connection**: Ensure you have a stable internet connection
2. **Start a new conversation**: Try starting a fresh conversation to see if the issue persists
3. **Try the CLI**: Run `claude` from the terminal to see if you get more detailed error messages

If problems persist, [file an issue on GitHub](https://github.com/anthropics/claude-code/issues) with details about the error.

## Uninstall the extension

To uninstall the Claude Code extension:

1. Press `Cmd+Shift+X` on Mac or `Ctrl+Shift+X` on Windows/Linux to open the Extensions view
2. Search for "Claude Code"
3. Click **Uninstall**

If you do either of these after uninstalling, the extension comes back:

* Run `/ide` from an external terminal while VS Code is running
* Start `claude` in the integrated terminal on a Claude Code version before v2.1.318

To keep the extension from coming back, do one of these, then uninstall it again if it already came back:

* Set [`autoInstallIdeExtension`](https://code.claude.com/docs/en/settings-reference#autoinstallideextension) to `false` in `~/.claude.json`
* Set [`CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL`](https://code.claude.com/docs/en/env-vars#variables) to `1` under `env` in a [settings file](https://code.claude.com/docs/en/env-vars.md#in-settings-files)
* In the integrated terminal, turn off **Auto-install IDE extension** in `/config`

To also remove extension data and reset all settings, delete the extension's storage directory for your platform.

On macOS:

```bash theme={null}
rm -rf ~/Library/"Application Support"/Code/User/globalStorage/anthropic.claude-code
```

On Linux:

```bash theme={null}
rm -rf ~/.config/Code/User/globalStorage/anthropic.claude-code
```

On Windows, in PowerShell:

```powershell theme={null}
Remove-Item -Recurse -Force "$env:APPDATA\Code\User\globalStorage\anthropic.claude-code"
```

For additional help, see the [troubleshooting guide](https://code.claude.com/docs/en/troubleshooting.md).

## Next steps

Now that you have Claude Code set up in VS Code:

* [Explore common workflows](https://code.claude.com/docs/en/common-workflows.md) to get the most out of Claude Code
* [Set up MCP servers](https://code.claude.com/docs/en/mcp.md) to extend Claude's capabilities with external tools. Add and manage them with `/mcp` in the chat panel.
* [Configure Claude Code settings](https://code.claude.com/docs/en/settings.md) to customize allowed commands, hooks, and more. These settings are shared between the extension and CLI.
* [Review security safeguards](https://code.claude.com/docs/en/security.md) and [data usage](https://code.claude.com/docs/en/data-usage.md) for Claude Code
