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

# Credentials for the self-hosted Agent Proxy

> Keep credential values on the self-hosted Agent Proxy's side with secret references, and give the proxy its own AWS or Google Cloud identity.

Set up secret references and the secrets file for the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy), and choose where the proxy reads each value. To give the proxy its own AWS or Google Cloud identity, see [Cloud identity for the self-hosted Agent Proxy](#cloud-identity-for-the-self-hosted-agent-proxy).

## Secret references

A secret reference is an optional way to keep a credential's value on the proxy's side rather than in claude.ai. The credential in claude.ai contains only `secret:<id>`, where the id names an entry in the proxy's secrets file. The proxy reads the value from the [source that the entry names](#value-sources-for-a-secrets-file-entry). It adds the value only to requests to that entry's `allowed_hosts`, and refuses any other request that needs it.

On a VM, write each `file:` value on the proxy's machine in your own terminal. You can also keep a value in a [cloud secret manager](#values-from-a-cloud-secret-manager) that the proxy reads.

In Kubernetes, `file:` and `env:` values come from Secrets:

* **A `file:` value**: from a Secret mounted read-only as a whole volume, because a `subPath` mount doesn't update
* **An `env:` value**: from `secretKeyRef`

To keep a Secret current, use your own sync in place of the [root script for other secret managers](#other-secret-managers-through-a-root-script).

## Use a secret reference

To keep a credential's value on the proxy's side, store it there and add an entry for it to the [secrets file](#secrets-file-entries). Then enter the entry's id on claude.ai in place of the value.

### When the form offers secret references

To save a secret reference on claude.ai, you need the **Use secret references from your self-hosted agent proxy** checkbox on the [custom connector form](https://claude.com/docs/claude-tag/admins/connections/custom).

The form shows the checkbox under these conditions:

* You have permission to manage your whole organization. This is wider than the permission that [saving a reference](#where-a-secret-reference-works) needs.
* You're adding a credential to a [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle), or replacing a bundle credential's secret.
* One of your organization's self-hosted environments has an [Agent Proxy key](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key) that isn't revoked or expired.

> [!WARNING]
>
> If you don't see the checkbox, don't type `secret:<id>` into the value field. Text typed there is saved as the secret itself. Check that an Agent Proxy key exists, and ask someone with permission to manage your whole organization to save the credential.

### Set up an example secret reference

These steps send a bearer token to `api.example.com` from an entry with the id `example-api-token`. The stored value is the whole header value, so the commands write `Bearer ` before the token. For other credential types, see [what each secret value contains](#what-each-secret-value-holds).

In the Kubernetes commands, replace `<context>` and `<namespace>` with the proxy's cluster context and namespace.

To set up the reference, follow these steps:

**1. Save the token script on a VM**

In Kubernetes, skip this step.

On the proxy's VM, save this script as `/usr/local/sbin/save-agent-proxy-secret`, owned by root at mode 755:

```bash theme={null}
#!/bin/bash
set -eu
umask 077
DIR=/etc/agent-proxy/secrets
[ -t 0 ] || { echo 'Run this in a terminal' >&2; exit 1; }
install -d -m 755 "$DIR"
read -rs -p 'Token: ' TOKEN
echo
[ -n "$TOKEN" ] || { echo 'No token entered' >&2; exit 1; }
TMP=$(mktemp -p "$DIR")
trap 'rm -f "$TMP"' EXIT
printf 'Bearer %s' "$TOKEN" > "$TMP"
chown agent-proxy:agent-proxy "$TMP"
mv "$TMP" "$DIR/example-api-token"
echo Saved
```

The script replaces the file in one step, so the proxy reads only a whole value.

**2. Store the token on the proxy's side**

Enter the token only when the script or command waits for it, in your own terminal.

> [tab] Linux VM
>
> If `sudo -l` lists `log_input`, `log_ttyin`, or `LOG_INPUT`, `sudo` can record the token. In that case, sign in as root without `sudo`, and run the script without it.
>
> On the proxy's VM, run the script, paste the token, and check that it prints `Saved`:
>
> ```bash theme={null}
> sudo /usr/local/sbin/save-agent-proxy-secret
> ```

> [tab] Kubernetes
>
> In your own Bash terminal, create a Secret that contains the value alone, and paste the token when the command waits:
>
> ```bash theme={null}
> read -rs TOKEN && [ -n "$TOKEN" ] && printf 'Bearer %s' "$TOKEN" | kubectl --context '<context>' -n '<namespace>' create secret generic example-api-token --from-file=example-api-token=/dev/stdin; unset TOKEN
> ```
>
> The command prints `secret/example-api-token created`.

**3. Write the secrets file**

Save the entry as `secrets.yaml`. The entry names where the value is and the host it may go to.

> [tab] Linux VM
>
> The entry names the file that the script wrote:
>
> ```yaml theme={null}
> example-api-token:
>   material: file:/etc/agent-proxy/secrets/example-api-token
>   allowed_hosts: [api.example.com]
> ```
>
> On the proxy's VM, install the file so that the proxy's account can read it but not change it:
>
> ```bash theme={null}
> sudo install -m 640 -o root -g agent-proxy secrets.yaml /etc/agent-proxy/secrets.yaml
> ```

> [tab] Kubernetes
>
> The entry names the path where the pod mounts the Secret:
>
> ```yaml theme={null}
> example-api-token:
>   material: file:/etc/agent-proxy-secrets/example-api-token
>   allowed_hosts: [api.example.com]
> ```
>
> From the folder that contains the file, put it in a ConfigMap:
>
> ```bash theme={null}
> kubectl --context '<context>' -n '<namespace>' create configmap agent-proxy-secrets-file --from-file=secrets.yaml
> ```

**4. Point the proxy at the file and restart it**

If the file doesn't parse, the proxy doesn't start, and a [long outage](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy) can end running runners. Right after the restart, check that the proxy started.

> [tab] Linux VM
>
> On the proxy's VM, open a drop-in file for the proxy's unit, its systemd service file:
>
> ```bash theme={null}
> sudo systemctl edit agent-proxy
> ```
>
> Add these lines and save:
>
> ```ini theme={null}
> [Service]
> Environment=SELF_HOSTED_AGENT_PROXY_SECRETS_FILE=/etc/agent-proxy/secrets.yaml
> ```
>
> On the proxy's VM, restart the proxy:
>
> ```bash theme={null}
> sudo systemctl restart agent-proxy
> ```

> [tab] Kubernetes
>
> If the pod already sets `fsGroup`, keep it. Otherwise, use a group that only the proxy's user is in.
>
> Add these settings to the proxy's pod spec under your container's name, and roll out the changed pod spec:
>
> ```yaml theme={null}
> spec:
>   securityContext:
>     fsGroup: <proxy-group-id>
>   containers:
>     - name: agent-proxy
>       env:
>         - name: SELF_HOSTED_AGENT_PROXY_SECRETS_FILE
>           value: /etc/agent-proxy-config/secrets.yaml
>       volumeMounts:
>         - name: secrets-file
>           mountPath: /etc/agent-proxy-config
>           readOnly: true
>         - name: secret-values
>           mountPath: /etc/agent-proxy-secrets
>           readOnly: true
>   volumes:
>     - name: secrets-file
>       configMap:
>         name: agent-proxy-secrets-file
>     - name: secret-values
>       projected:
>         defaultMode: 0440
>         sources:
>           - secret:
>               name: example-api-token
> ```
>
> For each further Secret, add another item under `sources`.

**5. Check that the proxy started**

Check that [`/readyz`](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) answers 200. In Kubernetes, [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish) first. If the proxy doesn't start, look for a `secret config:` line in its log, fix the file, and restart the proxy.

**6. Add a custom connector to a bundle**

Go to [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) and open a bundle that [applies to your runners' sessions](https://code.claude.com/docs/en/self-hosted-agent-proxy#which-sessions-get-bundle-credentials). Under **What's in it**, click **Add**, choose **Connector**, and select **Custom connector**.

Set **Credential type** to **Bearer**, and make sure the **Use secret references from your self-hosted agent proxy** checkbox is selected.

**7. Save the reference in the connector**

Keep `Authorization` as the header name, and enter `example-api-token` in the **Secret reference** column. The form saves `secret:example-api-token`.

Enter `api.example.com` in the **Allowed websites** field. The host must be both in that field and in the entry's `allowed_hosts`.

**8. Test the reference from a session**

Replace `<path>` with a read-only path on `api.example.com` that answers 401 without the token.

Start a new session on one of your runners, and send it this prompt:

```text wrap theme={null}
Run curl -sS -o /dev/null -w '%{http_code}\n' https://api.example.com/<path> and tell me what it prints.
```

A 200 means the token works. For a 401, check the stored value, its `Bearer ` prefix, and the **Allowed websites** field. For a 403 or 502, see [If Agent Proxy setup fails](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#if-agent-proxy-setup-fails).

To add or fix an entry later, install the new file or replace the ConfigMap, then restart the proxy. In Kubernetes, restart it with `kubectl rollout restart` on its Deployment, and [wait for the rollout](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish).

### Rotate the token of a secret reference

To rotate the example token, store the new value as in the [setup steps](#set-up-an-example-secret-reference) and repeat the session test. Then revoke the old token and test once more. In Kubernetes, add `--dry-run=client -o yaml` to the command that creates the Secret, and pipe its output to `kubectl replace -f -` with the same context and namespace. Put the flags and the pipe before `; unset TOKEN`.

Before the first test, make sure the proxy uses the new value:

* **A `file:` value**: the proxy picks it up without a restart. In a pod, the file changes after a delay, which can pass a minute, so check its time first. Before you revoke the old token, run `ls -lL /etc/agent-proxy-secrets/example-api-token` in the proxy's container.
* **An `env:` value or a changed secrets file**: restart the proxy.
* **A [cloud secret manager](#values-from-a-cloud-secret-manager) value**: wait 5 minutes.

### Who can send a secrets file entry

A person allowed to edit credentials saved in your organization's settings can make any reference name any entry. That person can have the entry's secret sent, for example in a bearer header, to every host in its `allowed_hosts`. The secrets file doesn't mark what kind of secret each entry contains.

> [!WARNING]
>
> Give each entry the narrowest list of hosts it needs. A wildcard that covers all of AWS also covers endpoints run by other AWS customers, for example their API Gateway or S3 website hosts. An exact host can be shared too, such as `storage.googleapis.com`, where anyone can own a bucket. For that reason, keep in the file only secrets you'd trust to everyone who can edit credentials.

## Where a secret reference works

A secret reference works only in some fields and sessions, and you need a specific permission to save one:

* **Fields**: a bearer header value, a basic password, an OAuth 2.0 client credentials client secret or private key, or an OAuth 2.0 JWT bearer private key. A reference also works for an AWS SigV4 secret access key, and for a Google Cloud service account key and any additional header values saved with it.
* **Other fields and kinds of reference**: Anthropic refuses a reference in any other field, and any other kind of reference such as `file:<path>`, when you save the credential.
* **OAuth 2.0 client credentials**: the form doesn't save a credential whose client secret or private key is a reference when it also has additional headers. One with a resource or additional parameters saves, but each request that uses it is refused.
* **Who saves it**: someone with organization-wide permission to manage [Claude Tag](https://claude.com/docs/claude-tag/overview), the Slack integration. Permission for one Slack channel isn't enough. For who sees the checkbox for a reference, see [When the form offers secret references](#when-the-form-offers-secret-references).
* **Which sessions**: a reference works only for sessions through a self-hosted Agent Proxy.

## Secrets file entries

The secrets file is a YAML file on the Agent Proxy's machine. On a VM, make the secrets file mode 640, `root:agent-proxy`, so the proxy's account can read it but not change it. Set the `SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` environment variable to its path. Each entry has an id of up to 256 letters, digits, `.`, `_`, and `-`.

This entry sends an API token from a file to `api.example.com`:

```yaml theme={null}
example-api-token:
  material: file:/etc/agent-proxy/secrets/example-api-token
  allowed_hosts: [api.example.com]
```

### Hosts a secrets file entry allows

These rules limit where the Agent Proxy sends a secret:

* **`allowed_hosts`**: required. Each item is an exact host with at least one dot, or `*.` and a domain of at least two labels that you control. A bare `*` is refused, and so are wildcards over some shared domains. Don't use a wildcard over a domain where anyone can register a name. This list, not the credential's hosts, decides where a secret may go.
* **Anthropic's hosts**: keep them out of `allowed_hosts`, or the secret, or a Google Cloud ID token the proxy creates, can reach Anthropic.
* **TLS only**: a request that would carry a saved credential over plain HTTP is refused with HTTP 403, and nothing is sent to the host. `allowed_hosts` doesn't limit the port.

Give each entry the narrowest `allowed_hosts` it needs, as [Who can send a secrets file entry](#who-can-send-a-secrets-file-entry) says. To add a best-effort block on S3 and Cloud Storage copies made with an AWS or Google Cloud key, turn on the [`storage` type of block](#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity).

### Value sources for a secrets file entry

These rules cover an entry's `material` field and how the Agent Proxy reads the secrets file:

* **`material`**: the value's source: `file:<path>`, `env:<NAME>`, on AWS `aws-secretsmanager:<arn-or-name>`, or on Google Cloud `gcp-secretmanager:projects/<project>/secrets/<secret>/versions/<version>`. Don't write `inline:`, which puts the value in the file. A `file:` value is read on every request, so changes apply without a restart. An `env:` value is read at start.
* **`env:` on a VM**: keep secret values out of the unit's `Environment=` lines. Use `file:` material, or an `EnvironmentFile=` owned by root with mode 600. In that file, systemd can change values that contain backslashes or quotes, so keep `env:` for simple tokens.
* **Reading**: the proxy reads the secrets file only at start, and doesn't start if the file doesn't parse. It refuses with HTTP 502 each request that needs a value it can't read, or one that's empty or contains control characters.

## What each secret value holds

Store each secret value in the format that its credential type needs, because the Agent Proxy removes trailing newlines and reads the rest as stored:

* **Bearer**: the whole header value, with its prefix, such as `Bearer ` and the token.
* **Basic**: the password alone. The username is typed in the form as plain text, and must not be empty or hold a colon or a control character. The proxy joins the two with a colon and sends `Authorization: Basic`.
* **OAuth 2.0 client credentials**: the client secret. For a client secret or any private key, JWT bearer included, the id's `allowed_hosts` must list both the token URL's host and every host the credential is used for. If either is missing, the proxy refuses the request.
* **A private key**: for client credentials or JWT bearer, the unencrypted key's PEM text, base64-encoded with no line breaks. Use `base64 -w0 <key-file>` on Linux, or `base64 -i <key-file>` on macOS. Use an RSA key of 2048 to 4096 bits in PKCS #1 or PKCS #8 form. Client credentials also accept an EC key on P-256, P-384, or P-521 in SEC 1 or PKCS #8 form.
* **AWS SigV4**: the whole credential as one line of JSON with `access_key_id` and `secret_access_key`, and `session_token` if it has one. For a SigV4 credential that contains a reference, put any session token in this JSON, because the credential saves none.
* **Google Cloud service account key**: the key file, as JSON or base64 on one line. The entry's `allowed_hosts` must list `oauth2.googleapis.com` and the hosts the tokens go to, such as hosts behind Identity-Aware Proxy (IAP), for which the proxy creates ID tokens from the key.

### Enter and check each secret value

Enter each value yourself, not on a command line or in chat. Pass any value longer than a short token, such as a private key's base64 text, from a file or a pipe on standard input. A terminal cuts a typed or pasted line, at 4,095 characters on Linux and at 1,024 on macOS.

Check each value as the proxy's account by its size, or for a private key with `base64 -d <file> | openssl pkey -noout -passin pass:`, not by printing it.

## Values from a cloud secret manager

On AWS or Google Cloud, the Agent Proxy reads values from [AWS Secrets Manager](#aws-secrets-manager-references) or [Google Cloud Secret Manager](#google-cloud-secret-manager-references) itself. For any other secret manager, [copy each secret into a file with a root script](#other-secret-managers-through-a-root-script).

### AWS Secrets Manager references

On AWS, the Agent Proxy reads AWS Secrets Manager itself, with these requirements and limits:

* **The `material` value**: `aws-secretsmanager:<arn-or-name>`, with the secret's ARN, or its name in the region that the `AWS_REGION` variable sets. Add `#<key>` to send one string field of a secret that contains a JSON object.
* **The identity**: on a VM, the instance profile, unless [another source](#where-the-agent-proxy-finds-its-aws-identity) supplies one. In Kubernetes, [give the proxy's pod its own IAM role](#where-the-agent-proxy-finds-its-aws-identity) through EKS Pod Identity or IAM roles for service accounts (IRSA). The identity needs `secretsmanager:GetSecretValue` on those secrets alone, and `kms:Decrypt` on a customer managed key. Any process on the VM can use that identity, so for `aws-secretsmanager:` material, grant it nothing else.
* **With an `identity: aws_credentials` entry**: sessions' calls use the identity that reads these secrets. Apply the [AWS limits](#limit-aws-permissions-for-session-calls), and keep [Secrets Manager and other risky hosts](#hosts-to-keep-out-of-a-cloud-identity-entry) out of that entry.
* **The network**: outbound 443 to the region's Secrets Manager endpoint, or a VPC endpoint for it.
* **Caching**: the proxy reuses each value for 5 minutes, so a rotated or revoked value can stay in use for up to 5 minutes.

### Google Cloud Secret Manager references

On Google Cloud, the Agent Proxy reads Secret Manager as its own Google Cloud identity, with these requirements and limits:

* **The `material` value**: `gcp-secretmanager:projects/<project>/secrets/<secret>/versions/<version>`, where the version is a number or an alias such as `latest`. The proxy doesn't start when this value omits the version.
* **The identity**: on a VM, the attached service account, unless a [credential file](#google-cloud-identity-for-the-agent-proxy) names another. In Kubernetes, [set up Workload Identity](#google-cloud-identity-for-the-agent-proxy) so that the proxy reads secrets as its Kubernetes service account's identity. Grant the identity the Secret Manager Secret Accessor role on those secrets alone, and give the VM the `cloud-platform` scope. Any process on the VM can use that identity, so for `gcp-secretmanager:` material, grant it nothing else.
* **Workload Identity**: in Kubernetes, check that nothing else can run as that namespace and service account in any cluster sharing that workload identity pool.
* **With an `identity: gcp_access_token` entry**: sessions' calls use the identity that reads these secrets. Apply the [Google Cloud limits](#limit-google-cloud-roles-for-session-calls), and keep [Secret Manager and other risky hosts](#hosts-to-keep-out-of-a-cloud-identity-entry) out of that entry.
* **The network**: outbound 443 to `secretmanager.googleapis.com`, which works through Private Google Access.
* **Caching**: the proxy reuses each value for 5 minutes, so a new version behind `latest` takes effect, and a disabled one stops, within 5 minutes.

### Other secret managers through a root script

For a secret manager other than AWS Secrets Manager or Google Cloud Secret Manager, write a root script that copies each secret into a file. Name each file with `file:` in the secrets file.

The script must meet these requirements:

* **Access**: it signs in as the VM's own identity, which may read those secrets alone. Any process on the VM can use that identity, so grant it nothing else.
* **Files**: it writes each value to `/run/agent-proxy-secrets/<id>`, mode 600, owned by the proxy's account, in a directory of mode 755, `root:root`. It writes to a temporary file there, made under `umask 077`, then moves it into place. It doesn't log values.
* **Revoked secrets**: it keeps the last file on a failure that means "try again later", such as a timeout. On any other failure, such as a deleted or disabled secret, it removes the file, so a revoked secret stops being sent.
* **Service**: it's owned by root and runs from its own root service, at boot before the proxy starts and then on a timer. Don't run it from the proxy's unit. A rotated-out or revoked value can stay in use for up to one interval, and longer while fetches keep failing for a reason that means "try again later".

## Refuse secrets from your organization's settings

To refuse secrets saved in your organization's settings, set `SELF_HOSTED_AGENT_PROXY_ACCEPT_INLINE_SECRETS` to `false` in the proxy's environment. By default, the proxy accepts the secrets and tokens that Anthropic sends from credentials saved in your organization's settings. With `false`, the proxy tells Anthropic, and Anthropic then refuses each request through that proxy that needs one of these:

* A secret saved in your organization's settings
* A header value that a rule in a bundle adds
* A token for an OAuth sign-in
* A token made from a saved private key or service account key

The proxy itself also refuses any such value it's sent, but still gets the [Anthropic tokens it keeps](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy), the runner and session tokens that the Anthropic API accepts directly. Credentials that use a secret reference to the secrets file still work.

With the setting at `false`, Anthropic still stores what you save in your organization's settings. By default, [checks](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#request-details-in-each-check) still carry the values your sessions' own requests hold, such as cookies, API keys in headers other than `Authorization`, and tokens in query strings.

## Cloud identity for the self-hosted Agent Proxy

You can give the [self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy) its own AWS or Google Cloud identity, and use that identity from entries in the proxy's [secrets file](#secrets-file-entries).

> [!WARNING]
>
> By default, sessions can make the calls that the proxy's cloud identity has permission for on the hosts that its secrets file entry lists, including writes and secret reads. Before you add the entry, apply the [AWS](#limit-aws-permissions-for-session-calls) or [Google Cloud](#limit-google-cloud-roles-for-session-calls) limits, including these:
>
> * **Roles**: don't grant Owner, Editor, or administrator-level roles or policies, or rights to manage IAM.
> * **Compute**: don't grant rights to change VMs, read disks, or deploy or run code in any account or project that hosts the proxy, a runner, or the [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners). The same limit applies in an account or project that has the proxy's cloud identity or secrets.
> * **Secrets**: grant read access to the secrets the proxy reads and no others, and keep [secret stores and other risky hosts](#hosts-to-keep-out-of-a-cloud-identity-entry) out of the entry.
> * **Blocks**: set the `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` environment variable to `all`, or to a list of types if sessions need calls that `all` blocks. [These blocks](#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity) are off by default and best effort, so rely on the identity's permissions as the limit.

## The proxy's own AWS identity

On AWS, to have the Agent Proxy sign sessions' requests as its AWS identity, set `identity: aws_credentials` in a secrets file entry, in place of its `material` field. When a credential saved in your organization's settings uses the proxy's AWS identity, the proxy then signs the request as that identity.

The proxy signs only for that entry's `allowed_hosts`, which must be exact hosts, and the secrets file may contain only one such entry. In Kubernetes, [give the proxy's pod its own IAM role](#where-the-agent-proxy-finds-its-aws-identity) before you add this entry.

### Save a credential for the AWS identity entry

Restart the proxy after you add or change the entry. Then add a new custom connector to a bundle, as in the [example steps](#set-up-an-example-secret-reference) and under [the same conditions](#when-the-form-offers-secret-references). Fill in these fields, then click **Connect**:

* **Credential type**: **AWS attached IAM role**, in the list's **Self-hosted agent proxy** group
* **Allowed websites**: the entry's hosts

### Where the Agent Proxy finds its AWS identity

The Agent Proxy needs an AWS identity for [`aws-secretsmanager:` material](#aws-secrets-manager-references) or an `identity: aws_credentials` entry, and finds it as the AWS SDK does. Its sources include EKS Pod Identity, an IAM role for its service account, an ECS task role, the EC2 instance profile, or `AWS_*` environment variables set for it. Don't give the proxy's account a person's sign-in or a person's access keys.

The proxy refuses a profile that uses IAM Identity Center, `aws login`, or `credential_process`. In Kubernetes, give the proxy's pod its own IAM role through EKS Pod Identity or IAM roles for service accounts (IRSA). If the pod has no role or other AWS credentials of its own and can reach instance metadata, the proxy uses the node's role.

### Limit AWS permissions for session calls

For sessions' calls, grant the proxy's AWS identity only what the calls need, within these limits:

* **Compute**: don't grant the rights ruled out in [Protect the Agent Proxy VM and its disk](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#protect-the-agent-proxy-vm-and-its-disk). Don't let it manage VMs or deploy or run code in any account that has the proxy, its identity, its secrets, a runner, or the [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners).
* **Policies and roles**: don't grant administrator-level policies, such as `AdministratorAccess`, or CloudFormation actions. Don't grant `iam:PassRole` on the proxy's role, the orchestrator's role, or any role that can read the proxy's secrets or a proxy, runner, or orchestrator disk. Don't let it assume any of these roles or change code that runs under them.
* **Sharing**: don't let it set resource policies or object ACLs, share resources, export data, or change or bypass S3 Object Lock retention and legal hold settings.
* **Data**: list each bucket's own S3 host in the entry, grant S3 access per bucket and prefix, and keep S3 Block Public Access on. A [Claude Tag bundle](https://claude.com/docs/claude-tag/concepts/glossary#bundle)'s [path limits](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy) don't check the object that a copy reads or the objects that a batch delete removes. To refuse S3 copies and batch deletes, turn on the [`storage` type of block](#types-of-cloud-call-the-agent-proxy-can-block).

Read-only policies for Amazon ECR, AWS CodeArtifact, and Amazon S3 can include calls that return a token. Such a token works outside the proxy until it expires, for up to 12 hours. Omit those calls from the identity's policy unless sessions need them. The [`credentials` type of block](#types-of-cloud-call-the-agent-proxy-can-block) covers the ECR, CodeArtifact, S3 Access Grants, and S3 Express token calls.

## Google Cloud identity for the Agent Proxy

The Agent Proxy needs a Google Cloud identity when your secrets file [reads Google Cloud Secret Manager](#google-cloud-secret-manager-references) or [adds Google Cloud tokens](#google-cloud-tokens-from-the-proxy%E2%80%99s-identity) to sessions' requests. Otherwise, skip this section.

Give the proxy a service account, not a person's sign-in. It finds the account as Google Cloud's Application Default Credentials do:

* **On a Google Cloud VM or in GKE**: unless the `GOOGLE_APPLICATION_CREDENTIALS` environment variable is set, the proxy uses the VM's attached service account, or the Kubernetes service account's identity with Workload Identity. It gets either one from the metadata server. In GKE, set up Workload Identity for the proxy's Kubernetes service account, because without it the proxy can use the node's service account.
* **From a credential file**: set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable to the file's path, such as on a machine outside Google Cloud. The proxy starts even with a bad file, so send a test request.
* **Network**: the proxy reaches the metadata server over plain HTTP. Over HTTPS, it reaches `secretmanager.googleapis.com` and the token hosts that its credential file names, such as `oauth2.googleapis.com`, `sts.googleapis.com`, and `iamcredentials.googleapis.com`. These calls work through Private Google Access.

A credential file can be a service account key, Workload Identity Federation, or service account impersonation whose source is one of the other two. For federation, the token must come from a file or from a URL on a loopback or link-local IP address. The proxy refuses AWS, executable, and certificate sources.

ID tokens with federation need `service_account_impersonation_url` in the file. For impersonation, or for ID tokens with federation, the source credentials or federated principal need the Service Account Token Creator role on the service account.

## Google Cloud tokens from the proxy's identity

To add Google Cloud tokens to sessions' requests, set `identity: gcp_access_token` or `identity: gcp_id_token` in a secrets file entry, in place of its `material` field.

With such an entry, the Agent Proxy creates a token as its own Google Cloud identity, and adds it to requests to the entry's hosts. The secrets file may contain only one entry of each kind.

This example has one entry of each kind:

```yaml theme={null}
gcp-access:
  identity: gcp_access_token
  allowed_hosts: [storage.googleapis.com, bigquery.googleapis.com]
  scopes: [https://www.googleapis.com/auth/cloud-platform]
gcp-id:
  identity: gcp_id_token
  allowed_hosts: [example.com]
```

In a `gcp_access_token` entry, the `scopes` field limits the scopes that a request may ask for. To limit what a token can do, rely on the [identity's roles](#limit-google-cloud-roles-for-session-calls), not on `scopes`. In a `gcp_id_token` entry, the `audiences` field can name, for each allowed host, the only audiences that a token for that host may be for. With none listed, the audience must be the host's own URL.

Limit each entry's hosts by its type:

* **`gcp_access_token`**: list only Google's API hosts, because the proxy refuses calls to other hosts. A Private Service Connect endpoint under a DNS name of your own isn't a Google API host.
* **`gcp_id_token`**: keep Google's API hosts out of `allowed_hosts`, because most blocks for dangerous cloud calls don't cover that entry.

### Save a credential for a Google Cloud token entry

Restart the proxy after you add or change the entry. Then add a new custom connector to a bundle, as in the [example steps](#set-up-an-example-secret-reference) and under [the same conditions](#when-the-form-offers-secret-references). Enter the entry's hosts in the **Allowed websites** field.

Set **Credential type** to the type for the entry's `identity` value, in the list's **Self-hosted agent proxy** group. Fill in that type's field, then click **Connect**:

* **`gcp_access_token`**: choose **GCP workload identity access token**. If the entry lists `scopes`, enter only scopes from that list in **OAuth scopes (optional)**. Leave the field empty only if the entry allows the default scope, `https://www.googleapis.com/auth/cloud-platform`.
* **`gcp_id_token`**: choose **GCP workload identity IAP**. Enter the audience that your service expects in **Audience**, or leave the field empty to use the first host's URL. Every host gets this audience. In the entry's `audiences` field, list it for each host whose URL differs from the audience or that already has audiences listed.

### Limit Google Cloud roles for session calls

For sessions' calls, grant the proxy's Google Cloud identity only what the calls need, within these limits:

* **Identities**: don't let it run code or commands as itself, as the [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners), or as any identity with access to the proxy's secrets or a proxy, runner, or orchestrator disk. Don't let it impersonate those identities.
* **Projects**: don't let it deploy code in a project that has the proxy, its service account, its secrets, a runner, or the orchestrator. For model calls in any project, use a custom role with `aiplatform.endpoints.predict`, because `roles/aiplatform.user` can also run training jobs.
* **Roles**: don't grant it Service Account User or Service Account Token Creator on itself, the orchestrator's service account, or their project, folder, or organization. Don't grant Owner, Editor, or any role that grants roles or creates service account keys. Leave in place the Token Creator grant that a [credential file](#google-cloud-identity-for-the-agent-proxy)'s federation or impersonation needs. Don't let sessions use the federated principal or source credentials that have that grant.
* **Data**: grant access per bucket or dataset, without admin roles. To let sessions run BigQuery queries, also grant BigQuery Job User on a project. Turn on uniform bucket-level access and public access prevention for buckets that sessions can write to.

A [bundle's method and path limits](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy) check only what a request shows, so a batch or copy request can act on other objects the identity can reach. To refuse batch requests, turn on at least one [type of block](#types-of-cloud-call-the-agent-proxy-can-block). The `storage` type also covers some Cloud Storage copies.

Don't grant the proxy's Google Cloud identity the rights ruled out in [Protect the Agent Proxy VM and its disk](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup.md#protect-the-agent-proxy-vm-and-its-disk), such as reading disks. Check roles at each level, from each VM's disk and service account up to the organization. Check read-only roles too, because some include read access to disks.

## Block dangerous cloud calls from the proxy's identity

To add best-effort blocks on sessions' calls that can expose secrets, cloud credentials, or the proxy's machine, set the `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` environment variable. The variable applies to calls that use an `identity: aws_credentials` or `identity: gcp_access_token` entry, and in part to a `gcp_id_token` entry. By default it's empty and blocks none of these calls.

If you set `all` or list the [`storage` type](#types-of-cloud-call-the-agent-proxy-can-block), S3 and Cloud Storage copies made with another credential, such as a saved key, can also fail. No other type applies to those credentials, so limit them with their own permissions. The blocks are best effort, so rely on the identity's [AWS permissions](#limit-aws-permissions-for-session-calls) or [Google Cloud roles](#limit-google-cloud-roles-for-session-calls) as the limit, and check the [hosts to keep out of the entry](#hosts-to-keep-out-of-a-cloud-identity-entry).

The value to set depends on what sessions do with the identity:

* **S3 reads, Google Cloud `GET` reads, and BigQuery queries only**: set `all`, which blocks every [type of call](#types-of-cloud-call-the-agent-proxy-can-block). Sessions' calls as the AWS identity are then limited to S3 reads on a bucket's own host. With a `gcp_access_token` entry, only BigQuery queries and jobs, and `GET` and `HEAD` reads that no type blocks, go through.
* **Other calls**: list only the [types](#types-of-cloud-call-the-agent-proxy-can-block) whose calls sessions don't need. Omit `read-only` if sessions write, call other AWS services, or send Google Cloud calls as `POST`, such as predictions on Google Cloud's Agent Platform. To block the other four types, set `secrets,credentials,compute,storage`.

To turn on the blocks, [set the variable and restart the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service). Then check that the proxy's log has an `agent_proxy_dangerous_cloud_calls_blocked` line with the value you set. If the line is missing, the blocks are off, so [update the proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting.md#update-the-agent-proxy-or-replace-its-key).

### Types of cloud call the Agent Proxy can block

To block some types of cloud call, set the `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` environment variable to a comma-separated list, such as `secrets,credentials`. If the list has an unknown value, the proxy doesn't start. Use `all` where you can, because a call of one type can lead to access that another type blocks.

Anthropic's [check of each request](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md#request-details-in-each-check) applies the blocks, so calls can start failing while the proxy's version stays the same. This happens if Anthropic adds calls to a type that you block, or adds a type while you use `all`. To keep a fixed set of types, list them by name.

This table gives examples of the services and calls each type blocks:

| Type | AWS | Google Cloud |
| :- | :- | :- |
| `secrets` | Secrets Manager, the Systems Manager API, and KMS | Secret Manager, Parameter Manager, and Cloud KMS |
| `credentials` | STS, IAM, and some calls that return another service's token | STS, IAM, API keys, `setIamPolicy` calls, and services such as Cloud Build and GKE |
| `compute` | EC2 and EBS | Compute Engine calls that write, or that read a VM's serial console output or screenshots |
| `storage` | S3 copies and batch deletes | Some Cloud Storage copies |
| `read-only` | Every call except S3 `GetObject`, `HeadObject`, `HeadBucket`, `ListObjects`, `ListObjectsV2`, and `GetBucketLocation` on a bucket's or access point's own host | Every call except `GET` and `HEAD` reads and BigQuery queries and jobs |

With any type listed, some calls that reach these services indirectly fail too, such as AWS CloudFormation calls, Google Cloud batch requests, and form bodies sent to Google APIs.

On Google Cloud, the `read-only` type has these limits:

* **Secret and credential reads**: on its own, it allows `GET` calls that other types block, such as Secret Manager reads. List it with the other types, or set `all`.
* **BigQuery**: queries and jobs can still write or export data, with `all` too. Grant the identity no BigQuery roles beyond BigQuery Data Viewer and BigQuery Job User. Those roles still allow exports. A job can also write to any dataset or bucket that grants the identity write access. Use [VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) to limit where data can go.

### Hosts to keep out of a cloud identity entry

Calls that use an `aws_credentials` or `gcp_access_token` entry run as the proxy's cloud identity, so sessions could read its cloud secrets or get cloud credentials that work outside the proxy.

> [!WARNING]
>
> Whether or not you set the `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` environment variable, keep these kinds of host out of that entry's `allowed_hosts`:
>
> * **Secret and key stores**: such as AWS Secrets Manager, AWS Systems Manager, AWS KMS, Google Cloud Secret Manager, Parameter Manager, and Cloud KMS
> * **Identity services**: such as STS and IAM
> * **AWS CloudFormation**
> * **Services that run commands as the caller**: such as `cloudcli.googleapis.com` and `geminicloudassist.googleapis.com`
> * **Shared hosts**: such as `www.googleapis.com`, which serves several Google APIs
>
> Apply the [AWS](#limit-aws-permissions-for-session-calls) or [Google Cloud](#limit-google-cloud-roles-for-session-calls) limits before you list services that manage VMs or deploy or run code, such as EC2, Lambda, ECS, and Compute Engine. Don't let the identity manage VMs or deploy or run code in any account or project that has the proxy, its identity, its secrets, a runner, or the [orchestrator](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners).
>
> Without the `read-only` type, some of these calls stay unblocked, such as Lambda calls and most ECS calls. Even with `all`, most Compute Engine `GET` reads stay unblocked.

## Next steps

* [Hooks and redaction](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks.md): request hooks, redacting header and query values, and stripping headers
* [What the self-hosted Agent Proxy sends to Anthropic](https://code.claude.com/docs/en/self-hosted-agent-proxy-data.md): data flow, request checks, API calls, and GitHub traffic
* [Agent Proxy reference](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference.md): settings, exit statuses, files, ports, and refused address ranges
