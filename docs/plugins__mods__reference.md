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

# Mods reference

> Find the type declarations that list every mod event, method, and prop, and look up file layout, which app draws what, and limits.

The [type declarations on GitHub](https://github.com/anthropics/claude-code/blob/main/mods/types/claude-code.d.ts) document the events, mods API methods, and props a [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) can use. Start with [how to search the declarations](#look-up), or go to a mod's [files](#files), [render sites by app](#render-sites), or [limits](#limits).

## Look up an event, method, or prop

To look up a name, open the [type declarations on GitHub](https://github.com/anthropics/claude-code/blob/main/mods/types/claude-code.d.ts) and search for the name in one of these forms:

* **An event**: its name in quotes, such as `'tool.call'`. The entry names the type that holds the event's fields, so search for that type next.
* **A hook's `next` argument**: `type Next<`
* **A mods API method**: its namespace, a colon, and a brace, such as `fs: {` for `$.fs.write`. The namespace's methods follow.
* **A [render site's](#render-sites) props**: the site's name and a colon, such as `AbovePrompt:`
* **An element's props**: the element's name and `Props`, such as `ButtonProps`

The comment above an entry says what the event, method, or prop does. If your browser's search misses a name on GitHub, search the [raw file](https://raw.githubusercontent.com/anthropics/claude-code/main/mods/types/claude-code.d.ts).

The GitHub copy can describe a newer or older Claude Code version than you run. For your version's declarations, search the [copy Claude Code writes](https://code.claude.com/docs/en/plugins/mods/create.md#get-the-types-for-your-build) into your mod's directory.

## Files

A mod is a plugin directory with these files:

| File | Required | Contents |
| :- | :- | :- |
| `.claude-plugin/plugin.json` | Yes | The plugin [manifest](https://code.claude.com/docs/en/plugins/manifest-reference.md). Mods add no required fields. |
| `hooks/hooks.json` | Yes | `modules`: an array with one path, relative to this file, to the hooks module, as in `"modules": ["./register.js"]`. Can also hold [settings hooks](https://code.claude.com/docs/en/hooks.md) under `hooks`. |
| The hooks module, such as [`hooks/register.js`](https://code.claude.com/docs/en/plugins/mods/create#write-a-mod-yourself) | Yes | The mod's entry point. Exports `register(on, options)`. Named `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts`, or `.tsx`. An ES module. |
| [`types/index.d.ts`](https://code.claude.com/docs/en/plugins/mods/interface#declare-the-values), unless `types` in the manifest names another path | When the mod uses `$.state` or adds a namespace to the mods API | Declares `PluginState` values and any namespace the mod adds. To leave `types` out of the manifest, you need v2.1.299 or later. |
| Files whose names end in `.test.ts` or `.test.tsx` | No | Tests that [`claude plugin test`](https://code.claude.com/docs/en/plugins/mods/test#write-a-test) runs |

`register` receives `on` and `options`. `options` holds the values of the [`userConfig`](https://code.claude.com/docs/en/plugins/components#user-configuration) fields the manifest declares, with defaults filled in.

## Telemetry

`telemetry.log` fires when a telemetry record is about to be logged. In your mod, give a telemetry hook the filter `{ to: 'collector' }`, as in `on('telemetry.log', { to: 'collector' }, hook)`. Without the filter, the mod fails `claude plugin validate`.

> [!NOTE]
>
> To run your hook in sessions that load the [built-in guard](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default), such as on a Team or Enterprise login, ask the organization's administrator to [install your mod as theirs](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods). If you or another user installs it instead, the hook [doesn't run in those sessions](https://code.claude.com/docs/en/plugins/mods/admin.md#hooks-the-guard-passes-over) on Claude Code v2.1.328 or later.

## Send a changed system prompt section or tool description with `breakPromptCache`

To change a section or a tool description in a running conversation, call `$.ui.invalidate('prompt.section')` or `$.ui.invalidate('tool.describe')` so your hook runs again. Return `{ text, breakPromptCache: true }` or `{ description, breakPromptCache: true }` from it. Without the field, Claude keeps reading the text [saved with the conversation](https://code.claude.com/docs/en/cli-reference.md#system-prompt-flags-in-resumed-conversations) for a section or a tool loaded upfront until a new conversation or a [compaction](https://code.claude.com/docs/en/prompt-caching.md#compacting-the-conversation).

The changed text reaches Claude on the next turn, and the [prompt cache](https://code.claude.com/docs/en/prompt-caching.md) starts over, so that turn is slower and more expensive. The field requires Claude Code v2.1.321 or later. From v2.1.299 until v2.1.321, a running conversation got the changed text on the next turn.

## Send a changed tool list

To change the main conversation's tool list, call `$.ui.invalidate('tool.offer')` and return `{ isOffered, breakPromptCache: true }` from your `tool.offer` hook. The [prompt cache](https://code.claude.com/docs/en/prompt-caching.md) then starts over. Requires Claude Code v2.1.331 or later.

## Subagent starts

The `agent.spawn` event fires before an [agent team](https://code.claude.com/docs/en/agent-teams.md) teammate starts and before most subagents start. To choose a starting agent's model, call `next({ ...e, model })`. A [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) keeps its parent's model.

### Resumed subagent runs

Your `agent.spawn` hook also runs when a subagent that finished or stopped is about to run again, such as when Claude sends it a message with the [`SendMessage`](https://code.claude.com/docs/en/sub-agents#resume-subagents) tool. On that event, `e.resume` is `{ agentId }`. If your hook counts subagents, skip the events where `e.resume` is set, so a resumed subagent isn't counted again.

Return `{ deny: reason }` to refuse a resumed run. The run doesn't start, and the subagent stays as it was. When a `SendMessage` call asked for the run, Claude reads `a plugin declined the resume:` followed by your reason as that call's result. If you pass a changed event to `next` for a resumed run, such as a different `model`, Claude Code ignores the change.

> [!NOTE]
>
> The event for a resumed run requires Claude Code v2.1.299 or later. Before v2.1.299, your `agent.spawn` hook didn't run when a subagent resumed. On those versions, to refuse the `SendMessage` calls that resume a subagent, match that tool in a [`tool.call`](https://code.claude.com/docs/en/plugins/mods/events#guard-or-change-a-tool-call) hook.

## Mods API calls

Most [mods API methods](#mods-api-methods) are also events named for their namespace and method, such as `fs.read`, `model.complete`, or `ui.open`. For an event listed in the `OpEventOf` type in [the types for your build](https://code.claude.com/docs/en/plugins/mods/create.md#get-the-types-for-your-build), your hook can return `next(e)`, `{ deny: reason }`, or `{ value }`.

Some of these events also fire for Claude Code's own actions, so check whether `next.origin.plugin` is `engine` before you refuse one.

### Fields on Claude Code's own `http.fetch` requests

In an `http.fetch` hook, a [`next.origin`](#the-hook-function) of `{ plugin: 'engine', tier: 'core' }` marks one of Claude Code's own requests, such as a model request, not a mod's `$.http.fetch` call. Where the [built-in guard](https://code.claude.com/docs/en/plugins/mods/admin.md#know-what-happens-by-default) is loaded, your hook doesn't get these events unless your mod [counts as your organization's](https://code.claude.com/docs/en/plugins/mods/admin.md#install-your-organizations-mods).

On these events, `e.init` and the `value` that `next(e)` resolves to can hold these fields, among others:

| Field | What it means |
| :- | :- |
| `e.init.compress` | Set when Claude Code compresses the body after your hook. `e.init.body` holds the uncompressed body. To send the body uncompressed, call `next({ ...e, init: { ...e.init, compress: undefined } })`. |
| `value.isStreaming` | Set to `true` because Claude Code reads the response body itself, so `value.text` is empty. Read `value.status` and `value.headers` instead. To answer with your own `text`, return a `value` without `isStreaming`. |

These events and fields require Claude Code v2.1.321 or later.

## Skip other mods' hooks with `next.to`

To call `next.to`, your mod has to run in the `prepend` or `append` tier. To see who can put it there, check the scope of [`prependPlugins`](https://code.claude.com/docs/en/settings-reference#prependplugins) or [`appendPlugins`](https://code.claude.com/docs/en/settings-reference#appendplugins). The `to` entry under [`type Next<`](#look-up) lists the tiers each one can skip to.

## Namespaces you add

When another mod's hook calls a method on a namespace you added in [`engine.create`](#look-up), your method's `$` calls run in that hook's context until every hook on that event returns. For example, a relative path resolves against that hook's working directory, and `$.prompt.submit` rejects while the turn is waiting on that hook. Calls your method makes after that run in your mod's own context.

## File writes

`$.fs.write` isn't atomic: it replaces the file's content in place, so another process can read a partly written file. Keep data that several sessions change in `$.store`.

## Render sites

A render site is an extension point in Claude Code's interface. Each row is a value of `e.component` in a `ui.render` hook, with the apps that render it. For a site's `e.props`, [search the type declarations](#look-up). For the VS Code extension's version requirements and differences, see [Draw in the VS Code extension](https://code.claude.com/docs/en/plugins/mods/interface.md#draw-in-the-vs-code-extension).

| Site | Rendered on |
| :- | :- |
| [`Pane`](https://code.claude.com/docs/en/plugins/mods/interface#pick-where-to-draw) | Terminal, Desktop, VS Code |
| [`AbovePrompt`](https://code.claude.com/docs/en/plugins/mods/interface#pick-where-to-draw) | Terminal, Desktop, VS Code |
| `AbovePromptList`, the stack of `AbovePrompt` rows | Terminal, Desktop, VS Code. Requires Claude Code v2.1.323 or later. |
| `BesidePrompt`, a cell to the right of the prompt | Terminal in [fullscreen rendering](https://code.claude.com/docs/en/fullscreen.md), Desktop. Requires Claude Code v2.1.331 or later. |
| `Underlay`, a layer visible only where the interface is blank | Terminal in fullscreen rendering. Requires Claude Code v2.1.331 or later. |
| `BesidePromptList` and `UnderlayList`, the order of the `BesidePrompt` cells and `Underlay` layers | The same apps as the site it orders. Requires Claude Code v2.1.331 or later. |
| [`Placed`](https://code.claude.com/docs/en/plugins/mods/interface#place-a-row-in-the-transcript) | Terminal |
| [`Backdrop`](https://code.claude.com/docs/en/plugins/mods/interface#put-a-backdrop-behind-the-conversation) | `desktop` and `mobile` surfaces. Your hook runs when the Desktop or mobile app asks to draw a backdrop. |
| `UserMessage` | Terminal, Desktop, VS Code |
| `AssistantMessage` | Terminal, Desktop, VS Code |
| `ToolUse`, `ToolResult`, `ToolGroup` | Terminal, Desktop, VS Code |
| `CommandOutput` | Terminal, Desktop, VS Code. VS Code requires v2.1.333 or later of the extension. |
| [`AskUserQuestion`](https://code.claude.com/docs/en/plugins/mods/interface#change-what-claude-code-already-draws) | Terminal, Desktop, VS Code |
| `ToolProgress` | Terminal |
| [`Spinner`](https://code.claude.com/docs/en/plugins/mods/interface#change-what-claude-code-already-draws) | Terminal, Desktop, VS Code |
| `TurnDuration` | Terminal |
| `InfoNotice` | Terminal |
| `SessionMode` | Terminal, Desktop |
| `PromptHint` | Terminal, Desktop |
| `AgentRow` | Terminal and VS Code's [Focus view](https://code.claude.com/docs/en/vs-code.md#extension-settings). Requires v2.1.326 or later of Claude Code or the extension. |

`e.viewport` holds `columns`, `rows`, and `isFullscreen`. In the terminal and the Desktop app, it's absent until the app has measured its window. There, its `rows` is the height of the whole window.

To fit a tree to its site, read these props in the hook:

* **Width of a `Pane` or the band**: draw to `e.props.bodyColumns`
* **Height of a `Pane` beside the transcript**: where `e.props.placement` is `'dock'`, `e.props.scroll.bodyRows` is the number of rows the pane has for your tree
* **Height of a `Pane` above the prompt**: where `e.props.placement` is `'inline'`, the pane grows with your tree up to a limit, and `bodyRows` is that limit. To ask for a different limit, see the [`rows` field of `$.ui.open`](https://code.claude.com/docs/en/plugins/mods/interface#open-a-pane-at-the-right-time).

A tree taller than the pane scrolls as a whole.

## Elements

Elements are the building blocks of a tree a `ui.render` hook returns. For the main elements and the apps that draw them, see [Build a tree from elements](https://code.claude.com/docs/en/plugins/mods/interface.md#build-a-tree-from-elements). For an element's props, [search the type declarations](#look-up).

### Buttons with children in the Desktop app and VS Code

For a `Button` with a `children` prop, the Desktop app and the VS Code extension draw different text:

* **Desktop app**: the children
* **VS Code extension**: the button's `label` prop, in place of the children

In both apps, a screen reader announces the button by its `label` prop, so set `label` to text that works as the button's name. If you don't set it, `label` defaults to the text inside the children. A `Button` with children other than a single string requires Claude Code v2.1.295 or later.

### Props the VS Code extension ignores

The VS Code extension ignores some element props and draws the element as if you had left them out:

* **`Box`**: `position` with its `top`, `left`, `right`, and `bottom`, `alignSelf`, `borderDimColor`, and `hover`
* **`Text`**: `size`, `mono`, `tabular`, and `hover`
* **`Button`**: `hotkey`, `plain`, `autoFocus`, `action`, and `hover`, so the user presses a button there with a click, or with Enter once it has focus. The extension also ignores `variant` and `role`.
* **`Code`**: `language`, `path`, `startLine`, `format`, and `wrap`, so code draws without colors or line numbers, and a `format: 'diff'` block shows the diff's raw text
* **`Input` and `Select`**: `autoFocus`, and `rows` on an `Input`
* **`Svg`**: `isInteractive`

The terminal also ignores `size`, `mono`, and `tabular` on a `Text`.

### `Box` border styles

To draw a border around a `Box`, set its `borderStyle` to one of these names, as in `borderStyle: 'round'`. Each row says what the terminal draws for that name and shows the top edge of the border.

| `borderStyle` | What the terminal draws | Top edge |
| :- | :- | :- |
| `'single'` | Thin lines with square corners | `┌──┐` |
| `'double'` | Double lines | `╔══╗` |
| `'round'` | Thin lines with rounded corners | `╭──╮` |
| `'bold'` | Thick lines | `┏━━┓` |
| `'singleDouble'` | Thin lines on the top and bottom, double lines on the sides | `╓──╖` |
| `'doubleSingle'` | Double lines on the top and bottom, thin lines on the sides | `╒══╕` |
| `'classic'` | The ASCII characters `+`, `-`, and `\|` | `+--+` |
| `'arrow'` | Arrows that point into the `Box` | `↘↓↓↙` |
| `'dashed'` | Dashed lines with blank corners | `╌╌` |
| `'quote'` | A bar, `▎`, down the left side and blank cells on the other three sides | Blank |

A `Box` whose `borderStyle` names anything else, such as `'rounded'`, draws with no border.

## Limits

Hooks and mods API calls run under time and size limits. Claude Code skips a hook that exceeds a time limit. A tree over the nesting, element, `Raster` cell, or `Image` byte limit [isn't drawn](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#a-pane-or-band-is-empty).

| Limit | Value |
| :- | :- |
| A hook's own execution time for one event, not counting time inside `next` or a mods API call other than `$.clock.sleep` | 40 seconds on v2.1.339 or later, 10 seconds on earlier versions. 50 milliseconds for a `prompt.edit` hook. |
| Combined execution time of all `ui.key` hooks for one key press, mods API calls included | 50 milliseconds. The `ui.key` event requires Claude Code v2.1.333 or later. |
| A `.catch` handler's execution time | 15 seconds on v2.1.339 or later, 1 second on earlier versions |
| Time a `ui.render` or `plugin.register` hook waits on mods API calls for one event | 30 seconds for `ui.render`. 10 seconds for `plugin.register`, not counting `$.ui.ask`. The `ui.render` limit and the `$.ui.ask` exemption require Claude Code v2.1.326 or later. |
| All `session.end` hooks together | As long as the [SessionEnd hook budget](https://code.claude.com/docs/en/hooks.md#sessionend-input), 1.5 seconds unless you change it, counted from when your settings `SessionEnd` hooks finish |
| `$.process.run` timeout | 30 seconds by default, 10 minutes at most |
| `$.process.run` `stdout` and `stderr` | 4 MiB each. `isStdoutTruncated` or `isStderrTruncated` is `true` when one was cut. |
| `$.model.complete` `maxTokens` | 1024 by default, up to 64,000 or the model's output limit |
| `$.fs.read` and `$.fs.write` | 4 MiB for one file. On v2.1.326 or later, read a larger file in parts with `$.fs.read(path, { offset, length })`, both in bytes. |
| A `$.http.fetch` request body | 4 MiB, counted in characters. A call with a larger body rejects. |
| A `$.http.fetch` response body | 4 MiB. `text` holds the first 4 MiB and the rest isn't read. When the `Content-Length` header declares more, the call rejects instead, with a reason that ends `is over the 4194304-byte limit`. The call ignores that header on a 204, 205, or 304 response, and when its last request after any redirects uses `HEAD`. The `HEAD` case requires Claude Code v2.1.296 or later, and the others v2.1.299 or later. |
| One `$.http.fetch` call, redirects and body included | 30 seconds |
| Redirects one `$.http.fetch` call follows | 5 |
| A hook's `drop` reason or `config.set` `deny` reason | 4,096 characters. The end of a longer reason is cut, and the drop or deny still applies. The cut requires Claude Code v2.1.292 or later, and on earlier versions the hook [fails](https://code.claude.com/docs/en/plugins/mods/events.md#handle-a-hook-that-fails) instead. |
| All mods' elements [above the question dialog](https://code.claude.com/docs/en/plugins/mods/interface.md#change-what-claude-code-already-draws) | 12 rows in the terminal and 48 in the Desktop app or the VS Code extension, counted at a 40-column width. Over the limit, the dialog appears without your elements. |
| Timeout for a call to a method another mod added in its [`engine.create`](#namespaces-you-add) hook, except async generator methods | At least 10 seconds. A call that times out rejects with a reason that ends `did not answer within <n>ms`, where `<n>` is the limit. |
| Text in one tree | The first 100,000 characters are drawn |
| A `Code`'s `language` or `path`, a `Select` option's `value`, or a `Client`'s `module` | 10,000 characters. If one is longer, the `ui.render` hook that returned it [fails](https://code.claude.com/docs/en/plugins/mods/events.md#handle-a-hook-that-fails). |
| A `Link`'s `href` | 2,048 characters. If it's longer, the `ui.render` hook that returned it [fails](https://code.claude.com/docs/en/plugins/mods/events.md#handle-a-hook-that-fails). |
| Nesting depth of one tree | 32 levels below the root element |
| Depth and size of a tree counted with its prop values | Claude Code refuses anything `nested more than 100 lists and objects deep` or with `more than 1000000 values once written out`. Requires Claude Code v2.1.326 or later. |
| Elements and text children in one tree | 20,000 |
| `Raster` cells in one tree, each `Raster`'s `columns` times its `rows` | 262,144 |
| One `Raster` | 512 columns and 256 rows |
| One `Image` | 255 columns and 255 rows |
| One `Svg`'s `source` | 131,072 characters |
| The rows above the prompt, stacked | Elements, `Raster` cells, and `Image` bytes add up across the rows, against the limits for one tree |
| PNG or RGBA bytes of all the `Image`s in one tree | 2 MiB |
| `$.store` | 4 MiB of JSON in total |
| `$.session.messages()` | The newest 4,096 entries |
| Text passed to `$.session.redact` | 100,000 characters. A call with longer text rejects. |
| `$.ui.invalidate('ui.render')` redraws | Throttled to 10 a second, or 30 in the terminal for the visible pane, the expanded band, and the hint line under the prompt. Calls that come sooner are coalesced. |
| [`ui.pointer`](https://code.claude.com/docs/en/plugins/mods/interface#animate-a-backdrop-with-a-shader) clicks | Two a second. The app drops the rest. |
| A [`Shader`](https://code.claude.com/docs/en/plugins/mods/interface#animate-a-backdrop-with-a-shader)'s `values` | Eight numbers |
| Nested tags in a [backdrop](https://code.claude.com/docs/en/plugins/mods/interface.md#put-a-backdrop-behind-the-conversation) `Svg`'s `source` in the Desktop app | 128 levels, counting the root `<svg>`. Quote every attribute value, or tags that aren't nested can count as levels. Past the limit, the `Svg` isn't drawn. |
| Elements in a backdrop `Svg`'s `source` in the Desktop app | 512 filter elements whose names start with `fe`, such as `<feOffset>` or `<feMergeNode>`, and 256 `<pattern>`, `<mask>`, `<clipPath>`, and `<marker>` elements combined. Past either limit, the `Svg` isn't drawn. |
| Deepest level of nested tags times a link count in a backdrop `Svg`'s `source` in the Desktop app | 4,096, counting the root `<svg>` as a level. The link count is the total of `<use>`, `<pattern>`, `<mask>`, `<clipPath>`, and `<marker>` elements, capped at the number of `id` attributes. Past the limit, the `Svg` isn't drawn. |
| `$.ui.toast` | Shown for 4 seconds unless you pass `{ timeoutMs }`. In the [classic renderer](https://code.claude.com/docs/en/fullscreen.md#enable-fullscreen-rendering), a mod's newer toast can [take the place of its older one](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#a-toast-doesn’t-appear) that's showing or waiting to show. |
| A pane opened without the user asking | Placed from 144 terminal columns, 110 after they've opened it once |
| Rows from `$.ui.place` that one mod has in a conversation at one time | 500. At the limit, a call with a new `id` resolves to `{ isPlaced: false, reason: 'a plugin holds at most 500 placed rows' }`. |
| Nesting depth of a mods API call's arguments | 28,000 levels. Past that, the call rejects with a message ending `nesting deeper than 28000 levels is not supported`. Requires Claude Code v2.1.299 or later. |
| Nesting depth of a changed event passed to `next`, outside `ui.render` and async generator hooks such as one on `turn.step` | 28,000 levels. Past that, `next` rejects with a message ending `nesting deeper than 28000 levels is not supported`. Requires Claude Code v2.1.299 or later. |
| Nesting depth of a hook's return value, outside `ui.render`, `ui.resolve`, and async generator hooks | 28,000 levels. Past that, the hook's result is refused, and [the notice that reports it](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md#find-out-why-a-mod-does-nothing) includes `nesting deeper than 28000 levels is not supported`. Requires Claude Code v2.1.299 or later. |
| Scopes, such as functions, blocks, and loops, nested inside one another in one file of a hooks module | 2,000 |
| Command, tool, subagent type, and pane names, the `id` of a placed row, and the `scene` of a backdrop | Letters, digits, `_`, and `-`, up to 64 characters |
| One `claude plugin test` test | 5 seconds unless the test sets `timeoutMs` |

## Related resources

* [React to events](https://code.claude.com/docs/en/plugins/mods/events.md) and [Draw in the interface](https://code.claude.com/docs/en/plugins/mods/interface.md): examples of the common events and elements
* [Manage mods for your organization](https://code.claude.com/docs/en/plugins/mods/admin.md): the managed settings that control mods
* [Plugin and skill settings](https://code.claude.com/docs/en/settings-reference.md#plugins-and-skills): scope and type for keys such as `prependPlugins` and `pluginConfigs`
* [Environment variables](https://code.claude.com/docs/en/env-vars.md): variables such as `CLAUDE_CODE_PLUGIN_DIRS` and `CLAUDE_CODE_PLUGIN_DIR_WATCH`
* [Plugin CLI reference](https://code.claude.com/docs/en/plugins/cli-reference.md): commands such as `claude plugin validate` and `claude plugin test`
