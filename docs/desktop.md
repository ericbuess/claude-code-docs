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

# Desktop application

> Reference for the Code tab in Claude Desktop: parallel sessions, diff review, app previews, computer use, connectors, and enterprise configuration.

In the Claude Desktop app, Claude Code is the **Code** tab. The app also has chat and [Cowork](https://claude.com/product/cowork), which handles longer agentic work. This page is the reference for the Code tab.

> [card] [Download for macOS](https://claude.ai/claude-code/desktop-download?platform=mac\&utm_source=claude_code\&utm_medium=docs)
>
> Universal build for Intel and Apple Silicon

> [card] [Download for Windows](https://claude.ai/claude-code/desktop-download?platform=win\&utm_source=claude_code\&utm_medium=docs)
>
> For x64 processors, and ARM64 on Windows 11

> [card] [Get Claude for Linux (beta)](https://code.claude.com/docs/en/desktop-linux.md)
>
> apt or .deb for Ubuntu and Debian

To install on Windows 10 with an ARM64 processor, download the [ARM64 installer](https://claude.ai/claude-code/desktop-download?platform=win-arm64\&utm_source=claude_code\&utm_medium=docs). On Linux, install with apt; see [Claude Desktop on Linux](https://code.claude.com/docs/en/desktop-linux.md).

After installing, launch Claude, sign in, and click the **Code** tab. For a walkthrough of your first session, see the [Get started guide](https://code.claude.com/docs/en/desktop-quickstart.md).

In the Code tab, each conversation is a **session** with its own chat history. The sidebar lists your sessions and lets you run several in parallel. Within a session you can:

* [Review and comment on diffs](#review-changes-with-diff-view), then [watch the resulting PR through CI](#monitor-pull-request-status)
* [Preview your running app](#preview-your-app) in the Browser pane while Claude verifies its own changes, and [open external sites](#browse-external-sites) alongside it
* Watch Claude [run and test your iOS app](https://code.claude.com/docs/en/desktop-ios-simulator.md) in the iOS Simulator pane
* [Arrange panes](#arrange-your-workspace) for the chat, diff, browser, terminal, and file editor side by side
* Ask a [side question](#ask-a-side-question-without-derailing-the-session) that uses the session's context without derailing it
* Let Claude [check on, message, or archive your other sessions](#work-across-sessions)
* [Connect external tools](#connect-external-tools) like GitHub, Slack, and Linear
* Let Claude [open apps and control your screen](#let-claude-use-your-computer)
* Run on your machine, in the [cloud](#run-long-running-tasks-in-the-cloud), or over [SSH](#ssh-sessions)

For [scheduled recurring work](https://code.claude.com/docs/en/desktop-scheduled-tasks.md), [keyboard shortcuts](#keyboard-shortcuts), or [sending tasks from your phone](https://code.claude.com/docs/en/mobile.md), see the linked pages and sections. If you already use the terminal-based CLI, see the [CLI comparison](#coming-from-the-cli) for what carries over.

## Start a session

Before you send your first message, choose the environment, project folder, and model in the row under the prompt box, and choose a permission mode:

* **Environment**: use the environment selector to choose where Claude runs. See [environment configuration](#environment-configuration).
  * If a new session shows the environment above the prompt box instead of under it, follow the [earlier layout's steps](#check-which-layout-you-have).
  * If the prompt box is in the middle of the window, follow the [centered prompt box steps](#start-a-session-from-a-centered-prompt-box).
* **Project folder**: click the project folder control, next to the environment selector, to choose the folder Claude works in.
  * **Cloud session**: select [repositories](#run-long-running-tasks-in-the-cloud) instead of a folder
  * **[Saved local or SSH environment](#create-a-saved-environment)**: the environment already has its folders. To change the folders, [edit the environment](#use-edit-or-remove-a-saved-environment).
* **Permission mode**: use the [mode selector](#choose-a-permission-mode) in the row, or the **Permission mode** option in the prompt box's **+** menu, to choose how much autonomy Claude has. You can change the permission mode during the session.
* **Model**: pick a [model](https://code.claude.com/docs/en/model-config.md#available-models) from the model picker toward the right end of the row. You can change the model during the session.

Type your task and press **Enter** to start.

### Start a session from a centered prompt box

If a new session shows the prompt box in the middle of the window, choose your folder and where Claude runs with the menus under the prompt box:

* **Project folder**: open the folder menu, the first control, then select a recent folder or the **Open a folder** option. Repositories for cloud sessions are in the **Repositories** submenu, and saved environments are in the **Environments** submenu.
* **Where Claude runs**: open the **Runs on** menu, the second control, then select **Local** or **Cloud**.
  * SSH connections and WSL distributions are in the **Other machines** submenu.
  * If you selected one folder and it's a local Git repository, the **Branch** option and **Worktree** switch are at the bottom of the **Runs on** menu.
* **Hidden Runs on menu**: to bring it back, open the folder menu and switch away from the environment you selected:
  * **On your computer or in the cloud**: select **Open a folder** and choose a folder
  * **On an SSH machine or WSL distribution**: select its name under **Environments > Other machines**

## Work with code

Give Claude the right context, control how much it does on its own, and review what it changed.

### Use the prompt box

Type what you want Claude to do and press **Enter** to send. Claude reads your project files, makes changes, and runs commands based on your [permission mode](#choose-a-permission-mode). You can redirect Claude at any point: click the stop button to interrupt immediately, or type a correction and press **Enter** to send it without stopping the running action. Claude reads the correction as soon as the current action completes and adjusts before its next step.

Click the **+** button next to the prompt box for file attachments, [skills](#use-skills), [connectors](#connect-external-tools), and [plugins](#install-plugins).

### Talk to Claude in a voice call

To start a voice call, click the **Talk to Claude** button if you see it in the prompt box. Claude answers out loud and passes your requests to the session. Answer permission prompts and plan approvals on screen. To hang up, click **End call**.

The **Talk to Claude** button has this icon:

![Talk to Claude icon: five vertical bars, tallest in the middle](https://mintcdn.com/claude-code/4KnY2PXVwLx7T7zv/images/voice-call-icon.svg?fit=max\&auto=format\&n=4KnY2PXVwLx7T7zv\&q=85\&s=43f4ee93a8165ece34f8b98e1d32860c)

Voice calls are in public beta on Pro, Max, Ultra, and Team plans. If you see the same button in a cloud session at [claude.ai/code](https://claude.ai/code), it starts a call there too.

### Accept a suggested prompt

After Claude replies, the Code tab can show a suggested next prompt as gray text in the empty prompt box. Claude Code [generates each suggestion](https://code.claude.com/docs/en/interactive-mode.md#prompt-suggestions) from your conversation with a short background request that counts toward your plan's usage limits or your API costs.

* **Use the suggestion**: press **Tab** or **Right arrow** to place it in the prompt box, edit it if you want, then press **Enter** to send it. Pressing **Enter** before you accept the suggestion doesn't send it.
* **Write your own prompt**: start typing. The suggestion shows only while the prompt box is empty and has no attached files.

Turn off **Prompt suggestions** in **Settings > Code** or **Settings > Claude Code** to stop suggestions. Each session stops showing them the next time it starts or resumes.

### Add files and context to prompts

To give Claude a file, @mention it or attach it in the prompt box:

* **@mention files**: type `@` followed by a filename to add a file to the conversation context.
  * **In a cloud session**: `@` can list files only after you send your first message. If `@` lists none, send your first message without the file, then @mention the file in your next message.
* **Attach files**: attach images, PDFs, and other files to your prompt from the **+** button next to the prompt box, or drag and drop files directly into the prompt. This is useful for sharing screenshots of bugs, design mockups, or reference documents.
  * **In a [WSL session](https://code.claude.com/docs/en/desktop-wsl.md)**: if the **+** menu shows **Add image** instead of **Add files or photos**, you can attach only images. To give Claude any other file from the session's folder, @mention it.

### Choose a permission mode

Permission modes control whether Claude asks before editing files, running commands, or both. To approve changes yourself, switch to Manual.

You can switch permission modes from whichever of these controls you see:

* The mode selector in the row under the prompt box
* The **Permission mode** option in the prompt box's **+** menu

To set a default permission mode for new local sessions, add `permissions.defaultMode` to your [settings file](https://code.claude.com/docs/en/settings.md#where-settings-live).

A mode you pick in a local session is remembered per folder and outranks a `defaultMode` in the project's `.claude/` settings. A new local session can still start in a `defaultMode` from `~/.claude/settings.json` or managed settings, so check the permission mode before your first message. If you pick Plan, it applies to this session only.

| Mode | Settings key | Behavior |
| - | - | - |
| **Manual** | `default` | Claude asks before editing files or running commands. You see a diff and can accept or reject each change. |
| **Accept edits** | `acceptEdits` | Claude auto-accepts file edits and common filesystem commands like `mkdir`, `touch`, and `mv`, but outside a cloud session still asks before running other terminal commands that aren't read-only. Use this when you trust file changes and want faster iteration. |
| **Plan** | `plan` | Claude reads files and runs commands to explore, then proposes a plan before starting the work. Good for complex tasks where you want to review the approach first. |
| **Auto** | `auto` | Claude runs without routine permission prompts; before actions such as most shell commands and network requests run, a background classifier checks that they align with your request. If the **Auto** option is grayed out or missing in the mode selector, see [Auto mode availability](#auto-mode-availability). |
| **Bypass permissions** | `bypassPermissions` | Claude skips most permission prompts. Checks can still stop [actions no mode auto-approves](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves) and desktop actions such as deleting a session, though [archiving one](#work-across-sessions) runs. Equivalent to `--dangerously-skip-permissions`. On Pro, Max, and Ultra plans, enable "Allow bypass permissions mode" in **Settings > Code** or **Settings > Claude Code**. On Team and Enterprise plans, organization policy controls it. Only use this in sandboxed containers or VMs. |

The mode selector lists [`dontAsk` mode](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) for a new local, SSH, or WSL session when you set the `permissions.defaultMode` key to `dontAsk` in one of these places:

* [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md)
* [Your computer's managed settings](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy). On Windows, [keep WSL sessions on](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop) before you add a managed settings file
* `~/.claude/settings.json`, for a local session

`dontAsk` requires Claude Desktop v18.57950.0 or later in a WSL session, and v5.11492.0 or later with a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md).

> [!TIP]
>
> Start complex tasks in Plan so Claude maps out an approach before making changes. Once you approve the plan, switch to Accept edits or Manual to execute it. See [plan mode](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode) for more on this workflow.

Cloud sessions support Accept edits, Plan, and Auto. In Accept edits mode, Claude can run most shell commands and make most file edits in most cloud sessions without asking. Bypass permissions isn't available in cloud sessions, including sessions in a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments).

Enterprise admins can restrict which permission modes are available. See [enterprise configuration](#enterprise-configuration) for details.

#### Auto mode availability

Auto mode is available to all users on the Anthropic API and requires Claude Opus 4.6 or later, Sonnet 4.6 or later, Haiku 5.5, or a [Fable model](https://code.claude.com/docs/en/model-config.md#work-with-fable). Organization administrators can turn auto mode off with the `disableAutoMode` key in [managed settings](#managed-settings).

With a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md) such as Amazon Bedrock, Microsoft Foundry, or Google Cloud's Agent Platform, formerly Vertex AI, auto mode is available for the same models. On those providers, Opus 4.6 and Sonnet 4.6 also require Claude Desktop v6.28899.2 or later. If the **Auto** option is grayed out with `Not available for the selected model` while Opus 4.6 or Sonnet 4.6 is selected, [check your version](#check-your-version) and update Desktop.

### Preview your app

Claude can start a dev server and open it in the Browser pane to verify its changes. This works for frontend web apps as well as backend servers: Claude can test API endpoints, view server logs, and iterate on issues it finds. You can ask Claude to preview at any time.

In a local session, click a link to an HTML, PDF, or video file in Claude's reply to open it in the Browser pane. In an SSH or WSL session, you can [preview an HTML file](#preview-html-files-in-ssh-and-wsl-sessions).

> [!NOTE]
>
> In an [SSH session](#ssh-sessions), Claude doesn't have the Browser pane's tools, so it can't open your app in the pane or [auto-verify](#auto-verify-changes) its changes. The pane's **Dev servers** menu and your [configured preview servers](#configure-preview-servers) aren't available either. To look at the app yourself, start its server on the remote machine, then [forward its port to your computer](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#reach-a-port-on-the-remote-machine).

If the Browser pane isn't open after Claude starts a server in a local session, click **Open** on the server's card in the chat.

From the Browser pane, you can:

* Interact with your running app directly in the Browser pane
* Watch Claude verify its own changes: it takes screenshots, inspects the DOM, clicks elements, fills forms, and fixes issues it finds
* Start or stop servers, or stop them all at once, from the **Dev servers** menu in the Browser pane's header
* Choose whether the Browser keeps cookies after you quit Desktop with **Keep cookies** in the Browser pane's **⋯** menu. In an SSH session, you lose them whichever option you choose.

Claude creates the initial server configuration based on your project. If your app uses a custom dev command, edit `.claude/launch.json` to match your setup. See [Configure preview servers](#configure-preview-servers) for the full reference.

To clear the Browser's saved data, select **Clear browsing data** in the Browser pane's **⋯** menu. To turn **Let Claude use the built-in browser** on or off, go to **Settings > Code** or **Settings > Claude Code**.

#### Preview HTML files in SSH and WSL sessions

In an [SSH](#ssh-sessions) or [WSL](https://code.claude.com/docs/en/desktop-wsl.md) session, click a link to an HTML file in Claude's reply to preview the file in the Browser pane. If charts or tables in the preview stay empty, the notice above it tells you why:

* **The notice says that scripts don't run**: before Claude Desktop v4.23118.0, these previews didn't run scripts, so update Desktop and open the file again. If Desktop is up to date and the notice stays, restart Desktop. If it still stays, scripts may be [off for your organization](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization), so ask your administrator.
* **The notice says nothing about scripts**: for example, `Parts may be missing here`. Scripts written in the file run, but a chart that loads its library from the web stays empty. If the notice has an **Export** button, select it and open the saved file in your browser, where content from the web loads.

If you closed the notice, open the file again to bring it back.

#### Turn off scripts in SSH and WSL previews for your organization

To keep [HTML previews in SSH and WSL sessions](#preview-html-files-in-ssh-and-wsl-sessions) from running scripts in the Browser pane and the [**Files** pane](#open-and-edit-files), set the [`disableRemotePreviewScripts` managed setting](#managed-settings) to `true`. Users can still browse external sites. Requires Claude Desktop v5.1231.0 or later for the Browser pane, and v7.37095.0 or later for the file pane.

> [!NOTE]
>
> To stop scripts in the Browser pane's HTML previews on versions before v5.1231.0, update Desktop, or also set `disableBrowserExternalNavigation` to `true`. Users then [can't browse external sites](#restrict-external-browsing-for-your-organization) on any computer that receives `disableBrowserExternalNavigation`. Before you set `disableBrowserExternalNavigation`, check [how it affects Cowork and chat](#external-browsing-settings-also-apply-to-cowork-and-chat). For the file pane, both keys require v7.37095.0 or later, so update Desktop.

Set each key in your [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), or in a [Claude Code MDM policy or managed settings file](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy) on the computer that runs Desktop. Desktop doesn't read these keys from the remote machine, the WSL distribution, a [`policyHelper`](https://code.claude.com/docs/en/settings-reference#policyhelper), or [Desktop's own policies](#device-management-policies). With a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), use the MDM policy or the file.

> [!WARNING]
>
> If the computer that runs Desktop receives no Claude Code managed settings yet, also set [`parentSettingsBehavior`](https://code.claude.com/docs/en/settings-reference#parentsettingsbehavior) to `"merge"` in the managed settings that you create. Desktop passes its own policy to Claude Code, and without `"merge"`, Claude Code [ignores that policy](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy) once the computer has managed settings. On Windows, if you create a managed settings file, users also lose WSL sessions until you [allow them](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop).
>
> If the computer already receives Claude Code managed settings, add the setting to those, and leave `parentSettingsBehavior` as it is there. On a computer with more than one MDM policy or managed settings file, use the [highest-ranked one](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).

Then have users restart Desktop to make sure that the setting applies, and tell them what to expect:

* **SSH and WSL files they open in the Browser pane**: the preview doesn't run scripts, so charts and tables that scripts draw stay empty
* **Browser pane previews that are running scripts**: if Desktop picks up the setting before the restart, they close. Users see a message that starts `This preview closed because scripts are turned off for previews.`
* **SSH and WSL files they open in the file pane**: an HTML file shows as code in place of its preview. Users see `HTML preview isn’t available here, so this file is shown as code.`
* **Files they export**: if a user [exports a file](#preview-html-files-in-ssh-and-wsl-sessions) and opens it in a browser, its scripts run there, with or without this setting

##### Check a computer for scripts that still run

After the restart, [open any HTML file](#preview-html-files-in-ssh-and-wsl-sessions) from an SSH or WSL session on that computer, in the Browser pane. If the notice above the preview says nothing about scripts, scripts still run there. Check [Desktop's version](#check-your-version), where you put the key, and that its value is the JSON Boolean `true`.

Then [select **Files**](#arrange-your-workspace) and open the same file from the file tree. With scripts off, after a few seconds the pane offers no **Preview** (an eye icon) for the file. If the pane shows the page or still offers **Preview**, scripts still run there. Make the same checks; for the file pane, [Desktop's version](#check-your-version) must be v7.37095.0 or later.

### Browse external sites

The Browser pane is a tabbed browser, so you can open documentation, issue trackers, or any other site next to your running app. To open the Browser, press **Cmd+Shift+B** on macOS or **Ctrl+Shift+B** on Windows, or [select **Browser**](#arrange-your-workspace). You can sign in to sites in the pane, including popup sign-in flows such as Google OAuth.

The first time you click an external link in the chat, a dialog asks whether links open in the Browser pane or in your default browser. To change your choice later, use **Open links in built-in browser** in the Browser pane's **⋯** menu. If it isn't there, open **More settings** in that menu. **Cmd**-click on macOS or **Ctrl**-click on Windows opens a link in your default browser directly.

Claude can read and interact with external pages using the same tools it uses to [verify your app](#preview-your-app), with two additional safety checks:

* When [auto mode is available](#auto-mode-availability) for the session, its safety classifiers review Claude's write actions on external pages, such as typing. The review applies in every permission mode, though Claude Code v2.1.345 or later [can skip it in Bypass permissions mode](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode). A flagged action is blocked, or needs your approval after [repeated blocks](https://code.claude.com/docs/en/permission-modes.md#when-auto-mode-falls-back).
* A permission card can ask you to approve a new site before Claude uses it.

#### Approve Claude's actions on a site

Outside Auto and Bypass permissions modes, a permission card appears before Claude uses an external site you haven't approved. Choose the **Deny** option or an allow option. You see up to two of these on a card:

* **Allow once**: approves the page Claude is on or opening in a Browser pane tab, until the tab reloads or loads another page
* **Allow for this session**: approves that site in this session for up to 24 hours, ending sooner if you quit the app or archive the session
* **Always allow**: saves the approval for that site on your device, and you can revoke it in Settings

Each site needs its own approval. Your local dev servers and project files don't need approval.

On financial, high-risk, and internal company sites, Claude might ask for your approval even in Auto and Bypass permissions modes, sometimes for each action.

Even on an approved site, Claude won't purchase items, create accounts, or bypass CAPTCHAs without your input. Browsing in the Browser pane uses the same safety model as the [Claude in Chrome extension](https://code.claude.com/docs/en/chrome.md). See [Using Claude in Chrome safely](https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely) for how Claude handles sensitive sites and risky actions.

#### Choose between the Browser and the Chrome extension

The Browser pane uses a browser profile separate from your personal browser. Use it for building and testing your app and for sites that don't need your identity. When you want Claude to act as you in your logged-in sessions, use the [Claude in Chrome extension](https://code.claude.com/docs/en/chrome.md) instead, which shares your browser's login state.

#### Restrict external browsing for your organization

The Browser follows the same [site allowlist and blocklist controls](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls) as the Claude in Chrome extension. If your organization already configured those lists for the extension, the Browser respects them automatically. Administrators can also turn off Claude's tools on external pages with the [`browserExternalPageTools` managed setting](#managed-settings). With tools disabled, users can still visit external sites; Claude's tools can't read or act on them.

To turn off external browsing entirely, set the [`disableBrowserExternalNavigation` managed setting](#managed-settings) to `true`. This blocks all external navigation in the Browser, including sites on your organization's allowlist. Localhost dev servers and file previews keep working, but [HTML previews in SSH and WSL sessions](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization) don't run scripts. Use `browserExternalPageTools` to let users keep browsing external sites without Claude's tools, and `disableBrowserExternalNavigation` to block external sites for both users and Claude.

#### External browsing settings also apply to Cowork and chat

If you set `browserExternalPageTools` or `disableBrowserExternalNavigation`, you also restrict the built-in browser in the Desktop app's [Cowork](https://claude.com/docs/cowork/overview) and chat, because it's the same browser as the Code tab's Browser pane.

Each setting restricts more in Cowork and chat than in the Code tab:

* **`browserExternalPageTools` set to `"disabled"`**: Claude's tools can't open, read, or act on pages in the built-in browser, including localhost pages. Users can still browse in it themselves.
* **`disableBrowserExternalNavigation` set to `true`**: the built-in browser is off for users and Claude, including for localhost pages

The [Claude in Chrome extension](https://code.claude.com/docs/en/chrome.md) stays on when you set either key. To restrict the extension, use the [Claude in Chrome admin controls](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls).

### Review changes with diff view

After Claude makes changes to your code, the diff view lets you review modifications file by file before creating a pull request. To open the diff view, click the line counts, such as `+12 -1`, in the **Changes** card of the [session details panel](#see-session-details), or [select **Changes**](#arrange-your-workspace). A cloud session's diff against the base branch can [leave out changes that aren't pushed yet](https://code.claude.com/docs/en/claude-code-on-the-web.md#troubleshoot-a-missing-file-in-the-diff-view).

To comment on specific lines, hover over a line and click the **+** that appears beside its line number to open a comment box. Type your feedback and press **Enter** to add the comment. After adding comments to multiple lines, submit all comments at once:

* **macOS**: press **Cmd+Enter**
* **Windows**: press **Ctrl+Enter**

Claude reads your comments and makes the requested changes, which appear as a new diff you can review.

### Review your code

To have Claude review your changes before you commit, enter `/code-review` in the [prompt box](#use-the-prompt-box). The findings arrive in the conversation when the review completes.

In local, [SSH](#ssh-sessions), and [WSL](https://code.claude.com/docs/en/desktop-wsl.md) sessions, the findings appear as a **Code review** card, grouped by file. Use the card to act on them:

* Click **Walk through in changes** to open the diff view and step through the findings one at a time. A finding in the current diff appears at its line, where you can click **Fix this one** or dismiss it.
* Click **Apply fixes** to ask Claude to fix the findings that are still open.

In any session, you can also ask Claude in the prompt box to fix what the review found. For what `/code-review` looks for and the arguments it takes, see [Review locally with `/code-review`](https://code.claude.com/docs/en/code-review-local).

### Monitor pull request status

To have Claude fix failing checks, or to have GitHub merge the pull request, turn on **Auto-fix** or **Merge when ready**. After you open a pull request, it appears in the **Changes** card of the [session details panel](#see-session-details) with the status of its CI checks. Open the **⋯** menu beside its title:

* **Auto-fix**: in a local, SSH, or WSL session, Claude also addresses new review comments that someone other than you leaves. The comment's author has to have push access to the repository or be a GitHub App.
* **Merge when ready**: turns on GitHub's auto-merge for the PR. In a local, SSH, or WSL session, Desktop requests a squash merge unless the repository disallows squash merging or the base branch uses a merge queue.
  * **In SSH and WSL sessions**: you can turn on **Merge when ready** for pull requests on github.com that list your account as the author. For any other pull request, turn on auto-merge on GitHub.
  * **If the repository doesn't allow auto-merge**: **Merge when ready** doesn't turn on, so enable auto-merge in your [GitHub repository settings](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository) first
* **[Earlier layout](#check-which-layout-you-have)**: once the session has a pull request, click **CI** on its status bar.

To archive the session automatically once the PR merges or closes, turn on [auto-archive](#archive-a-session) in **Settings > Code** or **Settings > Claude Code**.

> [!NOTE]
>
> PR monitoring requires the [GitHub CLI (`gh`)](https://cli.github.com/) to be installed and authenticated on your machine.
>
> In an [SSH session](#ssh-sessions), set up `git` and `gh` on the remote machine before you click **Create PR**, because Claude pushes the branch and runs `gh pr create` there. Then check there that `git push` works and that `gh auth status` reports that you are logged in.

## Arrange your workspace

The Code tab is built around panes you can arrange in any layout: chat, diff, browser, terminal, file, plan, tasks, and subagent, along with the [iOS Simulator](https://code.claude.com/docs/en/desktop-ios-simulator.md) on macOS. Drag a pane by its tab or the handle at its top to reposition it, or drag a pane edge to resize it. Press **Cmd+\\** on macOS or **Ctrl+\\** on Windows to close the focused pane.

To open another pane, hover over the icons at the top of the session to see each button's name, such as **Terminal** or **Show side panel**. Then follow the steps for the buttons you have:

* **Show side panel** or **Hide side panel**: show the panel if it's hidden, then pick a pane from the panel's list or **+** menu.
* **Terminal**, **Changes** for the diff view, **Browser**, and **Files**: click the pane's button. If you don't see the button, select the pane from **View options** or **More > View options** in the **⋯** menu after the session title.

To open **Background tasks** or **Plan** once the session has something to show in it, select it from the side panel or from **View options** or **More > View options**.

To work across screens, pop a pane such as the diff or terminal out into its own window, and dock it back when you're done. Claude keeps working in the main window.

> [!NOTE]
>
> The pane layout, terminal, file editor, and view modes in this section require Claude Desktop v1.2581.0 or later. Open **Claude > Check for Updates…** on macOS or **Help > Check for Updates…** on Windows to update. For a Microsoft Store install, update in the Store.

### See session details

The session details panel is a set of cards beside the chat that show where the session runs, what it changed, and what it's running. The panel appears after you start a session, while the chat is wide enough for it.

#### View or edit instructions and memory

In a local session, if the panel's **Environment** card shows **Instructions** and **Memory**, you can view and edit the folder's [`CLAUDE.md`](https://code.claude.com/docs/en/memory#claude-md-files) and the [auto memory](https://code.claude.com/docs/en/memory.md#auto-memory) saved on your computer:

* **Requirements**: a Pro, Max, Ultra, Team, or Enterprise plan and Claude Desktop [v18.19841.0 or later](#check-your-version)
* **Open them**: click **Instructions** or **Memory**, or open [**Edit environment**](#use-edit-or-remove-a-saved-environment) for a saved local environment
* **Start from a draft**: if **Instructions** is empty, click **Draft for me** to have Claude suggest instructions from the folder's files

In an SSH or WSL session, if the **Environment** card shows **Instructions** and **Memory**, you can view both. If either is view-only, ask Claude to change it.

#### Hide or show the session details panel

To hide or show the panel, click **Hide session rail** or **Show session rail** in the session's title bar, or under **View options** in the bar's **⋯** menu. If the title bar shows an **Activity panel** button instead, click it. If you still don't see the panel, [check which Code tab layout you have](#check-which-layout-you-have).

If the panel disappears when a mod's [backdrop](https://code.claude.com/docs/en/plugins/mods/interface.md#put-a-backdrop-behind-the-conversation) shows, click **Show session rail** or **Activity panel** to bring it back.

### Minimize a pane

To keep the Terminal, Browser, [iOS Simulator](https://code.claude.com/docs/en/desktop-ios-simulator.md), or a [side chat](#ask-a-side-question-without-derailing-the-session) in view at a small size, click **Minimize** in the pane's header. The button requires Claude Desktop v4.0.0 or later. With a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md) it requires v5.11492.0 or later, so [check your version](#check-your-version). In a cloud session, the Browser pane doesn't have the button.

The minimized pane appears in the [session details panel](#see-session-details) or floats in a corner of the chat:

* **In the panel**: the minimized pane sits below the panel's cards, where you can't move or resize it. To float it over the chat instead, [hide the panel](#hide-or-show-the-session-details-panel).
* **In a corner of the chat**: hover over the minimized pane to show its header. Drag the header to move it to another corner. To resize it, drag the corner of the minimized pane nearest the center of the chat.

To get the full pane back, click **Expand** in the minimized pane's header. To close the minimized pane instead, click the close button beside **Expand**.

### Run commands in the terminal

The integrated terminal lets you run commands alongside your session without switching to another app. To open it, [select **Terminal**](#arrange-your-workspace) or press **Ctrl+\`** on macOS or Windows. The terminal opens in your session's working directory, so commands like `npm test` or `git status` see the same files that Claude is editing.

To open a second terminal tab, click **+** above the terminal, then select **Terminal** if a menu opens.

The terminal is available in local and [SSH](#ssh-sessions) sessions, but it can be unavailable in these cases:

* **Some WSL sessions**: see [If the terminal or connectors are unavailable](https://code.claude.com/docs/en/desktop-wsl.md#check-for-the-terminal-and-connectors)
* **Some SSH sessions on a Windows remote machine**: ask Claude to run your commands, or use `ssh` in your own terminal

### Open and edit files

To open a file Claude mentions, click its path in the chat.

To edit a file yourself, use the [file pane](#arrange-your-workspace):

* **Local sessions**: you can edit files inside the session's working directory, except some view-only ones such as `.mcp.json` and `.claude/settings.json`. To change one, [open it in another app](#open-files-in-other-apps).
* **SSH sessions on a Linux machine, and WSL sessions**: you can edit most text files too. Requires Claude Desktop v19.28495.1 or later.
* **If the file pane is view-only**: ask Claude to edit the file. View-only cases include cloud sessions, SSH sessions on a macOS or Windows machine, and SSH or WSL sessions with a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md).

#### Save edits in the file pane

By default, your edits in the file pane save on their own, so the pane shows no **Save** button. To save your edits yourself, uncheck **Auto save** in the pane's **⋯** menu. With **Auto save** off, click **Save** after you change a file to write your edits, or **Cancel** to revert them.

If the pane warns that the file changed on disk, choose in the warning whether to save your edits over that version or discard them.

### Open files in other apps

Right-click any file path in the chat, diff viewer, or file pane to open a context menu:

* **Attach as context**: add the file to your next prompt
* **Open in**: open the file in an installed editor such as VS Code, Cursor, or Zed
* **Show in Finder** on macOS, **Show in Explorer** on Windows: open the containing folder
* **Copy**: a submenu that copies the file's **Absolute path**, **Relative path**, or **Filename**

### Switch view modes

View modes control how much detail appears in the chat transcript. To switch view modes, open the **⋯** menu after the session title, select **Transcript view**, and pick a mode. If the menu shows **View options** instead, select it and pick a mode under **Transcript view**.

To cycle through the modes, press **Ctrl+O** on macOS or Windows. The Thinking mode appears in the menu only after Claude has produced thinking in the session you're viewing.

| Mode | What it shows |
| - | - |
| **Normal** | Tool calls collapsed into summaries, with full text responses |
| **Thinking** | Tool calls collapsed into summaries, plus Claude's thinking |
| **Verbose** | Every tool call, file read, and intermediate step Claude takes, plus Claude's thinking |

Use Thinking to follow Claude's reasoning with tool calls still collapsed. Use Verbose when debugging why Claude took a particular action. Claude Desktop versions before 1.46388.1 also list a Summary mode, and a session still set to Summary opens in Normal once you update.

### Keyboard shortcuts

Press **Cmd+/** on macOS or **Ctrl+/** on Windows to see all shortcuts available in the Code tab. The table in this section shows the macOS keys. On Windows and Linux, change these keys:

* **Cmd+Option**: press **Alt**
* **Cmd+Ctrl**: press **Ctrl+Alt**
* **Cmd**: press **Ctrl**

Shortcuts that start with `Ctrl` stay the same on every platform.

| Shortcut | Action |
| - | - |
| `Cmd` `/` | Show keyboard shortcuts |
| `Cmd` `N` | New session |
| `Cmd` `Option` `1`–`9` | On the new session screen in the [current layout](#check-which-layout-you-have), select an environment |
| `Cmd` `Option` `0` | On the new session screen in the current layout, open the [**New environment** dialog](#create-a-saved-environment) |
| `Cmd` `W` | Close session |
| `Ctrl` `Tab` / `Ctrl` `Shift` `Tab` | Switch between sessions |
| `Cmd` `Shift` `]` / `Cmd` `Shift` `[` | Next or previous session |
| `Esc` | Stop Claude's response |
| `Tab` / `Right arrow` | [Accept the suggested prompt](#accept-a-suggested-prompt) in an empty prompt box |
| `Cmd` `Shift` `D` | Toggle diff pane |
| `Cmd` `Shift` `B` | Toggle Browser pane |
| `Cmd` `Shift` `S` | Select an element in the Browser |
| `Ctrl` `` ` `` | Toggle terminal pane |
| `Cmd` `\` | Close focused pane |
| `Cmd` `Ctrl` `W` | Take focused session out of [split view](#work-in-parallel-with-sessions) |
| `Cmd` `;` | Open side chat |
| `Ctrl` `O` | Cycle view modes |
| `Cmd` `Shift` `M` | Open permission mode menu |
| `Cmd` `Shift` `I` | Open model menu |
| `Cmd` `Shift` `E` | Open effort menu |
| `1`–`9` | Select item in an open menu |

These shortcuts apply to the Code tab. In Desktop, `Shift+Tab` doesn't cycle permission modes as it does in the terminal's [interactive mode](https://code.claude.com/docs/en/interactive-mode.md#keyboard-shortcuts).

### Check usage

You can see how full this session's context window is in either Code tab layout:

* **Current layout**: click the context meter under the prompt box to see what is using the window by category. If the [session details panel](#see-session-details) has a **Context** card, open the card instead.
* **[Earlier layout](#check-which-layout-you-have)**: click the usage ring next to the model picker. Its popover shows your context window usage.

In either layout, type `/context` in the prompt box to print a per-category breakdown of this session's context window in the chat.

Click the usage ring to see your plan usage, which is shared across all your Claude Code surfaces. The ring is under the prompt box or next to your name at the bottom of the sidebar.

## Let Claude use your computer

Computer use lets Claude open your apps, control your screen, and work directly on your machine the way you would. Ask Claude to interact with a desktop tool that has no CLI, or automate something that only works through a GUI. For running and testing iOS apps, Desktop opens the dedicated [iOS Simulator pane](https://code.claude.com/docs/en/desktop-ios-simulator.md) instead of controlling your screen; the pane works without enabling computer use.

> [!NOTE]
>
> Computer use in the Code tab is available on macOS and Windows for Pro, Max, and Ultra plans. Computer use is in public beta for Team and Enterprise plans. The Claude Desktop app must be running. On macOS, computer use requires macOS 14 or later.
>
> On Team and Enterprise, you need Claude Desktop [v18.33141.0 or later](#check-your-version), and an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) must turn on computer use in [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities). [Some organizations can't turn on computer use](https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans#h_4a9b58b109).

Check that computer use is [on in Settings](#enable-computer-use) before you ask Claude to control your screen. On macOS, you also need to grant Accessibility and Screen Recording permissions.

On macOS 15 or later, and on Windows with a Pro, Max, or Ultra plan, computer use can also run in the background in approved apps while you keep working.

> [!WARNING]
>
> Unlike the [sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing.md), computer use runs on your actual desktop with access to whatever you approve. Claude checks each action and flags potential prompt injection from on-screen content, but the trust boundary is different. See the [computer use safety guide](https://support.claude.com/en/articles/14128542) for best practices.

### When computer use applies

Claude has several ways to interact with an app or service, and computer use is the broadest and slowest. It tries the most precise tool first:

* If you have a [connector](#connect-external-tools) for a service, Claude uses the connector.
* If the task is a shell command, Claude uses Bash.
* If the task is browser work and the [Browser pane](#browse-external-sites) or [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) is available, Claude uses one of those browsers.
* If the task is running or testing an iOS app, Claude uses the [iOS Simulator pane](https://code.claude.com/docs/en/desktop-ios-simulator.md), which doesn't use screen control.
* If none of those apply, Claude uses computer use.

The [per-app access tiers](#app-permissions) reinforce this: browsers are capped at view-only, and terminals and IDEs at click-only, steering Claude toward the dedicated tool even when computer use is active. Screen control is reserved for things nothing else can reach, like native apps, hardware control panels, or proprietary tools without an API.

### Enable computer use

**1. Update the desktop app**

Make sure you have the latest version of Claude Desktop. On macOS and Windows, download or update at [claude.com/download](https://claude.com/download); on Linux, update through your package manager ([instructions](https://code.claude.com/docs/en/desktop-linux.md)). Then restart the app.

On Team or Enterprise, if [your version](#check-your-version) is still below v18.33141.0, check for updates again later. If a [device policy](#device-management-policies) turns off auto-updates, ask your administrator for v18.33141.0 or later.

**2. Turn on computer use**

In the desktop app, open **Settings > Capabilities**. Under **Computer use**, turn on the **Enable computer use** toggle if it's off:

* **Windows**: setup is complete
* **macOS**: continue to the next step

**3. Grant macOS permissions**

On macOS, grant two system permissions before the toggle takes effect:

* **Accessibility**: lets Claude click, type, and scroll
* **Screen Recording**: lets Claude see what's on your screen

Click the **Open System Settings** button next to each permission you haven't granted, then allow it.

If the **Enable computer use** toggle is missing or grayed out, check that you meet the [plan and platform requirements](#let-claude-use-your-computer), then update and restart the app. If you have a custom role on Enterprise, ask an Owner to give that role access to computer use.

### App permissions

The first time Claude needs to use an app, a prompt appears in your session. Click **Allow for this session** or **Deny**.

The prompt also shows what level of control Claude gets for that app. These tiers are fixed by app category and can't be changed:

| Tier | What Claude can do | Applies to |
| :- | :- | :- |
| View only | See the app in screenshots | Browsers, trading platforms |
| Click only | Click and scroll, but not type or use keyboard shortcuts | Terminals, IDEs |
| Full access | Click, type, drag, and use keyboard shortcuts | Most other apps |

Apps with broad reach, like terminals, Finder or File Explorer, and System Settings or Settings, show an extra warning in the prompt so you know what approving them grants.

In Settings, the **Computer use** section where you [turn computer use on](#enable-computer-use) includes these options:

* **Denied apps**: add apps here to reject them without prompting. Claude may still affect a denied app indirectly through actions in an allowed app, but it can't interact with the denied app directly.
* **Unhide apps when Claude finishes**: when computer use isn't running in the background, Claude hides your other windows while it works so it interacts with only the approved app. When Claude finishes, hidden windows are restored unless you turn this setting off.

## Manage sessions

Each session is an independent conversation with its own context. You can run multiple sessions in parallel, branch off [side chats](#ask-a-side-question-without-derailing-the-session), let Claude check on and message your other sessions, or send work to the cloud.

### Work in parallel with sessions

Click **+ New** or **New session** in the sidebar, or press **Cmd+N** on macOS or **Ctrl+N** on Windows, to work on multiple tasks in parallel. Press **Ctrl+Tab** and **Ctrl+Shift+Tab** to switch between sessions.

You can also open a second session next to the current session or in a window of its own:

* **Side by side**: hold **Option** on macOS or **Alt** on Windows and click a session in the sidebar, or right-click the session and select **Open in**, then **Split view**
* **In its own window**: hold **Cmd** on macOS or **Ctrl** on Windows and click a session, or right-click the session and select **Open in**, then **New window**

In the split view, the pane you opened or clicked last has focus, and the other pane is dimmed. To change which session a pane shows, click in that pane to give it focus, then click a session in the sidebar. To take the focused session out of the split view, press **Cmd+Ctrl+W** on macOS or **Ctrl+Alt+W** on Windows.

#### Ask Claude to open another session

From a local session, ask Claude to show another local or SSH session in split view. For example, type "Open auth-fix in split view." Requires Claude Desktop v8.23656.0 or later.

You see an approval card first, except for sessions started from this one or when this session is in certain [permission modes](#choose-a-permission-mode):

* **Sessions started from this one**, such as [suggested tasks](#start-a-task-that-claude-suggests): usually no card appears, unless this session is in Plan.
* **Other sessions**: when this session is in Auto or Bypass permissions, Claude usually opens the session without a card. You still see a card in some cases, such as Auto with the other session in Bypass permissions.

Work that resumes when you open a session yourself also resumes when Claude opens it, in that session's permission mode. One example is a turn interrupted by quitting Desktop.

To stop Claude in local sessions from opening sessions on screen, add this [deny rule](https://code.claude.com/docs/en/permissions.md#manage-permissions) to `~/.claude/settings.json` or your organization's [managed settings](#managed-settings):

```json theme={null}
{
  "permissions": {
    "deny": ["mcp__ccd_window__open_session_in"]
  }
}
```

If your organization sets [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly), ask your administrator to add the rule to managed settings.

#### Run a session in its own worktree

In a project that's a Git repository, turn on **Worktree** before you start a session to run it in its own [Git worktree](https://code.claude.com/docs/en/worktrees.md), an isolated copy of the project. By default, **Worktree** is off and Claude works in the project folder itself.

On the [current layout](#check-which-layout-you-have), look for **Worktree** in the [row under the prompt box](#start-a-session). In these cases, you set it somewhere else:

* **With the [prompt box in the middle of the window](#start-a-session-from-a-centered-prompt-box)**: open the **Runs on** menu and turn on **Worktree** at the bottom. If a saved local or SSH environment hides the menu, set **Worktree** as [that environment's default](#use-edit-or-remove-a-saved-environment).
  * **With several folders**: select **Branch** in the **Runs on** menu, select the folder to isolate, and turn on **Worktree** at the bottom of its branch list
* **With a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md) and the prompt box not in the middle**: if the row shows the project folder control but not **Worktree**, click the project folder control and turn on **Worktree**
* **As the default for a [saved local or SSH environment](#create-a-saved-environment)**: set **Worktree** when you create or edit the environment
* **[Earlier layout](#check-which-layout-you-have)**: select the **worktree** checkbox beside the branch name, above the prompt box

Worktrees are stored in `<project-root>/.claude/worktrees/` by default. To store them in a custom directory instead, change the setting for your session type:

* **Local sessions**: set **Worktree location** in **Settings > Code** or **Settings > Claude Code**
* **SSH sessions**: set **Worktree folder** on the [SSH connection](https://code.claude.com/docs/en/desktop-ssh.md#set-the-worktree-folder-on-an-existing-connection)

You can also set a **Branch prefix** in **Settings > Code** or **Settings > Claude Code**. Desktop prepends it to every worktree branch name, which is useful for keeping Claude-created branches organized.

To include gitignored files like `.env` in new worktrees, create a [`.worktreeinclude` file](https://code.claude.com/docs/en/worktrees#copy-gitignored-files-into-worktrees) in your project root. See [What worktrees share with the main checkout](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout) for where a worktree session reads project settings, hooks, and skills.

> [!NOTE]
>
> Session isolation requires [Git](https://git-scm.com/downloads). Most Macs include Git by default. Run `git --version` in Terminal to check; if it prints a version number, Git is installed. If you run into Git errors, ask Claude in [Cowork](https://claude.com/product/cowork) to help troubleshoot your setup.

#### Where MCP servers start in a worktree session

If you turn on **Worktree**, stdio [MCP servers](https://code.claude.com/docs/en/mcp.md) from `.mcp.json`, `~/.claude.json`, and plugins start in the main checkout. Some of these sessions start them in the worktree instead, such as an SSH session opened on a subfolder of the repository. Each server's `CLAUDE_PROJECT_DIR` variable points at the folder it starts in.

To run the servers in a worktree, start the session from your terminal with [`claude --worktree`](https://code.claude.com/docs/en/worktrees#start-claude-in-a-worktree).

### Add or remove folders in a session

Add folders before the session starts or while it runs:

* **Before a local or SSH session starts**: add the folders under **Folders** when you [create a saved environment](#create-a-saved-environment) or edit one, then [start the session from that saved environment](#use-edit-or-remove-a-saved-environment).
* **While a local or [SSH](#ssh-sessions) session runs**: click **+** next to the prompt box and select **Add folder**. Claude works in that folder itself, with no [worktree](#run-a-session-in-its-own-worktree).

To remove an added folder from a session on Claude Desktop [v18.57950.1 or later](#check-your-version), right-click its name in the **Environment** card of the [session details panel](#see-session-details) and select **Remove folder**.

If you can't remove a folder, use the step for your case:

* **Removal fails because the folder is inside another added folder**: remove the outer folder, then the inner one.
* **Any other case, such as the [project folder](#start-a-session) or a cloud session's repository**: if the session's [saved environment](#use-edit-or-remove-a-saved-environment) lists the folder under **Folders**, remove it there. Then start a new session without the folder or any folder that contains it.

Claude can still reach a folder you removed or didn't add, for example through a parent folder in the session, the [`permissions.additionalDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-additionaldirectories) setting, or [Auto or Bypass permissions mode](#choose-a-permission-mode).

### Archive a session

Before you archive a session that has a worktree, see [Keep uncommitted changes when a session is archived](#keep-uncommitted-changes-when-a-session-is-archived). To archive a session, hover over it in the sidebar, open its menu, and select **Archive**. The session moves to your [archived sessions](#organize-and-find-sessions).

To have sessions archive themselves when their pull request merges or closes, turn on **Auto-archive sessions after PR merge or close** in **Settings > Code** or **Settings > Claude Code**. Cloud sessions and sessions that are still running don't archive themselves.

#### Keep uncommitted changes when a session is archived

You can lose work in a session's worktree when the session is archived, so save what you want to keep first:

* **If you need files that Git ignores, such as `.env`**: copy them to a folder outside the worktree before the session is archived. They don't count as changes, so Desktop can delete the worktree
* **If Desktop asks about uncommitted changes**: select **Archive anyway** to discard them, or cancel and commit them
* **If the only changes are untracked files**: commit the ones you want to keep before a pull request that Claude opened in the session merges, because Desktop can then delete them without asking
* **In any other case with uncommitted changes**: the worktree stays on disk with its changes. For a local session, Desktop removes both about 30 days after the session is archived or you last open it, whichever is later. To keep the changes, open the session from your [archived sessions](#organize-and-find-sessions) and select **Unarchive**

### Organize and find sessions

You group, sort, and find sessions from an icon in the sidebar's session list:

* **Current layout**: hover over a heading in the session list to show the **Group and sort** icon, then click it.
  * To find archived sessions, select **View all**, then open the **Archived** tab. If you don't see that tab, open the **Active** menu and select **Archived**.
* **[Earlier layout](#check-which-layout-you-have)**: the **Filter** icon shows without hovering. Click it to arrange the list with **Group by** or **Sort by**. To show archived sessions, select **Status**, then **Archived**.

To rename a session, open it and click the session title in the title bar.

### Check and free up context

To check context usage, see [Check usage](#check-usage). When context fills up, Claude automatically summarizes the conversation and continues working. You can also type `/compact` to trigger summarization earlier and free up context space. See [the context window](https://code.claude.com/docs/en/how-claude-code-works.md#the-context-window) for details on how compaction works.

### Get notified when a session finishes

The desktop app sends an OS notification when a Code session finishes a task and you aren't currently viewing that session. For sessions that belong to a [project](https://code.claude.com/docs/en/claude-projects.md#see-what-needs-you-in-overview), you get the project's notifications instead.

### Ask a side question without derailing the session

A side chat lets you ask Claude a question about your session. Claude's answers in a side chat aren't added to the main conversation automatically. Use a side chat to understand a piece of code, check an assumption, or explore an idea.

Press **Cmd+;** on macOS or **Ctrl+;** on Windows to open a side chat, or type `/btw` in the prompt box. The side chat can read everything in the main thread up to that point. When you're done, close the side chat and return to the main session.

Side chats work in local, SSH, WSL, and cloud sessions.

### Watch background tasks

The tasks pane shows the background work running inside the current session: subagents, background shell commands, and [dynamic workflows](https://code.claude.com/docs/en/workflows.md). Once the session has background work, [open the **Background tasks** pane](#arrange-your-workspace).

Click any entry to see its output in the subagent pane or stop it. To see what other sessions are doing, use the [sidebar](#work-in-parallel-with-sessions), or ask Claude to [check on them for you](#work-across-sessions).

### Work across sessions

Claude can list your other Code tab sessions, read what each has been doing, and send messages between them. Ask in plain language: "which session touched the auth refactor?", "what did the API session conclude?", or "tell the payments session the schema changed".

You can also ask Claude to rename or archive a session. For example, ask it to archive the sessions whose PRs have merged.

Through this surface, Claude sees only the sessions the desktop app runs itself: local, [SSH](#ssh-sessions), and [WSL](https://code.claude.com/docs/en/desktop-wsl.md) sessions in the Code tab. Claude doesn't see cloud sessions, or sessions you started from the terminal CLI or the VS Code extension, even in worktrees of the same project, so with nine terminal worktrees open and two desktop sessions, Claude answering in one of them reports the one other desktop session. Claude never lists the session you're asking from. By default it sees the 20 most recently active sessions and skips archived sessions unless you ask for them. [Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md) separately lets Claude message [your other Claude Code sessions](https://code.claude.com/docs/en/cross-session-messaging.md#see-which-sessions-claude-can-reach), including terminal sessions.

When Claude messages another session through this surface, Claude Code shows it there as a card labeled with the sending session's title and a link back, so you can always tell where a message came from. If the receiving session is mid-task, Claude Code holds the message and Claude reads it once the current work finishes. The receiving Claude can reply, and Claude Code delivers the reply back through this surface. Claude can't deliver to an archived session, and tells you when a message doesn't go through.

Claude Code applies three safety behaviors across sessions:

* You get an approval card before Claude archives a session, except in Auto mode and Bypass permissions mode, where Claude can archive a session without one. To be asked, switch to Manual.
* Claude Code checks each message from this surface against the receiving session's [inbound controls](https://code.claude.com/docs/en/cross-session-messaging.md#control-inbound-messages), even when the receiving session doesn't have [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md#availability) itself. If you set [`crossSessionInbound`](https://code.claude.com/docs/en/settings-reference#crosssessioninbound) to `refuse` in the receiving session, Claude Code drops messages from this surface. Claude Code reports the refusal to the Claude desktop app. Before v2.1.234, Claude Code dropped every message from this surface to a receiving session without cross-session messaging.
* Claude Code quotes each incoming message and attributes it to the session that sent it, and Claude still follows the receiving session's own permission settings when acting on one.

### Start a task that Claude suggests

When Claude notices something worth fixing outside what you're working on, it suggests that work in the chat. If you want the work done, you choose whether it runs in a separate session or in this one.

In local, SSH, and cloud sessions on the [current layout](#check-which-layout-you-have), start it from the suggestion:

* **Run it in a separate session**: click the **Start session** button. To change the environment, model, [worktree](#run-a-session-in-its-own-worktree), or permissions, click the **Options** button first. From a local or SSH session, the new session uses this session's environment by default and appears under this session in the [sidebar](#work-in-parallel-with-sessions).
* **Run several in parallel**: when Claude suggests more than one task together, click the **Start all** button to give each its own session.
* **Handle it in this session**: click the **Do it here** button to send the work to Claude as a message.

On the earlier layout, click the main button on the **Suggested task** card, such as **Send to cloud** or **Start with worktree**, to run the work where the label says. For other choices, including **Do it here**, click the caret beside that button.

### Run long-running tasks in the cloud

For large refactors, test suites, migrations, or other long-running tasks, select an environment under **Cloud** in the [environment selector](#start-a-session) when starting a session. Cloud sessions run on Anthropic-managed infrastructure by default and continue even if you close the app or shut down your computer. Check back anytime to see progress or steer Claude in a different direction. You can also monitor cloud sessions from [claude.ai/code](https://claude.ai/code) or the [Claude mobile app](https://code.claude.com/docs/en/mobile.md).

Cloud sessions also support multiple repositories. Choose the repositories:

* **Current layout**: in the row under the prompt box, once you select a cloud environment.
* **[Earlier layout](#check-which-layout-you-have)**: above the prompt box. To add another repository, click **+** beside the selected one.

See [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md) for more on how cloud sessions work, including how to [let a session use a folder on your computer](https://code.claude.com/docs/en/claude-code-on-the-web.md#use-a-folder-on-your-computer-from-a-cloud-session). When one body of work needs many cloud sessions, use a [project](https://code.claude.com/docs/en/claude-projects.md): Claude starts and tracks the sessions for you from one conversation.

> [!NOTE]
>
> A task in an [SSH session](#ssh-sessions) can also [keep going while Desktop is disconnected](https://code.claude.com/docs/en/desktop-ssh.md#leave-a-task-running), but with a Claude account it can stop when its sign-in expires.

### Continue in another surface

To continue a session somewhere else, open the **⋯** menu after the session title or on the session's row in the sidebar:

* Select **Continue in cloud** to start a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) with your conversation carried over as a summary. Before you confirm, the dialog states whether your files move too and whether this session is archived once the cloud one is ready. You can't move a session that runs over [SSH](#ssh-sessions) or in [WSL](https://code.claude.com/docs/en/desktop-wsl.md) this way.
* Select **Open in**, then an installed editor or your file manager, to open the session's folder in that app

### Move a chat to Claude Code

To continue a claude.ai chat in the **Code** tab, move it to a new [local session](#start-a-session) or add it to a local session's prompt with `@`. Both options are rolling out gradually.

* **Move the chat**: right-click it in the sidebar's list of chats and select **Move to Claude Code**. If the move succeeds, a new session opens and the original chat is archived. To restore it, select **Move back to Chat** in the [session menu](#continue-in-another-surface). If you move the chat back, the Code session remains.
* **Add the chat**: type `@` in a local session's prompt box and pick the chat. The original chat stays where it is.

Claude Code saves a copy of the chat on your computer, which later sessions can read. The copy can include the chat's files and tool results. Deleting the chat leaves the copy. If your organization sets a [custom data retention period](https://support.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans) for chats, that period doesn't apply to the copy.

To remove the copy, delete the session, on [claude.ai/code](https://claude.ai/code) too if it's listed there. Other copies may remain. Anthropic also keeps a copy of the session: see [Data usage](https://code.claude.com/docs/en/data-usage.md) for how it's used and [how to delete it](https://code.claude.com/docs/en/data-usage.md#data-retention).

### Control which sessions appear on your other devices

A local session shows up on your other devices once [Remote Control](https://code.claude.com/docs/en/remote-control.md) connects it. A connected session appears in the session list at [claude.ai/code](https://claude.ai/code) and in the Claude apps on devices signed in to your claude.ai account.

A local session connects when you turn Remote Control on for it, or when it connects automatically as it starts:

* **You turn it on for that session**: with the session's **Remote Control** switch, or by typing `/remote-control` in its prompt box.
* **It connects when it starts**: new sessions connect automatically based on the [Remote Control dropdown](#choose-what-remote-control-does), unless [`remoteControlAtStartup`](https://code.claude.com/docs/en/settings-reference#remotecontrolatstartup) is `false` in managed settings. Until you save a choice, Desktop uses `remoteControlAtStartup` from your user or managed settings.

To see whether a session is connected, check the **Remote Control** switch in the **Environment** card of its [session details panel](#see-session-details).

#### Choose what Remote Control does

To set which sessions connect and whether other devices can start one, open **Settings > Code** or **Settings > Claude Code**.

Pick a choice in the **Use Remote Control from your phone and other devices** dropdown:

| Choice | New Desktop sessions connect | Desktop offers your folders to other devices for [new sessions](https://code.claude.com/docs/en/remote-control.md#start-a-new-session-from-your-phone-or-browser) |
| :- | :- | :- |
| **Off** | No | No |
| **Only continue existing sessions** | Yes | No |
| **Only start new sessions** | No | Yes |
| **Continue and start new sessions** | Yes | Yes |

If you see the **Connect new sessions to Remote Control** switch instead, turn it on or off to set whether new sessions connect.

#### Keep sessions off your other devices

Turn Remote Control off for one session, for sessions on this computer, or for computers you manage:

* **One session**: turn off its **Remote Control** switch. In a session that connected when it started, typing `/remote-control` leaves Remote Control on and shows `Remote Control is already on. This session connected automatically when it started.` Click **Turn off** on that line to disconnect.
* **New Desktop sessions on this computer**: change the [Remote Control dropdown](#choose-what-remote-control-does) to **Off** or **Only start new sessions**, or turn off the **Connect new sessions to Remote Control** switch. If Desktop asks whether to connect new sessions, select **Keep off**. After you do, sessions you start in Desktop don't connect automatically, even when the `remoteControlAtStartup` setting says to.

  If the dropdown or switch already shows **Off** or **Only start new sessions** and you've never changed either control, Desktop has no saved choice. To keep new sessions from connecting, set `remoteControlAtStartup` to `false` in `~/.claude/settings.json`, which also stops terminal sessions from connecting automatically. Where managed settings set that key to `true`, follow the **Any session on this computer** step.
* **Folders that Desktop offers to other devices**: select **Off** or **Only continue existing sessions** in the [Remote Control dropdown](#choose-what-remote-control-does).
* **Any session on this computer, including the CLI**: set [`disableRemoteControl`](https://code.claude.com/docs/en/settings-reference#disableremotecontrol) to `true` in `~/.claude/settings.json` to stop sessions from connecting. A session that was already connected when you saved the file can stay connected until you turn Remote Control off for it.
* **Desktop sessions on computers you manage**: if you set `remoteControlAtStartup` to `false` in a computer's [highest-ranked MDM policy or managed settings file](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources), sessions there don't connect automatically, even when the key is `true` in [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md). Don't use a user-level `HKCU` registry value for this. People can still turn Remote Control on for a session themselves; to prevent that, use the [admin console](#admin-console-controls). Requires Claude Desktop v4.4212.0 or later.

To hide a session that already appears on your other devices, archive it in Desktop. Desktop archives the session's Remote Control copy too, so it leaves the default session list on those devices. To view or delete it there, see [Archive sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md#archive-sessions).

### Sessions from Dispatch

Dispatch is retired. To send work from your phone, see [Claude Code on mobile](https://code.claude.com/docs/en/mobile.md). To save your Dispatch memory and chats, see the [Dispatch help article](https://support.claude.com/en/articles/13947068).

## Extend Claude Code

Connect external services, add reusable workflows, customize Claude's behavior, and configure preview servers. To manage connectors, skills, and plugins in one place, click **Customize** or **Plugins** in the sidebar. [Cowork](https://claude.com/product/cowork) in the Desktop app sources its skills, plugins, and connectors from this configuration, which syncs through your claude.ai account, not from the CLI's `~/.claude` directory.

To find out where else the skills and plugins enabled for your claude.ai account load, see [Skills synced from claude.ai](https://code.claude.com/docs/en/skills.md#how-synced-skills-behave) and [Plugins synced from claude.ai](https://code.claude.com/docs/en/plugins/loading.md#synced-plugins).

### Connect external tools

Connectors are [MCP servers](https://code.claude.com/docs/en/mcp.md) with a graphical setup flow.

Click **+** next to the prompt box, before or during the session, to add connectors in a local or [SSH](#ssh-sessions) session with a Claude account. Open the connector directory from the entry the menu shows:

* **Add connectors**: select it
* **Connectors**: select it, then **Browse connectors**
* **Neither entry**: click **Plugins** in the sidebar, where the directory lists connectors and plugins together

> [!NOTE]
>
> These cases are covered on other pages:
>
> * **Connectors is grayed out in a WSL session**: see [If the terminal or connectors are unavailable](https://code.claude.com/docs/en/desktop-wsl.md#check-for-the-terminal-and-connectors)
> * **Cloud sessions**: see [How connectors reach Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code)

Once connected, Claude can read your calendar, send messages, create issues, and interact with your tools directly. You can ask Claude what connectors are configured in your session. To manage or disconnect connectors, click **Customize** or **Plugins** in the sidebar and open the **Connectors** tab. If you don't see a **Connectors** tab, find your connectors in the **Your plugins** section.

For integrations not in the connector directory, [add MCP servers manually](https://code.claude.com/docs/en/mcp.md#installing-mcp-servers). You can also [create custom connectors](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

### Use skills

[Skills](https://code.claude.com/docs/en/skills.md) extend what Claude can do. Claude loads them automatically when relevant, or you can invoke one directly: type `/` in the prompt box or click the **+** button and select **Slash commands** to browse what's available. This includes [built-in commands](https://code.claude.com/docs/en/commands.md), your [custom skills](https://code.claude.com/docs/en/skills.md#create-your-first-skill), project skills from your codebase, and skills from any [installed plugins](https://code.claude.com/docs/en/plugins/install.md). Select one and it appears highlighted in the input field. Type your task after it and send as usual.

Local sessions load your personal skills from `~/.claude/skills/`. An [SSH](#ssh-sessions) session reads `~/.claude/skills/` from the remote host's home directory, not from your machine.

Local and cloud sessions also load the skills enabled for your claude.ai account, except local sessions when your organization sets [`disableSideloadFlags`](https://code.claude.com/docs/en/settings-reference#disablesideloadflags). Cloud sessions load them instead of `~/.claude/skills/`, as [Skills in Cowork and cloud sessions](https://code.claude.com/docs/en/skills.md#skills-in-cowork-and-cloud-sessions) describes.

### Install plugins

[Plugins](https://code.claude.com/docs/en/plugins/overview.md) are reusable packages that add skills, agents, hooks, MCP servers, and LSP configurations to Claude Code. You can install plugins from the desktop app without using the terminal.

In a local session or an [SSH session](#ssh-sessions), click **+** next to the prompt box. Open the plugin browser from the entry the menu shows:

* **Add plugins**: select it
* **Plugins**: select it, then **Browse plugins**. If that's missing, select **Manage plugins**.

To enable, disable, or uninstall plugins when the **+** menu shows **Plugins**, select **Plugins > Manage plugins**. In a local session, you can also click **Customize** or **Plugins** in the sidebar.

You can scope plugins to your user account, a specific project, or local-only. If your organization manages plugins centrally, those plugins are available in local sessions the same way they are in the CLI, except the ones the desktop app [withholds under `disableSideloadFlags`](https://code.claude.com/docs/en/settings-reference#disablesideloadflags).

> [!NOTE]
>
> Plugins you install on your computer at user or local scope aren't available in cloud sessions. To use one there, see the **Cloud session** tab under [Install a plugin](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin). Plugins aren't available in WSL sessions.

For the full plugin reference including creating your own plugins, see [plugins](https://code.claude.com/docs/en/plugins/overview.md).

### Configure preview servers

Claude automatically detects your dev server setup and stores the configuration in `.claude/launch.json` at the root of the folder you selected when starting the session. Preview uses this folder as its working directory, so if you selected a parent folder, subfolders with their own dev servers won't be detected automatically. To work with a subfolder's server, either start a session in that folder directly or add a configuration manually.

To customize how your server starts, for example to use `yarn dev` instead of `npm run dev` or to change the port, edit `.claude/launch.json`. The file supports JSON with comments.

```json theme={null}
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

You can define multiple configurations to run different servers from the same project, such as a frontend and an API. See the [examples](#examples) below.

#### Auto-verify changes

When `autoVerify` is enabled, Claude automatically verifies code changes after editing files. It takes screenshots, checks for errors, and confirms changes work before completing its response.

Auto-verify is on by default. Disable it per-project by adding `"autoVerify": false` to `.claude/launch.json`, or turn off **Auto-verify changes** in the Browser pane's **⋯** menu. If it isn't there, open **More settings** in that menu.

```json theme={null}
{
  "version": "0.0.1",
  "autoVerify": false,
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

When disabled, preview tools are still available and you can ask Claude to verify at any time.

#### Configuration fields

Each entry in the `configurations` array accepts the following fields:

| Field | Type | Description |
| - | - | - |
| `name` | string | A unique identifier for this server |
| `runtimeExecutable` | string | The command to run, such as `npm`, `yarn`, or `node` |
| `runtimeArgs` | string\[] | Arguments passed to `runtimeExecutable`, such as `["run", "dev"]` |
| `port` | number | The port your server listens on. Defaults to 3000 |
| `cwd` | string | Working directory relative to your project root. Defaults to the project root. Use `${workspaceFolder}` to reference the project root explicitly |
| `env` | object | Additional environment variables as key-value pairs, such as `{ "NODE_ENV": "development" }`. Don't put secrets here since this file is committed to your repo. For secrets, see [Set environment variables for dev servers](#set-environment-variables-for-dev-servers). |
| `autoPort` | boolean | How to handle port conflicts. See [Port conflicts](#port-conflicts) |
| `program` | string | A script to run with `node`. See [when to use `program` vs `runtimeExecutable`](#when-to-use-program-vs-runtimeexecutable) |
| `args` | string\[] | Arguments passed to `program`. Only used when `program` is set |
| `url` | string | The address the preview opens instead of `http://localhost:<port>`. See [open the preview at a specific URL](#open-the-preview-at-a-specific-url) |

##### When to use `program` vs `runtimeExecutable`

Use `runtimeExecutable` with `runtimeArgs` to start a dev server through a package manager. For example, `"runtimeExecutable": "npm"` with `"runtimeArgs": ["run", "dev"]` runs `npm run dev`.

Use `program` when you have a standalone script you want to run with `node` directly. For example, `"program": "server.js"` runs `node server.js`. Pass additional flags with `args`.

##### Open the preview at a specific URL

By default, the preview opens `http://localhost:<port>`. Set `url` when your server needs a different address. Common cases are servers that require local HTTPS, apps that use `*.localhost` subdomains, and apps that sign you in through a redirect.

```json theme={null}
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 8443,
      "url": "https://localhost:8443"
    }
  ]
}
```

Localhost addresses open directly, exactly like the default port address. This includes `localhost`, any `*.localhost` subdomain, `127.0.0.1`, and `::1`. For security, a localhost `url` must be your server's origin alone, with no path or query. Its port must match the entry's port. To show a specific page, ask Claude to navigate there after the preview opens. A localhost `url` with a path, query, or mismatched port is reported as a configuration error that names the url and shows the fix.

Any other address goes through the same [site approval](#browse-external-sites) as a new site Claude opens in the preview. External addresses may include paths. Organization policies that restrict external sites in the preview still apply.

To preview a server you already run yourself, set `url` without a command. Claude attaches the preview to your running server instead of starting one:

```json theme={null}
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "url": "https://app.localhost:3000"
    }
  ]
}
```

The `url` must be `http` or `https`, and must not contain a username or password.

#### Port conflicts

The `autoPort` field controls what happens when your preferred port is already in use:

* **`true`**: Claude finds and uses a free port automatically. Suitable for most dev servers.
* **`false`**: Claude fails with an error. Use this when your server must use a specific port, such as for OAuth callbacks or CORS allowlists.
* **Not set (default)**: your server gets the next free port, as with `true`, except in the one case below. Before Claude Desktop v2.37337.0, Claude asks whether the server needs that exact port instead, then saves your answer in `launch.json`.

If your preferred port is in use and `autoPort` is unset, your server stays stopped when all of these hold:

* You start the server through an `npm`, `yarn`, `pnpm`, or `bun` script.
* Your preferred port is hardcoded in that script, or Claude can't inspect the script.
* You don't pass the port in `runtimeArgs`.

In that case, free the port, remove the hardcoded value, or change `port` to match the script. Setting `"autoPort": true` instead works only for a script that reads `PORT`.

Have your server read its port from the `PORT` environment variable, which carries the assigned port. When Claude moves your server to a different port, it also rewrites a `--port` or `-p` value in `runtimeArgs` to match.

#### Examples

These configurations show common setups for different project types:

> [tab] Next.js
>
> This configuration runs a Next.js app using Yarn on port 3000:
>
> ```json theme={null}
> {
>   "version": "0.0.1",
>   "configurations": [
>     {
>       "name": "web",
>       "runtimeExecutable": "yarn",
>       "runtimeArgs": ["dev"],
>       "port": 3000
>     }
>   ]
> }
> ```

> [tab] Multiple servers
>
> For a monorepo with a frontend and an API server, define multiple configurations. The frontend uses `autoPort: true` so it picks a free port if 3000 is taken, while the API server requires port 8080 exactly:
>
> ```json theme={null}
> {
>   "version": "0.0.1",
>   "configurations": [
>     {
>       "name": "frontend",
>       "runtimeExecutable": "npm",
>       "runtimeArgs": ["run", "dev"],
>       "cwd": "apps/web",
>       "port": 3000,
>       "autoPort": true
>     },
>     {
>       "name": "api",
>       "runtimeExecutable": "npm",
>       "runtimeArgs": ["run", "start"],
>       "cwd": "server",
>       "port": 8080,
>       "env": { "NODE_ENV": "development" },
>       "autoPort": false
>     }
>   ]
> }
> ```

> [tab] Node.js script
>
> To run a Node.js script directly instead of using a package manager command, use the `program` field:
>
> ```json theme={null}
> {
>   "version": "0.0.1",
>   "configurations": [
>     {
>       "name": "server",
>       "program": "server.js",
>       "args": ["--verbose"],
>       "port": 4000
>     }
>   ]
> }
> ```

## Environment configuration

The environment you pick when [starting a session](#start-a-session) determines where Claude executes and how you connect:

* **Local**: runs on your machine with direct access to your files
* **Cloud**: runs on Anthropic-managed infrastructure by default. Sessions continue even if you close the app.
* **SSH**: runs on a remote machine you connect to over SSH, such as your own servers, cloud VMs, or dev containers. A running task can [keep going while Desktop is disconnected](https://code.claude.com/docs/en/desktop-ssh.md#leave-a-task-running), but with a Claude account it can stop when its sign-in expires.
* **WSL** (Windows): runs inside a [WSL 2 distribution](https://code.claude.com/docs/en/desktop-wsl.md) on your machine, using its Linux toolchain and native paths

### Create a saved environment

A saved environment is an entry in the [environment selector](#start-a-session) that records where Claude runs, so you can start later sessions there. A local or SSH environment also holds the folders Claude works in. Saved local and SSH environments are part of the [current layout](#check-which-layout-you-have), so if you don't see them, check which layout you have and how to get the current one.

If the prompt box is in the middle of the window and you haven't started a session yet, start one in any folder first so the **Environments** submenu appears.

**1. Open the New environment dialog**

Open the dialog with the controls around the prompt box:

* **With the prompt box in the middle of the window**, use the controls under it:
  1. Open the folder menu, the first control.
  2. For a local or SSH environment, if you see **Open a folder**, select it and choose your project folder. Then open the folder menu again.
  3. In the **Environments** submenu, select the **New environment** option.
* **With the prompt box anywhere else**: open the environment selector and select **New environment** at the bottom of its menu

**2. Choose where Claude runs**

In the dialog's **Runs on** dropdown, select **Your computer**, **SSH**, or [**Cloud**](#cloud-sessions). If you see tabs, select **Local**, **SSH**, or **Cloud**.

For SSH, choose a [connection](#ssh-sessions) and a folder on the remote machine.

**3. Save the environment**

Select **Create environment** or **Add environment**.

#### Environments that Desktop creates for you

If the environment selector lists local or SSH environments you didn't create, Desktop created them for you. The first time you open the Code tab in the [current layout](#check-which-layout-you-have), Desktop creates up to eight environments. The environments come from the local and SSH folders you used most in the last month. You can [edit or delete them](#use-edit-or-remove-a-saved-environment).

#### Use, edit, or remove a saved environment

Saved environments are listed in the [environment selector](#start-a-session). If the prompt box is in the middle of the window, open the folder menu, the first control under the box, then the **Environments** submenu.

Find the environment's entry, then use, edit, or remove it:

* **Start a session**: select the entry.
* **Edit or delete**: hover over the entry and click the gear icon. To delete a local or SSH environment, click **Delete environment** in **Edit environment**.
* **Archive cloud environments**: see [Archive an environment](https://code.claude.com/docs/en/cloud-environments.md#archive-an-environment).

### Environment variables in local sessions

To set an environment variable for a local session, [add it to a saved local environment](#set-environment-variables-for-local-sessions), then start a new session from that environment.

Variables such as `PATH` and `CLAUDE_CONFIG_DIR` have their own instructions:

| Variable | What to do instead |
| :- | :- |
| `PATH`, the folders your system searches for programs such as `npm` | See [Session not finding installed tools](#session-not-finding-installed-tools). On Windows, Desktop doesn't read PowerShell profiles, so set `PATH` in your user or system environment variables, then quit and reopen Desktop. |
| A variable for an MCP server from [`claude_desktop_config.json`](#mcp-servers-from-the-claude-desktop-chat-app) | Quit Desktop, set it in that server's `env` block, then reopen Desktop |
| [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars#variables) or [`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/en/env-vars#variables) | Set it in [one of the places you'd set a variable for dev servers](#set-environment-variables-for-dev-servers), then quit and reopen Desktop |
| `API_TIMEOUT_MS`, `ANTHROPIC_BASE_URL`, or another variable Desktop sets itself | See [Environment variables Desktop sets itself](#environment-variables-desktop-sets-itself) |

On macOS or Linux, if a variable you set with `export` is missing or wrong in a command Claude runs, see [Exported variable missing or wrong in commands Claude runs](#exported-variable-missing-or-wrong-in-commands-claude-runs).

#### Set environment variables for local sessions

To give local sessions your own environment variables, add them to a saved local environment and start your sessions from it. For a variable that [Desktop sets itself](#environment-variables-desktop-sets-itself), such as `API_TIMEOUT_MS`, Desktop's value can replace yours.

> [!NOTE]
>
> If a new session shows the environment above the prompt box instead of under it, you have the [earlier layout](#check-which-layout-you-have), which has no saved local environments. Use the [local environment editor](#use-the-local-environment-editor) instead.

**1. Open a local environment's form**

* **To create a saved local environment**: select [**New environment**](#create-a-saved-environment), then **Your computer** or **Local**
* **To change one you already have**: find it in the [environment selector](#start-a-session). If the prompt box is in the middle of the window, open the folder menu, the first control under the box, then the **Environments** submenu. Hover over the environment and click the gear icon to open [**Edit environment**](#use-edit-or-remove-a-saved-environment)

**2. Enter the variables**

Select **Environment variables** and enter one `KEY=value` per line. If you see **Done**, select it.

**3. Save the environment**

Select **Create environment** or **Save**.

Only sessions you start from that environment get the variables.

To set a variable for every local session, add it to the [`env` key](https://code.claude.com/docs/en/env-vars#set-variables-in-settings-files) in your `~/.claude/settings.json` file. Claude Code [ignores the value](https://code.claude.com/docs/en/settings-reference.md#how-env-values-interact-with-your-shell) if that variable is already in the environment Desktop starts the session with. See [environment variables](https://code.claude.com/docs/en/env-vars.md) for the full list of supported variables.

#### Set environment variables for dev servers

To give a dev server a secret without committing it to [`launch.json`](#configure-preview-servers), set it in one of these places, then restart Desktop:

* **macOS and Linux**: export it in your shell profile
* **Windows**: add it to your user or system environment variables
* **Any platform**: save it in the [local environment editor](#use-the-local-environment-editor), if you can open it

Dev servers don't get the variables you add to a [saved environment](#create-a-saved-environment) or to `~/.claude/settings.json`.

#### Use the local environment editor

To open the local environment editor, click the gear icon on the entry for your own computer, not the one on a saved environment:

* **Selector under the prompt box**: hover over the entry for your computer, the first under **Local**. If a gear icon appears, click it. If not, the editor isn't available, so set the variable for [local sessions](#set-environment-variables-for-local-sessions) or [dev servers](#set-environment-variables-for-dev-servers) another way.
* **Selector above the prompt box**: hover over **Local** and click the gear icon

Enter one `KEY=value` pair per line and click the **Save changes** button. Variables you save here are stored encrypted on your machine. Local sessions get them, but [a value that Desktop sets itself](#environment-variables-desktop-sets-itself) can replace yours. Restart Desktop to give your variables to dev servers.

#### Exported variable missing or wrong in commands Claude runs

If a command Claude runs on macOS or Linux doesn't get a variable you set with `export` in `~/.zshrc` or `~/.bashrc`, or gets the wrong value, try these in order:

**1. Start a new session**

Ask Claude to run the command again.

**2. Quit and reopen Desktop**

Then start a new session.

**3. Check your saved variables**

If a command gets the wrong value, check whether you also set the variable in a [saved environment](#use-edit-or-remove-a-saved-environment) or the [local environment editor](#use-the-local-environment-editor). If so, change the value there and start a new session.

**4. Use a saved environment**

Add the variable to a [saved local environment](#set-environment-variables-for-local-sessions), then start a new session from that environment. For a variable such as `PATH`, `CLAUDE_CONFIG_DIR`, or `API_TIMEOUT_MS`, follow [its own instructions](#environment-variables-in-local-sessions) instead.

Before v2.1.304, Claude Code doesn't pass exported variables to commands, so [check which version the session runs](#claude-code-version-in-the-code-tab).

#### Environment variables Desktop sets itself

If you set `API_TIMEOUT_MS` or `ANTHROPIC_BASE_URL` and nothing changed in your local sessions, it's because Desktop sets those [variables](https://code.claude.com/docs/en/env-vars.md#variables), among others, itself. In a local session, Claude Code also [ignores a value you set](https://code.claude.com/docs/en/settings-reference.md#how-env-values-interact-with-your-shell) for either variable in a settings file.

* `API_TIMEOUT_MS`: a local session gets `900000`, which is 15 minutes. For a longer timeout, [install the Claude Code CLI](https://code.claude.com/docs/en/quickstart.md), [set the variable in your shell](https://code.claude.com/docs/en/env-vars.md#set-variables-in-your-shell), and run `claude` in your terminal.
* `ANTHROPIC_BASE_URL`: a local session gets Anthropic's API host when you're signed in with a Claude account. To use a gateway, set up Desktop's [third-party inference configuration](https://code.claude.com/docs/en/llm-gateway-connect.md#desktop-app) instead.
* `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_SERVICE_NAME`: see [Set custom attributes in Desktop local sessions](https://code.claude.com/docs/en/monitoring-usage.md#set-custom-attributes-in-desktop-local-sessions)

#### Turn off extended thinking

[Extended thinking](https://code.claude.com/docs/en/model-config.md#extended-thinking) is enabled by default, which improves performance on complex reasoning tasks but uses additional tokens. To turn it off, set `MAX_THINKING_TOKENS` to `0` in a [saved local environment](#set-environment-variables-for-local-sessions) or the [local environment editor](#use-the-local-environment-editor). Thinking then turns off on the Anthropic API for [models that allow it](https://code.claude.com/docs/en/model-config.md#where-you-cant-turn-thinking-off).

On Opus 5, also select effort `high` or lower before you start the session. In the [current layout](#check-which-layout-you-have), open the model picker and select a level under **Effort**. If you started the session at a higher level, start a new one at `high` or lower.

#### Fixed thinking budgets

On models with [adaptive reasoning](https://code.claude.com/docs/en/model-config.md#adjust-effort-level), Claude Code ignores the number itself in a positive `MAX_THINKING_TOKENS` value because adaptive reasoning controls thinking depth instead. On Opus 4.6 and Sonnet 4.6, set `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` to `1` to use a fixed thinking budget; Fable models, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later always use adaptive reasoning and have no fixed-budget mode.

### Local sessions on managed devices

If the entry for your computer is grayed out in the environment selector, with the tooltip **Disabled by your organization**, your administrator has [turned off local sessions](#managed-settings). On Windows the [WSL](https://code.claude.com/docs/en/desktop-wsl.md) entry, whose availability on managed devices is [governed separately](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop), is grayed out the same way.

New sessions default to the first SSH connection if one is configured. If you try to continue an existing local session, Desktop shows a message that local sessions aren't available on this device. [Saved local environments](#create-a-saved-environment) show this error when you select one: `Couldn’t switch environments: the Local environment isn’t available anymore.` Choose an [SSH](#ssh-sessions) or [cloud](#cloud-sessions) environment instead, or contact your IT team.

### Cloud sessions

Cloud sessions continue in the background even if you close the app. Usage counts toward your [subscription plan limits](https://code.claude.com/docs/en/costs.md) with no separate compute charges.

To add, edit, or [archive](https://code.claude.com/docs/en/cloud-environments.md#archive-an-environment) a cloud environment, open the [environment selector](#use-edit-or-remove-a-saved-environment):

* **Add an environment**: open the [**New environment** dialog](#create-a-saved-environment), then select **Cloud** if the dialog asks where the environment runs
* **Edit or archive one of your own environments**: hover over it and click the gear icon

See [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments.md) for details on configuring network access and environment variables.

### SSH sessions

SSH sessions let you run Claude Code on a remote machine while using the desktop app as your interface. This is useful for working with codebases that live on cloud VMs, dev containers, or servers with specific hardware or dependencies.

The following pages cover SSH sessions:

* [SSH sessions](https://code.claude.com/docs/en/desktop-ssh.md): check what the remote machine needs, connect, and leave a task running
* [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md): look up a message that you see in Desktop
* [Manage SSH sessions for your organization](https://code.claude.com/docs/en/desktop-ssh-admin.md): restrict hosts, give your team connections, and review what Desktop puts on a remote machine

## Enterprise configuration

Organizations on Team or Enterprise plans can manage desktop app behavior through admin console controls, managed settings files, and device management policies.

### Admin console controls

These settings are configured through the [admin settings console](https://claude.ai/admin-settings/claude-code):

* **Desktop**: control whether users in your organization can access Claude Code in the desktop app
* **Cloud sessions**: enable or disable [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) for your organization
* **Remote Control**: enable or disable [Remote Control](https://code.claude.com/docs/en/remote-control.md) for your organization

In Enterprise organizations that have HIPAA enabled, the **Desktop** toggle is off by default and an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) can turn it on. Applying the [HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md) can turn the **Desktop** toggle off. If it's off, ask an Owner to turn it on.

**Cloud sessions** and **Remote Control** are also off by default in Enterprise organizations that have HIPAA enabled. With the HIPAA configuration applied, an Owner can turn them on once the organization has the [unified HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration).

> [!NOTE]
>
> The OpenTelemetry form for Cowork under **Monitoring** in the admin console's [Data and privacy settings](https://claude.ai/admin-settings/data-privacy-controls) applies to Cowork sessions only. In a Cowork session on this machine, the desktop app passes that collector to Claude Code as `OTEL_*` environment variables, so the form takes effect even though Claude Code in that session [never fetches admin-console settings](#managed-settings).
>
> To export telemetry from Code tab sessions, set `CLAUDE_CODE_ENABLE_TELEMETRY` and the `OTEL_*` variables in the `env` block of your Claude Code managed settings, as shown in [administrator configuration for monitoring](https://code.claude.com/docs/en/monitoring-usage.md#administrator-configuration). Local, cloud, and SSH sessions each read [managed settings from different sources](#managed-settings). For the hosts a cloud session can reach, see [network access](https://code.claude.com/docs/en/cloud-environments.md#network-access). For the `service.name` that Code tab sessions report, see [service information](https://code.claude.com/docs/en/monitoring-usage.md#service-information).
>
> To find out which remote machine an SSH session ran on, see [Attribute telemetry to Desktop SSH sessions](https://code.claude.com/docs/en/monitoring-usage.md#attribute-telemetry-to-desktop-ssh-sessions).

### Managed settings

Managed settings override project and user settings and apply to Claude Code sessions in Desktop. You can set these keys in your organization's [managed settings](https://code.claude.com/docs/en/managed-settings.md) file or push them remotely through the admin console, unless a key's row says otherwise.

| Key | Description |
| - | - |
| `permissions.disableBypassPermissionsMode` | set to `"disable"` to prevent users from enabling Bypass permissions mode. |
| `disableAutoMode` | set to `"disable"` to make [Auto](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) mode unavailable in the mode selector. Also accepted under `permissions`. |
| `autoMode` | customize what the auto mode classifier trusts and blocks across your organization. See [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config.md). |
| `model` | set a [starting model ID for new local sessions](#set-the-model-that-new-sessions-start-on) |
| `browserExternalPageTools` | set to `"disabled"` to prevent Claude from using tools to read or act on external pages in the [Browser pane](#browse-external-sites). Users can still go to external sites themselves, and local dev server previews in the Code tab are unaffected. In [Cowork and chat](#external-browsing-settings-also-apply-to-cowork-and-chat), Claude can't use its tools on pages in the built-in browser, including localhost pages. |
| `disableMobileSimulatorTools` | set to `true` to block Claude's tools for controlling and capturing devices in the [iOS Simulator pane](https://code.claude.com/docs/en/desktop-ios-simulator.md#turn-off-simulator-access). The pane stays usable for the user's own taps; only Claude's access is removed. The value must be the JSON boolean `true`; the string `"true"` is ignored. |
| `allowMobileSimulatorToolsOutsideSandbox` | set to the JSON boolean `true` to keep Claude's iOS Simulator tools on where you require the sandbox in managed settings. [Set it wherever you require the sandbox](https://code.claude.com/docs/en/desktop-ios-simulator.md#keep-simulator-tools-on-with-a-required-sandbox). Requires Claude Desktop v5.1231.0 or later. |
| `disableBrowserExternalNavigation` | set to `true` to block external sites for users and Claude in the [Browser pane](#browse-external-sites). Code tab localhost previews still load. In [Cowork and chat](#external-browsing-settings-also-apply-to-cowork-and-chat), it turns off the built-in browser. HTML files that users open in Desktop's SSH and WSL sessions [don't run scripts](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization). For the file pane, that requires Claude Desktop v7.37095.0 or later. The value must be the JSON boolean `true`; the string `"true"` is ignored. |
| `disableRemotePreviewScripts` | set to `true` to [turn off scripts in HTML files](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization) that users open in Desktop's SSH and WSL sessions, without turning off external browsing. Desktop doesn't read it from the remote machine or the WSL distribution. The value must be the JSON boolean `true`; the string `"true"` is ignored. Requires Claude Desktop v5.1231.0 or later for the Browser pane, and v7.37095.0 or later for the file pane. |
| `sshConfigs` | pre-configure [SSH connections](https://code.claude.com/docs/en/desktop-ssh-admin.md#pre-configure-ssh-connections-for-your-team) that appear in the environment selector. Users can't delete managed connections or edit anything but their own **Worktree folder**. |
| `sshHostCommands` | give users [SSH connections whose host comes from a command](https://code.claude.com/docs/en/desktop-ssh-admin.md#distribute-commands-to-your-team), alongside their own. Desktop reads it from the managed settings file or MDM policy on the computer, and ignores it in [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md). Requires Claude Desktop v3.6556.0 or later on macOS or Linux, or v4.16336.0 or later on Windows, signed in with a Claude account. On Windows, Desktop also has to [connect through the OpenSSH client](https://code.claude.com/docs/en/desktop-ssh.md#use-your-ssh-configuration). |
| `sshHostAllowlist` | restrict [SSH sessions](https://code.claude.com/docs/en/desktop-ssh-admin.md#restrict-which-ssh-hosts-users-can-connect-to) to hosts whose resolved hostname matches one of these patterns. Read from managed settings only. With server-managed settings, [set the same list in both places](#which-ssh-host-allowlists-apply). |
| `disableDesktopLocalSessions` | set to `true` to turn off [Code sessions that run on the device](#local-sessions-on-managed-devices), leaving SSH sessions to other hosts and cloud sessions available. Use the JSON boolean `true`. Read from managed settings only. Requires Claude Desktop v1.37937.0 or later. With server-managed settings, [set it in both places](#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer). |
| `disableSshSavedPasswords` | set to the JSON boolean `true` to stop Desktop from offering to remember SSH passwords and from using saved ones when it connects. Turning it on doesn't delete them. Read from managed settings only. Requires Claude Desktop v1.49585.0 or later. With server-managed settings, [set it in both places](#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer). |
| `desktopMcpServersListScope` | choose where your managed `allowedMcpServers` and `deniedMcpServers` lists apply to the [MCP servers that users add to the desktop app](https://code.claude.com/docs/en/managed-mcp.md#local-servers-in-claude-desktop). Requires Claude Desktop v6.28899.2 or later. |
| `managedMcpServers` | push MCP servers to all users of [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview). In each entry, set a transport of `"http"`, `"sse"`, or `"stdio"`, connection details, and optionally a `toolPolicy` map to restrict that server's tools. Deliver this key through Desktop's [device management policy](#device-management-policies) or a Claude apps gateway policy's [`desktop` block](https://code.claude.com/docs/en/claude-apps-gateway-config#claude-desktop-overlay). For gateway delivery, run Claude Code v2.1.232 or later on the gateway server. Claude Code's [same-named setting](https://code.claude.com/docs/en/managed-mcp.md#provide-servers-through-managed-settings) takes different fields. |

If you turn a feature off with one of these four keys in a computer's [highest-ranked MDM policy or managed settings file](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources), the feature stays off there:

* **`browserExternalPageTools`, `disableMobileSimulatorTools`, `disableBrowserExternalNavigation`**: requires Claude Desktop v4.4212.0 or later
* **`disableRemotePreviewScripts`**: requires Claude Desktop v5.1231.0 or later for the Browser pane

It stays off even when your [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) leave that key unset or allow the feature. Don't use a user-level `HKCU` registry value for this. To turn the feature back on, remove the value wherever you set it.

You can't use the `env` key in managed settings to choose a provider or the session's model, or to set `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`, in Desktop's local, SSH, WSL, and Cowork sessions.

Which managed settings reach a Desktop session depends on where that session runs. Model restrictions such as [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) are enforced in Desktop's Claude Code sessions the same way as in the terminal CLI; see [surface coverage](https://code.claude.com/docs/en/model-config.md#surface-coverage).

* **Local sessions on this machine**: a managed settings file deployed to disk applies. Managed settings pushed remotely through the admin console also reach these sessions on Anthropic's API when the session authenticates with an [eligible login](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability). Claude Code then by default [ignores most of the file on disk](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).
* **[Cloud sessions](#cloud-sessions)**: receive [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md); device-deployed files don't reach them, because they run on Anthropic-managed VMs. Sessions routed to a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) also read the managed settings file in the runner image. [How Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) says when that file applies. Self-hosted sessions on [Amazon Bedrock or Google Cloud's Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api) don't receive server-managed settings.
* **[SSH sessions](#ssh-sessions)**: the session reads the managed settings file from the remote host, unless a [higher-ranked source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) takes priority. Desktop itself reads `sshConfigs`, `sshHostAllowlist`, `disableSshSavedPasswords`, and `disableDesktopLocalSessions` on the local machine. If you deliver more than one managed source, see [`sshConfigs`](https://code.claude.com/docs/en/settings-reference#sshconfigs) for that key and [Keys that apply from server-managed settings and managed settings on a computer](#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer) for the other three.
* **[Cowork](https://claude.com/docs/cowork/overview) sessions**: in a Cowork session on this machine, Claude Code never fetches admin-console settings, even when the user signs in with a Team or Enterprise account, and reads policy deployed to the machine unless your Claude Desktop configuration sets `requireCoworkFullVmSandbox`. Remote Cowork sessions receive neither. See [where and when a policy applies](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies) for which device files reach Cowork, and [MCP permission rules](https://code.claude.com/docs/en/permissions.md#mcp) for how `Bash` and `WebFetch` rules apply to Cowork's tools.

  If you set `browserExternalPageTools` or `disableBrowserExternalNavigation`, you also [restrict Desktop's built-in browser](#external-browsing-settings-also-apply-to-cowork-and-chat) in chat and in local, full VM sandbox, and remote Cowork sessions. Desktop reads these two keys itself, separately from Claude Code, from the admin console or the machine's Claude Code MDM policy or managed settings file.

To block a claude.ai connector's tools in local and SSH sessions, use your organization's [connector tool controls](https://code.claude.com/docs/en/mcp.md#organization-controls-on-connector-tools). [How connectors reach Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code) shows which settings govern connectors in each kind of session.

To keep users from overriding `permissions.disableBypassPermissionsMode` or `disableAutoMode`, set it in managed settings. If you set `permissions.disableBypassPermissionsMode` or `disableAutoMode` in the managed settings in force on the local machine, an SSH session's mode selector doesn't offer that mode, whatever the remote host sets.

For the permission, plugin, and delivery keys only a managed source can set, see [Keys only managed settings can set](https://code.claude.com/docs/en/managed-settings.md#managed-only-settings).

#### Keys that apply from server-managed settings and managed settings on a computer

Claude Desktop v3.1623.0 or later reads the keys below from both [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) and Claude Code's [MDM policy or managed settings file](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy) on the computer. If you use an MDM policy, set them in Claude Code's, the `com.anthropic.claudecode` domain on macOS or `HKLM\SOFTWARE\Policies\ClaudeCode` on Windows, not in Desktop's own [device management policy](#device-management-policies).

For users on a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), who don't sign in with a Claude account, see [SSH remote sessions in Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions).

| Key | What applies | To loosen it |
| - | - | - |
| `sshHostAllowlist` | a host must match each list that you set, with the exceptions under [Which SSH host allowlists apply](#which-ssh-host-allowlists-apply) | add the host to each list that you set |
| `disableDesktopLocalSessions` | `true` on the computer, or in server-managed settings once Desktop has fetched them, turns off local sessions, even when the other says `false` | remove `true` wherever you set it |
| `disableSshSavedPasswords` | `true` on the computer, or in server-managed settings once Desktop has fetched them, turns off saved passwords, even when the other says `false` | remove `true` wherever you set it |

* **An MDM policy for Claude Code and a managed settings file on one computer**: set these keys in the policy. Where the policy sets any policy key, Desktop [by default](https://code.claude.com/docs/en/settings-reference.md#managedsourcesbehavior) [ignores these keys in the file](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).
* **Versions before v3.1623.0**: set each key in server-managed settings too. [By default](https://code.claude.com/docs/en/settings-reference.md#managedsourcesbehavior), once Desktop has fetched them, these keys apply from there alone.
* **The two `disable` keys**: set `true` in server-managed settings and on each computer, so that the key still applies while Desktop has only one source.

##### Which SSH host allowlists apply

Set the same list in server-managed settings and on each computer, because users aren't held to both lists in cases such as these:

* **After each launch, until Desktop has fetched server-managed settings**: keep a list on the computer, because without one Desktop can allow any host. Claude Desktop v4.16336.0 or later also checks hosts against a copy of the server-managed list from an earlier fetch, if it has one under 30 days old. Don't rely on that copy, because users can delete or edit it.
* **A user signs in to another organization or a personal account**: keep a list on the computer, because Desktop doesn't get your server-managed list then.
* **You set [`managedSourcesBehavior`](https://code.claude.com/docs/en/settings-reference#managedsourcesbehavior) to `"merge"` in your [highest-ranked source](https://code.claude.com/docs/en/managed-settings.md#compose-every-managed-source)**: give every source the same list. Desktop [combines the server-managed list with the computer's](https://code.claude.com/docs/en/settings-reference.md#sshhostallowlist) and can allow a host that only one of them has.

An empty array counts as a list that no host matches, unlike an unset key, which restricts nothing. To turn SSH sessions off, set an empty array in every source.

#### Set the model that new sessions start on

**Set by admin** next to a model in the model picker means that your managed settings set it as [`model`](https://code.claude.com/docs/en/model-config#control-the-model-users-run-on). If the label shows, that model comes ahead of the user's last pick when a new local session starts, if they can select it. Users can still pick another model for a session.

To stop setting the model that new sessions start on, follow these steps:

1. Remove the `model` key from each [managed source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) that sets it, and have users restart Claude Desktop.
2. Have each user pick a model before they send a session's first message, in each folder they use. Until then, new sessions can still start on the model you removed.

If your [organization default model](https://code.claude.com/docs/en/model-config.md#organization-default-model) overrides user selection, these sessions start on that default when the user can select it, even though your `model` takes precedence in the terminal. To let users choose, also turn off **Always start with the default model and effort level** in [**Organization settings > Models**](https://claude.ai/admin-settings/models) and in each custom role with its own default.

With the override on, a local [scheduled task](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) whose model is left on **Default** starts on your `model` value when it runs on schedule or from **Run now**. If your model isn't available to the user, or before Claude Desktop v5.9827.0, the task starts on the organization default, if they can select that. For a run that starts as the app opens, see [Create a scheduled task](https://code.claude.com/docs/en/desktop-scheduled-tasks.md#create-a-scheduled-task).

#### Deploy skills for all users

To give every user the same skills in local and SSH sessions, deploy them as [enterprise skills](https://code.claude.com/docs/en/skills.md#where-skills-live), which you install once on a machine for all of its users. Install them on the machine where the session runs:

* **Local sessions**: each user's computer
* **SSH sessions**: each remote host

Install each skill at the path for that machine's platform:

| Platform | Path |
| :- | :- |
| macOS | `/Library/Application Support/ClaudeCode/.claude/skills/<skill-name>/SKILL.md` |
| Linux | `/etc/claude-code/.claude/skills/<skill-name>/SKILL.md` |
| Windows | `C:\Program Files\ClaudeCode\.claude\skills\<skill-name>\SKILL.md` |

To confirm that your skills load, test with a skill whose [frontmatter](https://code.claude.com/docs/en/skills.md#frontmatter-reference) sets only `name` and `description`. Start a new session and send a message, then type `/` and the first letters of the skill's name in the prompt box. The skill appears in the list.

#### Claude Code settings that behave differently in the Code tab

In a local session, these keys, among others, have a different effect or no visible one, because the Code tab replaces the terminal interface. They still apply in the terminal, so you can leave them set.

| Key | In a local session |
| - | - |
| `askUserQuestionTimeout` | the timeout doesn't apply, so a question from Claude stays open for a user to answer |
| `awaySummaryEnabled` | the key has no effect |
| `companyAnnouncements` | with Claude Desktop v5.1231.0 or later, users see one announcement, picked at random, the first time they open the Code tab after starting the app. The announcements come from the [managed source that applies on their computer](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) |
| `defaultShell` | commands that users type after `!` run in a shell that the app chooses: their login shell on macOS and Linux, PowerShell on Windows |
| `fileSuggestion` | the `@` file picker builds its own file list and doesn't run the command you set |
| `modelPicker` | the model picker lists the models available to each user's account. To limit them, set [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection). |
| `pluginTrustMessage` | the warning that users see when they install a plugin doesn't include the message you set |
| `prUrlTemplate` | pull request links use the pull request's own URL, not the template |
| `respectGitignore` | the `@` file picker builds its own file list and doesn't read this key |
| `respondToBashCommands` | Claude responds to the output of commands that users run with `!`, whatever the value |
| `showClearContextOnPlanAccept` | users get no clear-context option when they approve a plan |
| `skipDangerousModePermissionPrompt` | the Code tab has its own confirmation for [Bypass permissions mode](#choose-a-permission-mode), and this key doesn't skip it |
| `verbose`, `viewMode` | each user chooses the view under [**Transcript view** in the session menu](#switch-view-modes) |
| `worktree.baseRef`, `worktree.sparsePaths`, `worktree.symlinkDirectories` | not used for the worktree that the Code tab creates for a session |

#### Stop Claude from using Desktop's own tools

To stop Claude from using the tools that Claude Desktop adds to Code sessions, add [deny rules](https://code.claude.com/docs/en/permissions.md#mcp) for their MCP servers to the [managed settings that reach the session](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources). For an SSH session, add the rules to the managed settings that apply on the remote machine. For a WSL session, [extend your managed settings to WSL](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop).

You can't block Desktop's own tools with [`allowedMcpServers` or `deniedMcpServers`](https://code.claude.com/docs/en/managed-mcp#how-a-server-is-evaluated).

This example denies servers by the names that Claude Desktop gives them:

```json theme={null}
{
  "permissions": {
    "deny": [
      "mcp__ccd_*", "mcp__terminal", "mcp__scheduled-tasks",
      "mcp__Claude_Browser", "mcp__computer-use", "mcp__claude-in-chrome",
      "mcp__Claude_Code_iOS_Simulator", "mcp__mcp-registry", "mcp__visualize"
    ]
  }
}
```

If a machine has no managed settings yet, also set [`parentSettingsBehavior`](https://code.claude.com/docs/en/settings-reference#parentsettingsbehavior) to `"merge"`, so that Claude Code keeps applying [the policies that Desktop passes to it](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy). With these rules, Claude also loses the terminal CLI's built-in [`computer-use`](https://code.claude.com/docs/en/computer-use) and [`claude-in-chrome`](https://code.claude.com/docs/en/chrome) servers when the CLI reads the same settings.

Desktop can add servers later. To find their names, look for `mcp_server_name` in [`tool_decision` events](https://code.claude.com/docs/en/monitoring-usage#tool-decision-event). Add a deny rule for each new Desktop server, replacing any space or `.` in its name with `_`.

### Device management policies

IT teams can manage the desktop app through MDM on macOS, group policy on Windows, or a policy file on Linux. Available policies include enabling or disabling the Claude Code feature. On macOS and Windows, policies can also control auto-updates.

* **macOS**: configure via `com.anthropic.claudefordesktop` preference domain using tools like Jamf or Kandji
* **Windows**: configure via registry at `SOFTWARE\Policies\Claude`
* **Linux**: configure via a root-owned file at `/etc/claude-desktop/managed-settings.json`, which holds the policy keys as a JSON object. Desktop refuses the file if anyone but root can write to it or to its folder. It's a different file from Claude Code's [managed settings file](https://code.claude.com/docs/en/managed-settings.md).

#### Restrict sign-in to your organization

To restrict which claude.ai organizations can sign in to Claude Desktop, set `forceLoginOrgUUID` in the Claude Desktop policy.

The key requires Claude Desktop v1.2581.0 or later.

On Linux, a policy file that sets only this key reads:

```json /etc/claude-desktop/managed-settings.json theme={null}
{
  "forceLoginOrgUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

Replace the placeholder with your claude.ai organization ID, shown in [claude.ai admin settings](https://claude.ai/admin-settings/organization). It's the same ID that Claude Code's [`forceLoginOrgUUID`](https://code.claude.com/docs/en/settings-reference#forceloginorguuid) setting takes. For macOS and Windows samples that set this key, see [Deploy the Claude Desktop policy](https://claude.com/docs/cowork/hipaa-setup#deploy-the-claude-desktop-policy) in the Cowork guide for HIPAA-ready organizations.

> [!WARNING]
>
> Check the `forceLoginOrgUUID` value before you deploy it. If the ID isn't your organization's, people in your organization can't use Claude Desktop unless they also belong to an organization with that ID. To recover, deploy the correct ID and have them restart Claude Desktop.

If you set the `forceLoginMethod` and `forceLoginOrgUUID` keys only in Claude Code's [managed settings](https://code.claude.com/docs/en/managed-settings.md), a developer who already uses a Claude API key or [Claude Console account](https://claude.com/docs/third-party/claude-desktop/claude-api#which-devices-offer-the-claude-api-account-sign-in) in Claude Desktop can keep running Code tab sessions with it.

To require developers to sign in to Claude Desktop with your claude.ai organization, also deploy `forceLoginOrgUUID` in the Claude Desktop policy (in `HKLM` on Windows), with your organization ID. Unless the policy itself [selects the Claude API](https://claude.com/docs/third-party/claude-desktop/claude-api#choose-an-authentication-approach), Claude Desktop stops using a developer's API key or Console account at the app's next launch.

Check three cases before you deploy it:

* **Claude Console organizations**: don't deploy `forceLoginOrgUUID` on its own with a Claude Console organization's ID, or you'd lock your people out of Claude Desktop. See [Which devices offer the Claude API account sign-in](https://claude.com/docs/third-party/claude-desktop/claude-api#which-devices-offer-the-claude-api-account-sign-in) instead.
* **Enterprise Admin Console**: if it delivers your computers' Claude Desktop configuration, update them to Claude Desktop v2.37337.0 or later first, because earlier versions ignore it once this key is set. See [Keep a device on its managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console#keep-a-device-on-its-managed-profile).
* **Third-party providers**: if people set up their own [third-party inference configuration](https://claude.com/docs/third-party/claude-desktop/in-app-configuration) in the app, Claude Desktop ignores that configuration from the next launch after you deploy this key. To keep people on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, or an LLM gateway, [deploy a configuration](https://claude.com/docs/third-party/claude-desktop/configuration) to their computers in the same Claude Desktop policy.

#### Restrict sign-in to Claude Console

If you set `forceLoginMethod` to `"console"` in Claude Code's [managed settings](https://code.claude.com/docs/en/managed-settings.md), people can still run local Code tab sessions with a claude.ai account. If you set `forceLoginOrgUUID` there to Console organization IDs only, those sessions don't start, but people can still use Chat with that account. To stop both, move the whole app to a third-party (3P) deployment with Claude Console sign-in.

On Claude Desktop v4.16336.0 or later, set these keys in the Claude Desktop policy:

* **`inferenceProvider`**: [set it to `anthropic`](https://claude.com/docs/third-party/claude-desktop/claude-api)
* **`deploymentMode`**: [set it to `3p`](https://claude.com/docs/third-party/claude-desktop/mdm#restrict-a-device-to-one-deployment-mode)
* **`disableDeploymentModeChooser`**: set it to `true` while any device runs an earlier version, because earlier versions ignore `deploymentMode`

Before you deploy, check the 3P column of the [feature comparison](https://claude.com/docs/third-party/claude-desktop/feature-matrix) and read [how your Claude Code settings apply on 3P](https://claude.com/docs/third-party/claude-desktop/code#interaction-with-claude-code%E2%80%99s-own-managed-settings). You can keep `forceLoginMethod` set to `"console"`. Deploy the policy in `HKLM` on Windows and as a [machine profile](https://claude.com/docs/third-party/claude-desktop/mdm#4-deploy-the-configuration) on macOS.

From the app's next launch, people [sign in with Claude Console](https://claude.com/docs/third-party/claude-desktop/claude-api#choose-an-authentication-approach) and can't switch the app to a claude.ai account. They can choose any Console organization, including a personal one, even with Claude Code's `forceLoginOrgUUID` set. To limit that choice, follow [Keep a device on its managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console#keep-a-device-on-its-managed-profile). The Code tab [doesn't list the sessions](https://claude.com/docs/third-party/claude-desktop/data-storage#data-shared-with-standard-claude-desktop) that they started with a claude.ai account.

### Network access requirements

Desktop loads its application code and user content from Anthropic CDN hosts.

```text theme={null}
anthropic.com
*.anthropic.com
claude.ai
*.claude.ai
claude.com
*.claude.com
claude.app
*.claude.app
*.claudeusercontent.com
*.claudemcpcontent.com
```

Traffic other than [voice call](#talk-to-claude-in-a-voice-call) audio is HTTPS on port 443 unless you configure a custom port for [OTLP](https://code.claude.com/docs/en/monitoring-usage.md), an LLM gateway, or an MCP server.

For proxy servers, custom certificate authorities, mTLS, and the domains the standalone CLI needs, see [network configuration](https://code.claude.com/docs/en/network-config.md).

To reduce the number of firewall wildcards, allow these Anthropic hosts instead. Certain subdomains are dynamically generated and must remain wildcards.

```text theme={null}
anthropic.com
api.anthropic.com
s-cdn.anthropic.com
assets-proxy.anthropic.com
claude.ai
a.claude.ai
assets.claude.ai
downloads.claude.ai
*.livepreview.claude.ai
claude.com
platform.claude.com
sso.claude.com
*.livepreview.claude.app
*.claudeusercontent.com
*.claudemcpcontent.com
```

With either list, also allow these third-party hosts for browser checks:

* **`hcaptcha.com` and `*.hcaptcha.com`**: the [hCaptcha](https://www.hcaptcha.com) check at sign-in. If you block these hosts, sign-in can fail with a "couldn't verify your browser" message.
* **`challenges.cloudflare.com`**: the Cloudflare checks that claude.ai can show before a page loads, including the sign-in page. If you block this host, the check doesn't finish.

[Artifacts](https://code.claude.com/docs/en/artifacts.md) can also load fonts and JavaScript libraries from [third-party hosts](https://code.claude.com/docs/en/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries).

If your organization has [IP allowlisting](https://support.claude.com/en/articles/13200993-restrict-access-to-claude-with-ip-allowlisting) enabled for Claude, route `bridge.claudeusercontent.com` through the same proxy egress as `claude.ai` and `api.anthropic.com`. If you can't route it that way, add the egress address your proxy uses for that host to your organization's IP allowlist, but only when that address is dedicated to your organization: a shared proxy egress range also admits the proxy vendor's other customers.

Anthropic checks connections to that host against your organization's IP allowlist using the address they arrive from. If your proxy sends traffic for it out through an address that isn't on that allowlist, Claude in Chrome and other features that connect through the bridge stop working while the rest of the app keeps working.

### Authentication and SSO

Team and Enterprise organizations can require SSO for all users. See [authentication](https://code.claude.com/docs/en/authentication.md) for plan-level details and [Setting up SSO](https://support.claude.com/en/articles/13132885-setting-up-single-sign-on-sso) for SAML configuration; OIDC setup is covered in the [Claude Enterprise Administrator Guide](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide).

### Data handling

Claude Code processes your code locally in local sessions, or in cloud sessions on Anthropic-managed infrastructure, unless your organization routes them to a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments). Cloud sessions, including in a self-hosted environment, send conversations and code context to Anthropic's API for processing; local and SSH sessions send them to whichever [model provider](#feature-comparison) your deployment configures, Anthropic's API by default. See [data handling](https://code.claude.com/docs/en/data-usage.md) for details on data retention, privacy, and compliance.

### Deployment

Desktop can be distributed through enterprise deployment tools:

* **macOS**: deploy the `.pkg` installer through your mobile device management (MDM) tool, as described in [Deploy Claude Desktop for macOS](https://support.claude.com/en/articles/12611117-deploy-claude-desktop-for-macos)
* **Windows**: deploy via the MSIX package. See [Deploy Claude Desktop for Windows](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows) for enterprise deployment options including silent installation

For the domains to allowlist in your firewall, see [network access requirements](#network-access-requirements) above. For proxy settings, custom certificate authorities, and LLM gateways, see [network configuration](https://code.claude.com/docs/en/network-config.md).

For the full enterprise configuration reference, see the [enterprise configuration guide](https://support.claude.com/en/articles/12622667-enterprise-configuration).

#### Run the Code tab on Windows virtual desktops (VDI)

[Local, cloud, and SSH sessions](#environment-configuration) in the Code tab don't need nested virtualization on a Windows virtual desktop. [Cowork](https://claude.com/docs/cowork/overview) and [WSL sessions](https://code.claude.com/docs/en/desktop-wsl.md) need nested virtualization for the virtual machine that each uses inside the virtual desktop. You can install and start Desktop without nested virtualization.

To deploy Desktop, add it to your base image and persist its data:

* **Base image**: with administrator rights, run the [provisioning command](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows) to add the MSIX package to the image
* **User data**: on non-persistent virtual desktops, persist each user's Windows profile. If you use roaming profiles, add a profile container or another tool that persists `%LOCALAPPDATA%`, because roaming profiles exclude it by default. Make sure that your tool persists all of these folders under `%LOCALAPPDATA%`: `Claude-Data`, `Claude-3p`, and `Packages\Claude_pzs8sxrjxfjjc`. If you use FSLogix, check [what it keeps](https://claude.com/docs/third-party/claude-desktop/data-storage#virtual-desktops).

Without those folders, users lose Desktop's data at each Windows sign-in. For example, they sign in to their Claude account again, lose their list of local and SSH sessions, and re-add their own SSH connections. Desktop also can't [rejoin a task](https://code.claude.com/docs/en/desktop-ssh.md#continue-a-task-when-you-come-back) still running on a remote machine.

To run Code tab sessions on remote machines instead of on your virtual desktops, [turn off local sessions and distribute SSH connections](https://code.claude.com/docs/en/desktop-ssh-admin.md#turn-off-local-sessions-and-distribute-ssh-connections).

> [!NOTE]
>
> For what Cowork shows without nested virtualization, see [Deploy Claude Desktop for Windows](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows).

## Coming from the CLI?

If you already use the Claude Code CLI, Desktop runs the same underlying engine with a graphical interface. You can run both at once on the same machine and project.

The CLI and Desktop share configuration and project memory via CLAUDE.md files. By default, your [auto memory](https://code.claude.com/docs/en/memory.md#storage-location) notes are also available in both when you work in the same repository or folder on your computer. On Windows, notes from a [WSL](https://code.claude.com/docs/en/desktop-wsl.md) session usually stay separate from notes saved outside WSL.

### Move a CLI session into Desktop

To move a CLI session into Desktop, run `/desktop` in the terminal with one of these sign-ins:

* **Claude subscription**: Claude Code saves your session, opens it in the desktop app, and exits.
* **Claude Console account or API key**: Claude Code asks what to open in the app, such as a copy of your session or a new session.

The `/desktop` command works on macOS, Windows, and [Linux](https://code.claude.com/docs/en/desktop-linux.md) outside WSL, with these limits:

* **ARM64 Windows**: requires Claude Code v2.1.334 or later.
* **Linux**: requires Claude Code v2.1.335 or later and a graphical desktop. On Linux, the command isn't available in Docker, over SSH, or in a [background session](https://code.claude.com/docs/en/agent-view.md).
* **Console accounts and API keys**: requires Claude Code v2.1.347 or later, or v2.1.339 or later with [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on. With these sign-ins, the command isn't available through an [LLM gateway](https://code.claude.com/docs/en/llm-gateway).
* **Other providers**: the command isn't available on a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md) or in a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) session.

To open Desktop on the current directory without starting a terminal session, run [`claude --desktop`](https://code.claude.com/docs/en/cli-reference#cli-flags) in your shell. The `--desktop` flag requires Claude Code v2.1.285 or later and has the same requirements as the `/desktop` command.

With a Claude subscription, you can also open an existing CLI session. Add `--continue` for the most recent conversation in the current directory.

For another session, add `--resume` with the ID that `/status` shows:

```bash theme={null}
claude --desktop --resume <session-id>
```

Claude Code prints `Opening session <session-id> in Claude Desktop`, the session opens in the app, and the command exits. A session name or transcript path doesn't work in place of the ID. Claude Code doesn't move a session that is open in another terminal or still running in the background.

You can also pick up a CLI session from inside Desktop with `/resume`. The command is available in local sessions, not in SSH, WSL, or cloud sessions.

To continue a terminal session in Desktop:

1. Close the session in the terminal.
2. In the Desktop prompt box, type `/resume`. Desktop lists the sessions you started from the CLI on this computer. Search by title, folder, or branch, and preview where each one left off.
3. Select the session. It continues in the app with its full conversation and context.

Desktop continues the same session rather than a copy, so `claude --resume` in the terminal still finds it afterwards.

> [!TIP]
>
> When to use Desktop vs CLI: use Desktop when you want to manage parallel sessions in one window, arrange panes side by side, or review changes visually. Use the CLI when you need scripting, automation, or prefer a terminal workflow.

### CLI flag equivalents

This table shows the desktop app equivalent for common CLI flags.

| CLI | Desktop equivalent |
| - | - |
| `--model sonnet` | Model picker in the row under the prompt box |
| `--resume`, `--continue` | Click a session in the sidebar, or type `/resume` in the prompt box to pick up a session you started from the CLI |
| `--permission-mode` | [Mode selector](#choose-a-permission-mode) |
| `--dangerously-skip-permissions` | Bypass permissions mode. On Pro, Max, and Ultra plans, enable "Allow bypass permissions mode" in **Settings > Code** or **Settings > Claude Code**; on Team and Enterprise plans, organization policy controls it |
| `--add-dir` | [Add folders to a session](#add-folders-to-a-session) in local and SSH sessions, or select [several repositories](#run-long-running-tasks-in-the-cloud) in a cloud session |
| `--agent` | In a new local session, type `@` and select a [user-level subagent](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope) to run the whole session with that subagent's system prompt and tool restrictions. The session runs on the model in the model picker. |
| `--allowedTools`, `--disallowedTools` | No per-session equivalent. Permission rules in [settings files](https://code.claude.com/docs/en/settings.md) still apply. |
| `--verbose` | [Verbose view mode](#switch-view-modes) |
| `--print`, `--output-format` | Not available. Desktop is interactive only. |
| `ANTHROPIC_MODEL` env var | Model picker in the row under the prompt box |
| `MAX_THINKING_TOKENS` env var | See [Turn off extended thinking](#turn-off-extended-thinking) |

### Shared configuration

For SSH sessions, see [Use your plugins, MCP servers, skills, and hooks in an SSH session](https://code.claude.com/docs/en/desktop-ssh.md#bring-your-setup-to-the-remote-machine).

In local sessions, Desktop and CLI read the same configuration files, so your setup carries over:

* **[CLAUDE.md](https://code.claude.com/docs/en/memory.md)** and `CLAUDE.local.md` files in your project are used by both
* **[MCP servers](https://code.claude.com/docs/en/mcp.md)** configured in `~/.claude.json` or `.mcp.json` work in both
* **[Hooks](https://code.claude.com/docs/en/hooks.md)** and **[skills](https://code.claude.com/docs/en/skills.md)** defined in settings apply to both
* **[Settings](https://code.claude.com/docs/en/settings.md)** in `~/.claude.json` and `~/.claude/settings.json` are shared. Permission rules, allowed tools, and other settings in `settings.json` apply to Desktop sessions. Some keys [behave differently in the Code tab](#claude-code-settings-that-behave-differently-in-the-code-tab).
* **Models**: in Desktop, select the model from the model picker in the row under the prompt box. You can change the model mid-session from the same picker.

#### MCP servers from the Claude Desktop chat app

The Desktop app loads MCP servers from `claude_desktop_config.json` into local Code tab sessions, alongside servers from `~/.claude.json` and `.mcp.json`. The servers from `claude_desktop_config.json` also load in a [WSL session](https://code.claude.com/docs/en/desktop-wsl.md), unless the session [lacks connectors](https://code.claude.com/docs/en/desktop-wsl.md#check-for-the-terminal-and-connectors). In a WSL session, those servers run on Windows. In an SSH session, most of them start on the remote machine: see [Plugins, connectors, and MCP servers from Desktop](https://code.claude.com/docs/en/desktop-ssh.md#plugins-connectors-and-mcp-servers-from-desktop).

Desktop can run several copies of a server from `claude_desktop_config.json` at once, for example one for chat and another for Cowork and the Code tab. If your server uses a fixed port, a lock file, a data file, or background sync, make sure that several copies can run side by side.

> [!NOTE]
>
> The standalone CLI doesn't load MCP servers from `claude_desktop_config.json`. On macOS and WSL, run `claude mcp add-from-claude-desktop` to copy those servers into `~/.claude.json`. See [Import MCP servers from Claude Desktop](https://code.claude.com/docs/en/mcp.md#import-mcp-servers-from-claude-desktop) for the import flow and scope options.

### Feature comparison

This table compares core capabilities between the CLI and Desktop. For a full list of CLI flags, see the [CLI reference](https://code.claude.com/docs/en/cli-reference.md).

| Feature | CLI | Desktop |
| - | - | - |
| Permission modes | All modes including `dontAsk` | Manual, Accept edits, Plan, and Auto. `dontAsk` when [you set it as the default](#choose-a-permission-mode). Bypass permissions can also appear on Team and Enterprise plans. To keep it off there, set `permissions.disableBypassPermissionsMode` to `"disable"` in [managed settings](#managed-settings). On Pro, Max, and Ultra plans, enable it with the Settings toggle |
| [Third-party providers](https://code.claude.com/docs/en/third-party-integrations.md) | Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry | Anthropic's API by default. For gateway routing, see [connect the desktop app to a gateway](https://code.claude.com/docs/en/llm-gateway-connect.md#desktop-app). To run the Code tab on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, or a self-hosted LLM gateway, see [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview). |
| [MCP servers](https://code.claude.com/docs/en/mcp.md) | `claude mcp add` command or a `.mcp.json` file | Connectors UI for local and SSH sessions, or the [shared configuration files](#shared-configuration) |
| [Plugins](https://code.claude.com/docs/en/plugins/overview.md) | `/plugin` command | Plugin manager UI |
| @mention files | With autocomplete | With autocomplete, except for a cloud session's first message |
| File attachments | [Images, by paste or drag](https://code.claude.com/docs/en/common-workflows.md#work-with-images) | Images, PDFs |
| Session isolation | [`--worktree`](https://code.claude.com/docs/en/cli-reference) flag | [Run a session in its own worktree](#run-a-session-in-its-own-worktree) |
| Multiple sessions | Separate terminals | Sidebar tabs |
| Recurring tasks | Cron jobs, CI pipelines | [Scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) |
| Computer use | [Enable via `/mcp`](https://code.claude.com/docs/en/computer-use) on macOS | [App and screen control](#let-claude-use-your-computer) on macOS and Windows |
| iOS simulator | Drive the simulator via [computer use](https://code.claude.com/docs/en/computer-use.md#test-a-simulator-flow) | [iOS Simulator pane](https://code.claude.com/docs/en/desktop-ios-simulator.md) opens automatically |
| Scripting and automation | [`--print`](https://code.claude.com/docs/en/cli-reference), [Agent SDK](https://code.claude.com/docs/en/headless.md) | Not available |

### What's not available in Desktop

The following features aren't available in Desktop, except where noted:

* **Third-party providers**: Desktop connects to Anthropic's API by default. To route Desktop through a gateway, or to run the Code tab on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, or a self-hosted LLM gateway, follow the links in the [Third-party providers row](#feature-comparison).
* **Linux (beta)**: Computer Use isn't yet available in the Linux desktop app. See [Claude Desktop on Linux](https://code.claude.com/docs/en/desktop-linux.md).
* **Inline code suggestions**: Desktop doesn't offer autocomplete-style code completions. It works through conversational prompts and explicit code changes, and can [suggest your next prompt](#accept-a-suggested-prompt) after Claude replies.
* **Agent teams**: coordinated teams, where Claude as the team lead assigns tasks to teammates from a shared task list, are available in the [CLI](https://code.claude.com/docs/en/agent-teams.md), not in Desktop. For multi-agent work inside one session, use [dynamic workflows](https://code.claude.com/docs/en/workflows.md), which run in Desktop; Claude can also [message and manage your other sessions](#work-across-sessions) directly.
* **Code Mode**: Desktop sessions start without the experimental [Code Mode](https://code.claude.com/docs/en/code-mode.md), even if you turn it on in your settings. To use it, run the CLI in a terminal.
* **Terminal-dialog commands**: built-in commands that open an interactive panel in the terminal behave differently in the Code tab. Edit [settings files](https://code.claude.com/docs/en/settings.md) directly to manage permission rules and configuration, or run the commands from the standalone CLI.
  * `/config` opens **Settings > Code** or **Settings > Claude Code**.
  * Some other commands, such as `/ide`, reply with `isn't available in this environment`.

## Troubleshooting

The sections below cover issues specific to the desktop app. For runtime API errors that appear in the chat such as `API Error: 500`, `529 Overloaded`, `429`, or `Prompt is too long`, see the [Error reference](https://code.claude.com/docs/en/errors.md).

For an SSH connection or session that fails, see [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md).

### Check your version

To see which version of the desktop app you're running, do the following:

* **macOS**: click **Claude** in the menu bar, then **About Claude**
* **Windows**: click **Help**, then **About Claude**

Click the version number to copy it to your clipboard.

To update, select **Claude > Check for Updates…** on macOS or **Help > Check for Updates…** on Windows. For a Microsoft Store install, update in the Store. If your organization [turns off auto-updates](#device-management-policies), **Check for Updates…** is hidden, so ask your administrator for the update.

To get new versions sooner on Claude Desktop v4.29.0 or later, set **Release channel** to **Latest**. Go to **Settings > This computer > System**, or to **Settings > Desktop app** if the menu doesn't list **This computer**. For where the setting is available and what to expect when you switch back to **Stable**, see [Choose a release channel](https://support.claude.com/en/articles/10065433-install-claude-desktop#h_ac219b3bde).

#### Claude Code version in the Code tab

To see which version of Claude Code a session runs, type `/status` in a local session in the **Code** tab and read the **Claude Code** row, which shows a version such as `2.1.286`.

To get a newer version for local sessions, [update Desktop](#check-your-version), then start a new session.

In a local session, the **Code** tab runs its own copy of Claude Code, which has its own version number. The desktop app downloads and updates that copy, so it can differ from the `claude` command in your terminal, and updating one doesn't update the other.

### Check which layout you have

If a new session shows the [environment](#start-a-session) above the prompt box instead of under it, you have the earlier layout. To move the environment under the prompt box with a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), [update Desktop](#check-your-version) to the version for where your sessions run:

* **On your computer**: v3.1623.0 or later
* **On your organization's infrastructure**: v4.29.0 or later, from your administrator. If you don't know where your sessions run, ask your administrator.

In the earlier layout, choose the environment and any project folder or repository above the prompt box, and the permission mode and model in the row under it. The earlier layout lacks the [session details panel](#see-session-details) and [saved local and SSH environments](#create-a-saved-environment).

### 403 or authentication errors in the Code tab

For a card titled `Sign in again to continue`, see [what to do when you're asked to sign in again](https://code.claude.com/docs/en/errors.md#claude-code-needs-a-recent-sign-in).

If you see `Error 403: Forbidden` or other authentication failures when using the Code tab:

1. Sign out and back in from the app menu. This is the most common fix.
2. Verify you have an active paid subscription: Pro, Max, Ultra, Team, or Enterprise.
3. If the CLI works but Desktop does not, quit the desktop app completely, not just close the window, then reopen and sign in again.
4. Check your internet connection and proxy settings.

### Blank or stuck screen on launch

If the app opens but shows a blank or unresponsive screen:

1. Restart the app.
2. Check for updates, then restart when the update is ready:
   * **macOS**: select **Claude > Check for Updates…** in the menu bar
   * **Windows**: press the **Alt** key and select **Help > Check for Updates…** in the menu, or update through the Microsoft Store if you installed the app from there
   * **Linux**: [update with apt](https://code.claude.com/docs/en/desktop-linux.md#update)
3. On a managed network, confirm your firewall allows the CDN hosts in [network access requirements](#network-access-requirements).
4. On Windows, check Event Viewer for crash logs under **Windows Logs → Application**.

### "Failed to load session"

If you see `Failed to load session`, the selected folder may no longer exist, a Git repository may require Git LFS that isn't installed, or file permissions may prevent access. Try selecting a different folder or restarting the app.

### Claude Code is "newer than the maximum version allowed by your organization"

When the desktop app's [own copy of Claude Code](#claude-code-version-in-the-code-tab) is newer than the limit your organization sets with [`requiredMaximumVersion`](https://code.claude.com/docs/en/settings-reference#requiredmaximumversion), local sessions fail with an error whose details show this message. Ask your administrator to raise the limit to at least the Claude Code version in the message, or to remove it.

### Session not finding installed tools

If Claude can't find tools like `npm`, `node`, or other CLI commands, verify the tools work in your regular terminal, check that your shell profile properly sets up PATH, and restart the desktop app to reload environment variables.

### Git and Git LFS errors

Sessions that run in their own worktree need Git. If you see "Git is required," install [Git](https://git-scm.com/downloads), or [Git for Windows](https://git-scm.com/downloads/win) on Windows, and try again. On Windows, Claude Desktop versions before 1.49585.0 asked for Git before starting any local session; if you see that prompt and aren't using worktrees, update the app.

If you see "Git LFS is required by this repository but is not installed," install Git LFS from [git-lfs.com](https://git-lfs.com/), run `git lfs install`, and restart the app.

### MCP servers not working on Windows

If MCP server toggles don't respond or servers fail to connect on Windows, check that the server is properly configured in your settings, restart the app, verify the server process is running in Task Manager, and review server logs for connection errors.

### App won't quit

* **macOS**: press Cmd+Q. If the app doesn't respond, use Force Quit with Cmd+Option+Esc, select Claude, and click Force Quit.
* **Windows**: use Task Manager with Ctrl+Shift+Esc to end the Claude process.

### Windows-specific issues

* **PATH not updated after install**: open a new terminal window. PATH updates only apply to new terminal sessions.
* **Concurrent installation error**: if you see an error about another installation in progress but there isn't one, try running the installer as Administrator.

### "Branch doesn't exist yet" when opening in CLI

Cloud sessions can create branches that don't exist on your local machine. Click the branch name in the session and select **Copy branch name**, then fetch it locally:

```bash theme={null}
git fetch origin <branch-name>
git checkout <branch-name>
```

### Still stuck?

* Open Help → Get Support in the desktop app, or visit the [Claude support center](https://support.claude.com/) directly
* For problems that also reproduce in the standalone `claude` CLI, search or file a bug on [GitHub Issues](https://github.com/anthropics/claude-code/issues)

When reporting a problem, include your desktop app version, your operating system, the exact error message, and relevant logs. To save the logs as a zip file, open **Help > Troubleshooting** and select the item that starts with **Show Logs**. Review log excerpts before posting them to a public issue; they can include file paths and other details from your environment.
