<p align="center"><img src="assets/title.jpg" width="360" alt="KOT" /></p>

# KOT — 就是最好的 AI 智能体框架

<h3 align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; <a href="README-ru.md">Русский</a> &nbsp;·&nbsp; <b>简体中文</b>
</h3>

**一个文件，足矣。**

装在你自己机器上、真正干活的智能体。一个可执行文件：读代码和文档、搜索项目、改文件、跑命令和长时间运行的进程、维护计划和任务看板、在会话之间记住要紧的事。最关键的是：它会雇用跑在不同提供商模型上的助手，并把它们的成果汇总到同一个对话里。

它不请求许可，不装出关心的样子，也不去迁就坏掉的流程。它是工具。把它当工具用。

<p align="center">
  <a href="https://agentkot.ai/zh/instructions/"><b>分步安装</b></a> &nbsp;·&nbsp;
  <a href="#它能做什么">功能</a> &nbsp;·&nbsp;
  <a href="#kot-与-orca">KOT 与 Orca</a> &nbsp;·&nbsp;
  <a href="#文档">文档</a> &nbsp;·&nbsp;
  <a href="#基准测试">基准测试</a>
</p>

## 它能做什么

### 一个对话里的智能体团队

单个模型上的单个智能体，要么慢，要么浅，要么成为瓶颈。在 KOT 里，你在主对话中布置任务，主导智能体把活分给助手：代码侦察交给轻量模型，审查交给另一流派的模型，自己掌控整个任务。每个助手都有自己的会话、历史和上下文，主对话不会被别人的日志塞满。结果回到主对话；面板里能看到谁在做什么：可以打开助手的历史、给它发消息，或者停掉它。每个助手窗口中的 `ctx` 指标显示该助手的上下文窗口占用率。

队友可以并行启动多个只读的 `Explore` 搜索，同时继续手头的工作。每份报告都会直接发给启动该搜索的队友；如果队友处于空闲状态，报告会将其唤醒。

<p align="center">
  <img src="assets/team-chat.gif" width="100%" alt="KOT 主导智能体与另一提供商上的队友在同一个对话中协作" />
  <br />
  <sub>Field Notes 项目：跑在 MiniMax 上的主导智能体请跑在 Gemini 上的队友 Editor 为短途路线想三个标题。候选和最终选择都回到原来的对话。</sub>
</p>

角色分工的一个例子——提供商和模型由你根据自己的任务和订阅来选：

| 角色                         | 示例提供商     | 为什么                         |
| ---------------------------- | -------------- | ------------------------------ |
| 主导智能体                   | anthropic      | 掌控整个任务、写代码、做决策   |
| 架构师、审查者               | openai         | 对计划和差异的另一流派独立视角 |
| 研究员、代码侦察             | deepseek       | 在轻量模型上进行数十个并行读取 |
| 安全审查、第二双眼睛         | zai            | 在独立配额上再做一轮独立检查   |
| `Search{smart}` 内的语义搜索 | 任意轻量提供商 | 搜索不应占用主模型             |

如何启用：

- `providers.json` 中的每个 key 立刻成为可用的启动目标——无需单独配置；
- `Agent{spawn|delegate|hire, provider, model, effort}` ——助手在所选的提供商上启动，父级的模型绝不会跨提供商泄露；
- `Agent{set_model}` ——在两轮之间把活跃的队友切换到另一个提供商和模型；
- 在主聊天或在线智能体窗口顶部选择 **Clean history**，即可移除图片，或将工具调用及其结果替换为计数消息。KOT 会先保存完整归档。清理后，可在同一会话中继续使用当前模型和已启用的工具。[了解详情](tools/History-zh.md#clean)
- 流水线步骤和团队步骤成员各自携带自己的 `provider` 和 `model`；
- `kot web --search-provider … --search-model …` ——语义搜索交给一个独立的轻量提供商。

每个提供商当前的模型标识符，智能体会自己通过 `Agent{list_models}` 读取；在 Web 界面里选择模型时也能看到。

结果是：最强的模型只做真正需要它的事，日常工作和侦察交给轻量、便宜的模型。

### 任务中途换模型

模型开始犯傻，或者额度用完了——直接在活跃会话里切换提供商或模型。历史完整保留，什么都不用复述：新模型从原处接着干。推理强度也一样，随时切换。推理内容如何在提供商之间传递，见[参考手册](guides/reference-zh.md#提供商与模型)。

### 图像、视频、音乐和语音

在这里，生成只是智能体的一个普通工具，而不是要单独订阅、单独开一个标签页的另一个服务。智能体自己写提示词，通过已配置的模型生成图像、视频、音乐或语音，并把文件保存到项目里。生成模型与对话模型分开选择；有哪些媒体模型可用，智能体自己通过 `Agent{list_models}` 就能看到。

使用 Gemini 时，[Media](tools/Media-zh.md#generate_audio) 可将 Lyria 生成的完整曲目保存为 MP3 或 WAV。若要生成 30 秒的循环片段，请选择单独的 Clip 模型。

<p align="center">
  <img src="assets/media.gif" width="100%" alt="请求、Media 调用以及生成的图像文件" />
  <br />
  <sub>请求一个袖珍指南针图标、在 Gemini 上调用 Media，以及保存下来的 PNG 文件。</sub>
</p>

### 无人值守的长任务

构建、训练、测试套件转到后台并挂上监视器：智能体不会干等，唤醒它的是任务完成、输出里出现的指定行，或是长时间没有输出。普通委托（delegate）在后台最多工作 12 小时，完成后自己汇报。完成门会让它一轮轮继续，直到检查命令以零退出；监督智能体负责接受结果、打回返工或停止循环。用 TOML 声明的流水线在重启后依然存活，并从中断处继续。

### 用记忆代替复述

要紧的事，智能体会自己写进记忆——project、user 和 local 三种笔记——并在每次会话开始时自动拿到。每个会话的完整历史都留在磁盘上：过去的结果智能体自己去取，不用你复述。上下文压缩会把较早的内容折叠成摘要，但在折叠之前，完整历史会先存入归档。文件修改先在虚拟层里累积，同步时才写入磁盘；重启后虚拟层会恢复。

## KOT 与 Orca

[Orca](https://github.com/stablyai/orca) 和 KOT 都涉及同时使用多个智能体，但解决的是不同的问题。

**Orca** 是给你已经装好的智能体 CLI——Claude Code、Codex 等——使用的 IDE：为它们提供聊天界面和终端，并自带对 workers 和 worktrees 的协调。

**KOT** 不是套在别人 CLI 外面的壳，它本身就是智能体：自己的运行时、自己的工具，通过订阅或 API 直接连接提供商。

|            | Orca                                   | KOT                                                              |
| ---------- | -------------------------------------- | ---------------------------------------------------------------- |
| 谁在干活   | 接入的 CLI 智能体：Claude Code、Codex 等 | KOT 自己：主导智能体和所有助手共用一个运行时                     |
| 多个智能体 | 由 Orca 协调的 workers 和 worktrees    | 从主对话派出的助手；每个都有自己的会话和历史，结果回到对话中     |
| 模型       | 每个接入的 CLI 能用什么就是什么        | 每个助手有自己的提供商和模型；主对话换模型无需复述历史           |

一句话：Orca 是通向不同智能体的一个窗口；KOT 是一个对话，不同提供商上的智能体在里面一起干活。你常驻 Claude Code 和 Codex，想给它们配一个顺手的工作台——选 Orca。你要一个自己把任务做到底、把活分给不同提供商模型的智能体——选 KOT。

## 安装与运行

各平台的完整说明见 **[agentkot.ai/zh/instructions](https://agentkot.ai/zh/instructions/)**。简单来说，只需四步。

**1. 下载对应系统的文件**，放进 `PATH` 上的任意目录：

- Windows (x86-64) — [`releases/windows/kot.exe`](releases/windows/kot.exe)
- macOS (Apple Silicon) — [`releases/macos/kot.bin`](releases/macos/kot.bin)
- Linux (x86-64) — [`releases/linux/kot`](releases/linux/kot)

Web 界面、图标、分词器和输出压缩规则都已内嵌在文件里——旁边无需放任何东西。

**2. 安装 `git` 和 `ripgrep`。** 没有它们，智能体无法正常运行，`kot doctor` 也会把它们报告为缺失的必要依赖：`rg` 负责文件和内容搜索，`git` 负责探测项目根目录和操作仓库。

```
winget install BurntSushi.ripgrep.MSVC    # Windows
winget install Git.Git                    # Windows
brew install ripgrep git                  # macOS
sudo apt install ripgrep git              # Debian, Ubuntu
sudo dnf install ripgrep git              # Fedora, RHEL
sudo pacman -S ripgrep git                # Arch
apk add ripgrep git                       # Alpine
```

**3. 在 macOS 和 Linux 上赋予可执行权限。** 在 macOS 上，如果文件是用浏览器下载的，还要移除隔离标志：

```
mv kot.bin kot && chmod +x kot        # macOS
xattr -d com.apple.quarantine kot     # macOS，文件由浏览器下载时
chmod +x kot                          # Linux
```

**4. 检查环境，然后启动：**

```
kot doctor                                # git 和 rg 的版本、配置状态
kot                                       # Web 界面：http://127.0.0.1:8080
kot web --workspace C:\projects\my-app    # 直接在项目目录中打开
```

首次启动时，KOT 会引导你选择提供商、登录并选择模型，然后将设置保存到 `settings.json`。

- **Claude Platform：**运行 `kot login --provider anthropic`。KOT 已内置官方 `ant` CLI，无需另行安装或提供 API 密钥。Platform 用量与 Claude 订阅分开计费。
- **订阅：**Claude Pro/Max 使用 `kot login --provider anthropic-oauth`，ChatGPT Plus/Pro 使用 `kot login --provider openai-codex`。
- **Kimi Code：**运行 `kot login --provider kimi`，选择 Global 或 China，打开链接确认设备授权。使用 Moonshot 开放平台时，请运行 `kot config set key moonshot-api`。
- **Grok：**使用 Grok Build 订阅时，运行 `kot login --provider grok-oauth`。使用开放平台时，运行 `kot config set key grok` 设置 API 密钥。
- **使用 API 密钥的提供商：**运行 `kot config set key <provider>`。

有关配置文件、无浏览器登录和完整的提供商列表，请参阅[参考手册](guides/reference-zh.md)。

## 这里没有、也不会有的东西

**没有安全机制，也不会有。** 智能体以启动它的用户权限运行命令、编辑文件。没有沙箱，没有允许/拒绝/询问规则，没有逐步确认。这是有意为之的决定：每隔一步就要征求许可的智能体做不完工作，只会把整个会话耗在关于意图的对话上。需要隔离，就用现成的——容器、虚拟机、独立用户账户、成百上千种智能体沙箱中的任意一个——在里面运行 `kot`。隔离是环境的属性，不是智能体的属性。

**不需要技能（skills）。** 技能就是一段带指令的文本，被人包装成了一个带注册表、安装器和版本的独立机制。你手里已经有一个会读文件、会照指令办事的智能体。想按某个技能工作——把文档交给智能体，让它照做就行。这里不会出现一个专门用来读文本的子系统。

**不需要 MCP。** MCP 是为智能体本来没有的工具准备的传输层。这里的工具都是内置的：shell、文件、搜索、记忆、历史、媒体生成、编排。偶尔要用某个外部服务——让智能体用命令调用它。长期要用——通过 `Tools{add: "cli-wrapper"}` 把它的 CLI 包装成动态工具，智能体就能获得带参数校验的强类型操作，没有中间协议、额外进程，也没有协议带来的限制。

**它不会迁就你的流程。** 说清任务、给足上下文、检查结果。如果你想要一个对表述不清的任务礼貌附和、去迁就错误管线的智能体——那就去用 Claude Code、Codex 以及其他那些。

## 文档

- **[分步安装](https://agentkot.ai/zh/instructions/)** —— agentkot.ai 上的系统要求、下载、首次运行、凭据、命令和设置。
- **[参考手册](guides/reference-zh.md)** —— CLI 命令、提供商与模型、Web 界面、编排、记忆与上下文、磁盘上的数据、环境变量。

智能体工具——每一行都指向完整描述：操作、参数、行为、限制和调用示例。

| 工具                                   | 作用                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------ |
| [Agent](tools/Agent-zh.md)             | 启动子智能体、管理队友和工作流、发送消息、切换模型以及清理其他智能体的历史 |
| [Shell](tools/Shell-zh.md)             | 在主机 shell 中执行命令、带监视器的后台任务、持久交互式 shell 会话             |
| [Search](tools/Search-zh.md)           | 按模式搜索文件、按正则表达式搜索内容、语义搜索                                 |
| [Files](tools/Files-zh.md)             | 通过私有虚拟层读写文件、结构化代码读取、目录、notebook 和图像                  |
| [Plan](tools/Plan-zh.md)               | 会话清单、带负责人和依赖的持久任务图、规划模式                                 |
| [Memory](tools/Memory-zh.md)           | 带作用域的持久笔记、搜索以及会话开始时的自动预取                               |
| [History](tools/History-zh.md)         | 查找已记录的结果、提取历史片段、压缩上下文或清理当前对话 |
| [Media](tools/Media-zh.md)             | 通过已配置模型生成图像、视频、音乐和语音                                       |
| [Recognize](tools/Media-zh.md#recognize) | 分析原始图片、音频、文档和视频 |
| [Tools](tools/Tools-zh.md)             | 管理智能体自己的工具集：添加、移除、搜索、调用                                 |
| [cli-wrapper](tools/cli-wrapper-zh.md) | 把任意 CLI 脚本变成强类型智能体工具，包括由常驻进程支撑的                      |

在网页聊天中，可点击回形针、拖放文件或从剪贴板粘贴附件。支持的格式取决于当前模型和提供商。

## 基准测试

同一个模型放进不同的 harness，结果就不一样。数字如下。

### Harness-Bench

[Harness-Bench](https://github.com/Qihoo360/harness-bench) 衡量的正是 harness 本身：106 个沙箱离线智能体任务，覆盖 8 个工作流类别，模型固定，确定性的 oracle 校验器。

同一模型 —— DeepSeek V4 Flash；决定因素在于 harness：

| Harness | 得分      |
| ------- | --------- |
| **KOT** | **79.1%** |
| Hermes  | 76.2%     |

在同一模型上，KOT 以廉价快速模型超越 Hermes —— 在全部 106 个任务上领先 2.9 个百分点。

### FrontierHarness Eval

[FrontierHarness Eval](https://github.com/k-kolomeitsev/frontier-harness-eval) 使用同一个 Kimi K3 模型，在 30 个由确定性验证器评分的软件工程任务上比较 10 个智能体 harness 的 13 种配置：其中包括 21 个 Terminal-Bench 任务和 9 个 DeepSWE 任务。

<div align="center">
  <a href="https://github.com/k-kolomeitsev/frontier-harness-eval">
    <img src="assets/frontier-harness-eval.svg" width="100%" alt="FrontierHarness Eval：通过率与任务中位成本" />
  </a>
</div>

KOT 完成了 **30 个任务中的 23 个（76.7%）**，取得基准测试中的最高通过率。`Median cost per pass` 为 **$2.83**，单任务缓存覆盖率中位数为 **94.1%**，任务耗时中位数为 **5 分 0 秒**。

包含 KOT 结果的 PR 已提交至上游基准仓库。在合并之前，基准测试链接暂时指向我们的 fork。

### Terminal-Bench 3.0

**Terminal-Bench 3.0**（[frontierbench.ai](https://www.frontierbench.ai/)）——真正的终端工作：构建、调试、运维。对整个任务套件的完整单次运行（k=1）——固定数据集的 66 个任务加上先前注册表修订中的 6 个，共 72 个 trials，每个任务由其专属验证器评分。KOT 驱动 [DeepSeek V4 Flash](https://api-docs.deepseek.com/)，推理强度为 `high`。完整运行记录：[Harbor Hub 上的 72 个 trials](https://hub.harborframework.com/jobs/8f27a07f-4a88-41ce-b06c-6a713961c791)。

| 模型（effort）                                                                    | 智能体                                             | 解决率       | Token | 成本       |
| --------------------------------------------------------------------------------- | -------------------------------------------------- | ------------ | ----- | ---------- |
| **[DeepSeek V4 Flash](https://api-docs.deepseek.com/)（high）**                   | **KOT**                                            | **17.0%**    | 3.3B  | **$71.75** |
| [Grok 4.5](https://docs.x.ai/developers/models/grok-4.5)（xhigh）                 | [Cursor CLI](https://cursor.com/docs/cli/overview) | 15.7% ± 1.5% | 1.2B  | $766.02    |
| [Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5)（max）                 | [Claude Code](https://claude.com/claude-code)      | 14.6% ± 1.5% | 17.9B | $6.9k      |
| [GPT-5.6 Luna](https://developers.openai.com/api/docs/models/gpt-5.6-luna)（max） | [Codex](https://openai.com/codex/)                 | 14.3% ± 1.3% | 11.9B | $1.6k      |
| [GLM 5.2](https://z.ai/blog/glm-5.2)（max）                                       | [Claude Code](https://claude.com/claude-code)      | 4.6% ± 1.0%  | 3.3B  | $3.4k      |

下面四行来自 Terminal-Bench 3.0 官方排行榜（k=5）；KOT 一行是我们对同一任务套件的自主运行。廉价模型配上强大的 harness，解决率超过下面每一个参赛者——而整个 72 任务的运行成本不到 $72，比整个排行榜中任何一行都低一个数量级。完整解决 12 个任务，平均 reward 17.0%。
