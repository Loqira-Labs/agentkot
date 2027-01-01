# Agent

Creates and manages sub-agents, teammates, and long-lived pipelines. A single tool; the action is selected by the `operation` field; alias `Task`.

## Operations

### spawn

Launches a sub-agent synchronously: the parent session waits for completion and receives the final report in the same turn. Suitable for tasks whose result is needed immediately for the next step.

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"spawn"` |
| description | string | yes | — | short (3–5 word) description of the task |
| prompt | string | yes | — | the task for the sub-agent |
| subagent_type | string | no | general-purpose | agent type (see "Agent types") |
| model | string | no | inherited | model override: alias `sonnet`/`opus`/`haiku` or a canonical id |
| provider | string | no | inherited | provider override (registered name) |
| effort | string | no | inherited | reasoning effort: `off`/`low`/`medium`/`high`/`xhigh`/`max` |
| isolation | string | no | — | `"worktree"` — a temporary git worktree (see "Isolation") |
| cwd | string | no | inherited | absolute path of the child's working directory |
| seed_history | string | no | — | one-shot `fork_id` from `History{fork}`; alias `fork_from` |

Returns a `completed` result: `agent_id`, `agent_type`, `content` (the text blocks of the report), `total_tool_use_count`, `total_duration_ms`, `total_tokens`, `usage` (four token counters), `prompt`, `worktree_path`/`worktree_branch` (if a worktree remains on disk) and `worktree_error` (if its removal failed), `transcript_path` (path to the child's full transcript). If the child returns no text, a no-output marker and the transcript path are substituted.

Constraints: blocks the parent's turn until the child completes. The child's intermediate tool calls do not appear in the parent's transcript.

### delegate

Launches a sub-agent in the background and immediately returns the `async_launched` launch confirmation; the terminal result arrives later as a `<task-notification>` in a separate turn. While the work runs, you can message the delegate and stop it by address.

Parameters — the same as for `spawn`, plus:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| name | string | no | agent UUID | explicit addressable address; registered after a successful launch |
| until | object | no | — | completion-gate specification (see "The until gate") |

Returns `async_launched`: `agent_id`, `address` (the explicit name or UUID), `description`, `prompt`, `output_file` (the planned report path `<sidechains>/<agent-uuid>.output.md`), `can_read_output_file`, `teammate_search` (`true` for a teammate's background search).

Constraints: a taken name is an error. An ordinary delegate parks and has an absolute lifetime limit of 12 hours. A teammate may call `delegate` only with `subagent_type:"Explore"` and without `until`: the search is a one-shot read-only child, its report arrives to the teammate as a `<task-notification>`, and its address is a local handle for `status`/`stop` (it receives no mail).

### hire

Creates a persistent wakeable teammate: a peer session that processes the briefing, goes to wait, and is woken by a message (`send`). Lives until `stop` or the closing cascade of the lead session.

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"hire"` |
| description | string | yes | — | the teammate's task label |
| prompt | string | yes | — | the briefing — the teammate's first turn |
| subagent_type | string | no | general-purpose | agent type |
| model | string | no | inherited | model override for the teammate's whole life |
| provider | string | no | inherited | provider override for the teammate's whole life |
| effort | string | no | inherited | the teammate's reasoning effort |
| name | string | yes | — | addressable name (mailbox key) |
| team_name | string | no | no team | the team the teammate joins |
| mode | string | no | — | only `"plan"` — enter planning mode |
| isolation | string | no | — | `"worktree"` — the teammate's own temporary git worktree (see "Isolation") |
| seed_history | string | no | — | one-shot `fork_id`; alias `fork_from` |

Returns `teammate_spawned`: `agent_id`, `session_id` (the teammate's session identifier), `name`, `team_name`.

Constraints: the briefing runs in the background; its failure is mailed to the lead (never lost silently). The name cannot start with `team:`, cannot be `orchestrator`, and cannot contain `@`.

### send

Delivers a message to an agent address. The message is queued into the target session's re-entry and read at its next turn boundary. A peer-to-peer operation: a running sub-agent can also send a message (replying to the lead).

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"send"` |
| to | string | yes | — | recipient: an owned agent, `team:<name>`, `orchestrator`; cross-domain via `@<domain>` |
| message | string | yes | — | message body; beyond 30000 characters it is truncated with a marker |

Returns `message_sent`: `to`, `delivered`, `reason` (on refusal), `roster` (known addresses on refusal), `truncated`, `delivered_to` (a list on broadcast), `unsynced_paths` (a warning about the sender's unsynced paths).

Constraints: an unknown or non-live recipient is a soft refusal `delivered:false` with a list of addresses; only the absence of the mail router is an error. Broadcasting to a team excludes the sender itself. Cross-domain delivery does not disclose the sender's file paths.

### stop

Stops an agent by address. A teammate is dissolved: its background searches are cancelled, the current work is interrupted, the session is closed, the name is deregistered, the temporary worktree is removed if it has no changes and kept if it does. A delegate receives a stop request and sends an `aborted` notification. Called by a teammate, `stop` acts only on that teammate's own background searches.

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"stop"` |
| name | string | yes | — | address of the agent to stop |

Returns `stopped`: `name`, `stopped`, `kind` (`"teammate"`/`"delegate"`), `reason` (on refusal), `roster`.

Constraints: an unknown address is a soft refusal with a list of addresses. A qualified foreign address (`name@domain`) is a soft refusal on ownership rights: the lifecycle does not cross domains.

### workflow

Runs, inspects, or stops a declared TOML pipeline. A run lays the pipeline out onto a durable board (one task per step); ready steps run concurrently; the terminal result arrives as a `<task-notification>`.

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"workflow"` |
| action | string | no | `"run"` | `"run"`/`"status"`/`"stop"` |
| name | string | for run | — | stem of the declaration file `<cwd>/.kot/workflows/<name>.toml` |
| definition | string | for run | — | inline TOML declaration text |
| resume | string | for run | — | id of an existing run `wf-<8hex>` |
| run_id | string | for status/stop | — | id of the run to inspect/stop |

For `run`, exactly one of `name`/`definition`/`resume` is required. Returns `workflow_started` (`run_id`, `name`, `list_id`, `steps`, `resumed`), `workflow_status` (`run_id`, `name`, `state`, `steps`, `usage`, `reason`), or `workflow_stopped` (`run_id`, `stopped`, `reason`).

Declaration format (TOML):

```toml
version = 1

[limits]
timeout = 43200000        # ms, default and ceiling 43200000 (12 h)
max_iterations = 100      # default and ceiling 100

[[steps]]
name = "spec"             # required, [A-Za-z0-9_-]+
prompt = "write a specification from the requirements"
agent = "general-purpose" # default general-purpose

[[steps]]
name = "build"
prompt = "implement per the specification"
agent = "general-purpose"
model = "opus"              # alias or canonical id
provider = "anthropic"    # cross-provider for an agent step/team members
depends_on = ["spec"]     # DAG dependencies by step names
inputs = ["spec"]         # subset of depends_on
transactional = true      # worktree transactionality
[steps.until]
check = "npm test"
max_iterations = 50
timeout = 3600000
supervisor = { agent = "arbiter", model = "haiku" }
[steps.on_error]
retry = 2
action = "escalate"       # "stop" (default) | "escalate"

[[steps]]
name = "review"
prompt = "review the result"
depends_on = ["build"]
[steps.team]
[[steps.team.members]]
role = "reviewer"         # required, unique within the step
agent = "arbiter"
model = "haiku"

[[steps]]
name = "approve"
ask = "accept the result?"   # ask gate: question to the owner
depends_on = ["review"]

[[steps]]
name = "deploy"
workflow = "deploy-pipeline"    # nested pipeline by file name
depends_on = ["approve"]
```

Schema rules: `version` is required and equals 1; unknown fields and an unknown version are errors. A step has exactly one executor out of `agent`/`team`/`workflow`/`ask`. A step with an `agent` or `team` executor must carry a non-empty `prompt`; a `workflow` or `ask` step must not carry a `prompt` at all. `model` and `provider` are allowed only on an `agent` step — in a team, each member carries them. A step name is `[A-Za-z0-9_-]+`, duplicates are forbidden. `depends_on` forms an acyclic graph (unknown references, self-dependency, cycles are errors); `inputs` is a subset of `depends_on`. In a team, roles are unique and an empty team is not allowed. `transactional` applies to `agent` and `team` steps (defaults to true for a step with an `until` gate, otherwise false). The `until` gate does not apply to an `ask` step. Pipeline nesting depth is at most 3. `until` values are checked against the run limits (downward only), and the supervisor must be a known agent type. `on_error.retry` is additional attempts (default 0); `on_error.action` is `stop` (run failure, cascading stop) or `escalate` (pause and mail the owner, resumable).

Constraints: the declaration is validated in full before any side effects. The run state (`running`/`paused`/`completed`/`failed`/`aborted`, or `unknown` on a soft miss) lives on the board and in `run.json`; a finished run can be inspected even after a process restart. On `resume`, completed steps are skipped and the rest are restarted with a fresh retry budget. Stopping is cascading — the entire node subtree is cancelled; a paused run is finalized directly.

### list_providers

Lists the providers available for cross-provider sub-agent launch. No parameters.

Returns `providers_listed` with the list: `name`, `is_default` (the current session's provider), `spawnable` (whether the name can be passed in `provider`), `model_count`. The session's own provider comes first.

### list_models

Lists a provider's models (or all providers' models) with their capabilities.

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"list_models"` |
| provider | string | no | all providers | filter by a registered provider name |

Returns `models_listed`: `provider`, `providers` (per provider: `name`, `is_default`, `spawnable`, `models`), `reason`/`known_providers` (on a soft miss from an unknown filter). The model card: `id`, `display_name`, `kind`, `for_chat`, `context_window`, `max_output_tokens`, `family`, `references`, `input_modalities`, `output_modalities`, `reasoning`, `tools`, `streaming`, `structured_outputs`, `preview`, `video` (declared tasks/options), `image` (declared options), `notes`.

Only a model with `for_chat: true` can drive an agent session; a card with `for_chat: false` is a media/embedding row, generated through the Media tool.

### current_model

Reads the calling session's current model state. No parameters.

Returns `current_model`: `provider`, `model`, `effort`, `routing_version`, `capabilities` (context window, max output tokens, input modalities, presence of reasoning), `frozen_head_format_version`, `frozen_head_digest`, `coordinator_generation`, `coordinator_next_seq`, `pending` (ordered pending changes).

`capabilities.references` reports supported sources, formats and remaining limits for this session. Compaction releases capacity for attachments removed from the active context. Pinned messages and the retained tail still count. For a separate tool call, use the target model’s `references` from `list_models`.

Constraints: the operation is available when the session publishes its state; otherwise an error is returned.

### current_session

Reads the calling session's current working directory, persistent context, and mode. No parameters.

Returns `current_session`: `session_id`, `cwd`, `persistent_context`, `planning_mode`, `routing_version`, `frozen_head_digest`, `coordinator_generation`, `coordinator_next_seq`, `pending`.

Constraints: as for `current_model`.

### status

Lists the caller’s teammates and delegates with their lifecycle and live state. Teammates also see active peers on the same named team under the same owner (`kind: peer`). No parameters.

Returns `status` with rows: `name`, `address` (only for an unnamed delegate, while it runs), `kind`, `team`, `agent_id`, `session_id`, `lifecycle`, `live_state` (`running`/`idle`/`closed`, or absent), `model`, `provider`, `pending_mail`, `last_wake_error`.

For teammates, `lifecycle` is `active` or `stopped`. A failed briefing or later turn sets `last_wake_error` without removing the teammate from team broadcasts, the shared Plan or session restoration. The next successful turn clears the error. The sidebar shows `turn error` separately from `running` or `idle`; hover for details.

Constraints: the live state comes from the state probe; for a non-live session the probe fields are absent and model/provider come from the launch record. The state is not invented.

### clean_history

Use `status` to find the exact `name` of a live subordinate or a peer on the same named team under the same owner. Supply `name` and `mode` (`no_images` or `no_tools`, as in [History.clean](History.md#clean)). Self, the lead, broadcasts, ambiguous names and cross-domain addresses are rejected. For your own history, use `History.clean`.

The receipt confirms queueing, not completion. The result arrives separately with the same `request_id`. The target and owner get the archive path; peers get counts without the path. An idle target stays idle. To continue, wait for success and use `send` separately. `resume` belongs to `workflow` only.

```json
{"operation": "clean_history", "name": "reviewer", "mode": "no_tools"}
```

### set_model

Switches a live teammate to the selected provider and model on its next turn. The new model receives the conversation history. KOT replays Grok’s encrypted reasoning only with the same provider, endpoint, credentials and model. Switching providers leaves the original attachments in the history. Prompt cache hits depend on the selected provider.

Aliases are case-insensitive and resolve to Anthropic model IDs. `opus` selects the default Opus tier. To use another Opus version or an OpenRouter model, pass the exact ID from `Agent{list_models}` for that provider, including its namespace. Explicit IDs retain their case.

Parameters:

| parameter | type | required | default | meaning |
|---|---|---|---|---|
| operation | string | yes | — | `"set_model"` |
| name | string | yes | — | the teammate's mail name |
| model | string | yes | — | An explicit model ID or the `sonnet`, `opus` or `haiku` alias |
| provider | string | no | current provider | target provider |

Returns `set_model`: `applied`, `name`, `session_id`, `old_provider`/`old_model`, `new_provider`/`new_model`, `event_id`, `publication_pending`, `metadata_pending`, `delivery_pending`, `reason`/`roster` (on refusal).

Constraints: an unknown name is a soft refusal with a list of addresses. A delegate name or a qualified foreign name is a refusal with an explanation. A miss against the model catalog is an error.

## Behavior and constraints

### Agent types

Built-in definitions: `general-purpose`, `Explore`, `Planner`, `arbiter`. An unknown `subagent_type` is an error with the list of available types, without silent substitution.

- `general-purpose` — full tool set, autonomous execution of multi-step tasks; not one-shot, not read-only.
- `Explore` — a one-shot read-only researcher; tool set `Files`, `Memory`, `Search`, `History`, `Shell`; returns one report.
- `Planner` — a one-shot read-only planner; the same tool set; returns one report.
- `arbiter` — the judge role; tool set `Files`, `Memory`, `Agent`, `Plan`; not one-shot, not read-only; receives a judging briefing at launch.

One-shot types: `Explore` and `Planner`. For `arbiter`, a judging instruction is added to the briefing at launch; other tasks are passed through unchanged.

### Isolation

- `isolation:"worktree"` — a temporary git worktree over the git CLI from the session `cwd` repository's HEAD; directory `<runtime_dir>/worktrees/agent-wt-<id8>` (the runtime directory of the KOT host), branch `agent/<id8>`; this directory becomes the child's working directory. When the child ends (for a teammate — at `stop` or the lead's close), the cleanup is idempotent: a worktree without changes — including one whose branch you have already merged — is removed together with its branch; a worktree with changes is kept and reported in the output (`worktree_path`, `worktree_branch`); a failed removal is reported with its error (`worktree_error`). A kept worktree is removed by you after merging its branch: `git worktree remove <path>`, then `git branch -d <branch>`. A teammate restored after a host restart resumes inside its worktree; a delegate or workflow step interrupted by a host restart leaves its worktree behind (see `git worktree list`, branches `agent/<id8>`).
- `cwd` — an absolute override of the child's working directory; mutually exclusive with `worktree`.

Every child has an isolated session and an isolated virtual files layer. The child's edits are synced to disk before it finishes; your own edits are synced before launching the child if it must see them.

### Mail addressing

The `to` recipient is an owned agent (an explicit name or an unnamed delegate's UUID), `team:<name>` (broadcast to active members except the sender), `orchestrator` (one's own lead), or cross-domain via `@<domain>`. The `team:` prefix and the `orchestrator` address are reserved; a name cannot contain `@`.

### Provider/model/reasoning-effort inheritance and override

- `model`: with no value, the parent's model is inherited. Aliases `sonnet`, `opus` and `haiku` (case-insensitive) resolve to the current canonical id of that Anthropic tier (`claude-<tier>-<version>`). An explicit ID is passed through unless the catalog marks it as unavailable for chat.
- `provider`: with no value, the parent's provider is inherited. On override, the entire child launch runs on this provider; an unregistered name is an error. With a `provider` set, the passed `model` or that provider's default is used; the parent's model does not leak across providers.
- `effort`: an explicit value wins over inheritance; cross-provider children do not inherit the parent's level; `off` disables reasoning where the provider supports it.

### seed_history (fork_from)

A one-shot `fork_id` from `History{fork}` (alias `fork_from`; pass only one). Redemption is checked against the owning session; a miss is an error. A session that itself carries the fork-gate marker cannot fork again. For `hire`, if the failure occurs before the teammate actually starts, the fork is returned — only a teammate that actually started consumes it.

### The until gate (delegate only)

The `until` object runs a "worker → check" loop: after each worker turn the `check` command runs in its working directory; exit code 0 means done; otherwise the failure output is fed into the worker's next turn.

| field | type | required | default | meaning |
|---|---|---|---|---|
| check | string | yes | — | the check command; code 0 = done |
| max_iterations | integer | no | 100 | the worker-iteration ceiling (minimum 1, hard ceiling 100) |
| timeout | integer | no | 43200000 | total loop budget in milliseconds (hard ceiling 43200000 = 12 h) |
| supervisor | string or object | no | — | an agent type name or `{agent, model?, provider?}` |

Two consecutive identical (normalized) gate outputs are a "no progress" escalation. On a passing gate, the supervisor issues a verdict as the first line `VERDICT: accept|continue|escalate` (case-insensitive): `accept` completes, `continue` feeds specifics to the worker, `escalate` fails the loop. A missing verdict or an unknown token is a loud failure, without silent acceptance. Values above the ceilings are an error, without silent truncation.

### Orchestration constraints for children and teammates

- Children and teammates do not orchestrate: arbitrary `spawn`/`delegate`/`hire`/`workflow` are forbidden. Only the orchestrating (main) session can spawn sub-agents.
- A session with a restricted research grant (declared in its first message) can synchronously spawn one-shot read-only `Explore`/`Planner`.
- A teammate can use `Search{mode:"smart"}` and launch read-only background searches with `Agent{delegate, subagent_type:"Explore"}`. It can stop only its own searches. Dissolving the teammate cancels them. Short-lived children receive neither capability.
- `send` is available to a running child as well: it can reply to the lead at any point during the work.
- Teammates in one team share a common `Plan` board.

### Limits and defaults

- The maximum tool result size is 100000 characters.
- The `send` message body is 30000 characters (truncation with a marker).
- The delegate and workflow-run `<task-notification>` summary is 2000 characters.
- The ordinary (parked) delegate's lifetime limit is 12 hours.
- The `until` iteration ceiling is 100; the `until` budget is 43200000 ms (12 h).
- The workflow schema version is 1; pipeline nesting depth is 3.
- The `send` warning names at most 10 unsynced sender paths.

### Error handling

- The child's intermediate tool calls are hidden from the parent: only the final report enters the parent's turn.
- A field of a foreign operation (for example, `name` in `spawn`) is an error, never silently swallowed.
- Soft refusals (`delivered:false`, `stopped:false`, `applied:false`, an unknown `run_id`, an unknown `provider` filter) are returned as an ordinary result with `reason` and a list of addresses/names — the model corrects the recipient and retries.
- Interruption: a synchronous `spawn` links the parent's abort to the child; `delegate` does not link it — the child survives the parent's interruption.

## Examples

Synchronous code researcher:

```json
{"operation": "spawn", "description": "find token validation", "prompt": "Find where JWT is validated in the project and return the path and line number", "subagent_type": "Explore"}
```

Background delegate with a name and a completion gate:

```json
{"operation": "delegate", "description": "fix the build", "prompt": "Fix the compilation errors and get a green build", "name": "builder-1", "until": {"check": "npm run build", "max_iterations": 50}}
```

Hiring a reviewer teammate into a team:

```json
{"operation": "hire", "description": "reviewer", "prompt": "Review the changes against the project rules and send verdicts by mail", "name": "reviewer", "team_name": "alpha"}
```

Messaging a teammate and stopping it:

```json
{"operation": "send", "to": "reviewer", "message": "also check the error handling in the new module"}
```

```json
{"operation": "stop", "name": "reviewer"}
```

Switching a teammate's model and inspecting agents:

```json
{"operation": "set_model", "name": "reviewer", "provider": "anthropic", "model": "sonnet"}
```

```json
{"operation": "status"}
```
