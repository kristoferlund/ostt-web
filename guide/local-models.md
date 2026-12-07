---
description: Run offline transcription with local Parakeet, Whisper, Moonshine, and Voxtral models, including streaming models and Klang Pianissimo for Swedish and Danish. Downloads, language settings, GPU support, and custom GGUF files.
---

# Local Models

OSTT can transcribe with local **Parakeet**, **Whisper**, **Moonshine**, and **Voxtral** models. Local models run on your machine, do not require an API key, and work offline after the model file has been downloaded.

All four model families run on the same built-in engine, [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp), with the same GPU support, daemon mode, and model picker:

- **Parakeet** (`parakeet/...`) adds punctuation and capitalization. Multilingual releases detect 25 European languages; Klang's **Pianissimo** fine-tunes specialize in Swedish and Danish (requiring an explicit `language` setting); NVIDIA's **Nemotron** streaming models live under `parakeet` too.
- **Whisper** (`whisper/...`) covers around 100 languages and has regional fine-tunes such as KB-Whisper (Swedish), NB-Whisper (Norwegian), and Finnish Whisper.
- **Moonshine** (`moonshine/...`) offers ultra-compact English [streaming models](./streaming.md) starting at 49 MiB.
- **Voxtral** (`voxtral/...`) runs Mistral's 4B multilingual realtime [streaming model](./streaming.md) across 13 languages.

For when to pick local, local streaming, cloud, or an external engine, see [Choosing a Transcription Model](/guide/choosing-a-model). For real-time streaming setup and CLI usage, see [Streaming Transcription](./streaming.md).

For Swedish or Danish, start with [Klang Pianissimo](/guide/pianissimo): language-specific Parakeet models with 706 MiB Q8_0 downloads. The guide links Klang's model pages and Hugging Face releases and explains setup and limitations.

Local transcription can run on the GPU on macOS (Metal) and Linux x86_64 (CUDA, Vulkan). See [GPU Acceleration](./gpu-acceleration) for setup details. To avoid model load time on repeated use, see [Daemon Mode](./daemon).

If you already run another local ASR engine or OpenAI-compatible transcription server, see [External Engines](./external-engines) for command and HTTP profiles.

## Choose Local

Open the model picker:

```bash
ostt model
```

In the **Local** and **Local Streaming** tabs of `ostt model` you can:

- download curated registry models
- activate a downloaded model (activating a streaming model offers to start the daemon if it is stopped)
- start or stop the local daemon (`s`)
- delete downloaded model files
- inspect model metadata
- add a custom Hugging Face or direct model URL

Once a model is active, normal commands use it:

```bash
ostt
ostt -c
ostt transcribe recording.wav
ostt retry 2
```

You can also manage curated local models from scripts:

```bash
ostt model list --provider parakeet
ostt model local download parakeet-ultra
ostt model select parakeet/parakeet-ultra
ostt model list --provider whisper
ostt model local download whisper/turbo
ostt model select whisper/turbo
ostt model local remove turbo
```

`ostt model local download` shows download progress in the terminal (or emits JSONL progress events with `--format jsonl`) and verifies the file's checksum when the registry lists one. Local download and remove commands accept either the short model ID (`turbo`) or full provider/model ID (`whisper/turbo`). Select commands need the full ID.

## Parakeet Models

The curated list includes these batch Parakeet models (for Nemotron streaming models, see [Streaming Models](#streaming-models) and [Streaming Transcription](./streaming.md)). All are Q8_0 GGUF files pinned to a fixed revision and verified by checksum.

| Model ID | Download | Languages | Notes |
| --- | ---: | --- | --- |
| `parakeet/parakeet-ultra` | 707 MiB | 25 European languages, auto-detected | Moondream's post-trained version of TDT 0.6B v3. |
| `parakeet/parakeet-tdt-0.6b-v3` | 706 MiB | 25 European languages, auto-detected | NVIDIA's original multilingual release. |
| `parakeet/parakeet-tdt-0.6b-v2` | 696 MiB | English | NVIDIA's English model. |
| `parakeet/parakeet-tdt_ctc-110m` | 130 MiB | English | Small and very fast, for low-power machines, at somewhat lower accuracy. |
| `parakeet/pianissimo-sv` | 706 MiB | Swedish; set `language=sv` | [Klang Pianissimo for Swedish](https://klang.ai/pianissimo-sv/). [Hugging Face GGUF](https://huggingface.co/KlangAI/pianissimo-sv-gguf). |
| `parakeet/pianissimo-da` | 706 MiB | Danish; set `language=da` | [Klang Pianissimo for Danish](https://klang.ai/pianissimo-da/). [Hugging Face GGUF](https://huggingface.co/KlangAI/pianissimo-da-gguf). |

The 25 languages are Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian. English-only models produce nonsense for other languages.

### Parakeet Params

Parakeet accepts `language`, a string defaulting to `"auto"`. The multilingual models can detect the language; Klang's GGUF instructions require `"sv"` or `"da"` for the corresponding Pianissimo model. Save defaults under `[parakeet.<model-id>.params]` or pass `--param language=sv` for one run:

```toml
[parakeet.pianissimo-sv.params]
language = "sv"

[parakeet.pianissimo-da.params]
language = "da"
```

**Language parameter support requires OSTT 0.0.35 or newer.** See [Pianissimo setup and CLI compatibility](/guide/pianissimo#set-up-local-transcription) before using these models. `ostt model params parakeet/pianissimo-sv` must list `language`.

Whisper decode controls and keyword boosting are not supported by OSTT's local Parakeet route; [text replacements](/guide/configuration#text-replace) still apply. For training details, accuracy reports, precision variants, and the separate Swedish cloud route, see [Klang Pianissimo](/guide/pianissimo).

## Whisper Models

The curated list includes these Whisper families. Run `ostt model list --provider whisper` for the full list with sizes.

| Model IDs | Languages | Notes |
| --- | --- | --- |
| `whisper/tiny`, `base`, `small`, `medium`, `large-v3`, `turbo` | Multilingual | OpenAI's Whisper models, 75 MB to 2.9 GB. `turbo` is a faster version of `large-v3`. |
| `whisper/tiny.en`, `base.en`, `small.en`, `medium.en`, `distil-large-v3.5` | English | English-only variants. |
| `whisper/small-q5_1`, `medium-q5_0`, `large-v3-q5_0`, `turbo-q5_0`, `turbo-q8_0` | Multilingual | Quantized, smaller downloads. |
| `whisper/kb-whisper-tiny` to `kb-whisper-large`, `kb-whisper-large-q5_0` | Swedish | KBLab's Swedish fine-tunes. |
| `whisper/nb-whisper-tiny` to `nb-whisper-large`, `nb-whisper-large-q5_0` | Norwegian | NbAiLab's Norwegian fine-tunes. |
| `whisper/fi-whisper-tiny`, `fi-whisper-medium`, `fi-whisper-large-v3` | Finnish | Finnish-NLP's Finnish fine-tunes. |

## Streaming Models

Streaming models appear in the **Local Streaming** tab of `ostt model` and work with both regular recording and [`ostt transcribe - --stream`](./streaming.md):

| Provider | Model IDs | Languages | Notes |
| --- | --- | --- | --- |
| `parakeet` (Nemotron) | `nemotron-3.5-asr-streaming-0.6b`, `nemotron-labs-unified-asr-0.6b`, `nemotron-speech-streaming-en-0.6b` | 28 languages, 25 European languages, or English | Cache-aware streaming FastConformer-RNNT (~700 MiB Q8_0). |
| `moonshine` | `moonshine-streaming-tiny`, `moonshine-streaming-small`, `moonshine-streaming-medium` | English | Ultra-compact streaming models (49 to 283 MiB Q8_0). |
| `voxtral` | `voxtral-mini-4b-realtime-q4`, `voxtral-mini-4b-realtime-q8` | 13 languages | Mistral's 4B multilingual realtime audio model (2.7 GB / 4.5 GB); GPU / Apple Silicon recommended. |

See [Streaming Transcription](./streaming.md) for the full table, daemon setup, and CLI streaming usage.

## Whisper Params

Whisper models share these inference params. Set global defaults under `[whisper.params]`, or override them for a specific model under `[whisper.<model-id>.params]`:

```toml
[whisper.params]
language = "auto"
no_context = true
temperature = 0.0
no_speech_thold = 0.6

[whisper.turbo.params]
language = "en"
temperature = 0.2

[whisper.tiny.params]
language = "sv"
temperature = 0.0
```

Per-run overrides use the same `--param key=value` flag as cloud models:

```bash
ostt transcribe recording.wav -m whisper/turbo --param language=sv --param temperature=0.0
ostt model params whisper/turbo
```

The same param meanings apply whether the param is set globally in `[whisper.params]`, per model in `[whisper.<model-id>.params]`, or for one run with `--param`.

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `language` | string | `"auto"` | Language hint for Whisper. Use `"auto"` for language detection or an ISO language code such as `"en"`, `"sv"`, or `"no"` when the language is known. |
| `no_context` | boolean | `true` | Prevent Whisper from conditioning each segment on previously decoded text. This can reduce repetition and hallucinated carry-over between segments. |
| `temperature` | number | `0.0` | Sampling temperature. `0.0` uses deterministic greedy decoding; higher values make decoding less deterministic. Valid range: `0.0` to `1.0`. |
| `no_speech_thold` | number | `0.6` | No-speech probability threshold. Higher values make Whisper less likely to treat audio as silence. Valid range: `0.0` to `1.0`. |
| `prompt` | string | none | Context that steers transcription, such as the topic or a sentence with the right spellings: `--param prompt="A Rust code review."` |

Saved [keywords](./commands#keyword) are passed to local Whisper models as a comma-separated list in the prompt, so names and terms come out spelled right. Keywords and `prompt` can be combined. They share Whisper's prompt window of about 220 tokens; if they don't fit, OSTT's engine shortens the prompt first, then drops keywords from the end of the list, and notes it in the log.

`no_timestamps` and `entropy_thold` have no effect. If they are set, OSTT ignores them and logs a warning.

## Audio Format

Local models run on signed 16-bit PCM, 16 kHz, mono WAV. When the active model is local, OSTT records in that format automatically, so `[audio].output_format` can stay on the cloud-friendly Ogg Opus default. To override the local recording format, set `output_format` under `[whisper]`, `[parakeet]`, `[moonshine]`, or `[voxtral]`.

`ostt transcribe <FILE>` and `ostt transcribe -` convert other audio for a local model themselves: MP3, FLAC, Ogg, Opus, M4A/AAC and the other formats listed under [output_format](./configuration#output-format). Formats OSTT does not read itself, such as AMR or WMA, are converted with ffmpeg when it is installed.

```bash
ostt transcribe meeting.mp3 -m whisper/turbo
```

`ostt retry` does not convert. Recordings made while a cloud model was active are Ogg Opus, so `ostt retry -m whisper/turbo` on one of them fails; run `ostt transcribe` on the recording file instead.

For streaming mode (`ostt transcribe - --stream`), pipe raw 16 kHz mono `s16le` PCM directly to stdin; see [Streaming Transcription](./streaming.md).

## Custom Models

Press `c` in the **Local** or **Local Streaming** tab of `ostt model` to add a custom model. OSTT accepts:

- Hugging Face model pages, for example `https://huggingface.co/KBLab/kb-whisper-large`
- direct model file URLs

Supported files are Whisper (`.gguf` or `ggml-*.bin`), Parakeet (`.gguf`), Moonshine (`.gguf`), and Voxtral (`.gguf`) models. After the URL resolves, OSTT asks for the model ID and display name, downloads the file, and loads it once on CPU to verify that it works and detect its engine family and streaming support. Other model types are refused.

Use safe model IDs containing lowercase letters, numbers, `.`, `_`, or `-`.

## Storage

Local model files, custom model metadata and a cached copy of the curated list are stored under:

```text
~/.local/share/ostt/models/
```

Model downloads can be hundreds of megabytes or several gigabytes. Delete unused models from `ostt model` or `ostt model local remove <MODEL_ID>` to reclaim space.

## Curated Model List

OSTT's built-in local model list is maintained outside the CLI in the [kristoferlund/ostt-models](https://github.com/kristoferlund/ostt-models) repository. OSTT keeps the last downloaded copy, so downloaded models stay usable offline.

To suggest a model for everyone, open a pull request in that repository. Include the model URL, display name, size, language coverage, and any useful hardware or accuracy notes.

## Limitations

`ostt retry` on an MP3 recording made with a cloud model does not re-encode automatically for local models; convert the audio or use `ostt transcribe` instead. See [Audio Format](#audio-format).
