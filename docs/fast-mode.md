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

# Speed up responses with fast mode

> Get faster Opus and Fable responses in Claude Code by toggling fast mode with `/fast`.

> [!NOTE]
>
> Fast mode for Claude Fable 5.2 and Claude Opus 5.5 is available. Fast mode for Claude Opus 5 is in [research preview](#research-preview).

Fast mode is a high-speed configuration for supported models, making the model up to 2.5x faster at a higher cost per token. Toggle it on with `/fast` when you need speed for interactive work such as rapid iteration or live debugging, and toggle it off when cost matters more than latency.

On the Anthropic API, fast mode is supported on Fable 5.2, Opus 5.5, and Opus 5. It isn't generally available for [Opus 5.6](#opus-5-6-and-fast-mode). On subscription plans, fast mode bills to usage credits only. See [Requirements](#requirements) and [pricing](#understand-the-cost-tradeoff).

> [!WARNING]
>
> Fast mode for Opus 4.8 was deprecated on October 30, 2026, and removed on November 30, 2026. If Opus 4.8 is still your model with fast mode on, the API rejects your requests. Switch to Opus 5.5 or turn fast mode off in your session:
>
> * **To keep fast mode**: run [`/model claude-opus-5-5`](https://code.claude.com/docs/en/model-config#setting-your-model) to switch to Opus 5.5, which requires Claude Code v2.1.280 or later. If a new session still starts on Opus 4.8, see [A new session starts on a different model than you picked](https://code.claude.com/docs/en/model-config.md#a-new-session-starts-on-a-different-model-than-you-picked).
> * **To stay on Opus 4.8 at standard speed**: run [`/fast off`](https://code.claude.com/docs/en/commands#all-commands)

## Toggle fast mode

On Google Cloud, `/fast` and the `fastMode` setting work differently, so follow the section for [Agent Platform](#use-fast-mode-on-agent-platform) or [Claude Models on Google Cloud (Anthropic managed)](#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed) instead.

Toggle fast mode in any of these ways:

* Run `/fast`, press Space to toggle on or off, then press Enter to confirm
* In the [VS Code extension](https://code.claude.com/docs/en/vs-code.md), use the **Toggle fast mode** command
* On a model that supports fast mode, set `"fastMode": true` in your [user settings file](https://code.claude.com/docs/en/settings.md). On Fable 5.2, that setting alone has no effect until you run `/fast` while using Fable 5.2.

By default on the Anthropic API, fast mode you turn on in an interactive session persists across sessions on a supported model. On Fable 5.2, fast mode persists only if you [turned it on while using Fable 5.2](#switch-models-while-fast-mode-is-on). You can configure fast mode to reset each session. See [require per-session opt-in](#require-per-session-opt-in) for details.

To use `/fast` in [non-interactive mode](https://code.claude.com/docs/en/headless.md) outside a [cloud session](#use-fast-mode-in-cloud-sessions), start the session with fast mode in its [`--settings`](https://code.claude.com/docs/en/cli-reference#cli-flags) value. If you then toggle fast mode, the change affects that session only.

This example runs one prompt on Opus 5.5 in fast mode:

```bash theme={null}
claude -p "Summarize this project" --model claude-opus-5-5 --settings '{"fastMode": true}'
```

For the best cost efficiency, enable fast mode at the start of a session rather than switching mid-conversation. See [understand the cost tradeoff](#understand-the-cost-tradeoff) for details.

When you enable fast mode with `/fast`:

* On the Anthropic API, Claude Code switches you from most models without fast mode to Opus 5.5 by default
* You'll see a confirmation message: "Fast mode ON"
* A small `↯` icon appears next to the prompt while fast mode is active

When you disable fast mode with `/fast` again, you remain on your current model. To switch to a different model, use `/model`.

### Toggle fast mode while Claude is working

You can turn fast mode off or on with `/fast` while Claude is working:

* **Off**: the running turn and any running [subagents](https://code.claude.com/docs/en/sub-agents.md) or [in-process teammates](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode) use standard speed from their next request to the model. Before v2.1.354, the running turn and its subagents could finish in fast mode.
* **On**: if the running turn started at standard speed, fast mode takes effect from your next turn.
* **Back on**: when you turn fast mode back on during a turn that started in fast mode, that turn returns to fast mode from its next request.

If Claude Code also [switches your model](#toggle-fast-mode) when you turn fast mode on, it uses the new model from its next request in the running turn.

### Switch models while fast mode is on

Fast mode follows your model switches:

* **Switch away**: when you switch to most unsupported models, such as Opus 4.7, fast mode turns off.
* **Switch back**: if fast mode turned off, it comes back on a supported Opus model when your saved preference is on. With [per-session opt-in](#require-per-session-opt-in), run `/fast` instead.
* **Switch to Opus 4.8 on the Anthropic API**: requests fail while fast mode is on. Fast mode stays on through the switch, or comes back when your saved preference is on and [per-session opt-in](#require-per-session-opt-in) isn't set. To use Opus 4.8 at standard speed, run `/fast off`.
* **Switch to Fable 5.2**: fast mode turns off unless you turned it on while using Fable 5.2. To turn it on, run `/fast` on Fable 5.2. Unless you've set [per-session opt-in](#require-per-session-opt-in), that choice lasts across sessions on the Anthropic API until you turn fast mode off or turn it on with another model.

### Opus 5.6 and fast mode

On the Anthropic API, including subscription plans, fast mode isn't generally available for Opus 5.6. With fast mode on, Claude Code uses Opus 5.5 where it can:

* **New sessions**: terminal, VS Code, and Agent SDK sessions start on Opus 5.5 at fast mode pricing until you select Opus 5.6. This applies when your account's [default model](https://code.claude.com/docs/en/model-config.md#default-model-setting) or your saved `opus` alias would start you on Opus 5.6.
* **If you select Opus 5.6**: it runs at standard speed, even though `/fast` shows **ON**. To return to fast mode, run `/model claude-opus-5-5`.
* **[Background sessions](https://code.claude.com/docs/en/agent-view.md)**: these don't switch to Opus 5.5, so Opus 5.6 runs at standard speed.

After a [flagged request](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback), Claude Code can move your session from Opus 5.6 to a model with fast mode, such as Opus 5. If fast mode is on, later turns can then be billed at fast mode pricing.

### Use fast mode in cloud sessions

Fast mode works in [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) when it's available on your account, whether the session runs on Anthropic-managed infrastructure or a [self-hosted runner](https://code.claude.com/docs/en/self-hosted-environments) on the Anthropic API. Requires Claude Code v2.1.271 or later in the session's environment.

Type `/fast on` in the session to turn fast mode on. It stays on for that session only and isn't saved as your default. The [requirements](#requirements) apply in cloud sessions too.

In the browser at [claude.ai/code](https://claude.ai/code), you can also turn fast mode on and off from the model menu on the message box. The menu shows the switch when your plan includes fast mode and the selected model supports it.

## Understand the cost tradeoff

Fast mode has higher per-token pricing than standard speed. These are Anthropic's rates:

| Model | Input (MTok) | Output (MTok) |
| - | - | - |
| Fable 5.2 | \$16 | \$80 |
| Opus 5.6 on [Claude Models on Google Cloud (Anthropic managed)](#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed) | \$8 | \$40 |
| Opus 5.5 | \$8 | \$40 |
| Opus 5 | \$10 | \$50 |

Fast mode pricing is flat across the full 1M token context window. For the standard rate to compare against, see the [Claude pricing reference](https://platform.claude.com/docs/en/about-claude/pricing).

> [!NOTE]
>
> The first time you enable fast mode in a conversation, the conversation so far is billed as a [cache write](https://platform.claude.com/docs/en/about-claude/pricing#prompt-caching) at fast mode pricing. The charge is smallest at the start. Part or all of the conversation is billed again on each later switch, because fast mode and standard speed keep [separate caches](https://code.claude.com/docs/en/prompt-caching.md#turning-on-fast-mode).

### See where fast mode spend appears

You see fast mode spend in a different place depending on how you signed in, so first run [`/status`](https://code.claude.com/docs/en/commands#all-commands) to check. If it shows a `Login method` row such as `Claude Max account`, you signed in with a Claude subscription. If it shows an `API key` row instead, your requests bill to a Claude Console organization.

* **Pro, Max, and Ultra**: you pay for fast mode from your usage credits. Go to [**Settings > Usage**](https://claude.ai/settings/usage) on claude.ai, where the **Usage credits** section shows how much you've spent in usage credits this month. That figure includes fast mode but doesn't break it out separately.
* **Team and Enterprise**: your organization pays for your fast mode usage from its usage credits. To see your own usage-credits spend, run [`/usage`](https://code.claude.com/docs/en/costs#check-your-usage-credits-spend). For where your organization sees that spend, see [Claude for Teams and Enterprise](https://code.claude.com/docs/en/costs.md#claude-for-teams-and-enterprise).
* **Claude Console**: your organization pays for fast mode with the rest of its API usage. On the Console [Usage](https://platform.claude.com/usage) and [Cost](https://platform.claude.com/cost) pages, select **Speed** in the **Group by** menu to separate fast mode from standard-speed usage. You see that option only when the selected date range includes fast mode usage.

## Decide when to use fast mode

Fast mode is best for interactive work where response latency matters more than cost:

* Rapid iteration on code changes
* Live debugging sessions
* Time-sensitive work with tight deadlines

Standard mode is better for:

* Long autonomous tasks where speed matters less
* Batch processing or CI/CD pipelines
* Cost-sensitive workloads

### Fast mode vs effort level

Fast mode and effort level both affect response speed, but differently:

| Setting | Effect |
| - | - |
| **Fast mode** | Same model quality, lower latency, higher cost |
| **Lower effort level** | Less thinking time, faster responses, potentially lower quality on complex tasks |

You can combine both: use fast mode with a lower [effort level](https://code.claude.com/docs/en/model-config.md#adjust-effort-level) for maximum speed on straightforward tasks.

## Requirements

Fast mode requires all of the following:

* **Supported provider**: fast mode is available through the Anthropic Console API, for Claude subscription plans using usage credits, and on Google Cloud. For the conditions on Google Cloud, see [Agent Platform](#use-fast-mode-on-agent-platform) or [Claude Models on Google Cloud (Anthropic managed)](#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed).

  Fast mode is not available on Amazon Bedrock, Microsoft Foundry, or Claude Platform on AWS, where `/fast` reports "Fast mode is not available on this provider". Console organizations must also have [fast mode access provisioned](#enable-fast-mode-for-your-organization) to use it with Opus 5.
* **Usage credits turned on for subscription plans**: on a Pro, Max, Ultra, Team, or Enterprise plan, your account must have [usage credits](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription) turned on, which allows billing beyond your plan's included usage. Until they're on, `/fast` reports "Fast mode requires usage credits". To turn them on, follow the step for your plan:
  * On Pro, Max, and Ultra, turn them on in the **Usage credits** section of [**Settings > Usage**](https://claude.ai/settings/usage) on claude.ai, or run `/usage-credits` to open that page.
  * On Team and Enterprise, a member with billing access turns them on for the organization at [**Organization settings > Usage**](https://claude.ai/admin-settings/usage), and a member without it runs `/usage-credits` to send the organization's admins a request.

> [!NOTE]
>
> Fast mode usage draws directly from usage credits, even if you have remaining usage on your plan.

* **Paid Console organization**: Claude Console accounts don't use usage credits, and your organization pays for fast mode per token with the rest of its API usage. On the Console's free Evaluation plan, `/fast` shows "Fast mode unavailable during evaluation. Please purchase credits." To clear it, purchase credits in your [Console billing settings](https://platform.claude.com/settings/billing).

  Fast mode with Fable 5.2 or Opus 5.5 also depends on your organization's [usage tier](https://platform.claude.com/docs/en/api/rate-limits).
* **Owner enablement for Team and Enterprise**: fast mode is disabled by default for Team and Enterprise organizations. An Owner must explicitly [enable fast mode](#enable-fast-mode-for-your-organization) before users can access it.

> [!NOTE]
>
> Four organization settings can block turning fast mode on with `/fast`:
>
> * **Fast mode not enabled**: if fast mode hasn't been enabled for your organization, turning fast mode on with `/fast` shows "Fast mode has been disabled by your organization."
> * **Fast mode turned off by managed settings**: if your organization deploys [managed settings](https://code.claude.com/docs/en/managed-settings.md) that set [`fastMode: false`](https://code.claude.com/docs/en/settings-reference#fastmode), turning fast mode on with `/fast` shows the same "Fast mode has been disabled by your organization" message.
> * **Per-session opt-in required**: managed settings that set [`fastModePerSessionOptIn: true`](#require-per-session-opt-in) refuse `/fast on` with the same message everywhere except an interactive terminal session.
> * **Fast-mode model not allowed**: if your organization's [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) allowlist excludes the model `/fast` switches to, turning it on is refused with "is not in your organization's allowed models". In a session already running on an allowed model that supports fast mode, `/fast` instead enables fast mode on your current model without switching models.

### Enable fast mode for your organization

Where you enable fast mode depends on which product your organization uses:

* **Console** (API customers): an admin enables it at [**Capabilities > Claude Code**](https://platform.claude.com/settings/claude-code)
* **Claude AI** (Team and Enterprise): an Owner enables it at [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code)

Console organizations that use Claude Opus 5 also need provisioned access, as described in [fast mode on the Claude API](https://platform.claude.com/docs/en/build-with-claude/fast-mode). Until your organization has that access, fast mode requests on Opus 5 hit the [fast mode rate limit](#handle-rate-limits) and fall back to standard speed.

Another option to disable fast mode entirely is to set `CLAUDE_CODE_DISABLE_FAST_MODE=1`. See [Environment variables](https://code.claude.com/docs/en/env-vars.md).

### Use fast mode on Agent Platform

On [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md), you can turn fast mode on for Opus 5.6 and Fable 5.2. Requires Claude Code v2.1.322 or later for Fable 5.2, and v2.1.354 or later for Opus 5.6. In the Code tab of [Claude Desktop](https://code.claude.com/docs/en/desktop.md), Opus 5.6 runs at standard speed on this provider.

To use fast mode, run Opus 5.6 or Fable 5.2 in the global [region](https://code.claude.com/docs/en/google-vertex-ai.md#region-configuration) or the US or EU multi-region. In another region, `/fast` reports `Fast mode needs Vertex region global, us or eu`, and non-interactive sessions run at standard speed.

Set the region in your shell before you start Claude Code, for example to `global` for both models:

```bash theme={null}
export VERTEX_REGION_CLAUDE_5_6_OPUS=global
export VERTEX_REGION_CLAUDE_FABLE_5_2=global
```

Then turn fast mode on:

* **In an interactive session**: run `/fast` in each session. In the terminal, select Opus 5.6 or Fable 5.2 in `/model` first. From a model without fast mode on Agent Platform, `/fast` switches you to one of the two.
* **In [non-interactive mode](https://code.claude.com/docs/en/headless.md)**: pass Opus 5.6 or Fable 5.2 as [`--model`](https://code.claude.com/docs/en/cli-reference#cli-flags) and fast mode in [`--settings`](https://code.claude.com/docs/en/cli-reference#cli-flags), for example:

  ```bash theme={null}
  claude -p "Summarize this project" --model claude-fable-5-2 --settings '{"fastMode": true}'
  ```

On Agent Platform, `"fastMode": true` in your user, project, local, or managed settings has no effect.

If Agent Platform refuses fast mode, Claude Code falls back to standard speed. An interactive session then shows one of these terminal messages:

* `Using standard speed on <model> · fast mode wasn't available`: run `/fast on` to try fast mode again
* `Fast mode paused: your cloud provider refused a fast request · trying again in 30m`: Agent Platform answered a fast mode request with a 403 or 404 error. To try sooner, run `/fast on`. Requires Claude Code v2.1.323 or later.

### Use fast mode on Claude Models on Google Cloud (Anthropic managed)

On [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md), you can turn fast mode on for Opus 5.5 and later and for Fable 5.2. Requires Claude Code v2.1.352 or later. For Opus 5.6, use v2.1.354 or later. For rates, see [fast mode pricing](https://platform.claude.com/docs/en/about-claude/pricing#fast-mode-pricing). On this provider, fast mode isn't available in the Code tab of [Claude Desktop](https://code.claude.com/docs/en/desktop.md).

You can turn fast mode on in the following ways:

* **In an interactive session**: run `/fast` in each session. It switches you to Opus 5.5 from a model without fast mode on this provider.
* **In [non-interactive mode](https://code.claude.com/docs/en/headless.md)**: pass Opus 5.5 or later, or Fable 5.2, as [`--model`](https://code.claude.com/docs/en/cli-reference#cli-flags) and fast mode in [`--settings`](https://code.claude.com/docs/en/cli-reference#cli-flags), for example:

  ```bash theme={null}
  claude -p "Summarize this project" --model claude-opus-5-5 --settings '{"fastMode": true}'
  ```

On this provider, Claude Code ignores `"fastMode": true` when it's saved in your user, project, local, or managed settings.

If you see one of these terminal messages, with your model's name in the first, your session fell back to standard speed:

* `Using standard speed on Opus 5.5 · fast mode wasn't available`: run `/fast on` to try fast mode again
* `Fast mode paused: your cloud provider refused a fast request · trying again in 30m`: a fast mode request failed with a 403 or 404 error. To try sooner, run `/fast on`.

### Use fast mode behind proxies and LLM gateways

Before offering fast mode on the Anthropic API, Claude Code checks your organization's fast mode availability with a request directly to `api.anthropic.com`. The check doesn't follow [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/llm-gateway-connect#set-the-base-url-and-credential), so on a network that routes Claude traffic through an [LLM gateway](https://code.claude.com/docs/en/llm-gateway) and blocks direct egress to `api.anthropic.com`, the check fails even though inference requests work.

The check does use a configured [HTTP proxy](https://code.claude.com/docs/en/network-config.md#proxy-configuration), so a network block fails the check only where `api.anthropic.com` is unreachable even through the proxy. If your organization has fast mode enabled and `/fast` says otherwise, find the message it shows among these cases.

#### Fast mode unavailable due to network connectivity issues

The availability check failed, for example because your network blocks `api.anthropic.com`, and requests run at standard speed. A check that succeeded in the past keeps working from its cached result, so a blocked check mostly affects new installations.

To restore fast mode, allowlist direct egress to `api.anthropic.com`, or set `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1`, which treats a failed check as available and still honors a "disabled by your organization" response.

#### Fast mode is currently unavailable

Behind a gateway, check for these configurations, in which Claude Code doesn't send the availability check and has no earlier successful check cached:

* You point `ANTHROPIC_BASE_URL` at your gateway and set [`ANTHROPIC_API_KEY`](https://code.claude.com/docs/en/llm-gateway-connect#set-the-base-url-and-credential) to a gateway-issued key that isn't in the format of an Anthropic API key.
* You set [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/en/env-vars), so Claude Code skips the check.

To restore fast mode in either configuration, set `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1`.

#### Fast mode has been disabled by your organization

Behind a gateway, you can see this message even when your organization has fast mode enabled, in either of these configurations:

* You authenticate with [`ANTHROPIC_AUTH_TOKEN`](https://code.claude.com/docs/en/llm-gateway-connect#set-the-base-url-and-credential) alone, with no claude.ai login, no API key, and no cached successful check. Claude Code then treats fast mode as disabled by your organization without sending the request.
* A proxy intercepts the check and answers with its own page, for example a TLS-inspecting proxy returning an HTTP 200 block page. Claude Code reads that page as a response saying your organization has fast mode disabled.

In both cases, set `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK=1`, which skips the check entirely, rather than `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS`, which doesn't apply to either.

> [!NOTE]
>
> The `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK` and `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` variables change only the client-side availability check. If the API rejects a fast mode request because your organization has fast mode disabled, Claude Code retries the request at standard speed and turns fast mode off. `/fast` then reports that your organization has disabled fast mode.

### Require per-session opt-in

By default on the Anthropic API, fast mode a user turns on in an interactive session persists across sessions on a supported model. On Fable 5.2, fast mode persists only if the user [turned it on while using Fable 5.2](#switch-models-while-fast-mode-is-on).

To make every session start with fast mode off, set `fastModePerSessionOptIn` to `true` in any [settings file](https://code.claude.com/docs/en/settings.md#where-settings-live). Users then enable it with `/fast` in each session. Owners on [Team](https://claude.com/pricing?utm_source=claude_code\&utm_medium=docs\&utm_content=fast_mode_teams#team-&-enterprise) or [Enterprise](https://anthropic.com/contact-sales?utm_source=claude_code\&utm_medium=docs\&utm_content=fast_mode_enterprise) plans can deploy it organization-wide through [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md).

```json theme={null}
{
  "fastModePerSessionOptIn": true
}
```

This is useful for controlling costs in organizations where users run multiple concurrent sessions. The user's fast mode preference is still saved, so removing this setting restores the default persistent behavior.

When managed settings set the key, `/fast on` works only in an interactive terminal session. Everywhere else, including [non-interactive mode](https://code.claude.com/docs/en/headless.md), the [VS Code extension](https://code.claude.com/docs/en/vs-code.md), and [cloud sessions](#use-fast-mode-in-cloud-sessions), it's refused with a message that your organization has disabled fast mode.

## Handle rate limits

Fast mode has separate rate limits from standard speed; for Console organizations, the Claude Platform's [rate limits](https://platform.claude.com/docs/en/api/rate-limits) page describes them. When you hit the fast mode rate limit:

1. Fast mode automatically falls back to standard speed
2. The `↯` icon turns gray to indicate cooldown
3. You continue working at standard speed and pricing
4. When the cooldown expires, fast mode automatically re-enables

To disable fast mode manually instead of waiting for cooldown, run `/fast` again.

If you run out of usage credits mid-session, Claude Code retries each rejected fast mode request at standard speed and pricing, so you keep working, and there is no cooldown. How you see the rejection depends on the session type:

* In an interactive session, Claude Code shows a "Fast mode disabled · Out of usage credits" notification and turns fast mode off. Your saved fast mode preference doesn't change; run `/fast` to turn fast mode back on.
* In [non-interactive mode](https://code.claude.com/docs/en/headless.md) with `--output-format stream-json`, and through the Agent SDK, Claude Code emits the same text on the message stream as a `system` message with subtype `notification`. The message arrives once per turn while you're out of usage credits. Fast mode stays on.

## Research preview

Fast mode for Claude Opus 5 is a research preview feature, which means:

* The feature may change based on feedback
* Availability and pricing are subject to change
* The underlying API configuration may evolve

Report issues or feedback through Anthropic support.

## See also

* [Model configuration](https://code.claude.com/docs/en/model-config.md): switch models and adjust effort levels
* [Manage costs effectively](https://code.claude.com/docs/en/costs.md): track token usage and reduce costs
* [Status line configuration](https://code.claude.com/docs/en/statusline.md): display model and context information
