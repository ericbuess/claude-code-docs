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

# Self-hosted Agent Proxy

> Understand the self-hosted Agent Proxy for self-hosted sessions: how requests flow through it, where credentials come from, and its main limits.

A self-hosted Agent Proxy is a proxy you run in your own network, between the Claude Code sessions in your [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) and the services they call. With it, sessions on your self-hosted [runners](https://code.claude.com/docs/en/self-hosted-environments#key-concepts) can use the [Claude Tag bundles](https://claude.com/docs/claude-tag/concepts/glossary#bundle) on claude.ai that [apply to them](#which-sessions-get-bundle-credentials). A bundle is a named set of access, such as connectors and allowed domains, that you create in Claude Tag.

The proxy checks a session's requests with Anthropic before it forwards them. When Anthropic allows a request, the proxy adds the credential that your organization saved for the request's host and forwards the request. Your sessions can then use your internal APIs and tools without being given your services' credentials. To set up the proxy, see [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md).

The proxy is in public beta, needs [Claude Tag set up](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#what-setup-needs), and isn't available with [restricted compliance settings](#bundle-and-compliance-limits-of-the-agent-proxy), such as [HIPAA](https://code.claude.com/docs/en/legal-and-compliance.md#healthcare-compliance-baa). Self-hosted environments' [availability limits](https://code.claude.com/docs/en/self-hosted-environments#availability-and-limitations) apply. The proxy is available in Anthropic's [supported regions](https://www.anthropic.com/supported-countries). The self-hosted Agent Proxy is separate from [Agent Proxy](https://claude.com/docs/claude-tag/concepts/agent-identity#agent-proxy), which Anthropic runs for Anthropic-hosted environments.

## How the self-hosted Agent Proxy works

A self-hosted Agent Proxy adds a fourth part to the environment, runners, and sessions of a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments#how-self-hosted-environments-work).

By default, the runner [registers](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy) and polls through the proxy. Claude Code on the runner sends the session's requests to the proxy, Anthropic API calls included. The proxy needs a machine or a Kubernetes pod of its own in your network, separate from every runner. A session can reach whatever its runner's [egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) allows, so limit that rule to the proxy.

This diagram shows where each part runs, including the optional [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners) that starts on-demand runners, and what goes to Anthropic:

![Diagram of a self-hosted environment with an Agent Proxy: runners and their sessions send their requests to the proxy, which checks them with Anthropic, forwards API calls to Anthropic, and forwards allowed requests to the hosts that sessions call. An optional orchestrator starts runners and polls Anthropic directly.](https://mintcdn.com/claude-code/3UF4C8bFzuw5Vn6B/images/self-hosted-agent-proxy-pieces.svg?fit=max\&auto=format\&n=3UF4C8bFzuw5Vn6B\&q=85\&s=53e747968fbd715910f74a365fdcda5c)

### Path of a session's request through the Agent Proxy

When a session sends a request through the Agent Proxy, the request goes through these steps:

1. The proxy decrypts the request with its interception certificate authority (CA), which your sessions trust.
2. If you installed a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks), the hook can block or answer the request first.
3. The proxy sends Anthropic a [check](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#request-details-in-each-check) that describes the request, and Anthropic answers what the proxy should do with it.
4. For a request that Anthropic allows, the proxy adds the credential for the request's host, if one is set up, and forwards the request to the host from your network. Apart from [Anthropic hosts allowed by default](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default), a session's request to a host that no bundle or [directly added connector or domain](#which-sessions-get-bundle-credentials) allows is refused. That includes HTTPS git clones, unless they use [Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy).

[Connections to the Anthropic API](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#api-calls-through-the-agent-proxy) and [GitHub traffic with Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays) skip some of these steps.

The proxy runs in your network, but some data from your sessions' requests reaches Anthropic. For a data flow diagram and the details, see [What the self-hosted Agent Proxy sends to Anthropic](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md).

## Where the Agent Proxy gets credentials

The Agent Proxy adds a credential to a session's request from its secrets file, its own cloud identity, or credentials saved in your organization's settings:

* **The proxy's secrets file**: a YAML file on the proxy's machine. A credential in claude.ai names an entry with a [secret reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secret-references). To set one up, follow [Use a secret reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#use-a-secret-reference).
* **The proxy's own cloud identity**: on AWS or Google Cloud, the proxy can sign requests or get tokens as the identity of the machine or pod it runs on. To limit what sessions can do with that identity, see [Cloud identity for the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy).
* **Your organization's settings**: credentials you save in a bundle in [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag).

Anthropic stores a secret when you save the secret itself, or sign in to a service with OAuth, in your organization's settings. For which secrets and tokens pass between Anthropic and the proxy, see [Credentials with a self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#credentials-with-a-self-hosted-agent-proxy).

Sessions can use whatever a saved credential can reach. If a service repeats a credential in its response, the session can also read it. Calls that use the proxy's cloud identity can return secrets or credentials to the session, so keep [secret stores and other risky hosts](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry) out of that identity's secrets file entry. Save narrowly scoped, short-lived tokens.

For GitHub, save a token without admin rights:

* **GitHub tokens**: save a fine-grained or GitHub App token without administration permissions.
* **Classic GitHub tokens**: if you save one, it should come from a bot account that isn't a repository, organization, or site admin.

Keep the Anthropic API's host, `api.anthropic.com`, out of the allowed domains and credentials in your bundles, including through a wildcard such as `*.anthropic.com`. Otherwise, requests to it can fail with repeated 401s.

### Which sessions get bundle credentials

A session can use a bundle only where the bundle applies. To choose where a bundle applies, open it from the **Bundles** tab under **Claude's access** in [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag), and use the switches under **Where it applies**:

* **Slack, a workspace, or a channel**: the bundle reaches Claude Tag sessions there. See [where a bundle applies](https://claude.com/docs/claude-tag/admins/attach-to-scope#choose-where-a-bundle-applies). By default, Slack users there don't need a Claude account to ask Claude to use the bundle. To limit who can use Claude in Slack, see [Restrict who can use Claude](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-who-can-use-claude).
* **Everywhere**: the bundle also reaches other cloud sessions, such as those started at claude.ai/code. It reaches cloud sessions in Anthropic-hosted environments too.
* **PR Steward**: PR Steward gets a bundle's credentials only when [its switch is on](https://code.claude.com/docs/en/pr-steward-setup.md#give-pr-steward-credentials-from-a-claude-tag-bundle).

A connector or domain that an admin [adds directly to Slack, a workspace, or a channel](https://claude.com/docs/claude-tag/admins/attach-to-scope#add-a-single-connector-repository-plugin-or-skill) also reaches Claude Tag sessions there, without a bundle. A connector with access set at **Everywhere**, under **Assign access** on its page, also reaches other cloud sessions. Count these too when you check what sessions can reach.

## Limits of the self-hosted Agent Proxy

Check these limits before you move sessions behind the Agent Proxy, starting with what a session can still reach and send:

* **Paths around the proxy**: the proxy doesn't stop sessions from reaching the Anthropic API directly wherever their [egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) allows it, or from reading the secret that a runner starts with. To plan for each path, see [Paths a session keeps around the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy).
* **Data sessions send out**: a session can send anything it has read, such as your code or an API response, to any host it can reach, including every host that your bundles allow. Allow only the hosts, methods, and paths that sessions need. Some [Anthropic hosts are allowed by default](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default), and you can block requests to them. To block requests by their content, use a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks), within [its limits](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#rules-for-a-request-hook).

### Bundle and compliance limits of the Agent Proxy

Check your bundles and your organization's compliance settings against these limits of the Agent Proxy:

* **Restricted compliance settings**: the proxy isn't available to organizations with [HIPAA enabled](https://code.claude.com/docs/en/legal-and-compliance.md#healthcare-compliance-baa), [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek) (CMEK), or FERPA settings, which [Claude for Teachers](https://support.claude.com/en/articles/15926041-claude-for-teachers-your-data-and-our-terms) organizations have. [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention.md), [BAA](https://code.claude.com/docs/en/legal-and-compliance.md#healthcare-compliance-baa), and CMEK agreements don't cover the self-hosted Agent Proxy. Self-hosted environments' [availability limits](https://code.claude.com/docs/en/self-hosted-environments#availability-and-limitations) also apply, including for Zero Data Retention. If your organization's compliance settings block the proxy, requests fail with a 403 or a 503. Contact your Anthropic account team.
* **Bundles for one environment**: when a bundle's [**Everywhere** switch](#which-sessions-get-bundle-credentials) is on, you can't limit the bundle to the sessions of one self-hosted environment.
* **Credential types**: Claude can't use Claude Tag's [federated connections](https://claude.com/docs/claude-tag/admins/federated-access/limits#where-federated-connections-work) or [**Body parameter**](https://claude.com/docs/claude-tag/admins/connections/custom#credential-types) credentials through the proxy.

### Tool and protocol limits of the Agent Proxy

Check which of your sessions' tools and protocols work through the Agent Proxy:

* **Git and GitHub**: through the proxy, git over SSH and GitHub's GraphQL API don't work, and other git and GitHub access needs setup. See [Git and GitHub limits behind a self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy).
* **Direct connections and certificate checks**: the [runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) blocks programs that connect without the proxy, such as database clients and tools that ignore the session's proxy settings. The proxy decrypts HTTPS, so a tool with a trust store of its own needs [the proxy's CAs](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy) added.
* **gRPC and WebSockets**: WebSockets to hosts other than the Anthropic API fail through the proxy. gRPC clients, such as some Google Cloud client libraries and Claude Code's `grpc` telemetry export, fail too. Use a library's REST transport where available. For telemetry, set the [`OTEL_EXPORTER_OTLP_PROTOCOL`](https://code.claude.com/docs/en/monitoring-usage#common-configuration-variables) variable to `http/protobuf` and `OTEL_EXPORTER_OTLP_ENDPOINT` to your collector's HTTP endpoint. [Allow `POST` to its host and port](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain) in a [bundle that applies to your sessions](#which-sessions-get-bundle-credentials).
* **API tracing**: if you use [OpenTelemetry tracing for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry), your traces can miss model calls from sessions behind the proxy. Use [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage.md) for these sessions.

### Other limits of the Agent Proxy

Check your network and environments against these limits of the Agent Proxy:

* **Runner versions**: once an environment has an [Agent Proxy key](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#secrets-and-data-in-each-part-of-a-proxy-setup), its sessions on an outdated Claude Code can fail, even on runners that don't use the proxy. [Update all the environment's runners](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key) before you issue the key.
* **Corporate egress proxies**: forwarded session traffic and OAuth 2.0 token requests ignore `HTTPS_PROXY`, so the proxy's machine needs a [direct route](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network) to the hosts that those requests go to, including the Anthropic API.
* **IPv6-only networks**: the proxy can't connect to IPv4-only hosts that your network reaches through NAT64.
* **Work in other environments**: Anthropic [refuses some built-in session tool calls](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#built-in-session-tool-calls-refused-behind-an-agent-proxy) that send work outside the session's environment, such as starting a session in an Anthropic-hosted environment.

## Related resources

* [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md): prerequisites, the setup steps, and pointing runners at the proxy
* [What the self-hosted Agent Proxy sends to Anthropic](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md): data flow, request checks, API calls, and GitHub traffic
* [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md): settings, exit statuses, files, ports, and refused address ranges
* [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments): how runners, environments, and sessions fit together
