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

# Request hooks and redaction for the self-hosted Agent Proxy

> Write a request hook for the self-hosted Agent Proxy, redact header and query values in the proxy's checks, or strip headers from requests.

Write, test, and install a request hook that blocks or answers requests through the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy). You can also [redact header and query values](#redact-or-strip-header-and-query-values) in the checks the proxy sends to Anthropic, or strip headers from requests.

## Request hooks

A request hook is one optional executable named `request`, in the folder that the `SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` environment variable names. It's a program, or a script whose interpreter is on the proxy's machine. The hook runs before Anthropic checks the request, and can block the request or answer it. Put every rule in one hook, and select rules by the request's host.

The proxy runs the hook on requests to hosts other than `api.anthropic.com`, on any port, IPv4 addresses included, and on plain HTTP requests too. It decrypts every connection the hook covers. On a port other than 443, a tunnel counts as plain HTTP unless the client opens it with a TLS handshake.

## Where a request hook lives

The Agent Proxy looks for the request hook once, at start, and runs one only when the `SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` environment variable says where it is.

Set the variable and install the hook on a VM or in Kubernetes:

* **On a VM**: add the variable to the proxy's unit, its systemd service file, as [Run the Agent Proxy as a service](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service) says. Install the hook 755 `root:root` in a folder of mode 755 `root:root`, such as `/etc/agent-proxy/hooks`, so the proxy's account can run it but not change it.
* **In Kubernetes**: add the variable to the pod spec's `env`. Make the folder in the image, and mount the hook into it from a ConfigMap marked `immutable: true`, as the one file `request`, with `subPath: request` and `defaultMode: 0755`.

The proxy refuses to start if `request` isn't a regular file with an execute bit. It also refuses if the folder, `request`, or any directory above them is group- or world-writable, or owned by anyone but root or the proxy's account. If the folder or `request` doesn't exist, the proxy starts without a hook and logs `agent_proxy_hook_missing`.

## What a request hook reads

The Agent Proxy runs the request hook as the proxy's account, with no arguments and no shell, and with `/` as the working directory. The hook reads the request on standard input, as HTTP/1.1:

* **The request line**: the target in absolute form, with its scheme, host, and port, such as `GET https://git.example.com:443/org/repo/info/refs?service=git-upload-pack HTTP/1.1`. The host is lowercase, without a trailing dot, with an international name in punycode (`xn--`). The query has its real values, redacted parameters included.
* **The headers**: `Host`, then the headers the session sent, without `Proxy-Authorization` or a header in `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS`. The session's `Authorization` and redacted headers come with their real values. A repeated header comes as one line, with the value that the proxy forwards.
* **The body**: after an empty line, up to the limit in [`SELF_HOSTED_AGENT_PROXY_HOOK_MAX_BODY_BYTES`](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference#proxy-settings). A chunked body comes as one chunk. A longer body is truncated for the hook only, and the proxy still forwards the whole body. If the body arrives too slowly, the proxy answers 503 without running the hook.

The hook's environment has three variables: `PATH=/usr/local/bin:/usr/bin:/bin`, `CLAUDE_AGENT_PROXY_REQUEST_ID`, and `CLAUDE_AGENT_PROXY_BODY_TRUNCATED` set to `1` or `0`. The hook doesn't get the [session's credential](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#request-details-in-each-check).

## How a request hook answers

A request hook answers with its exit code:

* **0 passes**: Anthropic checks the request, as it does without a hook. A hook doesn't need to read standard input to the end.
* **2 blocks**: the session receives a 403, with what the hook wrote on standard error as the body. The body is empty when the hook wrote nothing there. On exit 0 or 2, the proxy ignores standard output.
* **3 responds**: the proxy sends what the hook wrote on standard output to the session, byte for byte, as the whole response, then closes the connection. The proxy adds nothing and checks only that the output isn't empty, so write a complete HTTP/1.1 response.
* **Anything else answers 503**: another exit code, a signal, exit 3 with no output, or no exit within the [timeout](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#proxy-settings). At the timeout, the proxy kills the hook's process group. The request doesn't fall back to Anthropic's check.

A hook's answer can't add credentials to the request, change its headers, or change where the proxy sends it.

## Rules for a request hook

Follow these rules when you write a request hook:

* **Install only a hook you trust**: the hook sees each session's `Authorization` and bodies and can read the proxy's own files, its key included. Don't let it log or store them.
* **Fail closed**: an exit 0 passes the request even if a program the hook started was killed. Put `|| exit 1` on every read and command, and avoid pipelines, because in `sh` a pipeline's status is its last command's alone. With `grep`, treat only exit 1 as no match.
* **Parse as the proxy forwards**: read the input as bytes, split lines at CRLF only, and split the request line at the ASCII space only. In Go, parse the query with `url.ParseQuery`, and block the request if it returns an error. If a rule checks bodies, read the body even without a `Content-Length` header, because a chunked body comes without it.
  * **Read once**: after the request line, read the headers and body you check with one command, because a later read of standard input can miss them.
* **Queries that servers read differently**: if a rule checks the query, block a query with a raw `#` or `;`, a byte above `0x7F`, or a broken percent escape before you parse it. If a rule checks a parameter, also block a query that repeats that parameter.

### Methods, hosts, and paths a hook matches

Match your request hook's rules to what the server routes on:

* **Method and path overrides**: a server can use the method or path named in a header such as `X-HTTP-Method-Override` or `X-Original-URL`. If a hook rule matches on method or path, or a [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) has method or path limits, [strip](#redact-or-strip-header-and-query-values) the override headers that the server honors. For example, list `X-HTTP-Method*`, `X-Method-Override`, `X-Original-*`, and `X-Rewrite-URL` in `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS`.
* **`_method` parameters**: for a host that honors a `_method` parameter, match the rule to how that server reads it.
* **Host names as sent**: the hook gets the host name or IPv4 address that the client sent, so a rule on one host name covers only that name. If a block must cover the server, pass only the hosts you list and block the rest.
* **Paths and queries still percent-encoded**: a server can decode the target, drop dot segments, repeated slashes, or `;` parameters, or ignore letter case before it routes the request. Match the form the server routes on and block a path that's still encoded after one decode, or pass only the targets you list and block the rest.

### Truncated bodies, answers, and speed of a hook

When you write a request hook, plan for truncated bodies, answers, and load:

* **A truncated body**: when `CLAUDE_AGENT_PROXY_BODY_TRUNCATED` is `1`, the proxy still forwards the whole body. If a rule reads the body, block such a request.
* **Answer only what any client may see**: a block or an answer comes before any session is checked, so include only what you'd give any client that can reach the proxy. Escape any request text you put in a response.
* **Keep it fast**: past `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_PROCESSES` runs at once, requests wait, and the proxy answers 503 if no run ends within the [timeout](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#proxy-settings).

## Example request hook

This example hook blocks requests with the `DELETE` method to `git.example.com` or to any IPv4 address, and passes everything else on. It assumes the `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` environment variable names the [override headers](#methods-hosts-and-paths-a-hook-matches) `X-HTTP-Method*`, `X-Method-Override`, `X-Original-*`, and `X-Rewrite-URL`:

```sh theme={null}
#!/bin/sh
read -r method target _ || exit 1
host=${target#*://}
host=${host%%[:/]*}
case "$host" in
git.example.com) ;;
*[!0-9.]*) exit 0 ;;
esac
if [ "$method" = DELETE ]; then
  echo "deletes are blocked by our proxy rules" >&2
  exit 2
fi
exit 0
```

### Test a request hook

Test a request hook before the Agent Proxy starts with it, once you have [installed and read it](#install-a-request-hook). In the command, replace `<hooks folder>` with the path of the folder you installed the hook in.

As the proxy's account, pipe a sample request into the hook with the two `CLAUDE_AGENT_PROXY_*` environment variables set:

```sh theme={null}
printf '%s\r\n' 'GET https://git.example.com:443/ HTTP/1.1' 'Host: git.example.com' '' | env -i PATH=/usr/local/bin:/usr/bin:/bin CLAUDE_AGENT_PROXY_REQUEST_ID=0 CLAUDE_AGENT_PROXY_BODY_TRUNCATED=0 <hooks folder>/request
```

Run `echo $?` right after the command to see the exit code. The test succeeds when the hook exits 0, 2, or 3 well within its [timeout](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#proxy-settings). On exit 3, it must have written a complete HTTP response.

## Install a request hook

Install a new or changed request hook where the running proxy doesn't use it yet, because the proxy runs `request` on each request.

To install the hook, follow these steps:

**1. Install the hook in a new folder or ConfigMap**

Install `request` in a new root-owned hooks folder, or a new ConfigMap, as [Where a request hook lives](#where-a-request-hook-lives) says.

**2. Read and test the hook**

Read the hook before its first run, test runs included: the whole installed `request` file, or the ConfigMap's `request` data, and any file it runs. Check it against [Rules for a request hook](#rules-for-a-request-hook), then [test it](#test-a-request-hook).

**3. Point the proxy at the hook**

Point the `SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` [environment variable](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service) at the new folder, or the pod's mount at the new ConfigMap, and restart the proxy. If the proxy stays down [longer than a runner's lease](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy), the runner can exit and interrupt its sessions. To restart it in Kubernetes, roll out the changed pod spec, and [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish).

**4. Check the proxy's log**

Check that the proxy's log from that start, through its `agent_proxy_listening` line, has no `agent_proxy_hook_missing` line.

**5. Send a test request**

From a session, send one request that the hook blocks or answers, to a path that doesn't exist or another safe target. Check that its `agent_proxy_hook_answered` log line has a `reason` of `block` or `respond`. A 403 alone can also come from Anthropic's check.

With a request hook, request bodies and the hook's output pass through files in the proxy's temporary folder, `TMPDIR`, by default `/tmp`. Put that folder on a disk you trust, with room for `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_PROCESSES` bodies at the hook's body limit, plus that output.

## Redact or strip header and query values

To keep a header value out of [Anthropic's check](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#request-details-in-each-check), redact or strip it. You can also redact query values, on a [best-effort basis](#limits-of-query-redaction).

Each redact or strip setting is an environment variable. Before you redact a value, check its [effect on bundle rules](#effect-of-redaction-on-bundle-rules). Then set the variable in the proxy's [systemd service file or pod spec](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service), and restart the proxy.

The following table shows what the check, the host, and your [request hook](#request-hooks) get with each setting:

| Setting | What Anthropic's check gets | What the host and your request hook get |
| :- | :- | :- |
| `SELF_HOSTED_AGENT_PROXY_REDACT_HEADERS` | Each listed header with `redacted-by-agent-proxy` as its value | The real value |
| `SELF_HOSTED_AGENT_PROXY_REDACT_QUERY_KEYS` | Each listed query parameter with `redacted-by-agent-proxy` as its value, on a [best-effort basis](#limits-of-query-redaction) | The real value |
| `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` | The header's name only | The session's header removed from every request the proxy decrypts. The host still gets a header that a saved credential sets. |

The two redact settings don't apply to request paths or to the [GitHub traffic the proxy relays](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays), which goes to Anthropic with its values. Redaction doesn't change the values in a request the proxy forwards. In a request to one of Anthropic's own hosts, the real values of what you redact still reach Anthropic or [the provider that serves the site](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#request-details-in-each-check).

### Limits of query redaction

Redaction of query values is best effort. For example, it applies to the parameter names you list, so a secret elsewhere in the URL reaches Anthropic's check. Such a secret can be in the path, inside another parameter's value, or under a [differently spelled name](#names-to-check-before-you-redact-or-strip-a-value). Keep secrets out of URLs where you can.

### Names to check before you redact or strip a value

Each redact or strip setting takes a comma-separated list of names, such as `Cookie,X-Api-Key` or `api_key`. Only the strip setting takes a prefix ending in `*`, so list each name in full in a redact setting. Header and query parameter names match in any letter case. For a query parameter, list each spelling that your tools send, such as `api_key` and `api-key`.

Some names stop the proxy from starting or break your tools, so check each name before you list it:

* **Names the redact settings refuse**: the proxy refuses to start if a redact setting lists one of these names:
  * **Headers**: one that Anthropic's check reads or that frames the request, such as `Content-Type`, `Content-Length`, `User-Agent`, `Origin`, or a method or path override. The proxy also refuses a name that contains `*`, and `Authorization`, whose value it removes from every check.
  * **Query parameters**: `x-id`, `uploadType`, `alt`, and `predefinedAcl`, in any letter case.
* **Unencoded queries**: with query redaction on, the proxy answers 400 to a query with a raw `;` or `#` beside a listed parameter. Have your tools send them as `%3B` and `%23`. The proxy also answers 400 to a broken percent escape in any parameter's name or in a listed parameter's value.
* **Headers your tools need**: list in `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` only headers that no tool in your sessions needs. Stripping also applies to calls to the Anthropic API, so if you list `Authorization`, [register runners directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic).

### Effect of redaction on bundle rules

Before you redact a value, check the rules in your [Claude Tag bundles](https://claude.com/docs/claude-tag/concepts/glossary#bundle), and don't redact a value they compare. Anthropic's check sees `redacted-by-agent-proxy` in place of each redacted value, which changes how your rules behave:

* **Rules that compare the value**: a rule that blocks requests by comparing a redacted value stops matching, so it no longer blocks them.
* **Negated comparisons**: a rule written with `!=` or another negated test matches every request that has the redacted header or parameter.
* **Presence checks**: a rule that tests only whether the header or parameter exists behaves as before.

## Next steps

* [What the self-hosted Agent Proxy sends to Anthropic](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md): data flow, request checks, API calls, and GitHub traffic
* [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md): settings, exit statuses, files, ports, and refused address ranges
* [Updates and troubleshooting](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md): new versions, the key, the serving CA, rollbacks, health checks, and error messages
