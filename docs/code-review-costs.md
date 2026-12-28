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

# Code Review costs and usage

> Estimate and cap what your organization spends on Claude Code Review: how reviews are billed through usage credits, what drives cost, and where to track usage.

[Code Review](https://code.claude.com/docs/en/code-review.md) has no flat per-review price. What you spend depends on the cost of each review and on how many reviews run:

* **Cost of each review**: scales with the [review level](https://code.claude.com/docs/en/code-review-setup.md#set-the-default-review-level), the size of the change, the complexity of the surrounding code, and how many candidate issues need verification
* **Number of reviews**: set by [how often reviews run](#how-often-reviews-run) in each repository

## Pricing

Code Review is billed on token usage through [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans), separately from your plan's included usage. Reviews are billed to your organization, not to the developer who opened the PR or requested the review. Costs appear on your Anthropic bill regardless of whether your organization uses Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry for other Claude Code features.

### How often reviews run

A repository you add from the admin page starts at **After every push**, which runs the most reviews. Each repository's [**Review runs** setting](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run) decides how many reviews a pull request gets:

* **Once after PR creation**: a review runs when the pull request is opened, reopened, or marked ready for review
* **After every push**: runs on each push, multiplying cost by the number of pushes
* **Manual (@claude review)**: no reviews on open or push

Comment commands, drafts, and pull requests from forks adjust those counts:

* **`@claude review always` in Once after PR creation or Manual mode**: [opts the PR into push-triggered reviews](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands), so additional cost accrues per push after that comment
* **`@claude review always` in After every push mode**: pushes already trigger reviews, so the subscription doesn't change per-push cost
* **`@claude review`**: runs a single review without subscribing to future pushes
* **Drafts and pull requests from forks**: [automatic reviews skip both](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks), so pushes to them don't add reviews

In a repository with a [Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs) policy file, reviews can start that the **Review runs** setting wouldn't start, and [automatic ones can stop](https://code.claude.com/docs/en/approvals-policy.md#advisory).

To pay for fewer reviews where [PR Steward](https://code.claude.com/docs/en/pr-steward.md) pushes fixes, you can [skip Code Review on its pushes](https://code.claude.com/docs/en/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes).

## Estimate your spend

Before a wide rollout, run a small pilot to estimate monthly spend from your own pull requests.

1. Set a [monthly spend limit](#limit-your-spend) for the pilot.
2. Turn on Code Review for a few representative repositories with **Review runs** set to **Once after PR creation** or **Manual (@claude review)**.
3. After several reviews have run, go to [claude.ai/analytics/code-review](https://claude.ai/analytics/code-review) and select the week or month when most of the pilot's reviews ran. In the [**Repository breakdown**](#view-usage) table, read each repository's **Avg \$/run** value, the estimated average cost, before credits, of the reviews that Claude posted.
4. Multiply that average by the number of pull requests the repository opens in a month. For **After every push**, multiply again by the typical number of pushes per pull request.

A repository's average moves with the size of its pull requests and with the review level you choose.

## Limit your spend

Code Review has no monthly spend limit of its own, including on a trial of your plan, until one is set. To set a monthly spend limit for Code Review, go to [claude.ai/admin-settings/usage](https://claude.ai/admin-settings/usage) and configure the limit for the Claude Code Review service. The limit applies to the whole organization.

Code Review skips reviews when any of these runs out:

* **Code Review spend limit**: the monthly limit you set for the Claude Code Review service. It resets at the start of the next billing period, and reviews resume sooner if you raise it.
* **Organization spend limit**: your organization's overall monthly spend limit for usage credits. Raise it on the same page.
* **Usage credits balance**: your organization's balance of usage credits. Add credits on the same page.

Code Review also skips reviews once what's left is less than the expected cost of one review. In these cases, developers see a [comment on the PR](https://code.claude.com/docs/en/code-review-troubleshooting.md#review-didn’t-run-and-the-pr-shows-a-budget-message).

To monitor spend, use the [analytics dashboard](#view-usage).

### Set a monthly spend limit for a repository

An Owner can set a monthly spend limit for a repository. Code Review and [PR Steward](https://code.claude.com/docs/en/pr-steward.md) have separate limits, and you can set either or both. Your organization's other limits still apply. Amounts are in US dollars at list price, before discounts, and spend resets on the first of each month (UTC).

Set a repository's limit in its **Edit** dialog:

1. In [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review), click **Edit** beside the repository.
2. In the **Monthly spend limit** row, click **Add limit** or **Change**.
3. Enter an amount in the **Code review** or **Steward** field.
4. Click **Save**.

To set one default limit for all your repositories, use the **Monthly spend limit per repository** row under the **Repositories** table. Each repository gets the full amount. If you also set a limit on a specific repository, that limit overrides the default.

To remove a repository's limit, clear its field and click **Save**. The default limit then applies, if you set one.

Code Review and PR Steward handle their limits differently:

* **Code Review**: [skips paid reviews](https://code.claude.com/docs/en/code-review-troubleshooting.md#review-didn’t-run-and-the-pr-shows-a-budget-message) once too little is left for one
* **PR Steward**: [pauses or stops, and can spend past the limit first](https://code.claude.com/docs/en/pr-steward-setup.md#set-pr-steward’s-spend-limits)

## View usage

Go to [claude.ai/analytics/code-review](https://claude.ai/analytics/code-review) to see Code Review activity across your organization.

| Section | What it shows |
| :- | :- |
| PRs reviewed by Code Review | Daily count of pull requests reviewed over the selected time range |
| Code Review cost | Code Review spend so far this month |
| Code Review feedback | Count of review comments that were auto-resolved because a developer addressed the issue |
| Code Review findings | Daily count of [findings by severity level](https://code.claude.com/docs/en/code-review-pull-requests.md#severity-levels), from reviews Claude posted over the selected time range |
| Repository breakdown | Per-repo counts of PRs reviewed, comments resolved, and review runs, with estimated cost and a per-PR view |

The Code Review cost card shows an amount only when the current month is selected. Cost figures in analytics can differ from your invoice. Repository breakdown costs are estimated at list price, before any discounts or credits, and cover only reviews that Claude posted on a pull request. For invoice-accurate spend, refer to your Anthropic bill.

## Related resources

* [Set up Code Review](https://code.claude.com/docs/en/code-review-setup.md): where to choose the review level and when reviews run in each repository
* [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests.md): the comment commands, pull requests from forks, and the budget message developers see when a review is skipped
* [Code Review](https://code.claude.com/docs/en/code-review.md): what a review checks and what it posts
* [Manage costs effectively](https://code.claude.com/docs/en/costs.md): spend controls and usage tracking for the rest of Claude Code
