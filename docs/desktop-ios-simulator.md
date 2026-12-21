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

# Test iOS apps in the simulator

> Claude Code Desktop opens your app in the iOS Simulator pane when Claude builds, runs, or checks it.

> [!NOTE]
>
> The iOS Simulator pane is in public beta in Claude Code Desktop on macOS. It's available on Pro, Max, Ultra, Team, and Enterprise plans, except in Enterprise organizations that have a HIPAA configuration enabled. It isn't available if you use a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md).

The iOS Simulator pane shows your app running in Apple's iOS Simulator next to your conversation in Claude Code Desktop. When Claude builds, installs, launches, or checks your app in a simulator, the pane opens automatically and streams the device screen live. Use it to watch Claude run and test your app, or to tap through the app yourself while Claude keeps working.

In the desktop app, Claude controls the simulator directly, so you don't need [computer use](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer) and can keep using your screen. From the CLI, Claude reaches the iOS Simulator through [computer use](https://code.claude.com/docs/en/computer-use.md#test-a-simulator-flow) instead.

## Requirements

The simulator pane uses Apple's simulator tooling, which the desktop app doesn't include. Before starting a session, make sure you have:

* Claude Desktop v1.24012.0 or later
* A Mac with macOS 15 or later
* [Xcode](https://developer.apple.com/xcode/) with the iOS platform installed, which provides the simulator devices. If Xcode lists no simulators yet, see [The simulator pane says no simulators were found](#the-simulator-pane-says-no-simulators-were-found)
  * Xcode 26.x or Xcode 27 is recommended, and the pane works with either. If you have more than one Xcode installed, see [Choose which Xcode the simulator pane uses](#choose-which-xcode-the-simulator-pane-uses)
  * To test on an iPhone Duo, you need Xcode 27.1 or later. See [Test your app on an iPhone Duo](#test-your-app-on-an-iphone-duo) for what else you need.
  * To test on an Apple TV or Apple Vision Pro simulator, see [Test a tvOS or visionOS app](#test-a-tvos-or-visionos-app) for what else you need

> [!NOTE]
>
> On this page, "device" refers to a simulated iPhone or iPad, not physical hardware. You manage these simulator devices in Device Hub on Xcode 27, or under **Window > Devices and Simulators** on Xcode 26 and earlier.

The simulator pane is available in local sessions only. In [cloud](https://code.claude.com/docs/en/desktop.md#run-long-running-tasks-in-the-cloud) and [SSH](https://code.claude.com/docs/en/desktop-ssh.md) sessions, Claude runs on a machine that can't reach the simulators on your Mac.

### Choose which Xcode the simulator pane uses

If you have more than one Xcode installed, such as Xcode 26.x alongside Xcode 27, the pane uses whichever one `xcode-select` points at. To use a different install, select it by its path.

For example, if the Xcode you want is installed as `/Applications/Xcode-26.4.app`, run this in Terminal:

```bash theme={null}
sudo xcode-select -s /Applications/Xcode-26.4.app
```

Then quit and reopen Claude Desktop so the pane uses the newly selected Xcode.

To check which install is selected, run `xcode-select -p`. It prints the selected install's Developer folder, such as `/Applications/Xcode-26.4.app/Contents/Developer`.

## Run your app in the simulator

You don't need a command or setting to open the simulator pane. Claude opens it when it runs your app in a simulator.

**1. Open your iOS project**

In Claude Code Desktop, open the **Code** tab and start a session with your app's project as the [project folder](https://code.claude.com/docs/en/desktop.md#start-a-session). Any project that builds an app for the iOS Simulator works.

**2. Ask Claude to run or test the app**

Phrase the task around running or verifying the app. For example:

```text theme={null}
Build the app and run it in the simulator to check the onboarding flow.
```

**3. Watch the app in the simulator pane**

When the app launches in a simulator, the iOS Simulator pane opens next to the conversation. The first time Claude uses a device, the desktop app asks you to allow it; see [Grant Claude access to a device](#grant-claude-access-to-a-device). Claude installs the app, taps through it, and reads the screen to verify its own changes while you watch.

When your request is about seeing the app, for example "does the new screen look right?", Claude starts a simulator before it begins the work. After Claude fixes a bug or changes a screen, ask it to verify the change.

The simulator pane shows whichever device the app actually launched in. To test on a specific device, name it in your request, for example "run it on the iPhone SE simulator", and Claude targets that device when it builds and launches.

A device Claude boots also appears in Apple's Simulator app, or in Device Hub on Xcode 27. Claude can install the app on a device you already have booted.

### Open the simulator pane yourself

Once the session has a simulator attached or Claude Code detects iOS app work, select **iOS Simulator** in the session's title bar or [side panel](https://code.claude.com/docs/en/desktop.md#arrange-your-workspace).

If the pane isn't showing a device yet, click **Attach simulator**, or click the arrow next to it to pick a specific device; picking a shut-down device boots it. If Xcode or its simulators are missing, the pane shows the setup steps instead and checks them off as you complete them.

## Control the simulator yourself

The simulator pane is interactive, not only a viewer. While Claude works, or between tasks, you can:

* Tap and swipe on an iPhone or iPad by clicking and dragging on the device screen
* Press hardware buttons on an iPhone or iPad with the same shortcuts as Apple's Simulator app: **Cmd+Shift+H** for Home, **Cmd+L** to lock, **Cmd+Up Arrow** and **Cmd+Down Arrow** for volume
* Rotate an iPhone or iPad a quarter turn clockwise with the pane's rotate button or **Cmd+Right Arrow**
* Switch which device the pane shows by clicking the device's name at the top of the pane and selecting another device. The list shows each simulator's OS version and whether it's booted
* Save a screenshot with **Cmd+S** or a screen recording with **Cmd+R**, using the pane's capture buttons or the shortcuts; the files are saved to your Desktop
* Stop streaming a device without shutting it down by clicking the device's name at the top of the pane and selecting **Detach simulator**, which returns the pane to its **Attach simulator** state

If the pane's **View** menu lists **Frame rate** and **Resolution**, use them to tune the video stream from the simulator. Lower either setting if the pane strains your Mac. Both settings change how the pane displays the device, not how the app runs.

To show Claude which element of your app's screen you mean, such as a button or a label, add the element to your message. These steps require Claude Desktop v18.58791.0 or later:

1. In the controls under the device, click the **Select element** button. If the pane is too narrow to show the button, open the **More actions** menu under the device and click the **Select element** option.
2. Click the element on the device screen, then click the **Add to chat** button in the card that opens.
3. To tap and swipe in the app again, click the **Select element** button or menu option a second time.

When you send your message, Claude receives details of each element you added, such as a picture of it and its accessibility label and value.

You and Claude drive the same device, so your taps change the app state Claude sees. To have Claude check a specific screen, tap through to it, then ask. While Claude is driving the device, the pane shows a **Claude is using this device** badge above the screen; hold off tapping until the badge clears, so the result reflects the app rather than your input.

### Minimize or close the simulator pane

You can minimize or close the simulator pane, and Claude can still use the device either way.

* If you minimize the pane, the device stays in view at a small size. To minimize the pane or expand it again, see [Minimize a pane](https://code.claude.com/docs/en/desktop.md#minimize-a-pane).
* If you close the full-size or minimized pane, the device stays attached and running unless it goes [unused long enough to shut down](#when-simulators-shut-down). To show the device again, [reopen the pane](#open-the-simulator-pane-yourself).

## How sessions manage devices

When you run [parallel sessions](https://code.claude.com/docs/en/desktop.md#work-in-parallel-with-sessions), the simulator Claude uses in each one depends on whether your prompt names a simulator:

* **Your prompt doesn't name one**: Claude picks a running simulator that no other session is using. Once Claude finishes responding in one session, another session can install its build on the same simulator. Skipping a simulator that another session is using requires Claude Desktop v18.35363.0 or later.
* **Your prompt names one**: if another session is using that simulator, Claude uses it anyway. To give each session its own simulator, name a different one in each session's prompt, such as iPhone 17 and iPhone 17 Pro.

### When every running simulator is in use

If other sessions are using every running simulator, what happens next depends on a limit of about one running simulator per 8 GB of your Mac's memory:

* **Below the limit**: Claude boots another simulator
* **At the limit**: Claude boots a shut-down simulator that you named, or one whose device model or iOS version the task needs. Otherwise, if none comes free while Claude does other work, it asks you before booting another.

Asking at the limit requires Claude Desktop v18.35363.0 or later.

### When simulators shut down

Claude Code Desktop shuts down the simulators it booted once they're no longer in use:

* When you quit the app
* When you archive every session that attached the simulator
* 10 minutes after you detach a device from its pane
* After about 60 minutes without use, once Claude is idle in every local session. Use includes a pane showing the device on screen. If attached devices reach one per 8 GB of your Mac's memory, any but the most recently used one can shut down after about 10 minutes without use. Requires Claude Desktop v19.9903.0 or later.

If Device Hub or Apple's Simulator app is running at any of these times, Claude Code Desktop leaves the devices it booted running. When only Device Hub was running and Claude Code Desktop is still open, the devices shut down after Device Hub quits. If Apple's Simulator app was running or you quit Claude Code Desktop before Device Hub quits, Claude Code Desktop doesn't shut them down.

Devices you boot outside Claude Code Desktop, such as in Apple's Simulator app or in Device Hub, aren't shut down automatically. To shut down the attached device right away, click the device's name at the top of the pane and select the **Shut down** item, for example **Shut down iPhone 17**.

## Grant Claude access to a device

Claude asks for your consent before it controls a device, while building or launching the app or opening a URL on it follows your session's permission mode. To remove Claude's access entirely, [turn off simulator access](#turn-off-simulator-access).

### Allow a device the first time

The first time Claude uses a simulator, the desktop app asks you to allow it. The consent covers controlling that device and taking screenshots of it. Claude's screenshots of the device are sent to Anthropic and kept under your normal conversation retention settings, so don't sign in to real accounts on a device Claude uses.

After you allow a device, Claude's actions on it, such as tapping, typing, and taking screenshots, run without prompts, but you approve launching the app as your [permission mode](#actions-that-follow-your-permission-mode) requires.

### Use a device without giving Claude access

To use a device yourself without giving Claude access, click **Attach simulator** in the simulator pane. On the permission screen that opens, your next step depends on which button you see:

* If you see the **Always allow** button, click **Cancel** beside it.
* If you see the **Continue** button, click it, then click **Cancel** in the dialog that follows.

The device attaches and works for your own taps, and Claude's access stays off. After that, to give Claude access, click **Let Claude use it** in the pane.

### Actions that follow your permission mode

Unless [strict sandbox mode blocks them](#test-your-app-with-strict-sandbox-mode-on), three actions follow your session's [permission mode](https://code.claude.com/docs/en/permissions.md#permission-modes) even after you allow a device:

* Opening a URL on the device, for example to test a deep link or load a page in the device's Safari, because a URL can carry data off the device.
* Building the app, because `xcodebuild` runs your project's build scripts on your Mac. Checking on a build already in progress doesn't prompt.
* Installing and launching the app, because Claude can run any app it names, not only the one you're building.

### Test your app with strict sandbox mode on

If [Bash sandboxing](https://code.claude.com/docs/en/sandboxing.md) and [strict sandbox mode](https://code.claude.com/docs/en/sandbox-setup.md#turn-off-the-retry-with-strict-sandbox-mode) are on in your [user, project, or local settings](https://code.claude.com/docs/en/settings.md#find-or-create-your-settings-files), Claude's simulator tools refuse the [build, run, and open URL actions](#actions-that-follow-your-permission-mode). Those actions are blocked because they would run on your Mac outside the sandbox.

To keep testing with strict sandbox mode on, run your app on a simulator from Xcode, then ask Claude to tap, type, and take screenshots on that simulator.

To let Claude build and run your app, turn strict sandbox mode off, which also lets Claude [retry shell commands outside the sandbox](https://code.claude.com/docs/en/sandbox-setup.md#the-unsandboxed-retry-escape-hatch):

1. In the desktop app, open **Settings > Code** or **Settings > Claude Code**, whichever you see, and turn off the **Strict sandbox mode** toggle. When you turn it off, you change your user settings, which apply across your projects.
2. Remove `"allowUnsandboxedCommands": false` from the `sandbox` object in any user, project, or local settings file that still sets it. If you commit that edit to `.claude/settings.json`, it also applies to your teammates.

### Turn off simulator access

To take away Claude's simulator tools, turn off simulator access in the desktop app's settings.

If the simulator pane shows "Claude's iOS Simulator tools are turned off by your organization.", your organization set one of these settings:

* If your organization requires the [sandbox](https://code.claude.com/docs/en/sandboxing.md), Claude's simulator tools are off on Claude Desktop v5.1231.0 or later. The sandbox is required when an administrator sets `sandbox.enabled` to `true` and `sandbox.allowUnsandboxedCommands` to `false` in [managed settings](https://code.claude.com/docs/en/managed-settings.md). You can still tap in the simulator pane yourself.
* If your organization sets Claude Desktop's [`allowedWorkspaceFolders`](https://claude.com/docs/third-party/claude-desktop/configuration#allowedworkspacefolders) policy on the Mac, Claude's simulator tools are off on Claude Desktop v5.1231.0 or later.
* The `disableMobileSimulatorTools` [managed setting](https://code.claude.com/docs/en/desktop.md#managed-settings) blocks Claude's simulator tools. The simulator pane stays usable for your own taps, and the setting can't be overridden from within the app.

To turn the tools back on, ask your administrator to remove the sandbox requirement, `allowedWorkspaceFolders`, or `disableMobileSimulatorTools`, whichever your organization set. If you're the administrator and you require the sandbox, you can instead [keep simulator tools on with a required sandbox](#keep-simulator-tools-on-with-a-required-sandbox).

If the pane shows "The simulator isn't available while the full VM sandbox is required.", your organization set the `requireCoworkFullVmSandbox` policy key. That key disables the simulator pane and Claude's simulator tools until your administrator removes the key.

### Keep simulator tools on with a required sandbox

If you require the sandbox in managed settings, Claude's iOS Simulator tools are off on Claude Desktop v5.1231.0 or later. To turn them back on and still require the sandbox, set [`allowMobileSimulatorToolsOutsideSandbox`](https://code.claude.com/docs/en/settings-reference#allowmobilesimulatortoolsoutsidesandbox) to `true` in your managed settings.

> [!WARNING]
>
> When you set `allowMobileSimulatorToolsOutsideSandbox` to `true`, build scripts and apps that Claude runs with the simulator tools run on the Mac outside the sandbox.

Add the key wherever you require the sandbox, which can be server-managed settings, the Mac, or both:

* **[Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md)**: add the key if you set `sandbox.enabled` to `true` and `sandbox.allowUnsandboxedCommands` to `false` there.
* **The Mac**: add the key if you set `sandbox.enabled` to `true` and `sandbox.allowUnsandboxedCommands` to `false` in the Mac's [MDM profile or managed settings file](https://code.claude.com/docs/en/managed-settings.md#where-each-mechanism-stores-the-policy). Add it to the `com.anthropic.claudecode` MDM profile if that profile [sets any policy key](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources). Otherwise, add it to the managed settings file.

If you set `disableMobileSimulatorTools` to `true`, or `allowedWorkspaceFolders` on the Mac, remove whichever you set: the tools stay off while either is set, even with `allowMobileSimulatorToolsOutsideSandbox`.

This `managed-settings.json` keeps the required sandbox and turns Claude's simulator tools back on:

```json managed-settings.json theme={null}
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false
  },
  "allowMobileSimulatorToolsOutsideSandbox": true
}
```

On each Mac, have the user quit and reopen Claude Desktop so it reloads managed settings.

To confirm the change, have a developer open the simulator pane and ask Claude to build and run their app.

If the pane still shows "Claude's iOS Simulator tools are turned off by your organization." after a restart, check for a misconfiguration, for example:

* You require the sandbox in server-managed settings and on the Mac, and you set the key in only one. Add it to both.
* You set the key in the managed settings file on a Mac whose MDM profile sets a policy key. Move it to the profile.
* You set the key to the string `"true"`. Use the Boolean `true`.

## Test your app on an iPhone Duo

You can test your app on an iPhone Duo simulator in the simulator pane and fold the device into each of its poses: closed, half open, and open. To test on one, you need:

* Claude Desktop v4.29.0 or later, which is newer than the v1.24012.0 that the simulator pane itself requires. To update, open **Claude > Check for Updates…**, then restart the app.
* Xcode 27.1 or later with its iOS simulator runtime, which includes the iPhone Duo simulator. For Xcode 27.1, that runtime is iOS 27.1. If it's missing, [download it from Xcode's Components settings](https://developer.apple.com/documentation/xcode/downloading-and-installing-additional-xcode-components). If you have more than one Xcode installed, [select Xcode 27.1 or later](#choose-which-xcode-the-simulator-pane-uses).

To open an iPhone Duo in the pane, name it in your request or [switch the pane to it yourself](#control-the-simulator-yourself). If the list of devices doesn't include an iPhone Duo yet, select **Add simulator…** at the end of that list and choose an iPhone Duo device type.

For example, to have Claude check one screen of your app in each pose:

```text theme={null}
Run the app on the iPhone Duo simulator and check the settings screen closed, half open, and open.
```

### Fold an iPhone Duo

* **Fold it yourself**: click one of the three pose buttons next to the rotate button. Hold the pointer over one to see its name: **Closed**, **Half open**, or **Open**. For an angle between those poses, move the pointer over the pose buttons, then drag the slider that appears above them.
* **Ask Claude to fold it**: ask for one of the three poses, or for a half-open hinge angle from 1 to 179 degrees.

### When Claude asks to export Xcode agent skills

Before a layout check on an iPhone Duo, Claude may ask whether to export Xcode's agent skills to your [personal skills folder](https://code.claude.com/docs/en/skills.md#where-skills-live). These skills come with Xcode to guide coding agents, and once they're in that folder, Claude Code loads them in your other projects too. They include a skill for getting your app's layout ready for the iPhone Duo.

## Test a tvOS or visionOS app

You can test a tvOS app on an Apple TV simulator, or a visionOS app on an Apple Vision Pro simulator, in the simulator pane. In addition to the pane's [requirements](#requirements), you need the following:

* Claude Desktop v18.35363.0 or later. If you see an error that ends in `isn’t supported. Use an iPhone or iPad simulator instead.`, open **Claude > Check for Updates…** to update, then restart Claude Desktop.
* The tvOS simulator runtime for an Apple TV, or the visionOS simulator runtime for an Apple Vision Pro. If it's missing, [download it from Xcode's Components settings](https://developer.apple.com/documentation/xcode/downloading-and-installing-additional-xcode-components).
* An Apple TV or Apple Vision Pro simulator. If you don't have one, [create it in Device Hub](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub) on Xcode 27, or under **Window > Devices and Simulators** on Xcode 26 and earlier. From the **Add simulator…** item in the pane's device list, you can create only iOS simulators.

To open an Apple TV or Apple Vision Pro simulator in the pane, tell Claude which simulator to use when you ask it to run your app.

For example, this prompt asks Claude to build a tvOS app and check it on an Apple TV simulator:

```text theme={null}
Build the app, run it on the Apple TV simulator, and check the settings screen.
```

You can also [use the pane's controls](#control-the-simulator-yourself) to switch to an Apple TV or Apple Vision Pro simulator, save screenshots and recordings of it, and detach it.

### Control an Apple TV

To control your tvOS app on an Apple TV simulator, click the buttons on the remote next to the TV screen in the simulator pane. To use your keyboard, click the TV screen first. Press the arrow keys to move, **Return** to select, and **Esc** to go back. Select a text field and type to enter text.

To test swipe and long-press gestures, use a physical Apple TV.

### Control an Apple Vision Pro

To use your visionOS app on an Apple Vision Pro simulator, click the simulator's screen in the simulator pane to tap, and type to enter text. Click and hold to pinch and hold, and drag to pinch and drag. To open Home View, click **Home** under the screen. To test a two-handed zoom, ask Claude to zoom.

To look around or move through the simulated room, click an arrow on the **Look** or **Move** pad next to the simulator's screen, or use your mouse or keyboard:

| Action | Mouse | Keyboard, after you click the screen |
| :- | :- | :- |
| Look around | Right-drag or **Control**-drag on the screen | **Option** with an arrow key |
| Move forward, back, or sideways | Scroll on the screen | **Option+Shift** with an arrow key |

To return to the starting view, click the **Reset view** arrow between the **Look** and **Move** pads.

Claude can tap and type in your app, but it can't look around or move through the room. If your app's window is out of view, look or move until you see it, then ask Claude to check the app.

## Limitations

Claude drives simulated devices only and can't control a physical iPhone or iPad. To test on one, run the app on it from Xcode yourself, then describe what you see or attach a screenshot to the conversation for Claude to work from.

## Troubleshooting

### The simulator pane doesn't open when Claude runs the app

Claude may not have recognized that you wanted to run or test the app, or the simulator tooling may be missing. Check the following:

* State the goal explicitly, for example "run the app in the iOS Simulator and tap through the signup flow".
* Confirm Xcode and the iOS simulators are installed and that you're using a [recommended Xcode version](#requirements).
* If your organization manages Claude Code, the [simulator tools may be disabled by policy](#turn-off-simulator-access).
* If you're in an Enterprise organization that has a HIPAA configuration enabled, or you use a [third-party provider](https://code.claude.com/docs/en/third-party-integrations.md), the simulator pane isn't available to you.
* The simulator pane requires Claude Desktop v1.24012.0 or later. Open **Claude > Check for Updates…**, then restart the app.

### The simulator pane says no simulators were found

Xcode is installed but has no iOS simulators to list. The simulator pane shows the setup steps to follow and checks them off as each one completes. To install the missing piece manually, download the iOS simulator runtime from Xcode's settings, or run `xcodebuild -downloadPlatform iOS`.

## See also

* [Computer use in Desktop](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer): screen control for apps without a dedicated pane
* [Computer use from the CLI](https://code.claude.com/docs/en/computer-use.md): how the CLI reaches the iOS Simulator
* [Run a session in its own worktree](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree): how sessions isolate changes
* [Get started with Claude Code Desktop](https://code.claude.com/docs/en/desktop-quickstart.md)
