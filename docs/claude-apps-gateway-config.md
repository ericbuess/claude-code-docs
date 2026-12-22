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

# Claude apps gateway configuration

> Reference for every gateway.yaml option: listener and TLS, OIDC, session, Postgres store, Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform, and Microsoft Foundry upstreams, model routing, managed policies, and telemetry.

A Claude apps gateway deployment is configured by one YAML file, conventionally `gateway.yaml`. The file defines everything the gateway does: where it listens, how developers sign in, where inference goes, and which policies and telemetry apply. This page is the reference for every option in that file.

To write your first `gateway.yaml` file, start from the [quickstart](https://code.claude.com/docs/en/claude-apps-gateway#quickstart). To host the gateway on Kubernetes, Cloud Run, or your own platform, see the [deployment guide](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md). The gateway reads the file once, at startup, with `claude gateway --config /path/to/gateway.yaml`.

## File structure

A `gateway.yaml` file has five [required sections](#required-sections):

* [`listen`](#listen): bind address, public URL, TLS termination
* [`oidc`](#oidc): your identity provider (IdP), including issuer, client, claim mapping, and who may sign in
* [`session`](#session): the bearer tokens the gateway mints, with secret and lifetime
* [`store`](#store): PostgreSQL, for device grants and rate-limit counters
* [`upstreams`](#upstreams): where inference goes, whether Anthropic, Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Google Cloud's Agent Platform, or Microsoft Foundry

Every other section is [optional](#optional-sections), and an omitted section takes its defaults:

* [`login_notice`](#login_notice): a notice developers see when they sign in
* [`admin`](#admin): Admin API auth and retention for spend limits
* [`enforcement`](#enforcement): spend-limit fail-open or fail-closed behavior
* [`pricing`](#pricing): contracted rates and a multiplier for the spend meter and for the cost figures developers see
* [`models`](#models) and `auto_include_builtin_models`: admin-curated model list and per-upstream IDs
* [`managed`](#managed): managed settings policies by IdP group
* [`telemetry`](#telemetry): OTLP forwarding to your observability stack
* [`access_control`, `limits`, `timeouts`, `rate_limits`](#http-tuning): IP allow/deny, request size caps, upstream time-to-first-byte, and per-IP sign-in limits
* [`load_test_mode`](#load_test_mode): load testing the gateway without calling a model provider

## Secret expansion

Don't write secrets such as `client_secret`, `jwt_secret`, or `postgres_url` directly in `gateway.yaml`.

Use one of these forms to reference an environment variable or a file, which the gateway resolves at boot:

| Form | Resolves to | Use for |
| - | - | - |
| `${VAR}` | The environment variable `VAR`. Boot fails if undefined. | Container environment variables, AWS Secrets Manager via env injection |
| `${file:/path}` | Contents of the file at that absolute path, trimmed. The reference must be the field's entire value: unlike `${VAR}`, it isn't expanded inside a longer string, so for a database password set `store.password` rather than embedding it in `postgres_url`. | Kubernetes Secret volume mounts, Vault Agent, SOPS |

## Required sections

Every `gateway.yaml` file needs these five sections.

### `listen`

The `listen` block controls where the gateway serves: the bind address and port, the externally visible origin, and optional TLS termination.

| Field | Required | Description |
| - | - | - |
| `host` | No | Bind address. Default `0.0.0.0`. |
| `port` | No | Bind port. Default `8080`. |
| `public_url` | Unless `host` is loopback | The externally visible `https://` origin, used to build the IdP `redirect_uri` and discovery metadata. Boot fails without it when `host` isn't a loopback address, because the gateway doesn't derive its own origin from client-spoofable `X-Forwarded-*` headers. Also required to enable [telemetry](#telemetry). |
| `tls.cert` / `tls.key` | No | PEM paths if the gateway terminates TLS itself |
| `trusted_proxies` | No | CIDRs or IPs of the frontends to trust. When set, the gateway trusts `X-Forwarded-For` only from these peers and records the real client IP for per-IP rate limiting and audit. |

List a frontend in `trusted_proxies` only if the last `X-Forwarded-For` entry that it passes on is one that no developer wrote. List no address or range that developers connect from. A frontend that appends the address of each connection it receives qualifies. One that passes the header on as developers send it doesn't.

If a proxy appends a port to an IPv6 address without brackets, turn off its port option. The gateway may read that `X-Forwarded-For` entry as a different address or not read it at all.

### `oidc`

The `oidc` block connects the gateway to your identity provider (IdP) over OpenID Connect (OIDC) and decides who can sign in. For what to register on the IdP side, see [Identity provider setup](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#identity-provider-setup).

| Field | Required | Description |
| - | - | - |
| `issuer` | Yes | OIDC discovery base. Must serve discovery at `/.well-known/openid-configuration`. Use HTTPS in production; the gateway accepts an `http://` issuer. A loopback issuer such as `http://localhost:8081` is rejected by the [SSRF guard](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#ssrf-guard) unless `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1` is set in the gateway's environment. |
| `client_id` | Yes | From your OAuth client registration |
| `client_secret` | Unless `token_endpoint_auth_method` is `private_key_jwt` | From your OAuth client registration. Leave it out when you use [certificate client authentication](#certificate-client-authentication). |
| `allowed_email_domains` | No | Reject id\_tokens whose email isn't in one of these domains, case-insensitive. Defense-in-depth against multi-tenant IdP misconfiguration. Independent of this setting, an id\_token whose `email_verified` claim is explicitly `false` is rejected. |
| `allowed_groups` | No | Restrict sign-in to members of these IdP groups. Requires the IdP to emit groups. Matching is exact and case-sensitive. To allow members of a nested group, list the nested group here or configure the IdP to emit flattened membership. |
| `groups_claim` | No | Which id\_token claim carries group membership. Default `groups`. Microsoft Entra emits app roles under `roles`. Accepts a flat key or an RFC 6901 JSON Pointer such as `/resource_access/gateway/roles` for nested claims. |
| `groups_jsonpath` | No | [Read groups from a list of objects](#read-groups-from-a-list-of-objects) in the token, in place of `groups_claim`. Requires v2.1.331 or later on each gateway replica, because an older gateway fails to boot with the key. |
| `google_groups` | No | Look up the signed-in user's groups through the Google Workspace Admin SDK Directory API, because Google's id\_token carries no groups claim. Set `service_account_json_path` to a service-account key file with domain-wide delegation on the `https://www.googleapis.com/auth/admin.directory.group.readonly` scope, and `admin_email` to a Workspace administrator the service account impersonates; the Directory API requires a real admin subject. Each user's group email addresses become their groups claim, so `allowed_groups` and `managed.policies.match.groups` match on group emails. |
| `email_claim` | No | Which id\_token claim carries the user's email. Default `email`. Some IdPs, such as ADFS, emit `upn` instead. Accepts a flat key, a JSON Pointer, or a list of fallback keys where the first present key is used. |
| `scopes` | No | Full override of the OIDC scopes the gateway requests. Default `[openid, profile, email, offline_access]`. Set when your IdP rejects scopes it doesn't recognize, or requires a custom scope to emit groups or email. Must include `openid`. Dropping `offline_access` disables refresh tokens, so developers re-run the browser login every `session.ttl_hours`. See [Identity provider setup](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#identity-provider-setup) for per-IdP scope recipes such as Google's refresh-token flow. |
| `scope_on_refresh` | No | Also send `scope`, with the same list as the sign-in request, when the gateway exchanges a refresh token. Default `false`: the refresh request omits `scope`. Most IdPs return an id\_token on every refresh and don't need this. Set `true` when your IdP returns an id\_token on refresh only if asked for `openid` again, which Okta documents for its refresh grant. Without an id\_token, every refresh depends on the IdP's userinfo endpoint accepting the refreshed access token. If you gate sign-in or match policies on groups and your IdP's refresh-time id\_token omits them, also set `userinfo_fallback: true` so the gateway fills them from the userinfo endpoint. An IdP that granted fewer scopes than requested can reject the refresh with `invalid_scope`, including for existing sessions if you add entries to `scopes` while this is on. Unset the key if refreshes start failing at `token_endpoint` after you set it. Requires Claude Code v2.1.260 or later on the gateway server. |
| `extra_auth_params` | No | Extra query parameters appended to the IdP authorization request, verbatim. This is the override mechanism for IdP-specific behavior, such as `access_type: offline` for Google refresh tokens, `domain_hint` for some Entra tenants, or `acr_values` for step-up flows. Cannot override the gateway-managed protocol params: `state`, `nonce`, `redirect_uri`, PKCE, `scope`, `response_type`, `response_mode`, and `client_id`. |
| `userinfo_fallback` | No | When the id\_token omits email or groups, fetch them from `/userinfo`. Needed for Keycloak lightweight access tokens, the Okta org server, and ADFS minimal tokens. The id\_token stays authoritative; userinfo only fills gaps. Default `false`. |
| `use_pkce` | No | Send a PKCE (S256) challenge on the authorization request. Default `true`. Set `false` only if your IdP rejects PKCE for this confidential client. |
| `clock_skew_seconds` | No | Tolerate clock drift when validating id\_token time claims. Default `0`, which is strict. Raise if you see "token expired / not yet valid" errors right after sign-in due to host/IdP clock skew. |
| `token_endpoint_auth_method` | No | How the gateway authenticates to the IdP's token endpoint: `client_secret_basic`, `client_secret_post`, or `private_key_jwt` for [certificate client authentication](#certificate-client-authentication). By default the gateway picks one of the two `client_secret` methods from what the IdP advertises. |
| `client_assertion` | With `private_key_jwt` | A block with `private_key_pem` and `certificate_pem`: the private key and certificate for [certificate client authentication](#certificate-client-authentication). Requires v2.1.284 or later. |
| `id_token_signed_response_alg` | No | Expected id\_token signing algorithm. Default `RS256`. Set for IdPs that sign with ES256, PS256, or EdDSA. |
| `additional_authorized_parties` | No | Extra `azp` values to accept beyond `client_id`, for Keycloak broker and token-exchange flows |
| `discovery_url` | No | Fetch the discovery document from this URL instead of deriving it from `issuer`, for IdPs behind a proxy that rewrites the issuer host. The path must contain `/.well-known/`. |
| `use_proxy` | No | Send the gateway's own IdP requests through the forward proxy in `HTTPS_PROXY` or `HTTP_PROXY`, honoring `NO_PROXY`. `false` keeps those requests direct. Requires v2.1.227 or later; see [IdP requests through a forward proxy](#idp-requests-through-a-forward-proxy) below. |
| `form_action_origins` | No | Additional origins for the `/device` page's `Content-Security-Policy: form-action` directive. The gateway already allows `'self'` and the discovered `authorization_endpoint` origin, but Chrome enforces `form-action` against the entire redirect chain. If your IdP redirects through a second host, such as Azure AD federated to ADFS, hub-spoke Okta, or a corporate SSO interceptor, list every origin the authorization request may redirect through. |
| `ca_cert_pem` | No | The PEM-encoded CA certificate itself, not a path to a file. For IdP requests only, this certificate replaces all other trusted CAs. To load a mounted file, write `${file:/etc/gateway/idp-ca.pem}`. Use for Keycloak or Dex behind corporate PKI. |

#### Read groups from a list of objects

If your IdP sends roles in a list of objects, such as one entry per application, read groups from it with `groups_jsonpath` in place of `groups_claim`.

This example reads the role names from the entry whose `resource_id` is `<id>`. Replace the field names and `<id>` with your IdP's:

```yaml theme={null}
oidc:
  groups_jsonpath: $.user_authorization[?@.resource_id=='<id>'].permissions[*].name
```

The `groups_jsonpath` field accepts these parts of RFC 9535 JSONPath:

* `.name` or `['name']`: a field
* `[*]`: each entry in a list
* `[?@.field=='value']`: the entries whose `field` is that string

To keep other applications' roles from counting as groups, filter on an ID that your IdP assigns rather than a display name.

#### Certificate client authentication

If your identity provider authenticates OAuth clients with a certificate instead of a client secret, as Microsoft Entra does with certificate credentials, set `token_endpoint_auth_method: private_key_jwt`. Requires Claude Code v2.1.284 or later on the gateway server.

With this configuration the gateway sends no secret. It authenticates to the IdP's token endpoint with a short-lived JWT signed with the certificate's private key when a developer signs in and each time the gateway refreshes their session. The JWT is signed with RS256 and identifies the certificate by `x5t` and `x5t#S256` thumbprint headers rather than a `kid`. Your IdP must be able to find the registered certificate by thumbprint.

**1. Create the key and certificate**

Create an unencrypted RSA private key of at least 2048 bits, in PKCS#8 or PKCS#1 PEM form, and a certificate for it. The gateway refuses to start with any key that doesn't meet these conditions. This `openssl` command creates such a key with a self-signed certificate that is valid for one year:

```bash theme={null}
openssl req -x509 -newkey rsa:2048 -nodes -keyout idp-client.key -out idp-client.crt -days 365 -subj "/CN=claude-gateway"
```

It writes `idp-client.key` and `idp-client.crt` to the current directory. Copy or mount both files where the gateway can read them. The example in step 3 uses `/etc/gateway/`.

**2. Upload the certificate to the IdP**

Upload the certificate, not the private key, to the gateway's app registration at the IdP.

**3. Add the key and certificate to gateway.yaml**

Give the gateway the private key and the certificate in a `client_assertion` block. Leave `client_secret` out, because the gateway refuses to start when one is set together with `private_key_jwt`. This `oidc` block authenticates the gateway to a Microsoft Entra tenant with a certificate:

```yaml theme={null}
oidc:
  issuer: https://login.microsoftonline.com/<tenant-id>/v2.0
  client_id: <application-id>
  token_endpoint_auth_method: private_key_jwt
  client_assertion:
    private_key_pem: ${file:/etc/gateway/idp-client.key}
    certificate_pem: ${file:/etc/gateway/idp-client.crt}
```

Both values are the PEM contents, not file paths, so load mounted files with `${file:/path}` as the example does. The gateway refuses to start unless `certificate_pem` is a single PEM certificate, without the rest of its chain, whose public key matches `private_key_pem`.

**4. Restart the gateway and check the boot log**

Restart the gateway and find this line in the boot log:

```text theme={null}
[gateway] 2026-10-01T23:07:40.512Z info oidc: client authentication private_key_jwt; certificate CN=claude-gateway, SHA-1 thumbprint DE92821854EE8BAA1D98C758FAA04AABE80B9F57, expires Oct  1 23:07:31 2027 GMT
```

Compare the SHA-1 thumbprint with the one the IdP shows for the certificate you uploaded. If the certificate has expired or isn't valid yet, the gateway still starts but logs a warning that sign-ins and refreshes will fail until you replace it. To confirm that the IdP accepts the certificate, have one developer sign in through the gateway.

#### Rotate the client certificate

The gateway reads the key and certificate once at boot, so a changed file takes effect only after a restart. Rotate in this order so that no token request presents a certificate the IdP doesn't have:

1. Upload the new certificate to the IdP alongside the old one.
2. Replace the key and certificate files that `gateway.yaml` loads, then restart the gateway. If you run several replicas, a [rolling restart](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#upgrades) works, because the IdP has both certificates until you remove the old one.
3. After every replica has restarted, remove the old certificate from the IdP.

#### IdP requests through a forward proxy

By default, the gateway's discovery, JWKS, token, and userinfo requests go direct to the IdP. To send them through your forward proxy on v2.1.227 or later, follow these steps:

1. Set `oidc.use_proxy: true` in `gateway.yaml`.
2. Set `HTTPS_PROXY` or `HTTP_PROXY` to an `http://` proxy URL in the gateway's environment.
3. In the proxy, allow `CONNECT` to the IP address of the issuer and of every host the discovery document names. The gateway resolves each hostname itself and asks the proxy for that address.
4. Allow the gateway's [other outbound requests](#proxy-only-egress) in the proxy too, such as upstreams, telemetry, and Google group lookups.

`ca_cert_pem` and the [SSRF guard](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#ssrf-guard) apply on the proxied path as well.

While [proxy-only egress](#proxy-only-egress) is active, IdP requests follow the proxy unless you set `use_proxy: false`, and the gateway sends the proxy each IdP hostname without resolving it first.

##### Connect to the IdP by hostname

If your proxy refuses `CONNECT` to IP addresses and you need `NO_PROXY` entries, which rule out [proxy-only egress](#proxy-only-egress), have the gateway hand the proxy your IdP's hostnames instead. Requires v2.1.331 or later.

1. Set `oidc.use_proxy: true` in `gateway.yaml`.
2. Set `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME=1` in the gateway's environment.
3. Keep the hosts in your IdP's discovery document out of `NO_PROXY` and `no_proxy`.
4. Use `https` for each IdP URL that goes through the proxy. An `http://` one fails with an `ECONNREFUSED_SSRF` error.

These setups need one more change:

* **Amazon Cognito as your IdP**: write AWS entries in `NO_PROXY` and `no_proxy` as full hostnames, because `.amazonaws.com` matches Cognito.
* **`provider: anthropic` upstreams, their Workload Identity Federation token exchange, or `telemetry.forward_to`**: allow `CONNECT` to those hosts' IP addresses in the proxy. The gateway still connects to them by IP address.

> [!WARNING]
>
> With `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME` set, the gateway no longer checks the address that a proxied IdP hostname resolves to. Allow the IdP's hosts in the proxy, and have it refuse a name that resolves to a loopback, unspecified (`0.0.0.0`), link-local, or cloud metadata address.

#### Proxy-only egress

With proxy-only egress, the gateway sends hostnames to your forward proxy without resolving them. Turn it on when the proxy refuses `CONNECT` to an IP address, or when the pod reaches other hosts only through the proxy and can't resolve public DNS names itself. Requires v2.1.277 or later.

> [!WARNING]
>
> Turn this on only when the proxy's allowlist is at least as strict as the gateway's own check. A proxy that connects anywhere it's asked removes the gateway's [SSRF guard](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#ssrf-guard) for the requests it carries.
>
> While proxy-only egress is active, the gateway doesn't check the address a proxied hostname resolves to. The proxy must refuse these destinations both by name and by resolved address:
>
> * Cloud metadata endpoints such as `169.254.169.254` and `metadata.google.internal`
> * Link-local addresses
> * The proxy host's own loopback and the unspecified address, `0.0.0.0`

Proxy-only egress stays off unless the gateway's environment meets all three of these conditions:

* `HTTPS_PROXY` or `HTTP_PROXY` is set.
* `NO_PROXY` and `no_proxy` are empty. If your platform injects either into pods, set both to an empty value on the gateway container.
* `CLAUDE_GATEWAY_ALLOW_LOOPBACK` isn't turned on. Give a collector or IdP on the pod's own loopback an address the proxy can reach, because the gateway refuses `localhost`-style names while proxy-only egress is active.

You turn it on with an environment variable, so that nothing in `gateway.yaml` can relax the gateway's address check.

Set `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1` in the gateway's environment, next to the proxy variables:

```bash theme={null}
export HTTPS_PROXY=http://proxy.corp.example.com:3128
export NO_PROXY=
export no_proxy=
export CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1
```

In the proxy, allow every destination the gateway needs, including an internal collector and any host configured by IP address.

To confirm it's active, find the `network: proxy <host> is the egress boundary` line in the boot log at the default log level. If one of the three conditions isn't met, the log shows a warning naming the variable, and the gateway keeps the default behavior.

The following table shows how outbound requests leave a gateway that has `HTTPS_PROXY` set:

| Outbound request | Default | Proxy-only egress active |
| - | - | - |
| `provider: anthropic` upstreams, Workload Identity Federation token exchange, `telemetry.forward_to` exports | Resolved and checked locally, then `CONNECT` to the checked IP address through the proxy. A telemetry collector listed in `NO_PROXY` is reached directly instead | Hostname handed to the proxy |
| IdP discovery, JWKS, token, and userinfo | Direct unless [`oidc.use_proxy: true`](#idp-requests-through-a-forward-proxy), then `CONNECT` to the checked IP address, or to the hostname if you [connect by hostname](#connect-to-the-idp-by-hostname) | Hostname handed to the proxy, unless `oidc.use_proxy: false` keeps an internal IdP direct |
| Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Google Cloud's Agent Platform, and Microsoft Foundry upstreams; Google group lookups | Hostname handed to the proxy | Unchanged |

### `session`

The `session` block shapes the bearer tokens the gateway mints after sign-in: the secret that signs them and how long they live.

| Field | Required | Description |
| - | - | - |
| `jwt_secret` | Yes | At least 32 bytes of entropy, for example from `openssl rand -base64 32`. Signs the gateway's HS256 bearer tokens. Accepts a single string or an array for rotation: index 0 signs and all entries verify. To rotate the secret, see [JWT secret rotation](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#jwt-secret-rotation). |
| `ttl_hours` | No | Gateway bearer token lifetime. Default `1`. The CLI silently refreshes before expiry when the IdP issues refresh tokens. A shorter lifetime deprovisions faster; a longer one makes fewer IdP round-trips. If your IdP can't issue refresh tokens because `offline_access` is unavailable, there is no silent refresh, so raise this to `8` or `12` to avoid sending developers back to the browser login every hour. |

### `store`

The `store` block points the gateway at its PostgreSQL database, which holds device grants and rate-limit counters.

| Field | Required | Description |
| - | - | - |
| `postgres_url` | Yes | `postgres://` or `postgresql://` URL with one host, not a comma-separated list. The gateway runs its own schema migrations at boot and on upgrade, so the role needs rights to create and alter tables on the target schema. See [Upgrades](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#upgrades) and [Postgres](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#postgres). |
| `username` | No | Overrides the user in `postgres_url` |
| `password` | No | Database credential. Set it here rather than in `postgres_url` so the credential stays out of the URL. Accepts any characters and takes precedence over URL credentials. |
| `max_connections` | No | Postgres connection-pool size per replica. Default `5`. With [spend limits](#admin) enabled, the gateway makes a few database operations per inference request, so raise it for a dedicated database under load, within what [Size the connection pool](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#size-the-connection-pool) allows. |
| `connect_timeout_seconds` | No | Seconds the gateway waits when it opens a Postgres connection. A whole number from `1` to `60`, default `5`. Raise it if connection attempts time out when a new gateway instance starts. Requires Claude Code v2.1.274 or later on the gateway server. |
| `readiness_grace_seconds` | No | How many seconds `/readyz` keeps reporting ready after Postgres stops answering. A whole number from `0` to `3600`, default `0`. See [Outage behavior](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#outage-behavior) for how to pick a value. Requires Claude Code v2.1.282 or later on the gateway server. |

For local development, point `postgres_url` at a throwaway Postgres container, for example `docker run --rm -p 127.0.0.1:5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust postgres`.

### `upstreams`

`upstreams` is an ordered list. The gateway forwards inference to the first upstream that resolves the requested model, passing over any upstream whose [`groups` list](#send-each-team-to-its-own-upstream) excludes the developer.

On `5xx`, `429`, `401`, `403`, `404`, or timeout the gateway fails over to the next upstream; other `4xx` doesn't, because those errors are attributable to the request. Failover on `404` requires gateway v2.1.198 or later.

The gateway doesn't fail over on these `429` and `403` responses:

* **`429`**: an upstream with `forward_user_identity: true` returned it to a request that carried the developer's email. See [how a per-user limit denial reaches the developer](#per-user-identity-headers-for-a-proxy-you-run).
* **`403`**: Amazon Bedrock returned it to a request that carried a [user profile ID](https://platform.claude.com/docs/en/manage-claude/user-profiles/platforms#amazon-bedrock), for a reason other than the gateway's AWS credentials or Bedrock IAM permissions. Check whether Anthropic has [restricted or banned that user profile](https://platform.claude.com/docs/en/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile). This exception requires gateway v2.1.348 or later.

> [!NOTE]
>
> After you rotate a key, token, or key file that you gave an upstream in its `auth` block, [restart the gateway](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#upgrades), because it reads them at startup. A new token in [`identity_token_file`](#anthropic-api) takes effect without a restart.

#### Upstream error messages

When an upstream returns a status the gateway doesn't [fail over](#upstreams) on, the developer receives that upstream's response.

When every upstream the gateway tries fails in a way it fails over on, the developer receives the first of these responses that applies:

1. The last `429`
2. The last `401` or `403`
3. The last `404`
4. The last `501`
5. The gateway's own `502`, `all upstreams failed (N attempted)`. N counts your [`upstreams`](#upstreams) entries, including skipped ones, minus any whose [`groups`](#send-each-team-to-its-own-upstream) list excludes the developer.

When the gateway returns an upstream's response, it keeps the upstream's status code. An Anthropic API upstream's error body reaches the developer unchanged.

Upstreams other than `provider: anthropic` can name your account IDs, role ARNs, and project IDs in their error text. The gateway records that full text in the [operational log](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#logs). The developer sees messages such as these from those upstreams:

* `400` or `413` in Anthropic's standard error envelope: the upstream's own message, such as `prompt is too long`. Claude Platform on AWS, Agent Platform, and Microsoft Foundry return this envelope for model API rejections.
* `400` or `413` in the provider's own shape: a `capability_rejected:` token. When the gateway can't classify the rejection, `upstream rejected the request` on a `400` or `request too large for this upstream` on a `413`.
* Any other status: generic per-status copy, such as `upstream rate limit exceeded` on a `429`.

For example, the gateway replaces Amazon Bedrock's `Input is too long for requested model.` with `capability_rejected: prompt_too_long`. Claude Code [compacts automatically](https://code.claude.com/docs/en/errors.md#prompt-is-too-long) on that token, as it does on `prompt is too long`.

Keeping a cloud upstream's `400` or `413` message, or replacing it with a `capability_rejected:` token, requires gateway v2.1.233 or later.

#### Anthropic API

The minimal Anthropic upstream is an API key from the [Claude Console](https://platform.claude.com):

```yaml theme={null}
upstreams:
  - provider: anthropic
    auth:
      api_key: ${ANTHROPIC_API_KEY}
    # OR an OAuth bearer (e.g. a Workload-Identity-Federation-exchanged token):
    #   oauth_token: ${file:/var/run/secrets/anthropic-oauth-token}
    # base_url: https://api.anthropic.com   # default
```

The two credential forms differ in the header they send:

* **`api_key`**: sends `x-api-key`
* **`oauth_token`**: sends `Authorization: Bearer`. Use the bearer form when your org issues short-lived tokens instead of long-lived API keys. The bearer is read once at startup, so refresh by remounting the secret and restarting.

To use Workload Identity Federation instead of a static key or bearer, [create a federation rule](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation). Then mount your workload's OIDC JWT as a file, such as a Kubernetes projected service-account token or a CI platform's id-token. The gateway exchanges the JWT for a short-lived bearer and refreshes it automatically.

```yaml theme={null}
upstreams:
  - provider: anthropic
    auth:
      federation_rule_id: ${ANTHROPIC_FEDERATION_RULE_ID}
      organization_id: ${ANTHROPIC_ORGANIZATION_ID}
      identity_token_file: /var/run/secrets/anthropic/id-token
      # workspace_id: wrkspc_...       # required if the rule covers >1 workspace
      # service_account_id: svac_...   # optional expected-target check
```

##### Per-user identity headers for a proxy you run

You can point a `provider: anthropic` upstream's `base_url` at a proxy you run instead of at the Anthropic API. To tell that proxy which developer sent each request, set `forward_user_identity: true` on that upstream. The proxy can then attribute spend per developer. Requires a gateway running Claude Code v2.1.233 or later.

For example, for a proxy at `upstream-gateway.internal.example.com`:

```yaml theme={null}
upstreams:
  - provider: anthropic
    base_url: https://upstream-gateway.internal.example.com
    auth:
      api_key: ${PROXY_KEY}
    forward_user_identity: true        # default false
```

The gateway adds these headers to every request it forwards to that upstream.

| Header | Value |
| - | - |
| `x-litellm-end-user-id` | The developer's email, when the IdP supplied one. |
| `x-claude-gateway-user-id` | The developer's IdP subject, from the token's `sub` claim. |
| `x-claude-gateway-user-email` | The developer's email, when the IdP supplied one. |

When the IdP token carries no email, the gateway sends only `x-claude-gateway-user-id` and omits the two email headers. If your IdP puts the email in a different claim, set [`oidc.email_claim`](#oidc) to that claim.

Your proxy doesn't receive the [`x-claude-code-*` headers](https://code.claude.com/docs/en/llm-gateway-protocol#request-headers) that Claude Code sends, such as `x-claude-code-session-id`. The gateway doesn't pass them to any upstream, so group requests by developer with the headers in the table above.

When your proxy answers `429` to a request that carried the developer's email, the gateway returns that response to the developer as-is instead of failing over to the next upstream, so your proxy's per-user budget or rate limit holds. The proxy's other responses follow the ordinary [failover rules](#upstreams). If a developer's IdP token carries no email, the gateway forwards their requests without the email headers, so a `429` to one of those requests counts as upstream capacity and fails over. Before v2.1.267 on the gateway server, every `429` failed over.

Set `forward_user_identity` only on an upstream whose `base_url` is a proxy you operate. The gateway sends developer emails to whatever server that `base_url` names. If the `base_url` is the Anthropic API, which is the default, the gateway refuses to start.

> [!NOTE]
>
> If you set `forward_user_identity` on an Amazon Bedrock upstream, the gateway exits at startup with `Unrecognized key(s) in object: 'forward_user_identity'`. If your proxy sits in front of Bedrock, list it as a `provider: anthropic` upstream instead. The gateway sends that upstream the Anthropic Messages format, so your proxy has to [translate requests for Bedrock](https://code.claude.com/docs/en/llm-gateway-protocol.md#format-mismatch-with-the-upstream). To name each developer to AWS instead, see [Per-developer AWS cost attribution](#per-developer-aws-cost-attribution).

#### Amazon Bedrock

To send inference through [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md), add a `bedrock` upstream with a region and AWS credentials:

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}                           # preferred: AWS default credential chain
    # OR explicit credentials:
    # auth:
    #   aws_access_key_id: ${AWS_AKID}
    #   aws_secret_access_key: ${AWS_SK}
    #   aws_session_token: ${AWS_ST}
    # OR a Bedrock API bearer token:
    # auth:
    #   aws_bearer_token: ${AWS_BEARER_TOKEN}
    # Override the bedrock-runtime endpoint for FIPS or VPC-endpoint deployments:
    # base_url: https://bedrock-runtime-fips.us-east-1.amazonaws.com
```

An empty `auth` block uses the AWS SDK's default credential chain: env vars, `~/.aws/credentials`, ECS task role, EC2 instance metadata, or IRSA on EKS. In production, give the gateway pod an IAM role instead of embedding static keys in a container image.

The AWS setup for an Amazon Bedrock upstream covers permissions, model access, credentials, and regions:

| Setup | How |
| - | - |
| IAM permissions | Grant the gateway's principal `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` on both the inference-profile ARNs and the underlying foundation-model ARNs. For the built-in catalog in US regions: `arn:aws:bedrock:<region>:<account>:inference-profile/us.anthropic.*` and `arn:aws:bedrock:*::foundation-model/anthropic.*`. Also grant `bedrock:CountTokens` on the foundation-model ARNs so the gateway can count input tokens. If you omit it, the gateway or Claude Code can send a billed model request to get a count. |
| Model access | Amazon Bedrock enables model access by default in commercial regions. The remaining account-level gate is Anthropic's one-time use case form: if no one in your AWS account has submitted it, open the Amazon Bedrock console, select an Anthropic model from the Model catalog, and complete the form. See [Submit use case details](https://code.claude.com/docs/en/amazon-bedrock.md#1-submit-use-case-details) for the AWS Organizations form and the permissions the submitter needs. |
| EKS (IRSA) | Create an IAM role with the policy above and a trust policy for your cluster's OIDC provider scoped to the gateway's service account. Annotate the service account with `eks.amazonaws.com/role-arn: arn:aws:iam::<acct>:role/claude-gateway`. `auth: {}` picks it up. |
| ECS / EC2 | Attach the IAM role to the task definition or instance profile. `auth: {}` picks it up. |
| Anywhere else | Pass credentials via the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` env vars, or set them explicitly in `auth:` with `${VAR}` expansion |
| Region | `region:` is the API endpoint region. Cross-region inference profiles route across the geo (US, EU, APAC). For non-US or [AWS GovCloud (US)](#aws-govcloud-us) regions, or provisioned-throughput ARNs, add a [`models:`](#models) block with the right per-upstream IDs. |

##### Apply an Amazon Bedrock guardrail

To apply an Amazon Bedrock guardrail to every inference request the gateway sends through a Bedrock upstream, add a `guardrail` block to that upstream. Requires Claude Code v2.1.281 or later on the gateway server.

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}
    guardrail:
      id: gr-abc123                    # guardrail ID or full ARN
      version: "1"                     # a published version number, or DRAFT
                                       # keep the quotes: a bare 1 fails at boot
```

Also grant `bedrock:ApplyGuardrail` on the guardrail to the principal that signs this upstream's requests: the gateway's AWS principal, or with [`assume_role`](#bedrock-in-another-aws-account) the role named in `role_arn`.

A guardrail affects other upstreams and requests in these ways:

* **Other `bedrock` upstreams**: set `guardrail` on every one or on none. The gateway refuses to start on a mix, because [failover](#multiple-upstreams) could otherwise send a request to a Bedrock upstream that has no guardrail.
* **Other providers**: the guardrail covers Bedrock upstreams only. The gateway sends requests to another provider in `upstreams` without the guardrail, or refuses to start if that provider is [`mantle`](#amazon-bedrock-mantle-endpoint).
* **Requests with an `amazon-bedrock-*` body field**: the gateway answers 400 when a `/v1/messages` request with a field such as `amazon-bedrock-guardrailConfig` reaches a Bedrock upstream that has `guardrail` set.

> [!WARNING]
>
> By default the gateway adds no input tags to prompts, so a guardrail filter that Amazon Bedrock applies only to tagged input doesn't run on traffic through the gateway. To add the tags, set [`input_tagging`](#add-guardrail-input-tags). For which filters depend on input tags, see [input tags](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-tagging.html) in the Amazon Bedrock documentation.

##### Add guardrail input tags

To have the gateway add the input tags that an Amazon Bedrock guardrail's [prompt attacks filter](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html) needs, set `input_tagging` in the `guardrail` block and restart the gateway. Set the same value on every `bedrock` upstream, or the gateway refuses to start. Requires Claude Code v2.1.316 or later on the gateway server. A gateway on a version that lacks the key exits at startup with `Unrecognized key(s) in object: 'input_tagging'`.

> [!WARNING]
>
> According to [Amazon Bedrock's documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-tagging.html), every filter in the guardrail stops evaluating untagged content once a request carries input tags. Try `input_tagging` on a test gateway before you set it on one that developers use.

`input_tagging` takes one of these values:

| `input_tagging` | Where the gateway tags text | After the guardrail blocks a prompt |
| :- | :- | :- |
| `last_message` | The `user` messages since Claude's last reply | In Claude Code, the next prompt can pass, and Claude then receives the blocked prompt as part of the conversation |
| `user_messages` | `user` messages | Later prompts in the session can be blocked as well, until the developer removes the blocked prompt |
| `all_messages` | `user` and `assistant` messages | Same as `user_messages` |
| `all_messages_and_system` | The system prompt and every message, including [mid-conversation system messages](https://code.claude.com/docs/en/llm-gateway-protocol.md#feature-pass-through) | Same as `user_messages` |

With `last_message`, if the `user` messages since Claude's last reply hold no text to tag, the gateway tags the mid-conversation system messages since that reply instead. A tool call counts as a reply.

Amazon Bedrock's guidance for the prompt attacks filter is to [tag user input so that the system prompt is excluded](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html). If you set `all_messages_and_system`, a filter that flags Claude Code's own system prompt can block requests.

The example below tags text in every `user` message:

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}
    guardrail:
      id: gr-abc123
      version: "1"
      input_tagging: user_messages
```

`user` messages can also hold text that Claude Code adds, such as [system reminders](https://code.claude.com/docs/en/glossary.md#system-reminder), so check on the test gateway that ordinary requests aren't blocked.

In Anthropic's testing, a tagged session kept its [prompt cache](https://code.claude.com/docs/en/prompt-caching.md) reads from one prompt to the next, and the tags added no input tokens.

##### What input tags don't cover

No `input_tagging` value stops a developer who deliberately puts text where no tag goes. Don't count on the guardrail to evaluate these parts of a request:

* **Content the gateway doesn't tag**: messages that your `input_tagging` value leaves out, tool definitions, tool call inputs, images, and PDFs, among others. Unless you set `all_messages_and_system`, the system prompt is untagged too.
* **Tool results**: these hold what Claude's tools return, such as file contents and web pages. In Anthropic's testing, a word filter didn't evaluate them, with or without tags.

If your AWS account or organization enforces a guardrail, see [Amazon Bedrock's documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html) for how that guardrail treats input tags.

##### Log which guardrail filter fired

To find out which Amazon Bedrock guardrail filter blocked a developer's request, set `guardrail_trace: true` on the Bedrock upstream, restart the gateway, and have the developer send the request again. Then find the request's `guardrail.trace` event in the [audit log](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#logs). Requires Claude Code v2.1.314 or later on the gateway server.

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}
    guardrail:
      id: gr-abc123
      version: "1"
    guardrail_trace: true              # default false; beside guardrail, not inside it
```

The gateway writes a `guardrail.trace` event, without the matched text, when a filter fired or the guardrail's action is `INTERVENED`. Find the developer's events by `email` or `sub`. One streamed request can produce several events, and one of them can have an empty `filters` list, so read every event that has the same `request_id`.

A `guardrail.trace` event has these fields:

| Field | What it holds |
| - | - |
| `request_id` | The request's ID |
| `sub`, `email` | The developer's user ID and email |
| `upstream` | The upstream the reply came from |
| `action` | The guardrail's action, such as `INTERVENED` |
| `filters` | The filters that fired. The list is empty when AWS sends no filter detail |
| `filters[].side` | `input` or `output` |
| `filters[].guardrail` | The guardrail's ID |
| `filters[].policy` | The Bedrock policy and list, such as `contentPolicy.filters` or `sensitiveInformationPolicy.piiEntities` |
| Other `filters[]` fields | An entry can also carry fields such as `action`, `name`, `type`, `confidence`, `filterStrength`, `score`, and `threshold` |

The event leaves out the text a filter matched, including the `match` field of Bedrock's trace. Developers don't receive Bedrock's trace data, because the gateway removes it from each reply, streamed or not.

If a client sends an `amazon-bedrock-*` field in a `/v1/messages` request body, the gateway answers 400 on an upstream that sets `guardrail_trace`.

##### AWS GovCloud (US)

To use Amazon Bedrock in AWS GovCloud (US), change the upstream's region, your model IDs, and your IAM permissions. In GovCloud, use `us-gov.` inference profiles in place of the `us.` profiles in the gateway's built-in catalog.

1. Set the upstream's `region` field to `us-gov-west-1` or `us-gov-east-1`.
2. Run `aws bedrock list-inference-profiles --region <region>` to see the profiles your account has.
3. List each model you serve in the [`models`](#models) block with its `us-gov.` profile in the `upstream_model` field, keyed by the upstream's name, such as `bedrock: us-gov.anthropic.claude-sonnet-5` for an upstream with no `name` field.
4. Set `auto_include_builtin_models: false` to expose only the models you list.
5. In the [IAM permissions](#amazon-bedrock), write `arn:aws-us-gov:` for `arn:aws:` and `us-gov.anthropic.*` for `us.anthropic.*`.
6. Check that your `models` block includes Claude Code's default model and its [Haiku model for background tasks](https://code.claude.com/docs/en/llm-gateway-protocol.md#requests-and-defaults-by-connection-method). If it omits either one, add a policy as described after these steps.

Your first [policy](#managed) can [turn off settings from other managed sources](#precedence-with-other-managed-sources). To add the policy from step 6, follow these steps:

1. Set the policy's `availableModels` key to the `id` of each entry in your `models` block.
2. [Have sessions start on a model the policy allows](#start-sessions-on-a-model-the-policy-allows).

To use the FIPS endpoint, set the upstream's `base_url` field to `https://bedrock-runtime-fips.<region>.amazonaws.com`, because `AWS_USE_FIPS_ENDPOINT=true` doesn't move model requests.

> [!WARNING]
>
> If the gateway also has upstreams outside GovCloud, a developer's whole conversation can go to one of them without notice. To prevent that, give every upstream a [`groups` list](#send-each-team-to-its-own-upstream), and keep each developer's groups on upstreams that are all inside or all outside GovCloud. Requires v2.1.314 or later on the gateway server.

##### Bedrock in another AWS account

Set `assume_role` on a Bedrock upstream and the gateway uses its own AWS identity only to call `sts:AssumeRole` on a role you name, which can be in a different AWS account from the gateway. Every Bedrock request from that upstream is signed with the one-hour credentials STS returns, so no long-lived access key crosses accounts.

Requires a gateway running Claude Code v2.1.281 or later. An earlier gateway refuses to start when it finds the key.

```yaml theme={null}
upstreams:
  - name: bedrock-isolated
    provider: bedrock
    region: us-east-1
    auth: {}                           # the gateway's own role: it only calls STS
    assume_role:
      role_arn: arn:aws:iam::222222222222:role/claude-gateway-bedrock
      # external_id: ${BEDROCK_ROLE_EXTERNAL_ID}   # when the role's trust policy requires one
```

The `assume_role` block takes three keys:

| Key | Meaning |
| - | - |
| `role_arn` | The IAM role the gateway assumes, as an `arn:aws:iam::` or `arn:aws-us-gov:iam::` ARN. Give it the [Bedrock permissions](#amazon-bedrock) this upstream needs, `bedrock:CountTokens` included, plus `bedrock:ApplyGuardrail` when the upstream sets `guardrail`. |
| `external_id` | Optional. Sent as the external ID on every `sts:AssumeRole` call. Set it when the role's trust policy requires one, and quote it if it's all digits. |
| `session_name` | Optional. `email` or `sub` gives each developer their own session: see [Per-developer AWS cost attribution](#per-developer-aws-cost-attribution). Unset, every request uses one session named `claude-apps-gateway`. |

The role's trust policy names the gateway's own principal, such as its IRSA or ECS task role. That principal needs `sts:AssumeRole` on the role and no Bedrock permission of its own. Drop the `Condition` if you set no `external_id`.

```json theme={null}
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:role/claude-gateway" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "your-external-id" } }
  }]
}
```

* If STS refuses or is unreachable, the gateway doesn't send the request with the upstream's own credentials. It logs the STS error with what to check, then tries the next upstream you listed. [Upstream error messages](#upstream-error-messages) covers what the client receives when no upstream succeeds. A later upstream without `assume_role` would serve the request with its own credentials, so list one only if that is what you want.
* The gateway calls the regional STS endpoint `sts.<region>.amazonaws.com`, which its network must reach. For the FIPS endpoint, set `AWS_USE_FIPS_ENDPOINT=true` in the gateway's environment rather than `use_fips_endpoint` in an AWS config file.
* `assume_role` needs SigV4 source credentials: the gateway refuses to start when it's set beside `aws_bearer_token`.
* Without a [`groups` list](#send-each-team-to-its-own-upstream), every developer the gateway admits can use this upstream. To limit which models a developer can use, set `availableModels` in a [`managed`](#managed) policy.
* To keep a model served through the role from also being served from another account, give it a custom id whose `upstream_model` map has only this upstream's name. For such an id the gateway skips every other upstream, so neither the request nor the token count for an aborted request can fail over to another account.
* A request for a built-in model name can still [reach this upstream](#multiple-upstreams), and the gateway signs it with the same role. List this upstream last unless its account should also serve those models.

This example gives one model a custom id that only the isolated upstream serves:

```yaml theme={null}
models:
  - id: restricted-claude-opus-4-8      # a custom id, not a built-in model name
    upstream_model:
      bedrock-isolated: us.anthropic.claude-opus-4-8   # the only upstream that serves it
```

##### Per-developer AWS cost attribution

By default the gateway signs Bedrock requests with one credential, so AWS sees all developers' requests under a single IAM principal. Add `session_name: email` to the [`assume_role`](#bedrock-in-another-aws-account) block and the gateway signs each developer's model requests with their own assumed-role session, named by their email. The role can be in the gateway's own account.

Requires a gateway running Claude Code v2.1.281 or later. [Cost attribution on AWS](https://code.claude.com/docs/en/claude-apps-gateway-on-aws.md#cost-attribution) covers the IAM role and where AWS billing shows the sessions.

> [!NOTE]
>
> For per-developer attribution, set `assume_role` with `session_name` on every `bedrock` and [`mantle`](#amazon-bedrock-mantle-endpoint) upstream except those that use `aws_bearer_token`. Those [can't take `assume_role`](#bedrock-in-another-aws-account), so their requests stay under one principal.

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}                           # the gateway's own role: it only calls STS
    assume_role:
      role_arn: arn:aws:iam::123456789012:role/claude-gateway-bedrock-user
      session_name: email              # or sub
```

Token-counting calls, and the one-token request that the gateway sends when it can't count, appear in AWS under the session `claude-apps-gateway`. In session names, a character other than ASCII letters, digits, and `_+,.@-` appears as `=XX` hex per UTF-8 byte. A name longer than 64 characters becomes a prefix plus a hash.

To name sessions by user ID, set `session_name: sub`. If a developer's token lacks the claim that `session_name` names, their requests aren't sent through this upstream, and the operator log says to switch to `sub` or set [`oidc.email_claim`](#oidc).

#### Amazon Bedrock Mantle endpoint

The `mantle` provider sends inference to Amazon Bedrock's [Mantle endpoint](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint). It requires Claude Code v2.1.283 or later on every gateway replica.

The example below puts Mantle first, with an Amazon Bedrock upstream behind it to serve every model the `models` field leaves out:

```yaml theme={null}
upstreams:
  - provider: mantle
    region: us-east-1
    models: [claude-opus-4-7, claude-haiku-4-5]   # required
    auth: {}                           # AWS default credential chain
  - provider: bedrock
    region: us-east-1
    auth: {}
```

The table below lists the fields specific to a `mantle` upstream.

| Field | Required | Description |
| - | - | - |
| `region` | Yes | AWS region. The gateway derives the endpoint from it as `https://bedrock-mantle.<region>.api.aws/anthropic`. |
| `models` | Yes | The models your AWS account has been granted on Mantle, named as clients send them, such as `claude-haiku-4-5`. Only these go to this upstream, and every other model skips to the next one. |
| `auth` | No | Takes the same keys as the [Amazon Bedrock](#amazon-bedrock) upstream's `auth` block. |
| `assume_role` | No | The role that this upstream's requests go through, with the same keys as [on a `bedrock` upstream](#bedrock-in-another-aws-account), including `session_name` for [per-developer attribution](#per-developer-aws-cost-attribution). Requires a gateway running Claude Code v2.1.318 or later. An earlier gateway exits at startup with `Unrecognized key(s) in object: 'assume_role'`. |
| `base_url` | No | Override the derived endpoint. Keep the `/anthropic` path at the end. |

Grant [Mantle's IAM actions](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint) to this upstream's `assume_role` role if you set one, otherwise to the upstream's AWS identity.

For a Mantle model ID that the gateway doesn't know, add an entry to the top-level [`models:`](#models) block whose `upstream_model` maps this upstream's name to that ID. Then put that entry's `id` in this upstream's `models` field too.

> [!WARNING]
>
> The gateway doesn't apply a [Bedrock guardrail](#apply-an-amazon-bedrock-guardrail) to requests it sends to Mantle. It refuses to start if you list a `mantle` upstream while any `bedrock` upstream sets `guardrail`.

For what Mantle's own error responses mean, see [Mantle endpoint errors](https://code.claude.com/docs/en/amazon-bedrock.md#mantle-endpoint-errors).

#### Claude Platform on AWS

Claude Platform on AWS serves the first-party Anthropic API on AWS infrastructure at `aws-external-anthropic.<region>.api.aws`. It uses first-party model IDs, honors `anthropic-beta` headers as sent, and serves `count_tokens`, so none of the Bedrock-specific translation applies. The `anthropicAws` provider requires Claude Code v2.1.198 or later; earlier gateway releases reject it at boot.

For the client-side deployment of the same platform, see [Claude Code on Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md). The gateway-side upstream:

```yaml theme={null}
upstreams:
  - provider: anthropicAws
    region: us-east-1
    workspace_id: wrkspc_...
    auth:
      api_key: ${ANTHROPIC_AWS_API_KEY}   # sent as x-api-key
    # OR SigV4 via the AWS default credential chain:
    # auth: {}
    # OR explicit SigV4 credentials:
    # auth:
    #   aws_access_key_id: ${AWS_ACCESS_KEY_ID}
    #   aws_secret_access_key: ${AWS_SECRET_ACCESS_KEY}
    # Override the derived endpoint:
    # base_url: https://aws-external-anthropic.us-east-1.api.aws
```

The platform runs in a separate AWS account from Amazon Bedrock and signs SigV4 requests for its own service name, `aws-external-anthropic`, so a Bedrock-scoped IAM role doesn't authorize it. An API key in `auth.api_key` takes precedence when SigV4 credentials are also set. An empty `auth` block uses the AWS SDK's default credential chain, the same chain the [Amazon Bedrock](#amazon-bedrock) upstream uses.

| Field | Required | Description |
| - | - | - |
| `region` | Yes | AWS region, lowercase letters, digits, and hyphens. The gateway derives the endpoint from it as `https://aws-external-anthropic.<region>.api.aws`. |
| `workspace_id` | Yes | Sent as a header on every request; the platform requires it |
| `auth.api_key` | No | API key for the platform, sent as `x-api-key`. Not a bearer token: the two auth modes are an API key or SigV4. |
| `auth.aws_access_key_id` / `auth.aws_secret_access_key` | No | Explicit SigV4 credentials. Setting one without the other fails at boot. `auth.aws_session_token` is accepted alongside them. |
| `base_url` | No | Override the derived endpoint |

Because the platform resolves first-party model IDs, most built-in models route to it with no [`models:`](#models) block. To offer [Opus 5.6 or Sonnet 5.6](#offer-a-later-opus-or-sonnet), add the block. In each entry's `upstream_model` map, set the `anthropicAws` key to the first-party ID.

#### Claude Models on Google Cloud (Anthropic managed)

Claude Models on Google Cloud (Anthropic managed) is the Anthropic-operated Claude API, reached through your Google Cloud project. To send model requests to it, add an upstream with the `anthropicGoogleCloud` provider.

Before you add the upstream, upgrade your gateway replicas to Claude Code v2.1.307 or later and [set up the service in a Google Cloud project](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account). Grant `roles/claude.user` on that project to the identity that the gateway's Google credentials resolve to.

This example authenticates with Application Default Credentials:

```yaml theme={null}
upstreams:
  - provider: anthropicGoogleCloud
    project_id: example-prod
    workspace_id: wrkspc_01ABCDEFGHIJKLMN
    auth: {}                           # Google credentials, not an API key; {} uses Application Default Credentials
    # OR the path to a service account key file:
    # auth: { service_account_json: /secrets/sa.json }
```

Both `project_id` and `workspace_id` are required: `project_id` is the ID of the project where you set up the service, and you can [find the `wrkspc_` ID](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id) in the Claude Console.

#### Google Cloud Agent Platform

To send model requests to Google Cloud's Agent Platform, add an upstream with the `vertex` provider. For the client-side setup, see [Claude Code on Google Cloud](https://code.claude.com/docs/en/google-vertex-ai.md).

In this example, the empty `auth` block uses Application Default Credentials:

```yaml theme={null}
upstreams:
  - provider: vertex
    region: us-east5
    project_id: example-prod
    auth: {}                           # preferred: Application Default Credentials
    # OR a service account key file:
    # auth: { service_account_json: /secrets/sa.json }
    # Override the aiplatform endpoint for Private Service Connect:
    # base_url: https://us-east5-aiplatform-<endpoint-name>.p.googleapis.com/v1
```

Set `region: global` to use the [global endpoint for Google Cloud's Agent Platform](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/locations) instead of a regional one. Google then routes each request to an available region, so you don't track per-region model availability. Setting a specific region pins every request to it.

In Google Cloud, set up permissions, model access, and credentials for an Agent Platform upstream:

| Setup | How |
| - | - |
| IAM permissions | Grant the gateway's service account `roles/aiplatform.user` on the project, or a custom role with `aiplatform.endpoints.predict`. Enable Google Cloud's Agent Platform API (`aiplatform.googleapis.com`). |
| Model access | In Model Garden, enable the Claude models for your project. They publish to specific regions; check the model card for supported regions. |
| GKE (Workload Identity) | Bind a GCP service account to the gateway's Kubernetes service account and annotate the KSA with `iam.gke.io/gcp-service-account: claude-gateway@<proj>.iam.gserviceaccount.com`. `auth: {}` picks it up. |
| Cloud Run / GCE | Set the service's service account to one with `roles/aiplatform.user`. `auth: {}` picks it up. |
| Anywhere else | `auth: { service_account_json: /secrets/sa.json }`, the path to a JSON key file mounted as a secret. The field takes a file path, not the key contents, so no `${file:…}` expansion is involved. |
| Anywhere else, with Workload Identity Federation | Set up [Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation), then create a credential configuration file with [`gcloud iam workload-identity-pools create-cred-config`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workload-identity-pools/create-cred-config). Put the file on the gateway, set `GOOGLE_APPLICATION_CREDENTIALS` to its path, and use `auth: {}`. If you chose a token file as the credential source, refresh that file before its token expires. |

#### Microsoft Foundry

For the client-side Microsoft Foundry deployment, see [Claude Code on Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md). The gateway-side upstream:

```yaml theme={null}
upstreams:
  - provider: foundry
    resource: example-foundry              # https://example-foundry.services.ai.azure.com
    auth: { use_azure_ad: true }        # preferred: DefaultAzureCredential / Managed Identity
    # OR an API key:
    # auth:
    #   api_key: ${FOUNDRY_API_KEY}
```

`use_azure_ad: true` resolves through `DefaultAzureCredential`: Managed Identity on AKS, ACI, or App Service; the Azure CLI; or environment credentials. API keys work but are project-wide and don't rotate automatically. Microsoft Foundry's endpoint is derived from `resource:`; set the optional `base_url` to override it for sovereign clouds such as Azure Government.

| Setup | How |
| - | - |
| RBAC | Grant the gateway's identity the `Foundry User` or `Cognitive Services User` role on the Microsoft Foundry resource |
| Deployments | Microsoft Foundry uses admin-chosen deployment names, not canonical model IDs. Add a [`models:`](#models) block mapping each canonical ID to your deployment name. |
| AKS (workload identity) | Federate a User-Assigned Managed Identity with the cluster's OIDC issuer and bind it to the gateway's service account. `use_azure_ad: true` picks it up via `WorkloadIdentityCredential`. |
| ACI / App Service | Enable system-assigned or user-assigned managed identity on the resource. `use_azure_ad: true` picks it up. |
| Anywhere else | `auth: { api_key: "${FOUNDRY_API_KEY}" }`. Quote `${…}` inside `{ }`. |

#### Static headers on upstream requests

To add fixed headers to the requests the gateway sends to one upstream, set `headers:` on that upstream. Use it when a proxy you run in front of the provider routes or attributes traffic by a header. The provider receives the headers too unless your proxy removes them.

`headers:` requires Claude Code v2.1.277 or later on every gateway replica.

This example reaches a `provider: vertex` upstream through a proxy at `upstream-proxy.internal.example.com`. It sets the `x-source` header the proxy reads, and sends a token from the `PROXY_TOKEN` environment variable as `x-proxy-token`:

```yaml theme={null}
upstreams:
  - provider: vertex
    region: us-east5
    project_id: example-prod
    base_url: https://upstream-proxy.internal.example.com/v1
    auth: {}
    headers:
      x-source: claude-apps-gateway
      x-proxy-token: ${PROXY_TOKEN}
```

Values are printable ASCII text with no space at either end. Quote a number, `true`, or `false` so YAML reads it as text.

To keep a secret out of the config file, use [secret expansion](#secret-expansion) to load the value from an environment variable with `${VAR}` or from a file with `${file:/path}`. A `${VAR}` that resolves to an empty value stops the gateway from starting.

This table shows which requests to an upstream carry its headers:

| Request the gateway sends to this upstream | Carries `headers:` |
| - | - |
| `/v1/messages`, streaming or not, on any provider, and `/v1/messages/count_tokens` on a provider other than `bedrock` | Yes |
| A request that failed over from another upstream | Yes, this upstream's `headers:` only |
| Amazon Bedrock's `CountTokens` call, for `/v1/messages/count_tokens` and for a request the client abandoned | No. Have your proxy pass `/model/{id}/count-tokens` without these headers |
| The Workload Identity Federation token exchange | No |

On an Amazon Bedrock or Claude Platform on AWS upstream that signs requests with AWS SigV4, these headers are part of the signature, so your proxy must pass them through unchanged.

If you use a name the gateway reserves, it refuses to start, and the startup error names the header. Reserved names include:

* `authorization` and `x-api-key`
* `host`, `content-type`, and `user-agent`
* Any name starting with `anthropic-`, `x-goog-`, `x-amz-`, or `x-amzn-`

#### Multiple upstreams

To fail over across regions, accounts, or providers, list more than one upstream. The gateway tries them in order and moves to the next one on [a response that fails over](#upstreams). Multiple upstreams of the same provider must set a distinct `name:`.

While an upstream is down, every request that reaches it still tries it and waits for it to fail before moving on.

The gateway waits this long for a response to start:

* **`provider: anthropic` upstreams**: [`timeouts.upstream_ttfb_ms`](#http-tuning), 120 seconds by default
* **Other providers**: up to one hour. To shorten that wait for streaming requests, set `timeouts.upstream_ttfb_ms` on gateway v2.1.295 or later. Non-streaming model requests wait up to one hour either way

This example routes a provisioned-throughput Amazon Bedrock allotment first, overflows to on-demand and a second account, and falls back to the Anthropic API last:

```yaml theme={null}
upstreams:
  # Primary: provisioned throughput in your home region.
  - name: bedrock-pt
    provider: bedrock
    region: us-east-1
    auth: {}
  # Overflow: on-demand cross-region.
  - name: bedrock-od
    provider: bedrock
    region: us-west-2
    auth: {}
  # Different account: a separate Bedrock allotment via static keys.
  - name: bedrock-acct2
    provider: bedrock
    region: us-east-1
    auth:
      aws_access_key_id: ${ACCT2_AKID}
      aws_secret_access_key: ${ACCT2_SK}
  # Last resort: direct Anthropic API.
  - name: anthropic-fallback
    provider: anthropic
    auth:
      api_key: ${ANTHROPIC_API_KEY}

# Per-upstream model IDs are keyed on the upstream's `name:`.
models:
  - id: claude-opus-4-8
    label: Claude Opus 4.8
    upstream_model:
      bedrock-pt: arn:aws:bedrock:us-east-1:111111111111:provisioned-model/abcdef
      bedrock-od: us.anthropic.claude-opus-4-8
      bedrock-acct2: us.anthropic.claude-opus-4-8
      anthropic-fallback: claude-opus-4-8
```

Common routing choices map to these settings:

| Lever | How |
| - | - |
| Different regions | One Amazon Bedrock upstream per region, each with its own `region:`. For non-US or [AWS GovCloud (US)](#aws-govcloud-us) regions, use a [`models:`](#models) block. |
| Different accounts | One Amazon Bedrock upstream per account. The default chain (`auth: {}`) uses the pod's identity; for a second account, add [`assume_role`](#bedrock-in-another-aws-account) to reach it with short-lived credentials, or set explicit credentials or a bearer token in `auth:`. |
| Different teams | Give each team's upstream a `groups` list, so that only developers in those IdP groups reach it. See [Send each team to its own upstream](#send-each-team-to-its-own-upstream). |
| Provisioned throughput | Map the model to the provisioned-throughput ARN in `models:` for that upstream's name. Other upstreams keep the on-demand ID, so provisioned capacity is exhausted before failing over. |
| VPC / FIPS endpoints | Set `base_url:` on the upstream to your VPC endpoint or FIPS endpoint URL |
| Model-scoped routing | A custom model `id`, one that isn't a built-in Claude model, skips the upstreams absent from its `upstream_model:` map. An upstream with a `models` list, which a [`mantle` upstream](#amazon-bedrock-mantle-endpoint) must have, is tried only for those models. |
| Built-in model routing | On an upstream with no `models` or `groups` list, the gateway tries built-in models in order and uses the provider's default ID where the `upstream_model:` map has no entry. For a built-in model the provider has a default ID for, the map changes which ID an upstream receives rather than whether it is tried. |

Failing over between cloud providers, or to the direct Anthropic API, changes which agreement, geography, and other terms govern the request.

#### Send each team to its own upstream

To send each team's requests to its own AWS account or Google Cloud project, list one upstream per team and give each one a `groups` list. Only developers in a listed IdP group reach that upstream, on the first try and on [failover](#multiple-upstreams). Every provider takes `groups`. Requires Claude Code v2.1.314 or later on every gateway replica.

This example gives the `payments-eng` and `search-eng` groups an AWS account each, and adds an upstream with no `groups` list that every developer can use:

```yaml theme={null}
upstreams:
  - name: bedrock-payments
    provider: bedrock
    region: us-east-1
    auth: {}
    assume_role:
      role_arn: arn:aws:iam::111111111111:role/claude-gateway-bedrock
    groups: [payments-eng]
  - name: bedrock-search
    provider: bedrock
    region: us-east-1
    auth: {}
    assume_role:
      role_arn: arn:aws:iam::222222222222:role/claude-gateway-bedrock
    groups: [search-eng]
  - name: bedrock-shared               # no groups: open to everyone, so listed last
    provider: bedrock
    region: us-east-1
    auth: {}
```

With the example config, each developer's requests start at the first upstream in their row and move to the next on failover:

| Developer's groups | Upstreams, in order |
| - | - |
| `payments-eng` | `bedrock-payments`, then `bedrock-shared` |
| `search-eng` | `bedrock-search`, then `bedrock-shared` |
| `payments-eng` and `search-eng` | `bedrock-payments`, then `bedrock-search`, then `bedrock-shared` |
| Neither | `bedrock-shared` |

When a team's upstream denies the requested model with a `403` that [fails over](#upstreams), the gateway tries the next upstream in that team's row that serves the model.

To keep the team on one upstream, give every upstream a `groups` list, and make sure no other upstream lists a group the team's developers are in. That team then has no failover, and requests from developers in no listed group [fail with a `400`](#what-happens-when-a-developer-is-in-no-listed-group).

To get each developer to the upstream you intend, write entries that match exactly and put open upstreams last:

* **Entries**: write each group exactly as your IdP sends it in the [groups claim](#oidc), which [`match.groups`](#managed) also reads. The gateway doesn't check entries against your IdP, so a misspelled group loads without a warning.
* **Order**: put an upstream that has no `groups` list last. It serves everyone, so listed earlier it takes a team's requests ahead of that team's own upstream.

To offer a model that only one team's upstream has, list it in [`models`](#models) under a custom ID that maps to that upstream alone. If the gateway also offers its built-in ID, other developers can [start on it by default](#which-opus-and-sonnet-versions-developers-get), and their requests can fail.

> [!WARNING]
>
> Before you roll back to a gateway earlier than v2.1.314, remove each upstream that has a `groups` list and every `upstream_model` key or pricing override that names it. Keep at least one upstream. With only the `groups` key gone, that upstream is open to every developer. A key or override that still names a removed upstream stops the gateway from starting, with `references unknown upstream`.

##### What happens when a developer is in no listed group

If every upstream has a `groups` list, a developer in none of those groups sees this error, and the gateway contacts no provider:

```text theme={null}
API Error: 400 you aren't in a group that can use this gateway. Ask your administrator to add you to one
```

Add the developer to a listed group in your IdP, or add an upstream with no `groups` list.

The gateway reads a developer's groups again at each token refresh. If your IdP omits groups from a refresh, the developer then has none, and the session ends if you set [`oidc.allowed_groups`](#oidc). Otherwise, their requests move to an upstream with no `groups` list, or fail with that error when every upstream has one.

If your IdP's userinfo endpoint returns the groups claim and `oidc.google_groups` isn't set, set [`oidc.userinfo_fallback`](#oidc) to `true` to fill in the groups from there.

## Optional sections

A `gateway.yaml` file can also include these sections.

### `login_notice`

To show developers a notice when they sign in, set the top-level `login_notice` key to the notice text, up to 500 characters. This example says who the gateway is for and where to ask for access:

```yaml theme={null}
login_notice: This gateway is for Example Corp staff. For access questions, email it-help@example.com.
```

Developers see the text under `Notice from <gateway hostname>` on the gateway's verification page in the browser and on the interactive sign-in screen in the terminal. The notice appears before sign-in, so anyone who can reach the gateway can read it.

Requires Claude Code v2.1.319 or later on every gateway replica, and also on the developer's machine for the terminal screen.

### `admin`

Optional. Enables `/v1/organizations/spend_limits`, which mirrors Anthropic's public Admin API, and per-developer spend enforcement on `/v1/messages`. See [Spend limits](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md) for how caps are set and enforced; this section covers the `gateway.yaml` keys that turn the feature on and tune it.

```yaml theme={null}
admin:
  # Named static API keys for the admin endpoints, sent as x-api-key.
  # The id appears in the audit log as admin-key:<id> so each key is
  # attributable. Array for rotation: add the new key, roll clients,
  # remove the old.
  write_keys:
    - { id: terraform, key: "${GATEWAY_ADMIN_WRITE_KEY_TF}" }
    - { id: ci,        key: "${GATEWAY_ADMIN_WRITE_KEY_CI}" }
  read_keys:
    - { id: reporting, key: "${GATEWAY_ADMIN_READ_KEY}" }
  # IdP groups granted full admin via the normal gateway JWT (no API key).
  admin_groups: [platform-finops]
  blocked_message: request an increase at https://go.example.com/claude-limits
  # Try eng-platform's pooled budget first, then eng-all's, then any other group's.
  pooled_conflict_rule: priority_list
  pooled_priority_order: [eng-platform, eng-all]
```

The `admin` block takes these fields:

| Field | Required | Description |
| - | - | - |
| `write_keys` | No | Array of `{id, key}`. An `x-api-key` matching one of these can list, set, and delete spend limits. Key values must be at least 32 characters; `id`s must be unique across `read_keys` and `write_keys`. |
| `read_keys` | No | Array of `{id, key}`. Read-only: every `GET` endpoint, including listing caps, fetching one by ID, and reading [`/effective`](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits#%2Feffective) and [`/audit`](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits#%2Faudit). |
| `admin_groups` | No | IdP group names. A gateway JWT whose `groups` claim includes one of these has full admin access, read and write, and audits as `oidc:<sub>`. Use this for human admins; use API keys for machines. An empty entry in this list stops the gateway at boot. See [Matcher values that stop the gateway at boot](#matcher-values-that-stop-the-gateway-at-boot). |
| `blocked_message` | No | Appended verbatim to the `429 billing_error` a blocked developer sees. Write the whole instruction, such as a URL or a Slack channel. When unset, the gateway sends only the default message. See [How enforcement works](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md#how-enforcement-works). |
| `audit_retention_days` | No | Default `365`. Older `admin_audit` rows are swept. |
| `spend_retention_months` | No | Default `13`. `spend` counter rows older than this are swept. The default keeps a full year plus the current partial month for year-over-year reporting. |
| `identity_retention_days` | No | Default `90`. Last-seen TTL for `principal_emails` rows, which hold each developer's email, display name, and groups (PII). Deliberately shorter than spend retention so a deprovisioned identity ages out while its spend counters remain. |
| `group_limit_mode` | No | `min` (default) or `max`. When a developer is in several groups with caps, `min` enforces the most restrictive and `max` the least. Used by both enforcement and `/effective`. |
| `pooled_conflict_rule` | No | `default_order` (default) or `priority_list`. The order the gateway tries a developer's pooled budgets in. See [Pooled budget order](#pooled-budget-order). Requires v2.1.319 or later. |
| `pooled_priority_order` | With `priority_list` | Up to 50 group names, each listed once and spelled as your IdP sends it. The groups whose pooled budgets the gateway tries first. See [Pooled budget order](#pooled-budget-order). Requires v2.1.319 or later. |
| `billing_group_tag` | No | A short label, such as `team`. Turns on [logging spend by group](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md#log-spend-by-group). Requires v2.1.327 or later. |

#### Pooled budget order

A pooled budget is one monthly limit that a whole group spends against. To set one, add `pooled_budget` to the [request that sets the group's monthly cap](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md#set-a-cap), as in `"pooled_budget": {"amount": "500000"}` for \$5,000. The request also takes the group's `scope`, `"period": "monthly"`, and `amount`, which stays each member's own cap.

For a developer in several such groups, each request counts against the first budget whose spend is below its limit, and is refused when every budget is used up. `pooled_conflict_rule` sets the order the gateway tries the budgets in:

* **`default_order`**: the largest limit first, and equal limits in ascending group-name order
* **`priority_list`**: the budgets of the groups in `pooled_priority_order`, in list order, then the other groups' budgets by group name

If you list groups without `pooled_conflict_rule: priority_list`, the gateway ignores the list and logs a warning at boot.

### `enforcement`

The `enforcement` block controls how spend-limit checks behave when the store is unavailable.

| Field | Required | Description |
| - | - | - |
| `fail_closed_on_error` | No | Default `false`. Spend enforcement fails open on a Postgres outage, so inference stays up. Set `true` to fail closed: over-cap developers are blocked, but so is everyone else if the store is unreachable. Setting `true` requires an [`admin:`](#admin) block. |

### `pricing`

The `pricing` block tells the spend meter what to charge instead of USD list price, so caps and [`/effective`](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits#%2Feffective) reflect your contracted rates. Amounts stay in USD and remain an estimate.

The block has two prerequisites:

* Claude Code v2.1.227 or later on the gateway server. Earlier versions reject the unknown key at boot.
* An [`admin:`](#admin) block or, in v2.1.268 or later, a [`managed:`](#managed) block with at least one policy.

This example sets Sonnet 4.6 rates for the `bedrock-eu` upstream, then meters every amount at 85%:

```yaml theme={null}
pricing:
  multiplier: 0.85
  overrides:
    - upstream: bedrock-eu
      model: claude-sonnet-4-6
      input: 3.30
      output: 16.50
      cache_read: 0.33
      cache_write: 4.125
```

The block takes two fields:

| Field | Required | Description |
| - | - | - |
| `multiplier` | No | Default `1`. The meter multiplies every metered amount by this, whether list-priced or overridden, so `0.85` bills 85% of the price. Must be greater than 0 and at most 10, and a value above 1 is a [markup](#mark-prices-up). |
| `overrides` | No | Rows of `{upstream, model, input, output, cache_read, cache_write_5m, cache_write_1h}` in USD per million tokens. Each rate must be greater than 0 and at most 10000. |

Each `overrides` row needs all five rates, except that the legacy `cache_write` fills in whichever cache write rate isn't set. Before v2.1.334, use `cache_write` in place of the two cache write keys.

To set Haiku 5.5's [long-prompt rates](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md#long-prompt-rates), add a `long_prompt` block to its row, containing `above_prompt_tokens: 100000`, `input`, `output`, `cache_read`, `cache_write_5m`, and `cache_write_1h`. Requires v2.1.334 or later.

#### How the meter matches an override row

An override row replaces list price for one model on one upstream. Set the `upstream` field to an [`upstreams[].name`](#upstreams) value. For per-region rates, give each region its own named upstream and one row per upstream.

In the `model` field, write one of these:

* **A built-in ID**, such as `claude-sonnet-4-6`: covers every dated form, regional Amazon Bedrock form, or Google Cloud's Agent Platform form the meter prices as that model
* **Any other string**, such as an alias or an inference-profile ARN: matches the ID the client sent or the string sent upstream, case-insensitively

Two rows for one upstream that name the same model fail boot. That includes two spellings of one built-in model, such as `claude-sonnet-4-6` and `us.anthropic.claude-sonnet-4-6`.

Where other rows overlap, the meter picks the most specific one, in this order:

1. The row whose `model` is the exact string sent upstream
2. The row matching the exact ID the client sent
3. The row naming the built-in model

A row's rates also replace the higher [fast mode](https://code.claude.com/docs/en/fast-mode.md#understand-the-cost-tradeoff) rate, so fast and standard requests meter at the same rates. Web-search requests stay at the \$0.01 list price, times the multiplier.

#### Mark prices up

To meter more than the provider charges, for example at an internal chargeback rate, set `multiplier` above 1, up to 10. Requires Claude Code v2.1.271 or later on every gateway replica.

This example meters every request at 120% of the price:

```yaml theme={null}
pricing:
  multiplier: 1.2
```

With an [`admin:`](#admin) block, the markup also applies to spend limits. The meter counts 120% of the price, so developers reach their caps sooner.

If the gateway also [sends the rates to signed-in clients](#send-the-rates-to-signed-in-clients), developers need Claude Code v2.1.271 or later to see the markup.

#### Send the rates to signed-in clients

With v2.1.268 or later on the gateway server, the gateway also puts the rates from `pricing` into the [`managed`](#managed) policies it serves, as the [`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing) managed setting.

Developers matched by a policy then see the `pricing` rates in `/usage`, the status line, and OpenTelemetry. A developer who matches no policy receives no managed settings, so their figures stay at list price. Clients apply the setting in Claude Code v2.1.242 or later.

* What the gateway adds: unless a policy's `cli` block already sets `modelPricing`, the gateway adds the `multiplier` and, for every model ID a client can request, the override row of the first upstream that serves that ID. A rate that only a failover upstream charges stays on the gateway.
* Upstreams with a [`groups` list](#send-each-team-to-its-own-upstream): when one is the first upstream that serves a model ID, the gateway adds no row for that ID. Developers then see Claude Code's own rate for that ID, which is the model's standard rate when Claude Code recognizes the ID, times the `multiplier`.
* Opt one policy out: set `modelPricing` to `{}` in that policy's `cli` block, and its developers stay at list price.
* Keep a policy's own rates: a policy whose `cli` block sets `modelPricing` with its own `multiplier` or `overrides` keeps that `modelPricing` whole, and the gateway adds no rates of its own to it.

### `models`

The `models` block is an optional admin-curated model list, served at `/v1/models` and used to translate model IDs per upstream. It is required for non-US and [AWS GovCloud (US)](#aws-govcloud-us) Amazon Bedrock regions, Amazon Bedrock provisioned-throughput ARNs, and Microsoft Foundry deployment names.

This example maps one model to its ID on three upstreams:

```yaml theme={null}
auto_include_builtin_models: true   # false: expose only the list below
models:
  - id: claude-opus-4-8
    label: Claude Opus 4.8
    # description: optional text shown in clients that surface it
    upstream_model:
      anthropic: claude-opus-4-8
      bedrock: us.anthropic.claude-opus-4-8   # or an inference-profile ARN
      foundry: your-opus-deployment-name
```

Each key under `upstream_model` must match the `name` of a configured upstream, which defaults to the provider name. A key that matches no upstream fails boot, so omit the lines for providers you don't use.

To let developers use the `fable` alias with `auto_include_builtin_models: false`, add a `claude-fable-5` entry to the model list. That's the ID that the [alias](https://code.claude.com/docs/en/model-config.md#fable-alias-resolution) resolves to for developers signed in to the gateway. If the list has no Fable 5 entry, their messages fail with an error that starts with `API Error: 400 model claude-fable-5 is not in the operator's model allowlist`.

#### Offer Opus 5.6 or Sonnet 5.6

To offer Opus 5.6 or Sonnet 5.6, follow these steps, even when the `auto_include_builtin_models` setting is on:

1. Run Claude Code v2.1.354 or later on the gateway server.
2. List the model in the `models` block by its built-in ID, before any older Opus or Sonnet entries.
3. If an [upstream's own list](#multiple-upstreams) or a [policy's](#managed) `availableModels` list excludes the model, add the model to that list.

This `gateway.yaml` example lists Opus 5.6 before an older Opus and maps both to their Amazon Bedrock IDs:

```yaml theme={null}
models:
  - id: claude-opus-5-6
    upstream_model:
      bedrock: us.anthropic.claude-opus-5-6
  - id: claude-opus-4-8
    upstream_model:
      bedrock: us.anthropic.claude-opus-4-8
```

Until you list the model, requests for it fail with a 400 error that says the model `is not in the operator's model allowlist`.

#### Default models for gateway sessions

Developers who sign in to the gateway through `/login` start on Opus, as they do on [Claude Enterprise](https://code.claude.com/docs/en/model-config.md#default-model-setting) plans. From Claude Code v2.1.352, the default is the newest Opus that the gateway offers, and the `sonnet` alias uses the newest Sonnet. Before v2.1.352, developers start on Opus 4.7.

Before developers update Claude Code, check that your policies and provider account allow the newest Opus and Sonnet that the gateway offers, or [pin other versions](#pin-opus-and-sonnet-versions-for-gateway-sessions). Otherwise, requests can fail.

The models that your gateway offers can change the default:

* **You list an Opus in the `models` block**: developers get the newest one that you list by its built-in ID, from Opus 4.7 on. List newer versions first, or Claude Code can skip them. The same rules apply to Sonnet, from Sonnet 4.6 on.
* **You list no Opus**: with the [`auto_include_builtin_models`](#models) setting on, developers can move to newer versions as you upgrade the gateway. To offer Opus 5.6 or Sonnet 5.6, [list the model](#offer-a-later-opus-or-sonnet).
* **The gateway offers no Opus**: developers start on Sonnet.

A [default model](https://code.claude.com/docs/en/model-config.md#setting-your-model), a [policy](#start-sessions-on-a-model-the-policy-allows), or an upstream's [`models` list](#multiple-upstreams) can also change which model developers get.

#### Pin Opus and Sonnet versions for gateway sessions

To keep developers on specific Opus and Sonnet versions, or to use custom IDs, set `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL` in their [managed settings](https://code.claude.com/docs/en/managed-settings.md).

This example keeps developers on Opus 4.7 and Sonnet 4.6:

```json theme={null}
{
  "env": {
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-4-7",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-4-6"
  }
}
```

### `managed`

The `managed` block defines role-based access policies keyed on IdP groups or email domain. Policies are evaluated in order; by default the first match is selected, then merged onto the `match: {}` catch-all base. A user who matches two role policies gets only the first, so the second policy's deny rules don't apply unless you [apply every matching policy](#apply-every-matching-policy).

This example limits contractors to one model and denies them `WebFetch` and `WebSearch`:

```yaml theme={null}
managed:
  policies:
    # Specific groups first.
    - match: { groups: [eng-contractors] }
      cli:
        availableModels: [claude-sonnet-4-6]
        permissions: { deny: ["WebFetch", "WebSearch"] }
    # Default catch-all last: matches everyone who authenticated.
    - match: {}
      cli:
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        # Make the Default option in /model resolve inside each policy's
        # list. The eng-contractors policy inherits enforceAvailableModels.
        enforceAvailableModels: true
```

A `match: {}` catch-all, conventionally listed last, is treated as a base layer. Every other policy inherits any key it doesn't set from the catch-all, so per-role entries only need to list what differs from the org default. The merge rules depend on the key type:

* **Allow-lists**: `availableModels` and `permissions.allow`. A specific policy's list fully replaces the base's.
* **Deny-lists and hook arrays**: these take the union of base and policy:
  * `permissions.deny` and `permissions.ask`
  * `disabledMcpjsonServers` and `deniedMcpServers`
  * `blockedMarketplaces` and `deniedModels`
  * The `hooks` event-type arrays
* **Record-typed keys**: `env`, `modelOverrides`, and `skillOverrides`. These shallow-merge, so a per-role `env` block overrides keys it sets and inherits the rest from the base.
* **`sandbox`**: when you set a `sandbox` block in a policy other than `match: {}`, copy the rest of the catch-all's `sandbox` block into it, because yours replaces the catch-all's.

`availableModels` is also enforced server-side at `/v1/messages`, so a denied model returns `400` regardless of what the client sends. An empty list denies every model. The check also covers the model a session starts on before the developer picks one, so [start sessions on a model the policy allows](#start-sessions-on-a-model-the-policy-allows).

A request with a malformed `model` value fails at the gateway with a `400` and one of these messages:

* **`model is required`**: the value is missing or empty. Requires gateway v2.1.228 or later.
* **`model must be a string`**: the value isn't a string. Requires gateway v2.1.221 or later.

This table shows which users each form of the `match` block selects:

| Matcher | Behavior |
| - | - |
| `match: {}` | Matches every authenticated user |
| `match: { groups: [a, b] }` | Matches if the JWT's `groups` claim contains any of the listed groups. Case-sensitive: groups must match the IdP's exact casing. |
| `match: { email_domain: example.com }` | Matches the part after the last `@` in the JWT's `email` claim, case-insensitive. Accepts one domain per policy. |
| `match: { groups: [a], email_domain: example.com }` | Both conditions must match |

An authenticated user who matches no policy gets the gateway's defaults, which means every model in the catalog and no managed settings. Add a `match: {}` catch-all last if you want a guaranteed default policy.

Put organization-wide deny rules in the `match: {}` policy, because a group policy matches only users whose token carries that group.

> [!NOTE]
>
> The gateway keeps no user directory of its own. It authorizes each request from the user's IdP token, reading group membership from the token's `groups` claim and evaluating policies against it. There is no roster to enumerate and no accounts to pre-create, and therefore no SCIM endpoint, because there is nothing for SCIM to sync into.
>
> Manage users and groups in your IdP.
>
> Policy edits and group changes take different amounts of time to reach developers:
>
> * **Policy contents**: editing a policy and redeploying reaches connected Claude Code clients on their next managed-settings poll, within an hour, apart from the [changes that apply only at the next launch](https://code.claude.com/docs/en/server-managed-settings.md#fetch-and-caching-behavior)
> * **Group membership**: changing a user's group changes which policy matches them at the next [silent refresh](#session), within `session.ttl_hours`. A running Claude Code session gets the new policy's permission rules on its next managed-settings poll, up to an hour after that refresh.
>
> Claude Desktop follows [its own schedule](#when-a-policy-change-reaches-claude-desktop).

#### Apply every matching policy

To apply every policy that matches a user, down to the first `match: {}` policy, set `policy_mode: layered` beside `policies`. Requires Claude Code v2.1.316 or later on every gateway replica.

This example has one group that loses `WebFetch` and one that gains Opus:

```yaml theme={null}
managed:
  policy_mode: layered
  policies:
    - match: { groups: [no-web] }
      cli:
        permissions: { deny: ["WebFetch"] }
    - match: { groups: [opus-users] }
      cli:
        availableModels: [opus, sonnet]
    - match: {}
      cli:
        availableModels: [sonnet]
        enforceAvailableModels: true
```

The table shows what a user in both `no-web` and `opus-users` receives under the default, `first_match`, and under `layered`.

| Setting | `first_match` | `layered` |
| - | - | - |
| `availableModels` | `sonnet` | `opus`, `sonnet` |
| `enforceAvailableModels` | `true` | `true` |
| `permissions.deny` | `WebFetch` | `WebFetch` |

If you set `policy_mode: layered`, the gateway merges each matching policy onto the ones below it in the `policies` list, by these rules:

* **Allow-lists, single values, and blocks such as `sandbox`**: each comes whole from the first-listed matching policy that sets it, so two groups' `availableModels` lists don't add up.
* **Deny-lists and hook arrays**: these add up across every matching policy, so a user in two groups gets both groups' deny rules.
* **`env`, `modelOverrides`, and `skillOverrides`**: entries merge by name, and the first-listed matching policy that sets a name supplies its value.
* **`managedMcpServers`**: from gateway v2.1.321, servers add up by name, so after you upgrade the gateway, users can get more servers and the credentials in those servers' `headers`. If you set it to `{}` in a policy's `cli` or `code` block, that block takes no servers from the policies below it.
* **`desktop` keys except `managedMcpServers`**: these merge by [the rules for the base `desktop` block](#how-a-role-policy-inherits-the-base-desktop-block).

> [!WARNING]
>
> Policies can add up to looser rules than any one of them gives alone. For example, the `match: {}` policy sets `sandbox.enabled: true`, one group's policy sets `permissions.allow: ["Bash"]`, and another group's sets `sandbox.enabled: false`. A user in both groups receives `Bash` allowed with the sandbox off. In this case, list the policy that allows `Bash` first, and copy the `match: {}` policy's whole `sandbox` block into it.

##### Settings that `policy_mode: layered` refuses

With `layered`, the gateway refuses to start on some settings, including these:

* **A `!` pattern**: a [`!` negation](https://code.claude.com/docs/en/permissions#special-characters-and-negation) in a `Read` or `Edit` rule in any policy's `permissions.deny` or `permissions.ask` list, the `match: {}` policy's included
* **A limit on hooks outside the catch-all**: `disableAllHooks`, `allowedHttpHookUrls`, or `httpHookAllowedEnvVars` in any policy other than `match: {}`

#### Start sessions on a model the policy allows

If `availableModels` excludes Claude Code's default model, requests can fail with a `400` until the developer picks a listed model, for example with `/model`.

To fix this, set [`enforceAvailableModels: true`](https://code.claude.com/docs/en/model-config#enforce-the-allowlist-for-the-default-model) in the same `cli` block, then check which kind of entry the list has:

* **An alias such as `sonnet`, or a built-in ID such as `claude-sonnet-4-6`**: sessions start on one of those models, and the Default option in `/model` resolves to it
* **`best`**: replace it with `opus`, because the gateway doesn't match `best` to a model
* **No alias or built-in ID in the list**: sessions can keep starting on the built-in default, so also set [`model`](https://code.claude.com/docs/en/model-config#control-the-model-users-run-on) to one of the listed IDs in that policy's `cli` block

This policy lists one custom ID that [`models`](#models) defines, and starts sessions on that ID:

```yaml theme={null}
managed:
  policies:
    - match: { groups: [restricted-projects] }
      cli:
        availableModels: [restricted-claude-opus-4-8]
        enforceAvailableModels: true
        model: restricted-claude-opus-4-8
        env:
          ANTHROPIC_DEFAULT_OPUS_MODEL: restricted-claude-opus-4-8   # opus and Default resolve to the ID too
```

#### Matcher values that stop the gateway at boot

At boot, the gateway checks the `match` block of every policy and the [`admin_groups`](#admin) list. Any of these values stops the gateway with an error that names the field:

* An empty `groups` list
* An empty entry in `groups` or in `admin_groups`
* An empty `email_domain`
* An `email_domain` that contains `@`, whitespace, or a comma. The gateway trims the value and strips one leading `@` before this check. Write one bare domain, such as `example.com`.

Before v2.1.232, the gateway started with these values. A policy with an empty `email_domain` and no `groups` list then matched every authenticated user, and an empty `admin_groups` entry could grant admin access.

#### Choose `cli` or `code`

> [!WARNING]
>
> When a policy uses the `code` key, each of these stops the gateway from starting:
>
> * **Gateway version**: `code` requires Claude Code v2.1.296 or later on the gateway server. An earlier gateway refuses to start when it finds the key. Upgrade every replica before you add the key, and change `code` back to `cli` before you roll back to an earlier version.
> * **Mixed keys**: a file that has both `code` and `cli`, or its earlier spelling `settings`, stops the gateway at boot. Put every block under one key, in one edit.

A policy's Claude Code settings, such as a rule that denies reading `.env` files, go in a block under the `cli` or `code` key. `code` is the recommended key, and `cli` is the legacy key. Both keys take the same contents. The key decides where the settings are enforced:

* **`cli`**: the terminal, the VS Code and JetBrains extensions, and the Agent SDK. Under `cli`, Claude Desktop's Code tab gets the [derived settings](#claude-desktop-overlay), so a scoped rule such as `Read(./.env)` doesn't stop a user there.
* **`code`**: the same places, and Claude Desktop's Code tab can be covered too.

A file that uses `cli` works as it did, and a gateway that finds `cli` in a policy with a [`desktop`](#claude-desktop-overlay) key warns at boot and starts anyway. Switch to `code` so that the settings can also cover the Code tab.

Before you switch, read [Apply `code` settings in the Code tab](#apply-code-settings-in-the-code-tab). The policy needs a `desktop` key and users' machines need setup before the settings apply there, and web search turns off in Claude Desktop.

This policy puts the deny rule under `code`, with an empty `desktop` key:

```yaml theme={null}
managed:
  policies:
    - match: {}
      code:
        permissions: { deny: ["Read(./.env)"] }
      desktop: {}
```

When you switch, delete any `serve_to_desktop` line in the same edit that renames the blocks. Where an instruction names the `cli` block, use your `code` block.

`serve_to_desktop: true` is a legacy way to offer a policy's `cli` settings to the Code tab. It has no effect when Claude Desktop connects through [`bootstrapUrl`](#claude-desktop-overlay). While your policies use `cli`, a boot warning that names this key means those settings aren't reaching the Code tab:

* **To cover the Code tab**: switch to `code`, once users' machines meet the conditions in [Apply `code` settings in the Code tab](#apply-code-settings-in-the-code-tab)
* **To stay on `cli`**: set `serve_to_desktop: false` beside `cli` in a policy to silence the warning

#### What goes in `cli`

Each `code` or `cli` value is a complete Claude Code `managed-settings.json` document, the same schema you would deploy via MDM or `/etc/claude-code/managed-settings.json`, expressed here as YAML. The CLI applies the delivered document at the managed tier, above user and project settings, in place of server-managed settings. It therefore ignores the settings [restricted to OS-level policy sources](https://code.claude.com/docs/en/server-managed-settings.md#current-limitations), such as `policyHelper` and `wslInheritsWindowsSettings`.

The gateway validates each document against the CLI's settings schema at boot, so an unrecognized top-level key fails boot with an error naming every offending key. Deliberately open parts of the schema still accept arbitrary values, because newer clients may recognize entries the gateway's schema doesn't. These open keys include `env`, `pluginConfigs`, and keys nested under `permissions`.

Because validation uses the schema bundled with the gateway's installed version, putting a top-level settings key introduced by a newer Claude Code release into managed config requires upgrading the gateway first. Smoke-test a new policy on one client before rolling it out.

The full key reference is in [Claude Code settings](https://code.claude.com/docs/en/settings-reference.md#all-settings). The keys most operators reach for first:

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        # Model access (also enforced server-side at /v1/messages)
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        enforceAvailableModels: true              # Default resolves inside the list

        # Permission policy
        permissions:
          deny:
            - "WebFetch"
            - "Read(./.env)"
            - "Read(./secrets/**)"
          disableBypassPermissionsMode: disable   # blocks --dangerously-skip-permissions
        allowManagedPermissionRulesOnly: true     # limit which user/project permission rules apply

        # Environment pushed into the CLI process. DISABLE_UPDATES blocks
        # background and manual updates; DISABLE_AUTOUPDATER stops only
        # background updates.
        env:
          DISABLE_UPDATES: "1"                    # pin versions via your own distribution

        # Org-wide hooks. Hook commands run on developer machines, not the
        # gateway, so the path must exist on every client OS in the policy.
        hooks:
          PostToolUse:
            - matcher: "Edit|Write"
              hooks:
                - { type: command, command: /usr/local/bin/audit-edit.sh }
```

| Key | Enforced by | Effect |
| - | - | - |
| `availableModels` | Gateway + CLI | Model allowlist. Also checked at `/v1/messages`, so a patched client can't bypass it. |
| [`deniedModels`](https://code.claude.com/docs/en/settings-reference#deniedmodels), [`availableModelsMatch`](https://code.claude.com/docs/en/settings-reference#availablemodelsmatch) | Gateway + CLI | [Block specific models or versions](https://code.claude.com/docs/en/model-config.md#block-specific-models-or-versions) that `availableModels` would otherwise permit. A blocked model is rejected with a `400` at `/v1/messages` and is left out of `/v1/models`. The gateway's own check requires Claude Code v2.1.299 or later on the gateway server. The CLI's check requires v2.1.283 or later on clients, and earlier clients ignore both keys. |
| `permissions.allow` / `.deny` | CLI | Tool and command rules. See [Permissions](https://code.claude.com/docs/en/permissions.md) and [what a Bash rule doesn't match](https://code.claude.com/docs/en/permissions.md#bash-rule-limits). |
| `permissions.disableBypassPermissionsMode` | CLI | Set to `disable` to block [`bypassPermissions`](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode), the mode that skips permission prompts, and the `--dangerously-skip-permissions` flag |
| `allowManagedPermissionRulesOnly` | CLI | Set to `true` to limit which [permission rules](https://code.claude.com/docs/en/settings-reference.md#allowmanagedpermissionrulesonly) from developers' settings apply. |
| `env` | CLI | Environment variables merged into the CLI process. Use for telemetry, auto-update, and model-name overrides. |
| `hooks` | CLI | Org-wide [hooks](https://code.claude.com/docs/en/hooks.md) |
| `managedMcpServers` | CLI | Remote MCP servers [provided to every matching developer](https://code.claude.com/docs/en/managed-mcp.md#provide-servers-through-managed-settings) alongside the servers they add themselves, `http` and `sse` only. See [MCP servers in a policy](#mcp-servers-in-a-policy). Requires Claude Code v2.1.259 or later on the gateway server and on clients. Earlier clients ignore the key. |

Because these settings arrive over the network, the CLI shows each developer a security approval dialog before applying settings such as the following:

* `hooks`
* `env` variables that require the developer's approval, such as proxy and base-URL variables, and the `OTEL_EXPORTER_OTLP_ENDPOINT` value that the gateway's [telemetry](#telemetry) settings push
* shell-execution settings such as `apiKeyHelper` and `statusLine`
* the sandbox binary settings `sandbox.bwrapPath`, `sandbox.socatPath`, and `sandbox.ripgrep`
* Sandbox settings that intercept traffic, inject credentials, or weaken isolation, such as `sandbox.network.tlsTerminate` and the proxy port settings. [Security approval dialogs](https://code.claude.com/docs/en/server-managed-settings.md#security-approval-dialogs) lists them all.

[Approval memory](https://code.claude.com/docs/en/server-managed-settings.md#approval-memory) covers how long an approval lasts and when the dialog appears again.

Claude Code applies some delivered `env` variables without showing the developer the approval dialog, such as model selection settings and numeric limits. Other delivered variables can require the developer's approval; a non-empty proxy, base-URL, or `OTEL_EXPORTER_OTLP_ENDPOINT` value always does. When a delivered variable needs approval, the dialog names it. [Environment variables and the approval dialog](https://code.claude.com/docs/en/server-managed-settings.md#environment-variables-and-the-approval-dialog) has the details, including four privacy toggles whose delivered value decides whether they need approval.

A [non-interactive run](https://code.claude.com/docs/en/server-managed-settings.md#security-approval-dialogs), such as `claude -p`, an Agent SDK session, or a session in Claude Desktop's Code tab, can't show the dialog. It applies the pushed settings for that run only and doesn't record them as approved, so the developer's next interactive session still shows the dialog.

If a developer declines, Claude Code exits that session rather than applying the policy. When you push a new hook, or any env var that triggers the dialog, to a broad policy, every matching developer therefore sees the dialog in their interactive sessions. A running interactive session shows it on the next hourly poll, and otherwise it appears at the developer's next interactive startup.

The `cli` key was named `settings` in earlier releases, and the gateway still accepts that spelling as an alias. For new deployments, use [`code`](#choose-cli-or-code).

#### Test a policy before deployment

To check a config file and its policies in CI or before you deploy, use `--check config`, which requires Claude Code v2.1.334 or later:

```bash theme={null}
claude gateway --config gateway.yaml --check config
```

Set each `${VAR}` the file references and provide each `${file:/path}` file. The check runs without a database.

#### Context window in terminal sessions

Terminal sessions signed in through `/login` use the 1M context window for Opus 4.7 and later, Sonnet 5 and later, Haiku 5.5, and the Fable models. By default, sessions compact near the [auto-compact window tuned for the model](https://code.claude.com/docs/en/model-config.md#compaction-near-400k-on-a-1m-model), which is 400K tokens on these models. To get these defaults on a machine that runs a version before v2.1.334, have the developer update:

* **Before v2.1.334**: sessions with the 1M window compacted at about 967K tokens
* **Before v2.1.287**: Claude Code treated the Opus and Fable models as having a 200K window unless the model ID ended in `[1m]`

To keep the full window in these sessions, put the [`modelSettings` entries for your organization](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model) in the policy's `cli` block.

To have terminal sessions compact at the 200K boundary instead, set the [auto-compact window](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window) in the policy's `env`:

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        env:
          CLAUDE_CODE_AUTO_COMPACT_WINDOW: "200000"
```

Claude Code applies this variable without showing the developer the approval dialog. The variable applies to every model, including model IDs that end in `[1m]`.

To turn off 1M context instead, set [`CLAUDE_CODE_DISABLE_1M_CONTEXT: "1"`](https://code.claude.com/docs/en/model-config#extended-context) in the same `env` block. Claude Code then treats every model as having a 200K window. In interactive sessions, each developer approves this variable in the [approval dialog](#what-goes-in-cli) before it takes effect.

> [!NOTE]
>
> Claude Code doesn't read an alias's `upstream_model` to size its context window. To give its model's window to an alias in `models` that Claude Code doesn't recognize, see [Correct the window for a gateway or custom model ID](https://code.claude.com/docs/en/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id).

#### One-hour prompt cache

To request the one-hour [prompt cache TTL](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime) instead of the default five minutes, add these keys to a policy's existing [`code`, `cli`, or `settings` block](#choose-cli-or-code) and restart the gateway. The keys need Claude Code v2.1.242 or later on the gateway server and on clients.

`promptCacheTtl` covers the main conversation. `subagentPromptCacheTtl` is optional and covers subagents, workflows, and background requests. This example adds both to a `match: {}` policy keyed `cli`:

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        promptCacheTtl: 1h
        subagentPromptCacheTtl: 1h
```

> [!WARNING]
>
> Set the keys only if your upstreams offer the one-hour TTL for every model the gateway serves. If an upstream rejects the TTL, the request fails, and neither the gateway nor Claude Code retries it with the five-minute TTL. For Amazon Bedrock, check [supported models, regions, and limits](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html#prompt-caching-models).

To confirm `promptCacheTtl`, sign in to the gateway as a user the policy matches and [check which TTL your cache writes used](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself). Pass `--model` to repeat the check for each model the gateway serves.

One-hour cache writes [cost more](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime) than five-minute writes. For [spend limits](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md#how-requests-are-priced) to count that higher rate, you need v2.1.286 or later on the gateway server.

#### MCP servers in a policy

To provide MCP servers to the Claude Code clients a policy matches, set [`managedMcpServers`](https://code.claude.com/docs/en/managed-mcp#provide-servers-through-managed-settings) in that policy's `cli` block. You need Claude Code v2.1.259 or later on the gateway server and on clients.

The gateway checks each entry at boot with [the same rules Claude Code applies on the client](https://code.claude.com/docs/en/managed-mcp.md#what-an-entry-can-contain), and if an entry fails a check, the gateway refuses to start and names the entry.

If you write a `${VAR}` reference in `gateway.yaml`, the gateway resolves it from its environment at boot through [secret expansion](#secret-expansion) before it runs the entry checks, so every matching client receives the literal value and can read it. The [header guidance for provided servers](https://code.claude.com/docs/en/managed-mcp.md#provide-servers-through-managed-settings) applies to the expanded value.

#### Claude Desktop overlay

If your organization also deploys [Claude Desktop](https://code.claude.com/docs/en/desktop.md), the same gateway serves both clients. Point `bootstrapUrl`, in Claude Desktop's [managed configuration](https://claude.com/docs/third-party/claude-desktop/configuration), at `<listen.public_url>/user/bootstrap`. Claude Desktop derives the OAuth issuer from that URL, runs the same device-code sign-in against this gateway, and fetches its configuration from the response.

> [!NOTE]
>
> Requires Claude Code v2.1.203 or later on the gateway server, and an explicit opt-in: `/user/bootstrap` returns 404 unless the policy matching the user carries a `desktop` key. An empty `desktop: {}` opts a policy in, and a `desktop` key on the `match: {}` base layer opts in every policy that inherits it. The audit log records each request as `desktop_bootstrap.serve` or `desktop_bootstrap.denied`.

##### Settings the gateway derives for Claude Desktop

The gateway derives much of the bootstrap response from the matched policy's `cli` or `code` block and from top-level gateway config:

* The model list, from `availableModels`. The list leaves out models that the policy blocks with [`deniedModels` or `availableModelsMatch: exact`](#what-goes-in-cli). This filter requires Claude Code v2.1.299 or later on the gateway server. [Extended context in Claude Desktop](#extended-context-in-claude-desktop) covers each model's 1M context option
* Disabled tools, from bare tool-name `permissions.deny` entries. If you set `disabledBuiltinTools` in the policy's `desktop` block, the gateway serves the union of your value and the derived list, so you can disable more tools this way but can't re-enable one you disabled through `permissions.deny`
* The egress allowlist, from `sandbox.network.allowedDomains`. If you set `coworkEgressAllowedHosts` in the policy's `desktop` block, the gateway uses that value instead of the derived list. If the allowlist the gateway serves includes `*` and the gateway doesn't also serve Claude Desktop's [`allowedWorkspaceFolders`](https://claude.com/docs/third-party/claude-desktop/code#applied-as-managed-policy), Claude Desktop doesn't turn on the [Bash sandbox](https://code.claude.com/docs/en/sandboxing.md) in the Code tab
* An OTLP endpoint that points at the gateway itself, and the signed-in user's identity attributes. The gateway relays the exports it receives at that endpoint to your `forward_to` destinations. It includes the endpoint and the attributes when you set both [`telemetry.forward_to`](#telemetry) and `listen.public_url`.

  Claude Desktop exports every signal with one encoding: `http/protobuf`, or `http/json` when you set `OTEL_EXPORTER_OTLP_PROTOCOL` or one of its per-signal variants to `http/json` in the policy's `env`. Before Claude Code v2.1.261 on the gateway server, the response set `http/json` regardless, so a collector that accepts only protobuf rejected Claude Desktop's exports

To set `disabledBuiltinTools`, `coworkEgressAllowedHosts`, or Claude Desktop's own `managedMcpServers` setting in a policy's `desktop` block, you need Claude Code v2.1.232 or later on the gateway server. Claude Desktop's `managedMcpServers` takes an array value rather than an object.

The gateway omits keys with no Claude Desktop equivalent, such as `hooks` and scoped permission rules like `Bash(npm *)`, from the bootstrap response.

##### Apply `code` settings in the Code tab

Apart from [some provider and model variables](https://code.claude.com/docs/en/desktop.md#managed-settings), the Claude Code settings a policy holds under its [`code`](#choose-cli-or-code) key apply in Claude Desktop's Code tab when all of these hold:

1. The policy also has a `desktop` key, and an empty `desktop: {}` counts
2. Claude Desktop is version 2.9939.2 or later
3. The Claude Code managed settings on the machine that runs the session [name this gateway](#client-side-managed-settings). Over SSH, that machine is the remote host.
4. That machine reaches the gateway over HTTPS on a private network

Deploy the [client-side managed settings](#client-side-managed-settings) to those machines before you rename `cli` to `code`. When the first two conditions hold and either of the last two fails, a user the policy matches gets one of these results:

* **Over HTTPS, where Claude Desktop bundles Claude Code v2.1.296 or later**: the Code tab doesn't start, and the reply to the user's prompt says why
* **Over HTTPS, where Claude Desktop bundles an earlier version**: the Code tab starts without your `code` settings, and nothing in the session says so
* **Over plain HTTP**: the Code tab starts without your `code` settings, whichever version Claude Desktop bundles

When a proxy in front of the gateway answers `/managed/settings` with its own 404, the Code tab also starts without your `code` settings, including on a machine that meets all four conditions.

In a policy that has a `desktop` key, a `code` block that holds settings turns off the WebSearch tool in Cowork, Chat, and the Code tab. For MCP servers, see [Where `managedMcpServers` applies](https://code.claude.com/docs/en/managed-mcp#where-managedmcpservers-applies).

##### Set Claude Desktop settings directly

Add the optional `desktop` block alongside `cli` to set Claude Desktop settings directly. Write settings from Claude Desktop's [managed configuration reference](https://claude.com/docs/third-party/claude-desktop/configuration) as flat key names. Leave out keys Claude Desktop reads only from MDM or local files, such as `bootstrapUrl`; the gateway rejects them at boot.

This example sets three Claude Desktop keys for the `eng-contractors` group alongside its `cli` settings:

```yaml theme={null}
managed:
  policies:
    - match: { groups: [eng-contractors] }
      cli:
        availableModels: [claude-sonnet-4-6]
        enforceAvailableModels: true
      desktop:
        isLocalDevMcpEnabled: false
        disableAutoUpdates: true
        banner: { enabled: true, text: "Contractor build: internal use only" }
```

##### What the gateway rejects at boot

The gateway fails at boot when a `desktop` block contains:

* A recognized key whose value Claude Desktop would reject or silently drop, such as an empty value.
* A key the gateway computes itself: the inference connection, the model list, and the OTLP relay. Configure those through [`upstreams`](#upstreams), [`models`](#models), and the [`telemetry`](#telemetry) section's `forward_to`.
* A legacy alias of a current key.
* From v2.1.300, any key whose name starts with `selfHosted`, such as the keys for a self-hosted session host. Remove these keys before you upgrade the gateway to v2.1.300 or later.

Before v2.1.232, the gateway accepted a fixed list of 11 feature-gate keys, such as `chatTabEnabled` and `disableAutoUpdates`, and rejected every other key at boot. Before v2.1.227, the gateway also rejected `chatTabEnabled` and `chatAdvancedFileAnalysisEnabled` at boot.

##### Keys the gateway doesn't know

On a gateway running Claude Code v2.1.295 or later, most keys from a newer Claude Desktop release need no gateway upgrade. On v2.1.321 or later, neither do most new sub-keys inside a known key.

Some keys and values still fail at boot, such as these:

* A new choice in a known key's fixed list of values.
* A likely typo of a key you can set in a `desktop` block, such as `disable_auto_updates` for `disableAutoUpdates`. The error suggests a name.

In each case, if the name or value is real in a newer Claude Desktop release, [upgrade the gateway](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#upgrades) to the latest release. Otherwise correct or remove it. To find out before you deploy, [test the policy](#test-a-policy-before-deployment).

##### Keys that need a later gateway or Claude Desktop version

These `desktop` keys and values need a minimum Claude Code version on the gateway server:

| Gateway server | Keys and values |
| - | - |
| v2.1.260 or later | `userPluginMarketplacesEnabled` and `userPluginUploadsEnabled` |
| v2.1.281 or later | `blockReadsOutsideWorkingDirectories`, `disableBypassPermissionsMode`, `configRecheckIntervalMinutes`, `sshClientPath`, the `required` value of `microsoftAuthBroker`, and the `continuousAccessEvaluation` field of a Microsoft 365 `managedMcpServers` entry |
| v2.1.293 or later | [`sshTransport`](https://claude.com/docs/third-party/claude-desktop/configuration#sshtransport) |

Claude Desktop's [managed configuration reference](https://claude.com/docs/third-party/claude-desktop/configuration) lists the release that first reads each key. Update Claude Desktop on members' machines before you rely on settings such as these:

* **`userPluginMarketplacesEnabled` and `userPluginUploadsEnabled`**: need Claude Desktop 1.37937.0 or later
* **`microsoftAuthBroker: required`**: releases that predate the `required` value read it as `disabled`, so set it only after every member's Claude Desktop supports it
* **`orgPluginSettings`**: releases before 1.15200.0 ignore the array form that the gateway serves and enforce no plugin tool policy

##### How a role policy inherits the base `desktop` block

The gateway fills in keys a policy's `desktop` block doesn't set from the `match: {}` catch-all's `desktop` block, the same way it fills in a policy's `cli` block from the base. If you set `disabledBuiltinTools` or `builtinToolPolicy` in both the base and a role policy, the gateway keeps the base's restriction:

* `disabledBuiltinTools`: the gateway uses the union of the base's list and the policy's list
* `builtinToolPolicy`: if you set a tool to a value other than `allow` in the base, the gateway keeps that value even if you set `allow` for the same tool in a role policy

For every other key, if you set it in the role policy, the gateway uses the role policy's value. The gateway replaces an array or a nested object such as `banner` whole, so if you set `banner.text` in a role policy, the gateway omits the base's `banner.backgroundColor` value. Under `policy_mode: layered`, the `managedMcpServers` key follows [its own merge rule](#apply-every-matching-policy).

##### When a policy change reaches Claude Desktop

After you redeploy the gateway with a changed policy, Claude Desktop applies most settings only when it next starts:

* **Closed**: Claude Desktop fetches the bootstrap response when it starts, so the change applies from the next start
* **Open**: Claude Desktop checks for a changed response every 10 minutes by default and applies a few settings without a restart. For the rest, such as [`skillCreationEnabled`](https://claude.com/docs/third-party/claude-desktop/configuration#skillcreationenabled), the user sees a **Relaunch Claude Desktop** card in the sidebar and keeps the previous configuration until they restart the app. After 24 hours by default, Claude Desktop shows a restart dialog and restarts on its own after 2 minutes of inactivity

To shorten the 24 hours, set [`relaunchEnforcementHours`](https://claude.com/docs/third-party/claude-desktop/configuration#relaunchenforcementhours) in the policy's `desktop` block. You need Claude Code v2.1.260 or later on the gateway server and Claude Desktop 1.40609.0 or later on members' machines. With `0`, the dialog appears as soon as Claude Desktop finds the change.

#### Extended context in Claude Desktop

If you serve [Claude Desktop](#claude-desktop-overlay) from the gateway, its model picker offers a 1M context option for each listed model that can run with a 1M context window. These include Claude Opus 4.6 and later, Claude Sonnet 4.6 and later, and the Fable models. The option is the model's `[1m]` variant, which [Extended context](https://code.claude.com/docs/en/model-config.md#extended-context) describes. You need Claude Code v2.1.284 or later on the gateway server.

A [`models`](#models) entry gets no 1M option when:

* An upstream that can serve the entry maps it to a model without 1M support, including an upstream the gateway reaches only on failover
* Neither its `id` nor any of its `upstream_model` values names a Claude model, such as a custom alias routed to an application inference profile ARN

To change what the picker offers, use one of these:

* **Show only the 1M option**: set [`modelPrefer1mContext`](https://claude.com/docs/third-party/claude-desktop/configuration#modelprefer1mcontext) to `true` in the policy's `desktop` block. You need Claude Desktop 2.31226.0 or later on members' machines.
* **Offer the option by hand**: do this if your gateway server runs a version older than v2.1.284, or an entry names no Claude model. List the model twice in `models`, once with its plain ID and once with `[1m]` appended, both with the same `upstream_model` map. Claude Desktop shows the pair as one model with a 1M option. The gateway serves a `[1m]` entry without checking it, so add one only for a model your upstreams serve at 1M.

This example lists a custom alias and its `[1m]` variant, both routed to an application inference profile, and sets `modelPrefer1mContext`:

```yaml theme={null}
models:
  - id: corp-sonnet
    upstream_model:
      bedrock: arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-5-prod
  - id: corp-sonnet[1m]
    upstream_model:
      bedrock: arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-5-prod

managed:
  policies:
    - match: {}
      desktop:
        modelPrefer1mContext: true
```

##### Remove the 1M option

To remove the option from the picker, set `CLAUDE_CODE_DISABLE_1M_CONTEXT: "1"` in the `env` block under the policy's `cli` key. If you also listed an entry whose `id` ends in `[1m]`, the gateway still serves it, so delete that entry too.

The variable also reaches the terminal sessions of developers the policy matches. For what it changes there, see [Extended context](https://code.claude.com/docs/en/model-config.md#extended-context).

#### Reject most programs other than Claude Code

To have the gateway reject most programs other than Claude Code, set `require_loaded_settings: true` beside `policies`. The gateway then returns `403` for model requests without a header that Claude Code sends once it has loaded your managed settings. Requires at least one policy with Claude Code settings, and Claude Code v2.1.340 or later on every gateway replica.

A program that copies the header gets through. The gateway checks only developers who match a policy with Claude Code settings. If you add a policy to check more developers, copy into it the deny rules, hooks, and other settings you need from developers' [MDM or `managed-settings.json` policy](https://code.claude.com/docs/en/managed-settings#where-each-mechanism-stores-the-policy). When the gateway delivers settings, Claude Code by default [ignores most keys in those sources](#precedence-with-other-managed-sources).

To avoid disrupting your developers' work, complete these steps in order before you turn the setting on:

1. Have developers update Claude Code to v2.1.340 or later.
2. Have developers update Claude Desktop to v18.57950.0 or later, and [serve its configuration from this gateway](#claude-desktop-overlay).
3. Add `CLAUDE_CODE_GATEWAY_HINT_HEADERS: "1"` to `env` in each policy with Claude Code settings. Then wait an hour so that open sessions load it. Developers on Claude Code before v2.1.340 see a prompt to approve this variable, and Claude Code exits if they decline.
4. Tell developers that `claude plugin eval` stops working.

#### Precedence with other managed sources

Claude Code sessions that use a [gateway sign-in](https://code.claude.com/docs/en/claude-apps-gateway#ci-pipelines-and-remote-machines), including non-interactive `claude -p` runs and Agent SDK sessions, receive the gateway's policies. If the gateway is unreachable at startup, signed-in sessions exit with an error.

If a device also has an MDM-delivered policy or a local `managed-settings.json`, gateway-delivered settings rank first. When the gateway delivers settings, Claude Code by default ignores most keys in those local sources.

Each of the other sources has its own rule:

* **MDM policy or `managed-settings.json`**: see [when the local sources apply](https://code.claude.com/docs/en/managed-settings.md#precedence-within-the-managed-tier) and the [keys Claude Code reads from every admin source](https://code.claude.com/docs/en/managed-settings.md#keys-read-from-every-admin-source), such as the sandbox lock keys, `forceRemoteSettingsRefresh`, and `env`
* **[`policyHelper`](https://code.claude.com/docs/en/settings-reference#policyhelper) in an MDM profile or the managed settings file**: it runs only when the gateway delivers no settings
* **Embedding hosts such as [Claude Desktop](https://code.claude.com/docs/en/desktop.md)**: a host can supply policy through the SDK `managedSettings` option. See [when Claude Code applies it](https://code.claude.com/docs/en/managed-settings.md#parent-settings-from-embedding-hosts) and [how to restrict it with the `allowManaged*Only` locks](https://code.claude.com/docs/en/claude-apps-gateway#restrict-parent-settings).

### `telemetry`

The CLI sends metrics, logs, and, when enabled, traces to the gateway, which relays them verbatim to each configured destination. The exports use OpenTelemetry Protocol (OTLP) over HTTP. To skip the relay and have sessions export straight to your collector, [name the collector in a policy](#export-directly-to-your-collector). See [Monitoring usage](https://code.claude.com/docs/en/monitoring-usage.md) for the metrics and events the CLI emits.

#### Identity attributes in telemetry

In sessions signed in through `/login`, the CLI stamps each export with the authenticated user's identity, read from the gateway-issued JWT: the `user.id`, `user.email`, and `user.groups` attributes. Events that Claude Code logs before the developer signs in [don't carry this identity](https://code.claude.com/docs/en/monitoring-usage.md#standard-attributes).

[Claude Desktop](#claude-desktop-overlay) and Cowork sessions signed in through the gateway stamp their telemetry with `user.email` and `user.groups` alongside `enduser.id`, so you can cover terminal, Desktop, and Cowork usage with one query on `user.email` or `user.groups`. `user.groups` is the comma-separated IdP group list.

Desktop and Cowork telemetry also carries `enduser.sub`, the `sub` claim your identity provider issues for the user, which stays the same when a user's email changes. Terminal sessions stamp the same value under `user.id`, so a query that matches `enduser.sub` against terminal `user.id` covers one user's terminal, Desktop, and Cowork usage together. On Desktop and Cowork exports, `user.id` is an anonymous identifier, not the subject.

Like all OpenTelemetry data from Claude Code, these attributes go only to destinations your organization configures, never to Anthropic.

If a user's group list is longer than 255 characters once percent-encoded, or a group name contains a comma or equals sign, the gateway leaves `user.groups` off that user's Desktop and Cowork telemetry rather than truncating it. That user's terminal sessions still carry the full list.

The gateway leaves `enduser.sub` off when the subject is longer than 255 characters once percent-encoded, or contains a space, a character outside printable ASCII, or one of `,` `;` `=` `\` `"` `%`. That user's Desktop and Cowork telemetry keeps its other attributes.

To get these attributes on Desktop and Cowork telemetry, you need:

* **`user.email` and `user.groups`**: Claude Code v2.1.265 or later on the gateway server. `user.groups` also needs Claude Desktop 1.24012 or later on each developer's machine.
* **`enduser.sub`**: Claude Code v2.1.274 or later on the gateway server

#### Set telemetry destinations

To relay telemetry to your collectors, list each one under the `telemetry.forward_to` key.

This example sends metrics to two destinations:

```yaml theme={null}
telemetry:
  forward_to:
    - url: https://otel-collector.internal.example.com
      headers:
        Authorization: ${OTLP_TOKEN}
      # Per-signal opt-in. Default: metrics only.
      metrics: true
      logs: false
      traces: false
    - url: https://otlp.vendor.example.com   # no /v1/metrics: the gateway appends the signal path
      headers:
        api-key: ${VENDOR_API_KEY}
```

> [!WARNING]
>
> Each destination opts into `metrics`, `logs`, and `traces` independently, and the default is metrics only. The signals differ in sensitivity:
>
> * **Metrics**: aggregate counters such as token counts, cost, and session counts
> * **Logs and traces**: can carry full Bash commands, tool inputs, and file paths, covering anything Claude Code does on a developer's machine
>
> Enable logs and traces only on destinations with the access controls and retention policy that data warrants.

Without a `forward_to` destination for a signal, the gateway accepts and discards it. If developers already export Claude Code telemetry to one of your collectors, add it as a `forward_to` destination so it keeps receiving their data after they sign in. Enable logs or traces on it if they export those.

Both protobuf and JSON OTLP encodings are relayed, and any OpenTelemetry-compatible backend works as a destination.

Each `forward_to` URL must use `https://`, with one exception for a collector on the gateway's own loopback interface:

* `http://localhost:<port>` passes config validation, but the [SSRF guard](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#threat-model-summary) blocks every export with `ECONNREFUSED_SSRF` unless you set `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1` in the gateway's environment
* `http://127.0.0.1:<port>` or `http://[::1]:<port>` fails boot unless that variable is set

For an in-cluster collector, expose it over HTTPS at its own internal address, or run it as a sidecar with the variable set.

When `HTTPS_PROXY` is set, the gateway sends exports through that proxy.

To reach an internal collector directly, add it to `NO_PROXY` by hostname or by a domain with a leading dot such as `.internal.example.com`, which requires Claude Code v2.1.277 or later on the gateway server. Make sure the gateway can reach the collector without the proxy. An entry without a leading dot matches only that exact name, not names under it. CIDR ranges don't match.

With [proxy-only egress](#proxy-only-egress) turned on, allow the collector in the proxy instead, since any `NO_PROXY` entry keeps proxy-only egress off.

#### Telemetry settings on developer machines

Telemetry is off in the CLI by default. When you set both `telemetry.forward_to` and `listen.public_url`, the gateway turns it on for connected clients by pushing six environment variables through `/managed/settings`:

* `CLAUDE_CODE_ENABLE_TELEMETRY=1`
* `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`, and `OTEL_TRACES_EXPORTER`, each set to `otlp` if at least one `forward_to` destination enables that signal and to `none` otherwise
* `OTEL_EXPORTER_OTLP_ENDPOINT=<public_url>`
* `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`

When you [add your own labels](#add-your-own-labels), the gateway also pushes `OTEL_RESOURCE_ATTRIBUTES`.

Before Claude Code v2.1.265 on the gateway server, the gateway pushed all three exporter selectors as `otlp`, including for signals no destination opted into.

Developers signed in through `/login` can't redirect exports with their own OTEL configuration:

* **Locally set variables**: Claude Code applies the pushed variables at the managed tier, so each one overrides the value a developer sets for it locally.
* **Locally configured endpoints**: with OTLP/HTTP export enabled, the CLI ignores any locally configured endpoint, whether or not the gateway pushed the telemetry variables. Its exports go to the gateway unless a policy [names your collector as the endpoint](#export-directly-to-your-collector).

[Traces](https://code.claude.com/docs/en/monitoring-usage.md#traces-beta) also require `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` on each client. Set it in a managed policy's `env` block, since the gateway doesn't push it. Developers approve it in the same [security approval dialog](#managed) that the pushed endpoint already triggers.

Set it to `1` only in the policies whose groups you want traced. A policy that doesn't set it inherits the value from your `match: {}` catch-all policy if that policy sets one, per the [merge rules](#managed). To keep a group's clients from sending traces even when a developer sets the variable locally, set it to `0` in that group's policy.

#### Send cumulative metrics

If your collector accepts only cumulative metrics, set [`OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE`](https://code.claude.com/docs/en/monitoring-usage#common-configuration-variables) to `cumulative`. Claude Code sends delta metrics by default, and the gateway relays them without converting them. Set the variable where each kind of session reads it:

* **Terminal sessions**: in the `env` block under a policy's [`cli` or `code` key](#choose-cli-or-code)
* **Cowork sessions that [run on the user's machine](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies)**: in the `env` block of the [client-side managed settings](#client-side-managed-settings) on that machine
* **Code tab sessions under a `code` policy**: in the policy's `env` block, once you meet the [conditions for `code` settings to apply](#apply-code-settings-in-the-code-tab)
* **Code tab sessions under a `cli` policy**: in the `env` block of the client-side managed settings on the machine that runs the session. Over SSH, that's the remote host.

If you add the variable to a machine's managed settings, also set [`parentSettingsBehavior: "merge"`](https://code.claude.com/docs/en/claude-apps-gateway#set-the-opt-in) in the highest-priority source on that machine. Otherwise, Code tab sessions under a `cli` policy lose the [egress allowlist](#claude-desktop-overlay), and they and Cowork sessions lose other policy that Claude Desktop passes as [parent settings](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy).

#### Add your own labels

To put fixed labels such as `service.namespace` or `deployment.environment.name` on the telemetry of sessions signed in through the gateway, set `telemetry.resource_attributes`. Each label is an OpenTelemetry resource attribute, and every destination receives the same labels.

Sessions get the labels only when you also set `telemetry.forward_to` and `listen.public_url`. This example adds two labels:

```yaml theme={null}
telemetry:
  forward_to:
    - url: https://otel-collector.internal.example.com
  resource_attributes:
    service.namespace: claude
    deployment.environment.name: prod
```

The gateway refuses to start when a label breaks a rule, and the startup error names the label. The rules include:

* **Names**: don't use a reserved name in any letter case. The reserved names are everything that starts with `user.`, `enduser.`, or `identity.`, plus `service.name`, `service.version`, `claude.deployment_mode`, `host.arch`, `os.type`, `os.version`, and `wsl.version`.
* **Values**: use printable ASCII with no spaces and none of `, ; = \ " %`, and quote a number, `true`, or `false`

You need Claude Code v2.1.281 or later on every gateway replica to set `telemetry.resource_attributes`.

If you set `OTEL_RESOURCE_ATTRIBUTES` in a policy's `env` block, terminal sessions that policy matches get that value instead of the labels.

Claude Code also copies each label onto every metric data point, so you can filter metrics by it in a backend that doesn't index resource attributes. To turn that copy off, see [Metrics cardinality control](https://code.claude.com/docs/en/monitoring-usage.md#metrics-cardinality-control).

#### Authenticate exports with Google Cloud credentials

To relay telemetry straight to Google Cloud, have the gateway authenticate its exports with Google Cloud credentials. Requires Claude Code v2.1.284 or later on the gateway server.

1. Make Application Default Credentials available on the gateway server, and give the account behind them [the roles that Google's Telemetry API needs](https://docs.cloud.google.com/stackdriver/docs/otlp/overview#auth), such as `roles/telemetry.writer`.
2. In a [`telemetry.forward_to`](#telemetry) destination, set the `auth` field to `{ google: {} }` and the `url` field to Google's OTLP host, `telemetry.googleapis.com`, with `https://` in front.
3. Under [`telemetry.resource_attributes`](#add-your-own-labels), set `cloud.region`, `service.instance.id`, and `gcp.project_id` as labels. Google requires a location and an instance for metrics.

#### Group changes during an open session

Terminal sessions put `user.groups` on the OTLP resource and again on each metric data point and event. If a developer's groups change while a session is open, data points and events for usage after the next [silent refresh](#session) carry the new groups. The resource keeps the old groups until the developer restarts Claude Code, so group by the attribute on the data point or event.

If you turn on `resource_to_telemetry_conversion` in the OpenTelemetry Collector's Prometheus remote write exporter, the exporter replaces each data point's `user.groups` with the resource's, so every data point shows the old groups. To keep the data point's value, delete `user.groups` from the resource ahead of that exporter.

This OpenTelemetry Collector `resource` processor deletes the attribute in the pipelines that list it:

```yaml theme={null}
processors:
  resource/drop-user-groups:
    attributes:
      - key: user.groups
        action: delete
```

After you add `resource/drop-user-groups` to the metrics pipeline's `processors`, each series carries the `user_groups` label from its own data point.

#### Export directly to your collector

To have sessions signed in through `/login` send telemetry straight to your collector instead of through the relay, set `OTEL_EXPORTER_OTLP_ENDPOINT` to the collector's `https://` base URL in the `env` block of a [managed policy](#managed). Claude Code appends `/v1/metrics`, `/v1/logs`, or `/v1/traces` to the URL you set, such as `https://otel-collector.example.com:4318`, and exports each signal there over OTLP/HTTP. Requires Claude Code v2.1.265 or later on each developer's machine. Earlier clients export through the relay.

To authenticate to the collector, set `OTEL_EXPORTER_OTLP_HEADERS` in the same `env` block. Sessions never send the developer's gateway session token to a collector named this way.

When you add or change this endpoint in a policy, Claude Code asks each developer to approve it in the [security approval dialog](#managed) before applying it in an interactive session.

Claude Code checks the endpoint before it exports a signal directly, and keeps that signal on the relay when a check fails. The checks include:

* The endpoint comes from the gateway itself. If you set the same variable in an MDM profile or a local `managed-settings.json`, exports stay on the relay.
* The URL uses `https://`, or `http://` to a loopback address
* The URL resolves to a path ending in `/v1/<signal>`, with no query or fragment. Claude Code uses a per-signal variable such as `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` as written, so include the full path there.
* The URL isn't the gateway's own host. An endpoint addressed to the gateway keeps the relay path and its session token.
* [`otelHeadersHelper`](https://code.claude.com/docs/en/settings-reference#otelheadershelper) isn't set in any settings source, by you or the developer

To turn export on, set these variables in the same `env` block:

* **The gateway [pushes the telemetry variables](#telemetry-settings-on-developer-machines)**: they cover enablement, selectors, and protocol. Set an `OTEL_*_EXPORTER` selector to `otlp` yourself only for a signal that no `forward_to` destination enables. Your endpoint overrides the pushed `<public_url>` value.
* **The gateway doesn't push them**: set `CLAUDE_CODE_ENABLE_TELEMETRY=1`, the `OTEL_*_EXPORTER` selectors, and `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`.

When the developer signs out, or signs in to a different gateway, exports to the collector stop and Claude Code drops each remaining batch rather than sending it.

#### When a destination fails

The gateway doesn't buffer, retry, or store telemetry, so it drops an export that doesn't reach a destination. The gateway logs a warning when a destination fails, and the exporting client receives a success response either way.

### HTTP tuning

Four optional top-level blocks, `access_control`, `limits`, `timeouts`, and `rate_limits`, tune the HTTP surface. The defaults suit most deployments.

| Block | Key | Default | Description |
| - | - | - | - |
| `access_control` | `allow_cidrs` / `deny_cidrs` | empty | Inbound IP allow/deny by client address, after `trusted_proxies` resolution. `deny_cidrs` is checked first; a client it matches is rejected even if `allow_cidrs` also matches. If `allow_cidrs` is non-empty the gateway is default-deny. `/healthz` and `/readyz` are exempt from `allow_cidrs`. When a trusted proxy sends an `X-Forwarded-For` entry that isn't an IP address, the real client is unknown and the gateway logs a warning once naming what to check. Where either list applies to the request, it refuses it with `403` and audit reason `xff_unparseable`. Where neither does, it serves the request and uses the proxy's own address as the client IP for per-IP rate limits and audit. |
| `limits` | `max_request_bytes` | 32 MiB | Max inbound request body; oversize requests get `413` before the body is buffered. Raise for large file or image requests. |
| `limits` | `max_request_header_bytes` | unset | Lowers the gateway's 256 KiB limit on a request's total headers. A request over the limit returns `431`, and a value above 256 KiB has no effect. If developers get `431` after signing in, see [Request headers too large after sign-in](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#request-headers-too-large-after-sign-in). |
| `limits` | `max_url_length` | unset | When set, an over-long URL returns `414` |
| `timeouts` | `upstream_ttfb_ms` | 120000 | Max wait for the upstream's response headers (time to first byte). The response body then streams with no wall-clock cap. If the key is unset, the default applies to `provider: anthropic` upstreams, and on every other provider the gateway waits up to one hour for the response to start. To shorten that wait, see [Multiple upstreams](#multiple-upstreams). |
| `rate_limits` | `device_authorization.max` / `.window_seconds` | 30 / 600 | Per-IP rate limit on the unauthenticated device-authorization endpoint. Raise for a large org behind a shared egress IP or NAT. [Large rollouts](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#large-rollouts) shows how to size it. These limits apply only to the device-grant sign-in flow, not to `/v1/messages` inference. See [User-code brute-force resistance](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#user-code-brute-force-resistance). |
| `rate_limits` | `device_verify.max` / `.window_seconds` | 10 / 600 | Per-IP rate limit on `user_code` submissions at `/device`. It is what stops someone from guessing another developer's code. [Large rollouts](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#large-rollouts) shows how far to raise it. |

If you leave both `access_control` lists empty, which is the default, the gateway serves any client address, so only your network restricts who can reach it. That matters because a gateway can push [managed settings](#managed) that run commands on developer machines.

To refuse clients from outside your network, set `allow_cidrs` to these private ranges, plus any other internal ranges your developers connect from:

* **IPv4**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10`, and `127.0.0.0/8`
* **IPv6**: `::1/128` and `fc00::/7`

While `allow_cidrs` is empty, the gateway watches for requests from outside the private ranges above, without changing how it answers them:

* **Once per process**: when it serves such a request, the gateway logs a warning and emits an [`access.public_client` audit event](https://code.claude.com/docs/en/claude-apps-gateway-deploy#logs) carrying the client IP.
* **Not counted as public**: link-local addresses, `169.254.0.0/16` and `fe80::/10`.
* **Not checked**: health probes to `/healthz` and `/readyz`, which the gateway answers before this check runs.

Both signals use the client address as the gateway resolves it. If a load balancer, port-forward, or tunnel relays traffic and isn't listed in `listen.trusted_proxies`, the gateway sees the relay's address, which is usually private, so neither the runtime warning nor a private allow list catches traffic relayed through it.

If the relay [belongs in `listen.trusted_proxies`](#listen), list it there. Keep the gateway and everything in front of it unreachable from the public internet regardless.

### `load_test_mode`

The `load_test_mode` block lets you load test a gateway without calling a model provider. While it's on, the gateway builds and signs each provider request as usual, discards it instead of sending it, and streams a canned reply back through its normal response path. The reply is filler text that begins with a sentence saying it is canned.

Requires Claude Code v2.1.282 or later on the gateway server. An earlier gateway refuses to start when it finds the key. Upgrade every replica before you add the block, and remove the block before you roll back.

The example below turns the mode on with the defaults, a reply of roughly 750 tokens of text streamed over about 10 seconds:

```yaml theme={null}
load_test_mode:
  enabled: true
  reply_tokens: 750     # roughly how many tokens of text each canned reply carries
  reply_seconds: 9.5    # how long a streamed reply takes
```

| Field | Required | Description |
| - | - | - |
| `enabled` | Yes | `true` turns the mode on. `false` keeps your numbers in the file with the mode off. The gateway refuses to start if the block is present without it. |
| `reply_tokens` | No | Default `750`. Roughly how many tokens of text each canned reply carries, a whole number from 1 to 100000. |
| `reply_seconds` | No | Default `9.5`. How long a streamed reply takes, from 0 to 600. `0` sends the whole reply at once. A reply to a non-streaming request always comes back at once. |

A load test in this mode covers the gateway, your Postgres, and everything in front of the gateway. It doesn't cover the provider's limits, speed, and network path, or the wait at each replica's [limit on concurrent upstream requests](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#concurrent-upstream-requests). A replica still logs the `client requests are open` warning when more requests are open than that limit, the point where production requests start to wait.

No model request is sent to the provider, so a replica's CPU per request is an estimate and reads lower than production, which also encrypts its traffic to the provider. Confirm a replica count with a small pilot against the real provider. Before v2.1.283, the estimate reads much lower.

While the mode is on, a request can carry an `x-load-test-user` header holding a whole number of up to seven digits. The gateway counts each number as a separate developer, with the email and groups of the developer whose token came with the request.

Give the load-test deployment its own empty database, because the gateway refuses to start with the mode on against a database in which any developer has already spent anything.

> [!WARNING]
>
> Never turn this on for a gateway that developers use. Every request gets the canned reply and no model is called. The gateway logs a `load_test_mode is on` warning at boot and marks each `inference` [audit event](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#logs) with `load_test: true` while the mode is on.

## Complete example

This example sets the core sections and leaves the [HTTP tuning blocks](#http-tuning) at their defaults. Copy it, delete what you don't need, and fill in your values.

```yaml gateway.yaml theme={null}
# Run with:
#   claude gateway --config gateway.yaml
#
# Operational log verbosity is controlled by the CLAUDE_GATEWAY_LOG_LEVEL
# environment variable (debug | info | warn | error; default info). debug
# also logs the claim names in each id_token, for groups_claim diagnosis.
# It does not affect audit events, which are always emitted.
# Set CLAUDE_GATEWAY_LOG_FORMAT=json to write operational log lines as JSON
# objects with severity, time, and message.

listen:
  host: 0.0.0.0
  port: 8080
  public_url: https://claude-gateway.internal.example.com
  # Omit the tls block when running behind a TLS-terminating ingress.
  # tls:
  #   cert: /certs/gateway.crt
  #   key: /certs/gateway.key
  # trusted_proxies:
  #   - <your-proxy-source-ranges>

oidc:
  issuer: https://example.okta.com
  client_id: 0oa1example2
  client_secret: ${OIDC_CLIENT_SECRET}
  allowed_email_domains:
    - example.com
  # Required when the issuer is the Okta org server, whose id_tokens
  # can omit email and groups; the gateway fills them from /userinfo.
  userinfo_fallback: true
  # allowed_groups: [claude-code-users]
  # Okta emits groups only when the `groups` scope is requested and the
  # app's groups claim filter allows them. The contractors policy below
  # matches on groups, so the scope is requested here.
  scopes: [openid, profile, email, offline_access, groups]
  # extra_auth_params: { access_type: offline, prompt: consent }  # Google
  # groups_claim: groups          # Entra app roles: use `roles`
  # email_claim: email

session:
  jwt_secret: ${GATEWAY_JWT_SECRET}   # openssl rand -base64 32
  # ttl_hours: 1

store:
  postgres_url: ${GATEWAY_POSTGRES_URL}
  # max_connections: 5
  # connect_timeout_seconds: 5
  # readiness_grace_seconds: 300   # keep passing the readiness check through a database failover

# Notice shown at sign-in. Anyone who can reach the gateway can read it.
# login_notice: This gateway is for Example Corp staff. For access questions, email it-help@example.com.

# Enables /v1/organizations/spend_limits (mirrors the Anthropic Admin API)
# and per-developer spend enforcement on /v1/messages. Omit to disable.
# Caps themselves are set via the admin API, not here.
# admin:
#   write_keys:
#     - { id: terraform, key: "${GATEWAY_ADMIN_WRITE_KEY_TF}" }
#   read_keys:
#     - { id: reporting, key: "${GATEWAY_ADMIN_READ_KEY}" }
#   admin_groups: [platform-finops]
#   blocked_message: request an increase at https://go.example.com/claude-limits
#   # audit_retention_days: 365
#   # spend_retention_months: 13
#   # identity_retention_days: 90
#   # group_limit_mode: min
#   # pooled_conflict_rule: priority_list
#   # pooled_priority_order: [eng-platform, eng-all]
#   # billing_group_tag: team

# enforcement:
#   fail_closed_on_error: false

# Load test this deployment without calling a model provider. Never on a
# gateway that developers use: every request gets a canned reply.
# load_test_mode:
#   enabled: true
#   # reply_tokens: 750
#   # reply_seconds: 9.5

# Meter at contracted rates instead of USD list price. Requires admin: or a
# managed: policy. With managed:, the same rates also go to signed-in clients.
# Rates below are placeholders, not real contract prices.
# pricing:
#   multiplier: 0.85
#   overrides:
#     - { upstream: anthropic, model: claude-sonnet-4-6, input: 3.30, output: 16.50, cache_read: 0.33, cache_write: 4.125 }

upstreams:
  - provider: anthropic
    auth:
      api_key: ${ANTHROPIC_API_KEY}

  # - provider: bedrock
  #   region: us-east-1
  #   auth: {}

  # - provider: mantle
  #   region: us-east-1
  #   models: [claude-opus-4-8, claude-opus-4-7, claude-haiku-4-5]
  #   auth: {}

  # - provider: anthropicAws
  #   region: us-east-1
  #   workspace_id: wrkspc_...
  #   auth:
  #     api_key: ${ANTHROPIC_AWS_API_KEY}

  # - provider: vertex
  #   region: us-east5
  #   project_id: example-prod
  #   auth: {}

  # - provider: foundry
  #   resource: example-foundry
  #   auth: { use_azure_ad: true }

auto_include_builtin_models: true
models:
  - id: claude-opus-4-8
    label: Claude Opus 4.8
    upstream_model:
      anthropic: claude-opus-4-8
      # bedrock: us.anthropic.claude-opus-4-8
      # mantle: anthropic.claude-opus-4-8
      # anthropicAws: claude-opus-4-8
      # vertex: claude-opus-4-8
      # foundry: <your-opus-deployment-name>
  - id: claude-sonnet-4-6
    label: Claude Sonnet 4.6
    upstream_model:
      anthropic: claude-sonnet-4-6
  - id: claude-haiku-4-5
    label: Claude Haiku 4.5
    upstream_model:
      anthropic: claude-haiku-4-5

managed:
  policies:
    - match: { groups: [contractors] }
      cli:
        availableModels: [claude-haiku-4-5]
        # allow auto-approves these tools; it does not block the rest.
        # Add deny rules to restrict tools.
        permissions: { allow: [Read, Grep] }
    - match: {}
      cli:
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        # Constrain the Default picker option to each policy's availableModels
        # instead of the built-in default, so no role gets a 400 on Default.
        # The contractors policy inherits this key.
        enforceAvailableModels: true
        permissions:
          allow: [Read, Grep, Edit]
          deny: ["WebFetch"]
        env: { HTTP_PROXY: http://proxy.example.com:8080 }

telemetry:
  forward_to:
    - url: https://otel.internal.example.com:4318
      headers:
        Authorization: Bearer ${OTEL_TOKEN}
```

## Client-side managed settings

Point each developer machine at the gateway through Claude Code's [managed settings](https://code.claude.com/docs/en/managed-settings.md). The gateway can't push the login keys itself, because they're what tell the client where the gateway is.

For the CLI, deploy a `managed-settings.json` file to each device, typically via your MDM platform. For the file path, see [where each mechanism stores the policy](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy).

In this example file, the two login keys route each developer's `/login` to your gateway:

```json theme={null}
{
  "forceLoginMethod": "gateway",
  "forceLoginGatewayUrl": "https://claude-gateway.internal.example.com",
  "parentSettingsBehavior": "merge"
}
```

`parentSettingsBehavior: "merge"` keeps Claude Desktop's delivery of the egress allowlist to its embedded Claude Code sessions working; [Deliver policy to Claude Desktop sessions](https://code.claude.com/docs/en/claude-apps-gateway#deliver-policy-to-claude-desktop-sessions) explains the mechanism and where the opt-in must sit.

To refuse Claude Code sessions that aren't on the gateway that `forceLoginGatewayUrl` names, add [`"allowedProviders": ["gateway"]`](https://code.claude.com/docs/en/settings-reference#allowedproviders) beside the login keys. Requires Claude Code v2.1.285 or later. Leave the `allowedProviders` key off the gateway host, where `claude gateway` refuses to run with it.

> [!NOTE]
>
> If you deliver settings through Group Policy on Windows or a configuration profile on macOS, Claude Code ignores [most keys](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) in the `managed-settings.json` file by default. Put all of the file's keys in that policy or profile too. Keep deploying the file: on Windows, Claude Code can use it when it can't read the registry.

### Connect Claude Desktop to a Claude apps gateway

For Claude Desktop, set the `bootstrapUrl` key in Claude Desktop's own [managed configuration](https://claude.com/docs/third-party/claude-desktop/configuration) to `<listen.public_url>/user/bootstrap`. On the gateway, opt users in with a `desktop` key in their policy, as [Claude Desktop overlay](#claude-desktop-overlay) describes.

If you set the `allowedProviders` key in `managed-settings.json`, Claude Desktop's Cowork and Code tab sessions must also match the list:

* **Claude Desktop signed in through your gateway**: for users whose gateway policy delivers settings under the [`code`](#choose-cli-or-code) key, Cowork and Code tab sessions already count as `"gateway"`. For other users, also add [`"customEndpoint"`](https://code.claude.com/docs/en/settings-reference#allowedproviders) and pin the gateway's URL as `ANTHROPIC_BASE_URL` in the `env` block of `managed-settings.json`.
* **Claude Desktop signed in to claude.ai**: to keep Cowork working, add [`"anthropic"`](https://code.claude.com/docs/en/settings-reference#allowedproviders) to the list, which also allows Claude Code sessions that connect directly to Anthropic.

### Set gateway sign-in keys in a managed source

Claude Code honors [`forceLoginGatewayUrl`](https://code.claude.com/docs/en/settings-reference#forcelogingatewayurl), [`gatewayInternalNetworks`](https://code.claude.com/docs/en/settings-reference#gatewayinternalnetworks), and the `"gateway"` value of [`forceLoginMethod`](https://code.claude.com/docs/en/settings-reference#forceloginmethod) from a managed source on the machine: `managed-settings.json`, the macOS plist or Windows HKLM registry, or a policy helper. For a developer's own `~/.claude/settings.json`, see [Set the gateway URL in user settings](https://code.claude.com/docs/en/claude-apps-gateway#set-the-gateway-url-in-user-settings).

Leave `forceLoginMethod` and `forceLoginOrgUUID` out of the gateway payload. Claude Code still reads both keys from the payload for its startup credential check. A developer who keeps an Anthropic-issued credential on the machine then sees the startup exit described under [Administrator policy requires a Cloud gateway sign-in](https://code.claude.com/docs/en/errors.md#administrator-policy-requires-a-cloud-gateway-sign-in) even after they sign in.

## Related

* [Claude apps gateway overview](https://code.claude.com/docs/en/claude-apps-gateway): quickstart and developer connection
* [Deployment guide](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md): IdP setup, container image, Kubernetes and Cloud Run, and operations
* [Spend limits](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md): per-developer caps and the Admin API
