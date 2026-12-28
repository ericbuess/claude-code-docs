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

# Troubleshoot Code Review

> Fix a Code Review that didn't start, failed, or was skipped for budget, find missing findings, and resolve setup and `REVIEW.md` problems.

To troubleshoot [Code Review](https://code.claude.com/docs/en/code-review.md) on a pull request, start with the **Claude Code Review** check run. Its title says how far the review got.

## Check how far the review got

The following table shows what common titles of the **Claude Code Review** check run on your pull request mean, and what to do:

| Check run title | What it means | What to do |
| :- | :- | :- |
| **Code review queued...** or **Code review in progress...** | The review is waiting to start or running | Wait for the title to change |
| **Code review found no issues** | The review finished and posted no findings | If the pull request had an earlier review, look in the review body for a count of [findings the review omitted](https://code.claude.com/docs/en/code-review-pull-requests.md#what-a-later-review-covers) |
| A title that says issues were found | The review finished with findings | If you don't see them on the diff, see [Find issues that aren't showing as inline comments](#find-issues-that-aren’t-showing-as-inline-comments) |
| **Code review skipped — no new changes** | Code Review kept the result of an earlier review after your latest push | To get a review anyway, comment `@claude review` |
| **Code review skipped: PR Steward's own push** | The push wasn't reviewed, because your organization chose to [skip Code Review on PR Steward's pushes](https://code.claude.com/docs/en/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes) | To get a review anyway, comment `@claude review` |
| **Code review not repeated — earlier findings still open** | Code Review kept the result of an earlier review after your latest push, and Important findings from that review are still open | Push a fix, or to get a review anyway, comment `@claude review`. See [When a push keeps the earlier result](https://code.claude.com/docs/en/code-review-pull-requests.md#when-a-push-keeps-the-earlier-result) |
| **Code review failed** or **Code review timed out** | The review didn't finish | To run it again, see [Retrigger a failed or timed-out review](#retrigger-a-failed-or-timed-out-review) |
| **Code review not run: no policy rule uses it** | An automatic review didn't run, because of the repository's Claude Approvals policy | See [Code review not run: no policy rule uses it](#code-review-not-run-no-policy-rule-uses-it) |
| **Code review declined** | The review didn't run | Read the check run's summary. If it names a budget or a spend limit, see [Review didn't run and the PR shows a budget message](#review-didn’t-run-and-the-pr-shows-a-budget-message) |
| No check run | No review started | Comment `@claude review`. If no check run appears after that, see [A comment command didn't start a review](#a-comment-command-didn’t-start-a-review) |

## A review didn't start

Use these cases when no **Claude Code Review** check run appears, or when Claude posts a comment saying the review was skipped. One case covers a check run whose title says that no review ran.

### A comment command didn't start a review

After you comment `@claude review`, look for a **Claude Code Review** check run titled **Code review queued...** or **Code review in progress...** on the pull request. An 👀 reaction on your comment doesn't confirm a review is coming. If no check run appears, look for each of these causes:

* **Code Review isn't on for this repository**: ask an Owner or [Claude Ship admin](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration) to [add the repository](https://code.claude.com/docs/en/code-review-setup.md#add-more-repositories). If a [Claude Approvals](https://code.claude.com/docs/en/approvals.md) policy reads Claude's review, a new comment with only `@claude review` can still start one.
* **The comment doesn't meet a condition**: if you put the command in an inline comment, a review body, or an edit, post it again at the start of a new top-level comment. For the other requirements, see the [conditions for comment commands](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands).
* **You don't have write access**: you need write, maintain, or admin permission on the repository. On a pull request from a fork, the permission that counts is on the base repository. Unless the pull request is yours, Claude can reply with a [tip](https://code.claude.com/docs/en/code-review-setup.md#turn-tip-comments-on-or-off): "No review was started: manual reviews can only be requested by someone with write access to this repository." Ask someone with write access to comment instead.
* **The budget ran out**: Claude posts a comment that begins with "⚠️ Code review skipped". See [Review didn't run and the PR shows a budget message](#review-didn’t-run-and-the-pr-shows-a-budget-message).

### Code review not run: no policy rule uses it

This title on the **Claude Code Review** check means that the repository has a [Claude Approvals](https://code.claude.com/docs/en/approvals.md) policy file, and the policy asks for no review on this pull request. To get a review anyway, comment `@claude review` on the pull request. To bring automatic reviews back, [name Code Review in a rule that has a `verdict` and matches the changed files](https://code.claude.com/docs/en/approvals-policy#advisory).

### Review didn't run and the PR shows a budget message

When your organization's budget can't cover a review, Code Review skips the review and Claude posts a comment on the pull request that begins with "⚠️ Code review skipped". In some of these cases a check run titled **Code review declined** also appears.

The comment's wording tells you why the review was skipped:

* **"has reached its monthly code review spending cap"**: the [monthly spend limit for Code Review](https://code.claude.com/docs/en/code-review-costs.md#limit-your-spend) was reached. Reviews resume at the start of the next billing period. To get them sooner, ask an Owner to raise the limit.
* **"monthly spend limit for this repository is used up"**: the [repository's monthly spend limit](https://code.claude.com/docs/en/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository) has too little left for another review. Ask an Owner to raise it, or wait for spend to reset on the first of the month (UTC).
* **"has no extra usage available to pay for this review"**: your organization's [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) balance is empty, or its overall monthly spend limit was reached. Ask an Owner to [add usage credits or raise that limit](https://code.claude.com/docs/en/code-review-costs.md#limit-your-spend).
* **"is too low to start another review"**: what's left of the budget or balance is less than the expected cost of one review. Ask an Owner to [raise the limit or add usage credits](https://code.claude.com/docs/en/code-review-costs.md#limit-your-spend).

After the budget is restored, comment `@claude review` on the pull request to get the review that was skipped. The [conditions for comment commands](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands) apply, so the commenter needs write access.

## Retrigger a failed or timed-out review

If the check run's summary says "The review session was interrupted before it could finish. A new review of this commit has been queued automatically.", wait for the new review.

Otherwise, when the check run's title is **Code review failed** or **Code review timed out**, run the review again with a comment or a re-run:

* **Comment `@claude review`**: post it as a top-level comment on the pull request.
* **Click Re-run**: if the pull request isn't [from a fork](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks), click **Re-run** on the **Claude Code Review** check in GitHub's **Checks** tab.

## Find issues that aren't showing as inline comments

If the check run title says issues were found but you don't see inline review comments on the diff, look in these other locations where findings are surfaced:

* **Check run table**: open the **Checks** tab and select **Claude Code Review**. The severity table lists findings with their file, line, and summary, including findings whose inline comment GitHub rejected.
* **Files changed annotations**: open the **Files changed** tab on the PR. A finding that has a line but wasn't posted as an inline comment appears there as an annotation on the lines concerned.
* **Whole-file comments**: open the **Conversation** tab on the PR and look for a comment from Claude on a whole file
* **Review body**: in the **Conversation** tab, look for an **Additional findings** heading in Claude's review

## The check run mentions REVIEW\.md

These are four of the messages a check run can carry about `REVIEW.md`:

* **"This review applied the repository's review instructions (REVIEW\.md) from its default branch, which is not protected against direct pushes."**: the review read the root file only. See [Which branch REVIEW.md is read from](https://code.claude.com/docs/en/code-review-customize.md#which-branch-review-md-is-read-from) for what protecting the branch changes.
* **"were not applied to this review: branch protection could not be confirmed"**: the review skipped every `REVIEW.md`.
* **"they link to a file this pull request modifies, or carry more links than the review checks"**: the review skipped the root `REVIEW.md`, or the number of subdirectory `REVIEW.md` files the message gives. Check the skipped file for each cause. For the root `REVIEW.md`, check the [files it includes](https://code.claude.com/docs/en/code-review-customize.md#include-other-files-in-review-md) too:
  * **Too many links**: it carries more than 64 Markdown links. Cut links to [64 or fewer](https://code.claude.com/docs/en/code-review-customize.md#include-other-files-in-review-md).
  * **A link the review can't parse**: it has a malformed Markdown link. Fix or remove the link.
  * **A link to a changed file**: it links to a file or folder this pull request changes, and the review couldn't leave out only the lines with that link. Write the rule in `REVIEW.md` itself.
* **"include line(s) in the root REVIEW\.md were skipped on this review"**: your root `REVIEW.md` applied, but the files those lines name didn't. Check the lists under [Include other files in REVIEW.md](https://code.claude.com/docs/en/code-review-customize.md#include-other-files-in-review-md) and, for a skill, under [Include a skill file](https://code.claude.com/docs/en/code-review-customize.md#include-a-skill-file).

## Setup problems

These cases come up for an Owner or Claude Ship admin while [setting up Code Review](https://code.claude.com/docs/en/code-review-setup.md).

### A repository isn't listed in Add a repository

Search for the repository by name first, because the dialog loads only part of a long list. The dialog lists a repository only if the Claude GitHub App can access it. Click **Install GitHub App** and give the app access to the repository. When no repositories are listed, **Install GitHub App** is a button in the dialog. Otherwise, it's at the bottom of the dialog's GitHub organization filter menu.

### No check run appears on the test pull request

In [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review), confirm that the switch under **Review** is on and that the repository is listed under **Repositories**. Also confirm that the Claude GitHub App has access to it. In a repository with automatic reviews, mark a draft pull request ready for review. In a repository set to **Manual (@claude review)**, comment `@claude review` to start the first review.

## Related resources

* [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests.md): what the findings and the check run mean, and the comment commands
* [Set up Code Review](https://code.claude.com/docs/en/code-review-setup.md): for Owners and Claude Ship admins, turn on Code Review and manage repositories
* [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs.md): the spend limits behind a budget message
* [Customize Code Review](https://code.claude.com/docs/en/code-review-customize.md): which copy of `REVIEW.md` a review reads
