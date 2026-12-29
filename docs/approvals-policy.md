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

# Claude Approvals policy file reference

> Reference for the Claude Approvals policy file, `.claude/approvals.yml`: its keys, how rules combine, how approvals count, and an example policy.

A policy file, `.claude/approvals.yml`, tells [Claude Approvals](https://code.claude.com/docs/en/approvals.md) who has to approve a pull request and when Claude may approve it.

> [!NOTE]
>
> To find out what the title of the **Claude Approvals** check on your pull request means, see [Work with Claude Approvals on a pull request](https://code.claude.com/docs/en/approvals-pull-requests.md).

## How a policy file works

A policy file is a list of rules. Each rule names the files that it's about, in `paths`, and says what a pull request that changes them needs:

* **`seats`**: how many people have to approve
* **`claude`**: whether Claude `approves`, `comments`, or `blocks`
* **`override`**: another verdict, which replaces the rule's own while its `if` is true

This policy file is the one that [Set up Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md#let-claude-approve-when-code-review-passes) starts from. It asks for two people to approve a change, or one person when Claude's review passes. In both cases, the pull request's author can count as one person:

```yaml theme={null}
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people. When Claude's review passes, one is enough and Claude approves."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    override:
      - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
  - purpose: "A change in a .claude folder takes two people."
    paths: ["**/.claude/**"]
    nested: inherit
    verdict: { claude: comments, seats: 2 }
```

Each line of that file does one job:

| Line | What it does |
| :- | :- |
| [`mode: observe`](#top-level-keys) | The **Claude Approvals** check shows what the rules would decide. Delete the line to enforce them |
| `purpose` | Says why the rule exists |
| [`paths: ["**"]`](#paths) | The first rule matches every file |
| [`verdict`](#verdict) | Two people have to approve, and [the author can count as one](#whether-a-pull-request’s-author-counts). Claude comments and doesn't approve |
| [`override`](#override) | While [`claude/code_review`](https://code.claude.com/docs/en/approvals-classifiers#classifiers-anthropic-provides) reads `pass`, one person, who can be the author, is enough and Claude can approve |
| `paths: ["**/.claude/**"]` | The second rule matches the files under any `.claude/` directory, which include the policy file |
| [`nested: inherit`](#policy-files-in-subdirectories) | Once you enforce the policy, keeps the second rule in force in subdirectories that have their own policy file |

A file under `.claude/` matches both rules. Approvals [takes the strictest of the verdicts that apply](#how-rules-combine-into-one-verdict), so once you enforce the policy, a change to that file needs two people, because the second rule has no `override`.

## Where to put a policy file

Save the policy file as `.claude/approvals.yml` in your repository's root, and merge it into the default branch. Approvals reads policy files from the default branch, so the file's rules apply once it's merged.

You can also name the file `.claude/approvals.yaml`, which Approvals reads where the `.yml` file is absent.

### When a change to a policy file takes effect

While a change to a policy file is in an open pull request, Approvals can check the changed file for errors, and applies none of its rules. The rules on the default branch decide for that pull request.

Once the change merges, new pull requests get the new rules, and open ones get them from their next evaluation. Approvals can read the earlier copy for a few minutes more. To evaluate an open pull request now, comment [`@claude approvals rerun`](https://code.claude.com/docs/en/approvals-pull-requests#comment-commands-for-approvals).

### Policy files in subdirectories

To give a directory its own rules beside the root policy file, add a `.claude/approvals.yml` inside it, such as `services/billing/.claude/approvals.yml`.

For each changed file, Approvals walks up from that file's directory. The deciding policy file is the first enforcing one that covers the changed file and contains a rule with a `verdict` key that [applies](#how-rules-combine-into-one-verdict) to that file.

* **The nearest policy file decides**: it can ask for less than the root policy file. Above it, rules marked `nested: inherit` still count. A parent policy file can [bypass it](#how-rules-combine-into-one-verdict) with `nested: bypass`.
* **`paths` start at the directory**: in `services/billing/.claude/approvals.yml`, write `api/**` to match the files under `services/billing/api/`
* **`locals` reach down**: in a policy file, you can use the locals of the policy files above it
* **Each policy file has its own `mode`**: while the root policy file observes, none of its rules count under a directory's enforcing policy file, the `nested: inherit` rules included
* **Some custom classifiers go only under `advisory`**: that's a classifier whose [`tools`](https://code.claude.com/docs/en/approvals-classifiers#tools) list `reviewers` or `labels`, or that has an [input](https://code.claude.com/docs/en/approvals-classifiers.md#inputs) with no `merge`. List it in an enforced rule with no `if`. If a rule reads its result, the check on pull requests under a directory's policy file can read **Cannot evaluate: classifier outside advisory**

## Policy file syntax

Follow this syntax in every part of a policy file:

* **Keys and fixed values**: write keys, and fixed values such as `observe` and `approves`, in lower case. Approvals refuses a file that has an unknown key
* **Purposes, patterns, and conditions**: put double quotes around every purpose, `paths` pattern, and condition
* **`!` items**: put double quotes around each `"!"` item outside a condition, and single quotes around one inside a condition. Approvals refuses a file that has an unquoted `!` item
* **YAML**: keep the file to one YAML document, or Approvals refuses the file. Anchors, aliases, and `!!` tags get at least a warning

## Top-level keys

Write these keys at the top level of the file:

| Key | Required | Values | Default | Description |
| :- | :- | :- | :- | :- |
| `version` | Yes | `1` | | The schema version, as a bare number |
| `rules` | Yes | List of [rules](#rule-keys) | | Rule order doesn't matter |
| `mode` | No | `enforce`, `observe` | `enforce` | `observe` shows what the rules would decide and holds for every rule in the file. For the checks that still aren't neutral, and for pull requests into other branches, see [Approvals in observe mode](https://code.claude.com/docs/en/approvals-pull-requests.md#approvals-in-observe-mode) |
| `nested` | No | `overwrite`, `inherit`, [`bypass`](#organization-rules-and-repository-rules) | `overwrite` | The default for this file's rules. See [Policy files in subdirectories](#policy-files-in-subdirectories) |
| `run` | No | `sequential`, `parallel` | `sequential` | The default for this file's rules. See [When a classifier runs](https://code.claude.com/docs/en/approvals-classifiers.md#when-a-classifier-runs) |
| `locals` | No | Map of names to values | | Values to reuse. See [`locals` and `use`](#locals-and-use) |

## Rule keys

To add a rule to your policy file, give the rule the `purpose` and `paths` keys, and at least one of the `verdict`, `advisory`, and `findings` keys.

You can write these keys on a rule:

| Key | Type | Default | Description |
| :- | :- | :- | :- |
| `purpose` | One line of text | Required | Why the rule exists |
| [`paths`](#paths) | List of patterns | Required | The changed files that the rule matches |
| [`verdict`](#verdict) | Map | | What Claude does and who has to approve |
| [`if`](#if) | Condition | `true` | The rule applies only while the condition is true |
| [`override`](#override) | List | | Other verdicts, each under a condition |
| [`advisory`](#advisory) | List of classifiers | | Classifiers that run and decide nothing |
| [`reuse`](#reuse) | Condition or map | | Which earlier [approvals](#earlier-approvals-after-a-new-push) and [classifier answers](https://code.claude.com/docs/en/approvals-classifiers.md#when-a-classifier-runs) still count after a push that changes the diff |
| [`findings`](#findings) | Map | No list | Who may close a classifier's finding |
| [`use`](#locals-and-use) | List of `"@name"` | | Locals whose keys are copied into the rule |
| `mode` | `enforce`, `observe` | The file's | Only an enforced rule [applies to or covers](#how-rules-combine-into-one-verdict) a file |
| `nested` | `overwrite`, `inherit`, `bypass` | The file's | `inherit` keeps the rule in force under the policy files below. On a rule with a `verdict`, [`bypass`](#organization-rules-and-repository-rules) applies the rule in place of their rules and this file's `overwrite` rules |
| `run` | `sequential`, `parallel` | The file's | Whether the rule's own classifiers start in turn or together |

### `paths`

Write each pattern as a path from the directory that holds the `.claude` folder. A moved file counts at its old path and its new one.

| Pattern | Matches |
| :- | :- |
| `*` | Any characters within one folder |
| `**` | Any number of folders, dot folders too. It has to be a whole segment, as in `**/*.go` |
| `{a,b}`, `[ab]`, `?` | Alternatives, one character of a set, and any one character |
| `infra/**` | Every file in the folder. A bare `infra` matches no file in it, and `infra/` is refused |
| `*.md` | Markdown files beside the policy file's `.claude` folder. For any depth, write `**/*.md` |
| `"!docs/**"` | Takes the files out of this rule only. A rule needs at least one pattern with no `!` |

### `if`

Write a condition as `true`, `false`, or one double-quoted string with a fact's or a classifier's name on the left, such as `"pr/files_changed > 50"`.

* **Operators**: `=`, `!=`, `<`, `<=`, `>`, `>=`
* **Joining**: `AND` and `OR` in capitals. Use parentheses to mix the two.
* **Lists**: write `ANY` or `ALL` before `pr/authors` and `pr/approved_by`. Where the condition leads to a lighter verdict, use `ALL`: with `ANY`, one listed author relaxes the rule for everyone else's commits. Where it leads to a stricter one, use `ANY`: with `ALL`, one unlisted author switches it off. To test for an empty list, write neither, as in `"pr/approved_by = empty"`.
* **Quotes**: single quotes around a login, a branch pattern, or a whole `!` item in a [list of people](#people-lists), as in `"ANY pr/authors = [humans, '!acme/interns']"`. No quotes around a team, a `bot:` name, or a fact without a `!`, as in `"ALL pr/authors = ['ana-acme', acme/payments]"`
* **Classifiers**: `claude/code_review = pass`, `repo/change_risk <= medium`, and the other forms under [Read a classifier's answer from a rule](https://code.claude.com/docs/en/approvals-classifiers.md#read-a-classifier’s-answer-from-a-rule)

A fact comes from the pull request or its repository:

| Fact | Example | Holds |
| :- | :- | :- |
| `pr/files_changed`, `pr/files_added`, `pr/files_removed` | `"pr/files_changed > 50"` | Counts over the whole pull request |
| `pr/diff_lines` | `"pr/diff_lines <= 20"` | Changed lines in the whole pull request. One binary file, such as an image, can put the count above any number that you set |
| `rule/files_changed`, `rule/files_added`, `rule/files_removed` | `"rule/files_changed = pr/files_changed"` | Counts among the files that this rule's `paths` match |
| `pr/authors` | `"ALL pr/authors = bot:dependabot"` | The [known authors](#whether-a-pull-request’s-author-counts): accounts that wrote or pushed a commit, and the account that opened the pull request. For commits from cloud sessions, see [People lists](#people-lists) |
| `pr/opened_by` | `"pr/opened_by = acme/release"` | The account that opened the pull request. After someone else pushes to a bot's pull request, an override on `pr/opened_by = bot:dependabot` stops lowering what the rule asks for |
| `pr/approved_by` | `"ANY pr/approved_by = acme/security"` | Accounts with write access that approved the current diff, except authors and Claude. A bot counts only if the [people list](#people-lists) on the right of the condition includes it. Also takes `= empty` and `!= empty`, with no `ANY` or `ALL` |
| `pr/base` | `"pr/base = 'release/**'"` | The branch that the pull request targets |
| `settings/repo_visibility` | `"settings/repo_visibility = public"` | The repository's visibility: `public`, `internal`, or `private`. |

If you give a rule an `if` key, add a second rule for the same files, with a `verdict` key and no `if` key. The second rule still [applies](#how-rules-combine-into-one-verdict) when the condition is false.

In this example, a pull request that changes more than 50 files takes two people, and a smaller one takes one:

```yaml theme={null}
# in .claude/approvals.yml, under rules
  - purpose: "A large change takes two people."
    paths: ["src/**"]
    if: "pr/files_changed > 50"
    verdict: { claude: comments, seats: 2 }
  - purpose: "Every change takes one person."
    paths: ["src/**"]
    verdict: { claude: comments, seats: 1 }
```

### `verdict`

A `verdict` says what Claude does and who has to approve. In a rule's `verdict`, write `claude`, and write `seats` unless `claude` is `blocks`.

| Field | Values | Description |
| :- | :- | :- |
| `claude` | `approves`, `comments`, `blocks` | `approves`: Claude can post an approving review once the **Claude Approvals** check passes, if [every rule that applies says so and every changed file is covered](#how-rules-combine-into-one-verdict). `comments`: Claude withholds its approval. `blocks`: the check fails |
| `seats` | `0` to `16`, or a list of up to eight sets | How many [accounts](#how-people’s-approvals-are-counted) the rule requires. The author [can be one of them](#whether-a-pull-request’s-author-counts). A number `N` is short for `[{ count: N, from: humans }]`. Refused with `claude: blocks` |
| `max_age` | A whole number and `s`, `m`, `h`, or `d`, from `1m` to `83d` | How long an evaluation's results count. After that, the check fails with the title **Results are older than the policy allows** |

Give each set in `seats` a `count`, from `1` to `16`, and a `from`, which is a [people list](#people-lists). Every set has to be filled, and one person can fill a seat in several sets.

### People lists

A people list names accounts. Write one as a set's `from` under [`seats`](#verdict), or under [`findings`](#findings), as one item or as a list in brackets. Only accounts with write access to the repository count.

| Item | Means |
| :- | :- |
| `humans` | Every person, authors included. A machine user, which is a user account that a script or an agent drives, counts as a person. The `claude` user account, which Claude's cloud sessions commit as, doesn't |
| `bots` | Every bot and GitHub App, Claude's apps and `github-actions` included |
| `everyone` | `humans` and `bots` together. Write it alone, with no brackets |
| `nobody` | Nobody. Write it alone, under `findings` only |
| `ana-acme` | One login. In a condition, put it in single quotes |
| `acme/payments` | A team of the repository's GitHub organization |
| `bot:dependabot` | One bot, with no `[bot]` suffix. `bot:claude` means Claude's apps |
| `pr/authors`, `pr/opened_by` | The accounts that the fact holds |
| `"!pr/authors"` | Takes accounts away. Quote it, with single quotes in a condition, and put it beside an item with no `!` |

If a set's `from` list includes Claude, for example through `bots`, `everyone`, or `bot:claude`, and every applicable verdict says `approves`, Approvals can count Claude toward that set. The **Claude Approvals** check can then pass without human review.

In a [condition](#if) on `pr/authors`, `bot:claude` can match Claude's apps. On github.com, it can also match commits that a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) made and signed. With `ALL`, the list also has to include every other account in `pr/authors`, such as the person who opened the pull request. The condition then matches pull requests that those accounts wrote without Claude too.

> [!WARNING]
>
> Anyone with write access can have a cloud session commit code of their choice, and that commit can match `bot:claude`. Approvals can't tell whose cloud session made a commit.

### `override`

An override changes its rule's verdict while the override's own `if` is true. Approvals reads the `override` list from the top, and the first true override applies.

| Key | Required | Description |
| :- | :- | :- |
| `if` | Yes | A [condition](#if) |
| `verdict` | At least one of these three | Each field that it writes replaces the rule's. `seats` is replaced as a whole |
| `reuse`, `findings` | At least one of these three | Replaces the rule's whole value |
| `purpose`, `use` | No | As on a rule. Here `use` can copy `verdict` and `findings` |

When an override's `if` reads a classifier, the **Claude Approvals** check normally waits for the classifier's run:

* **The run is still going**: the check stays in progress. It can finish early when the approvals already meet every verdict that the rule could still pick, unless the classifier's `tools` list [`reviewers`](https://code.claude.com/docs/en/approvals-classifiers#reviewers). With a policy file in a subdirectory, [list such a classifier only under `advisory`](#policy-files-in-subdirectories)
* **You [reran one classifier](https://code.claude.com/docs/en/approvals-pull-requests.md#rerun-one-classifier)**: its earlier answer can count until the new one arrives
* **The run ended with no answer**: reading stops at that override, and the rule's own `verdict` applies. Put the strict verdict on the rule for this reason.
* **You want to catch a missing answer**: put an override on `= error` or `= incomplete` above the ones that read the answer

> [!WARNING]
>
> A pull request's author can force a classifier's result to `error` or `incomplete`, even after an answer such as `fail`.

In a rule's own `if`, a comparison with no answer fails the check, whoever approves, unless another part of the condition settles it.

### `advisory`

To run classifiers without making a rule depend on their answers, list their names or calls under `advisory`, such as `[claude/code_review, repo/change_risk]`.

To keep Code Review's automatic reviews, list `claude/code_review` under `advisory`, or read it in an `if`, in a rule that matches the files you want reviewed. If a rule that names a classifier has an `if` or is in observe mode, give the rule a `verdict`.

You can be billed for the classifiers that you list under `advisory`:

* **A `repo/` classifier**: each [run](https://code.claude.com/docs/en/approvals-classifiers.md#when-a-classifier-runs) is billed
* **`claude/code_review`**: you can be [billed for a review at each push](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs), even where Code Review is off or [set to review less often](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run)

To let Approvals reuse a classifier's earlier review or answer after a push, write a condition for that classifier under [`reuse`](#reuse) in an enforced rule. Some pushes can still get a new, billed review.

### `reuse`

`reuse` says which earlier approvals and classifier answers continue to count after a push that changes the diff, under a condition that usually reads [`claude/diff`](https://code.claude.com/docs/en/approvals-classifiers#classifiers-anthropic-provides).

When `claude/diff`'s answer is at most `same_intent` and Claude's review of the new commit passes, this example can keep people's approvals:

```yaml theme={null}
# in .claude/approvals.yml, on a rule
    reuse:
      seats: "claude/diff <= same_intent AND claude/code_review = pass"
```

Write `reuse` in one of these forms:

| Form | Can keep |
| :- | :- |
| `seats: <condition>` | People's approvals |
| `<classifier>: <condition>` | That classifier's earlier answer |
| `reuse: <condition>` | People's approvals, and earlier answers from the classifiers that the rule reads or lists under `advisory` |
| `false` | Nothing, once a push changes one of the rule's files, except [what can still count after a push](#what-can-still-count-after-a-push) |

To remove the rule's `reuse` value in an override, write `reuse: unset`.

Before you rely on `reuse`, check these cases:

* **Every rule that matches the files**: write `reuse` on each of them
* **When `claude/diff` gives no answer**: a condition that reads it keeps nothing
* **After a dismissal or a force-push**: if the rules on the changed files use the example, an approval stops counting when GitHub dismisses it at a push. It also stops counting after a force-push that changes the diff and replaces the approved commit, as a rebase, amend, or squash does. You can keep those approvals with a `seats` condition whose only classifier is `claude/diff`, such as `"claude/diff <= same_intent"`.
* **Protected files**: if your `reuse` key keeps approvals, a pull request's author can get an approval, then edit a [protected file](#protected-files) and merge that edit without human review. To stop the earlier approval from counting, [add a rule for that file](#stop-reusing-approvals-after-a-protected-file-changes).
* **Earlier authors count too**: if your `reuse` key keeps approvals, authors who [counted without approving](#whether-a-pull-request’s-author-counts) at an earlier commit can continue to count. Two such authors can meet `seats: 2` without anyone approving. To prevent that, exclude authors in the rule's verdict and overrides, as in `seats: [{ count: 2, from: [humans, "!pr/authors"] }]`.
* **Pushes to other files**: once a policy file has a `reuse` key, a person's approval can still count after a push that changes only files where it couldn't count. Files whose rules name only other approvers are one example.

#### What can still count after a push

Even if your policy file omits the `reuse` key or sets it to `false`, some approvals and answers can still count after a push, including:

* Earlier approvals and answers, if the push changes only files that no rule [matches](#how-rules-combine-into-one-verdict)
* An [approval](#earlier-approvals-after-a-new-push), a Code Review pass, or a `repo/` or `org/` classifier's answer, if the diff returns to the version that it was given on

### `findings`

A classifier can report findings as review threads, and a condition can read their severity as `.severity`. Use `findings` to say who may close a finding, by resolving its thread or with [`@claude approvals resolve`](https://code.claude.com/docs/en/approvals-pull-requests#comment-commands-for-approvals).

Until a rule's `findings` lists who may close findings, a person's resolve alone doesn't lower `.severity`. A classifier needs no list to close its own finding, as Code Review can when a later review finds it fixed.

This example lets the `acme/leads` team close Code Review's findings, excluding the pull request's authors:

```yaml theme={null}
# in .claude/approvals.yml, on a rule with no if, beside verdict
    findings:
      resolution:
        claude/code_review: [acme/leads, "!pr/authors"]
```

Under `findings`, write `resolution` with one of these values:

| Value | Meaning |
| :- | :- |
| A [people list](#people-lists) | One list for every classifier's findings. `resolution: humans` lets people with write access close them, the author included |
| A map of classifier names to lists | A list for each classifier |
| A list of sets, each `{ if, from }` | Each set's `if` condition can read `finding/severity`, as in `{ if: "finding/severity >= high", from: acme/leads }`. When your conditions read only `finding/severity`, the first set whose condition is true decides. End with a set that omits the `if` key |
| `nobody` | A person's resolve alone leaves the finding open. A classifier can close its own findings |

To let people close findings, put a list on a rule that has no `if` and covers the finding's file. Put that rule in the [policy file that decides](#policy-files-in-subdirectories) for the file. For a resolve alone to count, every list that applies to that file has to admit the person who resolves.

A failed `claude/code_review` is one answer for the whole pull request. Check every changed file under a rule that compares that answer, as in `claude/code_review = pass`:

* **Every file's lists admit the person who resolves**: once every Important finding of the review is closed, it can read `pass`, with no new review
* **One file's lists don't admit the person who resolves, or that file has `nobody` or no list**: that person's resolve leaves the review `fail`. Write a list for that file that admits the person.

Closing a finding changes no code, so people can lower `.severity` and pass a failed review with nothing fixed. Keep the lists short.

### `locals` and `use`

To reuse a value, name it under `locals` at the top of the policy file. Then write `"@name"` where the value belongs, or copy a whole map into a rule with `use`.

In this example, `payments_owner` names one set of people, and `strict` names a whole verdict that the first rule copies with `use`:

```yaml theme={null}
# .claude/approvals.yml
version: 1
locals:
  payments_owner: { count: 1, from: [acme/payments, "!pr/authors"] }
  strict:
    verdict: { claude: comments, seats: [{ count: 2, from: humans }, "@payments_owner"] }
rules:
  - purpose: "The payments API takes two people, one of them a payments owner."
    paths: ["services/payments/api/**"]
    use: ["@strict"]
  - purpose: "Everything else takes two people."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
```

Check what a local can hold and where you can use it:

* **What a local holds**: text, a number, `true` or `false`, a list, or one map
* **As a whole value**: write `"@name"` as the value of `paths`, a people list, `seats`, `verdict`, or `override`
* **As a list item**: write `"@name"` as one item of `paths`, a people list, or `seats`
* **Inside a condition**: write the name unquoted, as in `"pr/files_changed > @many"`

The `use` key follows these rules:

* **Keys it copies**: `verdict`, `override`, `if`, `paths`, `reuse`, `advisory`, and `findings`
* **Values you set on the rule**: replace the copied ones key by key inside `verdict`, `findings`, and a `reuse` map, and as a whole for any other key

## How rules combine into one verdict

Approvals takes the strictest of the verdicts that apply: `blocks` outranks `comments`, which outranks `approves`, and every rule's seats have to be filled. Which verdicts apply turns on whether a rule matches, applies to, or covers a changed file:

* **Matches**: a rule matches a changed file when its `paths` include the file and no `"!"` item takes it out
* **Applies**: a rule applies to a changed file when it matches, its [`mode`](#rule-keys) is `enforce`, and its `if` is true or absent
* **Covers**: a rule covers a changed file when it matches, its `mode` is `enforce`, and it has a `verdict`, whatever its `if` says, unless the `if` excludes the repository's visibility

Approvals picks a policy file, then rules, then verdicts:

1. **The policy file**: for each changed file, the [nearest enforcing one](#policy-files-in-subdirectories) that covers it and contains a rule with a `verdict` key that applies.
2. **The rules**: the ones that apply to each changed file, in that policy file or marked `nested: inherit` in a policy file higher up. If a [`nested: bypass`](#rule-keys) rule with a `verdict` applies, it bypasses the `overwrite` rules in that rule's policy file and all rules in the policy files below it.
3. **Each rule's verdict**: its own, or its first true [`override`](#override).
4. **One verdict for the pull request**: the strictest across all changed files. One person can fill a seat in several rules, and the shortest `max_age` applies.

Under an enforced policy, these cases end another way:

| Case | What happens |
| :- | :- |
| No rule covers a changed file | Approvals sets requirements for the covered files only, but can still require one person for a [protected file](#protected-files) |
| No rule covers any changed file | Normally no check appears. If GitHub requires the check on the default branch, it normally ends neutral, with the title **Nothing ran, not blocking: no file is covered**. GitHub counts that as passing |
| The `if` condition is false in every rule that covers a changed file, and the file isn't [protected](#who-has-to-approve-a-change-to-a-protected-file) | The check fails, with a title such as **No rule applies to "src/app.go"** |
| A file moves between a path that rules cover and one that they don't | Claude comments that Approvals did not run. If GitHub requires the check, you need permission to bypass that requirement to merge |

To avoid these, cover every path with root rules that have no `if`, as the first rule of the [starter policy](#how-a-policy-file-works) does.

## How people's approvals are counted

An approval can count when an account with write access gives it in a GitHub review or an [`@claude approve`](https://code.claude.com/docs/en/approvals-pull-requests#comment-commands-for-approvals) comment. It has to be on the latest commit, or on an earlier one that [still counts](#earlier-approvals-after-a-new-push).

### Whether a pull request's author counts

On a pull request that a person with write access opened, the author can fill one seat without approving, in a set that admits them. Except on [a fork's or an outside contributor's pull request](https://code.claude.com/docs/en/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors), the author alone can meet `seats: 1`. `seats: 2` can be the author and one more person.

* **Who holds the author's seat**: at the commit that the pull request was opened with, the person who opened it. After a later push, normally the person who both wrote and pushed the latest commit.
* **Later pushes from cloud sessions**: on a pull request that you opened, you can keep the author's seat unless the pull request changes a [protected file](#protected-files). The [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) has to make and sign the latest commit, and push it with your github.com account.
* **When nobody holds the seat**: for example, after a push of a commit that one person wrote and another pushed. The **Claude Approvals** check's summary gives the reason, and if you opened the pull request, you can then comment [`@claude approve`](https://code.claude.com/docs/en/approvals-pull-requests#comment-commands-for-approvals).
* **To exclude authors**: write `seats: [{ count: 1, from: [humans, "!pr/authors"] }]`. In a set of named people, name at least one more than `count`, or an author's own pull request can wait.
* **What `"!pr/authors"` goes by**: the known authors, meaning the accounts that GitHub names as having written or pushed a commit or opened the pull request. It doesn't read `Co-authored-by` lines, and an agent's commits under another account don't make a person an author. On a [fork's pull request](https://code.claude.com/docs/en/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors), Approvals can miss who pushed.
* **Bots**: a bot fills the seat only in a set that admits it, on a pull request that it opened and whose latest commit it pushed
* **Machine users**: an agent that works under a user account other than `claude` holds the seat as a person does, and can be the one person that a [protected file](#protected-files) needs. To keep it out, take its login out of the rule's set with `"!"`, as in `[humans, "!acme-ci"]`. For protected files, put that set in a rule whose `paths` name them, marked `nested: inherit`.

### Earlier approvals after a new push

After a push, an earlier approval counts or stops counting by what the push changed:

* **The diff's text matches the approved version**: an earlier approval that GitHub hasn't dismissed can count
* **The diff's text changes**: earlier approvals normally stop counting. Where the policy writes [`reuse`](#reuse), some can continue to count

Approvals normally [asks GitHub to dismiss](https://code.claude.com/docs/en/approvals-github-rules.md#required-reviews-and-codeowners) Claude's own approval when it evaluates the push, and Claude approves the new commit only if the **Claude Approvals** check passes again.

## Protected files

A protected file is Approvals' term for a file that controls how pull requests are reviewed, such as the policy file itself. An edit to one can weaken the review of later pull requests.

Where a rule covers a changed file, Approvals normally [asks for a person](#who-has-to-approve-a-change-to-a-protected-file) on a change to a protected file. The list of protected files is built in:

* **Policy and classifier files**: every policy file, and everything under `.claude/classifiers/`
* **Review instructions**: `REVIEW.md` at the repository's root
* **Git files**: `.gitmodules`, `.gitattributes`, symlinks, and submodule pointers
* **Code owners**: any file named `CODEOWNERS`

Don't rely on other files being protected. Write a rule for the ones that matter to you, such as the `.github` folder, `CLAUDE.md`, `AGENTS.md`, `.mcp.json`, and the rest of the `.claude` folder.

### Who has to approve a change to a protected file

The person that Approvals asks for can be the pull request's author:

| Pull request | Who has to approve |
| :- | :- |
| A rule covers a changed file | Normally at least one person with write access. That person can be the pull request's author, and isn't a bot |
| No rule covers any changed file | Can need one person, who can be the author, or nobody |
| It changes a policy or classifier file in [observe mode](https://code.claude.com/docs/en/approvals-pull-requests.md#approvals-in-observe-mode) | Can need one person, who can be the author |

### Stop reusing approvals after a protected file changes

If your policy [reuses approvals](#reuse), an approval can still count after a push adds a change to a protected file. To stop that approval from counting, add a rule for the protected file to your root policy file. Omit the `reuse` key from that rule only.

In this example, `nested: inherit` keeps the rule in force under [policy files in subdirectories](#policy-files-in-subdirectories):

```yaml theme={null}
# in .claude/approvals.yml, under rules
  - purpose: "Earlier approvals stop counting when a push adds a change to these files."
    paths: ["**/.claude/**", "REVIEW.md", "**/CODEOWNERS", "**/.gitmodules", "**/.gitattributes"]
    nested: inherit
    verdict: { claude: comments, seats: 1 }
```

Because you set `claude: comments`, Claude also [withholds its approval](#when-claude-approves-a-change-to-a-protected-file) from every pull request that changes one of those files. The author alone can meet `seats: 1` unless you [exclude authors](#whether-a-pull-request’s-author-counts) in this rule.

> [!WARNING]
>
> If you have an [organization policy](#organization-policy), add the rule to that policy instead, with `nested: inherit` and `org:` patterns such as `"org:*/REVIEW.md"`. If you add the rule to a repository's policy file, it [can replace a stricter organization rule](#organization-rules-and-repository-rules).

The rule works once you [enforce the policy](https://code.claude.com/docs/en/approvals-setup.md#enforce-your-policy-and-require-claude-approvals) that contains it.

### When Claude approves a change to a protected file

Claude approves a pull request that changes a protected file only if a rule applies to that file and every rule that applies says `approves`. A rule on `"**"` can count. Claude doesn't approve a pull request that changes a `.gitattributes` file, a symlink, or a submodule pointer, whatever the rules say.

## Organization policy

To apply the same rules across your GitHub organization, put them in an organization policy, a policy file that you keep in one config repository:

1. Create a repository named `claude-config`, and install the [Claude GitHub App](https://code.claude.com/docs/en/approvals-setup.md#prerequisites) on all of your organization's repositories. The rules apply only in repositories that have the App installed.

2. Protect the default branch of `claude-config`. Anyone who can push there can change the rules for your other repositories.

3. In `claude-config`, write your rules in `.claude/approvals.yml`. Start each `paths` pattern with `org:` and a repository name or wildcard, as in `"org:*/src/**"`, or `"!org:*/docs/**"` to exclude files.

   If an organization rule uses Code Review or a custom classifier, [you can be billed for runs](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs) in every repository that the rule matches, even in observe mode.

4. If the rules use a custom classifier, [save it in `claude-config`](#share-locals-and-classifiers-across-repositories). The organization policy can reference it as `repo/<name>`. Your other repositories reference it as `org/<name>`.

5. Merge `.claude/approvals.yml` into the default branch of `claude-config`. Organization policies are on by default, so if the file is invalid, the **Claude Approvals** check fails in your other repositories too, even in observe mode.

These patterns show how to match repositories and their files:

| Pattern | Matches |
| :- | :- |
| `"org:**"` | Every file of every repository |
| `"org:web-*/src/**"` | The top-level `src` folder of repositories whose names start with `web-` |
| `"org:**/.claude/**"` | A `.claude` folder at any depth, in every repository |
| `"!org:sandbox/**"` | Excludes the `sandbox` repository from this rule |
| `"src/**"` | The `src` folder of the config repository alone |

This example asks for two people by default, and for someone from `acme/security` on a change to `REVIEW.md` or under `.claude/`:

```yaml theme={null}
# .claude/approvals.yml, in claude-config
version: 1
mode: observe  # Remove this line to begin enforcement
rules:
  - purpose: "By default, a change takes two people."
    paths: ["org:**", "!org:sandbox/**"]
    verdict: { claude: comments, seats: 2 }
  - purpose: "A change to the review rules takes someone from security."
    paths: ["org:**/.claude/**", "org:**/REVIEW.md", "!org:sandbox/**"]
    nested: inherit
    verdict: { claude: comments, seats: [{ count: 1, from: [acme/security, "!pr/authors"] }] }
```

After you merge `.claude/approvals.yml`, test the rules and then enforce them:

1. In a repository with no policy file, open a pull request that changes a file the rules match, and look for the **Claude Approvals** check.
2. In `claude-config`, delete the `mode: observe` line if the file has one.
3. [Require the check](https://code.claude.com/docs/en/approvals-setup.md#enforce-your-policy-and-require-claude-approvals) in each repository that the rules match.

### Organization rules and repository rules

The organization policy is the parent of each repository's root policy file, so `nested` works as it does in [any parent policy file](#policy-files-in-subdirectories).

To choose which rules win, set `nested` on the organization's rule:

| `nested` | Result |
| :- | :- |
| `overwrite`, the default | If a repository's own rule with a `verdict` applies to a file, Approvals uses that rule, stricter or looser, in place of the organization's rule |
| `inherit` | A pull request has to meet both the organization's rule and the repository's rules |
| `bypass` | If the organization's rule has a `verdict` and applies to a file, it bypasses the repository's rules for that file, including stricter ones and ones marked `inherit`. It also bypasses the organization's `overwrite` rules |

### Share locals and classifiers across repositories

To use a local or a classifier in several repositories' policy files, merge it into the config repository first:

* **[Locals](#locals-and-use)**: define the local in the organization's policy file, then write `"@name"` in a repository's policy file
* **[Custom classifiers](https://code.claude.com/docs/en/approvals-classifiers.md#add-a-custom-classifier)**: save the classifier in the config repository's `.claude/classifiers/<name>/` folder, then write `org/<name>` in another repository's policy file

Before you delete a shared local or classifier, remove references to it, or Approvals refuses those policy files.

### Change or turn off an organization policy

To use another config repository or stop applying the organization's rules, follow these steps:

1. In your repositories' policy files, remove each `"@name"` and `org/<name>` reference to the current config repository, unless you're moving to one that defines the same name.
2. In each repository that will be left with no rules, [check how GitHub treats stale approvals and stop requiring the **Claude Approvals** check](https://code.claude.com/docs/en/approvals-setup.md#turn-off-approvals).
3. With an [Owner role](https://code.claude.com/docs/en/server-managed-settings.md#access-control) or the [Claude Ship Admin permission](https://code.claude.com/docs/en/claude-ship.md#delegate-claude-ship-administration), go to [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) and click **Edit** on the GitHub organization's row. Turn off **Organization policy**, or have an Owner pick another **Config repository**.
4. In each repository left with no rules, dismiss Claude's approving reviews on open pull requests.

While the **Organization policy** switch is off, a **Claude Approvals** check that's required on the default branch normally ends neutral in a repository that has no policy file. GitHub counts that as passing.

The organization's rules also stop applying if you delete its policy file or remove the Claude GitHub App from the config repository. Complete steps 1 and 2 before you do either, and step 4 afterward.

### Name people on more than one GitHub host

To name people in a policy file shared across GitHub hosts, list each login and team once per host. Prefix the name with `github:` for github.com, or with the hostname for another host, as in `[github:acme/security, acme.ghe.com:corp/security]`. For bots other than `bot:claude` and `bot:github-actions`, put the host first, as in `github:bot:renovate`. On a single host, write names with no prefix.

## Policy file size and count limits

Keep each file within these limits, or Approvals refuses it:

| What | Limit |
| :- | :- |
| One policy file | 448 KiB |
| Rules in a file | 512 |
| Locals in a file | 512 |
| Patterns in a rule, not counting `"!"` items | 256 |
| Overrides | 16 in a rule, 128 in a file |
| Entries in any list | 1,024 |
| `purpose` | 1,000 characters |
| A condition | 4,096 characters, eight levels of parentheses |
| `seats` as a number, or a set's `count` | 16 |
| Sets in one `seats` | 8 |
| Sets under `resolution` | 16 |
| Teams in one list, or in all the sets of one `seats` | 10 |
| Names under one `use` | 8 |
| Custom classifiers that a file names | 16 |
| Different classifier runs that a file asks for | 32 |

## Pull request size limits

Approvals can evaluate a pull request with thousands of changed files, but a [classifier's](https://code.claude.com/docs/en/approvals-classifiers.md) result can then be [`incomplete`](https://code.claude.com/docs/en/approvals-classifiers#what-a-rule-sees-when-a-classifier-run-gives-no-answer). To get an answer from the classifier, split the pull request.

Under an enforced policy, GitHub lists the **Claude Approvals** check as **Action required** on a pull request with too many changed files or commits:

* **Changed files**: too many for Approvals to list. The check's title reads **Change too large to evaluate**. Split the pull request.
* **Commits**: more than 250, where a set excludes authors with `"!pr/authors"`. The title reads **Too many commits to tell who wrote it**. Have an author squash it to 250 commits or fewer and force-push.

Limit each pull request to 64 policy files totaling at most 1 MiB, counting those in its changed files' directories and all parent directories, except the root policy file.

Past either limit, the check can show **Action required** with **Too many policy files apply; split the change** or **Policy files too large; split the change**. Split the pull request by directory, or reduce the number or size of those policy files.

## Related resources

* [Set up Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md): turn on observe mode, enforce the policy, and require the **Claude Approvals** check
* [Troubleshoot Claude Approvals](https://code.claude.com/docs/en/approvals-troubleshooting.md): fix a policy file that the check refuses
* [Claude Approvals classifiers](https://code.claude.com/docs/en/approvals-classifiers.md): the classifiers that a condition can read, and how to define your own
