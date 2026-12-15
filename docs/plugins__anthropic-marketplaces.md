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

# Anthropic's marketplaces

> Get Anthropic's official plugin marketplace for Claude Code, browse its plugins, and move off the deprecated marketplaces.

Anthropic's official plugin marketplace for Claude Code is a catalog of plugins in the [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) GitHub repository. When you install a plugin from it in a Claude Code session, you type the marketplace's name after `@`, as in `/plugin install commit-commands@claude-plugins-official`.

> [!NOTE]
>
> These cases are covered on other pages:
>
> * **How to install a plugin**: see [Install plugins](https://code.claude.com/docs/en/plugins/install.md)
> * **A failed install**: see [Troubleshoot plugins](https://code.claude.com/docs/en/plugins/troubleshooting.md)

Go to the part of the page you need:

* To keep using a plugin from the community marketplace, see [Deprecated `claude-community` marketplace](#add-the-community-marketplace).
* To find a plugin in the official marketplace, see [Find plugins in the official marketplace](#find-plugins-in-the-official-marketplace).

## Anthropic's marketplaces

A marketplace is a catalog of plugins that a repository defines in its `.claude-plugin/marketplace.json` file. Besides the official `claude-plugins-official` marketplace, Anthropic publishes topic-specific marketplaces, such as `anthropics/skills` and `anthropics/knowledge-work-plugins`, which you add in a Claude Code session with `/plugin marketplace add <owner>/<repo>`.

Claude Code adds the official marketplace the first time you start an interactive terminal session, unless a [managed policy](https://code.claude.com/docs/en/plugins/org.md#allow-the-official-marketplace-and-your-own) or the `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` variable blocks it. If the official marketplace is missing, see [Marketplace `claude-plugins-official` not found](https://code.claude.com/docs/en/plugins/troubleshooting#marketplace-claude-plugins-official-not-found).

### Deprecated `claude-community` marketplace

The community marketplace, `claude-community` in [`anthropics/claude-plugins-community`](https://github.com/anthropics/claude-plugins-community), is deprecated, and plugins you installed from it may stop loading.

If you [sign in to Claude Code with a claude.ai account](https://code.claude.com/docs/en/plugins/loading.md#sign-in-requirements-for-terminal-sync), switch to the plugin's copy on claude.ai to keep using it:

1. Add the plugin to your account at [claude.ai/plugins](https://claude.ai/plugins), then start Claude Code again, which [downloads it in the background](https://code.claude.com/docs/en/plugins/loading.md#sync-timing-in-terminal-sessions).
2. To confirm the download, run `claude plugin list` in your shell and look for `<plugin>@synced` under `Synced from claude.ai`. It can show as not loaded until you disable the community copy.
3. In your shell, run `claude plugin disable <plugin>@claude-community` so that your next session [loads the claude.ai copy](https://code.claude.com/docs/en/plugins/loading.md#name-conflicts). For a plugin installed at project scope, run it in the project with `--scope local` to disable it for you alone.

If you sign in another way, or the plugin isn't on claude.ai or doesn't sync, look for it in the [official marketplace](#find-plugins-in-the-official-marketplace) or [its author's marketplace](#third-party-marketplaces). After you install it, disable the community copy with the command in step 3.

### Deprecated `claude-code-plugins` marketplace

> [!WARNING]
>
> The `claude-code-plugins` marketplace in `anthropics/claude-code` is deprecated. To add a plugin, run `claude plugin install <plugin>@claude-plugins-official` in your shell, and skip any tutorial step that runs `/plugin marketplace add anthropics/claude-code`.

Unless you have one of the two plugins below, you can leave your `claude-code-plugins` plugins and the marketplace as they are. They update from the `claude-plugins-official` repository.

* **`ralph-wiggum`**: this plugin is now `ralph-loop`, and its commands start with `/ralph-loop:`. If those commands aren't available, run `claude plugin install ralph-loop@claude-plugins-official` in your shell.
* **`claude-opus-4-5-migration`**: this plugin is retired, so remove it by running `claude plugin uninstall claude-opus-4-5-migration@claude-code-plugins` in your shell.

If any other plugin stopped working, see [Plugin installed but not working](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-installed-but-not-working).

## Find plugins in the official marketplace

By default, Claude Code adds the official marketplace, `claude-plugins-official`, for you. Most of what it lists comes from partners and other authors rather than from Anthropic: tool vendors publish plugins that connect Claude Code to their services, and Anthropic maintains a smaller set of its own, such as `commit-commands`, `code-review`, `feature-dev`, and the [language server plugins](https://code.claude.com/docs/en/plugins/code-intelligence.md). The catalog changes often, so this page doesn't list it.

To see what's in it, use the **Discover** tab of `/plugin` in a Claude Code session, which you can search, or browse [Claude Marketplace](https://claude.com/marketplace/plugins) on the web.

## Browse and install from Anthropic's marketplaces

You can search Anthropic's marketplaces for a plugin in Claude Code, on the web, or on GitHub:

* **In Claude Code, by browsing**: run `/plugin` in an interactive session. Its **Discover** tab lists the plugins from your marketplaces.
* **In Claude Code, by name**: run `/plugin install <name>` in a session, which looks the name up in your marketplaces. If the plugin is in one of them, [its details open](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin) in the `/plugin` panel. If it isn't, you see `Plugin "<name>" not found in any marketplace`.
* **On the web**: search the full catalog on [Claude Marketplace](https://claude.com/marketplace/plugins), which shows install counts and marks some plugins **Anthropic verified**.
* **On GitHub**: open `.claude-plugin/marketplace.json` in the marketplace's repository, such as [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official). That file is the catalog itself.

Anthropic's directory is separate from these marketplaces. The directory is the catalog on claude.ai. A plugin you add from the directory on claude.ai reaches Claude Code through [account sync](https://code.claude.com/docs/en/plugins/loading.md#synced-plugins). To list your own plugin there, see [Submit to Anthropic's directory](https://code.claude.com/docs/en/plugins/publish.md#submit-to-anthropics-directory).

To install from the desktop app or from a script, or to see what a cloud session loads, see [Install plugins](https://code.claude.com/docs/en/plugins/install.md).

## Third-party marketplaces

Many popular plugins aren't in any Anthropic marketplace. They're in their authors' own marketplaces, usually a GitHub repository with a `.claude-plugin/marketplace.json` at its root.

Anthropic doesn't review third-party marketplaces, so read [Plugin security and trust](https://code.claude.com/docs/en/plugins/security.md) before you add one.

To use a third-party marketplace, add its repository in a Claude Code session with `/plugin marketplace add <owner>/<repo>`, then install with `/plugin install <plugin>@<marketplace-name>`. The marketplace name is the `name` field of that `marketplace.json`, and Claude Code prints it once it has added the marketplace.

For other ways to add a marketplace, see [Add a marketplace](https://code.claude.com/docs/en/plugins/install.md#add-a-marketplace).

## Next steps

* [Install and manage plugins](https://code.claude.com/docs/en/plugins/install.md): install a plugin from one of these marketplaces and choose a scope
* [Plugin security and trust](https://code.claude.com/docs/en/plugins/security.md): what a plugin can do on your machine and how to review one before you install it
* [Code intelligence plugins](https://code.claude.com/docs/en/plugins/code-intelligence.md): install one of the official marketplace's language-server plugins
* [Create a marketplace](https://code.claude.com/docs/en/plugins/create-marketplace.md): run your own marketplace alongside Anthropic's
