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

# Self-hosted Agent Proxy reference

> Reference for the self-hosted Agent Proxy: settings, files, service setup, ports, and network.

Look up the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy)'s settings, files, service setup, ports, and network. To set the proxy up, see [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md).

## Proxy settings

The following table lists the settings that the Agent Proxy reads from environment variables when it starts:

| Variable | Default | What it sets |
| :- | :- | :- |
| `SELF_HOSTED_AGENT_PROXY_KEY_FILE` | `/etc/agent-proxy/agent-proxy-key`, set by `run` | Path of the Agent Proxy key file |
| `SELF_HOSTED_AGENT_PROXY_CA_FILE` | Required | Path of the PEM file for the interception certificate authority (CA) |
| `SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR` | `:8080` | The listener's `host:port` or `:port` |
| `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR` | `:8081` | The health listener's `host:port` or `:port`, on another port than the listener |
| `SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE` | None | Path of the listener certificate |
| `SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE` | None | Path of the listener certificate's private key |
| `SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT` | `false` | `true` when a load balancer or another proxy in front of this one terminates TLS. See [TLS terminators in front of a self-hosted Agent Proxy](#tls-terminators-in-front-of-a-self-hosted-agent-proxy). |
| `SELF_HOSTED_AGENT_PROXY_DISABLE_STRONG_TLS` | `false` | `true` to use the TLS key exchange of earlier proxy releases with hosts and with programs in sessions. See [TLS failures with a new or updated Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#tls-failures-with-a-new-or-updated-agent-proxy). |
| `SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` | None | Path of the [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries) |
| `SELF_HOSTED_AGENT_PROXY_ACCEPT_INLINE_SECRETS` | `true` | `false` to refuse the secrets and tokens that Anthropic sends from credentials saved in your organization's settings on claude.ai. See [Refuse secrets from your organization's settings](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#refuse-secrets-from-your-organization%E2%80%99s-settings). |
| `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` | None | `all`, or a comma-separated list of `secrets`, `credentials`, `compute`, `storage`, and `read-only`: types of call to refuse, on a best-effort basis, when sessions make them as the proxy's cloud identity. `storage` and `all` can also refuse S3 and Cloud Storage copies made with other credentials. See [Block dangerous cloud calls from the proxy's identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity). |
| `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` | None | Comma-separated names of more request headers to remove before a request is forwarded. A name ending in `*` names a prefix. See [Redact or strip header and query values](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values). |
| `SELF_HOSTED_AGENT_PROXY_REDACT_HEADERS` | None | Headers whose values Anthropic's checks get as `redacted-by-agent-proxy`. A rule that blocks requests by comparing a redacted value stops matching. See [Redact or strip header and query values](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values). |
| `SELF_HOSTED_AGENT_PROXY_REDACT_QUERY_KEYS` | None | Query parameters whose values Anthropic's checks get as `redacted-by-agent-proxy`, on a [best-effort basis](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#limits-of-query-redaction). A rule that blocks requests by comparing a redacted value stops matching. See [Redact or strip header and query values](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values). |
| `SELF_HOSTED_AGENT_PROXY_EXTRA_ALLOWED_ORG_IDS` | None | Comma-separated IDs of other Anthropic organizations whose API keys programs in sessions can use. See [Allow API keys from other organizations through the Agent Proxy](#allow-api-keys-from-other-organizations-through-the-agent-proxy). |
| `SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` | None | Absolute path of the [hooks folder](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#where-a-request-hook-lives) |
| `SELF_HOSTED_AGENT_PROXY_HOOK_TIMEOUT_SEC` | `30` | How long one run of the [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks) may take, in whole seconds from 1 to 240 |
| `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_PROCESSES` | `64` | How many runs of the request hook may be in progress at the same time, from 1 to 1024 |
| `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_BODY_BYTES` | 64 MiB | The most bytes of a request's body that the request hook is shown. Set a whole number of bytes. `0` shows every body whole. |
| `SELF_HOSTED_AGENT_PROXY_LOG_LEVEL` | `info` | `info` or `debug`. Use `debug` only while you investigate a problem. |
| `SELF_HOSTED_AGENT_PROXY_LOG_FILE` | None | Absolute path of a file to append log lines to, in place of standard error |
| `GOMEMLIMIT` | None | The memory limit of the proxy's runtime, such as `2GiB` |
| `GOOGLE_APPLICATION_CREDENTIALS` | None | Path of a [credential file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#google-cloud-identity-for-the-agent-proxy) for the proxy's Google Cloud identity, in place of the metadata server |
| `AWS_EC2_METADATA_SERVICE_ENDPOINT` | None | On AWS, a moved instance metadata service: an `http://` or `https://` URL whose host is an IP address. A host name is refused. The proxy doesn't send session traffic to this address. |
| `GCE_METADATA_HOST` | `169.254.169.254` | On Google Cloud, the metadata server's IP address, with an optional port. Put an IPv6 address in brackets. A host name is refused, and the proxy doesn't send session traffic to this address. |

The listener needs TLS unless it's on a loopback IP address. With the defaults alone the proxy doesn't start, because `:8080` listens on every interface.

Set up TLS in only one of these ways:

* **TLS at the listener**: set both the `SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE` and `SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE` environment variables.
* **TLS in front of the proxy**: behind a [TLS terminator](#tls-terminators-in-front-of-a-self-hosted-agent-proxy), set the `SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT` environment variable to `true`.

Set up the log file, identity headers, and connection limit with these points in mind:

* **The log file**: the proxy doesn't rotate or cap the file that `SELF_HOSTED_AGENT_PROXY_LOG_FILE` names, so rotate it with a tool such as logrotate, using `copytruncate`.
* **Identity headers**: if a sign-in proxy or load balancer in front of the proxy adds headers that identify a user, such as `X-Forwarded-User`, list them in `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS`.
* **Connections**: the proxy serves at most 1024 connections at once. With `GOMEMLIMIT` set, it serves at most one connection for each 4 MiB of the limit.

### Allow API keys from other organizations through the Agent Proxy

When a program in a session calls the Claude API with another organization's key, the call can fail with a 403. Your Claude Console API keys count as another organization's, because sessions run in your claude.ai organization. The claude.ai setting that [allows API keys from other organizations](https://code.claude.com/docs/en/cloud-environments.md#allow-keys-from-other-organizations) doesn't apply to sessions behind the proxy.

To allow an organization, add its full ID (UUID) to the `SELF_HOSTED_AGENT_PROXY_EXTRA_ALLOWED_ORG_IDS` [environment variable](#run-the-agent-proxy-as-a-service) on every copy of the proxy, then restart the proxy. A Console organization's ID is at [platform.claude.com/settings/organization](https://platform.claude.com/settings/organization).

> [!WARNING]
>
> List only organizations you control, because every session behind the proxy can send data to a listed organization.

[Some calls](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#claude-api-errors-for-programs-in-a-session) with a listed organization's key can still fail. If a program needs them, run it outside the session.

### Exit statuses when the Agent Proxy fails to start

When the Agent Proxy fails to start, `claude self-hosted-agent-proxy run` exits with one of these statuses:

* **2**: a missing or invalid setting, or a log file or hooks folder the proxy can't use. The message, such as `invalid setting: SELF_HOSTED_AGENT_PROXY_CA_FILE: required`, names the variable but not its value.
* **78**: a refusal that no restart fixes, such as a missing Agent Proxy key or a mistyped `run` command. When `run` has to download the proxy, an expired or mistyped key or a version no longer supported also exits 78. When the proxy is already downloaded, a refused key shows as [`/readyz` answering 503](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting#errors-from-the-agent-proxy).
* **1**: any other failure, such as a failed download or a CA file the proxy can't load.

## Files a self-hosted Agent Proxy reads

The Agent Proxy reads the files that its settings name and the `file:` paths in its [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries), so its account must be able to read all of them:

* **Agent Proxy key**: store it in a file only the proxy's account can read. To change it, see [Replace the Agent Proxy key](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#replace-the-agent-proxy-key).
* **Interception CA**: one PEM file with a CA certificate and its unencrypted RSA private key, of at least 2048 bits. The certificate must be a CA (`basicConstraints=critical,CA:TRUE`), allow certificate signing, and carry a subject key identifier. The proxy uses this CA to sign a certificate for each host a session reaches, so sessions trust this CA's certificate, not its key.
* **Listener certificate and key**: PEM files. The certificate is signed by the serving CA, allows `serverAuth`, and contains each address that runners connect to in its subject alternative names, as a `DNS:` or `IP:` entry. The serving CA's certificate is a CA (`basicConstraints=critical,CA:TRUE`) that allows certificate signing. Not needed when the listener is on a loopback IP address, or behind a [TLS terminator](#tls-terminators-in-front-of-a-self-hosted-agent-proxy).
* **Secrets file**: optional. See [Secret references](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secret-references).

When Claude Code downloads the proxy, it prints the license and beta notices, to the log when the proxy runs as a service. After the first download, `LICENSE.txt` and `THIRD_PARTY_NOTICES.txt` are beside the downloaded proxy in `claude-agent-proxy/versions/<version>/`. That folder is under the proxy account's `$XDG_DATA_HOME`, which is `~/.local/share` by default.

### Certificates the Agent Proxy trusts

To trust a host with a private CA, add that CA's certificate to the trust store of the proxy's machine, then [restart the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy). The proxy verifies the Anthropic API and the hosts that your sessions call with the machine's trusted certificates, and also honors `SSL_CERT_FILE` and `SSL_CERT_DIR`. A minimal container image must include CA certificates. For a pod, add the private CA to the image's trust store.

## Run the Agent Proxy as a service

To change an Agent Proxy setting, edit its environment variable, then restart the proxy. If the proxy stays down [longer than a runner's lease](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy), the runner can exit and interrupt its sessions.

Edit the variable on a VM or in Kubernetes:

* **On a VM**: run `sudo systemctl edit agent-proxy`, set the variable's whole value in an `Environment=` line under a `[Service]` line, and restart the proxy. That line overrides the same variable in the service file. If an `EnvironmentFile=` file sets the variable, edit it there, because that file overrides every `Environment=` line.
  * **Edits to the service file itself**: run `sudo systemctl daemon-reload` before the restart.
* **In Kubernetes**: edit the pod spec's `env` field, roll out the changed pod spec, and [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish).

If a [corporate egress proxy](#plan-the-agent-proxy%E2%80%99s-network) URL contains a password, put it in an `EnvironmentFile=` that only root can read, or read it from a Secret with `secretKeyRef`.

Keep the restart, stop, and out-of-memory lines in the [example unit](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#write-the-agent-proxy-service). Add lines with `sudo systemctl edit agent-proxy` when you need a request hook or a port below 1024:

* **A request hook**: add `Environment=SELF_HOSTED_AGENT_PROXY_HOOKS_DIR=/etc/agent-proxy/hooks`, and raise `TimeoutStopSec` to the request hook's timeout plus 15 seconds when that total is more than 30 seconds.
* **A port below 1024**: add `AmbientCapabilities=CAP_NET_BIND_SERVICE`. The proxy doesn't need root.

### TLS terminators in front of a self-hosted Agent Proxy

If you set `SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT=true`, runners' and sessions' credentials, the secret a runner starts with included, cross the hop from the terminator to the listener in plain HTTP. Keep that hop on loopback, or on a private network that only the terminator can reach.

Behind a terminator, change the proxy's settings and the certificates you use:

* **Proxy settings**: the proxy has no certificate or key of its own. Leave `SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE` and `SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE` out of its unit or pod spec, or the proxy refuses to start.
* **Certificates**: wherever a step checks or installs `tls.crt` or `serving-ca.crt`, use the terminator's certificate and the CA that signs it. The certificate still names the host that runners use, and the interception CA is unchanged. If the terminator's CA is public, runners need nothing extra in their system CA bundle for it.

## Ports, health checks, and network

A self-hosted Agent Proxy has two listeners:

* **Listener** (`SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR`): runners and sessions connect here, as to an HTTPS proxy.
* **Health listener** (`SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR`): plain HTTP, best kept on `127.0.0.1`, or reachable only from your monitoring, probes, and load balancer health checks. `GET /healthz` answers 200 while the process runs, and `GET /readyz` answers 200 once Anthropic has accepted a heartbeat.

If you run several copies of the proxy behind a load balancer, have the load balancer take out a copy whose `/readyz` answers 503. If you run one copy, keep it in, because it keeps taking connections until shutdown.

On `SIGTERM`, `SIGINT`, or `SIGHUP`, the proxy lets requests in flight finish for up to 15 seconds, and exits within about 25 seconds. With a request hook installed, it waits up to the hook's timeout plus 5 seconds instead, when that is longer.

### Plan the Agent Proxy's network

Set the rules in [Network access for each machine](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#network-access-for-each-machine), with these points in mind:

* **Inbound**: allow the listener, or the TLS terminator in front of it, only from your [runners](https://code.claude.com/docs/en/self-hosted-environments#key-concepts), and block all other clients.
* **Outbound**: leave it open, and let your [Claude Tag bundles](https://claude.com/docs/claude-tag/concepts/glossary#bundle) decide which hosts sessions reach beyond [Anthropic hosts allowed by default](#anthropic-hosts-allowed-by-default).
* **Ranges sessions don't need**: the proxy [connects to private address ranges](#cloud-services-and-refused-address-ranges), so block new connections to ranges such as a cluster's control plane, admin and production networks, and your runners' network. If your cloud or platform's metadata address isn't link-local, block it too, unless the proxy's cloud identity needs it. Keep the proxy's outbound paths and its cloud credentials endpoint reachable. In your bundles, also [check broad domains](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy).
* **A corporate egress proxy**: give the proxy's machine a direct route to the hosts that your sessions call and to the Anthropic API. The proxy connects directly and ignores `HTTPS_PROXY` and `NO_PROXY` when it makes OAuth 2.0 token requests or forwards traffic, including Anthropic API calls from runners and sessions. Token requests with a Google Cloud service account key from a [secret reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secret-references) also connect directly.

  The proxy's own HTTPS calls to the Anthropic API, to AWS, and to Google Cloud for its [cloud identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#google-cloud-identity-for-the-agent-proxy) and Secret Manager follow `HTTPS_PROXY` and `NO_PROXY`. [GitHub traffic that the proxy relays](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays) follows them too.

## Cloud services and refused address ranges

If the proxy uses its cloud identity, a secret manager, OAuth 2.0 client credentials, or JWT bearer credentials, also allow outbound access to the services it calls for them. These include AWS STS and Secrets Manager, Google Cloud's token hosts and `secretmanager.googleapis.com`, and each OAuth credential's token URL. For a Google Cloud service account key from a [secret reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secret-references), allow `oauth2.googleapis.com`.

The proxy refuses to send session requests to loopback addresses on its machine, to link-local and known cloud metadata addresses, and to other special-purpose ranges. These include `198.18.0.0/15` and the IPv6 ranges that embed an IPv4 address: NAT64, 6to4, and Teredo. It does connect to private address ranges, so sessions can call hosts inside your network.

## Anthropic hosts allowed by default

By default, a session behind a self-hosted Agent Proxy can reach some Anthropic hosts that no [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) allows, depending on your organization and the kind of session. The proxy forwards requests to these hosts without adding a credential.

The default includes these hosts:

* **`*.frame.claudeusercontent.com`**: the [Artifact](https://code.claude.com/docs/en/artifacts.md) host, which also serves pages that people outside your organization publish
* **`code.claude.com`**: the Claude Code documentation
* **`claude.com/docs`, `claude.com/blog`, and `claude.com/resources/articles`**: `GET` and `HEAD` requests over HTTPS

By default, requests to the Artifact host and `code.claude.com` aren't limited to `GET` and `HEAD` and can carry a body. If you limit a listed host's methods or paths with a [domain entry](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain) in a bundle, sessions the bundle applies to get only what your bundles allow for that host.

You can block requests to hosts allowed by default in the following ways:

* **Block a host in a bundle**: add the host to a bundle as a blocked domain. The block overrides the default in sessions that the bundle applies to. If another bundle allows the same host, check [which entry takes precedence](https://claude.com/docs/claude-tag/admins/attach-to-scope#allowed-and-blocked-domains). If you block `claude.com` with no path pattern, you block every path on it.

  Sessions outside Slack that use a person's own claude.ai account, such as claude.ai/code sessions or [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md), get the block when the bundle's [**Everywhere** switch](https://code.claude.com/docs/en/self-hosted-agent-proxy#which-sessions-get-bundle-credentials) is on.

* **Use a request hook**: to block these hosts in sessions with or without a bundle, write a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks) and check [how it matches hosts](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#methods-hosts-and-paths-a-hook-matches).

Blocking the Artifact host doesn't turn off the Artifact tool. To turn off the tool, set the [`CLAUDE_CODE_DISABLE_ARTIFACT`](https://code.claude.com/docs/en/self-hosted-environments-reference#environment-variable-only-settings) environment variable to `1` on the runner.

## Block a host for WebFetch and shell commands

To keep sessions from reaching a host, keep runners under the [runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) and block the host at the proxy. Use a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks), or make sure no bundle or [directly added connector or domain](https://code.claude.com/docs/en/self-hosted-agent-proxy#which-sessions-get-bundle-credentials) allows the host, including through a wildcard. Sessions reach some hosts without a bundle, such as [Anthropic hosts allowed by default](#anthropic-hosts-allowed-by-default). For GitHub, check the [limits of blocking its hosts](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#limits-of-blocking-github-hosts-at-the-agent-proxy).

If you list a host only in `deniedDomains` in Claude Code's [sandbox settings](https://code.claude.com/docs/en/settings-reference.md#sandbox-network), Claude's [WebFetch tool](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior) can still reach it when the proxy allows it. The sandbox lists apply to sandboxed shell commands. The proxy adds a host's credential to WebFetch requests too. To turn WebFetch off, add `WebFetch` to `permissions.deny` in the [managed settings that reach your sessions](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies).

## Next steps

* [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md): prerequisites, the setup steps, and pointing runners at the proxy
* [Self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy): how requests flow through the proxy, where credentials come from, and its main limits
* [What the self-hosted Agent Proxy sends to Anthropic](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md): data flow, request checks, API calls, and GitHub traffic
* [Deploy self-hosted environments to production](https://code.claude.com/docs/en/self-hosted-environments-deploy.md): hardening, egress, and git for the runner fleet
