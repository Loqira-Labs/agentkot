# KOT reference

<h3 align="center">
  <b>English</b> &nbsp;·&nbsp; <a href="reference-ru.md">Русский</a> &nbsp;·&nbsp; <a href="reference-zh.md">简体中文</a>
</h3>

[← Back to README](../README.md) &nbsp;·&nbsp; [Step-by-step install](https://agentkot.ai/instructions/)

Everything you need after installing: commands, providers and models, the web interface, orchestration, memory and context, data on disk and settings. Every agent tool has its own page in [`tools/`](../tools/).

## Running

```
kot                       # same as kot web with default settings
kot web --addr 127.0.0.1:8080 --workspace C:\projects\my-app
kot web --new             # prints the URL that opens a fresh session
```

`kot web` starts an HTTP server on `127.0.0.1:8080` and prints the URL. The session working directory is set by `--workspace` (the current directory by default). One-off overrides `--provider`, `--model`, `--search-provider`, `--search-model` apply to this run only and never touch the settings file. Without `--model` the run uses `model` from the settings file, else the provider's default model; `together`, `fireworks`, `ollama`, `lmstudio`, `lmstudio-native` and `openai-generic` have no default model, so for them a model must be named.

Commands:

| Command                                                           | Purpose                                                                                                        |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `kot web`                                                         | web interface (the default command)                                                                            |
| `kot login [--provider anthropic\|anthropic-oauth\|openai-codex\|kimi\|grok-oauth]` | Sign in to Claude Platform or a subscription. Defaults to `anthropic-oauth`. |
| `kot logout [--provider <name>]`                                  | Sign out of the selected provider. Defaults to `anthropic-oauth`. |
| `kot config show`                                                 | show the effective configuration (secrets masked)                                                              |
| `kot config set provider <name> [--base-url …]`                   | pin the default provider                                                                                       |
| `kot config set model <id>`                                       | pin the default model                                                                                          |
| `kot config set key <provider>`                                   | store an API key (hidden input)                                                                                |
| `kot doctor [--live [--provider <name>] [--model <id>]]`         | check the environment, configuration and credentials; `--live` performs a minimal real request to the provider, `--provider`/`--model` pick another one for this check only |

**Claude Platform (`anthropic`).** Run `kot login --provider anthropic` and choose your organization and workspace in the browser. KOT extracts the bundled `ant` CLI to `~/.kot/bin/` on first use. No installation or `PATH` changes are required. An existing active `ant` profile works without another login. `ant` stores and refreshes the credentials. Set `ANTHROPIC_PROFILE` to select a named profile or `ANTHROPIC_CONFIG_DIR` to use a different profile directory. Check the active credentials with `kot config show`. `kot logout --provider anthropic` signs out of the active Platform profile, including for other clients that share it. It does not sign you out of Claude Pro/Max.

Platform usage is billed to your workspace. KOT does not use `ANTHROPIC_API_KEY`, a key in `providers.json` or a key helper for `anthropic`. Leave `force_login_method` unset for this provider.

**Claude Pro/Max (`anthropic-oauth`).** `kot login` prints an authorization URL and accepts the code from the success page. Only this subscription flow supports `--headless` and `--code`. On a machine without a browser:

```
kot login --headless            # prints the authorization URL and exits
kot login --code <CODE>         # completes the login with the code from the success page
```

The global option `--config-dir` (variable `KOT_CONFIG_DIR`) moves the whole configuration directory.

## Providers and models

Supported: `anthropic`, `anthropic-oauth`, `openai`, `openai-codex`, `gemini`, `deepseek`, `grok`, `grok-oauth`, `openrouter`, `zai`, `kimi`, `moonshot-api`, `minimax`, `minimax-plan`, `together`, `fireworks`, `lmstudio`, `lmstudio-native`, `ollama`, `openai-generic`.

**Grok Build subscription (`grok-oauth`).** Run `kot login --provider grok-oauth`, open the link to `accounts.x.ai` and confirm the device code. Start KOT with `kot web --provider grok-oauth`. KOT refreshes the token automatically. `kot logout --provider grok-oauth` removes the local login.

**Grok API (`grok`).** Set `XAI_API_KEY` or run `kot config set key grok`, then start `kot web --provider grok`. Use an inference key, not a Cloud Agents management key. The two Grok providers have separate credentials and model lists. Neither switches to the other on failure. Both have a default model. Use `kot doctor --live --provider <name>` to test the selected provider.

**Kimi Code (`kimi`).** Run `kot login --provider kimi`, choose Global (`kimi.ai`, the default) or China (`kimi.com`) and open the printed link. Confirm the device code, then start `kot web --provider kimi`. KOT refreshes the subscription token automatically. `kot logout --provider kimi` removes the local login. The region determines the endpoint; `--base-url` is not accepted.

**Moonshot Platform (`moonshot-api`).** Set `MOONSHOT_API_KEY` or run `kot config set key moonshot-api`. The default endpoint is `https://api.moonshot.ai/v1`. For China, use `kot config set provider moonshot-api --base-url https://api.moonshot.cn/v1`. Platform keys and Kimi Code logins are independent.

KOT retries HTTP 500–504 and 520–524 with the standard backoff and retry budget.

For MiniMax pay-as-you-go, run `kot config set key minimax` or set `MINIMAX_API_KEY`. For an M Plan subscription, run `kot config set key minimax-plan` or set `MINIMAX_PLAN_KEY`. Both routes use Anthropic Messages, but each uses its own key. If both are configured, set `provider` in `Recognize` to choose which account to use.

Choose the sign-in method for your provider:

- Claude Platform — `kot login --provider anthropic` uses the active `ant` profile;
- OAuth subscriptions: `anthropic-oauth`, `openai-codex`, `kimi`, `grok-oauth`. Use `kot login --provider <name>`. Tokens are stored in `auth/`;
- API key — `kot config set key <provider>` stores the key in `providers.json` for providers that accept keys.

`lmstudio`, `lmstudio-native` and `ollama` run locally without a key. `openai-generic` requires an explicit base URL and accepts an optional key. Key resolution order at runtime: environment variable → `providers.json` → the external `api_key_helper`.

**Music with Gemini.** Use `Agent{list_models}` with `provider: "gemini"` to find the music models. For a full-length track, describe the style, instruments, vocals and structure in the prompt. Ask for `format: "wav"` for editing, or omit `format` for MP3. Set `save_to` to a matching filename. See [audio generation](../tools/Media.md#generate_audio).

The response limit sent to the provider is the model's maximum output. `<provider>_output_limit: true` in `providers.json` caps it at the limit from the model catalog or `models.json`; without the switch `ollama` and `lmstudio` receive no limit at all. A new `providers.json` turns the switch on for `ollama` and `lmstudio`; `kot config show` and `kot doctor` list the switches.

The model catalog is embedded in the binary: every model carries an identifier, a context window, an output limit, input and output modalities, reasoning and tool support, and a chat-eligibility flag. Only a chat-eligible model can drive a session; image, video and audio generation models are available to the Media tool. The full catalog, media models included, is read by the agent through `Agent{list_models}`; the web interface lists chat models when picking one.

**A model the built-in catalog does not know is added by you**, in `<config-home>/models.json`: `kot models add --provider <name> --id <id> --for-chat true …`, `kot models list`, `kot models remove`. The same record can OVERRIDE a built-in model field by field — a corrected context window, another display name, the reasoning levels the model really accepts — and `kot models add --clear <field>` drops one override back to the shipped value without deleting the rest. In the web interface the same thing is done by the model form: the pencil next to any model of the selector edits that row, the last row "+ Add model…" creates a new one, and deletion removes your record (a user model leaves the list, an overridden built-in one returns to its shipped description). A field left empty means "as the program resolves it", and the grey text behind it shows what that resolves to. A running `kot web` picks up a record written by the CLI on its next provider refresh — no restart.

The reasoning effort is set when a session is created and switched on a live session: `off`, `low`, `medium`, `high`, `xhigh`, `max`.

The model's own reasoning from earlier turns and tool calls goes back to its provider in the form that provider accepts. Switching the provider or model of a live session keeps the whole history: reasoning the new provider's API does not accept is left out of its requests and is sent again once the session returns to the provider that produced it.

## Web interface

- The list of projects and sessions: create, resume, rewind to an earlier message, close and delete a session.
- Choice of working directory, provider, model and reasoning effort — both when creating a session and on a live one.
- Real-time answer streaming, a live card of the running tool, a message queue with editing and removal before delivery.
- Hard turn interruption and a revocable soft interruption.
- Background task panel: output, monitors, stop.
- Sub-agent and teammate panel: the child's work history, mail to it, stop, restoring teammates after a restart. In each window, `ctx` shows the last request as a percentage of the context limit for that agent. Hover over it to see both token counts. `—` means the usage or limit is unknown.
- The list of the agent's unsynced files and writing them to disk with one button.
- Token accounting per session: input, cache write, cache read, output, and the reasoning sub-count.
- For Grok, cache reads are part of the total input. Reusing an uploaded file ID avoids another upload, but does not guarantee a prompt cache hit. The context indicator uses the input size reported for the latest request when available.

## Orchestration

The agent distributes work across other agents:

- **synchronous sub-agent** — starts, does the job and returns its report within the same turn;
- **ordinary delegate** — works in the background for up to 12 hours and reports completion with a notification; you can message it and stop it;
- **teammate** — a persistent participant that wakes on mail or a search report and stays available until explicitly stopped; teammates on the same team share a task board;
- **teammate background search** — `Agent{operation:"delegate", subagent_type:"Explore"}` runs one read-only search without `until` or follow-up messages. The teammate receives the report directly and uses `status` and `stop` to manage only its own searches. Stopping a teammate cancels its running searches;
- **completion gate** — a delegate repeats its turn until the given check command exits with zero; a supervisor agent can accept the result, send it back for rework, or stop the loop;
- **pipeline** — a TOML-declared graph of steps with dependencies, team steps, nested pipelines and questions to the owner; a run survives a restart and resumes.

A child gets an isolated session and its own virtual files layer; when needed, a separate working directory or a temporary git worktree. The child's provider, model and reasoning effort are either inherited or set explicitly, including a different provider. Every operation and parameter is described in [Agent](../tools/Agent.md).

## Memory, history and context

- **Memory** — curated notes in three scopes: project (shared through version control), user (shared across all projects on the machine), local (this project on this machine). At the start of every session the notes are supplied to the agent automatically.
- **History** — a full transcript of every session on disk. The agent recovers past results from it, lists them, and carries a history slice into a new child session.
- **Context compaction** — the older prefix is folded into a summary while the most recent messages stay verbatim. Before folding, the full history is written to an archive next to the session, and the transcript itself stays untruncated. By default, automatic compaction is on for sub-agents and off for the main session. You can request it with `History.compact`.
- **Context limit recovery** — even with automatic compaction off, KOT tries to compact the conversation once if the provider rejects a request for exceeding the context limit. This includes HTTP 413 from Grok’s model endpoint, not from file uploads. If the configured compaction model fails before saving a step, KOT restarts the recovery once with the session model.
- **Virtual files layer** — the agent's edits accumulate separately from disk and reach it on sync. The layer is restored from the transcript after a restart.

### Clean history

Choose **Clean history** in the main chat or the window of a live agent. The menu applies to that conversation only.

- **Remove images** (`no_images`) replaces images in messages and tool results with markers. Text and tool calls stay in place.
- **Replace each tool run** (`no_tools`) removes calls and their results, including images returned by tools. Each consecutive run becomes a separate message with counts by tool and operation. Text between runs and attachments you supplied stay in place.

KOT processes the request after the current tool batch. Wait for the completion message, then use **Open full archive** to view the original JSONL snapshot. If the archive cannot be saved, the history stays intact. Cleaning does not call a model or wake an idle agent. `ctx` shows the estimated size of the remaining context until the next model response; cumulative token usage is unchanged.

## Data on disk

The configuration directory is `~/.kot` (overridden by `KOT_CONFIG_DIR`).

```
~/.kot/
├── settings.json                  # settings
├── providers.json                 # API keys, base URLs, output-limit switches
├── shells.json                    # named shells (optional)
├── auth/                          # subscription tokens
├── memory/                        # notes of the user scope
└── projects/<project-key>/
    ├── <session>.jsonl            # session transcript
    ├── <session>.media/           # externalized attachments
    ├── compact-archives/          # history archives taken before compaction
    └── sidechains/<agent>.jsonl   # sub-agent transcripts
```

The project key is derived from the repository root (or the directory when there is no repository), so sessions are bound to the project rather than to the directory of launch. The runtime and data roots are set by `KOT_RUNTIME_DIR` and `KOT_DATA_DIR`.

Project and local memory notes live inside the project itself: `.kot/agent-memory` and `.kot/agent-memory-local`.

## Settings

`settings.json` in the configuration directory sets the default provider, the model, the login method, environment variables for child processes, context-compaction parameters, and daemon and client parameters.

Useful environment variables:

| Variable                                                                                    | Effect                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `KOT_CONFIG_DIR`, `KOT_RUNTIME_DIR`, `KOT_DATA_DIR`                                         | locations of the configuration, runtime and data roots |
| `KOT_WEB_ADDR`, `KOT_WEB_WORKSPACE`, `KOT_WEB_PROVIDER`, `KOT_WEB_MODEL`, `KOT_WEB_NEW`     | values of the `kot web` options                        |
| `KOT_GLOB_MAX_RESULTS`, `KOT_GLOB_TIMEOUT_SECONDS`, `KOT_GLOB_NO_IGNORE`, `KOT_GLOB_HIDDEN` | limits and mode of the file search                     |
| `KOT_TASK_LIST_ID`                                                                          | the task board the session works with                  |
| `ENABLE_TOOL_SEARCH`                                                                        | deferred-tools mode                                    |
