---
description: OSTT Dictation for macOS (beta), a menu bar app that makes OSTT your Mac's dictation tool. Hold a key, speak, and the text lands in the focused app, with local models on Metal and per-app AI actions.
---

# macOS Dictation App (Beta)

[OSTT Dictation for macOS](https://github.com/kristoferlund/ostt-macos-dictate) makes OSTT the dictation tool on your Mac. Hold Right Option and speak; OSTT transcribes with your chosen local or cloud model and pastes the text into the app you are typing in. No terminal opens. It lives in the menu bar and is the macOS counterpart of the [Omarchy Dictation Plugin](/guide/plugins/omarchy).

::: warning Beta
The app is in beta, and you can use it today. The builds are not yet signed with an Apple Developer ID or notarized, so macOS blocks the first launch. Open it anyway from **System Settings > Privacy & Security > Open Anyway**. Please [report anything that goes wrong](https://github.com/kristoferlund/ostt-macos-dictate/issues).
:::

| Key | Action |
| --- | --- |
| Hold `Right Option` | Record while held, paste on release |
| Tap `Right Option` (with **Tap to start and stop** on) | Start; tap again to stop and paste |
| A start/stop shortcut you choose | Start, or stop and paste |
| `Esc` while dictating | Cancel without pasting |

In apps you choose, dictation can also take spoken instructions. Say "reply saying I can't make it" in Slack, and **Ghostwriter**, running on the AI agent you already use, reads the window and writes the reply.

## Features

- **System-wide dictation keys:** A hold-to-talk key and a start/stop shortcut that work in any app.
- **Local and cloud models:** Runs Parakeet, Whisper, Moonshine, and Voxtral locally on the GPU through Metal, or any cloud model OSTT supports.
- **Streaming dictation (live or background):** With a [streaming local model](/guide/streaming), types words into the focused window as you speak, or streams silently and pastes the complete text with near-zero wait when you stop.
- **Recording pill and menu bar icon:** A pill with a live level meter and cancel and finish buttons that never takes keyboard focus, and a menu bar icon that shows when OSTT is recording or transcribing.
- **Per-app context-aware dictation:** Choose a [processing action](/guide/processing) and an optional window screenshot per app from the menu bar card.
- **Media pause:** Pauses music and videos while you record and plays them again when you stop.
- **Safe fallbacks:** Pastes only into the window you started in, and never into a password field; otherwise the text goes to the clipboard. Failed AI actions fall back to your words as heard.

## Requirements

- macOS 15 or later, on Apple Silicon or Intel.
- OSTT 0.0.32 or later, and 0.0.38 or later for streaming dictation. The setup installs or updates OSTT if needed, and the app uses your OSTT's models, credentials, and configuration.
- For context-aware dictation, an agent CLI you are signed in to that reads the prompt from stdin, such as Claude Code, Codex, OpenCode, or Gemini CLI. GitHub Copilot is not supported. `ostt agent list` shows them.

## Install

1. [Download the DMG](https://github.com/kristoferlund/ostt-macos-dictate/releases/latest/download/OSTT-Dictation.dmg) from the latest release. All versions are on [Releases](https://github.com/kristoferlund/ostt-macos-dictate/releases).
2. Drag **OSTT Dictation** into Applications and open it.
3. If macOS blocks the first launch, go to **System Settings > Privacy & Security** and click **Open Anyway**.

The setup window opens with **Get started**: the four things dictation needs, each checked off once it is in place.

| Item | Why |
| --- | --- |
| OSTT command-line app | Does the recording, transcription, and processing. **Install OSTT…** or **Update OSTT…** runs the [official installer](/guide/installation) in Terminal; nothing is installed without you. |
| Transcription model | **Choose Model…** offers Parakeet Ultra, Whisper Small, and Whisper Base, then downloads and selects your choice. **Other Model…** opens the full `ostt model` picker. |
| Microphone | To hear you. |
| Accessibility | To notice the hold-to-talk key and paste into the focused app. |

Below them are the settings: the dictation keys, **Pause music and videos**, **Live typing** (off by default), context-aware dictation, and **Start at login**. The window opens again whenever something required is missing, and from the gear in the menu bar card.

## Dictate

OSTT records from the default input device; pick it in **System Settings > Sound**. While you speak, the pill at the bottom of the screen shows a live level meter: `✕` cancels, and `✓` stops and transcribes.

Right Option also types characters such as `@` and `é`, and still does: the app watches the key and never takes it from other apps. Typing with it held, or a tap shorter than 0.3 seconds, cancels instead of pasting.

Prefer to tap? Turn on **Tap to start and stop** under the dictation keys in the setup window (off by default). A tap shorter than 0.3 seconds then starts dictation, and the next tap stops it and pastes. Holding the key still records until you release it; recording starts once the 0.3 seconds have passed, so a character typed with the key, such as `Option+2` for `@`, never starts dictation.

**Live typing** is off by default, because it types into whichever window has focus. With it turned on and a streaming local model selected, words are typed into the focused window as you speak. If you switch to another window, typing pauses so nothing lands in the other app, and catches up when you return. If you finish in a different window, the full text goes to the clipboard. Apps with a processing action always stream silently, so your words are processed before they are pasted.

When a local model is selected, the app starts the [daemon](/guide/daemon) if needed, so dictation starts at once.

## Context-Aware Dictation

The setup offers to add two processing actions to `~/.config/ostt/ostt.toml`, using the agent and model you pick:

- **Ghostwriter** (`ghostwriter`) tidies up your words and carries out spoken instructions such as "finish this sentence as a haiku" or "reply saying I can't make it".
- **Text cleanup** (`clean`) only fixes misheard words, punctuation, and filler.

Click the microphone in the menu bar to choose the apps. Expand an app to pick a processing action, any of yours included, and whether to send a screenshot of its window. Every other app keeps plain transcription, and no screenshot is taken unless you turn it on for that app.

Agents run with their tools switched off, so text on screen cannot make them run commands or touch files. Screen Recording permission applies the next time the app starts, so quit and reopen OSTT Dictation after allowing it.

## Update and Remove

When a new version is out, a dot appears on the menu bar microphone and the card offers **Download…**. Replace the app in Applications with the one in the new DMG. OSTT itself updates the way you installed it: run the installer again, or `brew upgrade ostt`.

To remove the app, turn off **Start at login**, quit it, and move it to the Trash. Its settings and saved recordings stay until you remove them:

```bash
defaults delete io.github.kristoferlund.ostt-dictate
rm -rf ~/Library/Application\ Support/OSTT\ Dictation
```

The [README](https://github.com/kristoferlund/ostt-macos-dictate#readme) has the full details, including how to build the app yourself.
