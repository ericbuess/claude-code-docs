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

# What the self-hosted Agent Proxy sends to Anthropic

> See what a self-hosted Agent Proxy sends to Anthropic: request checks, API calls, and relayed GitHub traffic, and how to keep values out.

The [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy) runs in your network, but some data from your sessions' requests reaches Anthropic, including:

* **API calls**: model calls, claude.ai connector calls, token redemption, and the session's transcript of what Claude reads and writes
* **Checks**: descriptions of requests, which the proxy sends before it forwards them. One check can cover a session's connections to the Anthropic API.
* **Relayed GitHub traffic**: in sessions that use [Anthropic-managed git](#github-traffic-the-proxy-relays)

For the records Anthropic can keep, see [What Anthropic keeps from Agent Proxy traffic](#what-anthropic-keeps-from-agent-proxy-traffic).

## Data flow through the self-hosted Agent Proxy

Anthropic tokens are the runner and session tokens that the Anthropic API accepts directly. For what each part, token, and secret is, see [Secrets and data in each part of a proxy setup](#secrets-and-data-in-each-part-of-a-proxy-setup).

This diagram shows the traffic that goes through the proxy, and what each path carries:

![Diagram of data flow between a runner and its session, the self-hosted Agent Proxy, Anthropic, GitHub, and other services and hosts. Arrows A through H are described in the table that follows.](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/self-hosted-agent-proxy-data-flow.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=8f44c60a6566151482455c55e4f2ce11)

The following table lists each arrow in the diagram, with its path and what it carries:

| Arrow | Path | What it carries |
| :- | :- | :- |
| A | Runner and session to the proxy | The session's requests, Anthropic API calls included, and HTTPS clones by a runner without Anthropic-managed git. By default, also the runner's registration and polling. |
| B | Proxy to Anthropic | [Checks](#request-details-in-each-check): details such as method, host, and path. By default, also query string and header values, including cookies and API keys in headers other than `Authorization`, whose value they omit. They carry the session's credential. When that credential [works only through the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy), they carry the Anthropic token that the proxy keeps for it instead. Today, checks don't include request or response bodies. |
| C | Anthropic to the proxy | Anthropic's answer to each check, which can carry [secrets and tokens](#credentials-with-a-self-hosted-agent-proxy) from credentials saved in your organization's settings |
| D | Proxy to Anthropic | [API calls](#api-calls-through-the-agent-proxy), including model calls, [claude.ai connector calls](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network), and the session's transcript. The proxy decrypts them and redeems the session's token for its Anthropic token on some API routes, model calls included. For a session whose tokens also work without the proxy, such as on a runner that [registers directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic), the proxy can pass the connection through without decrypting it. |
| E | Proxy to Anthropic | [Token redemption](#api-calls-through-the-agent-proxy), which can carry the request's unredacted path, without its query string. When a runner registers, it carries the [secret that the runner starts with](#secrets-and-data-in-each-part-of-a-proxy-setup). |
| F | Proxy to Anthropic | [The proxy's own calls](#calls-the-agent-proxy-makes-for-itself) for tokens with its key, heartbeats, and the certificate authority (CA) certificate for the GitHub relay, and Claude Code's download of the proxy |
| G | Proxy to Anthropic, then GitHub | [Relayed GitHub traffic](#github-traffic-the-proxy-relays), sent whole, with its headers, cookies, query string, and body, less the headers the proxy removes. Anthropic also receives GitHub's response. |
| H | Proxy to services and hosts, in your network or outside it | Allowed requests, forwarded from your network. Today, bodies pass directly between the proxy and the host, except in relayed GitHub traffic. When the host is Anthropic's, the request reaches Anthropic or [the provider that serves the site](#request-details-in-each-check), body included. |

The proxy doesn't send these credentials to Anthropic unless a service repeats one, or a [call that uses its cloud identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry) returns one, in a response to the session:

* The credentials of the proxy's own cloud identity
* A secret from the [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries), or a Google Cloud ID token the proxy creates, when the entry's `allowed_hosts` includes no Anthropic host

What the session reads can reach Anthropic, such as in its [transcript](#api-calls-through-the-agent-proxy). For traffic that doesn't go through the proxy, see [Runner traffic that skips the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy) and [Paths a session keeps around the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy).

### Secrets and data in each part of a proxy setup

The orchestrator, runner, session, Agent Proxy, and Anthropic each hold different secrets and data:

* **[Orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners)**: optional, and recommended. It has your [environment secret](https://code.claude.com/docs/en/self-hosted-environments#key-concepts), the credential that registers runners. It starts a runner for each session that's queued with no runner available. When each runner starts on a different host from the orchestrator, the secret stays off the runners.
* **Runner**: a pod, VM, or container that registers with Anthropic, takes a session, and checks out its repository. It has the secret it starts with. That's the environment secret, or for an on-demand runner the single-use secret that its [`spawn-runner` hook](https://code.claude.com/docs/en/self-hosted-environments-configuration#the-spawn-runner-hook) receives.
  * **Tokens**: by default, the runner and its sessions hold [tokens that work only through an Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy) for their environment. [Some tokens also work without the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy).
* **Session**: the Claude Code process that does the work. It runs as the runner's user, and the proxy adds your services' credentials to its requests.
* **Agent Proxy**: has the Agent Proxy key, which identifies the proxy to Anthropic, and any secrets you keep on its machine. It also has the key of its interception CA, which lets it decrypt sessions' requests. Sessions get only that CA's certificate. The proxy keeps the Anthropic tokens for runners and sessions in memory, and sees the secret that a runner starts with.
* **Anthropic**: has the session's queue and transcript, answers the proxy's checks, and stores the credentials you save in your organization's settings.

## Request details in each check

When a session sends a request over HTTP or HTTPS, the proxy sends Anthropic a check that describes the request before it forwards anything. The proxy decrypts HTTPS connections, on any port. Connections to the Anthropic API [can work differently](#api-calls-through-the-agent-proxy).

A check on one request includes these parts:

* **Request details**: the request's method, scheme, host, port, path, and content length, among other details. The check also carries a random request ID and the features the proxy supports.
* **Query string and header values**: by default, the check carries the whole query string and every header the proxy doesn't remove, with its value, including cookies and API keys in headers other than `Authorization`.
* **Names of removed headers**: for the session's `Authorization` header and the headers you [strip](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values), Anthropic gets only the names.
* **The session's credential**: the session sends the proxy a credential that Anthropic issued to it, as `Proxy-Authorization`. The proxy removes that header and sends the credential to Anthropic in a separate field of each check. When the credential works only through the proxy, that field carries the Anthropic token that the proxy keeps for it.

Today, checks don't include request or response bodies. Today, bodies pass directly between the proxy and the host, except in [GitHub traffic the proxy relays](#github-traffic-the-proxy-relays) to Anthropic. When the host is Anthropic's, such as one [allowed by default](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default), the request reaches Anthropic or the provider that serves the site, body included. For example, a third-party provider serves `code.claude.com/docs` and `claude.com/docs`.

### Where a session's Authorization header goes

The proxy forwards a session's own `Authorization` header only to the request's own host.

A program in a session can send a sign-in it can read, such as a `.netrc` entry or a command-line tool's token, to an allowed HTTPS host. When no saved credential is added for that host, the proxy forwards the sign-in.

The proxy removes the header in these cases:

* On requests to `anthropic.com`, `claude.ai`, `claude.com`, and their subdomains other than `api.anthropic.com`, to github.com and its subdomains, and to the hosts GitHub uses for user content and its container registry
* On plain HTTP
* By default, on requests the proxy adds a saved credential to
* On every request the proxy decrypts, if you [strip](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values) `Authorization`. A saved credential that sets `Authorization` is still added. If you strip `Authorization`, runners need to [register directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic).

## API calls through the Agent Proxy

What Claude reads and writes in a session reaches Anthropic, such as in the session's transcript, with or without the Agent Proxy. Connections to the Anthropic API skip some of the steps in [Path of a session's request through the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy#path-of-a-session%E2%80%99s-request-through-the-agent-proxy):

* **Decryption of API connections**: the proxy decrypts the connection and can forward requests without a separate check. It redeems the token a runner or session sends for the Anthropic token on some API routes, model calls included. The decrypted traffic includes model calls, [claude.ai connector calls](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network), and the session's transcript.
* **Tokens that also work without the proxy**: for a session whose tokens also work without the proxy, such as on a runner that [registers directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic), the proxy checks each API connection. It can then pass that connection through without decrypting it.
* **Checks on API connections**: one check can cover a session's connections, and that check doesn't include headers. To redeem a token, the proxy can also send the request's unredacted path, without its query string. When a runner registers, these calls carry the secret it starts with to Anthropic to check it.

### Calls the Agent Proxy makes for itself

The proxy calls the Anthropic API for itself to do these tasks:

* Get short-lived tokens with its key
* Redeem runners' and sessions' credentials for Anthropic tokens
* Send a heartbeat about every 30 seconds with details such as a random ID and its version
* Fetch the CA certificate for the GitHub relay

The running proxy sends no telemetry and calls no other Anthropic address for itself.

Separately, on a VM and in Kubernetes, the proxy's own Claude Code downloads the proxy's binary from the Anthropic API. On a VM, that Claude Code is installed and updated from `claude.ai` and `downloads.claude.ai`. The proxy's [`doctor` command](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) also checks that it can reach `downloads.claude.ai`.

## GitHub traffic the proxy relays

[Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) is the git access that claude.ai sets up for a session, on runners started with `--use-anthropic-git-proxy` or `CLAUDE_RUNNER_USE_GIT_PROXY=1`. In a session that uses Anthropic-managed git, the proxy relays the session's GitHub traffic to Anthropic, and Anthropic makes each request with the session's Anthropic-managed git access. This works for `git`, `gh`, and any other program in the session that trusts the proxy's interception CA.

The relay covers these hosts, and Anthropic receives these parts of each request:

* **Relayed hosts**: the proxy decrypts the session's requests to github.com, which serves git, and to GitHub's API, upload, and archive hosts. These can include requests to a GitHub Enterprise host your organization has registered with Claude, even in a session whose repositories are [all on github.com](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy). The proxy sends each of those requests to Anthropic whole, and Anthropic makes the request as the session's GitHub identity.
* **What Anthropic receives**: Anthropic receives each relayed request with its cookies, the tokens in its query string, and its body, and also GitHub's response.
* **What the proxy removes**: the proxy removes `Authorization`, `Proxy-Authorization`, and the headers you [strip](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values), so a token that a tool sends to GitHub in `Authorization` isn't used. A token that a tool puts in a relayed request's query string or body reaches Anthropic.

## Limit what Anthropic receives from the Agent Proxy

To limit what Anthropic receives, redact or strip values, use a request hook, or keep secrets on the proxy's side:

* **Header and query values**: to keep a header value out of the check, [redact or strip it](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values). You can also redact query values, on a [best-effort basis](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#limits-of-query-redaction). Redaction doesn't apply to request paths or to the [GitHub traffic the proxy relays](#github-traffic-the-proxy-relays).
  * **Forwarded requests**: redaction doesn't change the values in a request the proxy forwards. In a request to one of Anthropic's own hosts, the real values of what you redact still reach Anthropic or [the provider that serves the site](#request-details-in-each-check).
  * **[Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) rules**: a rule that blocks requests by comparing a redacted value [stops matching](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#effect-of-redaction-on-bundle-rules).
* **Whole requests**: to keep the proxy from sending a request to Anthropic, use a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks), which runs for hosts other than `api.anthropic.com`. A request that the hook blocks or answers itself isn't sent to Anthropic, but what the hook returns can appear in the session's transcript. What Claude writes in the session, such as the command that made the request, still reaches Anthropic.
* **Secrets**: to keep a secret on the proxy's side, [use a secret reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#use-a-secret-reference). You can also [refuse secrets from your organization's settings](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#refuse-secrets-from-your-organization%E2%80%99s-settings). With that setting, Anthropic still stores what you save in your organization's settings.

## Credentials with a self-hosted Agent Proxy

The proxy can add a credential from its secrets file, from its own cloud identity, or from credentials saved in your organization's settings. A secret from the secrets file, or a Google Cloud ID token the proxy creates, isn't sent to Anthropic, except in these cases:

* The entry's `allowed_hosts` includes an Anthropic host.
* A service repeats it in a response to the session.
* A [call that uses the proxy's cloud identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry) returns it to the session.

What the session reads can reach Anthropic, such as in its [transcript](#api-calls-through-the-agent-proxy).

Review where each source keeps its secret, and what the proxy gets from it:

* **The proxy's secrets file**: a YAML file on the proxy's machine. Each entry names the hosts that the secret may go to. It also names where the proxy reads the secret, such as a file, an environment variable, AWS Secrets Manager, or Google Cloud Secret Manager. The proxy reads the secret itself. See [the setup steps](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#use-a-secret-reference) and [value sources](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#value-sources-for-a-secrets-file-entry).
* **The proxy's own cloud identity**: on AWS or Google Cloud, the proxy can sign requests or get tokens as the identity of the machine or pod it runs on. For when that identity's credentials can reach Anthropic, see [Data flow through the self-hosted Agent Proxy](#data-flow-through-the-self-hosted-agent-proxy).
  * **Permissions**: when the proxy signs a request with its [AWS identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#the-proxy%E2%80%99s-own-aws-identity) or adds a token from its Google Cloud identity, the request gets that identity's permissions. Give the identity only the access that your sessions need.
* **Your organization's settings**: credentials you save in a bundle in [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag). Anthropic stores them. A static secret, such as a bearer token, a password, or an AWS secret access key, goes to the proxy when a request needs it.
  * **Tokens from Anthropic**: for a private key or a Google Cloud service account key saved in your organization's settings, the proxy gets only a token made from it, whose lifetime the provider sets. The key stays with Anthropic.
  * **OAuth sign-ins**: for a service your organization signed in to with OAuth as a bundle credential, the proxy gets that service's access token.

## What Anthropic keeps from Agent Proxy traffic

For sessions in [Claude Tag](https://claude.com/docs/claude-tag/overview) and the sessions and [Claude Tag routines](https://claude.com/docs/claude-tag/users/proactivity#manage-standing-work) they start, Anthropic can keep [network events](https://claude.com/docs/claude-tag/concepts/data-lifecycle#network-events-from-a-self-hosted-agent-proxy) for requests through the proxy, on a [best-effort basis](https://claude.com/docs/claude-tag/admins/audit#what-the-network-events-export-can-miss). For [GitHub traffic that the proxy relays](#github-traffic-the-proxy-relays) to Anthropic, an event includes up to the first 4 KB of the request body and of the response body. See also [usage records](https://claude.com/docs/claude-tag/concepts/data-lifecycle#usage-records-for-a-self-hosted-agent-proxy) for requests that use a saved credential.

For logs, keys, and other records in all sessions, see [Other records Anthropic keeps for a self-hosted Agent Proxy](https://claude.com/docs/claude-tag/concepts/data-lifecycle#other-records-anthropic-keeps-for-a-self-hosted-agent-proxy).

### Agent Proxy keys and network events in data exports

Your organization's data export can omit Agent Proxy key details and [network events](#what-anthropic-keeps-from-agent-proxy-traffic), including if your organization used the proxy earlier and now uses [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek) (CMEK).

## Related resources

* [Self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy): how requests flow through the proxy, where credentials come from, and its main limits
* [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md): prerequisites, the setup steps, and pointing runners at the proxy
* [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md): settings, exit statuses, files, ports, and refused address ranges
* [Network events from a self-hosted Agent Proxy](https://claude.com/docs/claude-tag/concepts/data-lifecycle#network-events-from-a-self-hosted-agent-proxy): what Anthropic can keep from requests through the proxy
