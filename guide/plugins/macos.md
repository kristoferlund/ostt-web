---
description: Install OSTT Dictation on macOS 15 or later. Set up hold-to-talk, automatic paste, microphone and app control permissions, live typing, and optional screenshots.
---

# OSTT Dictation for macOS

[OSTT Dictation for macOS](https://github.com/kristoferlund/ostt-macos-dictate) makes OSTT the dictation tool on your Mac. Hold Right Option and speak; OSTT transcribes with your chosen local or cloud model and pastes the text into the app you are typing in. No terminal opens. It lives in the menu bar and is the macOS counterpart of the [Omarchy Dictation Plugin](/guide/plugins/omarchy).

[Download OSTT Dictation for Mac](https://github.com/kristoferlund/ostt-macos-dictate/releases/latest/download/OSTT-Dictation.dmg) · [Install](#install) · [Permissions](#permissions)

| Key | Action |
| --- | --- |
| Hold `Right Option` | Record while held, paste on release |
| Tap `Right Option` with **Tap to start and stop** enabled | Tap once to start and again to finish |
| A start/stop shortcut you choose | Start, or stop and paste |
| `Esc` while dictating | Cancel without pasting |

In apps you choose, dictation can also take spoken instructions. For example, enable **Ghostwriter** and screenshots for Slack, then say "reply saying I can't make it." Your agent uses the current window to draft a reply.

## Features

- **System-wide dictation keys:** A hold-to-talk key and a start/stop shortcut that work in any app.
- **Local and cloud models:** Run Parakeet, Whisper, Moonshine, Voxtral, or Cohere Transcribe 2 locally with a compatible OSTT CLI, or choose a cloud model.
- **Streaming dictation (live or background):** With a [streaming local model](/guide/streaming), types words into the focused window as you speak, or streams silently and pastes the complete text with near-zero wait when you stop.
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

| Item | Why |
| --- | --- |
| OSTT command-line app | Does the recording, transcription, and processing. **Install OSTT…** or **Update OSTT…** runs the [official installer](/guide/installation) in Terminal; nothing is installed without you. |
| Transcription model | **Choose Model…** offers Parakeet Ultra, Whisper Small, and Whisper Base, then downloads and selects your choice. **Other Model…** opens the full `ostt model` picker. |
| Microphone | To hear you. |
| App control | Detects the hold-to-talk key and sends keystrokes to paste or type into the focused app. See [Permissions](#permissions) for the name on your Mac. |

To reopen Setup, click the **five-bar OSTT waveform** in the menu bar, then the gear. The waveform turns red while recording.

## Permissions

Allow **Microphone** to record your voice. For hold-to-talk, automatic paste, and live typing, OSTT Dictation also needs permission to control other apps. Find it in **System Settings > Privacy & Security**:

| macOS | Setting |
| --- | --- |
| 27.3 or later | System & App Protection Override |
| 27.0–27.2 | Device Control and Data Access |
| 15–26 | Accessibility |

On **macOS 27.3 or later**, click **Open Settings…** in Setup. Click **+** and select **OSTT Dictation** from Applications. macOS offers a choice:

- **Choose Apps** limits access to selected apps. Setup won’t show a full check mark. You can set a **Start/stop** shortcut under **Dictation keys**, then paste the copied transcript yourself with `⌘V`.
- **Override System Protections** grants broad control of your Mac, including the ability to monitor keyboard input. OSTT Dictation uses system-wide keyboard events for hold-to-talk and automatic text insertion. Review [Apple’s explanation of this permission](https://support.apple.com/en-us/149699) before deciding.

On earlier versions, click **Allow…** and turn on **OSTT Dictation** in the corresponding pane.

**Already listed but still unchecked?** Quit and reopen the app. If you upgraded from v0.2.8 or earlier, the entry may belong to the old signing identity. Quit the app, remove only its old entry with **−**, then use **+** to add the copy in Applications.

**Screen Recording is separate and optional.** Plain dictation doesn’t take screenshots. Enable it only if you want to share a window with an agent in [selected apps](#context-aware-dictation).

## Dictate

OSTT records from the default input device; pick it in **System Settings > Sound**. While you speak, the pill at the bottom of the screen shows a live level meter: `✕` cancels, and `✓` stops and transcribes.

By default, typing with Right Option held or tapping it for less than 0.3 seconds cancels dictation. To start and stop with a quick tap instead, turn on **Tap to start and stop** under **Dictation keys**. Holding the key still works.

**Live typing** is off by default, because it types into whichever window has focus. With it turned on and a streaming local model selected, words are typed into the focused window as you speak. If you switch to another window, typing pauses so nothing lands in the other app, and catches up when you return. If you finish in a different window, the full text goes to the clipboard. Apps with a processing action always stream silently, so your words are processed before they are pasted.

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
