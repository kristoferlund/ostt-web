---
description: Supported OSTT transcription providers, cloud models, local models, and links to provider-specific configuration guides.
---

# Providers and Models

OSTT can use local Parakeet, Whisper, Moonshine, and Voxtral models (batch and [streaming](/guide/streaming)) or cloud providers. Run `ostt model` to choose the active model. Run `ostt auth login` first when you want to use a cloud provider.

Transcription request params are configured under `[provider.params]` or `[provider."model".params]`, or passed per invocation with `--param key=value`. Use `ostt model params PROVIDER/MODEL` to list supported params for a local or cloud model. Params under `[provider.params]` apply to every model of that provider, so each one must be supported by the model you select; put model-specific params under `[provider."model".params]`.

For practical recommendations by use case, see [Choosing a Transcription Model](/guide/choosing-a-model) and [Cloud Models](/guide/cloud-models).

## Local

Local models run on your machine and do not require an API key. Open the local model manager with:

```bash
ostt model
```

Use the **Local** and **Local Streaming** tabs to download curated models, activate downloaded models, start or stop the daemon, delete model files, inspect metadata, or add a custom Hugging Face/direct model URL.

The curated model list is maintained in the [kristoferlund/ostt-models](https://github.com/kristoferlund/ostt-models) repository. Open a pull request there to suggest a model for inclusion in the default list shown to all users.

Local transcription has full GPU support through Metal on macOS and CUDA or Vulkan builds on Linux.

| Provider | Models | Params |
| --- | --- | --- |
| `parakeet` | Batch: `parakeet/parakeet-ultra`, `parakeet/parakeet-tdt-0.6b-v3`, `parakeet/parakeet-tdt-0.6b-v2`, `parakeet/parakeet-tdt_ctc-110m`, `parakeet/pianissimo-sv` (Swedish), `parakeet/pianissimo-da` (Danish)<br>Streaming: `parakeet/nemotron-3.5-asr-streaming-0.6b`, `parakeet/nemotron-labs-unified-asr-0.6b`, `parakeet/nemotron-speech-streaming-en-0.6b` | `language` (OSTT 0.0.35+); Pianissimo requires `sv` or `da` |
| `whisper` | `whisper/turbo`, `whisper/large-v3`, `distil-large-v3.5`, regional KB-Whisper, NB-Whisper, and Finnish Whisper models, and more | `language`, `no_context`, `temperature`, `no_speech_thold`, `prompt` |
| `moonshine` | Streaming (English): `moonshine/moonshine-streaming-tiny`, `moonshine/moonshine-streaming-small`, `moonshine/moonshine-streaming-medium` | None |
| `voxtral` | Streaming (13 languages): `voxtral/voxtral-mini-4b-realtime-q4`, `voxtral/voxtral-mini-4b-realtime-q8` | None |

Local models run on 16 kHz mono 16-bit PCM. OSTT records in that format automatically when a local model is active and converts non-WAV files automatically for `ostt transcribe`. See [Local Models](../guide/local-models.md#audio-format) and [Streaming Transcription](../guide/streaming.md).

Local params use the same provider/model format as cloud providers, for example `[whisper.turbo.params]`, `[parakeet.pianissimo-sv.params]`, or `--param language=sv`. See [Local Models](/guide/local-models) for parameter descriptions and [Klang Pianissimo](/guide/pianissimo) for Swedish and Danish setup, CLI compatibility, and links to Klang's model pages and Hugging Face releases.

## Cloud Provider Guides

| Provider | Models | Guide |
| --- | --- | --- |
| OpenAI | `openai/gpt-transcribe`, `openai/gpt-4o-transcribe`, `openai/gpt-4o-mini-transcribe`, `openai/gpt-4o-transcribe-diarize`, `openai/whisper-1` | [OpenAI](./providers/openai.md) |
| Deepgram | `deepgram/nova-3`, `deepgram/nova-3-medical`, `deepgram/nova-3-pharma`, `deepgram/nova-2` | [Deepgram](./providers/deepgram.md) |
| Groq | `groq/whisper-large-v3`, `groq/whisper-large-v3-turbo` | [Groq](./providers/groq.md) |
| DeepInfra | Whisper Large V3, Whisper Large V3 Turbo, Qwen3 ASR, Nemotron, and Voxtral speech-recognition models | [DeepInfra](./providers/deepinfra.md) |
| AssemblyAI | `assemblyai/universal-3-5-pro`, `assemblyai/universal-2` | [AssemblyAI](./providers/assemblyai.md) |
| Berget | `berget/klang/pianissimo`, `berget/KBLab/kb-whisper-large`, `berget/NbAiLab/nb-whisper-large`, `berget/openai/whisper-large-v3` | [Berget](./providers/berget.md) |
| ElevenLabs | `elevenlabs/scribe_v2`, `elevenlabs/scribe_v2_medical`, `elevenlabs/scribe_v1` | [ElevenLabs](./providers/elevenlabs.md) |
| Mistral | `mistral/voxtral-mini-latest`, `mistral/voxtral-mini-2602` | [Mistral](./providers/mistral.md) |

To run another engine yourself, such as faster-whisper or an OpenAI-compatible server, use the `command` and `http` providers described in [External Engines](../guide/external-engines.md).

## Landing Pages

These pages are broader introductions and workflow overviews:

- [OpenAI Whisper CLI](/lp/openai-whisper-cli)
- [GPT-4o Transcribe on Linux](/lp/gpt-4o-transcribe-linux)
- [Deepgram Nova 3 CLI](/lp/deepgram-nova-3-cli)
- [Groq Whisper CLI](/lp/groq-whisper-cli)
- [AssemblyAI CLI on Linux](/lp/assemblyai-cli-linux)
- [ElevenLabs Transcription CLI](/lp/elevenlabs-transcription-cli)
- [Mistral Voxtral CLI](/lp/mistral-voxtral-cli)
- [Berget Whisper for Swedish](/lp/berget-whisper-svenska)
- [Klang Pianissimo for Swedish](/lp/klang-pianissimo-svenska)
- [Berget Whisper for Norwegian](/lp/berget-whisper-norsk)
