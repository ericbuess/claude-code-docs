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

# Other LLM gateways

> Route Claude Code through an LLM gateway your organization already runs. Covers connecting Claude Code to a gateway, rolling one out for your organization, and what Claude Code sends to a gateway.

This section covers using a gateway product your organization already runs, rather than [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway). For what a gateway is, how it sits between Claude Code and your provider, and how to choose between Claude apps gateway and another product, see the [gateway overview](https://code.claude.com/docs/en/gateways.md).

> [!NOTE]
>
> * If you're a developer connecting to an existing gateway: [connect Claude Code to your gateway](https://code.claude.com/docs/en/llm-gateway-connect.md)
> * If you're an admin rolling out a gateway for your organization: [deploy and distribute a gateway](https://code.claude.com/docs/en/llm-gateway-rollout.md)
> * If you're configuring a gateway product: the [gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol.md)

Any gateway that exposes a [supported API format](https://code.claude.com/docs/en/llm-gateway-protocol.md#api-formats) works. Anthropic doesn't endorse, maintain, or audit third-party gateway products, and doesn't support routing Claude Code to non-Claude models through any gateway. Deploy the gateway following its own documentation, then complete the Claude Code side with the [rollout steps below](#roll-out-a-gateway).

## What a gateway provides

A gateway gives your organization one place to manage:

* **Credentials**: the provider key stays server-side; developers hold gateway credentials instead
* **Usage tracking**: attribute usage by developer or team, regardless of which provider serves the request
* **Cost controls**: enforce budgets and rate limits in one place
* **Audit logging**: log every model request for compliance
* **Provider switching**: change the provider in gateway configuration, without touching developer machines

All of these except provider switching apply whether the upstream is Anthropic's API or a [cloud provider](https://code.claude.com/docs/en/third-party-integrations.md). Provider switching without reconfiguring developer machines also depends on the gateway exposing a single [Anthropic-format endpoint](https://code.claude.com/docs/en/llm-gateway-protocol.md#api-formats) regardless of upstream. A gateway that exposes a provider's own format ties the client configuration to that provider and changes [what Claude Code sends and which defaults it applies](https://code.claude.com/docs/en/llm-gateway-protocol.md#how-the-connection-method-changes-client-behavior).

The tradeoff is that the gateway becomes infrastructure your organization operates. Claude Code adds capabilities with each release, and a gateway that doesn't forward them breaks the corresponding features, so the gateway product needs to be kept updated as Claude Code evolves. The [gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol.md) covers what to forward.

## Roll out a gateway

When you're ready to roll out an LLM gateway to your organization, the sequence is the same whichever gateway product you choose:

1. Deploy the gateway and give it your provider credential, so it can authenticate the requests it forwards.
2. Issue each developer a gateway credential, so usage is attributed to the developer and offboarding revokes one credential.
3. Distribute the configuration through a [managed settings file](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms) and your secrets tooling, so every machine receives the base URL and a credential. When both are distributed, developers don't configure anything. If you don't have settings distribution in place, developers follow the [connect page](https://code.claude.com/docs/en/llm-gateway-connect.md) to set the variables themselves.
4. Have each developer [check for the configuration in Claude Code](https://code.claude.com/docs/en/llm-gateway-connect.md#check-for-an-existing-configuration), so distribution problems surface before they depend on the gateway.

[Roll out an LLM gateway for your organization](https://code.claude.com/docs/en/llm-gateway-rollout.md) walks each step and shows the configuration files to distribute at each one. The gateway is one part of organization setup; for policy enforcement, usage visibility, and data handling decisions, see [Set up Claude Code for your organization](https://code.claude.com/docs/en/admin-setup.md).

To make a gateway reached through `ANTHROPIC_BASE_URL` the only destination a managed machine may use, set [`allowedProviders`](https://code.claude.com/docs/en/settings-reference#allowedproviders) to `["customEndpoint"]` in the same managed settings file and put the gateway's `ANTHROPIC_BASE_URL` in that file's `env` block. Claude Code then refuses a session pointed anywhere else, including at Anthropic directly or at a developer's own proxy, and accepts `ANTHROPIC_BASE_URL` only with the value you set there. For a gateway reached through a provider-specific endpoint variable such as `ANTHROPIC_BEDROCK_BASE_URL`, the `allowedProviders` entry says which variable to pin. Requires Claude Code v2.1.285 or later.

> [!NOTE]
>
> With Desktop signed in to claude.ai, a Cowork session [running directly on the user's machine](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies) counts as [`"anthropic"`](https://code.claude.com/docs/en/settings-reference#allowedproviders). If you omit `"anthropic"` from `allowedProviders` in an MDM policy or managed settings file, that session is refused. If you include it, the list also allows sessions sent to Anthropic directly.

## Subscriptions and gateways

While a [gateway credential variable](https://code.claude.com/docs/en/llm-gateway-connect.md#set-the-credential-variable) or `apiKeyHelper` is active, requests carry that credential in place of a developer's claude.ai subscription login, and the subscription's usage limits don't apply to them. Claude Code keeps a saved claude.ai login on the machine but doesn't send it with those requests. That traffic is billed per token to whoever owns the credential the gateway forwards, such as your organization's Anthropic Console account, or your Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry account when the gateway routes there.

[`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/llm-gateway-connect#set-the-base-url-and-credential) is the variable that points Claude Code at the gateway. Setting only that variable, without a gateway credential or [company sign-in](https://code.claude.com/docs/en/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts), doesn't replace the subscription. Requests still route through the gateway, but a saved claude.ai login remains the active credential, so its usage limits and billing apply. Gateways that pass this traffic on to Anthropic must forward `Authorization` and the OAuth capability in `anthropic-beta`; see the [request headers reference](https://code.claude.com/docs/en/llm-gateway-protocol.md#request-headers).

## Keep dynamic workflows off in gateway sessions

If you turn off [dynamic workflows](https://code.claude.com/docs/en/workflows.md) on the [Claude Code admin settings](https://claude.ai/admin-settings/claude-code) page, developers can still run them in sessions where `ANTHROPIC_BASE_URL` points at an LLM gateway. In those sessions, the `Organization policy` line in `/status` reads `not fetched with a custom ANTHROPIC_BASE_URL`. The variable can come from a developer's shell or a settings file, including a repository's `.claude/settings.json`.

To keep workflows off or block gateways, set one of these keys in a [managed settings file or MDM policy](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms):

* **Keep workflows off**: set [`disableWorkflows`](https://code.claude.com/docs/en/settings-reference#disableworkflows) to `true`
* **Block gateways**: set [`allowedProviders`](https://code.claude.com/docs/en/settings-reference#allowedproviders) to `["anthropic"]`. Claude Code then refuses to start a session that uses an LLM gateway or a cloud provider such as Amazon Bedrock. Requires Claude Code v2.1.285 or later.

If you deliver managed settings from [more than one source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources), such as a file and [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), set the same key in each source.

## Related pages

* [Gateway overview](https://code.claude.com/docs/en/gateways.md): how a gateway works and how to choose between Claude apps gateway and another product
* [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway): Anthropic's self-hosted gateway with SSO sign-in and OTLP telemetry
* [Connect Claude Code to an LLM gateway](https://code.claude.com/docs/en/llm-gateway-connect.md): set the base URL and credential on your own machine, with per-surface configuration and a troubleshooting table
* [Roll out an LLM gateway for your organization](https://code.claude.com/docs/en/llm-gateway-rollout.md): the admin checklist for deploying a gateway, issuing developer credentials, and distributing managed settings
* [Gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol.md): what Claude Code sends to a gateway, for operators configuring one, covering endpoints, headers to forward, and feature pass-through
