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

# Extend Claude Code

> Understand when to use CLAUDE.md, Skills, subagents, hooks, MCP, and plugins.

Claude Code combines a model that reasons about your code with [built-in tools](https://code.claude.com/docs/en/how-claude-code-works.md#tools) for file operations, search, execution, and web access. The built-in tools cover most coding tasks. This guide covers the extension layer: features you add to customize what Claude knows, connect it to external services, and automate workflows.

> [!NOTE]
>
> For how the core agentic loop works, see [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works.md).

**New to Claude Code?** Start with [CLAUDE.md](https://code.claude.com/docs/en/memory.md) for project conventions, then add other extensions [as specific triggers come up](#build-your-setup-over-time).

## Overview

Extensions plug into different parts of the agentic loop:

* **[CLAUDE.md](https://code.claude.com/docs/en/memory.md)** adds persistent context Claude sees every session
* **[Output styles](https://code.claude.com/docs/en/output-styles.md)** set Claude's role, tone, and response format for every response in a session
* **[Skills](https://code.claude.com/docs/en/skills.md)** add reusable knowledge and invocable workflows
* **[Code intelligence](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)** connects Claude to a language server for symbol-level navigation and live type errors
* **[MCP](https://code.claude.com/docs/en/mcp.md)** connects Claude to external services and tools
* **[Subagents](https://code.claude.com/docs/en/sub-agents.md)** run their own loops in isolated context, returning summaries
* **[Dynamic workflows](https://code.claude.com/docs/en/workflows.md)** run many subagents from a script Claude writes, returning one result
* **[Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md)** lets Claude pass a message from one of your sessions to another
* **[Hooks](https://code.claude.com/docs/en/hooks-guide.md)** run your script, HTTP request, MCP tool call, prompt, or subagent when Claude Code reaches a lifecycle event
* **[Plugins](https://code.claude.com/docs/en/plugins/overview.md)** and **[marketplaces](https://code.claude.com/docs/en/plugins/overview.md)** package and distribute these features

[Skills](https://code.claude.com/docs/en/skills.md) are the most flexible extension. A skill is a markdown file containing knowledge, workflows, or instructions. You can invoke skills with a command like `/deploy`, or Claude can load them automatically when relevant. Skills can run in your current conversation or in an isolated context via subagents.

## Match features to your goal

Features range from always-on context that Claude sees every session, to on-demand capabilities you or Claude can invoke, to background automation that runs on specific events. The table below shows what's available and when each one makes sense.

| Feature | What it does | When to use it | Example |
| - | - | - | - |
| **CLAUDE.md** | Persistent context loaded every conversation | Project conventions, "always do X" rules | "Use pnpm, not npm. Run tests before committing." |
| **[Output style](https://code.claude.com/docs/en/output-styles.md)** | Instructions that set Claude's role, tone, and response format for a whole session | A voice, length, or format you want in every response, or Claude working as something other than a software engineer | The built-in Concise style for shorter responses; a custom style that answers every question with a diagram first |
| **Skill** | Instructions, knowledge, and workflows Claude can use | Reusable content, reference docs, repeatable tasks | `/deploy` runs your deployment checklist; API docs skill with endpoint patterns |
| **Subagent** | Isolated execution context that returns summarized results | Context isolation, parallel tasks, specialized workers | Research task that reads many files but returns only key findings |
| **[Dynamic workflow](https://code.claude.com/docs/en/workflows.md)** | Script Claude writes that runs many subagents in the background | Work that outgrows a handful of subagents, or findings you want cross-checked | Audit a whole codebase, with a second set of agents verifying each finding |
| **[Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md)** | Claude delivers a message from one of your sessions to another | Sessions you run yourself that need each other's findings mid-task | One session warns another that a change it made breaks what the other is building on |
| **[Code intelligence](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)** | Language-server navigation and diagnostics | Typed languages, large codebases where grep is slow or imprecise | Jump to a symbol's definition instead of reading the whole file |
| **MCP** | Connect to external services | External data or actions | Query your database, post to Slack, control a browser |
| **Hook** | Script, HTTP request, MCP tool call, prompt, or subagent triggered by events | Automation that must run on every matching event | Run ESLint after every file edit |
| **[Artifact](https://code.claude.com/docs/en/artifacts.md)** | Publish session output as a private, interactive web page | Output you want to see or share visually rather than as terminal text | An incident timeline that updates as Claude investigates |

**[Plugins](https://code.claude.com/docs/en/plugins/overview.md)** are the packaging layer. A plugin bundles skills, hooks, subagents, and MCP servers into a single installable unit. Plugin skills are namespaced (like `/my-plugin:review`) so multiple plugins can coexist. Use plugins when you want to reuse the same setup across multiple repositories or distribute to others via a **[marketplace](https://code.claude.com/docs/en/plugins/overview.md)**.

### Build your setup over time

Each feature has a recognizable trigger, and most teams add them in roughly this order:

| Trigger | Add |
| :- | :- |
| Claude gets a convention or command wrong twice | Add it to [CLAUDE.md](https://code.claude.com/docs/en/memory.md) |
| You keep asking Claude to be shorter, explain more, or answer in the same format | Set an [output style](https://code.claude.com/docs/en/output-styles.md) |
| You keep typing the same prompt to start a task | Save it as a user-invocable [skill](https://code.claude.com/docs/en/skills.md) |
| You paste the same playbook or multi-step procedure into chat for the third time | Capture it as a [skill](https://code.claude.com/docs/en/skills.md) |
| You keep copying data from a browser tab Claude can't see | Connect that system as an [MCP server](https://code.claude.com/docs/en/mcp.md) |
| Claude reads many files to find where a symbol is defined or used | Install a [code intelligence plugin](https://code.claude.com/docs/en/plugins/code-intelligence.md) for your language |
| A side task floods your conversation with output you won't reference again | Route it through a [subagent](https://code.claude.com/docs/en/sub-agents.md) |
| You want something to happen every time without asking | Write a [hook](https://code.claude.com/docs/en/hooks-guide.md) |
| A second repository needs the same setup | Package it as a [plugin](https://code.claude.com/docs/en/plugins/overview.md) |

The same triggers tell you when to update what you already have. A repeated mistake or a recurring review comment is a CLAUDE.md edit, not a one-off correction in chat. A workflow you keep tweaking by hand is a skill that needs another revision.

### Compare similar features

Some features can seem similar. For a deeper walkthrough of choosing between them, see [Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more) on the blog. Here's how to tell them apart.

> [tab] Skill vs Subagent
>
> Skills and subagents solve different problems:
>
> * **Skills** are reusable content you can load into any context
> * **Subagents** are isolated workers that run separately from your main conversation
>
> | Aspect | Skill | Subagent |
> | - | - | - |
> | **What it is** | Reusable instructions, knowledge, or workflows | Isolated worker with its own context |
> | **Key benefit** | Share content across contexts | Context isolation. Work happens separately, only summary returns |
> | **[Context window](https://code.claude.com/docs/en/context-window.md) impact** | Adds to your main window | Uses a separate window with its own input and output tokens |
> | **Best for** | Reference material, invocable workflows | Tasks that read many files, parallel work, specialized workers |
>
> **Skills can be reference or action.** Reference skills provide knowledge Claude uses throughout your session (like your API style guide). Action skills tell Claude to do something specific (like `/deploy` that runs your deployment workflow).
>
> **Use a subagent** when you need context isolation or when your context window is getting full. The subagent might read dozens of files or run extensive searches, but your main conversation only receives a summary. Since subagent work doesn't consume your main context, this is also useful when you don't need the intermediate work to remain visible. Custom subagents can have their own instructions and can preload skills.
>
> **They can combine.** A subagent can preload specific skills (`skills:` field). A skill can run in isolated context using `context: fork`. See [Skills](https://code.claude.com/docs/en/skills.md) for details.

> [tab] CLAUDE.md vs Skill
>
> Both store instructions, but they load differently and serve different purposes.
>
> | Aspect | CLAUDE.md | Skill |
> | - | - | - |
> | **Loads** | Every session, automatically | On demand |
> | **Can include files** | Yes, with `@path` imports | Yes, with `@path` imports |
> | **Can trigger workflows** | No | Yes, with `/<name>` |
> | **Best for** | "Always do X" rules | Reference material, invocable workflows |
>
> **Put it in CLAUDE.md** if Claude should always know it: coding conventions, build commands, project structure, "never do X" rules.
>
> **Put it in a skill** if it's reference material Claude needs sometimes (API docs, style guides) or a workflow you trigger with `/<name>` (deploy, review, release).
>
> **Rule of thumb:** Keep CLAUDE.md under 200 lines. If it's growing, move reference content to skills or split into [`.claude/rules/`](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) files.

> [tab] CLAUDE.md vs Output style
>
> Both give Claude standing instructions. CLAUDE.md carries what Claude should know, and an output style sets how Claude responds.
>
> | Aspect | CLAUDE.md | Output style |
> | - | - | - |
> | **Holds** | Facts and rules about your project | A role, tone, and response format |
> | **Switching** | Always loaded | One active at a time; [switch styles](https://code.claude.com/docs/en/output-styles.md#change-your-output-style) whenever you want |
> | **Best for** | Build commands, conventions, "never do X" rules | Shorter responses, explanations alongside code, a non-engineering role |
>
> **Put it in CLAUDE.md** if it's true of the project whatever style you're in: coding conventions, build commands, project structure.
>
> **Use an output style** if it's about the response itself and you might want it off again: length, format, how much Claude explains, or a different role such as a writing assistant. Claude Code includes [built-in styles](https://code.claude.com/docs/en/output-styles.md#built-in-output-styles), and you can write your own.
>
> **They combine.** Claude follows both as instructions, so neither is enforced. For anything that has to happen every time, use a [hook](https://code.claude.com/docs/en/hooks-guide.md).

> [tab] CLAUDE.md vs Rules vs Skills
>
> All three store instructions, but they load differently:
>
> | Aspect | CLAUDE.md | `.claude/rules/` | Skill |
> | - | - | - | - |
> | **Loads** | Every session | Every session, or when matching files are opened | On demand, when invoked or relevant |
> | **Scope** | Whole project | Can be scoped to file paths | Task-specific |
> | **Best for** | Core conventions and build commands | Language-specific or directory-specific guidelines | Reference material, repeatable workflows |
>
> **Use CLAUDE.md** for instructions every session needs: build commands, test conventions, project architecture.
>
> **Use rules** to keep CLAUDE.md focused. Rules with [`paths` frontmatter](https://code.claude.com/docs/en/memory#path-specific-rules) only load when Claude works with matching files, saving context.
>
> **Use skills** for content Claude only needs sometimes, like API documentation or a deployment checklist you trigger with `/<name>`.

> [tab] Subagent vs Dynamic workflow
>
> Both do work outside your main conversation. With subagents, Claude decides turn by turn what runs next. In a workflow, the script decides:
>
> * **Subagents** are workers Claude spawns, each returning a summary to the conversation that spawned it
> * **[Dynamic workflows](https://code.claude.com/docs/en/workflows.md)** are scripts Claude writes that run many subagents in the background and return one result
>
> **Use a subagent** when you need a quick, focused worker: research a question, verify a claim, review a file. The subagent does the work and returns a summary, so your main conversation stays clean. Subagents that Claude [named](https://code.claude.com/docs/en/sub-agents.md#subagent-names) when it spawned them can also [message each other](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup).
>
> **Use a dynamic workflow** when a job [outgrows a handful of subagents](https://code.claude.com/docs/en/workflows.md#when-to-use-a-workflow), or when you want the findings cross-checked before you see them, such as a codebase-wide audit, a large migration, or a plan drafted from several angles. To start one, [ask for a workflow in your prompt](https://code.claude.com/docs/en/workflows.md#ask-for-a-workflow-in-your-prompt).
>
> **To pass a finding from one of your sessions to another**, ask the first session's Claude to send it. Claude delivers it with [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md). [Run agents in parallel](https://code.claude.com/docs/en/agents.md) compares the other ways to run more than one Claude at once, including sessions you hand off and check back on later.

> [tab] MCP vs Skill
>
> MCP connects Claude to external services. Skills extend what Claude knows, including how to use those services effectively.
>
> | Aspect | MCP | Skill |
> | - | - | - |
> | **What it is** | Protocol for connecting to external services | Knowledge, workflows, and reference material |
> | **Provides** | Tools and data access | Knowledge, workflows, reference material |
> | **Examples** | Slack integration, database queries, browser control | Code review checklist, deploy workflow, API style guide |
>
> These solve different problems and work well together:
>
> **MCP** gives Claude purpose-built tools for an external system, with the connection and authentication handled by the server.
>
> **Skills** give Claude knowledge about how to use those tools effectively, plus workflows you can trigger with `/<name>`. A skill might include your team's database schema and query patterns, or a `/post-to-slack` workflow with your team's message formatting rules.

> [tab] Hook vs Skill
>
> Claude Code runs a hook at a lifecycle event; it loads a skill into context for Claude to apply.
>
> | Aspect | Hook | Skill |
> | - | - | - |
> | **Runs** | A shell command, HTTP request, MCP tool call, LLM prompt, or subagent | Instructions Claude reads and follows |
> | **Triggered by** | [Lifecycle events](https://code.claude.com/docs/en/hooks.md#hook-events) such as `PostToolUse` or `SessionStart` | You typing `/<name>`, or Claude matching the description to your task |
> | **Determinism** | Fires on its event without Claude deciding | Claude interprets the instructions; outcome can vary |
> | **Context cost** | Zero unless the hook returns output | Description loads each session; full content loads when used |
> | **Best for** | Linting after edits, blocking unsafe commands, logging, notifications | Workflows that need reasoning, reference material, multi-step tasks |
>
> **Use a hook** when the action must happen the same way every time and doesn't need Claude to think. For example: format on save, reject `rm -rf /`, post a Slack message when a session ends.
>
> **Use a skill** when Claude should decide how to apply the steps, or when the content is knowledge rather than a script. For example: a `/release` checklist, your API style guide, a debugging playbook.
>
> **Put guardrails in hooks.** An instruction like "never edit `.env`" in CLAUDE.md or a skill is a request, not a guarantee. A `PreToolUse` hook that blocks the edit is enforcement. If a rule must hold every time, make it a hook rather than a prompt instruction.
>
> **Pair a hook with a skill.** Use a `PostToolUse` hook to run your linter and [send the errors to Claude](https://code.claude.com/docs/en/hooks.md#exit-code-2-behavior-per-event). To give Claude your own rules for fixing the errors, write a skill such as `/fix-lint`.

### Precedence among personal, project, and organization features

Personal features apply only to you, project features are shared with your team through the repository, and organization features come from your administrators. If you have the same feature in two places, such as a personal and a project `deploy` skill, what Claude Code uses depends on the feature:

* **CLAUDE.md files and hooks:** all of them apply. When [CLAUDE.md](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load) instructions conflict, Claude may follow either one, so keep them consistent. See [hook locations](https://code.claude.com/docs/en/hooks.md#hook-locations) for settings that disable some hooks.
* **Skills, subagents, and MCP servers with the same name:** only one applies. If your organization deploys one through [managed settings](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms), Claude Code uses that one over any that you saved for yourself or in the project. Otherwise, it uses the one that ranks first:
  * [Skills](https://code.claude.com/docs/en/skills.md#resolve-skills-that-share-a-name): your personal skill over the project's. A [plugin skill](https://code.claude.com/docs/en/plugins/components.md#skills) is prefixed with the plugin's name, so you can use both it and your own.
  * [Subagents](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope): the project's over your personal one.
  * [MCP servers](https://code.claude.com/docs/en/mcp.md#scope-hierarchy-and-precedence): the server you added for yourself in this project, then the project's shared one, then the one you added for all your projects.

### Combine features

Each extension solves a different problem: CLAUDE.md handles always-on context, skills handle on-demand knowledge and workflows, MCP handles external connections, subagents handle isolation, and hooks handle automation. Real setups combine them based on your workflow.

For example, you might use CLAUDE.md for project conventions, a skill for your deployment workflow, MCP to connect to your database, and a hook to run linting after every edit. Each feature handles what it's best at.

| Pattern | How it works | Example |
| - | - | - |
| **Skill + MCP** | MCP provides the connection; a skill teaches Claude how to use it well | MCP connects to your database, a skill documents your schema and query patterns |
| **Skill + Subagent** | A skill spawns subagents for parallel work | `/audit` skill kicks off security, performance, and style subagents that work in isolated context |
| **CLAUDE.md + Skills** | CLAUDE.md holds always-on rules; skills hold reference material loaded on demand | CLAUDE.md says "follow our API conventions," a skill contains the full API style guide |
| **Hook + MCP** | A hook triggers external actions through MCP | Post-edit hook sends a Slack notification when Claude modifies critical files |

## Understand context costs

Every feature you add consumes some of Claude's context. Too much can fill up your context window, but it can also add noise that makes Claude less effective; skills may not trigger correctly, or Claude may lose track of your conventions. Understanding these trade-offs helps you build an effective setup. For an interactive view of how these features combine in a running session, see [Explore the context window](https://code.claude.com/docs/en/context-window.md).

### Context cost by feature

Each feature has a different loading strategy and context cost:

| Feature | When it loads | What loads | Context cost |
| - | - | - | - |
| **CLAUDE.md** | Session start | Content of each file that loads at session start | Every request |
| **Output styles** | Session start, and again when you switch styles | The active style's full instructions; nothing for the Default style | Every request |
| **Skills** | Session start + when used | Descriptions at start, full content when used | Low (descriptions every request)\* |
| **MCP servers** | Session start | Tool names; full schemas on demand | Low until a tool is used |
| **Code intelligence** | After file edits and on demand | Diagnostics after edits; symbol locations on lookup | Low; reduces file reads elsewhere |
| **Subagents** | When spawned | Fresh context with specified skills, or the parent conversation for a [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) | Isolated from main session |
| **Hooks** | On trigger | Nothing (runs externally) | Zero, unless hook returns additional context |

\*Set [`disable-model-invocation: true`](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill) in a skill's frontmatter to keep its description out of Claude's context. For a skill you didn't write, set [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) in settings to do the same without editing its file.

### Understand how features load

Each feature loads at different points in your session. The tabs below explain when each one loads and what goes into context.

![Context loading: CLAUDE.md loads at session start and stays in every request. MCP tool names load at start with full schemas deferred until use. Skills load descriptions at start, full content on invocation. Subagents get isolated context. Hooks run externally.](https://mintcdn.com/claude-code/ikqp3_70mqIahteV/images/context-loading.svg?fit=max\&auto=format\&n=ikqp3_70mqIahteV\&q=85\&s=aab139e750494a237ae2e0c8f9139b0a)

> [tab] CLAUDE.md
>
> **When:** Session start
>
> **What loads:** Content of each CLAUDE.md file that loads at session start (managed, user, and project levels).
>
> **Inheritance:** Claude reads CLAUDE.md files from your working directory and the directories above it. It discovers nested ones under your working directory as it works with files there. See [How CLAUDE.md files load](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load) for details. If a nested CLAUDE.md is over its [per-file size limit](https://code.claude.com/docs/en/memory.md#claude-ignores-the-end-of-my-subdirectory-claude-md), Claude receives only the start of the file.
>
> > [!TIP]
> >
> > Keep CLAUDE.md under 200 lines. Move reference material to skills, which load on demand. To get [trim proposals for a checked-in CLAUDE.md](https://code.claude.com/docs/en/memory.md#my-claude-md-is-too-large), run `/doctor`.

> [tab] Skills
>
> Skills are extra capabilities in Claude's toolkit. They can be reference material (like an API style guide) or invocable workflows you trigger with `/<name>` (like `/deploy`). Claude Code includes [bundled skills](https://code.claude.com/docs/en/commands.md) like `/code-review`, `/batch`, and `/debug`. You can also create your own.
>
> **When:** Depends on the skill's configuration. By default, descriptions load at session start and full content loads when used. For user-only skills (`disable-model-invocation: true`), nothing loads until you invoke them.
>
> **What loads:** For model-invocable skills, Claude sees names and descriptions in every request. When you invoke a skill with `/<name>` or Claude loads it automatically, the full content loads into your conversation.
>
> **How Claude chooses skills:** Claude matches your task against skill descriptions to decide which are relevant. If descriptions are vague or overlap, Claude may load the wrong skill or miss one that would help. To tell Claude to use a specific skill, invoke it with `/<name>`.
>
> **Context cost:** Low until used. User-only skills have zero cost until invoked.
>
> **In subagents:** The full content of skills listed in a subagent's `skills` field [loads into its context at launch](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents), rather than on demand. Subagents can still discover and invoke unlisted project, user, and plugin skills through the Skill tool.
>
> > [!TIP]
> >
> > Use `disable-model-invocation: true` for skills with side effects. This saves context and ensures they run only when you name them.

> [tab] MCP servers
>
> **When:** Session start.
>
> **What loads:** Tool names and server instructions from connected servers. Full JSON schemas stay deferred until Claude needs a specific tool.
>
> **Context cost:** [Tool search](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search) is on by default, so idle MCP tools consume minimal context.
>
> > [!TIP]
> >
> > Run `/mcp` to see each server's connection status. Run `/context all` to see how many tokens each loaded MCP tool uses. Claude Code [reconnects to remote servers automatically](https://code.claude.com/docs/en/mcp.md#automatic-reconnection) if they drop, and you can disconnect servers you're not actively using.

> [tab] Code intelligence
>
> **When:** After file edits, and on demand when Claude navigates code.
>
> **What loads:** Type errors and warnings after each file edit. Definition, reference, and type information when Claude looks up a symbol.
>
> **Context cost:** Low. Symbol lookups often replace broad file reads, so net context use can go down.
>
> > [!TIP]
> >
> > The LSP tool is inactive until you install a [code intelligence plugin](https://code.claude.com/docs/en/plugins/code-intelligence.md) for your language.

> [tab] Subagents
>
> **When:** On demand, when you or Claude spawns one for a task.
>
> **What loads:** Fresh, isolated context containing:
>
> * The agent's own system prompt, not the Claude Code system prompt
> * Full content of skills listed in the agent's `skills:` field
> * CLAUDE.md and git status. The built-in Explore and Plan agents [start with neither](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup), and an agent whose definition sets [`omitClaudeMd`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields) starts without the user, project, and local CLAUDE.md files.
> * Whatever context the lead agent passes in the prompt
>
> For a [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation), Claude Code loads the parent's conversation so far, system prompt, and tools instead.
>
> **Context cost:** Isolated from main session.
>
> > [!TIP]
> >
> > Use subagents for work that doesn't need your full conversation context. Their isolation prevents bloating your main session.

> [tab] Hooks
>
> **When:** On trigger. Claude Code runs hooks at specific lifecycle events like tool execution, session boundaries, prompt submission, permission requests, and compaction. See [Hooks](https://code.claude.com/docs/en/hooks.md) for the full list.
>
> **What loads:** Nothing by default. Hooks execute outside the main conversation.
>
> **Context cost:** Zero, unless the hook returns output that gets added as messages to your conversation.
>
> > [!TIP]
> >
> > Hooks are ideal for side effects (linting, logging) that don't need to affect Claude's context.

## Learn more

Each feature has its own guide with setup instructions, examples, and configuration options.

> [card] [CLAUDE.md](https://code.claude.com/docs/en/memory.md)
>
> Store project context, conventions, and instructions

> [card] [Skills](https://code.claude.com/docs/en/skills.md)
>
> Give Claude domain expertise and reusable workflows

> [card] [Subagents](https://code.claude.com/docs/en/sub-agents.md)
>
> Offload work to isolated context

> [card] [Dynamic workflows](https://code.claude.com/docs/en/workflows.md)
>
> Run many subagents from one script

> [card] [Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md)
>
> Let Claude message your other sessions

> [card] [MCP](https://code.claude.com/docs/en/mcp.md)
>
> Connect Claude to external services

> [card] [Hooks](https://code.claude.com/docs/en/hooks-guide.md)
>
> Automate actions with hooks

> [card] [Plugins](https://code.claude.com/docs/en/plugins/overview.md)
>
> Bundle and share feature sets

> [card] [Marketplaces](https://code.claude.com/docs/en/plugins/create-marketplace.md)
>
> Host and distribute plugin collections
