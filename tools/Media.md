# Media

A media generation tool through configured providers via a single, provider-agnostic interface. Creates images, video, and audio (music or speech synthesis — by model kind). One-off recognition of media (describe, read, transcribe, compare) is the separate `Recognize` tool described below.

## Media references

Every input medium (`images[]`, `mask`, `input_video` of `Media`; `items[]` of `Recognize`) is an object of one shape:

| field | type | meaning |
|---|---|---|
| `path` | string | a local file; a relative path is resolved from the session working directory; `attachment:<sha256>` — an attachment of the conversation |
| `url` | string | an http(s) address, passed to the provider as is |
| `media_type` | string | the format; optional for `path` (detected from the content or the extension), required for a `url` whose extension does not name the format |

Exactly one of `path` and `url` is given. Unknown fields are rejected. A local file is read through the session's virtual file view: a staged (not yet synced) version and staged deletions are honored.

Formats — image: `png`, `jpeg`, `gif`, `webp`, `heic`, `heif`, `avif`, `bmp`; video: `mp4`, `mov`, `avi`, `mpeg`, `mpg`, `webm`, `flv`, `wmv`, `3gpp`, `mkv`; audio: `mp3`, `wav`, `flac`, `ogg`, `aac`, `aiff`, `opus`, `pcm16`, `mp4audio`, `m4a`, `webm`; document: as published in the target model's `references` (`Agent{list_models}`).

## Operations

The tool distinguishes operations by the `operation` field. Allowed values: `generate_image`, `generate_video`, `generate_audio`.

Parameters common to all operations:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| `operation` | string | yes | — | one of the three operations |
| `model` | string | yes | — | the exact media-model identifier, unchanged |
| `provider` | string | no | absent | the exact name of a registered provider; omitted only when the model identifier is unique across providers |
| `prompt` | string | yes | — | the task text; for speech synthesis — the text to speak |
| `save_to` | string | depends on operation | — | the path to the output file or directory; required for video and audio, optional for images |

Media models and their kind are discovered through `Agent{list_models}`: media are the cards with `for_chat: false` and a specified kind (image/video/audio). Provider names are discovered through `Agent{list_providers}`.

### generate_image

Generates images, including input-conditioned references/edits through the same operation.

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| `n` | integer | no | 1 when supported or undeclared | positive count hint |
| `size` | string | no | 1024x1024 when supported or undeclared | size hint |
| `format` | string | no | png when supported or undeclared | png or jpeg |
| `quality` | string | no | absent | quality hint |
| `style` | string | no | absent | style hint |
| `negative_prompt` | string | no | absent | content to avoid |
| `seed` | integer | no | absent | deterministic seed hint |
| `background` | string | no | absent | transparent, opaque, or auto |
| `images` | array | no | empty | original input references (media references) |
| `mask` | object | no | absent | the mask reference; requires at least one image |
| `input_video` | object | no | absent | a video reference for image models that accept one |

`Agent{list_models}` publishes `image.options`. Unsupported declared hints are omitted and listed in `ignored` only when explicitly supplied; unsupported images/mask inputs return typed unsupported before generation. Undeclared rows are handled by the adapter. Originals are not vision-normalized; URL inputs are fetched without provider credentials, and a declared `media_type` must match the bytes.

```json
{
  "operation": "generate_image",
  "model": "<model-id>",
  "prompt": "Draw the scene shown in the video.",
  "input_video": { "path": "clip.mp4" }
}
```

For the Gemini image model whose catalog declares size, format, background and mask, `size` accepts `1K`, `2K`, `4K`, `8K` (square) or an exact WxH from the [native aspect-ratio table](https://aistudio.google.com/docs/image-generation#aspect-ratios-and-image-size). The default is PNG 1024×1024. The size selects the output dimensions for generation and edits; inputs are never resized. `transparent` requires PNG. For masked editing, put the base image first in `images`; the mask must be a lossless PNG matching its EXIF-oriented dimensions. White intensity >127 selects editable pixels, black ≤127 preserves pixels; alpha is not the mask. Additional images are ordinary references. Only final raster parts are returned, never intermediate thought images. An explicitly supplied count is ignored by this model.

The subscription image id is published by both openai and openai-codex, so specify `provider` when ambiguous. Both names reach the same Codex Images backend. Its declaration supports background and images; the subscription server chooses one PNG and other generation parameters. Direct OpenAI image rows require an API key.

Returns saved files (path, bytes, mime), usage, request_id, revised_prompt and nonempty ignored. Without save_to, generated images are inline blocks.

### generate_video

Generates, edits, and extends video.

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| `save_to` | string | yes | — | the output file or directory |
| `task` | string | no | `"auto"` | `auto`, `text_to_video`, `image_to_video`, `reference_to_video`, `edit`, `extend` |
| `images` | array | no | empty | one or two image-to-video frames (first+last), or style/subject references (media references) |
| `input_video` | object | no | absent | the base video for editing or extension (a media reference) |
| `continuation_id` | string | no | absent | continue a previous stateful result |
| `stateful` | boolean | no | `false` | save the new result server-side |
| `duration_seconds` | number | no | `5.0` when supported or undeclared | finite, positive duration hint |
| `aspect_ratio` | string | no | absent | aspect-ratio hint |
| `resolution` | string | no | absent | resolution hint, forwarded verbatim when supported |
| `fps` | integer | no | absent | frames-per-second hint, minimum 1 |
| `seed` | integer | no | absent | deterministic seed hint |

`Agent{list_models}` publishes a model's declared `video.tasks` and `video.options`. Unsupported declared hints are not sent and their names are returned in `ignored`; unsupported tasks or `continuation_id` return typed `unsupported` before generation. Without a video declaration, the adapter decides what it supports. An omitted duration is not sent when `duration` is unsupported; unsupported `stateful` is reported in `ignored` only for `true`.

Returns `saved`, optional `continuation_id`, and nonempty `ignored` when hints were filtered.

Task shape: `text_to_video` takes no media inputs; `image_to_video` takes 1–2 images and no video/continuation; `reference_to_video` takes at least one image and no video/continuation. `edit` requires exactly one of input video or continuation; `extend` requires input video without continuation. Reference images may accompany editing/extension. `auto` forbids simultaneous video and continuation, is forwarded unchanged, and requires a declared task compatible with its inputs when support is declared.

### generate_audio

Creates music or synthesizes speech — the route is chosen by the model kind.

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| `save_to` | string | yes | — | the path to the output file or directory |
| `duration_seconds` | integer | no | absent | a duration hint in whole seconds, minimum 1; music models only |
| `voice` | string | no | absent | the voice identifier; required for speech-synthesis models |
| `speed` | number | no | absent | the speech speed; finite and positive |
| `format` | string | no | music: `mp3`; speech: `wav` | output encoding supported by the selected model |

Returns: `saved`, `usage`, `request_id` and, for music, `description`.

For music (`AudioGeneration`), omit `voice` and `speed`. For speech (`TextToSpeech`), `voice` is required and `duration_seconds` is not accepted.

With `provider: "gemini"`, select a model ID from `Agent{list_models}`:

- **Lyria** generates full-length tracks in 48 kHz stereo. The default is MP3 (192 kbps); use `format: "wav"` for 16-bit PCM in a WAV file. `duration_seconds` is a prompt hint, not an exact cut. Aim for 45–300 seconds.
- **Lyria Clip** generates 30-second MP3 clips. Requesting WAV is rejected before sending the request.

The `description` field includes any plan or lyrics returned with the track. KOT checks the returned format and audio structure before saving, without transcoding. A blocked response, missing audio or a format mismatch does not produce a file.

## Recognize

One-off recognition of media by a model in a single call without tools: describe, read, transcribe, compare or answer questions about the items. Returns text, not a converted file.

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| `operation` | string | yes | — | the media kind of every item: `image`, `audio`, `video`, `document` |
| `model` | string | yes | — | the exact model id with this input kind and text output |
| `provider` | string | no | absent | the exact name of a registered provider; omitted only when the model id is unique across providers |
| `prompt` | string | yes | — | the recognition task; refer to items as `item 1`, `item 2`, … in order; the answer language follows the task language |
| `items` | array | yes | — | one or more media references; the order defines the `item N` labels |

An item may also carry `sample_rate` (Hz) — audio only, required for raw mono PCM16 little-endian and refused for other formats. A `media_type` that does not belong to the operation's kind is an error.

- Images: local images are fully validated and normalized under the shared vision policy — the longest side is bounded by 2000 pixels, an excessively elongated image is cut into tiles at native resolution (each tile is labeled `Item N (part M of K)`). URL images are passed to the provider as is.
- Audio: the format comes from the file extension or `media_type`; check the model's supported formats, including WebM audio.
- Video and documents: the format is detected from the file content. Video support depends on the route; for OpenAI video analysis select `openai` with an API key, not `openai-codex`.
- For `kimi` and `moonshot-api`, supply local images and MP4 video. `kimi` uploads them through the Files API and reuses file IDs for the same account, region and content across turns and resumed sessions. `moonshot-api` and OpenRouter send local media inline. Choose a model with the matching input modality in `Agent{list_models}`.
- For Grok, set `provider` to `grok` or `grok-oauth` when the same model is available on both. Both accept local PNG, JPEG, WebP and PDF files. The API route uploads local files for 24 hours and reuses the file ID for unchanged content under the same credentials. The subscription sends the file inline. Audio and video input are not supported on either route.
- Model resolution: the model must be a chat-kind model with the operation's input modality and text output. An unsuitable model gives an error with the list of suitable ones; an unknown id is passed verbatim only under an explicit `provider`. Discover candidates through `Agent{list_models}`.
- The result is a typed summary: `answer` (the model's text), `usage`, `request_id`, and on failure an `error` with a `code` (`abort`, `rate_limit`, `truncated`, `refusal`, `empty_response`, `incomplete_stream`, …). A partial answer and usage are preserved on any failure.
- Recognition tokens are folded into the session usage ledger.

Two pictures, one call:

```json
{
  "operation": "image",
  "model": "<vision-model-id>",
  "prompt": "What changed between item 1 and item 2? Answer briefly.",
  "items": [
    { "path": "before.png" },
    { "path": "after.png" }
  ]
}
```

Transcribing a local recording:

```json
{
  "operation": "audio",
  "model": "<audio-input-model-id>",
  "provider": "gemini",
  "prompt": "What is said in this recording? Briefly.",
  "items": [ { "path": "note.wav" } ]
}
```

Summarizing a document and describing a video:

```json
{ "operation": "document", "model": "<model-id>", "prompt": "Summarize the main findings.", "items": [ { "path": "report.pdf" } ] }
```

```json
{ "operation": "video", "model": "<model-id>", "prompt": "Describe the sequence of events.", "items": [ { "path": "clip.mp4" } ] }
```

## Behavior and limits

- Model resolution (`Media`): with a given `provider`, an unknown name gives an error with the list of registered providers; a model not found at any provider gives an error with the list of suitable models; a model occurring at several providers gives an error requiring `provider` to be specified; a model of the wrong kind gives an error with the list of suitable models of that provider.
- `save_to` is resolved relative to the session working directory. A directory (or a path without an extension) receives a generated name of the form `image-1.png`, `video-1.mp4`, `audio-1.wav`; with several images and an explicit name base an index is added: `art-1.png`, `art-2.png`.
- File writing is atomic (with fsync), parent directories are created automatically.
- Without `save_to`, the image is returned inline. The inline-image budget is 8 blocks per call; images beyond the budget are written to disk and returned as paths, never discarded. An inline image is passed as is at a maximum side of no more than 2000 pixels; an excessively elongated one is cut into tiles at native resolution, the rest is squeezed under the boundary.
- Provider limitations outside the declared image/video filters surface as typed errors. Provider error classes in `error.code`: `unsupported`, `unauthorized`, `rate_limit`, `overloaded`, `context_overflow`, `invalid_request`, `http`, `provider_error`, `agent_loop`.
- Interrupting a request returns the `media generation interrupted` error; no call result is produced, and a file that managed to be written to disk remains.
- If media providers are not configured in the current configuration, the call returns an error about media generation (or recognition) being unavailable.

## Examples

Create one image and save it to a file:

```json
{
  "operation": "generate_image",
  "model": "<image-model-id>",
  "prompt": "still life in warm light",
  "save_to": "art.png",
  "size": "1024x1024"
}
```

Create two images inline, without saving to disk:

```json
{
  "operation": "generate_image",
  "model": "<image-model-id>",
  "prompt": "logo sketch",
  "n": 2
}
```

Create a video from text:

```json
{
  "operation": "generate_video",
  "model": "<video-model-id>",
  "prompt": "the camera slowly orbits a mountain ridge at dawn",
  "save_to": "clip.mp4",
  "duration_seconds": 5
}
```

Edit an existing video:

```json
{
  "operation": "generate_video",
  "model": "<video-edit-model-id>",
  "prompt": "replace the background with a night city",
  "save_to": "edited.mp4",
  "task": "edit",
  "input_video": { "path": "input.mp4" }
}
```

Create music and synthesize speech:

```json
{
  "operation": "generate_audio",
  "provider": "gemini",
  "model": "<music-model-id>",
  "prompt": "a calm ambient theme",
  "format": "wav",
  "save_to": "track.wav",
  "duration_seconds": 60
}
```

```json
{
  "operation": "generate_audio",
  "model": "<tts-model-id>",
  "prompt": "Hello, this is a speech-synthesis check.",
  "save_to": "speech.wav",
  "voice": "<voice-id>"
}
```
