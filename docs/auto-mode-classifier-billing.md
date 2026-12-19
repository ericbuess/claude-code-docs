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

# Auto mode classifier request charges

> Resolve Claude Code's auto mode notice saying this session isn't eligible: what it means, why it appears, and what to do.

In [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode), a classifier checks actions such as shell commands and network requests before they run. Wherever [server-side checks are on](https://code.claude.com/docs/en/permission-modes.md#server-side-classifier-review), the server performs most of those checks as part of the session's own model requests.

This notice means the server's checks aren't reaching your session, so Claude Code is making its own classifier requests instead:

```text theme={null}
We're changing auto mode to no longer charge for classifier requests in Claude Code. However, this session isn't eligible.
```

Auto mode keeps working, and on your account those requests count toward your token usage as before, unless [the API has stopped accepting them](#stop-approval-prompts-behind-a-gateway).

The most common cause is an LLM gateway or proxy between Claude Code and the API, and when Claude Code can identify one, the notice names it. Press **Enter** to continue. If a gateway is the cause, see [Make the session eligible](#make-the-session-eligible) to keep the notice from appearing in new sessions.

## Respond to the notice

When you see the notice at the Claude Code prompt, Claude Code pauses the action it was about to check until you answer:

* **Press Enter to continue**: the paused action and the rest of the session use Claude Code's own classifier requests, billed as token usage as before, unless [the API has stopped accepting them](#stop-approval-prompts-behind-a-gateway). The notice doesn't appear again in that session. When the notice named a gateway, acknowledging it keeps it from reappearing on this machine for 24 hours.
* **Press Esc or Ctrl+C to cancel**: the paused action doesn't run and the current turn stops, with the session still in auto mode. The notice appears again before the next checked action.
* **Stop using auto mode**: after you answer, switch permission modes with `Shift+Tab`.

Your session continues in auto mode when the notice can't wait for an answer, as in [non-interactive mode](https://code.claude.com/docs/en/headless.md). On v2.1.337 or later, if [the API has stopped accepting Claude Code's own classifier requests](#stop-approval-prompts-behind-a-gateway), Claude Code can deny the actions auto mode would check.

With `-p`, look for the notice's text on stderr. In `stream-json` output, the notice is a `system` warning message, which Agent SDK applications can read from the message stream. After you acknowledge a notice naming a gateway, Claude Code can skip the notice's text on this machine for 24 hours.

## Stop approval prompts behind a gateway

When server-side checks aren't reaching your session and the API has stopped accepting Claude Code's fallback classifier requests, you approve most actions auto mode would check, or they're denied. In a terminal, you see `Auto mode can't check actions in this session, so this one needs your approval`. On v2.1.337 or later, the VS Code panel and the Desktop Code tab ask too.

On v2.1.337 or later, Claude Code denies an action instead of asking in `-p` runs, background sessions, [agent teammates' split panes](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode), Desktop routines, and, by default, the Agent SDK. It also denies instead of asking if `autoMode.soft_deny` or `autoMode.hard_deny` rules come from managed settings or the `--settings` flag.

On v2.1.337 or later, follow these steps to stop the prompts or denials:

1. Have your gateway pass the server's checks through, as [Make the session eligible](#make-the-session-eligible) describes.
2. Remove `CLAUDE_CODE_AUTO_MODE_SERVER=0` if you set it, and `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` if your gateway doesn't need it. Either variable can turn the server's checks off, and the `0` doesn't stop the prompts or denials.
3. Restart Claude Code. `/clear` isn't enough.

Pressing **Enter** at the classifier charge notice doesn't stop these prompts. If Claude Code offers to switch you to accept edits mode, that mode has no safety check.

## Make the session eligible

If a gateway keeps auto mode's server-side checks from reaching your sessions and you don't run it, send the requirements below to your company's admin or your gateway provider. Where [the upstream accepts the format that the gateway receives](https://code.claude.com/docs/en/llm-gateway-protocol.md#format-mismatch-with-the-upstream), Claude Code expects the gateway to pass requests and responses through unchanged, as the [gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol.md#feature-pass-through) describes:

* **Requests**: to let the checks through, the gateway forwards both the `anthropic-beta` header and the `safeguards` body field unchanged, because [the two travel as a pair](https://code.claude.com/docs/en/llm-gateway-protocol.md#beta-header-and-body-field-pairs). On the [Amazon Bedrock InvokeModel format](https://code.claude.com/docs/en/llm-gateway-protocol.md#api-formats), it forwards the `anthropic_beta` body field in place of the header.
* **Responses**: the gateway returns responses and streaming events without dropping fields or rewriting tool-use IDs. To let the checks' results through, it keeps the `safeguard_results` field.

Once your gateway does this, remove [`CLAUDE_CODE_AUTO_MODE_SERVER=0`](https://code.claude.com/docs/en/env-vars) if you set it. New sessions then use the server's checks again. `CLAUDE_CODE_AUTO_MODE_SERVER` is a temporary setting and may be removed in a later release.

Before [February 16, 2027](#when-the-fallback-ends), if you set `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` and leave `CLAUDE_CODE_AUTO_MODE_SERVER` unset, you turn the server's checks off, except as [Disable pre-release capabilities](https://code.claude.com/docs/en/llm-gateway-protocol.md#disable-pre-release-capabilities) describes.

### When Claude Code's own classifier requests end

From February 16, 2027, at 18:00 UTC, if you set `CLAUDE_CODE_AUTO_MODE_SERVER=0`, Claude Code v2.1.345 or later no longer sends its own classifier requests, on any provider. Outside [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), Claude Code also ignores the `0` from that date and asks the server to check each action that needs a check. To avoid those checks for most actions, use [Manual or Accept edits mode](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes).

On the Anthropic API, directly or through `ANTHROPIC_BASE_URL`, the server's checks also stay on from February 16, 2027, if you set `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`. Behind a gateway, [approval prompts](#stop-approval-prompts-behind-a-gateway) or denials can already replace Claude Code's own classifier requests, whatever `CLAUDE_CODE_AUTO_MODE_SERVER` is set to.

#### Keep auto mode's checks

To keep auto mode's checks, follow these steps before February 16, 2027:

1. Update each Claude Code you run to v2.1.345 or later, with [the steps for each install](https://code.claude.com/docs/en/errors.md#claude-code-does-not-support-this-model). From that date, on an earlier version, you can see a permission prompt, a denial, or [a request error](https://code.claude.com/docs/en/errors.md#auto-mode-needs-a-newer-version-of-claude-code).
2. Follow [the steps that stop the approval prompts or denials](#stop-approval-prompts-behind-a-gateway).
3. To see whether the server checks a setup, test it on v2.1.345 or later as [Debug auto mode checks](https://code.claude.com/docs/en/llm-gateway-protocol.md#debug-auto-mode-checks) describes. That section also covers a gateway that needs `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`.

#### Sessions without the server's checks

From February 16, 2027, you approve actions that auto mode would check, or [Claude Code denies them](#stop-approval-prompts-behind-a-gateway), in sessions such as these:

* Sessions with a non-Claude model, which Anthropic [doesn't support](https://code.claude.com/docs/en/llm-gateway)
* Sessions behind a gateway that doesn't forward [what the checks need](#make-the-session-eligible)
* Sessions in a [region without the checks yet](#why-the-notice-appears)

Actions that auto mode would check include shell commands that change something. Read-only actions and most file edits in your working directory still run without asking, apart from [protected paths](https://code.claude.com/docs/en/permission-modes.md#protected-paths).

In sessions without the server's checks, you see the same approval prompts or denials in [plan mode](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode) when it uses auto mode's checks. To avoid them, you can [switch permission modes](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes). For `-p` and Agent SDK runs, you can use [`dontAsk` mode](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) with allow rules.

## Why the notice appears

On a Pro, Max, Ultra, or Team plan, you never see the notice. To find out which sessions ask the server for the classifier checks, see [Server-side classifier review](https://code.claude.com/docs/en/permission-modes.md#server-side-classifier-review). If you see the notice, check for these usual causes:

* **An LLM gateway or proxy is in the path**: one that strips or rewrites request headers, drops request fields it doesn't recognize, or edits responses. The server then never receives the request for checks, or Claude Code never receives the results. When your configuration or the responses identify the gateway, the notice names it.
* **Server-side checks haven't reached your platform, region, or credential yet**: whether a platform or region performs them depends on that platform's rollout. If you see the notice with no gateway or proxy in the path and it keeps appearing, this is the likely cause. To confirm, contact support or your company's admin, or report it with `/feedback`.

To check a session that's in auto mode, run `/status` at the Claude Code prompt: its **Auto mode server** row reads `Enabled` while the server's checks decide the session's actions and `Disabled` once the session has fallen back.

When a gateway cuts responses short or rewrites the results into a form Claude Code can't read, you get denials with no verdict in place of this notice; see [Server-side classifier review](https://code.claude.com/docs/en/permission-modes.md#server-side-classifier-review).

## Find classifier requests in your usage data

If you use credentials such as an API key, [cloud account](https://code.claude.com/docs/en/third-party-integrations.md), or Enterprise `/login` sign-in, your `/usage` and OpenTelemetry totals include Claude Code's own classifier requests on v2.1.326 and later:

* **In the [`/usage`](https://code.claude.com/docs/en/costs#track-your-costs) dialog in your terminal**: find the [classifier's model](https://code.claude.com/docs/en/permission-modes.md#default-classifier-model), Claude Sonnet 5 by default, under the `Usage by model` label. The row includes any other usage of that model.
* **In the [cost](https://code.claude.com/docs/en/monitoring-usage.md#cost-counter) and [token](https://code.claude.com/docs/en/monitoring-usage.md#token-counter) metrics**: filter for `"auxiliary"` in the `query_source` attribute and group by the `model` attribute. The result includes any other `"auxiliary"` usage of the classifier's model.
* **In [`api_request` events](https://code.claude.com/docs/en/monitoring-usage#api-request-event)**: filter for `"auto_mode"` in the `query_source` attribute to see individual requests. The result can include other auto mode checks. Requires Claude Code v2.1.349 or later.

You won't find the individual requests in the [session transcript](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored).

## Related resources

* [Auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode): what auto mode is and what it blocks by default
* [Server-side classifier review](https://code.claude.com/docs/en/permission-modes.md#server-side-classifier-review): which sessions ask the server to check actions, and the Claude Code version each one requires
* [Gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol.md#feature-pass-through): what breaks when a gateway strips headers or body fields
* [The server returned no safety verdict](https://code.claude.com/docs/en/errors.md#the-server-returned-no-safety-verdict): the denial you see when the server gives no verdict for an action
* [Manage costs effectively](https://code.claude.com/docs/en/costs.md): track token usage and reduce Claude Code costs
