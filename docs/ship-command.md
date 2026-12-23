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

# Get a pull request ready with /ship and /steward

> Run `/ship` to open a pull request, get a review, and have Claude work on feedback and failing checks, or `/steward` to skip the review on an open one.

`/ship` is a Claude Code command that opens a pull request for your change if your branch doesn't have one. Claude reviews your change and works on feedback and failing checks to help get it ready to merge.

`/ship` works on GitHub, GitLab, Bitbucket, and Azure DevOps. GitLab calls a pull request a merge request. To start, [set up `/ship`](#set-up-%2Fship-and-%2Fsteward), on a public host or [your company's own server](#connect-a-self-hosted-server).

After you type `/ship`, your change goes through these steps:

![Diagram of what happens after you type /ship. In your session, Claude Code opens a pull request and reviews it with /code-review. Then the watch starts: Claude pushes fixes to your branch and responds to checks, comments, and conflicts. When the pull request is ready, you merge it.](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/ship-flow.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=821ce37cf6a0fe5206f2e6714c6a866c)

1. **Pull request**: `/ship` can [commit your work, push your branch, and open the pull request](#what-%2Fship-commits-and-pushes) as you
2. **Review**: Claude reviews your change with [`/code-review`](https://code.claude.com/docs/en/code-review-local)
3. **Watch**: Claude keeps checking the pull request from your Claude Code session. It works on failing checks, merge conflicts, reviewers' comments, and the findings from its review, and pushes fixes. This ongoing work is called a watch
4. **Merge**: once the pull request is ready, merge it yourself

## When to use /ship and /steward

Use `/ship` when your change is finished, and [`/steward`](#start-a-watch-with-%2Fsteward) to skip the review on an open pull request. Both run in your session, so their work counts toward your plan's usage or API billing.

Claude Code has other features for reviews and fixes:

| You want | Use |
| :- | :- |
| A review alone | [`/code-review`](https://code.claude.com/docs/en/code-review-local) |
| Fixes as feedback arrives, from a cloud session | [Auto-fix](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests) or `/autofix-pr` |
| Agents for whole repositories, billed to an organization | [Claude Ship](https://code.claude.com/docs/en/claude-ship.md) |

## Set up /ship and /steward

You run both commands in your local clone. Check these requirements first:

* **Claude Code**: use v2.1.333 or later for GitHub, and v2.1.348 or later for the other hosts. If `/ship` is missing, see [/ship isn't available in your session](https://code.claude.com/docs/en/ship-command-troubleshooting.md#%2Fship-isn’t-available-in-your-session)
* **git**: 2.38 or later. On native Windows, a [watch](#what-claude-does-during-a-watch) needs [Git for Windows](https://code.claude.com/docs/en/setup.md#install-on-native-windows) and Claude Code v2.1.339 or later
* **Permission mode**: choose [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) if you want Claude to work unattended. In [Manual mode and `acceptEdits` mode](https://code.claude.com/docs/en/permission-modes#available-modes), Claude waits at each prompt. No watch starts in plan mode, in `bypassPermissions` mode, or in a [background session](https://code.claude.com/docs/en/agent-view.md)

> [!WARNING]
>
> Run a watch only where you trust everyone who can merge to the base branch or push to your branch. Any of them can run programs on your computer with your credentials.

### Get your change ready

`/ship` can commit all your uncommitted changes, new files included, and push your unpushed commits. Before you type it, take these steps:

1. In your shell, run `git status`, then `git stash push -u -- <file>` for each file that you don't want in the pull request. After the watch ends, `git stash pop` brings each one back. Move commits that aren't ready to another branch.
2. Look inside your files for secrets, because `/ship` checks only file names, such as `.env`. A deny rule such as `Read(./notes.txt)` doesn't keep a file out of the commit.
3. In a public repository, commit your change yourself on a branch other than the default branch, because `/ship` doesn't commit there.
4. In a GitLab, Bitbucket, or Azure DevOps clone with more than one remote, [push a new branch yourself](#open-a-pull-request-yourself).

### Sign in to your code host

To let `/ship` open pull requests, sign in to your host once:

> [tab] GitHub
>
> Install the [GitHub CLI](https://cli.github.com) 2.63 or later and run `gh auth login` in your shell. For GitHub Enterprise, add `--hostname <host>`.

> [tab] gitlab.com, bitbucket.org, or Azure DevOps
>
> With a Claude API key, a cloud provider such as Amazon Bedrock, a Claude apps gateway, or a HIPAA-ready organization, `/ship` [doesn't push for you](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-session-has-a-limited-watch).
>
> Otherwise, both HTTPS and SSH remotes need a saved sign-in, usually a token:
>
> 1. Type `/ship`. If git already has a sign-in that your host accepts, `/ship` can [commit, push, and open the pull request](#run-%2Fship-on-a-finished-change) now.
> 2. If `/ship` prints steps to create and save a token, follow them in another terminal. On GitLab, create a personal access token with the `api` scope. Let Claude's review finish, then type the same command again.
>
> If you see a dialog such as **Sign in to Bitbucket** or **Sign in to gitlab.com** instead, create the token that it describes and paste it there.
>
> On bitbucket.org and Azure DevOps, Claude can skip teammates' comments. In a private repository, you can [allow them](#add-a-reviewer-or-a-review-bot).

### Connect a self-hosted server

You can connect your company's own GitLab or Bitbucket Data Center server. That doesn't work with [a Claude API key, a cloud provider, a Claude apps gateway, or a HIPAA-ready organization](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-session-has-a-limited-watch). For GitHub Enterprise, [sign in with `gh`](#sign-in-to-your-code-host).

> [!WARNING]
>
> Connect only a server that you trust. Claude Code sends the server's web API the password or token that git has saved for it, or a token that you paste into a sign-in dialog. To stop that, change `yes` to `no` under `codeHostReads` in `~/.claude.json`.

To connect your server, follow these steps in the Claude Code CLI:

1. [Get your change ready](#get-your-change-ready), because `/ship` continues to the commit and push.
2. Type `/ship` with the address of the repository's page, as in `/ship https://git.example.com/team/app`.
3. When Claude Code asks about your server, now or after the next step, select **Yes**. The preselected answer skips `/ship`'s own commit and push.
4. If a dialog asks for a token, create one and paste it there. If `/ship` prints steps to create and save a token, follow them in another terminal, then retype the same `/ship` command after Claude's review finishes.

On Azure DevOps Server, Gitea, or GitLab under a subpath, [open the pull request yourself](#open-a-pull-request-yourself). A watch there can resolve conflicts and push, but can't see checks or comments.

### What differs by code host

This table shows where hosts differ:

| Topic | GitHub | GitLab, Bitbucket, and Azure DevOps |
| :- | :- | :- |
| Who gets the commit, push, and replies | Everyone who has `/ship` | Not available with a Claude API key or in a [HIPAA-ready organization](https://code.claude.com/docs/en/hipaa-setup.md). Not yet available through a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) or a [cloud provider](https://code.claude.com/docs/en/third-party-integrations.md) such as Amazon Bedrock. Those sessions can get a review and a [limited watch](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-session-has-a-limited-watch) |
| Whose comments Claude works on, besides yours | People with write access, and Claude's bot on github.com | GitLab: people with the Developer role or higher. Bitbucket: default reviewers, and on Data Center, people who can push. Azure DevOps: people that a branch policy names individually as required reviewers |
| Failed checks | Claude reads GitHub Actions logs and re-runs failed jobs | Claude reads logs only from GitLab CI/CD, Bitbucket Pipelines, and Azure Pipelines. It can re-run some GitLab jobs and Azure builds |
| A pull request from a fork | Add [a remote for the parent repository](https://code.claude.com/docs/en/ship-command-troubleshooting.md#github-enterprise-and-forks). If you can't push there, a watch runs only until another person comments or reviews | Claude can't see its checks or comments. Name the base, as in `/ship upstream/main` |
| Another base branch | Open the pull request yourself | Name it each time, as in `/ship origin/develop` |
| An ask rule on `git push`, or a managed hook on shell commands | In a terminal, `/ship` still commits and pushes | In a terminal, `/ship` leaves the commit and push to you |
| With the [sandbox](https://code.claude.com/docs/en/sandboxing.md) on | In a terminal, use an HTTPS remote | In a terminal, use auto mode and an HTTPS remote. An admin's [locked domain list](https://code.claude.com/docs/en/settings-reference.md#sandbox-network-allowmanageddomainsonly) can stop the push |

## Run /ship or /steward

In a terminal, open Claude Code in your clone, then type `/ship` or `/steward` at the prompt.

### Run /ship on a finished change

If you made the change with Claude, use that same session, because Claude writes the commit message from the session's conversation. Anyone who can see the pull request can read that message.

> [!NOTE]
>
> After you press Enter, `/ship` can [commit your work, push your branch, and open the pull request](#what-%2Fship-commits-and-pushes) as you. Before the commit, and again before the push, a line that ends `(esc to cancel)` says what's about to happen. To cancel, press `Esc` within a few seconds, before `/ship` continues automatically.

If you cancel before the push, a commit that `/ship` made stays. To undo it and keep your files, run `git reset HEAD~1` in your shell.

### What /ship commits and pushes

Before the review, `/ship` can commit your changes, push the branch, and open the pull request. On the default branch, it makes a new branch and switches your checkout to that branch.

`/ship` does something else in these cases:

* **Someone else's pull request is open for the branch**: `/ship` itself doesn't commit or push your work
* **An uncommitted file's name suggests a secret, such as `.env`**: in a repository that isn't public, `/ship` doesn't commit or push anything itself
* **Your own pull request is already open for the branch**: `/ship` can commit and push onto it. [In some cases](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-pull-request-is-already-open), it doesn't commit your changes. On bitbucket.org, turn off auto-merge first, because that push could merge before the review
* **The repository is public**: `/ship` doesn't commit your changes. In a terminal, it pushes the commits on a branch other than the default branch and opens a pull request, if none is open

If a watch follows, your unpushed commits [can go up with Claude's next push](#keep-working-while-a-watch-runs). For other cases, see [/ship committed or pushed nothing](https://code.claude.com/docs/en/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing).

### Open a pull request yourself

For a draft, a fork, or your repository's pull request template, or where `/ship` doesn't push for you, follow these steps:

1. Commit your work on a branch other than the default branch, and run `git push -u origin <branch>` in your shell.
2. Open the pull request on your host.
3. Type `/ship` at the Claude Code prompt, or `/steward` if Claude has already reviewed the change.

### Start a watch with /steward

To skip the review and start a watch, check out the branch of your own open pull request and type `/steward` at the Claude Code prompt. Before you leave a watch alone, see [Decide where to run a watch](#decide-where-to-run-a-watch).

`/steward` is separate from [PR Steward](https://code.claude.com/docs/en/pr-steward.md), the agent that an organization sets up. If your pull request has a PR Steward label, [take over from PR Steward](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-pull-request-or-branch-isn’t-ready-for-a-watch) before you start a watch.

### Run /ship in VS Code or the Desktop app

In the [VS Code extension](https://code.claude.com/docs/en/vs-code.md) and the Desktop app's [Code tab](https://code.claude.com/docs/en/desktop.md), `/ship` can show a card that waits for your answer before the commit and the push:

* **Allow**: `/ship` [commits, pushes, and opens the pull request](#what-%2Fship-commits-and-pushes), then Claude reviews your change
* **Deny**: `/ship` ends with no review. A watch that's already running continues
* **Allow, and don't ask again**: VS Code can show this option. `/ship` continues as with **Allow**, and saves a `Ship` allow rule for the repository in your [user settings](https://code.claude.com/docs/en/settings.md#settings-files-and-who-they-affect). Requires Claude Code v2.1.347 or later

To be asked again, remove the `Ship` rule in [`/permissions`](https://code.claude.com/docs/en/permissions#manage-permissions).

In VS Code and the Desktop app, `/ship` skips the card and its own commit and push [in some cases](https://code.claude.com/docs/en/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing), such as a public repository or sandboxing turned on.

## What Claude does during a watch

A watch is Claude's ongoing work on your pull request, which starts after `/ship`'s review or when you type `/steward`. Claude uses your sign-ins, so its work appears under your name.

In auto mode, Claude can take these actions without asking:

* Work on the review findings that it judges to be problems
* Post one comment that sums up its review
* Push commits to your branch
* Merge the base branch into yours, for example to resolve conflicts
* Work on failing checks, and [on most hosts](#what-differs-by-code-host) re-run failed ones
* Answer review comments, resolve threads, and on GitHub re-request reviews

When checks pass and comments are answered, Claude can say so in the session. Merge the pull request yourself. What can merge depends on your permissions and your repository's branch rules.

### Add a reviewer or a review bot

Claude works on comments from you and [from some reviewers by default](#what-differs-by-code-host). You can add others that you [trust](#whose-comments-to-trust):

* **A review bot**: type `/steward +` and the bot's [name](https://code.claude.com/docs/en/ship-command-troubleshooting.md#claude-skips-a-review-bot’s-comments), as in `/steward +my-lint-bot`
* **A reviewer in a private bitbucket.org or Azure DevOps repository**: Claude can skip their comments until you allow them. Add them as a reviewer. After they comment, type `/steward` and answer yes to `Let Claude act on this reviewer's comments`. You can change your answer under `codeHostReviewers` in `~/.claude.json`

### Keep working while a watch runs

While a watch runs, keep the session open, the computer awake, and your pull request's branch checked out. Claude edits files in the same checkout as you.

* **To start your next change**: work in another folder, such as a second clone of the repository, and open another Claude Code session there
* **To push your own commits**: name the remote and branch, as in `git push origin <branch>`. If you change git's settings, for example with `git push -u` or `git branch -u`, the watch ends
* **Commits that you haven't pushed**: they can go up with Claude's next push
* **Your uncommitted work**: Claude can edit a file that you're working on, and can commit it. When Claude acts without a message from you, Claude Code refuses these commands from Claude: `git stash`, `git reset`, `git checkout`, `git add -A`, and `git commit -a`

### Ask Claude to check with you first

To see `/ship`'s review findings or a reviewer's comment before Claude acts on them, send a message like this one while the review is running:

```text theme={null}
From now on, don't push code changes or reply to reviewers without asking me first. Show me the review findings and wait.
```

That message is a request to Claude, and Claude Code doesn't enforce it.

### Save instructions for watches in a repository

To tell Claude which checks matter and how to run the tests, save instructions at `.claude/skills/steward/SKILL.md` in the repository's top folder. [PR Steward reads the same file](https://code.claude.com/docs/en/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository), and that section has an example.

Claude can skip a line that installs or downloads something, and [what Claude Code blocks during a watch](#what-claude-code-blocks-during-a-watch) stays the same. If you add or edit the file yourself while a watch runs, the watch ends.

## Check, stop, or restart a watch

A [watch](#what-claude-does-during-a-watch) runs in your session, so you check it and stop it at the Claude Code prompt.

### Check whether a watch is running

In a terminal, type `/tasks` at the Claude Code prompt. Once the review is done and while Claude is idle, a running watch appears in the list as a scheduled task whose name starts with `/steward --tend`.

### What ends a watch

After a watch ends, look for a line that starts `Stopped watching`. [A watch stopped](https://code.claude.com/docs/en/ship-command-troubleshooting.md#a-watch-stopped) lists reasons that it gives.

The watch ends in cases such as these:

| Where | What ends the watch |
| :- | :- |
| On the pull request | It's merged or closed, [PR Steward](https://code.claude.com/docs/en/pr-steward.md) labels it, or seven days pass. A watch that can't see checks or comments can continue after you close it |
| At the keyboard | In a terminal, you press `Esc` or `Ctrl+C` at the prompt or while Claude is working. One press can end the watch, with no confirmation. Stopping Claude in the Desktop app can end it too |
| In your checkout | You check out another branch, or change git's settings |
| In the session | The session ends, you start another watch or a `/loop` with a task, you run `/clear`, `/resume`, or `/branch`, or the session is in plan mode when Claude next checks the pull request |
| After a failure | An error, a declined prompt, or a usage limit can end it early |

### Stop or restart a watch

To end a watch, type `/ship stop` at the Claude Code prompt in the session that runs it. If Claude is working when you type it, the watch ends when the current turn does, so what Claude pushes or posts in that turn still reaches the pull request. To stop the turn as well, press `Esc`.

To start a watch again, type [`/steward`](#start-a-watch-with-%2Fsteward), with any base branch or bot that you named.

## Decide where to run a watch

During a [watch](#what-claude-does-during-a-watch), Claude works with your sign-ins.

### What Claude Code blocks during a watch

When Claude acts without a message from you, Claude Code blocks Claude's direct `gh` and `git` commands that merge the pull request, approve it, turn on auto-merge, or force-push.

At those times, Claude Code also limits Claude's `gh` and `git` commands to a short list, and refuses tools that the watch doesn't need, such as connectors, `WebFetch`, and `WebSearch`. To see these limits, type `/ship terms` while the watch runs.

> [!WARNING]
>
> The watch uses your `gh` and `git` sign-ins, so it could still merge a pull request that your repository's branch rules let you merge without another person's approval. See [When a watch can lead to a merge](#when-a-watch-can-lead-to-a-merge). A setting in your session, such as a permission rule or a hook, can [let commands past the limits](https://code.claude.com/docs/en/ship-command-troubleshooting.md#messages-during-a-watch).

### Code that a watch runs on your computer

Code from each of these sources can run on your computer during a watch, with your credentials:

| Source | What happens |
| :- | :- |
| The base branch | Claude can merge the base branch into yours, including scripts that run by themselves |
| Other people's pushes to your branch | Claude is instructed to merge them in |
| Programs from your branch, such as your tests | Claude runs them. They can merge or force-push with your credentials. Claude Code checks only the command that starts them, under the session's permission mode |
| Your Claude Code hooks | They run without asking, and may run a file that Claude has edited |
| [`.claude/skills/steward/SKILL.md`](https://code.claude.com/docs/en/pr-steward-pull-requests#save-pr-steward-instructions-for-everyone-in-a-repository) | Claude follows it if your checkout has one. Anyone who can merge to the repository can write that file |

If Claude Code sees that a merge of the base branch or of other people's pushes would change its settings, `.mcp.json`, or git's config files, Claude leaves that merge to you.

### Whose comments to trust

Comments can lead Claude to run commands and push, so only add reviewers and bots you trust. Filtering by author isn't a security boundary. On Bitbucket and Azure DevOps, Claude can act on comments from default and required reviewers even without push access.

### When a watch can lead to a merge

Cases such as these can lead to a merge:

| Case | What happens |
| :- | :- |
| Auto-merge, or auto-complete, is on for the pull request | The host merges once the checks and reviews allow. What Claude does during the watch, such as resolving a thread, can bring that about. To prevent that, turn off auto-merge or auto-complete |
| In a terminal session, you type a message while Claude is idle | [Claude Code's limits](#what-claude-code-blocks-during-a-watch) are off while Claude answers your message. They're also off while Claude handles a background task's result that arrives during that time. In auto mode, Claude may then be allowed to merge |

### Permission rules and hooks that apply to /ship and /steward

Claude Code runs `/ship`'s own commit, push, and pull request commands itself, [outside the sandbox](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox). During a watch, when Claude acts without a message from you, it writes its git fetches, merges, commits, and pushes in the form `git -c core.hooksPath=/dev/null push`. On native Windows, the form is `git -c core.hooksPath=//./NUL push`.

This table shows how rules and hooks apply:

| Setting | For `/ship`'s own commit and push | During a watch |
| :- | :- | :- |
| A [deny rule](https://code.claude.com/docs/en/permissions.md#manage-permissions) such as `Bash(git push *)` | `/ship` leaves those steps to you | No watch starts |
| A rule that asks on `Bash(git push *)` or `Bash(git *)` | `/ship` [can still commit and push](#what-differs-by-code-host) without that prompt | The rule applies, including in auto mode. When the rule prompts you, the watch waits for your answer |
| Auto mode's check, and tool hooks such as `PreToolUse` | They don't run. In VS Code and the Desktop app, `/ship` can skip the commit and push if your organization or the repository has a `PreToolUse` or `PermissionRequest` hook on shell commands | They don't apply to the `gh` and `git` commands that Claude Code runs itself, outside the sandbox, for example to read the pull request |
| Git hooks in the repository's hooks folder | They run | They don't run for Claude's fetches, merges, commits, and pushes on those turns |

### Where your GitLab, Bitbucket, or Azure DevOps token goes

On GitLab, Bitbucket, and Azure DevOps, Claude Code reads and writes through the host's web API. It can send that API the token or password that git keeps for the repository's HTTPS address. An SSH remote doesn't prevent that, except in a [limited watch](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-session-has-a-limited-watch).

Claude Code handles that sign-in this way:

* **Where it's sent**: gitlab.com, api.bitbucket.org, dev.azure.com, or your self-hosted server. You're asked first only for a self-hosted server
* **Where git's sign-in is kept**: in your git [credential helper](https://git-scm.com/docs/gitcredentials). The `store` helper keeps it unencrypted on disk
* **Where a pasted token is kept**: a token that you paste into a sign-in dialog is kept in the macOS Keychain or [with your Claude login](https://code.claude.com/docs/en/authentication.md#credential-management)
* **To stop the web API calls**: add the host's name, with no port, to [`sandbox.network.deniedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains). That also stops `/ship`'s commit and push. A notice that Claude Code is `about to read` the API can still appear, but the call isn't made. Git commands that Claude Code runs itself still contact the host

## Turn off /ship and /steward for your organization

To turn off both commands, set these keys under [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) in [managed settings](https://code.claude.com/docs/en/managed-settings.md). `ship-local` is the skill behind `/ship`.

This example turns off both:

```json theme={null}
{
  "skillOverrides": {
    "ship-local": "off",
    "steward": "off"
  }
}
```

You can also set [`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/en/env-vars#variables) to `1`, for example under `env` in managed settings.

To stop `/ship`'s own pushes, put a [deny rule](https://code.claude.com/docs/en/permissions.md#manage-permissions) such as `Bash(git push *)` in managed settings. With that rule, no watch starts.

## Arguments for /ship and /steward

To combine arguments, put the effort level first, as in `/ship low +my-lint-bot`.

| You type | Commands | What it does |
| :- | :- | :- |
| `low`, `medium`, `high`, `xhigh`, or `max` | `/ship` | Asks for a review at that effort level. The default is `high` |
| `41`, or a pull request's URL | `/ship`, `/steward` | On GitHub, works on that pull request. For a watch, it has to be your own, with its branch checked out |
| `+botname` | `/ship`, `/steward` | Also reads [that bot's comments](#add-a-reviewer-or-a-review-bot) |
| `origin/develop`, or another remote and branch | `/ship`, `/steward` | On GitLab, Bitbucket, and Azure DevOps, names the base branch. Type it from a branch other than the default branch |
| Your repository's web address | `/ship`, `/steward` | [Connects a self-hosted GitLab or Bitbucket server](#connect-a-self-hosted-server) |
| `stop` | `/ship`, `/steward` | Ends the watch |
| `terms` | `/ship`, `/steward` | Shows what Claude may do during a watch and what limits it. Type it while the watch runs to see your host's terms |

## Related resources

* [Troubleshoot `/ship` and `/steward`](https://code.claude.com/docs/en/ship-command-troubleshooting): messages that the commands print, and what to do
