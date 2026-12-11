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

# Prompt library

> Copy-paste prompts for Claude Code, tagged by task and role.

This is a library of prompts to copy into Claude Code. Use it to explore ways of working you haven't tried, or when you're not sure where to start.

The prompts are collected from various Anthropic guides, including [Common workflows](https://code.claude.com/docs/en/common-workflows.md), [Best practices](https://code.claude.com/docs/en/best-practices.md), and [How Anthropic teams use Claude Code](https://claude.com/blog/how-anthropic-teams-use-claude-code). They're starting points rather than scripts. Select a prompt's title and read **Why this works** to see the pattern behind it so you can write your own.

Replace details such as file names and numbers with your own before you send one of these example prompts to Claude Code.

* **Get oriented in a new repository**: `give me an overview of this codebase: architecture, key directories, and how the pieces connect`
* **Explain unfamiliar code**: `explain what src/scheduler/queue.ts does and how data flows through it. write it up as an HTML page with a diagram, then open it in my browser`
* **Find where something happens**: `where do we validate uploaded file types?`
* **Check what breaks before you delete**: `what would break if I deleted the retryWithBackoff helper?`
* **Trace how code evolved**: `look through the commit history of internal/auth/session.go and summarize how it evolved and why`
* **Scope a change before you start**: `which files would I need to touch to add a dark mode toggle to settings?`
* **Ask the codebase a product question**: `I am a PM. walk me through what happens when a user clicks Export to PDF, from the UI down to the result`
* **Plan a multi-file change before touching code**: `plan how to refactor the payment module to support multiple currencies. list the files you would change, but don't edit anything yet`
* **Draft a spec by interview**: `I want to build per-workspace rate limits. interview me about implementation, UX, edge cases, and tradeoffs until we have covered everything, then write the spec to SPEC.md`
* **Turn a meeting into tickets**
  * Needs: your issue tracker added as a [claude.ai connector](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) or [MCP server](https://code.claude.com/docs/en/mcp.md).
  * `read @meeting-notes.md and write up the action items, then create a ticket in our issue tracker for each one, with acceptance criteria`
* **Map edge cases before building**: `list the error states, empty states, and edge cases for the file upload flow that the design needs to cover`
* **Turn a mockup into a working prototype**
  * Paste, drag, or @-mention your mockup image, then send this:
  * `here is a mockup. build a working prototype I can click through, matching the layout and states shown`
* **Implement from a screenshot and self-check**
  * Needs: a way for Claude to render and screenshot the result. The [Desktop app](https://code.claude.com/docs/en/desktop.md#preview-your-app) has this built in. In the terminal, install the [Chrome extension](https://code.claude.com/docs/en/chrome.md) or a Playwright [MCP](https://code.claude.com/docs/en/mcp.md) server.
  * Paste, drag, or @-mention your design image, then send this:
  * `implement this design, then take a screenshot of the result, compare it to the original, and fix any differences`
* **Follow an existing pattern**: `look at how the existing webhook handler is implemented to understand the pattern, then build a payments webhook handler the same way`
* **Generate docs for undocumented code**: `find the public functions in src/auth/ without JSDoc comments and add them, matching the style already used in the file`
* **Add a small, well-defined feature**: `add a /health endpoint that returns the app version and uptime`
* **Build a small internal tool from scratch**: `create a drag-and-drop Kanban board with three columns using HTML, CSS, and vanilla JavaScript, then open it in my browser`
* **Work an issue end to end**
  * Needs: the [gh CLI](https://cli.github.com) authenticated, or GitHub added as a [claude.ai connector](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai).
  * `read issue #312, implement the fix, and run the tests`
* **Find and update copy across the codebase**: `find every place we say "Sign up free" or a close variant, show me each one in context, then update them all to "Start free trial". leave tests and the changelog alone`
* **Draft a document from past examples**: `read the privacy impact assessments in legal/pia/ to learn the structure and voice, then draft a new one for the new analytics integration`
* **Write tests, run them, fix failures**: `write tests for app/parsers/feed.py, run them, and fix any failures`
* **Drive implementation from tests**: `write tests for the password reset flow first, then implement it until they pass`
* **Fill gaps from a coverage report**: `read coverage/coverage-summary.json and add tests for the lowest-covered files until each is above 80%`
* **Migrate a pattern across the codebase**: `migrate everything from the old logging API to the structured logger: identify every place that needs to change, then make the changes`
* **Port code to another language**: `port this Python module to Rust, keeping the same public API and test behavior`
* **Optimize against a measurable target**: `optimize the search query to bring p95 latency from 2s down to under 500ms`
* **Fix a precise visual bug**: `the login button extends 20px beyond the card border on mobile. fix it.`
* **Review your changes before you commit**: `review my uncommitted changes and flag anything that looks risky before I commit`
* **Review a pull request**
  * Needs: the [gh CLI](https://cli.github.com) authenticated, or GitHub added as a [claude.ai connector](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai).
  * `review PR #247 and summarize what changed, then list any concerns`
* **Review infrastructure changes before applying**
  * Paste your plan output into the prompt first, then send this:
  * `here is my Terraform plan output. what is this going to do, and is anything here going to cause problems?`
* **Run a security review with a subagent**: `use a subagent to review src/api/ for security issues and report what it finds`
* **Catch issues before formal review**: `review launch-post.md for unsupported claims, missing attributions, and brand-guideline issues and list anything I should fix before it goes to legal`
* **Course-correct a wrong approach**: `that is not right: the function signature needs to stay backward-compatible. try a different approach`
* **Narrow the scope of a change**: `that is too much. keep only the changes to the validation logic in src/forms/ and undo your other edits`
* **Turn a correction into a rule**: `you keep using default exports when this project uses named exports. add a rule to CLAUDE.md so this stops happening`
* **Resolve merge conflicts**: `resolve the merge conflicts in this branch and explain what you kept from each side`
* **Commit with a generated message**: `commit these changes with a message that summarizes what I did`
* **Open a pull request from a ticket**
  * Needs: your issue tracker added as a [claude.ai connector](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) or [MCP server](https://code.claude.com/docs/en/mcp.md).
  * `find the ticket about the login timeout in our issue tracker and open a PR that implements it`
* **Draft release notes from git history**: `compare v2.3.0 to v2.4.0 and draft release notes grouped by feature, fix, and breaking change`
* **Write a CI workflow**: `write a GitHub Actions workflow that runs the tests and deploys to staging on every push to main`
* **Find and fix a failing test**: `the UserAuth test is failing, find out why and fix it`
* **Investigate a reported error**: `users are seeing 500 errors on /api/settings. investigate and tell me what is going on`
* **Fix a build error at the root**
  * Paste the error output into the prompt first, then send this:
  * `here is a build error. fix the root cause and verify the build succeeds`
* **Investigate a production incident**: `the checkout endpoint started returning 500s an hour ago. check the logs, recent deploys, and config changes, then tell me the most likely cause`
* **Diagnose from a console screenshot**
  * Paste, drag, or @-mention your screenshot, then send this:
  * `here is a screenshot of our Kubernetes dashboard. walk me through why this pod is failing and give me the exact commands to fix it`
* **Query logs in plain English**
  * Needs: your data warehouse or log store added as a [claude.ai connector](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) or [MCP server](https://code.claude.com/docs/en/mcp.md).
  * `show me all failed logins for the auth service over the past 24 hours. write the query, run it, and tell me what stands out`
* **Analyze a data file**
  * Drag your file into the prompt, or replace the path below with an @-mention of your own:
  * `read @reports/q1-signups.csv, summarize the key patterns, and write the results to an HTML page with charts, then open it in my browser`
* **Generate variations from performance data**
  * Drag your file into the prompt, or replace the path below with an @-mention of your own:
  * `read @ads-performance.csv, find the underperforming headlines, and generate 20 new variations that stay under 90 characters`
* **Turn a recurring task into a skill**: `create a /precommit skill for this project that runs the linter and tests, then drafts a commit message`
* **Add a hook for repeat behavior**: `write a hook that runs prettier after every edit to a .ts or .tsx file`
* **Connect a tool with MCP**: `connect our error tracker via MCP so you can read its stack traces directly`
* **Capture what to remember for next time**: `summarize what we did this session and suggest what to add to CLAUDE.md`

## What makes these prompts work

The prompts above share a few patterns. Recognizing them helps you adapt any prompt here to your own task.

**Describe the outcome, not the steps.** Say what you want and let Claude find the files. The prompt below works without naming a single file path.

```text wrap theme={null}
add rate limiting to the public API and make sure existing tests still pass
```

**Give it a way to check its own work.** Ask for run, test, compare, or verify in the same prompt so Claude iterates instead of stopping after one attempt. To check the finished change against the running app, run [`/verify`](https://code.claude.com/docs/en/skills#run-and-verify-your-app).

```text wrap theme={null}
write the migration, run it against the dev database, and confirm the schema matches
```

**Point at a reference.** Name an existing file, test, or pattern to match so the new code is consistent with what you already have.

```text wrap theme={null}
add a settings page that follows the same layout as the profile page
```

**State the measurable target.** When the goal is performance or coverage, give the metric and threshold so completion is unambiguous.

```text wrap theme={null}
get the bundle size under 200KB and show me what you removed
```

**Give it the artifact.** Paste errors, logs, screenshots, and plan output directly in the prompt, or type `@` to reference a file. Claude reads the source instead of your description of it.

```text wrap theme={null}
why is the build failing? @build.log
```

**Say how you want the answer.** Name the format, length, or audience so the explanation fits how you'll use it. To make a format the default for every response, set an [output style](https://code.claude.com/docs/en/output-styles.md).

```text wrap theme={null}
explain how the payment retry logic works as an HTML page with a diagram, then open it in my browser
```

For more on each pattern, see [best practices](https://code.claude.com/docs/en/best-practices.md).

## Where these come from

These prompts are based on patterns from published Anthropic resources:

* [Common workflows](https://code.claude.com/docs/en/common-workflows.md): step-by-step guides for the core tasks
* [Best practices](https://code.claude.com/docs/en/best-practices.md): prompting patterns and project setup
* [How Anthropic teams use Claude Code](https://claude.com/blog/how-anthropic-teams-use-claude-code): real workflows from engineering, product, design, and data teams, with deep dives on [legal](https://claude.com/blog/how-anthropic-uses-claude-legal), [marketing](https://claude.com/blog/how-anthropic-uses-claude-marketing), and [cybersecurity](https://claude.com/blog/how-anthropic-uses-claude-cybersecurity)
* [Scaling agentic coding guide](https://resources.anthropic.com/hubfs/Scaling%20agentic%20coding%20across%20your%20organization.pdf): the enterprise adoption guide

For video walkthroughs of these patterns, see the free [Claude Code in Action](https://academy.claude.com/courses/claude-code-in-action) course on [Claude Academy](https://academy.claude.com/).

## Related resources

The prompts on this page are starting points. Once one works for your project, the next step is making it repeatable: save it as a [skill](https://code.claude.com/docs/en/skills.md) so anyone on your team can run it as a `/command`, and record the conventions Claude learned in [CLAUDE.md](https://code.claude.com/docs/en/memory.md) so every session starts with that context instead of Claude relearning it. For larger or riskier changes, [plan mode](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode) shows you the file list before any edits happen.

If you're introducing Claude Code across a team, see [administration](https://code.claude.com/docs/en/admin-setup.md) for managed settings and policy, and [costs and usage](https://code.claude.com/docs/en/costs.md) for how this work is billed on your plan.
