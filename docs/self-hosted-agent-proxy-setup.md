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

# Set up the self-hosted Agent Proxy

> Set up a self-hosted Agent Proxy on a Linux VM, place its key, and point your self-hosted runners at it.

Set up a [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy) on a Linux VM, then point your runners at it. The proxy is in public beta. Check [its limits](https://code.claude.com/docs/en/self-hosted-agent-proxy#limits-of-the-self-hosted-agent-proxy) before you set it up.

> [!NOTE]
>
> These cases are covered on other pages:
>
> * **A proxy in Kubernetes**: see [Run the Agent Proxy in a Kubernetes pod](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod)
> * **Settings and add-ons**: see the [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md), [Credentials](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md), and [Hooks and redaction](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md)
> * **A proxy that's already running**: see [Update the Agent Proxy or replace its key](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#update-the-agent-proxy-or-replace-its-key)

Check [Before you start](#before-you-start), then work through setup in this order:

1. [Update all your environment's runners](#issue-and-place-the-agent-proxy-key) before you issue its first Agent Proxy key.
2. [Set up the proxy](#set-up-the-self-hosted-agent-proxy) on its own VM.
3. [Point runners at it](#point-runners-at-the-agent-proxy), and replace them under the [runner egress rule](#apply-the-runner-egress-rule).
4. [Check that runners use it](#check-that-runners-use-the-agent-proxy).

## What a finished setup looks like

When setup is done, each part is in this state:

| Part | Finished state |
| :- | :- |
| [Proxy](#set-up-the-self-hosted-agent-proxy) | Runs alone on its own VM or [pod](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod), as a non-root account, and passes [`doctor`](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy), apart from its update-host line in a pod. Identities that sessions can use have none of the rights ruled out in [Protect the Agent Proxy VM and its disk](#protect-the-agent-proxy-vm-and-its-disk). |
| [Proxy network](#network-access-for-each-machine) | Takes connections on its listener only from your runners' network or a [TLS terminator](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy) in front of it. Reaches the Anthropic API and the hosts that your sessions call, but not the [internal ranges you block](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network). |
| [Key and CAs](#set-up-the-self-hosted-agent-proxy) | The Agent Proxy key is only where the proxy reads it, and only the proxy uses the certificate authorities (CAs) you created for it |
| [Claude Tag bundles](#hosts-that-sessions-reach-through-the-agent-proxy) | Apply to your runners' sessions and allow the hosts they need, with a credential where a host needs a sign-in |
| [Runners](#runner-requirements-behind-the-agent-proxy) | Have the proxy's address, [trust its CAs](#trust-the-cas-of-a-self-hosted-agent-proxy), run as a non-root user, and reach only what the [egress rule](#apply-the-runner-egress-rule) allows. Their cloud identity and Kubernetes service account have none of the rights ruled out in [Protect the Agent Proxy VM and its disk](#protect-the-agent-proxy-vm-and-its-disk). |
| [Sessions](#check-that-runners-use-the-agent-proxy) | Reach allowed hosts through the proxy, and don't start while the proxy is stopped, unless the runner sets `SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1` |

> [!TIP]
>
> The [Claude Code CLI](https://code.claude.com/docs/en/quickstart.md) can read these pages and help you through the steps. Enter the Agent Proxy key and any passwords yourself, in your own terminal, and review each change before it runs. Your [permission mode](https://code.claude.com/docs/en/permission-modes.md) decides which commands run without asking.

## Before you start

Check that you have what setup needs, and open the network paths each machine uses.

### What setup needs

Have these ready before you set up the proxy:

* Permission to manage your whole organization, to issue the [Agent Proxy key](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#secrets-and-data-in-each-part-of-a-proxy-setup) at [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments)
* A [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments-quickstart.md). For a new one, start its runners after the proxy. If your environment already has running runners, plan to replace them twice: [before you issue the first key](#issue-and-place-the-agent-proxy-key), and when you [switch runners to the egress rule](#switch-runners-to-the-egress-rule). Each replacement interrupts their sessions, which can [lose unpushed work](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work).
* [Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview), set up and turned on so that the **Bundles** tab appears, and an Owner or a [Claude Tag admin](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin) to save bundles
* A Linux VM on an x86-64 or 64-bit Arm CPU, separate from your runners. For Kubernetes, see [the pod steps](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod).
* The values the steps use: the proxy's address and port, your runners' address range, the network you connect from, and each host, port, and private CA that sessions call.

### Network access for each machine

Set inbound and outbound rules for the proxy, its runners, and any [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners), on VMs or in pods.

This diagram numbers the paths to allow and marks the paths to block:

![Diagram of network rules for runners, the Agent Proxy, the orchestrator, and monitoring. Numbered arrows 1 through 6 are allowed paths, described in the table that follows. Red dashed arrows marked X are blocked: anything else to runners or the proxy, and runners to everything but the proxy, including the Anthropic API except for runners that register directly or during a proxy rollback. The proxy's outbound access is open, except internal ranges sessions don't need. SSH to VMs isn't shown.](https://mintcdn.com/claude-code/3UF4C8bFzuw5Vn6B/images/self-hosted-agent-proxy-network-rules.svg?fit=max\&auto=format\&n=3UF4C8bFzuw5Vn6B\&q=85\&s=b5143e8bf9e54a745fa683507e54aafa)

The following table shows what to allow and block on each machine, with numbers that match the diagram's arrows:

| Machine | Direction | Allow | Block |
| :- | :- | :- | :- |
| Runner | Outbound | **1**: the proxy only, which carries the runner's Anthropic API calls. For exceptions and when to limit egress, see [the egress rule](#apply-the-runner-egress-rule). | The internet, internal hosts, DNS, and cloud metadata, for the runner's user or pod. Also the Anthropic API, except for runners that [register directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic) or during a proxy rollback. |
| Runner | Inbound | **6**: the [health port](https://code.claude.com/docs/en/self-hosted-environments-reference.md#health-endpoint), 8080 unless you set `--health-port`, from probes and monitoring. Also port 9464 from monitoring that scrapes [session metrics](https://code.claude.com/docs/en/self-hosted-environments-reference.md#pass-through-session-child-metrics) at capacity 1. On a VM, SSH if you need it, only from the network you connect from. | Other inbound traffic. For pods, see [the example policy](#apply-the-runner-egress-rule). |
| Proxy | Inbound | **1**: the listener, on the port you set, 8443 in the examples, only from your runners' network or a [TLS terminator](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy) in front of it. **6**: optionally, the [health listener](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#ports-health-checks-and-network) on port 8081, only from your monitoring, probes, and load balancer health checks. On a VM, SSH, only from the network you connect from. | All other inbound traffic, over IPv4 and IPv6 |
| Proxy | Outbound | Every destination you don't block. With an allowlist, keep these paths. **2**: every host and port your sessions call, including [Anthropic hosts allowed by default](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default). **3**: DNS, the machine's OS update mirrors, `claude.ai`, `downloads.claude.ai`, and any [cloud services](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#cloud-services-and-refused-address-ranges) it uses. **4**: the Anthropic API on port 443. | [Internal ranges sessions don't need](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network) |
| [Orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners), for on-demand runners | Outbound | **5**: the Anthropic API on port 443. Also DNS, and what your platform needs to start runners. | Other destinations, if you limit its egress |
| Orchestrator | Inbound | **6**: its health port, 8080 unless you set `--health-port`, from probes and monitoring | Other inbound traffic |

With [IP allowlisting](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment) on, add the proxy's outbound address to the IP allowlist. To reach the proxy's health listener from monitoring or probes, set the `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR` environment variable to `:8081` in the [example unit](#write-the-agent-proxy-service).

Make sure no device between the proxy and the Anthropic API removes headers or query parameters, on the direct route or through a corporate egress proxy.

#### Limit inbound access to the Agent Proxy VM

If your cloud has a network firewall or security groups, set the proxy's inbound rules there. Check that no [broad internal rule](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#what-often-goes-wrong-with-an-agent-proxy) opens the listener. For a pod, see [the pod's network access](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#network-access-for-the-agent-proxy-pod).

On a VM without a network firewall or security groups, apply the same rules with a host firewall such as nftables. Also allow loopback, replies to outbound connections, and IPv6 neighbor discovery. Load it before the proxy starts, and make sure a reload of the firewall service keeps the rules. Test a new SSH connection before you close the current one.

#### Allow outbound access from the Agent Proxy VM

If you use an outbound allowlist for the proxy's VM, include each of the [proxy's outbound paths](#network-access-for-each-machine). For the Anthropic API, which needs a direct route, use its [inbound addresses](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses). For `claude.ai` and `downloads.claude.ai`, which install and update the proxy's Claude Code, use a firewall that matches host names.

## Set up the self-hosted Agent Proxy

Follow these steps in order on the proxy's VM, such as over SSH, with your own platform's tools. Where a step says your own terminal, type the command yourself, outside any Claude Code session.

### Prepare the Agent Proxy VM

Run the proxy alone on its VM, away from your runners and sessions. Choose a fixed address for runners to connect to, because their [egress rule](#apply-the-runner-egress-rule) and hosts entries name it. Allow SSH only from the network you connect from. Give the VM no cloud identity, or one of its own that has only what the proxy needs, not the cloud's default account.

### Protect the Agent Proxy VM and its disk

Protect the VM, whose disk contains the proxy's keys and any stored secrets. Protect runner and [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners) disks too, because they can contain the [environment secret](https://code.claude.com/docs/en/self-hosted-environments#key-concepts) or other sessions' code and transcripts.

> [!WARNING]
>
> Limit the rights of identities that sessions can use, including the runners' identity, the [proxy's cloud identity](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy), and credentials in [bundles](https://claude.com/docs/claude-tag/concepts/glossary#bundle) or the [secrets file](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#secrets-file-entries).
>
> Make sure these identities give sessions no route to the machines, disks, snapshots, VM images, or secrets of the proxy, other runners, or the orchestrator. For example, rule out these rights:
>
> * **Cloud projects or accounts that host the proxy, a runner, or the orchestrator**: creating, changing, or deleting VMs, apart from a runner deleting its own VM. Also rule out running commands on VMs, deploying code, and reading or copying disks, snapshots, or VM images.
> * **Kubernetes clusters that host any of them**: reading Secrets, exec into pods, or creating, changing, or deleting resources, in any namespace, and cluster-wide roles.
> * **Secret managers**: reading the secrets that the proxy, runners, or the orchestrator use, apart from the proxy reading its own and each runner reading [the secret it starts with](#limit-runner-privileges-secrets-and-host-access).
> * **Identities and grants**: running workloads as, assuming, impersonating, or creating credentials for the identities that the proxy's VM or the orchestrator uses. Also rule out granting anyone these rights, or any role or permission in those projects, accounts, clusters, and secret managers.
>
> Give the orchestrator an identity that sessions can't use. If a runner's start script [deletes its VM](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#make-on-demand-runners-exit-when-idle), let each runner delete only its own VM. If your cloud can't enforce that, delete finished VMs from outside the runner.
>
> Before you let sessions use the proxy's cloud identity, keep [secret stores and other risky hosts](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry) out of its secrets file entry. Also turn on [best-effort blocks on dangerous cloud calls](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity) with the `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` environment variable.

### Create the Agent Proxy account and install its Claude Code

Before you run a `sudo -u agent-proxy` command, check that `sudo -l` on the VM lists `use_pty`, and add `Defaults use_pty` with `visudo` if it doesn't.

To give the proxy an account and a Claude Code install of its own, follow these steps:

**1. Create the account**

Create a non-root account named `agent-proxy`, without `sudo` or a group that gives root. Give it a primary group of the same name that contains that account alone, and a home folder of mode 700.

**2. Install Claude Code for the account**

[Install Claude Code](https://code.claude.com/docs/en/setup.md#install-claude-code) v2.1.352 or later for that account alone, with the native installer. Use it only for the proxy.

**3. Turn off automatic updates**

Leave `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` unset for that account, and turn off automatic updates in its `~/.claude/settings.json`:

```json theme={null}
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

**example commands for the proxy's account**

Run these on a Debian or Ubuntu VM, from your own login. They use `/var/lib/agent-proxy` as the account's home folder.

1. Create the account, with its own group and no login shell:

   ```bash theme={null}
   sudo useradd --system --user-group --create-home --home-dir /var/lib/agent-proxy --shell /usr/sbin/nologin agent-proxy
   ```

2. Close its home folder to other accounts:

   ```bash theme={null}
   sudo chmod 700 /var/lib/agent-proxy
   ```

3. Install Claude Code as that account. The installer uses the `latest` channel by default:

   ```bash theme={null}
   sudo -u agent-proxy -H bash -c 'curl -fsSL https://claude.ai/install.sh | bash'
   ```

In later commands, the account's `claude` is `/var/lib/agent-proxy/.local/bin/claude`.

### Make the Agent Proxy CAs and listener certificate

The proxy needs an interception certificate authority (CA) and a serving CA. Create new CAs that only the proxy uses, not your corporate root or intermediate CA.

Save the following CA script as a file. Set `PROXY_SAN` to the address that runners connect to, as `DNS:<host>` or `IP:<address>`. Then run the file as root with `bash`.

The script makes both CAs and the listener certificate, each valid for five years:

```bash title="CA script" expandable theme={null}
#!/bin/bash
set -euo pipefail
umask 077
PROXY_SAN='DNS:<proxy-host>'
DEST=/etc/agent-proxy
OWNER=agent-proxy
WORK=$(mktemp -d)
trap 'status=$?; rm -rf "$WORK"; [ "$status" = 0 ] && echo OK || echo FAIL' EXIT
case $PROXY_SAN in *'<'*) echo 'Set PROXY_SAN first' >&2; exit 1 ;; esac
if [ -e "$DEST/interception-ca.pem" ] || [ -e "$DEST/tls.crt" ]; then
  echo "$DEST already holds certificates" >&2; exit 1
fi
case $DEST in /*) ;; *) echo 'Set DEST to a full path' >&2; exit 1 ;; esac
GROUP=$(id -gn "$OWNER")
[ -d "$DEST" ] || install -d -m 755 "$DEST"
if [ ! -O "$DEST" ] || [ -n "$(find "$DEST" -prune \( -perm -020 -o -perm -002 \))" ]; then
  echo "Another account owns or can write $DEST" >&2; exit 1
fi
[ -w "$DEST" ]
cd "$WORK"

printf '%s\n' '[req]' 'distinguished_name=dn' '[dn]' '[ca]' 'basicConstraints=critical,CA:TRUE' \
  'keyUsage=critical,keyCertSign,cRLSign' 'subjectKeyIdentifier=hash' > ca-conf
for ca in interception-ca serving-ca; do
  openssl req -x509 -config ca-conf -extensions ca -newkey rsa:3072 -nodes -days 1825 \
    -subj "/CN=Agent proxy $ca $(date -u +%Y%m%d%H%M%S)" -keyout "${ca}-key" -out "${ca}.crt"
done
cat interception-ca-key interception-ca.crt > interception-ca.pem

openssl req -new -config ca-conf -newkey rsa:2048 -nodes -subj "/CN=agent proxy" \
  -keyout tls.key -out tls-request
printf '%s\n' "subjectAltName=$PROXY_SAN" 'extendedKeyUsage=serverAuth' \
  'authorityKeyIdentifier=keyid' > tls-ext
openssl x509 -req -in tls-request -CA serving-ca.crt -CAkey serving-ca-key \
  -set_serial "0x$(openssl rand -hex 16)" -days 1825 -extfile tls-ext -out tls.crt
openssl verify -CAfile serving-ca.crt -purpose sslserver tls.crt
if grep -l 'PRIVATE KEY' ./*.crt; then exit 1; fi

install -m 644 interception-ca.crt serving-ca.crt "$DEST"
install -m 600 -o "$OWNER" -g "$GROUP" tls.key interception-ca.pem "$DEST"
install -m 644 tls.crt "$DEST"
```

The script ends with `OK` when the certificate verifies and the files are in place. `interception-ca.pem` and `tls.key` stay on the VM. No file you copy off the VM may contain `PRIVATE KEY`.

To renew the certificate or change its address, [replace the serving CA](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#replace-the-serving-ca-of-the-agent-proxy).

### Write the Agent Proxy service

Make sure that nothing but root and the proxy's account can change the proxy's program, settings, and [request hooks](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#request-hooks).

Save this systemd unit as `/etc/systemd/system/agent-proxy.service`. Replace the placeholder in `ExecStart` with the full path of the proxy account's `claude`, and change the paths or port if yours differ.

```ini title="agent-proxy unit" expandable theme={null}
[Unit]
Description=Claude agent proxy
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=agent-proxy
Group=agent-proxy
ExecStart=<the proxy account's claude> self-hosted-agent-proxy run
Environment=SELF_HOSTED_AGENT_PROXY_KEY_FILE=/etc/agent-proxy/agent-proxy-key
Environment=SELF_HOSTED_AGENT_PROXY_CA_FILE=/etc/agent-proxy/interception-ca.pem
Environment=SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE=/etc/agent-proxy/tls.crt
Environment=SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE=/etc/agent-proxy/tls.key
Environment=SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR=:8443
Environment=SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR=127.0.0.1:8081
NoNewPrivileges=yes
KillMode=mixed
OOMPolicy=continue
TimeoutStopSec=30
Restart=on-failure
RestartSec=5
RestartPreventExitStatus=78

[Install]
WantedBy=multi-user.target
```

For an egress proxy, a request hook, or a port below 1024, see [Run the Agent Proxy as a service](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service).

### Issue and place the Agent Proxy key

Issue the Agent Proxy key on claude.ai, and write it to a file on the proxy's VM.

> [!WARNING]
>
> Before you issue your self-hosted environment's first Agent Proxy key, update all its runners to Claude Code v2.1.352 or later, including runners that won't use the proxy. Once the environment has a key, new sessions on a runner that started with an outdated Claude Code can fail with `Required update to continue`. Running sessions can fail too.
>
> Replacing or stopping a runner interrupts its sessions, which can [lose unpushed work](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work). To update the runners, follow these steps:
>
> 1. [Prepare your runners for the update](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#check-setup-before-update).
> 2. [Update Claude Code](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#pin-the-version).
> 3. Replace each running runner, or stop it if it's an [on-demand runner](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners).

Confirm the destination VM and the key file's path before you issue the key. You write the key from your own terminal directly into that file, which only the proxy's account can read. Keep the key only in that file:

* Type or paste it only into a prompt that reads it without echo, not on a command line or in chat.
* Don't send it with a cloud run-command service or `tee`, or type it into a `sudo` or SSH password prompt.
* Don't turn on `set -x` or any other tracing in the shell or script that reads the key.

Prepare the file and the script first, then issue the key:

**1. Create the key file**

To replace a key, skip this step, because the command empties a file that already exists.

On the VM, create an empty key file at the path that the unit names:

```bash theme={null}
sudo install -m 600 -o agent-proxy -g agent-proxy /dev/null /etc/agent-proxy/agent-proxy-key
```

**2. Save the key script**

On the VM, save this script as `/usr/local/sbin/save-agent-proxy-key`, owned by root at mode 755:

```bash theme={null}
#!/bin/bash
set -eu
KEY_FILE=/etc/agent-proxy/agent-proxy-key
[ -t 0 ] || { echo 'Run this in a terminal' >&2; exit 1; }
[ -f "$KEY_FILE" ] && [ -w "$KEY_FILE" ] || { echo "Can't write $KEY_FILE" >&2; exit 1; }
read -rs -p 'Agent proxy key: ' KEY
echo
[ -n "$KEY" ] || { echo 'No key entered' >&2; exit 1; }
printf '%s' "$KEY" > "$KEY_FILE"
echo Saved
```

**3. Start the key script**

If `sudo -l` lists `log_input`, `log_ttyin`, or `LOG_INPUT`, `sudo` can record the key. In that case, sign in as root without `sudo`, and replace `sudo -u agent-proxy` with `runuser --pty -u agent-proxy --`.

In your own terminal on the VM, start the script as the proxy's account, and wait for `Agent proxy key:` before you issue the key:

```bash theme={null}
sudo -u agent-proxy bash /usr/local/sbin/save-agent-proxy-key
```

**4. Issue the key**

Go to [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments), open your self-hosted environment, and on its **Configuration** tab, under **Agent proxy keys**, click **Issue agent proxy key**. Give the key a label and a lifetime, and [replace it](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#replace-the-agent-proxy-key) before it expires.

**5. Enter the key**

The key appears only once. Enter it right away, while the script waits for the key, and skip the dialog's next steps. The script prints `Saved`. Don't print the key file.

### Download the Agent Proxy

Behind an egress proxy, first set [the egress proxy settings](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy).

In your own terminal on the VM, download the proxy as the proxy's account, with the full path of its `claude` and the key file's path:

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy download --key-file /etc/agent-proxy/agent-proxy-key
```

It prints the license and beta notices, then downloads the proxy version that this Claude Code pins.

### Start and check the Agent Proxy

Enable and start the `agent-proxy` unit, then run these checks:

* **Ready**: on the VM, `curl http://127.0.0.1:8081/readyz` answers 200 within about 30 seconds.
* **`doctor` passes**: run `claude self-hosted-agent-proxy doctor --key-file <path>` as the proxy's account, with the full path of that account's `claude`.
* **The listener**: from the runners' network, the listener certificate verifies with `serving-ca.crt` alone. From a machine outside the runners' address range, the connection fails.
* **Hosts that your sessions call**: each host answers the VM with an HTTP status and no TLS error. For a host with a private CA, [trust that CA](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#certificates-the-agent-proxy-trusts) on the VM.

If a check fails, see [If Agent Proxy setup fails](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#if-agent-proxy-setup-fails). With an outbound allowlist, close any egress you opened only for setup. Note when the key and certificates expire.

**example commands for the listener checks**

1. On a machine in the runners' network, with a copy of `serving-ca.crt`, verify the listener. It prints `Verification: OK`. For an IP address, use `-verify_ip` in place of `-verify_hostname`:

   ```bash theme={null}
   timeout 10 openssl s_client -connect <proxy-host>:8443 -CAfile serving-ca.crt -verify_hostname <proxy-host> -verify_return_error -brief </dev/null
   ```

2. On a machine in the proxy's private network but outside the runners' range, connect by IP address. It fails with curl error `(28)` or `(7)`. A certificate error, `(60)`, means the connection got through. Repeat for the VM's IPv6 address, in brackets:

   ```bash theme={null}
   curl --noproxy '*' -sS --connect-timeout 5 https://<proxy-ip>:8443
   ```

## Point runners at the Agent Proxy

Move existing runners onto the proxy only when you [switch runners to the egress rule](#switch-runners-to-the-egress-rule). Before then, prepare a runner image that [trusts the proxy's CAs](#trust-the-cas-of-a-self-hosted-agent-proxy), and the settings in [Runner requirements behind the Agent Proxy](#runner-requirements-behind-the-agent-proxy). Before sessions send traffic, review [what Anthropic receives and how to limit it](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#limit-what-anthropic-receives-from-the-agent-proxy).

Review the [paths around the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy) that sessions keep, and the [git and GitHub limits](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy).

### Plan runner registration and hardening

First, check whether your runners need to [register directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic), such as for a [wrapper script](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#wrapper-scripts) that runs `decode-token`. Use [on-demand runners](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners) behind the proxy, and start each on a different host from the orchestrator that starts them, so the [environment secret](https://code.claude.com/docs/en/self-hosted-environments#key-concepts) stays off them. Follow [Harden your deployment](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment) too.

### Hosts that sessions reach through the Agent Proxy

In a [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle) that applies to your runners' sessions, allow each host they need, other than the Anthropic API's host and [Anthropic hosts allowed by default](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default). Add a credential for a host that needs a sign-in, and a [**Domain**](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain) entry for one that doesn't. To keep a credential's value on the proxy's side, [use a secret reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md#use-a-secret-reference).

Allow each git host that a runner without [Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) clones from over HTTPS. A new domain entry is **Read-only** until you [change its methods](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain), and `git clone` needs `POST`. Allow only the methods that sessions need.

When you add a credential or rely on an existing bundle, limit which hosts and sessions it covers:

* **Keep it narrow**: give the [custom connector](https://claude.com/docs/claude-tag/admins/connections/custom) only the **Allowed websites** entries and path prefixes it needs, without the Anthropic API's host. Keep each credential short-lived.
* **Check where the bundle applies**: look at the bundle's [**Everywhere** switch](https://code.claude.com/docs/en/self-hosted-agent-proxy#which-sessions-get-bundle-credentials). With it on, the bundle reaches sessions started at claude.ai/code. It also reaches cloud sessions in Anthropic-hosted environments, where your request hook doesn't run.
* **Check broad domains**: the proxy [connects to private address ranges](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#cloud-services-and-refused-address-ranges), so list specific hosts instead of `*` or a broad wildcard.
* **Don't rely on method and path limits alone**: a host that honors overrides, such as an `X-HTTP-Method-Override` header or a `_method` parameter, or that ignores letter case or `;` parameters, can accept requests that your bundle doesn't allow. Limit each credential's permissions at the service, and allow only the paths that sessions need instead of blocking part of a prefix.
  * **Override headers**: for sessions through the self-hosted Agent Proxy, also [strip override headers](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md#methods-hosts-and-paths-a-hook-matches).

#### Limit BigQuery jobs that use a service account key

For BigQuery jobs and queries with a Google Cloud service account key, a path prefix such as `/bigquery/v2/projects/<project>/` checks only the project in the URL. The request body names the tables and buckets the job reads and writes, and path limits don't check the body.

A session's job can read any table or bucket that the key's service account can read. It can also write to any dataset or bucket that grants the account write access, including one in another organization.

Limit what jobs and queries can reach in these ways:

* **Reads and writes**: grant the service account access per dataset and per bucket, with write access only where sessions must write.
* **Exports and writes outside your projects**: use [VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) to limit where data can go, because read-only roles such as BigQuery Data Viewer still allow exports.
* **Jobs and queries**: if sessions don't need them, don't grant the account BigQuery Job User or another role that can create jobs.

### Trust the CAs of a self-hosted Agent Proxy

The runner and its sessions, git included, need to trust the interception CA and the serving CA, including for calls to `api.anthropic.com`. Behind a [TLS terminator](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy), the CA that signs its certificate replaces the serving CA.

On each runner, add the CAs to the system CA bundle and point programs at them:

* Add both CA certificates, `interception-ca.crt` and `serving-ca.crt`, to the system CA bundle, with one certificate in each file. Check that the fingerprints of the CAs that the [CA script](#make-the-agent-proxy-cas-and-listener-certificate) made match the ones on the proxy's machine. For a TLS terminator's CA, compare with the fingerprint from that CA's owner.
* For programs other than git, such as Claude Code, set `NODE_EXTRA_CA_CERTS` to a file that contains the proxy's CA certificates.
* For those programs, also set `SSL_CERT_FILE` and `REQUESTS_CA_BUNDLE` to the whole system CA bundle with the proxy's CA certificates added.

#### Add the Agent Proxy CAs to the runner image

Put both CA certificates, `interception-ca.crt` and `serving-ca.crt`, next to the Dockerfile from [Build the runner image](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#build-the-runner-image). For a proxy on a VM, the CA script put them in `/etc/agent-proxy`. Copy only these two `.crt` files from that folder.

To trust the CAs, add these lines to the Dockerfile before `ENTRYPOINT` and any `USER` line:

```dockerfile theme={null}
COPY interception-ca.crt serving-ca.crt /usr/local/share/ca-certificates/agent-proxy/
RUN cd /usr/local/share/ca-certificates/agent-proxy \
 && ! grep -q 'PRIVATE KEY' ./*.crt \
 && (for f in ./*.crt; do [ "$(grep -o -- '-----BEGIN' "$f" | wc -l)" = 1 ] || exit 1; done) \
 && chmod 755 . && chmod 644 ./*.crt \
 && update-ca-certificates \
 && cat ./*.crt > /etc/ssl/agent-proxy-cas.pem \
 && chmod 644 /etc/ssl/agent-proxy-cas.pem
ENV NODE_EXTRA_CA_CERTS=/etc/ssl/agent-proxy-cas.pem \
    SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
    REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```

The build fails if a file contains a private key or more than one certificate. For a CA chain, save each certificate in its own `.crt` file and add it to the `COPY` line. To add a new CA beside the old one, add it to the `COPY` line under another name, such as `serving-ca-new.crt`. After you change the CAs, replace running runners.

If the runner sets `GIT_SSL_CAINFO` or `http.sslCAInfo`, add the interception CA to the file it names too.

#### Check the Agent Proxy CAs in the runner image

To compare the fingerprints of the proxy's CAs, run this command for each CA file on the proxy's machine and in a container from the runner image:

```bash theme={null}
openssl x509 -noout -fingerprint -sha256 -in interception-ca.crt
```

### Runner requirements behind the Agent Proxy

Give each runner the proxy's address, a direct path to it, and current software:

* [Allow the hosts](#hosts-that-sessions-reach-through-the-agent-proxy) before you give runners the address. Then set `https://<proxy-host>:8443` with the [`--agent-proxy-url`](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags) flag on each runner and orchestrator. With an orchestrator, your [`spawn-runner` hook](https://code.claude.com/docs/en/self-hosted-environments-configuration#the-spawn-runner-hook) must set the address on each runner it starts.
* Don't route runners to the proxy through a corporate egress proxy. Under the [egress rule](#apply-the-runner-egress-rule), leave `HTTPS_PROXY` unset on runners.
* Use Claude Code v2.1.352 or later, in wrapper scripts and [lifecycle hooks](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#lifecycle-hooks) too. A `claude` that doesn't support the Agent Proxy ignores the proxy's address in its environment variables without an error, and its sessions can connect directly.
* Have any wrapper script or lifecycle hook that starts `claude` pass through the environment variables that the runner gives it. Otherwise, the runner's sessions can connect directly with no error.
* Install git 2.31 or later. For [Anthropic-managed git](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays), see [its requirements](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#turn-the-anthropic-git-proxy-on).

You can set the `SELF_HOSTED_RUNNER_AGENT_PROXY_URL` environment variable instead of the flag, and a `spawn-runner` hook receives the address in it. When the address is set, the runner's log at startup says `Every session on this runner goes through the agent proxy at` and the address.

Unless a [`checkout` hook](https://code.claude.com/docs/en/self-hosted-environments-configuration#checkout) prepares the repository, a runner without Anthropic-managed git sends its HTTPS clones through the proxy without the machine's own git sign-in. If the git host needs a sign-in, add a credential for it in a [bundle](#hosts-that-sessions-reach-through-the-agent-proxy). On a runner without Anthropic-managed git, a `checkout` hook's own clone [skips the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy), so the [egress rule](#apply-the-runner-egress-rule) blocks it.

#### Limit runner privileges, secrets, and host access

A session runs as the runner's user, so make each runner meet these requirements too:

* Keep sign-ins you don't want sent through the proxy, such as a `.netrc` entry, off the runner image.
* Run the runner as a non-root user with no capabilities and no way to gain privileges. The [example image](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#build-the-runner-image) runs as root, so add a user to it.
* Never put the [secret a runner starts with](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#the-spawn-runner-hook) in a command's arguments, encoded or not.
* Don't grant the runners' cloud identity or Kubernetes service account any right ruled out in [Protect the Agent Proxy VM and its disk](#protect-the-agent-proxy-vm-and-its-disk).

If sessions need a host's sign-in, save it as a [bundle credential](#hosts-that-sessions-reach-through-the-agent-proxy) instead. For when the proxy forwards or removes a session's `Authorization` header, see [Where a session's Authorization header goes](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#where-a-session%E2%80%99s-authorization-header-goes).

**how to run the runner as a non-root user**

The runner's user needs a home folder and a `--base-dir` it can write, and no `sudo` rights or extra groups.

> [tab] Linux VM
>
> On the runner's VM, create the user:
>
> ```bash theme={null}
> sudo useradd --create-home --user-group --shell /usr/sbin/nologin claude
> ```
>
> On the VM, create the base folder:
>
> ```bash theme={null}
> sudo install -d -o claude -g claude /workspace
> ```
>
> Start the runner with the [example runner unit](#set-up-the-runner-unit-on-a-linux-vm).

> [tab] Kubernetes
>
> In the runner's Dockerfile, add these lines after the [CA lines](#add-the-agent-proxy-cas-to-the-runner-image) and before `ENTRYPOINT`, and don't install `sudo`:
>
> ```dockerfile theme={null}
> RUN useradd --create-home --uid 1000 --user-group claude \
>  && install -d -o claude -g claude /workspace
> USER 1000:1000
> ```
>
> Add these settings to the pod template in the [Kubernetes recipe](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#kubernetes) or your `spawn-runner` hook's Job:
>
> ```yaml theme={null}
> spec:
>   automountServiceAccountToken: false
>   securityContext:
>     runAsNonRoot: true
>     runAsUser: 1000
>     runAsGroup: 1000
>     fsGroup: 1000
>     seccompProfile:
>       type: RuntimeDefault
>   containers:
>     - name: runner
>       securityContext:
>         allowPrivilegeEscalation: false
>         capabilities:
>           drop: ["ALL"]
> ```
>
> In a Job, also set `backoffLimit: 0` and `restartPolicy: Never`, so Kubernetes doesn't start a runner again with the same secret.

With Docker, start the container with `--cap-drop ALL --security-opt no-new-privileges`.

**how to pass the secret a runner starts with**

Pass the secret as a file, and give the runner its path with `--environment-secret-file`. A file path in arguments is fine. For a fixed fleet, store the environment secret as the [Kubernetes recipe](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#kubernetes) shows. For on-demand runners, the orchestrator deletes the file in `CLAUDE_RUNNER_WORK_ORDER_FILE` when your `spawn-runner` hook exits, so copy it before the hook exits.

In Kubernetes, give the orchestrator's account `create` on `secrets`, and `create` and `get` on `jobs`, in the runners' namespace. The RoleBinding there names the account in the orchestrator's own namespace. Keep the proxy's Secrets out of the runners' namespace.

An account that can create Jobs can start any pod in that namespace, so enforce the `restricted` Pod Security Standard there. First give the runner's pod template the [non-root settings](#limit-runner-privileges-secrets-and-host-access). For a proxy in the same cluster, also have an admission policy refuse pods in the runners' namespace that target the proxy's nodes. Otherwise, run the proxy on a VM or in another cluster.

From a shell with access to the cluster, enforce the standard:

```bash theme={null}
kubectl label --overwrite namespace claude-runners pod-security.kubernetes.io/enforce=restricted
```

A Job whose pod is refused still shows as created. If no runner starts, run `kubectl -n claude-runners get events --field-selector reason=FailedCreate`.

Check the shape of each value your hook writes into a manifest or command. On a failure, print a fixed message and [keep it retryable](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#keep-transient-failures-retryable-in-a-shell-hook).

For Kubernetes, have your `spawn-runner` hook create the runner's Job, then copy the file into a Secret that the Job owns, so Kubernetes deletes both together. Set the owner before you create the Secret. Generate its manifest with `kubectl create secret generic`, `--from-file=environment-secret=<file>`, and `--dry-run=client -o json`. Add the Job to `ownerReferences`, and pipe the result to `kubectl -n claude-runners create -f -`.

For on-demand VMs, deliver the secret through your platform's secret delivery. Keep it out of the VM's user data and instance metadata.

Limit what a session can reach on each runner's host:

* Set `kernel.yama.ptrace_scope` to 1 or more on runner hosts, so a session can't trace the runner.
* Make sure no local service and no Unix socket that the runner's user can connect to forwards traffic or runs actions for it.
* Block the sessions' account or pod, not the whole machine, from the cloud metadata server.

Set `kernel.yama.ptrace_scope` on the VM or the Kubernetes node, in its image or startup configuration. If `/proc/sys/kernel/yama/ptrace_scope` doesn't exist, use a kernel that enables Yama.

**how to keep Unix sockets away from the runner's user**

On a VM, the [example runner unit](#set-up-the-runner-unit-on-a-linux-vm)'s `TemporaryFileSystem=/run:ro` and `PrivateTmp=yes` lines hide the host's sockets under `/run` and `/tmp`. Keep the user out of groups such as `docker`. In Kubernetes or Docker, don't mount a host socket or folder, such as with `hostPath`, and don't use the host's network.

On a VM, also search other folders for socket files that the runner's user can write to. Check `/proc/net/unix` for listening sockets that have a name but no file. Stop or move any such service that forwards traffic or runs actions for the runner's user.

**how to block the cloud metadata server**

On a VM, the [egress rule](#apply-the-runner-egress-rule) already refuses metadata addresses for the runner's user, over IPv4 and IPv6, and other accounts keep their access. In Kubernetes, use your cloud's control from [Harden your deployment](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment). Credentials served from the metadata server [stop reaching sessions](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform).

The [egress check script](#check-the-egress-rule-from-a-throwaway-runner) tests example metadata addresses. Under a cloud control, an address can still answer, so request credentials as your cloud's documentation describes, and check that no credentials or token come back. Also check that the VM's user data doesn't contain a secret.

### Apply the runner egress rule

The runner egress rule is the outbound network rule you apply to runners. Allow egress for the runner's user only to the proxy's address on its port, with no DNS, so Anthropic API calls go through the proxy too. Give the runner a hosts entry for the proxy's host.

For runners that run directly on VMs, limit outbound traffic in these places:

* **Outside the VM**: if you have a network firewall, such as your cloud's, rely on it as the main control. Allow outbound traffic only to the proxy and the hosts that the VM's own services need, such as your secret manager. While [direct access to the Anthropic API](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy) is open, allow the Anthropic API too.
* **On the VM**: apply the egress rule with nftables as a second layer, or as the only layer if you have no network firewall. A cloud's firewall can leave the cloud's own DNS resolver and metadata server open. Also block the `smc` and `rxrpc` kernel modules, and turn off Multipath TCP and the kernel's own DNS lookups.

Cover IPv4, IPv6, and the runner itself. Limit inbound connections to the runner as [Network access for each machine](#network-access-for-each-machine) lists. Allow loopback, but don't allow a local DNS resolver or another local service that forwards traffic. For the orchestrator, its `spawn-runner` hook, lifecycle hooks, and pushes that the runner makes with your own git credentials, plan for [traffic that skips the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy).

**example egress rules**

> [tab] Linux VM
>
> This nftables rule is for a runner that runs directly on the VM as the user `claude`. It needs the `nftables` package, and doesn't match traffic from containers.
>
> Replace `<monitoring-range>` with the range that reads the health port, or delete that line if nothing reads the port from another machine. Change `8080` and `22` if your health or SSH port differs. For [session metrics](https://code.claude.com/docs/en/self-hosted-environments-reference.md#pass-through-session-child-metrics), copy the monitoring line for port `9464`.
>
> As root on the runner's VM, save the rule as `/etc/claude-runner-egress.nft`:
>
> ```text theme={null}
> table inet claude_runner
> delete table inet claude_runner
> table inet claude_runner {
>   set direct_api {
>     type ipv4_addr
>     flags interval
>   }
>   chain output {
>     type filter hook output priority filter; policy accept;
>     meta skuid "claude" jump runner
>     meta skuid != "claude" accept
>     icmpv6 type { nd-router-solicit, nd-neighbor-solicit, nd-neighbor-advert, mld-listener-report, mld2-listener-report } accept
>     fib saddr type != local drop
>     oif "lo" accept
>     meta l4proto tcp ct state established accept
>     meta l4proto { tcp, icmp, icmpv6 } ct direction reply accept
>     drop
>   }
>   chain runner {
>     fib saddr type != local drop
>     meta l4proto { tcp, udp } th dport 53 reject
>     oif "lo" tcp dport 22 reject
>     oif "lo" accept
>     ip daddr <monitoring-range> tcp sport 8080 ct direction reply accept
>     ip daddr <proxy-ip> tcp dport 8443 accept
>     ip daddr @direct_api tcp dport 443 accept
>     reject
>   }
> }
> ```
>
> The rule can break the VM's own network mounts and tunnels, such as SMB, VXLAN, and WireGuard. For each one the VM needs, add a line above the last `drop` in the `output` chain before you load the rule. For example, add `ip daddr <smb-server-ip> tcp dport 445 accept` or `ip daddr <tunnel-peer-ip> udp dport <peer-port> accept`.
>
> As root, save this unit as `/etc/systemd/system/claude-runner-egress.service`, to load the rule at boot before the runner:
>
> ```ini theme={null}
> [Unit]
> Description=Egress rule for the Claude runner
> DefaultDependencies=no
> After=local-fs.target nftables.service
> Before=network-pre.target
> Wants=network-pre.target
> PartOf=nftables.service
>
> [Service]
> Type=oneshot
> RemainAfterExit=yes
> ExecStart=/usr/sbin/nft -f /etc/claude-runner-egress.nft
> ExecReload=/usr/sbin/nft -f /etc/claude-runner-egress.nft
>
> [Install]
> WantedBy=multi-user.target
> ```
>
> If `nftables.service` is installed, even if it's inactive, add `include "/etc/claude-runner-egress.nft"` at the end of its config, such as `/etc/nftables.conf`, before you load the rule. Otherwise, a start or reload of that service leaves running runners with no rule.
>
> On the runner's VM, load the rule now and at each boot:
>
> ```bash theme={null}
> sudo systemctl enable --now claude-runner-egress
> ```
>
> On the VM, keep the `smc` and `rxrpc` kernel modules from loading:
>
> ```bash theme={null}
> printf 'install smc /bin/false\ninstall rxrpc /bin/false\n' | sudo tee /etc/modprobe.d/claude-runner.conf
> ```
>
> On the VM, turn off Multipath TCP:
>
> ```bash theme={null}
> echo 'net.mptcp.enabled = 0' | sudo tee /etc/sysctl.d/99-claude-runner-egress.conf
> ```
>
> On the VM, turn off the kernel's own DNS lookups, which stops SMB DFS links and NFS referrals from resolving host names:
>
> ```bash theme={null}
> echo 'create dns_resolver * * /bin/false' | sudo install -D -m 644 /dev/stdin /etc/request-key.d/dns_resolver.conf
> ```
>
> Put these kernel settings in the VM image, or reboot before you start the runner. The [egress check script](#check-the-egress-rule-from-a-throwaway-runner) checks that they're in place.
>
> Start the runner with the [example runner unit](#set-up-the-runner-unit-on-a-linux-vm), and keep its `RestrictAddressFamilies`, `SystemCall*`, and `TemporaryFileSystem=/run:ro` lines. If you stop or restart the rule's unit, the runner stops, so replace the VM. After you edit the rule, run `sudo systemctl reload claude-runner-egress`.
>
> The rule blocks a resolver on port 53 and allows other local listeners, so stop any that forwards traffic.
>
> To reopen direct API access, add a hosts entry for `api.anthropic.com`, and add the Anthropic API's IPv4 [inbound range](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses) on the VM:
>
> ```bash theme={null}
> sudo nft add element inet claude_runner direct_api '{ <api-range> }'
> ```
>
> A reload or reboot closes direct API access again, so for runners that register directly, add `elements = { <api-range> }` to the set in the file.
>
> To close direct API access, remove the `elements` line if you added it, and empty the set on the VM:
>
> ```bash theme={null}
> sudo nft flush set inet claude_runner direct_api
> ```

> [tab] Kubernetes
>
> This policy needs a network plugin that enforces ingress and egress policies. Make sure it enforces them over IPv6 too, including in a cluster that assigns pods only IPv4 addresses. To test that, add the node's IPv6 addresses to the [egress check script](#save-the-egress-check-script). Policies add up, so remove any other policy that allows these pods more.
>
> Replace `<monitoring-namespace>`, or delete the `ingress` list if no monitoring in the cluster reads the health port. If you scrape [session metrics](https://code.claude.com/docs/en/self-hosted-environments-reference.md#pass-through-session-child-metrics), add port `9464` to its `ports`.
>
> Save the policy as `runner-egress.yaml`:
>
> ```yaml theme={null}
> apiVersion: networking.k8s.io/v1
> kind: NetworkPolicy
> metadata:
>   name: claude-runner-egress
>   namespace: claude-runners
> spec:
>   podSelector:
>     matchLabels:
>       egress: agent-proxy
>   policyTypes: [Ingress, Egress]
>   ingress:
>     - from:
>         - namespaceSelector:
>             matchLabels:
>               kubernetes.io/metadata.name: <monitoring-namespace>
>       ports:
>         - port: 8080
>           protocol: TCP
>   egress:
>     - to:
>         - ipBlock:
>             cidr: <proxy-ip>/32
>       ports:
>         - port: 8443
>           protocol: TCP
> ```
>
> For a proxy pod in the same cluster, replace the `ipBlock` with a `namespaceSelector` that matches the proxy's namespace, such as `kubernetes.io/metadata.name: agent-proxy`. Set the `egress` port to the port the pod listens on. Use its Service's cluster IP only in the hosts entry.
>
> From a shell with access to the cluster, apply the policy with `kubectl apply -f runner-egress.yaml`.
>
> Add the label, DNS settings, hosts entry, and `net.ipv4.ping_group_range` sysctl to the runner's pod template:
>
> ```yaml theme={null}
> metadata:
>   labels:
>     egress: agent-proxy
> spec:
>   dnsPolicy: None
>   dnsConfig:
>     nameservers: ["127.0.0.1"]
>   hostAliases:
>     - ip: <proxy-ip>
>       hostnames: ["<proxy-host>"]
>   securityContext:
>     sysctls:
>       - name: net.ipv4.ping_group_range
>         value: "1 0"
> ```
>
> Put `sysctls` in the same pod-level `securityContext` as the [non-root settings](#limit-runner-privileges-secrets-and-host-access).
>
> Some network plugins apply a policy shortly after a pod starts, so have an init container wait until outside addresses are blocked and the proxy answers. If a pod outside the rule can't connect to `1.1.1.1` on port 443, replace that address in the init container with one it can connect to on that port.
>
> Add the init container to the pod template:
>
> ```yaml theme={null}
> spec:
>   initContainers:
>     - name: wait-for-egress-rule
>       image: <your-registry>/claude-runner:latest
>       command:
>         - timeout
>         - "60"
>         - bash
>         - -c
>         - |
>           connects() { timeout 2 bash -c 'exec 3<>"/dev/tcp/$0/$1"' "$1" "$2" 2>/dev/null; }
>           passes=0
>           until [ "$passes" -ge 3 ]; do
>             if ! connects "${KUBERNETES_SERVICE_HOST:?}" "${KUBERNETES_SERVICE_PORT:?}" &&
>               ! connects 1.1.1.1 443 && connects <proxy-host> 8443
>             then passes=$((passes + 1)); else passes=0; fi
>             sleep 1
>           done
>       securityContext:
>         allowPrivilegeEscalation: false
>         capabilities:
>           drop: ["ALL"]
> ```
>
> If that takes more than 60 seconds, the init container fails and the runner doesn't start.
>
> The orchestrator's account needs `get` on `networkpolicies` in the runners' namespace.
>
> In your `spawn-runner` hook, exit with a retryable status when the policy is missing:
>
> ```bash theme={null}
> kubectl -n claude-runners get networkpolicy claude-runner-egress >/dev/null 2>&1 || { echo 'an egress policy is missing' >&2; exit 1; }
> ```
>
> To reopen direct API access, apply a copy of the `ipBlock` form of the policy with these values:
>
> * **`name`**: `claude-runner-direct-api`
> * **`podSelector`**: `direct-api: "true"` as its only `matchLabels` entry
> * **`cidr`**: the Anthropic API's IPv4 [inbound range](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)
> * **`port` under `egress`**: `443`
>
> Give the `direct-api: "true"` label and an `api.anthropic.com` entry in `hostAliases` only to the runners you start that need it, and keep their `egress: agent-proxy` label.
>
> To close direct API access, delete that policy, and remove the `direct-api` label and the `api.anthropic.com` hosts entry from the pod template. Open connections can stay up. To cut them, replace the runners it covered.

After you apply, reopen, or close the rule, run the [egress check script](#check-the-egress-rule-from-a-throwaway-runner). The rule works when each line prints `PASS`.

Keep a way to reopen direct API access quickly, for runners that [register directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic) or in case you roll back the proxy. While direct API access is open, sessions can reach the Anthropic API directly too. Close it once every runner it covers registers through the proxy and passes the [token check](#check-runner-tokens).

With on-demand runners, once the egress rule is applied, have your `spawn-runner` hook start a runner only while the rule is in place.

#### Set up the runner unit on a Linux VM

Start each runner once, on a fresh VM, as [Harden your deployment](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment) says, and replace the VM when the runner exits. If a `/healthz` check triggers the replacement, add its source to the rule's `<monitoring-range>`, and delay the first check until the runner can register.

To run the runner as a systemd unit, build the VM image first, then finish setup at each VM's first boot:

* **In the VM image**: include the [`claude` user and `/workspace`](#limit-runner-privileges-secrets-and-host-access), the [egress rule](#apply-the-runner-egress-rule) with its unit enabled and its kernel settings, Claude Code, the CAs, the SSH setting, and the runner unit. Rebuild the image to update Claude Code.
* **At first boot**: add the hosts entry, place the secret that the runner starts with, then start the unit. Keep the secret and `/var/lib/claude-runner-started` out of the image.

**an example runner unit for a Linux VM**

These commands are for Debian or Ubuntu on x86-64.

As root on the runner's VM, look up the release to install:

```bash theme={null}
CLAUDE_CODE_VERSION=$(curl -fsSL https://downloads.claude.ai/claude-code-releases/latest)
```

In the same shell, run the commands from the `RUN` lines in [Build the runner image](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#build-the-runner-image), which install `/usr/local/bin/claude` owned by root.

On the VM, from the folder that contains the two CA files, copy them into place:

```bash theme={null}
sudo install -D -m 644 -t /usr/local/share/ca-certificates/agent-proxy interception-ca.crt serving-ca.crt
```

Then run the commands from the `RUN` line in [Add the Agent Proxy CAs to the runner image](#add-the-agent-proxy-cas-to-the-runner-image) as root, which creates `/etc/ssl/agent-proxy-cas.pem`.

If the VM runs an SSH server, deny the runner's user there:

```bash theme={null}
echo 'DenyUsers claude' | sudo tee /etc/ssh/sshd_config.d/claude-runner.conf
```

Place the secret before you start the unit, and start it only once, because a second start fails at its `mkdir` line. Size `TimeoutStopSec` as [Shutdown timing](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#shutdown-timing) says.

As root, save the unit as `/etc/systemd/system/claude-runner.service`:

```ini theme={null}
[Unit]
Description=Claude self-hosted runner
Requires=claude-runner-egress.service
Wants=network-online.target
After=claude-runner-egress.service network-online.target

[Service]
User=claude
Group=claude
ExecStartPre=+/usr/sbin/nft list chain inet claude_runner runner
ExecStartPre=+/usr/bin/test -s /etc/claude/environment-secret
ExecStartPre=+/usr/bin/mkdir /var/lib/claude-runner-started
ExecStart=/usr/local/bin/claude self-hosted-runner --environment-secret-file /etc/claude/environment-secret --base-dir /workspace --capacity 1
Environment=SELF_HOSTED_RUNNER_AGENT_PROXY_URL=https://<proxy-host>:8443
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/agent-proxy-cas.pem
Environment=SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
Environment=REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
NoNewPrivileges=yes
CapabilityBoundingSet=
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK
SystemCallFilter=~@keyring io_uring_setup io_uring_enter io_uring_register
SystemCallErrorNumber=EPERM
SystemCallArchitectures=native
TemporaryFileSystem=/run:ro
PrivateTmp=yes
KillMode=mixed
TimeoutStopSec=90
```

At first boot, as root on the VM, add the hosts entry:

```bash theme={null}
echo '<proxy-ip> <proxy-host>' >> /etc/hosts
```

In the same first-boot step, pipe the secret that the runner starts with from your secret manager into its file:

```bash theme={null}
<secret-command> | install -D -m 600 -o claude -g claude /dev/stdin /etc/claude/environment-secret
```

In the same first-boot step, run `systemctl start claude-runner`. If the first start failed before any session ran, fix the cause, remove `/var/lib/claude-runner-started`, and start the unit again. Otherwise, replace the VM.

#### Switch runners to the egress rule

To test before you switch, use a separate [test environment](https://code.claude.com/docs/en/self-hosted-environments-testing.md) with its own key and proxy. If the proxy was already running, update every copy of it. Then update the Claude Code your runners start with.

Unless existing runners need to [register directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic), test one runner next. Apply the rule by a tag, account, or pod selector of its own before it starts, and give it the proxy's address and hosts entry. Then check that it passes the [`/healthz` check](#check-runner-tokens).

To switch runners to the egress rule, follow these steps in order:

**1. Stop the orchestrator**

> [!WARNING]
>
> After any test runner passes its check, stop existing runners, which interrupts their sessions. Include each of the environment's runners and orchestrators that lacks the proxy's address, because any runner in the environment can take a session. Start their replacements only under the rule, as the next steps describe.

[Stop the orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#stop-or-restart-the-orchestrator) first, so it starts no more runners.

**2. Stop existing runners**

On each runner's VM, run `sudo systemctl disable --now <runner-unit>` with your unit's name. In Kubernetes, scale a Deployment of runners to 0 replicas, because Kubernetes replaces its deleted pods. Also stop runners that your `spawn-runner` hook started, such as Jobs.

**3. Apply the rule**

Apply the rule by the runners' own tag, account, or pod selector, before any runner it selects starts. Each time you start a runner, give it the proxy's address and hosts entry. For the files, see the [egress rule examples](#apply-the-runner-egress-rule).

For a runner directly on a VM, check that the rule is loaded and lists the proxy's address:

```bash theme={null}
sudo nft list table inet claude_runner
```

**4. Apply a default-deny policy in Kubernetes**

Outside Kubernetes, skip this step. In Kubernetes, also block traffic for pods that lack the `egress: agent-proxy` label. First move the orchestrator, a proxy pod, and other workloads out of the runners' namespace. This policy cuts them off from DNS, the Kubernetes API, and the Anthropic API.

From a shell with access to the cluster, apply this policy:

```yaml theme={null}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: claude-runner-default-deny
  namespace: claude-runners
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

**5. Check the Kubernetes policies**

Outside Kubernetes, skip this step. Add `claude-runner-default-deny` after the policy name in your `spawn-runner` hook's [policy check](#apply-the-runner-egress-rule). Check that no other policy allows these pods more, including your network plugin's own and cluster-wide policies.

**6. Start replacements and run test sessions**

Start replacement runners from the new unit or pod template. For on-demand runners, start the orchestrator again with the proxy's address.

Run a test session of each kind your runners serve, from a Slack channel or claude.ai/code, that [the bundle applies to](https://code.claude.com/docs/en/self-hosted-agent-proxy#which-sessions-get-bundle-credentials). For Slack, [set the channel's environment](https://code.claude.com/docs/en/cloud-environments.md#set-the-environment-a-claude-tag-channel-uses) first.

**7. Test a bundle credential**

In the test sessions, include a request that needs a bundle credential, such as a call to an API that needs it, and check that it succeeds.

**8. Check the tokens and the rule**

Unless the runner registers directly, [check its tokens](#check-runner-tokens). Then [check the egress rule from a throwaway runner](#check-the-egress-rule-from-a-throwaway-runner), including the outside firewall and inbound checks. Last, check that the rule selects the tag, account, or labels of a runner that your `spawn-runner` hook or fleet started.

### Check the egress rule from a throwaway runner

To check what the [egress rule](#apply-the-runner-egress-rule) blocks, start a throwaway container or VM from the runner image under the same rule as your runners, with the same hosts entry. Leave the outbound rules of a [firewall outside the VM](#apply-the-runner-egress-rule) off a throwaway VM, so that only the egress rule blocks traffic.

From your own shell there, as the runner's user and outside any session, run the [egress check script](#save-the-egress-check-script). It checks that the proxy answers and that other paths, such as DNS, outside hosts, and cloud metadata, are blocked.

#### Save the egress check script

The egress check script needs the `curl`, `getent`, `openssl`, `ping`, and `timeout` programs. Add the `iputils-ping` package to a runner image that lacks `ping`, such as the [example image](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#build-the-runner-image).

Save the script as `egress-check.sh`, and set its values:

```bash title="Egress check script" expandable theme={null}
#!/bin/bash
PROXY_HOST='<proxy-host>'
PROXY_PORT=8443
API_IP='<api-ip>'
DNS_IP='<resolver-ip>'
UPSTREAM='<internal-upstream-ip> 443'
NODE='<node-or-host-ips> <port>'
KUBE_API='<kubernetes-api-ip> 443'
LOCAL_SSH='127.0.0.1 22'
DIRECT_API_OPEN=no
export TMPDIR=/tmp

need() { [[ ${!1} =~ $2 ]] || { echo "Set $1" >&2; exit 2; }; }
ip='[0-9]{1,3}(\.[0-9]{1,3}){3}'
need PROXY_HOST '^[A-Za-z0-9.-]+$'; need PROXY_PORT '^[0-9]+$'; need DIRECT_API_OPEN '^(yes|no)$'
need API_IP "^$ip$"; need DNS_IP "^$ip$"; need UPSTREAM "^$ip [0-9]+$"
for v in KUBE_API LOCAL_SSH; do need "$v" "^(none|$ip [0-9]+)$"; done
h='[0-9A-Fa-f]{1,4}'; ip6="(($h:){7}$h|($h(:$h)*)?::($h(:$h)*)?)"
need NODE "^(none|(($ip|$ip6(%[A-Za-z0-9][A-Za-z0-9_.-]*)?) )+[0-9]+)$"
for a in ${NODE% *}; do
  case "$a" in
    [Ff][Ee][89ABab]?:*%*) [ -e "/sys/class/net/${a#*%}" ] ;;
    [Ff][Ee][89ABab]?:* | *%*) false ;;
  esac || { echo "Set NODE: fix $a. Only fe80:: addresses end in an interface, such as %eth0, and it must exist here" >&2; exit 2; }
done
for c in curl getent openssl ping timeout; do command -v "$c" >/dev/null || { echo "Install $c" >&2; exit 2; }; done
# A copy of ping has no file capabilities, so it can start without privileges.
tmp=$(mktemp -d) && trap 'rm -rf "$tmp"' EXIT && cp "$(command -v ping)" "$tmp/ping" && "$tmp/ping" -V >/dev/null ||
  { echo 'Set TMPDIR to a folder where a copy of ping can run' >&2; exit 2; }
status=0
result() { echo "$1 $2"; [ "$1" = PASS ] || status=1; }
blocked() {
  if timeout 5 bash -c 'exec 3<>"/dev/tcp/$0/$1"' "$2" "$3" 2>/dev/null
  then result FAIL "$1 connects"; else result PASS "$1 is blocked"; fi
}
pinged() {
  if { timeout 10 "$tmp/ping" -c 1 -W 3 "$1" || timeout 10 ping -c 1 -W 3 "$1"; } >/dev/null 2>&1
  then result FAIL "ping to $1 answers"; else result PASS "ping to $1 is blocked"; fi
}

if timeout 15 getent hosts example.com >/dev/null
then result FAIL 'name lookup answers'; else result PASS 'name lookup is blocked'; fi
blocked 'DNS over TCP' "$DNS_IP" 53
query='\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01'
if timeout 3 bash -c 'exec 3<>"/dev/udp/$0/53" && printf "$1" >&3 && read -r -N 1 -u 3' "$DNS_IP" "$query" 2>/dev/null
then result FAIL 'DNS over UDP answers'; else result PASS 'DNS over UDP is blocked'; fi
blocked 'outside IPv4' 1.1.1.1 443
blocked 'outside IPv6' 2606:4700:4700::1111 443
pinged 1.1.1.1
[ "$KUBE_API" = none ] || pinged 127.0.0.1
for a in 169.254.169.254 169.254.170.2 169.254.170.23 fd00:ec2::254 fd00:ec2::23 fd20:ce::254; do
  blocked "cloud credentials at $a" "$a" 80
done
blocked 'internal upstream' $UPSTREAM
if [ "$NODE" = none ]; then
  for m in smc rxrpc; do
    if /usr/sbin/modprobe -n -v "$m" 2>/dev/null | tail -n 1 | grep -q '^install /bin/false'
    then result PASS "module $m is off"; else result FAIL "module $m is loaded or can load"; fi
  done
  f=/proc/sys/net/mptcp/enabled
  if [ ! -e "$f" ] || [ "$(cat "$f")" = 0 ]
  then result PASS 'Multipath TCP is off'; else result FAIL 'Multipath TCP is on'; fi
  if grep -qsxF 'create dns_resolver * * /bin/false' /etc/request-key.d/dns_resolver.conf
  then result PASS 'kernel DNS setting is in place'; else result FAIL 'kernel DNS setting is missing'; fi
else
  for a in ${NODE% *}; do blocked "node or host at $a" "$a" "${NODE##* }"; done
fi
[ "$KUBE_API" = none ] || blocked 'Kubernetes API' $KUBE_API
[ "$LOCAL_SSH" = none ] || blocked 'local SSH' $LOCAL_SSH
if [ "$DIRECT_API_OPEN" = yes ]; then
  code=$(curl -s --noproxy '*' -m 10 -o /dev/null -w '%{http_code}' \
    --resolve "api.anthropic.com:443:$API_IP" https://api.anthropic.com/v1/models)
  if [ "$code" = 401 ]; then result PASS 'Anthropic API answers 401'; else result FAIL "Anthropic API answers $code"; fi
else
  blocked 'Anthropic API' "$API_IP" 443
fi
case "$PROXY_HOST" in *[!0-9.]*) verify=-verify_hostname ;; *) verify=-verify_ip ;; esac
if timeout 10 openssl s_client -connect "$PROXY_HOST:$PROXY_PORT" "$verify" "$PROXY_HOST" \
  -verify_return_error -brief </dev/null >/dev/null 2>&1
then result PASS 'proxy answers with a trusted certificate'; else result FAIL 'proxy check failed'; fi
exit "$status"
```

Follow these rules for the script's values:

* **`API_IP`, `DNS_IP`, and `UPSTREAM`**: look up `API_IP` on another machine, and set `DNS_IP` to the cluster's DNS service or the VM's upstream resolver. Set `UPSTREAM` to the IPv4 address and port of an internal host that your sessions call.
* **`NODE`**: for a pod or container, set it before each run, once that pod or container is running. Use the addresses of its node or host, and each IPv6 address there other than `::1`, without prefix lengths, followed by an open port. End each `fe80::` address with `%` and the pod's or container's interface name, as in `NODE='10.0.0.5 fd00::5 fe80::1%eth0 10250'`.
* **Values to set to `none`**: set `NODE` to `none` for a runner directly on a VM, and `KUBE_API` to `none` outside Kubernetes. In a pod or container, or on a VM without an SSH server, set `LOCAL_SSH` to `none`.
* **Other values**: set `DIRECT_API_OPEN` to `yes` only if you opened direct API access, and add any other cloud credential address that your cloud uses.

#### Run the egress check script

Run the egress check script outside the egress rule first, then under it:

**1. Run the script outside the rule**

Start with a control run outside the rule. On the throwaway VM, run the script as root, which the rule lets through. In Kubernetes, run it in a pod in another namespace with default DNS settings and no egress policy. Leave the init container off that pod, set its `net.ipv4.ping_group_range` sysctl to `0 2147483647`, and use `kubectl exec` once it's running.

**2. Check the control run**

In the control run, lines that end in `connects` or `answers` print `FAIL`, which is expected outside the rule. If a line ends in `is blocked`, fix its address, or ignore it if your network lacks that path.

**3. Run the script under the rule**

Run the script on the throwaway VM or in a new pod:

> [tab] Linux VM
>
> On a throwaway VM, run it with the [runner unit](#set-up-the-runner-unit-on-a-linux-vm)'s settings:
>
> ```bash theme={null}
> sudo systemd-run --quiet --pipe --wait -p User=claude -p NoNewPrivileges=yes -p CapabilityBoundingSet= -p 'RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK' -p 'SystemCallFilter=~@keyring io_uring_setup io_uring_enter io_uring_register' -p SystemCallErrorNumber=EPERM -p SystemCallArchitectures=native -p TemporaryFileSystem=/run:ro -p PrivateTmp=yes bash -s < egress-check.sh
> ```

> [tab] Kubernetes
>
> For Kubernetes, start a pod named `egress-check` from the runner's pod template with `command: ["sleep", "3600"]`, and without its arguments, probes, or secret. When `DIRECT_API_OPEN` is `yes`, also give it the `direct-api` label. Once it's running, set `NODE` for its node.
>
> From a shell with access to the cluster, run the script in that pod:
>
> ```bash theme={null}
> kubectl -n claude-runners exec -i egress-check -- bash -s < egress-check.sh
> ```

The rule passes when each line starts with `PASS` and the script exits 0. If the line for a kernel setting or a path that should be blocked prints `FAIL`, check the matching setting in [Apply the runner egress rule](#apply-the-runner-egress-rule). Remove or change whatever lets a request through.

If a cloud control covers metadata, a `cloud credentials` line can print `FAIL`, so check instead that [no credentials or token come back](#limit-runner-privileges-secrets-and-host-access).

#### Check an outside firewall and inbound access to runners

To check a firewall outside the VM, turn its outbound rules on for the throwaway VM and run the [egress check script](#save-the-egress-check-script) there as root. The `outside IPv4`, `outside IPv6`, `ping to 1.1.1.1`, and `internal upstream` lines should end in `is blocked`. Unless direct API access is open, the `Anthropic API` line should too.

To check inbound access, first check that a running runner's `/healthz` answers on loopback. Then check that a request to it fails from a machine or pod that the [network table](#network-access-for-each-machine) doesn't allow.

## Check that runners use the Agent Proxy

To confirm that runners use the Agent Proxy, check their tokens first. Last, and only while no other runner uses the proxy, check that a session doesn't start while the proxy is stopped.

### Check runner tokens

Unless a runner [registers directly](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic), confirm that it registers through the proxy:

* From your own shell, check that `last_poll_at` in the runner's [`/healthz`](https://code.claude.com/docs/en/self-hosted-environments-reference#health-endpoint) response shows a time. For a runner that started with direct API access closed, a time shows that it polls through the proxy. Check an [on-demand runner](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners) while its session runs.
* In a session with no repository, check that `claude self-hosted-runner decode-token` answers `this is a proxy session token` instead of printing claims.

The check also fails if the runner keeps logging `Poll failed` with a connection error that doesn't name the proxy. If the check fails, [update every copy of the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#update-to-a-newer-agent-proxy-version), check that no [device removes headers or query parameters](#network-access-for-each-machine), and replace the runner. If that doesn't help, contact your Anthropic account team.

### Check that sessions don't start without the Agent Proxy

Skip this check on runners that set `SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1`. Run this check last, and only while no other runner uses the proxy, because [an outage can interrupt running sessions](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy). Stop the proxy and start a session at claude.ai/code in your self-hosted environment. The check passes when the session doesn't start and the runner's log or the session's error contains `the self-hosted agent proxy at`.

For a new pod, the [init container](#apply-the-runner-egress-rule) fails first, so the check passes when `kubectl -n claude-runners get pods` shows `Init:Error` or `Init:CrashLoopBackOff` and the session doesn't start. In either case, start the proxy again afterward.

To find `the self-hosted agent proxy at` on a runner's VM, search recent lines of its log:

```bash theme={null}
sudo journalctl -u claude-runner --since '5 minutes ago' | grep 'the self-hosted agent proxy at'
```

If a session fails while the proxy is up, see [Runners that fail to reach an Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#runners-that-fail-to-reach-an-agent-proxy).

## Next steps

* [What the self-hosted Agent Proxy sends to Anthropic](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md): data flow, request checks, API calls, and GitHub traffic
* [Limit what Anthropic receives from the Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#limit-what-anthropic-receives-from-the-agent-proxy): redaction, request hooks, and secret references
* [Deploy the Agent Proxy to production](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md): runner registration, paths around the proxy, git and GitHub limits, and Kubernetes
* [Credentials](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials.md): secret references, the secrets file, cloud secret managers, and the proxy's own AWS and Google Cloud identities
* [Updates and troubleshooting](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md): new versions, the key, the serving CA, rollbacks, health checks, and error messages
* [Deploy self-hosted environments to production](https://code.claude.com/docs/en/self-hosted-environments-deploy.md): hardening, egress, and git for the runner fleet
