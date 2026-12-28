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

# Let Claude coordinate ongoing work with Projects

> Hand Claude a stream of related tasks in one conversation and let it run them as parallel cloud sessions that share repositories, instructions, and memory.

> [!NOTE]
>
> Projects are in public beta on Pro, Max, Ultra, Team, and Enterprise plans. Look for the **Projects** item in the sidebar at [claude.ai/code](https://claude.ai/code) or in the Code tab of the [desktop app](https://code.claude.com/docs/en/desktop.md). If you don't see it there, check the **More** menu or the tabs in **Your library**.
>
> * **Pro, Max, and Ultra**: if you don't see the **Projects** item, Anthropic might not have turned Projects on for your account.
> * **Team and Enterprise**: if you don't see the **Projects** item, ask an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) to [turn Projects on](#turn-projects-on-for-your-organization). If you see "Project coordinator is off for your organization" or "Projects aren't available to you right now", do the same. If you're on a custom role, ask the Owner to check [the permissions your role needs](#give-custom-roles-access-to-projects).
> * **Enterprise Standard and Chat seats**: select **Projects** in the sidebar at [claude.ai](https://claude.ai). Your seat doesn't include Claude Code, so the Code tab isn't available to you.
>
> To run work in parallel without Projects, see [Run agents in parallel](https://code.claude.com/docs/en/agents.md).

A project is one ongoing conversation where Claude coordinates a stream of related work for you. You tell it what needs doing and it starts a thread for each task.

Threads run in parallel, and you can check on them and steer them from your phone. Each one is a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) unless you let Claude [run it on your computer](#run-a-thread-on-your-own-computer). Cloud threads keep going after you close your laptop.

## What you can do with a project

If you already know the work you want a project to run, go straight to [Create a project](#create-a-project).

With a project, you send work to Claude as it comes up and check back on the results:

* **Send work to one place**: paste a bug report, a stack trace, or a list of tasks into the project conversation whenever one comes up. Claude starts a thread for each piece of work or passes it to the thread already working in that area, and answers quick questions in place.
* **Set context once**: every new thread starts with the project's instructions, so a rule you state once, such as which branch to target, reaches all of them.
* **Walk away and come back to finished work**: the [Overview pane](#see-what-needs-you-in-overview) shows which threads finished, which pull requests are ready for review, and which thread is waiting for your answer.

[Classic projects](#classic-projects) are the earlier kind of project in claude.ai chat and Cowork. They group conversations and reference files but have no threads.

## When to use a project

A project is worth creating when the work has a goal that outlasts one session and keeps producing tasks. These kinds of work suit a project well:

* **One goal across many repositories**: "Bring every service up to the new lint config." Claude can run a thread per repository, each with its own pull request, and the [Overview pane](#see-what-needs-you-in-overview) shows which ones are ready for review.
* **An area you keep feeding**: the bugs, stack traces, and review requests for one service, pasted into the conversation as they reach you. A pitfall you tell Claude to remember after one fix is in [project memory](#give-a-project-standing-context) for the next.
* **A build or migration bigger than a session**: "Build what `docs/spec.md` describes" or "Move the app off the deprecated ORM." The work splits into threads that each take a part, decisions you ask Claude to remember early on reach the later cloud threads, and the spec changes and bugs you find during the build go into the same conversation.
* **Work that isn't code**: a folder of contracts or a support-ticket export you keep coming back to with new questions, such as "find the ten most common integration mistakes in these tickets." Upload the documents instead of adding a repository, and threads deliver each write-up as a file in the project's [**Context** tab](#see-what-needs-you-in-overview).

In any of them you can send a batch of tasks, tell Claude to start without asking you to confirm, and walk away. When you're back, you can find the threads that need you under [**Waiting on you**](#see-what-needs-you-in-overview). You can also ask Claude to put part of the work on a schedule as a [cloud scheduled task](https://code.claude.com/docs/en/routines.md). If one of these is your situation, [create a project](#create-a-project).

### When something else fits better

A project still fits when only some tasks need your machine. Cloud threads work on GitHub repositories and on the files, folders, and Google Drive folders you upload to the project, and for the occasional task that needs a local database or a tool on your computer, you can ask Claude to [run that task's thread on your computer](#run-a-thread-on-your-own-computer). Something other than a project fits better in these cases:

* **One task that fits in a session**: "Fix the flaky login test." Start a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) yourself.
* **Work where every task needs your machine**: a local database, a device emulator, or an API behind your VPN. Use a local session, or [agent view](https://code.claude.com/docs/en/agent-view.md) to run several at once. If the work only needs local files, upload them to the project instead.
* **One task that repeats on a schedule with no conversation around it**: "Post a dependency report every Monday." Create a [cloud scheduled task](https://code.claude.com/docs/en/routines.md) on its own.
* **Several people giving Claude work and steering it together in a Slack channel**: see [Claude Tag](https://claude.com/docs/claude-tag/overview).

A project uses your plan faster than a single session does. [Usage and cost](#usage-and-cost) covers what draws on your plan and how to keep it down.

## How a project is organized

A project is one coordinating conversation with Claude plus the threads it starts to do the work. These are its parts:

* **The project conversation**: one long-running session where Claude acts as the Project coordinator. In that role, Claude takes what you send, decides what becomes a thread, and keeps track of every thread it started. It sees what threads report back, not every step they take.
* **Threads**: the workers. Each is a separate session with its own context window that does one piece of work and reports back to the conversation when it finishes. A cloud thread works on its own branch and opens a pull request when the work calls for one.
* **What a cloud thread starts with**:
  * The project's repositories and files, plus its [instructions and memory](#give-a-project-standing-context)
  * The `CLAUDE.md` in [each of the project's repositories](#what-threads-pick-up-from-your-repositories), but not the repositories' `.mcp.json` servers or `.claude/settings.json` hooks, permission rules, and `env`
  * The [connectors](#get-skills-plugins-connectors-and-tools-into-threads) on your claude.ai account that its environment's [network access](https://code.claude.com/docs/en/cloud-environments.md#network-access) allows
  * A [cloud environment](#choose-an-environment-for-threads) that sets its network access, environment variables, network secrets, and installed tools
* **The Overview pane**: where you [see all the threads at once](#see-what-needs-you-in-overview) and which of them need you.

Cloud threads don't pick up anything from the Claude Code setup on your own machine. [Get skills, plugins, connectors, and tools into threads](#get-skills-plugins-connectors-and-tools-into-threads) covers how to give them what they'd otherwise be missing.

Here is how those parts connect, from you through the conversation to the threads doing the work, with Overview tracking their state:

![Diagram of a project. You write in the project conversation, where Claude answers or starts a thread. Each cloud thread works on its own branch and pull request. The Overview pane lists threads by state, such as ready for review, waiting on you, and working.](https://mintcdn.com/claude-code/e8CLbxM17eD7cAiv/images/claude-projects-overview.svg?fit=max\&auto=format\&n=e8CLbxM17eD7cAiv\&q=85\&s=dbf446f69f0bbdb9961d21af207cb93b)

## Create a project

You create and use projects at [claude.ai/code](https://claude.ai/code), in the Code tab of the desktop app, or in the Claude mobile app for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) and [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude). In the browser and the desktop app, you can start a project in these ways:

* **From scratch**, when you know the stream of work you want Claude to run: open the **New project** dialog and name it. [Start a new project from scratch](#start-a-new-project-from-scratch) walks through the dialog.
* **From a cloud session that's already doing the work**: [bring the session's work into a project](#start-from-an-existing-cloud-session).

[Check the prerequisites](#check-the-prerequisites) first.

### Prerequisites

Before you create a project, check your plan, your GitHub setup, and what the work needs to reach:

* **Plan**: you're on a Pro, Max, Ultra, or Team plan, or you have an Enterprise seat other than **Lite**. Then check that you see a **New project** or **New** button:
  * **Pro, Max, and Ultra**: open [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) in a browser and look for the button. If you see "Page not found", Anthropic might not have turned Projects on for your account.
  * **Team and Enterprise**: [Projects must be on for your organization](#turn-projects-on-for-your-organization). On the **Projects** page in claude.ai chat or Cowork, a **New project** button isn't a sign that Projects are on, because it also creates [classic projects](#classic-projects). To check, open [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) in a browser. That page opens on Enterprise **Standard** and **Chat** seats too. If you don't see the **New project** button there, ask an Owner.
* **GitHub, if the project will work on code**: your code is on github.com rather than GitHub Enterprise Server, GitLab, or Bitbucket. Your connected GitHub account has push access to the repository, and the Claude GitHub App is installed on it. [Set up GitHub access](#set-up-github-access) has the steps.
* **Network access, secrets, and tools**: for cloud threads, these come from the project's [cloud environment](#choose-an-environment-for-threads). The default environment already reaches [common package registries](https://code.claude.com/docs/en/cloud-environments.md#default-allowed-domains), so check this only if the work needs other domains, a secret, or a tool that isn't preinstalled. If the work needs an MCP server, check that it shows as connected in your [claude.ai connectors](https://claude.ai/customize/connectors).

### Start a new project from scratch

Starting a project from scratch means opening the **New project** dialog, naming the stream of work, and optionally giving it a goal and the repositories and files it works on.

**1. Open Projects**

In a browser, go to [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse). In the Code tab of the desktop app, select **Projects** in the left sidebar, in its **More** menu, or in the tabs of **Your library**.

On that page, select **New project** or **New**.

**2. Fill in the New project dialog**

Scope the project to one stream of work you'll keep adding to, such as everything it takes to keep one API under its latency target. [When to use a project](#when-to-use-a-project) has more examples. Then fill in the dialog's fields:

* **Name**: how the project appears in the **Projects** list.
* **What do you want to work on?** (optional): one line that becomes the project's goal, such as "Hold p95 API latency under 200 ms". Claude in the conversation works toward it. You can add a goal later in **Project settings > Memory**.
* **Context** (optional): the GitHub repositories this project works on, plus any files, folders, or Google Drive folders threads should read. Click **+** for each. Add the repositories most tasks need rather than every one the work might touch; [Decide which repositories to add](#decide-which-repositories-to-add) covers the choice, and you can add more later in **Project settings > Environment**.
* **Project coordinator**: if you see this toggle, leave it on. If you turn it off, you create a [classic project](#classic-projects).

Standing rules for how threads should work go in [project instructions](#give-a-project-standing-context), which you set after the project exists.

**3. Create the project**

Click **Create project**. The project's conversation opens with a message box at the bottom, where you describe work for Claude.

On your first project, Claude takes a turn of its own as soon as the project is created, unless you send a message first. That turn uses your plan. In it, Claude may:

* Start one thread that explores the repository and proposes next steps, if the project has a repository it can read.
* Post **Setup recommendations**: repositories to add and scheduled tasks to create. Each recommended repository and scheduled task is on by default. Turn off the ones you don't want, then click **Update setup** to add the rest, or ignore the recommendations and describe work yourself.

The project is now in the sidebar, and its conversation is open. [Your first batch](#your-first-batch) covers what to set up before you send it work.

### Start from an existing session

On Team and Enterprise plans, you don't see a **Continue in project** option in a session's sidebar menu. On a Team plan, use [**Move to project**](#move-into-a-project) for a cloud session instead. On an Enterprise plan, [bring the session's work into a project yourself](#bring-work-into-a-project-yourself).

To bring a session's work into a project, look for the **Continue in project** or **Move to project** option in the session's sidebar menu or its **Move** submenu. If you see the **Move to project** option for a cloud session, [move the session into a project](#move-into-a-project).

If you see the **Continue in project** option for a session you started yourself, choose it, then pick from its submenu:

* Choose **Continue as new project** to create a new project from the session. The project opens, and Claude reads the session and posts **Setup recommendations** in the project conversation for you to confirm. The original session stays in your session list. If it was in the middle of a turn it keeps running, so stop it yourself if you don't want both working at once.
* Choose one of your existing projects to bring the session's work into that project. That project opens, and a message sent on your behalf asks Claude to read the session and pick up where it left off. The original session stays in your session list, unchanged.

A session on your own machine gets the same sidebar menu at claude.ai/code once you connect it through [Remote Control](https://code.claude.com/docs/en/remote-control.md#start-a-remote-control-session). From a project, Claude can't read the transcript of a session that connected while the [**Require trusted devices**](https://code.claude.com/docs/en/remote-control.md#trusted-devices) setting was on for your account. If that setting is off:

1. If the session isn't connected yet, run `/remote-control` in it. If it connected while that setting was on, disconnect it and connect it again first.
2. In a browser, find the session's row in the sidebar at [claude.ai/code](https://claude.ai/code), open its menu, and pick from the **Move > Continue in project** submenu.

#### Bring a session's work into a project yourself

If you don't see the **Continue in project** or **Move to project** option for a session, [start a project from scratch](#start-a-new-project-from-scratch) or open an existing one. Then either describe the session's work in the project conversation, or push the session's branch, add its repository to the project, and tell Claude the branch name.

Do the same for a session on your own machine if you don't see the **Move to project** option and one of these applies:

* The [**Require trusted devices**](https://code.claude.com/docs/en/remote-control.md#trusted-devices) setting is on for your account.
* You don't use Remote Control.

### Move a chat or cloud session into a project

You can move a claude.ai chat or a cloud session into a project, where it continues as a thread. Open the chat's or session's menu, choose **Move to project**, pick a project, and confirm if you're asked to. **Move to project** is available on Pro, Max, Ultra, and Team plans if you have Projects. It isn't available on Enterprise plans.

If you don't see the **Move to project** option in a cloud session's sidebar menu, check the **Move** submenu. To move the session into a new project, choose **Move to project**, type a name for the project, select **Create**, and confirm.

#### Find or delete a moved chat or session

The new thread starts from a copy, and the original is archived:

* **A chat**: the thread includes the chat's messages and files. You find the original under **Archived** in your chats list, where you can delete it but can't unarchive it.
* **A cloud session**: the thread includes the session's messages and the files you attached, but not files Claude made. You find the original with your [archived sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md#find-an-archived-session), where you can delete or unarchive it.

> [!WARNING]
>
> The archived original is deleted automatically, 14 days after the move at the earliest, and the thread stays in the project. Some originals aren't deleted automatically, including anything you moved before you first saw a 14-day notice in the move dialog.
>
> You can't stop the 14-day deletion for a chat. To keep a cloud session, unarchive the original within 14 days of the move.

If you delete the project, or choose **Delete** in the thread's menu, the archived chat or cloud session is usually deleted too. If it's still in your archive, delete it there. If you delete only the original, the thread and its files stay in the project.

If you delete the thread, the project conversation and other threads keep what Claude already read from it.

#### Move a local session from the desktop app

To move a local session into a project as a thread, use the session's menu in the desktop app. If the session has a worktree, first see [Keep uncommitted changes when a session is archived](https://code.claude.com/docs/en/desktop.md#keep-uncommitted-changes-when-a-session-is-archived). Then open the menu and choose the **Move to project** option if you see it there or in the **Move** submenu.

When you move a local session, the app copies part of it and archives the original:

* **What moves**: your messages, including anything you pasted, Claude's replies, and details such as the session's title, folder path, remote host, and tool names. Files that you attached can move too, apart from code and text files in the session's folder. The app also sends the repository's address and any remote host name to Anthropic when you open the menu and when you move the session.
* **What doesn't move**: tool output and the folder's code and text files. To bring your code, [push the branch and add the repository](#bring-work-into-a-project-yourself) before you move the session. After the move, tell Claude the branch name.
* **The original session**: the app archives it, but can leave it open if part of it couldn't be moved. Deleting the thread or project doesn't delete it.

### Set up GitHub access

Most GitHub setup happens once, not per project. You connect your GitHub account to Claude once, and the Claude GitHub App is installed once per repository, or once for a whole GitHub organization if you give it all repositories. You come back to these steps when you add a repository the Claude GitHub App doesn't cover yet or one in a GitHub organization that enforces SSO.

**1. Connect your GitHub account**

If you haven't used claude.ai/code before, your first visit walks you through connecting GitHub; see [Connect GitHub](https://code.claude.com/docs/en/web-quickstart.md#connect-github). Otherwise use one of the [GitHub authentication options](https://code.claude.com/docs/en/claude-code-on-the-web.md#github-authentication-options).

**2. Install the Claude GitHub App on the project's repositories**

Install the [Claude GitHub App](https://github.com/apps/claude) and grant it the repositories the project will use. On a repository owned by a GitHub organization, only an organization owner can complete the install; if you aren't one, GitHub sends the owner an install request and the project can't use the repository until they approve it.

**3. Authorize SSO for organizations that enforce it**

If a GitHub organization enforces SAML SSO, reconnect GitHub and authorize the Claude app for that organization. Until you do, that organization's private repositories don't appear in the **New project** dialog or **Project settings > Environment**.

When one of these steps is incomplete, the **New project** dialog and the project page name the missing step and link to where you finish it. Finish the step there, then click **Check again** if the dialog offers it. If a repository is still missing from the list afterward, open the Claude GitHub App's installation on GitHub, at [github.com/settings/installations](https://github.com/settings/installations) for a personal account, and confirm the repository is listed under **Repository access**. For the error messages a thread or the project reports when access is still wrong, see [Repository access errors](#repository-access-errors).

## Work in a project

Give Claude work through the project conversation: tasks one at a time or several at once, plus updates and loose thoughts as they come up. Claude routes each message, and threads do the work and report back.

### Your first batch

Before you send a new project a batch of work, set it up so the first threads come back the way you want:

1. [Write project instructions](#write-project-instructions): the brief every thread starts from, such as which branch to target, how a thread checks its work, and what needs your go-ahead.
2. Send one small piece of the real work, or start one of the threads Claude suggested if it offered any, and open the thread when it finishes to see how it reports back and what it did on its branch. If it assumed something wrong or couldn't reach what it needed, [Threads guessed or stalled instead of asking](#threads-guessed-or-stalled-instead-of-asking) covers where to fix that.
3. Check the model and effort for new threads in the **Threads** setting in **Project settings > General**. To use a different model for one task or thread, see [Choose models and let Claude manage context](#choose-models-and-let-claude-manage-context).
4. Ask Claude to [propose threads before starting them and to run a few at a time](#tune-how-claude-runs-a-project), and drop those limits once a few threads come back the way you want.

### Send work and read results

Claude decides where each message you send in the conversation goes:

* A quick question usually gets an answer in the conversation.
* New work goes to a new thread or to a thread already working in that area, and Claude tells you which. Each new thread shows up in the conversation, and you click it to open the thread.
* Several unrelated tasks in one message become separate threads.

If Claude routes something differently than you wanted, say so. [Tune how Claude runs a project](#tune-how-claude-runs-a-project) lists things you can tell it, such as reusing an existing thread for follow-ups or answering in place instead of starting a thread.

A thread's full results stay in the thread, so open the thread to read them. Files a thread produced are also in the project's [**Context** tab](#see-what-needs-you-in-overview).

Sometimes Claude proposes threads instead of starting them, in a **Suggested threads** list. Click the arrow on a suggestion to start that thread. When several are listed, a button under the list starts all of them.

### Review a thread's pull request

When a cloud thread changes code, this is what it does unless you tell it otherwise:

* **Branch**: works on a new branch, started from the repository's default branch.
* **Pull request**: opens one when you ask, and can open one on its own for a bug fix or another concrete change.
* **After it opens**: watches the pull request with [auto-fix](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests) turned on, whether or not auto-fix is on for your other cloud sessions. It pushes fixes when CI fails, addresses review comments, and replies in the thread when checks pass and the pull request is ready for you.

To change when threads open pull requests, for example only when you ask, or which branch they start from, say so in the task or in [project instructions](#write-project-instructions).

### See what needs you in Overview

The Overview pane beside the conversation tracks the project's threads. It's already open the first time you open a new project. To reopen it after you close it, click the side panel button at the top right of the project. While the pane is closed, the button shows a dot when a thread is waiting on you.

In the desktop app, a notification appears by default when Claude posts in the conversation, a thread hits an error, or a thread needs your input. None appears while you're viewing the project. To also get one each time a thread finishes a turn, or to turn them off for a project, choose **Notifications** in the project's sidebar menu. In a browser, check the dot on that side panel button.

The pane's **Threads** tab groups threads by state:

| Group | What's in it |
| :- | :- |
| **Ready for review** | Threads whose pull request is open and awaiting review |
| **Waiting on you** | Threads that need your reply or approval, or that failed |
| **Working** | Threads still running |
| **Landing** | Threads whose pull request is queued to merge, or approved with auto-merge on |
| **Idle** | Threads that finished and aren't waiting on anything |
| **Resolved** | Threads marked done: by you from the thread's menu, by Claude once you've taken the last step, such as merging its pull request, or automatically after a week with no activity. You can reopen one from the same menu |

Open the project's files and scheduled tasks in the pane:

* **Context**: the files and folders you added and the files that threads produced. Click the **Context** tab beside **Threads**.
* **Scheduled tasks**: the [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md) Claude set up from this project. Select it from the **+** after the tabs.

### Open a thread when you need control

Click a thread in the conversation or its row in the **Threads** tab to open the thread in the Overview pane. From there you can:

* Read Claude's messages and see what the thread is working on now.
* Steer the task by writing in the thread's own message box. A message there goes straight to that thread, while a follow-up in the project conversation reaches it only when Claude matches the follow-up to that thread.
* Answer a permission prompt the thread is waiting on.
* Interrupt the thread with **Stop**, which replaces the send button while the thread is working.

### Choose models and let Claude manage context

Set the model and [effort level](https://code.claude.com/docs/en/model-config.md#adjust-effort-level) for new threads, and the model for the project conversation, in **Project settings > General**:

* **Threads**: the model and effort for new threads. To use a different model for one task, ask for it in the task; for a thread already running, use that thread's model picker.
* **Coordinator**: the model for Claude in the project conversation.

Threads [compact](https://code.claude.com/docs/en/glossary.md#compaction) automatically, and the conversation works from recent messages, recent threads, and project memory rather than its full history. Put anything Claude should remember in [project memory](#give-a-project-standing-context). If one thread outgrows its context, it shows [Claude ran out of context on this turn](#context-limit).

### Tune how Claude runs a project

Tell Claude in the conversation how many threads to run at once, when to post updates, and when to open pull requests. If Claude is coordinating in a way you don't want, say so. For example, you can say:

* "Propose threads and wait for my go-ahead before starting them" or "Start these now without asking me to confirm"
* "Run at most two threads at a time" or "Reuse an existing thread for follow-ups in the same area"
* "Post shorter updates" or "Only post when something finishes or is blocked"
* "Give me a status update on every thread"
* "Do this task with a smaller model"
* "Don't open a pull request until I've seen the plan"
* "Tell me what's wrong in these repositories and don't fix anything yet", when you want to go through the findings before any of them becomes a thread
* "Answer that here instead of starting a thread", when Claude starts a thread for something you meant as a quick question

Claude saves preferences like these to [project memory](#give-a-project-standing-context) on its own and follows them in later cloud threads. They're instructions Claude keeps to, not enforced settings, so a thread limit you give this way isn't a hard cap. Add one to project instructions when you want it worded exactly and applied to every thread from the start.

### Unblock a thread waiting on approval

When a thread needs your approval, the prompt is inside that thread and the thread waits until you answer it. If you tell Claude in the project conversation to proceed, the thread keeps waiting.

Threads run in [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) when it's available, so most tool calls run without asking you. Cloud threads don't read [permission rules](https://code.claude.com/docs/en/permissions.md) from a repository's `.claude/settings.json`, so you rely on auto mode and on the approvals you give.

### Run a thread on your own computer

Some tasks need something only your computer has, such as a local database, a device emulator, or an API behind your VPN. For a task like that, ask Claude to run its thread on your computer. When Claude starts it as a [Remote Control](https://code.claude.com/docs/en/remote-control.md) session, that thread is a Claude Code session in a folder on your computer.

Compared with a cloud thread, a thread that runs through Remote Control:

* Works with the files, tools, MCP servers, and Claude Code settings on that machine, including its hooks and permission rules, instead of the project's cloud environment
* Starts with the project's instructions, but not with its memory files loaded
* Runs only while that computer is awake with Remote Control turned on

On Team and Enterprise plans, [Remote Control must be on for the organization](https://code.claude.com/docs/en/remote-control.md#requirements), and an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) turns it on.

**1. Connect the folder**

On the computer that has the folder the task needs, make it available through Remote Control in one of two ways. Both need Claude Code v2.1.302 or later on that computer.

* **In the Claude desktop app**: set the [Remote Control dropdown](https://code.claude.com/docs/en/desktop.md#choose-what-remote-control-does) to **Continue and start new sessions** or **Only start new sessions**. Add the folder to the **Folders** list in the app's settings. Threads can run on this computer while the app is open. If you don't see the dropdown, connect from a terminal instead.
* **In a terminal**: run `claude remote-control` in the folder and leave it running. In a git repository, add `--spawn worktree` to give each thread there its own [worktree](https://code.claude.com/docs/en/worktrees.md) instead of the folder itself.

**2. Ask for the task**

In the project conversation, choose **Work locally** from the **+** menu, or **Work in a local folder** in the desktop app, and write what you want done. Saying in the message that the task should run on your computer works too.

**3. Allow the folder if Claude asks**

For a folder outside **Folders Claude can use without asking** in **Project settings > Environment**, Claude answers with an **Allow Claude to work in a folder on your computer** card. If the card lists several folders, pick one.

Two threads working in one folder at the same time can overwrite each other's changes. If the folder is a git repository, you can turn on **Worktree** in the folder's options to give this thread its own worktree instead. Then click **Allow once** on the card.

The thread runs in [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode), so Claude runs commands and edits files in that folder without asking you each time. If auto mode is unavailable or turned off in that computer's Claude Code, the thread runs without it, and any permission prompt it raises waits for your answer in the thread, as [Unblock a thread waiting on approval](#unblock-a-thread-waiting-on-approval) describes.

To run the thread in another mode, start `claude remote-control` with [`--settings`](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session) and a file that sets [`disableAutoMode`](https://code.claude.com/docs/en/settings-reference#disableautomode) to `"disable"`. Then [`permissions.defaultMode`](https://code.claude.com/docs/en/permission-modes#start-in-a-different-mode), in that file or in that computer's settings, can pick another mode, such as `default`, `plan`, or `dontAsk`.

While the thread runs, a laptop icon in its header shows whether your computer is connected. Click it to see which folder the thread is using or to turn the connection off. The thread pauses while that computer is asleep, and stops if the desktop app or `claude remote-control` quits.

* **To get the thread going again**: see [Lost contact with your folder](#lost-contact-with-your-folder)
* **To keep the computer from sleeping on its own**: in the desktop app, set the **Keep computer awake for Claude Code** dropdown to **While Remote Control is on** in **Settings > Code** or **Settings > Claude Code**

### Message another project

Claude in one project can message Claude in another of your projects, to pass on a decision, ask a question, or hand over work. Messages between projects are available on Pro, Max, and Ultra plans. On Team and Enterprise plans, an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) first needs to turn on the **Messages between projects** setting at [**Organization settings > Projects**](https://claude.ai/admin-settings/projects).

In the project conversation, say what to send and name the project it goes to. For example:

* "Tell my Payments API project that the v2 endpoint is live"
* "Ask my Docs site project which pages still mention the old endpoint"
* "Send this stack trace to my Mobile app project and ask for a fix"

The first time you message a project, Claude shows you the message and asks before sending it:

* **Allow once**: sends this message
* **Always allow**: sends this message and lets the two projects message each other from then on.
* **Deny**: doesn't send the message

If Claude in the other project replies, the reply appears in the conversation you sent the message from.

#### Stop messages between projects

At claude.ai/code or in the desktop app, open **Project settings > General** and turn off **Let this project and other projects message each other**. This also clears the project's **Always allow** choices for messages.

### Let Claude read another project

If you turn on access to one of your projects, Claude in all your other projects can read its [project conversation](#how-a-project-is-organized), threads, files, and instructions. In some cases it can also read the [project memory](#give-a-project-standing-context). Claude can stop, rename, archive, or restore the project's threads too. Access is available on Pro, Max, and Ultra plans and is off for each project by default.

To have Claude read another project, name it in the project conversation and say what you need, such as "Check my Payments API project for how it handles retries". Claude then asks for access. If you select **Always allow**, you turn on that project's **Let Claude access this project from elsewhere** setting. Claude in all your other projects can then access that project until you turn the setting off.

#### Turn Claude's access to a project on or off

At claude.ai/code or in the desktop app, open **Project settings > General** in the project you want Claude to read, and turn **Let Claude access this project from elsewhere** on or off. When it's on, [Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) can access the project too.

If you allow access to a project in Claude Duet, Claude in your other projects can access it too, unless you turned that project's setting off. If you turn on **Access all my projects** in Claude Duet's settings, all your projects open to each other, except any whose setting you turned off. If you turn that switch off later, the projects it opened stay open.

## Give a project standing context

Project memory, project instructions, and the project's repositories, files, and environment carry context across threads. You set each one once.

| Context | What it carries | How you set it |
| :- | :- | :- |
| Project memory | Notes Claude keeps about the project, such as requirements, decisions, and pitfalls, stored as files. Every cloud thread reads the index file `MEMORY.md` when it starts and opens the other files when it needs them | Ask Claude in the project conversation or any cloud thread to remember a requirement, a decision, or a pitfall, or to forget one. Read the files, or delete any except `MEMORY.md`, in **Project settings > Memory** |
| Project instructions | Text sent to each new thread and to Claude in the project conversation, up to 16,000 characters. [Write project instructions](#write-project-instructions) covers what to put in it | **Project settings > General > Project instructions**, or ask Claude to change the instructions |
| Repositories, files, and environment | The repositories every cloud thread clones, the folders and files it can read under `/mnt/project-files`, and the cloud environment it runs in | Repositories and environment in **Project settings > Environment**, or ask Claude in the conversation to add a repository to the project. [Files and folders](#add-files-and-folders) in the project's [**Context** tab](#see-what-needs-you-in-overview) |

> [!NOTE]
>
> Project memory is separate from the [auto memory](https://code.claude.com/docs/en/memory.md#auto-memory) of your local sessions. Its files appear under **Auto memory** in **Project settings > Memory**.

Each cloud thread also reads the `CLAUDE.md` files in the project's repositories when it starts. Put instructions about a repository in its `CLAUDE.md`, and notes about the project in project memory.

If memory is off in your [claude.ai settings](https://claude.ai/settings/capabilities?highlight=memory), Claude can't read or save project memory. Turn it on there, then [restart Claude](#claude-hasnt-responded) and start a new thread.

### Write project instructions

Project instructions are the brief every new thread starts from. Click the gear in the project header to open **Project settings**, then go to **General > Project instructions**. A useful brief covers:

* What the project is for
* Where the work happens: which repositories, which branch to start from, how to name pull requests
* How a thread checks its own work before calling it done
* What to do when something it needs is missing
* What needs your go-ahead first

For example:

```text theme={null}
This project holds p95 latency for the payments API under 200 ms: profiling, query and caching fixes, and the dependency upgrades that come with them, in the payments-api repository.

- Branch from main and open one draft pull request per thread.
- Before you call work done, run `make test` and `make lint` and paste the summary lines in your final message.
- If you can't reach something you need, such as a repository, a secret, an API, or a connector, say exactly what's missing in your first message and stop. Don't substitute, mock, or guess.
- Don't merge, force-push, or change CI configuration without asking me in the thread.
```

Rules about one repository, such as its build commands, belong in that repository's `CLAUDE.md`, which every cloud thread reads when the repository is part of the project. Once work is underway, when you correct a thread, also tell Claude to remember the correction: it goes into [project memory](#give-a-project-standing-context) and later cloud threads start with it.

### Decide which repositories to add

Every cloud thread starts with the code and `CLAUDE.md` of the repositories you add to the project, but [not their `.mcp.json` servers or `.claude/settings.json` hooks, permission rules, and `env`](#what-threads-pick-up-from-your-repositories). Repositories you don't add are still within reach: a cloud thread can add one to itself when its task needs it. Most projects use both:

* **Add it to the project**, in the **New project** dialog, in **Project settings > Environment**, or by asking Claude in the conversation to add it to the project. Every cloud thread from then on clones it and starts with its `CLAUDE.md` loaded, whether or not the task touches it.
* **Leave it off and let threads add it when needed.** A cloud thread whose task needs a repository the project doesn't have can add it to itself, and a note in the thread says it was added to this thread only. The clone happens partway through the task, so that repository's `CLAUDE.md` wasn't there when the thread started. The next thread starts without it. A repository added this way needs the same [prerequisites](#check-the-prerequisites) as a project repository: the Claude GitHub App installed on it and push access from your GitHub account.

A project doesn't need a repository at all. Its cloud threads can still research, write documents, and write and run code in their own sandbox. They deliver files to the project's **Context** tab. Any of its cloud threads can still add a repository to itself when a task calls for one.

For a project that spans many repositories, such as one feature with server, web, mobile, and desktop code, add the one or two repositories nearly every task touches and name the others in [project instructions](#write-project-instructions) so Claude knows where the rest of the code lives. Cloud threads then start small and pull in the other repositories only for the tasks that need them.

### Add files and folders

To give threads files and folders to read, add them in the **New project** dialog's **Context** field, or afterward in the project's [**Context** tab](#see-what-needs-you-in-overview). These limits apply to what you add:

* **Files you upload at claude.ai/code or in the desktop app**: up to 1,000 files and 2 GB at a time, with a single file up to 480 MB.
* **Folders you upload**: hidden files and `node_modules` aren't added. A project holds up to 10 folders and Google Drive folders combined, and single files don't count toward that limit.
* **Changes after upload**: uploads are copies, so a change you make on your computer afterward doesn't reach the project until you upload the file again and choose **Replace** when asked about the existing name.

### What threads pick up from your repositories

Cloud threads can load each repository's skills, agents, and commands. A cloud thread starts with each repository's `CLAUDE.md` instructions, but not the repositories' `.mcp.json` servers or `.claude/settings.json` hooks, permission rules, and `env`.

| In each repository | In a cloud thread |
| :- | :- |
| `CLAUDE.md`, `.claude/CLAUDE.md`, and `.claude/rules/` at the repository root | Loaded from every repository when the thread starts. [Path-specific rules](https://code.claude.com/docs/en/memory.md#path-specific-rules) don't load at the start |
| Skills, agents, and commands under `.claude/` | Loaded from every repository, except in [threads that skip them](#threads-that-skip-repository-skills) |
| MCP servers in `.mcp.json` | Not loaded. Use the connectors on your claude.ai account instead, as [Get skills, plugins, connectors, and tools into threads](#get-skills-plugins-connectors-and-tools-into-threads) describes |
| Permission rules in `.claude/settings.json` | Not applied. Approve tool calls inside the thread, as [Unblock a thread waiting on approval](#unblock-a-thread-waiting-on-approval) describes, or [run the thread as a Remote Control session](#run-a-thread-on-your-own-computer) |
| Hooks in `.claude/settings.json` | Not run. To use your hooks, [run the thread as a Remote Control session](#run-a-thread-on-your-own-computer) |
| `env` in `.claude/settings.json` | Not applied. Set environment variables in the [cloud environment](#choose-an-environment-for-threads) |

#### Threads that skip repository skills

A cloud thread doesn't load its repositories' skills, agents, or commands in cases such as these:

* **Older thread**: if the thread started before October 1, 2026, ask Claude to start a new one
* **Repository name that starts with a dot**: if the thread started before December 8, 2026 and a repository name other than `.github` or `.permissions` starts with a dot, ask Claude to start a new thread
* **Self-hosted environment**: [add your skills, agents, and commands to the runner image](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#how-each-session’s-config-is-assembled)

### Choose an environment for threads

Every new cloud thread starts in the project's [cloud environment](https://code.claude.com/docs/en/cloud-environments.md). The environment sets which domains threads can reach, which environment variables they have, which network secrets are added to their requests, and what the setup script installs before Claude starts. Cloud threads use a default environment until you pick one in **Project settings > Environment**.

If cloud threads need to reach an internal API or a private package registry, or need a token your machine normally holds, change the environment rather than the project: see [Network access](https://code.claude.com/docs/en/cloud-environments.md#network-access), [Add network secrets](https://code.claude.com/docs/en/cloud-environments.md#add-network-secrets), and [Setup scripts](https://code.claude.com/docs/en/cloud-environments.md#setup-scripts).

### Get skills, plugins, connectors, and tools into threads

Cloud threads don't have the skills, MCP servers, plugins, and tools installed only on your machine. A thread that Claude runs on your machine through [Remote Control](https://code.claude.com/docs/en/remote-control.md) uses what's installed there. To make skills, plugins, MCP servers, and tools available to cloud threads, do the following:

* Skills: enable them for your claude.ai account, and cloud threads load the [skills you enable there](https://code.claude.com/docs/en/skills.md#skills-in-cowork-and-cloud-sessions), apart from [some threads in a self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#how-each-session’s-config-is-assembled). For skills committed to a repository, see [What threads pick up from your repositories](#what-threads-pick-up-from-your-repositories).
* Plugins: enable them for your claude.ai account at [claude.ai/customize/plugins](https://claude.ai/customize/plugins), and the cloud threads that Claude starts load them.
* MCP servers: cloud threads get their MCP tools from the connectors on your claude.ai account, which are MCP servers you connect once at [claude.ai/customize/connectors](https://claude.ai/customize/connectors). [How connectors reach Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code) lists the rules for cloud sessions and the settings that turn connectors off.
* Command-line tools and packages: install them in the environment's [setup script](https://code.claude.com/docs/en/cloud-environments.md#setup-scripts).

To see which connectors a running cloud thread has at claude.ai/code, open the thread and select **Connectors** from the **+** menu beside its message box. Turning a connector off there removes it from that thread and saves that as your account default, so new threads and claude.ai chats start without it until you turn it back on. A cloud thread picks up a connector you add or reconnect after the next message you send it.

## Project settings reference

You change project settings at claude.ai/code or in the desktop app, not in `settings.json`. Open **Project settings** from **Settings** in the project's sidebar menu or from the gear in the project header.

Settings save as you change them; a text field you're editing, such as the goal or instructions, shows **Save changes** and **Discard** until you leave it. Changes to instructions, repositories, and environment in **Project settings** reach new threads, not threads already running.

| Setting | Section | What it controls |
| :- | :- | :- |
| Name and icon | General | The project's name and icon in the sidebar |
| Initial goal | Memory | The project's one-line goal |
| Coordinator | General | The model for Claude in the project conversation |
| Threads | General | The model and [effort level](https://code.claude.com/docs/en/model-config.md#adjust-effort-level) for new threads |
| Project instructions | General | [Standing rules](#give-a-project-standing-context) every new thread receives |
| Repositories in every thread | Environment | The repositories new cloud threads clone |
| Cloud environment | Environment | The [cloud environment](#choose-an-environment-for-threads) new cloud threads run in |
| Usage | Usage | [Token use](#usage-and-cost) by thread |
| Memory | Memory | The project's [memory files](#give-a-project-standing-context) |
| Continue threads automatically when usage limits reset | General | Whether a thread or the project conversation that [stops at a usage limit](#usage-limit-reached) continues on its own when the limit resets. On by default. |
| Let Claude access this project from elsewhere | General | Whether Claude in [your other projects](#read-another-project) can read this project and manage its threads. Off by default, unless you allowed access in Claude Duet. |
| Let this project and other projects message each other | General | Whether this project can [message your other projects](#message-another-project) and receive messages from them. On by default. |
| Restart Claude | Advanced | Restarts the project conversation when [Claude stops responding there](#claude-hasnt-responded) |
| Pause | Advanced | Pauses the project; see [Pause, archive, or delete a project](#pause-archive-or-delete-a-project) |

### Pause, archive, or delete a project

Use the **Pause** button in **Project settings > Advanced**, and the **Archive** and **Delete** options in the project's sidebar menu:

* **Pause**: interrupts the project conversation and every running cloud thread, and blocks new threads, scheduled task runs, and messages until you resume it. Click **Resume** in the same place or on the banner that replaces the project's message box; a paused thread continues when you send it a message after that.
* **Archive**: hides the project from the sidebar and archives its cloud threads, which stops any that were running or watching a pull request. Scheduled tasks in the project don't run while it's archived. To bring the project back, open it from the Projects page and click **Unarchive**, then tell Claude in the project conversation which work to pick up.
* **Delete**: permanently removes the project along with its threads, its memory, and its files, and turns off the project's scheduled tasks. This can't be undone. Branches and pull requests the threads pushed to GitHub aren't affected.

After you pause or archive the project, a [thread on your computer](#run-a-thread-on-your-own-computer) keeps running. To stop that thread, click the laptop icon in its header and select **Disconnect**.

## Turn Projects on for your organization

To turn Projects on for a Team or Enterprise organization, an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) needs to turn on three settings in this order: **Cloud sessions**, **Chat and Cowork unified**, and **Project coordinator**. On a Team plan, the **Project coordinator** setting can be on by default, and you can [turn it off](#turn-projects-off). Some organizations can't use Projects, so check the [organization and seat requirements](#organization-and-seat-requirements) before you start.

**1. Turn on Cloud sessions**

Go to [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) and turn on the **Cloud sessions** setting.

**2. Turn on Chat and Cowork unified**

Go to [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) and turn on **Chat and Cowork unified**, the setting for the [unified Claude experience](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude).

**3. Turn on Project coordinator**

Go to [**Organization settings > Projects**](https://claude.ai/admin-settings/projects) and turn on the **Project coordinator** setting. [Project coordinator](#how-a-project-is-organized) is the role Claude takes in a project.

![The Projects page of organization settings, showing the Project coordinator setting marked Beta with its toggle turned on.](https://mintcdn.com/claude-code/m8g1GCAfXOC2S2lu/images/projects-admin-coordinator-light.png?fit=max\&auto=format\&n=m8g1GCAfXOC2S2lu\&q=85\&s=88b5f523430e9211c50926447a6bb5c1)

To confirm Projects are on, go to [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) and check that it has a **New project** button.

For billing and data exports, see the Help Center article [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization).

### Organization and seat requirements

Projects aren't available to some organizations, including those that have:

* [HIPAA enabled](https://code.claude.com/docs/en/hipaa-setup.md)
* [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention.md)
* Customer-managed encryption keys (CMEK)
* Some [custom data retention](https://support.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans) settings. If yours is one of them, you see "Projects isn't available for organizations with a custom data retention period" when you turn on the **Project coordinator** setting.

On Enterprise, members need a [seat type](https://support.claude.com/en/articles/13393991-purchase-and-manage-seats-on-enterprise-plans) other than **Lite**, such as **Standard** or **Chat**. To change a member's seat type, go to [**Organization settings > Members**](https://claude.ai/admin-settings/members).

### Give custom roles access to Projects

If your Enterprise organization uses [custom roles](https://support.claude.com/en/articles/13930452), a member on a custom role needs six permissions to use Projects. Turn the permissions on in the role at [**Organization settings > Roles**](https://claude.ai/admin-settings/roles):

* **Chat section**: **Chat**, **Code execution and file creation**, **Chat and Cowork unified**, and **Projects**
* **Claude Code section**: **Claude Code** and **Claude Code cloud sessions**. A member on a **Standard** or **Chat** seat needs these two permissions too.

When a custom role is missing one of the six permissions, you see an **On for some roles** caption beside the **Project coordinator** toggle at [**Organization settings > Projects**](https://claude.ai/admin-settings/projects). To add the missing permissions, select **Edit role access** beside the toggle.

If a role uses the **All generally available** option, also turn on the **Projects** permission in that role, because Projects are in beta.

### Members keep classic projects

After you turn Projects on, members keep their classic projects, the kind they already have in claude.ai chat and Cowork.

A member can upgrade a classic project they created, from that project's page. Some projects can't be upgraded, such as a shared or archived project.

After an upgrade, the member has two projects, the new one and the original:

* **The new project**: has copies of the original's instructions, files, and memory. Its `UPGRADE-NOTES.md` file lists anything that was skipped.
* **The original**: archived. The member can restore it from its page with the **Restore** button. The new project stays, and what they added to it isn't copied back.

### Turn Projects off

To turn Projects off, go to [**Organization settings > Projects**](https://claude.ai/admin-settings/projects) and turn off the **Project coordinator** setting. While it's off, members can still open, read, pause, archive, and delete their projects, but they can't send messages or start threads. In place of the message box, they see a message such as "Project coordinator is off for your organization. Ask your admin to turn it on."

[Cloud scheduled tasks](https://code.claude.com/docs/en/routines.md) in a project skip their runs while the **Project coordinator** setting is off.

#### Stop threads that are already running

When you turn the **Project coordinator** setting off, threads that are already running aren't interrupted. To stop them, ask members to do this:

* **Cloud threads**: [pause their projects](#pause-archive-or-delete-a-project), then resume them after you turn the **Project coordinator** setting back on.
* **Threads on their own computer**: [quit the desktop app or `claude remote-control`](#run-a-thread-on-your-own-computer), whichever they connected the folder with.

## Usage and cost

A thread that stops at your plan's limit waits and by default continues on its own when the limit resets. Its work then counts against your next usage window. To keep threads from continuing, see [A thread hit the usage limit](#usage-limit-reached).

If you need more usage than your plan includes, [add usage credits to your subscription](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription). If you manage a Team or Enterprise organization, see [Manage costs for your organization](https://code.claude.com/docs/en/costs.md#manage-costs-for-your-organization) and the [Claude Enterprise consumption guide](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide).

### What draws on your plan

You reach your usage limits sooner with a project than with a single session, especially on a Pro plan.

Running threads, the project conversation, and threads watching a pull request each use your plan:

* **Running threads**: each is a full session, and several can run at once.
* **The conversation**: Claude uses tokens of its own reading what threads report and deciding what to do next.
* **Threads watching a pull request**: an idle thread wakes up and uses your plan again when CI fails or a review comment arrives on its pull request. To stop that, ask in the thread for it to stop watching the pull request.

An idle project uses your plan only when something wakes it, such as a scheduled task, a watched pull request, or a thread [waiting on a limit](#usage-limit-reached).

### See and reduce a project's usage

Open **Usage** in **Project settings** to see token use by thread and how much went to the project conversation. You can bring usage down in the following ways:

* When a thread has been idle longer than the [cache lifetime](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime), ask Claude to start a fresh thread for new work. The idle thread re-reads its whole conversation when a follow-up reaches it, so a fresh thread can use less.
* For work that doesn't need the largest model, [choose a smaller model](#choose-models-and-let-claude-manage-context), or a lower effort level for threads.
* Ask Claude in the project conversation to run fewer threads at a time, or to answer small questions itself instead of starting a thread.

## How projects relate to other Claude Code features

Several Claude Code features let more than one session work at the same time, so running work in parallel is not by itself what a project is for. In a project, Claude starts and tracks the sessions instead of you, and each one starts from the same instructions. This is how each neighboring feature connects to a project:

* **Claude Tag**: [Claude Tag](https://claude.com/docs/claude-tag/overview) is Claude in your team's Slack channels, on Team and Enterprise plans. Anyone in a channel can give it work, everyone in the channel sees and steers it, and it uses connections an admin set up for that channel.

  You give a project its work, and it uses your own GitHub access and connectors. [How Claude Tag differs from Cowork and Claude Code](https://claude.com/docs/claude-tag/concepts/how-it-works#how-claude-tag-differs-from-cowork-and-claude-code) has the side-by-side.
* **Cloud sessions**: every thread is a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) unless you let Claude run it on your machine. Either way, Claude starts and tracks it instead of you. You can also [bring the work of a cloud session you started yourself into a project](#start-from-an-existing-cloud-session).
* **Scheduled tasks**: when you ask for scheduled work in a project, Claude creates a [cloud scheduled task](https://code.claude.com/docs/en/routines.md) that runs as threads in that project and appears in its **Scheduled tasks** view. Scheduled tasks you create outside a project keep working on their own.
* **Remote Control**: [Remote Control](https://code.claude.com/docs/en/remote-control.md) connects claude.ai to a Claude Code session running on your machine. A project [uses it to run a thread on your computer](#run-a-thread-on-your-own-computer).
* **Local sessions and agent view**: a session you start yourself in your terminal or IDE stays outside your projects, though you can [bring its work into one](#start-from-an-existing-cloud-session). [Agent view](https://code.claude.com/docs/en/agent-view.md) is a screen for tracking several local sessions side by side, and you still start each one and give it its task yourself.
* **Worktrees**: a [worktree](https://code.claude.com/docs/en/worktrees.md) gives each local session its own working copy of a repository. Cloud threads don't need them: each clones its repositories into its own cloud sandbox and works on its own branch.
* **Agent teams**: an [agent team](https://code.claude.com/docs/en/agent-teams.md) is one terminal session that starts teammate sessions for a single task.
* **Subagents**: a [subagent](https://code.claude.com/docs/en/sub-agents.md) runs inside one session, does a side task in its own context window, and returns a summary to that session. A project's threads are whole sessions that Claude starts and that report back to the project conversation, and a thread can still use subagents for its own side tasks.

[Run agents in parallel](https://code.claude.com/docs/en/agents.md) compares these options side by side.

### Classic projects

A classic project is the earlier kind of project in claude.ai chat and Cowork. It groups conversations and reference files, without threads or a [Project coordinator](#how-a-project-is-organized). To use or upgrade one, see [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects). If you're an Owner, see [Members keep classic projects](#members-keep-classic-projects).

## Limitations

* With a Claude account, projects are available at claude.ai/code, in the desktop app, and in the Claude mobile app. They aren't available in the terminal CLI, the VS Code extension, or the JetBrains plugin.
* Project threads are [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), or sessions on your own machine connected through [Remote Control](https://code.claude.com/docs/en/remote-control.md). [Security](https://code.claude.com/docs/en/security.md#cloud-execution-security) and [Data usage](https://code.claude.com/docs/en/data-usage.md) cover how cloud sessions are isolated and what's retained, and [Connection and security](https://code.claude.com/docs/en/remote-control.md#connection-and-security) covers how a thread on your machine connects and what's stored.
* A cloud thread's sandbox pauses between turns and resumes when the thread continues. If the sandbox can't be resumed, the thread continues from a fresh clone, so uncommitted changes can be lost. On long tasks, ask Claude to commit and push work in progress.
* A project belongs to one user. You can't share a project with another user.
* A thread belongs to one project. You can't move or copy a thread to another project, or move it out to stand alone. To bring work in, choose [**Move to project**](#move-into-a-project) for a chat or cloud session, or [**Continue in project**](#start-from-an-existing-cloud-session) where a session's menu shows that instead. You can't merge two projects into one.

## Troubleshooting

For the GitHub setup prompts in the **New project** dialog, see [Set up GitHub access](#set-up-github-access).

### A thread looks stuck

Claude doesn't post each step a thread takes, so a thread that shows as running with no new messages in the project conversation is usually still working. A new cloud thread also provisions its [cloud environment](https://code.claude.com/docs/en/cloud-environments.md) before Claude begins, so its first update takes a moment. Open the thread to see what it's working on. If the thread is waiting on a permission prompt, answer it there.

### Threads guessed or stalled instead of asking

When several threads come back having assumed something wrong, worked around missing access, or stopped with "blocked", the cause is usually the same gap in the project's setup rather than a problem with each task. Sort out which threads are sound before you fix anything:

1. Ask Claude in the conversation: "For every open thread, list what you asked it to do, what it assumed or couldn't reach, and what it's waiting on." Claude reads each thread and answers in the conversation.
2. For threads that started from a wrong assumption, open the thread from the **Threads** tab and mark it resolved from its menu, or tell it what to do instead. Its branch and any pull request stay on GitHub until you delete them.
3. Fix the gap once, in [project instructions](#give-a-project-standing-context) or the [environment](#choose-an-environment-for-threads), then send one thread before sending the rest of the work again as new threads.

### Claude's replies aren't getting through

If the project conversation shows a "Claude's replies aren't getting through" banner, click **Restart Claude** on it. You can also go to **Project settings > Advanced** and click **Restart** in the **Restart Claude** row. Claude reconnects to the conversation; any reply it was in the middle of writing is lost, and threads aren't affected.

### Repository access errors

These messages mean a thread or the project can't reach one of its repositories:

* **"Couldn't start the session — Claude doesn't have GitHub access to this project's repository"**, reported before the thread starts, when the Claude GitHub App isn't installed on that repository, is suspended, or isn't linked to the GitHub account you connected.
* **"Unable to access your repository"**, reported by a thread when its clone fails: GitHub rejected the clone, the repository wasn't found under the name the project has, or the branch the thread was asked to start from doesn't exist.

To fix GitHub access, click the button the message offers, such as **Install on GitHub** or **Select repositories**. If there's no button, follow [Set up GitHub access](#set-up-github-access). After the fix, ask Claude in the project conversation to start a new thread for the same work.

### A thread hit the usage limit

When a thread or the project conversation stops at your plan's five-hour or weekly limit, it waits and by default continues on its own when the limit resets.

To keep a thread or conversation from continuing, turn off **Continue threads automatically when usage limits reset** in [**Project settings > General**](#project-settings-reference) before the reset. The setting is for the whole project. To continue with the setting off, send the thread or conversation a message after the reset. [Usage limit errors](https://code.claude.com/docs/en/errors.md#youve-hit-your-session-limit) explain the limits and when they reset.

### Additional usage credits are required

A thread or the project conversation made a request your plan covers only with usage credits, and usage credits aren't turned on. For example, it asked for a model or context size your plan doesn't include. [Add usage credits to your subscription](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription) covers who can turn them on or buy them on each plan. Once credits are available, send another message to retry.

### Lost contact with your folder

A thread running on your computer shows this when the Claude Code session there stopped responding, usually because the computer went to sleep or the desktop app or `claude remote-control` quit. Wake the computer. If the desktop app or `claude remote-control` is no longer running there, start it again:

* **Desktop app**: reopen the app and confirm the [Remote Control dropdown](https://code.claude.com/docs/en/desktop.md#choose-what-remote-control-does) is still set to **Continue and start new sessions** or **Only start new sessions**
* **Terminal**: run `claude remote-control` again in the same folder

### Other messages

These messages name their own cause. The table gives the next step for each.

| Message | What to do |
| :- | :- |
| "Unable to connect to repository" with "Claude couldn't reach GitHub to fetch your repository" | Wait a moment, then ask Claude in the project conversation to start a new thread for the same work |
| "Unable to connect to repository" with "Claude couldn't access your repository or environment" | Your GitHub account needs push access to the repository, and the environment must still exist. Check both in **Project settings > Environment**, then retry |
| "Couldn't show the setup proposal" | The app you have open is older than the **Setup recommendations** Claude sent. Refresh the page or restart the desktop app, or ask Claude to propose the setup again |
| "The project's environment was removed" | Choose a different environment in **Project settings > Environment**; the change applies to new threads |
| "Setup script failed" | [Setup script failed](https://code.claude.com/docs/en/web-quickstart.md#setup-script-failed) lists common causes. Fix the script in the environment, then ask Claude in the project conversation to run the task in a new thread, so the script runs again |
| "Claude ran out of context on this turn" | The thread filled its context window. If the message says the thread continues in a fresh session, it carries on by itself; otherwise ask Claude in the project conversation to start a new thread for the remaining work |
| "Claude is out of date on your device" | The computer you picked to run a thread needs Claude Code v2.1.302 or later. Update Claude Code there, or update the desktop app if that's what connects the folder. Then ask Claude to run the task again |
| "Reached the turn limit" | The thread reached the cap on agentic turns that [`CLAUDE_CODE_MAX_TURNS`](https://code.claude.com/docs/en/env-vars) sets. Send another message to continue, or raise or remove that variable where it's set |

## Related resources

* [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md): how the cloud sessions behind each cloud thread work, including GitHub access options and auto-fix on pull requests
* [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments.md): change what cloud threads can reach on the network, give them environment variables and network secrets, and install tools with a setup script
* [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines.md): schedules, triggers, and management for scheduled tasks, including the ones Claude creates from a project
* [Manage multiple agents with agent view](https://code.claude.com/docs/en/agent-view.md): run and track several sessions on your own machine when the work needs tools or services only your machine can reach
* [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned): the launch announcement, with the thinking behind making a project a conversation with Claude
