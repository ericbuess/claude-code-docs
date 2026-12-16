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

# Troubleshoot Bash sandboxing

> Fix sandboxed commands that fail in Claude Code, including blocked hosts, git errors, and Bash sandboxing startup errors.

With [Bash sandboxing](https://code.claude.com/docs/en/sandboxing.md) on, Claude's shell commands run in a sandbox, which limits where they can write and which websites or servers, called hosts, they can reach.

> [!WARNING]
>
> Commands matching a pattern in the [`sandbox.excludedCommands` setting](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands) can run unsandboxed, with the same access to files and hosts that you have, so keep patterns narrow.

## Find your error

To read a failed command's error, press `Ctrl+O` to open the [transcript viewer](https://code.claude.com/docs/en/interactive-mode.md#transcript-viewer).

The following table links each error or symptom to its fix:

| What you see | Fix |
| :- | :- |
| `CONNECT tunnel failed, response 403`, `Connection blocked by network allowlist`, or a reason from the sandbox network proxy, such as `host is on the deny list` | [Allow the host](#connection-blocked-by-network-allowlist) |
| A sandboxed Git command fails over SSH, or `Permission denied (publickey)` | [Check SSH access](#git-over-ssh-fails) |
| `Network is unreachable`, `Could not resolve host`, or `Operation not permitted` from `ssh`, `dig`, or a database client | [Run the program unsandboxed](#tools-that-ignore-the-proxy) |
| A sandboxed command can't reach a server on localhost | [Fix localhost access](#a-command-fails-to-reach-a-server-on-localhost) |
| `resolved to a loopback address` | [Add the IP address](#hostnames-that-resolve-to-local-addresses) |
| `gh`, `gcloud`, or `terraform` fails TLS verification on macOS | [Run the program unsandboxed](#go-based-clis-fail-tls-verification-on-macos) |
| `aws`, `gcloud`, `az`, or `vault` reports missing credentials, or `No private key found` | [Open the credentials the command needs](#a-command-says-you-arent-logged-in) |
| `gpg: signing failed: No secret key` | [Commit outside the sandbox](#gpg-no-secret-key) |
| `jest` hangs or fails | `watchman` is incompatible with the sandbox. Run `jest --no-watchman` instead. |
| `docker` commands fail | [Run `docker` unsandboxed](#docker-commands-fail) |
| `No usable sandbox!`, `cannot clone: Operation not permitted`, or `unshare: unshare failed: Operation not permitted` | [Fix user namespace errors](#chromium-or-rootless-podman-fails-inside-the-sandbox-on-linux) |
| `Read-only file system`, `Device or resource busy`, or `Operation not permitted` when writing a file | [Fix the write path](#read-only-file-system) |
| `Sandboxed commands can't write through your symlinked home folder` | [Add real paths](#symlinked-home-directory) |
| `unable to unlink old` | [Finish outside Claude Code](#a-git-command-fails-with-unable-to-unlink-old) |
| `could not lock config file .git/config` | [Run the command outside Claude Code](#could-not-lock-config-file) |
| `Unable to create '…/index.lock'` | [Restart at the repository root](#git-index-lock) |
| Empty read-only files appear in your project | [Remove leftover files](#empty-read-only-files) |
| `HEAD`, `objects`, or `refs` renamed or deleted after a sandboxed command ends | [Recreate or rename the entry](#a-folder-named-objects-or-refs-disappears-after-a-command) |
| `/sandbox` shows only the **Dependencies** tab, or `/status` lists `Sandbox not running` | [Fix the reason, then restart](#commands-run-unsandboxed) |
| `Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here`, `setting up uid map: Permission denied`, or `loopback: Failed RTM_NEWADDR: Operation not permitted` | [Fix the AppArmor restriction](#apparmor-restriction-stops-bubblewrap) |
| `Can't mount proc on /newroot/proc` | [See the nested sandbox setting](#bubblewrap-fails-to-start-inside-a-container) |
| `sandbox required but unavailable` | [Fix the reason, or use WSL2](#sandbox-required-but-unavailable) |
| `Sandbox is required` | [Fix the reason, then restart](#commands-refused-with-sandbox-is-required) |
| `Sandboxing is disabled for the rest of this session` | [Restart Claude Code](#sandbox-is-enabled-but-failed-to-initialize) |
| `Sandbox settings can't be changed here` or `Sandbox settings are overridden by a higher-priority configuration` | [Find where the keys are set](#sandbox-settings-overridden) |
| `Sandboxing needs WSL2` or `Sandboxing requires WSL2` | [Move to WSL2](#sandboxing-needs-wsl2) |
| `Sandbox settings not changed` | [Fix the JSON or folder](#sandbox-settings-not-changed) |

> [!NOTE]
>
> If your organization [requires Bash sandboxing](https://code.claude.com/docs/en/sandbox-admin-config.md#repository-settings-under-an-admin-required-sandbox), save your fixes from this page in `~/.claude/settings.json`. When Bash sandboxing is required, Claude Code can ignore changes saved in a project's `.claude` settings files.
>
> An admin, who edits managed settings, needs to change any setting that [managed settings lock](https://code.claude.com/docs/en/sandbox-admin-config.md#keep-developers-from-widening-the-policy).

## Network errors in sandboxed commands

When a sandboxed command can't connect to a host, check whether you [allowed the host](https://code.claude.com/docs/en/sandbox-setup.md#network-isolation) and whether the program that the command runs uses the [sandbox network proxy](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy).

### `response 403` or `Connection blocked by network allowlist`

A sandboxed command's request fails with `CONNECT tunnel failed, response 403`.

**What to do:**

1. [Add the host](https://code.claude.com/docs/en/sandbox-setup.md#network-isolation) to the [`sandbox.network.allowedDomains` list](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains).
2. If the request still fails, ask Claude why the [sandbox network proxy](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy) refused the host.

This table shows fixes for reasons the proxy can give:

| Reason | Fix |
| :- | :- |
| `host is on the deny list` | Remove the host from the [`sandbox.network.deniedDomains` list](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains) or remove the `WebFetch(domain:...)` deny rule for the host |
| `not in this command's allowed_domains` | In the auto permission mode, ask Claude to [rerun the command with the host in the command's `allowed_domains` parameter](https://code.claude.com/docs/en/sandbox-reference#per-command-allowed-domains-in-auto-mode) |
| `only managed settings can add it` | An admin needs to add the host to managed settings |
| `For AWS STS and IAM the sandbox signs only GetCallerIdentity, because other calls can return credentials it cannot mask` | To allow [other STS and IAM calls](https://code.claude.com/docs/en/settings-reference.md#sandbox-credentials-awspairs), add the STS or IAM host named in the message to the `injectHosts` list on the access key ID's [`sandbox.credentials.envVars` entry](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-envvars). The list replaces the default of every allowed host, so include the other hosts the access key needs, such as `*.amazonaws.com`. If managed settings mask the access key ID, an admin needs to add the host |

### Sandboxed Git commands fail over SSH

**What to do:** make the following checks:

* **Git host**: add the host to the [`sandbox.network.allowedDomains` list](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains) with no port. An entry such as `github.com:443` excludes port 22. If your Bitbucket Cloud remote uses `ssh.bitbucket.org`, add that host too, because an entry for `bitbucket.org` doesn't cover it.
* **Corporate proxy**: confirm that your corporate proxy permits port 22.
* **SSH key**: Claude Code v2.1.341 and later hide most of the `~/.ssh` folder by default, so add your key file and any `~/.ssh/config` file to the [`sandbox.filesystem.allowRead` list](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread) in `~/.claude/settings.json`. Any sandboxed command can then read that key. Then check your [`sandbox.credentials`](https://code.claude.com/docs/en/sandbox-setup#protect-credentials) and [`sandbox.filesystem.denyRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denyread) entries to confirm that your SSH key file is readable.
* **SSH agent**: use a key file, because the SSH agent's socket is blocked by default.

If Git still fails after these checks, remove those `allowRead` entries and use one of these fixes:

* **HTTPS remote**: switch to an HTTPS remote in a terminal outside Claude Code.
* **Unsandboxed Git commands**: add `git fetch *`, `git pull *`, and `git push *` to the [`sandbox.excludedCommands` list](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands). Excluded Git commands can reach any host. Have Claude omit `cd` and `git -C` from these commands, because either one can keep them sandboxed.

### A database client, `ssh`, or `dig` can't reach an allowed host

Programs such as plain `ssh`, `dig`, and most database drivers ignore the [sandbox network proxy](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy). Connections from these programs to allowed hosts fail with errors such as `Network is unreachable`, `Could not resolve host`, or `Operation not permitted`.

**What to do:** add a pattern that matches the command to the [`sandbox.excludedCommands` list](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands).

### A sandboxed command can't reach a server on localhost

**What to do:** macOS has one fix, and Linux and WSL2 have another:

* **macOS**: set the [`sandbox.network.allowLocalBinding` setting](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding) to `true`. This setting opens every localhost port to sandboxed commands.
* **Linux and WSL2**: add a pattern for the command to the [`sandbox.excludedCommands` list](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands). Each sandboxed command gets a localhost separate from your computer's.

### `resolved to a loopback address`

The [sandbox network proxy](https://code.claude.com/docs/en/sandbox-reference.md#sandbox-network-proxy) refused an allowed hostname that points to your own computer.

**What to do:** add the hostname's IP address and port beside the hostname in the [`sandbox.network.allowedDomains` list](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains), such as `["myapp.test:3000", "127.0.0.1:3000"]`.

## Programs that fail in sandboxed commands

Some programs, such as `gh`, `docker`, and Chromium, need access that Bash sandboxing blocks by default.

### `gh`, `gcloud`, or `terraform` fails TLS verification on macOS

On macOS, programs such as `gh`, `gcloud`, and `terraform` can fail TLS verification. By default, Bash sandboxing blocks access to the macOS service that verifies TLS certificates.

**What to do:** add a pattern such as `gh *` to the [`sandbox.excludedCommands` list](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands), so the program runs unsandboxed. If you use a custom TLS proxy and certificate authority, see the [`sandbox.enableWeakerNetworkIsolation` setting](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernetworkisolation). That setting can let data leave through that service.

### A command says you aren't logged in

Commands such as `aws`, `gcloud`, `az`, and `vault` can report missing credentials inside the sandbox while you're logged in. The sandbox [hides their saved credentials by default](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default), so logging in again doesn't help. On macOS, `gcloud` can fail with `gcloud failed to load` for the same reason.

**What to do:** for commands such as `aws` and `vault`, add [the tool's location](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default) to [`filesystem.allowRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread) in your user settings, which lets any sandboxed command read it. If your organization [restricts `allowRead` to managed settings](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly), ask your administrator.

These cases need an extra step or a different one:

* **`gcloud` and `az`**: add the commands you need, such as `gcloud projects list` or `az account show`, to [`excludedCommands`](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands), which runs them with your full access. Don't allow writes to `~/.config/gcloud` or `~/.azure`, because a sandboxed command could leave code there that the tool later runs outside the sandbox.
* **AWS profiles that assume a role or use SSO**: also create `~/.aws/cli/cache` and add it to [`filesystem.allowWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowwrite). For SSO, add `~/.aws/sso/cache` too. Any sandboxed command can then replace the cached credentials, or leave a symlink there that later makes `aws` write a file outside the sandbox.
* **Commits signed with an SSH key file**: these fail with the message `No private key found`. Add the private key file to `filesystem.allowRead`.

You can also add a command to [`excludedCommands`](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands) to run it outside the sandbox. An `aws` command with `--profile` or an `AWS_PROFILE=` prefix stays sandboxed under an `aws *` pattern, so use `allowRead` and `allowWrite` for it.

> [!WARNING]
>
> On Linux and WSL2, a file that a sandboxed command writes into a [hidden folder](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default) can be discarded without an error. Run login commands outside the sandbox. If a Git repository tracks files in that folder, sandboxed `git` shows them as deleted, and `git commit -a` commits the deletion.

### A GPG-signed commit fails with `No secret key`

GPG-signed commits can fail with `gpg: signing failed: No secret key` because `~/.gnupg` is [hidden by default](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default).

**What to do:** make the commit outside the sandbox: run `git commit` in your own terminal, or approve an [unsandboxed retry](https://code.claude.com/docs/en/sandbox-setup.md#the-unsandboxed-retry-escape-hatch) if Claude offers one.

### `docker` commands fail

**What to do:** add a pattern that matches only the `docker` commands you need, such as `docker compose *`, to the [`sandbox.excludedCommands` list](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands), so they run unsandboxed. Have Claude omit `cd` from these commands, because `cd` [can keep the command sandboxed](https://code.claude.com/docs/en/settings-reference.md#sandbox-excludedcommands).

### Chromium or rootless Podman fails on Linux

On Linux and WSL2, programs that create user namespaces, such as Chromium and rootless Podman, can fail in a sandboxed command.

**What to do:** each of these errors has a different fix:

| Error | Fix |
| :- | :- |
| Chromium: `No usable sandbox!` | Pass the `--no-sandbox` flag, which turns off Chromium's sandbox for web content |
| Podman: `cannot clone: Operation not permitted` | Add a pattern that matches only the Podman commands you need, such as `podman build *`, to the [`sandbox.excludedCommands` list](https://code.claude.com/docs/en/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands) |
| `unshare: unshare failed: Operation not permitted` | See the [`sandbox.allowNestedUserNamespaces` setting](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces). That setting can let code escape the sandbox |

## Git and file errors in sandboxed commands

With Bash sandboxing on, a sandboxed command can fail when it writes outside the [writable folders](https://code.claude.com/docs/en/sandbox-reference.md#filesystem-isolation), or to a [protected path](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths) such as `.git/config`.

### `Read-only file system`, `Device or resource busy`, or `Operation not permitted` when writing a file

**What to do:** find the path that the command tried to write to. These fixes cover a hidden credential folder, another folder outside the writable folders, and a protected path:

* **A [hidden credential folder](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default), such as `~/.aws`**: run the command outside Claude Code.
* **Another folder outside the writable folders**: add the folder to the [`sandbox.filesystem.allowWrite` list](https://code.claude.com/docs/en/sandbox-setup#allow-writes-to-another-folder). On Linux and WSL2, make sure the folder exists.
* **A [protected path](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths)**: edit that file outside Claude Code.

### Writes to an allowed path fail when your home directory is behind a symlink

If the path to your home directory goes through a symlink, sandboxed commands can't write to `~/` paths that you allow with [`allowWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowwrite), [`permissions.additionalDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-additionaldirectories), or an [`Edit` rule](https://code.claude.com/docs/en/permissions#read-and-edit). On Claude Code v2.1.341 or later, the CLI warns `Sandboxed commands can't write through your symlinked home folder`. To list the affected paths, run `/status` in a CLI session.

To allow the writes, keep your `~/` allow and deny entries and add their real paths. If an administrator manages your sandbox settings, ask them to follow these steps. Update the deny entries before the allowed paths:

1. In your shell, run `cd ~ && /bin/pwd -P` to find your home directory's real path, such as `/data/you`.
2. For each deny entry that matches, contains, or is inside an allowed path, add that entry's real path beside it. Otherwise the sandbox may not enforce the entry. Check [`denyRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denyread), [`denyWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denywrite), [`credentials.files`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-files), and the `Read` and `Edit` deny rules in each [settings file](https://code.claude.com/docs/en/settings.md). In a permission rule, start the real path with `//`, as in `Read(//data/you/work/secrets/**)`.
3. Add the real path of each allowed `~/` path. For example, add `/data/you/work` beside `~/work` in `allowWrite`, or `Edit(//data/you/work/**)` beside `Edit(~/work/**)`. Do the same for [`allowRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread) entries inside those paths.

### `unable to unlink old`

During a merge or checkout, Bash sandboxing blocked Git from replacing a file, such as a file at a [protected path](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths). Git can print `unable to unlink old`, switch branches, and leave the blocked file unchanged.

**What to do:** open a terminal outside Claude Code and follow these steps:

1. Check `git status` for partially updated files.
2. Check `git stash list` for stashed changes.
3. Finish the merge or checkout in the same terminal.

### `could not lock config file .git/config`

Git commands such as `git config` and `git remote add` write to `.git/config`, which is a [protected path](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths).

**What to do:** run these Git commands in a terminal outside Claude Code.

### `Unable to create '…/index.lock'`

If you started Claude Code in a subfolder of a Git repository, the repository's `.git` folder can be outside the writable folders.

**What to do:** restart Claude Code at the root of the repository or worktree.

### Empty read-only files appear in your project

On Linux and WSL2, while a sandboxed command runs, you can see 0-byte read-only placeholder files at denied paths where no file existed yet, such as a [protected path](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths).

A placeholder can stay behind, such as when you [move the session to the background](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background) while a sandboxed background command is still running. Until you delete a leftover placeholder, creating a file or folder with the same name can fail, even in a later session.

**What to do:** if placeholder files remain after the command ends, follow these steps:

1. Run `claude doctor` in the folder where the session started.
2. Follow the [steps to remove these sandbox mask files](https://code.claude.com/docs/en/errors.md#stale-sandbox-mask-files-left-by-a-killed-session).

### `HEAD`, `objects`, or `refs` renamed or deleted after a sandboxed command ends

After a sandboxed command ends, Claude Code can rename or delete a new `HEAD`, `objects`, or `refs` entry, including one you created. These entries can make a folder look like a bare git repository.

**What to do:** these fixes cover each kind of entry:

* **File, link, or empty folder**: close Claude Code sessions in the folder that held the entry, then recreate the deleted entry. Use the same fix for a new `.git` file or empty `.git` folder, which Claude Code can also delete.
* **`objects` or `refs` folder with contents**: the folder can be renamed to `<name>.claude-sandbox-quarantine-<hex>`, contents intact. Close Claude Code sessions in the parent folder, move the `HEAD` file or symlink out of the parent folder, and rename the quarantined folder to `<name>`.

To keep a new `objects` or `refs` folder, start Claude Code sessions with no `HEAD` file or symlink beside the folder, and leave something in the folder.

## Bash sandboxing startup and mid-session errors

Bash sandboxing can fail when Claude Code starts, or stop working later in a session. On Linux and WSL2, [install the `bubblewrap` and `socat` packages](https://code.claude.com/docs/en/sandbox-setup#set-up-linux-and-wsl2) before you try the fixes in this section.

### Commands run unsandboxed with Bash sandboxing on

`/sandbox` shows only the **Dependencies** tab, or `/status` lists `Sandbox not running`. Either means Bash sandboxing failed to start, and Claude's shell commands can run unsandboxed.

**What to do:** fix the reason for the failure that `/sandbox` or `/status` shows, then restart Claude Code.

### `Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here`

Ubuntu's AppArmor restriction on user namespaces is on if `sysctl kernel.apparmor_restrict_unprivileged_userns` returns `1`. With that restriction on, bubblewrap can also print `setting up uid map: Permission denied` or `loopback: Failed RTM_NEWADDR: Operation not permitted`. While the restriction stops bubblewrap, Claude's shell commands run unsandboxed unless the [`sandbox.failIfUnavailable` setting](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) is on.

**What to do:**

1. [Add an AppArmor profile](#add-an-apparmor-profile-for-bubblewrap). Skip this step if your managed settings set [`sandbox.bwrapPath`](https://code.claude.com/docs/en/settings-reference#sandbox-bwrappath) to a path other than `/usr/bin/bwrap`.
2. If the restriction still stops bubblewrap, run `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` and restart Claude Code. That command disables the restriction for every program until you restart your computer.

#### Add an AppArmor profile for bubblewrap

Run this command in a terminal to create an AppArmor profile that allows user namespaces for `/usr/bin/bwrap`:

```bash theme={null}
sudo tee /etc/apparmor.d/bwrap > /dev/null <<'EOF'
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
EOF
```

Then run `sudo systemctl reload apparmor` and restart Claude Code. If the restriction still stops bubblewrap, [lift it with `sysctl`](#apparmor-restriction-stops-bubblewrap).

### `Can't mount proc on /newroot/proc`

When Claude Code runs in an unprivileged container, bubblewrap can print `Can't mount proc on /newroot/proc`.

**What to do:** see the [`sandbox.enableWeakerNestedSandbox` setting](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernestedsandbox). That setting exposes process information that the sandbox would otherwise hide.

### `sandbox required but unavailable`

Claude Code exits at startup because Bash sandboxing is unavailable and the [`sandbox.failIfUnavailable` setting](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) is on.

**What to do:** fix the reason that the error message gives, such as a missing `bubblewrap` or `socat` package. On native Windows or [WSL1](#sandboxing-needs-wsl2), [run Claude Code in WSL2](https://code.claude.com/docs/en/setup.md#install-in-wsl).

### Commands refused with `Sandbox is required`

Bash sandboxing failed in a session that requires it, such as a session with the [`sandbox.failIfUnavailable` setting](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) on.

**What to do:** fix the reason that follows `but failed to initialize:` or `stopped being available in this session:` in the error message. Then restart Claude Code.

### `Sandboxing is disabled for the rest of this session`

Bash sandboxing failed to initialize, so Claude Code refused the command Claude tried to run and turned sandboxing off. Claude's later commands in this session run unsandboxed.

**What to do:** restart Claude Code to retry Bash sandboxing. To have Claude Code refuse sandboxed commands instead of running them unsandboxed the next time Bash sandboxing fails, turn on the [`sandbox.failIfUnavailable` setting](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable).

## `/sandbox` command errors

The `/sandbox` command can fail to save a change to your Bash sandboxing settings.

### `Sandbox settings can't be changed here`

The `/sandbox` command stops with `Sandbox settings can't be changed here` because one of these keys is set in managed settings or with the `--settings` flag:

* `sandbox.enabled`
* `sandbox.autoAllowBashIfSandboxed`
* `sandbox.allowUnsandboxedCommands`

**What to do:**

1. Run `/status` and read the **Setting sources** line.
2. Fix the source that the line lists:
   * **`Command line arguments`**: remove those keys from the `--settings` flag, then restart Claude Code.
   * **`Enterprise managed settings`**: an admin needs to change those keys.

### `Sandboxing needs WSL2`

**What to do:** to move your Linux distribution from WSL1 to WSL2, follow these steps:

1. In PowerShell, run `wsl -l -v` to find your distribution's name.
2. Run `wsl --set-version <distribution> 2`.

### `Sandbox settings not changed`

Claude Code failed to save the change you made in `/sandbox` to `.claude/settings.local.json`.

**What to do:** these fixes cover invalid JSON and other reasons that the error message gives:

* **Starts with `Invalid JSON syntax in settings file`**: fix the JSON in that file.
* **Another reason**: restart Claude Code in a folder you can write to, or set the [`sandbox` keys](https://code.claude.com/docs/en/settings-reference#sandbox-settings) in `~/.claude/settings.json`.

## Next steps

To change your sandbox settings, see these pages:

* [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup.md)
* [Look up sandbox settings](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings)
