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

# Set up Claude Code for a HIPAA-ready organization

> Prepare computers and organization settings to run Claude Code under the unified HIPAA configuration, with cloud sessions, scheduled tasks, and Remote Control.

The unified HIPAA configuration is an organization setting on Claude Enterprise plans, for organizations that handle protected health information (PHI) and have a Business Associate Agreement (BAA) with Anthropic. It includes chat, Claude Code (local mode), Cowork (local mode), unified Claude, Claude Code cloud sessions, scheduled tasks that run in the cloud, and Remote Control. It also restricts features in these products.

Applying the unified HIPAA configuration doesn't turn on cloud sessions, cloud scheduled tasks, or Remote Control. Your BAA covers cloud sessions, cloud scheduled tasks, and Remote Control only after the unified HIPAA configuration is applied and an Owner has the feature turned on.

Instead of the unified configuration, your organization might have one of these:

* **[The earlier HIPAA configuration](https://support.claude.com/en/articles/17318731#h_0661d987dc)** for Claude Code (local mode) and Cowork (local mode): cloud sessions, cloud scheduled tasks, and Remote Control aren't available under it
* **[HIPAA enabled for chat only](https://support.claude.com/en/articles/17318731#h_8fa7e371d8)**: no HIPAA configuration is applied to Claude Code or Cowork. See [Healthcare compliance (BAA)](https://code.claude.com/docs/en/legal-and-compliance.md#healthcare-compliance-baa) for when your BAA extends to Claude Code.

To find out whether the unified one is applied, see [Check which configuration is applied](#check-which-configuration-is-applied). On this page, "the HIPAA configuration" means the unified one or the earlier one.

> [!NOTE]
>
> "(local mode)" means a local session, not a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md). Local sessions run in one of these places:
>
> * Claude Code in the terminal
> * Claude Code in the Code tab of Claude Desktop
> * Cowork in Claude Desktop
>
> The Claude Code extensions for VS Code and JetBrains aren't part of (local mode). They keep working with the HIPAA configuration applied, but your BAA doesn't cover them. See the [Implementation Guide](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide) for the full list of Eligible Services.

This page is for the IT or security administrator who prepares developers' computers, and for the Owner who turns on cloud features. The Primary Owner of your Claude organization applies the configuration itself. [Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731) explains what your BAA includes, which settings turn off, and how to apply the configuration.

If members of your organization also use Cowork, follow [Set up Cowork (local mode) for a HIPAA-ready organization](https://claude.com/docs/cowork/hipaa-setup) as well.

The table shows when to do each part of the setup:

| When | What to do |
| :- | :- |
| Before the configuration is applied | [Prepare computers](#prepare-computers-before-the-hipaa-configuration-is-applied), starting with a [backup of local work](#back-up-local-work). Read [what applying the unified configuration changes](#what-applying-the-unified-configuration-changes) |
| After it's applied | [Confirm the configuration on a computer](#confirm-the-configuration-on-a-computer), then [check which cloud features stayed on](#what-applying-the-unified-configuration-changes) |
| At least 1 hour after it's applied | [Turn on cloud sessions and Remote Control](#turn-on-cloud-sessions-and-remote-control), if your organization plans to use them |
| Ongoing | [Manage local session data](#manage-local-session-data). Before you give a member access to Claude Code, [have them back up local work](#back-up-local-work) |

## Prepare computers before the HIPAA configuration is applied

We recommend you start with the tasks in this section and complete them before the configuration is applied.

### Back up local work

Ask developers to back up [local work](#manage-local-session-data) before you [deploy managed settings](#deploy-managed-settings). After the configuration is applied, their computers can permanently delete work that has been idle for 30 days, or for the cleanup period you or the developer set. That covers Code tab sessions, Cowork (local mode) tasks, and Claude Code transcripts and prompt history. This can start within minutes of the app next opening.

If your organization already has the earlier (local mode) configuration, moving to the unified one doesn't delete local work. The cleanup that already runs on developers' computers continues.

> [!WARNING]
>
> With the HIPAA configuration applied, ask members to back up local work before you give them access to Claude Code. That includes moving them from a **Chat** seat to a **Chat + Claude Code** seat. Afterwards, their computers can permanently delete work that has been idle for 30 days, or for the cleanup period that's set.

### Check how developers sign in and connect

The HIPAA configuration takes effect only in sessions where a developer signs in with a Claude Enterprise account and Claude Code connects directly to the Claude API. On any other connection, developers can keep using Claude Code, but it doesn't apply the [HIPAA configuration](#what-developers-see-in-claude-code).

The table shows which connections are eligible. To find out whether your BAA covers a session in a "No" row, see [Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731).

| How Claude Code connects | Eligible for the HIPAA configuration |
| :- | :- |
| A Claude Enterprise account, connecting directly to the Claude API | Yes |
| Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, Claude Platform on AWS, or a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) | No |
| An [LLM gateway](https://code.claude.com/docs/en/llm-gateway) or any other custom `ANTHROPIC_BASE_URL` | No |
| `ANTHROPIC_AUTH_TOKEN` or `apiKeyHelper`, on a computer with no Claude Enterprise sign-in | No |
| A Claude Console API key or [federation credentials](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials) | No. These sessions belong to a Claude Console organization, which has its own agreement and settings |

#### Check how a computer connects

Open a terminal on the computer, run `claude`, and enter `/status` at the prompt. The **Status** tab shows these lines:

| Line | When it appears |
| :- | :- |
| `Login method` and `Organization` | The session is signed in with a claude.ai account. For a Claude Enterprise account, `Login method` reads `Claude Enterprise account` and `Organization` shows your organization |
| `API provider` | Only when the session uses a cloud provider or a Claude apps gateway |
| `Anthropic base URL` | Only when `ANTHROPIC_BASE_URL` is set |

If a computer uses a connection that isn't eligible for the HIPAA configuration, you can use [managed settings](#deploy-managed-settings) to block cloud providers, gateways, and credentials set with `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or `apiKeyHelper`.

### Update Claude Code and Claude Desktop

The HIPAA configuration requires Claude Code v2.1.285 or later and Claude Desktop v2.19675.0 or later. If your organization uses both the terminal and the [Claude Desktop app](https://code.claude.com/docs/en/desktop.md), update both.

To read the installed Claude Code version, run this command in a terminal. It's the same in Bash, Zsh, and PowerShell:

```bash theme={null}
claude --version
```

A supported installation prints `2.1.285 (Claude Code)` or a higher number.

To read the installed Claude Desktop version, see [Check your version](https://code.claude.com/docs/en/desktop.md#check-your-version).

#### What developers see on an older version

For organizations with the HIPAA configuration, Anthropic's servers reject requests from versions older than the minimum version. Anthropic raises the minimum version over time.

| App | What a developer sees on an older version |
| :- | :- |
| Claude Code | Each request fails with an [`API Error`](https://code.claude.com/docs/en/errors#claude-code-does-not-support-this-model) that names the minimum version and the version the developer is on |
| Claude Desktop | An **Update required** dialog that tells the developer to update Claude Desktop to continue using the **Code** tab |

To keep developers on a supported version, [keep Claude Code updated](https://code.claude.com/docs/en/setup.md#update-claude-code). For Claude Desktop, see [Update Claude Desktop](https://claude.com/docs/cowork/hipaa-setup#update-claude-desktop).

### Allow network access

Allow the hosts in this table through your proxy and firewall, over HTTPS on port 443. Allow each whole host, not individual paths.

| Host | Needed for |
| :- | :- |
| `api.anthropic.com` | Claude API requests, telemetry, and the organization policy that tells Claude Code the HIPAA configuration is on |
| `claude.ai`, `claude.com`, `platform.claude.com` | Sign-in and token refresh |
| `sso.claude.com` | Sign-in, when your organization uses single sign-on |
| `downloads.claude.ai` | The native installer and its updates |
| `mcp-proxy.anthropic.com` | [Connectors from claude.ai](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) |

This table lists the hosts a native install of Claude Code needs in the terminal to sign in, run, and update. These pages list the rest:

* **Other install methods and optional features**: [Network access requirements](https://code.claude.com/docs/en/network-config.md#network-access-requirements) lists the hosts that npm and Homebrew installs check for updates, and the hosts for features such as plugin installs
* **The Code tab and Cowork**: [Desktop network access requirements](https://code.claude.com/docs/en/desktop.md#network-access-requirements) lists the additional hosts Claude Desktop needs
* **Proxies that inspect TLS**: [Custom CA certificates](https://code.claude.com/docs/en/network-config.md#custom-ca-certificates) shows how to trust your proxy's certificate

Sessions that go through a corporate HTTPS proxy are still eligible for the HIPAA configuration, as long as the proxy can reach the hosts in the table.

Claude Code learns that your organization has the HIPAA configuration by fetching your organization's policy from `api.anthropic.com`, when it starts and again about every hour while the session is in use. The policy is a record of your organization's HIPAA status and the feature restrictions that follow from it.

To check whether one computer has fetched the policy, see [Confirm the configuration on a computer](#confirm-the-configuration-on-a-computer).

### Deploy managed settings

You can use [managed settings](https://code.claude.com/docs/en/managed-settings.md) to direct developers to sign in with a Claude Enterprise account, to block cloud providers and gateways, and to set how many days every computer keeps local session data. The settings apply whether or not the HIPAA configuration is in effect.

The settings in this section are a sample that we recommend as a starting point. Your organization is responsible for deciding what its own environment needs and for confirming that its configuration meets those needs.

The following sample sets four keys that you could add to the [managed settings](https://code.claude.com/docs/en/managed-settings.md#choose-a-delivery-mechanism) your organization deploys:

```json theme={null}
{
  "forceLoginMethod": "claudeai",
  "forceLoginOrgUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "allowedProviders": ["anthropic"],
  "cleanupPeriodDays": 30
}
```

For a fuller `managed-settings.json` with sandboxing, a network allowlist, credential protections, and local data retention, see `settings-hipaa.json` and `README-hipaa.md` in the [settings examples repository](https://github.com/anthropics/claude-code/tree/main/examples/settings).

If developers will run cloud sessions, have an Owner set their policy in [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), because managed settings that you deploy to computers don't reach cloud sessions. Include the keys from your managed settings file.

#### What each key does

The table shows what to set each key to and what Claude Code enforces for it.

| Key | Set it to | What Claude Code enforces |
| :- | :- | :- |
| [`forceLoginMethod`](https://code.claude.com/docs/en/settings-reference#forceloginmethod) | `"claudeai"` | Claude Code directs developers to claude.ai sign-in instead of Claude Console |
| [`forceLoginOrgUUID`](https://code.claude.com/docs/en/settings-reference#forceloginorguuid) | Your organization ID, which an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) can copy from [claude.ai admin settings](https://claude.ai/admin-settings/organization) | Claude Code exits at startup when the claude.ai sign-in belongs to another organization |
| [`allowedProviders`](https://code.claude.com/docs/en/settings-reference#allowedproviders) | `["anthropic"]` | Claude Code refuses to start on a cloud provider or a gateway |
| [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) | The number of days your records policy lets a computer keep session data | Every computer deletes old session data after the same number of days |

> [!WARNING]
>
> Check the `forceLoginOrgUUID` value before you deploy it. If it doesn't match your organization ID, Claude Code exits at startup for every developer who signs in with a claude.ai account.

The HIPAA configuration doesn't limit `cleanupPeriodDays`, so a developer can raise it in their own settings. When you set it in managed settings, Claude Code ignores the developer's value.

With `forceLoginMethod` or `forceLoginOrgUUID` set, Claude Code also refuses sessions that authenticate with `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or `apiKeyHelper`.

#### Confirm the settings loaded

On a computer that has the settings, run `claude`, sign in with a Claude Enterprise account, and enter `/status`. The `Setting sources` line lists `Enterprise managed settings` followed by the source in parentheses, such as `(file)`, and the `Allowed providers` line reads `Anthropic API (managed allowedProviders)`. If `Setting sources` doesn't list it, or the `Allowed providers` line is missing, see [Check that a policy is in force](https://code.claude.com/docs/en/managed-settings.md#check-that-a-policy-is-in-force).

#### Sessions the managed settings keys don't block

Even with these keys deployed, some sessions can still run without the HIPAA configuration:

* **Claude Console sign-ins and federation credentials**: `forceLoginOrgUUID` checks only claude.ai sign-ins. [Restrict login to your organization](https://code.claude.com/docs/en/authentication.md#restrict-login-to-your-organization) lists what Claude Code checks for each sign-in path and credential.
* **Server-managed settings**: if your organization also uses [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), have an Owner add the same keys there. [How Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) explains which source applies.
* **Versions older than v2.1.285**: these versions ignore `allowedProviders`, so they can still start on a cloud provider or a gateway. To make v2.1.163 through v2.1.284 refuse to start, you can add [`requiredMinimumVersion`](https://code.claude.com/docs/en/settings-reference#requiredminimumversion) set to `"2.1.285"` to the same managed settings as the [sample keys](#deploy-managed-settings). Versions before v2.1.163 ignore `requiredMinimumVersion` as well as `allowedProviders`, so [update those computers](#update-claude-code-and-claude-desktop).

To find out whether your BAA covers a session that runs without the HIPAA configuration, see [Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731).

### Restrict Claude Desktop sign-in

If developers use the Code tab of Claude Desktop, also set `forceLoginOrgUUID` in the Claude Desktop policy, as [Restrict sign-in to your organization](https://code.claude.com/docs/en/desktop.md#restrict-sign-in-to-your-organization) describes. If you set it only in Claude Code's managed settings, a developer who already uses a Claude API key or Claude Console account in Claude Desktop can keep running Code tab sessions with it.

## Confirm the configuration on a computer

Run this check on one managed computer after the configuration is applied to your organization.

This check confirms local sessions only, and shows the same result under the earlier (local mode) configuration and the unified one. To check whether the unified configuration is applied, see [Check which configuration is applied](#check-which-configuration-is-applied).

**1. Restart Claude Code**

Quit any running session, open a terminal, and run `claude`. A running session that's in use picks up the configuration within about an hour without a restart. When you restart, Claude Code fetches it right away.

**2. Check the startup notice**

Confirm that Claude Code prints `Per your organization's policy, some features are limited · /status for details` when it starts.

**3. Check the footer**

Confirm that a `HIPAA configured` tag appears at the right of the footer, below the prompt. Before v2.1.286, the tag read `HIPAA`.

**4. Run /status**

Enter `/status` at the prompt. Confirm that the **Status** tab lists `HIPAA` on the `Organization configuration` line.

**5. Check Claude Desktop**

Applying the HIPAA configuration can turn the Code tab off for your organization. If developers use the Code tab, ask an Owner to make sure the **Desktop** toggle in [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) is on. For Cowork, see [Confirm the HIPAA configuration in Claude Desktop](https://claude.com/docs/cowork/hipaa-setup#confirm-the-hipaa-configuration-in-claude-desktop).

Reload Claude Desktop or sign in again. Confirm that the title bar shows a **HIPAA configured** label. On a Mac, open the sidebar to see it.

If `HIPAA` is missing from `/status`, check these causes in order:

1. **The wrong account or connection**: confirm that `/status` shows your organization on the `Organization` line, and shows no `API provider` or `Anthropic base URL` line. [Check how developers sign in and connect](#check-how-developers-sign-in-and-connect) lists which sign-in and connection methods aren't eligible for the configuration.
2. **A blocked policy fetch**: look for an `Organization policy` line in `/status`, which gives the cause. Outside a session, run `claude doctor` and read the same line, which says where Claude Code loaded the policy from or why the policy didn't load. Allow `api.anthropic.com` through your proxy, then restart Claude Code.
3. **The configuration isn't applied yet**: ask the Primary Owner whether they have applied the configuration.

## Cloud sessions and Remote Control under the HIPAA configuration

An Owner can turn on cloud sessions, cloud scheduled tasks, and Remote Control once the unified HIPAA configuration is applied to your organization.

### Check which configuration is applied

To find out whether the unified configuration is applied, have an [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) open [**Organization settings > Data and privacy**](https://claude.ai/admin-settings/data-privacy-controls) and look below the **HIPAA configuration** row:

* **A Unified HIPAA configuration row with a check mark and no button**: it's applied.
* **A row whose title ends in HIPAA configuration, with an Apply button**: it isn't applied yet. Only the Primary Owner can apply it, and you can't undo it. If the button is grayed out for the Primary Owner, have them hover over it to see why.
* **A button that says only Apply HIPAA configuration**: the unified configuration isn't applied, and clicking the button doesn't apply it. Contact your Anthropic account team, or [Anthropic Support](https://support.claude.com) if you don't have one.
* **None of these**: ask your account team or Anthropic Support whether it's applied.

### What applying the unified configuration changes

Applying the configuration can turn off cloud sessions, cloud scheduled tasks, and Remote Control. Any that were already on and available to your members can stay on. After you apply, check all three toggles and turn off any that your policies don't allow:

* **Cloud sessions** and **Remote Control**: at [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code)
* **Scheduled tasks**: at [**Organization settings > Capabilities > Automation**](https://claude.ai/admin-settings/capabilities)

Applying the configuration also changes GitHub and network access:

* **GitHub**: the built-in GitHub integration turns off at [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors), so developers can't connect a github.com account. Cloud sessions and cloud scheduled tasks can still clone and fetch with an account that a developer connected before you applied the configuration. They can also push to non-public repositories in your organization's [linked GitHub accounts](https://code.claude.com/docs/en/admin-setup.md#connected-github-accounts) if the [Claude GitHub App](https://github.com/apps/claude) has access to them.
* **Network egress**: network egress turns off unless an Owner accepted its terms and that acceptance is on record. If it stayed on, review the rows under **Allow network egress** at [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities), because sessions in personal environments use them.

Sessions and scheduled runs that started before, or just after, the configuration is applied aren't stopped. They can keep their earlier network access.

> [!WARNING]
>
> If your organization has [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention.md) for Claude Code, applying the unified HIPAA configuration also ends it, and you can't undo this.

### Turn on cloud sessions and Remote Control

Work through the steps in this section in order with an Owner. Turn on only what your policies allow. Wait at least 1 hour after the configuration is applied. While the hour runs, the **Unified HIPAA configuration** row on the **Data and privacy** page shows when it ends.

If your organization has Zero Data Retention for Claude Code, Anthropic turns it off automatically, usually about an hour after you apply. Until then, cloud sessions, cloud scheduled tasks, and Remote Control stay unavailable, and the row shows **Cloud features aren't available yet** instead of an end time. Start the steps once that message is gone. Contact your Anthropic account team if it's still there a day after you apply.

#### Turn on feature toggles

[After the wait](#turn-on-cloud-sessions-and-remote-control), have an Owner go to [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) and turn on **Cloud sessions**. Then turn on **Remote Control** if you want it, which needs cloud sessions on.

#### Decide on GitHub and network access

Review your own network policy before you decide on GitHub and network access. Both can open an outbound path from cloud sessions, and your BAA doesn't cover data that leaves through them. If you leave GitHub off, sessions can [still use GitHub accounts that developers connected before you applied the configuration](#what-applying-the-unified-configuration-changes). Skip any of the next four steps that you don't need.

**1. Check network egress that stayed on**

If **Allow network egress** stayed on at [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities), turn it off or change rows you no longer want. Sessions in personal environments, and code execution in chat and Cowork, use them.

**2. If you want GitHub, turn it back on**

If developers need to connect a github.com account, turn GitHub back on at [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) and accept the notice.

**3. If sessions push, link your GitHub organization**

To let sessions push to a GitHub organization that isn't linked yet, link it at [**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control) while GitHub is turned on under **Connectors**. Whoever makes the link must be an owner of that GitHub organization. The GitHub organization needs the Claude GitHub App installed, with access to each repository that sessions push to.

**4. If sessions need more domains, allow them**

If cloud sessions need a domain, such as a package registry, have an Owner follow [Network access with the unified HIPAA configuration](https://code.claude.com/docs/en/cloud-environments.md#network-access-with-the-unified-hipaa-configuration).

#### Add permissions to custom roles

If your organization uses [custom roles](https://support.claude.com/en/articles/13930452), add the permissions at [**Organization settings > Roles**](https://claude.ai/admin-settings/roles), so that members with those roles can use the features. Remote Control needs both the cloud sessions permission and the **Claude Code remote control** permission. Scheduled tasks have their own permission.

#### Decide on scheduled tasks

While the **Scheduled tasks** toggle is on, developers' cloud scheduled tasks run, even with **Cloud sessions** off. Any that came due while the toggle was off runs once, from seconds to about an hour after you turn it on.

Set the **Scheduled tasks** toggle at [**Organization settings > Capabilities > Automation**](https://claude.ai/admin-settings/capabilities):

* **If you want [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md)**: turn it on
* **Otherwise**: make sure it's off

If the **Scheduled tasks** toggle is on, ask developers right away to [review their cloud scheduled tasks](https://code.claude.com/docs/en/routines.md#edit-and-control-scheduled-tasks), and to pause or delete any they no longer want. Each developer sees only their own tasks, and only while the toggle is on. On the web, the task list also needs **Cloud sessions** on.

#### Update managed settings and restart Claude Code

To allow Remote Control, remove [`disableRemoteControl`](https://code.claude.com/docs/en/settings-reference#disableremotecontrol) from your managed settings if it's set to `true` there, as it is in the [`settings-hipaa.json` example](https://github.com/anthropics/claude-code/tree/main/examples/settings). If you copied the key into server-managed settings, remove it there too.

When you finish, ask developers to restart Claude Code so it picks up the changes.

### What developers see in cloud sessions

These limits apply even after an Owner turns cloud sessions on:

| What a developer notices | Why |
| :- | :- |
| A push to a github.com repository is refused | The repository is public, or no Claude GitHub App installation that your organization linked under **Git providers** covers it |
| A cloud session can't reach a domain | An Owner sets which domains cloud sessions can reach. [Ask an Owner to allow the domain](https://code.claude.com/docs/en/cloud-environments.md#network-access-with-the-unified-hipaa-configuration) by its exact name. Cloud sessions skip wildcard entries and internal names, such as names ending in `.internal` or `.local` |
| `claude --cloud` refuses to upload a local repository | Uploading a local repository is off. To start the session from GitHub, the developer [connects GitHub](https://code.claude.com/docs/en/web-quickstart.md#connect-github) if they haven't, which needs an Owner to [turn GitHub on](#decide-on-github-and-network-access). Then have the Claude GitHub App installed on the repository and push the branch |
| `/web-setup` is unavailable | Quick setup is off. Developers connect GitHub in the browser instead |
| The WebFetch tool is unavailable | WebFetch is off in cloud sessions too |
| [`/big-bets`](https://code.claude.com/docs/en/claude-code-on-the-web#big-bets), [Code Review](https://code.claude.com/docs/en/code-review.md), [ultrareview](https://code.claude.com/docs/en/ultrareview.md), and [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) are unavailable | No setting turns them on |
| A cloud session can't be shared | Session sharing is off until an Owner turns on **Share cloud sessions** at [**Organization settings > Data and privacy**](https://claude.ai/admin-settings/data-privacy-controls) |

## What developers see in Claude Code

With the HIPAA configuration applied, some Claude Code features are off or behave differently in the terminal. The table lists the changes developers are most likely to ask you about. For the earlier configuration, the [HIPAA feature availability table](https://support.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers) lists Claude Code and Cowork features, including the ones an Owner can turn back on. For the unified one, see [Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731).

| What a developer notices | Why |
| :- | :- |
| The WebFetch tool is unavailable | WebFetch is off. Web search still works |
| `--cloud`, `/teleport`, and [Remote Control](https://code.claude.com/docs/en/remote-control.md) are refused | [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) and Remote Control are off. An Owner can turn them on once the [unified HIPAA configuration](#cloud-sessions-and-remote-control-under-the-hipaa-configuration) is applied |
| `/feedback` and `/bug` are unavailable | Feedback submission is off |
| Claude can't publish an [artifact](https://code.claude.com/docs/en/artifacts.md) | Artifact publishing is off |
| MCP tools load into context upfront | [MCP tool search](https://code.claude.com/docs/en/mcp.md#configure-tool-search) is off. Neither `ENABLE_TOOL_SEARCH` nor managed settings turns it back on |
| An MCP server or hook that reads `ANTHROPIC_API_KEY` stops authenticating | Claude Code [removes Anthropic credentials](#anthropic-credentials-in-commands-hooks-and-mcp-servers) from the processes it starts |
| Restrictions remain after `/login` to a different organization | The HIPAA status lasts until Claude Code restarts |

### Anthropic credentials in commands, hooks, and MCP servers

With the HIPAA configuration applied, Claude Code removes the credentials it uses to reach Anthropic, such as `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`, from the environment of the shell commands, hooks, and MCP servers it starts.

The HIPAA configuration doesn't remove cloud provider or GitHub credentials, so a command that pushes to GitHub or calls another service still works with that developer's access. Your BAA with Anthropic doesn't cover the data it sends there. See the [Implementation Guide](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide) for the full list of Eligible Services.

## Restrict what Claude Code can reach from a developer's computer

By default, programs that Claude Code starts on a developer's computer can reach the same files and services the developer can.

These programs include:

* Shell commands that Claude runs
* Hooks and local MCP servers, including ones that come from a plugin
* Programs that a [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) starts

Those programs keep the developer's access when you [block a connector](https://code.claude.com/docs/en/mcp.md#organization-controls-on-connector-tools) and while [WebFetch is off](https://code.claude.com/docs/en/tools-reference.md#webfetch-availability). For example, after you block the Slack connector, Claude can't use that connector, but a shell command or hook can still connect to Slack.

To limit what runs and which hosts shell commands can connect to, set these restrictions in [managed settings](#deploy-managed-settings):

| To restrict | Setting |
| :- | :- |
| Which commands Claude runs | [Permission rules](https://code.claude.com/docs/en/permissions.md#managed-settings) |
| Which hosts sandboxed shell commands connect to | [Required Bash sandboxing](https://code.claude.com/docs/en/sandbox-admin-config.md#enforce-sandboxing-with-managed-settings), with a [locked list of allowed hosts](https://code.claude.com/docs/en/sandbox-admin-config.md#keep-developers-from-widening-the-policy) |
| Hooks and mods that developers and their plugins add | The [`allowManagedHooksOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedhooksonly) key. Check [what still runs](https://code.claude.com/docs/en/settings-reference.md#what-runs-under-allowmanagedhooksonly) when it's set |
| Which MCP servers load | [Managed MCP configuration](https://code.claude.com/docs/en/managed-mcp.md), such as an allowlist of servers |
| Where developers install plugins from | [Marketplace allowlist or blocklist](https://code.claude.com/docs/en/plugins/org.md#restrict-what-users-can-install) |

Blocking a connector or requiring the sandbox leaves gaps such as these:

* **Plugins with their own MCP server**: blocking a connector doesn't block a plugin that includes its own server for the same service. To block those, [restrict MCP servers](https://code.claude.com/docs/en/managed-mcp.md#policy-based-control-with-allowlists-and-denylists) in the managed settings you install on each computer.
* **Programs outside the sandbox**: hooks, local MCP servers, and mods [run outside the sandbox](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox), and by default developers can exclude commands from it. Bash sandboxing [isn't a security boundary](https://code.claude.com/docs/en/sandboxing.md).

To limit anything else that runs on a developer's computer, use your device management and firewall tools.

## Manage local session data

Claude Code (local mode) and Cowork (local mode) store session data on each developer's computer. Securing and deleting that data is your organization's responsibility.

This section covers data on computers only. Cloud sessions are stored on Anthropic's servers. [Remote Control transcripts](https://code.claude.com/docs/en/remote-control.md) are stored there as well as on the computer. See [Data usage](https://code.claude.com/docs/en/data-usage.md).

### Claude Code data

[Application data](https://code.claude.com/docs/en/claude-directory.md#application-data) lists what Claude Code (local mode) stores on a computer, what its retention sweep deletes after `cleanupPeriodDays`, and what stays until someone deletes it. The same page states what differs in an organization with the HIPAA configuration applied.

The retention sweep runs only when someone starts Claude Code, so a computer where nobody starts it keeps its data.

### Code tab data

The Code tab stores data in these places:

* **Transcripts**: in `~/.claude/projects/`, alongside terminal transcripts. [Cleaned up automatically](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically) states when the retention sweep deletes them.
* **The Claude Desktop data folder**: `~/Library/Application Support/Claude` on macOS. On Windows, `%APPDATA%\Claude`, or `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude` for the installer downloaded from Anthropic, so check both. With the HIPAA configuration applied, Claude Desktop deletes local Code tab sessions that have been inactive for longer than `cleanupPeriodDays`, including starred ones. It deletes them only while it's running. Claude Desktop handles a deleted session's worktree in one of these ways:
  * **No uncommitted changes, the session isn't starred or pinned, and no other session is using the worktree**: Claude Desktop removes the worktree
  * **Any other case**: the worktree stays on the computer

On Windows, `~` means `%USERPROFILE%`.

### Cowork data

[Manage Cowork data on each computer](https://claude.com/docs/cowork/hipaa-setup#manage-cowork-data-on-each-computer) lists where Cowork (local mode) stores data and what Claude Desktop deletes.

### Delete session data right away

If your organization needs a developer's session data removed before the [retention sweep](#claude-code-data) deletes it, you can remove most of it with the [`claude purge`](https://code.claude.com/docs/en/claude-directory#clear-local-data) command.

The purge deletes the following data:

* Transcripts and auto memory in `~/.claude/projects/`
* Entries in the `tasks/`, `debug/`, and `file-history/` folders in `~/.claude/`
* Prompt history in `~/.claude/history.jsonl`
* Project entries in `~/.claude.json`

Before you purge, sign in to the computer as that developer, quit Claude Desktop completely, and exit every Claude Code session running in a terminal or editor. New prompts typed in a session that's still open in a terminal are saved after the purge.

In each environment where the developer uses Claude Code, such as Windows and WSL, run these commands to stop [background sessions](https://code.claude.com/docs/en/agent-view.md#manage-sessions-from-the-shell) and then purge the data:

```bash theme={null}
claude daemon stop --any
claude purge --all --yes
```

To see the deletion plan and confirm it first, omit the `--yes` flag.

> [!NOTE]
>
> The `claude purge` command requires Claude Code v2.1.288 or later. On v2.1.126 through v2.1.287, run `claude project purge --all --yes` as the second command.

The purge leaves other data that can contain session content, so check these places too:

* **Background session folders in `~/.claude/jobs/`**: run [`claude rm <id>`](https://code.claude.com/docs/en/agent-view#manage-sessions-from-the-shell) for each session, where `<id>` is the folder's name. If Claude Code [refuses to delete the session](https://code.claude.com/docs/en/agent-view.md#delete-a-session-after-claude-code-refuses), its folder remains.
* **The Claude Desktop data folder and Cowork data**: see [Code tab data](#code-tab-data) and [Cowork data](#cowork-data) for their locations.
* **Other paths, such as pasted text in `~/.claude/paste-cache/`**: [Clear local data](https://code.claude.com/docs/en/claude-directory.md#clear-local-data) lists the paths you can delete yourself.

To clear a computer completely, for example before you reassign it, [wipe it](#offboard-a-developer).

### Offboard a developer

Removing a developer's seat or account deletes nothing on their computer, and `/logout` doesn't delete session data either. To remove all of it, you can wipe the computer with your device management tool.

## Related resources

* [Set up Cowork (local mode) for a HIPAA-ready organization](https://claude.com/docs/cowork/hipaa-setup)
* [Deploy managed settings](https://code.claude.com/docs/en/managed-settings.md)
* [HIPAA settings example](https://github.com/anthropics/claude-code/tree/main/examples/settings)
* [Enterprise network configuration](https://code.claude.com/docs/en/network-config.md)
* [Zero data retention](https://code.claude.com/docs/en/zero-data-retention.md)
* [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance.md)
* [Data usage](https://code.claude.com/docs/en/data-usage.md)
