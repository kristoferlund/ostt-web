---
description: Download the signed OSTT Dictation menu bar app for macOS 15 or later, or set up a terminal popup with Homebrew and Shortcuts.app.
---

# macOS Setup

::: tip OSTT Dictation for macOS
[Download the signed and notarized DMG](https://github.com/kristoferlund/ostt-macos-dictate/releases/latest/download/OSTT-Dictation.dmg) for macOS 15 or later on Apple Silicon or Intel. Drag **OSTT Dictation** into Applications and open it. [Choose a model and allow the microphone](/guide/plugins/macos#install). Press `⌥Space` to start and stop, then `⌘V` to paste. [Automatic paste and hold-to-talk](/guide/plugins/macos#permissions) are optional.
:::

This page sets up the terminal popup instead. The recommended popup setup uses Shortcuts.app. It is built into macOS and does not require a third-party automation tool.

## Install OSTT

```bash
curl -fsSL https://ostt.ai/install | bash
ostt model
```

Prefer Homebrew?

```bash
brew tap kristoferlund/ostt
brew install ostt
ostt model
```

`ostt model` picks a transcription model. Local models need no account; for a cloud model, run `ostt auth login` first.

Homebrew installs OSTT as a managed package and supports normal uninstall with `brew uninstall ostt`. The install script (`curl -fsSL https://ostt.ai/install | bash`) detects your platform and architecture automatically and is the simplest option.

## Locate the Binary

Shortcuts.app requires the full path to the OSTT binary. Find it with:

```bash
which ostt
```

Typical locations:

| Install method | Path |
| --- | --- |
| Install script | `~/.local/bin/ostt` |
| Homebrew (Intel) | `/usr/local/bin/ostt` |
| Homebrew (Apple Silicon) | `/opt/homebrew/bin/ostt` |

## Terminal Requirement

For popup mode, OSTT auto-detects Ghostty, kitty, or Alacritty. The installer warns you if none are installed. Ghostty is recommended on macOS.

Ghostty is launched as a separate app instance for OSTT, which keeps the popup workflow separate from your regular terminal windows.

Set a terminal explicitly if needed:

```toml
[popup]
terminal = "ghostty"
```

## Bind a Hotkey

1. Open Shortcuts.app.
2. Click `+` to create a new shortcut.
3. Add the `Run Shell Script` action.
4. Replace the default script with the full path to OSTT:

```bash
/opt/homebrew/bin/ostt launch --paste
```

Use the path from `which ostt` if yours differs.

5. Name the shortcut `OSTT`.
6. Open the shortcut details (click the info button, the encircled `i`) and select **Add Keyboard Shortcut**.
7. Press `Control+Space`.

> **Note:** `Control+Space` is the suggested default for macOS because many other key combinations are reserved by the system. If you use more than one input source, macOS binds `Control+Space` to "Select the previous input source"; pick another combination or change that shortcut under System Settings > Keyboard > Keyboard Shortcuts > Input Sources. If you choose a different shortcut, verify it does not collide with an existing system or application hotkey.

The suggested hotkey differs from the one used on Linux platforms because macOS reserves more keyboard shortcuts at the system level.

## Usage

1. Press your hotkey to open the popup and start recording.
2. Speak.
3. Press the same hotkey again to stop recording and transcribe.
4. With `--paste`, OSTT inserts the text into the app that regains focus after the popup closes.

The second hotkey press runs `ostt launch` again. OSTT detects the existing recording process and sends it a signal to finish recording.

The first time you record, macOS may ask for microphone access. Allow access for the terminal app that opens the OSTT popup.

## Multiple Shortcuts

Create additional Shortcuts.app shortcuts for different workflows:

| Shortcut | Shell command | Result |
| --- | --- | --- |
| OSTT | `/path/to/ostt launch --paste` | Record, transcribe, paste |
| OSTT Clean | `/path/to/ostt launch --paste -p clean` | Record, clean up text, paste |
| OSTT Copy | `/path/to/ostt launch -c` | Record, transcribe, copy |

## Output Options

```bash
ostt launch -c              # Copy to clipboard
ostt launch --paste         # Paste into focused app
ostt launch -o file.txt     # Write to file
ostt launch --paste -p clean # Process and paste
```

## Troubleshooting

Verify OSTT and a supported terminal are installed:

```bash
which ostt
which ghostty || which kitty || which alacritty
```

Test launch directly:

```bash
ostt launch -c
```

Test paste output directly:

```bash
ostt launch --paste
```

If clipboard output is missing, make sure `-c` is in the shell command. Without `-c`, output goes to stdout inside the popup.

The popup sends `cmd+v` through the terminal or automation process. If macOS asks for permission, check that process (for example, Ghostty) in **System Settings > Privacy & Security**. The [permission name depends on your macOS version](/guide/plugins/macos#permissions). To paste manually instead, use `ostt launch -c` and press `cmd+v` yourself.

With `--paste`, OSTT waits for the previous app to regain focus before sending `cmd+v`. If paste still lands in the wrong app, increase `post_popup_delay_ms` in `[output.paste]`.

macOS full-screen apps run in their own Space. Other windows cannot appear on top of a full-screen Space, so switch out of full-screen mode if the popup is hidden.
