<p align="center"><img src="assets/title.jpg" width="360" alt="KOT" /></p>

# KOT — simply the best AI harness

<h3 align="center">
  <b>English</b> &nbsp;·&nbsp; <a href="README-ru.md">Русский</a> &nbsp;·&nbsp; <a href="README-zh.md">简体中文</a>
</h3>

**One file is all you need.**

A working agent on your own machine. One executable reads code and documents, searches the project, edits files, runs commands and long-lived processes, keeps a plan and a task board, and remembers what matters between sessions. Above all, it hires helpers on models from different providers and brings their work back into one chat.

It does not ask for permission, does not perform concern, and does not adapt to a broken process. It is a tool. Treat it as a tool.

<p align="center">
  <a href="https://agentkot.ai/instructions/"><b>Step-by-step install</b></a> &nbsp;·&nbsp;
  <a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
  <a href="#kot-and-orca">KOT and Orca</a> &nbsp;·&nbsp;
  <a href="#documentation">Documentation</a> &nbsp;·&nbsp;
  <a href="#benchmarks">Benchmarks</a>
</p>

## What it does

### A team of agents in one chat

One agent on one model is either slow, or shallow, or a bottleneck. In KOT you state the task in the main chat, and the lead agent hands it out to helpers: code reconnaissance goes to a light model, review goes to a model from another school, and the lead keeps hold of the whole task. Every helper has its own session, its own history and its own context, so the main chat is not flooded with someone else's logs. Results come back to the main conversation, and the panel shows who is doing what: open a helper's history, message it, or stop it. Each helper has a `ctx` indicator showing how much of its own context window is in use.

A teammate can run several read-only `Explore` searches in parallel while it continues working. Each report goes directly to the teammate that requested it, waking it if it is idle.

<p align="center">
  <img src="assets/team-chat.gif" width="100%" alt="The KOT lead agent and a teammate on another provider in one chat" />
  <br />
  <sub>The Field Notes project: the lead agent on MiniMax asks the Editor teammate on Gemini for three titles for short routes. The options and the pick come back to the original conversation.</sub>
</p>

An example split of roles — the providers and models are yours to choose, by your tasks and subscriptions:

| Role                                   | Example provider   | Why                                                        |
| -------------------------------------- | ------------------ | ---------------------------------------------------------- |
| Lead agent                             | anthropic          | holds the whole task, writes code, makes decisions         |
| Architect, reviewer                    | openai             | an independent view from another school on plans and diffs |
| Researchers, code reconnaissance       | deepseek           | dozens of parallel reads on a light model                  |
| Security review, a second pair of eyes | zai                | one more independent pass on a separate quota              |
| Semantic search inside `Search{smart}` | any light provider | search must not occupy the main model                      |

How it is enabled:

- every key in `providers.json` becomes a launch target right away — no separate setup;
- `Agent{spawn|delegate|hire, provider, model, effort}` — the helper starts on the chosen provider, and the parent's model never leaks across providers;
- `Agent{set_model}` — a live teammate switches to another provider and model between turns;
- Clean up the current conversation without starting a new session. In the chat header or a live agent’s window, choose **Clean history** to remove images or replace tool exchanges with counts. KOT saves a full archive first. You can continue in the same chat with your current model and tools. [History](tools/History.md#clean)
- a pipeline step and a team-step member carry their own `provider` and `model`;
- `kot web --search-provider … --search-model …` — semantic search moves to a separate, light provider.

The agent reads the current model identifiers of every provider itself through `Agent{list_models}`, and the web interface shows them when you pick a model.

The result: the strongest model does what actually needs it, while routine work and reconnaissance run on light, cheap ones.

### Switch models mid-task

The model started to struggle, or the quota ran out — switch the provider or the model right in the live session. The whole history stays, nothing needs retelling: the new model picks up where the old one stopped. Reasoning effort switches the same way, on the fly. How reasoning travels between providers is covered in the [reference](guides/reference.md#providers-and-models).

### Images, video, music and speech

Generation is a regular agent tool here, not a separate service with a separate subscription in a separate tab. The agent writes the prompt itself, generates an image, a video, music or speech through the configured models, and saves the file into the project. The generation model is chosen separately from the chat model, and the agent sees which media models are available through `Agent{list_models}`.

With Gemini, [Media](tools/Media.md#generate_audio) can save full-length Lyria tracks in MP3 or WAV. For a 30-second loop, choose the separate Clip model.

<p align="center">
  <img src="assets/media.gif" width="100%" alt="A request, the Media call and the resulting image file" />
  <br />
  <sub>A request for a pocket-compass icon, the Media call on Gemini and the saved PNG file.</sub>
</p>

### Long jobs without babysitting

Builds, training runs and test suites go to the background with monitors: the agent does not sit and wait, it is woken by completion, by the right line in the output, or by silence. An ordinary delegate works in the background for up to 12 hours and reports back on its own. A completion gate keeps it going until the check command exits with zero, and a supervisor agent accepts the result, sends it back for rework, or stops the loop. A pipeline declared in TOML survives a restart and resumes where it stopped.

### Memory instead of retelling

The agent writes what matters into memory — project, user and local notes — and gets them at the start of every session. The full history of every session stays on disk: the agent recovers a past result itself instead of asking you to retell it. Context compaction folds older turns into a summary, but the full history goes to an archive first. File edits accumulate in a virtual layer and reach the disk on sync, and after a restart the layer is restored.

## KOT and Orca

[Orca](https://github.com/stablyai/orca) and KOT both deal with several agents at once, but they solve different problems.

**Orca** is an IDE for the agent CLIs you already have — Claude Code, Codex and others: a chat UI and a terminal for them, plus its own coordination of workers and worktrees.

**KOT** is not a wrapper around someone else's CLI. It is the agent itself: its own runtime, its own tools, and direct connections to providers by subscription or API key.

|                   | Orca                                                    | KOT                                                                                                      |
| ----------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Who does the work | the connected CLI agents: Claude Code, Codex and others | KOT itself: one runtime for the lead agent and every helper                                              |
| Several agents    | workers and worktrees coordinated by Orca               | helpers launched from the main chat; each has its own session and history, results come back to the chat |
| Models            | whatever each connected CLI works with                  | every helper has its own provider and model; the main conversation switches models without a retelling   |

In short: Orca is one window onto different agents. KOT is one chat where agents on different providers work together. If you live in Claude Code and Codex and want a good cockpit for them, take Orca. If you want an agent that drives the task to the end and hands work to models from different providers, take KOT.

## Install and run

The full guide for every platform is at **[agentkot.ai/instructions](https://agentkot.ai/instructions/)**. The short version takes four steps.

**1. Download the file for your system** and put it into any directory on `PATH`:

- Windows (x86-64) — [`releases/windows/kot.exe`](releases/windows/kot.exe)
- macOS (Apple Silicon) — [`releases/macos/kot.bin`](releases/macos/kot.bin)
- Linux (x86-64) — [`releases/linux/kot`](releases/linux/kot)

The web interface, icons, tokenizer and output-compression rules are already inside the file — nothing has to be placed next to it.

**2. Install `git` and `ripgrep`.** The agent does not run properly without them, and `kot doctor` reports them as missing required dependencies: `rg` searches files and their content, `git` finds the project root and works with the repository.

```
winget install BurntSushi.ripgrep.MSVC    # Windows
winget install Git.Git                    # Windows
brew install ripgrep git                  # macOS
sudo apt install ripgrep git              # Debian, Ubuntu
sudo dnf install ripgrep git              # Fedora, RHEL
sudo pacman -S ripgrep git                # Arch
apk add ripgrep git                       # Alpine
```

**3. On macOS and Linux, make the file executable.** On macOS, also clear the quarantine flag if a browser downloaded the file:

```
mv kot.bin kot && chmod +x kot        # macOS
xattr -d com.apple.quarantine kot     # macOS, if the file was downloaded by a browser
chmod +x kot                          # Linux
```

**4. Check the environment and start:**

```
kot doctor                                # git and rg versions, configuration state
kot                                       # web interface at http://127.0.0.1:8080
kot web --workspace C:\projects\my-app    # open straight in a project directory
```

On first launch, KOT helps you choose a provider, sign in and select a model. It saves your choices in `settings.json`.

- **Claude Platform:** `kot login --provider anthropic`. KOT bundles the official `ant` CLI. No separate installation or API key is needed. Platform usage is billed separately from Claude subscriptions.
- **Subscriptions:** `kot login --provider anthropic-oauth` for Claude Pro/Max or `kot login --provider openai-codex` for ChatGPT Plus/Pro.
- **Kimi Code:** run `kot login --provider kimi`, select Global or China and approve the device link. For Moonshot Platform, use `kot config set key moonshot-api` instead.
- **Grok:** sign in to your Grok Build subscription with `kot login --provider grok-oauth`, or set a platform API key with `kot config set key grok`.
- **Providers that use API keys:** `kot config set key <provider>`.

See the [reference](guides/reference.md) for profiles, headless sign-in and the full provider list.

## What is not here, and will not be

**There is no security, and there will not be.** The agent runs commands and edits files with the rights of the user who started it. No sandbox, no allow/deny/ask rules, no confirmation on every step. This is a deliberate decision: an agent that asks for permission every other step does not finish the job, it burns the session on a conversation about intentions. If you need isolation, take a ready-made one — a container, a virtual machine, a separate user account, any of the hundreds of agent sandboxes — and run `kot` inside it. Isolation is a property of the environment, not of the agent.

**Skills are not needed.** A skill is a text with instructions that someone wrapped into a separate mechanism with a registry, an installer and versions. You already have an agent that reads files and follows instructions. Want to work by a skill — give the agent the document and tell it to follow it. A separate subsystem for reading text will not appear here.

**MCP is not needed.** MCP is a transport for tools an agent does not have. Here they are built in: shell, files, search, memory, history, media generation, orchestration. Need an external service once — tell the agent to call it with a command. Need it permanently — wrap its CLI into a dynamic tool through `Tools{add: "cli-wrapper"}`, and the agent gets typed operations with parameter validation, without an intermediate protocol, an extra process and its protocol limits.

**It will not adapt to your process.** State the task, give context, check the result. If you want an agent that politely agrees with a badly stated task and adapts to a broken pipeline — take Claude Code, Codex and the rest.

## Documentation

- **[Step-by-step install](https://agentkot.ai/instructions/)** — requirements, downloads, first run, credentials, commands and settings on agentkot.ai.
- **[Reference](guides/reference.md)** — CLI commands, providers and models, the web interface, orchestration, memory and context, data on disk, environment variables.

Agent tools — every row leads to the full description: operations, parameters, behaviour, limits and call examples.

| Tool                                | What it does                                                                                                           |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [Agent](tools/Agent.md)             | launch sub-agents, manage teammates and workflows, send messages, switch models and clean another agent’s history |
| [Shell](tools/Shell.md)             | commands in the host shell, background tasks with monitors, persistent interactive shell sessions                      |
| [Search](tools/Search.md)           | file search by pattern, content search by regular expression, semantic search                                          |
| [Files](tools/Files.md)             | reading and editing files through a private virtual layer, structural code reads, directories, notebooks and images    |
| [Plan](tools/Plan.md)               | the session checklist, a durable task graph with owners and dependencies, planning mode                                |
| [Memory](tools/Memory.md)           | durable notes with scopes, search and automatic prefetch at session start                                              |
| [History](tools/History.md)         | find recorded results, fork a history slice, compact context or clean the current conversation |
| [Media](tools/Media.md)             | image, video, music and speech generation through the configured models                                                |
| [Recognize](tools/Media.md#recognize) | analyze original images, audio clips, documents and videos |
| [Tools](tools/Tools.md)             | managing the agent's own tool set: add, remove, search, invoke                                                         |
| [cli-wrapper](tools/cli-wrapper.md) | turning any CLI script into a typed agent tool, including one backed by a resident process                             |

In the web chat, attach files with the paperclip, drag and drop, or paste. Available formats depend on the active model and provider.

## Benchmarks

The same model in different harnesses gives different results. Here are the numbers.

### Harness-Bench

[Harness-Bench](https://github.com/Qihoo360/harness-bench) measures the harness itself: 106 sandboxed offline agent tasks across 8 workflow categories, fixed model, deterministic oracle validators.

Same model, DeepSeek V4 Flash — the harness decides:

| Harness | Score     |
| ------- | --------- |
| **KOT** | **79.1%** |
| Hermes  | 76.2%     |

KOT on a cheap fast model outperforms Hermes on the same model — by 2.9 points on the full 106-task suite.

### FrontierHarness Eval

[FrontierHarness Eval](https://github.com/k-kolomeitsev/frontier-harness-eval) compares 10 agent harnesses across 13 configurations on the same Kimi K3 model and 30 verifier-scored software-engineering tasks: 21 Terminal-Bench tasks and 9 DeepSWE tasks.

<div align="center">
  <a href="https://github.com/k-kolomeitsev/frontier-harness-eval">
    <img src="assets/frontier-harness-eval.svg" width="100%" alt="FrontierHarness Eval: pass rate versus median cost per task" />
  </a>
</div>

KOT solved **23 of 30 tasks (76.7%)**, the highest pass rate in the benchmark. Median cost per pass was **$2.83**, median cache coverage was **94.1%**, and median task time was **5m 0s**.

A pull request adding the KOT results has been submitted to the upstream benchmark repository. Until it is merged, the benchmark link points to our fork.

### Terminal-Bench 3.0

**Terminal-Bench 3.0** ([frontierbench.ai](https://www.frontierbench.ai/)) — real terminal work: build, debug, operate. A full single-pass run (k=1) over the whole task suite — 66 tasks of the pinned dataset plus 6 from the previous registry revision, 72 trials, every task graded by its own verifier. KOT drove [DeepSeek V4 Flash](https://api-docs.deepseek.com/) at reasoning effort `high`. Full run: [72 trials on Harbor Hub](https://hub.harborframework.com/jobs/8f27a07f-4a88-41ce-b06c-6a713961c791).

| Model (effort)                                                                   | Agent                                              | Resolution rate | Tokens | Cost       |
| -------------------------------------------------------------------------------- | -------------------------------------------------- | --------------- | ------ | ---------- |
| **[DeepSeek V4 Flash](https://api-docs.deepseek.com/) (high)**                   | **KOT**                                            | **17.0%**       | 3.3B   | **$71.75** |
| [Grok 4.5](https://docs.x.ai/developers/models/grok-4.5) (xhigh)                 | [Cursor CLI](https://cursor.com/docs/cli/overview) | 15.7% ± 1.5%    | 1.2B   | $766.02    |
| [Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5) (max)                 | [Claude Code](https://claude.com/claude-code)      | 14.6% ± 1.5%    | 17.9B  | $6.9k      |
| [GPT-5.6 Luna](https://developers.openai.com/api/docs/models/gpt-5.6-luna) (max) | [Codex](https://openai.com/codex/)                 | 14.3% ± 1.3%    | 11.9B  | $1.6k      |
| [GLM 5.2](https://z.ai/blog/glm-5.2) (max)                                       | [Claude Code](https://claude.com/claude-code)      | 4.6% ± 1.0%     | 3.3B   | $3.4k      |

The four lower rows are from the official Terminal-Bench 3.0 leaderboard (k=5); the KOT row is our own run over the same task suite. A cheap model inside a strong harness outresolves every entry below — and the entire 72-task run cost less than $72, an order of magnitude cheaper than any row in the whole leaderboard. 12 tasks fully solved, mean reward 17.0%.
