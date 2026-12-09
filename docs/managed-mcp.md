> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Control MCP server access for your organization

> Restrict which MCP servers users can add or connect to, or provide servers to every user, with managed configuration files, managed settings, allowlists, and denylists.

By default, anyone running Claude Code can connect any [MCP server](https://code.claude.com/docs/en/mcp.md) they choose. Anthropic reviews connectors against its [listing criteria](https://claude.com/docs/connectors/building/review-criteria) before adding them to the [Anthropic Directory](https://claude.ai/directory), but doesn't security-audit or manage any MCP server. As an administrator, you can restrict which servers run in your organization, from deploying a fixed approved set to disabling MCP entirely, and you can provide servers to every user.

These restrictions cover the servers Claude Code loads itself, including the connectors it fetches from claude.ai. Connectors the desktop app delivers to its local and SSH sessions arrive in-process and are governed from your claude.ai organization settings instead; [How connectors reach Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code) shows which controls apply to connectors in each kind of session, including cloud sessions.

This page covers how to:

* [Choose a pattern](#choose-a-pattern) that matches how much control you need
* [Deploy a fixed server set with `managed-mcp.json`](#exclusive-control-with-managed-mcp-json), including how to [disable MCP entirely](#disable-mcp-entirely)
* [Provide servers through managed settings](#provide-servers-through-managed-settings) while users keep their own
* [Control servers with allowlists and denylists](#policy-based-control-with-allowlists-and-denylists)
* [Tell users what to expect](#how-restrictions-appear-to-users) when a restriction blocks a server
* [Monitor which servers your organization actually uses](#monitor-mcp-usage)

> [!NOTE]
>
> The [Security](https://code.claude.com/docs/en/security.md) page covers the MCP threat model and how to evaluate a server before approving it. [Decide what to enforce](https://code.claude.com/docs/en/admin-setup.md#decide-what-to-enforce) covers MCP restrictions alongside the other administrative controls.

## Choose a pattern

Claude Code supports a range of restriction levels. Each pattern uses one or more of the mechanisms covered below: `managed-mcp.json` for deploying a fixed set, the `managedMcpServers` managed setting for providing servers alongside the ones users add, and `allowedMcpServers`/`deniedMcpServers` for filtering what users configure.

| Pattern | What it does | Configure |
| :- | :- | :- |
| **Disable MCP** | No servers load except those that [load under exclusive control](#exclusive-control-with-managed-mcp-json) | `managed-mcp.json` with an empty server map |
| **Fixed deployment** | Every user gets the servers you list, and servers they configure in Claude Code don't load | `managed-mcp.json` with the servers you want |
| **Provided servers** | Every user gets the remote servers you list and keeps their own | `managedMcpServers` in managed settings |
| **Approved catalog** | Publish a list of approved servers; users add the ones they want, anything else is blocked | `allowedMcpServers` + `allowManagedMcpServersOnly: true` |
| **Plugin servers only** | Users can't add servers through `~/.claude.json` or `.mcp.json`; [skills-directory plugins](https://code.claude.com/docs/en/plugins/loading.md#skills-directory-plugins-blocked-by-managed-settings) stop loading as plugins, and servers from other plugins still load | [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization) with `mcp` in the list |
| **Soft allowlist** | Enforce an allowlist that users can broaden in their own settings | `allowedMcpServers` without `allowManagedMcpServersOnly` |
| **Denylist only** | Block known-bad servers | `deniedMcpServers` |
| **No restrictions** | Users add anything | Don't deploy any managed MCP configuration. If you use the [Enterprise Admin Console](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code), keep the **Allow local MCP servers** switch on |

> [!NOTE]
>
> Claude Code doesn't have a built-in MCP server registry that users can browse and install from. For the approved-catalog pattern, share the approved list and its `claude mcp add` commands somewhere your users will find them, such as an internal wiki, or distribute the servers as plugins through a [managed plugin marketplace](https://code.claude.com/docs/en/plugins/org.md#restrict-what-users-can-install) so users can browse and install them from `/plugin`.

## Exclusive control with managed-mcp.json

When you deploy a `managed-mcp.json` file, the MCP servers that can still load include:

* The servers the file defines
* Servers you [provide through `managedMcpServers`](#provide-servers-through-managed-settings)
* In-process servers that the app that started the session registers, such as the VS Code extension's own server, or the desktop app's [connectors](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code) and the [servers users add to it](#local-servers-in-claude-desktop)
* The server that Claude Code creates when a [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) [adds tools](https://code.claude.com/docs/en/plugins/mods/api.md#add-a-tool). To block the tools that your users' mods add, [stop user-installed mods from loading](https://code.claude.com/docs/en/plugins/mods/admin.md#stop-user-installed-mods-from-loading).
* The built-in [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) server, if you [allow it alongside the managed set](#allow-claude-in-chrome-alongside-the-managed-set)
* On a self-hosted runner with Claude Code v2.1.301 or later, the `claude-code-remote` server, with [only its repository tools](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#turn-off-built-in-session-tools)

From their next launch, users can't use the servers in `.mcp.json` and `~/.claude.json` files or in [plugins](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers). They also can't add servers with the [`--mcp-config` CLI flag](https://code.claude.com/docs/en/cli-reference#cli-flags). The file also suppresses the claude.ai connectors Claude Code fetches itself unless you [allow them alongside the managed set](#allow-claude-ai-connectors-alongside-the-managed-set).

### Deploy managed-mcp.json

`managed-mcp.json` is a standalone file, so it cannot be delivered through [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md). To deliver servers through managed settings instead, without exclusive control, use [`managedMcpServers`](#provide-servers-through-managed-settings).

Any process that can write to a system path with administrator privileges can deploy the file. Across a fleet, that's usually through device management tooling, such as Jamf or a configuration profile on macOS, Group Policy or Intune on Windows, or your fleet management of choice on Linux. Claude Code looks for the file at one of these paths:

| Platform | Path |
| :- | :- |
| macOS | `/Library/Application Support/ClaudeCode/managed-mcp.json` |
| Linux and WSL | `/etc/claude-code/managed-mcp.json` |
| Windows | `C:\Program Files\ClaudeCode\managed-mcp.json` |

The file uses the same format as a project [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope) file:

```json theme={null}
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "sentry": {
      "type": "http",
      "url": "https://mcp.sentry.dev/mcp"
    },
    "company-internal": {
      "type": "stdio",
      "command": "/usr/local/bin/company-mcp-server",
      "args": ["--config", "/etc/company/mcp-config.json"],
      "env": {
        "COMPANY_API_URL": "https://internal.example.com"
      }
    }
  }
}
```

### Authenticate with per-user credentials

Any user on the machine can read this file, so don't store API keys or other credentials in `env` blocks. Pass per-user credentials with one of these instead:

* [`${VAR}` expansion](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json) to read secrets from each user's environment.
* [OAuth or per-user headers](https://code.claude.com/docs/en/mcp.md#authenticate-with-remote-mcp-servers) so each user authenticates as themselves.
* [`headersHelper`](https://code.claude.com/docs/en/mcp#use-dynamic-headers-for-custom-authentication) to generate credentials at connection time.

### Servers passed with `--mcp-config` or `--strict-mcp-config`

When a session receives servers through `--mcp-config` while a `managed-mcp.json` that Claude Code can read and parse is deployed, what the user sees differs between a workstation and a cloud session:

* On a workstation, Claude Code exits at startup with `You cannot dynamically configure MCP servers when an enterprise MCP config is present`.
* In [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) on a host with the file deployed, Claude Code skips the claude.ai connectors and other servers the cloud host delivers through `--mcp-config`, apart from [a few exceptions](#exclusive-control-with-managed-mcp-json). A [self-hosted runner](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#mcp-servers) is one such host. Nothing in the session tells the user which servers Claude Code skipped. Claude Code names them in a warning on its stderr, which a self-hosted runner records at the `debug` log level.

The `--strict-mcp-config` flag asks to replace the managed set. If a user passes it while such a file is deployed, Claude Code exits at startup on a workstation and in a cloud session alike.

### How allowlists and denylists apply to the managed set

The denylist can further filter the servers in `managed-mcp.json`:

* `deniedMcpServers` applies to managed servers too, so a managed server that matches an entry won't load.
* A user's own `deniedMcpServers` merges in from their settings, so users can block a managed server for themselves.

The servers in `managed-mcp.json` need no `allowedMcpServers` entry, with one exception: Claude Code checks a server against the allowlist when it uses [`${VAR}` expansion](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json) outside `env`. Before v2.1.305, it also checked a server that used `${VAR}` expansion only in `env`, and before v2.1.259, every managed server whenever an allowlist was set. See [How a server is evaluated](#how-a-server-is-evaluated) for which fields trigger the `${VAR}` check and the full order of checks.

If you used `allowedMcpServers` to keep some of your `managed-mcp.json` servers from loading, add `deniedMcpServers` entries for them, or deploy a separate `managed-mcp.json` per group, before your users upgrade. Unless they use `${VAR}` expansion outside `env`, these servers start loading on each user's first launch of a version that doesn't check them, with no prompt or notice.

### Validate the configuration

To confirm the file is in effect, run two checks on a managed machine:

1. `claude mcp list` shows only the servers in `managed-mcp.json`, plus any you provide through `managedMcpServers`. Two other results mean something is wrong:
   * If a user's own servers still appear, Claude Code isn't reading the file, so check its path and the permissions on its parent directories.
   * If the file's servers don't appear and the `MCP config diagnostics` section lists errors for the enterprise config, fix those errors, then have the user restart Claude Code.
2. `claude mcp add --transport http test https://example.com/mcp` fails with `Cannot add MCP server: enterprise MCP configuration is active and has exclusive control over MCP servers`. The URL doesn't need to be a real server, since the policy check rejects the command before anything is contacted.

### Disable MCP entirely

Deploy a `managed-mcp.json` containing an empty server map to block every MCP server except the ones that [load under exclusive control](#exclusive-control-with-managed-mcp-json):

```json theme={null}
{
  "mcpServers": {}
}
```

`claude mcp add` fails with the enterprise-policy error above. Servers users had previously configured in Claude Code stop loading by each user's next session. Servers you provide through `managedMcpServers`, and anything else you allow alongside the managed set, [still load](#exclusive-control-with-managed-mcp-json) under an empty map, so leave those keys unset.

In local Code tab sessions, the servers that users add to Claude Desktop also still load. To block them there, set `allowedMcpServers` to `[]` and `allowManagedMcpServersOnly` to `true` [where Claude Desktop reads your lists](#local-servers-in-claude-desktop), and don't set `desktopMcpServersListScope` to `"off"`.

### Allow claude.ai connectors alongside the managed set

By default, deploying `managed-mcp.json` suppresses the [claude.ai connectors](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) Claude Code fetches itself, including connectors an administrator configured for the organization in the claude.ai admin console. To load those connectors alongside the servers in `managed-mcp.json`, set `"allowAllClaudeAiMcps": true` in a [managed settings source](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices).

With the setting enabled, Claude Code loads the same claude.ai connectors it would load if `managed-mcp.json` weren't deployed. [Allowlists and denylists](#policy-based-control-with-allowlists-and-denylists) still apply to those connectors, so you can block specific ones with `deniedMcpServers`. The setting affects only the claude.ai connectors Claude Code fetches itself; plugin-provided servers stay suppressed.

Cloud sessions and the desktop app's local and SSH sessions receive connectors another way, described in [How connectors reach Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code). A `managed-mcp.json` on the host that runs a cloud session, such as a [self-hosted runner host](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#mcp-servers), suppresses that session's connectors whether or not you set `allowAllClaudeAiMcps`. No `managed-mcp.json` reaches the connectors the desktop app delivers to its local and SSH sessions.

Claude Code reads `allowAllClaudeAiMcps` only from admin-controlled policy tiers: server-managed settings, an MDM-deployed plist or HKLM registry key, or a system `managed-settings.json` file. Placing it in user or project settings has no effect, so users cannot re-enable connectors that exclusive control suppressed.

### Allow Claude in Chrome alongside the managed set

By default, when you deploy `managed-mcp.json`, Claude Code blocks the built-in [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) server in terminal sessions. Users don't get the [extension install prompt](https://code.claude.com/docs/en/chrome.md#install-the-extension-when-claude-asks), and a session where the user [turned on Chrome by default](https://code.claude.com/docs/en/chrome.md#enable-chrome-by-default) starts without it and prints no warning. If a user who could otherwise run Claude in Chrome starts `claude --chrome`, Claude Code exits at startup with an error that names the `allowClaudeInChromeWithManagedMcp` setting.

To let users run Claude in Chrome alongside the managed set, set `"allowClaudeInChromeWithManagedMcp": true` in the device's own managed settings. Put it in an MDM-deployed plist, an HKLM registry key, or a system `managed-settings.json` file, whichever of those Claude Code [selects](https://code.claude.com/docs/en/managed-settings.md#precedence-within-the-managed-tier) on that device. Requires Claude Code v2.1.282 or later. Claude Code reads the setting only from those device sources, even when [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) deliver the rest of your policy. A [`deniedMcpServers`](#policy-based-control-with-allowlists-and-denylists) entry for `claude-in-chrome` still blocks the server with the setting on.

## Provide servers through managed settings

To give every user a set of remote MCP servers without taking exclusive control of MCP, list them under `managedMcpServers` in a [managed settings source](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices): server-managed settings, a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway-config.md#what-goes-in-cli) policy, an MDM profile or registry policy, or `managed-settings.json`. Users keep the servers they add themselves and receive yours in addition. Requires Claude Code v2.1.259 or later. Earlier clients ignore the key.

The value is an object keyed by server name. Each entry has the same shape as an HTTP or SSE server in a project [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope) file, including the optional `headers` and `oauth` members described in [Authenticate with remote MCP servers](https://code.claude.com/docs/en/mcp.md#authenticate-with-remote-mcp-servers). This example provides a search server that each user signs in to with OAuth, and a records server that sends a header your organization issues:

```json theme={null}
{
  "managedMcpServers": {
    "search": {
      "type": "http",
      "url": "https://search.example.com/mcp"
    },
    "records": {
      "type": "http",
      "url": "https://records.example.com/mcp",
      "headers": {
        "X-Records-Key": "key-issued-for-all-claude-code-users"
      }
    }
  }
}
```

Anyone who can read the managed settings on a machine, including the user, can read a header value you set here. Use a credential issued for that whole audience, or leave `headers` out and let each user sign in with OAuth.

### What an entry can contain

Claude Code loads an entry only when it passes every check below. It drops an entry that fails one, records a notice you can read with `/status`, and still loads the other entries:

* `type` is `http` or `sse`. As in `.mcp.json`, `streamable-http` is accepted as an alias for `http`.
* `url` is an `https://` URL. Claude Code refuses a plain `http://` URL, including one that points at `localhost`.
* The entry has no `command`, `args`, `env`, or `headersHelper` member.
* No value contains a `${VAR}` reference. Claude Code doesn't expand environment variables in these entries, so write literal values.
* The server name contains only letters, numbers, hyphens, and underscores, and no key or value contains control or invisible formatting characters.

Claude Desktop has a managed setting with the same name whose value is an array of a different entry shape, so don't copy one into the other. Claude Code doesn't accept the array form and records a notice instead of loading it.

A Claude apps gateway runs the same checks when it boots; see [MCP servers in a policy](https://code.claude.com/docs/en/claude-apps-gateway-config.md#mcp-servers-in-a-policy).

### How provided servers load

These rules decide what loads when a provided server overlaps with another server definition or with another setting on this page:

* A provided server takes precedence over a server with the same name in local, project, or user scope, and over a plugin server or claude.ai connector that points at the same URL.
* If you also deploy `managed-mcp.json`, Claude Code loads its servers and the provided servers together, and the file's entry takes precedence when both define a name.
* Provided servers keep loading when [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization) locks the `mcp` surface.
* `deniedMcpServers` applies to provided servers, including entries from a user's own settings, so a user can block one for themselves. Provided servers need no `allowedMcpServers` entry.

When you haven't also deployed `managed-mcp.json`, the per-run flags keep their meaning:

* A server a user passes with `--mcp-config` under the same name replaces the provided one for that run and is checked against `allowedMcpServers`.
* `--strict-mcp-config` leaves provided servers out along with every other configured server.

With `managed-mcp.json` deployed, both flags behave as [Exclusive control with managed-mcp.json](#exclusive-control-with-managed-mcp-json) describes.

### What users can see and change

Users can't edit or remove a provided server:

* `claude mcp remove` reports that the server is provided by the organization.
* When you haven't also deployed `managed-mcp.json`, an entry a user adds under the same name is saved but not used while yours is present.
* Users can still turn a provided server off for themselves in [`/mcp`](https://code.claude.com/docs/en/mcp#disable-a-server-without-removing-it), which lists provided servers under **Managed MCPs**.

`claude mcp get` and `/mcp` show a provided server's URL as its host only, for example `https://mcp.example.com/…`, and `claude mcp get` shows its header names without their values.

### Where `managedMcpServers` applies

Claude Code reads `managedMcpServers` from the managed source it selects under [How Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources). When that source sets [`managedSourcesBehavior`](https://code.claude.com/docs/en/settings-reference#managedsourcesbehavior) to `"merge"`, Claude Code provides the servers from every admin source instead, and when two sources define the same name, the higher-ranked source's entry applies whole. It never reads the key from the user-writable HKCU registry, from [parent settings an embedding host supplies](https://code.claude.com/docs/en/managed-settings.md#parent-settings-from-embedding-hosts), or from user, project, or local settings files, where it drops the key with a warning.

Claude Code doesn't read the key in the Claude Desktop app's Code tab on a third-party deployment or in the app's Cowork sessions, because Claude Desktop supplies and locks those sessions' MCP servers itself. `/status` and `claude doctor` say so when your managed settings carry the key there.

### When provided servers connect

When `managedMcpServers` arrives through server-managed settings, its timing follows [Fetch and caching behavior](https://code.claude.com/docs/en/server-managed-settings.md#fetch-and-caching-behavior):

* On a machine with cached settings, Claude Code withholds the cached copy of this key until the server confirms the settings for the session, and waits for that confirmation before it loads MCP servers. If the confirmation fails, the session continues without the provided servers and `/status` says they are withheld.
* On a machine's first launch, with nothing cached yet, an interactive session that starts before the settings arrive connects the provided servers as soon as they do, and a `claude -p` run that has already started can finish without them.

With [gateway sign-in](https://code.claude.com/docs/en/claude-apps-gateway-config.md#precedence-with-other-managed-sources), Claude Code loads the policy before the session starts, so neither case delays or skips the provided servers.

Interactive sessions that are already running apply your edits to the key:

* **Add a server**: Claude Code connects it when the updated settings arrive, without a restart.
* **Change a server's entry**: those sessions reconnect to it with the new definition.
* **Remove a server**: a running interactive session disconnects it once it reads the changed settings. A non-interactive (`-p`) run keeps it until it ends.

## Policy-based control with allowlists and denylists

Allowlists and denylists filter which configured servers are allowed to load. They aren't a registry: a server still has to be added by a user, a plugin, or your organization before either list applies to it.

Servers your organization delivers through `managedMcpServers` load without an allowlist entry, and [Servers that skip the allowlist check](#servers-that-skip-the-allowlist-check) covers `managed-mcp.json` servers. The denylist applies to every server regardless of where it came from, other than in-process `type: "sdk"` entries.

To deploy servers to users, use [`managed-mcp.json`](#exclusive-control-with-managed-mcp-json) or [`managedMcpServers`](#provide-servers-through-managed-settings). Both lists also filter servers a user passes with the [`--mcp-config` CLI flag](https://code.claude.com/docs/en/cli-reference#cli-flags), other than in-process `type: "sdk"` entries; `--strict-mcp-config` limits which configuration files load and doesn't bypass either list.

To make the allowlist authoritative, set `allowedMcpServers` and `allowManagedMcpServersOnly: true` together in a [managed settings source](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices), such as server-managed settings or a deployed `managed-settings.json` file.

The lock applies from every admin-controlled managed source, so a lockdown in a deployed file still applies when server-managed settings that don't mention MCP are also in use. While the lock is on, the managed allowlist comes from the highest-ranked admin source that sets one. Reading the lock and the allowlist across sources requires Claude Code v2.1.273 or later.

[Restrict the allowlist to managed settings only](#restrict-the-allowlist-to-managed-settings-only) shows the configuration.

Without `allowManagedMcpServersOnly`, allowlists from every settings scope merge, including a user's own `~/.claude/settings.json`, so a user can broaden what your allowlist permits. Denylists merge from every scope regardless.

> [!NOTE]
>
> `allowManagedMcpServersOnly` is separate from `allowManagedPermissionRulesOnly`, which locks down [permission rules](https://code.claude.com/docs/en/permissions.md#managed-settings) only. Setting that flag does not enforce the MCP allowlist.

### Match servers by URL, command, or name

`allowedMcpServers` and `deniedMcpServers` are lists of entries. Each entry is an object with a single key that identifies servers by their URL, their command, or their name:

| Key | Matches | Use for |
| :- | :- | :- |
| `serverUrl` | A remote server URL, exact or with `*` wildcards | HTTP and SSE servers |
| `serverCommand` | The exact command and arguments that start a stdio server | Stdio servers |
| `serverName` | The user-assigned label. Exact match only; wildcards are not expanded | Either type, but see [How `serverName` entries match](#how-servername-entries-match) |

Leaving `allowedMcpServers` unset is different from setting it to an empty array:

| Setting | Unset (default) | Empty array `[]` | Populated |
| :- | :- | :- | :- |
| `allowedMcpServers` | No servers blocked | No servers allowed, apart from [those that skip the allowlist check](#servers-that-skip-the-allowlist-check) | Only matching servers allowed, apart from [those that skip the allowlist check](#servers-that-skip-the-allowlist-check) |
| `deniedMcpServers` | No servers blocked | No servers blocked | Matching servers blocked |

See [Invalid entries in managed settings](https://code.claude.com/docs/en/managed-settings.md#invalid-entries-in-managed-settings) for what happens when an entry fails schema validation.

#### How `serverName` entries match

A `serverName` entry matches the user-assigned label exactly, with no wildcards.

> [!WARNING]
>
> A `serverName` entry, in either list, is not a security control. The name is the label a user assigns when running `claude mcp add` or editing a config file, not the underlying server, so a user can call any server `github`. For claude.ai connectors the name is the display name returned by claude.ai, which can change. To enforce which servers actually run, add `serverCommand` or `serverUrl` entries.

The `serverName` validation differs between the two lists:

* In `deniedMcpServers`, `serverName` accepts any non-empty string without leading or trailing whitespace, so you can block [claude.ai connectors](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) by their display name. For example, `{ "serverName": "claude.ai Slack" }` blocks the Slack connector. Prefer a `serverUrl` entry when you need the deny to be robust to renames, or when a connector name collides and gains a ` (N)` suffix.
* In `allowedMcpServers`, `serverName` is limited to letters, numbers, hyphens, and underscores. Use `serverUrl` to allowlist a claude.ai connector Claude Code fetches itself; for connectors a cloud host delivers to self-hosted sessions, use the entries listed under [Connector traffic leaves your network](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network) instead.

To turn off all the claude.ai connectors Claude Code fetches itself, see [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/mcp#disable-claude-ai-connectors).

#### How `serverCommand` entries match

A `serverCommand` entry holds the command and its arguments as one array, as in `{ "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] }`. Claude Code compares that array with the command and arguments in the server's configuration:

* **Commands match exactly.** Every argument, in order. The entry `["npx", "-y", "@modelcontextprotocol/server-filesystem", "."]` doesn't match either of these commands:
  * `["npx", "@modelcontextprotocol/server-filesystem", "."]`, which drops `-y`
  * `["npx", "-y", "@modelcontextprotocol/server-filesystem", ".", "--flag"]`, which adds an argument
* **The `env` block isn't compared.** `["node", "server.js"]` matches a server that runs that command with any `env` values. Some environment variables change what `node` loads at startup. To set the `env` values yourself, define the server in [`managed-mcp.json`](#exclusive-control-with-managed-mcp-json).

#### How `serverUrl` entries match

URLs support `*` wildcards, including `*` as the whole scheme. Hostname matching is case-insensitive and ignores a trailing FQDN dot, so `https://Mcp.Example.com/*` matches `https://mcp.example.com/api`. Paths stay case-sensitive. If you give no port, how you write the hostname decides whether the pattern matches only the scheme's default port or every port:

* **Hostname written out in full**: the default port only, 443 for `https` and 80 for `http`
* **Hostname with a `*` in it**: every port

The table shows what common patterns allow:

| Pattern | Allows |
| :- | :- |
| `https://mcp.example.com/*` | All paths on a specific domain, on port 443 only |
| `https://mcp.example.com` | Also all paths on that domain, on port 443 only. A pattern with no path matches any path |
| `https://mcp.example.com:8443/*` | All paths on that domain, on port 8443 only |
| `https://mcp.example.com:*/*` | All paths on that domain, on any port, 443 included |
| `https://*.example.com/*` | Any subdomain of `example.com`, on any port |
| `http://localhost:*/*` | Any port on localhost |
| `*://mcp.example.com/*` | Any scheme to a specific domain, each scheme on its default port only |

Entries in `deniedMcpServers` match ports the same way, so choose an entry for `staging.example.com` by the ports and schemes you need to block:

* `https://staging.example.com/*`: blocks `https` servers on that host on port 443 only, so it doesn't block a server at `https://staging.example.com:8443/api`
* `https://staging.example.com:*/*`: blocks `https` servers on that host on every port
* `*://staging.example.com:*/*`: blocks that host over any scheme and on any port

#### Environment variables in `serverCommand` and `serverUrl` entries

`serverCommand` and `serverUrl` values expand before matching. Both the policy entry and the server's configured value go through [`${VAR}` and `${VAR:-default}` expansion](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json), so an entry written as `["${HOME}/bin/server"]` matches a server config that uses either the same reference or the expanded path. `serverName` values match literally and never expand.

The two sides read different environments:

* **The server's configured value**: expands from the live process environment, like the rest of `.mcp.json`
* **A policy entry**: expands from a pinned environment, so a variable set by a project or user settings file can't change what an allowlist entry means

Because a policy entry still depends on the launching shell's value for any variable it references, use literal URLs and commands for entries you rely on for enforcement.

On Windows, reference an environment variable that is set there, such as `${USERPROFILE}` instead of `${HOME}`.

The two lists expand differently:

| Entry list | Expands from | Expansion that would change a URL entry's scheme, host, or path scope |
| - | - | - |
| `allowedMcpServers` | The environment Claude Code started with, plus `env` values from managed settings | Claude Code ignores the entry |
| `deniedMcpServers` | The same, and a variable with no startup value and no `:-default` fills from settings files outside the repository, such as user or managed settings, which only ever widens what the entry matches | The entry still matches |

The pinned environment and the rules in this table require Claude Code v2.1.219 or later.

### How a server is evaluated

Before loading a server, including one from `managed-mcp.json`, Claude Code runs the three checks below in order. It runs them again when a user reconnects a server or turns a disabled one back on in `/mcp`. In-process `type: "sdk"` servers, which the [app that started the session registers](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code), skip all three.

1. **Merge the lists.** Allowlist and denylist entries from every settings scope combine into one allowlist and one denylist. When `allowManagedMcpServersOnly` is `true`, only the managed allowlist is kept; the denylist always merges from every scope. When more than one managed source is present, [Keys read from every admin source](https://code.claude.com/docs/en/managed-settings.md#keys-read-from-every-admin-source) says which of them supply the managed scope's lists.
2. **Check the denylist.** A server that matches any denylist entry, by URL, command, or name, is blocked. Nothing overrides a denylist match.
3. **Check the allowlist.** [Some servers skip this check](#servers-that-skip-the-allowlist-check). If an `allowedMcpServers` list is set, what the server must match depends on its type, shown in the table below.

| Server type | Allowed when it matches |
| :- | :- |
| Remote (HTTP or SSE) | A `serverUrl` entry. A `serverName` match counts only when the allowlist contains no `serverUrl` entries |
| Stdio | A `serverCommand` entry. A `serverName` match counts only when the allowlist contains no `serverCommand` entries |

#### Servers that skip the allowlist check

Servers that skip the allowlist check include these groups, in addition to the in-process `type: "sdk"` servers that skip [all three checks](#how-a-server-is-evaluated):

* The organization's own servers: every `managedMcpServers` entry, and any `managed-mcp.json` entry whose values use no `${VAR}` expansion outside `env`.
* Some built-in servers, such as the `ide` server Claude Code connects to in a running VS Code or JetBrains IDE, and Claude in Chrome in terminal sessions.
* A [Claude Tag](https://code.claude.com/docs/en/claude-tag.md) session's Slack tools: the servers it uses to read the thread and post its replies load without an allowlist entry.
* On a self-hosted runner, the `claude-code-remote` server, which loads with [only its repository tools](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#turn-off-built-in-session-tools) when no entry matches it.

A `managed-mcp.json` server that uses `${VAR}` expansion in its command, arguments, URL, or headers is still checked. Claude Code also checks every server a user, a plugin, or claude.ai adds, and every server a user passes with `--mcp-config`. For the versions that changed which `managed-mcp.json` servers are checked, and how to keep one from loading, see [How allowlists and denylists apply to the managed set](#how-allowlists-and-denylists-apply-to-the-managed-set).

### Example configuration

The configuration below sets up an allowlist with a denylist. The highlighted lines change how the rest of the list is evaluated, and the callouts after the block explain each one:

```json {3,5,11} theme={null}
{
  "allowedMcpServers": [
    { "serverUrl": "https://api.githubcopilot.com/*" },
    { "serverUrl": "https://mcp.sentry.dev/*" },
    { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] },
    { "serverCommand": ["python", "/usr/local/bin/approved-server.py"] },
    { "serverUrl": "https://mcp.example.com/*" },
    { "serverUrl": "https://*.internal.example.com/*" }
  ],
  "deniedMcpServers": [
    { "serverName": "dangerous-server" },
    { "serverCommand": ["python", "/usr/local/bin/unapproved-server.py"] },
    { "serverUrl": "https://*.untrusted.example.com/*" }
  ]
}
```

* **Line 3**: the first `serverUrl` entry. Once one exists, every remote server must match a URL pattern, so a user can't get an unlisted remote server through by giving it an allowed name.
* **Line 5**: the first `serverCommand` entry. Same effect for stdio servers, so every local server must match a listed command exactly.
* **Line 11**: a `serverName` entry in the denylist. Denylist entries always apply, so any server named `dangerous-server` is blocked regardless of its URL or command.

A `serverName` entry in this allowlist would never match anything, since both transport types already have stricter entries.

The accordions below walk through how a server is evaluated against other allowlist and denylist combinations.

> [accordion] URL-only allowlist
>
> ```json theme={null}
> {
>   "allowedMcpServers": [
>     { "serverUrl": "https://mcp.example.com/*" },
>     { "serverUrl": "https://*.internal.example.com/*" }
>   ]
> }
> ```
>
> | Server | Result |
> | :- | :- |
> | HTTP server at `https://mcp.example.com/api` | Allowed: matches URL pattern |
> | HTTP server at `https://api.internal.example.com/mcp` | Allowed: matches wildcard subdomain |
> | HTTP server at `https://external.example.com/mcp` | Blocked: doesn't match any URL pattern |
> | Stdio server with any command | Blocked: no name or command entries to match |

> [accordion] Command-only allowlist
>
> ```json theme={null}
> {
>   "allowedMcpServers": [
>     { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] }
>   ]
> }
> ```
>
> | Server | Result |
> | :- | :- |
> | Stdio server with `["npx", "-y", "@modelcontextprotocol/server-filesystem", "."]` | Allowed: matches command |
> | Stdio server with `["node", "server.js"]` | Blocked: doesn't match command |
> | HTTP server named `my-api` | Blocked: no name entries to match |

> [accordion] Mixed name and command allowlist
>
> ```json theme={null}
> {
>   "allowedMcpServers": [
>     { "serverName": "github" },
>     { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] }
>   ]
> }
> ```
>
> | Server | Result |
> | :- | :- |
> | Stdio server named `local-tool` with `["npx", "-y", "@modelcontextprotocol/server-filesystem", "."]` | Allowed: matches command |
> | Stdio server named `local-tool` with `["node", "server.js"]` | Blocked: command entries exist but doesn't match |
> | Stdio server named `github` with `["node", "server.js"]` | Blocked: stdio servers must match commands when command entries exist |
> | HTTP server named `github` | Allowed: matches name |
> | HTTP server named `other-api` | Blocked: name doesn't match |

> [accordion] Name-only allowlist
>
> ```json theme={null}
> {
>   "allowedMcpServers": [
>     { "serverName": "github" },
>     { "serverName": "internal-tool" }
>   ]
> }
> ```
>
> | Server | Result |
> | :- | :- |
> | Stdio server named `github` with any command | Allowed: no command restrictions |
> | Stdio server named `internal-tool` with any command | Allowed: no command restrictions |
> | HTTP server named `github` | Allowed: matches name |
> | Any server named `other` | Blocked: name doesn't match |

> [accordion] Allowlist with denylist override
>
> ```json theme={null}
> {
>   "allowedMcpServers": [
>     { "serverUrl": "https://*.example.com/*" }
>   ],
>   "deniedMcpServers": [
>     { "serverUrl": "https://staging.example.com/*" }
>   ]
> }
> ```
>
> | Server | Result |
> | :- | :- |
> | HTTP server at `https://mcp.example.com/api` | Allowed: matches allowlist URL pattern, no denylist match |
> | HTTP server at `https://staging.example.com/api` | Blocked: matches both, but the denylist takes precedence |
> | HTTP server at `https://staging.example.com:8443/api` | Allowed: matches allowlist URL pattern, [no denylist match on this port](#how-serverurl-entries-match) |
> | HTTP server at `https://other.com/mcp` | Blocked: doesn't match the allowlist |

### Restrict the allowlist to managed settings only

To make the managed allowlist the only one that applies, set `allowManagedMcpServersOnly` in the managed settings file:

```json theme={null}
{
  "allowManagedMcpServersOnly": true,
  "allowedMcpServers": [
    { "serverUrl": "https://api.githubcopilot.com/*" },
    { "serverUrl": "https://*.internal.example.com/*" }
  ]
}
```

When `allowManagedMcpServersOnly` is `true`, allowlists from user, project, and local settings are ignored. The denylist still merges from every settings scope, so users can always block servers for themselves.

### How managed lists apply to servers users add to Claude Desktop

By default, Claude Desktop checks your users' `claude_desktop_config.json` servers and desktop extensions against your managed `allowedMcpServers` and `deniedMcpServers` lists in local [Code tab](https://code.claude.com/docs/en/desktop.md) sessions, but not in Chat or Cowork. Requires Claude Desktop v5.1231.0 or later.

To also check `claude_desktop_config.json` servers in Chat and Cowork, or to apply only the denylist in local Code tab sessions, set the [`desktopMcpServersListScope` setting](https://code.claude.com/docs/en/settings-reference#desktopmcpserverslistscope).

To make your lists cover these servers, do both of these:

* To allow a server, [match it](#how-a-server-is-evaluated) with a `serverCommand` entry, or with a `serverName` entry if your allowlist has no `serverCommand` entries. To deny one, use either type of entry
* Set your lists and [`allowManagedMcpServersOnly`](#restrict-the-allowlist-to-managed-settings-only) in the managed settings source that [ranks highest](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources). Claude Desktop doesn't read them from a [`policyHelper`](https://code.claude.com/docs/en/settings-reference#policyhelper) or a gateway policy

A session that starts before Claude Desktop fetches [server-managed](https://code.claude.com/docs/en/server-managed-settings.md) lists can get servers that those lists block.

## How restrictions appear to users

For what users see at startup when `managed-mcp.json` is deployed and the session also has `--mcp-config` servers, see [Exclusive control with managed-mcp.json](#exclusive-control-with-managed-mcp-json).

The following table shows what users see in other cases:

| Restriction | What the user sees |
| :- | :- |
| `managed-mcp.json` is present and the user runs `claude mcp add` | `Cannot add MCP server: enterprise MCP configuration is active and has exclusive control over MCP servers` |
| `managed-mcp.json` is present and a user who could otherwise run Claude in Chrome runs `claude --chrome` | Claude Code exits at startup with `Claude in Chrome is blocked by your organization's managed MCP configuration (managed-mcp.json). An administrator can allow it with allowClaudeInChromeWithManagedMcp in device policy.` |
| The server is on a denylist and the user runs `claude mcp add` | `Cannot add MCP server "<name>": server is explicitly blocked by enterprise policy` |
| The server isn't on the allowlist and the user runs `claude mcp add` | `Cannot add MCP server "<name>": not allowed by enterprise policy` |
| [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization) is `true` or includes `mcp`, and the user runs `claude mcp add` | [`Cannot add MCP server: your organization's managed settings allow only MCP servers that plugins provide`](https://code.claude.com/docs/en/errors#cannot-add-mcp-server-when-managed-settings-allow-only-plugin-servers) |
| The **Allow local MCP servers** switch is off in the [Enterprise Admin Console](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code) and the user runs `claude mcp list` on Claude Code v2.1.335 or later | `Your organization blocks MCP servers that run on this computer unless your admin allows them.` |
| The user runs `claude mcp remove` on a server from `managedMcpServers` | `MCP server "<name>" is provided by your organization (managed settings) and cannot be removed locally.` |
| `managed-mcp.json` takes effect while a terminal session is open | A notice that begins `Your organization now manages MCP servers on this computer` |
| A previously configured server is now blocked by policy | The server disappears from `/mcp` and `claude mcp list` |
| A server becomes blocked while a session is running, and the user selects **Reconnect** or turns it back on in `/mcp` | [`MCP server <name> is blocked by enterprise managed policy`](https://code.claude.com/docs/en/errors#mcp-server-is-blocked-by-enterprise-managed-policy) |

When a server silently disappears, the user gets no signal that policy is the reason, so tell affected users which servers are blocked when you roll out a new restriction.

## Monitor MCP usage

When you configure [OpenTelemetry export](https://code.claude.com/docs/en/monitoring-usage.md), Claude Code can record which MCP servers and tools users invoke. Set `OTEL_LOG_TOOL_DETAILS=1` to include MCP server and tool names in tool events and on the [cost and token counters](https://code.claude.com/docs/en/monitoring-usage.md#cost-counter), then aggregate them in your collector to see which servers your users actually connect to. See [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md) to set up the exporter and for the full event schema.

## Configuration summary

Every file and setting this page covers, what it controls, and how to deliver it:

| Surface | What it controls | Where it lives | How to deliver |
| :- | :- | :- | :- |
| `managed-mcp.json` | Fixed server set, exclusive control | System path: `/Library/Application Support/ClaudeCode/`, `/etc/claude-code/`, or `C:\Program Files\ClaudeCode\` | MDM, GPO, fleet management, or any process with administrator privileges. Cannot be set through server-managed settings |
| `managedMcpServers` | Remote servers provided to every user alongside their own | Managed settings sources only; the setting has no effect elsewhere | A [managed settings source](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices): server-managed settings, a gateway policy, `managed-settings.json`, MDM profile, or HKLM registry |
| `allowedMcpServers` | Allowlist of permitted servers | Any [settings scope](https://code.claude.com/docs/en/settings.md#where-settings-live); [How a server is evaluated](#how-a-server-is-evaluated) says how lists from several scopes and managed sources combine | For enforcement, a [managed settings source](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices): server-managed settings, `managed-settings.json`, MDM profile, or registry |
| `deniedMcpServers` | Denylist of blocked servers | Any settings scope; [How a server is evaluated](#how-a-server-is-evaluated) says how lists from several scopes and managed sources combine | Same as `allowedMcpServers` |
| `allowManagedMcpServersOnly` | Locks the allowlist to managed sources only | Managed settings sources only; [Keys read from every admin source](https://code.claude.com/docs/en/managed-settings.md#keys-read-from-every-admin-source) says which managed sources can turn it on. The setting has no effect in other scopes | Same as `allowedMcpServers` |
| `desktopMcpServersListScope` | [Where the two lists apply](#local-servers-in-claude-desktop) to servers users add to Claude Desktop | Managed settings sources only; its [reference entry](https://code.claude.com/docs/en/settings-reference.md#desktopmcpserverslistscope) says which | Same as `allowedMcpServers` |
| `allowClaudeInChromeWithManagedMcp` | Lets the built-in Claude in Chrome server run alongside `managed-mcp.json` | Managed settings on the device only: an MDM profile, the HKLM registry, or `managed-settings.json`. Server-managed settings and user-writable sources have no effect | MDM, GPO, fleet management, or any process with administrator privileges |
| `allowAllClaudeAiMcps` | Loads the claude.ai connectors Claude Code fetches itself alongside `managed-mcp.json`. [A `managed-mcp.json` on the host that runs a cloud session still suppresses that session's connectors](#allow-claude-ai-connectors-alongside-the-managed-set) | Managed settings sources only; the setting has no effect elsewhere | Same as `allowedMcpServers` |

## Related resources

* [Decide what to enforce](https://code.claude.com/docs/en/admin-setup.md#decide-what-to-enforce): MCP restrictions alongside permission rules, sandboxing, and the other admin controls
* [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp.md): the full MCP reference, including transports, scopes, and authentication
* [Settings](https://code.claude.com/docs/en/settings.md): the settings hierarchy and how managed settings take precedence
* [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md): deliver `allowedMcpServers` and `deniedMcpServers` from the claude.ai admin console
* [Security](https://code.claude.com/docs/en/security.md): the threat model these controls defend against
* [Claude Enterprise Administrator Guide](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide): SSO, SCIM, seat management, and rollout playbook
