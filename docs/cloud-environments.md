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

# Configure cloud environments

> Configure cloud environments for Claude Code cloud sessions: network access levels, environment variables, setup scripts, and environment caching.

> [!NOTE]
>
> Cloud environments apply to [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), which are available on Pro, Max, Ultra, and Team plans, and for Enterprise users with [a seat that includes Claude Code](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan).

Each [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web.md) runs in a cloud environment. You can configure an environment to allow or deny [network access](#access-levels), [set environment variables](#set-environment-variables) for the session, store [network secrets](#add-network-secrets), and run a [setup script](#setup-scripts) before Claude starts working.

The same environments apply wherever you start a cloud session:

* The [Desktop app](https://code.claude.com/docs/en/desktop.md)
* The [Claude mobile app](https://code.claude.com/docs/en/mobile.md)
* Your browser at [claude.ai/code](https://claude.ai/code)
* The terminal with [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud)
* [Cloud scheduled tasks](https://code.claude.com/docs/en/routines.md)
* [Claude Tag](https://claude.com/docs/claude-tag/overview)

Each of these surfaces can also route to a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments). [Availability and limitations](https://code.claude.com/docs/en/self-hosted-environments#availability-and-limitations) covers what a Claude Tag session there needs before it can use [Claude Tag bundles](https://claude.com/docs/claude-tag/concepts/glossary#bundle).

> [!NOTE]
>
> [Remote Control](https://code.claude.com/docs/en/remote-control.md) sessions connect the web and mobile interfaces to a session on your own machine, which uses your machine's network and files, not a cloud environment. To choose the environment a Claude Tag channel uses, see [Set the environment a Claude Tag channel uses](#set-the-environment-a-claude-tag-channel-uses).

## The Default environment

If you don't have an environment yet, onboarding sets up the **Default** environment, unless your organization has [turned off personal environments](#if-your-organization-turned-off-personal-environments). How depends on where you onboard:

* **CLI flows**: Claude Code tries to create **Default** for you, for example after `/web-setup` sends your token
* **Web onboarding on Pro, Max, and Ultra**: you get **Default** automatically
* **Web onboarding on Team and Enterprise**: in some organizations, claude.ai/code creates **Default** for you. If you see a **Create your first cloud environment** form instead, keep the form's defaults and click the **Create & finish** button to create the same **Default** environment

**Default** carries no configuration of its own:

* [**Limited** network access](#access-levels): sessions reach package registries and other [allowlisted domains](#default-allowed-domains).
* No other configuration: **Default** defines no environment variables or setup script, so sessions start with just the [pre-installed tools](#installed-tools).

With only **Default** available, every session runs in it. When you have more than one environment, sessions choose one per surface:

* In the Desktop app, the mobile app, and at claude.ai/code, sessions you start yourself use the environment shown in the [selector](#configure-your-environment). An [organization default](#organization-shared-environments) set by an Owner fills the selection when you haven't picked one. Threads in a [project](https://code.claude.com/docs/en/claude-projects.md#project-settings-reference) use the environment set in the project's settings instead.
* From the CLI, Claude Code uses your [`/remote-env` pick](#select-an-environment-from-the-cli), or falls back to the Anthropic-hosted environment when your list has one, and otherwise to the first environment in your list that isn't a bridge environment, an entry [Remote Control](https://code.claude.com/docs/en/remote-control.md) registers to represent your own machine rather than a cloud environment. For a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments), passing `--environment <environment-id>` with its `ccpool_` ID [when you dispatch a session](https://code.claude.com/docs/en/self-hosted-environments-testing.md#run-the-test-loop) overrides the `/remote-env` pick and the fallback for that invocation. Claude Code rejects Anthropic-hosted `env_` IDs passed to the flag, so use `/remote-env` to target those. The flag requires Claude Code v2.1.224 or later.

Configure an environment when the default isn't enough: when Claude needs to reach domains outside the [default allowlist](#default-allowed-domains), needs environment variables set for its sessions, or needs dependencies installed before it starts working.

## Configure your environment

Add, edit, and archive environments from the environment selector under the message box on the screen where you start a new session at [claude.ai/code](https://claude.ai/code). To reach that screen, complete [web onboarding](https://code.claude.com/docs/en/web-quickstart.md). For the Desktop app, see [Cloud sessions](https://code.claude.com/docs/en/desktop.md#cloud-sessions). Environments you create are personal to your account; [shared environments](#organization-shared-environments) created by an Owner appear in the selector alongside them. See [Installed tools](#installed-tools) for what's available without any configuration.

The selector appears only until you send a new session's first message. To edit the environment of a running cloud session of your own, open the **⋯** menu after the session title at the top, then select **Edit environment**.

**1. Open the environment selector**

On the new-session screen, select the first control in the row under the message box.

**2. Add or edit an environment**

Where the menu lists your environments depends on where the message box is on your screen:

* **In the middle of the window**: open the **Environments** submenu. To find the **Default** environment, type its name in the search field at the top of the first menu
* **Anywhere else**: look under the **Cloud** heading. To see the rest of a long list, select the **More** row

Then add or edit an environment:

* **Add an environment**: select **New environment** to open the **New environment** dialog. Fill in the form and select **Add environment**. Your new session then uses the environment you added.
* **Edit an environment**: hover over the environment's row and select the settings icon that appears on its right to open its dialog.

When you add an environment or edit one of your own, select the dialog's [**Network access**](#network-access), [**Setup script**](#add-a-setup-script), or [**Environment variables**](#set-environment-variables) row to open that setting. After your last change, save with **Add environment** for a new environment or **Save changes** for an existing one. To store an API key outside the session, see [Add network secrets](#add-network-secrets).

### Set up an environment with Claude

To have Claude propose an environment's settings, select the **Set up with Claude** button in the **New environment** dialog and send the prefilled message. To change a personal environment, ask Claude in a cloud session that uses the environment.

For example, this prompt asks for access to a package registry:

```text theme={null}
The build can't reach our package registry. Update this environment so it can.
```

Claude shows its proposal on a card. When you accept the card, you save its settings to the environment. Check them first, including any [setup script](#setup-scripts), which runs as root. Decline the card if it contains a key, token, or password you don't want [Claude's commands to read](#set-environment-variables).

If Claude asks for a key, enter it at claude.ai/code in the form Claude shows, which saves it as a [network secret](#add-network-secrets). Don't paste it into a message.

### Set environment variables

Environment variables use `.env` format, one `KEY=value` pair per line. Plain values don't need quotes, and if you quote a value with a matching pair, the quotes don't become part of the value. Quote a value that spans multiple lines or contains a `#`: in an unquoted value, `#` starts a comment and the rest of the line is dropped.

The following example defines three variables.

```text theme={null}
NODE_ENV=development
LOG_LEVEL=debug
DATABASE_URL=postgres://localhost:5432/myapp
```

A session reads the environment's values into ordinary environment variables that commands Claude runs can read, with exceptions such as these:

* **`OTEL_*` variables**: Claude Code keeps these for its own [telemetry export](https://code.claude.com/docs/en/monitoring-usage.md#telemetry-from-cloud-sessions-and-claude-tag)
* **Model provider credentials**: an Anthropic-hosted environment keeps variables such as `ANTHROPIC_API_KEY` from commands

After you edit, add, or remove a variable, an existing session in an Anthropic-hosted environment keeps the values it last read until its VM is restored or rebuilt:

* **Restored**: you send a message after the VM [paused while idle](#time-limits)
* **Rebuilt**: you reopen the session after the paused VM was [reclaimed](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired)

To use a new value right away, start a new session or ask Claude to set it on the command it runs, such as `LOG_LEVEL=trace npm test`.

A cloud session also sets some variables itself when it starts. For [`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`](https://code.claude.com/docs/en/env-vars), the value the session sets overrides one you add here, so adding that key here has no effect.

Anyone who uses the environment can read the values. In an Anthropic-hosted environment, use a [network secret](#add-network-secrets) instead for a key the agent proxy can attach to a request. The [requests that never get a secret](#requests-that-never-get-the-credential) are listed there.

### Add network secrets

A network secret is an API key or token you store on a cloud environment so Claude can call that API. The key is stored outside the session's VM, and Anthropic's agent proxy adds it to requests for the hosts you list, after each request leaves the VM. Sessions can use the key, and read it if the API repeats it in a response, so save a narrowly scoped key.

Network secrets are available on Pro, Max, Ultra, Team, and Enterprise plans.

#### Requirements

These requirements decide whether you can add a secret and whether the agent proxy can use it once added:

* **Role**: on Team and Enterprise plans, these limits apply if you have the Admin or User role in your claude.ai organization:
  * **Your own environment**: the **Add secret** button opens a [shorter form](#add-a-secret-without-the-role)
  * **A shared environment**: ask an Owner to add the secret. Owners [add and delete its secrets](#add-a-credential) from admin settings
* **Environment type**: an Anthropic-hosted cloud environment. A [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) doesn't have network secrets
* **API reachability**: the API accepts connections from the internet, because requests leave from Anthropic's network
* **Encryption keys**: if your organization uses customer-managed encryption keys, you can't save network secrets

#### Add a secret

You add secrets one at a time. To change a secret's hosts, delete it and add it again.

To add a secret to a [shared environment](#organization-shared-environments), open it for editing from the **Cloud environments** page in [admin settings](https://claude.ai/admin-settings), select its **Network secrets** row, then continue from step 2. If you have the [Admin or User role](#requirements) on a Team or Enterprise plan, follow step 1 on your own environment, then [fill in the shorter form](#add-a-secret-without-the-role).

**1. Open the environment's network secrets**

[Open the environment for editing](#configure-your-environment) at [claude.ai/code](https://claude.ai/code). In the **Edit cloud environment** dialog, select the **Network secrets** row. You see the secrets already on the environment, each with the hosts it applies to.

**2. Add the secret**

Select **Add secret** and fill in the form. Keep the default **Secret type**, **Bearer**, for an API key that travels in a request header, and fill in these fields:

* **Allowed websites**: the API's hosts, such as `api.example.com`. A leading `*.` matches every subdomain
* **Custom headers**: one row for the header that carries the key. The row already has `Authorization` as the **Header name** and `Bearer` as the **Prefix**; paste the key itself as the **Value**. For a header like `X-Api-Key` that takes the bare value, change the name and clear the prefix

For an API that authenticates another way, pick a different **Secret type**. The list is the same one [Claude Tag](https://claude.com/docs/claude-tag/overview), the Slack integration for Team and Enterprise plans, offers for [connections](https://claude.com/docs/claude-tag/admins/add-connections).

**3. Save the secret**

Select **Add**. The secret appears in the list with its hosts, saved without the dialog's **Save changes** button. You can't view the value again after saving.

To confirm the secret works, start a session in the environment and ask Claude to call the API, for example with `curl`. The API answers as if the key were in the request, and the key doesn't appear in the session's environment variables.

If the secrets list marks a secret **Not sent**, the note under it says why and what to do. For a host two secrets share, the agent proxy sends only one of them.

#### Add a secret with the Admin or User role

If you have the [Admin or User role](#requirements) on a Team or Enterprise plan, the **Add secret** form takes one secret for one host.

To add a secret, follow these steps:

1. Select your environment's [**Network secrets** row](#add-a-credential)
2. Select the **Add secret** button
3. Fill in these fields:
   * **Host**: the one host that gets the secret, such as `api.example.com`. The form doesn't accept a `*.` wildcard
   * **Secret type**: **Token** for a key that travels in a request header, or **Username and password**. For a token, paste the key in the **Token** field. For a header other than `Authorization`, such as `X-Api-Key`, change **Header** to its name
4. Select the form's **Add secret** button to save

#### Which requests get the secret

The agent proxy attaches a secret to a request when the request's host matches one you listed on that secret. Sessions can reach those hosts even when the environment's [network access level](#access-levels) wouldn't otherwise allow them, except the [hosts that don't get the secret](#requests-that-never-get-the-credential). The secret applies to the environment's sessions, whoever started them.

With the [unified HIPAA configuration](#network-access-with-the-unified-hipaa-configuration) applied, an Owner has to allow the host first.

> [!NOTE]
>
> To send a secret with a setup script's request, [put `with-network-secrets` before the command](#use-an-api-key-in-a-setup-script).

#### Requests that never get the secret

The agent proxy never attaches a secret you add to these requests:

* **GitHub**: the [GitHub proxy](#github-proxy) authenticates requests to GitHub instead, so you don't need a network secret for it
* **The Anthropic API and public package registries**: `api.anthropic.com`, `registry.npmjs.org`, `jsr.io`, `npm.jsr.io`, `pypi.org`, `files.pythonhosted.org`, `index.crates.io`, and `proxy.golang.org`. If your program calls the Claude API with a Console API key, see [Fix blocked Claude API calls](#call-the-claude-api)
* **Claude Code's telemetry export**: if your OpenTelemetry collector requires a credential, see [Telemetry from cloud sessions and Claude Tag](https://code.claude.com/docs/en/monitoring-usage.md#telemetry-from-cloud-sessions-and-claude-tag)

### Select an environment from the CLI

Run `/remote-env` in your terminal to choose the default environment for cloud sessions you create from the CLI, such as [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud). The command opens a picker of your existing environments and saves your choice to the `remote.defaultEnvironmentId` key in your [user settings](https://code.claude.com/docs/en/settings.md#where-settings-live), so it applies in every project on your machine until you change it, unless the same key is set at a higher-precedence [settings layer](https://code.claude.com/docs/en/settings.md#settings-precedence), such as a repo's project settings.

A [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) ID, which has the form `ccpool_...`, follows a stricter source rule. See [`remote.defaultEnvironmentId`](https://code.claude.com/docs/en/settings-reference#remote-defaultenvironmentid) for the settings layers Claude Code honors it from.

`/remote-env` only sets the default: it doesn't start a session, and it can't add or edit environments. Manage them from the [environment selector](#configure-your-environment).

### Archive an environment

Before you archive an environment, update what uses it, including:

* **Scheduled tasks**: point [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md#edit-and-control-scheduled-tasks) that use the environment at another one, because archiving turns them off.
* **Network secrets**: let running sessions that use the environment's secrets finish, because archiving can end their access. Delete secrets you no longer want, because they can stay stored afterward.
* **CLI default**: if you saved the environment with `/remote-env`, run that command again to pick another one. After you archive it, CLI cloud sessions start in the [fallback environment](#the-default-environment) until you do.

To archive an environment you created, open it for editing, then select **Archive environment** and confirm. An Owner archives a [shared environment](#organization-shared-environments) from the **Cloud environments** page in [admin settings](https://claude.ai/admin-settings). Sessions already running in the environment continue after you archive it.

The environment dialog and the **Cloud environments** page have no option to delete an Anthropic-hosted environment. An Owner can delete a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) from that page.

### Organization-shared environments

On Team and Enterprise plans, an Owner can create cloud environments that are shared with every member of the organization. The same role manages everything else on the **Cloud environments** admin page, including [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments); the Admin role can't open the page. The full list of roles that can open it is the one for [managing server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md#access-control).

Shared environments can appear in each member's [environment selector](#configure-your-environment), so a team can standardize on one configuration. Select a shared environment's settings icon there to see a summary of its configuration. The summary is read-only for every member, Owners included.

An Owner makes an environment available to the organization in one of two ways:

* **Create a shared environment**: use the **Cloud environments** page in [admin settings](https://claude.ai/admin-settings), which is also where Owners edit and archive shared environments. Each one has a name, a [network access level](#access-levels), [environment variables](#set-environment-variables) in `.env` format, and a [setup script](#setup-scripts).
* **Share a personal environment**: in the environment selector, open one of your own environments other than **Default** for editing, then share it from the **Who can use it** row. The environment keeps its ID, so sessions and scheduled tasks that already use it aren't affected, and every member can then see it and start sessions in it.

Owners choose the organization's [default environment](#the-default-environment) separately, at [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code).

To let a shared environment's sessions use an API key, add a [network secret](#add-network-secrets) when you edit the environment on the **Cloud environments** page. Don't include secrets in its variables, because members' sessions read them.

### Turn off personal environments

To limit what members can do in cloud sessions, such as which domains their sessions can reach, set those limits on your [shared environments](#organization-shared-environments), then turn off personal environments. A personal environment is an Anthropic-hosted environment that belongs to one person, such as their [**Default** environment](#the-default-environment). Turning them off requires a Team or Enterprise plan and an [Owner role](https://code.claude.com/docs/en/server-managed-settings.md#access-control).

While they're off, new sessions, runs of [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md), and [project](https://code.claude.com/docs/en/claude-projects.md) threads can't start in a personal environment, including an Owner's. A session already running in one can keep going until it's [idle](#time-limits), then can't run commands or reach its files, so ask everyone to push their work first.

**1. Set up an environment for members**

At [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments), add or edit a shared environment. To limit its domains, [select **Limited** and list the domains you allow](#allow-specific-domains). If [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) are available to your organization, you can use one instead.

With the unified HIPAA configuration applied, follow [Allow a domain in a shared environment](#allow-a-domain-in-a-shared-environment), because shared environments don't get the domains you allowed under **Allow network egress**.

**2. Make it your organization's default**

At [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code), select it in the **Default environment** list. You can't turn off personal environments without a default.

**3. Turn off personal environments**

At [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments), turn off the **Allow members to create personal environments** toggle. It can take a few minutes to apply.

[Code Review](https://code.claude.com/docs/en/code-review.md), [Cowork](https://claude.com/docs/cowork/overview), and projects with no environment selected can still run in built-in environments that Anthropic manages, instead of your shared ones.

#### If your organization turned off personal environments

If you see "Environments are managed by your organization" or "Your organization doesn't allow sessions in this environment", an Owner may have turned off personal environments. Select a [shared](#organization-shared-environments) or [self-hosted](https://code.claude.com/docs/en/self-hosted-environments) environment for your new sessions, [scheduled tasks](https://code.claude.com/docs/en/routines.md#edit-and-control-scheduled-tasks), and [projects](https://code.claude.com/docs/en/claude-projects.md#choose-an-environment-for-threads). In the CLI, use [`/remote-env`](#select-an-environment-from-the-cli). Your personal environments are still saved in [**Settings > Code**](https://claude.ai/settings/claude-code#cloud-environments).

### Set the environment a Claude Tag channel uses

To give a [Claude Tag](https://claude.com/docs/claude-tag/overview) channel a toolchain that isn't [pre-installed](#installed-tools), an Owner can create a [shared environment](#organization-shared-environments) whose [setup script](#setup-scripts) installs it.

Point the channel at an environment in one of two ways:

* Set a shared or self-hosted environment as the organization's [default environment](#the-default-environment) at [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code).
* [Pin one to a channel](https://claude.com/docs/claude-tag/admins/troubleshooting#channel-sessions-use-the-wrong-environment-or-can%E2%80%99t-find-one) in the Claude Tag admin settings.

## Network access

Each environment sets one network access level, which controls the outbound connections its sessions can make. A new environment starts at **Limited** with **Allow package managers** checked, so its sessions reach package registries and other [allowlisted domains](#default-allowed-domains). If your organization has the unified HIPAA configuration applied, read [Network access with the unified HIPAA configuration](#network-access-with-the-unified-hipaa-configuration) first.

To change an environment's network access, [open it for editing](#configure-your-environment) and use the **Network access** selector in the dialog. A [shared environment](#organization-shared-environments) opens read-only there, so an Owner changes its network access from the **Cloud environments** page in [admin settings](https://claude.ai/admin-settings) instead. The control that opens the selector appears on the app surfaces listed under [The Default environment](#the-default-environment) and in the [cloud scheduled task editor](https://code.claude.com/docs/en/routines.md#environments-and-network-access).

> [!NOTE]
>
> In your own environments, the MCP connectors you enable work without adding their hosts to the **Allowed domains** field, because connector traffic travels through Anthropic's servers. Turn off any connector you don't need to limit which tools Claude can reach.
>
> In a [shared environment](#organization-shared-environments) set to **None**, or ever saved at **Limited** with the **Allow package managers** checkbox cleared, sessions can start without the connectors whose hosts aren't listed. To keep a connector that a member enables on a session or scheduled task, an Owner selects **Limited** and adds its server URL's host to the **Allowed domains** field. Sessions that start afterward get the connector.

When you change an Anthropic-hosted environment's network access, existing sessions follow the new setting within about a minute for requests that commands such as `curl` send through the [agent proxy](#add-network-secrets). If a request is still blocked after that, start a new session.

### Access levels

The **Network access** field in the [environment dialog](#configure-your-environment) takes one of three levels:

| Level | Outbound connections |
| :- | :- |
| **None** | No outbound network access through the session's network |
| **Limited** | The [default allowlist](#default-allowed-domains) of package registries, GitHub, and cloud SDKs while **Allow package managers** is checked, plus any [domains you list](#allow-specific-domains). See [what a blocked request looks like](https://code.claude.com/docs/en/errors.md#host-not-allowed-in-a-cloud-session). |
| **Full** | Any domain |

Whichever level you pick, sessions can still reach these, because each one takes a path that doesn't go through the session's network allowlist:

* GitHub, through its [separate proxy](#github-proxy)
* [MCP connectors](#network-access) you enable in your own environments, through Anthropic's servers
* The hosts you listed on the environment's [network secrets](#add-network-secrets), except the [hosts that never get the secret](#requests-that-never-get-the-credential)
  * With the [unified HIPAA configuration](#network-access-with-the-unified-hipaa-configuration) applied, an Owner has to allow the host first
* Outside the unified HIPAA configuration, domains that your organization allows in the **Everywhere** settings at [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag), through the [agent proxy](#add-network-secrets)
* The Anthropic API, for Claude Code's own requests, even at **None**, as noted under [Security and isolation](https://code.claude.com/docs/en/claude-code-on-the-web.md#security-and-isolation)
* The Anthropic API, for calls your code makes, except the [blocked calls](#call-the-claude-api)

An environment saved as **Trusted** or **Custom** keeps reaching the same hosts and opens this way:

* **Saved as Trusted**: opens as **Limited** with **Allow package managers** checked
* **Saved as Custom**: opens as **Limited** with its **Allowed domains** list and **Allow package managers** as you set them, or as **Full** if the list contained a bare `*`

### Allow specific domains

With the unified HIPAA configuration applied, follow [Network access with the unified HIPAA configuration](#network-access-with-the-unified-hipaa-configuration) instead.

To allow domains that aren't in the [default allowlist](#default-allowed-domains), select **Limited** in the environment's **Network access** selector, then list one domain per line in the **Allowed domains** field. A leading `*.` matches every subdomain. This example allows three hosts an internal project might need.

```text theme={null}
api.example.com
*.internal.example.com
registry.example.com
```

While the **Allow package managers** checkbox is checked, sessions in this environment reach the [default allowlist](#default-allowed-domains) as well as the domains you list. Clear the checkbox to exclude the default allowlist. In a shared environment, clearing it [can also drop connectors](#network-access). Checking it again may not bring them back. See [Access levels](#access-levels) for the traffic that doesn't go through this allowlist.

If your organization uses [artifacts](https://code.claude.com/docs/en/artifacts.md#availability), you don't need `*.frame.claudeusercontent.com` in the list for sessions to read them. When the list leaves that host out, Claude Code reads artifact content through the session's connection to Anthropic instead. Keep the host in an allowlist in two situations:

* **Sessions in this environment open another organization's public artifacts**: Claude Code fetches those from the host directly, so add it to this list.
* **You're configuring the local CLI or a self-hosted runner**: keep the host in that allowlist. See [network access requirements](https://code.claude.com/docs/en/network-config.md#network-access-requirements) and the self-hosted [network requirements](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#network-requirements).

Outside the [unified HIPAA configuration](#network-access-with-the-unified-hipaa-configuration), each environment has its own allowed-domains list. No [server-managed setting](https://code.claude.com/docs/en/server-managed-settings.md) adds domains to that list. To give a team one standard list, an Owner can create an [organization-shared environment](#organization-shared-environments) with **Limited** network access and that list.

To stop members from using their own lists, an Owner can [turn off personal environments](#turn-off-personal-environments).

### Network access with the unified HIPAA configuration

If your organization has the [unified HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration) applied and a cloud session [can't reach a domain](https://code.claude.com/docs/en/errors.md#host-not-allowed-in-a-cloud-session), such as a package registry, ask an Owner to allow it. Send the Owner the domain, the environment your sessions run in, and the procedure below that matches it.

To check whether the configuration is applied, open the [environment dialog](#configure-your-environment) for **Default** or another personal environment and select **Network access**. It's applied if the dialog shows "Your organization's policy sets which domains cloud sessions can reach."

#### Allow a domain for personal environments

With the unified HIPAA configuration applied, an Owner does the first two steps and the developer does the third, for sessions in **Default** and in members' other personal environments:

**1. Turn on network egress**

Go to [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities), turn on the **Allow network egress** toggle, and accept the notice if one appears. Code execution in chat and Cowork can also reach the domains you allow under it.

Values saved earlier apply again as soon as the toggle is on, so check the rows in the next step right away, and change any values you no longer want.

**2. Allow the domains**

Set the rows that appear under the **Allow network egress** toggle:

* **Domain allowlist**: select **Package managers only** to allow the npm, Yarn, PyPI, and crates.io registries and a few other hosts, such as Ubuntu's package archives and `raw.githubusercontent.com`. Sessions don't get the whole [default allowlist](#default-allowed-domains). Select **None** to allow only the hosts listed under **Additional allowed domains**.
* **Additional allowed domains**: add each other host by its exact name, such as `registry.example.com`. Cloud sessions skip wildcard entries such as `*.example.com` and internal names such as those that end in `.internal` or `.local`.

While **Domain allowlist** is set to **All domains**, cloud sessions can't reach any domain you allow here, so select **Package managers only** or **None**. Accept the notice if one appears after a change.

**3. Select Limited and start a new session**

In your environment's dialog, select **Limited** in the **Network access** selector, which stays active. Then save and start a new session. **Full** can't be saved, and an Owner still has to allow the host of a [network secret](#add-network-secrets) before sessions can reach it.

#### Allow a domain in a shared environment

Sessions in a [shared environment](#organization-shared-environments) don't get the domains allowed for personal environments. To allow a domain for sessions in one shared environment with the unified HIPAA configuration applied, an Owner follows these steps:

**1. Select Limited in the shared environment**

Go to the **Cloud environments** page in [admin settings](https://claude.ai/admin-settings) and open the environment for editing. Select **Limited** under **Network access**. Leave **Allow network egress** at **Organization settings > Capabilities** as it is.

**2. Allow the domains**

Use either or both of the fields that appear under **Limited**:

* **Allow package managers**: check it to allow the npm, Yarn, PyPI, and crates.io registries and a few other hosts, such as Ubuntu's package archives and `raw.githubusercontent.com`. Sessions don't get the whole [default allowlist](#default-allowed-domains).
* **Allowed domains**: add each other host by its exact name.

**3. Save the environment**

Save the environment and accept the notice if one appears. If everything was already set, save anyway, because sessions get none of its domains until an Owner saves it with the unified HIPAA configuration applied.

After the Owner saves, the developer starts a new session in the shared environment.

### Fix blocked Claude API calls

Starting the week of December 14, 2026, some Claude API calls your code makes with another organization's credential fail in Anthropic-hosted sessions with **None** or **Limited** [network access](#access-levels). Your Claude Console API keys count as another organization's, because sessions run in your claude.ai organization.

Blocked calls include Messages, Files, and [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) requests, and [scheduled task triggers](https://code.claude.com/docs/en/routines.md#trigger-a-scheduled-task).

With an API key, most blocked calls return HTTP 403 with this message:

```text theme={null}
Access restricted by network policy. Contact IT Administrator.
```

File uploads and downloads return HTTP 404. Some Managed Agents errors start with `Requests sent from a sandbox with restricted network access` or `The organization that sent this request is not allowed from this sandbox`.

To keep using a Console API key, run your program on your machine, in CI, or on your servers. If it has to run in the session, see [Allow API keys from other organizations](#allow-keys-from-other-organizations) instead.

After you move the program, remove the key from these places so sessions stop using it:

* The environment's [variables](#set-environment-variables) and [setup script](#setup-scripts). For a [shared environment](#organization-shared-environments), ask an Owner.
* The prompts of your [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md)
* The `.env` files and repositories that sessions use

#### Allow API keys from other organizations

If your program must run in cloud sessions, you can turn on the **Allow API keys and sign-ins from any organization** setting for the claude.ai organization that runs your sessions. The setting isn't available to every organization or product.

If your program creates or changes Managed Agents resources, skip this setting and run the program outside the session. Many of those requests fail even with the setting on, such as requests that send session events or run a deployment.

> [!WARNING]
>
> Turning on this setting isn't recommended, because everyone in the organization loses the security protection that blocks other organizations' credentials. Affected products include:
>
> * Claude Code cloud sessions and cloud scheduled tasks
> * [Cowork](https://claude.com/docs/cowork/overview) cloud sessions that a person, a schedule, or a trigger starts
> * [Claude Tag](https://claude.com/docs/claude-tag/overview) in Slack
> * Code execution in Claude chats

Turn on the setting from your plan's **Capabilities** page:

* **Free, Pro, Max, and Ultra**: go to [**Settings > Capabilities**](https://claude.ai/settings/capabilities)
* **Team and Enterprise**: ask an Owner to turn it on at [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities)

Wait about 15 minutes for the setting to take effect, then start a new session. If you can't turn on the setting, or the calls still fail, run the program outside the session.

Turning the setting off also takes about 15 minutes. Sessions that start or resume before then can keep using other organizations' keys until they [stop](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired).

### Fix a Go module that fails to download

If your Anthropic-hosted environment has **Limited** network access, `go get` can fail for a module on a less common host, such as `go.example.com/mylib`. You might see errors such as:

* `unrecognized import path`
* `The egress proxy does not look this Go module up`

To fix these errors, add the module's host to the [**Allowed domains** field](#allow-specific-domains) and to Go's `GOPRIVATE` variable. Go skips `sum.golang.org` verification for hosts in `GOPRIVATE`, so add only hosts you trust.

To set `GOPRIVATE`, add this line with the module's host to the [setup script](#setup-scripts), above any line that downloads modules:

```bash theme={null}
go env -w GOPRIVATE=go.example.com
```

Separate multiple hosts with commas. If you set `GOPRIVATE` in your [environment variables](#set-environment-variables), add the hosts there too.

Start a new session to run the updated script, then retry the download.

### GitHub proxy

In Anthropic-hosted environments, all GitHub operations go through a dedicated proxy that keeps your real GitHub credentials outside the session's VM, independent of the environment's [access level](#access-levels). Sessions in a self-hosted environment authenticate git operations with credentials your deployment provides; [Configure git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#configure-git) covers the options, including per-session minted credentials and an opt-in to this same proxy. The proxy provides:

* **Git credentials**: the git client inside the VM uses a scoped credential, which the proxy verifies and swaps for your actual GitHub token.
* **API requests**: requests from the built-in GitHub tools, and from `gh` under the [`proxy-injected` placeholder](#work-with-github-issues-and-pull-requests), go out with your real credentials substituted.
* **Push restrictions**: the proxy rejects branch deletions and pushes of anything other than a branch, such as a tag. It doesn't limit which branches a push can update. To do that, use branch protection rules or rulesets on GitHub.
* **Repository scope**: the proxy serves GitHub API requests for the repositories attached to the session. An API request for another repository gets a 403 whose message starts with `GitHub access to` and contains `is not enabled for this session`. A source archive you fetch over a `github.com/{owner}/{repo}/archive/` or `codeload.github.com` URL gets that same 403 when the repository isn't attached, even a public one.
* **GraphQL restrictions**: the proxy rejects requests to GitHub's GraphQL endpoint with a 403 whose message starts with `GitHub GraphQL is not available from Claude Code sessions` and names the REST fallback, `gh api repos/{owner}/{repo}/...`. `gh` subcommands that use GraphQL, such as `gh pr` and `gh issue`, get the same 403. The restriction applies to every request through the proxy regardless of the credentials you supply, so a `GH_TOKEN` you set gets the same 403. Claude can't reach GitHub APIs that exist only in GraphQL, such as Projects v2, through the proxy.

Committed files from public repositories arrive through `raw.githubusercontent.com`, which the [security proxy](#security-proxy) handles instead. That domain is on the [default allowlist](#default-allowed-domains), so those files stay reachable as long as the environment's [network access](#access-levels) allows that list.

### Security proxy

Cloud sessions in Anthropic-hosted environments run behind an HTTP/HTTPS network proxy for security and abuse prevention purposes. In a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#default-deny-egress), outbound traffic leaves through your own network boundary instead. Outbound internet traffic from an Anthropic-hosted session's VM passes through this proxy, which provides:

* Protection against malicious requests
* Rate limiting and abuse prevention

In an Anthropic-hosted session, if `curl` reports `CONNECT tunnel failed, response 403` or Chrome reports `net::ERR_TUNNEL_CONNECTION_FAILED`, check that [network access](#network-access) allows the host.

## What's available in cloud sessions

In Anthropic-hosted environments, each session gets a fresh virtual machine (VM) running Ubuntu 24.04 on x86\_64, regardless of your own operating system and CPU architecture, with your repository cloned and common toolchains pre-installed. When a dependency provides precompiled binaries, such as Ruby gems with native extensions or prebuilt Python wheels, use its x86\_64 Linux build to match the VM. This section covers the Anthropic-hosted defaults, the built-in GitHub tools, how to [run tests and services](#run-tests-start-services-and-add-packages), the [resource limits](#resource-limits) each VM gets, and the [time limits](#time-limits) on long-running work.

> [!NOTE]
>
> Sessions your organization routes to a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) run on your own runners instead, with the tools your runner image provides.

### What carries over from your setup

> [!NOTE]
>
> A cloud thread in a [project](https://code.claude.com/docs/en/claude-projects.md) loads less of the repository configuration in this table. It starts without `.mcp.json` servers or `.claude/settings.json` hooks and permission rules, and it can skip skills, agents, and commands. See [What threads pick up from your repositories](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories).
>
> [PR Steward](https://code.claude.com/docs/en/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository) sessions and [Approvals classifier runs](https://code.claude.com/docs/en/approvals-classifiers.md#what-a-classifier-run-can-read-and-change) load less of it too.

Cloud sessions start from a fresh clone of your repository.

This table shows which parts of your setup are available in a cloud session:

| | Available in cloud sessions | Why |
| :- | :- | :- |
| Your repo's `CLAUDE.md` | Yes | Part of the clone |
| Your repo's `.claude/settings.json` hooks, plus `deny` and `ask` permission rules | Yes, if the session started with one repository and none was added since, except in [Claude Tag](https://claude.com/docs/claude-tag/overview) sessions and [the sessions that load less](#what-carries-over-from-your-setup) | Part of the clone. For a session with several repositories, see [which settings it reads](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions) |
| Your repo's `.claude/settings.json` `allow` rules and [`additionalDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-additionaldirectories) | No, in an Anthropic-hosted environment | These need [workspace trust](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust), which the session starts without |
| Your repo's `.mcp.json` MCP servers | Yes, if the session started with one repository and none was added since, except in Claude Tag sessions and [the sessions that load less](#what-carries-over-from-your-setup) | Part of the clone, found from the session's working directory. For a self-hosted environment, see [which repository's settings apply](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) |
| Your repo's `.claude/rules/` | Yes | Part of the clone |
| Your repo's `.claude/skills/`, `.claude/agents/`, `.claude/commands/` | Yes | Part of the clone |
| Marketplaces declared in your repo's `.claude/settings.json` | No, in an Anthropic-hosted environment | The session doesn't add the marketplaces a repository lists under [`extraKnownMarketplaces`](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces). For a self-hosted environment, see [which repository's settings apply](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) |
| Your organization's [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) | Yes, except in [Claude Tag](https://claude.com/docs/claude-tag/overview) sessions and on a self-hosted runner that [uses Amazon Bedrock or Google Cloud's Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api) | Fetched from Anthropic's servers when the session starts. See [Surface coverage](https://code.claude.com/docs/en/model-config.md#surface-coverage) for how `availableModels` is enforced in cloud sessions. Settings deployed to your device through MDM or managed settings files don't reach the cloud environment. In a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments), sessions also read the managed settings file in the runner image, per [how Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) |
| Your user `~/.claude/CLAUDE.md` | No | Lives on your machine, not in the repo. See [Add personal preferences without committing to the repo](#add-personal-preferences-without-committing-to-the-repo) |
| Your user `~/.claude/skills/`, `~/.claude/agents/`, `~/.claude/commands/` | No | Live on your machine, not in the repo. Commit them to the repo's `.claude/` directory instead. Cloud sessions automatically load [skills you enable on claude.ai](https://code.claude.com/docs/en/skills.md#skills-in-cowork-and-cloud-sessions) |
| Plugins enabled only in your user settings | No | User-scoped `enabledPlugins` lives in `~/.claude/settings.json` on your machine. To use one, see the **Cloud session** tab under [Install a plugin](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin) |
| MCP servers you added with `claude mcp add` at the default local scope or the user scope | No | At those scopes, the command writes to `~/.claude.json` on your machine. Run `claude mcp add --scope project` from the repository root to write the repo's [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope), and commit that file |
| Proxy and TLS variables in your repo's `.claude/settings.json` `env` block, such as `NODE_EXTRA_CA_CERTS` and the [mTLS client certificate variables](https://code.claude.com/docs/en/network-config.md#mtls-authentication) | No, in an Anthropic-hosted environment | The hosting environment manages the session's API connection, so Claude Code ignores these keys |
| API keys and tokens for services Claude calls | In an Anthropic-hosted environment, as [network secrets](#add-network-secrets) | You add the key once on the environment and the agent proxy attaches it to requests for the hosts you list. A key the agent proxy [can't attach](#requests-that-never-get-the-credential) stays in an environment variable |
| Interactive auth like AWS SSO | No | Not supported. SSO requires browser-based login that can't run in a cloud session |

To make your own configuration available in cloud sessions, commit it to the repo.

Anyone who uses the environment can read its environment variables and setup script. The dialog's note under **Environment variables** says so and warns against putting secrets there. In an Anthropic-hosted environment, store a key the agent proxy can attach as a [network secret](#add-network-secrets) instead.

#### Add personal preferences without committing to the repo

In an Anthropic-hosted environment, add a [setup script](#setup-scripts) that writes `~/.claude/CLAUDE.md` for preferences you'd rather not put in a shared repository. Claude Code loads that file as [user instructions](https://code.claude.com/docs/en/memory.md#choose-where-to-put-claude-md-files) in the session. This example sets a commit-message preference:

```bash theme={null}
#!/bin/bash
mkdir -p ~/.claude
cat > ~/.claude/CLAUDE.md <<'EOF'
Use conventional commit messages.
EOF
```

Put the script on one of your own environments rather than a [shared one](#organization-shared-environments).

Run `/context` in your next cloud session and confirm `/root/.claude/CLAUDE.md` appears under **Memory files**.

### Installed tools

Cloud sessions come with common language runtimes, build tools, and databases pre-installed. The table below summarizes what's included by category.

| Category | Included |
| :- | :- |
| **Python** | Python 3.x with pip, poetry, uv, black, mypy, pytest, ruff |
| **Node.js** | 22 (default) and 24, with npm, yarn, pnpm, bun¹, eslint, prettier, chromedriver. To use 24, put `/opt/node24/bin` first on `PATH` in the same command as `node` |
| **Ruby** | 3.1, 3.2, 3.3 with gem, bundler, rbenv |
| **PHP** | 8.3 with Composer |
| **Java** | OpenJDK 21 with Maven and Gradle |
| **Go** | Go with module support |
| **Rust** | rustc and cargo |
| **C/C++** | GCC, Clang, cmake, ninja, conan |
| **Docker** | docker, dockerd, docker compose |
| **Databases** | PostgreSQL 16, Redis 7.0 |
| **Browser** | Chrome for Testing at `/usr/bin/google-chrome`, with the `CHROME_PATH` environment variable set to that path |
| **Utilities** | git, gh, jq, yq, ripgrep, tmux, vim, nano |

¹ Bun is installed but has known [proxy compatibility issues](#install-dependencies-with-a-sessionstart-hook) for package fetching.

To get the versions of most of the tools in this table, ask Claude to run `check-tools` in a cloud session. It's a shell command installed on the session VM, not a command you type with `/`; you ask Claude because [Claude runs all VM commands for you](#run-tests-start-services-and-add-packages). For a tool it doesn't report, such as Ruby, PHP, bun, PostgreSQL, or Redis, ask Claude to run the tool's own version command, for example `psql --version`.

Toolchains outside this list, such as the .NET SDK, aren't pre-installed even when their package registries are on the [default allowlist](#default-allowed-domains). Install them with a [setup script](#setup-scripts).

### Work with GitHub issues and pull requests

Cloud sessions include built-in GitHub tools that let Claude read issues, list pull requests, fetch diffs, and post comments without any setup. These tools authenticate through the [GitHub proxy](#github-proxy) using whichever method you configured under [GitHub authentication options](https://code.claude.com/docs/en/claude-code-on-the-web.md#github-authentication-options), so your token never enters the container.

You can set `GH_TOKEN` or `GITHUB_TOKEN` yourself in [environment settings](#set-environment-variables), or leave both unset and let the [GitHub proxy](#github-proxy) authenticate for you:

* If you set a token, it passes through to the container unchanged, so your scripts and GitHub's [`gh` CLI](https://cli.github.com) use it directly.
* If you set neither and the [GitHub proxy](#github-proxy) is handling authentication for your session, both variables read as the placeholder string `proxy-injected` in the commands Claude runs, and the proxy substitutes your real credentials on outbound GitHub requests. `gh api` calls for attached repositories work without a token of your own, but a script that reads `GITHUB_TOKEN` directly gets the placeholder, not a usable token.

A token you set is an ordinary environment variable, so anyone who uses the environment can read it; the proxy path keeps the credential out of the environment configuration and the session VM.

To check which case applies to your session, ask Claude to run `echo $GH_TOKEN`.

GitHub's [`gh` CLI](https://cli.github.com) is pre-installed. If you need a GitHub operation the built-in tools don't cover, ask Claude to call the REST API with `gh api`. `gh` subcommands that use the REST API, such as `gh workflow list`, work too. The proxy [rejects subcommands that use GraphQL](#github-proxy), such as `gh pr` and `gh issue`. `gh` reads `GH_TOKEN` automatically, so you don't need to run `gh auth login`.

### Link output back to the session

Each cloud session has a transcript URL on claude.ai, and the session can read its own ID from the `CLAUDE_CODE_REMOTE_SESSION_ID` environment variable. Use this to put a traceable link in PR bodies, commit messages, Slack posts, or generated reports so a reviewer can open the run that produced them.

Claude Code instructs Claude to add a `Claude-Session: <url>` git trailer to commits in a cloud session. To turn off that trailer instruction, set [`attribution.sessionUrl`](https://code.claude.com/docs/en/settings-reference#attribution-sessionurl) to `false` in a [settings file the session reads](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions).

To include the session link in something other than a commit or PR, such as a Slack message Claude posts or a report file it writes, have Claude run the following command and use its output. The command converts the `cse_` prefix in the environment variable's value to the `session_` prefix that the transcript URL expects:

```bash theme={null}
echo "https://claude.ai/code/${CLAUDE_CODE_REMOTE_SESSION_ID/#cse_/session_}"
```

### Run tests, start services, and add packages

Ask Claude to run tests or start services in the session's VM.

#### Run tests

To run tests, ask Claude in your prompt, like "fix the failing tests in `tests/`" or "run pytest after each change." Test runners that come with the [pre-installed toolchains](#installed-tools), like pytest and cargo test, work without additional setup.

#### Start services

PostgreSQL and Redis are pre-installed but not running by default. Ask Claude to start whichever you need; the commands it runs are:

```bash theme={null}
service postgresql start
```

```bash theme={null}
service redis-server start
```

Docker is available for running containerized services. Ask Claude to run `docker compose up` to start your project's services. Network access to pull images follows your environment's [access level](#access-levels), and the [default allowlist](#default-allowed-domains) includes Docker Hub and other common registries.

If your images are large or slow to pull, add `docker compose pull` or `docker compose build` to your [setup script](#setup-scripts). The [environment cache](#environment-caching) keeps the pulled images, so each new session has them on disk. The cache stores files only, not running processes, so Claude still starts the containers each session.

#### Add packages

To add packages that aren't pre-installed, use a [setup script](#setup-scripts). You can also ask Claude to install packages mid-session, but those installs don't carry over to other sessions.

### Resource limits

Cloud sessions in Anthropic-hosted environments run with approximate resource ceilings that may change over time:

* 4 vCPUs
* 16 GB of RAM
* 30 GB of disk

The VM may stop tasks that need significantly more memory, such as large build jobs or memory-intensive tests. For workloads beyond these limits, use [Remote Control](https://code.claude.com/docs/en/remote-control.md) to run Claude Code on your own hardware, or run cloud sessions in a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) on compute your organization operates.

### Time limits

In Anthropic-hosted environments, these time limits apply to long-running work in a cloud session, such as a build, an install, or a test run. Each entry links to the section that defines the limit.

* **Commands Claude runs**: a cloud environment doesn't set its own command timeout, so the Bash tool's defaults apply. Claude waits 2 minutes for a foreground command by default and can ask for up to 10 minutes.

  When a command reaches its [timeout](https://code.claude.com/docs/en/tools-reference.md#timeout-and-output-limits), Claude Code can [move it to the background](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background). A command moved this way can keep running until Claude Code stops it at its [background time limit](https://code.claude.com/docs/en/tools-reference.md#time-limit-for-background-commands). Setting `BASH_DEFAULT_TIMEOUT_MS` above `1800000` milliseconds lengthens that limit as well as the foreground default.
* **SessionStart hooks**: Claude Code cancels a `command` hook after 600 seconds unless you set [`timeout`](https://code.claude.com/docs/en/hooks#common-fields), in seconds, on the hook entry. Claude Code doesn't enforce the timeout on a hook you run with [`async: true`](https://code.claude.com/docs/en/hooks#run-hooks-in-the-background).
* **Setup script**: a script that takes longer than roughly five minutes isn't cached. [Script requirements](#script-requirements) covers how to stay under that.
* **Idle sessions**: after a few minutes without activity, a session's VM pauses with its files saved, and a paused VM can later be reclaimed. [Set environment variables](#set-environment-variables) describes what a session picks up in each case, and [Environment expired](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired) covers how to reopen a session whose VM was reclaimed. A paused VM in a personal environment can't restart if your organization [turned off personal environments](#turn-off-personal-environments).

To raise the command timeouts for an environment's sessions, add [`BASH_DEFAULT_TIMEOUT_MS` and `BASH_MAX_TIMEOUT_MS`](https://code.claude.com/docs/en/env-vars#variables) to its [environment variables](#set-environment-variables). Both take milliseconds. For example, `BASH_DEFAULT_TIMEOUT_MS=600000` makes 10 minutes the default.

## Setup scripts

A setup script is a Bash script that runs when a new cloud session starts, before Claude Code launches. Use setup scripts to install dependencies, configure tools, or fetch anything the session needs that isn't pre-installed.

Scripts run as root on Ubuntu 24.04, so `apt install` and most language package managers work.

### Add a setup script

To add a setup script to your own environment, you can type or paste it, or load a text file such as `setup.sh`. [Add or edit the environment](#configure-your-environment) and select the **Setup script** row. Enter the script in the box that opens, or select **Choose file** to replace the box's contents with the text of a file up to 64 KB. Then select **Add environment** or **Save changes**.

This example installs [ShellCheck](https://www.shellcheck.net/), which isn't pre-installed.

```bash theme={null}
#!/bin/bash
apt update && apt install -y shellcheck
```

### Script requirements

A setup script has four constraints to write around:

* **Exit zero**: if the script exits non-zero, the session [fails to start](https://code.claude.com/docs/en/web-quickstart.md#setup-script-failed) or starts without whatever the script failed to install. Append `|| true` to non-critical commands so an intermittent install failure doesn't fail the script.
* **Finish within five minutes**: keep the script's total runtime under roughly five minutes so the [environment cache](#environment-caching) can build. When setup takes longer than that, the environment isn't cached. Run independent installs in parallel with `&` and `wait`, and move any single download that won't fit into a [SessionStart hook](#setup-scripts-vs-sessionstart-hooks) that launches it in the background. If new sessions stall or fail during setup, see [New sessions hang or time out during setup](https://code.claude.com/docs/en/web-quickstart.md#new-sessions-hang-or-time-out-during-setup).
* **Network access for installs**: package installs need to reach registries. The default **Limited** level with **Allow package managers** checked covers [common package registries](#default-allowed-domains) including npm, PyPI, RubyGems, and crates.io. With **None** network access, registry installs that don't [use a network secret](#use-an-api-key-in-a-setup-script) fail.
* **The environment's variables aren't set yet**: the script runs before the session sets the environment's [environment variables](#set-environment-variables). Set any value the script needs in the script itself. For an API key or token, first check whether you can [use a network secret](#use-an-api-key-in-a-setup-script).

### Use an API key in a setup script

If a setup script command needs an API key or token, [add a network secret](#add-network-secrets) for the host it calls and put `with-network-secrets` before the command. If the command honors `HTTPS_PROXY`, as `npm` and `curl` do, its HTTPS requests to that host get the secret. Some hosts, such as `registry.npmjs.org`, [don't get a secret](#requests-that-never-get-the-credential).

> [!WARNING]
>
> The command and the programs it starts, such as a package's install scripts, can make requests with any of the environment's network secrets and with the session's [GitHub access](#github-proxy).

This script installs a tool from a company's own registry, using the secret saved for `npm.example.com`. Some sessions start without `with-network-secrets`, so the script checks for it first:

```bash theme={null}
#!/bin/bash
if command -v with-network-secrets; then
  with-network-secrets npm install -g @example/cli --registry https://npm.example.com
fi
```

If the script skipped the install, ask Claude to try the install command in the session, without `with-network-secrets`.

When your script contains `with-network-secrets`, new sessions can start more slowly, because they can [run the script again](#environment-caching).

### Environment caching

The setup script runs the first time you start a session in an environment. When setup completes within [roughly five minutes](#script-requirements), Anthropic snapshots the filesystem and reuses that snapshot as the starting point for later sessions. New sessions start with your dependencies, tools, and Docker images already on disk, and skip the setup script step. This keeps startup fast even when the script installs large toolchains or pulls container images. If setup takes longer than roughly five minutes, the environment isn't cached.

> [!NOTE]
>
> If your script contains [`with-network-secrets`](#use-an-api-key-in-a-setup-script), the script can run again in each new session.

The cache is a filesystem snapshot, so it keeps what the setup script writes to disk and loses anything that was only running. Packages you install, Docker images you pull, and files you write all carry over. A database the script started, a `docker compose up` stack, or any other background process doesn't; start those per session by asking Claude or with a [SessionStart hook](#setup-scripts-vs-sessionstart-hooks).

The setup script runs again to rebuild the cache, for example when:

* You change the environment's setup script or allowed network hosts
* The cache expires, after roughly two days

In an Anthropic-hosted environment, the setup script doesn't run when a session's VM is [restored after being idle](#set-environment-variables). A change to the script reaches an existing hosted session only when its VM was [reclaimed](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired) and is rebuilt. To apply a change right away, run the commands in the session or start a new session.

You don't need to enable caching or manage snapshots yourself.

### Setup scripts vs. SessionStart hooks

Use a setup script to provision the VM itself: toolchains and CLI tools that aren't [pre-installed](#installed-tools). Use a [SessionStart hook](https://code.claude.com/docs/en/hooks.md#sessionstart) for project setup that should run everywhere, cloud and local, like `npm install`.

Setup scripts and SessionStart hooks run in a fixed order when a cloud session starts. The table compares where you configure them, when they run, and where they run.

| | Setup scripts | SessionStart hooks |
| - | - | - |
| **Where you configure them** | The environment dialog at [claude.ai/code](https://claude.ai/code), plus the **Cloud environments** admin page for [shared environments](#organization-shared-environments) | A [settings file](https://code.claude.com/docs/en/settings.md#where-settings-live) such as your repo's `.claude/settings.json`; see [What carries over from your setup](#what-carries-over-from-your-setup) for which files reach a cloud session |
| **When they run** | Before Claude Code launches, skipped when a [cached environment](#environment-caching) exists | After Claude Code launches, on every session including resumed |
| **Where they run** | Cloud sessions only | Local and cloud sessions |

SessionStart hooks in your user-level `~/.claude/settings.json` stay on your machine. These hooks run in each environment:

* **Anthropic-hosted environment**: Claude Code runs hooks from your organization's [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md). Some sessions don't receive those settings, such as [Claude Tag](https://claude.com/docs/claude-tag/overview) sessions. For the repository's hooks, see [What carries over from your setup](#what-carries-over-from-your-setup).
* **[Self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#permissions-and-tool-approval)**: Claude Code also runs the hooks the operator seeded from the runner host's `~/.claude/`, and the hooks in the runner image's managed settings file when that file is one of the [managed sources Claude Code applies](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).

### Install dependencies with a SessionStart hook

To install dependencies only in cloud sessions outside a [project](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)'s threads, pair a SessionStart hook with a script that checks where it's running.

First, add a SessionStart hook to your repo's `.claude/settings.json`. This configuration tells Claude Code to run `scripts/install_pkgs.sh` from your repository whenever a session starts or resumes:

```json theme={null}
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR\"/scripts/install_pkgs.sh"
          }
        ]
      }
    ]
  }
}
```

The `matcher` limits the hook to the `startup` and `resume` events, and `$CLAUDE_PROJECT_DIR` resolves to the repository root, so the hook finds the script regardless of the session's working directory.

Next, create the script at `scripts/install_pkgs.sh`. It exits immediately outside the cloud, then installs your dependencies. It skips `npm install` while `package.json`, `package-lock.json`, and the script itself are unchanged since the last successful install:

```bash theme={null}
#!/bin/bash

if [ "$CLAUDE_CODE_REMOTE" != "true" ]; then
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR" || exit 1
hashes=node_modules/.install_pkgs.sha256

if ! sha256sum --check --status "$hashes" 2>/dev/null; then
  # Delete the old hashes first, so a failed install runs again next time
  rm -f "$hashes"
  if npm install; then
    sha256sum scripts/install_pkgs.sh package.json package-lock.json > "$hashes" || rm -f "$hashes"
  fi
fi

# pip skips requirements that are already satisfied
pip install -r requirements.txt
exit 0
```

The `CLAUDE_CODE_REMOTE` check is what scopes the install to cloud sessions: the session VM's environment carries that variable as `true`, it's never `true` locally, so on your laptop the script exits before installing anything.

To confirm `npm install` succeeded, start a cloud session and ask Claude to show `node_modules/.install_pkgs.sha256`. The file lists a hash for each of the three files. If the file is missing, ask Claude to run `npm install` and report the error.

> [!NOTE]
>
> If `npm install` reads other files, such as a workspace's `package.json`, an `.npmrc`, or your `postinstall` script's inputs, add them to the `sha256sum` command that saves the hashes. Otherwise, you keep the old packages after one of those files changes.

#### Limitations in cloud sessions

SessionStart hooks behave the same in the cloud as locally, with these caveats:

* **One repository per session**: in an Anthropic-hosted environment, a session with several repositories doesn't load hooks from any repository's `.claude/settings.json`, so a SessionStart hook you define there doesn't run. Install dependencies for those sessions with a [setup script](#setup-scripts) instead. For a self-hosted environment, see [which repository's settings apply](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories).
* **Not in a project's cloud threads**: a cloud thread in a [project](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories) doesn't run hooks from a repository's `.claude/settings.json`, whatever the number of repositories. In an Anthropic-hosted environment, install dependencies for threads with a [setup script](#setup-scripts). In a self-hosted environment, use a hook in the [runner host's settings](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) instead.
* **No cloud-only scoping**: hooks run in both local and cloud sessions. To skip local execution, exit early unless the `CLAUDE_CODE_REMOTE` environment variable is `true`, the way the [dependency install script](#install-dependencies-with-a-sessionstart-hook) does.
* **Requires network access**: install commands need to reach package registries. If your environment uses **None** network access, these hooks fail. Under the default **Limited** level with **Allow package managers** checked, the [default allowlist](#default-allowed-domains) covers npm, PyPI, RubyGems, and crates.io.
* **Proxy compatibility**: in Anthropic-hosted environments, outbound traffic from the session's VM passes through a [security proxy](#security-proxy), and some package managers don't work correctly with it; Bun is a known example. In a [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#default-deny-egress), outbound traffic goes through your own network boundary instead.
* **Adds startup latency**: hooks run each time a session starts or resumes, unlike setup scripts which benefit from [environment caching](#environment-caching). Keep install scripts fast by skipping work that's already done, the way the [dependency install script](#install-dependencies-with-a-sessionstart-hook) does.

To customize the base image, use a setup script to install what you need on top of the [provided image](#installed-tools), or run your own image as a container alongside Claude with `docker compose`. Replacing the base image entirely isn't supported yet.

## Default allowed domains

If your organization has the unified HIPAA configuration applied, see [Network access with the unified HIPAA configuration](#network-access-with-the-unified-hipaa-configuration) for the domains that sessions can reach.

When the **Allow package managers** checkbox is checked under **Limited** network access, as it is in a new environment, sessions can reach the following domains.

> [accordion] Anthropic services
>
> * api.anthropic.com
> * docs.claude.com
> * platform.claude.com
> * code.claude.com
> * claude.ai
> * claude.com
> * support.claude.com
> * anthropic.com
> * [www.anthropic.com](http://www.anthropic.com)

> [accordion] Version control
>
> * github.com
> * [www.github.com](http://www.github.com)
> * api.github.com
> * npm.pkg.github.com
> * raw\.githubusercontent.com
> * pkg-npm.githubusercontent.com
> * objects.githubusercontent.com
> * release-assets.githubusercontent.com
> * codeload.github.com
> * avatars.githubusercontent.com
> * camo.githubusercontent.com
> * gist.github.com
> * gitlab.com
> * [www.gitlab.com](http://www.gitlab.com)
> * registry.gitlab.com
> * bitbucket.org
> * [www.bitbucket.org](http://www.bitbucket.org)
> * api.bitbucket.org

> [accordion] Container registries
>
> * registry-1.docker.io
> * auth.docker.io
> * index.docker.io
> * hub.docker.com
> * [www.docker.com](http://www.docker.com)
> * production.cloudflare.docker.com
> * production.cloudfront.docker.com
> * download.docker.com
> * gcr.io
> * \*.gcr.io
> * ghcr.io
> * mcr.microsoft.com
> * \*.data.mcr.microsoft.com
> * public.ecr.aws

> [accordion] Cloud platforms
>
> * cloud.google.com
> * accounts.google.com
> * gcloud.google.com
> * \*.googleapis.com
> * storage.googleapis.com
> * compute.googleapis.com
> * container.googleapis.com
> * azure.com
> * portal.azure.com
> * microsoft.com
> * [www.microsoft.com](http://www.microsoft.com)
> * \*.microsoftonline.com
> * packages.microsoft.com
> * dotnet.microsoft.com
> * dot.net
> * visualstudio.com
> * dev.azure.com
> * \*.amazonaws.com
> * \*.api.aws
> * oracle.com
> * [www.oracle.com](http://www.oracle.com)
> * java.com
> * [www.java.com](http://www.java.com)
> * java.net
> * [www.java.net](http://www.java.net)
> * download.oracle.com
> * yum.oracle.com
> * \*.r2.cloudflarestorage.com

> [accordion] JavaScript and Node package managers
>
> * registry.npmjs.org
> * [www.npmjs.com](http://www.npmjs.com)
> * [www.npmjs.org](http://www.npmjs.org)
> * npmjs.com
> * npmjs.org
> * yarnpkg.com
> * registry.yarnpkg.com
> * jsr.io
> * npm.jsr.io

> [accordion] Python package managers
>
> * pypi.org
> * [www.pypi.org](http://www.pypi.org)
> * files.pythonhosted.org
> * pythonhosted.org
> * test.pypi.org
> * pypi.python.org
> * pypa.io
> * [www.pypa.io](http://www.pypa.io)

> [accordion] Ruby package managers
>
> * rubygems.org
> * [www.rubygems.org](http://www.rubygems.org)
> * api.rubygems.org
> * index.rubygems.org
> * ruby-lang.org
> * [www.ruby-lang.org](http://www.ruby-lang.org)
> * rubyforge.org
> * [www.rubyforge.org](http://www.rubyforge.org)
> * rubyonrails.org
> * [www.rubyonrails.org](http://www.rubyonrails.org)
> * rvm.io
> * get.rvm.io

> [accordion] Rust package managers
>
> * crates.io
> * [www.crates.io](http://www.crates.io)
> * index.crates.io
> * static.crates.io
> * rustup.rs
> * static.rust-lang.org
> * [www.rust-lang.org](http://www.rust-lang.org)

> [accordion] Go package managers
>
> * proxy.golang.org
> * sum.golang.org
> * index.golang.org
> * golang.org
> * [www.golang.org](http://www.golang.org)
> * goproxy.io
> * pkg.go.dev
>
> If `go get` fails for a module even though these hosts are allowed, see [Fix a Go module that fails to download](#fix-a-go-module-that-fails-to-download).

> [accordion] JVM package managers
>
> * maven.org
> * repo.maven.org
> * central.maven.org
> * repo1.maven.org
> * repo.maven.apache.org
> * maven.google.com
> * jcenter.bintray.com
> * gradle.org
> * [www.gradle.org](http://www.gradle.org)
> * services.gradle.org
> * plugins.gradle.org
> * plugins-artifacts.gradle.org
> * kotlinlang.org
> * [www.kotlinlang.org](http://www.kotlinlang.org)
> * spring.io
> * repo.spring.io

> [accordion] Other package managers
>
> * packagist.org (PHP Composer)
> * [www.packagist.org](http://www.packagist.org)
> * repo.packagist.org
> * nuget.org (.NET NuGet)
> * [www.nuget.org](http://www.nuget.org)
> * api.nuget.org
> * pub.dev (Dart/Flutter)
> * api.pub.dev
> * hex.pm (Elixir/Erlang)
> * [www.hex.pm](http://www.hex.pm)
> * cpan.org (Perl CPAN)
> * [www.cpan.org](http://www.cpan.org)
> * metacpan.org
> * [www.metacpan.org](http://www.metacpan.org)
> * api.metacpan.org
> * cocoapods.org (iOS/macOS)
> * [www.cocoapods.org](http://www.cocoapods.org)
> * cdn.cocoapods.org
> * haskell.org
> * [www.haskell.org](http://www.haskell.org)
> * hackage.haskell.org
> * swift.org
> * [www.swift.org](http://www.swift.org)

> [accordion] Linux distributions
>
> * archive.ubuntu.com
> * security.ubuntu.com
> * ubuntu.com
> * [www.ubuntu.com](http://www.ubuntu.com)
> * \*.ubuntu.com
> * ppa.launchpad.net
> * launchpad.net
> * [www.launchpad.net](http://www.launchpad.net)
> * \*.nixos.org

> [accordion] Development tools and platforms
>
> * dl.k8s.io (Kubernetes)
> * pkgs.k8s.io
> * k8s.io
> * [www.k8s.io](http://www.k8s.io)
> * releases.hashicorp.com (HashiCorp)
> * apt.releases.hashicorp.com
> * rpm.releases.hashicorp.com
> * archive.releases.hashicorp.com
> * hashicorp.com
> * [www.hashicorp.com](http://www.hashicorp.com)
> * repo.anaconda.com (Anaconda/Conda)
> * conda.anaconda.org
> * anaconda.org
> * [www.anaconda.com](http://www.anaconda.com)
> * anaconda.com
> * continuum.io
> * apache.org (Apache)
> * [www.apache.org](http://www.apache.org)
> * archive.apache.org
> * downloads.apache.org
> * eclipse.org (Eclipse)
> * [www.eclipse.org](http://www.eclipse.org)
> * download.eclipse.org
> * nodejs.org (Node.js)
> * [www.nodejs.org](http://www.nodejs.org)
> * developer.apple.com
> * developer.android.com
> * pkg.stainless.com
> * binaries.prisma.sh

> [accordion] Cloud services and monitoring
>
> * http-intake.logs.datadoghq.com
> * \*.datadoghq.com
> * \*.datadoghq.eu
> * api.honeycomb.io

> [accordion] Content delivery and mirrors
>
> * sourceforge.net
> * \*.sourceforge.net
> * packagecloud.io
> * \*.packagecloud.io
> * fonts.googleapis.com
> * fonts.gstatic.com

> [accordion] Schema and configuration
>
> * json-schema.org
> * [www.json-schema.org](http://www.json-schema.org)
> * json.schemastore.org
> * [www.schemastore.org](http://www.schemastore.org)

> [accordion] Model Context Protocol
>
> * \*.modelcontextprotocol.io

## Related resources

* [Cloud sessions reference](https://code.claude.com/docs/en/claude-code-on-the-web.md): start, manage, and share cloud sessions
* [Cloud sessions quickstart](https://code.claude.com/docs/en/web-quickstart.md): connect GitHub and start your first cloud session
* [Claude Tag](https://claude.com/docs/claude-tag/overview): sessions Claude starts from Slack run in the same environments
* [Cloud scheduled tasks](https://code.claude.com/docs/en/routines.md): scheduled runs use the same environments and network access levels
* [Remote Control](https://code.claude.com/docs/en/remote-control.md): run sessions on your own machine's network and files instead
* [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments): run cloud sessions on your organization's own infrastructure
* [SessionStart hooks](https://code.claude.com/docs/en/hooks.md#sessionstart): repo-committed setup that runs in local and cloud sessions
* [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md): organization policy delivered from the admin console
