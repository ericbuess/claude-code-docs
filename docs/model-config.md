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

# Model configuration

> Configure which model Claude Code uses, effort levels, extended context, and the auto-compact window

Claude Code runs your session on the [model you set](#setting-your-model), or on the [default for your account](#default-model-setting) if you haven't set one. A session can also run on a different model, for example:

* **You're in an organization that controls models**: admins can [block models](#restrict-model-selection) or [set a default that overrides your saved model](#organization-default-model)
* **Your model is unavailable, or a safety classifier flags a request**: Claude Code can switch to a [fallback model](#fallback-models)

In your session, run `/status` to see which model you're on and `/model` to change it.

## Available models

For the `model` setting in Claude Code, you can configure either:

* A **model alias**
* A **model name**
  * Anthropic API: a full **[model name](https://platform.claude.com/docs/en/about-claude/models/overview)**
  * Amazon Bedrock: an inference profile ID or ARN
  * Microsoft Foundry: a deployment name
  * Google Cloud's Agent Platform: a version name

For guidance on which model and effort level fit different kinds of work, see [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) on the blog.

> [!NOTE]
>
> The `ANTHROPIC_BASE_URL` variable changes where requests are sent. To route Claude through an LLM gateway, see [LLM gateways](https://code.claude.com/docs/en/llm-gateway).

### Model aliases

Use a model alias to select model settings without remembering exact version numbers:

| Model alias | Behavior |
| - | - |
| **`default`** | With the `--model` flag or `/model` command, reverts to the [runtime default for your account](#default-model-setting) |
| **`best`** | Uses the same model as `opus` |
| **`fable`** | Uses the [Fable model for your provider](#fable-alias-resolution) for your hardest and longest-running tasks |
| **`sonnet`** | Uses Sonnet, which suits lighter, well-scoped tasks |
| **`opus`** | Uses Opus, the recommended starting point for most coding and other complex, multi-step work |
| **`haiku`** | Uses the fast and efficient Haiku model for simple tasks |
| **`sonnet[1m]`** | Uses Sonnet with a [1 million token context window](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model) when `sonnet` resolves to Sonnet 4.6. No effect when `sonnet` already resolves to Sonnet 5 or later with its native 1M window |
| **`opus[1m]`** | Uses Opus with a [1 million token context window](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model) for long sessions. No effect when `opus` already resolves to Opus 4.7 or later with its native 1M window |
| **`opusplan`** | Special mode that uses `opus` during plan mode, then switches to `sonnet` for execution |

This table shows which model version each alias gives you on each provider:

| Provider | `opus` | `sonnet` | `haiku` |
| :- | :- | :- | :- |
| Anthropic API | Opus 5.6 | Sonnet 5.6 | Haiku 5.5 |
| [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md) | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Amazon Bedrock, including [Mantle](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint) | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Google Cloud's Agent Platform, Microsoft Foundry | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) | [Set by the gateway](https://code.claude.com/docs/en/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) | [Set by the gateway](https://code.claude.com/docs/en/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) | Haiku 4.5 if the gateway offers it. Otherwise, on v2.1.354 or later, the newest Haiku that the gateway offers |

An alias can give you an earlier model version in these cases:

* **Amazon Bedrock**: you use Mantle, or [your region keeps an older version](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region)
* **Organization restrictions**: your organization [hasn't allowed the listed version](#organization-model-restrictions)
* **Fast mode**: you saved the `opus` alias and have [fast mode](https://code.claude.com/docs/en/fast-mode.md#opus-5-6-and-fast-mode) on

The `fable` alias gives you Fable 5.2, or Fable 5 in [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) sessions.

Aliases [update over time](#version-history). To pin a model version, use its full name, such as `claude-opus-5-5`, or set the alias's environment variable, such as `ANTHROPIC_DEFAULT_OPUS_MODEL`.

> [!NOTE]
>
> Use Claude Code v2.1.354 or later with Opus 5.6 and Sonnet 5.6. Run `claude update` to upgrade. For availability under zero data retention, see [Model availability under ZDR](https://code.claude.com/docs/en/zero-data-retention.md#model-availability-under-zdr).

#### Sonnet 4.6 on Pro, Max, and Ultra plans

To keep using Sonnet 4.6 on a Pro, Max, or Ultra plan when you can't select it with `/model`, start a session with `claude --model claude-sonnet-4-6`. Anthropic [removed Sonnet 4.6 from the model list](https://support.claude.com/en/articles/18537562) for these plans on December 17, 2026.

If you saved Sonnet 4.6 as the model in your [user settings](https://code.claude.com/docs/en/settings.md#where-settings-live), Claude Code might change that setting to the `sonnet` alias.

After that change, you see a notice like this one when you next start Claude Code in the terminal:

```text theme={null}
Your default is now Sonnet 5.6, as 4.6 left the model list
```

### Work with Fable

[Claude Fable models](https://platform.claude.com/docs/en/about-claude/models/overview) are the most capable models in Claude Code, suited to tasks larger than a single sitting. To keep Fable working toward an outcome, [set a goal](https://code.claude.com/docs/en/goal.md). For prompting techniques, see [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2).

No Fable model is the account-type default on any plan or provider. Select one explicitly:

* **Fable 5.2**: run `/model fable`, or launch with `claude --model fable`. In [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) sessions, run `/model claude-fable-5-2` instead.
* **Fable 5.1 or Fable 5**: select it by model ID. On the Anthropic API, run `/model claude-fable-5-1` or `/model claude-fable-5`, or launch with `claude --model claude-fable-5-1`. On other providers, use your provider's model ID or [pin it](#pin-models-for-third-party-deployments) with `ANTHROPIC_DEFAULT_FABLE_MODEL`.

On Pro, Max, Ultra, Team, and Enterprise plans, a `claude-fable-5-1` model saved in your user settings moves to the `fable` alias:

* **Pro, Max, or Ultra plan**: the move happens the first time you run v2.1.321 or later. In the terminal, the startup model line can show `(auto-updated)` once.
* **Team or Enterprise plan**: the move waits for your organization's settings, so it can come at a later startup, or not at all. It applies from the next session, with no `(auto-updated)` line. To check your model, run `/model`.

After the move, sessions start at Fable 5.2's default effort unless you've [set a level](#adjust-effort-level) for it. Console accounts, third-party providers, and project, local, or managed settings keep `claude-fable-5-1`.

Requests that a Fable model's safety classifiers flag, most often in cybersecurity and biology domains, trigger [automatic model fallback](#automatic-model-fallback).

> [!NOTE]
>
> Fable 5.2 requires Claude Code v2.1.321 or later, and Fable 5.1 requires v2.1.257 or later. If a request for one of them from an older version fails, see [Claude Code does not support this model](https://code.claude.com/docs/en/errors.md#claude-code-does-not-support-this-model). Run `claude update` to upgrade. For availability under zero data retention, see [Model availability under ZDR](https://code.claude.com/docs/en/zero-data-retention.md#model-availability-under-zdr).

On the Anthropic API, a Fable model appears in the `/model` picker unless [`availableModels`](#restrict-model-selection) or [organization model restrictions](#organization-model-restrictions) exclude it. When your organization can't use Fable at all, for example under [zero data retention](https://code.claude.com/docs/en/zero-data-retention.md#model-availability-under-zdr), the row stays in the picker grayed out, with a note on why.

#### Fable and usage credits

Depending on your plan and seat tier, Fable usage can bill to [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) instead of drawing on your plan's included limits. When it does, the `/model` picker shows "Requires usage credits" on the Fable row. To manage usage credits, see [Add usage credits to your subscription](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription).

In interactive sessions, Claude Code can show a Fable usage-credits consent prompt. You can continue on Fable using usage credits or switch to your default model. You can also dismiss the prompt:

* When you select a Fable model with `/model`, you keep your current model.
* Mid-session, Claude Code either [ends the turn](https://code.claude.com/docs/en/errors.md#the-prompt-to-confirm-went-unanswered) or continues it on your default model.

When you're signed in with `/login` and continue on Fable at the terminal or in VS Code, Claude Code saves that choice for later sessions. With [Remote Control](https://code.claude.com/docs/en/remote-control.md) connected in an interactive terminal session, you can also answer the mid-session prompt on your device, and that answer lasts for that session. Answering on your device requires Claude Code v2.1.323 or later.

The mid-session prompt waits until you answer. It can instead close at the [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) deadline, five minutes by default, in these sessions:

* A session with Remote Control connected
* A [split-pane teammate](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode) session
* A [background session](https://code.claude.com/docs/en/agent-view.md)
* A session in an [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) application such as VS Code

If the deadline passes, Claude Code ends the turn without sending the request and keeps your model. The prompt returns with your next message on Fable. If you send a message while the prompt is open, the turn can end the same way.

In [non-interactive mode](https://code.claude.com/docs/en/headless.md) with the `-p` flag, and in an Agent SDK application that doesn't show the prompt, Claude Code never asks for consent. When a Fable request there would bill to usage credits, Claude Code bills it without asking.

### Setting your model

You can configure your model in several ways, listed in order of priority:

1. **During session**: use `/model <alias|name>` to switch immediately, or run `/model` with no argument to open the picker. See [when Claude Code asks you to confirm the switch](https://code.claude.com/docs/en/prompt-caching.md#switching-models)
2. **At startup**: launch with `claude --model <alias|name>`
3. **Environment variable**: set `ANTHROPIC_MODEL=<alias|name>`
4. **Settings**: configure permanently in your settings file using the `model` field
5. **[Default for new sessions](#set-a-default-model-for-new-sessions)**: set `ANTHROPIC_DEFAULT_MODEL=<alias|name>`

`/model` saves your choice as the default for new sessions by writing the `model` field in your user settings. In the picker:

* `Enter`: switch model and save as your default
* `s`: switch model for this session only and leave your default unchanged. To use a different key, rebind [`modelPicker:thisSessionOnly`](https://code.claude.com/docs/en/keybindings#model-picker-actions)

Typing `/model <name>` directly behaves like `Enter`. To switch for this session only, open the picker with `/model` and press `s` on the model's row.

On an Enterprise plan, when you're logged in with your claude.ai account and save a default with `/model`, Claude Code also records the choice on that account. This requires Claude Code v2.1.280 or later.

* When your admin hasn't set an [organization default model](#organization-default-model), the [Default option](#default-model-setting) can resolve to the recorded model, and when it does, the picker's Default row shows that model's name.
* If [model restrictions](#restrict-model-selection) exclude the recorded model or it isn't available to your account, and your admin hasn't set an organization default model, the Default option resolves as if nothing were recorded.
* If you choose Default or `opusplan` in `/model`, the recorded choice doesn't change.

If you switch models with `/model`, the switch also reaches [subagents that inherit the main conversation's model](https://code.claude.com/docs/en/sub-agents.md#choose-a-model), because Claude Code resolves their model from the one your session is using when Claude starts them. Switch to Opus before Claude delegates research or test runs to one of them, and that work runs on Opus too. To keep a custom subagent on a smaller model, set `model` in its definition.

If you set a model with `/model` in [non-interactive mode](https://code.claude.com/docs/en/headless.md), with the `-p` flag, your choice applies to the current session only. `/model` in that mode requires Claude Code v2.1.205 or later.

In v2.1.144 through v2.1.152, `/model` applied to the current session only and `d` in the picker saved a default.

The `--model` flag and `ANTHROPIC_MODEL` environment variable apply only to the session you launch with them. To run different models in different terminals at the same time, launch each one with its own `--model` flag rather than switching with `/model`.

Prices in the `/model` picker appear when Claude Code talks to the Anthropic API, directly or through an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) that proxies it, and the price on a row is the price of the model that row selects. On [third-party providers](https://code.claude.com/docs/en/third-party-integrations.md) such as Amazon Bedrock and on the [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), your provider or gateway determines what you pay, so picker rows show no price. The price is a display label only; it doesn't affect which model a row selects or what your provider bills. Before v2.1.206, [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) and gateway sessions showed Anthropic list prices, and a row could show the price of a different model than the one it selected.

If you or your organization configure [PreModelSwitch hooks](https://code.claude.com/docs/en/hooks.md#premodelswitch), they run before a requested switch applies and can block it or ask you to confirm. To find out why a hook blocked a switch and what to do, see [Model switch was blocked by a PreModelSwitch hook](https://code.claude.com/docs/en/errors.md#model-switch-was-blocked-by-a-premodelswitch-hook).

If a [managed plugin](https://code.claude.com/docs/en/settings-reference.md#enabledplugins) or its hooks fail to load, you can still switch models. The plugin's PreModelSwitch hooks don't run, so a switch that one of them would have blocked can go ahead. Other PreModelSwitch hooks that loaded still run and can block it. If Claude Code before v2.1.323 refuses the switch with `so organization-managed PreModelSwitch hooks could not be checked`, update Claude Code.

To see what failed, run `/plugin` in your session and open the [**Errors** tab](https://code.claude.com/docs/en/plugins/troubleshooting.md#failed-to-load-hooks-from-and-hooks-that-dont-fire). If nothing is listed there, start a new session with `claude --debug` from your shell and switch to a different model, then read the [debug log](https://code.claude.com/docs/en/hooks.md#debug-hooks). After you fix the plugin, or a [plugin update](https://code.claude.com/docs/en/plugins/install.md#keep-plugins-updated) brings your admin's fix to your machine, run `/reload-plugins` in your session to get its hooks running.

When you switch models through the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) `setModel()` method, through an app such as the [Desktop app](https://code.claude.com/docs/en/desktop.md), or from a device connected through [Remote Control](https://code.claude.com/docs/en/remote-control.md), Claude Code checks the value at the switch:

* **Agent SDK or an app**: with Claude Code v2.1.268 or later, unless Claude Code accepts a model ID locally, as it does for your [custom model option](#add-a-custom-model-option), it confirms the ID with your provider the first time the session switches to it. The confirmation runs on every provider, and an ID your provider doesn't offer is refused at the switch instead of failing on your next request.
* **Remote Control**: on the Anthropic API, Claude Code checks the value locally and sends no request.

See [Model is not a recognized model id](https://code.claude.com/docs/en/errors.md#model-is-not-a-recognized-model-id) and [Model not found](https://code.claude.com/docs/en/errors.md#model-not-found) for the messages.

If you set the model with the `--model` flag, the `ANTHROPIC_MODEL` environment variable, or the `model` setting, Claude Code doesn't reject a mistyped value up front. The session starts, and the first request produces [There's an issue with the selected model](https://code.claude.com/docs/en/errors.md#theres-an-issue-with-the-selected-model). On the Anthropic API, you can see a [warning that suggests the closest name](#fix-a-mistyped-model-name) if the value nearly spells a model name or alias and doesn't start with `claude-`.

For example, start a session on Opus:

```bash theme={null}
claude --model opus
```

Then switch models from within the session:

```text theme={null}
/model sonnet
```

> [!NOTE]
>
> By default, a session you start on the Anthropic API with a Claude Opus 4 or Opus 4.1 ID such as `claude-opus-4-1` runs on the model `opus` resolves to.

Example settings file:

```json theme={null}
{
    "permissions": {
        "allow": ["Bash(npm run lint)"]
    },
    "model": "opus"
}
```

To override a model set in project or managed settings, run `/model`. The project or managed setting reapplies in new sessions.

On platforms that embed Claude Code and set [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars), the host's model configuration takes precedence over managed model settings. A managed `availableModels` allowlist stays in force unless the host supplies its own. [Exceptions to managed settings precedence](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence) says which keys and variables the host overrides.

#### Warnings for retiring models

When your Claude Code version lists a retirement date for the requested model ID on your provider, or remaps that model to a newer one, you see a warning:

* Interactive sessions show it as a startup notice.
* From v2.1.182, [non-interactive mode](https://code.claude.com/docs/en/headless.md) writes it to stderr in the default text output format. With `--output-format json` or `stream-json`, read the actual model from the `modelUsage` field of the [result message](https://code.claude.com/docs/en/headless.md#get-structured-output) instead.

For the current schedule, check the [retirement dates](https://platform.claude.com/docs/en/about-claude/model-deprecations).

#### Which model a resumed session uses

A session you resume with `claude --resume` or `--continue` keeps the model it was saved on, except in cases such as these, where it follows the [priority order](#setting-your-model) instead:

* You set an alias variable such as [`ANTHROPIC_DEFAULT_OPUS_MODEL`](#environment-variables), or [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions) under the conditions listed in its section
* The saved model has been retired or is excluded by [`availableModels`](#restrict-model-selection)
* Your provider uses provider-specific deployment IDs rather than Anthropic model IDs, as Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry do
* Your `model` setting is `haiku` and the session was saved on a Haiku or Sonnet model. For example, once `haiku` resolves to Haiku 5.5, a session saved on Haiku 4.5 resumes on Haiku 5.5.
* Your `model` setting is `opusplan` and the session was saved on an Opus or Sonnet model

To resume on a model you choose, pass `--model` or set `ANTHROPIC_MODEL`.

#### Fix a mistyped model name

Either of these warnings means Claude Code doesn't recognize the model ID you set, and the ID nearly spells a model name or alias it does recognize:

```text theme={null}
⚠ Model "<model>" isn't recognized · did you mean "<suggestion>"?
Claude Code doesn't recognize the model "<model>". Did you mean "<suggestion>"?
```

* **You mistyped the ID**: change it to the suggestion [wherever you set the model](#setting-your-model)
* **The ID is deliberate**: leave it as it is. The session sends it as you wrote it. If the context window Claude Code assumes for it is wrong, [correct the window](#correct-the-window-for-a-gateway-or-custom-model-id)

#### Set a default model for new sessions

Set `ANTHROPIC_DEFAULT_MODEL=<alias|name>` to choose the model your sessions start on by default. Requires Claude Code v2.1.236 or later.

Claude Code starts a new session on the variable's model only when none of these selects a model:

* The `--model` flag
* `ANTHROPIC_MODEL`
* A `model` value in any settings file, including the choice you save with `/model`
* An [organization default model](#organization-default-model)

A choice you save with `/model` takes precedence over the variable on later launches too. With `ANTHROPIC_MODEL` set instead, Claude Code returns to that variable's model on the next launch, whatever you saved with `/model`.

Claude Code also resolves the Default option to the variable's model, unless an organization default model applies. When the Default option resolves to the variable's model, the Default row in the `/model` picker shows the label Set by ANTHROPIC\_DEFAULT\_MODEL.

Claude Code ignores the variable in these cases, and the Default option resolves as if you hadn't set it:

* You set it to `default`, `inherit`, `opusplan`, or `haiku`
* [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) is on
* Your organization's [model restrictions](#restrict-model-selection) exclude the model
* The model isn't available to your account

> [!NOTE]
>
> If you set `ANTHROPIC_DEFAULT_MODEL` to `opus` or `sonnet` and your organization excludes version 5.6 of that model, Claude Code can use the newest allowed version instead.

When `ANTHROPIC_DEFAULT_MODEL` sets your starting model, [resumed sessions](#which-model-a-resumed-session-uses) start on that model too.

#### A new session starts on a different model than you picked

If a new session doesn't start on the model you picked with `/model`, check these causes:

* **You picked it for one session**: pressing `s` in the picker or starting with `--model` lasts one session. Press `Enter` in the picker to save a default.
* **Another setting takes priority**: check project and managed settings, `ANTHROPIC_MODEL` in your shell, and your [organization default](#organization-default-model).
* **Your choice didn't save**: see [A change you made in Claude Code is lost in new sessions](https://code.claude.com/docs/en/settings.md#a-change-you-made-in-claude-code-is-lost-in-new-sessions).
* **You resumed a session**: see [which model it uses](#which-model-a-resumed-session-uses).
* **A newer model replaced your pick**: to stay on one version in the terminal, save its full ID with a command such as `/model claude-opus-5-5`.

#### Claude Code switches back after you pick a model

If you see a `Switched back to` message like the following, your cloud provider or [LLM gateway](https://code.claude.com/docs/en/llm-gateway) refused Claude Code's test request for the model you picked:

```text theme={null}
Switched back to Opus 4.8 because Opus 5.5 is not available to you on Amazon Bedrock
API error: 403 ...
```

To use the model you picked, resolve the error at the end of the message, then pick it again or run `/model` with your provider's ID for it. For access and permissions, see the setup guide for [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md), [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md), or [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md).

## Restrict model selection

Administrators can use `availableModels` in [managed or policy settings](https://code.claude.com/docs/en/managed-settings.md) to restrict which models users can select. Each entry matches one of these:

* A model family such as `sonnet`
* A version prefix such as `claude-sonnet-4-5`. It also matches later model IDs that extend it with another segment. For example, `claude-fable-5` permits Fable 5, Fable 5.1, and Fable 5.2, while `claude-fable-5-1` permits Fable 5.1 only
* A full model ID such as `claude-sonnet-4-5-20250929`

To block a model the list permits, or to make each model ID entry permit only the version it names, see [Block specific models or versions](#block-specific-models-or-versions).

On platforms that embed Claude Code and set [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars), the host's model configuration takes precedence over managed model settings, while a managed `availableModels` allowlist stays in force unless the host supplies its own; [Exceptions to managed settings precedence](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence) says which keys and variables the host overrides.

When `availableModels` is set, the allowlist applies to these model selections:

* **Main session model**: `/model`, the `--model` flag, the `ANTHROPIC_MODEL` environment variable, the `model` setting, [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions), and the model restored when [resuming a session](#setting-your-model)
* **Alias resolution**: the `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL`, and `ANTHROPIC_DEFAULT_FABLE_MODEL` environment variables cannot redirect an allowed alias to a model outside the list
* **Fast mode**: `/fast` refuses to turn on fast mode when that would switch to a model outside the list, with the message "is not in your organization's allowed models"
* **Subagent and teammate models**: the `model` field in [subagent](https://code.claude.com/docs/en/sub-agents.md#choose-a-model) frontmatter, the Agent tool's `model` parameter, [agent team](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models) teammate models, `CLAUDE_CODE_SUBAGENT_MODEL`, and, on v2.1.197 and earlier, the model picker in the `/agents` wizard&#x20;
* **Skill and command models**: the `model` frontmatter in [skills and commands](https://code.claude.com/docs/en/skills.md). To stop a skill or command from running on a [Default model](#default-model-behavior) that your list excludes, also set [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model)
* **Advisor model**: the configured [`advisorModel`](https://code.claude.com/docs/en/advisor) setting and the `--advisor` flag
* **Background agent model**: the model selected in the [dispatch picker](https://code.claude.com/docs/en/agent-view.md#set-the-model-effort-and-fast-mode)

On the Anthropic API and [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md), a model family alias, `opus`, `sonnet`, `haiku`, or `fable`, resolves to its usual model when the allowlist permits that model. When the allowlist blocks that model, Claude Code substitutes the newest version of the family that the allowlist permits and shows a notice naming both the requested and substituted models. With `["sonnet", "claude-opus-4-6"]`, for example, both `/model opus` and `--model opus` select Claude Opus 4.6, the newest permitted Opus. Before v2.1.205, an alias whose newest released version was outside the list was rejected or replaced like any other blocked selection, even when the list permitted an older version.

The substitution needs a permitted version to land on: when the allowlist permits no version of the alias's family, the alias follows the rejection and replacement behavior below like any other blocked value.

When a selection stays blocked, Claude Code handles it according to where the model was set:

* **`/model`**: Claude Code rejects the switch with an error
* **`--model` flag, `ANTHROPIC_MODEL`, or the `model` setting**: Claude Code replaces the value at startup with a warning naming both the requested and substituted models, and the session starts on the default model
* **[`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)**: Claude Code ignores the variable
* **Subagent or teammate override**: Claude Code runs the subagent or teammate on a fallback model rather than failing the request. See [When an allowlist blocks a subagent model](https://code.claude.com/docs/en/sub-agents.md#when-an-allowlist-blocks-a-subagent-model) for the subagent fallback and [Specify teammates and models](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models) for the teammate fallback.

  In interactive sessions, Claude Code warns you when it substitutes a top-level subagent's model. It doesn't report a teammate's fallback.

  Where the newest-permitted-version substitution above operates, a blocked family alias follows it instead. Before v2.1.222, an alias fell back like any other blocked value on every provider
* **Skill or command override**: Claude Code ignores an override that stays blocked, and the skill or command runs on the session model. A skill or command that [runs in a subagent](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent) follows the subagent behavior above instead
* **`advisorModel` setting**: the advisor is disabled for the session
* **`--advisor` flag**: Claude Code exits with an error at launch. In a [background session](https://code.claude.com/docs/en/agent-view.md), it starts the session without the advisor instead of exiting
* **`CLAUDE_CODE_AUTO_MODE_MODEL`**: Claude Code ignores the variable and picks the model for its [auto mode classifier requests](https://code.claude.com/docs/en/permission-modes.md#default-classifier-model) as if you hadn't set it

Claude Code hides excluded models from the `/model` picker. Whether a model ID you list also gets a row of its own differs by provider:

* **Anthropic API, [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md), [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), or an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) set through `ANTHROPIC_BASE_URL`**: an Anthropic model ID you list that has no built-in picker row appears as its own labeled row. Claude Code adds such a row for Opus, Sonnet, and Haiku versions, such as an older version that the list pins. If you set `replaceBuiltInOptions` in a [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) lineup, that row doesn't appear. Before v2.1.199, such an ID was selectable only by typing `/model <id>`.
* **Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry**: unless a model ID you list starts with `anthropic.`, Claude Code doesn't add a row for it. [Mantle model IDs](#mantle-model-ids) carry that prefix. To show a listed version that has no built-in row, also add it to a [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) lineup, which accepts IDs in your provider's format.

When Claude Code changes models on your behalf, it avoids excluded models in most of these cases:

* **[Fallback model chains](#fallback-model-chains)**: entries outside the allowlist are dropped
* **Plan-mode upgrades**: an upgrade to an excluded model [uses an allowed version or stays on the session's model](#opusplan-model-setting)
* **[Automatic model fallback](#automatic-model-fallback)**: your session switches only to an allowed model or your [Default model](#default-model-behavior)
* **[Auto mode classifier](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)**: when the allowlist excludes the [default classifier model](https://code.claude.com/docs/en/permission-modes.md#default-classifier-model), classifier requests that would use that model run on the session model, or an Opus model in [Fable](#work-with-fable) sessions. On providers other than the Anthropic API, that Opus fallback runs on the model you set in `ANTHROPIC_DEFAULT_OPUS_MODEL` or otherwise on Opus 5, without consulting the allowlist. Requires Claude Code v2.1.210 or later
* **[Fast mode](https://code.claude.com/docs/en/fast-mode.md)**: enabling fast mode is refused when the model the session would run on afterward is outside the allowlist
* **Availability fallback on [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-your-organization-enforces-a-model-allowlist), [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#when-your-organization-enforces-a-model-allowlist), and Microsoft Foundry**: Claude Code can choose a replacement model outside a [prefix-matched](https://code.claude.com/docs/en/settings-reference.md#availablemodelsmatch) allowlist. To keep the replacement on the allowlist, also set [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) in managed settings.

This example puts the Sonnet and Haiku families on the allowlist:

```json theme={null}
{
  "availableModels": ["sonnet", "haiku"]
}
```

### Surface coverage

Every surface enforces the allowlist it receives. Which delivery mechanism reaches each surface differs:

| Delivery mechanism | CLI and IDE | Desktop local sessions | Web, mobile, and cloud sessions | Agent SDK and non-interactive | Cowork |
| :- | :- | :- | :- | :- | :- |
| [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) from the admin console | Enforced | Enforced | Enforced, but not delivered to [Claude Tag](https://claude.com/docs/claude-tag/overview) sessions or to sessions on a self-hosted runner that [uses Amazon Bedrock or Google Cloud's Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api) | Enforced | Not delivered. See [When the allowlist limits Cowork](#when-the-allowlist-limits-cowork). |
| [MDM or managed settings files](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms) | Enforced | Enforced | Not delivered in Anthropic-hosted environments; in [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments), enforced from the runner image per [how Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) | Enforced | Enforced where deployed |

* [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), including those you start from the Desktop app, run on Anthropic-managed VMs by default: settings deployed to your device do not reach them, so deliver the allowlist through server-managed settings. Sessions your organization routes to a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) run on your own compute and also read the managed settings file in the runner image. [How Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) says when that file applies. A mid-session model switch in a cloud session is rejected when the requested model is excluded by the allowlist. When the `availableModels` list in your server-managed settings is non-empty, the server rejects a request to start a cloud session at claude.ai/code or from the Desktop app on a model the list excludes.
* [Claude Tag](https://claude.com/docs/claude-tag/overview) sessions run in cloud environments but don't receive server-managed settings; in a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments), they still read the managed settings file in the runner image. To set the model for those sessions, see [Choose the model for a scope](https://claude.com/docs/claude-tag/admins/customize#choose-the-model-for-a-scope) in the Claude Tag admin guide.
* Cowork, the agentic-work tab in the Claude Desktop app, runs its sessions on Claude Code but, by design, does not receive server-managed settings from the claude.ai admin console. claude.ai can [apply the `availableModels` list in those settings to Cowork](#when-the-allowlist-limits-cowork).
* A managed settings file applies to Cowork sessions when it is present where the session runs; remote Cowork sessions run on Anthropic-managed VMs, where a device-deployed file is not present.
* For sessions on [third-party providers](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability) such as Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md), deliver the allowlist through MDM or managed settings files.
* Delivery from the admin console requires the session to fetch with an [eligible login](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability) to your organization or an OAuth token issued for it. For fleets that authenticate with API keys, whether configured directly or generated by an [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) script, deliver the allowlist through MDM or managed settings files.
* The Desktop Code tab also hosts [SSH sessions](https://code.claude.com/docs/en/desktop-ssh.md), which run on a remote host. They read that host's managed settings file unless a [higher-ranked source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources), such as server-managed settings, takes priority. See [Desktop managed settings](https://code.claude.com/docs/en/desktop.md#managed-settings).
* Claude Code's model pickers on claude.ai and in the Desktop app hide or grey out models excluded by your organization's allowlist. The picker state is a convenience for users; it doesn't enforce the allowlist.

#### When the allowlist limits Cowork

Your plan decides whether the `availableModels` list in your [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) limits Cowork:

* **Team plans**: claude.ai applies a non-empty list to Cowork.
* **Enterprise plans**: on November 30, 2026, claude.ai stopped applying the list to Cowork sessions and to conversations in the [new unified Claude experience](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization). Claude Code outside Cowork still follows the list.

To keep a model out of Cowork and unified conversations on an Enterprise plan, disable it in [**Organization settings > Models**](https://claude.ai/admin-settings/models). This sets an [organization model restriction](#organization-model-restrictions).

The Models page has these limits:

* It has no switch for Haiku models or for a model that isn't generally available.
* You can't disable a model there for one product alone.
* If you see a setting for the [**Auto** option](https://support.claude.com/en/articles/18415222) and turn it on, members who get Auto can still use disabled models that it covers in Chat and Cowork.

On a Team plan, members meet the `availableModels` list in Cowork's picker and in sessions that run remotely:

* **Model picker**: Cowork's picker normally hides or greys out the models outside the list, wherever the session runs
* **Remote Cowork sessions**: the server also checks the model a user picks, and rejects one outside the list
* **Unified conversations**: a conversation in the new unified Claude experience isn't checked until it runs in a remote Cowork session, for example to run code or work with files. One that moves there on a model outside the list normally switches to a listed model with no notice. There, a pick outside the list fails, normally with a message starting `Your organization's settings don't allow this model here`.
* **Sessions on the user's machine**: the list isn't enforced beyond the picker. [Where and when a policy applies](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies) covers which device policy reaches those sessions.

### Default model behavior

With the default prefix matching, `availableModels` on its own can leave the Default option on the system's [runtime default](#default-model-setting) for the account until you also set [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model). If that default is a model you intend to restrict, set `enforceAvailableModels` as well, or [block that model](#block-specific-models-or-versions).

With `availableModels: []`, named model selections are blocked and `enforceAvailableModels` has no effect.

### Enforce the allowlist for the Default model

To extend your allowlist to the [Default option](#default-model-setting), set `enforceAvailableModels: true` in managed settings alongside a non-empty `availableModels` list. For [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) sessions, follow [Start sessions on a model the policy allows](https://code.claude.com/docs/en/claude-apps-gateway-config.md#start-sessions-on-a-model-the-policy-allows) instead.

This example enforces a list of Sonnet and Haiku models:

```json theme={null}
{
  "availableModels": ["sonnet", "haiku"],
  "enforceAvailableModels": true
}
```

If `availableModels` excludes the [default model](#default-model-setting) for a member's account type, Default switches to the first listed model that the member can use. An excluded Opus or Sonnet 5.6 default switches to version 5.5 instead, if the list permits it.

> [!WARNING]
>
> Keep at least one model in `availableModels` that every member can use. Otherwise, with the default [prefix matching](https://code.claude.com/docs/en/settings-reference.md#availablemodelsmatch), a member who uses Default can run a model outside the list.

Deploy `availableModels` and `enforceAvailableModels` together in the highest-ranked managed source you deliver. By default Claude Code reads only that source, so it ignores a pair in a managed settings file when the admin console delivers any settings. Under the opt-in merge in [how Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources), Claude Code still ignores a `modelOverrides` map from a source ranked below the one that sets `availableModels`.

### Control the model users run on

The `model` setting is an initial selection, not enforcement. It sets which model is active when a session starts, but users can still open `/model` and pick Default, which resolves to the system's [runtime default](#default-model-setting) regardless of what `model` is set to, unless [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) or the [keys that block specific versions](#block-specific-models-or-versions) apply to it.

To fully control the model experience, combine these settings:

* **`availableModels`**: restricts which named models users can switch to
* **`enforceAvailableModels`**: extends the `availableModels` allowlist to the Default option
* **`deniedModels`** and **`availableModelsMatch`**: [block specific versions](#block-specific-models-or-versions) that an `availableModels` entry would otherwise permit
* **`model`**: sets the initial model selection when a session starts
* **`ANTHROPIC_DEFAULT_SONNET_MODEL`** / **`ANTHROPIC_DEFAULT_OPUS_MODEL`** / **`ANTHROPIC_DEFAULT_HAIKU_MODEL`** / **`ANTHROPIC_DEFAULT_FABLE_MODEL`**: control what the `sonnet`, `opus`, `haiku`, and `fable` aliases resolve to, and which version the [account-type default](#default-model-setting) uses

This example starts users on Sonnet 5, limits the picker to Sonnet 5.x and Haiku, and ensures Default resolves to a model on the allowlist:

```json theme={null}
{
  "model": "claude-sonnet-5",
  "availableModels": ["claude-sonnet-5", "haiku"],
  "enforceAvailableModels": true,
  "env": {
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5"
  }
}
```

Without `enforceAvailableModels` or the `env` block, a user who selects Default in the picker gets the [runtime default](#default-model-setting) rather than the version pinned in `model`. Use `enforceAvailableModels` alone when restricting model families is enough; add the `env` block when you also need to pin which version a permitted alias such as `sonnet` resolves to.

### Merge behavior

When the managed settings Claude Code applies define `availableModels`, that list alone applies, apart from a [host platform that supplies its own](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence): entries in user, project, or local settings cannot extend it, and Claude Code never merges `availableModels` across managed sources either; [how Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) says which source's list applies. Otherwise, lists from user, project, and local settings are [concatenated and deduplicated](https://code.claude.com/docs/en/settings.md#settings-precedence) like other array settings. Before Claude Code v2.1.175, entries from lower-precedence scopes merged into the managed list instead of being replaced by it.

Within the effective list, an entry naming a specific model in a family, whether a version prefix or a full model ID, disables that family's wildcard entry. For example, with `["sonnet", "claude-sonnet-4-5"]`, users can pick only the model IDs that `claude-sonnet-4-5` [matches](#restrict-model-selection), not every Sonnet model.

### Mantle model IDs

Entries in `availableModels` that start with `anthropic.` are added to the `/model` picker as custom options. This is an exception to the alias matching described in [Pin models for third-party deployments](#pin-models-for-third-party-deployments). With the [Amazon Bedrock Mantle endpoint](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint) enabled, Claude Code routes the entries that match the Mantle format to that endpoint. The setting still restricts the picker to listed entries, and a Mantle ID embeds a family name, so it counts as a specific entry and disables that family's wildcard: alongside any Mantle IDs, list the version prefixes or full IDs you want to keep selectable. See [Merge behavior](#merge-behavior).

### Block specific models or versions

An `availableModels` entry such as `claude-opus-5` also permits later releases that extend it, such as Opus 5.5, as soon as Claude Code supports them. Two managed settings let you hold a release back, and both require Claude Code v2.1.283 or later:

* [`deniedModels`](https://code.claude.com/docs/en/settings-reference#deniedmodels): list the models to block. A listed model is blocked even when `availableModels` permits it, and the key also works with no allowlist at all. A release that no entry blocks stays permitted
* [`availableModelsMatch`](https://code.claude.com/docs/en/settings-reference#availablemodelsmatch): set it to `"exact"` so that each model ID in `availableModels` permits only the version it names. A newer version of a listed model ID then stays blocked until you add it to the list

Earlier versions ignore both keys, so also set [`requiredMinimumVersion`](https://code.claude.com/docs/en/settings-reference#requiredminimumversion) to keep those versions from starting.

This example permits Opus and Sonnet models and blocks Opus 5.5 in every spelling, including dated and provider-specific IDs:

```json theme={null}
{
  "availableModels": ["opus", "sonnet"],
  "deniedModels": ["claude-opus-5-5"]
}
```

A blocked model, whether `deniedModels` names it or an `"exact"` list omits it, is treated as a blocked selection everywhere [the allowlist applies](#restrict-model-selection). It is hidden from the `/model` picker, and `/model <name>` rejects it. If you name a blocked model ID with `--model`, `ANTHROPIC_MODEL`, or the `model` setting, Claude Code drops it at startup and resolves the Default option instead. If a [hook](https://code.claude.com/docs/en/hooks.md) or background request names a model that `deniedModels` blocks, such as an agent hook's `model` field, that request runs on the session's model instead.

The `deniedModels` and `availableModelsMatch` settings also apply to the Default option. If either one blocks the default model and you don't [enforce an allowlist](#enforce-the-allowlist-for-the-default-model), Claude Code steps down in this order:

1. An unblocked version of the same model family
2. A permitted model in a lower-cost family: Sonnet, then Haiku
3. The first `availableModels` entry that names a permitted model

If no step finds a model, a session on the Default option [refuses to start](https://code.claude.com/docs/en/errors.md#managed-settings-block-the-default-model) with an error that names the key to fix. An `"exact"` list affects the Default option only when the managed `availableModels` list names at least one model or family.

Set `deniedModels` and `availableModelsMatch` in managed settings. Claude Code ignores them anywhere else, with a warning.

### Organization model restrictions

Organization admins on Claude Enterprise plans restrict which models members can run by disabling individual models in the claude.ai admin console. This restriction is delivered with the account's entitlements when Claude Code authenticates, separate from any `availableModels` list in settings, and the server enforces the same restriction independently when a session is created. Requires Claude Code v2.1.187 or later.

The restriction applies when a member signs in or uses their own API key. Organization-scoped credentials, such as organization service keys, are not tied to a user, so the restriction does not apply to them.

The Claude Console has no model restriction control. Organizations without a Claude Enterprise plan, including those whose members authenticate through the Anthropic API, restrict models with [`availableModels`](#restrict-model-selection) in [managed settings](https://code.claude.com/docs/en/managed-settings.md) instead, adding [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) to cover the Default option. [Surface coverage](#surface-coverage) says how each surface receives and enforces these settings.

A restricted model is hidden from the `/model` picker. Selecting it by name with `--model`, the `ANTHROPIC_MODEL` environment variable, or the `model` setting shows the notice `Model "<name>" is restricted by your organization's settings. Using <model> instead.` and the session starts on an allowed model. Typing `/model <name>` for a restricted model is rejected with `Model '<name>' is restricted by your organization's settings. Run /model to choose a different model.` and the session keeps its current model.

A [model family alias](#restrict-model-selection) such as `opus` resolves to its usual model when the organization permits it. When the organization restricts that model, Claude Code substitutes the newest version of the family that the organization permits, with the same substitution notice. `/model <alias>` is rejected only when every version of its family is restricted; an alias set with `--model`, `ANTHROPIC_MODEL`, or the `model` setting is still replaced at startup in that case. Before v2.1.205, a family alias was substituted or rejected based on its newest released version alone, even when an older version was allowed.

Restrictions apply org-wide or per role:

* If you disable a model at the organization level, members lose access to it. In Chat and Cowork, the [setting for **Auto**](#when-the-allowlist-limits-cowork) can override that.
* Role-level access grants different models to different custom roles, and a member who holds several roles can use any model that one of their roles grants.
* Haiku models are always available and can't be disabled, so every member keeps at least one usable model.
* An access change takes effect on new requests within about a minute; the `/model` picker reflects it the next time a session starts.

Both restrictions apply together: a model is selectable only when it is permitted by `availableModels` and not restricted by the organization. Organization restrictions reach sessions on the Anthropic API and [LLM gateway](https://code.claude.com/docs/en/llm-gateway) deployments only. With a [gateway credential](https://code.claude.com/docs/en/llm-gateway#subscriptions-and-gateways), with [company sign-in](https://code.claude.com/docs/en/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts), or on any other provider, use `availableModels` instead.

## Organization default model

Organization admins on Claude Enterprise plans can set a default model for Claude Code members from the claude.ai admin console, for the whole organization or per custom role. When one is set, the Default option resolves to that model. Requires Claude Code v2.1.196 or later.

The Default row in the `/model` picker shows the organization default's name with the label Org default. The label reads Org default whether the admin set the default for the whole organization or for your role. A role default covers members of that custom role and takes precedence over the organization-wide default; when several of your roles set different defaults, the most capable model applies.

The organization default is a starting point, not a restriction. These selections take precedence over it:

* the `--model` flag and the `ANTHROPIC_MODEL` environment variable
* a `model` value in [managed settings](https://code.claude.com/docs/en/managed-settings.md) or supplied through `--settings`
* a `model` value in your user, project, or local settings, including a model you save with `/model`

Admins can also configure the organization default to override user selection. With override on, it takes precedence over the `model` value in user, project, and local settings. A model you save with `/model` then applies for the current session, and the organization default returns in new sessions. When your selection differs, `/model` shows `Your organization's default (<model>) applies on restart`.

In the terminal, a new session still starts on the model that the `--model` flag, `ANTHROPIC_MODEL`, managed settings, or `--settings` sets, even with override on. To limit which models members can select, use [organization model restrictions](#organization-model-restrictions) or [`availableModels`](#restrict-model-selection).

Claude Code picks up an admin's change to the organization default at launch:

* **With a session open**: Claude Code reads the organization default once at startup, so a default the admin changes mid-session takes effect on the next launch.
* **With a saved model**: when the organization default doesn't override user selection, the first interactive launch after that default changes can clear the `model` key from your user settings once, so the new default applies.

The organization default passes through these restriction checks before it is adopted:

* with the default prefix matching and [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) set, an organization default outside the [`availableModels`](#restrict-model-selection) allowlist is remapped to a model on that list
* an organization default that [organization model restrictions](#organization-model-restrictions) deny for your account is replaced by the newest allowed model in its family, or a lower-cost family when every version of it is restricted
* for an organization default that `deniedModels` or an `"exact"` list blocks, see [Block specific models or versions](#block-specific-models-or-versions)
* an organization default that isn't available to your account at all is skipped, and the Default option resolves as it would [without an organization default](#default-model-setting)

As of v2.1.199, when the organization default is a different model family from your account type's usual default, the `/model` picker keeps a separate row for that usual family, so you can still switch to it for a session. In v2.1.196 through v2.1.198 that row is missing from the picker.

The organization default reaches only sessions authenticated with the Anthropic API. To set a default anywhere else, including [LLM gateway](https://code.claude.com/docs/en/llm-gateway) deployments, use the `model` key in [managed settings](https://code.claude.com/docs/en/managed-settings.md) instead.

## Organization effort limits

Your organization can cap the [effort level](#adjust-effort-level) in two ways. On a Claude Enterprise plan, organization admins set per-role effort limits, described below. On any plan and any provider, including Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry, the [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) managed setting caps effort on the client instead. When both apply to a model, the lower cap applies.

Organization admins on Claude Enterprise plans can set a maximum [effort level](#adjust-effort-level) per model for each custom role, alongside role-level [organization model restrictions](#organization-model-restrictions). Requires Claude Code v2.1.195 or later.

* Levels above the cap aren't offered in the `/effort` picker, and naming a higher level with `--effort` or `/effort` runs at the cap instead. If you start a plain-text `--print` run with `--effort` above the cap, a warning on stderr names the requested and applied levels. In interactive sessions, with `json` or `stream-json` output, or in background agents, that warning goes to the [debug log](https://code.claude.com/docs/en/errors.md#configuration-warnings) instead.
* Caps are per model, so switching models can change which levels are available.
* When several of your roles grant the same model, the least restrictive cap applies.
* If you see `Your organization limits effort for <model>` and need the higher level, ask an organization admin to raise the limit, then restart Claude Code.
* If a request fails with `API Error: 400 Invalid effort level`, update to v2.1.314 or later and restart. If it still fails, remove any `output_config.effort` key from [`CLAUDE_CODE_EXTRA_BODY`](https://code.claude.com/docs/en/env-vars#variables).

Effort limits are delivered together with [organization model restrictions](#organization-model-restrictions) and reach the same sessions.

## How Claude Code picks a model for `default` and `opusplan`

With the `default` alias, Claude Code picks a model for your account and provider. With the `opusplan` alias, it can switch models when you enter or leave [plan mode](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode).

### `default` model setting

This table shows the default model for each account type:

| Account type | Default model |
| :- | :- |
| Pro, Max, Ultra, Team, and Anthropic API | Opus 5.6 |
| Enterprise | Opus 5.5. To select Opus 5.6, [your organization must allow it](#organization-model-restrictions) |
| Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), and Google Cloud's Agent Platform | Opus 5.6 |
| Amazon Bedrock | Opus 5.6, or an earlier Opus on Mantle or where [your region keeps an older version](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region) |
| [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) | The [Opus or Sonnet version that the gateway sets](https://code.claude.com/docs/en/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) |
| Microsoft Foundry | Sonnet 5.6 |
| A token from [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) on a machine with no saved login, such as a CI runner | Sonnet 5.6 |

On the Anthropic API, including subscription plans, new sessions that default to Opus 5.6 can start on Opus 5.5 if you have [fast mode](https://code.claude.com/docs/en/fast-mode.md#opus-5-6-and-fast-mode) on.

When an admin has set an [organization default model](#organization-default-model), `default` resolves to that model instead of the account-type default above. Requires Claude Code v2.1.196 or later. `default` can also resolve to the model you set with [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions), under the conditions listed in its section, or to the model [recorded on your account](#setting-your-model).

When managed settings [enforce the allowlist](#enforce-the-allowlist-for-the-default-model), `default` can resolve to another model in `availableModels`. An organization default also passes through [restriction checks](#organization-default-model).

### `opusplan` model setting

The `opusplan` model alias provides an automated hybrid approach:

* **In plan mode**: uses `opus` for complex reasoning and architecture decisions
* **In execution mode**: automatically switches to `sonnet` for code generation and implementation

To request the [1M context window](#extended-context) where `opus` and `sonnet` don't have it by default, [set the model](#setting-your-model) to `opusplan[1m]`, for example with `/model opusplan[1m]`.

On the Anthropic API and [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md), if the [`availableModels` setting](#restrict-model-selection) blocks the version you would plan with, plan mode uses a different model:

* **`opusplan`**: the newest allowed Opus version, such as Opus 4.6 with `["sonnet", "claude-opus-4-6"]`, as long as the list also allows your default Sonnet version. If no version qualifies, plan mode uses Sonnet.
* **`haiku`, which uses Sonnet in plan mode**: the newest allowed Sonnet version, as long as the `haiku` alias itself is allowed. If no version qualifies, plan mode uses Haiku.

On Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and Mantle, plan mode stays on the session's model if you [pinned](#pin-models-for-third-party-deployments) the blocked version.

## Fallback models

Claude Code can move a request to another model when [your model is unavailable](#fallback-model-chains) or when [a safety classifier flags the request](#automatic-model-fallback).

### Fallback model chains

When the primary model is overloaded, unavailable, or returns another non-retryable server error, Claude Code can switch to a fallback model instead of failing the request. Claude Code can also switch when [a model isn't available to your account](#when-a-model-is-not-available-to-your-account).

If an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) rejects a request with its own 400, 401, 402, or 403 error, Claude Code can also move to a fallback model. The following errors leave you on the current model:

* Rate-limit and transport errors
* Authentication and request-size errors from the Anthropic API
* A [denial by your organization's policy check](https://code.claude.com/docs/en/errors.md#automatic-retries)

Configure one or more fallback models and Claude Code tries them in order. In an interactive session, you see a notice when Claude Code switches models. Claude Code uses the fallback model for the current turn only, so your next message tries the primary model first again. Claude Code caps chains at three models after duplicate removal and ignores extra entries.

Set a chain for one session with the `--fallback-model` flag, which accepts a comma-separated list:

```bash theme={null}
claude --fallback-model sonnet,haiku
```

To persist a chain across sessions, set `fallbackModel` in [settings](https://code.claude.com/docs/en/settings.md) as an array:

```json theme={null}
{
  "fallbackModel": ["claude-sonnet-5", "claude-haiku-5-5"]
}
```

The `--fallback-model` flag takes precedence over the `fallbackModel` setting. Each entry accepts a model name or alias, and `"default"` expands to the default model.

Claude Code doesn't confirm the chain at startup and `/status` doesn't display it. The notice shown when a switch happens is the first visible sign that a fallback is configured.

#### Which entries Claude Code tries

When a request fails over, Claude Code tries each entry in order until one accepts it. An entry that can't be reached either, such as a retired model pinned in settings, fails over to the next one the same way. Claude Code leaves an entry out in these cases:

* **Outside the allowlist**: Claude Code drops any entry not permitted by [`availableModels`](#restrict-model-selection) when it reads the chain.
* **Smaller context window during compaction**: the chain also covers [compaction](https://code.claude.com/docs/en/context-window.md#what-survives-compaction), but Claude Code won't fall back to a model with a smaller context window than the primary's, since summarizing there would cut off part of the conversation first. If every fallback is smaller, compaction shows the original error and you can retry.
* **Not supported in auto mode**: in [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode), and in plan mode while the classifier reviews commands, Claude Code skips models that auto mode doesn't support. Include a supported model if you use either mode.

Claude Code also applies the chain to [subagents](https://code.claude.com/docs/en/sub-agents.md). When a subagent's request fails over, Claude Code tries your configured fallback models in order, and the subagent continues on the model that accepts the request. Your session's model is unchanged.

#### When a model is not available to your account

If you see `Switched to <fallback> because <model> is not available`, Claude Code retried your request on another model. Claude Code can switch without a [fallback model chain](#fallback-model-chains) when the Anthropic API, [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-model-is-disabled-mid-session), [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#when-a-model-is-disabled-mid-session), or Microsoft Foundry refuses the model. To pick a model that your account can use, run [`/model`](#setting-your-model).

On v2.1.354 or later, Claude Code can also switch when [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md) refuses the model.

To have the request fail instead, set [`CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1`](https://code.claude.com/docs/en/env-vars) and remove any chain you configured.

### Automatic model fallback

If a model's [safety classifiers](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#feature-availability) flag your request, most often for cybersecurity or biology content, Claude Code can re-run it on a fallback model. For a model that is overloaded or unavailable, see [Fallback model chains](#fallback-model-chains).

This table shows the fallback model on the Anthropic API for each [refusal category](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories):

| Your model | Cybersecurity | Biology | [Cryptanalysis](#fallback-for-cryptanalysis-flags) | LLM research (`frontier_llm`) |
| :- | :- | :- | :- | :- |
| Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
| Fable 5.1 or Fable 5 | Opus 4.8 | Opus 5 | Not flagged | Opus 5 |
| Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
| Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
| Opus 5 | Opus 4.8 | No fallback | Not flagged | No fallback |
| Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |
| Sonnet 5.5 | Sonnet 5 | No fallback | Not flagged | Sonnet 5 |

**No fallback** means the request ends with a refusal. If your account can't use the listed model, the request re-runs on another model or ends with a refusal. Cryptanalysis fallback requires Claude Code v2.1.345 or later.

On Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry, Claude Code resolves these targets through your deployment's model IDs instead. See [Enable fallback on Bedrock, Agent Platform, and Foundry](#enable-fallback-on-bedrock-agent-platform-and-foundry).

When Claude Code switches a flagged request to the fallback model for its category, it re-runs the request on that model. In your main conversation, it shows a notice in the transcript. To be asked first, see [Ask before switching](#ask-before-switching). If an allowlist restricts your models, see [Restrict model selection](#restrict-model-selection) for which models your session can switch to.

After a fallback, the session continues on the fallback model. To return to your original model, run [`/model`](#setting-your-model).

#### Effort level after a fallback

When Claude Code switches your session to the fallback model, it keeps the effort level the flagged request ran at. For example, a session on Opus 5.5 at its default `medium` that falls back to Opus 4.8 stays at `medium`, although Opus 4.8 defaults to `high`.

A different level applies in cases such as these:

* **Your own change**: once you choose an effort level, pick a model in `/model`, or resume the session later, the flagged request's level no longer carries over.
* **Effort set for one turn**: if you raised the flagged turn with `ultrathink`, or a skill's `effort` frontmatter set its level, that level applies to that turn. Later turns run at the level the [effort resolution order](#adjust-effort-level) gives the fallback model.

To see the level set for your session after a fallback, run `/effort status`. To change it, run `/effort`.

#### Fallback for cryptanalysis flags

If you see the line `` Details: `[cryptanalysis]` `` in a refusal message, safeguards flagged your request in the [`cryptanalysis` refusal category](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories#cryptography-research). The category covers research aimed at breaking widely used cryptography. The [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude) doesn't lift flags for this research.

For the model that your request re-runs on, see the table in [Automatic model fallback](#automatic-model-fallback).

#### Check what triggered fallback

Fallback can trigger on the first request of a session, before you send anything unusual, because the first request carries workspace context such as your CLAUDE.md content and git status. A repository that contains security or biology material can trip the classifier on that context alone.

To check whether customizations are the trigger, start a session with `claude --safe-mode`, which [disables your customizations](https://code.claude.com/docs/en/debug-your-config.md#test-against-a-clean-configuration), such as CLAUDE.md, skills, MCP servers, and hooks. Git status and directory names are still included.

#### Ask before switching

To decide what happens each time a request is flagged, run `/config`, select **Switch models when a message is flagged**, and choose **Ask each time**. You can also set [`switchModelsOnFlag`](https://code.claude.com/docs/en/settings-reference#switchmodelsonflag) to `false` in your settings file. Claude Code then pauses at a flagged request that would switch models and gives you two options: switch to the fallback model, or edit the prompt and retry.

The first time a flagged request would switch models in an interactive session, Claude Code may ask whether to switch automatically from then on. It asks only if you haven't set `switchModelsOnFlag`, and it saves your choice as that key in your user settings.

If you choose to stay on the current model instead, the saved value is `false`, the same as **Ask each time**. If you dismiss the question, Claude Code saves nothing and asks again the next time a flagged request would switch models.

When you've chosen **Ask each time**, some cases behave differently:

* When the flagged category has no fallback model, such as a biology flag on Opus 5 or Sonnet 5.5, Claude Code doesn't show the prompt and the request ends with the refusal.
* In [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) on the mobile app, editing and retrying is not supported. Switch models, or continue the session from a desktop browser or the desktop app.
* In [non-interactive mode](https://code.claude.com/docs/en/cli-reference.md#cli-flags) and SDK integrations that can't show the prompt, a flagged request ends the turn with a refusal instead.
* In a subagent that Claude starts with the [Agent tool](https://code.claude.com/docs/en/tools-reference.md#agent-tool-behavior), Claude Code doesn't pause to ask, and the subagent fails instead of switching models. See [Subagents switch or fail without asking](#subagents-switch-or-fail-without-asking).

#### Subagents switch or fail without asking

In a built-in or custom [subagent](https://code.claude.com/docs/en/sub-agents.md) that Claude starts with the [Agent tool](https://code.claude.com/docs/en/tools-reference.md#agent-tool-behavior), Claude Code doesn't [pause to ask](#ask-before-switching) at a flagged request. If a fallback model is available, the request re-runs on it or the subagent fails, according to your **Switch models when a message is flagged** choice in `/config`:

* **Switch automatically**, or no choice yet: the request re-runs on the fallback model, and your session's model is unchanged
* **Ask each time**: the subagent fails with [`Agent terminated early due to an API error`](https://code.claude.com/docs/en/errors#agent-terminated-early-due-to-an-api-error) and the refusal message. Claude receives that error and decides what to do about the unfinished task. To let subagents switch models, choose **Switch automatically**. Your main conversation then switches without asking too.

When no fallback model is available, the subagent fails the same way with either choice.

#### Enable fallback on Bedrock, Agent Platform, and Foundry

To set up [automatic fallback](#automatic-model-fallback) on [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md), [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md), or [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md), set the `ANTHROPIC_DEFAULT_OPUS_MODEL` environment variable to an [Opus model ID](#pin-models-for-third-party-deployments). Set it for Fable and Sonnet sessions too. Flagged requests that fall back to Opus re-run on the version you set.

Then finish the setup for the model your session runs on:

* **Fable models**: set `ANTHROPIC_DEFAULT_FABLE_MODEL` to your Fable model ID
* **Opus 5 or later**: [start your session](#setting-your-model) with the full model ID, and use another Opus model's ID in `ANTHROPIC_DEFAULT_OPUS_MODEL`
* **Sonnet 5.5 or later**: start your session with the full model ID, and set `ANTHROPIC_DEFAULT_SONNET_MODEL` to another Sonnet model's ID for flagged requests to re-run on
* **A deployment name that Claude Code doesn't recognize, such as `team-prod`**: if it runs an Opus or Sonnet version in this list, map that version's ID to the name in [`modelOverrides`](#override-model-ids-per-version), then follow that version's step. Without a mapping, Claude Code v2.1.312 or later uses the same fallback models as for a Fable model.

The fallback model must have a context window at least as large as the session's. Fable models, Opus 5 and later, and Sonnet 5.5 and later default to the [1M context window](#extended-context) on these providers. Pin a fallback model that also defaults to 1M, such as Opus 4.8 in `ANTHROPIC_DEFAULT_OPUS_MODEL` or Sonnet 5 in `ANTHROPIC_DEFAULT_SONNET_MODEL`. Use an ID that Claude Code [can match to the model](#pin-models-for-third-party-deployments).

If a flagged request ends with a refusal, switch models with [`/model`](#setting-your-model) and retry.

#### Security research and biology workloads

Workloads in offensive security or biology, including penetration testing, Capture the Flag (CTF) exercises, and biology-adjacent codebases, trigger fallback frequently, often on the first request. If flagged requests block legitimate work, see the [Cyber Verification Program](https://support.claude.com/en/articles/14604842-cyber-verification-program) and the [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program), or ask your Anthropic account team.

## Effort and thinking

To control how much Claude reasons before it responds, [adjust the effort level](#adjust-effort-level) or change the [extended thinking](#extended-thinking) settings.

### Adjust effort level

[Effort levels](https://platform.claude.com/docs/en/build-with-claude/effort) control adaptive reasoning, which lets the model decide whether and how much to think on each step based on task complexity.

The available effort levels depend on the model. Models not listed here do not support effort:

| Model | Levels |
| :- | :- |
| Fable models | `low`, `medium`, `high`, `xhigh`, `max` |
| Opus 4.7 and later, Sonnet 5 and later, and Haiku 5.5 | `low`, `medium`, `high`, `xhigh`, `max` |
| Opus 4.6 and Sonnet 4.6 | `low`, `medium`, `high`, `max` |

If you set a level the active model does not support, Claude Code falls back to the highest supported level at or below the one you set. For example, `xhigh` runs as `high` on Opus 4.6. Your organization or your own settings can also cap the levels a model offers; see [Organization effort limits](#organization-effort-limits).

Claude Code resolves the session's effort level in this order, taking the first that applies:

1. The [`CLAUDE_CODE_EFFORT_LEVEL`](https://code.claude.com/docs/en/env-vars#variables) environment variable

2. A level you pick in the session, such as with `/effort`, the `/model` picker, or [`applyFlagSettings()`](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings)

3. Launching with `--effort`

4. Your settings: the level you saved for the model or an [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel) key, with the precedence between them and across settings files stated at [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings)

   If an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) turns on the [**Always start with the default model and effort level**](https://claude.ai/admin-settings/models) setting, any default level they set overrides the level in user, project, and local settings. That level applies to the [organization default model](#organization-default-model) only.

5. The model's default effort:

   * `medium`: Fable 5.2, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5
   * `xhigh`: Opus 4.7
   * `high`: other models in the [effort levels table](#adjust-effort-level)

   If your organization sets a default effort level for its [organization default model](#organization-default-model), that level is the default when you run that model.

After an automatic model fallback, see [Effort level after a fallback](#effort-level-after-a-fallback) for the level that applies. For subagents and teammates, see [Effort level of subagents and teammates](#effort-level-of-subagents-and-teammates).

To set a default effort level for every model, add a top-level `effortLevel` key to project, local, or managed settings, or to the settings you pass with the `--settings` flag. In your user settings file, Claude Code ignores a top-level `effortLevel` key for Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, and newer models.

When you set low, medium, high, or xhigh with `/effort` or `/model` in an interactive session on your machine, you choose how long it lasts by how you confirm it:

* `Enter` in the `/effort` slider or the `/model` picker, or a level typed after `/effort`: save the level as your default
* `s` in the `/effort` slider or the `/model` picker: apply the level to this session only. Requires Claude Code v2.1.257 or later

Claude Code saves the level per model, under the [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) key in your user settings, so each model keeps its own saved level.

`max` is the deepest reasoning level. Unless you set it through the `CLAUDE_CODE_EFFORT_LEVEL` environment variable, Claude Code applies `max` to the current session only.

> [!NOTE]
>
> A level you pick from the effort control on a phone or browser connected through [Remote Control](https://code.claude.com/docs/en/remote-control.md#what-connected-devices-see) applies to that session only.

When you set a level with `/effort` in a [`-p` run](https://code.claude.com/docs/en/headless), Claude Code applies it to that session only.

The `/effort` slider also has an **Ultracode** toggle. Ultracode is a Claude Code setting rather than a model effort level: with it on, Claude orchestrates [dynamic workflows](https://code.claude.com/docs/en/workflows.md) for substantive tasks, at whichever effort level the session runs at. For where it can be set persistently, see the [`ultracode`](https://code.claude.com/docs/en/settings-reference#ultracode) setting.

Turning ultracode on or off with `/effort` or the `ultracode` setting leaves the effort level unchanged. The `--effort ultracode` flag and the Agent SDK `effortLevel: "ultracode"` value turn it on and also set the level to `xhigh`. Picking a level in the `/effort` slider or the `/model` picker leaves ultracode as it was.

You can turn on ultracode through any of the following:

* **`/effort`**: run `/effort ultracode` to turn it on for the current session or `/effort ultracode off` to turn it off. In the `/effort` slider, press `Tab` to flip the **Ultracode** toggle, then `Enter` to apply it
* **`--effort` flag**: launch with `claude --effort ultracode`, which starts the session at `xhigh` effort with ultracode on
* **`ultracode` setting**: set [`"ultracode": true`](https://code.claude.com/docs/en/settings-reference#ultracode) in a settings file, with `--settings`, or in an Agent SDK control request. An [`applyFlagSettings()`](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings) request also accepts `effortLevel: "ultracode"`, which turns it on and sets the effort level to `xhigh`

The `/effort ultracode off` form, the slider toggle, and keeping ultracode on at effort levels other than `xhigh` require Claude Code v2.1.284 or later. Before v2.1.284, turning on ultracode set the session to `xhigh` effort, picking another level turned it off, and an effort cap below `xhigh` made it unavailable.

Passing `ultracode` to the `--effort` flag or the Agent SDK `effortLevel` value requires Claude Code v2.1.203 or later. Before v2.1.203, `--effort ultracode` printed `Unknown --effort value 'ultracode'` and the session started at the default effort.

The persisted `effortLevel` setting and the `CLAUDE_CODE_EFFORT_LEVEL` environment variable don't accept `ultracode`. If `CLAUDE_CODE_EFFORT_LEVEL` or an [effort cap](#organization-effort-limits) sets the session's level, ultracode stays on at that level.

Ultracode is unavailable when:

* [Workflows are turned off](https://code.claude.com/docs/en/workflows.md#turn-workflows-off)
* The model doesn't support `xhigh` effort

In those cases `--effort ultracode` starts the session with ultracode off, at the highest effort level the model and any cap allow, up to `xhigh`.

#### Choose an effort level

Each level trades token spend against capability. The default suits most coding tasks; adjust when you want a different balance.

| Level | When to use it |
| :- | :- |
| `low` | Quick exchanges where you review each result, such as brainstorming, a first sketch, or a small change like a rename |
| `medium` | Day-to-day engineering work with a clear scope, such as implementing a new feature, on Opus and Sonnet models that default to this level. Cost-sensitive work that can trade off some intelligence, on models with a higher default |
| `high` | Work where verification matters or edge cases are likely, such as fixing a bug in an existing codebase |
| `xhigh` | Deeper reasoning at higher token spend |
| `max` | Hard problems you want Claude to work through without you, such as finding security vulnerabilities. `max` may show diminishing returns and is prone to overthinking, so test before adopting it broadly |

To see the same tasks run at each level, read [Using Claude Code: Spending your effort](https://claude.dev/blog/spending-your-effort/) on the blog.

The effort scale is calibrated per model, so the same level name does not represent the same underlying value across models.

#### Use ultrathink for one-off deep reasoning

Include `ultrathink` anywhere in your prompt to request deeper reasoning on that turn without changing your session effort setting. Claude Code recognizes the keyword and adds an in-context instruction. Claude Code passes other phrases such as "think", "think hard", and "think more" through as ordinary prompt text and doesn't recognize them as keywords.

To raise that turn to `xhigh` effort as well, type the word in one of these places:

* The terminal prompt, where the word shows in rainbow colors when it can raise the turn. Requires Claude Code v2.1.311 or later.
* VS Code's chat box, where the word also shows in rainbow colors. Requires Claude Code v2.1.316 or later.
* A local session in the desktop app's Code tab. Requires Claude Code v2.1.316 or later.

If the word isn't rainbow when you start a new turn, try one of these:

* Retype it outside anything such as quotes, brackets, a path, or a command, in a prompt that doesn't start with `/`
* Unset `CLAUDE_CODE_EFFORT_LEVEL` if it's set below `xhigh`, or raise your own [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) to `xhigh` or above. If you're in an organization with an [effort limit](#organization-effort-limits), ask an organization admin to raise it
* Run `/model` in your session to switch to Opus 5.5 or later, Sonnet 5.5 or later, Haiku 5.5, or Fable 5.1 or later
* If `ultrathink` can't raise a turn, such as before Claude Code v2.1.347 on Amazon Bedrock, Agent Platform, or a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), [set the effort level](#set-the-effort-level) to `xhigh`

To turn the keyword off, including its in-context instruction, set `CLAUDE_CODE_DISABLE_ULTRATHINK` to `1` in your shell or in a [settings file](https://code.claude.com/docs/en/env-vars.md#in-settings-files). Requires Claude Code v2.1.316 or later.

#### Set the effort level

You can change effort through any of the following:

* **`/effort`**: run `/effort` with no arguments to open an interactive slider, `/effort` followed by a level name to set it directly, or `/effort auto` to clear your saved level for the active model
* **In `/model`**: use left/right arrow keys to adjust the effort slider when selecting a model. The new level starts with your next message at the latest. Until then, Claude can keep working at the old level, even on a new model. While a [source that outranks your pick](#adjust-effort-level) applies, such as `CLAUDE_CODE_EFFORT_LEVEL`, Claude works at that source's level instead.
* **`Shift+Up` and `Shift+Down`**: [move to the next higher or lower level](#change-the-effort-level-with-keyboard-shortcuts) in the prompt input, for the current session only
* **`--effort` flag**: pass a level name to set it for a single session when launching Claude Code
* **Environment variable**: set `CLAUDE_CODE_EFFORT_LEVEL` to a level name. To have Claude Code [send no effort level](#send-no-effort-level), set it to `auto` or `unset` instead
* **Settings**: set a per-model level in [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings), or set [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel) to `low`, `medium`, `high`, or `xhigh` as the default for models without one. `max` isn't accepted as a level in either key, and `ultracode` has its own [`ultracode`](https://code.claude.com/docs/en/settings-reference#ultracode) key
* **From a connected device**: in a [Remote Control](https://code.claude.com/docs/en/remote-control.md#what-connected-devices-see) session, pick a level from the effort control on your phone or in your browser. The level applies to the current session only. Requires Claude Code v2.1.234 or later
* **Skill and subagent frontmatter**: set `effort` in a [skill](https://code.claude.com/docs/en/skills.md#frontmatter-reference) or [subagent](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields) markdown file to override the effort level when that skill or subagent runs

A skill's `effort` applies until the end of the turn it runs in, or for the forked subagent's run with `context: fork`. A subagent's `effort` applies while the subagent runs, unless [its invocation overrides it](https://code.claude.com/docs/en/sub-agents.md#choose-an-effort-level). While either one applies, the skill or subagent runs at its level, whatever level you launch with, save, or pick. If `CLAUDE_CODE_EFFORT_LEVEL` is set, that level applies instead.

A [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) or [organization effort cap](#organization-effort-limits) still limits the level the skill or subagent runs at. If you set `effortLevel` in [managed settings](https://code.claude.com/docs/en/managed-settings.md), Claude Code applies it at the settings step of the [effort resolution order](#adjust-effort-level), and users can still change the level with `/effort` or `--effort`. To keep users at or below a level, set [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel).

#### Change the effort level with keyboard shortcuts

To move to the next higher or lower [effort level](#choose-an-effort-level), such as from medium to high, press one of these shortcuts in the prompt input. The change lasts for the current session only.

* **Raise the level**: `Shift+Up` or `Ctrl+X =`
* **Lower the level**: `Shift+Down` or `Ctrl+X -`

After `Ctrl+X`, let go of Ctrl before you press the second key, because terminals such as Apple Terminal don't send `Ctrl+=`.

If Claude Code asks **Change effort level?** after you press a shortcut and you confirm, Claude's next response can be slower and more expensive because of a [prompt cache](https://code.claude.com/docs/en/prompt-caching.md) miss.

> [!NOTE]
>
> The shortcuts require the following for each way you connect to Claude:
>
> * **Claude subscription or Anthropic API key**: Claude Code v2.1.311 or later in a session that [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching). The `Ctrl+X` shortcuts need v2.1.323 or later
> * **[Cloud providers](https://code.claude.com/docs/en/feature-availability.md#availability-by-model-provider)**: v2.1.354 or later, on Fable 5.1 or later, or on version 5.5 or later of Opus, Sonnet, or Haiku. Not available if you set [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/en/env-vars#variables)
> * **[Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)**: not available

To turn off the effort shortcuts, [unbind](https://code.claude.com/docs/en/keybindings.md#unbind-default-shortcuts) every key listed for the [`chat:increaseEffort` and `chat:decreaseEffort`](https://code.claude.com/docs/en/keybindings#chat-actions) keybinding actions.

#### If a shortcut doesn't change the effort level

Some terminals, such as Apple Terminal, Git Bash, and Konsole, don't always pass `Shift+Up` and `Shift+Down` to Claude Code. If those keys do nothing or scroll the window, use the [Ctrl+X shortcuts](#change-the-effort-level-with-keyboard-shortcuts) instead. If the level still stays the same, check the [requirements](#change-the-effort-level-with-keyboard-shortcuts), or [pick a level with `/effort`](#adjust-effort-level).

#### Effort level of subagents and teammates

On the main conversation's model, a [subagent](https://code.claude.com/docs/en/sub-agents.md#choose-an-effort-level) or [teammate](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models) with [no other level set](https://code.claude.com/docs/en/sub-agents.md#when-a-subagent-has-no-effort-field-or-parameter) runs at the level you pick in the session or set with `--effort`. On another model, that level doesn't apply. To pick a subagent's level, set `effort` in its definition.

#### Check the effort level you set

A level in the session header, for example "with low effort", comes from your effort setting or the model's default. When you change the level, the footer also briefly shows it, though Claude might [still be working at the old level](#when-a-new-effort-level-starts).

#### When a new effort level starts

In a terminal session, once `/effort` confirms the new level, the next message you send runs at that level. You can send it after the turn in progress ends or [while Claude is still working](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works):

* **After the turn ends**: you don't have to do anything until then, and it's expected if the turn finishes at the old level
* **While Claude is still working**: type a message, such as `keep going`, and press `Enter` to queue it without interrupting the turn. Claude gets it when its current tool calls finish, or when the turn ends at the latest, and works at the new level from then on.

#### Send no effort level

When Claude Code sends no effort level to a [supported model](#adjust-effort-level), the [API's default](https://platform.claude.com/docs/en/build-with-claude/effort) applies instead of Claude Code's. To have Claude Code send none, start `claude` from a shell that exports `CLAUDE_CODE_EFFORT_LEVEL` with the value `auto` or the value `unset`, which do the same thing:

```bash theme={null}
export CLAUDE_CODE_EFFORT_LEVEL=auto
```

The session header and footer show no effort level while none is sent. To confirm that none is sent, run `/effort status` at the Claude Code prompt:

* **`Effort level: auto`**: no effort level is sent.
* **`Effort level: auto (currently <level>)`**: a level is still sent. To send none, lift any cap on your effort level:
  * **[`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) setting**: remove it or set it to `max`
  * **[Per-role limit](#organization-effort-limits)**: ask an organization admin to raise it to `high` or above, then restart Claude Code

> [!NOTE]
>
> Before v2.1.304, `/effort status` printed `Effort level: auto (currently high)` even while no level was sent.

#### Adaptive reasoning and fixed thinking budgets

Adaptive reasoning makes thinking optional on each step, so Claude can respond faster to routine prompts and reserve deeper thinking for steps that benefit from it. To ask for more or less thinking in your prompt or `CLAUDE.md` file, see [Steering how often Claude thinks](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost#tuning-thinking-behavior).

Fable models, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later always use adaptive reasoning. The fixed thinking budget mode and `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` don't apply to them.

On Opus 4.6 and Sonnet 4.6, you can set `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1` to revert to the previous fixed thinking budget controlled by `MAX_THINKING_TOKENS`. See [environment variables](https://code.claude.com/docs/en/env-vars.md).

### Extended thinking

Extended thinking is the reasoning Claude emits before responding. On models that support [adaptive reasoning](#adjust-effort-level), the effort level is the primary control for how much thinking happens; the settings below turn thinking on or off and control how it displays. With thinking turned off on the Anthropic API, Claude Code sends effort `high` instead of a higher level to models it knows [don't accept that combination](https://code.claude.com/docs/en/errors.md#effort-isnt-available-with-thinking-turned-off), such as Opus 5.

| Control | How to set it |
| :- | :- |
| Toggle for the current session | Press `Option+T` on macOS or `Alt+T` on Windows and Linux |
| Set the global default | Run `/config` and toggle thinking mode. Saved as `alwaysThinkingEnabled` in `~/.claude/settings.json` |
| Disable through an environment variable | Set [`MAX_THINKING_TOKENS=0`](https://code.claude.com/docs/en/env-vars) |

Claude Code collapses thinking output by default. Press `Ctrl+O` to toggle verbose mode and see the reasoning as gray italic text. Interactive sessions on the Anthropic API receive redacted thinking blocks by default, so set [`showThinkingSummaries: true`](https://code.claude.com/docs/en/settings-reference#showthinkingsummaries) in settings if you want the full summaries available when you expand. You are charged for all thinking tokens generated, even when collapsed or redacted.

#### Where you can't turn thinking off

You can't turn thinking off on Opus 5.5 and later, Sonnet 5.5 and later, Haiku 5.5, or the Fable models. The session toggle and the `/config` row show `Thinking can't be turned off` for these models. To change how much they think, [set the effort level](#set-the-effort-level).

To stop or reduce thinking, use the step for your provider:

* **Anthropic API**: you can turn thinking off on models such as `claude-opus-5`, `claude-sonnet-5`, and `claude-haiku-4-5`. [Aliases](#model-aliases) such as `sonnet` select models where you can't, so [set the model](#setting-your-model) by its ID.
* **[Third-party providers](https://code.claude.com/docs/en/third-party-integrations.md)**: on providers such as Amazon Bedrock and Microsoft Foundry, models with [adaptive reasoning](#adaptive-reasoning-and-fixed-thinking-budgets) may still think with thinking off. [Lower the effort level](#set-the-effort-level) to reduce thinking.

## Extended context

For long sessions with large codebases, you can use a 1 million token context window on [models that support it](https://platform.claude.com/docs/en/models/overview#all-models).

Fable models, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later run with the 1M window by default, with no `[1m]` suffix needed. That includes sessions on Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry, and [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) sessions. To run them with a 200K window instead, see [Turn off 1M context](#turn-off-1m-context).

Opus 4.6 and Sonnet 4.6 reach 1M only through their `[1m]` variant, and access to that variant depends on your plan. On Max, Ultra, Team, and Enterprise plans, including both Team Standard and Team Premium seats, Opus 4.6 with 1M context is included with your subscription. Sonnet 4.6 with 1M context requires [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) on every subscription plan, including Max and Ultra.

| Plan | Opus 4.6 with 1M context | Sonnet 4.6 with 1M context |
| - | - | - |
| Max, Ultra, Team, and Enterprise | Included with subscription | Requires [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) |
| Pro | Requires [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) | Requires [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) |
| API and pay-as-you-go | Full access | Full access |

Claude Code checks these plan requirements only when it connects to the Anthropic API directly. If you point `ANTHROPIC_BASE_URL` at an [LLM gateway](https://code.claude.com/docs/en/llm-gateway#subscriptions-and-gateways) and your saved claude.ai login stays the active credential, Claude Code doesn't check your plan's usage credits. The `[1m]` options stay available in `/model`, and the gateway decides whether the request succeeds. Before v2.1.229, Claude Code rejected `/model sonnet[1m]` in that configuration when it couldn't confirm usage credits on the account.

For plans where extended context is included with your subscription, usage remains covered by your subscription. For plans that access extended context through usage credits, tokens are billed to usage credits. See [Long context pricing](https://platform.claude.com/docs/en/about-claude/pricing#long-context-pricing) for what long prompts cost on the Anthropic API.

### Select 1M context for Opus 4.6 or Sonnet 4.6

For Sonnet 4.6 on [Pro, Max, and Ultra plans](#sonnet-4-6-model-list), start a session with `claude --model 'claude-sonnet-4-6[1m]'`.

To select a 1M variant by name, append the `[1m]` suffix to a model alias or a full model name:

```text theme={null}
# Append [1m] to a full model name
/model claude-opus-4-6[1m]
/model claude-sonnet-4-6[1m]

# Or to an alias: the suffix applies to the model the alias resolves to
/model opus[1m]
```

### Context window behind an LLM gateway

If you set `ANTHROPIC_BASE_URL` to an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) or another proxy, Claude Code gives each model it recognizes the same context window the model has on the Anthropic API. [Models that run with the 1M window by default](#extended-context) get it with no `[1m]` variant. A model that reaches 1M only through its `[1m]` variant, such as Opus 4.6, runs at 200K without it.

Claude Code can't detect a lower limit that the gateway or the server behind it enforces. If your gateway rejects requests above 200K tokens, set [`CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`](https://code.claude.com/docs/en/env-vars) in the environment that starts Claude Code, so sessions on every model [compact at that boundary](#set-the-auto-compact-window).

### Turn off 1M context

To keep sessions at a 200K window, set `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` in your shell or in a [settings file](https://code.claude.com/docs/en/env-vars.md#set-environment-variables). Claude Code removes the `[1m]` model variants from the model picker. It also treats [models that run with the 1M window by default](#extended-context) as having a 200K context window:

* With auto-compaction on, sessions compact at the 200K boundary through [auto-compaction](#set-the-auto-compact-window). Setting the auto-compact window above 200K doesn't lift the hold, because Claude Code caps that window at the model's context window.
* With auto-compaction off, sessions stop at the 200K boundary with the [context-limit error](https://code.claude.com/docs/en/errors.md#prompt-is-too-long) instead of compacting.

### Haiku 5.5 context window and pricing

On the Anthropic API, Haiku 5.5 runs with the 1M context window on every plan.

A Haiku 5.5 request costs more per token when its prompt is longer than 100K tokens. See [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing) for both rates. By default, a Haiku 5.5 session compacts [near 400K tokens](#compaction-near-400k-on-a-1m-model), or [later in some cases](#sessions-that-run-past-400k-on-auto). To compact earlier, [set a smaller auto-compact window](#set-the-auto-compact-window) for the model.

## Context window and auto-compaction

The auto-compact window is how full the context window can get before Claude Code compacts the conversation. For what compaction keeps and drops per mechanism, see [What survives compaction](https://code.claude.com/docs/en/context-window.md#what-survives-compaction).

### Set the auto-compact window

> [!NOTE]
>
> If Claude Code warned about the value of `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, see [the variable's values and warnings](#claude_code_auto_compact_window-values).

You can set the auto-compact window in these places:

* **For the current model, in this session and later ones**: run `/autocompact` with a value, like `/autocompact 500k`. Claude Code saves it to your user settings under the current model in [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) and applies it to the current session. If a higher-priority [settings scope](https://code.claude.com/docs/en/settings.md#settings-precedence) such as managed settings sets its own window for that model or for every model, the command saves your value but the session keeps that scope's window, and the command says so. Run `/autocompact auto` to return to the window tuned for your model. Before v2.1.288, the command saved one window for every model, as the top-level `autoCompactWindow`.
* **For every model**: set [`autoCompactWindow`](https://code.claude.com/docs/en/settings-reference#autocompactwindow) in a settings file, such as `"autoCompactWindow": 200000` in `~/.claude/settings.json`. A window you saved for a model with `/autocompact` takes precedence over this key in the same file for that model.
* **For one launch**: start Claude Code with the [`--autocompact`](https://code.claude.com/docs/en/cli-reference#cli-flags) flag, such as `claude --autocompact 500k`. A size you pass with the flag overrides a window set in any settings scope, including managed settings, without changing your saved setting.
* **In scripts and cloud environments**: set [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/en/env-vars) to a token count such as `200000`. Unless Claude Code [ignores the value](#claude_code_auto_compact_window-values), the variable takes precedence over the command, the flag, and the `autoCompactWindow` setting. `/autocompact` then reports the override without saving.
* **For one subagent**: see [Set the auto-compact window for one subagent](https://code.claude.com/docs/en/sub-agents.md#subagent-auto-compact-window).

The command and the flag accept a window size of 100K tokens or more, in any of these forms:

* A plain token count, such as `200000`
* A `k` or `M` suffix, such as `500k` or `1M`
* A bare number from 100 to 1000, meaning thousands, so `200` sets 200,000

Whichever way you set the window, Claude Code caps it at the model's context window.

#### Save an auto-compact window for cloud sessions

To set the auto-compact window for your [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), run [`/autocompact`](#set-the-auto-compact-window) with a size during a terminal, VS Code, [Desktop app](https://code.claude.com/docs/en/desktop.md), or claude.ai/code session. If you're signed in with a claude.ai subscription, Claude Code saves the size to your account for the current model.

Run the command outside a [project thread](https://code.claude.com/docs/en/claude-projects.md), in a session where the `CLAUDE_CODE_AUTO_COMPACT_WINDOW` environment variable is unset. In the terminal or VS Code, use Claude Code v2.1.340 or later with [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on. To clear the current model's saved size, run `/autocompact auto`.

Whether a cloud session uses the size saved to your account depends on the session type:

* **Most cloud sessions you start, such as from claude.ai/code**: these sessions use the size saved to your account unless it's overridden, such as in the repository's `.claude/settings.json` or with the [cloud environment's](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables) `CLAUDE_CODE_AUTO_COMPACT_WINDOW` variable
* **[Project threads](https://code.claude.com/docs/en/claude-projects.md), [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md), and [self-hosted sessions](https://code.claude.com/docs/en/self-hosted-environments)**: these sessions don't use the size saved to your account

#### Values and warnings for `CLAUDE_CODE_AUTO_COMPACT_WINDOW`

A warning that quotes your `CLAUDE_CODE_AUTO_COMPACT_WINDOW` value means your session isn't using the value as you set it. To stop the warning, set a number such as `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`. On Claude Code v2.1.304 or later, you can also write the number with `k` for thousands or `M` for millions, as in `200k` or `1M`.

Find your warning's wording in the first column, then read across for the window your session uses and what to change:

| Your warning contains | Window the session uses | What to change |
| :- | :- | :- |
| `reads as <N> tokens, so Claude Code treats it as the 100k minimum` | The smaller of 100,000 tokens and your model's context window | Set at least `100000`, such as `200000`, or `200k` if you meant `200` as thousands |
| `isn't a usable size, so Claude Code ignores it` | The window from `--autocompact`, `/autocompact`, or `autoCompactWindow`, or the [default](#default-auto-compact-thresholds) when none is set | Set a number such as `200000`, or unset the variable |

A number with no suffix is read as that many tokens, so `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200` means 200 tokens even though `/autocompact 200` means 200,000.

### Default auto-compact thresholds

If you don't set an auto-compact window, Claude Code compacts when the conversation reaches the model's context limit, except in these sessions:

* Sonnet 4.6 and Opus 4.6 without [extended context](#extended-context) compact at the 200K boundary
* When you set [`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/en/env-vars), models with a native 1M window, such as Sonnet 5 and the Fable models, compact at the 200K boundary
* Current models with a native 1M window compact [near 400K tokens](#compaction-near-400k-on-a-1m-model) by default or [later in some cases](#sessions-that-run-past-400k-on-auto). These models include the Fable models, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later. Behind a custom `ANTHROPIC_BASE_URL`, see [the context window behind a gateway](#context-window-behind-a-gateway)
* Sessions on a model ID Claude Code doesn't recognize, such as an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) alias, compact at the context window Claude Code assumes for the ID; see [Correct the window for a gateway or custom model ID](#correct-the-window-for-a-gateway-or-custom-model-id)
* [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md#manage-context) can compact before these thresholds

See the [`idleCompaction`](https://code.claude.com/docs/en/settings-reference#idlecompaction) setting for when Claude Code also compacts a conversation you leave idle.

#### Compaction near 400K on a 1M model

By default, your session uses `auto`, an auto-compact window that Anthropic tunes per model for the best cost and performance. On [current models with a native 1M context window](#default-auto-compact-thresholds), `auto` is 400K, so your session compacts near 400K tokens, or [later in some cases](#sessions-that-run-past-400k-on-auto). Your later requests are smaller when compaction runs sooner, so long sessions use fewer tokens.

A notice like this one means your session is on `auto` at 400K:

```text theme={null}
This session is on auto, which now autocompacts near 400k tokens instead of 1m to lower the cost of long sessions. To opt out, run /autocompact 1m.
```

On `auto` at 400K, compaction runs at about 367K tokens.

`auto` is the recommended setting, so you can keep working as you are. To use the full 1M, set the window yourself:

* **Use the full 1M on the current model**: run `/autocompact 1M` in your session. On your own machine, the size is saved for later sessions on that model version, and compaction runs at about 967K tokens.

* **Keep 1M for your organization**: in [managed settings](https://code.claude.com/docs/en/managed-settings.md), add a [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) entry for each 1M model version, such as `"claude-opus-5-5": { "autoCompactWindow": 1000000 }`. The managed entry replaces the size a developer saved for that model. A developer can still override it with `--autocompact` or `CLAUDE_CODE_AUTO_COMPACT_WINDOW`.

  If a computer that runs the Desktop app has no managed settings yet, also set [`parentSettingsBehavior`](https://code.claude.com/docs/en/settings-reference#parentsettingsbehavior) to `"merge"` so [Desktop's own policy](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy) still applies. If Desktop users on Windows work in WSL, also [allow WSL sessions](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop), which Desktop turns off on managed devices.

* **Use the full 1M in cloud sessions**: run `/autocompact 1M` in a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md#manage-context). See [when the command also saves the size for later cloud sessions](#save-a-window-for-cloud-sessions). For later sessions on one repository, commit the same `modelSettings` entry to its `.claude/settings.json`. You can also add `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` to your cloud environment's [variables](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables), which applies to every model. A [project's threads](https://code.claude.com/docs/en/claude-projects.md#choose-models-and-let-claude-manage-context) keep their own window.

* **Set a size for every model or in scripts**: see [Set the auto-compact window](#set-the-auto-compact-window).

A conversation you leave idle can still compact below the size you set. To prevent that, turn off [idle compaction](https://code.claude.com/docs/en/settings-reference.md#idlecompaction).

To check your session's auto-compact window, run `/autocompact` with no value. In a resumed conversation, wait for a reply from Claude first. Check again after you switch to a newer model, because Anthropic continues to evaluate `auto` for future models and can set a different window.

#### Answer the one-time 400K prompt

If you see a prompt titled **Autocompact now defaults to 400k tokens**, choose which of your native 1M models use [`auto` at 400K](#compaction-near-400k-on-a-1m-model):

| If you choose | What happens to those models |
| :- | :- |
| **Apply (all models)** | They move to `auto`, and you lose the sizes you saved for them |
| **Apply** for the current model only | That model moves to `auto`. The others keep their saved size, or get 1M saved if they were on `auto`. |
| **Keep** | Your saved sizes stay, and models in your `/model` picker that were on `auto` get 1M saved. When you switch to a model version released later, you have no saved size for it. |

If you close the prompt, no setting changes, so models on `auto` compact near 400K. To change your answer later, run `/autocompact 1M` or `/autocompact auto` for the model you're using.

If you're signed in with a claude.ai subscription, your **Apply** or **Keep** answer can carry over to your cloud sessions. If a new cloud session doesn't follow your answer, [save or clear the auto-compact window for cloud sessions](#save-a-window-for-cloud-sessions).

#### Sessions that run past 400K by default

In cases such as these, your session's auto-compact window on a current native 1M model is larger than 400K, so the session can run past 400K tokens before it compacts:

| Case | Auto-compact window your session uses |
| :- | :- |
| You send more than about 180K tokens of system prompt, tools, and instruction files with each request | Raised for that conversation |
| You start the session by resuming a conversation that's already past 400K tokens, such as with `claude --resume` | 1M until the conversation compacts |
| You run a [Desktop scheduled task](https://code.claude.com/docs/en/desktop-scheduled-tasks.md), a [cloud scheduled task](https://code.claude.com/docs/en/routines.md), or a session in a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) | 1M |
| You run a Claude Code version before v2.1.334. For a local Desktop session, check the [Code tab's Claude Code version](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab), which can differ from your terminal's. | 1M |

To compact sooner, update Claude Code if you run an older version, or [set a smaller window](#set-the-auto-compact-window).

If you see the notice `Raised this conversation's auto-compact window`, use fewer tools or shorter instruction files instead, because a smaller window can refill right after each compaction. In a terminal session, run `/autocompact` to see the raised size.

### Correct the window for a gateway or custom model ID

Either of these warnings means Claude Code doesn't recognize your session's model ID and assumes the context window the warning names:

```text theme={null}
⚠ Model "my-gateway-opus" isn't recognized · context assumed to be 1m tokens · ...
Claude Code doesn't recognize the model "my-gateway-opus", so it assumes a context window of 1m tokens. Update Claude Code, or see https://code.claude.com/docs/en/model-config#correct-the-window-for-a-gateway-or-custom-model-id to set the window.
```

Claude Code [auto-compacts](#default-auto-compact-thresholds) the conversation to fit the assumed window, so if the warning names the model's real context window, there is nothing to correct. Otherwise, give Claude Code the real window:

* **A model newer than your Claude Code version**: run `claude update` in your shell. If Claude Code recognizes the ID after the update, you don't need to configure anything else.
* **Your gateway's or provider's name for a model Claude Code knows**: add a [`modelOverrides`](#override-model-ids-per-version) entry that maps the Anthropic model ID to your ID, such as `"claude-opus-4-8": "my-gateway-opus"`. You can instead list your ID in a [`modelPicker`](https://code.claude.com/docs/en/settings-reference#fields-for-modelpicker) row with `behavesAs` set to that model. Either way, Claude Code then treats the ID as that model.
* **A model with a 1M window**: append `[1m]` to the ID where you set the model, such as `claude --model 'my-gateway-opus[1m]'` in your shell. If you [turned off 1M context](#turn-off-1m-context), you get the same window with or without the suffix.
* **Any other window**: set [`CLAUDE_CODE_MAX_CONTEXT_TOKENS`](https://code.claude.com/docs/en/env-vars) to the window size in tokens in the environment that starts Claude Code, such as `CLAUDE_CODE_MAX_CONTEXT_TOKENS=400000`. For an unrecognized ID that doesn't start with `claude-` and has no `[1m]` suffix, the variable takes effect on its own. For any other ID, check [which IDs it applies to](#which-ids-claude_code_max_context_tokens-applies-to) first.

Once Claude Code recognizes the ID or uses the window you gave it, the warning no longer appears when you start a session on that ID.

#### Which IDs `CLAUDE_CODE_MAX_CONTEXT_TOKENS` applies to

On an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) or other custom deployment, Claude Code can assume a context window for the model ID that differs from the model's real window, whether or not it resolves the ID to a Claude model. Set [`CLAUDE_CODE_MAX_CONTEXT_TOKENS`](https://code.claude.com/docs/en/env-vars) to the window Claude Code should assume instead.

The variable works differently for an unrecognized ID, an unrecognized ID with `[1m]`, and an ID that Claude Code recognizes:

* If Claude Code doesn't recognize the ID and the ID doesn't contain `[1m]`, the variable applies on its own and proactive compaction continues at the declared window. For an ID such as `claude-sonnet-latest`, this requires Claude Code v2.1.324 or later.
* If Claude Code doesn't recognize the ID and the ID contains `[1m]`, in any casing, Claude Code assumes a 1M window for it. A value under 1M in the variable doesn't apply on its own. To correct the window while keeping proactive compaction, also set [`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/en/env-vars). With that variable set, Claude Code sizes the ID like the same ID without `[1m]`, so `CLAUDE_CODE_MAX_CONTEXT_TOKENS` applies.

  With a declared window above 200K, the warning that [the 200K limit isn't enforced](https://code.claude.com/docs/en/errors.md#the-200k-limit-isnt-enforced) is expected in this configuration.
* If the ID resolves to a model Claude Code recognizes, the variable takes effect only when you also set [`DISABLE_COMPACT`](https://code.claude.com/docs/en/env-vars), which disables all compaction.

  For example, an ID that contains a Claude model name that Claude Code knows, such as `anthropic/claude-opus-4-8`, `us.anthropic.claude-…-v1:0`, or the dated `claude-sonnet-4-5@20250929`, resolves to that model. This includes IDs that also contain `[1m]`: Claude Code resolves `claude-opus-4-8[1m]` to Opus 4.8 even with `CLAUDE_CODE_DISABLE_1M_CONTEXT` set.

For a model ID Claude Code doesn't recognize, set [`CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1`](https://code.claude.com/docs/en/env-vars) to have Claude Code compact only after the API rejects the conversation with a [too-long error Claude Code recognizes](https://code.claude.com/docs/en/errors.md#prompt-is-too-long). Claude Code doesn't run that recovery when a gateway [rewrites the error](https://code.claude.com/docs/en/llm-gateway-connect.md#troubleshoot-gateway-errors) to wording Claude Code doesn't recognize.

## Checking your current model

You can see which model you're currently using in two places:

* In the [status line](https://code.claude.com/docs/en/statusline.md), if you have one configured
* In `/status`, which also displays your account information

## Add a custom model option

Use `ANTHROPIC_CUSTOM_MODEL_OPTION` to add a single custom entry to the `/model` picker without replacing the built-in aliases. This is useful for testing model IDs that Claude Code does not list by default. For LLM gateway deployments, Claude Code can populate the picker from the gateway's `/v1/models` endpoint when `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` is set, so this variable is needed only when discovery is disabled or does not return the model you want. See [gateway model discovery](https://code.claude.com/docs/en/llm-gateway-protocol.md#model-discovery).

To list several models instead, in your own order and under labels you choose, set [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker). Its entry says which rows the picker keeps when that lineup replaces the built-in one.

This example sets all three variables to make a gateway-routed Opus deployment selectable. Claude Code reads environment variables at startup, so run the exports before launching `claude`, or restart an existing session to pick them up:

```bash theme={null}
export ANTHROPIC_CUSTOM_MODEL_OPTION="my-gateway/claude-opus-5-5"
export ANTHROPIC_CUSTOM_MODEL_OPTION_NAME="Opus via Gateway"
export ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION="Custom deployment routed through the internal LLM gateway"
```

`ANTHROPIC_CUSTOM_MODEL_OPTION_NAME` and `ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION` are optional:

* If you omit the name, the entry shows the model's name when Claude Code [recognizes the ID](#customize-pinned-model-display-and-capabilities), and the model ID otherwise.
* If you omit the description, Claude Code uses `Custom model (<model-id>)`.

Claude Code lists the custom entry after the built-in entries, and any [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) rows you append come after it.

When [`availableModels`](#restrict-model-selection) is set, include the custom model ID in the allowlist as well. Otherwise Claude Code filters the custom entry from the picker and rejects a `--model` selection of it like any other excluded model.

A custom ID that embeds a family name, such as `my-gateway/claude-opus-5-5`, counts as a specific entry for that family and disables its wildcard, so also list the versions you intend to keep selectable. See [Merge behavior](#merge-behavior).

## Environment variables

Use the following environment variables to control the model names that the aliases map to. Each value must be a full model name, or the equivalent identifier for your API provider. To choose the model your sessions start on, set [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions), which this table omits.

| Environment variable | Description |
| - | - |
| `ANTHROPIC_DEFAULT_FABLE_MODEL` | The model to use for `fable`, and the model ID Claude Code recognizes as a Fable model for [automatic model fallback](#automatic-model-fallback) on third-party providers |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | The model to use for `opus`, or for `opusplan` when Plan Mode is active. |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | The model to use for `sonnet`, or for `opusplan` when Plan Mode is not active. |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | The model to use for `haiku`, or background functionality |
| `CLAUDE_CODE_SUBAGENT_MODEL` | The default model for [subagents](https://code.claude.com/docs/en/sub-agents.md#choose-a-model), [agent team](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models) teammates, and [workflow](https://code.claude.com/docs/en/workflows.md) agents that aren't assigned a model another way. Accepts an alias such as `haiku` or a full model name. A per-invocation model or a definition's `model` field, including `inherit`, takes precedence. To change that, set [`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`](https://code.claude.com/docs/en/sub-agents#run-every-subagent-on-one-model) |

On third-party providers, [Customize pinned model display and capabilities](#customize-pinned-model-display-and-capabilities) describes what a pinned model's row in the `/model` picker shows.

Note: `ANTHROPIC_SMALL_FAST_MODEL` is deprecated in favor of
`ANTHROPIC_DEFAULT_HAIKU_MODEL`.

## Pin models for third-party deployments

Pin model versions before rolling out Claude Code on [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md), [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md), [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md), [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md), or [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md). Pinning lets you control when your users move to a new model.

Without pinning, Claude Code uses model aliases such as `fable`, `opus`, `sonnet`, and `haiku` that resolve to a built-in default model ID for each provider. That default can lag the newest Anthropic release, and the model it points to may not yet be enabled in a user's account. When the default is unavailable:

* **Amazon Bedrock and Google Cloud's Agent Platform**: after a [startup check](https://code.claude.com/docs/en/amazon-bedrock.md#startup-model-checks), users see a notice and the session falls back to an earlier version of the default model. When the default is an Opus model and no Opus version is available, the session falls back to the default Sonnet model.
* **Microsoft Foundry**: Claude Code switches to an older model or the request fails.

On Amazon Bedrock and Google Cloud's Agent Platform, a user who starts the session on a specific Sonnet or Opus version, for example with `--model`, `ANTHROPIC_MODEL`, or the `model` setting, pins that version as the session's default for the matching alias: the startup check skips the built-in default it replaces and shows no fallback notice. Before v2.1.211, the check ran and could show a notice even when a session model was explicitly configured.

> [!WARNING]
>
> If you use [Google Cloud's Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/sonnet-4-5), [Microsoft Foundry, Claude Platform on AWS, or Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/about-claude/model-deprecations), move off Sonnet 4.5. The model has retired on these platforms, so update your configuration:
>
> * **On any Claude Code version**: replace Sonnet 4.5 wherever your configuration names it, such as in the `ANTHROPIC_DEFAULT_SONNET_MODEL` or `ANTHROPIC_MODEL` environment variable, the `--model` flag, or the `availableModels` allowlist.
> * **Before Claude Code v2.1.332, on Agent Platform or Microsoft Foundry**: the `sonnet` alias resolves to Sonnet 4.5, and so does the default model on Microsoft Foundry. Set the `ANTHROPIC_DEFAULT_SONNET_MODEL` environment variable to a newer model such as `claude-sonnet-5`, or on Microsoft Foundry to the newer model's deployment name. Set the `ANTHROPIC_DEFAULT_OPUS_MODEL` environment variable too, or the default model on Agent Platform can become the Sonnet model you set.
>   * If an enforced `availableModels` list has `sonnet` and no Opus, put the newer model's ID there in its place.
>
> Requests to Sonnet 4.5 on these platforms fail, including background tasks.

Use the following environment variables with version-specific model IDs for your provider:

| Provider | Example |
| :- | :- |
| Amazon Bedrock | `export ANTHROPIC_DEFAULT_OPUS_MODEL='us.anthropic.claude-opus-4-8'` |
| Google Cloud's Agent Platform | `export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'` |
| Microsoft Foundry | `export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'` |

Apply the same pattern for `ANTHROPIC_DEFAULT_FABLE_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, and `ANTHROPIC_DEFAULT_HAIKU_MODEL`. For current and legacy model IDs across all providers, see [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview). To upgrade users to a new model version, update these environment variables and redeploy.

### Context window for a pinned model ID

The [context window](#extended-context) for a pinned model ID depends on which model Claude Code matches the ID to. For example, an ID matches when it contains the model's Anthropic API ID, as `us.anthropic.claude-opus-4-8` does, or when a [`modelOverrides`](#override-model-ids-per-version) entry maps the model to it.

These are the default windows for each kind of ID:

* **An ID matched to a model with a native 1M window, such as Opus 4.8 or Sonnet 5**: 1M
* **An ID matched to another model**: 200K. For Opus 4.6 or Sonnet 4.6, append `[1m]` to the ID to get 1M.
* **An ID that Claude Code can't match to a model**: 1M. If the model behind the ID accepts less, [set the real window](#correct-the-window-for-a-gateway-or-custom-model-id). Before v2.1.323, Claude Code assumed 200K by default, so on those versions append `[1m]` to the ID if the model accepts 1M.

This example pins Opus 4.6 with the 1M context window:

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-6[1m]'
```

These rules apply to the `[1m]` suffix:

* Claude Code strips the suffix before sending the model ID to your provider.
* Only append `[1m]` when the underlying model [supports 1M context](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model).
* To get the 1M window on Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry, add the suffix in each variable that names Opus 4.6 or Sonnet 4.6.

To reach the 1M window without adding the suffix to `ANTHROPIC_DEFAULT_OPUS_MODEL`, your users run `/model opus[1m]`, and Claude Code applies the suffix to the model the variable names. `/model sonnet[1m]` works the same way.

### Add provider model IDs to an `availableModels` allowlist

[`availableModels`](#restrict-model-selection) filtering matches on a model alias such as `opus`, a version prefix such as `claude-opus-4-8`, or the full provider-form model ID. Provider-specific prefixes such as `us.anthropic.` are not stripped, so to allow a specific model, map it through [`modelOverrides`](#override-model-ids-per-version) or list its full provider-form ID:

* **Google Cloud's Agent Platform**: when the ID Claude Code requests carries an `@` date, such as `claude-sonnet-4-5@20250929`, include the date in your allowlist entry. On its own, `claude-sonnet-4-5` doesn't match that ID under either [`availableModelsMatch`](https://code.claude.com/docs/en/settings-reference#availablemodelsmatch) setting.
* **Pinned models**: list the value you set in the model's `ANTHROPIC_DEFAULT_*_MODEL` variable

Any `[1m]` suffix is stripped from both the allowlist entry and the requested model before matching.

#### Hide older versions of a pinned model

On Amazon Bedrock and Google Cloud's Agent Platform, the `/model` picker can list versions older than the one you pin with an `ANTHROPIC_DEFAULT_*_MODEL` variable. For example, if you pin `us.anthropic.claude-opus-4-8` on Amazon Bedrock, users on Claude Code v2.1.345 or later can also select **Opus 4.7** or **Opus 4.6 (1M context)**. The older versions can include ones you haven't enabled with your provider.

By default, the picker hides the row for each newer version of the pinned model unless the session is using that version or started on it. To hide the older versions too, add the [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) key to your [managed settings](https://code.claude.com/docs/en/managed-settings.md) with its `replaceBuiltInOptions` field set to `true`. Then list the rows to show in the `options` field:

* **Pinned models**: use the [alias](#model-aliases), such as `opus`
* **Other models**: use your provider's model ID
* **Fallbacks**: to keep [automatic model fallback](#automatic-model-fallback) working, add your provider's IDs for the fallback versions. For example, add versions 4.8, 5, and 5.5 if you haven't pinned Opus, and versions 5 and 5.5 if you haven't pinned Sonnet.

This example hides the older versions in a deployment that pins Fable, Opus, Sonnet, and Haiku:

```json theme={null}
{
  "modelPicker": {
    "replaceBuiltInOptions": true,
    "options": [
      { "model": "fable" },
      { "model": "opus" },
      { "model": "sonnet" },
      { "model": "haiku" }
    ]
  }
}
```

To confirm the change, run `/model` in a new session. The picker shows the **Default** row, rows from your list such as **opus**, and any other model the session is using.

Users can still select a hidden model by its ID, for example with the `--model` flag. To block one, see [Restrict model selection](#restrict-model-selection).

### Customize pinned model display and capabilities

When you pin a model on a third-party provider, its row in the `/model` picker shows the model's name by default if Claude Code recognizes the pinned ID, and the raw ID otherwise:

* **Recognized**: the exact ID of a model Claude Code knows, such as its Anthropic API ID or your provider's or gateway's form of it, with or without the `[1m]` suffix. Pin `us.anthropic.claude-sonnet-4-5-20250929-v1:0` and the row reads `Sonnet 4.5`.
* **Not recognized**: any other ID, such as an application inference profile ARN or a model version Claude Code doesn't know, unless a [`modelOverrides`](#override-model-ids-per-version) entry maps a model to that ID. On Microsoft Foundry, deployment names are user-defined, so Claude Code never recognizes a pinned ID there, mapped or not, and the row shows the deployment name by default.

When a row shows the model's name, its default description includes the pinned ID.

You can set the display name and description yourself and declare capabilities with companion environment variables for each pinned model. These variables take effect on third-party providers such as Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry. The `_NAME` and `_DESCRIPTION` variables also take effect when `ANTHROPIC_BASE_URL` points to an [LLM gateway](https://code.claude.com/docs/en/llm-gateway).

| Environment variable | Description |
| - | - |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_NAME` | Display name for the pinned Opus model in the `/model` picker. When not set, the row shows the model's name if Claude Code recognizes the pinned ID, and the pinned ID otherwise |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION` | Display description for the pinned Opus model in the `/model` picker. When not set, the row shows a default description that begins `Custom Opus model` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES` | Comma-separated list of capabilities the pinned Opus model supports |

The same `_NAME`, `_DESCRIPTION`, and `_SUPPORTED_CAPABILITIES` suffixes are available for `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_FABLE_MODEL`, and `ANTHROPIC_CUSTOM_MODEL_OPTION`.

Claude Code enables features like [effort levels](#adjust-effort-level) and [extended thinking](#extended-thinking) by matching the model ID against known patterns. Provider-specific IDs such as Amazon Bedrock ARNs or custom deployment names often don't match these patterns, leaving supported features disabled. Set `_SUPPORTED_CAPABILITIES` to tell Claude Code which features the model actually supports:

| Capability value | Enables |
| - | - |
| `effort` | [Effort levels](#adjust-effort-level) and the `/effort` command |
| `xhigh_effort` | The `xhigh` effort level |
| `max_effort` | The `max` effort level |
| `thinking` | [Extended thinking](#extended-thinking) |
| `adaptive_thinking` | Adaptive reasoning that dynamically allocates thinking based on task complexity |
| `interleaved_thinking` | Thinking between tool calls |

When `_SUPPORTED_CAPABILITIES` is set, Claude Code enables the listed capabilities and disables the unlisted ones for the matching pinned model. When the variable is unset, Claude Code falls back to built-in detection based on the model ID.

This example pins Opus to an Amazon Bedrock custom model ARN, sets a friendly name, and declares its capabilities:

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='arn:aws:bedrock:us-east-1:123456789012:custom-model/abc'
export ANTHROPIC_DEFAULT_OPUS_MODEL_NAME='Opus via Bedrock'
export ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION='Opus 4.7 routed through a Bedrock custom endpoint'
export ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES='effort,xhigh_effort,max_effort,thinking,adaptive_thinking,interleaved_thinking'
```

### Override model IDs per version

On platforms that embed Claude Code and set [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars), the host's model configuration takes precedence over managed model settings, while a managed `availableModels` allowlist stays in force unless the host supplies its own; [Exceptions to managed settings precedence](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence) says which keys and variables the host overrides.

The family-level environment variables above configure one model ID per family alias. If you need to map several versions within the same family to distinct provider IDs, use the `modelOverrides` setting instead.

`modelOverrides` maps individual Anthropic model IDs to the provider-specific strings that Claude Code sends to your provider's API. When a user selects a mapped model in the `/model` picker, Claude Code uses your configured value instead of the built-in default.

This lets enterprise administrators route each model version to a specific Amazon Bedrock inference profile ARN, Google Cloud's Agent Platform version name, or Microsoft Foundry deployment name for governance, cost allocation, or regional routing.

Set `modelOverrides` in your [settings file](https://code.claude.com/docs/en/settings.md#where-settings-live):

```json theme={null}
{
  "modelOverrides": {
    "claude-opus-4-7": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-prod",
    "claude-opus-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-46-prod",
    "claude-sonnet-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-prod"
  }
}
```

Keys must be Anthropic model IDs as listed in the [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview). For dated model IDs, include the date suffix exactly as it appears there. Unknown keys are ignored.

To stop the `[claude-code:unrecognized_model]` [diagnostic line](https://code.claude.com/docs/en/errors.md#unrecognized-model-id-on-a-request) for an ID such as a gateway alias, add an entry with that ID as its value.

Overrides replace the built-in model IDs that back each entry in the `/model` picker. On Amazon Bedrock, `modelOverrides` entries take precedence over any inference profiles that Claude Code discovers automatically at startup. Claude Code passes values that are already provider-native, such as Amazon Bedrock inference profile ARNs or Microsoft Foundry deployment names, to the provider as-is.

#### Use `modelOverrides` with `--model` and `availableModels`

Overrides also apply when you pass an Anthropic model ID directly through `--model`, the `ANTHROPIC_MODEL` environment variable, or an `ANTHROPIC_DEFAULT_*_MODEL` environment variable. Before v2.1.200, `--model` and the environment-variable values reached the provider as-is without going through the override map.

On Amazon Bedrock, Google Cloud's Agent Platform, and [Mantle](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint), an Anthropic model ID with no `modelOverrides` entry resolves to a provider-specific ID when the provider supports that model version. Mantle supports a subset of versions. For an Anthropic model ID outside that subset, Claude Code sends the raw ID to Mantle without mapping it, unless a `modelOverrides` entry covers it.

`modelOverrides` works alongside `availableModels`. The allowlist is evaluated against the Anthropic model ID, not the override value, so an entry like `"opus"` in `availableModels` continues to match even when Opus versions are mapped to ARNs. When `enforceAvailableModels` is set in managed settings, the enforced Default resolves through `modelOverrides` from [managed settings](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) only. An admin's mapping, such as a version pinned to an inference profile ARN, is honored in the enforced Default. Overrides from user or project settings do not affect it.

When `availableModels` is set in [managed settings](https://code.claude.com/docs/en/managed-settings.md), only `modelOverrides` from managed settings apply to an Anthropic model ID passed directly through `--model` or the environment variables above. Claude Code ignores overrides in user or project settings for those IDs, and never resolves an ID the managed list excludes through `modelOverrides` from any settings source. This managed-source restriction requires Claude Code v2.1.200 or later. See [Restrict model selection](#restrict-model-selection) for how blocked IDs are handled.

## Version history

This table lists the Claude Code version at which each model alias changed the model it resolves to, newest first.

| Version | Change |
| :- | :- |
| v2.1.354 | `opus` resolves to Opus 5.6 and `sonnet` to Sonnet 5.6. In Claude apps gateway sessions, the aliases resolve to these models only after the gateway [offers them](https://code.claude.com/docs/en/claude-apps-gateway-config.md#offer-a-later-opus-or-sonnet). Earlier versions use Sonnet 4.5 on the Amazon Bedrock Invoke API, 4.6 on Claude Platform on AWS, and 5.5 on Claude Models on Google Cloud (Anthropic managed) |
| v2.1.354 | On the Amazon Bedrock Invoke API, [EU and Asia Pacific regions](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region) can keep Opus 5.5 and Sonnet 4.5 |
| v2.1.354 | `default` resolves to Sonnet 5.6 where it was Sonnet 5.5, such as on Microsoft Foundry. Outside Enterprise plans, an Opus default resolves to Opus 5.6 on providers where `opus` does |
| v2.1.352 | In Claude apps gateway sessions, `opus` and `sonnet` resolve to versions that [the gateway sets](https://code.claude.com/docs/en/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) |
| v2.1.332 | `sonnet` resolves to Sonnet 5.5 on Google Cloud's Agent Platform and Microsoft Foundry, and to Sonnet 5 on Mantle alone. `opus` and `default` on Foundry resolve to Opus 5.5 and Sonnet 5.5 |
| v2.1.321 | `fable` resolves to Fable 5.2, except in Claude apps gateway sessions |
| v2.1.321 | `best` resolves to the same model as `opus`. Earlier versions use the model `fable` resolves to, where Fable is available |
| v2.1.293 | `haiku` resolves to Haiku 5.5 on the Anthropic API |
| v2.1.284 | `sonnet` resolves to Sonnet 5.5 on the Anthropic API |
| v2.1.280 | `opus` resolves to Opus 5.5 on the Anthropic API, Claude Platform on AWS, Amazon Bedrock, and Google Cloud's Agent Platform |
| v2.1.280 | `default` resolves to Opus 5.5 on subscription plans and the Anthropic API. Earlier versions use Sonnet on Pro and Team Standard |
| v2.1.257 | `fable` resolves to Fable 5.1, except in Claude apps gateway sessions |
| v2.1.219 | `opus` resolves to Opus 5 on the Anthropic API, Claude Platform on AWS, Amazon Bedrock, and Agent Platform |
| v2.1.207 | `opus` resolves to Opus 4.8 on Claude Platform on AWS, Amazon Bedrock, and Agent Platform |
| v2.1.197 | `sonnet` resolves to Sonnet 5 on the Anthropic API |
| v2.1.154 | `opus` resolves to Opus 4.8 on the Anthropic API |
| Earlier | `opus` resolves to Opus 4.7 on Claude Platform on AWS and to Opus 4.6 on Amazon Bedrock and Agent Platform. `fable` resolves to Fable 5 and `haiku` resolves to Haiku 4.5 on every provider |
