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

# Deploy the self-hosted Agent Proxy to production

> Check how runners register through the self-hosted Agent Proxy, plan for open paths and GitHub limits, and run the proxy in a Kubernetes pod.

Check how runners register through the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy), which paths stay open around it, and what works for git and GitHub. To run the proxy in Kubernetes, see [Run the Agent Proxy in a Kubernetes pod](#run-the-agent-proxy-in-a-kubernetes-pod).

## How runners register through the Agent Proxy

By default, a runner with the [proxy's address](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#runner-requirements-behind-the-agent-proxy) registers through the proxy. Behind the proxy, the runner and its sessions hold tokens that work only through an Agent Proxy for their environment. The proxy keeps their Anthropic tokens, the runner and session tokens that the Anthropic API accepts directly, in memory. It puts them on requests to some API routes, model calls included. [Some tokens also work without the proxy](#paths-a-session-keeps-around-the-agent-proxy).

### Outages for runners that register through the Agent Proxy

With the Agent Proxy down, a runner that registers through it can't start and its API calls fail. If the proxy stays down longer than that runner's [lease](https://code.claude.com/docs/en/self-hosted-environments#session-lifecycle), the runner [can be removed and then exits](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#when-the-runner-exits), which interrupts the sessions running on it. A session that resumes on another runner [loses its unpushed work](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work).

### Register a runner directly with Anthropic

When you register a runner directly, its registration and its own calls to Anthropic skip the Agent Proxy. Its sessions still go through the proxy, with tokens that also work without it.

Keep runners registering through the proxy where you can. A runner that registers directly needs direct access to the Anthropic API, and while that access is open, sessions can [reach the Anthropic API without the proxy](#paths-a-session-keeps-around-the-agent-proxy). If you block GitHub hosts, also check the [limits of those blocks](#limits-of-blocking-github-hosts-at-the-agent-proxy).

Register a runner directly only when you need to, such as in these cases:

* You [strip the `Authorization` header](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks#redact-or-strip-header-and-query-values)
* The runner itself can't reach the proxy, or only a [wrapper script](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#wrapper-scripts) trusts the proxy's [certificate authorities (CAs)](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy)
* A wrapper script, [lifecycle hook](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#lifecycle-hooks), or service [verifies, decodes, or exchanges the session token](https://code.claude.com/docs/en/self-hosted-environments-identity.md), checks the token's format, or sends it to the Anthropic API directly
* Sessions start a runner of their own

To register runners directly, first reopen their [direct access to the Anthropic API](#runner-traffic-that-skips-the-agent-proxy). Then start them with the `--no-agent-proxy-session-tokens` flag, or set the `SELF_HOSTED_RUNNER_NO_AGENT_PROXY_SESSION_TOKENS` environment variable to `1`. With an [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners), set the flag on the orchestrator, and have your `spawn-runner` hook set the variable on each runner it starts.

> [!NOTE]
>
> If the runner itself can't reach the proxy or doesn't trust its [listener certificate](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#make-the-agent-proxy-cas-and-listener-certificate), first reopen direct API access. Then set [`SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1`](https://code.claude.com/docs/en/self-hosted-environments-reference#environment-variable-only-settings) on the runner in place of that flag or variable, and the runner registers directly. The runner and its sessions then hold tokens that also work without the proxy. Without `SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK`, each session fails the runner's [proxy check](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#runners-that-fail-to-reach-an-agent-proxy).

To switch a runner back to registering through the proxy, remove the flag or variable you set and replace the runner. Until it exits, the runner keeps its tokens that also work without the proxy. For when to close direct API access again, see [Apply the runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule).

### Runner traffic that skips the Agent Proxy

When you apply the [runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule), plan for the traffic from these sources that skips the Agent Proxy:

* **The orchestrator and its `spawn-runner` hook**: run them on a machine without sessions, or in Kubernetes in a namespace without runners, and outside what the egress rule selects. Give them direct access to the Anthropic API.
* **Runners that [register directly](#register-a-runner-directly-with-anthropic)**: also allow the Anthropic API's [inbound addresses](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses) on 443, with a hosts entry for `api.anthropic.com`. In Kubernetes, apply the [`claude-runner-direct-api` policy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup#apply-the-runner-egress-rule) and give those runners its `direct-api` label.
* **Lifecycle hooks' own network calls, SSH clones, and [pushes that the runner makes with your own git credentials](#git-and-github-limits-behind-a-self-hosted-agent-proxy)**: these run as the runner's user, so the egress rule blocks them. A host you open for them is open to sessions too.
  * **Git fetches from [Anthropic-managed git](#git-and-github-limits-behind-a-self-hosted-agent-proxy) at the Anthropic API**: unless the runner registers directly, these can go through the proxy.

### Errors on runners that register through the Agent Proxy

The following table shows the cause or fix for each message or failure on a runner behind the Agent Proxy:

| What you see | Cause or fix |
| :- | :- |
| `decode-token error: this is a proxy session token` | Expected, because the session's token works only through the proxy. If a wrapper script or lifecycle hook needs the claims, [register the runner directly](#register-a-runner-directly-with-anthropic), then start a new session. |
| A runner exits at start with `(HTTP 407)` in an error that names the Agent Proxy | Update every copy of the proxy. Check that the [secret that the runner starts with](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#secrets-and-data-in-each-part-of-a-proxy-setup) is current, and that the [Agent Proxy key](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key) is for the same environment. If it still fails, contact your Anthropic account team. Before you opt out as the error suggests, see [Register a runner directly with Anthropic](#register-a-runner-directly-with-anthropic). |
| A runner exits at start, and the proxy `refused the connection (HTTP 403)` | Check whether a device in front of the proxy refused the runner. If not, contact your Anthropic account team, because your organization's compliance settings may not allow the proxy. |
| A runner exits at start, and the proxy `refused the connection (HTTP 503)` | Check the causes listed for `proxy unavailable` in [Errors on requests through the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#errors-on-requests-through-the-agent-proxy). |
| A runner under the [egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) exits with `RegisterRunner failed: getaddrinfo EAI_AGAIN api.anthropic.com` | The runner is registering directly. Check that it gets the proxy's address. Then check for [an older `claude`](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup#runner-requirements-behind-the-agent-proxy), including one that a wrapper script starts. [Update every copy of the proxy, then the runner's Claude Code](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#update-the-agent-proxy-or-replace-its-key). Last, check for [settings that make it register directly](#register-a-runner-directly-with-anthropic). Leave DNS closed and `HTTPS_PROXY` unset. |
| 403 `proxy refused: with no live session, this credential carries only its own calls` | Check whether the session has ended. If the runner sent the refused request and you strip the `Authorization` header, register the runner directly. |
| 401 from the Anthropic API in a program that a session started | One cause is a token the program read before the session's token refreshed. Have the session start the program again. |

## Paths a session keeps around the Agent Proxy

Plan for each of these paths, which the Agent Proxy doesn't close:

* **The Anthropic API**: a session can reach it directly wherever the [egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) allows it, such as on a runner that [registers directly](#register-a-runner-directly-with-anthropic). While that access is open, don't rely on the proxy to limit where sessions send data.
* **The runner's secret, environment, and files**: a session runs as the runner's user, so it can read the secret that the runner starts with. It may be able to read the runner's environment and any file that user can read. Some tokens on the runner also work without the proxy, including that secret and some of a session's tokens.
  * **What to do**: keep the egress rule in place, and [limit runner privileges, secrets, and host access](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#limit-runner-privileges-secrets-and-host-access).
* **DNS, the cloud metadata server, and a pod's own node**: block DNS and metadata for the account or pod that sessions run as. In Kubernetes, some network plugins still let a pod reach its own node, so [test these paths](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#check-the-egress-rule-from-a-throwaway-runner).

A lifecycle hook can run a credential helper or filter driver that a session named in git config, as [Git configuration inside lifecycle hooks](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#git-configuration-inside-lifecycle-hooks) describes. Treat any credential your hook gives git as one a session can obtain.

### Limits of blocking GitHub hosts at the Agent Proxy

If you block GitHub hosts with [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) rules or a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks), sessions can keep some GitHub access through Anthropic. On a runner that uses [Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays) or [registers directly](#register-a-runner-directly-with-anthropic), more of that access can stay open, such as calls to the built-in GitHub tools, whose names start with `mcp__github__`.

To limit sessions' GitHub access through Anthropic, keep every runner in the environment [registering through the proxy](#how-runners-register-through-the-agent-proxy) without Anthropic-managed git. On those runners, Claude's calls to the built-in GitHub tools fail unless they start or stop [watching a pull request](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests).

## Git and GitHub limits behind a self-hosted Agent Proxy

Through the Agent Proxy, git over SSH and GitHub's GraphQL API don't work, and other git and GitHub access needs setup:

* **Anthropic-managed git**: the git access that claude.ai sets up for a session works for github.com on runners that meet the requirements in [Use the Anthropic git proxy](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy). If you block GitHub hosts, check the [limits of those blocks](#limits-of-blocking-github-hosts-at-the-agent-proxy) first.
* **Pushes from the runner**: a push to your git host from the `--push-outcome-on-release` flag or a lifecycle hook skips the proxy, so the [egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule) blocks it. Have the session push its work instead.

### GitHub tokens and saved credentials behind the Agent Proxy

The Agent Proxy handles a `GH_TOKEN` environment variable in a session and a saved GitHub credential in these ways:

* **A `GH_TOKEN` in a session**: the proxy removes the session's `Authorization` header on requests to github.com and its subdomains, so a `GH_TOKEN` in the session doesn't give `gh` access.
* **Saved GitHub credentials**: on github.com's REST API, the proxy refuses known requests that use a saved credential to get a token or secret, delete a repository or organization, or grant lasting access. Requests that grant lasting access include adding a key or a person, and transferring a repository. On other hosts, rely on your rules and the token's own permissions to limit the credential.
* **A GitHub token's permissions**: the proxy sends a saved credential with other requests to github.com, including changes to settings, branch protection, and webhooks. Give the token the fewest permissions it needs, and use a [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks) for any other policy.

### Let sessions open pull requests through the Agent Proxy

To let Claude open pull requests, give sessions access to GitHub's REST API. The `gh pr` commands fail because they call GitHub's GraphQL API, which the proxy doesn't carry. For runners with Anthropic-managed git, see [when Claude gets the built-in `gh api` command](https://code.claude.com/docs/en/self-hosted-environments-deploy#github-api-access-without-the-github-cli).

On runners without Anthropic-managed git, add two credentials with a [GitHub token without admin rights](https://code.claude.com/docs/en/self-hosted-agent-proxy#where-the-agent-proxy-gets-credentials) to a [bundle that applies to their sessions](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy):

* **REST API calls**: a **Bearer** credential for `api.github.com`. Claude can then call the API with `curl`.
* **Branch pushes**: a **Basic** credential for `github.com`, with `x-access-token` as the username and the token as the password.

If you [restrict the credentials' methods](https://claude.com/docs/claude-tag/admins/add-connections#restrict-by-path-or-method), keep `GET` and `POST` allowed.

To let Claude use `gh api` with the **Bearer** credential, install the GitHub CLI in the runner image. Set the `GH_TOKEN` environment variable to a placeholder such as `unused` in the runner's environment, because `gh` needs a token to start.

## Run the Agent Proxy in a Kubernetes pod

You can run the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy) in a Kubernetes pod. The proxy is in public beta. Check [its limits](https://code.claude.com/docs/en/self-hosted-agent-proxy#limits-of-the-self-hosted-agent-proxy) before you set it up. For the steps on a Linux VM, see [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md).

Use a pod only if both of these hold before any key goes into a Secret:

* **Nothing else reads its secrets**: no other workload or account, or identity that one of them can obtain, in this cluster or any other, can read the Agent Proxy key or the proxy's Secrets. None of them can obtain the proxy's or its node's cloud identity, run on its node, or reach its disk.
* **Nothing else changes it**: its images are pinned by digest. Apart from the cluster's own controllers and administrators, no other workload or account, or identity that one of them can obtain, can change its workload, config, Secrets, or service account. None of them can start or exec into pods in its namespace.

If you can't confirm both, use a VM, and don't place the Agent Proxy key in that cluster.

If you use a pod and your runners share its cluster, also have an admission policy refuse pods in the runners' namespace that target the proxy's nodes. Expand **how to pass the secret a runner starts with** under [Limit runner privileges, secrets, and host access](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#limit-runner-privileges-secrets-and-host-access) for this step and the related namespace settings.

## Requirements for the Agent Proxy pod

In the Agent Proxy's pod, use the command and settings from the proxy's [example systemd service file](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#write-the-agent-proxy-service) for a VM. Run them as the proxy's non-root user, with the [files that the proxy reads](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#files-a-self-hosted-agent-proxy-reads).

Make the proxy's certificate authorities (CAs) and listener certificate as the [VM steps](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#make-the-agent-proxy-cas-and-listener-certificate) say, on a machine you trust. Run the CA script as yourself, with its `DEST` variable set to a new folder in your home directory and `OWNER` to your account. Delete the local private keys once they're in their Secret.

The proxy's image must meet these requirements:

* **Claude Code v2.1.352 or later, not the proxy's binary**: the `run` command downloads the binary at start into `$XDG_DATA_HOME`. It refuses a folder on that path that another user can write, such as the top folder of an `emptyDir`.
* **A user in the image**: an account entry for the proxy's user ID, or [`doctor`](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) fails its login check.
* **Auto-update off**: in the image's [settings file](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#create-the-agent-proxy-account-and-install-its-claude-code) for that user, or with the `DISABLE_AUTOUPDATER` variable in the container's environment.

### Replicas and Secrets for the Agent Proxy pod

You can run one replica of the Agent Proxy or several, and replicas can share one Agent Proxy key. A Claude Code session can reach any replica behind your Kubernetes Service or load balancer. Give the replicas the same [interception CA and listener certificate](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#files-a-self-hosted-agent-proxy-reads), [proxy settings](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#proxy-settings), [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries), and [request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks).

With [`/readyz`](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference#ports-health-checks-and-network) as the readiness probe, set the Service's `publishNotReadyAddresses` field to `true` for one replica, and omit it for several.

The proxy's pod must meet these requirements for its Secrets:

* **Separate Secrets**: one for the Agent Proxy key, one for the interception CA, and one for the TLS files, so you can replace one without reading the others.
* **The key's mount**: mount the key's Secret at a path other than `/etc/agent-proxy/agent-proxy-key`, because `doctor` refuses a Secret volume's linked files there. Set the `SELF_HOSTED_AGENT_PROXY_KEY_FILE` environment variable to the key file.
* **Who reads the Secrets**: the proxy's user, through each Secret's file mode or the pod's group, which no other workload or container in the pod shares.

> [!WARNING]
>
> Sessions that use the pod's cloud identity get that identity's permissions. Before you allow that, apply the [cloud identity limits](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy) and turn on [best-effort blocks on dangerous cloud calls](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity). The limits in [Protect the Agent Proxy VM and its disk](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#protect-the-agent-proxy-vm-and-its-disk) also apply to each cluster and cloud account that hosts the proxy, a runner, or the orchestrator.

**example steps to deploy the proxy's pod, with an image and manifests**

This example runs the proxy in a namespace of its own, `agent-proxy`, for runners in the same cluster. Runners outside the cluster need an internal load balancer in place of the `ClusterIP` Service. Run each `kubectl` command from a shell with access to the cluster, and replace `<context>` with the cluster's context.

To deploy the example, follow these steps:

**1. Create the namespace and Service**

Create the Service first if its IP address goes in the listener certificate or in the runners' hosts entries. Keep it afterward, because a new Service can get a new address.

Save these manifests as `agent-proxy-service.yaml`:

```yaml theme={null}
apiVersion: v1
kind: Namespace
metadata:
  name: agent-proxy
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: agent-proxy
  namespace: agent-proxy
automountServiceAccountToken: false
---
apiVersion: v1
kind: Service
metadata:
  name: agent-proxy
  namespace: agent-proxy
spec:
  type: ClusterIP
  publishNotReadyAddresses: true
  selector:
    app: agent-proxy
  ports:
    - port: 8443
```

Apply the manifests, and note the Service's cluster IP.

**2. Store the CA and TLS files**

First confirm that the cluster meets both [pod conditions](#run-the-agent-proxy-in-a-kubernetes-pod). If you haven't yet, [run the CA script](#requirements-for-the-agent-proxy-pod).

In the script's `DEST` folder, create one Secret for the interception CA and one for the TLS files:

```bash theme={null}
kubectl --context '<context>' -n agent-proxy create secret generic agent-proxy-ca --from-file=interception-ca.pem
kubectl --context '<context>' -n agent-proxy create secret generic agent-proxy-tls --from-file=tls.crt --from-file=tls.key
```

Once both Secrets exist, delete `interception-ca.pem` and `tls.key` from the folder, and keep the `.crt` files.

**3. Save the Dockerfile**

On a Linux or macOS machine with Docker, save this `Dockerfile` in an empty folder. For Arm nodes, use `linux-arm64` here and `linux/arm64` in the build command. To verify the download, see [Binary integrity and code signing](https://code.claude.com/docs/en/setup.md#binary-integrity-and-code-signing).

The image has Claude Code, CA certificates, `curl`, and a user with a group of its own:

```dockerfile theme={null}
FROM debian:bookworm-slim
ARG CLAUDE_CODE_VERSION
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL "https://downloads.claude.ai/claude-code-releases/${CLAUDE_CODE_VERSION:?set with --build-arg CLAUDE_CODE_VERSION}/linux-x64/claude" \
      -o /usr/local/bin/claude && chmod 755 /usr/local/bin/claude
RUN useradd --uid 10001 --user-group --create-home --home-dir /var/lib/agent-proxy agent-proxy
ENV DISABLE_AUTOUPDATER=1
USER 10001:10001
ENTRYPOINT ["/usr/local/bin/claude", "self-hosted-agent-proxy", "run"]
```

**4. Build and push the image**

In the `Dockerfile`'s folder, build the image from the `latest` channel, with your image registry as `<your-registry>`:

```bash theme={null}
docker build --pull --no-cache --platform linux/amd64 \
  --build-arg CLAUDE_CODE_VERSION="$(curl -fsSL https://downloads.claude.ai/claude-code-releases/latest)" \
  -t <your-registry>/agent-proxy:latest .
```

Then push the image with `docker push`, and copy the `sha256:` digest from the last line of the output.

**5. Save the Deployment manifest**

In the manifest, replace `<your-registry>` and `<digest>` with your image's values. Replace `<pool-label>`, `<pool-name>`, and `<pool-taint-key>` with the label and taint of a node pool that runs only the proxy.

Save the manifest as `agent-proxy-deployment.yaml`:

```yaml theme={null}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agent-proxy
  namespace: agent-proxy
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: agent-proxy
  template:
    metadata:
      labels:
        app: agent-proxy
    spec:
      serviceAccountName: agent-proxy
      automountServiceAccountToken: false
      enableServiceLinks: false
      terminationGracePeriodSeconds: 30
      nodeSelector:
        <pool-label>: <pool-name>
      tolerations:
        - key: <pool-taint-key>
          operator: Exists
          effect: NoSchedule
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: agent-proxy
          image: <your-registry>/agent-proxy@sha256:<digest>
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: [ALL]
          env:
            - name: SELF_HOSTED_AGENT_PROXY_KEY_FILE
              value: /etc/agent-proxy-key/agent-proxy-key
            - name: SELF_HOSTED_AGENT_PROXY_CA_FILE
              value: /etc/agent-proxy-tls/interception-ca.pem
            - name: SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE
              value: /etc/agent-proxy-tls/tls.crt
            - name: SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE
              value: /etc/agent-proxy-tls/tls.key
            - name: SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR
              value: ":8443"
            - name: SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR
              value: ":8081"
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8081
            timeoutSeconds: 5
          volumeMounts:
            - name: key
              mountPath: /etc/agent-proxy-key
              readOnly: true
            - name: tls
              mountPath: /etc/agent-proxy-tls
              readOnly: true
      volumes:
        - name: key
          secret:
            secretName: agent-proxy-key
            defaultMode: 0440
        - name: tls
          projected:
            defaultMode: 0440
            sources:
              - secret:
                  name: agent-proxy-ca
              - secret:
                  name: agent-proxy-tls
```

**6. Adapt and apply the manifest**

Use `/readyz` for readiness, not liveness. With a request hook, raise `terminationGracePeriodSeconds` to the hook's [timeout](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#proxy-settings) plus 15 seconds when that total is more than 30 seconds. For [several replicas](#replicas-and-secrets-for-the-agent-proxy-pod), raise the `replicas` field, set the `strategy` type to `RollingUpdate`, and remove `publishNotReadyAddresses` from the Service. Then apply the manifests. The pod stays in `ContainerCreating` until the key's Secret exists.

**7. Place the key**

Limit the pod's network access first, such as with the [example network policy](#network-access-for-the-agent-proxy-pod). Then [place the key](#place-an-agent-proxy-key-in-a-pod) in a Secret named `agent-proxy-key` in the `agent-proxy` namespace.

To update the proxy, follow the [update order](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#update-to-a-newer-agent-proxy-version). Keep the previous digest and its image until a session works through the new pod, so you can [roll back](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#roll-back-an-agent-proxy-update).

### Network access for the Agent Proxy pod

Give the Agent Proxy's pod a fixed address and a reachable health listener, and limit its network access:

* **A fixed address**: put a Service or internal load balancer in front of the pod, so the address that runners use stays the same when the pod is replaced. For runners in the same cluster, see the [runner egress rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule).
* **The health listener**: for probes or monitoring, set the `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR` environment variable to `:8081`, because they can't reach `127.0.0.1` in the pod.
* **Inbound access**: open the listener only to your runners, or to the [TLS terminator](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy) in front of it, and the health listener only to your monitoring, probes, and load balancer health checks. Give the pod no public address. Enforce this with a NetworkPolicy that your network plugin enforces over IPv4 and IPv6. For runners outside the cluster, also limit your internal load balancer's source rules to their network.
* **Outbound access**: leave it open, and block the [ranges sessions don't need](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network). If you need an allowlist, include the proxy's outbound paths in [Network access for each machine](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#network-access-for-each-machine), without `claude.ai` and `downloads.claude.ai`. If the pod has [its own cloud identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy), keep the endpoint that serves its credentials reachable.

**an example network policy for the proxy's pod, and how to check it**

This policy is for runners in the same cluster, and covers each pod in the proxy's namespace, `agent-proxy` in the example. Fit it to your cluster before you apply it:

* **Runners**: the example allows pods in `claude-runners` with the `app: claude-runner` label. Add that label to the pods that your [`spawn-runner` hook](https://code.claude.com/docs/en/self-hosted-environments-configuration#the-spawn-runner-hook) starts too.
* **Blocked ranges**: list each [range to block](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network) under `except`, for IPv4 and IPv6. Include the cluster's pod and Service ranges, its node and API server addresses, and the cloud metadata address unless the pod's identity uses it.
* **Hosts in the same cluster**: for each one that sessions call, add an `egress` item for its pods and port. If your network plugin matches cluster IPs, also allow the cluster IP of DNS and of those hosts.
* **DNS and monitoring**: match your cluster's DNS, and replace `<monitoring-namespace>`. If no monitoring or load balancer reads port `8081`, delete that whole `ingress` item, its `ports` included.

To apply and check the policy, follow these steps from a shell with access to the cluster:

**1. Save the policy**

Save the policy as `agent-proxy-network.yaml`:

```yaml theme={null}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-proxy-network
  namespace: agent-proxy
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: claude-runners
          podSelector:
            matchLabels:
              app: claude-runner
      ports:
        - port: 8443
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: <monitoring-namespace>
      ports:
        - port: 8081
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - <blocked-range>
        - ipBlock:
            cidr: ::/0
            except:
              - <blocked-ipv6-range>
```

**2. Apply the policy**

Apply the saved file with `kubectl apply`.

**3. Check the policy**

Once the pod is ready, check these results:

* The `API:` line of [`doctor`](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) passes in the proxy's container.
* A runner pod can connect to the proxy's Service on port 8443, and a pod in another namespace can't.
* The proxy's container can't connect to the Kubernetes API, a host in each range you blocked, or any address of its own node.

To test a blocked host from the proxy's container, run `curl --noproxy '*' --connect-timeout 5` against an open HTTPS port, such as `10250` on the node. A certificate error shows that the connection gets through. If any check fails, fix the policy and apply it again. Some network plugins still let a pod reach its own node, so if the node's address answers, check the plugin's settings.

To remove the policy, first stop the proxy, and apply a fixed policy before you start it again.

## Place an Agent Proxy key in a pod

Before you issue the Agent Proxy key, confirm its destination: the cluster context, namespace, and Secret name. Check that `kubectl` reaches that namespace. Issue the key as the [VM steps](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key) say, and type or paste it in your own terminal, only into a prompt that reads it without echo.

Don't write this key, or any private key, into a Secret with `kubectl apply` or `--from-literal`. By default, `kubectl apply` copies the value into an annotation, and `--from-literal` puts it on the command line.

In your own terminal, this command reads the key without echo and creates a new Secret that contains it alone:

```bash theme={null}
read -rs KEY && [ -n "$KEY" ] && printf '%s' "$KEY" | kubectl --context '<context>' -n '<namespace>' create secret generic '<secret>' --from-file=agent-proxy-key=/dev/stdin; unset KEY
```

To replace a file later, create a new Secret with the new file and each other file that the pod reads from the old Secret. Point the pod at the new Secret, and [wait for the rollout](#wait-for-an-agent-proxy-rollout-to-finish). Delete the old Secret once the `API:` line of `doctor` passes and a session works through the proxy.

Once the key is in place, check the proxy in these ways:

* Read the license and beta notices in the log of the pod's first start.
* Run the [health checks](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy).
* Run the listener checks in [Start and check the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#start-and-check-the-agent-proxy).

To finish setup, [point your runners at the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#point-runners-at-the-agent-proxy).

## Wait for an Agent Proxy rollout to finish

After you change the Agent Proxy's Deployment, wait for the rollout to finish before you check the proxy. Until then, old pods can serve requests with their old settings, secrets file, and request hook, and a check can pass on one.

From a shell with access to the cluster, wait for the rollout, using your context, namespace, and Deployment name:

```bash theme={null}
kubectl --context '<context>' -n agent-proxy rollout status deployment/agent-proxy
```

After the success message, list the pods with `kubectl get pods` in the same namespace, and [check the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy) once none is `Terminating`. With several replicas, check each pod by name. If the rollout keeps waiting or a pod shows `CrashLoopBackOff`, read that pod's log for the reason, such as a refused key.

## Next steps

* [Set up the self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md): prerequisites, the setup steps, and pointing runners at the proxy
* [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md): settings, exit statuses, files, ports, and refused address ranges
* [Credentials](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md): secret references, the secrets file, cloud secret managers, and the proxy's own AWS and Google Cloud identities
* [Updates and troubleshooting](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md): new versions, the key, the serving CA, rollbacks, health checks, and error messages
* [Deploy self-hosted environments to production](https://code.claude.com/docs/en/self-hosted-environments-deploy.md): hardening, egress, and git for the runner fleet
