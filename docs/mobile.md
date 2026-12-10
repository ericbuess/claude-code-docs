> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Claude Code on mobile

> Start, monitor, and steer Claude Code tasks from your phone with the Claude app for iOS and Android.

The Claude app for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) and [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) is a client for Claude Code sessions rather than a place where code runs. From your phone you reach [cloud sessions](#start-and-monitor-cloud-sessions) and [projects](https://code.claude.com/docs/en/claude-projects.md) in the cloud, a session running on your own machine through [Remote Control](#continue-a-local-session-with-remote-control), or the Desktop app through [Dispatch](https://code.claude.com/docs/en/desktop.md#sessions-from-dispatch).

> [!NOTE]
>
> Claude Code doesn't have a separate mobile app: cloud sessions and Remote Control both live in the **Code** tab in the Claude app, and Dispatch is a task you message in the app.

## Get the app

**1. Download the Claude app**

Install the Claude app for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) or [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude). On an iPad, install the same iOS app.

> [!TIP]
>
> Run `/mobile` in a Claude Code session to show a QR code for [claude.ai/mobile](https://claude.ai/mobile), which opens the right app store for your phone. `/ios` and `/android` do the same thing.

**2. Sign in**

Sign in with the same claude.ai account you use for Claude Code, and the same organization if you belong to one. Cloud sessions and Remote Control require a claude.ai account, so they aren't reachable with an Anthropic Console API key or from a third-party provider such as Amazon Bedrock.

**3. Open the Code tab**

Tap **Code** in the app's navigation to reach your sessions, or open [claude.ai/code/new](https://claude.ai/code/new) on your phone to start a new Code session in the app. If you don't see the Code tab, your plan or organization may not include these features; see [availability by subscription plan](https://code.claude.com/docs/en/feature-availability.md#availability-by-subscription-plan).

## Work from your phone

From the app you can start cloud sessions, open a project, drive a Claude Code session running on your computer, or message Dispatch a task. The app is the same for each; they differ in where the work happens.

| Feature | What you connect to | When to use |
| :- | :- | :- |
| [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) | A session on cloud infrastructure, Anthropic-managed by default | Your repository is on GitHub and the task should keep running after you put your phone away. See the [cloud quickstart](https://code.claude.com/docs/en/web-quickstart.md) to set up. |
| [Projects](https://code.claude.com/docs/en/claude-projects.md) | A conversation where Claude coordinates parallel threads of work and reports back | You have a stream of related work rather than one task and want to see which threads finished or need you. |
| [Remote Control](https://code.claude.com/docs/en/remote-control.md) | A Claude Code session running on your computer | The work needs your local filesystem, tools, or MCP servers. |
| [Dispatch](https://code.claude.com/docs/en/desktop.md#sessions-from-dispatch) | The Desktop app on your computer | You want to message a task and let Dispatch decide how to run it. Being retired and not available to new users. |

If your computer will be off, use cloud sessions or a project, which run in the cloud and continue with your laptop closed. Remote Control and Dispatch drive your own machine, so it needs to stay on with Claude Code or the Desktop app running. If your machine sleeps during a Remote Control session, Claude Code reconnects when the machine comes back online.

For more options, see [work when you are away from your terminal](https://code.claude.com/docs/en/platforms.md#work-when-you-are-away-from-your-terminal).

Cloud sessions and Remote Control run from the **Code** tab. For Dispatch, which you message as a task in the app, see [sessions from Dispatch](https://code.claude.com/docs/en/desktop.md#sessions-from-dispatch).

### Start and monitor cloud sessions

Cloud sessions run tasks on cloud infrastructure, Anthropic-managed by default, so a session continues after you put your phone away. With [GitHub connected](https://code.claude.com/docs/en/web-quickstart.md#connect-github), select a repository and branch from the Code tab, then describe the task and submit it. A cloud session you start on your laptop is ready to review from your phone, and one you start from your phone is waiting when you're back at your desk.

Open a session in the app to check progress, answer Claude's questions, or steer it in a new direction. You can also tell Claude to [watch a pull request](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests) and fix CI failures or review comments as they arrive. To connect GitHub and set up your environment, follow the [cloud quickstart](https://code.claude.com/docs/en/web-quickstart.md), and see [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md) for everything cloud sessions can do.

### Continue a local session with Remote Control

Remote Control connects the Claude app to a Claude Code session running on your machine, so code execution and filesystem access stay local while you drive the session from your phone. Start the session on your computer with `claude remote-control`, or run `/remote-control` in a session that's already open. Then scan the QR code the terminal can display, or open the Claude app, tap **Code**, and pick the session from the list. See [connect from another device](https://code.claude.com/docs/en/remote-control.md#connect-from-another-device) for each option.

When you add an attachment in the Claude app, it reaches the local session too:

* **Photos**: Claude sees attached photos directly as part of your message. Claude Code also saves each photo under `~/.claude/uploads/` and tells Claude the saved file path, so Claude can copy the image into files it creates.
* **Other files**: Claude Code downloads them to your machine and passes them to Claude as `@` file references.

For requirements, invocation modes, and troubleshooting, see the [Remote Control overview](https://code.claude.com/docs/en/remote-control.md).

### Get push notifications

When Remote Control is active, Claude can send push notifications to your phone when a long-running task finishes or when it needs a decision from you. You can also ask for one in your prompt, such as `notify me when the tests finish`. See [mobile push notifications](https://code.claude.com/docs/en/remote-control.md#mobile-push-notifications) for the two `/config` toggles and delivery troubleshooting.

Dispatch sends its own notification when a Code session it spawned finishes or needs your approval, described in [sessions from Dispatch](https://code.claude.com/docs/en/desktop.md#sessions-from-dispatch).

### Start a session from a link

To send someone to the Claude mobile app's new-session page with a prompt, repository, branch, permission mode, or model filled in, add parameters to `https://claude.ai/code/new`.

This link opens the page with `acme/web-gateway` selected, Plan mode on, and a prompt in the box, ready to review and send:

```text theme={null}
https://claude.ai/code/new?repo=acme/web-gateway&mode=plan&q=Find%20why%20the%20deploy%20failed
```

URL-encode each value, with spaces written as `%20` rather than `+`.

| Parameter | Value |
| :- | :- |
| `q` | Text for the prompt box. The alias `prompt` is also accepted |
| `repo` | A GitHub repository to select, written `owner/name` |
| `branch` | A branch of that repository to select. Requires `repo` |
| `mode` | `plan` to select [Plan mode](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode), or `code` to select Accept edits mode for a cloud session and Manual mode for a [Remote Control](#continue-a-local-session-with-remote-control) session |
| `model` | A model ID such as `claude-sonnet-5-5`. The session runs on that model, and the default model of whoever opens the link doesn't change. Requires the Claude app for iOS, version 1.261109 or later, or for Android, version 1.261118 or later |

The app ignores `model` and keeps the person's default model in any of these cases:

* They can't choose the linked model in their model picker
* Their organization sets the model for them
* The linked model supports [Auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) and their default model doesn't, because the app doesn't let a link give anyone access to Auto mode

On some Android accounts, the app also ignores `mode=code` and any linked model that doesn't support Auto mode.

If the app isn't installed, the link opens in the browser instead, which reads the [prefill parameters for claude.ai/code](https://code.claude.com/docs/en/web-quickstart.md#pre-fill-sessions) and ignores `branch`, `mode`, and `model`.

## Limitations

The mobile client covers most of what a session needs, with a few limitations:

* **Local-only commands**: commands that only run in the terminal interface, such as `/plugin` and `/resume`, don't work from the app. The [Remote Control limitations](https://code.claude.com/docs/en/remote-control.md#limitations) list the commands that do work from mobile and how their behavior differs.
* **Permission modes**: cloud sessions offer Accept edits, Plan, and Auto, and Remote Control sessions offer Manual, Accept edits, Plan, and Auto. You can't select Bypass permissions from the app in either case. See [switch permission modes](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes) for when Auto is available.

## Related resources

* [Platforms and integrations](https://code.claude.com/docs/en/platforms.md): compare every surface Claude Code runs on
* [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md): how cloud sessions run and how to move work to and from your terminal
* [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments.md): network access levels, environment variables, and setup scripts for cloud sessions
* [Remote Control](https://code.claude.com/docs/en/remote-control.md): continue a local session from any device
* [Sessions from Dispatch](https://code.claude.com/docs/en/desktop.md#sessions-from-dispatch): how Dispatch tasks become Code sessions in the Desktop app
* [Channels](https://code.claude.com/docs/en/channels.md): ask Claude something from your phone via Telegram, Discord, or iMessage while the work runs on your machine
