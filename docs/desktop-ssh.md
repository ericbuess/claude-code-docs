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
| SSH server | SFTP enabled, which some features and connections need. Without SFTP on a Linux or macOS remote machine, you can't preview images or documents, attach files, use the diff view, or use [your computer's plugins](https://code.claude.com/docs/en/desktop-ssh-admin.md#plugins-and-skills-that-desktop-copies). If your computer runs Windows and you use [Claude Desktop's built-in SSH client](#use-your-ssh-config-keys-or-a-jump-host), you can't connect without SFTP. |
| Home directory | About 1 GB free, on a file system that isn't mounted `noexec`, because Claude Code runs from `~/.claude/remote/`. The first time you connect, Desktop installs Claude Code and a [helper program](https://code.claude.com/docs/en/desktop-ssh-admin.md#what-claude-desktop-puts-on-a-remote-machine) there. |
| Shell | The shell set for your account has to [run commands sent over SSH](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#failure-after-login). |
| Network | The [network access that Claude Code requires](https://code.claude.com/docs/en/network-config.md#network-access-requirements). If the remote machine runs Linux and needs a proxy or a CA certificate, [set it for SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#set-a-proxy-or-a-ca-certificate-for-ssh-sessions). |

## Connect to a remote machine and start a session

To start a session on a remote machine, add an SSH connection in Claude Desktop, choose a folder on that machine, and send your task.

> [!WARNING]
>
> Only connect to machines that you trust. Someone who has taken over the remote machine can act as you in Claude, even after you disconnect. While you're connected, they can also use some of Claude's tools on your own computer.

To connect and start a session, follow these steps:

**1. Open the Add SSH connection dialog**

In Desktop's **Code** tab, open the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session), whose tooltip reads **Runs on** or **Environment**.

Select **Add SSH connection**. If you don't see it, open the **Other machines** submenu first.

**2. Enter the host**

In the **SSH host** field, enter a name from `~/.ssh/config`, such as `devbox`, or `user@hostname`, such as `dev@build.example.com`.

If your `ssh` command sets only a port, a user, or a key file, you can paste it whole, such as `ssh -p 2222 -i ~/.ssh/id_ed25519 dev@build.example.com`. If it has any other option, such as `-J`, put all its settings in a `Host` entry in [`~/.ssh/config`](#use-your-ssh-configuration), and enter that entry's name.

**3. Test the connection**

Select **Test connection**.

While Desktop connects, it can show these dialogs:

* `Connect to SSH host?`: select **Connect** only for a host that you trust
* `Connect to <host> for the first time?`: [check the host key](#check-a-remote-machines-host-key) before you select **Trust and connect**
* A login prompt, if `ssh` needs one: enter the password, key passphrase, or one-time code

If `Connection failed` appears, see [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md).

**4. Save the connection**

To choose where Desktop creates a [worktree](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree) when a new session uses one, enter a folder on the remote machine, such as `~/worktrees`, in the optional **Worktree folder** field. On a Windows remote machine, Desktop ignores this field and creates the worktree inside your project folder.

Select **Add SSH connection** to save the connection.

**5. Choose the project folder**

If the **Select remote folder** dialog doesn't open by itself after you save, select **Choose folder** beside the environment selector. If that opens a menu, select **Folders** if you see it, then the **Open a folder on** item that names your connection.

In the **Select remote folder** dialog, open the folder that contains your code, then select **Select folder**.

**6. Answer the workspace trust dialog**

If Desktop asks `Trust this workspace?`, select **Trust workspace** if you trust the folder's contents.

**7. Start the session**

Type your task in the prompt box and press **Enter**.

### Open a dev server on the remote machine

To open the remote machine's dev server in your browser, [forward its port](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#reach-a-port-on-the-remote-machine) to your computer.

### Set the worktree folder on an existing connection

To set the worktree folder on an SSH connection that you already have, open its settings. Open the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session), hover over the connection under **SSH** or **Other machines**, and click the gear icon. If you see **Edit connection…**, select it. In **Worktree folder**, enter a folder on the remote machine, such as `~/worktrees`, and select **Save changes**.

If your organization restricts which folders sessions may use, Desktop hides the field and keeps worktrees inside the project. On a [Windows remote machine](https://code.claude.com/docs/en/desktop-ssh-admin.md#windows-remote-machines), Desktop ignores the field and creates the worktree inside your project folder.

### Check a new host key

To check a new host key, compare the fingerprint that Claude Desktop or `ssh` shows with the machine's own fingerprint. A host key is the key that a remote machine presents to prove which machine it is, and its fingerprint is a short form of that key.

> [!WARNING]
>
> Your computer saves a host key that you trust. After that, it connects to whatever presents that key, without asking again. Something may be intercepting the connection, so check the key before you select **Trust and connect**.

You check the key with the same steps in Desktop and in the terminal:

**1. See which machine the key belongs to**

Read the machine's name in the title of Desktop's dialog, or in the message that `ssh` prints. If the title is `Connect through <jump host> for the first time?`, the key belongs to the jump host, the machine that your connection passes through. Note the key type beside the fingerprint, such as `ED25519`, which you need in the next step.

**2. Get the machine's fingerprint**

Get the fingerprint from the machine itself, not over the connection that you're checking:

* **Someone else manages the machine**: ask them for its host key fingerprint
* **You manage it, and it runs Linux or macOS**: run `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the machine, at its console or over a connection that you already trust. For an ECDSA or RSA key, replace `ed25519` with `ecdsa` or `rsa`.

**3. Compare the fingerprints**

Trust the key only if the two fingerprints match:

* **They match**: select **Trust and connect** or **Trust new key** in Desktop, or answer `yes` in the terminal
* **They differ, or you can't check**: don't connect. Select **Cancel** in Desktop, or answer `no` in the terminal. If someone else manages the machine, tell them which fingerprint you were shown.

If a troubleshooting step sent you here, go back to that step after either result.

### Use your SSH config, keys, or a jump host

Except in some cases on Windows, Claude Desktop connects by running the `ssh` program on your computer, so it uses your SSH config, keys, SSH agent, and jump host.

Enter the name of a `Host` entry in the **SSH host** field to connect with that entry's settings, such as `IdentityFile`, `CertificateFile`, `ProxyCommand`, and [`ProxyJump`](https://code.claude.com/docs/en/desktop-ssh-troubleshooting#timeout-through-a-jump-host). Kerberos sign-in works too, if you've turned it on for the remote machine in your SSH config.

> [!NOTE]
>
> If you sign in with a Claude account on Windows, you connect through a built-in SSH client instead of Microsoft's OpenSSH client when either of these is true:
>
> * You installed Desktop from the Microsoft Store
> * You don't have Microsoft's OpenSSH 9.4 or later
>
> The built-in client doesn't support some setups, such as `ProxyJump`, Kerberos, and SSH certificates (`CertificateFile`). If you need one of them, or the built-in client ignores another setting in your SSH config, [connect through Microsoft's OpenSSH client](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#connect-on-windows-without-the-openssh-client).

Forwarding and `RemoteCommand` work differently from `ssh` in a terminal:

* **Forwarding**: on its connection to the remote machine, Desktop leaves agent, port, and X11 forwarding off, whatever your SSH config sets. Some forwarding can [stay on](https://code.claude.com/docs/en/desktop-ssh-admin.md#forwarding-that-desktop-doesnt-turn-off), for example through a `ProxyCommand` that runs `ssh`.
* **`RemoteCommand`**: Desktop doesn't run it. If you use it to get into a container, see [Sessions in a container](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#sessions-in-a-container).

## Use your plugins, MCP servers, skills, and hooks in an SSH session

### Plugins, connectors, and MCP servers from Desktop

In an SSH session, you can use plugins, connectors, and MCP servers from Claude Desktop as follows:

* **Plugins and skills**: when each session starts, Desktop copies most of your enabled [user-scope](https://code.claude.com/docs/en/plugins/install.md#choose-an-install-scope) plugins, and most of your Claude account's [plugins](https://code.claude.com/docs/en/plugins/install.md#plugins-from-your-claude-ai-account) and [skills](https://code.claude.com/docs/en/skills.md#how-synced-skills-behave), to the remote machine. The session lists the plugins that Desktop omitted. If a plugin's hooks don't run in the session, see [Plugin hooks that don't run in an SSH session](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#plugin-hooks-that-dont-run-in-an-ssh-session).
* **[Connectors](https://code.claude.com/docs/en/desktop.md#connect-external-tools) from your Claude account**: keep Desktop connected to the remote machine while a task calls a connector, because connector calls usually go through Desktop on your computer
* **MCP servers from `claude_desktop_config.json`**: on the remote machine, install the commands that these servers run, because most of the servers start on that machine. If a server is missing from the session, [find out why](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#mcp-servers-that-are-missing-or-wait-for-sign-in).

> [!WARNING]
>
> Desktop doesn't redact the plugins and skills that it copies, so a secret in a copied file, such as a plugin's `.mcp.json`, is copied too. Connect only to machines that you trust with those files.
>
> Desktop also sends each MCP server's arguments, and its environment variables that start with `MCP_`, from `claude_desktop_config.json` to the remote machine unchanged. Keep secrets out of them unless you trust the remote machine with those secrets.

### Set up skills, hooks, MCP servers, and Git credentials

Claude Desktop doesn't copy the following skills, hooks, settings, MCP servers, and Git credentials from your computer, so set them up on the remote machine, then start a new session:

* **Skills, hooks, and settings**: copy your `~/.claude/skills/` folder to `~/.claude/` on the remote machine, and copy your hooks and other settings from `~/.claude/settings.json` into the same file there. Copy your hook scripts too, and update the script paths in your hooks.
* **MCP servers**: add the servers in your `~/.claude.json` or a project's `.mcp.json` to the same file on the remote machine, and on that machine install the commands that those servers run
* **Git credentials**: set up a credential on the remote machine for commands that need one, such as `git push`, because Desktop connects with SSH agent forwarding off

Only the SSH session itself is signed in through Desktop, so if a hook or script runs `claude`, [sign in to Claude Code](https://code.claude.com/docs/en/authentication.md) on the remote machine too. That sign-in is saved on the remote machine until you log out there.

## Leave a task running

When you close your laptop, go offline, or quit Claude Desktop, your task can keep running on the remote machine. If you archive or delete the session while Desktop is connected, the task stops.

The task stops if the remote machine restarts, or if that machine ends your processes when your SSH connection closes:

* **Linux remote machine**: ask the machine's administrator whether systemd-logind's `KillUserProcesses` setting is `yes` and applies to your user. If so, ask them to [exempt your user](https://code.claude.com/docs/en/desktop-ssh-admin.md#when-the-processes-stop).
* **[Windows remote machine](https://code.claude.com/docs/en/desktop-ssh-admin.md#windows-remote-machines)**: keep Desktop connected while the task runs, unless you know that the SSH server lets a program outlive the connection that started it

### Keep a task running overnight

To keep a task running overnight, keep Claude Code signed in on the remote machine, because a task can't continue while that sign-in is expired. Claude Desktop on your computer signs Claude Code in for you, unless your organization runs Desktop on a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md): in that case, see the [third-party SSH guide](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions).

Desktop can give Claude Code a sign-in that lasts up to 30 days, so that a task can keep running with the computer asleep or off. Not every plan and organization gets this sign-in. If yours does, it comes at your next sign-in to Desktop with an SSH connection saved. To get it sooner, sign out of Desktop and sign in again while no SSH session is running a task.

Desktop doesn't show whether you have the longer sign-in, so also do one of the following before you leave:

* **The task needs six hours or less**: before you close your laptop or quit Desktop, send your last message, then wait two minutes after Claude starts to respond, so that Desktop can renew the sign-in.
* **The task needs more than six hours**: keep Desktop connected, because Desktop can renew the sign-in only while it's running, signed in, and connected to the machine. Keep your computer awake and online, with the lid open. For the remote machine and any [jump host](#use-your-ssh-configuration), use a login that works without a prompt, so that Desktop can reconnect on its own after a network loss.

Desktop doesn't show how much time the sign-in has left, so for a task that must not stop, start a [cloud session](https://code.claude.com/docs/en/desktop.md#run-long-running-tasks-in-the-cloud).

### Prepare a task before you disconnect

Update Claude Desktop before you start a long task: if it updates while the task is running, it can't always reconnect to the task.

The following can delay or end a task while you're away, or keep Desktop from reconnecting to it:

* **Permission prompts**: to reduce permission prompts, choose [Auto mode](https://code.claude.com/docs/en/desktop.md#choose-a-permission-mode), if it's available to you, or add [allow rules](https://code.claude.com/docs/en/permissions.md#manage-permissions) to `~/.claude/settings.json` on the remote machine
* **Other permission prompts**: to have Claude Code deny a step instead of prompting you, set [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) to `true` in `~/.claude/settings.json` on the remote machine, before you start the session. Until you remove the key, Claude Code also denies those steps while you're there to answer. Claude works without the [tools that ask you a question or present a plan](https://code.claude.com/docs/en/settings-reference.md#what-else-denyinsteadofprompting-stops). Requires Claude Code v2.1.319 or later [on the remote machine](https://code.claude.com/docs/en/desktop-ssh-admin.md#files-and-processes-on-the-remote-machine).
* **Questions and plans**: Claude can still stop and wait for you in every permission mode, for example with a question or a plan when [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) isn't set
* **Worktrees and folder restrictions**: start the session without a [worktree](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree), because edits in a worktree can fail while Desktop is disconnected. Keep Desktop connected if your organization restricts which folders sessions may use, because edits, reads, and searches can fail while it's disconnected, with or without a worktree.
* **Workflows**: keep Desktop connected if the task starts a [workflow](https://code.claude.com/docs/en/workflows.md), because while Desktop is disconnected, a new workflow can fail after up to 10 minutes
* **Login nodes**: if your **SSH host** leads to several machines, such as a cluster's login nodes, save one machine's hostname instead, so Desktop reconnects to the machine running the task
* **[Connectors](https://code.claude.com/docs/en/desktop.md#connect-external-tools)**: keep Desktop connected if the task calls a connector, because connector calls usually go through Desktop and can fail while Desktop is disconnected

### Continue a task when you come back

To continue a task that you left running, open the task's SSH session in Claude Desktop.

If the task stopped before it finished, for example with `Claude Code on <host> stopped when its sign-in ended`, select **Try again** or send a message. If the session shows `Claude can’t edit files`, start a new session.

## Next steps

* [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md): look up what Desktop shows if a connection fails or a task stops
* [Manage SSH sessions for your organization](https://code.claude.com/docs/en/desktop-ssh-admin.md): restrict which SSH hosts people in your organization can connect to
