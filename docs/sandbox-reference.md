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

# Bash sandboxing reference

> Reference for Bash sandboxing: default access, what runs outside the sandbox, new hosts by permission mode, and sandbox settings files.

Bash sandboxing is a Claude Code feature in which your operating system limits where the shell commands Claude runs can write files and which network hosts they can reach. This page lists what sandboxed commands can reach, what runs outside the sandbox, and which requests your permission mode still decides. The [Bash sandboxing overview](https://code.claude.com/docs/en/sandboxing.md) explains how sandboxing works, and the [settings reference](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings) describes each setting.

## What sandboxed commands can reach

These sections list what a sandboxed command can write, read and connect to by default, and which permission settings change that access.

### Default access for sandboxed commands

The following table shows what a sandboxed command can reach before you change any sandbox settings:

| What the command touches | What it can reach by default |
| :- | :- |
| Writing files | Your [working directories](https://code.claude.com/docs/en/permissions.md#working-directories), a temporary folder at `$TMPDIR`, and [some other folders](https://code.claude.com/docs/en/settings-reference.md#sandbox-filesystem) |
| Reading files | Most files you can read on the computer running Claude Code, including credential files such as `~/.npmrc` and `~/.kube/config`. Some [common credential locations are hidden](#credentials-hidden-by-default) |
| Environment variables | Claude Code's environment, including secrets such as `GITHUB_TOKEN` if you exported them |
| Network | Hosts on your [allowed list](https://code.claude.com/docs/en/sandbox-setup.md#network-isolation), which starts empty |

A host is a website or server, named by its domain, such as `example.com`. For other hosts, [your permission mode decides](#hosts-outside-your-allowed-domains) whether you're asked, the command connects, or it's blocked.

[Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup.md#configure-sandboxing) shows how to allow other folders and hosts, or deny credentials.

### Credentials hidden by default

On macOS, Linux, and WSL2, the sandbox hides these credential locations from sandboxed commands by default. This includes sandboxed commands on [self-hosted runners](https://code.claude.com/docs/en/self-hosted-environments). Requires Claude Code v2.1.341 or later. [Some Claude Desktop sessions](#hidden-credentials-in-claude-desktop) leave these locations readable.

| Credentials | Hidden location |
| :- | :- |
| SSH | `~/.ssh` except `known_hosts`, `allowed_signers`, and up to 100 `*.pub` files |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json` and `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | Its sign-in token files |

> [!WARNING]
>
> The list applies only to sandboxed commands. Claude's Read tool, unsandboxed retries, and [other things that run outside the sandbox](#what-runs-outside-the-sandbox) can still read these locations. To block the Read tool, add a [deny rule](https://code.claude.com/docs/en/permissions.md) such as `Read(~/.aws/**)`.
>
> The list doesn't apply if you [disable filesystem isolation](https://code.claude.com/docs/en/settings-reference.md#sandbox-filesystem-disabled), or on Linux and WSL2 if you set [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars#what-the-subprocess-environment-scrub-removes). A location is also readable if you start Claude Code inside it or grant write access to it, such as with `filesystem.allowWrite` or `--add-dir`. On Linux and WSL2, a command can read a location that's created or replaced after the command started.

Credentials for npm, the GitHub CLI, Git over HTTPS, Docker, and Kubernetes stay readable, because everyday commands use them. Environment variables, the macOS Keychain, API keys saved in `~/.claude.json`, and credentials stored in other locations aren't covered. On WSL2, credentials in your Windows profile also aren't covered. To protect another file or an environment variable, [add your own entry](https://code.claude.com/docs/en/sandbox-setup.md#protect-credentials).

To let sandboxed commands read one location again, add its exact path to [`filesystem.allowRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread) in your user settings. To turn the whole list off, set [`sandbox.credentials.preset`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-preset) to `"none"` in the same file. If your organization [restricts `allowRead` to managed settings](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly), ask your administrator to make the change. A repository you trust can still read these locations through hooks, MCP servers, and anything else that [runs outside the sandbox](#what-runs-outside-the-sandbox).

### Hidden credentials in Claude Desktop

In some sessions in Claude Desktop's **Code** tab, sandboxed commands can read the [credential locations that are hidden by default](#credentials-hidden-by-default), even if you set [`sandbox.credentials.preset`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-preset) to `"standard"`.

Which Desktop sessions hide these locations can change, so configure each location you need hidden or readable even if your sandboxed commands already work. To choose what sandboxed commands can read in both Desktop and terminal sessions, edit `~/.claude/settings.json` on the machine that runs the session:

* **To hide a location**: add a `deny` entry to [`sandbox.credentials.files`](https://code.claude.com/docs/en/sandbox-setup#protect-credentials) for its path, such as `~/.aws` or `~/.claude/.credentials.json`
* **To let commands read a location that your session hides by default**: add its exact path to [`sandbox.filesystem.allowRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread). If your organization [restricts `allowRead` to managed settings](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly), ask your administrator to add the entry.

If you're an administrator, check [when Claude Code applies the policy Desktop passes to it](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy) before you add managed settings. Unless your [highest-priority managed source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) sets [`parentSettingsBehavior`](https://code.claude.com/docs/en/settings-reference#parentsettingsbehavior) to `"merge"`, Claude Code can drop that policy, which turns the sandbox off if only Desktop turned it on. On Windows, if you create a managed settings file, users also lose WSL sessions until you [allow them](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop).

### Block reads outside your working directories

Sandboxed commands can read files in your home folder by default. To limit those reads, set the [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) key to `true` in a [settings file](#settings-files-for-sandbox-settings). Requires Claude Code v2.1.257 or later.

The key limits what sandboxed commands can read in your home folder and in common mount points, such as `/mnt`. They can still read your [working directories](https://code.claude.com/docs/en/permissions.md#working-directories) and some files that Git and Claude Code need. Claude's file tools, such as Read and Grep, also refuse most reads outside your working directories. The settings reference lists [what stays readable and when the block skips sandboxed commands](https://code.claude.com/docs/en/settings-reference.md#sandboxed-commands-under-the-block).

### Configuration files that sandboxed writes can fail on

A sandboxed command's writes to some configuration files can fail, even inside your working directories. Such files include `.claude` settings files, `.mcp.json`, `.git/hooks`, `.git/config`, `.zshrc`, `.vscode`, `.idea`, and most of `~/.claude`. For example, `git config user.name "Your Name"` writes to `.git/config` and can fail. Edit these configuration files yourself, outside Claude Code.

To see more paths for your session, run `/sandbox` and check the **Writes denied** row on the **Config** tab.

### Permission rules that change sandbox access

Claude Code can apply the following [permission rules](https://code.claude.com/docs/en/permissions.md) from your [settings files](#settings-files-for-sandbox-settings) to sandboxed commands:

* **Domains**: `WebFetch(domain:host)` allow and deny rules. The **Yes, and don't ask again** option on a network prompt adds one of these allow rules.
* **Write paths**: `Edit(path)` allow and deny rules
* **Read paths**: `Read(path)` deny rules

For domains, use an exact host or `*.example.com`, because sandboxing ignores domain wildcards such as `example.*`. For wildcards in paths, check [where wildcards work in sandbox paths](https://code.claude.com/docs/en/settings-reference.md#where-wildcards-work-in-sandbox-paths).

### Sandbox network proxy

By default, the operating system blocks a sandboxed command's direct network connections, so the command connects through a sandbox network proxy on your computer. The proxy checks each host against your allowed and denied domains.

Most database drivers ignore the proxy's environment variables, such as `HTTPS_PROXY`, so they fail to connect, even to hosts you allow. [Troubleshoot Bash sandboxing](https://code.claude.com/docs/en/sandbox-troubleshooting.md#tools-that-ignore-the-proxy) shows how to run such programs.

> [!WARNING]
>
> The proxy checks hostnames, which can leave room for [domain fronting](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md#sandbox-runtime).

## What runs outside the sandbox

Sandboxing covers the shell commands Claude runs with the Bash, PowerShell, and Monitor tools, and the programs those commands start. Claude's file and web tools, such as Read, Edit, Write, WebFetch, and WebSearch, run outside the sandbox and follow your [permission rules](https://code.claude.com/docs/en/permissions.md). Apps that Claude controls through [computer use](https://code.claude.com/docs/en/computer-use.md) run unsandboxed too, and so do the git commands Claude Code runs for features such as [worktrees](https://code.claude.com/docs/en/worktrees.md).

Programs configured in Claude Code can run with the same access you have on your computer, for example:

* Command [hooks](https://code.claude.com/docs/en/hooks.md)
* Local [MCP servers](https://code.claude.com/docs/en/mcp.md)
* [Plugin](https://code.claude.com/docs/en/plugins/security.md#understand-what-a-plugin-can-do) LSP servers and monitors
* [Mods](https://code.claude.com/docs/en/plugins/mods/overview.md#what-a-mod-can-reach)
* Your [status line](https://code.claude.com/docs/en/statusline.md) command and [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) script

Shell commands can run unsandboxed too, for example:

* Commands you [exclude](https://code.claude.com/docs/en/sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands)
* Commands Claude [retries outside the sandbox](https://code.claude.com/docs/en/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)
* Commands you type [after `!` at the Claude Code prompt](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix)
* Commands Claude runs when [sandboxing fails to start](https://code.claude.com/docs/en/sandbox-setup.md#require-a-working-sandbox)

To limit tools and commands that run outside the sandbox, run Claude Code (local mode) in a [container or virtual machine](https://code.claude.com/docs/en/sandbox-environments.md) with a network allowlist.

### Git data written inside the sandbox

A sandboxed command can write to parts of your repository's `.git` folder. If it plants malicious files there, git may write files or run programs outside the sandbox the next time you, Claude Code, or CI runs git.

To lower this risk, use [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) with the [regular permissions](https://code.claude.com/docs/en/sandbox-setup.md#sandbox-modes) sandbox mode, or [block writes](https://code.claude.com/docs/en/settings-reference.md#sandbox-filesystem-denywrite) to the `.git` folder. In a linked worktree, block the main repository's `.git` folder. If you block writes, git commands that write, such as `git commit`, fail inside the sandbox.

## Approvals while sandboxing is on

These sections list requests your [permission mode](https://code.claude.com/docs/en/permission-modes.md) still decides, and the commands [auto-allow](https://code.claude.com/docs/en/sandbox-setup.md#auto-allow-mode) can still ask about.

### New hosts and unsandboxed commands by permission mode

While sandboxing is on, your permission mode still decides when a command tries to connect to a host you haven't allowed. Your permission mode also decides when Claude asks to run a command unsandboxed, such as after a failure. A denied domain, the `strictAllowlist` setting, or the managed `allowManagedDomainsOnly` setting can [refuse a host](https://code.claude.com/docs/en/sandbox-troubleshooting.md#connection-blocked-by-network-allowlist) before your permission mode sees it.

This table shows what each permission mode does with both requests, in both [sandbox modes](https://code.claude.com/docs/en/sandbox-setup.md#sandbox-modes) and even with an empty list of allowed domains:

| Permission mode | Host you haven't allowed | Unsandboxed command needing approval |
| :- | :- | :- |
| Manual, `acceptEdits` | You're asked | You're asked |
| `auto` | Claude can name the host in the command's `allowed_domains` parameter for the [classifier](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions) to review with the command. Hosts Claude didn't name can be blocked | The classifier decides, apart from [actions no mode auto-approves](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves) |
| `plan` | The command can connect if `bypassPermissions` mode is available. Otherwise, you're asked | See [how plan mode handles commands](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode) |
| `dontAsk` | Blocked | Denied |
| `bypassPermissions` | The command connects with no prompt | The command can run with no prompt, apart from [actions no mode auto-approves](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves) |

Some unsandboxed commands can skip approval, for example:

* Unsandboxed retries and [excluded commands](https://code.claude.com/docs/en/sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands) that match an allow rule such as `Bash(curl *)`
* Read-only excluded commands
* Excluded filesystem commands, such as `mkdir` and `touch`, in `acceptEdits` mode

### Commands auto-allow can still ask about

With [auto-allow](https://code.claude.com/docs/en/sandbox-setup.md#auto-allow-mode) on, Claude Code approves most sandboxed Bash commands with no prompt. Claude Code can still ask about or block sandboxed commands, for example:

* Commands that match a [Bash deny rule](https://code.claude.com/docs/en/permissions.md#bash-rule-limits), or an [ask rule](https://code.claude.com/docs/en/permissions.md#how-permissions-interact-with-sandboxing) such as `Bash(git push *)`
* Some commands that name a path under a [`Read` or `Edit` deny rule](https://code.claude.com/docs/en/permissions#read-and-edit), even one in the [`allowRead` list](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread). Requires Claude Code v2.1.345 or later
* A top-level `rm` or `rmdir` command on a recognized [critical path](https://code.claude.com/docs/en/permission-modes.md#which-paths-are-critical)
* PowerShell commands and some Monitor commands
* Commands in [plan mode](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode) or [auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)
* Commands that set a variable first, such as `FOO=bar npm test`

## Settings files for sandbox settings

Add sandbox settings to one of these files. The file decides whether a setting applies across your projects or to one.

* **`~/.claude/settings.json`**: applies across projects.
* **`.claude/settings.local.json`**: applies to one project. Claude Code [can ignore entries in this file](https://code.claude.com/docs/en/sandbox-admin-config.md#repository-settings-under-an-admin-required-sandbox), such as when managed settings set `allowManagedDomainsOnly` to `true` or `allowUnsandboxedCommands` to `false`. [Background sessions](https://code.claude.com/docs/en/agent-view.md#settings-and-provider) read settings from the folder they run in.

## Related resources

These pages explain Bash sandboxing, its setup, and its errors.

* [Bash sandboxing overview](https://code.claude.com/docs/en/sandboxing.md): what sandboxing is and how it works with permissions
* [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup.md): turn sandboxing on and allow folders, hosts, and programs
* [Troubleshoot Bash sandboxing](https://code.claude.com/docs/en/sandbox-troubleshooting.md): fixes for specific error messages
