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

# Troubleshoot /ship and /steward

> Look up a message or a symptom from `/ship` or `/steward`: a missing command, nothing committed or pushed, a watch that didn't start, or one that stopped.

[`/ship`](https://code.claude.com/docs/en/ship-command) is a Claude Code command that opens a pull request or merge request on GitHub, GitLab, Bitbucket, or Azure DevOps. Claude reviews your change, then keeps working on the pull request from your session. This ongoing work is called a watch. `/steward` starts a watch on a pull request that's already open.

To find a message that Claude Code printed, search this page for its words.

The following table lists problems with `/ship` and `/steward` and the section that covers each:

| What happened | Go to |
| :- | :- |
| `/ship` isn't in the `/` menu, or Claude Code doesn't recognize it | [/ship isn't available in your session](#%2Fship-isn’t-available-in-your-session) |
| You typed the command and it printed a message without starting | [/ship or /steward printed a message and didn't start](#%2Fship-or-%2Fsteward-printed-a-message-and-didn’t-start) |
| It ran, and nothing was committed or pushed | [/ship committed or pushed nothing](#%2Fship-committed-or-pushed-nothing) |
| On your company's own GitLab or Bitbucket server, `/ship` opened nothing, or Claude can't see checks or comments | [Claude Code can't use a self-hosted server's web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api) |
| Your repository is on GitLab, Bitbucket, or Azure DevOps | [/ship on GitLab, Bitbucket, or Azure DevOps](#%2Fship-on-gitlab-bitbucket-or-azure-devops) |
| The pull request is open, and Claude isn't following up on it | [No watch started](#no-watch-started) |
| Claude was following up, and stopped | [A watch stopped](#a-watch-stopped) |
| A message appeared while Claude was following up | [Messages during a watch](#messages-during-a-watch) |
| The pull request isn't what you expected | [Pull request results that you didn't expect](#pull-request-results-that-you-didn’t-expect) |
| A custom `/ship` or `/steward` command stopped working | [A custom /ship or /steward command stopped loading](#a-custom-%2Fship-or-%2Fsteward-command-stopped-loading) |

## /ship or /steward is missing or doesn't start

Start here when the command is missing, or when it prints a message.

### /ship isn't available in your session

`/ship` is missing from the `/` menu, typing it starts `/code-review`, or you see `Unknown command: /ship`. If you're in a cloud session, run `/ship` from the Claude Code CLI in your local clone instead.

On your own machine, take these steps:

1. Run `claude update` in your shell, then quit and start `claude` again. In VS Code or the Desktop app, update the extension or [the app](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab) instead, then start a new session.
2. If `/ship` is still missing, quit and start `claude` once more, because a new feature [can take a second start](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade) to show.
3. Outside the Desktop app, run `/status` at the Claude Code prompt. Its `Setting sources` line lists the settings that loaded. In each of your own [settings files](https://code.claude.com/docs/en/settings.md#find-or-create-your-settings-files), remove [`disableBundledSkills`](https://code.claude.com/docs/en/settings-reference#disablebundledskills) and any `ship-local` entry under [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings). To change managed settings, ask your administrator.
4. Check whether your session [skips feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching). On a third-party provider or in a Claude apps gateway session, `/ship` requires Claude Code v2.1.331 or later. In any other session, unset any variable that turns fetching off, such as `DISABLE_TELEMETRY`. In the Desktop app with a third-party provider, `/ship` and `/steward` can be off, so run them from the CLI.
5. Check whether [`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/en/env-vars#variables) is set, in your shell or under `env` in a settings file. Unset it, then quit and start `claude` again. The variable requires Claude Code v2.1.331 or later.

### A skillOverrides entry turns off /ship or /steward

If you see `Skill "ship-local" is disabled via skillOverrides`, or the same message for `steward`, remove the command's [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) entry from your settings. To change an entry in managed settings, ask your administrator.

### /ship or /steward printed a message and didn't start

This table lists messages that `/ship` or `/steward` prints without starting, by their opening words, and what to do:

| Message | What to do |
| :- | :- |
| `This session was started by another session` | Run it in a session that you started yourself |
| `Usage: /ship` or `Usage: /steward` | Check what you typed against [the arguments](https://code.claude.com/docs/en/ship-command.md#arguments-for-%2Fship-and-%2Fsteward) |
| `Nothing started. /ship starts only from a line that you type`, or the same for `/steward` | Type the command yourself at the Claude Code prompt. It doesn't start from `claude -p` or from a program |
| `Nothing started. This line` | Type the command yourself at the Claude Code prompt |
| `Nothing started. Claude Code's built-in /ship is turned off while`, or the same for `/steward` | Unset the variable that the message names, such as `CLAUDE_CODE_DISABLE_SHIP`, then start Claude Code again |
| `Nothing started. Claude Code's built-in /ship doesn't start in this kind of session`, or the same for `/steward` | You typed it somewhere such as `claude -p`. Run `claude` in a terminal and type the command there |
| `Nothing started. /ship is a command built into Claude Code`, or the same for `/steward` | Another command, such as a plugin's, has the same name. To run the built-in command, type the same line again. To run the other one, follow the message, which gives its name or says where to find it |
| `Bundled skills are disabled by your organization's policy` | Ask an Owner to turn on [**Plugins and skills**](https://claude.ai/admin-settings/skills?tab=policy) |
| `/ship didn't start:` or `/steward didn't start:` | The rest of the message says what to check. In plan mode, for example, [leave plan mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes), then run the command again |
| `/ship is turned off right now`, or the same for `/steward` | If the message says to run `/login`, do that at the Claude Code prompt, then run the command again. Otherwise, one cause is that `CLAUDE_CODE_DISABLE_SHIP` was set after the session started, for example under `env` in a settings file. Unset it, quit and start `claude` again, then run the command |
| `/ship can't start from a queued message` or `/steward can't start from a queued message` | Wait until Claude has finished, then run it again |

### The GitHub CLI isn't ready

`/ship` and `/steward` reach GitHub through the GitHub CLI, `gh`:

| Message | What to do |
| :- | :- |
| `GitHub CLI (gh) isn't installed` or `GitHub CLI (gh) isn't signed in` | Install it, run `gh auth login` in your shell, then run the command again |
| `Claude Code can't find GitHub CLI (gh)`, on [native Windows](https://code.claude.com/docs/en/setup.md#install-on-native-windows) | Install the GitHub CLI if you haven't. Quit Claude Code and the terminal, editor, or app that it runs in. Run `gh auth login` in a new terminal, then start Claude Code and run the command again |
| `gh couldn't tell me about a pull request here` | The words in parentheses say what failed. To see `gh`'s own error, run `gh pr view` in your shell. One cause is that none of your checkout's remotes is on a GitHub host that `gh` is signed in to. For GitHub Enterprise, run `gh auth login --hostname HOST` in your shell |
| `I can't watch the branch with git alone` or `I can't watch this branch:` | None of your checkout's remotes is on a GitHub host that `gh` is signed in to. For GitHub Enterprise, run `gh auth login --hostname HOST` in your shell, then run the command again. On another host, the message or the lines above it say what to fix, such as pushing the branch first. See [Open a pull request yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself) or [a self-hosted server's web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api) |

## /ship committed or pushed nothing

In some cases, `/ship` leaves the commit or the push to you and says why. Its message can start with `Nothing committed or pushed`, `Nothing pushed`, `I didn't push anything`, `There is no pull request to watch`, or `This branch has no open pull request`. See also [/ship on GitLab, Bitbucket, or Azure DevOps](#%2Fship-on-gitlab-bitbucket-or-azure-devops).

In VS Code and the Desktop app, the message can say `didn't commit or push anything`. Causes there also include [sandboxing](https://code.claude.com/docs/en/sandboxing.md) turned on and [some hooks](https://code.claude.com/docs/en/ship-command.md#permission-rules-and-hooks-that-apply-to-%2Fship-and-%2Fsteward). In those cases, commit on a branch other than the default branch and open the pull request yourself. Otherwise, find your case and take the step in its row. Either way, run `/ship` again with the same arguments.

### Public repositories and files that /ship doesn't commit

`/ship` looks at the repository and at each changed file's name before it commits:

| Case | What to do |
| :- | :- |
| `For a public repository /ship doesn't commit anything for you` or `from this window /ship doesn't push to a public one` | Commit your work yourself, on a branch other than the default branch. If you're in VS Code or the Desktop app, switch to a terminal session |
| `By its name, this file may hold secrets` or `By their names, these files may hold secrets`, for a changed file such as `.env` or `password.txt` | If it holds no secret, commit your work yourself, on a branch other than the default branch. Otherwise, set it aside, for example with `git stash push -u -- <file>` in your shell |
| The message names empty files that you didn't create, such as `.bashrc` or `.gitconfig` | On Linux and WSL2, the [sandbox](https://code.claude.com/docs/en/sandboxing.md) keeps empty files in your checkout while a sandboxed command runs. The sandbox needs them until the command ends, so don't stash, commit, or delete them before then. Stop the command, for example from [`/tasks`](https://code.claude.com/docs/en/commands#all-commands), or wait for it to end, and the sandbox removes them. If they stay after every sandboxed command has ended, [remove the leftover files](https://code.claude.com/docs/en/errors.md#stale-sandbox-mask-files-left-by-a-killed-session) |
| `Your work changes files that can run code or set rules elsewhere`, for a file that configures git, CI, or a coding agent, such as `.gitignore` | Commit your work yourself, on a branch other than the default branch |

### Branches that /ship can't commit to or push

`/ship` needs a branch that it can commit to and push:

| Case | What to do |
| :- | :- |
| `there is nothing here to open one for`: you have no uncommitted changes, and every commit on the branch is already on the default branch, or merging them would change nothing there | Make a change, or check out the branch that holds your work |
| `you're on the default branch, which /ship never pushes` | Move your commits to a new branch, for example with `git switch -c <branch>` in your shell |
| You're in detached HEAD state, or in the middle of a rebase | Check out a branch, or finish the rebase |

### Deny rules that forbid a commit or push

A [deny rule](https://code.claude.com/docs/en/permissions.md#manage-permissions), such as `Bash(git push *)`, can forbid the commit, the push, or opening the pull request. If whoever set the rule agrees, take those steps yourself.

A watch needs `git commit` and `git push` as well. If the rule forbids one of them, [have it removed](#a-tool-rule-or-hook-blocks-a-watch) before you run `/ship` again.

### Your pull request is already open

Messages such as these mean that `/ship` left newer work off your open pull request:

| Message | What it means | What to do |
| :- | :- | :- |
| `/ship didn't commit your uncommitted work` | Causes include a public repository, auto-merge turned on, and a merge or cherry-pick in progress. If [no watch can start](#no-watch-started), the review covers your uncommitted work. Otherwise, a review doesn't cover it, and your unpushed commits [can go up with Claude's next push](https://code.claude.com/docs/en/ship-command.md#keep-working-while-a-watch-runs) | If the message gives a `git push` line, commit the work yourself, then run that line. Otherwise, run `/ship` again when the message says to |
| `Nothing pushed` or `Nothing committed or pushed`, with a sentence about your unpushed commits, in a terminal | `/ship` didn't push those commits, for example because a file in them has a name such as `password.txt`. No watch starts, and a running watch on that pull request in this session ends | If the commits should go up, run the `git push` line in the message. If not, take the file out of every unpushed commit. Then run `/ship` again |

### GitHub Enterprise and forks

The following table shows what to do when `/ship` doesn't open the pull request:

| Message | What to do |
| :- | :- |
| `doesn't show a sign-in there` | For GitHub Enterprise, run `gh auth login --hostname HOST` in your shell |
| `can't tell that the remote` | Push the branch and open the pull request yourself |

From a fork, push the branch and open the pull request yourself, then run `/ship`. To start a watch, make sure your checkout also has a remote for the repository that the pull request goes to.

## /ship on GitLab, Bitbucket, or Azure DevOps

On [GitLab, Bitbucket, or Azure DevOps](https://code.claude.com/docs/en/ship-command.md#set-up-%2Fship-and-%2Fsteward), if you see a message about signing in, follow any steps that it lists. The message can start `Sign in to GitLab so` or `git gave Claude Code no sign-in for`.

If a message mentions `gh` or GitHub, run `git remote -v` in your shell. If the output lists a remote on github.com, `/ship` and `/steward` treat the checkout as a GitHub one. If you don't need that remote, remove it, as in `git remote remove upstream`.

### Claude Code can't use a self-hosted server's web API

These signs can mean that Claude Code can't use your GitLab or Bitbucket server's web API yet:

| Message | What to do |
| :- | :- |
| `gh can't read a pull request from this checkout` or `Claude can't see checks or comments on` | [Set up your server](https://code.claude.com/docs/en/ship-command.md#connect-a-self-hosted-server) from a terminal |
| `because it doesn't trust the server's certificate` | For example, your company's own certificate authority (CA) signed the server's certificate. Set [`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/en/network-config#custom-ca-certificates) to its CA file, then restart Claude Code |

### /ship didn't commit or push by itself

If a message starts `/ship didn't commit or push by itself` or `Nothing pushed:`, the words after that give the cause. In VS Code and the Desktop app, the message starts `/ship didn't commit or push anything`. When you next type `/ship` or `/steward`, include any base branch that you named, as in `/ship origin/develop`.

| Message | What it means | What to do |
| :- | :- | :- |
| `A permission rule or a hook in this session applies` | A [permission rule](https://code.claude.com/docs/en/permissions.md#manage-permissions) asks about a command such as `git push`, or a [hook](https://code.claude.com/docs/en/hooks.md) on shell commands comes from a source such as managed settings, an agent, or a skill | If Claude offers to push after the review, accept, open the merge request or pull request, and type `/steward`. Otherwise, [push your branch yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself). Some hooks also [block a watch](#a-tool-rule-or-hook-blocks-a-watch) |
| `Claude Code's network settings, your organization's policy` | A setting or a policy stops the web API call, for example [the host in `sandbox.network.deniedDomains`](https://code.claude.com/docs/en/ship-command#where-your-gitlab-bitbucket-or-azure-devops-token-goes), or a [managed domain allowlist](https://code.claude.com/docs/en/settings-reference.md#sandbox-network-allowmanageddomainsonly) without `api.bitbucket.org` | For a network setting, change it if whoever set it agrees. Otherwise, [push your branch yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself) |
| `Nothing pushed: the sandbox is on` or `Claude Code's sandbox is on, and` | The [sandbox](https://code.claude.com/docs/en/sandboxing.md) blocks your code host or the watch | Take the step that the message gives, or [push your branch yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself) |
| `Claude Code's sandbox would stop the watch`, before v2.1.352 | For example, the [sandbox](https://code.claude.com/docs/en/sandboxing.md) is on and the session isn't in auto mode | If you aren't in auto mode, [switch to auto mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes), then run `/ship` again. Otherwise, [push your branch yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself) and follow its checks and comments on your host |
| `may land merge request` or `may land pull request` | Your merge request or pull request is already open, and the host may merge it by itself, as with auto-merge on | To keep it from merging without your newer work, turn off auto-merge on GitLab or cancel auto-complete on Azure DevOps. On bitbucket.org, remove the pull request from the merge queue. Then commit that work and run `git push <remote> <branch>` in your shell |
| `Couldn't reach`, or `didn't answer, or it has no branches yet` | For example, the host redirects your remote's address | Run `git ls-remote <remote>` in your shell. If it prints `warning: redirecting to` and an address, run `git remote set-url <remote>` with that address, then run `/ship` again. Otherwise, follow any steps in the message, or [push the branch yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself) |

If `/ship` goes to the review with no `/ship didn't commit or push` message and commits nothing, [push your branch](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself). Causes include:

* A Claude Code version before v2.1.348
* A self-hosted server [whose web API Claude Code can't use](#claude-code-can’t-use-a-self-hosted-server’s-web-api), or for which you answered **No** or **Not now** to [the question about your server](https://code.claude.com/docs/en/ship-command.md#connect-a-self-hosted-server)
* A gitlab.com, bitbucket.org, or Azure DevOps remote whose address uses an SSH host alias. First switch the remote to its `https` address, ending in `.git` on GitLab.
* A new branch, if the clone has more than one remote or your [network settings](https://code.claude.com/docs/en/ship-command.md#where-your-gitlab-bitbucket-or-azure-devops-token-goes) block the host
* In VS Code or the Desktop app, a project [hook on shell commands](#a-tool-rule-or-hook-blocks-a-watch), if your branch is already on the remote. The hook also blocks `/steward` until you change it.
* A session with a [limited watch](#your-session-has-a-limited-watch), such as one that uses a Claude API key or Amazon Bedrock

### A watch misses checks or comments

These messages mean that Claude can't see a check or a comment, when `/ship` starts or during a [watch](https://code.claude.com/docs/en/ship-command.md#what-claude-does-during-a-watch). When you type `/steward` again, include any [arguments](https://code.claude.com/docs/en/ship-command.md#arguments-for-%2Fship-and-%2Fsteward) that you used.

| Message | What to do |
| :- | :- |
| `rejected your token`, `rejected your sign-in`, `refused access to this repository`, `refused git's saved`, or `refused your saved sign-in` | Follow the steps under that message to replace your [saved token](https://code.claude.com/docs/en/ship-command.md#sign-in-to-your-code-host), or type `/steward` to get them. Then retype the `/ship` or `/steward` command that first printed the message |
| `Watch its comments yourself` | Type `/steward` again in a terminal. On bitbucket.org, one cause is a token that lacks a scope, so [paste a new token](https://code.claude.com/docs/en/ship-command.md#sign-in-to-your-code-host) if you're asked for one |
| `Claude can't see checks or comments on` | Claude Code couldn't use the host's web API when the watch started. Type `/ship terms`. If it gives a cause, fix it, then type `/steward` again. For a self-hosted server, see [Claude Code can't use a self-hosted server's web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api). On [a host of another kind](https://code.claude.com/docs/en/ship-command.md#connect-a-self-hosted-server), such as Gitea, watch checks and comments yourself |
| `Claude Code found no open` | Your branch needs exactly one open merge request or pull request, opened by the account of your [saved token](https://code.claude.com/docs/en/ship-command.md#sign-in-to-your-code-host) and not from a fork. If yours goes into another branch, type `/ship stop`, then `/steward origin/<branch>`. Otherwise, open one into the branch that the message names, or close the extra ones |

If Claude skips a reviewer's comments in a private repository on bitbucket.org or Azure DevOps, [allow that reviewer](https://code.claude.com/docs/en/ship-command.md#add-a-reviewer-or-a-review-bot).

### Claude skips a review bot's comments

To add a bot, type `/steward +` and its name. The name depends on your host:

* **GitHub**: its username, without `[bot]`
* **GitLab**: the username of a project member or GitLab Duo
* **bitbucket.org**: its display name, with spaces and punctuation removed. In a public repository, the bot has to be a default reviewer
* **Bitbucket Data Center**: the name at the end of its profile's web address
* **Azure DevOps**: its sign-in email address or account ID

### Your session has a limited watch

If your session [doesn't get `/ship`'s commit and push](https://code.claude.com/docs/en/ship-command#what-differs-by-code-host), [open the pull request yourself](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself), then type `/ship`. The watch that follows resolves conflicts and pushes fixes. It doesn't support replies, resolving threads, re-runs, CI logs, optional Azure DevOps checks, or adding a reviewer or a bot.

On gitlab.com, bitbucket.org, and dev.azure.com, a limited watch can also read checks and new comments, unless the [HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md) is applied or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` is set. For that, create a token on your host and save it in git. The watch also needs a terminal session, an HTTPS remote, and an open pull request at its start.

## No watch started

A watch is Claude's ongoing work on your pull request, which starts after `/ship`'s review or when you type `/steward`. In some cases, no watch starts and Claude says why. Its message can contain `/steward didn't start.`, `I can't watch`, or `is running on pull request`.

Fix the cause, then type one of these commands, with any base branch that you named:

* **`/ship`**: if the message says to run `/ship` again, or your branch on GitHub has no pull request
* **`/steward`**: in other cases, to start the watch with no second review. If your branch has no pull request, [open one](https://code.claude.com/docs/en/ship-command.md#open-a-pull-request-yourself) first

### Your pull request or branch isn't ready for a watch

Check the pull request and your checkout first:

| Cause | What to do |
| :- | :- |
| On GitHub, the branch has no pull request, and `/steward` doesn't open one | See [/ship committed or pushed nothing](#%2Fship-committed-or-pushed-nothing) |
| The pull request's branch isn't checked out in this session | Check it out |
| The pull request has a [PR Steward](https://code.claude.com/docs/en/pr-steward.md) label, such as `claude-pr-steward-watching` | To take over the pull request, [stop PR Steward](https://code.claude.com/docs/en/pr-steward-pull-requests.md#start-or-stop-pr-steward-on-one-pull-request) and pull the branch |

### A session setting blocks a watch

Some settings of the session keep a watch from starting:

| Cause | What to do |
| :- | :- |
| The session is in `bypassPermissions` mode | [Switch to a permission mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes) other than plan mode |
| `this session runs in the background` | Open a new terminal in the checkout that holds the branch, run `claude`, and type `/steward` there |
| A message about an entry `on your PATH`, such as `entry 2 of 9 on your PATH is empty (a stray colon)` | Take the entry out of `PATH`, or write it as a full path. Edit `PATH` in your shell's profile or Windows environment variables, and in any `env` block of your Claude Code settings that sets `PATH`. On native Windows, also remove the line that adds the entry, such as `./node_modules/.bin`, from any [hook](https://code.claude.com/docs/en/hooks.md#persist-environment-variables), `~/.bashrc`, or `~/.bash_profile`. Quit Claude Code, start it again from a new terminal, then type `/steward` |
| Your `PATH` holds a folder inside the checkout. This happens, for example, when you activate a Python virtual environment that's in the checkout, or start `claude` through `npx` or a package script | To start a session without that folder, run `deactivate` in your shell if you use a virtual environment, then start `claude` directly |

### A tool, rule, or hook blocks a watch

A watch on a GitHub pull request needs `gh`, `git commit`, and `git push`, and it doesn't start where a project's hook could approve commands:

| Cause | What to do |
| :- | :- |
| `gh` isn't installed or signed in | See [The GitHub CLI isn't ready](#the-github-cli-isn’t-ready) |
| `this gh is too old for a watch` | Update the GitHub CLI to 2.63 or later, then type `/steward` |
| A deny rule forbids a command that the watch needs, such as `git push` | Claude's message names the command and the settings that hold the rule. If whoever set it agrees, remove it there. To change a rule in managed settings, ask your administrator |
| The project sets a hook that could approve commands, for example a `PreToolUse` or `PermissionRequest` [hook](https://code.claude.com/docs/en/hooks.md) on shell commands in the checkout's `.claude/settings.json` | Follow the message, which names the file and says what to change |

### Cases where no watch can start

In these cases, `/ship` can still review your change:

* On native Windows, [Git for Windows](https://code.claude.com/docs/en/setup.md#install-on-native-windows) is missing or Claude Code is [older than v2.1.339](https://code.claude.com/docs/en/setup.md#update-claude-code)
* On GitHub, someone else opened the pull request
* On GitHub, you can't push to the repository that the pull request goes to, and another person has commented or reviewed. If this happens while a watch is running, the watch ends

## A watch stopped

A watch is Claude's ongoing work on your pull request, which starts after `/ship`'s review or when you type `/steward`. After one ends, look for a line that starts `Stopped watching`, which gives the reason.

To start the watch again, type the command that the line gives, if it gives one. To check whether a watch is still running, type [`/tasks`](https://code.claude.com/docs/en/ship-command#check-whether-a-watch-is-running) in a terminal session while Claude is idle.

Each reason in this table can follow "because" in the `Stopped watching` line:

| Reason | What happened |
| :- | :- |
| `the watch was cancelled`, or `its check-in was cancelled` | You pressed `Esc` or `Ctrl+C` at the prompt or while Claude was working, or stopped the task in `/tasks`. Claude's messages call its work on the pull request a check-in. An `Esc` that closes the `/tasks` list leaves a watch running |
| `the watch couldn't go on` | Type the command that the line gives. If the watch doesn't start, Claude says why |
| `a watch doesn't carry over when a session is resumed` | The process that ran the watch has ended, for example because you closed the terminal. Running `claude --continue` in your shell brings back the conversation without the watch |
| `you moved to another session` | `/clear`, `/resume`, or `/branch` can do that |
| `another loop took its place`, or `its check-ins were replaced` | You started a `/loop` |
| `your new command took over this session` | You ran `/ship` or `/steward` again |
| `a deny rule now blocks a command that the watch runs`, or `a deny rule now forbids a command that the watch runs` | To see the rule, type `/permissions` in a terminal session or look in your [settings files](https://code.claude.com/docs/en/settings.md#settings-files-and-who-they-affect). See [A tool, rule, or hook blocks a watch](#a-tool-rule-or-hook-blocks-a-watch) |
| `the watch reached its time limit` | About seven days passed |
| `Claude's last turn` or `the watch had no next check-in set` | Claude didn't set a next check-in during its last turn. For example, the turn ended in an error, or you declined a permission prompt. If the line says `Fix that first`, fix the error above it. To start the watch again, type the command that the line gives. Before v2.1.339, the line says `the watch stalled`, and before v2.1.331, `no next check-in was set` |
| `this session is in plan mode` | [Leave plan mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes), then type the command that the line gives |
| `this session runs in the background` | Open a new terminal in the checkout that holds the branch, run `claude`, and type the command that the line gives |
| `you asked` | You typed `/ship stop` or `/steward stop` |
| `a file that gh, git, or /steward relies on changed` | See [A file that the watch relies on changed](#a-file-that-the-watch-relies-on-changed) |
| `a file that git or /steward relies on changed` | See [A file that the watch relies on changed](#a-file-that-the-watch-relies-on-changed) |

Where a row gives two wordings, the second is the one from before v2.1.331, unless the row names other versions.

`Nothing to stop. This session isn't watching a pull request`, or `No pull request is being watched in this session`, means that you typed `/ship stop` or `/steward stop` and no watch was running. Scroll up for a `Stopped watching` line.

### A file that the watch relies on changed

When something changes a file that `gh`, `git`, or `/steward` relies on, your watch ends. Check files such as these for changes:

* **Git's settings**: `git push -u`, `git branch -u`, and `git remote add` change them. An editor such as VS Code can also add a setting to `.git/config` when it opens the repository or you switch back to it
* **`.claude/settings.local.json`**: Claude Code writes it when you answer a permission prompt with "Yes, and don't ask again"

Review the change, then type the command that the `Stopped watching` line gives to start the watch again.

## Messages during a watch

These messages appear in your session during a watch:

| Message, or what you see | What to do |
| :- | :- |
| `Claude Code did not run this`, or `Not run · permission denied` | Claude tried a step, and a [limit on the watch](https://code.claude.com/docs/en/ship-command.md#what-claude-code-blocks-during-a-watch) or one of your rules or hooks refused it. The message also appears when the watch had already ended. Claude's messages call those limits "the fence" |
| `In this session there's a way around`, followed by `the watch's limits`, `these limits`, or `my limits` | A setting in your session, such as a rule, a hook, a plugin, or the sandbox, lets some commands past the [limits on the watch](https://code.claude.com/docs/en/ship-command.md#what-claude-code-blocks-during-a-watch). The text after the message names it. To see your rules, type `/permissions` in a terminal session or look in your [settings files](https://code.claude.com/docs/en/settings.md#settings-files-and-who-they-affect). To end the watch while you decide, type `/steward stop` |
| A line such as `1 comment not read (no write access, or a bot that you haven't named)` | Claude [skipped a comment](https://code.claude.com/docs/en/ship-command.md#add-a-reviewer-or-a-review-bot). Open the link in the message to read it. For a bot that you want Claude to read, type `/steward +` and [its name](#claude-skips-a-review-bot’s-comments). For a person's comment that you agree with, tell Claude what to change, or in a private repository on bitbucket.org or Azure DevOps, [allow that reviewer](https://code.claude.com/docs/en/ship-command.md#add-a-reviewer-or-a-review-bot) |
| `gh couldn't say where the pull request's head and base stand` | Claude Code refused one of Claude's pushes. To see `gh`'s own error, run `gh pr view` in your shell. Before v2.1.331, one cause is a GitHub CLI older than 2.63. Run `gh --version` in your shell to check. Update it, then type `/steward` to start the watch again |
| `A watch is on`, `The watch's limits still hold`, or `/ship is still starting` or the same for `/steward`, after you press `←` or type `/background` | Claude Code doesn't move a session to the background while a watch is on. To move it, first take the step that the message names, such as typing `/steward stop`, which ends the watch |
| `Claude resuming /loop wakeup` or `/steward --tend` in the session | Claude Code enters them when Claude checks the pull request during a watch. You can keep working as you are |
| `has stalled` | Claude has stopped checking. If the session stays idle, the watch ends within an hour. If you see `Fix that first` in the message, fix the error above it. To restart the watch, type the command in the message, such as `/steward 41` |
| `is waiting. Claude's last turn` or `is still waiting on an error` | If the message says that a sign-in or access failed, [look up the error above it](https://code.claude.com/docs/en/errors.md) and fix that first. To retry now, send Claude a message, which [can lift the watch's limits for that turn](https://code.claude.com/docs/en/ship-command.md#when-a-watch-can-lead-to-a-merge). You can also type `/steward` to [restart the watch](https://code.claude.com/docs/en/ship-command.md#stop-or-restart-a-watch). If you type `/steward` before the error is fixed, the `has stalled` message can appear |
| `terminal prompts disabled` or `Cannot prompt because user interactivity has been disabled` | Git needed a sign-in for the remote and couldn't ask you for one. To fix it, [save a git sign-in for a watch](#save-a-git-sign-in-for-a-watch) |

### Save a git sign-in for a watch

If git can't ask you for a sign-in during a watch, save one that git can use without asking. Open a second terminal in your checkout, then run the shell commands for your message and host:

* **`terminal prompts disabled` on GitHub**: run `gh auth setup-git`, which sets up git to use your `gh` sign-in for all your repositories on GitHub
* **`terminal prompts disabled` on another host**: run `git config credential.helper` to check for a credential helper. If it prints nothing or `cache`, run `git help credentials` to pick a helper that keeps your sign-in, then run `git config --global credential.helper <helper>`. Git's `store` helper saves it unencrypted on disk. Then, even if a helper was already set, run `git push --dry-run --no-verify origin HEAD` and sign in when git asks
* **`Cannot prompt because user interactivity has been disabled`**: git already has a credential helper, so run `git push --dry-run --no-verify origin HEAD` and sign in when git asks

When you set up a helper, [the watch ends](#a-file-that-the-watch-relies-on-changed). If you ran `gh auth setup-git` or set a helper, or the watch has already stopped, type `/steward` at the Claude Code prompt to start the watch again. Repeat any `+botname` or base branch that you named.

## Pull request results that you didn't expect

Start here when `/ship` ran, and something on your code host or in your repository surprised you:

| What you see | Why, and what to do |
| :- | :- |
| The pull request's title, or the commit message, is a line such as `Update greet.py and 1 more` | `/ship` falls back to that line when Claude can't write one from the session's conversation, for example in a session where you didn't discuss the change. Edit the title and description on your code host. Next time, run `/ship` in the session where you made the change, or commit your work yourself first, on a branch other than the default branch |
| Claude pushed commits or answered a reviewer before you saw them | In auto mode, or where your rules or the sandbox allow a command, a watch works that way. See [Ask Claude to check with you first](https://code.claude.com/docs/en/ship-command.md#ask-claude-to-check-with-you-first) |
| New uncommitted changes didn't reach the open pull request | See [Your pull request is already open](#your-pull-request-is-already-open) |
| `Not in the commit:`, followed by a file such as `CLAUDE.md` or a GitHub Actions workflow | To add the file to the pull request, commit it on the pull request's branch once the pull request is open. Then [run `git push origin <branch>`](https://code.claude.com/docs/en/ship-command#keep-working-while-a-watch-runs) in your shell |
| `git pull` or `git push` asks for an upstream branch | `/ship` sets no upstream. Name the remote and branch, as in `git push origin <branch>`. Setting an upstream changes git's settings, which [ends a running watch](https://code.claude.com/docs/en/ship-command.md#keep-working-while-a-watch-runs) |

## A custom /ship or /steward command stopped loading

These messages are about a custom skill or command. Its name is one that the built-in commands reserve, such as `ship`, `ship-local`, or `steward`:

| Message | What to do |
| :- | :- |
| `Not loaded: your /ship`, `Not loaded: a custom /ship`, or `Not loaded: custom /ship, /steward` | Rename the custom skill or command, then restart Claude Code |
| `Nothing started. A custom /ship isn't loaded`, or the same for `/steward` | To run the built-in command, type the same line again. To run the custom one, rename it, then restart Claude Code |

Leave a repository's `.claude/skills/steward/SKILL.md` as it is, because PR Steward and the watch read it as instructions. Neither message counts that file, so one that names `/steward` is about another skill or command.

### Keep a custom /ship or /steward without renaming

If you've already created your own skill or command called `/ship` or `/steward` and don't want the built-in versions to override it, you can turn them off. To do that, use the `CLAUDE_CODE_DISABLE_SHIP` environment variable, which turns off both together and requires Claude Code v2.1.331 or later. Before you set it, [remove any `"off"` entry](#a-skilloverrides-entry-turns-off-%2Fship-or-%2Fsteward) for your command under `skillOverrides`.

Add this [`env`](https://code.claude.com/docs/en/settings-reference#env) entry to your [user settings file](https://code.claude.com/docs/en/settings.md#settings-files-and-who-they-affect), or to a project's `.claude/settings.json` for everyone who starts sessions in its top folder, then restart Claude Code:

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_DISABLE_SHIP": "1"
  }
}
```

To turn off only the built-in `/ship` and keep `/steward`, set `"ship-local": "off"` under `skillOverrides` in a settings file instead, then restart Claude Code. Requires Claude Code v2.1.333 or later.

To check that your command loaded, type `/` at the Claude Code prompt and look for its description or first line.

If your command is named `steward` and the repository has a `.claude/skills/steward/SKILL.md` file, check [which one runs](https://code.claude.com/docs/en/skills.md#resolve-skills-that-share-a-name).

## Related resources

* [`/ship` and `/steward`](https://code.claude.com/docs/en/ship-command): what the commands do, how to run them, and what limits Claude during a watch
* [Permission modes](https://code.claude.com/docs/en/permission-modes.md): auto mode and the other permission modes
* [Hooks](https://code.claude.com/docs/en/hooks.md): the `PreToolUse` and `PermissionRequest` hooks
