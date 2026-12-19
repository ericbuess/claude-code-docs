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

# Manage SSH sessions for your organization

> Restrict which hosts Claude Desktop connects to over SSH, give your team saved SSH connections, and review what Desktop installs and runs on a remote machine.

To control Claude Desktop's [SSH sessions](https://code.claude.com/docs/en/desktop-ssh.md), which run Claude Code on a remote machine, use Claude Code's [managed settings](https://code.claude.com/docs/en/managed-settings.md).

Deploy managed settings on users' computers to [limit where sessions run](#limit-where-sessions-run). To [enforce hooks](#enforce-hooks-in-ssh-sessions), deploy managed settings on the remote machine.

> [!NOTE]
>
> This page's steps for users' computers are for users who sign in to Desktop with a Claude account. With a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), SSH sessions are off by default, and setting the `sshHostAllowlist` key can turn them on. Read the [third-party SSH guide](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions) before you deploy any settings key.

## Limit where Claude Desktop runs sessions

To control where Claude Desktop runs Claude Code sessions, deploy one or both of these [managed settings](#where-the-settings-go) keys to each user's computer:

* **Limit SSH sessions to approved hosts**: the [`sshHostAllowlist`](https://code.claude.com/docs/en/settings-reference#sshhostallowlist) key
* **Turn off local sessions**: the [`disableDesktopLocalSessions`](https://code.claude.com/docs/en/settings-reference#disabledesktoplocalsessions) key

### Where to put SSH settings

To apply the `sshConfigs`, `sshHostAllowlist`, and `disableDesktopLocalSessions` settings keys, put them in Claude Code's [managed settings](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy) on each user's computer. Use Claude Code's mobile device management (MDM) policy if the computer has one. That policy is the `com.anthropic.claudecode` managed preferences domain on macOS, and the `HKLM\SOFTWARE\Policies\ClaudeCode` registry key on Windows.

If the computer has no MDM policy for Claude Code, use the managed settings file, such as `/Library/Application Support/ClaudeCode/managed-settings.json` on macOS.

The following setups affect where to set the keys:

* **An MDM policy and a file on one computer**: if you set any [policy key](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) in the MDM policy, Claude Desktop by default ignores the SSH settings keys in the managed settings file, so set them in the policy
* **Server-managed settings**: if you deliver [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), set the keys there and on each computer
* **Desktop's device management policy**: keep the keys out of Desktop's [device management policy](https://code.claude.com/docs/en/desktop.md#device-management-policies), which is separate from Claude Code's MDM policy. With a Claude account, Desktop ignores them there.

### Give your team saved SSH connections

To give every user a saved SSH connection, add an entry to the `sshConfigs` key in [managed settings](#where-the-settings-go).

The following example adds one connection:

```json managed-settings.json theme={null}
{
  "sshConfigs": [
    {
      "id": "shared-dev-vm",
      "name": "Shared Dev VM",
      "sshHost": "dev.example.com"
    }
  ]
}
```

If you add a `user@` prefix to the `sshHost` value, Claude Desktop logs in as that username. Otherwise, Desktop logs in as the host's `User` value in each user's `~/.ssh/config`, or else as their local username.

Deploying connections doesn't limit users to them, because users can add `sshConfigs` entries to their `~/.claude/settings.json` file. To limit which hosts Desktop connects to, [restrict hosts](#restrict-hosts-or-turn-ssh-sessions-off).

### Restrict hosts, or turn SSH sessions off

To limit Claude Desktop's SSH sessions to approved hosts, list hostname patterns in the `sshHostAllowlist` key of your [managed settings](#where-the-settings-go). Desktop then refuses to connect to a host if the `hostname` that `ssh -G` prints for it matches no pattern. The [jump hosts](#allow-jump-hosts) that Desktop checks have to match a pattern too.

The following example allows `devboxes.example.com`, its subdomains, and the host `bastion.example.com`:

```json managed-settings.json theme={null}
{
  "sshHostAllowlist": ["*.devboxes.example.com", "bastion.example.com"]
}
```

To turn SSH sessions off, set the `sshHostAllowlist` key to an empty array, `[]`, in every [managed source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).

> [!WARNING]
>
> If you set the list only in server-managed settings, Desktop can allow any host while it doesn't have your organization's settings, so set the same list on each computer. See [Which SSH host allowlists apply](https://code.claude.com/docs/en/desktop.md#which-ssh-host-allowlists-apply).

The list governs which hosts Desktop connects to, not network egress. Pair it with your organization's network or zero-trust controls if you need a hard boundary.

Users can still reach another host, for example in these ways:

* **Other Claude Code surfaces**: the Claude Code CLI and IDE extensions don't read the key
* **Commands in a session**: the key doesn't restrict `ssh` commands that Claude runs through the Bash tool
* **A `ProxyCommand` setting**: when you allow a name, you allow whatever the `ProxyCommand` setting in the `Host` entry for that name in a user's SSH config connects to

### Allow jump hosts

If a session on Claude Desktop v3.1623.0 or later fails because a jump host isn't in `sshHostAllowlist`, the `SSH host` in the session's error details is the hostname to add:

```text theme={null}
SSH host "bastion.example.com" is not allowed by your organization's managed settings. It is a jump host on the way to "devbox".
```

Add that hostname, `bastion.example.com` in this example, to `sshHostAllowlist` in every [managed source](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) where you set a list. If more than one jump host is missing, the error names one at a time. Then have users quit and reopen Desktop.

> [!WARNING]
>
> An entry can't be limited to jump-host use, so users can also start a session on any host that you list. List only jump hosts that you'd also let users run sessions on.

### Turn off local sessions

Local sessions run Claude Code on the user's computer. To turn them off, set the `disableDesktopLocalSessions` key to the JSON Boolean `true` in [managed settings](#where-the-settings-go). Claude Desktop then also refuses an SSH connection back to the user's computer. The key requires Claude Desktop v1.37937.0 or later.

The following example turns off local sessions, adds one connection, and limits SSH sessions to that connection's host:

```json managed-settings.json theme={null}
{
  "disableDesktopLocalSessions": true,
  "sshConfigs": [
    {
      "id": "shared-dev-vm",
      "name": "Shared Dev VM",
      "sshHost": "dev.example.com"
    }
  ],
  "sshHostAllowlist": ["dev.example.com"]
}
```

The `disableDesktopLocalSessions` key doesn't affect the following:

* **The CLI**: the `disableDesktopLocalSessions` key doesn't stop a user from running the Claude Code CLI on their own computer
* **Cowork**: the key doesn't apply to [Cowork](https://claude.com/docs/cowork/overview) sessions or Cowork scheduled tasks
* **Cloud sessions**: to turn them off, use the **Cloud sessions** setting under [Admin console controls](https://code.claude.com/docs/en/desktop.md#admin-console-controls)

### Check that your SSH settings applied

To check that your SSH settings keys applied, look for their effect in Claude Desktop's environment selector on a computer that you [deployed them](#where-the-settings-go) to:

**1. Open the environment selector**

Restart Desktop, then open the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session) in the **Code** tab.

**2. Look at what the selector shows**

Applied settings have these effects:

* **A deployed SSH connection**: its name appears under **SSH** or **Other machines**. If it doesn't, open the **SSH**, **More**, or `Show <count> more` row.
* **`disableDesktopLocalSessions` set to `true`**: the computer that you're testing is grayed out or isn't listed
* **`sshHostAllowlist` set to `[]`**: no saved connection is listed, and **Add SSH connection** is gone

**3. Try a host that isn't on your SSH host allowlist**

If you deployed a non-empty allowlist, [add an SSH connection](https://code.claude.com/docs/en/desktop-ssh.md#connect-to-a-remote-machine-and-start-a-session) with a hostname that isn't on it, such as `other.example.com`, and select **Test connection**. If the allowlist applied, you see `Connection failed: Blocked by policy`.

If a settings key didn't apply, check [where you put it](#where-the-settings-go). For a managed settings file, check that it's valid JSON and that each user's account can read it.

## Review what Claude Desktop installs and runs on a remote machine

By default, Claude Desktop installs Claude Code and a helper program (`server` on Linux and macOS) in `~/.claude/remote/` for each user that it logs in as on the remote machine. Both run as that user, and installing and starting them takes no `sudo`.

### Files, processes, ports, and SSH user account on a remote machine

On Linux or macOS, a Claude Desktop SSH session uses paths in the home directory of the user that Desktop logs in as, including the following:

| Path | Contents |
| - | - |
| `~/.claude/remote/srv/` | The helper program, `server`, in one folder per version |
| `~/.claude/remote/ccd-cli/` | Claude Code, in one file per version |
| `~/.claude/remote/run/` | The helper's socket and log, and the token that Desktop presents to the helper |
| `~/.claude/remote/plugins/` | [Plugins, skills, and MCP server values that Claude Desktop copies](#plugins-and-skills-that-desktop-copies) |
| `~/.claude/uploads/` | Message attachments |
| `~/.claude/` and `~/.claude.json` | Claude Code's data, such as session transcripts |

Claude Code and the programs that it starts can write elsewhere too, for example to `~/.ccd/t/` for temporary files.

The user account, ports, socket, and sign-in work as follows:

* **User**: on the remote machine, review the rights of the user that Desktop logs in as, its `sudo` rules included
* **Ports**: the helper listens on no network port, but Claude Code and the programs that it starts can
* **Socket**: Desktop reaches the helper through the user's SSH connection, over the Unix socket `rpc.sock` under `~/.claude/remote/run/`. Apart from root, other users on a Linux or macOS machine can't connect to that socket, because it has mode 600 and its folder has mode 700.
* **Sign-in**: unless your organization runs Desktop on a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), Desktop signs Claude Code in on the remote machine for the person who uses Desktop. See [Claude Code sign-in length and offboarding for SSH sessions](#ssh-sign-in-length-and-offboarding).

#### When Claude Desktop's processes on a remote machine stop

On a Linux or macOS remote machine, Claude Code and the Desktop helper process that it runs under can keep running after Desktop disconnects or quits. If Desktop doesn't connect for 30 days, the helper stops and ends every Claude Code process under it.

The processes can end sooner, for example:

* **At logout**: on a Linux remote machine, if systemd-logind's `KillUserProcesses` setting is `yes` and applies to the user, that user's processes end when the SSH connection closes. To keep tasks running there, exempt the user, for example with the `KillExcludeUsers` setting.
* **After a time that you set**: on a Linux remote machine, you can [limit how long the processes run with no connection](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions#limit-how-long-engines-run-with-no-connection). The linked guide is for third-party providers, but the limit applies with a Claude account too.
* **When the user archives a session**: a session's Claude Code process keeps running after its task is done. To end it, have the user [archive the session](https://code.claude.com/docs/en/desktop.md#archive-a-session) while Desktop is connected to the remote machine.
* **When you remove the machine from your [`sshHostAllowlist`](#restrict-hosts-or-turn-ssh-sessions-off)**: Claude Desktop v3.6556.0 or later tries to end the user's sessions there, if it's still connected to the machine when it reads the new list. Desktop can take half an hour or more to read a change. To stop sessions that keep running, [end any processes that are left on the machine](#remove-desktops-helper-and-claude-code-for-one-user).

#### Remove programs that Claude Desktop installed for one user

To remove Claude Code and Desktop's helper (the `server` process) from a Linux or macOS remote machine for one user:

**1. Quit Desktop**

Quit Desktop on each computer that the user connects from. Desktop installs both programs again the next time it connects, and it can reconnect on its own.

**2. List Claude Code and helper processes**

Log in to the remote machine as that user, and run `pgrep -fl "$HOME/.claude/remote/"`. To find each Claude Code process in the output, look for a path under `ccd-cli/` on macOS, or a version such as `2.1.321-3fb3e65` on Linux.

**3. End Claude Code, then the helper**

Run `kill` with the PID of each Claude Code process. Rerun the `pgrep` command until the output shows no Claude Code process. Then run `kill` with the PID of each `server` process, which is the helper. If you end a `server` process first, a command that Claude Code is running can keep running.

**4. End programs that Claude Code left in the background**

Programs that Claude Code left in the background aren't in the `pgrep` output. Look for them with `ps -u "$(id -un)" -f`, and end any that you recognize as started by Claude Code.

**5. Delete the installed files**

Delete `~/.claude/remote/`. To remove Claude Code's data in `~/.claude/` too, see [Remove configuration files](https://code.claude.com/docs/en/setup.md#remove-configuration-files).

### Claude Code sign-in length and offboarding for SSH sessions

With a Claude account, Claude Desktop can sign Claude Code in on a remote machine for up to 30 days, or [your organization's session length](#shorten-the-session-length) if that is shorter. An SSH session can also run on the separate sign-in of Desktop's Code tab, which lasts up to 30 days whatever your organization's session length.

Not every plan and organization gets the sign-in for remote machines, and you can't list which members have it, so plan for each sign-in to last up to 30 days. No setting turns off only the Claude Code sign-in for remote machines. Each member can log out of their own sign-ins at claude.ai under **Settings > Account**, where Desktop's are named **Claude desktop app**.

> [!WARNING]
>
> The sign-in's credential is held on the remote machine, so whoever administers the machine, or shares the user's login there, can read it. Give each person their own account on the remote machine.

#### Shorten your organization's session length for sign-ins

To shorten your organization's session length, set **Shortened session length** under **Security** in [**Organization settings > Organization and access**](https://claude.ai/admin-settings/organization), though that doesn't shorten the sign-in of Desktop's Code tab. The setting caps new sign-ins, so it may leave one already made at its full length. To end a sign-in that is already made, [sign the member out](#end-a-members-sign-ins).

#### End a member's sign-ins

To end all of a member's sign-ins to your organization, including those on remote machines, use one of these actions:

* **Sign the member out**: at claude.ai under [**Organization settings > Members**](https://claude.ai/admin-settings/members), open their row's menu and select **Sign out everywhere**. They stay a member.
* **Remove the member**: to offboard someone, remove them on the **Members** page. If your identity provider manages membership through [SCIM](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide), remove them there instead: delete or deactivate them, or take them out of every group mapped to a role. Their sign-ins normally end within a few minutes. With SCIM, the few minutes start once your identity provider has sent the change.

After the removal, finish offboarding the member:

**1. Confirm the removal**

Check on the **Members** page that the member is gone. If their email address was changed in your identity provider earlier, look for the earlier address too.

**2. Sign out a member who is still listed**

If they're still listed, select **Sign out everywhere** in their row's menu to end their sign-ins. Then select **Check for updates** under **Directory sync** on the **Members** page, select **Sync** in the dialog, and look again once the sync has finished.

**3. Contact support**

If they're still listed after the sync, [contact Anthropic support](https://support.claude.com/en/articles/9015913-how-to-get-support).

### Plugins, skills, and MCP server values that Claude Desktop copies

Claude Desktop copies most of the user's enabled [user-scope](https://code.claude.com/docs/en/plugins/install.md#choose-an-install-scope) plugins, and most of their [Claude account's enabled plugins and skills](https://code.claude.com/docs/en/desktop-ssh.md#plugins-connectors-and-mcp-servers-from-desktop), to `~/.claude/remote/plugins/` on the remote machine. It copies them when each SSH session starts. Desktop doesn't redact the copies, so a secret in a copied file, such as a plugin's `.mcp.json`, is copied too.

Desktop also sends each MCP server's arguments, and its environment variables that start with `MCP_`, from [`claude_desktop_config.json`](https://code.claude.com/docs/en/desktop-ssh#plugins-connectors-and-mcp-servers-from-desktop) to the remote machine unchanged. Keep secrets out of them unless you trust the remote machine with those secrets.

### Agent, port, and X11 forwarding

On its connection to the remote machine, Claude Desktop leaves the `ForwardAgent`, `ForwardX11`, `LocalForward`, `RemoteForward`, `DynamicForward`, `Tunnel`, and `GSSAPIDelegateCredentials` settings off, whatever the user's SSH config sets. Claude Desktop v4.16336.0 or later also leaves them off in the [terminal](https://code.claude.com/docs/en/desktop.md#run-commands-in-the-terminal) and for [commands that start with `!`](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix).

The cases where some or all forwarding follows the user's SSH config include:

* **A jump host**: at the machine that the connection passes through, Desktop follows the `GSSAPIDelegateCredentials` setting. Remove it for the jump host unless you want it there.
* **A `ProxyCommand` that runs `ssh`**: that `ssh` can forward what the user's SSH config sets for the host that it signs in to. If you don't want that, remove the settings for that host.
* **A shared connection, which is `ControlMaster` with `ControlPath`**: on macOS or Linux, a terminal or `!` command that joins the user's shared `ssh` connection keeps what that connection forwards. To end that forwarding, remove the settings that turn it on for that connection's host from the SSH config on the user's computer. Then run `ssh -O exit <host>`, which closes the shared connection and everything that uses it.

### See who connected

To find out who connected to a remote machine, read the SSH server's log on that machine, where a login from Claude Desktop looks like one from a terminal.

While a task still runs on a machine that refuses the user's key, Desktop keeps trying to log in. Each try is a failed login in the server's log.

If the SSH server's log shows connections that close before any login, they can be Desktop's tests of the SSH port. Desktop opens a connection to the port and closes it without sending anything.

### Windows remote machines

On a Windows remote machine, use Microsoft's OpenSSH Server. The shell that the SSH server starts can be `cmd.exe`, Windows PowerShell 5.1, or Git Bash.

Claude Code and the [helper program](#what-claude-desktop-puts-on-a-remote-machine) that Claude Desktop installs with it by default work differently than on a Linux or macOS remote machine, including in these areas:

| Area | On a Windows remote machine |
| - | - |
| Sandbox | Claude Code runs on native Windows, where it runs commands [unsandboxed](https://code.claude.com/docs/en/sandboxing.md) |
| Tasks while Desktop is disconnected | A task keeps running with Microsoft's OpenSSH Server 9.5, and with any other SSH server that lets a program outlive the connection that started it |
| Leftover processes to check for | After a session ends, check the machine for programs that Claude Code started, because they can keep running. The helper in `~/.claude/remote/` doesn't stop on its own. |

## Refuse SSH sessions that don't load server-managed settings

To refuse SSH sessions that don't load your [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), set two keys in the [managed settings](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy) on each remote machine. Use the machine's Claude Code MDM policy if it has one, or else its managed settings file. If you're adding the machine's first managed settings, see [how they affect limits from Desktop's own policies](#enforce-hooks-in-ssh-sessions).

The keys refuse a session in these cases:

* **Claude Code can't fetch your settings**: set [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/en/settings-reference#forceremotesettingsrefresh) to `true`. If the machine needs a proxy, [set it up for Claude Code](https://code.claude.com/docs/en/network-config.md) first, or no session can start there.
* **The session uses another provider, such as Amazon Bedrock**: set [`allowedProviders`](https://code.claude.com/docs/en/settings-reference#allowedproviders) to `["anthropic"]`, because these sessions don't fetch your settings

The keys also apply when someone runs Claude Code in a terminal on that machine. Sessions can still start if they use [credentials that don't fetch your settings](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability).

## Enforce hooks in SSH sessions

Set [hook](https://code.claude.com/docs/en/hooks.md) policy for SSH sessions in [managed settings](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy) on the remote machine, not on users' computers, because Claude Code in an SSH session reads that machine's managed settings.

The following conditions change which managed settings Claude Code applies on a remote machine and which limits from [Claude Desktop's own policies](https://code.claude.com/docs/en/desktop.md#device-management-policies) apply there, and one machine can meet both:

* **[Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), or an [MDM policy](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy) for Claude Code on the machine**: by default, Claude Code uses the [highest-ranked managed source that sets a policy key](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) and ignores other sources. Nearly any settings key counts as a policy key, so one preference in server-managed settings is enough for Claude Code to skip the machine's managed settings file or MDM policy.

  To make Claude Code apply every managed source, set [`managedSourcesBehavior`](https://code.claude.com/docs/en/settings-reference#managedsourcesbehavior) to `"merge"` in the highest-ranked source that you deploy. The machine's file can't opt itself into merging with a source above it. If the machine has an MDM policy, set the key there too, because a session can run without your server-managed settings. [Compose every managed source](https://code.claude.com/docs/en/managed-settings.md#compose-every-managed-source) says when merging is safe.
* **The machine itself has no managed settings file or MDM policy yet**: to keep Desktop's limits in effect, set the [`parentSettingsBehavior`](https://code.claude.com/docs/en/settings-reference#parentsettingsbehavior) key to `"merge"` in the managed settings that you add to the machine. Without that setting, limits that come from [Desktop's own policies](https://code.claude.com/docs/en/desktop.md#device-management-policies) can stop applying in Claude Code.

  If you also deliver server-managed settings, Claude Code reads the `parentSettingsBehavior` key from them alone in sessions that they govern. To have Desktop's limits apply in those sessions too, follow [Let an embedding host add policy](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy), which says what else the key lets through.

### Restrict hooks

To run only the hooks that your organization deploys, set the [`allowManagedHooksOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedhooksonly) key to `true` in managed settings on the remote machine. Then start a new session.

### Define a plugin's hook that blocks actions on a remote machine

For a plugin's hook to block actions in SSH sessions, define it in managed settings on each remote machine, because Claude Desktop [omits some plugins' hooks](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md#plugin-hooks-in-ssh-sessions) when copying plugins there.

> [!WARNING]
>
> None of the following steps makes the hook tamper-proof. It runs under each user's own login, so a user can get around it, and so can Claude where it's allowed to change that user's files. For a limit that users can't lift, use the machine's own accounts and permissions.

#### Copy a plugin's hook and scripts

A hook copied from a plugin needs its scripts on the remote machine, the plugin's [variables](https://code.claude.com/docs/en/plugins/components.md#environment-quoting-and-matching-mcp-tools) replaced, and any secret moved to a file:

**1. Copy the scripts and the hook**

Copy the scripts that the hook runs, and the files that they read, from the plugin to a folder on the remote machine. Install the programs that the scripts call, such as `python3` or `jq`. Copy the hook from the plugin's `hooks/hooks.json` file.

**2. Replace the plugin's variables in the scripts**

In the scripts, replace the plugin's [variables](https://code.claude.com/docs/en/plugins/components.md#environment-quoting-and-matching-mcp-tools), because a hook in settings doesn't get them:

* **`CLAUDE_PLUGIN_ROOT`**: use the new folder's path
* **`CLAUDE_PLUGIN_DATA`**: use a folder in each user's home directory, `$HOME`, and have the script create it. Don't let the hook's decision rest on files there, because users can change them.
* **`CLAUDE_PLUGIN_OPTION_<KEY>`**: use that option's value, unless it is a secret

**3. Keep secrets out of the scripts and the copied hook**

Keep a secret, such as a token, out of the scripts and the hook's command, which other users of the machine can read. Have the script read it from a file that only the people the hook applies to can read. Claude runs as those people, so it can read that file too: use a secret that you're willing to give them and Claude.

**4. Replace the plugin's variables in the copied hook**

In your copy of the hook, take out each argument that contains `${CLAUDE_PLUGIN_DATA}` or an option whose value is a secret. Have the script build the data folder's path from `$HOME` and read the secret from its file. Then replace `${CLAUDE_PLUGIN_ROOT}` with the new folder's path, and each remaining `${user_config.<key>}`, the hook's form of `CLAUDE_PLUGIN_OPTION_<KEY>`, with the option's value.

**5. Protect the programs that the hook calls**

Name each program by its full path, outside users' folders, in the scripts, in their first lines, and in the hook's command.

**6. Protect the folder that holds the copied scripts**

For every user that the hook applies to, grant permission to read the folder and run the scripts. Let only an administrator write to the folder, its contents, or its parent folders.

#### Add a hook copied from a plugin to managed settings

Add [the hook that you copied from a plugin](#copy-a-plugins-hook-and-scripts) to managed settings on the remote machine itself. Don't define the hook in [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md), because they also apply on computers that lack its scripts.

To add the hook and test it in Claude Desktop as a user that the hook applies to, follow these steps:

**1. Check how the managed settings combine**

Choose the managed settings file or Claude Code MDM policy for the hook, and confirm in [Enforce hooks in SSH sessions](#enforce-hooks-in-ssh-sessions) that Claude Code applies it.

**2. Add the hook to managed settings**

Add the hook to your chosen managed settings file or policy on the machine, and make sure that everyone the hook applies to can read the file.

The following example is for a Linux machine that had no managed settings before, so it also sets [`parentSettingsBehavior`](#enforce-hooks-in-ssh-sessions):

```json /etc/claude-code/managed-settings.json theme={null}
{
  "parentSettingsBehavior": "merge",
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/opt/claude-hooks/scripts/guard.sh"
          }
        ]
      }
    ]
  }
}
```

If the machine already has managed settings, merge only the `hooks` block into them.

**3. Make your copied script create a marker file**

To tell the new hook from the plugin's, have the copied script create a file in `$HOME` just before it blocks or changes the action.

**4. Test the hook**

Pick a user that the hook applies to, and make sure that the copied script's marker file isn't in that user's `$HOME` on the remote machine yet. Then start a new SSH session in Claude Desktop as that user. Try a harmless action that the hook should block or change.

**5. Check the result**

The test passes if you see these results:

* The action was blocked or changed
* The marker file is in `$HOME` on the remote machine

**6. Fix a failed test**

If the marker file is missing, the new hook didn't block or change the action. In [Copy a plugin's hook and scripts](#copy-a-plugins-hook-and-scripts), recheck the plugin's variables, the programs that the scripts call, and the permissions on the folder that you copied the scripts to. For other causes, see [Hook not firing](https://code.claude.com/docs/en/hooks-guide.md#hook-not-firing).

**7. Restore your script and delete its marker file**

When the test passes, undo the change to the script and delete that file.

**8. Block the action when the hook fails**

Then add `"onFailure": "block"` beside `"command"`, and [test the setting](https://code.claude.com/docs/en/hooks.md#block-the-action-when-a-hook-fails).

If you later start to deliver server-managed settings or a Claude Code MDM policy, go through the **Check how the managed settings combine** step and test the hook again.

## Let users create a machine from a command

To let users create a remote machine with your command-line tool and connect to it from Claude Desktop, add an [`sshHostCommands`](https://code.claude.com/docs/en/settings-reference#sshhostcommands) entry.

For an entry named `Dev box`, users see **Create Dev box** under **SSH** or **Other machines** in the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session). When a user selects **Create Dev box**, Desktop runs your command on the user's computer, saves an SSH connection to the host that the command prints, and connects. The item doesn't appear while [local sessions](#turn-off-local-sessions) are off, and it needs the version and account that the [settings reference](https://code.claude.com/docs/en/settings-reference.md#sshhostcommands) lists.

> [!WARNING]
>
> Desktop doesn't stop or delete machines. Each machine keeps running, and can keep costing money, until someone deletes it with your tool. A machine also remains if your command made it and Desktop didn't save its host.

### Write a command that creates a remote machine

To let users create a remote machine from Claude Desktop, set `command` in an `sshHostCommands` entry to the program and arguments that create the machine and [print its host](#output-that-desktop-reads-from-a-command).

How you name the program depends on the platform:

| To use | macOS and Linux | Windows |
| - | - | - |
| A program | A name on the `PATH` that the user's login shell exports, or an absolute path | The absolute path of an `.exe`, `.cmd`, or `.bat` file, from the drive letter. In JSON, write each backslash twice, or write `/`. |
| Shell syntax, such as pipes, variables, or quoted arguments | Put it in an executable script with a shebang (`#!`) line, and set `command` to its absolute path | Put it in a `.cmd` or `.bat` file, which Desktop runs through `cmd.exe` |

Write the command to fit Desktop's limits on path quoting, terminal input, and run time:

* **A path with a space**: put the path in single quotes. Quotes, single or double, require Claude Desktop v4.16336.0 or later, and work only around the program's path.
* **No terminal**: Desktop starts the program without a terminal or input. If the program needs users to sign in, have them sign in from a terminal first.
* **Time limit**: Desktop stops the program after 10 minutes

To try an entry before you distribute it, add it to `~/.claude/settings.json` on your computer (`%USERPROFILE%\.claude\settings.json` on Windows).

The following example, for macOS and Linux, adds an `sshHostCommands` entry named Dev box. The command `acme-dev create` stands for your tool, and `~/project` is the folder that Desktop selects on each machine that the command makes:

```json ~/.claude/settings.json theme={null}
{
  "sshHostCommands": [
    {
      "id": "devbox",
      "name": "Dev box",
      "command": "acme-dev create",
      "startDirectory": "~/project"
    }
  ]
}
```

#### Output that Claude Desktop reads from an `sshHostCommands` command

The command in your `sshHostCommands` entry must print the host to connect to on standard output in one of these formats, print nothing else there, and exit with code 0:

* **One line**: `host` or `user@host`, written like the `ssh_host` parameter in [an SSH link](#share-links-that-open-an-ssh-session)
* **One JSON object**: a required `sshHost` and an optional numeric `sshPort`, such as `{"sshHost": "dev@devbox-1234.example.com", "sshPort": 2222}`. Add `startDirectory` to replace the `startDirectory` in your `sshHostCommands` entry.

### Host keys and reused host names

Keep host key checking on for the hosts that your `sshHostCommands` command makes, and keep a `known_hosts` file for them. If `StrictHostKeyChecking` is `no` or `accept-new` and nothing records the key, users can connect to a different machine without a warning when your tool reuses a host name.

> [!WARNING]
>
> Claude Desktop can connect on its own, with nobody at the computer, to a machine that a command made. If your tool gives an old host name to a new machine, a message that a user sent while the host was unreachable can go to that new machine. Have users [stop using a machine](#stop-using-a-machine) before your tool deletes it.

### Stop using a machine

Before you delete a machine that an [`sshHostCommands`](https://code.claude.com/docs/en/settings-reference#sshhostcommands) entry created, have users follow these steps to stop Claude Desktop from connecting to it automatically:

**1. Archive the machine's sessions**

In the sidebar, [archive each session](https://code.claude.com/docs/en/desktop.md#archive-a-session) whose [details panel](https://code.claude.com/docs/en/desktop.md#see-session-details) shows the machine's host. Leave those sessions archived.

**2. Replace or remove the machine's connections**

If this is the newest machine that the `sshHostCommands` entry created, Desktop keeps it as that entry's SSH connection, so do one of the following:

* Create another machine
* Remove the `sshHostCommands` entry. If an administrator deployed it, ask that administrator to remove it.

Delete any remaining SSH connection to the machine in Desktop, or remove the connection's [`sshConfigs`](https://code.claude.com/docs/en/settings-reference#sshconfigs) entry.

**3. Restart Desktop**

Quit and reopen Desktop, which closes its connection to the machine.

After you remove an `sshHostCommands` entry or change its `id`, the sessions on its machines remain, so Desktop can still connect to those machines. Each user still has to archive their own sessions.

### Deploy `sshHostCommands` to your team

To deploy [`sshHostCommands`](https://code.claude.com/docs/en/settings-reference#sshhostcommands) to your team, set the key in Claude Code's mobile device management (MDM) policy or managed settings file [on each computer](#where-the-settings-go). Claude Desktop ignores the key in server-managed settings.

Before you deploy, set the path of the program that your `sshHostCommands` entry runs and check these settings keys:

* **Program path**: use the program's full path in the entry's `command` field. Deploy one entry to Windows computers and another to macOS and Linux computers.
* **`sshHostAllowlist`**: if you set this key, add a pattern that matches the hostname of every machine that your entry's command creates. To find that hostname, run `ssh -G <host>` on a user's computer, where `<host>` is a host that your command prints, and read the `hostname` line. Before Claude Desktop v18.35363.0, also add a pattern that matches the host that your command prints, without `user@`.
* **[`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization)**: to allow only your entries and turn off users' own, set this key to `["hooks"]`, or add `"hooks"` to the array if you already set the key. It can also stop Claude Code hooks from user, project, and local settings, [depending on your other managed sources](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources).
* **`disableAllHooks`**: if you disable hooks with this key, you turn off your `sshHostCommands` entries too

After you deploy, [check the environment selector](#check-that-your-settings-applied) on a test computer. You see one of these results under **SSH** or **Other machines**:

* **An item named after your entry, such as Create Dev box**: users can select it to create a machine and connect
* **A gray item**: hover over it to see the reason
* **No item**: check [where you put the key](#where-the-settings-go), that [local sessions are on](#turn-off-local-sessions), and that `sshHostAllowlist` isn't empty. Also check that the test computer meets the version and account requirements listed for [`sshHostCommands`](https://code.claude.com/docs/en/settings-reference#sshhostcommands) in the settings reference.

## Share links that open an SSH session

To open Claude Desktop's page for starting a new session on an SSH host, set `ssh_host` to that host in a `claude://code/new` link. SSH links require Claude Desktop v2.110.0 or later.

The following link names the host `build.example.com`, port 2222, and the folder `/srv/payments`, and prefills a prompt:

```text theme={null}
claude://code/new?ssh_host=build.example.com&ssh_port=2222&ssh_folder=/srv/payments&q=Investigate%20the%20failed%20deploy
```

An SSH link takes these parameters, of which only `ssh_host` is required:

| Parameter | Value |
| - | - |
| `ssh_host` | `host` or `user@host`, written as in the **SSH host** field. In a link for several people, omit the username so each person logs in under their own account. An alias from `~/.ssh/config` works only for people who have that entry. |
| `ssh_port` | A port number from 1 to 65535 |
| `ssh_folder` | A folder on the remote machine. Start it with `/` or `~/`, or use `~`. |
| `q` | URL-encoded text for the prompt box |

Anyone can write a link, so Desktop limits what a link does:

* **Confirmation**: Desktop asks the user to confirm before it selects the connection
* **The prompt**: Desktop fills in the prompt, in place of any text that the user hasn't sent, and doesn't send the prompt. A leading `!` and an `@` file mention are plain text there. A leading `/` can still make the prompt a command, which runs only if the user sends it.
* **SSH host allowlist**: a link doesn't bypass the [`sshHostAllowlist`](#restrict-which-ssh-hosts-users-can-connect-to) key, which Desktop checks when it connects

Tell the people who open your links to check the host and folder before they confirm, and the prompt and the selected environment before they send.

## Related resources

* [SSH sessions in Claude Desktop](https://code.claude.com/docs/en/desktop-ssh.md)
* [Troubleshoot SSH sessions](https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md)
* [Managed settings](https://code.claude.com/docs/en/managed-settings.md)
