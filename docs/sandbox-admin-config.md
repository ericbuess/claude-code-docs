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

# Require Bash sandboxing for your organization

> Require Bash sandboxing with managed settings, limit which settings developers can change, and test your policy.

You can require [Bash sandboxing](https://code.claude.com/docs/en/sandboxing.md) on your organization's computers through [managed settings](https://code.claude.com/docs/en/managed-settings.md). Bash sandboxing has the operating system limit where Claude's shell commands can write and which websites and servers they can reach. For one computer, see [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup.md).

Under the [example policy](#enforce-sandboxing-with-managed-settings), Claude Code exits at startup on native Windows, and on Linux or WSL2 when the `bubblewrap` or `socat` package is missing. [Prepare your computers](#prepare-computers-for-sandboxing) before you deploy the policy.

## Prepare computers for sandboxing

Bash sandboxing runs on macOS with nothing to install. Linux and WSL2 computers need two packages, and Windows computers need a rollout choice.

### Prepare Linux and WSL2 computers

On Linux and WSL2, [install the `bubblewrap` and `socat` packages](https://code.claude.com/docs/en/sandbox-setup#set-up-linux-and-wsl2) that Bash sandboxing needs. If your policy sets the `sandbox.enabled` and [`sandbox.failIfUnavailable`](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) keys to `true`, Claude Code [exits at startup](https://code.claude.com/docs/en/sandbox-troubleshooting.md#sandbox-required-but-unavailable) on a computer that's missing either package. On Ubuntu, check whether you need an [AppArmor profile for bubblewrap](https://code.claude.com/docs/en/sandbox-troubleshooting.md#apparmor-restriction-stops-bubblewrap).

If you deploy your policy on Windows, set the [`wslInheritsWindowsSettings`](https://code.claude.com/docs/en/settings-reference#wslinheritswindowssettings) key to `true` so that Claude Code in WSL2 reads that policy. Set the key in the HKLM registry or the Windows managed settings file.

### Choose a rollout option for Windows computers

On Windows, Bash sandboxing runs only in WSL2. If your policy sets the `sandbox.enabled` and `sandbox.failIfUnavailable` keys to `true`, Claude Code exits at startup on native Windows. Before you deploy the policy, handle Windows computers in one of the following ways:

* **Move developers to WSL2**: have them [install Claude Code in WSL2](https://code.claude.com/docs/en/setup.md#install-in-wsl), then [prepare their WSL2 setup](#prepare-linux-and-windows-machines). If you use [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), pick this option, because those settings reach native Windows computers too.
* **Skip Windows computers**: deliver the policy through MDM or a `managed-settings.json` file to macOS and Linux computers only

If you change the `failIfUnavailable` key to `false` or remove it, Claude Code starts on native Windows but can't sandbox commands:

* **Bash tool**: commands run unsandboxed
* **PowerShell tool**: if you also set the [`sandbox.allowUnsandboxedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-allowunsandboxedcommands) key to `false`, commands don't run, except for some [excluded commands](https://code.claude.com/docs/en/sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands). On most computers without [Git for Windows](https://code.claude.com/docs/en/setup.md#install-on-native-windows), PowerShell is Claude's only shell.

## Deploy a Bash sandboxing policy

To require Bash sandboxing, [deliver a policy as managed settings](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms). Start with [one test computer per platform](#test-your-policy-on-one-machine-per-platform).

> [!WARNING]
>
> Some tools and commands [run unsandboxed](#plan-for-what-runs-outside-the-sandbox) under your policy, and developers can exclude more commands with the [`excludedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-excludedcommands) key. Bash sandboxing [isn't a security boundary](https://code.claude.com/docs/en/sandboxing.md).

This example policy requires Bash sandboxing, sets a managed list of allowed hosts, and denies two credential paths and one environment variable. Replace the hosts and credential entries with your own.

```json managed-settings.json theme={null}
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "autoAllowBashIfSandboxed": false,
    "enableWeakerNestedSandbox": false,
    "enableWeakerNetworkIsolation": false,
    "allowAppleEvents": false,
    "allowNestedUserNamespaces": false,
    "allowNewRepositories": false,
    "filesystem": { "disabled": false },
    "network": {
      "allowManagedDomainsOnly": true,
      "allowedDomains": ["git.example.com", "packages.example.com"],
      "allowAllUnixSockets": false,
      "allowLocalBinding": false
    },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```

The following table shows what each key in the example policy does once you deploy it:

| Key | Result |
| - | - |
| [`enabled`](https://code.claude.com/docs/en/settings-reference#sandbox-enabled) | Claude Code turns on Bash sandboxing and uses the managed value over any value a developer sets |
| `failIfUnavailable` | Claude Code exits when sandboxing fails its startup check, such as with a missing package, and [refuses sandboxed commands](https://code.claude.com/docs/en/sandbox-troubleshooting.md#commands-refused-with-sandbox-is-required) if sandboxing fails later in the session. After a later failure, excluded commands and commands a developer types [after `!`](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix) can run. |
| [`allowUnsandboxedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-allowunsandboxedcommands) | Claude Code ignores Claude's requests to [run a command unsandboxed](https://code.claude.com/docs/en/sandbox-setup.md#the-unsandboxed-retry-escape-hatch) |
| [`autoAllowBashIfSandboxed`](https://code.claude.com/docs/en/settings-reference#sandbox-autoallowbashifsandboxed) | Sandboxed commands follow permission rules and the permission mode. Set the key to `true` to turn on [auto-allow](https://code.claude.com/docs/en/sandbox-setup.md#auto-allow-mode), which approves most sandboxed Bash commands with no prompt. |
| [`network.allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly), [`network.allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains) | The [sandbox network proxy](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy) refuses hosts you haven't allowed in managed settings, including [hosts Claude names for a command in auto mode](https://code.claude.com/docs/en/sandbox-reference.md#per-command-allowed-domains-in-auto-mode) |
| [`credentials`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials) | The sandbox blocks reads of the listed paths, and Claude Code removes the listed variables from the environment it starts sandboxed commands with. If you deny `~/.ssh`, [git over SSH can fail](https://code.claude.com/docs/en/sandbox-troubleshooting.md#git-over-ssh-fails) in sandboxed commands. |
| The other keys set to `false` | [Settings that loosen sandboxing](#keep-developers-from-widening-the-policy) stay off |

If you remove the `failIfUnavailable` key from the example, Claude Code runs Bash commands unsandboxed when sandboxing fails its startup check.

Keep the `allowedDomains` list to the hosts your developers need, because sandboxed commands can send data to any allowed host. The sandbox network proxy filters by hostname, which can leave room for [domain fronting](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md#sandbox-runtime).

### Keep iOS Simulator tools on in the desktop app

The [example policy](#enforce-sandboxing-with-managed-settings) can also turn off Claude's iOS Simulator tools on Claude Desktop v5.1231.0 or later, depending on [where you deploy it](https://code.claude.com/docs/en/desktop-ios-simulator.md#keep-simulator-tools-on-with-a-required-sandbox). If your developers need the tools, set [`allowMobileSimulatorToolsOutsideSandbox`](https://code.claude.com/docs/en/desktop-ios-simulator#keep-simulator-tools-on-with-a-required-sandbox) to `true`. Builds and apps that Claude starts with these tools run outside the sandbox.

### Send sandboxed traffic through a corporate proxy

If your network uses a corporate proxy, set the `HTTPS_PROXY` or `HTTP_PROXY` [environment variable](https://code.claude.com/docs/en/network-config.md#proxy-configuration) to an `http://` or `https://` URL. The [sandbox network proxy](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy) then checks each host against your allowed and denied domains, and sends allowed traffic on through your corporate proxy.

### Test your sandboxing policy on one computer per platform

Test your policy with the programs your teams use, including programs that write to the macOS Keychain.

**1. Confirm your policy loaded**

Run `/status` at the Claude Code prompt. The `Setting sources` line lists [`Enterprise managed settings`](https://code.claude.com/docs/en/managed-settings#read-the-source-in-/status).

**2. Confirm a write outside the project fails**

In a terminal, open a project folder other than your home folder and run `claude --permission-mode manual`. Ask Claude to run `touch ~/sandbox-probe`, and approve the command. The command [fails](https://code.claude.com/docs/en/sandbox-setup.md#confirm-commands-run-inside-the-sandbox) with `Read-only file system` on Linux and WSL2, or `Operation not permitted` on macOS.

When a program your teams use fails under the policy, find the setting for its error in [Troubleshoot Bash sandboxing](https://code.claude.com/docs/en/sandbox-troubleshooting.md). Then add that setting to your managed settings.

## Limit what developers and repositories can change

Developers can loosen Bash sandboxing through their user settings, and repositories through their `.claude` settings files. These sections show which settings you can lock.

### Limit which sandbox settings developers can change

Developers can loosen Bash sandboxing in `~/.claude/settings.json` or with the `--settings` flag.

This table lists settings you can lock against developer changes, with keys named by their path in the `sandbox` object:

| Setting | How to lock it in managed settings |
| - | - |
| `network.allowedDomains`, `WebFetch(domain:...)` allow rules, [`network.httpProxyPort`](https://code.claude.com/docs/en/settings-reference#sandbox-network-httpproxyport), [`network.socksProxyPort`](https://code.claude.com/docs/en/settings-reference#sandbox-network-socksproxyport) | Set `network.allowManagedDomainsOnly` to `true`. Otherwise, traffic a developer sends through their own proxy port skips your managed allowed and denied domains. |
| [`filesystem.allowRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread) | Set [`filesystem.allowManagedReadPathsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly) to `true` |
| [`credentials.preset`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-preset) | Set the key to `"standard"`. Requires Claude Code v2.1.341 or later. Developers can still open a location that's [hidden by default](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default), such as with a `filesystem.allowRead` entry. [Some Claude Desktop sessions](https://code.claude.com/docs/en/sandbox-reference.md#hidden-credentials-in-claude-desktop) ignore the key, so add managed `deny` entries for the locations to hide there. |
| [`filesystem.disabled`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-disabled), [`enableWeakerNestedSandbox`](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernestedsandbox), [`enableWeakerNetworkIsolation`](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernetworkisolation), [`allowAppleEvents`](https://code.claude.com/docs/en/settings-reference#sandbox-allowappleevents), [`allowNestedUserNamespaces`](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces), [`allowNewRepositories`](https://code.claude.com/docs/en/settings-reference#sandbox-allownewrepositories), [`network.allowAllUnixSockets`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowallunixsockets), [`network.allowLocalBinding`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding) | Set each key to `false` |

Developers can add entries to the following keys, on top of your managed entries:

* `excludedCommands`
* [`filesystem.allowWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowwrite)
* [`filesystem.ask`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask)
* [`network.allowUnixSockets`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowunixsockets)
* [`network.allowMachLookup`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmachlookup)
* [`ignoreViolations`](https://code.claude.com/docs/en/settings-reference#sandbox-ignoreviolations)

Developers can also add paths that sandboxed commands can write to with [`Edit` allow rules](https://code.claude.com/docs/en/sandbox-reference#permission-rules), the `permissions.additionalDirectories` setting, and the `--add-dir` flag.

### Limit how a repository can loosen Bash sandboxing

A repository's `.claude/settings.json` and `.claude/settings.local.json` files can contain entries that loosen Bash sandboxing. You can have Claude Code ignore some of those entries. Requires Claude Code v2.1.285 or later.

In managed settings, set the `sandbox.enabled` key to `true` and make either of the following changes:

* Set the `sandbox.network.allowManagedDomainsOnly` key to `true`
* Set the `sandbox.allowUnsandboxedCommands` key to `false`. You can also set `allowUnsandboxedCommands` to `false` with the `--settings` flag, unless managed settings set it to `true`.

The [example policy](#enforce-sandboxing-with-managed-settings) makes both changes.

After either change, Claude Code ignores these repository entries for sandboxed commands:

| Repository setting | Entries Claude Code ignores |
| - | - |
| `excludedCommands`, `ignoreViolations`, `allowedDomains`, `allowUnixSockets`, `allowMachLookup` | List entries |
| `httpProxyPort`, `socksProxyPort` | Port values |
| `allowWrite`, `Edit` allow rules, `additionalDirectories` | Write paths |
| `WebFetch` allow rules | Hosts |
| `enableWeakerNestedSandbox`, `enableWeakerNetworkIsolation`, `allowAllUnixSockets`, `allowLocalBinding` | A `true` value |
| `enabled`, `failIfUnavailable` | A `false` value, when that key is `true` in user settings |
| `allowRead` | Network paths, paths with a wildcard other than a trailing `/**`, and paths at or under a path denied in managed settings, `--settings`, or user settings |

If a repository needs one of these entries, move the entry to managed settings. Developers might see no notice when Claude Code ignores a repository entry.

Claude Code still applies a repository's deny entries and its `autoAllowBashIfSandboxed` value. To control auto-allow, set the `autoAllowBashIfSandboxed` key in your policy.

## Plan for tools and commands that run unsandboxed

Some tools and programs run outside the file, host, and credential limits in your sandboxing policy. The following list shows the separate control for each:

* **Claude's file and web tools**: add [permission rules](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules), such as [`Read` deny rules](https://code.claude.com/docs/en/permissions#read-and-edit)
* **Command hooks**: see the [`allowManagedHooksOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedhooksonly) key
* **Local MCP servers**: see [managed MCP](https://code.claude.com/docs/en/managed-mcp.md)
* **Other processes**: see [tools and commands that run unsandboxed](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox)

Some shell commands and sessions can also run outside your policy's limits:

* **Excluded commands**: commands matching an `excludedCommands` entry from you or [a developer](#keep-developers-from-widening-the-policy) can run unsandboxed and reach the same files, credentials, and hosts as the developer
* **Typed commands**: commands a developer types [after `!`](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix) run unsandboxed in most sessions
* **Anthropic-hosted sessions**: a session in an Anthropic-hosted environment [can start](https://code.claude.com/docs/en/settings-reference.md#sandbox-failifunavailable) with sandboxing dependencies missing, and then runs without your `sandbox` rules

## Next steps

These pages explain how to fix sandboxing errors, what sandboxed commands can reach, and what each sandbox setting does:

* [Fix Bash sandboxing errors](https://code.claude.com/docs/en/sandbox-troubleshooting.md)
* [Look up what sandboxed commands can reach](https://code.claude.com/docs/en/sandbox-reference.md)
* [Look up sandbox settings](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings)
