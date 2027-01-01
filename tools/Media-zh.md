# Media

通过配置的提供商、经由单一且与提供商无关的接口生成媒体的工具。创建图像、视频和音频（音乐或语音合成——由模型种类决定）。媒体的一次性识别（描述、读取、转录、比较）是下文介绍的独立工具 `Recognize`。

## 媒体引用

每个输入媒体（`Media` 的 `images[]`、`mask`、`input_video`；`Recognize` 的 `items[]`）都是同一形状的对象：

| 字段 | 类型 | 含义 |
|---|---|---|
| `path` | string | 本地文件；相对路径从会话工作目录解析；`attachment:<sha256>` —— 对话中的附件 |
| `url` | string | http(s) 地址，原样传递给提供商 |
| `media_type` | string | 格式；对 `path` 可选（根据内容或扩展名确定），对 `url` 必填，除非地址的扩展名能表明格式 |

`path` 和 `url` 必须且只能给出其一。未知字段会被拒绝。本地文件通过会话的虚拟文件视图读取：已暂存（尚未同步）的版本和暂存删除都会被遵守。

格式——图像：`png`、`jpeg`、`gif`、`webp`、`heic`、`heif`、`avif`、`bmp`；视频：`mp4`、`mov`、`avi`、`mpeg`、`mpg`、`webm`、`flv`、`wmv`、`3gpp`、`mkv`；音频：`mp3`、`wav`、`flac`、`ogg`、`aac`、`aiff`、`opus`、`pcm16`、`mp4audio`、`m4a`、`webm`；文档：以目标模型 `references`（`Agent{list_models}`）中公布的为准。

## 操作

该工具通过 `operation` 字段区分操作。允许的值：`generate_image`、`generate_video`、`generate_audio`。

所有操作共用的参数：

| 参数 | 类型 | 必填 | 默认值 | 含义 |
|---|---|---|---|---|
| `operation` | string | yes | — | 三种操作之一 |
| `model` | string | yes | — | 媒体模型的精确标识符，原样传递 |
| `provider` | string | no | 无 | 已注册提供商的精确名称；仅当模型标识符在各提供商间唯一时才可省略 |
| `prompt` | string | yes | — | 任务文本；对于语音合成——要朗读的文本 |
| `save_to` | string | 取决于操作 | — | 输出文件或目录的路径；视频和音频必填，图像可选 |

媒体模型及其种类通过 `Agent{list_models}` 发现：媒体是 `for_chat: false` 且指定了种类（image/video/audio）的卡片。提供商名称通过 `Agent{list_providers}` 发现。

### generate_image

生成图像；参考图驱动的生成和编辑使用同一操作。

| 参数 | 类型 | 必填 | 默认值 | 含义 |
|---|---|---|---|---|
| `n` | integer | no | 支持或未声明时为1 | 正数数量提示 |
| `size` | string | no | 支持或未声明时为1024x1024 | 尺寸提示 |
| `format` | string | no | 支持或未声明时为png | png或jpeg |
| `quality` | string | no | 无 | 质量提示 |
| `style` | string | no | 无 | 风格提示 |
| `negative_prompt` | string | no | 无 | 要避免的内容 |
| `seed` | integer | no | 无 | 确定性种子提示 |
| `background` | string | no | 无 | transparent、opaque或auto |
| `images` | array | no | 空 | 原始输入（媒体引用） |
| `mask` | object | no | 无 | 蒙版引用；至少需要一张输入图像 |
| `input_video` | object | no | 无 | 供接受视频参考的图像模型使用的视频引用 |

`Agent{list_models}` 发布 `image.options`。声明不支持的提示不会发送，仅显式提供的提示列入 `ignored`；不支持的images/mask在生成前返回类型化unsupported。没有声明时由适配器判断。原图不进行vision归一化；URL下载不携带提供商凭证，声明的 `media_type` 须匹配实际字节。

```json
{
  "operation": "generate_image",
  "model": "<model-id>",
  "prompt": "绘制视频中的场景。",
  "input_video": { "path": "clip.mp4" }
}
```

对于目录中声明支持 size、format、background 和 mask 的 Gemini 图像模型，`size` 接受 `1K`、`2K`、`4K`、`8K`（正方形）或[原生宽高比表](https://aistudio.google.com/docs/image-generation#aspect-ratios-and-image-size)中的精确 WxH。默认输出为 PNG 1024×1024。生成和编辑均使用所选输出尺寸，不缩放输入。`transparent` 要求 PNG。蒙版编辑时，`images` 第一张是底图，蒙版须为与底图 EXIF 定向后尺寸相同的无损 PNG。白色强度 >127 表示可编辑区域，黑色 ≤127 保留像素；alpha 不是蒙版。其他图像作为普通参考图。仅返回最终栅格图像，不返回中间思考图像。显式提供的数量提示列入 `ignored`。

订阅图像id同时由openai和openai-codex发布：有歧义时必须指定provider。两个名称连接同一Codex Images后端。声明支持background和images；订阅服务器决定单张PNG及其他参数。Direct OpenAI图像行需要API密钥。

返回saved（path、bytes、mime）、usage、request_id、revised_prompt及非空ignored。未提供save_to时返回内联图像块。

### generate_video

生成、编辑和延长视频。

| 参数 | 类型 | 必填 | 默认值 | 含义 |
|---|---|---|---|---|
| `save_to` | string | yes | — | 输出文件或目录 |
| `task` | string | no | `"auto"` | `auto`、`text_to_video`、`image_to_video`、`reference_to_video`、`edit`、`extend` |
| `images` | array | no | 空 | 1–2 张图像转视频帧（首帧+末帧），或风格/主体参考（媒体引用） |
| `input_video` | object | no | 无 | 用于编辑或延长的原视频（媒体引用） |
| `continuation_id` | string | no | 无 | 继续先前的有状态结果 |
| `stateful` | boolean | no | `false` | 将新结果保存在服务端 |
| `duration_seconds` | number | no | 支持或未声明时为 `5.0` | 有限且为正的时长提示 |
| `aspect_ratio` | string | no | 无 | 宽高比提示 |
| `resolution` | string | no | 无 | 分辨率提示；声明支持时原样传递 |
| `fps` | integer | no | 无 | 每秒帧数提示，最小为 1 |
| `seed` | integer | no | 无 | 确定性种子提示 |

`Agent{list_models}` 发布模型声明的 `video.tasks` 和 `video.options`。声明不支持的提示不会发送，其名称列在 `ignored` 中；不支持的任务或 `continuation_id` 在生成前返回类型化 `unsupported`。没有视频声明时，由适配器判断支持情况。未设置且不支持的 `duration` 不发送；不支持的 `stateful` 仅在值为 `true` 时列入 `ignored`。

返回 `saved`、可选的 `continuation_id`，以及过滤了提示时的非空 `ignored`。

任务形态：`text_to_video` 不接受媒体输入；`image_to_video` 接受 1–2 张图像，不接受视频或 continuation；`reference_to_video` 至少需要一张图像，不接受视频或 continuation。`edit` 要求原视频和 continuation 二选一；`extend` 需要原视频且不允许 continuation。编辑和延长可附带参考图像。`auto` 不允许同时传入视频和 continuation，原样交给适配器；已声明支持时，必须至少有一个与输入兼容的任务。

### generate_audio

创建音乐或合成语音——路线由模型种类决定。

| 参数 | 类型 | 必填 | 默认值 | 含义 |
|---|---|---|---|---|
| `save_to` | string | yes | — | 输出文件或目录的路径 |
| `duration_seconds` | integer | no | 无 | 以整秒为单位的时长提示，最小为 1；仅音乐模型 |
| `voice` | string | no | 无 | 语音标识符；语音合成模型必填 |
| `speed` | number | no | 无 | 语速；有限且为正数 |
| `format` | string | no | 音乐：`mp3`；语音：`wav` | 所选模型支持的音频编码格式 |

返回：`saved`、`usage`、`request_id`，对于音乐还有 `description`。

生成音乐（`AudioGeneration`）时不要传入 `voice` 和 `speed`。合成语音（`TextToSpeech`）时必须提供 `voice`，且不能传入 `duration_seconds`。

使用 `provider: "gemini"` 时，请从 `Agent{list_models}` 返回的列表中选择模型 ID：

- **Lyria** 生成 48 kHz 立体声完整曲目，默认为 MP3（192 kbps）。指定 `format: "wav"` 可生成采用 16 位 PCM 编码的 WAV 文件。`duration_seconds` 仅在提示词中给出期望时长，不能保证精确长度。建议时长为 45–300 秒。
- **Lyria Clip** 生成 30 秒的 MP3 片段。若指定 WAV，KOT 会在向提供商发送请求前拒绝该操作。

模型随音频返回的创作计划或歌词会按顺序写入 `description`。保存前，KOT 会检查音频格式和结构，不进行转码。若请求被拦截、响应中没有音频或格式不匹配，则不会创建文件。

## Recognize

由模型在一次不带工具的调用中对媒体进行一次性识别：描述、读取、转录、比较或回答有关这些项目的问题。返回文本，而不是转换后的文件。

| 参数 | 类型 | 必填 | 默认值 | 含义 |
|---|---|---|---|---|
| `operation` | string | yes | — | 所有项目的媒体种类：`image`、`audio`、`video`、`document` |
| `model` | string | yes | — | 具有该输入种类和文本输出的精确模型标识符 |
| `provider` | string | no | 无 | 已注册提供商的精确名称；仅当模型标识符在各提供商间唯一时才可省略 |
| `prompt` | string | yes | — | 识别任务；按顺序用 `item 1`、`item 2`、… 引用项目；回答语言跟随任务语言 |
| `items` | array | yes | — | 一个或多个媒体引用；顺序决定 `item N` 标签 |

项目还可以带 `sample_rate`（Hz）——仅限音频：原始单声道小端 PCM16 必填，其他格式会被拒绝。不属于该操作种类的 `media_type` 会报错。

- 图像：本地图片在共享的视觉策略下进行完整验证和归一化——最长边限制在 2000 像素以内，过度拉长的图片会以原生分辨率切成小块（每块标记为 `Item N (part M of K)`）。URL 图片原样传递给提供商。
- 音频：格式取自文件扩展名或 `media_type`；支持的格式（包括 WebM）见模型卡。
- 视频和文档：格式根据文件内容确定。视频支持取决于接入方式；通过 OpenAI 分析视频时，请选择使用 API 密钥的 `openai`，而非 `openai-codex`。
- `kimi` 和 `moonshot-api` 支持本地图片和 MP4 视频。`kimi` 通过 Files API 上传文件；同一账户、地区和文件内容可跨轮次复用文件 ID，恢复会话后也可复用。`moonshot-api` 和 OpenRouter 将本地媒体直接嵌入请求。请通过 `Agent{list_models}` 选择支持相应输入类型的模型。
- 如果两个 Grok 提供商都提供同一模型，请将 `provider` 指定为 `grok` 或 `grok-oauth`。两者都支持本地 PNG、JPEG、WebP 和 PDF 文件。开放平台将上传的文件保存 24 小时，在凭据和内容不变时复用文件 ID。订阅方式直接在请求中发送文件。两者均不支持音频和视频输入。
- 模型解析：需要具有该操作输入模态和文本输出的聊天类模型。不合适的模型会报错并给出合适模型的列表；未知标识符仅在显式指定 `provider` 时原样传递。通过 `Agent{list_models}` 发现候选模型。
- 结果是类型化的摘要：`answer`（模型的文本）、`usage`、`request_id`，失败时还有带 `code` 的 `error`（`abort`、`rate_limit`、`truncated`、`refusal`、`empty_response`、`incomplete_stream`、…）。任何失败时都会保留部分答案和 usage。
- 识别 token 会计入会话使用量账本。

一次调用处理两张图片：

```json
{
  "operation": "image",
  "model": "<vision-model-id>",
  "prompt": "item 1 和 item 2 之间有什么变化？简要回答。",
  "items": [
    { "path": "before.png" },
    { "path": "after.png" }
  ]
}
```

转录本地录音：

```json
{
  "operation": "audio",
  "model": "<audio-input-model-id>",
  "provider": "gemini",
  "prompt": "这段录音里说了什么？简要回答。",
  "items": [ { "path": "note.wav" } ]
}
```

概括文档和描述视频：

```json
{ "operation": "document", "model": "<model-id>", "prompt": "概括报告的主要结论。", "items": [ { "path": "report.pdf" } ] }
```

```json
{ "operation": "video", "model": "<model-id>", "prompt": "按顺序描述视频中的事件。", "items": [ { "path": "clip.mp4" } ] }
```

## 行为与限制

- 模型解析（`Media`）：给定 `provider` 时，未知名称返回错误并附带已注册提供商列表；在任何提供商处都找不到模型时返回错误并附带合适的模型列表；模型出现在多个提供商处时返回错误，要求指定 `provider`；模型种类错误时返回错误并附带该提供商合适的模型列表。
- `save_to` 相对于会话工作目录解析。目录（或无扩展名的路径）会获得形如 `image-1.png`、`video-1.mp4`、`audio-1.wav` 的生成名称；多张图像且显式指定名称基时，会添加索引：`art-1.png`、`art-2.png`。
- 文件写入是原子的（带 fsync），父目录会自动创建。
- 没有 `save_to` 时，图像以内联方式返回。内联图像预算为每次调用 8 个块；超出预算的图像会写入磁盘并以路径返回，绝不会被丢弃。内联图像以最长边不超过 2000 像素的原样传递；过度拉长的图像会在原生分辨率下切成小块，其余部分被压缩到边界以内。
- 声明的图像/视频过滤之外的提供商限制会返回类型化错误。`error.code` 中的提供商错误类别：`unsupported`、`unauthorized`、`rate_limit`、`overloaded`、`context_overflow`、`invalid_request`、`http`、`provider_error`、`agent_loop`。
- 中断请求会返回 `media generation interrupted` 错误；不会产生调用结果，而已成功写入磁盘的文件会保留。
- 如果当前配置中未配置媒体提供商，调用会返回关于媒体生成（或识别）不可用的错误。

## 示例

创建一张图像并保存到文件：

```json
{
  "operation": "generate_image",
  "model": "<image-model-id>",
  "prompt": "暖光下的静物",
  "save_to": "art.png",
  "size": "1024x1024"
}
```

以内联方式创建两张图像，不保存到磁盘：

```json
{
  "operation": "generate_image",
  "model": "<image-model-id>",
  "prompt": "标志草图",
  "n": 2
}
```

从文本创建视频：

```json
{
  "operation": "generate_video",
  "model": "<video-model-id>",
  "prompt": "镜头在黎明时分缓慢环绕山脊",
  "save_to": "clip.mp4",
  "duration_seconds": 5
}
```

编辑现有视频：

```json
{
  "operation": "generate_video",
  "model": "<video-edit-model-id>",
  "prompt": "将背景替换为夜晚的城市",
  "save_to": "edited.mp4",
  "task": "edit",
  "input_video": { "path": "input.mp4" }
}
```

创建音乐和合成语音：

```json
{
  "operation": "generate_audio",
  "provider": "gemini",
  "model": "<music-model-id>",
  "prompt": "平静的氛围主题",
  "format": "wav",
  "save_to": "track.wav",
  "duration_seconds": 60
}
```

```json
{
  "operation": "generate_audio",
  "model": "<tts-model-id>",
  "prompt": "你好，这是一次语音合成检查。",
  "save_to": "speech.wav",
  "voice": "<voice-id>"
}
```
