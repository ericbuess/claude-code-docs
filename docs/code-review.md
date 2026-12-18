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

# Code Review

> Catch bugs in GitHub pull requests with Code Review: Claude reviews each change, verifies its findings, and comments inline. For Team and Enterprise plans

With [Code Review](https://claude.com/product/code-review), Claude reviews the pull requests in your GitHub repositories. Several agents read each change alongside the surrounding code, looking for issues such as logic errors, security vulnerabilities, or broken edge cases. A verification step checks findings against the code before they're reported.

Findings appear as inline comments on the affected lines, ranked by [severity](https://code.claude.com/docs/en/code-review-pull-requests.md#severity-levels), with a check run on the pull request. By itself, a review doesn't approve or block the pull request. To set who has to approve based on the review's result, use a [Claude Approvals](https://code.claude.com/docs/en/approvals.md) policy file.

![Diagram of a review in four stages. A pull request on GitHub goes to several agents that search in parallel on Anthropic infrastructure. A verification step drops false positives, the remaining findings are deduplicated and ranked by severity, and the review posts inline comments, a summary, and a check run back on GitHub.](https://mintcdn.com/claude-code/gLJVaPQEgKC8ZyUD/images/code-review-pipeline.svg?fit=max\&auto=format\&n=gLJVaPQEgKC8ZyUD\&q=85\&s=0351c96df9efa3105172eb00a672f130)

> [!NOTE]
>
> Code Review uses AI to review code and may miss bugs, security vulnerabilities, or other issues. A review with no findings doesn't mean your code is error-free or secure.

To turn on Code Review, an Owner or [Claude Ship admin](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration) of your Claude organization follows [Set up Code Review](https://code.claude.com/docs/en/code-review-setup.md). To get a review another way, run [`/code-review`](https://code.claude.com/docs/en/code-review-local) in your Claude Code session on any plan, or [compare all the options](#compare-ways-to-get-a-review).

## Availability

Check these requirements before setting up Code Review:

* **Plans**: [Team and Enterprise](https://code.claude.com/docs/en/feature-availability.md)
* **Code hosts**: repositories hosted on GitHub, including [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md) and GitHub Enterprise Cloud with data residency. For data residency, have an Owner follow the [GitHub Enterprise Server admin setup](https://code.claude.com/docs/en/github-enterprise-server.md#admin-setup) and enter your enterprise's `ghe.com` hostname.
* **Data retention**: Code Review isn't available to organizations with [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention.md) enabled or with the [HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md) applied, and isn't covered under Anthropic's Business Associate Agreement (BAA).
* **Encryption keys**: Code Review isn't yet available for organizations that use customer-managed encryption keys (CMEK).
* **Cloud providers**: you need a Claude organization on one of these plans even if your developers use Claude Code through Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry

## Set up and use Code Review

Pick the page for what you need to do:

> [card] [Set up Code Review](https://code.claude.com/docs/en/code-review-setup.md)
>
> Check the requirements, install the Claude GitHub App, and choose repositories, a review level, and when reviews run

> [card] [Customize Code Review](https://code.claude.com/docs/en/code-review-customize.md)
>
> Tune what gets flagged with `REVIEW.md` and `CLAUDE.md` files in your repository

> [card] [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests.md)
>
> Read the findings and their severities, and request another review with a comment

> [card] [Troubleshoot Code Review](https://code.claude.com/docs/en/code-review-troubleshooting.md)
>
> Fix a review that didn't start, failed, or was skipped for budget

> [card] [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs.md)
>
> See how reviews are billed, estimate spend, set the monthly spend limit, and track review activity

## How reviews work

By default, Code Review focuses on correctness: bugs that would break production. To change what it flags, [add guidance files](https://code.claude.com/docs/en/code-review-customize.md) to your repository.

A review runs on Anthropic infrastructure in four stages:

1. **Find**: several agents examine the diff and the surrounding code in parallel.
2. **Verify**: a verification step checks the candidate findings against the code and filters out false positives.
3. **Rank**: the findings that remain are deduplicated and ranked by severity.
4. **Post**: the review posts its results on the pull request.

Each review leaves these on the pull request:

* **Findings**: inline comments on the affected lines, with a summary in the review body
* **A check run**: named **Claude Code Review**, with the findings listed in its [details](https://code.claude.com/docs/en/code-review-pull-requests.md#check-run-output)
* **A note in place of findings**: posted when the check run's title reads **Code review found no issues**

Code Review chooses the Claude models that reviews run on, and its admin settings don't offer a model choice. To make reviews more or less thorough, change the [review level](#review-levels).

After turning on Code Review, an Owner can change each repository's setting for [when reviews run](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run). Whichever option is set, someone with write access to the repository can comment `@claude review` on a pull request to [start a review](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands).

### Review levels

The review level sets how thorough each review is, and a more thorough review costs more:

* **Quick**: a lighter pass. The fastest level, at the lowest cost.
* **Standard**: balanced depth, speed, and cost. The default level.
* **Deep**: the most thorough pass. Takes the longest and costs the most.

An Owner or Claude Ship admin [chooses one level for the organization](https://code.claude.com/docs/en/code-review-setup.md#set-the-default-review-level). They can override it for individual repositories, for example with Quick for a routine codebase and Deep for a critical one. For what else drives the cost of each review, see [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs.md).

### What a review can access

A review reaches your repository through the Claude GitHub App that an Owner or Claude Ship admin [installs during setup](https://code.claude.com/docs/en/code-review-setup.md#turn-on-code-review):

* **Where it runs**: on Anthropic infrastructure, in a managed environment. Reviews don't run in [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments).
* **What it reads and writes**: inside a review, access to your repository is read-only, and a review doesn't push commits. On the pull request, it posts comments and the [check run](https://code.claude.com/docs/en/code-review-pull-requests.md#check-run-output), resolves its own earlier comment threads, and can react to a comment command with 👀. The app itself holds a [broader permission set](https://code.claude.com/docs/en/github-actions.md#github-app-permissions) that other Claude features share.
* **How it examines your code**: a review works from reading the diff and the surrounding code, without building or running your code.

### Who controls a review

* **Who can start one**: where reviews run automatically, opening or pushing to a pull request can start a review, [except on drafts and forks](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks). After some pushes, Code Review [keeps the earlier result](https://code.claude.com/docs/en/code-review-pull-requests.md#when-a-push-keeps-the-earlier-result) instead. Only a person with write access to the repository can start one with a [comment command](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands).
* **Which instructions it follows**: `REVIEW.md` from the base or default branch and [never from the pull request's own changes](https://code.claude.com/docs/en/code-review-customize.md#which-branch-review-md-is-read-from).

## Compare ways to get a review

The following table compares the ways to get a review by what starts one, where it runs, and who can use it:

| Option | What starts a review | Where it runs | Who can use it |
| :- | :- | :- | :- |
| [Code Review](#how-reviews-work) | Pull request activity, depending on the repository's setting, or an `@claude review` comment | Anthropic infrastructure | Organizations on a Team or Enterprise plan with GitHub repositories, once an Owner or Claude Ship admin turns it on |
| [`/code-review`](https://code.claude.com/docs/en/code-review-local) | You run the command on your branch | Your Claude Code session | Anyone, on any plan |
| [Ultrareview](https://code.claude.com/docs/en/ultrareview.md) | You start it from Claude Code | A cloud sandbox | Requires signing in with a claude.ai account. See [Ultrareview](https://code.claude.com/docs/en/ultrareview.md) for availability |
| Claude in your own CI, with [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) or [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md) | Your pipeline's events, such as every pull request or merge request | Your own CI runners | Anyone with a Claude API key or cloud provider credentials, on GitHub or GitLab |
| Your own reviewer, as a [subagent](https://code.claude.com/docs/en/sub-agents.md) or [skill](https://code.claude.com/docs/en/skills.md) | You or Claude invoke it during a session | Wherever you run Claude Code | Anyone who writes one |

## Related resources

* [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md): use Code Review with a self-hosted GitHub instance
* [GitHub App permissions](https://code.claude.com/docs/en/github-actions.md#github-app-permissions): the full permission set the Claude GitHub App requests
* [How Anthropic secures its AI-native software development lifecycle](https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle): how automated review fits as one layer of Anthropic's secure development process
