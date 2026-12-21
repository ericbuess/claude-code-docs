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

# Let Claude use your computer from the CLI

> Enable computer use in the Claude Code CLI so Claude can open apps, click, type, and see your screen on macOS.

> [!NOTE]
>
> In the CLI, computer use requires macOS 14 or later and an interactive session. Computer use is available for Pro, Max, and Ultra plans, and in public beta for Team and Enterprise plans. On Team and Enterprise, you need Claude Code v2.1.336 or later, and an Owner must turn on computer use for your organization.

Computer use lets Claude open apps, control your screen, and work on your machine the way you would. From the CLI, Claude can compile a Swift app, launch it, click through every button, and screenshot the result, all in the same conversation where it wrote the code.

This page covers how computer use works in the CLI. For the Desktop app on macOS or Windows, see [computer use in Desktop](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer).

## What you can do with computer use

Computer use handles tasks that require a GUI: anything you'd normally have to leave the terminal and do by hand.

* **Build and validate native apps**: ask Claude to build a macOS menu bar app. Claude writes the Swift, compiles it, launches it, and clicks through every control to verify it works before you ever open it.
* **End-to-end UI testing**: point Claude at a local Electron app and say "test the onboarding flow." Claude opens the app, clicks through signup, and screenshots each step. No Playwright config, no test harness.
* **Debug visual and layout issues**: tell Claude "the modal is clipping on small windows." Claude resizes the window, reproduces the bug, screenshots it, patches the CSS, and verifies the fix. Claude sees what you see.
* **Drive GUI-only tools**: interact with design tools, hardware control panels, the iOS Simulator, or proprietary apps that have no CLI or API.

## When computer use applies

Claude has several ways to interact with an app or service. Computer use is the broadest and slowest, so Claude tries the most precise tool first:

* If you have an [MCP server](https://code.claude.com/docs/en/mcp.md) for the service, Claude uses that.
* If the task is a shell command, Claude uses Bash.
* If the task is browser work and you have [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) set up, Claude uses that.
* If none of those apply, Claude uses computer use.

Screen control is reserved for things nothing else can reach: native apps, simulators such as the iOS Simulator, and tools without an API.

## Enable computer use

Computer use is available as a built-in MCP server called `computer-use`. It's off by default until you enable it.

If Claude Code asks **Turn on computer use?** during a task, choose one of these answers:

* **Turn on**: allows computer use in all your projects except any where you've disabled it in `/mcp`. Then follow the **Grant macOS permissions** step below.
* **Not now**: Claude Code can ask again later
* **Turn off**: Claude Code doesn't ask again in any project until you enable computer use in `/mcp`

To turn it on yourself, follow these steps in any project where `/mcp` shows `computer-use` as disabled:

**1. Open the MCP menu**

In an interactive Claude Code session, run:

```text theme={null}
/mcp
```

**2. Enable the server**

Select `computer-use` in the server list and choose **Enable**. If Claude Code asks **Turn on computer use?**, choose **Turn on**.

**3. Grant macOS permissions**

The first time Claude tries to use your computer, you'll see a prompt to grant two macOS permissions:

* **Accessibility**: lets Claude click, type, and scroll. On macOS 27.0 to 27.2, look for **Device Control and Data Access** in System Settings instead.
* **Screen Recording**: lets Claude see what's on your screen

To grant Accessibility on macOS 27.3 or later, open **System Settings > Privacy & Security > System & App Protection Override**, click **+**, and add your terminal app. Then click **Override System Protections**, which lets your terminal app control your whole Mac.

Claude can't click or type reliably if you click **Choose Apps**. If you already clicked **Choose Apps**, remove your terminal app from **System & App Protection Override** and add it again with **+**.

The prompt includes links to open the relevant System Settings pane. Grant both permissions, then select **Try again** in the prompt. macOS may require you to restart Claude Code after granting Screen Recording.

After setup, ask Claude to do something that needs the GUI:

```text theme={null}
Build the app target, launch it, and click through each tab to make
sure nothing crashes. Screenshot any error states you find.
```

## Approve apps per session

Enabling the `computer-use` server doesn't grant Claude access to every app on your machine. The first time Claude needs a specific app in a session, a prompt appears in your terminal showing:

* Which apps Claude wants to control
* Any extra permissions requested, such as clipboard access
* How many other apps will be hidden, if Claude will take [full control](#background-and-full-control) of your screen

Choose **Allow for this session** or **Deny**.

Apps with broad reach show an extra warning in the prompt so you know what approving them grants:

| Warning | Applies to |
| :- | :- |
| Can run commands on your computer | Terminal, iTerm, VS Code, Warp, and other terminals and IDEs |
| Can open, change, or delete any file, and run apps and scripts | Finder |
| Can change system settings | System Settings |

Approve Finder to let Claude click the desktop, the Dock, or a Finder window.

Claude's level of control also varies by app category: view only for browsers and trading platforms, click only for terminals and IDEs, and full access for most other apps. See [app permissions in Desktop](https://code.claude.com/docs/en/desktop.md#app-permissions) for what each level lets Claude do.

## How Claude works on your screen

Understanding the flow helps you anticipate what Claude will do and how to intervene.

### Background and full control

On macOS 15 or later with Claude Code v2.1.340 or later, you can keep using your Mac while Claude works in the background. Otherwise, Claude takes full control of your screen while it works.

If Claude is working in the background and needs your whole screen, it asks to take full control unless your earlier approval still applies. To let Claude take full control without asking, run `/config` and change the **How Claude uses the apps you allow** setting to **Full control**.

### One session at a time

Only one session at a time can use your computer. A session takes a lock at its first computer use action and releases it when the session exits, not when the task finishes. A second session's computer use fails with an error naming the session that holds the lock. Exit that session first.

### Apps are hidden when Claude has full control of your screen

When Claude has full control of your screen, other visible apps are hidden so Claude interacts with only the approved apps. Your terminal window stays visible so you can watch the session. The terminal window is excluded from screenshots.

When Claude finishes the turn, hidden apps are restored automatically.

### Screenshots are downscaled automatically

Claude Code downscales large screenshots before sending them to the model. If on-screen text or controls are too small for Claude to read after downscaling, increase their size in the app.

### Stop at any time

To stop Claude, press `Esc` in the terminal. When Claude has [full control](#background-and-full-control) of your screen, you can also press `Esc` in an approved app. If Claude keeps working, press `Ctrl+C` in the terminal.

## Safety and the trust boundary

> [!WARNING]
>
> Unlike the [sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing.md), computer use runs on your actual desktop with access to the apps you approve. Claude checks each action and flags potential prompt injection from on-screen content, but the trust boundary is different. See the [computer use safety guide](https://support.claude.com/en/articles/14128542) for best practices.

The built-in guardrails reduce risk without requiring configuration:

* **Per-app approval**: Claude can only control apps you've approved in the current session.
* **Sentinel warnings**: apps that grant shell, filesystem, or system settings access are flagged before you approve.
* **Terminal excluded from screenshots**: Claude never sees your terminal window, so on-screen prompts in your session can't feed back into the model.
* **Escape**: press `Esc` in the terminal to [stop Claude](#stop-at-any-time).
* **Lock file**: only one session can control your machine at a time.

## Example workflows

These examples show common ways to combine computer use with coding tasks.

### Validate a native build

After making changes to a macOS or iOS app, have Claude compile and verify in one pass:

```text theme={null}
Build the MenuBarStats target, launch it, open the preferences window,
and verify the interval slider updates the label. Screenshot the
preferences window when you're done.
```

Claude runs `xcodebuild`, launches the app, interacts with the UI, and reports what it finds.

### Reproduce a layout bug

When a visual bug only appears at certain window sizes, let Claude find it:

```text theme={null}
The settings modal clips its footer on narrow windows. Resize the app
window down until you can reproduce it, screenshot the clipped state,
then check the CSS for the modal container.
```

Claude resizes the window, captures the broken state, and reads the relevant stylesheets.

### Test a simulator flow

Drive the iOS Simulator without writing XCTest:

```text theme={null}
Open the iOS Simulator, launch the app, tap through the onboarding
screens, and tell me if any screen takes more than a second to load.
```

If you send this prompt in the Desktop app, Claude opens the [iOS Simulator pane](https://code.claude.com/docs/en/desktop-ios-simulator.md).

## Differences from the Desktop app

This table compares computer use in the Desktop app and the CLI:

| Feature | Desktop | CLI |
| :- | :- | :- |
| Platforms | macOS and Windows | macOS only |
| Enable | Toggle in [Settings](https://code.claude.com/docs/en/desktop.md#enable-computer-use) | Enable `computer-use` in `/mcp` |
| Your denied apps | Set under **Denied apps** in [Settings](https://code.claude.com/docs/en/desktop.md#app-permissions) | Uses the Desktop app's list. Requires Claude Code v2.1.339 or later. |
| Auto-unhide toggle | Optional | Always on |

## Troubleshooting

### "Computer use is in use by another Claude session"

Another Claude Code session holds the lock, which it keeps until it exits. Exit that session. If the other session crashed, the lock is released automatically when Claude detects the process is no longer running.

### macOS permissions prompt keeps reappearing

macOS may require you to restart Claude Code after you grant Screen Recording. Quit Claude Code completely and start a new session.

If the prompt persists, open **System Settings > Privacy & Security > Screen Recording** and confirm your terminal app is listed and enabled.

### `computer-use` doesn't appear in `/mcp`

If `/mcp` doesn't list the `computer-use` server, check that each of these is true:

* You're on macOS 14 or later. On Windows, use [computer use in Desktop](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer) instead.
* Your plan [includes computer use](https://code.claude.com/docs/en/feature-availability.md#availability-by-subscription-plan). Run `/status` to confirm your subscription.
* You're authenticated through claude.ai. Computer use isn't available with third-party providers such as Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry.
* You're in an interactive session. Computer use isn't available in non-interactive mode with the `-p` flag.
* On Team or Enterprise, you've updated to Claude Code v2.1.336 or later. Run `claude --version` to check, and [update Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code) if it's older.
* On Team or Enterprise, an Owner has turned on computer use for your organization. Ask an Owner to confirm that you have access, then start a new session. If `computer-use` is still missing, start another session.

## See also

* [Computer use in Desktop](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer): the same capability with a graphical settings page
* [Claude in Chrome](https://code.claude.com/docs/en/chrome.md): browser automation for web-based tasks
* [MCP](https://code.claude.com/docs/en/mcp.md): connect Claude to structured tools and APIs
* [Sandboxing](https://code.claude.com/docs/en/sandboxing.md): how Claude's Bash tool isolates filesystem and network access
* [Computer use safety guide](https://support.claude.com/en/articles/14128542): best practices for safe computer use
