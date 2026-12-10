> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Use Claude Code in VS Code

> Install the Claude Code extension for VS Code or Cursor, sign in, and have your first conversation with Claude in a chat panel beside your files.

The Claude Code extension adds a chat panel to VS Code, next to the files you're working on. Claude can read, create, and edit files in your project and run commands, whether you're writing code, documentation, or notes. You can review its plans and edits in the editor.

The extension is the recommended way to use Claude Code in VS Code, and you can also install it in Cursor and other editors built on VS Code.

## Install the VS Code extension

To install the Claude Code extension for VS Code, select your editor, then click **Install** on the page that opens:

> [card] [Install for VS Code](vscode:extension/anthropic.claude-code)

> [card] [Install for Cursor](cursor:extension/anthropic.claude-code)

You can also search for "Claude Code" in your editor's Extensions view, or get it from [Open VSX](https://open-vsx.org/extension/Anthropic/claude-code) for other editors built on VS Code.

> [!NOTE]
>
> Extension marketplaces are third-party software, which Anthropic doesn't endorse, maintain, or audit. Anthropic submits extensions for publication to the Visual Studio Marketplace and Open VSX Registry.

After you install the extension, [open Claude Code and sign in](#get-started).

### Prerequisites

To use the VS Code extension, you need the following:

* VS Code 1.94.0 or later
* A [paid Claude plan](https://claude.com/pricing) (Pro, Max, Ultra, Team, or Enterprise), or a [Claude Console](https://platform.claude.com/) account if you pay for API usage

If your organization provides Claude through Amazon Bedrock, Google Cloud, Microsoft Foundry, or its own gateway, see [Sign in and check usage](#sign-in-and-check-usage).

## Start your first conversation

The VS Code extension includes its own copy of Claude Code for the chat panel, so all that's left is to sign in.

> [!TIP]
>
> For a guided tour inside VS Code, open the Command Palette with `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux) and run **Claude Code: Open Walkthrough**.

With a project open in VS Code, follow these steps to ask Claude a question and have it make an edit:

**1. Open the chat panel**

Open any file, then click the Claude icon, an orange starburst, at the top right of the editor. If it's missing, see [Claude icon not visible](https://code.claude.com/docs/en/vs-code-troubleshooting.md#spark-icon-not-visible).

![Top of the VS Code editor with a file open and the Claude icon outlined at the top right](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-editor-icon.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=d06871283abe8fab813f7a5774b25be6)

**2. Sign in**

If the chat panel shows a sign-in screen, click **Claude.ai subscription** for a paid Claude plan, or [**Anthropic Console**](#sign-in-with-an-anthropic-account) if you pay for API usage. Finish signing in from your browser.

**3. Ask a question**

Type a question in the [prompt box](https://code.claude.com/docs/en/vs-code-guide.md#use-the-prompt-box) at the bottom of the chat panel and press `Enter`. By default, Claude sees which file you have open and the text you select, and it can search and read the rest of your project to answer.

**4. Ask for an edit**

Ask Claude to fix any typos in the open file. By default on v2.1.283 or later, conversations start in [auto mode](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in), so Claude makes the edit without asking. To approve each edit first, [switch to Manual mode](https://code.claude.com/docs/en/vs-code-guide.md#switch-permission-modes).

This screenshot shows a conversation in the chat panel, beside an open file:

![VS Code editor with the chat panel open on the right side, showing a conversation with Claude](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-extension-interface.jpg?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=2177da3ae90f8b9c30b54771df93968f)

> [!NOTE]
>
> The screenshots show the default design for first-time installs in desktop VS Code as of v2.1.339. If your chat panel looks different, turn on the [**New Look** setting](https://code.claude.com/docs/en/vs-code-settings.md#turn-the-new-look-on-or-off).

## VS Code extension features

After your first conversation, these are the main things you can do with the VS Code extension:

* **[Chat with Claude](https://code.claude.com/docs/en/vs-code-guide.md#use-the-chat-panel)**: point Claude at files, switch models, and work with its responses.
* **[Control and review edits](https://code.claude.com/docs/en/vs-code-guide.md#review-and-undo-edits)**: approve each edit, review a plan first, or undo changes.
* **[Manage sessions and background tasks](https://code.claude.com/docs/en/vs-code-guide.md#manage-sessions)**: run conversations side by side and resume past ones.
* **[Connect other tools](https://code.claude.com/docs/en/vs-code-guide.md#connect-mcp-servers-plugins-and-chrome)**: add [MCP servers](https://code.claude.com/docs/en/mcp.md) and [plugins](https://code.claude.com/docs/en/plugins/overview.md), or let Claude use Chrome.
* **[Sign in and check usage](#sign-in-and-check-usage)**: switch accounts, use a provider, and see your usage.

## Sign in and check usage

You can use the VS Code extension with a claude.ai subscription, a Claude Console account, a [third-party provider](#use-third-party-providers), or your organization's [Claude apps gateway](#sign-in-to-a-claude-apps-gateway).

### Sign in with an Anthropic account

To sign in, click the button for your account on the chat panel's sign-in screen, then finish in your browser:

* **Claude.ai subscription**: use a Pro, Max, Ultra, Team, or Enterprise plan
* **Anthropic Console**: use a Claude Console account and pay for API usage. When you sign in, Claude Code creates an API key in your Console organization.
* **Anthropic Console (no API key)**: if you see this button, you can pay for API usage [without creating an API key](https://code.claude.com/docs/en/authentication.md#sign-in-without-an-api-key)

If your browser doesn't open during sign-in, sign in at the URL shown in the chat panel. Back in VS Code, paste the authorization code you receive and click **Continue**.

### Switch accounts or sign out

The VS Code extension and the [Claude Code CLI](https://code.claude.com/docs/en/vs-code-settings.md#vs-code-extension-vs-claude-code-cli) share one [saved login](https://code.claude.com/docs/en/authentication.md#credential-management). To see or change which account you're using, type `/` in the [prompt box](https://code.claude.com/docs/en/vs-code-guide.md#use-the-prompt-box) and select one of these entries:

* **Status**: check which account you're signed in to
* **Switch account**: open the sign-in screen and sign in with another account
* **Sign out**: sign out of your Anthropic account. You also [lose saved MCP server logins and plugin secrets](https://code.claude.com/docs/en/troubleshoot-install.md#not-logged-in-or-token-expired).

If you use a [third-party provider](#use-third-party-providers), you won't see the **Sign out** entry. In most cases, you won't see the **Switch account** entry either.

### Use third-party providers

By default, Claude Code connects directly to Anthropic's API. If you use Claude through Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry, follow these steps to connect the VS Code extension to that provider:

**1. Turn off the sign-in screen**

Open the [**Disable Login Prompt** setting](vscode://settings/claudeCode.disableLoginPrompt), or search VS Code's settings for `claudeCode.disableLoginPrompt`, and check the box.

**2. Set up your provider**

Follow the guide for [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md), [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md), or [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md).

**3. Save your provider's environment variables**

Put the environment variables from your provider's guide in the [`env`](https://code.claude.com/docs/en/settings-reference#env) block of `~/.claude/settings.json` so the extension and the [Claude Code CLI](https://code.claude.com/docs/en/vs-code-settings.md#vs-code-extension-vs-claude-code-cli) both get them. `CLAUDE_CODE_USE_FOUNDRY` is one example.

On a third-party provider, features that need a claude.ai account aren't available, such as [plan usage bars](#check-account-and-usage), [voice dictation](https://code.claude.com/docs/en/voice-dictation.md), and [resuming cloud sessions](https://code.claude.com/docs/en/vs-code-guide.md#resume-cloud-sessions-from-claude-ai).

### Sign in to a Claude apps gateway

If your organization runs a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), you can sign in to it from the chat panel once the [gateway URL is set](https://code.claude.com/docs/en/claude-apps-gateway#set-the-gateway-url) on your computer. Requires Claude Code v2.1.316 or later.

**1. Open the sign-in screen**

If you see a conversation in place of the sign-in screen, type `/` in the prompt box and select **Sign in to Cloud gateway**. If you don't see that entry, select **Switch account**.

**2. Select the gateway**

On the sign-in screen, click the button labeled **Cloud gateway**.

**3. Check the gateway's identity**

Compare the gateway URL and any certificate fingerprint you're shown with what your administrator published. If either differs, click **Cancel sign-in** and tell your administrator. Otherwise, click **Sign in** for the URL and **Yes, trust this gateway** for the fingerprint.

**4. Check the code in your browser**

On the page that opens in your browser, check that the code matches the one in the chat panel. If it does, continue and sign in with your work account. If it doesn't, close the page and tell your administrator.

If the sign-in screen shows a message that ends with `managed by your organization and must be completed in the terminal.`, update the VS Code extension. If the message stays, or you'd rather not update, [install the Claude Code CLI](https://code.claude.com/docs/en/setup.md), click **Run `claude` in terminal**, and run `/login` there.

### Check account and usage

To see your plan usage or a session's cost, type `/usage` in the [prompt box](https://code.claude.com/docs/en/vs-code-guide.md#use-the-prompt-box). The figures in the dialog that opens depend on how you signed in:

* **A claude.ai subscription**: you see bars for your plan limits and a [breakdown of what counts against them](https://code.claude.com/docs/en/costs.md#plan-usage-breakdown)
* **Sign-ins without plan limits, such as an API key or a third-party provider**: you see this session's cost and token usage

## Next steps

These pages cover everyday tasks, fixes, settings, and policies for the VS Code extension:

* [Use the VS Code extension](https://code.claude.com/docs/en/vs-code-guide.md): chat with Claude, review edits, manage sessions, and connect tools
* [Troubleshoot the VS Code extension](https://code.claude.com/docs/en/vs-code-troubleshooting.md): look up an error or fix a chat panel that doesn't open
* [Settings and shortcuts](https://code.claude.com/docs/en/vs-code-settings.md): move the chat panel, find a shortcut, or [use a screen reader](https://code.claude.com/docs/en/vs-code-settings.md#use-a-screen-reader)
* [VS Code extension vs. Claude Code CLI](https://code.claude.com/docs/en/vs-code-settings.md#vs-code-extension-vs-claude-code-cli): see what they share and what's CLI-only
* [Disable or uninstall the VS Code extension](https://code.claude.com/docs/en/vs-code-settings.md#uninstall-the-extension): turn it off or remove it
* [Security](https://code.claude.com/docs/en/security.md) and [data usage](https://code.claude.com/docs/en/data-usage.md): Claude Code's safeguards and data policies
