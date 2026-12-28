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

# Set up PR Steward

> Turn on PR Steward for your Claude organization: require reviews, add a repository, set spend limits, and choose when it starts and for which authors

To set up [PR Steward](https://code.claude.com/docs/en/pr-steward.md), turn it on for your Claude organization and then for each repository. You need an [Owner role](https://code.claude.com/docs/en/server-managed-settings.md#access-control) or the [Claude Ship Admin permission](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration).

Once it's on in a repository, PR Steward pushes commits to pull requests there to address review feedback, and attempts to fix failing checks and resolve merge conflicts. It starts by itself or when someone asks for it, [as you choose for each repository](#choose-when-pr-steward-starts-in-each-repository).

## Prerequisites

Check that your organization [qualifies for PR Steward](https://code.claude.com/docs/en/pr-steward.md#availability).

In your Claude organization, which you manage at [claude.ai](https://claude.ai/admin-settings), you need:

* An [Owner role](https://code.claude.com/docs/en/server-managed-settings.md#access-control) or the [Claude Ship Admin permission](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration)
* [Usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans), which pay for PR Steward's work
* The GitHub connector, turned on at [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors). With it on, people in your organization can [connect their GitHub accounts](https://code.claude.com/docs/en/web-quickstart.md#connect-github) to Claude

If you have only the Claude Ship Admin permission, ask an Owner to add usage credits and turn on the GitHub connector before you start. During setup, ask that Owner to set the [monthly spend limit](#set-pr-steward’s-spend-limits) and to choose a [build environment](#set-up-pr-steward’s-build-environment) if PR Steward needs one.

On GitHub, you need this access, or someone who has it:

* Owner of the GitHub organization, to install the [Claude GitHub App](https://github.com/apps/claude) and [link it to your Claude organization](https://code.claude.com/docs/en/admin-setup.md#connected-github-accounts)
* Admin of the repository, to add branch rules. A private repository also needs a [paid GitHub plan](https://docs.github.com/en/get-started/learning-about-github/githubs-plans)
* Push access to each repository that you add, from the GitHub account that you connect to Claude

## Require reviews with branch rules

Add these rules in GitHub before you turn on PR Steward.

**1. Require an approval**

Add a ruleset rule on the default branch that requires a pull request with at least one approval.

**2. Require a new approval after a push**

In that rule, dismiss stale approvals when new commits are pushed, or require approval of the most recent push.

**3. Check the ruleset's bypass list**

Keep the Claude GitHub App off the ruleset's bypass list. On GitHub Enterprise Server, that's [the app that your organization created](https://code.claude.com/docs/en/github-enterprise-server.md#admin-setup). If PR Steward runs in a [self-hosted environment](#run-pr-steward-in-a-self-hosted-environment), keep the runner's git identity off it.

**4. Protect other branches**

Add rules to any other branch that you want to protect from PR Steward's pushes. Block force pushes on the branches whose history you want to keep.

> [!NOTE]
>
> Where a [Claude Approvals policy lets Claude approve](https://code.claude.com/docs/en/approvals-github-rules.md#merges-without-human-review), Claude's review can count as the approval in step 1. An approval from a session in a [self-hosted environment](#run-pr-steward-in-a-self-hosted-environment) can count as well.

## Turn on PR Steward and add repositories

Start on [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship).

The **Repositories** table on that page lists each repository with its **Steward** setting:

![The Repositories table on the Claude Ship page, with an Add button and three repositories whose Steward setting is Manual, Off, and On. Each row has an Edit button.](https://mintcdn.com/claude-code/m8g1GCAfXOC2S2lu/images/pr-steward-setup-repositories.png?fit=max\&auto=format\&n=m8g1GCAfXOC2S2lu\&q=85\&s=260950e9b8090a8295c678097002de9c)

> [!WARNING]
>
> Adding a repository can start [Code Review](https://code.claude.com/docs/en/code-review-setup.md) there, which is billed.
>
> * **No repository is listed yet**: a dialog asks what Claude does on the repositories that you add, and **Code review** is selected by default. If you select **Steward** in the dialog, PR Steward turns on for the organization and those repositories before you've set a spend limit.
> * **Others are already listed**: no dialog opens, and the new one is set up for review at every push by default.
>
> To change that, [set when reviews run](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run) or [turn off Code Review](https://code.claude.com/docs/en/code-review-setup.md#turn-off-code-review-or-remove-a-repository) for the repository.

**1. Add a repository**

If the repository is already listed under **Repositories**, skip this step. Otherwise, click **Add**, connect your GitHub account if asked, and select the repository. If a dialog then asks what Claude does on it, click **Not now**, which keeps the repository listed.

**2. Set which authors PR Steward works for**

Under the **Steward** switch, use **Runs for** to set whose pull requests PR Steward works on. Select **All eligible authors**, or select **Listed users only** to pilot with a few people, and enter their GitHub usernames.

If your repositories are on a GitHub Enterprise Server instance, enter the username that each person has on that instance. If a person also opens pull requests in your github.com repositories, enter both of their usernames.

**3. Turn on PR Steward for the organization**

Click the **Steward** switch, then click **Turn on**.

**4. Set PR Steward's monthly limit**

If you have only the Claude Ship Admin permission, ask an Owner to complete this step before you continue.

Go to [**Organization settings > Usage**](https://claude.ai/admin-settings/usage). Under **Services**, set the limit in the **PR Steward** row. PR Steward has no spend limit of its own until you set one.

**5. Turn on PR Steward for the repository**

On the **Claude Ship** page, click **Edit** beside the repository. Set **Steward** to [**Manual (@claude steward)**](#choose-when-pr-steward-starts-in-each-repository). Click **Change** beside **Steward spend cap** and enter the cap, in US dollars. See [how the cap works](#set-pr-steward’s-spend-limits).

**6. Test PR Steward**

Open a pull request from an account that has write access and that **Runs for** covers. Comment `@claude steward`. The `claude-pr-steward-watching` label appears. Unless you [muted PR Steward](https://code.claude.com/docs/en/pr-steward-pull-requests.md#mute-pr-steward’s-comments), a comment headed **Claude PR Steward** appears too.

If the label doesn't appear, see [Troubleshoot PR Steward](https://code.claude.com/docs/en/pr-steward-troubleshooting.md).

## Roll out PR Steward to more pull requests

When PR Steward's fixes match what your reviewers would do, set the repository to **On**. For each repository that you add later, [require reviews](#require-reviews-with-branch-rules) there first. Then repeat these steps from [Turn on PR Steward and add repositories](#turn-on-pr-steward-and-add-repositories): add the repository, turn on PR Steward for it, and test PR Steward. You can turn on PR Steward in up to 256 repositories.

### Choose when PR Steward starts in each repository

On the **Claude Ship** page, click **Edit** beside a repository and open the **Steward** menu:

![The Steward menu in a repository's Edit dialog, listing Off, On, On (including drafts), and Manual (@claude steward), which is selected.](https://mintcdn.com/claude-code/m8g1GCAfXOC2S2lu/images/pr-steward-setup-edit-options-light.png?fit=max\&auto=format\&n=m8g1GCAfXOC2S2lu\&q=85\&s=2566eeee961b793ea64817c39f600b35)

Select when you want PR Steward to start:

| Option | When PR Steward starts |
| :- | :- |
| **Manual (@claude steward)** | When a person with write access comments `@claude steward` or adds the `claude-pr-steward-watching` label |
| **On** | When an [eligible pull request](https://code.claude.com/docs/en/pr-steward.md#when-pr-steward-starts) is opened, reopened, or marked ready for review. Also at the next push to an open one that it hasn't started on before. On a listed bot's pull request, only [after a check fails](#when-pr-steward-starts-on-pull-requests-from-bots) or when someone asks |
| **On (including drafts)** | The same as **On**, and on draft pull requests |
| **Off** | PR Steward doesn't start in the repository |

In a **Manual** repository, a comment or the label can start PR Steward on [a draft](https://code.claude.com/docs/en/pr-steward-pull-requests.md#choose-what-pr-steward-works-on). It doesn't start PR Steward on the other pull requests that [PR Steward skips](https://code.claude.com/docs/en/pr-steward.md#when-pr-steward-starts).

If a developer selects [**Act on its own**](https://code.claude.com/docs/en/pr-steward-pull-requests.md#turn-off-or-limit-pr-steward-on-all-your-pull-requests), PR Steward also starts on their pull requests in a **Manual** repository.

### Limit which authors PR Steward works for

To skip an author, add their GitHub username to **Excluded users**, under the **Steward** switch.

## Run PR Steward on pull requests from bots

PR Steward can work on pull requests that another service's bot opens, such as dependency updates from `renovate[bot]` or `dependabot[bot]`. When a check fails on one of those pull requests, PR Steward can start by itself and attempt a fix. The repository has to be on github.com and list the bot in its `.claude/skills/steward/SKILL.md` file.

Before you list a bot, [add branch rules](#require-reviews-with-branch-rules), then [turn on PR Steward and add the repository](#turn-on-pr-steward-and-add-repositories).

### Decide which bots to trust and limit what PR Steward can reach

List a bot only if you trust its pull requests as much as those of a teammate with write access. For example, omit a bot whose pull requests carry outside contributors' commits, such as a mirror or import bot.

To reproduce a failing check, PR Steward checks out the pull request's branch and can run the repository's installs, builds, and tests. The updated dependency's code then runs [where PR Steward runs](https://code.claude.com/docs/en/pr-steward-security.md#pr-steward’s-session-environment). A failed check from a dependency scanner or another tool that blocks packages can start PR Steward too, so PR Steward might install a version that your CI refused.

Before you list a bot, check [when a fix can merge before a person reads it](#pull-requests-from-bots-with-auto-merge-on), and what a [PR Steward session](https://code.claude.com/docs/en/pr-steward-security.md) can reach:

* **Branches**: a session can push to [any branch in the repository that GitHub lets the Claude GitHub App push to](https://code.claude.com/docs/en/pr-steward-security.md#requests-left-to-github’s-branch-rules). [Add branch rules](#require-reviews-with-branch-rules) to the default branch and your release branches. Keep the app off their bypass lists, along with the git identity of any [self-hosted environment's runner](#run-pr-steward-in-a-self-hosted-environment)
* **Workflow files**: check whether your installation of the app [grants write on workflows](https://code.claude.com/docs/en/pr-steward-security.md#pr-steward’s-github-access), which lets PR Steward push changes to them. With that permission, a session can push a workflow file to a new branch, and GitHub Actions can run it there with your Actions secrets. Branch rules on the default branch and release branches don't apply to that branch
* **Environment and credentials**: limit PR Steward's [environment](#choose-the-environment-pr-steward-runs-in) and [credentials](#give-pr-steward-credentials-from-a-claude-tag-bundle) to what it needs to build and test your code. An environment's [setup script](https://code.claude.com/docs/en/cloud-environments.md#setup-scripts) can run on the pull request's branch before Claude Code launches. If it installs the repository's dependencies, the updated dependency's code can run before PR Steward starts work

### Check the GitHub Actions workflows that PR Steward triggers

PR Steward's pushes and the [labels](https://code.claude.com/docs/en/pr-steward-pull-requests.md#what-pr-steward-adds-to-a-pull-request) that it adds and removes can trigger your GitHub Actions workflows. Those workflows can then run the updated dependency.

Before you list Dependabot, check your Actions secrets and `GITHUB_TOKEN` permissions, because a workflow gets different access when PR Steward triggers it than when Dependabot does:

* **Dependabot triggers the run, or someone re-runs that run**: for most events, GitHub gives it a `GITHUB_TOKEN` that's read-only by default, and [Dependabot secrets in place of Actions secrets](https://docs.github.com/en/code-security/reference/supply-chain-security/troubleshoot-dependabot/dependabot-on-actions)
* **PR Steward's push or one of its labels triggers the run**: the run gets the same `GITHUB_TOKEN` permissions and Actions secrets as a run that a teammate triggers

If you skip a job for any listed bot with a condition on `github.actor`, such as `github.actor != 'dependabot[bot]'`, that job can run when PR Steward triggers the workflow. Check what that job can reach.

### Turn on PR Steward for a bot

A repository can list up to 20 bots, which are other services' accounts whose logins end in `[bot]`. Omit `claude[bot]`, because PR Steward rejects the whole list if it includes that account. Steps 2 and 3 require the [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) role or the [Claude Ship Admin permission](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration).

To turn on PR Steward for a bot, list the bot, check your organization's settings, and test the result:

**1. List the bot in .claude/skills/steward/SKILL.md**

On the default branch, create `.claude/skills/steward/SKILL.md` if the repository has none, and add a `steward:` block to its front matter.

This example lists `renovate[bot]` and sets a [spending limit](#spending-limit-for-pull-requests-from-bots):

```markdown theme={null}
---
name: steward
description: House rules for PR Steward in this repository
user-invocable: false
disable-model-invocation: true
steward:
  bot_authors: ["bot:renovate"]
  max_usd_per_pr: 10
---
```

The front matter has to start on the file's first line. Write each bot as `bot:` and its login without `[bot]`. If the file [already has front matter](https://code.claude.com/docs/en/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository), add only the `steward:` block.

**2. Set Steward to On for the repository**

Go to [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) and click **Edit** beside the repository. To let PR Steward start on the bot's pull requests, by itself or when someone asks, set **Steward** to **On** or **On (including drafts)**. With either option, PR Steward also starts by itself on people's [eligible pull requests](https://code.claude.com/docs/en/pr-steward.md#when-pr-steward-starts).

**3. Check which authors PR Steward works for**

Close the **Edit** dialog. On the **Claude Ship** page, under the **Steward** switch, look at the **Runs for** setting. If it's **Listed users only**, add the bot's login, such as `renovate[bot]`, to the listed users.

**4. Test PR Steward on one of the bot's pull requests**

If the repository had no `steward:` block until now, wait up to an hour after it reaches the default branch. Then, from an account with write access, comment `@claude steward` on an open pull request from the bot that isn't a draft and has auto-merge off. The `claude-pr-steward-watching` label and a comment headed **Claude PR Steward** appear.

If the `claude-pr-steward-watching` label doesn't appear, see [PR Steward didn't start on a pull request from a bot](https://code.claude.com/docs/en/pr-steward-troubleshooting.md#pr-steward-didn’t-start-on-a-pull-request-from-a-bot).

### When PR Steward starts on pull requests from bots

On a listed bot's pull request, PR Steward starts by itself once a check fails or times out on the latest commit. The check has to fail or time out within 24 hours after the pull request is opened, reopened, marked ready for review, or pushed to.

PR Steward doesn't start by itself on some pull requests from a listed bot, for example:

* **A pull request that was already open when you turned on PR Steward for the bot**: PR Steward can start after the bot's next push. To start it sooner, comment `@claude steward`
* **A draft**: unless **Steward** is set to **On (including drafts)**, mark it ready for review. If its checks have already failed, also comment `@claude steward`
* **A pull request from `github-actions[bot]`**: comment `@claude steward`
* **A pull request with auto-merge on**: see [Pull requests from bots with auto-merge on](#pull-requests-from-bots-with-auto-merge-on)

For other causes, see [PR Steward didn't start on a pull request from a bot](https://code.claude.com/docs/en/pr-steward-troubleshooting.md#pr-steward-didn’t-start-on-a-pull-request-from-a-bot).

### Spending limit for pull requests from bots

Each pull request from a listed bot has its own spending limit, which covers all of PR Steward's sessions on it. The limit is \$10 unless you set the `max_usd_per_pr` key, which takes a number from 5 to 50. A change to the key can take up to five minutes to apply, and reaches a pull request the next time PR Steward starts on it.

At the limit, PR Steward stops on that pull request and says so in a comment. Spend can pass the limit before it stops. A person with write access can start it again, with the full limit.

These costs and limits apply as well:

* **The repository's spend cap and your organization's limits**: see [Set PR Steward's spend limits](#set-pr-steward’s-spend-limits). Each session starts with the spend cap or what's left of the pull request's limit, whichever is lower
* **Code Review**: where [reviews run after every push](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run), a push from PR Steward can start a review, which has [its own cost](https://code.claude.com/docs/en/code-review-costs.md)

### Pull requests from bots with auto-merge on

PR Steward doesn't start by itself on a listed bot's pull request that has GitHub's auto-merge on, because GitHub could merge the fix before anyone reads it. A person with write access can start it there with `@claude steward`.

To let PR Steward start by itself when auto-merge is on, add `allow_auto_merge: true` under `steward:` in `.claude/skills/steward/SKILL.md` on the default branch. If PR Steward skipped a pull request before you added the key, have the bot push to it again.

> [!WARNING]
>
> A fix from PR Steward can merge before any person reads it, for example:
>
> * You set `allow_auto_merge: true`
> * A person starts PR Steward on a pull request that has auto-merge on
> * Auto-merge is turned on after PR Steward starts
> * The bot merges its own pull requests
>
> Your [branch rules](#require-reviews-with-branch-rules) decide whether the fix needs a review first.

### Stop PR Steward on pull requests from bots

To stop PR Steward from starting on a bot's pull requests, remove the bot from the `bot_authors` list in `.claude/skills/steward/SKILL.md` on the default branch. The change can take up to five minutes to apply.

PR Steward keeps working on pull requests that already have the `claude-pr-steward-watching` label. To stop it on one of those pull requests, remove the label or [comment `@claude stop`](https://code.claude.com/docs/en/pr-steward-pull-requests#start-or-stop-pr-steward-on-one-pull-request).

## Control what PR Steward spends

Billing [continues while usage credits are turned off](https://code.claude.com/docs/en/claude-ship.md#how-each-claude-ship-agent-is-billed).

### See what PR Steward spent

To see a repository's estimated spend on PR Steward, open its **Edit** dialog. For your organization's estimated total over the last 30 days, go to [claude.ai/analytics/pr-steward](https://claude.ai/analytics/pr-steward).

### Set PR Steward's spend limits

Change the monthly limit in [**Organization settings > Usage**](https://claude.ai/admin-settings/usage), under **Services**, in the **PR Steward** row. The row appears after you first turn on PR Steward. Change a repository's spend cap or its [monthly spend limit](https://code.claude.com/docs/en/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository) in the repository's **Edit** dialog. When PR Steward reaches a limit, look for its comment on the pull request:

* **Its monthly limit, or your organization's usage-credit limit**: PR Steward pauses. It picks up again at the next push or comment once usage credits can pay again
* **A repository's monthly spend limit**: PR Steward pauses on each pull request after a quiet period there. Until then it keeps working, including on new pushes and comments. In a [self-hosted environment](#run-pr-steward-in-a-self-hosted-environment), PR Steward stops instead, and a person with write access has to start it again. In both cases, spend can pass the limit first
* **The spend cap**: PR Steward stops on that pull request. Spend can pass the cap before it stops. A person with write access can start it again, with the full cap. When PR Steward works on a pull request for more than about a week, it can start a new [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md), and the full cap then applies again
* **The limit for a bot's pull request**: see [Spending limit for pull requests from bots](#spending-limit-for-pull-requests-from-bots)

At a repository's monthly spend limit, PR Steward doesn't start on more pull requests there. After you raise the limit or the month's spend resets, a paused PR Steward picks up again at the next push or comment. Work that [promotional credits](https://code.claude.com/docs/en/claude-ship.md#how-each-claude-ship-agent-is-billed) cover continues past that limit.

With no usage credits left to spend, PR Steward doesn't start, and the **Claude Ship** page shows **Steward cannot start on pull requests**. Add usage credits or raise the limit on the **Usage** page.

## Skip Code Review on PR Steward's pushes

To pay for fewer reviews, you can have [Code Review](https://code.claude.com/docs/en/code-review.md) skip PR Steward's pushes with the **Skip reviews of Steward's own pushes** switch. By default, each of those pushes can start a [billed review](https://code.claude.com/docs/en/code-review-costs.md#how-often-reviews-run).

> [!WARNING]
>
> If you skip these reviews, PR Steward's commits can merge unreviewed, because a required **Claude Code Review** check still passes. Before you skip them, [require an approval after each push with branch rules](#require-reviews-with-branch-rules). If you use [Claude Approvals](https://code.claude.com/docs/en/approvals.md), also check [whether your policy allows merges without human review](https://code.claude.com/docs/en/approvals-github-rules.md#merges-without-human-review).

With Code Review and PR Steward both on, go to [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) and turn on the **Skip reviews of Steward's own pushes** switch in either place:

* **For the organization**: find it under the **Steward** switch.
* **For one repository**: click **Edit** beside the repository. Your choice for the repository overrides the organization's setting.

When Code Review skips one of PR Steward's pushes, the check run's title is **Code review skipped: PR Steward's own push**. To review the skipped commits, comment [`@claude review`](https://code.claude.com/docs/en/code-review-pull-requests#comment-commands).

### Reviews that can still run after PR Steward pushes

With the **Skip reviews of Steward's own pushes** switch on, a push from PR Steward can still start a billed review, for example:

* **A review is in progress**: PR Steward pushes while a review of the pull request is queued or running
* **Someone else's commit is unreviewed**: PR Steward pushes on top of a commit that someone else pushed and that Code Review hasn't finished reviewing

### Claude Approvals after Code Review skips PR Steward's push

If a condition in your Claude Approvals policy uses Code Review's result, Approvals can respond to a skipped review in several ways, for example:

* Count an earlier review's result, such as one that your policy's [`reuse`](https://code.claude.com/docs/en/approvals-policy#reuse) key keeps. The **Claude Approvals** check can then pass on commits that Code Review skipped.
* Start a billed review itself.
* Fail the **Claude Approvals** check. To give the policy a new result, comment `@claude review`.

## Set up PR Steward's build environment

Choose an environment for PR Steward when it needs more to build and test your code.

### Choose the environment PR Steward runs in

To add a setup script, environment variables, or different network access, use an [organization-shared environment](https://code.claude.com/docs/en/cloud-environments.md#organization-shared-environments). On the **Claude Ship** page, select a **Default environment** under **Where it runs**. To override it for one repository, click **Change** beside **Environment** in the **Edit** dialog.

With neither set, PR Steward can use your organization's [default environment](https://code.claude.com/docs/en/cloud-environments.md#the-default-environment). If that default is [self-hosted](#run-pr-steward-in-a-self-hosted-environment), select it or another environment for PR Steward under **Where it runs**. Until you do, pull requests can get a [comment that PR Steward hasn't started](https://code.claude.com/docs/en/pr-steward-troubleshooting.md#pr-steward-posted-a-comment-that-says-why). If your organization has no default, PR Steward runs in an Anthropic-hosted environment with no setup script and no environment variables.

### Run PR Steward in a self-hosted environment

For the environment that PR Steward runs in, you can select a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments). Its runners need Claude Code v2.1.317 or later.

> [!NOTE]
>
> From [February 16, 2027](https://code.claude.com/docs/en/auto-mode-classifier-billing.md#when-the-fallback-ends), your runners need Claude Code v2.1.345 or later to run PR Steward. Before that date, follow the steps in [Update runners for auto mode](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#update-runners-for-auto-mode). To stay at or above PR Steward's minimum version, [upgrade your runners](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#pin-the-version) as new Claude Code releases come out.
>
> If your runners set [`CLAUDE_CODE_AUTO_MODE_SERVER`](https://code.claude.com/docs/en/env-vars) to `0`, make sure that any proxy or gateway [passes auto mode's server review through](https://code.claude.com/docs/en/auto-mode-classifier-billing.md#make-the-session-eligible), then remove the variable. It's a temporary setting.

The [limits on approvals and merges](https://code.claude.com/docs/en/pr-steward-security.md#limits-on-approvals-and-merges) are described for Anthropic-hosted sessions only. On a runner without [Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy), PR Steward pushes with the runner's own git credentials.

> [!WARNING]
>
> In a self-hosted environment, Claude can reach GitHub directly with [any GitHub credential that a session can read](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment). Anthropic's service can't refuse an approval that's made that way. GitHub can count it toward the approvals that you require.

In a self-hosted environment, PR Steward doesn't load a `CLAUDE.md` or rules file from the runner or from the runner's checkout of the pull request. It doesn't load a [managed `CLAUDE.md`](https://code.claude.com/docs/en/memory#deploy-organization-wide-claude-md). Put what PR Steward should follow [on the repository's default branch](https://code.claude.com/docs/en/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository).

### Give PR Steward credentials from a Claude Tag bundle

To give PR Steward a credential, such as a login for a private package registry, keep it in a [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) and turn on the bundle for PR Steward. In a [self-hosted environment](#run-pr-steward-in-a-self-hosted-environment), PR Steward can use a bundle only through a [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy). For PR Steward's pushes behind the Agent Proxy, see [Git and GitHub limits behind a self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy).

To put a credential in a bundle, [set up Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview) and [create a bundle](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle).

> [!WARNING]
>
> PR Steward works unattended and [reads pull request text that other people write](https://code.claude.com/docs/en/pr-steward-security.md#pr-steward’s-session-environment), which could steer how it uses a credential. [Limit each credential](https://claude.com/docs/claude-tag/admins/add-connections#limit-access-to-specific-resources) to the hosts and permissions that building and testing your code needs.

When you turn on a bundle for PR Steward, the switch covers every credential in it, for every pull request that PR Steward works on in your organization.

To turn on the bundle for PR Steward:

**1. Open the bundle**

Go to [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag), select the **Bundles** tab, and open the bundle.

**2. Turn on PR Steward for the bundle**

Under **Where it applies**, turn on the switch in the **PR Steward** row and click **Save changes**.

An install or a test in a PR Steward session can fail with a 403 that starts with this text:

```text wrap theme={null}
denied by policy: this host's bundle of logins and rules isn't turned on for PR Steward
```

If PR Steward needs that host to build or test your code, turn on the **PR Steward** switch for the bundle that holds the host's credential. That can be a bundle with **Everywhere** turned on, because the two switches are separate. If the bundle holds more than PR Steward needs, [create a bundle](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle) with that credential alone, and turn on PR Steward for that one.

## Turn off PR Steward

You can turn off PR Steward to stop it from starting on more pull requests. After you do, it keeps working for a time on pull requests that already have the `claude-pr-steward-watching` label. If you turn it off for one author, that time can be about a week.

To stop PR Steward there as well, first remove the label from the pull requests that the change covers.

Then turn off PR Steward on the **Claude Ship** page:

| To turn off PR Steward for | Then |
| :- | :- |
| The organization | Click the **Steward** switch |
| One repository | Click **Edit** beside the repository and set **Steward** to **Off** |
| One author | Add their GitHub username to **Excluded users** |

If you turned it off first, remove the labels afterward to stop PR Steward, unless your GitHub organization is linked to more than one Claude organization.

## Next steps

* [Work with PR Steward](https://code.claude.com/docs/en/pr-steward-pull-requests.md)
* [What PR Steward can access](https://code.claude.com/docs/en/pr-steward-security.md)
