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

# Set up Code Review

> Turn on Code Review for your Claude organization: connect GitHub, install the Claude GitHub App, choose repositories, and set when reviews run

An Owner or [Claude Ship admin](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration) of your Claude organization turns on Code Review in [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review) on claude.ai. Reviews run on Anthropic infrastructure, so you don't add workflow files to your repositories.

After setup, an Owner or Claude Ship admin chooses how thorough reviews are and when they run in each repository. You spend more at a higher review level and when reviews run more often. See [Code Review costs](https://code.claude.com/docs/en/code-review-costs.md#pricing).

## What you need to turn on Code Review

First check that your organization [qualifies for Code Review](https://code.claude.com/docs/en/code-review.md#availability). Then make sure you have this access, or someone who does:

| Access | Needed for |
| :- | :- |
| [Owner role](https://code.claude.com/docs/en/server-managed-settings.md#access-control) or the [Claude Ship Admin permission](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration) in your Claude organization | Turning on Code Review and changing its settings |
| Owner of the GitHub organization | Installing the Claude GitHub App and [linking it to your Claude organization](https://code.claude.com/docs/en/admin-setup.md#connected-github-accounts). If that's someone else, have them install and link the app before you start |
| Write access to each repository you add, from the GitHub account you connect to Claude | Adding the repository |

## Turn on Code Review

**1. Turn on the switch under Review**

Go to [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review) and turn on the switch under **Review**. In the **Turn on Code review** dialog, click **Turn on**.

If your organization already has the Claude GitHub App linked or repositories added, no other dialog follows and Code Review is on. Go to [Add more repositories](#add-more-repositories), then come back for the last step.

**2. Connect your GitHub account**

If a **Connect GitHub** dialog opens, click **Connect**. If your organization uses GitHub Enterprise Server, select your instance in the dialog first. GitHub asks you to authorize Claude, then returns you to the admin page with the **Add a repository** dialog open.

If **Add a repository** opened straight away, your account is already connected, so go on to the next step.

**3. Install the Claude GitHub App**

If the repositories you want are listed in the **Add a repository** dialog, or you find them by searching there, go on to the next step. Otherwise, install the Claude GitHub App, because the dialog lists only repositories the app can access:

* Click **Install GitHub App**. When no repositories are listed, it's a button in the dialog. Otherwise, it's at the bottom of the dialog's GitHub organization filter menu. GitHub's install page opens in a new tab.
* Pick the GitHub organization that owns the repositories.
* Choose which repositories the app can access.
* Approve the requested permissions. The set is broader than a review uses and is shared by other Claude features, such as [GitHub Actions](https://code.claude.com/docs/en/github-actions.md). See [what a review can access](https://code.claude.com/docs/en/code-review.md#what-a-review-can-access) and the [full permission list](https://code.claude.com/docs/en/github-actions.md#github-app-permissions).
* When the install completes, the tab returns to Claude. If it shows a **Finish connecting GitHub** button, click it to link the installation to your Claude organization.
* Go back to the admin page's tab, where the list in the dialog refreshes.

**4. Choose repositories**

Select the repositories you want reviewed, then click the button that adds them, which reads **Add 2 repositories** when you've selected two. You need write access to each repository from the GitHub account you connected. You can [add more repositories](#add-more-repositories) later.

**5. Click Turn on**

In the **Choose what Claude does on these repositories** dialog, leave the **Code review** checkbox selected. If the **Steward** checkbox is selected and you can change it, clear it unless you also want [PR Steward](https://code.claude.com/docs/en/pr-steward.md) on these repositories. Then click **Turn on**.

If you close the dialog any other way, your repositories stay added. To turn Code Review on then, use the switch under **Review** again.

Each repository starts set to review after every push, which runs the most reviews. To run fewer, [set when reviews run](#set-when-reviews-run).

**6. Verify with a test pull request**

Open a test pull request that's ready for review in one of the repositories you added. A check run named **Claude Code Review** appears within a few minutes. If you already set the repository to **Manual (@claude review)**, comment `@claude review` on the pull request to start the first review.

If no check run appears, see [No check run appears on the test pull request](https://code.claude.com/docs/en/code-review-troubleshooting.md#no-check-run-appears-on-the-test-pull-request).

Once the review arrives, send your developers [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests.md), which covers the severity levels, the comment commands, and how to respond to findings.

## Set defaults for your organization

An Owner or Claude Ship admin decides how thorough reviews are and how often they run. Set both in [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review): the default review level for your Claude organization, and when reviews run for each repository or for [a whole GitHub organization](#cover-a-whole-github-organization).

### Set the default review level

The review level sets how thorough each review is, and a more thorough review costs more. You set one default for the organization and can override it for individual repositories.

| Level | What it trades |
| :- | :- |
| Quick | A lighter pass. The fastest level, at the lowest cost |
| Standard | Balanced depth, speed, and cost. The default level |
| Deep | The most thorough pass. Takes the longest and costs the most |

* **Organization default**: select a level under **Review level** and confirm with **Change level**. Every repository uses it unless you give that repository its own.
* **One repository**: click **Edit** on the repository's row, then select a **Review level** there. To follow the organization's level, select the first option, **Default**. The level saves as soon as you select it.

A new level applies to reviews that start after the change. For what else drives the cost of each review, see [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs.md).

### Set when reviews run

Use each repository's **Review runs** setting to choose when its pull requests get reviewed.

* **Once after PR creation**: a review runs when a pull request is opened, reopened, or marked ready for review
* **After every push**: a review runs on pushes to the pull request branch, catching new issues as the pull request evolves and auto-resolving threads when you fix flagged issues
* **Manual (@claude review)**: a review runs on request. Comment [`@claude review`](https://code.claude.com/docs/en/code-review-pull-requests#comment-commands) to request one, or `@claude review always` to also subscribe the pull request to reviews on subsequent pushes.

Manual is useful for high-traffic repositories where you want to opt specific pull requests into review, or to start reviewing pull requests only once they're ready. To compare what each option does to spend, see [How often reviews run](https://code.claude.com/docs/en/code-review-costs.md#how-often-reviews-run).

To change the setting on the [**Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review) page, click **Edit** on the repository's row in the **Repositories** table and select a **Review runs** option:

![A repository's Edit dialog with the Review runs menu open, listing Once after PR creation, After every push, which is selected, and Manual (@claude review).](https://mintcdn.com/claude-code/dPifexZooABIGKLL/images/code-review-setup-review-runs-light.png?fit=max\&auto=format\&n=dPifexZooABIGKLL\&q=85\&s=fddd9984bd21a77039ed3e213d93d1f7)

Your choice saves as soon as you select it. The **Repositories** table's **Code review** column shows it shortened to Once per PR, Every push, or Manual.

* **Drafts and pull requests from forks**: whichever option you choose, [automatic reviews skip both](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks)
* **New repositories**: a repository you add from the **Add a repository** dialog starts at **After every push**. If its GitHub organization is [covered as a whole](#cover-a-whole-github-organization), it takes that organization row's setting instead.
* **A [Claude Approvals](https://code.claude.com/docs/en/approvals.md) policy file**: in a repository that has one, [reviews can start](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs) that this setting wouldn't start, and [automatic ones can stop](https://code.claude.com/docs/en/approvals-policy.md#advisory)

### Turn tip comments on or off

A tip comment is a short comment Claude posts on a pull request when no review starts, saying why and what to do next. **Show tips on pull requests** is on by default. With it on, Claude posts a tip in each of these cases, explaining:

* **The repository is set to Manual**: how to request a review with a comment
* **The pull request comes from a fork**: that a maintainer can request the review
* **A bot comments `@claude review`, or someone without write access comments it on someone else's pull request**: who can request a review
* **The GitHub organization isn't linked to your Claude organization**: that reviews are paused, and how to link it

Turn the setting off to stop these comments.

### What developers can change

Developers ask an Owner or [Claude Ship admin](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration) to change the review level, the **Review runs** setting, or which repositories get reviews. From GitHub, developers can take these actions themselves:

* **Request a review**: comment [`@claude review`](https://code.claude.com/docs/en/code-review-pull-requests#comment-commands) on a pull request. This needs write access to the repository, and it works on [drafts and pull requests from forks](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks), which automatic reviews skip.
* **Subscribe one pull request to a review on each push**: comment `@claude review always` on a pull request that isn't [a draft or from a fork](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks), such as in a repository set to Manual
* **Change what reviews flag**: commit [`REVIEW.md` and `CLAUDE.md` files](https://code.claude.com/docs/en/code-review-customize) to the repository, for example to add a check

Reviews that developers request are [billed to your organization](https://code.claude.com/docs/en/code-review-costs.md#pricing). To limit what Code Review spends in a month, see [Limit your spend](https://code.claude.com/docs/en/code-review-costs.md#limit-your-spend).

## Manage repositories

You can [add repositories](#add-more-repositories), [cover a whole GitHub organization](#cover-a-whole-github-organization), or [turn off Code Review or remove a repository](#turn-off-code-review-or-remove-a-repository).

### Add more repositories

To add repositories after setup, click **Add** above the **Repositories** table in [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review). The **Add a repository** dialog opens.

Select repositories and click the button that adds them, which reads **Add 2 repositories** when you've selected two.

* **A Connect GitHub dialog opens first**: follow the step [Connect your GitHub account](#turn-on-code-review), which ends with **Add a repository** open
* **A repository isn't listed**: see [A repository isn't listed in Add a repository](https://code.claude.com/docs/en/code-review-troubleshooting.md#a-repository-isn’t-listed-in-add-a-repository).
* **You want every repository in a GitHub organization**: [cover the organization](#cover-a-whole-github-organization)
* **These are your organization's first repositories**: the **Choose what Claude does on these repositories** dialog follows. Set its checkboxes as in the step [Click Turn on](#turn-on-code-review), then click its button, which reads **Turn on** or **Done**. Either way, Code Review is on afterward.

### Cover a whole GitHub organization

To turn on Code Review for every repository in a GitHub organization, set **Review runs** on the organization's row in the **Repositories** table. Code Review then covers the repositories there that the Claude GitHub App can access, including repositories added later. This can raise spend significantly. You need all of these:

* The GitHub account you connected to Claude is an owner of that GitHub organization.
* The organization is on github.com. Personal GitHub accounts aren't eligible.
* A [monthly spend limit](https://code.claude.com/docs/en/code-review-costs.md#limit-your-spend) is set, for your Claude organization or for Code Review.

To cover the organization, click **Edit** on its row, select a **Review runs** option, and confirm. The options are the three from [Set when reviews run](#set-when-reviews-run) plus **Off**.

After you confirm, these changes take effect:

* **Selected repositories**: if the Claude GitHub App was installed on selected repositories rather than all of them, Claude reviews those repositories; change the app's repository access on GitHub to cover the rest.
* **Existing settings**: each time you set the row, every repository in that GitHub organization takes the option you select, including repositories you had set individually. Repositories you turned off on their own rows stay off.
* **Individual changes afterward**: a repository you later set differently from its organization is marked **Custom** in the table.

### Turn off Code Review or remove a repository

In [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review), you can turn off Code Review for one repository, a GitHub organization, or everything, or remove a repository:

* **One repository, keeping it in the list**: click **Edit** on its row and turn off **Code review**. The table shows the repository as Off.
* **One repository, removing it**: click **Edit** on its row, then **Remove repository** at the bottom of the dialog. Another Claude organization can then set that repository up. While the repository's GitHub organization is covered as a whole, you can't remove it; turn off its **Code review** switch instead.
* **A whole GitHub organization**: click **Edit** on the organization's row and select **Off**. This also turns off repositories in that organization that you added one at a time.
* **Everything**: turn off the switch under **Review**. Your repository list stays so you can turn the switch back on later.

With a repository's **Code review** switch off, or with the switch under **Review** off, a [Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs) policy can start billed reviews. To stop those, change the policy or [turn off Approvals](https://code.claude.com/docs/en/approvals-setup.md#turn-off-approvals). Code Review's spend limit applies to them.

## Related resources

* [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs.md): how the review level and when reviews run affect spend, how to set a spend limit, and where to see usage
* [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests.md): what developers see on a pull request and the comment commands
* [Customize Code Review](https://code.claude.com/docs/en/code-review-customize.md): tune what Claude flags with `REVIEW.md` and `CLAUDE.md`
* [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md): connect a self-hosted GitHub instance before setup
