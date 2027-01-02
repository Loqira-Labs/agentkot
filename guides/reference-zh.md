# KOT 参考手册

<h3 align="center">
  <a href="reference.md">English</a> &nbsp;·&nbsp; <a href="reference-ru.md">Русский</a> &nbsp;·&nbsp; <b>简体中文</b>
</h3>

[← 返回首页](../README-zh.md) &nbsp;·&nbsp; [分步安装](https://agentkot.ai/zh/instructions/)

安装之后需要的一切：命令、提供商与模型、Web 界面、编排、记忆与上下文、磁盘上的数据以及设置。每个智能体工具在 [`tools/`](../tools/) 中都有自己的页面。

## 运行

```
kot                       # 等同于使用默认设置的 kot web
kot web --addr 127.0.0.1:8080 --workspace C:\projects\my-app
kot web --new             # 打印直接打开新会话的 URL
```

`kot web` 在 `127.0.0.1:8080` 上启动一个 HTTP 服务器并打印 URL。会话工作目录由 `--workspace` 设置（默认为当前目录）。一次性覆盖项 `--provider`、`--model`、`--search-provider`、`--search-model` 只对本次运行生效，绝不会改动设置文件。不指定 `--model` 时，运行使用设置文件中的 `model`，否则使用提供商的默认模型；`together`、`fireworks`、`ollama`、`lmstudio`、`lmstudio-native` 和 `openai-generic` 没有默认模型，必须指定模型。

命令：

| 命令                                                              | 用途                                                              |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `kot web`                                                         | Web 界面（默认命令）                                              |
| `kot login [--provider anthropic\|anthropic-oauth\|openai-codex\|kimi\|grok-oauth]` | 登录 Claude Platform 或订阅账户。默认为 `anthropic-oauth`。 |
| `kot logout [--provider <name>]`                                  | 退出所选账户。默认为 `anthropic-oauth`。 |
| `kot config show`                                                 | 显示生效配置（密钥已掩码）                                        |
| `kot config set provider <name> [--base-url …]`                   | 固定默认提供商                                                    |
| `kot config set model <id>`                                       | 固定默认模型                                                      |
| `kot config set key <provider>`                                   | 存储一个 API key（隐藏输入）                                      |
| `kot doctor [--live [--provider <name>] [--model <id>]]`         | 检查环境、配置和凭据；`--live` 会对提供商执行一次最小化的真实请求，`--provider`/`--model` 仅为这次检查指定另一个提供商或模型 |

**Claude Platform（`anthropic`）。** 运行 `kot login --provider anthropic`，在浏览器中选择组织和工作区。首次使用时，KOT 会将内置的 `ant` CLI 解压到 `~/.kot/bin/`，无需另行安装或修改 `PATH`。如果已通过 `ant` 登录，KOT 会直接使用当前配置文件，无需再次登录。凭据由 `ant` 保存和刷新。可用 `ANTHROPIC_PROFILE` 指定配置文件名，用 `ANTHROPIC_CONFIG_DIR` 指定配置目录。运行 `kot config show` 查看登录状态。`kot logout --provider anthropic` 会注销当前 Platform 配置文件，使用同一配置文件的其他客户端也会退出登录，但不影响 Claude Pro/Max 订阅。

Platform 请求按工作区计费。对于 `anthropic`，KOT 不使用 `ANTHROPIC_API_KEY`、`providers.json` 中的密钥或外部密钥助手。请勿为该提供商设置 `force_login_method`。

**Claude Pro/Max（`anthropic-oauth`）。** `kot login` 会打印授权网址并接收成功页面上的授权码。`--headless` 和 `--code` 仅适用于此订阅。若当前机器没有浏览器，请分两步登录：

```
kot login --headless            # 打印授权 URL 后退出
kot login --code <CODE>         # 用成功页上的授权码完成登录
```

全局选项 `--config-dir`（变量 `KOT_CONFIG_DIR`）用于移动整个配置目录。

## 提供商与模型

支持：`anthropic`、`anthropic-oauth`、`openai`、`openai-codex`、`gemini`、`deepseek`、`grok`、`grok-oauth`、`openrouter`、`zai`、`kimi`、`moonshot-api`、`minimax`、`minimax-plan`、`together`、`fireworks`、`lmstudio`、`lmstudio-native`、`ollama`、`openai-generic`。

**Grok Build 订阅（`grok-oauth`）。**运行 `kot login --provider grok-oauth`，打开终端显示的 `accounts.x.ai` 链接并确认设备代码，然后运行 `kot web --provider grok-oauth`。KOT 会自动刷新令牌。`kot logout --provider grok-oauth` 可删除本地登录凭据。

**Grok API（`grok`）。**设置 `XAI_API_KEY` 或运行 `kot config set key grok`，然后运行 `kot web --provider grok`。请使用模型推理密钥，而不是 Cloud Agents 管理密钥。订阅和开放平台各有独立的凭据、模型列表和默认模型。发生错误时，KOT 不会自动切换到另一种接入方式。可通过 `kot doctor --live --provider <名称>` 检查连接。

**Kimi Code（`kimi`）。**运行 `kot login --provider kimi`，选择 Global（`kimi.ai`，默认）或 China（`kimi.com`），打开终端显示的链接并确认设备代码。然后运行 `kot web --provider kimi`。KOT 会自动刷新订阅令牌。`kot logout --provider kimi` 可删除本地登录凭据。服务地址由地区决定，不接受 `--base-url`。

**Moonshot 开放平台（`moonshot-api`）。**设置 `MOONSHOT_API_KEY` 或运行 `kot config set key moonshot-api`。默认地址为 `https://api.moonshot.ai/v1`。中国地区请运行 `kot config set provider moonshot-api --base-url https://api.moonshot.cn/v1`。平台密钥与 Kimi Code 订阅凭据相互独立。

遇到 HTTP 500–504 或 520–524 时，KOT 按标准退避策略和重试次数限制重试请求。

使用 MiniMax 按量付费 API 时，运行 `kot config set key minimax` 或设置 `MINIMAX_API_KEY`。使用 M Plan 订阅时，运行 `kot config set key minimax-plan` 或设置 `MINIMAX_PLAN_KEY`。两种方式都使用 Anthropic Messages，但密钥各自独立。如果两者都已配置，请在 `Recognize` 中指定 `provider` 以选择计费方式。

根据提供商选择登录方式：

- Claude Platform：`kot login --provider anthropic` 使用当前 `ant` 配置文件；
- OAuth 订阅：`anthropic-oauth`、`openai-codex`、`kimi`、`grok-oauth`。使用 `kot login --provider <名称>` 登录，令牌存储在 `auth/` 中；
- API 密钥：对于支持密钥的提供商，`kot config set key <provider>` 会将密钥保存到 `providers.json`。

`lmstudio`、`lmstudio-native` 和 `ollama` 无需 key 即可在本地运行。`openai-generic` 需要显式的 base URL，并接受可选的 key。运行时的 key 解析顺序：环境变量 → `providers.json` → 外部 `api_key_helper`。

**使用 Gemini 生成音乐。** 调用 `Agent{list_models}` 并指定 `provider: "gemini"`，即可查看音乐模型的 ID。生成完整曲目时，在提示词中描述风格、乐器、人声和曲式。若要后期编辑，请指定 `format: "wav"`；省略 `format` 则默认生成 MP3。`save_to` 中的文件名应使用对应的扩展名。详见[音频生成](../tools/Media-zh.md#generate_audio)。

发送给 provider 的回复上限是模型的最大输出。`providers.json` 中的 `<provider>_output_limit: true` 会把它限制为模型目录或 `models.json` 中的上限；没有该开关时，`ollama` 和 `lmstudio` 的请求不带上限。新建的 `providers.json` 会为 `ollama` 和 `lmstudio` 打开该开关；`kot config show` 和 `kot doctor` 会列出这些开关。

模型目录内嵌在二进制里：每个模型都带有标识符、上下文窗口、输出上限、输入与输出模态、推理和工具支持，以及一个聊天资格标志。只有具备聊天资格的模型才能驱动会话；图像、视频和音频生成模型可供 Media 工具使用。完整目录（含媒体模型）由智能体通过 `Agent{list_models}` 读取；Web 界面在选择模型时列出聊天模型。

**内置目录不认识的模型由你自己添加**——写在 `<config-home>/models.json` 里：`kot models add --provider <名称> --id <id> --for-chat true …`、`kot models list`、`kot models remove`。同一条记录也可以逐字段 **覆盖** 内置模型——修正后的上下文窗口、另一个显示名称、该模型实际接受的推理级别；`kot models add --clear <字段>` 只撤销其中一项覆盖，其余保持不变。在 Web 界面里，这些由模型表单完成：选择器中任意模型旁的铅笔图标编辑该行，最后一行「+ Add model…」新建一条，删除则移除你的记录（用户模型从列表中消失，被覆盖的内置模型回到它自带的描述）。留空的字段表示「按程序解析」，其后的灰色文本显示解析结果。命令行写入的记录会被运行中的 `kot web` 在下次刷新提供商列表时接管——无需重启。

推理强度在会话创建时设置，并可在活跃会话上切换：`off`、`low`、`medium`、`high`、`xhigh`、`max`。

模型在先前轮次和工具调用中产生的推理，会以其提供商接受的形式回传给该提供商。在活跃会话上切换提供商或模型时，完整历史会被保留：新提供商的 API 不接受的推理不会进入其请求，当会话回到产生这些推理的提供商时会再次发送。

## Web 界面

- 项目与会话列表：创建、恢复、回退到更早的消息、关闭和删除会话。
- 工作目录、提供商、模型和推理强度的选择——创建会话时和活跃会话上均可。
- 实时回答流式输出、正在运行工具的实时卡片、可在发送前编辑和删除的消息队列。
- 硬性回合中断和可撤销的软性中断。
- 后台任务面板：输出、监视器、停止。
- 子智能体和队友面板：子智能体的工作历史、给它发邮件、停止、重启后恢复队友。 `ctx` 显示该智能体最近一次请求占模型上下文窗口的百分比。将鼠标悬停在 `ctx` 上可查看已用令牌数和上限。任一数值未知时显示 `—`。
- 智能体未同步文件的列表，一键写入磁盘。
- 每个会话的 token 统计：输入、缓存写入、缓存读取、输出，以及其中的推理子计数。
- Grok 的缓存读取 token 已计入总输入量。复用文件 ID 可避免重复上传，但不保证命中提示缓存。若提供商返回了最近一次请求的输入上下文大小，KOT 将用它显示上下文占用情况。

## 编排

智能体把工作分配给其他智能体：

- **同步子智能体**——启动、完成任务并在同一回合内返回报告；
- **普通委托（delegate）**——在后台工作，最长 12 小时，完成后发出通知；你可以给它发消息，也可以停止它；
- **队友（teammate）**——收到邮件或搜索报告时会被唤醒的常驻参与者，直到被显式停止；同一团队的队友共享一个任务看板；
- **队友的后台搜索**——`Agent{operation:"delegate", subagent_type:"Explore"}` 启动一次只读搜索，不支持 `until`，也不接收后续消息。报告直接发给启动搜索的队友。队友只能通过 `status` 和 `stop` 管理自己的搜索。停止队友时，它仍在运行的搜索会被取消；
- **完成门**——一个委托不断重复其回合，直到给定的检查命令以零退出码结束；监督智能体可以接受结果、打回返工或停止循环；
- **流水线（pipeline）**——用 TOML 声明的步骤图，带依赖、团队步骤、嵌套流水线和向负责人提问；一次运行在重启后仍可存活并恢复。

子智能体会获得一个隔离会话和它自己的虚拟文件层；必要时，还能获得独立的工作目录或临时的 git 工作树。子智能体的提供商、模型和推理强度要么继承，要么显式设置，包括指定不同的提供商。全部操作和参数见 [Agent](../tools/Agent-zh.md)。

## 记忆、历史与上下文

- **Memory** ——三种作用域下的精选笔记：project（通过版本控制共享）、user（在机器上所有项目间共享）、local（此机器上的本项目）。每次会话开始时，笔记会自动提供给智能体。
- **History** ——磁盘上每个会话的完整记录。智能体从中恢复过往结果、列出它们，并把一段历史切片带入新的子智能体会话。
- **上下文压缩** ——较早的前缀被折叠成摘要，而最近的消息保持原样。折叠之前，完整历史会被写入会话旁边的归档，记录本身保持不截断。默认情况下，子智能体开启自动压缩，主会话关闭自动压缩。可通过 `History.compact` 手动触发。
- **上下文超限恢复** ——即使关闭了自动压缩，当提供商因上下文超限拒绝请求时，KOT 也会尝试压缩一次。Grok 模型请求返回 HTTP 413 时同样适用，但文件上传返回 413 时不适用。如果配置的压缩模型在保存当前步骤的结果之前出错，KOT 会使用会话模型从头重试一次。
- **虚拟文件层** ——智能体的编辑与磁盘分离累积，在同步时才落到磁盘。重启后该层会从记录中恢复。

### 清理历史

在主聊天或在线智能体窗口顶部选择 **Clean history**。操作只影响当前选中的对话。

- **Remove images**（`no_images`）将消息及工具结果中的图片替换为文字标记，保留文本和工具调用。
- **Replace each tool run**（`no_tools`）移除工具调用及其结果，包括工具返回的图片。每组连续调用替换为一条独立消息，按工具和操作列出次数。组间的文本和用户上传的附件均会保留。

KOT 在当前批次的工具执行完毕后清理历史。收到完成消息后，点击 **Open full archive** 即可查看清理前的完整 JSONL 记录。归档保存失败时，历史保持不变。清理不会调用模型，也不会唤醒空闲智能体。下次模型响应前，`ctx` 显示清理后上下文的估算占用量，累计令牌用量不变。

## 磁盘上的数据

配置目录是 `~/.kot`（可被 `KOT_CONFIG_DIR` 覆盖）。

```
~/.kot/
├── settings.json                  # 设置
├── providers.json                 # API key、base URL、回复上限开关
├── shells.json                    # 命名 shell（可选）
├── auth/                          # 订阅令牌
├── memory/                        # user 作用域的笔记
└── projects/<project-key>/
    ├── <session>.jsonl            # 会话记录
    ├── <session>.media/           # 外置的附件
    ├── compact-archives/          # 压缩前的历史归档
    └── sidechains/<agent>.jsonl   # 子智能体记录
```

项目 key 由仓库根目录（无仓库时则为该目录）派生而来，因此会话绑定到项目而非启动目录。运行时根目录和数据根目录由 `KOT_RUNTIME_DIR` 和 `KOT_DATA_DIR` 设置。

project 和 local 作用域的记忆笔记存放在项目内部：`.kot/agent-memory` 和 `.kot/agent-memory-local`。

## 设置

配置目录中的 `settings.json` 用于设置默认提供商、模型、登录方式、子进程的环境变量、上下文压缩参数，以及守护进程和客户端参数。

有用的环境变量：

| 变量                                                                                        | 作用                           |
| ------------------------------------------------------------------------------------------- | ------------------------------ |
| `KOT_CONFIG_DIR`, `KOT_RUNTIME_DIR`, `KOT_DATA_DIR`                                         | 配置、运行时和数据根目录的位置 |
| `KOT_WEB_ADDR`, `KOT_WEB_WORKSPACE`, `KOT_WEB_PROVIDER`, `KOT_WEB_MODEL`, `KOT_WEB_NEW`     | `kot web` 各选项的值           |
| `KOT_GLOB_MAX_RESULTS`, `KOT_GLOB_TIMEOUT_SECONDS`, `KOT_GLOB_NO_IGNORE`, `KOT_GLOB_HIDDEN` | 文件搜索的限制和模式           |
| `KOT_TASK_LIST_ID`                                                                          | 会话所使用的任务看板           |
| `ENABLE_TOOL_SEARCH`                                                                        | 延迟工具模式                   |
