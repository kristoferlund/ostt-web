---
description: Native desktop dictation plugins powered by OSTT. Hold a hotkey, speak into any app without a terminal popup, stream text live or in the background, and run per-app AI actions.
---

# Dictation Plugins

OSTT dictation plugins integrate OSTT directly into your desktop environment's dictation workflow. Instead of opening a terminal popup, you hold or press a system hotkey, speak into whichever app has focus, and let OSTT handle transcription and delivery in the background.

Every plugin uses the same local `ostt` CLI underneath, so your chosen model, [daemon](/guide/daemon), [keywords](/guide/commands#keyword), [replace rules](/guide/configuration#text-replace), [processing actions](/guide/processing), and `ostt history` all work identically across the terminal and your desktop.

## What Plugins Add Over the Popup

The built-in [`ostt launch`](/guide/commands#launch-popup) popup works on any Linux desktop or macOS with a single hotkey. A native dictation plugin goes further by integrating with the desktop directly:

- **No terminal window:** A compact, non-focus-stealing recording indicator replaces the popup terminal, so keyboard focus stays in the app you are typing in.
- **Streaming dictation (live or background):** With a [local streaming model](/guide/streaming), plugins can either type committed words into the focused window while you speak, or stream silently in the background so the complete text pastes with near-zero wait as soon as you stop.
- **Per-app context-aware dictation:** Assign different [processing actions](/guide/processing) to different apps — plain transcription in a terminal, text cleanup in notes, or an AI agent with an optional window screenshot in chat and email.
- **Focus-safe delivery:** If you switch windows while transcribing or processing, text is copied to the clipboard instead of landing in the wrong app.

## Available Plugins

| Platform | Plugin | Status | Guide |
| --- | --- | --- | --- |
| **Omarchy (Linux / Hyprland)** | [`ostt-omarchy-dictate`](https://github.com/kristoferlund/ostt-omarchy-dictate) | Available (Omarchy 4.5+) | [Omarchy Dictation Plugin](/guide/plugins/omarchy) |
| **macOS** | [`ostt-macos-dictate`](https://github.com/kristoferlund/ostt-macos-dictate) | Beta (macOS 15+, not yet notarized) | [macOS Dictation App](/guide/plugins/macos) |

Looking for popup hotkey setup on another desktop? See [Omarchy / Hyprland](/guide/platforms/hyprland), [GNOME](/guide/platforms/gnome), [KDE Plasma](/guide/platforms/kde), or [macOS](/guide/platforms/macos).

## Building Your Own Integration

OSTT exposes a headless CLI interface designed for desktop plugins, window managers, and editor extensions:

- `ostt model current --format json` reports the active provider, model, and `"streaming": true|false`.
- `ostt transcribe - --stream --format jsonl` streams 16 kHz mono `s16le` PCM from stdin and emits `partial` (`committed` / `tentative`) and `final` JSONL events.
- `ostt transcribe -` and `--input-format s16le` transcribe audio from stdin without saving a recording first.
- `ostt process - <action>` runs a processing action on text piped to stdin.
- `ostt paste` pastes text from stdin using `[output.paste]` settings.
- `--format json` and `--format jsonl` emit structured JSON errors on stderr (`{"error": {"kind", "message", "causes"}}`).

See [Streaming Transcription](/guide/streaming) and [Commands](/guide/commands) for the full CLI contract.
