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

# Test and tune code review with /eval-builder

> Find out which of your past bugs `/code-review` catches, tune `REVIEW.md` from the results, and test Claude Approvals classifiers.

The `/eval-builder` command shows you which of your repository's past bugs [`/code-review`](https://code.claude.com/docs/en/code-review-local) misses, and helps you write [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize#use-review-md-for-review-only-rules) rules so that it catches more of them.

It builds an eval that runs `/code-review` on old pull requests from your Git history, to see if the review would have caught their bugs.

The first time you run `/eval-builder`, Claude takes you through these steps:

1. **Find past bugs**: Claude finds pull requests that introduced a bug you later fixed, and saves them as a test set.
2. **Test the review**: `/code-review` reviews each pull request in the set as it was when you merged it, and you see which bugs it catches.
3. **Fix the gaps**: you add a rule to `REVIEW.md` for the bugs it missed, then run the test again to see if the rule helped.

`/eval-builder` can also [test a custom classifier](#test-a-claude-approvals-classifier) for [Claude Approvals](https://code.claude.com/docs/en/approvals.md).

## When to use `/eval-builder`

Use `/eval-builder` when:

* **You want to evaluate `/code-review` on your own code**: see which past bugs it catches, and where it has gaps
* **A bug got through review**: find out why `/code-review` missed it, and close the gap with a `REVIEW.md` rule
* **You're changing your root `REVIEW.md`**: check that the change helps before you merge it

## Requirements for `/eval-builder`

`/eval-builder` is in public beta. To use it, you need:

* A [Claude subscription](https://code.claude.com/docs/en/feature-availability.md#features-that-require-a-claude-subscription). API keys aren't supported, so if you've set the [`ANTHROPIC_API_KEY` environment variable](https://code.claude.com/docs/en/authentication#authentication-precedence) in your shell or settings, remove it before you start Claude Code.
* Claude Code v2.1.346 or later
* Telemetry left on. `DISABLE_TELEMETRY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, and [a few other settings](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) turn `/eval-builder` off.
* A full clone of a Git repository whose history includes bug fixes or reverts
* For code review evals, a session [model](https://code.claude.com/docs/en/model-config.md#setting-your-model) other than Claude Opus 5, such as Claude Opus 5.5, to run and score the reviews
* For code review evals on native Windows, [Git Bash](https://code.claude.com/docs/en/setup.md#install-on-native-windows)

On a Claude subscription, `/eval-builder` isn't available to organizations that have [HIPAA enabled](https://code.claude.com/docs/en/hipaa-setup.md).

## Use `/eval-builder` to test `/code-review`

To start an eval, open Claude Code in your terminal at your repository root and run `/eval-builder` at the prompt:

```text theme={null}
/eval-builder
```

Claude then takes you through building a test set, running an eval, growing the set, and tuning `REVIEW.md`. When you run the command again, Claude reuses your saved set.

### Build a test set

A test set is a list of past pull requests to run `/code-review` on. Some introduced a bug that you later fixed, and the others are healthy, with no known bug.

Claude finds the pull requests for you, and you check them:

1. Tell Claude where you record incidents, or have it use Git history alone. It finds up to three pull requests that introduced a bug, plus similar healthy ones.
2. Check that each pull request introduced its bug and that the description is right. Then tell Claude to save the set to the `.claude/code-review/eval/` folder.

To share the test set with your team, commit that folder.

### Run an eval

An eval runs `/code-review` on each pull request in your test set, and checks whether it reports the bugs you already know about. To start one, approve the run when Claude offers it. By default, `/code-review` reviews each pull request three times at `high` effort.

> [!NOTE]
>
> Building the test set and running the eval both count toward your usage. Before each run, Claude shows the number of reviews and the run's cost limit, and your total can be higher than that limit.

### Read eval scores

When an eval finishes, Claude shows how many of the known bugs `/code-review` caught, and how many comments it made on healthy pull requests.

This shortened example is from a first run on a public repository:

```text theme={null}
Recall      3 of 4 findings caught
Noise       4.1 comments per review of a healthy PR, 0.3 of them important
```

These lines show how well `/code-review` did:

* **Recall**: how many of the known bugs `/code-review` caught. Each bug is one finding, and a pull request can have more than one. A bug counts as caught when more than half of its pull request's reviews give it a severity of important.
* **Noise**: how many comments `/code-review` makes, on average, when it reviews a healthy pull request. The count includes [nits and pre-existing bugs that a review can hide](https://code.claude.com/docs/en/code-review-local.md#show-nits-and-pre-existing-bugs). Comments that you label as real bugs don't count.

> [!NOTE]
>
> These scores are for the `/code-review` command. The [Code Review](https://code.claude.com/docs/en/code-review.md) service, which comments on your pull requests on GitHub, runs its own review, so its results can differ.

Each score combines the results from many pull requests. To see which bugs `/code-review` missed and why, ask Claude. The results are saved next to your test set, so you can ask about earlier runs too.

To label important comments on healthy pull requests as real bugs, ask Claude to list them. If noise drops after a `REVIEW.md` change, ask Claude which comments disappeared. Some may have been real bugs.

### Grow a test set

Before you test a `REVIEW.md` rule, have Claude add more pull requests to your test set. Aim for at least 20 that introduced a bug, and as many healthy ones, so that your scores are steady enough to compare.

After you fix another bug, run `/eval-builder` again and have Claude add the pull request that introduced it.

### Tune `REVIEW.md`

Once your test set has 20 pull requests that introduced a bug, the eval keeps about a third of it as a final check. You see only total scores for that third, so you can tell whether a rule also works on bugs you didn't write it for.

Test each `REVIEW.md` rule before you merge it:

1. To keep your runs comparable, [disable auto-updates](https://code.claude.com/docs/en/setup.md#disable-auto-updates), and keep the same model and test set.
2. To see how much scores vary between identical runs, run the eval twice before you change `REVIEW.md`.
3. Add a rule to the `REVIEW.md` at your repository root, or ask Claude to suggest one. Create the file if you don't have one.
4. Run the eval again. Claude shows whether the scores changed by `more than chance`, and recommends whether to keep the rule.
5. To make [`/code-review` follow the rule](https://code.claude.com/docs/en/code-review-local#what-the-review-reads-and-edits), merge `REVIEW.md` into your default branch. The managed Code Review service [reads the same file](https://code.claude.com/docs/en/code-review-customize.md#which-branch-review-md-is-read-from), so its reviews can change too.

## Use `/eval-builder` to test an Approvals classifier

To check a [custom classifier's](https://code.claude.com/docs/en/approvals-classifiers.md) answers before you merge it, run `/eval-builder classifier` followed by the classifier's name at the Claude Code prompt in your terminal. Along with the [requirements for `/eval-builder`](#requirements), the classifier's [`outputs`](https://code.claude.com/docs/en/approvals-classifiers#outputs) key has to use `criteria` or `ordinal` types.

This example tests a classifier named `change_risk`:

```text theme={null}
/eval-builder classifier change_risk
```

Claude helps you pick past pull requests, and you say which answer the classifier should give for each one.

The eval then runs the classifier on them and shows how many answers were right, as in this shortened summary:

```text theme={null}
Right       5 of 6 answers (83%), each by more than half of its case's 3 reviews
Wrong       pr-2092 (high, expected risk = low)
```

To fix a wrong answer, change the classifier's files in your working tree and run the eval again. Classifier evals also [count toward your usage](#run-an-eval).

## Related resources

* [Review locally with `/code-review`](https://code.claude.com/docs/en/code-review-local): run the review that `/eval-builder` tests
* [Customize Code Review](https://code.claude.com/docs/en/code-review-customize.md): write the `REVIEW.md` rules you test
* [Approvals classifiers](https://code.claude.com/docs/en/approvals-classifiers.md): write the custom classifier you test
