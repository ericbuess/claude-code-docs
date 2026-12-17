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

# Claude apps gateway spend limits

> Cap each developer's spend through the Claude apps gateway by day, week, or month. Set limits with an Admin API; the gateway enforces them live.

Spend limits cap how much each developer can spend through your [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) in a given day, week, or month. When a developer passes their cap, the gateway returns `429` on their following requests until an admin raises the cap, or until the cap resets if it's above \$0. Use spend limits to give each developer, group, or the whole organization a ceiling on a credential everyone shares.

By default, a Claude apps gateway forwards all inference through one shared upstream credential, so your provider's bill attributes everything to that credential, not to individual developers. On Amazon Bedrock, [per-developer AWS cost attribution](https://code.claude.com/docs/en/claude-apps-gateway-config.md#per-developer-aws-cost-attribution) changes this.

## Set a cap

To cap spend, add the [`admin:`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin) block to `gateway.yaml` and restart the gateway. It then serves an admin API at `/v1/organizations/spend_limits` and enforces caps live on inference requests. To create or update a cap, send a `POST` request to that endpoint with `{scope, amount, period}`.

This request sets an org-wide default of \$500 per month for every developer:

```bash theme={null}
curl -sS https://claude-gateway.internal.example.com/v1/organizations/spend_limits \
  -H "x-api-key: $GATEWAY_ADMIN_WRITE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scope": {"type": "organization"}, "amount": "50000", "period": "monthly"}'
```

This request layers a tighter \$100-per-day cap on each member of the `contractors` group:

```bash theme={null}
curl -sS https://claude-gateway.internal.example.com/v1/organizations/spend_limits \
  -H "x-api-key: $GATEWAY_ADMIN_WRITE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scope": {"type": "rbac_group", "rbac_group_id": "contractors"}, "amount": "10000", "period": "daily"}'
```

The request body takes these fields:

| Field | Values | Description |
| - | - | - |
| `scope.type` | `user`, `rbac_group`, `organization` | `user` targets one developer by their OpenID Connect (OIDC) `sub`, the stable user ID your identity provider assigns; pass it as `scope.user_id`. `rbac_group` targets an [IdP group](https://code.claude.com/docs/en/claude-apps-gateway-config.md#managed) by name; pass it as `scope.rbac_group_id`. `organization` is the org-wide default. The gateway accepts all three; Anthropic's public `POST` is user-only today. |
| `amount` | Whole-number string of USD cents, or `null` | `null` is unlimited. `"0"` is a zero cap, which blocks every request. |
| `period` | `daily`, `weekly`, `monthly` | A scope can hold one cap per period, and each enforces independently: a developer is blocked if over any of them. |

A group or organization cap is a per-seat default that each member inherits. To give a whole group one monthly budget, [set a pooled budget](https://code.claude.com/docs/en/claude-apps-gateway-config.md#pooled-budget-order). Pooled budgets require v2.1.316 or later on each gateway replica.

For each period, a developer's effective cap resolves in this order:

1. A per-user override
2. The most restrictive of their group caps, or the least restrictive if you set [`admin.group_limit_mode: max`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin)
3. The org default
4. Unlimited

### Authenticate to the admin API

Send one of:

* An `x-api-key` header matching a key in [`admin.write_keys`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin) for full access, or `admin.read_keys` for `GET`-only access. Each key carries an `id` that appears in the audit log as `admin-key:<id>`, so give Terraform, CI, and each automation its own.
* A gateway bearer token whose `groups` claim includes one of [`admin.admin_groups`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin). This is full access and audits as `oidc:<sub>`, so prefer it for human admins.

## How enforcement works

When a developer is over any cap, their `/v1/messages` requests fail with a `429`, `error.type: billing_error`, and the header `x-should-retry: false`.

For a cap above `"0"`, the message gives the UTC date that cap resets. If you set [`admin.blocked_message`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin), the gateway appends it, as in this example:

```text theme={null}
spend limit reached · resets Dec 1 · request an increase at https://go.example.com/claude-limits
```

For a `"0"` cap, which a reset doesn't lift, the message has no date. When a developer exceeds several caps at once, the message describes the cap that resets last. The response also carries a `retry-after` header with the seconds until that cap's period ends.

Before v2.1.319 on the gateway server, the message named the period and reset time, such as `spend limit reached (daily; resets 2026-08-08 00:00 UTC)`. Before v2.1.225, the message was `spend limit reached` with no period, reset time, or `retry-after` header.

Caps reset on UTC calendar boundaries: daily at 00:00 UTC, weekly on Monday, and monthly on the first. The gateway never blocks `/v1/messages/count_tokens`, because token counting is free.

### How requests are priced

After each response, a usage meter reads the token counts and adds the cost to the daily, weekly, and monthly counters. The amounts are USD estimates; for billing, reconcile against your provider's usage reporting.

The meter picks each request's rates in this order:

1. A matching [`pricing.overrides`](https://code.claude.com/docs/en/claude-apps-gateway-config#pricing) row for the upstream that served the request. Requires v2.1.227 or later.
2. List price for the upstream model ID, the string the gateway sends to the provider, when the Claude Code cost table recognizes it. The table accepts Anthropic, Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry ID forms.
3. List price for the [`models[].id`](https://code.claude.com/docs/en/claude-apps-gateway-config#models) you mapped to that upstream ID, for upstream strings that carry no model name, such as an Amazon Bedrock application-inference-profile ARN or a Microsoft Foundry deployment name. Requires v2.1.218 or later.
4. The unknown-model tier of \$5/\$25 per million input/output tokens, so an ID the meter can't place is never free. The gateway warns at boot and once per ID at runtime when it uses this tier.

Whichever rate applies, the meter then multiplies the amount by [`pricing.multiplier`](https://code.claude.com/docs/en/claude-apps-gateway-config#pricing), default `1`. Requires a gateway server running Claude Code v2.1.227 or later.

When a stream ends without the upstream's final usage frame, the meter bills a floor estimate of about four characters per output token for text already sent to the client.

#### Long-prompt rates

The list price for [Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview) has a [higher rate for prompts over a token threshold](https://code.claude.com/docs/en/model-config.md#haiku-5-5-context-window-and-pricing). When Haiku 5.5 serves a request whose prompt exceeds the threshold, a gateway server running Claude Code v2.1.293 or later prices the whole request at that rate. The meter counts input tokens, cache reads, and cache writes toward that threshold.

If one of your `pricing.overrides` rows matches the request, that row's rates apply at any prompt length, unless the row sets [`long_prompt`](https://code.claude.com/docs/en/claude-apps-gateway-config#pricing).

### Postgres availability

The gateway's spend check queries Postgres with a two-second timeout. You choose what happens to a request when the store is unreachable or times out:

* **Fail open, the default**: the request proceeds, the gateway logs warnings, and the response omits the `anthropic-ratelimit-unified-*` headers
* **Fail closed**: set [`enforcement.fail_closed_on_error: true`](https://code.claude.com/docs/en/claude-apps-gateway-config#enforcement) to return a `429 billing_error` with the message `spend limit unavailable` and no period, reset time, or `retry-after` header

Fail-open only helps while your load balancer or orchestrator still routes traffic to the gateway. See [Outage behavior](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#outage-behavior) for `store.readiness_grace_seconds`, which keeps replicas passing their readiness check through a short outage.

### Usage warnings in Claude Code

Claude Code warns a developer as they approach their cap: once utilization passes 75%, and again past 95% of their most-consumed cap. When the gateway blocks a request, Claude Code shows the gateway's `429` message as is, including your `admin.blocked_message`. It also shows the cap in `/usage` and passes it to the developer's [status line](https://code.claude.com/docs/en/statusline.md#spend-limit-fields) script.

Each display needs a minimum Claude Code version on the developer's machine and on the gateway server:

| What the developer sees | Developer's machine | Gateway server |
| :- | :- | :- |
| Usage warnings at 75% and 95% | v2.1.225 or later | v2.1.225 or later |
| A **Spend limit** bar in `/usage` with the percentage of their cap used and when it resets, and a `rate_limits.spend_limit` object in the status line input | v2.1.251 or later | v2.1.225 or later |
| Their estimated spend and the cap in US dollars in the **Spend limit** bar, such as "\$271.40 / \$500.00 spent this month", and the same amounts plus the cap's period in the status line input | v2.1.284 or later | v2.1.284 or later |
| On a gateway with an [`admin:`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin) block, when no cap applies to them, their estimated spend under **Spend (UTC)** in `/usage`, such as "\$13.06 today · \$80.76 this week · \$272.06 this month" | v2.1.319 or later | v2.1.319 or later |

The warnings and the percentage come from the `anthropic-ratelimit-unified-*` headers, which the gateway adds to each successful `/v1/messages` response for a developer who has a cap. The spend a developer sees is the gateway's own [estimate](#how-requests-are-priced), the same figure it enforces the cap with.

Claude Code reads the dollar amounts with a separate request to the gateway, which it sends even if you set `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` on developers' machines. Before v2.1.295, Claude Code skipped that request when the variable was set, and `/usage` and the status line showed the percentage and the reset date, with no dollar amounts.

## Admin API reference

This table lists the admin endpoints that a Claude apps gateway serves:

| Method and path | Description |
| - | - |
| `GET /v1/organizations/spend_limits` | List configured caps, optionally filtered to one `scope_type` of `organization`, `rbac_group`, or `user`. Query: `?limit=&after_id=&before_id=&scope_type=`. |
| `POST /v1/organizations/spend_limits` | Create or update a cap for `{scope, period}`. |
| `GET /v1/organizations/spend_limits/{id}` | Fetch one cap by its `spl_`-prefixed ID. |
| `DELETE /v1/organizations/spend_limits/{id}` | Delete one cap. Returns `{type: "spend_limit_deleted", id}`. |
| `GET /v1/organizations/spend_limits/effective` | Resolved cap and to-date spend per principal per period. |
| `GET /v1/organizations/spend_limits/audit` | Admin mutation trail, newest-first. Query: `?limit=&after_id=`. |
| `GET /v1/organizations/analytics/cost` | Cost report: spend in USD cents for a range of up to 31 days from the required `starting_at` timestamp. For a row per developer or group, set `group_by[]` to `actor` or `rbac_group_id`. A developer in several groups counts in each group's row. Query: `?starting_at=&ending_at=&time_bucket_width=&group_by[]=&actor_ids[]=&rbac_group_ids[]=&order_by=&order=&limit=&page=`. Requires gateway v2.1.317 or later. |

Conventions mirror Anthropic's [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api):

* Cap amounts as whole-number strings of USD cents; `POST` rejects any other `currency` with `400`
* The `{type: "error", error: {type, message}, request_id}` error envelope
* A `request-id` response header on admin responses, success or error; error bodies also carry it as `request_id`

Every mutation writes a before/after row to `admin_audit` in the same transaction, attributed to `admin-key:<id>` or `oidc:<sub>`.

The gateway doesn't serve Anthropic's `spend_limit_increase_requests` endpoints.

### `/effective`

`GET /v1/organizations/spend_limits/effective` returns Anthropic's `SpendSummary` schema: each row is a principal for a period, with the resolved cap, period-to-date spend, and an `actor` object. Gateway-specific differences:

* `user_id` is the OIDC `sub`.
* `actor.name` and `actor.email_address` are `null` until the principal's first inference request through the gateway. The gateway has no user directory; it records last-seen values from each user's own session JWT.
* Each row also carries a `groups` array, the principal's last-seen IdP groups.
* Without a `user_ids[]` filter, it lists principals with recorded spend, because the gateway can't enumerate all org members.

The `/effective` endpoint accepts these query parameters:

| Query parameter | Description |
| - | - |
| `user_ids[]` | Repeatable. Filter to specific principals by OIDC `sub`. |
| `period[]` | Repeatable. Filter to `daily`, `weekly`, or `monthly` rows. |
| `sort` | `spend_desc` lists top spenders first. Requires exactly one `period[]`. |
| `q` | Case-insensitive substring filter over the OIDC `sub`, last-seen email, and last-seen display name. |
| `limit` / `page` | Page size, 1–1000 with a default of 20, and the opaque cursor from the previous response's `next_page`. |

> [!WARNING]
>
> `q=`, `user_ids[]=`, `page=`, and the cost report's `actor_ids[]=` ride GET query strings, so any fronting proxy or load balancer captures them in its access logs. If your PII log policy is strict, scrub these parameters there. A `page=` token contains the last row's identifying values as base64url.

### `/audit`

The `/audit` endpoint returns the spend-limit mutation trail: who changed which cap, with before/after snapshots, newest-first.

### Pagination

To get another page from one of these endpoints, pass the cursor that it takes:

* **`/spend_limits`**: pass a `spl_…` ID as either the `after_id` or the `before_id` parameter. Results are ordered by creation.
* **`/effective`**: pass the previous response's `next_page` token as the `page` parameter
* **`/audit`**: pass the numeric `id` of the last event on the previous page as the `after_id` parameter

The `limit` parameter sets a page size from 1 to 1000. The default is 100 on `/audit` and 20 on the other two.

## Log spend by group

To see what each team or project spends, pick a group that your IdP sends for its members, and set that group in their Claude Code settings. The gateway then logs that group with the tokens and cost of their requests. Caps, pooled budgets, and routing stay as they are.

Before you start, upgrade each gateway replica to Claude Code v2.1.327 or later. Developers' machines also need v2.1.327 or later.

**1. Set billing\_group\_tag on the gateway**

In the [`admin:`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin) block of `gateway.yaml`, set the `billing_group_tag` key to a short label such as `team`, and redeploy. The label stays between Claude Code and the gateway.

```yaml gateway.yaml theme={null}
admin:
  billing_group_tag: team
```

If this is the first `admin:` block in `gateway.yaml`, [spend tracking](#how-enforcement-works) also turns on when you redeploy, and developers see their spend in [`/usage`](#usage-warnings-in-claude-code).

**2. Have developers sign in again**

Have developers run `/login` to pick up the change, or wait up to [`session.ttl_hours`](https://code.claude.com/docs/en/claude-apps-gateway-config#session) for their sign-ins to renew.

**3. Set the group in Claude Code**

At any [settings level](https://code.claude.com/docs/en/settings.md#settings-precedence), set the [`attributionProject`](https://code.claude.com/docs/en/settings-reference#usage-through-a-claude-apps-gateway) key to the group. Spell it as your IdP sends it, letter case included. If Microsoft Entra ID sends group [Object IDs](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#configure-microsoft-entra-id), set the group's Object ID.

This repository settings file names the `payments` group and applies once the developer [trusts the folder](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust):

```json .claude/settings.json theme={null}
{
  "attributionProject": "payments"
}
```

**4. Total the cost for each group**

In the gateway's [audit log](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#logs), find the `spend.metered` event for each request that counts toward spend:

```json theme={null}
{"ts":"2026-11-12T12:42:56.799Z","evt":"spend.metered","request_id":"d4be8cb3-143f-430c-9898-bbe6c7129127","sub":"robin-0001","billing_group":"payments","model":"claude-opus-4-7","input_tokens":100000,"output_tokens":20000,"cache_read_input_tokens":0,"cache_creation_input_tokens":0,"cents":100}
```

Add up the `cents` field, the gateway's [estimate](#how-requests-are-priced) of the cost in US cents, for each `billing_group` value. Keep the events in your log pipeline, because the gateway doesn't store them.

To set the group from the gateway, serve the `attributionProject` key in a gateway [policy](https://code.claude.com/docs/en/claude-apps-gateway-config.md#managed). If you create a policy for this, it can replace a developer's [current policy](https://code.claude.com/docs/en/claude-apps-gateway-config.md#apply-every-matching-policy) or [endpoint-managed settings](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).

To include Claude Desktop's Code tab in a group's total, first meet the conditions in [Apply `code` settings in the Code tab](https://code.claude.com/docs/en/claude-apps-gateway-config#apply-code-settings-in-the-code-tab). Then put a setting, such as `attributionProject`, under a gateway policy's `code` key. In the same edit, [rename every `cli` block to `code`](https://code.claude.com/docs/en/claude-apps-gateway-config#choose-cli-or-code) so the gateway can start. Spend from Cowork, Chat, and other Code tab sessions can be missing from the total.

### Fix spend missing from a group's total

If a developer's spend is missing from their group's total, find their `spend.metered` events with no `billing_group` field and check those for a `billing_group_ignored` field:

* **`billing_group_ignored: true`**: your IdP didn't send the group that the request named. Compare the developer's `attributionProject` value with the `groups` array that the [admin API](#authenticate-to-the-admin-api)'s [`/effective`](#%2Feffective) endpoint returns for them.

  Microsoft Entra ID omits groups for a developer in more than 200 groups. Have Entra [send fewer groups](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles#group-overages) and [keep the ones that your settings name](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#request-headers-too-large-after-sign-in).
* **No `billing_group_ignored` field**: check that the developer has set `attributionProject`, runs v2.1.327 or later, and trusts the repository's folder. If they signed in before you set `billing_group_tag`, have them run `/login`. If the developer uses Claude Desktop's Code tab, check the conditions in [Apply `code` settings in the Code tab](https://code.claude.com/docs/en/claude-apps-gateway-config#apply-code-settings-in-the-code-tab).

Ignore the event from Claude Code's usage-limits check, such as at startup. It has no group and shows one output token at most.

## Data lifecycle

The Claude apps gateway keeps these spend-related tables, and an hourly sweep enforces the retention windows:

| Table | Contents | Retention |
| - | - | - |
| `spend` | Per-principal period-to-date counters in cents | [`admin.spend_retention_months`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin), default 13 |
| `spend_limits` | The configured caps and pooled budgets | Until deleted via the API |
| `admin_audit` | The mutation trail | [`admin.audit_retention_days`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin), default 365 |
| `principal_emails` | Each principal's last-seen email, display name, and IdP groups. Contains PII. | [`admin.identity_retention_days`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin) since last activity, default 90 |
| `principal_groups` | From gateway v2.1.317, the IdP groups in each principal's tokens, by UTC day. Contains PII. | [`admin.identity_retention_days`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin) from the row's day, default 90 |
| `pooled_spend` | From gateway v2.1.316, each group's monthly spend against its pooled budget, in cents. | [`admin.spend_retention_months`](https://code.claude.com/docs/en/claude-apps-gateway-config#admin), default 13 |

When a developer leaves, delete any per-user cap via `DELETE /v1/organizations/spend_limits/{id}`; their spend and identity rows age out on the retention windows listed in this section.

## Related

* [`admin` and `enforcement` configuration](https://code.claude.com/docs/en/claude-apps-gateway-config#admin): enabling the admin API and tuning retention
* [Deployment guide](https://code.claude.com/docs/en/claude-apps-gateway-deploy.md#postgres): Postgres schema and backup guidance
