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

# SSH sessions in Claude Desktop

> Run Claude Code on a remote machine over SSH from Claude Desktop, and leave a task running there.

An SSH session runs Claude Code on a remote machine, such as a dev box or a cloud VM, while you work in Claude Desktop on your computer. Use one to work with the code on that machine, or to leave a task running after you close your laptop.

> [!NOTE]
>
> If your organization runs Desktop on a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), such as Amazon Bedrock, follow the [third-party SSH guide](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions) to set up SSH sessions.

## Remote machine requirements

To start an SSH session, you need a remote machine that you can log in to with `ssh` from a terminal on your computer.

The remote machine also needs the following:

| Component | Requirement |
| - | - |
| Platform | Linux, macOS, or Windows on x86\_64 or arm64, meeting the [system requirements](https://code.claude.com/docs/en/setup.md#system-requirements). If the remote machine runs Windows, check [what works differently](https://code.claude.com/docs/en/desktop-ssh-admin.md#windows-remote-machines). |
| SSH server | SFTP enabled |
| Home directory | About 1 GB free, on a file system that isn't mounted `noexec`. When you first connect, Claude Desktop installs Claude Code and a [helper program](https://code.claude.com/docs/en/desktop-ssh-admin.md#what-claude-desktop-puts-on-a-remote-machine) in `~/.claude/remote/`. |
| Shell | The shell set for your account has to [run commands sent over SSH](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#failure-after-login). |
| Network | The [network access that Claude Code requires](https://code.claude.com/docs/en/network-config.md#network-access-requirements). If the remote machine runs Linux and needs a proxy or a CA certificate, [set it for SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#set-a-proxy-or-a-ca-certificate-for-ssh-sessions). |

## Connect to a remote machine and start a session

To start a session on a remote machine, add an SSH connection in Claude Desktop, choose a folder on that machine, and send your task.

> [!WARNING]
>
> Only connect to machines that you trust. Someone who has taken over the remote machine can act as you in Claude, even after you disconnect. While you're connected, they can also use some of Claude's tools on your own computer.

To connect and start a session, follow these steps:

**1. Open the Add SSH connection dialog**

In Desktop's **Code** tab, open the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session), whose tooltip reads **Runs on** or **Environment**. If the selector is hidden, open the folder menu, the first control under the prompt box, then the **Environments** submenu.

Select **Add SSH connection**. If you don't see it, open the **Other machines** submenu first.

**2. Enter the host**

In the **SSH host** field, enter one of the following:

* A name from `~/.ssh/config`, such as `devbox`
* A `user@hostname` address, such as `dev@build.example.com`
* An `ssh` command that sets only a port, a user, or a key file, such as `ssh -p 2222 -i ~/.ssh/id_ed25519 dev@build.example.com`

For any other `ssh` option, such as `-J`, use a `Host` entry in [`~/.ssh/config`](#use-your-ssh-configuration).

**3. Test the connection**

Select **Test connection**.

While Desktop connects, it can show these dialogs:

* `Connect to SSH host?`: select **Connect** only for a host that you trust
* `Connect to <host> for the first time?`: [check the host key](#check-a-remote-machines-host-key) before you select **Trust and connect**
* A login prompt, if `ssh` needs one: enter the password, key passphrase, or one-time code

If `Connection failed` appears, see [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md).

**4. Save the connection**

Select the **Add SSH connection** button.

**5. Choose the project folder**

In the **Select remote folder** dialog, open the folder that contains your code, then select **Select folder**.

If you don't see the dialog, select **Choose folder** beside the environment selector. If a menu opens, select **Folders** if you see it, then the **Open a folder on** item for your connection.

**6. Answer the workspace trust dialog**

If Desktop asks `Trust this workspace?`, select **Trust workspace** if you trust the folder's contents.

**7. Start the session**

Type your task in the prompt box and press **Enter**.

### Open a dev server on the remote machine

To open the remote machine's dev server in your browser, [forward its port](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#reach-a-port-on-the-remote-machine) to your computer.

### Set the worktree folder on an existing connection

To choose where Desktop creates [worktrees](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree) on a remote machine, follow these steps:

**1. Open the connection's settings**

In the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session), hover over the connection under **SSH** or **Other machines**, and click the gear icon. If you see **Edit connection…**, select it.

**2. Enter the folder**

In the **Worktree folder** field, enter a folder on the remote machine, such as `~/worktrees`, and select **Save changes**.

On a Windows remote machine, or if your organization restricts which folders sessions may use, Desktop keeps worktrees inside the project folder.

### Check a new host key

A host key proves which machine you're connecting to. To check a new host key, compare the fingerprint that Claude Desktop or `ssh` shows with the machine's own fingerprint.

Desktop's dialog or the `ssh` message names the machine, which can be a [jump host](#use-your-ssh-configuration). To get that machine's own fingerprint, do one of the following:

* **Someone else manages the machine**: ask them for its host key fingerprint
* **You manage it, and it runs Linux or macOS**: run `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the machine, at its console or over a connection that you already trust. If you were shown an ECDSA or RSA key, replace `ed25519` with `ecdsa` or `rsa`.

If the fingerprints match, select **Trust and connect** or **Trust new key** in Desktop, or answer `yes` in the terminal.

> [!WARNING]
>
> If the fingerprints differ, or you can't check them, don't connect: something may be intercepting the connection.

### Use your SSH config, keys, or a jump host

Except in some cases on Windows, Claude Desktop connects by running the `ssh` program on your computer, so it uses your SSH config, keys, SSH agent, and jump host.

Enter the name of a `Host` entry in the **SSH host** field to connect with that entry's settings, such as `IdentityFile`, `CertificateFile`, `ProxyCommand`, and [`ProxyJump`](https://code.claude.com/docs/en/desktop-ssh-troubleshooting#timeout-through-a-jump-host). Kerberos sign-in works too, if you've turned it on for the remote machine in your SSH config.

> [!NOTE]
>
> If you sign in with a Claude account on Windows, Desktop can use its built-in SSH client instead of `ssh`, for example when you installed Desktop from the Microsoft Store. To use setups such as `ProxyJump`, Kerberos, and SSH certificates (`CertificateFile`), [connect through Microsoft's OpenSSH client](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#connect-on-windows-without-the-openssh-client).

Forwarding and `RemoteCommand` work differently from `ssh` in a terminal:

* **Forwarding**: Desktop turns off agent, port, and X11 forwarding on its connection to the remote machine. See [what can stay on](https://code.claude.com/docs/en/desktop-ssh-admin.md#forwarding-that-desktop-doesnt-turn-off).
* **`RemoteCommand`**: Desktop skips it. If you use it to get into a container, see [Sessions in a container](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#sessions-in-a-container).

## Use your plugins, MCP servers, skills, and hooks in an SSH session

Claude Desktop brings part of your setup to an SSH session, and you set up the rest on the remote machine.

### Plugins, connectors, and MCP servers from Desktop

In an SSH session, you can use plugins, connectors, and MCP servers from Claude Desktop as follows:

* **Plugins and skills**: when each session starts, Desktop copies most of your enabled [user-scope](https://code.claude.com/docs/en/plugins/install.md#choose-an-install-scope) plugins, and most of your Claude account's [plugins](https://code.claude.com/docs/en/plugins/install.md#plugins-from-your-claude-ai-account) and [skills](https://code.claude.com/docs/en/skills.md#how-synced-skills-behave), to the remote machine. The session lists the plugins that Desktop omitted. If a plugin's hooks don't run in the session, see [Plugin hooks that don't run in an SSH session](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#plugin-hooks-that-dont-run-in-an-ssh-session).
* **[Connectors](https://code.claude.com/docs/en/desktop.md#connect-external-tools) from your Claude account**: these work while Desktop is connected to the remote machine
* **MCP servers from `claude_desktop_config.json`**: on the remote machine, install the commands that these servers run, because most of the servers start on that machine. If a server is missing from the session, [find out why](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#mcp-servers-that-are-missing-or-wait-for-sign-in).

> [!WARNING]
>
> Desktop copies plugin and skill files as they are, and sends the arguments and `MCP_` environment variables of the MCP servers in `claude_desktop_config.json` to the remote machine. Keep secrets out of them unless you trust the machine with those secrets.

### Set up skills, hooks, MCP servers, and Git credentials

Claude Desktop doesn't copy the following from your computer, so set them up on the remote machine, then start a new session:

* **Skills in `~/.claude/skills/`**: copy the folder to `~/.claude/` on the remote machine
* **Hooks and settings in `~/.claude/settings.json`**: copy them into the same file on the remote machine. Copy your hook scripts too, and update the script paths in your hooks.
* **MCP servers in `~/.claude.json` or a project's `.mcp.json`**: add them to the same file on the remote machine, and on that machine install the commands that those servers run
* **Git credentials**: set up a credential on the remote machine for commands that need one, such as `git push`, because Desktop connects with SSH agent forwarding off

Only the SSH session itself is signed in through Desktop, so if a hook or script runs `claude`, [sign in to Claude Code](https://code.claude.com/docs/en/authentication.md) on the remote machine too. That sign-in is saved on the remote machine until you log out there.

## Leave a task running

When you close your laptop, go offline, or quit Claude Desktop, your task can keep running on the remote machine. If you archive or delete the session while Desktop is connected, the task stops.

The task stops if the remote machine restarts, or if that machine ends your processes when your SSH connection closes:

* **Linux remote machine**: ask the machine's administrator whether systemd-logind's `KillUserProcesses` setting is `yes` and applies to your user. If so, ask them to [exempt your user](https://code.claude.com/docs/en/desktop-ssh-admin.md#when-the-processes-stop).
* **[Windows remote machine](https://code.claude.com/docs/en/desktop-ssh-admin.md#windows-remote-machines)**: with Microsoft's OpenSSH Server 9.5, your task keeps running when the connection closes. With another version or SSH server, keep Desktop connected while the task runs, unless you know that the SSH server lets a program outlive the connection that started it.

### Keep a task running overnight

With a Claude account, Claude Desktop signs Claude Code in on the remote machine, and a task waits or stops when that sign-in expires. Some plans and organizations get a sign-in that lasts up to 30 days. If yours does, it comes at your next sign-in to Desktop with an SSH connection saved.

Desktop doesn't show whether you have the longer sign-in, so do one of the following before you leave:

* **The task needs six hours or less**: before you close your laptop or quit Desktop, send your last message, then wait two minutes after Claude starts to respond, so that Desktop can renew the sign-in.
* **The task needs more than six hours**: keep Desktop running and connected, and your computer awake and online with the lid open, so that Desktop can renew the sign-in. For the machine and any jump host, use a login that doesn't ask for a password, passphrase, or code, so that Desktop can reconnect after a network loss.

Desktop doesn't show how much time the sign-in has left, so for a task that must not stop, start a [cloud session](https://code.claude.com/docs/en/desktop.md#run-long-running-tasks-in-the-cloud).

### Reduce permission prompts and questions

Claude can stop to ask you something in every permission mode. To have Claude ask less often while you're away, do one or both of the following:

* **Allow more steps**: choose [Auto mode](https://code.claude.com/docs/en/desktop.md#choose-a-permission-mode), or add [allow rules](https://code.claude.com/docs/en/permissions.md#manage-permissions) to `~/.claude/settings.json` on the remote machine
* **Deny steps that need your approval**: before you start the session, set [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) to `true` in the remote machine's `~/.claude/settings.json`. Requires Claude Code v2.1.319 or later on the remote machine.

If you set the `permissions.denyInsteadOfPrompting` key, remove it when you're back. Until then, Claude Code denies steps that need your approval and [omits its question and plan tools](https://code.claude.com/docs/en/settings-reference.md#what-else-denyinsteadofprompting-stops).

### Prepare a task before you disconnect

The following can delay or end a task while you're away, or keep Claude Desktop from reconnecting to it:

* **Desktop updates**: update Desktop before you start a long task, because it can't always reconnect to a task that was running when it updated
* **Worktrees**: start the session without a [worktree](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree), because edits in a worktree can fail while Desktop is disconnected
* **Folder restrictions**: if your organization restricts which folders sessions may use, keep Desktop connected, because Claude can otherwise fail to edit or read files
* **Workflows**: keep Desktop connected if the task starts a [workflow](https://code.claude.com/docs/en/workflows.md), because a new workflow can fail while Desktop is disconnected
* **Login nodes**: if your **SSH host** leads to several machines, such as a cluster's login nodes, save one machine's hostname instead, so Desktop reconnects to the machine running the task
* **[Connectors](https://code.claude.com/docs/en/desktop.md#connect-external-tools)**: keep Desktop connected if the task calls a connector, because connector calls usually go through Desktop and can fail while Desktop is disconnected

### Continue a task when you come back

To continue a task that you left running, open the task's SSH session in Claude Desktop.

If the task stopped before it finished, for example with `Claude Code on <host> stopped when its sign-in ended`, select **Try again** or send a message. If the session shows `Claude can’t edit files`, start a new session.

## Next steps

* [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md): look up what Desktop shows if a connection fails or a task stops
* [Manage SSH sessions for your organization](https://code.claude.com/docs/en/desktop-ssh-admin.md): restrict which SSH hosts people in your organization can connect to
