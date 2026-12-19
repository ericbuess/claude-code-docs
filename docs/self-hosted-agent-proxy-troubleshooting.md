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

# Update and troubleshoot the self-hosted Agent Proxy

> Update or roll back the self-hosted Agent Proxy, respond to a leaked key or exposed machine, and look up the errors the proxy shows.

Update a running [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy), replace its Agent Proxy key or its serving certificate authority (CA), or roll back an update. To handle an incident, go to [Respond to a leaked Agent Proxy key](#respond-to-a-leaked-agent-proxy-key) or [Respond to an exposed Agent Proxy machine](#respond-to-an-exposed-agent-proxy-machine). If the proxy, a runner, or a session fails, see [Troubleshoot the self-hosted Agent Proxy](#troubleshoot-the-self-hosted-agent-proxy).

## Update the Agent Proxy or replace its key

To update the Agent Proxy, update its Claude Code. Each Claude Code version pins one proxy version and its SHA-256, downloads that version when it's missing, and refuses one whose hash differs. The proxy changes version only when it restarts.

First [check whether to update the proxy in place](#check-whether-to-update-the-agent-proxy-in-place). Then [update to a newer version](#update-to-a-newer-agent-proxy-version) or [replace the Agent Proxy key](#replace-the-agent-proxy-key). Don't move the proxy to an older Claude Code, except to [roll back](#roll-back-an-agent-proxy-update).

> [!WARNING]
>
> If your [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries) has an `identity:` entry, a newer proxy can allow cloud calls that your current one refuses, AWS writes and secret reads included. Before you update in place or set up a new proxy, limit the entry's hosts and the grants of the proxy's cloud identity to what the proxy and sessions need. Also set the variable that [blocks dangerous cloud calls](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity).

## Check whether to update the Agent Proxy in place

Update an Agent Proxy in place, keeping its account, key path, settings, and CAs, only when it meets these conditions:

* Nothing but root and the proxy's account can change the proxy's program, settings, and [request hooks](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks). If another non-root account controls the proxy, don't give the proxy a new Agent Proxy key either.
* Its account is a non-root account that serves the proxy alone, without `sudo` or a group that gives root, including through the unit's `Group=` or `SupplementaryGroups=`. The [unit](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#write-the-agent-proxy-service) is the proxy's systemd service file.
* Its unit and drop-ins run nothing as root. Look for `PermissionsStartOnly` and an `Exec` prefix that contains `+` or `!`.

Otherwise, [set up a new proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#set-up-the-self-hosted-agent-proxy) on a machine of its own. Unless the old proxy [may be exposed](#respond-to-an-exposed-agent-proxy-machine), keep it running, with its account, files, and key, until a runner's session has worked through the new one.

## Update to a newer Agent Proxy version

Update every copy of the proxy first, then update its runners. If your secrets file has an `identity:` entry, [limit its cloud access first](#update-the-agent-proxy-or-replace-its-key). In Kubernetes, roll out a new proxy image with the new Claude Code, and [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish). To update a runner, replace it with one that has the new Claude Code, then [check that it uses the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#check-that-runners-use-the-agent-proxy). Replacing a running runner interrupts its sessions.

On the proxy's VM, run these commands in your own terminal, from your own login. They run the `claude` in the unit's `ExecStart` as the proxy's account, so use your unit's account and path:

**1. Record the current version**

Print the version, and record it for a rollback with the unit, settings, request hook, and file owners and modes:

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude --version
```

As root, keep copies of the unit, its drop-ins, and any hooks folder or `EnvironmentFile=` file it names, in a folder that only root can read or write. Omit the key and CA files.

**2. Update Claude Code**

Update the proxy account's Claude Code:

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude update
```

It prints `Successfully updated from` with the old and new versions.

**3. Download the new proxy version**

Use the same key file and corporate egress proxy settings as for [`doctor`](#health-checks-for-the-agent-proxy). If the unit sets the `XDG_DATA_HOME` environment variable, add `env XDG_DATA_HOME=<path>` after `-H`, here and for `doctor`.

Download the proxy version that the new Claude Code pins:

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy download --key-file /etc/agent-proxy/agent-proxy-key
```

It prints `downloaded` or `already cached:`. The running proxy keeps its version until it restarts.

**4. Restart and check the proxy**

A runner that starts during the restart can fail to register and exit. If the proxy stays down [longer than a runner's lease](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy), the runner can exit and interrupt its sessions.

On the proxy's VM, restart the proxy:

```bash theme={null}
sudo systemctl restart agent-proxy
```

Check that this `/readyz` request prints `200` within about 30 seconds:

```bash theme={null}
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz
```

Run `doctor`, and check that its `pinned version:`, `API:`, and `proxy on this machine` lines show a check mark:

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy doctor --key-file /etc/agent-proxy/agent-proxy-key
```

If a check fails, see [Errors from the Agent Proxy](#errors-from-the-agent-proxy). Keep the old Claude Code and proxy version on disk until a runner's session has worked through the updated proxy.

If you use these features, check them after the update too:

* **A request hook**: repeat steps 4 and 5 of [Install a request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#install-a-request-hook).
* **[Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)**: from a session, push to a throwaway branch.
* **Blocks on dangerous cloud calls**: look in the proxy's log for an [`agent_proxy_dangerous_cloud_calls_blocked` line](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity) after the restart.

If requests start to fail with a TLS error, a 502, or a 403, see [TLS failures with a new or updated Agent Proxy](#tls-failures-with-a-new-or-updated-agent-proxy).

## Replace the Agent Proxy key

If your Agent Proxy key may have leaked, follow [Respond to a leaked Agent Proxy key](#respond-to-a-leaked-agent-proxy-key). For a planned replacement, revoke the old key only after the new one is in place and the `API:` line of [`doctor`](#health-checks-for-the-agent-proxy) passes. Before you issue the new key, have the command or script that writes it ready, and confirm where it writes the key.

**1. Put the new key in place**

Follow the key rules for your platform:

> [tab] Linux VM
>
> Use the rules and key script in [Issue and place the Agent Proxy key](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key), and write to the existing file.
>
> In your own terminal, start the script, then issue the key and paste it when the script asks for it:
>
> ```bash theme={null}
> sudo -u agent-proxy bash /usr/local/sbin/save-agent-proxy-key
> ```
>
> The script prints `Saved`. If the old key was already wrong, expired, or revoked, [restart the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy) next.

> [tab] Kubernetes
>
> Confirm that the cluster still meets [both conditions for a proxy pod](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod). Put the key in a [new Secret](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#place-an-agent-proxy-key-in-a-pod), point the pod at it, and roll out the changed pod spec. If the proxy stays down [longer than a runner's lease](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy), the runner can exit and interrupt its sessions. [Wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish) before you check the key.

**2. Check the new key**

Run `doctor` as [Health checks for the Agent Proxy](#health-checks-for-the-agent-proxy) says, such as with this command on the proxy's VM:

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy doctor --key-file /etc/agent-proxy/agent-proxy-key
```

Check that its `API:` line ends in `answered and took the agent proxy key`. If it doesn't, see [Errors from the Agent Proxy](#errors-from-the-agent-proxy).

**3. Revoke the old key**

Revoke the old key in [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments). On a VM, the proxy then normally switches to the new key without a restart. `/readyz` can answer 503 briefly while it does.

**4. Check that the proxy is ready**

On the proxy's machine, check that `/readyz` settles on `200`:

```bash theme={null}
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz
```

For pods with `/readyz` as the readiness probe, you can [list the pods](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish) instead. Two minutes after you revoke the old key, check that each pod is ready.

## Replace the serving CA of the Agent Proxy

To renew the listener certificate, replace the serving CA too, because the [CA script](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#make-the-agent-proxy-cas-and-listener-certificate) deletes that CA's key. Run the script with `DEST` set to a new folder, and delete that folder when you finish. Use only the new `serving-ca.crt`, `tls.crt`, and `tls.key`. To replace the interception CA, use only the new `interception-ca.pem` and `interception-ca.crt`.

A replacement of either CA must meet these conditions:

* **Trust first**: [add the new CA beside the old one on every runner and check its fingerprint](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy). Before you restart the proxy with the new files, replace running runners, which interrupts their sessions, so that each runner starts with both CAs.
* **A way back**: keep the old files until a session works through the proxy. Then delete them, and remove the old CA from the runners.
* **In a pod**: use the [pod's `DEST` and `OWNER` values](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy#requirements-for-the-agent-proxy-pod), put the new files in a [new Secret](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#place-an-agent-proxy-key-in-a-pod), point the pod at it, and [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish).

On a VM, set `PROXY_SAN` in the script to the address runners connect to. Once every runner trusts the new CA, follow these steps:

**1. Copy the new files**

As root, copy that CA's new files into `/etc/agent-proxy` with `cp -a --backup=simple --suffix=-old`, which keeps each old file with `-old` added to its name. Run the copy once, because a second run overwrites those files.

**2. Restart and check the proxy**

[Restart the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy), and repeat the checks in [Start and check the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#start-and-check-the-agent-proxy). To go back, rename each `-old` file over the new one, and restart the proxy again.

Then delete the new folder, which still contains private keys.

If the proxy's address changes, repeat [Point runners at the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#point-runners-at-the-agent-proxy) with a certificate that names the new address.

## Respond to a leaked Agent Proxy key

If your Agent Proxy key may have leaked, revoke it first. Then replace it and the saved credentials that apply to sessions in its environment, whether in a [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) or added without one. If more than the key may be exposed, such as the proxy's other files, its Kubernetes Secrets, or its cloud identity, follow [Respond to an exposed Agent Proxy machine](#respond-to-an-exposed-agent-proxy-machine) instead.

**1. Revoke the leaked key**

Revoke the key in [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments). Until the new key is in place, requests through the proxy can fail and [runners can exit](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy).

**2. Put a new key in place**

Follow steps 1 and 2 of [Replace the Agent Proxy key](#replace-the-agent-proxy-key), then run the `/readyz` check in that section's step 4.

**3. Rotate saved credentials**

Find each [bundle that applies to sessions in the key's environment](https://code.claude.com/docs/en/self-hosted-agent-proxy#which-sessions-get-bundle-credentials), and each [connector added without a bundle](https://claude.com/docs/claude-tag/admins/attach-to-scope#add-a-single-connector-repository-plugin-or-skill) that reaches those sessions. For each secret and OAuth sign-in saved there, rotate it at the service that issued it. Then save the new value, or sign in again.

### Respond to an exposed Agent Proxy machine

If more than the Agent Proxy key may be exposed, such as the proxy's other files, Kubernetes Secrets, or cloud identity, treat everything the proxy had or saw as exposed. To replace the proxy, follow these steps:

**1. Cut off the old proxy**

Follow the [steps for a suspected compromise](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#after-a-suspected-compromise) for each [environment secret](https://code.claude.com/docs/en/self-hosted-environments#key-concepts), but wait to start new runners.

Then revoke the Agent Proxy key. Next, shut down the old proxy, and remove its cloud identity's access.

**2. Rotate credentials**

Rotate the credentials that the old proxy could read. Include bundle credentials, those of each [connector added without a bundle](https://claude.com/docs/claude-tag/admins/attach-to-scope#add-a-single-connector-repository-plugin-or-skill), and sign-ins that [sessions sent through it](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#where-a-session%E2%80%99s-authorization-header-goes).

**3. Set up a new proxy**

Set up a new proxy on a new [VM](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#set-up-the-self-hosted-agent-proxy) or [pod](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod), with a new key, new CAs, and a new cloud identity if it needs one. Don't reuse the old proxy's files or backups. Apply your settings and [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks) again from copies kept off the old machine. Start new runners last, with the old CAs removed from them.

## Roll back an Agent Proxy update

Before you roll back, reopen the runners' [direct access to the Anthropic API](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy). While it's open, sessions can reach the Anthropic API directly too. On runners that [register directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic), sessions still go through the proxy, with tokens that also work without it. For when to close direct API access again, see [Apply the runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule).

Check the record you made before the update against the proxy's machine as it is now. Then restore the recorded version, unit, settings, request hook, and file owners and modes together.

A rollback has these limits:

* **The version**: one that Anthropic still offers for download. On a VM, download it before you stop the proxy, or use one that is still on the VM. A pod downloads the proxy when it starts.
* **The key files**: on a VM, keep the key, `interception-ca.pem`, and `tls.key` owned by the proxy's account at mode 600.
* **Redact settings**: with a [redact setting](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values) on, don't roll back to a version from before you set it, because an older proxy can ignore it and send the real values.
* **Blocks on dangerous cloud calls**: if the restore removes or changes the [variable for these blocks](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity), set it again before restarting. An older proxy can ignore it, so rely on the permissions of the proxy's cloud identity and of [saved cloud credentials](https://code.claude.com/docs/en/self-hosted-agent-proxy#where-the-agent-proxy-gets-credentials) as the limit. Check the restarted proxy's log for a new `agent_proxy_dangerous_cloud_calls_blocked` line. Without one, those blocks are off.

Restore the recorded version on a VM or in Kubernetes:

* **On a VM**: copy the saved files back, delete any drop-in added since the record, and run `sudo systemctl daemon-reload`. As the proxy's account, run `claude install <version>` with the version you recorded, then repeat steps 3 and 4 of the [update](#update-to-a-newer-agent-proxy-version).
* **In Kubernetes**: put the [previous image digest](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#replicas-and-secrets-for-the-agent-proxy-pod) back in the Deployment, roll out the changed pod spec, and [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish).

## Troubleshoot the self-hosted Agent Proxy

When the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy), a runner, or a session fails, start with the [health checks](#health-checks-for-the-agent-proxy), then search this page for the text of the error you saw. For errors on a runner that registers through the proxy, see [Errors on runners that register through the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#errors-on-runners-that-register-through-the-agent-proxy).

## Health checks for the Agent Proxy

To see whether the Agent Proxy works, run these checks on the proxy's machine as the proxy's account:

* **Readiness**: `curl http://127.0.0.1:8081/readyz` answers 200 once Anthropic has accepted a [heartbeat](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#calls-the-agent-proxy-makes-for-itself) from the proxy. It can keep answering 200 for up to 90 seconds after heartbeats start to fail. For a 503 that lasts, see [Errors from the Agent Proxy](#errors-from-the-agent-proxy).
* **`doctor`**: run `claude self-hosted-agent-proxy doctor` as the proxy's account, by the full path of its `claude`. From your own login, it reports failures that are expected there. Set up `doctor` for where the proxy runs:
  * **On a VM**: when the unit sets `SELF_HOSTED_AGENT_PROXY_KEY_FILE`, pass the same path with `--key-file <path>`.
  * **On a VM behind a corporate egress proxy**: when the unit sets `HTTPS_PROXY` or `NO_PROXY`, also set the same values under `env` in the proxy account's `~/.claude/settings.json`, which `doctor` reads. Keep that file readable only by the proxy's account. Write the values in your own terminal and keep them off the command line, because an egress proxy URL can contain a password.
  * **In Kubernetes**: run `doctor` inside the proxy's container. Its update-host line fails when the pod can't reach `downloads.claude.ai`, which is expected.
* **Traffic**: the proxy's log is JSON lines on standard error or in the file that `SELF_HOSTED_AGENT_PROXY_LOG_FILE` names. Look for an `agent_proxy_forward_complete` line for each request that the proxy reads and finishes forwarding. The exceptions are [GitHub traffic that the proxy relays](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays) and WebSocket connections to the Anthropic API.

### What often goes wrong with an Agent Proxy

Check your Agent Proxy setup for each of these problems:

* **Checks from the wrong machine**: check the Anthropic API and the Agent Proxy key from the proxy's machine, not your own computer. An environment's `allowed_source_cidrs` address list can limit the environment to the outbound addresses it names, such as the proxy's and an orchestrator's. To add an address, ask the organization admin who set the list, or contact your Anthropic account team.
* **A broad internal rule**: a rule that allows internal traffic can open the listener to the whole network. Limit it to the runners' real source range.

## Runners that fail to reach an Agent Proxy

Before each session, a runner with the proxy's address tries for 5 seconds to connect to the proxy and complete a TLS handshake, and fails the session if it can't. The message contains `reach the self-hosted agent proxy at`, the proxy's host and port, and the reason.

To fix the failure, run the checks for the reason in the message:

* **A connection failure**: check that the proxy is running, and that this runner resolves its host name and reaches its port. With no DNS, see [Switch runners to the egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#switch-runners-to-the-egress-rule).
* **A certificate or TLS handshake failure**: check that the port is the proxy's TLS port. Check that the listener certificate, `tls.crt`, or a [TLS terminator](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy)'s certificate names the host in the proxy's address and is unexpired. Also check that the runner [trusts both CAs](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy).
* **This runner couldn't use its CA or client certificate files**: check that each file is valid PEM and that the client key matches the client certificate.

A runner that registers or polls through the proxy can log `on the way through the self-hosted agent proxy at` or `refused the connection (no readable reply)`. If it does, run the same checks.

### Sessions that stay queued after an Agent Proxy outage

On a small [fixed fleet](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#scale-the-fleet), sessions can stay queued once every runner has failed them. Bring the proxy back or fix the certificates first, then replace a runner.

## Errors from the Agent Proxy

For errors during setup, start with [If Agent Proxy setup fails](#if-agent-proxy-setup-fails). The Agent Proxy or a session behind it can fail with these errors:

* **An Agent Proxy key that's wrong, expired, or revoked**: Anthropic refuses it, and `/readyz` answers 503. If the key may have leaked, follow [Respond to a leaked Agent Proxy key](#respond-to-a-leaked-agent-proxy-key). Otherwise, follow [Replace the Agent Proxy key](#replace-the-agent-proxy-key), then restart the proxy.
* **`is not available for organizations with restricted compliance settings`**: your organization's compliance settings don't allow the proxy, for example when your organization has [HIPAA enabled](https://code.claude.com/docs/en/legal-and-compliance.md#healthcare-compliance-baa), [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek) (CMEK), or [FERPA settings](https://code.claude.com/docs/en/self-hosted-agent-proxy#bundle-and-compliance-limits-of-the-agent-proxy). Contact your Anthropic account team.
* **An error that says the proxy's version `is no longer supported`**: Anthropic no longer serves that version of the proxy. Update the proxy, as [Update the Agent Proxy or replace its key](#update-the-agent-proxy-or-replace-its-key) says.

### Agent Proxy heartbeats refused with status 401 or 403

When `/readyz` answers 503 and the proxy's log shows heartbeats refused with status 401 or 403, find the cause with `doctor`. Run `claude self-hosted-agent-proxy doctor` as [Health checks for the Agent Proxy](#health-checks-for-the-agent-proxy) says, and read its `API:` line. If the line passes, contact your Anthropic account team.

If the line fails, apply the fix for its message. For `refused to trade the agent proxy key`, go by the reason after `deleted or different environment:`, because the text before it lists several causes:

* **The key is wrong, expired, revoked, or not recognized**: the line says `refused the agent proxy key` or `this key doesn't match our records`. It can also say `refused to trade the agent proxy key`, with a revoked key or token or an unrecognized key as the reason. Follow [Replace the Agent Proxy key](#replace-the-agent-proxy-key), then restart the proxy.
* **An address that the environment doesn't allow**: ask the organization admin who set the environment's [address list](#what-often-goes-wrong-with-an-agent-proxy) to add the proxy's outbound address.
* **An IP address outside the organization's `allowed range`**: add the proxy's outbound address to your organization's [IP allowlist](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment).
* **Anything else**: check that the proxy's machine reaches the Anthropic API, wait, then run `doctor` again. If it still fails, contact your Anthropic account team.

### Errors on requests through the Agent Proxy

When a session's requests fail or don't reach the Agent Proxy, check for these symptoms:

* **`proxy unavailable: the Anthropic API could not be reached`**: check that the proxy's machine reaches the Anthropic API, and that no [device removes headers or query parameters](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#network-access-for-each-machine). Then read `doctor`'s `API:` line as [Agent Proxy heartbeats refused with status 401 or 403](#agent-proxy-heartbeats-refused-with-status-401-or-403) says.
  * **The load**: Anthropic can refuse the proxy's calls when sessions behind your proxies send an unusually high number of requests, such as from a session stuck in a loop. Stop that session.
* **The proxy's log shows nothing for a test session**: check the runner's Claude Code version, and any `claude` that a wrapper script or [lifecycle hook](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#lifecycle-hooks) starts. With a `claude` that doesn't support the Agent Proxy, or a wrapper that doesn't pass the runner's environment through, sessions can connect directly. Update each `claude`, have each wrapper pass the runner's environment through, and [apply the runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule).

#### Claude API errors for programs in a session

Claude API calls from a program in a session can fail with these errors:

* **A 403 that says `Access restricted by network policy. Contact IT Administrator.`**: one cause is a program in the session that calls the Claude API with another organization's key. See [Allow API keys from other organizations through the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#allow-api-keys-from-other-organizations-through-the-agent-proxy).
* **A 400 whose message starts with `Requests sent from a sandbox with restricted network access`**: one cause is a program in the session that calls the Claude API with its own API key and uses web fetch, URL sources, or MCP servers. [Allowing the key's organization](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#allow-api-keys-from-other-organizations-through-the-agent-proxy) doesn't allow these features, so run the program outside the session.

#### OAuth and cloud call errors behind the Agent Proxy

A session's requests that use an OAuth 2.0 credential or call a cloud API can fail with these errors:

* **Repeated 401s from a host whose credential uses OAuth 2.0 client credentials**: check that the proxy's machine reaches the token URL directly, and that the client secret is current.
* **A 403 whose body starts with `request refused by the agent proxy, not by Google:`**: one cause is a call with a Google Cloud service account key. The proxy sends the key's access token only on some Cloud Storage JSON API and BigQuery calls. Read the rest of the body for the reason and what to do. Resumable uploads are refused, so set clients to upload in one request.
  * **Path prefix**: the key's path prefix must name the bucket or project and end in `/`, such as `/storage/v1/b/<bucket>/`. Uploads need their own prefix, such as `/upload/storage/v1/b/<bucket>/`. A prefix [doesn't limit the data that a BigQuery job reaches](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#limit-bigquery-jobs-that-use-a-service-account-key).
* **A 403 whose body includes `a call that its operator blocks` or `operator blocks S3 and Cloud Storage copies`**: you block that call with the proxy's `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` setting. Use any alternative that the body names or review [the types you block](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#types-of-cloud-call-the-agent-proxy-can-block).

### Built-in session tool calls refused behind an Agent Proxy

An error with both `nothing was done` and `behind your organization's agent proxy` means Anthropic refused Claude's call to one of the [built-in session tools](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#turn-off-built-in-session-tools). For example, Claude tried to start a session in an Anthropic-hosted environment. To start a session in another environment, start it yourself at claude.ai/code.

### TLS failures with a new or updated Agent Proxy

If requests through a new or updated proxy fail, one cause is the proxy's TLS key exchange. A program in a session, a server, a firewall, or a TLS-inspecting device can refuse it.

A refused key exchange can show up in these ways:

* **A 502 with `target TLS handshake failed`**: first rule out the [certificates the proxy trusts](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#certificates-the-agent-proxy-trusts).
* **A 403 from a host**: one cause is a firewall in front of the host. First check the request's credentials.
* **An `agent_proxy_mitm_handshake_failed` log line**: first check that the program [trusts the interception CA](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy).

To switch the whole proxy to the key exchange of its earlier releases, set the [`SELF_HOSTED_AGENT_PROXY_DISABLE_STRONG_TLS`](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference#proxy-settings) environment variable to `true` on each copy of the proxy, and restart it. Then repeat the request that failed. Remove the variable and restart the proxy again if the request still fails, or once the program, server, or device accepts the default key exchange.

## If Agent Proxy setup fails

While you fix an error, keep the proxy and its rules in place, and open only the network paths these pages list. For an error that isn't in this table, check [Errors from the Agent Proxy](#errors-from-the-agent-proxy).

The following table shows what to do for errors during setup:

| What you see | What to do |
| :- | :- |
| A 403 that says something is "not enabled for this organization" | Contact your Anthropic account team about the organization of the key. |
| `Proxy refused to open a tunnel: 403` in a session | One cause is that Anthropic refuses the proxy for your organization. Run `doctor` and read its `API:` line as [Agent Proxy heartbeats refused with status 401 or 403](#agent-proxy-heartbeats-refused-with-status-401-or-403) says. |
| `source IP is not in this environment's allowed_source_cidrs allowlist` | An organization admin who set the environment's [address list](#what-often-goes-wrong-with-an-agent-proxy) can add the refused machine's outbound address to it. That machine can be the proxy, an orchestrator, or a runner that registers directly. You can also contact your Anthropic account team to add it. |
| A certificate error or a timeout from the runners' network, or `reach the self-hosted agent proxy at` | See [Runners that fail to reach an Agent Proxy](#runners-that-fail-to-reach-an-agent-proxy). |
| A heartbeat refused with status 400 | Update the proxy, as [Update the Agent Proxy or replace its key](#update-the-agent-proxy-or-replace-its-key) says. |
| A 403 whose body starts with `request blocked: no rule allows host` | One cause is that the host isn't allowed in any bundle that applies to this session. If sessions should reach the host, [allow it in a bundle and check where the bundle applies](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy). |
| `this host is served by a built-in integration` | For this session, the proxy refuses that host, and changing the bundle doesn't change that. For `github.com`, check the [Anthropic-managed git requirements](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#turn-the-anthropic-git-proxy-on). If sessions still need the host, contact your Anthropic account team. |
| Repeated `agent_proxy_forward_complete` lines whose `http_status` is 401 | One cause is a bundle credential for `api.anthropic.com`, or that host in a bundle's allowed domains when the runner [registers directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic). Remove that host from your bundles' credentials and allowed domains. |
| A request that uses a secret reference is refused | Check in order: `SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` is set, the id is in the [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries), its value is there and not empty, and the host is in its `allowed_hosts`. Restart the proxy after you change the secrets file or a setting. A new `file:` value takes effect without a restart. |
| A host that your sessions call receives `secret:<id>` | Re-enter the credential with the **Use secret references from your self-hosted agent proxy** checkbox selected. |
| `agent_proxy_hook_failed` lines, and requests answered 503 | The request hook failed, and the line's `reason` field says how: `start`, `exit`, `response`, `timeout`, `busy`, `body`, `body_timeout`, `files`, or `canceled`. Run the hook on a sample request as [Test a request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#test-a-request-hook) says. |
| `agent_proxy_hook_missing` at start | The proxy found no `request` file in the hooks folder, or found no folder, and runs without a request hook. Install and read the hook, as [Install a request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#install-a-request-hook) says. Then restart the proxy. |
| `secret config: entry <n> of <m> (ids sorted)` at start | Fix that entry of the secrets file, counting entries in id order, then restart the proxy. |
| CA errors such as `not a CA`, `lacks a subject key identifier`, `omits CertSign`, `the CA's key must be RSA`, or `combined CA PEM` | Follow [Replace the serving CA of the Agent Proxy](#replace-the-serving-ca-of-the-agent-proxy), but use only the two new `interception-ca` files. |
| A runner exits at start with an error about its Agent Proxy URL | Fix the URL that the `spawn-runner` hook or the runner's image passes: it must start with `https://` and omit any user name or password. Also remove `--proxy-authorization-command` and `--proxy-authorization-file`, which can't be combined with an Agent Proxy URL, and meet the [runner requirements](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#runner-requirements-behind-the-agent-proxy). |
| `Required update to continue:` in a message that names the agent proxy | For runners behind a running proxy, [update the proxy, then the runners](#update-the-agent-proxy-or-replace-its-key). For other runners, [follow the update steps](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key). |
| Sessions stay queued, and the runner's log has a `[runner:error]` line that says to remove `--agent-proxy-url` | Contact your Anthropic account team. |

## Next steps

* [Deploy the Agent Proxy to production](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md): runner registration, paths around the proxy, git and GitHub limits, and Kubernetes
* [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md): prerequisites, the setup steps, and pointing runners at the proxy
* [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md): settings, exit statuses, files, ports, and refused address ranges
