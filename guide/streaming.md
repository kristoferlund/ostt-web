---
description: Real-time local streaming transcription in OSTT with Nemotron, Moonshine, and Voxtral models. Daemon setup, CLI JSONL streaming from stdin, and live or background dictation.
---

# Streaming Transcription

OSTT supports local streaming transcription: transcribing audio incrementally as it arrives over stdin instead of waiting until recording stops.

Streaming runs completely offline on your machine through OSTT's built-in [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) engine (with Metal, CUDA, or Vulkan GPU acceleration when available) and unlocks two workflows:

- **Live typing while speaking:** Words appear in your focused app as OSTT commits them.
- **Silent background streaming:** Keep the screen still while you talk, while OSTT transcribes incrementally in the background so the full transcript pastes almost immediately when you stop.

## Streaming Models

OSTT curates streaming models across three local engine families — NVIDIA **Nemotron** (`parakeet` provider), Useful Sensors **Moonshine Streaming** (`moonshine`), and Mistral **Voxtral Realtime** (`voxtral`).

Open the model picker and switch to the **Local Streaming** tab:

```bash
ostt model
```

| Model ID | Download | Languages | Notes |
| --- | ---: | --- | --- |
| `parakeet/nemotron-3.5-asr-streaming-0.6b` | 717 MiB | 28 languages | Cache-aware multilingual streaming FastConformer-RNNT with stable committed text. |
| `parakeet/nemotron-labs-unified-asr-0.6b` | 707 MiB | 25 European languages | Multilingual streaming FastConformer-RNNT with strong European accuracy and punctuation. |
| `parakeet/nemotron-speech-streaming-en-0.6b` | 696 MiB | English | English cache-aware streaming FastConformer-RNNT with punctuation and capitalization. |
| `moonshine/moonshine-streaming-tiny` | 49 MiB | English | Ultra-lightweight download for fast English dictation on any machine. |
| `moonshine/moonshine-streaming-small` | 190 MiB | English | Compact English streaming model balancing speed and accuracy. |
| `moonshine/moonshine-streaming-medium` | 283 MiB | English | Highest-accuracy English Moonshine streaming model. |
| `voxtral/voxtral-mini-4b-realtime-q4` | 2.7 GB | 13 languages | Mistral's 4B multilingual realtime audio model (Q4_K_M); GPU / Apple Silicon (8 GB+ RAM/VRAM) recommended. |
| `voxtral/voxtral-mini-4b-realtime-q8` | 4.5 GB | 13 languages | Higher-precision Q8_0 quantization of Voxtral Mini 4B Realtime (16 GB+ RAM/VRAM recommended). |

You can also download and select streaming models from the CLI:

```bash
ostt model local download nemotron-3.5-asr-streaming-0.6b
ostt model select parakeet/nemotron-3.5-asr-streaming-0.6b
ostt daemon start
```

Custom local GGUF models added in `ostt model` are inspected automatically — if a custom Parakeet, Moonshine, or Voxtral GGUF supports streaming, it appears in the **Local Streaming** tab.

## Run With Daemon Mode

Streaming works best with the [local daemon](/guide/daemon) running. Without the daemon, every stream has to load the model from disk before transcribing the first chunk, adding seconds of startup latency. With the daemon running, a stream starts at once.

When you activate a streaming model in `ostt model` and the daemon is stopped, OSTT prompts you to start it right away. You can also start or install it from the CLI:

```bash
ostt daemon start
ostt daemon install   # optional: auto-start at login
```

## Dictating With a Streaming Model

- **Desktop dictation plugins:** The [Omarchy Dictation Plugin](/guide/plugins/omarchy) detects streaming models automatically. Use its **Type while speaking** switch to choose between live typing into the focused window or silent background streaming with near-instant paste when you finish speaking.
- **Interactive terminal recording (`ostt` / `ostt launch`):** The terminal recorder stays record-then-transcribe even when a streaming model is selected, so you keep full recording controls and retryable audio files.

## CLI Streaming (`ostt transcribe - --stream`)

Any script or desktop integration can stream live audio into OSTT by piping **16 kHz mono signed 16-bit little-endian (`s16le`) PCM** to stdin:

```bash
ffmpeg -f pulse -i default -ac 1 -ar 16000 -f s16le - 2>/dev/null \
  | ostt transcribe - --stream --format jsonl
```

- `--stream` requires `-` (stdin), `--format jsonl` and a streaming-capable local model (`parakeet/nemotron-*`, `moonshine/*`, `voxtral/*`, or a compatible custom GGUF).
- `--input-format s16le` and `--sample-rate 16000` are implied by `--stream` (only 16 kHz mono `s16le` is accepted in streaming mode).
- The audio ends when stdin closes (EOF), or at the first `SIGINT`, `SIGTERM` or `SIGHUP` once audio is arriving. OSTT then transcribes what is left and prints the final result. A second signal, or a signal before any audio arrives, aborts.
- Non-streaming models fail fast before reading stdin with error kind `streaming_not_supported`.
- With the daemon running, the daemon handles one stream at a time. While its model is busy, a new stream, or other work that would wait behind a stream, fails with error kind `daemon_busy` instead of queueing. A stream that sends no audio for 30 seconds is ended.

### JSONL Output Format (`--format jsonl`)

Each line on stdout is a flushed JSON object:

```json
{"event":"partial","committed":"And so","tentative":", my fellow Americans!"}
{"event":"partial","committed":"And so, my fellow Americans!","tentative":" ask not what your country can do for you, ask what you can do for your country."}
{"event":"final","text":"And so, my fellow Americans, ask not what your country can do for you, ask what you can do for your country.","raw_text":"And so, my fellow Americans, ask not what your country can do for you, ask what you can do for your country.","model":"moonshine/moonshine-streaming-tiny","provider":"moonshine","model_id":"moonshine-streaming-tiny","history_id":76,"process":null,"timing":{"transcription_ms":927,"process_ms":null}}
```

- **`partial`** events split the live hypothesis into:
  - `committed`: text the model has settled on. Each event repeats it in full and it grows as you speak; a slow reader can skip events and read the latest.
  - `tentative`: trailing words that may still change on later chunks.
- Partials are raw model output. The final text can still differ from the last partial, for example in punctuation, `[text.replace]` rules or a processing action.
- **`final`** is printed once after the audio ends. It has the same fields as [`--format json`](./commands#json-output) (`text`, `raw_text`, `model`, `provider`, `model_id`, `history_id`, `process`, `timing`) plus `event`. `transcription_ms` counts from the end of the audio. `[text.replace]` rules and a `-p` processing action apply to the final text only. If delivery with `-o`, `-c` or `--paste` fails, `final` is not printed.

### Checking Streaming Support Programmatically

Integrations can check whether the active model supports streaming before starting a pipeline:

```bash
ostt model current --format json
```

```json
{
  "local": true,
  "model": "parakeet/nemotron-3.5-asr-streaming-0.6b",
  "model_id": "nemotron-3.5-asr-streaming-0.6b",
  "provider": "parakeet",
  "streaming": true
}
```

`ostt model list --format json` also includes `"streaming": true|false` on every model entry.

### Error Handling

With `--format jsonl` or `--format json`, failures are written to stderr as a single JSON object so callers can handle them cleanly without scraping text:

```json
{"error":{"kind":"streaming_not_supported","message":"Model 'whisper/turbo' does not support streaming transcription. Streaming requires a local model with streaming support.","causes":[]}}
```

## Related Pages

- [Local Models](/guide/local-models)
- [Daemon Mode](/guide/daemon)
- [Dictation Plugins](/guide/plugins)
- [Omarchy Dictation Plugin](/guide/plugins/omarchy)
- [Commands](/guide/commands)
