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

# Troubleshoot SSH sessions in Claude Desktop

> Fix SSH connections that fail and SSH sessions that stop in Claude Desktop. Find the message that Desktop shows, then follow the steps for it.

If an [SSH session](https://code.claude.com/docs/en/desktop-ssh.md) in Claude Desktop fails to connect or stops, follow any instructions that you see in the message. If you see no instructions, or the message appears again, [look up what it means](#find-your-message).

> [!NOTE]
>
> If you see `Blocked by policy` or a message about your organization's settings, send your organization's administrator the message and a link to [SSH for administrators](https://code.claude.com/docs/en/desktop-ssh-admin.md).
>
> If your organization runs Desktop on a third-party provider, such as Amazon Bedrock, some causes and steps differ, so also see the [third-party SSH guide](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions).

## Find your message

To find your message's section, search this page for the error's title or the short reason after `Connection failed:`. If your message names a host, replace that name with `<host>` in your search.

If no section matches, start with one of the following:

* **An error titled `Couldn’t connect to <host>`**: if the error mentions a host key, see [Changed or untrusted host key](#changed-or-untrusted-host-key). Otherwise, [try the connection in a terminal](#try-an-ssh-connection-in-a-terminal).
* **`Connection failed:` with a short reason, or only `Connection failed`**: [try the connection in a terminal](#try-an-ssh-connection-in-a-terminal)
* **A session stopped**: see [Stopped sessions](#stopped-sessions)

## Connection failures

To read the full error after a connection fails, select **View details** on the error card, or open **Technical details** under the **Test connection** button.

### No answer from the remote machine, or an unknown host name

These messages mean that your computer couldn't open an SSH connection to the remote machine:

* `Host did not respond`, or `<host> didn’t respond in time`
* `Host unreachable`, or `Couldn’t reach <host>`
* `Host name not found`, or `Couldn’t find <host>`
* `Connection refused`, or `The connection to <host> was refused`
* `Connection timed out`, `Network error`, `SSH handshake failed`, or `Host closed the connection`

If the machine takes more than 30 seconds to respond, or you reach it through a [jump host or a `ProxyCommand`](https://code.claude.com/docs/en/desktop-ssh#use-your-ssh-configuration), see [Timeouts and jump host failures](#timeout-through-a-jump-host). Otherwise, or if you still see the message, [try the connection in a terminal](#try-an-ssh-connection-in-a-terminal).

### Try an SSH connection in a terminal

To see whether a connection also fails outside Claude Desktop, run `ssh` in a terminal on your computer. On Windows, use PowerShell, because Desktop doesn't use the `ssh` in Git Bash or WSL.

If you see an `ssh` command under **View details** in the error, run that command.

Otherwise, build the command from the connection's settings:

**1. Open the connection's settings**

Open the [environment selector](https://code.claude.com/docs/en/desktop.md#start-a-session), hover over the connection under **SSH** or **Other machines**, and click the gear icon. If you see **Edit connection…**, select it.

**2. Run ssh with your values**

Run `ssh -v` with `-i` and the **SSH key (optional)** value, `-p` and the **SSH port** value, then the **SSH host** value, as in this example:

```bash theme={null}
ssh -v -i ~/.ssh/id_ed25519 -p 2222 devbox
```

If the key or port field is empty, omit `-i` or `-p`.

The `ssh` command has one of the following results:

* **`ssh` connects**: check whether you use one of the [SSH setups that work in a terminal but not in Claude Desktop](#connections-that-work-in-a-terminal-only)
* **`ssh` asks or warns about the host key**: [check the host key](#check-the-host-key-from-a-terminal) before you answer
* **`ssh` isn't found in PowerShell**: follow the step that installs Microsoft's OpenSSH client under [`ProxyJump`, Kerberos, and host key check messages on Windows](#proxyjump-certificates-and-kerberos-on-windows)
* **`ssh` fails too**: send the output to the remote machine's administrator or your network administrator

### Refused login

These messages mean that the remote machine refused your login:

* **`SSH key not accepted`, or `Check your username and SSH key for <host>`**: in the [connection's settings](#open-the-connections-settings), set **SSH host** to the `user@hostname` or `~/.ssh/config` name that you type after `ssh`. Set **SSH key (optional)** to any key file that you pass with `-i`.
* **`Password or code not accepted`, or `Sign in to <host> again`**: sign in again

If the machine still refuses the login, send its administrator your username, the [`ssh -v`](#try-an-ssh-connection-in-a-terminal) output, and the fingerprint of any key that you sign in with. To print the fingerprint, run `ssh-keygen -l -f ~/.ssh/id_ed25519.pub` in a terminal on your computer, replacing `~/.ssh/id_ed25519.pub` with your own key file.

### Timeouts and jump host failures

If you see `Proxy or jump host didn’t connect` or `Check the proxy or jump host for <host>`, select **View details** to read the jump host's or `ProxyCommand`'s output. If the output doesn't show the cause, [try the connection in a terminal](#try-an-ssh-connection-in-a-terminal).

Desktop can show `Change how you reach <host>’s jump host`, or a jump host that you reach through a `ProxyCommand` can ask for a password or code. In either case, replace or rewrite `ProxyCommand` in your computer's `~/.ssh/config`:

* **Switch to `ProxyJump`**: replace the `ProxyCommand` line with `ProxyJump <jump host>`
* **Keep `ProxyCommand`**: write the command as `ssh -W %h:%p <jump host>`, using `ssh` and not its absolute path. Move any other option, such as `-i` or `-o`, into the jump host's own `Host` entry.

If a connection times out, for example with `Connecting to <host> timed out`, increase `ConnectTimeout`:

**1. Choose a value for ConnectTimeout**

Jump host, `ProxyCommand`, and slow connections need these `ConnectTimeout` values:

* **You connect through a jump host or a `ProxyCommand`**: more than 90 seconds. Add any time that the jump host waits for you, such as for an approval on your phone.
* **The remote machine takes more than 30 seconds to respond**: more than its response time, because Desktop's default `ssh` timeout is 30 seconds

**2. Set ConnectTimeout**

In `~/.ssh/config` on your computer, set `ConnectTimeout` in the remote machine's `Host` entry. If you entered `user@hostname` in the **SSH host** field, name the entry `Host hostname`. Keep the entry above any `Host *` entry that sets `ConnectTimeout`, because `ssh` uses the first value that it finds for a host.

This example uses a jump host and a 120-second timeout:

```text theme={null}
Host devbox
  HostName devbox.internal.example.com
  User alice
  ProxyJump bastion.example.com
  ConnectTimeout 120
```

**3. Restart Desktop**

Quit and reopen Desktop.

If the remote machine itself waits at login for an approval on your phone, you have at most 75 seconds to approve, however high you set `ConnectTimeout`.

### Changed or untrusted host key

These messages mean that Claude Desktop refused the [host key](https://code.claude.com/docs/en/desktop-ssh.md#check-a-remote-machines-host-key) that a machine presented:

* `Host key changed or not trusted` or `Host key changed`
* `<host>’s host key is not trusted` or `<host>’s host key has changed`
* `SSH host key verification failed` or `Host denied (verification failed)`

> [!WARNING]
>
> A machine that was rebuilt or reinstalled presents a new key, and so does something that intercepts the connection. If you've connected before and nothing changed on the machine, don't connect.

Check the key before you connect again:

* **Desktop shows a Review new key button**: select it, and [compare](https://code.claude.com/docs/en/desktop-ssh.md#check-a-remote-machines-host-key) the fingerprint that Desktop shows with the machine's own. If they match, select **Trust new key**, which replaces every key saved for that host. Otherwise, select **Cancel** and don't connect. If someone else manages the machine, tell them which fingerprint Desktop showed you.
* **Desktop names a command or a setting**: trust a key only if its fingerprint [matches the machine's own](https://code.claude.com/docs/en/desktop-ssh.md#check-a-remote-machines-host-key), and do what Desktop says
* **Desktop shows no button, command, or setting, shows `Couldn’t show the new key`, or refuses the key again**: [check the key from a terminal](#check-the-host-key-from-a-terminal)

#### Check the host key from a terminal

To see what `ssh` says about the host key, [connect in a terminal](#try-an-ssh-connection-in-a-terminal) on your computer. Read which machine `ssh` names in its message, because the key can belong to a jump host between your computer and the remote machine.

The following are some ways that `ssh` responds to the host key:

| What `ssh` does | What to do |
| - | - |
| Asks whether to continue connecting | [Compare](https://code.claude.com/docs/en/desktop-ssh.md#check-a-remote-machines-host-key) the fingerprint that `ssh` shows with that machine's own. Answer `yes` only if they match. If they differ, or you can't check, don't connect. |
| Warns that the host key has changed | [Compare](https://code.claude.com/docs/en/desktop-ssh.md#check-a-remote-machines-host-key) the warning's fingerprint with that machine's own. If they differ, or you can't check, don't connect. Only if they match, find `Offending <type> key in <file>:<line>` in the warning, open that file in a text editor, and delete that line. Then run `ssh` again. |
| Refuses an unknown host key, without asking | Get that machine's `known_hosts` line from whoever manages it, not over the connection that you're checking. Add the line to your `known_hosts` file, with the name from `ssh`'s message as the line's hostname, and run `ssh` again. |
| Logs in, or asks for a password, without a question about the key | Don't enter a password. [Check the keys that `ssh` already trusts](#check-the-keys-that-ssh-already-trusts). |

Once `ssh` accepts a key that you checked, try again in Claude Desktop. If Desktop refuses the key again, [get Desktop's logs](#get-claude-desktops-logs).

#### Check the keys that `ssh` already trusts

Rerun the same `ssh` command with `-v -S none` added, and don't enter a password. In its output, a `Server host key:` line shows a fingerprint, and the next `Host '<name>' is known` line names the machine that it belongs to. [Compare](https://code.claude.com/docs/en/desktop-ssh.md#check-a-remote-machines-host-key) each fingerprint that you find with that machine's own.

* **A jump host has no `Server host key:` line**: run `ssh -v -S none <jump host>` too, and compare that fingerprint in the same way.
* **A fingerprint doesn't match, or you can't check it**: don't connect again. Remove the saved key: under `Host '<name>' is known`, the line `Found key in <file>:<line>` names the file that contains it. Run `ssh-keygen -R "<name>" -f <file>`. If you keep host keys in more than one file, remove the key from each. If you can't change a file, tell whoever manages your computer.
* **Every fingerprint matches**: retry in Desktop. If Desktop refuses the key again, [get Desktop's logs](#get-claude-desktops-logs).

### Old encryption methods and `Incompatible SSH server`

If an SSH server or your own key uses an old encryption method, you see the warning `Claude may stop connecting to <host>` or the error `Incompatible SSH server`. To see which method it is, select **Details** in the warning or **View details** in the error.

Make the change for that method, then quit and reopen Claude Desktop:

* **`SSH key exchange`, or `no matching key exchange method`**: update OpenSSH on the server, or on the jump host if the text says `jump host`. Check that machine's `sshd_config` and the files in `/etc/ssh/sshd_config.d/`. Add `ecdh-sha2-nistp521`, which Claude Desktop accepts, to each `KexAlgorithms` line whose list doesn't start with `-`. If you edited any, reload `sshd`.
* **`SSH key type ssh-dss (DSA)`**: your SSH agent signs in with a DSA key. Add a new key, and leave the DSA key where it is, including in the agent, which may have your only copy. In PowerShell on your Windows computer:

  1. To create a key, run `ssh-keygen -t ecdsa -b 384` and accept the default file name. If it asks whether to overwrite a file, enter `n`, and use your existing `id_ecdsa` key for the next steps.
  2. To load the key into the SSH agent, run `ssh-add`.
  3. To add the key to each Linux or macOS server that you reach with the DSA key, run this command. Replace `<host>` with the connection's **SSH host** value. If the connection has an **SSH port** value, add `-p <port>` before the host. On a Windows server, add the line in `id_ecdsa.pub` to the account's `authorized_keys` file instead.

     ```powershell theme={null}
     cat ~/.ssh/id_ecdsa.pub | ssh -o PubkeyAcceptedKeyTypes=+ssh-dss <host> "(echo; cat) >> .ssh/authorized_keys"
     ```
  4. To check the new key, run `ssh <host>`, with the same `-p <port>` if you used it in step 3. If you're signed in without entering your account's password, the key works.

  The warning may stay until Claude Desktop ends support for DSA keys. From then on, it uses the new key.
* **`no matching` followed by `host key type`, `cipher`, or `MAC`**: ask the server's administrator to update its SSH server

### Remote setup failure after SSH login

These messages mean that the SSH login worked, but Claude Desktop couldn't copy Claude Code to `~/.claude/remote/` on the remote machine or start it there:

* `Remote setup failed` or `Setup didn’t finish`
* `Couldn’t set up Claude Code on <host>` or `Claude Code won’t start on <host>`

These codes, shown in square brackets in the message, have their own steps:

* **`[CLI_UNRESPONSIVE]`**: wait a minute, then try again
* **`[LINE_NOT_RUN]`**: do the checks that the message names. If a `ForceCommand` wrapper, a command filter, or a session recorder refuses Desktop's commands before your shell runs them, ask the machine's administrator to let your account's commands through unfiltered.

For any other message, check the [remote machine requirements](https://code.claude.com/docs/en/desktop-ssh.md#remote-machine-requirements).

If you see the message again, or it only says to try again or ask the machine's administrator, send that administrator the full message, code included, and [Desktop's logs](#get-claude-desktops-logs).

## Stopped sessions

To continue a stopped task, see [Continue a task when you come back](https://code.claude.com/docs/en/desktop-ssh.md#continue-a-task-when-you-come-back).

### Error cards in a session

Some error cards in an SSH session report a stopped session, a missing conversation, a lost connection, or a folder that macOS can block:

| Card title | What it means | What to do |
| - | - | - |
| `Session was interrupted` | The session stopped, for example because the Claude Code process on the remote machine ended | Select **Try again** or send `continue`, unless the card says to send your message again |
| `<host> doesn’t have this conversation` | Claude Code didn't find the conversation's [saved history](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored), which is under `~/.claude/projects/` on the remote machine by default | Restore `~/.claude/projects/` if it's missing for your SSH user, for example by mounting the home directory, then select **Try again**. If you select **Start fresh**, the session can't return to the earlier conversation. |
| `Lost connection to Claude Code on <host>` | Claude Desktop can't tell whether Claude Code's work on the remote machine is still in progress | If the work must not run twice, first check on the remote machine whether it has finished. If you select **Continue here anyway**, Claude Code can repeat that work. Don't run `claude --resume` for the conversation on the remote machine, because the conversation's Claude Code process may still be running. |
| `Couldn’t access this folder`, or `Couldn’t open this path` when you browse for a folder, on a macOS remote machine | macOS can keep SSH logins out of folders under `~/Desktop`, `~/Documents`, and `~/Downloads` | Move the project out of `~/Desktop`, `~/Documents`, or `~/Downloads` to another folder in your home directory. Alternatively, an administrator of that Mac can turn on [**Allow full disk access for remote users**](https://support.apple.com/guide/mac-help/mchlp1066/mac) under **System Settings > General > Sharing > Remote Login**. That setting gives every remote user full access to the disk on that Mac. |

If the same card keeps coming back, [get Desktop's logs](#get-claude-desktops-logs).

### Task stopped while you were away

While Claude Desktop is disconnected, a task can stop or wait, for example:

* **Claude Code's sign-in on the remote machine expired**: the task waits until Desktop reconnects, or stops with `Claude Code on <host> stopped when its sign-in ended`. To avoid this next time, follow [Keep a task running overnight](https://code.claude.com/docs/en/desktop-ssh.md#keep-a-task-running-overnight).
* **Claude needs an approval or an answer from you**: to have Claude ask less often, see [Reduce permission prompts and questions](https://code.claude.com/docs/en/desktop-ssh.md#reduce-permission-prompts-and-questions)

To continue a task that stopped while you were away, open its session, then select **Try again** or send a message in the task's conversation.

> [!WARNING]
>
> If you continue a conversation from a terminal on the remote machine, don't run `claude --resume` for it while its Claude Code process is still running. Both processes then write to the same conversation. If you aren't sure, add the `--fork-session` flag, which continues in a copy of the conversation. Both processes still work on the same files.

### Reconnect after sleep or a network loss

If you see `Can’t reach <host>, and automatic retries have stopped.`, select **Retry**. If **Retry** fails, [check whether `ssh` also fails in a terminal and follow the step for your result](#try-an-ssh-connection-in-a-terminal).

## SSH works in a terminal but not in Claude Desktop

The following SSH setups can work with `ssh` in a terminal and still fail to connect or work differently in Claude Desktop:

* [`ProxyJump`, SSH certificates, or Kerberos, on Windows](#proxyjump-certificates-and-kerberos-on-windows)
* [A `ProxyCommand` that needs shell variables or AWS credentials, on macOS or Linux](#shell-variables-and-aws-credentials-in-a-proxycommand)
* [A `RemoteCommand` that enters a container](#sessions-in-a-container)
* [Port forwarding](#reach-a-port-on-the-remote-machine)
* [A macOS remote machine that connects to other devices on its local network](#no-route-to-host-on-a-macs-local-network)

If you don't use any of these setups, [get Desktop's logs](#get-claude-desktops-logs) to troubleshoot the connection.

### `ProxyJump`, Kerberos, and host key check messages on Windows

If you see one of these messages on Windows, Claude Desktop is connecting with its own built-in SSH client instead of Microsoft's OpenSSH client:

* `ProxyJump isn’t supported`, or `<host> needs a jump host, which Claude can’t use here`
* `Kerberos isn’t supported`, or `<host> needs Kerberos, which Claude can’t use here`
* `Host key can’t be checked`, or `Claude can’t check <host>’s key here`

The built-in client also ignores some settings in your SSH config, such as the `CertificateFile` setting.

To connect through Microsoft's OpenSSH client, follow these steps:

**1. Replace a Microsoft Store install**

If you installed Desktop from the Microsoft Store, install it with the download buttons on the [Desktop page](https://code.claude.com/docs/en/desktop.md) so that Desktop can use Microsoft's OpenSSH client.

**2. Check the OpenSSH client's version**

In PowerShell, run `ssh -V`. You need `OpenSSH_for_Windows_` and 9.4 or later in the output.

**3. Install or update the client**

If the output shows anything else, add the **OpenSSH Client** optional feature in Windows and install pending Windows updates, or install [Microsoft's newer OpenSSH build](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/upgrade-in-box-openssh-to-latest-openssh-release).

Then quit and reopen Desktop.

If you see the same message again and someone else manages your Windows computer, send them [Desktop's logs](#get-claude-desktops-logs).

### `Proxy program not found`, or a `ProxyCommand` that works only in a terminal

On macOS and Linux, a `ProxyCommand` can work in your terminal and fail in Claude Desktop. It can lack an environment variable that your login shell doesn't export when Desktop starts. Export the variable in a shell startup file, such as `~/.zshrc`, then quit and reopen Desktop.

You can fix proxy program and AWS CLI errors on macOS and Linux in the following ways:

* **`Proxy program not found`, or `Install <host>’s proxy program, or fix its path`**: give the program's full path in the `ProxyCommand`, or export a `PATH` that includes its folder
* **`You must specify a region` or `Unable to locate credentials` from the AWS CLI**: if your shell exports `AWS_SESSION_TOKEN`, `AWS_SECURITY_TOKEN`, or `AWS_CREDENTIAL_EXPIRATION`, the `ProxyCommand` doesn't get the shell's AWS credentials, `AWS_REGION`, or `AWS_PROFILE`. In the `aws` command of your `ProxyCommand`, name a profile with `--profile`. The profile in `~/.aws/config` has to set a region and get credentials without input from you, such as with `credential_process`.

### Sessions in a container

To run a session inside a container that publishes no SSH port, connect with a `ProxyCommand`. If the `~/.ssh/config` entry that you connect with uses `RemoteCommand` to enter a container, the session runs on the machine that `ssh` logs in to, not in the container.

The following `~/.ssh/config` entry starts an SSH server in the container for each connection. Replace the Docker container `devbox`, its user `dev`, and the machine `build.example.com` with your own:

```text theme={null}
Host devbox-container
  User dev
  ProxyCommand ssh build.example.com docker exec -i devbox /usr/sbin/sshd -i
```

If your entry for `build.example.com` sets `RemoteCommand` or `RequestTTY`, take both out. After that, `ssh build.example.com` opens a shell on that machine, not in the container.

The container needs the OpenSSH server and a host key that persists across image rebuilds, and `ssh` must log in as the container user (`dev` here) without prompting you. Run `ssh devbox-container` in a terminal on your computer. Fix what it reports, and run it again until it opens a shell in the container without a prompt:

* **`ssh` reports `Cannot execute command-line and remote command.` or `Bad packet length`**: your entry for `build.example.com` still sets `RemoteCommand` or `RequestTTY`
* **`ssh` reports `Connection closed by UNKNOWN port 65535`**: to test the container's SSH server setup, run `ssh build.example.com docker exec devbox /usr/sbin/sshd -t` in the same terminal.
  * If it prints `Missing privilege separation directory: /run/sshd`, create that folder in the container.
  * If it prints `no hostkeys available` and the container has host keys, add `-u root` after `exec` in this command and in the entry.

Then enter `devbox-container` in the **SSH host** field.

### Reach a port on the remote machine

To open a dev server on the remote machine in your browser, forward its port in a terminal on your computer. Claude Desktop leaves port forwarding off on its connection to the remote machine.

This example forwards port 3000 on a remote machine that you reach with `ssh devbox`:

```bash theme={null}
ssh -N -L 3000:localhost:3000 devbox
```

Once connected, the command prints nothing. Leave it running, and open `http://localhost:3000`. If you need to specify an SSH port or a key to connect to the remote machine, pass the port with `-p` or the key with `-i`. If `ssh` prints `open failed: administratively prohibited`, ask the machine's administrator to enable `AllowTcpForwarding` in `sshd_config`.

### `No route to host` on a Mac's local network

On a macOS remote machine, macOS can block your session from the Mac's local network. A command that connects to another device on that network then fails with `No route to host`, even though it works over `ssh` in a terminal.

To let the session reach the network, ask an administrator of that Mac to [add the network to the Mac's allowed local networks](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy), then restart the Mac. Every program on the Mac can then reach that network. The setting requires macOS 15.5 or later.

## API, proxy, and certificate errors

Set the [proxy and CA variables](https://code.claude.com/docs/en/network-config.md) in `~/.claude/settings.json` on your Linux remote machine if it needs a proxy or CA certificate and you see one of these messages:

* `The connection from <host> to the API failed`
* `Claude Code on <host> couldn’t verify the API connection’s certificate`

An SSH session can start without the proxy and CA variables that you set in these files:

* `/etc/profile`
* `~/.profile`
* `~/.bash_profile`
* `~/.zprofile`
* `~/.zshrc`

Keep any keys already in `settings.json` when you add the variables.

This example sets a proxy and a [CA certificate file](https://code.claude.com/docs/en/network-config.md#custom-ca-certificates):

```json theme={null}
{
  "env": {
    "HTTPS_PROXY": "http://proxy.example.com:8080",
    "NODE_EXTRA_CA_CERTS": "/etc/ssl/certs/example-ca.pem"
  }
}
```

Then resend your message to Claude. If it still fails, start a new session. If the new session fails too, check whether [another file sets a proxy or CA variable](#change-a-variable-that-the-remote-machine-sets-elsewhere).

### Change a proxy or CA variable set outside `settings.json`

A session can still fail after you [add the variables to `settings.json`](#api-proxy-and-certificate-errors), or show `The proxy setting isn’t a valid URL`. Another file on your Linux remote machine may then set the same variable. That file's value can [take precedence](https://code.claude.com/docs/en/settings-reference.md#how-env-values-interact-with-your-shell) over the one in `settings.json`. To change the value in that file, follow these steps:

**1. List the remote machine's environment variables**

In a terminal on your computer, run `ssh devbox env`, with your own host in place of `devbox`.

**2. Change the variable**

If the output shows a proxy or CA variable, change it in the file that sets it, such as `~/.zshenv`, `/etc/environment`, or `~/.bashrc` on the remote machine.

**3. Stop Desktop's helper program so that sessions get the new value**

This step interrupts your running tasks. Quit Desktop and end the processes of the helper program that Desktop runs on the remote machine, as in the [steps that remove it](https://code.claude.com/docs/en/desktop-ssh-admin.md#remove-desktops-helper-and-claude-code-for-one-user). Stop before the step that deletes the `~/.claude/remote/` folder.

## MCP servers that are missing or wait for sign-in

If an MCP server from `claude_desktop_config.json` is missing from an SSH session or doesn't start there, enter `/mcp` in the prompt box to open the **MCP servers** dialog. Select the server in the dialog and read its status line to see why.

### Sign in to an MCP server on an SSH host

To sign in to an MCP server whose status line reads `Needs a browser sign-in on <host>.`, get the server's sign-in link from a terminal on the remote machine. Then open the link in a browser on your computer.

The following steps are for a Linux remote machine and an MCP server whose entry in your computer's `claude_desktop_config.json` runs [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) without an `env` block:

**1. Stop your server's mcp-remote processes**

In a terminal on the remote machine, list your `mcp-remote` processes:

```bash theme={null}
pgrep -u "$(id -un)" -af '^[^ ]*node [^ ]*/mcp-remote '
```

If any lines contain your server's URL, run `kill` with the PID at the start of each one.

**2. Run the server's command**

In the same terminal, run your server's command from `claude_desktop_config.json`, as in this example, and leave it running:

```bash theme={null}
npx mcp-remote https://mcp.example.com/mcp
```

**3. Approve the sign-in**

In your computer's browser, open the link printed under `Please authorize this client by visiting:` and approve the sign-in. When the browser redirects to an `http://localhost:` URL, copy the full URL and ignore any page load error.

**4. Send the localhost URL to mcp-remote**

In a second terminal on the remote machine, run this command, which shows no prompt, then paste the `http://localhost:` URL and press **Enter**:

```bash theme={null}
read -r url && printf 'url = "%s"\n' "$url" | curl --noproxy localhost -K -
```

The output includes `Authorization successful!`.

**5. Reconnect the server**

Press `Ctrl+C` in the first terminal. Then enter `/mcp` in Desktop's prompt box and select **Reconnect** in the server's row.

## Plugin hooks that don't run in an SSH session

When Claude Desktop copies a plugin to the remote machine, it can omit the plugin's [hooks](https://code.claude.com/docs/en/hooks.md), and those hooks don't run in SSH sessions. For example, Desktop omits them when your computer or the remote machine runs Windows.

> [!WARNING]
>
> If your organization relies on a hook to block actions, ask your administrator to [define the hook on the remote machine](https://code.claude.com/docs/en/desktop-ssh-admin.md#define-a-guardrail-hook).

You can make a plugin's hooks run in the following ways:

* **You see `<plugin> runs without its hooks on <host>` with a step to take**: follow the step, then start a new session
* **You see `A hook of the "<plugin>" plugin gave no usable answer`**: on the remote machine, install the programs that the hook's command calls, such as `python3` or `jq`
* **The plugin comes from your organization**: ask your organization's administrator to [define the hook on the remote machine](https://code.claude.com/docs/en/desktop-ssh-admin.md#define-a-guardrail-hook)
* **Any other plugin, unless your organization relies on its hook to block actions**: [install the plugin on the remote machine](#install-a-plugin-on-the-remote-machine). If your organization [limits hooks](https://code.claude.com/docs/en/desktop-ssh-admin.md#restrict-hooks-in-ssh-sessions), ask your administrator to [add the hook to managed settings](https://code.claude.com/docs/en/desktop-ssh-admin.md#define-a-guardrail-hook) instead.

### Install a plugin on the remote machine

To run a plugin's hooks in SSH sessions, [install the plugin](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin) in a terminal on the remote machine, from the plugin marketplace that you used on your computer. If the terminal doesn't find the `claude` command, [install Claude Code](https://code.claude.com/docs/en/setup.md#install-claude-code) on that machine first, because the Claude Code that Desktop installs there isn't on your `PATH`. Then start a new session and check that the hook runs.

## Get Claude Desktop's logs

To get `ssh.log`, Desktop's record of its SSH connections, open **Help > Troubleshooting** and select the item for your system:

* **macOS**: **Show Logs in Finder**
* **Windows**: **Show Logs in File Explorer**
* **Linux**: **Show Logs in File Manager**

Desktop saves a zip file of its logs in your Downloads folder.

> [!WARNING]
>
> Look through the files before you send them, because they can include names and other details from your environment.

Send the zip file to whoever manages the remote machine, and tell them which host failed and when, because the logs may not name the host. If you manage the machine yourself, see [Still stuck?](https://code.claude.com/docs/en/desktop.md#still-stuck).

## Related resources

* [SSH sessions in Claude Desktop](https://code.claude.com/docs/en/desktop-ssh.md)
* [Manage SSH sessions for your organization](https://code.claude.com/docs/en/desktop-ssh-admin.md)
* [SSH sessions with a third-party provider](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)
