---
description: Dictate on macOS with only microphone access. Use Option-Space to start and stop, then paste with Command-V. Learn which permissions automatic paste and live typing need.
---

# OSTT Dictation for macOS

Press **Option-Space** (`⌥Space`), speak, then press it again. When you see **Copied**, press **Command-V** (`⌘V`) wherever you want the text. All you need to allow is **Microphone**.

[OSTT Dictation](https://github.com/kristoferlund/ostt-macos-dictate) lives in the menu bar. Choose a local model to transcribe on your Mac or use a cloud model. No terminal opens while you dictate.

[Download OSTT Dictation for Mac](https://github.com/kristoferlund/ostt-macos-dictate/releases/latest/download/OSTT-Dictation.dmg) · [Install](#install) · [Permissions](#permissions)

| Key | Action |
| --- | --- |
| `⌥Space` | Start recording or stop and transcribe |
| `⌘V` | Paste the copied text |
| `Esc` while dictating | Cancel without replacing the clipboard |

In apps you choose, dictation can also take spoken instructions. For example, enable **Ghostwriter** and screenshots for Slack, then say "reply saying I can't make it." Your agent uses the current window to draft a reply.

## Features

- **Dictation shortcut:** Change the start/stop shortcut in Setup. Hold-to-talk is [optional](#permissions).
- **Local and cloud models:** Run Parakeet, Whisper, Moonshine, Voxtral, or Cohere Transcribe 2 locally with a compatible OSTT CLI, or choose a cloud model.
- **Streaming dictation:** A [streaming local model](/guide/streaming) transcribes in the background as you speak. You can also enable live typing with app control.
- **Recording pill and menu bar icon:** A pill with a live level meter and cancel and finish buttons that never takes keyboard focus, and a menu bar icon that shows when OSTT is recording or transcribing.
- **Per-app context-aware dictation:** Choose a [processing action](/guide/processing) and an optional window screenshot per app from the menu bar card.
- **Media pause:** Pauses music and videos while you record and plays them again when you stop.
- **Safe fallbacks:** Pastes only into the window you started in, and never into a password field; otherwise the text goes to the clipboard. Failed AI actions fall back to your words as heard.

## Requirements

- macOS 15 or later, on Apple Silicon or Intel.
- OSTT 0.0.32 or later, and 0.0.38 or later for streaming dictation. The setup installs or updates OSTT if needed, and the app uses your OSTT's models, credentials, and configuration.
- For context-aware dictation, sign in to an agent CLI that reads the prompt from stdin, such as Claude Code, Codex, OpenCode, or Gemini CLI. Run `ostt agent list` to see which agents OSTT detects. Plain dictation needs no agent.

## Install

1. [Download the latest DMG](https://github.com/kristoferlund/ostt-macos-dictate/releases/latest/download/OSTT-Dictation.dmg). The app and DMG are signed with Developer ID and notarized by Apple.
2. Open the DMG, drag **OSTT Dictation** into **Applications**, and launch it from there.
3. Follow **Get started**. Setup uses your existing OSTT installation and model if it finds them.
4. Allow **Microphone**, check the **Start/stop** shortcut, and click **Done**. If `⌥Space` is in use, click the shortcut and press another combination.

| Item | Why |
| --- | --- |
| OSTT command-line app | Does the recording, transcription, and processing. **Install OSTT…** or **Update OSTT…** runs the [official installer](/guide/installation) in Terminal; nothing is installed without you. |
| Transcription model | **Choose Model…** offers Parakeet Ultra, Whisper Small, and Whisper Base, then downloads and selects your choice. **Other Model…** opens the full `ostt model` picker. |
| Microphone | To hear you. |

To reopen Setup, click the **five-bar OSTT waveform** in the menu bar, then the gear. The waveform turns red while recording.

## Permissions

**You can skip System & App Protection Override.** With **Automatic paste** off, macOS tells OSTT when you press the registered shortcut. OSTT records your voice, transcribes it, and writes the result to the clipboard. You decide where to paste it. This replaces whatever you copied earlier, and the text stays on the clipboard until you copy something else.

### What changes with automatic paste?

| Feature | What OSTT does |
| --- | --- |
| Automatic paste | Checks that the original window still has focus, sends `⌘V` on your behalf, then restores the previous clipboard if it hasn't changed. |
| Hold to talk | Watches for a single modifier key, such as Right Option, being pressed and released. A regular start/stop shortcut doesn't need this. |
| Live typing | Sends keystrokes to the original window as a streaming model recognizes words. |

These features use system-wide keyboard events. **On macOS 27.3 or later, they require full control of your Mac and all apps.** That permission is broader than inserting text: it can allow an app to monitor keyboard input and control other apps. [Apple explains what the grant allows](https://support.apple.com/en-us/149699). If you prefer to keep that access off, use `⌥Space` and `⌘V`.

### Enable or turn off automatic paste

Click the **OSTT waveform > gear > Optional controls**, turn on **Automatic paste**, and follow the button to **System Settings > Privacy & Security**. The permission name depends on your macOS version:

| macOS | Setting |
| --- | --- |
| 27.3 or later | System & App Protection Override |
| 27.0–27.2 | Device Control and Data Access |
| 15–26 | Accessibility |

On **macOS 27.3 or later**, click **Open Settings…** in Setup. Click **+** and select **OSTT Dictation** from Applications if it isn't listed.

- **Choose Apps** limits access to selected apps. OSTT continues to copy, just as it does without a grant.
- **Override System Protections** grants the full access needed for automatic paste. Once granted, you can also choose a hold key and turn on live typing in Setup.

On earlier versions, click **Allow…** and turn on **OSTT Dictation** in the corresponding pane.

**To switch back**, turn off **Automatic paste**. This also stops hold-key monitoring and live typing. To revoke the macOS permission itself, remove OSTT Dictation from the same pane or turn off its switch. If you upgraded with full access, OSTT keeps your previous automatic paste and shortcut settings.

**Already listed but still copying?** Check that **Automatic paste** is on and that access covers all apps. Quit and reopen OSTT Dictation. If you upgraded from v0.2.8 or earlier, the entry may belong to the old signing identity. Quit the app, remove only its old entry with **−**, then use **+** to add the copy in Applications.

### Screenshots

**Screen Recording is separate and optional.** Plain dictation doesn’t take screenshots. Enable it only if you want to share a window with an agent in [selected apps](#context-aware-dictation).

## Dictate

OSTT records from the default input device; pick it in **System Settings > Sound**. While you speak, the pill at the bottom of the screen shows a live level meter: `✕` cancels, and `✓` stops and transcribes.

With **Automatic paste** enabled and full access granted, choose a key under **Hold to talk**. Hold it while speaking and release it to paste. A quick tap normally cancels. Enable **Tap to start and stop** if you want to tap once to record and again to finish.

**Live typing** is off by default. With it turned on and a streaming local model selected, words appear in the original window as you speak. If you switch windows, typing pauses and catches up when you return. If you finish in a different window, the full text goes to the clipboard. Apps with a processing action always stream silently so your words are processed first.

When a local model is selected, the app starts the [daemon](/guide/daemon) if needed, so dictation starts at once.

## Context-Aware Dictation

The setup offers to add two processing actions to `~/.config/ostt/ostt.toml`, using the agent and model you pick:

- **Ghostwriter** (`ghostwriter`) tidies up your words and carries out spoken instructions such as "finish this sentence as a haiku" or "reply saying I can't make it".
- **Text cleanup** (`clean`) only fixes misheard words, punctuation, and filler.

Click the OSTT waveform in the menu bar. Expand an app to pick a processing action and choose whether to send a screenshot of its window. Every other app keeps plain transcription, and no screenshot is taken unless you turn it on for that app.

Agents run with their tools switched off, so text on screen cannot make them run commands or touch files. Screen Recording permission applies the next time the app starts, so quit and reopen OSTT Dictation after allowing it.

## Update and Remove

When a new version is out, a dot appears on the OSTT waveform and the card offers **Download…**. Quit the app and replace it in Applications with the one in the new DMG. OSTT itself updates the way you installed it: run the installer again, or `brew upgrade ostt`.

To remove the app, turn off **Start at login**, quit it, and move it to the Trash. Its settings and saved recordings stay until you remove them:

```bash
defaults delete io.github.kristoferlund.ostt-dictate
rm -rf ~/Library/Application\ Support/OSTT\ Dictation
```

The [README](https://github.com/kristoferlund/ostt-macos-dictate#readme) has the full details, including how to build the app yourself.
