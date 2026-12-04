---
description: Use OSTT as the dictation backend on Omarchy 4.5+ with the OSTT dictation plugin. Live or background streaming dictation, per-app AI actions with optional screenshots, bar widget, and media pause.
---

# Omarchy Dictation Plugin

On Omarchy 4.5 or later, the [OSTT dictation plugin](https://github.com/kristoferlund/ostt-omarchy-dictate) makes OSTT the engine behind Omarchy's built-in dictation keys. Hold a key and speak; OSTT transcribes with your chosen local or cloud model and inserts the text into the focused app. No terminal window opens.

The plugin installs OSTT for you, so you do not need the [standalone installer](/guide/installation) first.

| Key | Action |
| --- | --- |
| Hold `Right Alt` or `F9` | Record while held, deliver on release |
| `Super + Ctrl + X` | Start recording, or stop and deliver |
| `Super + Ctrl + Alt + X` | Cancel without delivering |

In apps you choose, dictation can also take spoken instructions. Say "reply saying I can't make it" in Slack, and an AI agent you already use reads the window and writes the reply. See [Context-Aware Dictation](#context-aware-dictation).

## Features

- **Omarchy dictation integration:** Works with Omarchy's dictation keys and appears under **Setup > Defaults > Dictation**.
- **Local and cloud models:** Runs Parakeet, Whisper, Moonshine, and Voxtral locally with GPU acceleration, or any cloud model OSTT supports.
- **Streaming dictation (live or background):** Automatically streams audio when a [streaming local model](/guide/streaming) is active, with a toggle to choose between typing words as you speak or pasting the complete transcript instantaneously when you stop.
- **Non-focus-stealing pill & bar widget:** Shows live input levels, recording/transcribing/processing status, and quick cancel/finish controls without taking keyboard focus.
- **Per-app context-aware dictation:** Choose a processing action and opt-in window screenshot per app from the bar widget.
- **Media pause:** Automatically pauses playing MPRIS media while recording and resumes when done.
- **Safe fallbacks:** Focus changes fall back to the clipboard; failed AI actions fall back to your raw transcript; failed transcriptions keep the audio so you can retry.

## Install

Add the plugin:

```bash
omarchy plugin add https://github.com/kristoferlund/ostt-omarchy-dictate.git --enable
```

Then click the microphone that appears in the bar. The setup opens in a terminal and:

- installs OSTT from the AUR if it is missing (`ostt-cuda-bin` on an NVIDIA GPU when Arch's `cuda` 13 is already installed, `ostt-vulkan-bin` where Vulkan works, and `ostt-bin` otherwise) along with `ffmpeg`, `python`, `wtype`, and `grim`;
- asks you to choose a transcription model if none is selected, and for a local model offers to keep it loaded with the [daemon](/guide/daemon) so dictation starts instantly;
- offers context-aware dictation (requires OSTT 0.0.37 or later; an older OSTT install can be replaced by the AUR package);
- sets OSTT as Omarchy's dictation backend.

Afterwards OSTT is listed in **Setup > Defaults > Dictation**. Selecting it there (or running `~/.config/omarchy/plugins/io.github.kristoferlund.ostt-dictate/install`) re-runs setup to change your choices.

On an NVIDIA GPU, `ostt-cuda-bin` is the faster build for local models. Setup picks it only when `cuda` is already installed, because CUDA is several GB. See [GPU Acceleration](/guide/gpu-acceleration).

## Dictate

OSTT records from the default input device; pick it in Omarchy's audio settings. While you speak, a pill at the bottom of the screen shows a live level meter between two buttons: `✕` cancels, and `✓` stops and finishes. During transcription or processing the meter switches to a moving wave and the `✓` to a spinner. The pill follows your Omarchy theme and never takes keyboard focus.

### Bar Widget

The microphone in the bar reflects the current state:

| State | Icon |
| --- | --- |
| Not set up | Microphone; click it to run setup |
| Idle | Dimmed microphone |
| Recording | Microphone in the bar's alert color |
| Transcribing / Processing | Hourglass |
| Failed | Crossed-out microphone for 15 seconds; the tooltip shows the error |

- **Left-click:** Start dictation, or stop and deliver.
- **Right-click:** Cancel an active recording or pending transcription; when idle, open the settings card (per-app actions, **Pause media**, and **Type while speaking**).

Set `hideWhenIdle` to `true` in the widget settings to show the bar icon only while recording, transcribing, or right after an error.

### Media Pause & Focus Safety

Music and videos that are playing pause while you record and resume when you stop or cancel; players that were already paused stay paused. Toggle this with **Pause media** in the right-click card, via `ostt-dictate pause-media on|off`, or by setting `pause_media = false` at the top of `~/.config/ostt/dictate.toml`. Works with MPRIS-compatible players.

If you switch to a different window before dictation finishes, OSTT copies the transcript to the clipboard instead of pasting into the wrong app.

Dictated text is saved to `ostt history`. If transcription fails, the recording is kept and the notification includes the `ostt retry` command.

## Streaming Dictation

When you select a [local streaming model](/guide/streaming) (Nemotron, Moonshine Streaming, or Voxtral Realtime) in `ostt model`, the plugin automatically switches from record-then-transcribe to streaming mode. Running the [local daemon](/guide/daemon) is strongly recommended so streaming begins in under a millisecond with no model load delay.

Streaming gives you two ways to dictate, controlled by the **Type while speaking** toggle in the bar widget's right-click card:

### Type While Speaking ON (Default)

- As OSTT commits stable words, the plugin types them directly into the focused Wayland window while you are still talking (`wtype -`, sent over stdin so spoken words never appear in process arguments).
- Window focus is re-checked before every typed chunk. If you switch to another window mid-dictation (for example to look something up in a browser), live typing pauses so nothing leaks into the other app, then catches up automatically when you return to the original window. Only if you finish dictation while still in a different window is the full transcript copied to your clipboard instead.
- If `wtype` fails (for example in an XWayland app), the plugin automatically falls back to `ostt paste` once you stop speaking.

### Type While Speaking OFF (Background Streaming)

- Seeing words appear on screen while you speak can be distracting. Turning **Type while speaking** off keeps the screen completely still while you talk, while still streaming your audio to the model in the background.
- Because the model has already processed your speech by the time you release the key, the complete transcript pastes almost instantaneously when you stop — giving you the low-latency benefit of streaming without live text flicker.

Toggle this from the right-click bar card, from the CLI, or in `~/.config/ostt/dictate.toml`:

```bash
ostt-dictate live-typing off
ostt-dictate live-typing on
```

```toml
live_typing = false
```

### Streaming With Processing Actions

When the focused app has a [processing action](#context-aware-dictation) configured (such as `ghostwriter` or `clean`), the plugin always streams silently in the background regardless of the **Type while speaking** setting. Once you stop speaking, the finalized transcript is piped straight to the processing action and pasted after processing finishes.

## Context-Aware Dictation

In apps you choose, dictation routes your words through a [processing action](/guide/processing) backed by an AI agent you already use (Claude Code, Codex, OpenCode, Gemini CLI, and others). The agent cleans up your words and carries out spoken instructions. If you enable screenshots for that app, the agent also receives a capture of the focused window so it can match names, terminology, and tone on screen. Every other app keeps plain transcription.

Agents run with their tools switched off, so text on screen cannot make them run commands or touch files. Setup only offers agents that read prompts from stdin (keeping your words out of `/proc` command lines — so not GitHub Copilot). Run `ostt agent list` or see [Agents](/reference/agents) for details on each agent.

Setup adds two actions to `~/.config/ostt/ostt.toml`, using the agent and model you pick:

- **Ghostwriter** (`ghostwriter`) tidies up your words and carries out spoken instructions (for example, *"reply saying I can't make it"* or *"rewrite this like the other bullet points"*).
- **Text cleanup** (`clean`) fixes misheard words, punctuation, and filler without changing meaning.

If you already have an action with either ID, setup keeps your existing definition.

### Choose the Apps

Right-click the microphone in the bar. The card lists apps on visible workspaces alongside any already configured. Expand a row to select a processing action for that app and toggle window screenshots (off by default, and offered only for actions that support images).

Choices are stored in `~/.config/ostt/dictate.toml` by Hyprland window class, which you can also edit directly:

```toml
pause_media = true
live_typing = true

[apps]
"Slack" = { action = "ghostwriter", screenshot = true }
"obsidian" = { action = "clean" }
```

Any processing action works, including custom bash scripts (which receive the screenshot path in `$OSTT_ATTACHMENT`).

### Failure Fallbacks & Privacy

AI processing takes a few seconds; `Super + Ctrl + Alt + X` cancels a dictation that takes too long. If the agent fails or times out (60 seconds for the default actions), OSTT pastes your unprocessed words and notifies you why. If an app's config entry is invalid or screenshot capture fails, that dictation falls back to plain transcription with a notification.

Window screenshots capture the window's screen region and are stored in `$XDG_RUNTIME_DIR/ostt-dictate` with `0700`/`0600` permissions until dictation completes (or until the next dictation on failure, so `ostt retry` can reuse them).

## Command Line (`ostt-dictate`)

The plugin installs `ostt-dictate` into `~/.local/bin`, which drives the keys, pill, and bar widget and can also be called from scripts:

```bash
ostt-dictate start | stop | toggle | cancel
ostt-dictate status [--json] [--follow]
ostt-dictate levels
ostt-dictate apps
ostt-dictate map <class> [<action> [--screenshot]]
ostt-dictate pause-media [on|off]
ostt-dictate live-typing [on|off]
```

## Update and Remove

When a new plugin release is available, a dot appears on the bar microphone. Right-click it and choose **Update** to review the changelog, update the plugin, link any new scripts, and restart the Omarchy shell automatically.

To update from a terminal instead:

```bash
~/.config/omarchy/plugins/io.github.kristoferlund.ostt-dictate/update
```

Or via the Omarchy CLI (note that `omarchy plugin update` alone does not restart the shell):

```bash
omarchy plugin update io.github.kristoferlund.ostt-dictate --yes
omarchy restart shell
```

To remove the plugin:

```bash
~/.config/omarchy/plugins/io.github.kristoferlund.ostt-dictate/uninstall
omarchy plugin remove io.github.kristoferlund.ostt-dictate
```

`uninstall` switches dictation away from OSTT and removes the plugin scripts. OSTT itself, `~/.config/ostt/dictate.toml`, and your `ostt.toml` processing actions are left intact.

## Using Alongside the OSTT Popup

The plugin and the [installer's popup hotkeys](/guide/platforms/hyprland) use separate keys and work side by side: use the plugin for dictating directly into apps, and `ALT+SPACE` or `ALT+SHIFT+SPACE` for clipboard dictation or sending spoken prompts to your default coding agent.

See the [plugin repository](https://github.com/kristoferlund/ostt-omarchy-dictate) and the [Omarchy Dictation overview](/omarchy) for more details.
