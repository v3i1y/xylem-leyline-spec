# Leyline feature checklist

One list of every Leyline feature a replica needs to reach parity with the reference setup, grouped by area. Each item links back to the spec section that defines it in detail.

## How to use it

- Work through the areas in the build order from [README.md](README.md#minimal-viable-replica). Tick an item (`- [x]`) only when the replica does what the item says, checked by a test or by hand.
- Priorities are per item:
  - **(P0)**: the area does not work without it. A replica with every P0 in the first build stages is usable.
  - **(P1)**: important for daily use.
  - **(P2)**: nice to have.
- Cluster items (pairing, links, relay, cross-hub agents) are P0 only for a multi-host setup. A single-host replica can skip those areas entirely.
- The last section lists features that are planned but not built in the reference either. They are not needed for parity.

Spec files: [01 core](spec/01-architecture-and-sessions.md), [02 agent tools](spec/02-agent-tools-and-orchestration.md), [03 cluster and operations](spec/03-cluster-and-operations.md), [04 clients](spec/04-apps-and-ui.md).

---

## 1. Workspace and protocol

Spec: [01 §1–2, §13](spec/01-architecture-and-sessions.md#2-monorepo-layout).

- [ ] **pnpm monorepo** (P0): packages `protocol`, `hub`, `client`, `ui`, `app`, `phloem` build in dependency order with strict TypeScript ESM, biome and vitest; dependencies pinned to exact versions.
- [ ] **Protocol package** (P0): exports `joinSessionId`/`splitSessionId` (`<agentId>:<nativeId>`, split on the first colon), `SessionState`, `leylineMeta()`, the `_leyline/*` method and notification name tables and payload types, all additive to ACP v1.
- [ ] **Fake ACP agent for tests** (P0): unit tests drive the hub against an in-process fake adapter; real-adapter contract tests run only with `LEYLINE_CONTRACT=1`.

## 2. Hub process and endpoints

Spec: [03 §1](spec/03-cluster-and-operations.md#1-process-layout-and-endpoints) (canonical), [01 §3–4](spec/01-architecture-and-sessions.md#3-the-hub-process).

- [ ] **Home folder layout** (P0): all hub state lives under `LEYLINE_HOME` (default `~/.leyline`); the hub refuses to start when `hub.sock` or `peer.sock` would exceed 103 bytes.
- [ ] **Config loading** (P0): `<home>/config.json` plus `LEYLINE_*` env (env wins) resolve listen address (default `127.0.0.1:7350`), default folder, scratch root, default agent and the merged agent list. Secrets are given only as files.
- [ ] **hub.db** (P0): one SQLite file (WAL, mode 0600) with versioned migrations via `user_version`; reopening an older file upgrades it in one transaction; prefer new tables over changing old ones.
- [ ] **Client listener** (P0): serves `/acp` (WebSocket and Streamable HTTP), `/healthz` `{ok, version, commit}`, pairing routes, `/mcp`, and the static web UI with SPA fallback (`/assets/*` immutable); WebSocket payloads up to 16 MiB.
- [ ] **ACP server on `/acp`** (P0): any ACP v1 client connects and can list, create, load, prompt and cancel sessions of every harness.
- [ ] **Gateway per-connection agent** (P0): each `/acp` connection gets its own ACP agent with `_leyline/*` handlers that validate params and return `-32602` with the expected shape.
- [ ] **Origin allowlist** (P0): `/acp`, `/nodes/*` and pairing reject a present but unlisted `Origin` with 403; requests without Origin pass; on a wildcard bind every interface IP is allowed, recomputed at most every 5 s; extra origins from `LEYLINE_ALLOWED_ORIGINS` / `allowedOrigins`.
- [ ] **Token auth** (P0): with `LEYLINE_AUTH=pair`, `/acp` without a paired token or `LEYLINE_TOKEN` (Bearer or `?token=`) gets 401; constant-time compare; `LEYLINE_AUTH=none` on a non-loopback bind refuses to start.
- [ ] **Admin socket** (P0): `hub.sock` (0600; a named pipe on Windows) answers line-delimited JSON ops `approve, issue, clients, revoke, cluster*, desktop_app, restart`; a stale socket from a crashed hub is replaced.
- [ ] **CLI** (P0): `leyline serve | config | auth --otp | clients | revoke | cluster … | restart | --version`, working against the running hub through the admin socket.
- [ ] **Child env scrubbing** (P0): adapters and agent shells never inherit hub secrets or supervisor markers; PATH is augmented with common install folders.
- [ ] **Structured logging** (P1): one `time LEVEL scope event k=v` line per event, level from `LEYLINE_LOG_LEVEL`, adapter stderr relayed and rate-limited (50 lines per 10 s), secrets never logged.
- [ ] **Self-restart detection** (P1): under launchd (parent pid 1), systemd (`INVOCATION_ID`) or `LEYLINE_RESTART=exit` a restart exits with code 75; under `node --watch` it touches the entry file; otherwise `_leyline/hub/restart` fails with `-32601` saying the hub was started by hand.
- [ ] **Clean shutdown** (P1): SIGINT/SIGTERM close every listener, the cluster and the DB; a second signal or 8 s without finishing exits 1.
- [ ] **Legacy home migration** (P2): with the default home, a home folder from the project's former name is moved to `~/.leyline` once, leaving a symlink.

## 3. Harness adapters and sidecars

Spec: [01 §5](spec/01-architecture-and-sessions.md#5-harnesses-and-adapter-processes), [03 §13](spec/03-cluster-and-operations.md#13-harness-sidecars).

- [ ] **Four built-in agents** (P0): `claude` (claude-agent-acp), `codex` (codex-acp), `opencode` (`opencode acp`), `antigravity` (`agy acp`), each overridable or disabled in config.
- [ ] **Lazy adapter process per agent** (P0): spawned on first use, `initialize` within 90 s with Leyline's client capabilities (no fs/terminal; compaction, form elicitation, terminal output, async tasks, native subagents, OpenCode child updates).
- [ ] **Crash recovery** (P0): an adapter exit marks its live sessions `detached`; they reload on next use; restarts back off up to 30 s.
- [ ] **Default permission mode per agent** (P0): new sessions get the first available of `[defaultMode, ...modeFallbacks]`.
- [ ] **Binary selection** (P1): sessions run the installed Claude/Codex CLI when it is not older than the adapter's bundled one (`auto`), or forced `installed`/`bundled`.
- [ ] **Adapter patches** (P1): Claude resumes keep their transcript's model and large-first-message transcripts keep their folder; Codex accepts hub context via `_meta.leyline.context` and skips its own title generator for Leyline.
- [ ] **Idle adapter restart** (P1): settings, login or upgrade changes restart an adapter only once none of its sessions is busy (give up after 12 h).
- [ ] **Sidecar interface** (P1): per-harness optional capabilities (recency, models, context usage, fork, rewind, rename, one-writer detection, accounts and limits, background tasks and activity, steering) that never throw and fall back to plain ACP.
- [ ] **Per-harness sidecar sources** (P1): Claude via the Agent SDK readers, Codex via its state SQLite (read-only), OpenCode via its local HTTP API, Antigravity via its config files only.
- [ ] **Antigravity integration** (P2): unmodified `agy acp`, hub bypass mode, steering by concurrent prompt, system-prompt append via its own `_meta` key, never reads its credentials.
- [ ] **OpenCode hub modes** (P2): the hub replaces OpenCode's mode option with plan/default/acceptEdits/bypassPermissions applied as OpenCode permission rules.

## 4. Sessions

Spec: [01 §6](spec/01-architecture-and-sessions.md#6-sessions).

- [ ] **Merged session list** (P0): `session/list` returns every harness's sessions (including ones started in their own CLIs and apps), de-duplicated, newest first by true activity, with `_meta.leyline` state, pin, archive, unread, lineage and flags.
- [ ] **Projectless sessions** (P0): `session/new` without a folder creates a fresh scratch folder.
- [ ] **Fan-out to many clients** (P0): several windows and browsers watch and drive one session; every update reaches every subscriber.
- [ ] **Replay buffer** (P0): a late client gets the session's updates since it went live (coalesced text chunks, 16 MiB cap, absolute positions); `_leyline/session/open` returns the latest page and subscribes atomically; `session/history` pages back.
- [ ] **Prompt queue** (P0): one turn at a time per session; extra prompts queue and run in order; cancel drops the queue.
- [ ] **User message broadcast** (P0): when a turn starts, its user message is shown in every other window and kept for late joiners.
- [ ] **Session state notifications** (P0): `_leyline/session_state` reports cold/live/running/needs_permission/in_use_elsewhere/detached/error changes to watchers.
- [ ] **Leyline MCP injection** (P0): every new, loaded or resumed session gets an HTTP MCP server `leyline` at the hub's `/mcp` with a per-session bearer token (per folder for OpenCode), replacing any client-sent entry.
- [ ] **Context notes at send time** (P0): every prompt carries the session note (own id, hub, `leyline://` link) plus priming, Orchestrate, Swarm and request-id notes when they apply, in `_meta.leyline.context` for Codex or as hidden `<leyline-note>` blocks otherwise; Orchestrate and Swarm notes never go to delegated prompts; client-supplied `_meta.leyline` never reaches the adapter.
- [ ] **Steering** (P1): a message sent mid-turn joins the running turn (`_session/steering`, the OpenCode sidecar, or an Antigravity concurrent prompt) and returns `steered: true`.
- [ ] **Mailbox wakes** (P1): background-work reports, task results and nudges are batched (1.5 s) into one `<leyline-notification>` prompt, steered into a running turn when possible; failed deliveries are reported back to the sender.
- [ ] **Held and self turns** (P1): turns the adapter holds open for background work are released after 30 s of quiet (5 min with an unanswered steer); harness-started turns show as running and end after 120 s of quiet.
- [ ] **Background tasks** (P1): background shells/monitors and left-running tool calls are listed per session with Stop; sessions are woken when they finish.
- [ ] **Native subagents as child sessions** (P1): Claude/Codex/OpenCode subagents appear as read-only child sessions under their parent.
- [ ] **One writer per Claude session** (P1): a Claude session open in another process is shown read-only (`in_use_elsewhere`) and becomes writable when that process exits; Codex "in use" refusals offer a fork.
- [ ] **Settings survive reloads** (P1): model, effort, Fast mode and every other picked option are stored in `hub.db` and re-applied after each load (model first); an unavailable pick is kept and a fallback used for now.
- [ ] **Load-touch correction** (P1): merely opening an old session does not move it to the top of the list, across hub restarts.
- [ ] **Prompt link expansion** (P1): `irminsul://`, `leyline://session/`, `leyline://agent/` and request links in a prompt reach the harness as text notes naming the tool that reads them, while the transcript keeps the link.
- [ ] **Session not found** (P2): loading an unknown id returns "session not found on this hub" (code `-32002`), not the adapter's validation error.
- [ ] **Slash-command holds** (P2): a local slash command's output shows once as a panel instead of entering history.
- [ ] **Backlog storage** (P2): per-session parked messages on the hub; a sent item leaves the backlog when its turn starts and cannot be sent twice.

## 5. Session metadata

Spec: [01 §7](spec/01-architecture-and-sessions.md#7-session-metadata-the-hub-keeps).

- [ ] **Custom titles** (P0): `_leyline/session/rename` sets a title every client sees, winning over the harness's own.
- [ ] **Pins** (P0): pinned sessions sort by a movable key, shared by all clients.
- [ ] **Unread marks** (P1): a turn ending while no client focuses the session marks it unread; focusing clears it.
- [ ] **Archive** (P1): archived sessions leave Recent, appear under Archived (even when the harness stops listing them), and unarchive on open; Codex threads are archived natively too.
- [ ] **Automatic titles** (P1): after the 1st and 4th user turns a small model names top-level sessions nobody renamed by hand (3–7 words); on-demand regenerate; `LEYLINE_AUTO_TITLE=0` turns it off.
- [ ] **Lineage** (P1): delegated, workflow and native-subagent sessions record parent, task and run id.
- [ ] **Fork** (P1): branch a session before a chosen user message (by message id, or text and position).
- [ ] **Rewind** (P1): take a session back before a message, in place where supported, else a fork that inherits title, pin and threads and hides the original.
- [ ] **Context priming** (P1): the Irminsul README (from the harness's registered vault server) is put before a session's first prompt and again after every compaction; a fallback note asks the agent to fetch it.
- [ ] **Context usage on open** (P1): an opened session shows its last context use against its remembered window size before the next turn.
- [ ] **Auto-compaction** (P1): idle sessions above 100k tokens are compacted before the prompt cache expires (Claude 55 min, Codex 25 min, OpenCode off), configurable per agent cluster-wide; skipped during a restart drain.
- [ ] **New-session defaults** (P1): the home composer offers each agent's models, effort and commands before a session exists and remembers the user's picks.
- [ ] **Side threads** (P2): fork from a quoted passage; resolve with an optional summary sent back to the main session.
- [ ] **Incognito mode** (P2): per-session flag that swaps the README for hub-stored incognito instructions (≤20,000 chars); forks inherit it.
- [ ] **Model lists and pins** (P2): per-agent enabled models with aliases and filter, and pinned models, shared cluster-wide through gossip (newest edit wins).
- [ ] **Complexity levels** (P2): Low/Medium/High/Max map to harness + model + effort; each hub falls back to the nearest runnable level.
- [ ] **Session images** (P2): the hub returns an image only if an agent message in that session links it, never fetching URLs or network shares, ≤10 MiB.
- [ ] **File upload into a session folder** (P2): `_leyline/files/upload` saves to `attachments/` for remote clients.

## 6. Permissions

Spec: [01 §8](spec/01-architecture-and-sessions.md#8-permissions), [02 §2](spec/02-agent-tools-and-orchestration.md#2-permission-model-shared-by-all-tools).

- [ ] **Permission fan-out** (P0): with policy `ask`, a request goes to every watching client; the first answer wins and the others are withdrawn; unwatched clients can list and answer.
- [ ] **Forms** (P0): Claude AskUserQuestion and Codex request_user_input appear as forms answered by the first client; forms are never auto-answered or reviewed.
- [ ] **Mode ranks** (P0): harness modes map to ranks 0–3; an unknown mode counts as rank 0 for the caller and rank 3 for a target.
- [ ] **Permission ceiling** (P0): delegated tasks, sessions started by `send_message`, forks, workflow agents and `configure_session` modes never exceed the caller's rank (fail closed).
- [ ] **No acting upward** (P0): send, steer, interrupt, configure, archive, rename and pin are refused against a session with broader permissions, or against a harness-native subagent.
- [ ] **Allow policy and hub bypass** (P1): policy `allow` or hub bypass answers requests with the first allow option.
- [ ] **Workflow launch without approval** (P1): workflows start in any session mode; a harness permission request for exactly the `leyline` `run_workflow` tool gets a one-time `allow_once` that is never persisted.
- [ ] **Prompts surface to ancestors** (P1): a child's permission request shows on clients watching any ancestor.
- [ ] **Permission review** (P1): in automatic modes, harness permission requests go to a persistent per-session reviewer session that must answer `DECISION: APPROVE|DENY - why` within 5 minutes; any failure denies; approvals FYI the user's inbox; denials are explained to the asking agent.
- [ ] **Reviewer choice** (P2): a cluster-wide setting picks the reviewer's harness, model and effort, with fallback to the asking session's harness.

## 7. Harness settings and operations

Spec: [01 §9–10](spec/01-architecture-and-sessions.md#9-harness-settings-across-hosts-harness-config).

- [ ] **Structured harness settings** (P1): import each harness's instructions, MCP servers, default model, title, permission, behaviour and provider settings into a per-hub copy that renders byte-identically when unedited.
- [ ] **Cluster distribution** (P1): items scoped `cluster` apply to selected hubs after a per-file diff review; files backed up (last 20), written atomically, rolled back on failure; unsafe edits refused.
- [ ] **Outside-edit detection** (P1): changes made in the files are absorbed; conflicting edits block apply until re-import.
- [ ] **Harness status table** (P1): installed, bundled, running and latest versions plus login state per harness per hub.
- [ ] **Raw file editor** (P2): per-hub text editing of each harness file with parse check and revision check.
- [ ] **Upgrades** (P2): one-click upgrade via each install's own updater (npm with explicit prefix), `sudo -n` or a "needs sudo" message; adapter restarts when idle.
- [ ] **Remote logins** (P2): device-code and pseudo-terminal login flows for each harness from the app, with secrets masked in output.

## 8. Agent MCP server

Spec: [02 §1, §11](spec/02-agent-tools-and-orchestration.md#1-transport-and-authentication).

- [ ] **`/mcp` endpoint** (P0): `POST /mcp` answers MCP JSON-RPC with JSON responses (`initialize`, `ping`, `tools/list`, `tools/call`); batches work, notifications get 202, non-POST gets 405, bodies are capped at 1 MB.
- [ ] **Per-session bearer tokens** (P0): a token minted before the session id exists makes tool calls wait up to 30 s for the bind; `initialize` and `tools/list` never wait; an unknown token returns 401.
- [ ] **Errors as tool results** (P0): a throwing tool returns `isError: true` with a readable, corrective message, never a protocol error.
- [ ] **50 s call budget** (P0): every blocking tool returns within 50 s; unfinished work returns `pending`, and the outcome arrives later as a new message in the caller's session.
- [ ] **Cancellation** (P1): `notifications/cancelled` aborts the matching in-flight call, scoped per client; abandoning a wait never stops the target work.
- [ ] **Server instructions** (P1): `initialize.instructions` explains the asynchronous model (no waiting, results as messages, `request_user`, worksheets, `request_secret`, backlog, `node`, `leyline://` links); persistent agents get extra paragraphs.
- [ ] **Persistent-agent tool surface** (P2): `tools/list` adds `request_restart`, `agent_history` and `chat_send` for a persistent agent's sessions, and the inbox/subscription/event tools when the event bus is on.
- [ ] **Folder-scoped tokens** (P2): harnesses that share one MCP connection per folder get one token per (agent, folder), and the caller is resolved per request.

## 9. Delegation

Spec: [02 §3](spec/02-agent-tools-and-orchestration.md#3-delegation-tools).

- [ ] **`list_agents`** (P0): returns harnesses with model and effort values, persistent agents, and in a cluster `other_hubs` and each hub's build commit.
- [ ] **`delegate_task`** (P0): starts a child session on any harness, model or effort; returns a `task_id` at once (optionally waiting up to 50 s); the parent gets a completion note with the result, cut at 6000 chars.
- [ ] **`task_wait` / `task_status` / `task_cancel`** (P0): parent-only; reports have status running, completed, failed, cancelled or unknown.
- [ ] **Delegation limits** (P1): at most 4 running children per parent (children still starting count) and a delegation depth of at most 2.

## 10. Messaging and session control

Spec: [02 §4](spec/02-agent-tools-and-orchestration.md#4-messaging-and-session-control-tools).

- [ ] **`send_message` routing** (P0): a session id starts or queues a turn (never the caller's own session or a persistent agent's earlier session); `@handle` goes to a persistent agent's inbox, queued if its hub is down; `@user` goes to the user's inbox; with no recipient, `agent` starts a new visible session; aliases (`to`, `message`) work and conflicting aliases are refused.
- [ ] **`list_sessions` / `read_session`** (P0): list sessions or read recent user and agent text.
- [ ] **`search_sessions`** (P1): all words or quoted phrases must match across titles, folders and the messages of the N most recent sessions, within a 10 s budget; incomplete coverage is flagged `partial`.
- [ ] **`wait_for_session`** (P1): waits for the target's turn to end; returns early on `needs_input`, `pending` after 50 s and `running` at the timeout; includes the last agent message.
- [ ] **`steer_session`** (P1): joins the running turn, or falls back to an ordinary prompt; the result says which happened.
- [ ] **`interrupt_session`** (P1): stops the turn and drops queued messages.
- [ ] **`fork_session`** (P1): copies a session (optionally ending before a given user message) into an idle, independent session, capped to the caller's ceiling.
- [ ] **`configure_session`** (P1): sets model, effort or mode from the offered values; mode is capped at the caller's ceiling.
- [ ] **`rename_session` / `archive_session` / `pin_session`** (P2): shared sidebar state; a working session cannot be archived.

## 11. Workflows

Spec: [02 §6](spec/02-agent-tools-and-orchestration.md#6-workflows).

- [ ] **`run_workflow`** (P0): accepts an inline script, a saved name or `resume_run_id`; returns `run_id` at once, and the result arrives as one completion note (result cut at 8000 chars).
- [ ] **Script parsing** (P0): the leading `export const meta` must be a pure literal with name and description; the body is async and must return JSON; scripts up to 512 KB.
- [ ] **Sandboxed script host** (P0): a forked process with a 256 MB heap and a `vm` context holding only the API globals (no eval, require, timers, files or network); 30 s first slice; killed after 60 s without a pong.
- [ ] **Determinism shim** (P0): `Math.random`, `Date.now`, `Date()` and argument-less `new Date()` throw with a hint to use `args`.
- [ ] **`agent()`** (P0): runs one worker session with `agent`, `model`, `effort`, `schema`, `cwd`, `node`, `label` and `phase`; resolves to the final text or the submitted value, or `null` on failure.
- [ ] **`parallel` / `pipeline` / `phase` / `log`** (P0): a failure becomes `null`, a pipeline has no barrier between items, calls are capped at 4096 items.
- [ ] **Worker framing** (P0): the user request is quoted as context; the computed task is indented and marked as carrying no user authority; workers are told to work unattended.
- [ ] **`submit_result` and schema check** (P0): one validated submission per worker; mismatches go back as path-level problems; a worker is nudged twice after settling for 15 s, then fails.
- [ ] **Journal and replay cache** (P0): `journal.jsonl` keyed by `sha256(prompt + key options) + occurrence`, independent of arrival order; a resume returns cached results for unchanged calls.
- [ ] **Resume** (P0): owner-only, fails closed; reuses the saved `script.js` and `args.json`.
- [ ] **Hub-wide concurrency** (P1): 8 agent slots, at most 500 agents per run; a step reserves its helper slots together with itself.
- [ ] **`step()` / `step.try()`** (P1): unique names, JSON `inputs` included in the prompt and the key, `accept` predicates re-checked on cached results; a failed required step fails the run even inside `parallel` or a catch; unawaited required steps fail the run.
- [ ] **Execution pools** (P1): a named `pool` serializes steps in FIFO order on the execution hub, across coordinators.
- [ ] **Request brief** (P1): every client-sent prompt is remembered by message id (last 16, 4000 chars each); Orchestrate and Swarm prompts are told their `request_id`; an unknown `request_id` is refused; the run saves its brief to `request.txt` and a resume keeps it.
- [ ] **Saved and built-in workflows** (P1): project `.leyline/workflows/*.js` before user `workflow-scripts/*.js` before the built-ins `swarm-research`, `swarm-compare` and `swarm-verify`.
- [ ] **`workflow_status` / `workflow_stop` / `list_workflows`** (P1): per-agent rows (state, session, step, pool, `waiting_for`); only the owner can stop a run.
- [ ] **Workers cannot start workflows** (P1): `run_workflow` is refused in workflow-agent sessions, local or remote.
- [ ] **Orchestrate toggle** (P1): a per-session flag; when on, each user prompt gets a note telling the agent to plan substantive work as workflows.
- [ ] **Workflow card UI** (P2): phases, agent rows that open their sessions, and Stop for the run (`wf_<id>`) or for one agent (`wf_<id>#<index>`, whose `agent()` then returns `null` while the script carries on).

## 12. Swarm

Spec: [02 §6.7](spec/02-agent-tools-and-orchestration.md#67-swarm-mode-and-the-board).

- [ ] **Swarm toggle and teams** (P1): a per-session flag; delegated children and workflow workers join the lead's team, and their prompts mention the board.
- [ ] **`swarm_board`** (P1): read (pages of 50), claim or release an exact scope (owner-only release), finding, blocker (wakes the lead) and fix (wakes one member); wakes go through `send_message`; the board lives on the lead's hub.
- [ ] **Step helpers** (P2): `helpers: 1–4` lets a step's worker delegate within a budget; every helper must complete, and `submit_result` is refused while helpers are still running.

## 13. Scheduled tasks

Spec: [02 §7](spec/02-agent-tools-and-orchestration.md#7-scheduled-tasks).

- [ ] **`scheduled_task_create/list/update/cancel`** (P0): cron (5 fields or `@nickname`, IANA timezone) or `every` (1 min to 366 days); firings arrive as `<leyline-scheduled-task>` turns.
- [ ] **Mandatory end for sessions** (P0): a session's task needs `ends_at` (a future ISO time); past it, the task is marked ended and stops.
- [ ] **Script gate** (P1): a shell script runs before each firing; exit 0 fires with stdout (≤16 KB) attached, any other exit skips, a timeout is an error; timeout default 60 s, max 600 s.
- [ ] **Missed-firing coalescing** (P1): firings missed while the hub was down fold into one run with a `missed` count (capped at 1000+).
- [ ] **User-owned tasks are read-only to agents** (P1): agents can list but not change, pause or cancel tasks created in the app.
- [ ] **Task limits** (P2): at most 50 tasks per owner; name ≤200 chars, prompt ≤32 KB, script ≤16 KB; Windows hosts run the script with Git Bash, else `cmd.exe`.
- [ ] **Persistent-agent firings** (P2): they go to the agent's inbox as `schedule.fired`; legacy `schedule_*` tool names still work.

## 14. Asking the human

Spec: [02 §8](spec/02-agent-tools-and-orchestration.md#8-asking-the-human).

- [ ] **`request_user`** (P0): a title plus exactly one of 2–8 choices or a free-text input; returns `open` at once; the answer arrives later as a `<leyline-request-answer>` turn or an inbox entry.
- [ ] **Request lifecycle** (P0): open → answered, declined (with reason), withdrawn, or dismissed (nothing sent); delivery is tracked and retried; `request_list` is authoritative.
- [ ] **`request_secret`** (P0): a masked card; the value is written to a 0600 file (default under the Leyline home, per session) and only the path is returned; it never enters a transcript, log or tool result.
- [ ] **Secret destinations** (P1): `save_to` (parent must exist, regular file only, system directories refused, re-checked at save time) and `env_var` (dotenv line upsert).
- [ ] **Secret timeouts and pending** (P1): default 10 min (10 s to 1 h); `pending` with a `request_id` after 50 s; `request_withdraw` cancels the card; phones may decline but never submit a value.
- [ ] **Worksheets** (P1): `worksheet_create/update/read/list/close` with sections and single, multi or text items, recommendations with reasoning, and image options; answers autosave, the sheet can be re-submitted, and the result arrives as a `<leyline-worksheet>` turn.

## 15. Backlog and pins

Spec: [02 §5, §9](spec/02-agent-tools-and-orchestration.md#9-backlog-tools).

- [ ] **`backlog_list`** (P1): the session's own parked prompts; text previewed at 2000 chars, pages capped at 30,000 chars; listing marks nothing read.
- [ ] **`backlog_pull`** (P1): pulls the oldest unread item, an item by id, or all unread items; items are marked read only when returned whole; long items come in parts guarded by `updated_at`; queued items are skipped.
- [ ] **`pin` / `unpin` / `list_pins`** (P2): files, folders or URLs (any app scheme; unsafe schemes refused) on the session's Pinned panel, at most 100 per session (a new pin on a full list drops the bottom one); labels cut at 80 chars.

## 16. Deep links

Spec: [02 §12](spec/02-agent-tools-and-orchestration.md#12-leyline-deep-links).

- [ ] **`leyline://` scheme** (P1): `session/<id>`, `agent/<handle>`, `request/<id>` and `worksheet/<id>`, each with an optional `?hub=`.
- [ ] **Link parser and encoder** (P1): session ids keep their `:`; unknown kinds or empty ids are rejected; without `hub` the app searches every connected hub.

## 17. Persistent agents

Spec: [01 §11](spec/01-architecture-and-sessions.md#11-persistent-agents-persistent-agents).

- [ ] **Agent records and chain** (P1): agents with id, handle, workspace, state and a session chain; a partial unique index guarantees one active session.
- [ ] **Workspace scaffolding** (P1): CHARTER.md and NOTES.md created once; AGENTS.md/CLAUDE.md regenerated per session start (only if Leyline-marked); OpenCode idle-unload disabled in the workspace.
- [ ] **Restart with handoff** (P1): the old session writes a handoff (≤10 min); the new one starts from a bootstrap naming charter, handoff and prior sessions; a failure leaves the old one active.
- [ ] **Pause, resume, archive, unarchive, delete** (P1): lifecycle per spec; delete never removes the workspace folder.
- [ ] **Agent-requested restart** (P2): `request_restart` switches harness, model or effort after the current turn.
- [ ] **Agent sessions in the list** (P2): a persistent agent's sessions are listed under the agent with `_meta.leyline.persistentAgent`, never auto-titled; earlier sessions refuse prompts.
- [ ] **Work-log rule** (P2): agent sessions get a system-prompt append to end each turn with one log line.
- [ ] **Agent chat** (P2): message-app chat per agent stored on the home hub (text ≤16,000 chars, ≤10 attachments / 10 MB, attachment bytes readable via `_leyline/agents/chat/attachment`); user messages arrive as `<leyline-chat>` prompts; the agent replies only via `chat_send`; attachments are copied into the workspace.
- [ ] **Avatars and pins** (P2): image avatars (≤256 KB, magic bytes checked) and sidebar pins for agents.

## 18. Events and inboxes

Spec: [01 §12](spec/01-architecture-and-sessions.md#12-agents-events-on-the-home-hub-events), [04 §13](spec/04-apps-and-ui.md#13-phloem-event-ingress-and-its-ui), [03 §14](spec/03-cluster-and-operations.md#14-phloem-container-dockerfile).

- [ ] **Agent inbox** (P1): per-agent entries new → read → acked (done/ignored/deferred) with notes; agent tools `inbox_list`, `inbox_read`, `inbox_ack`.
- [ ] **Direct messages** (P1): `send_message` to `@handle` lands in that agent's inbox on its home hub, with an outbox retrying 5 s → 10 min until delivered once.
- [ ] **User inbox** (P1): `send_message` to `@user` is stored on the sender's hub; clients merge all hubs' inboxes with read marks.
- [ ] **Nudges** (P1): wake the agent's session with counts only, at most every 10 min (urgent skips), never while the last nudge is unread (lost after 3 h), reminders after 24 h, quiet hours, and failure backoff tied to usage-limit resets (else ≥5 min doubling to 1 h).
- [ ] **Stream consumer** (P2): a durable JetStream consumer per hub with one-transaction filter + inbox + cursor commits before ack; redeliveries are no-ops; gaps recorded.
- [ ] **Subscriptions** (P2): agent-written `subscription.js` with a type prefilter, run in a QuickJS sandbox (50 ms, 16 MB, fail open); test over past events, apply, replay, catch-up on unarchive.
- [ ] **Publish through ingress** (P2): `publish_event` and the hub's own `leyline.*` events go through the ingress service with the hub's token; agents never hold tokens.
- [ ] **Event bus views** (P2): `_leyline/bus/*` serves inboxes, subscriptions, schedules, event log, stream status and ingress types/hooks to the app.
- [ ] **Ingress service** (P2): authenticates publishers (hashed admin, per-hub and human tokens), validates events against a versioned JSON Schema registry, deduplicates by event id for the retention period, receives webhooks (bearer or HMAC, optional sandboxed transform) and polls a mailbox read-only into `email.received` events.
- [ ] **Ingress container image** (P2): a two-stage Node 24 image running as an unprivileged uid with a `/data` volume and a `/healthz` healthcheck.

## 19. Pairing

Spec: [03 §2](spec/03-cluster-and-operations.md#2-pairing).

- [ ] **Pair start and status** (P0): `POST /pair/start {name}` returns `{pairingId, code (4 digits), expiresAt (5 min), nodeId}`; `GET /pair/status?id=` returns the token exactly once after approval.
- [ ] **Host approval** (P0): `leyline auth --otp <code>` approves; tokens are stored only as SHA-256 hashes in `clients`.
- [ ] **Revocation closes connections** (P0): `leyline revoke <id>` deletes the client and immediately closes its open HTTP, WebSocket and relayed connections.
- [ ] **Pending limits** (P1): at most 8 pending requests and 2 per source; a new request evicts the oldest unapproved one.
- [ ] **In-app approval** (P1): `_leyline/pair/pending` lists requests without codes; `_leyline/pair/approve {code}` works from any paired client, also through the relay.
- [ ] **Approval rate limits** (P1): 5 wrong codes per connection per minute or 20 per hub per minute start a 60 s cool-down (`rate_limited` with `retryAfterMs`).
- [ ] **Local desktop app pairing** (P1): the desktop app on the same host gets a token through admin `issue`, with no code.

## 20. Cluster links and gossip

Spec: [03 §3](spec/03-cluster-and-operations.md#3-cluster-links-and-gossip).

- [ ] **Node identity** (P0): a random UUID `nodeId` is created on first start and persisted in `hub.db`.
- [ ] **Peer socket** (P0): `peer.sock` (0600) serves the same endpoints plus `/cluster/*` without a token; `/cluster/*` is 404 on the client listener.
- [ ] **Link via `ssh -L`** (P0): `leyline cluster join <target>` probes `$HOME` and the peer endpoint, forwards a local socket to the remote `peer.sock` with BatchMode and keepalive options, and checks `/cluster/info` (nodeId and peer protocol).
- [ ] **One-way trust** (P0): links never use `-R`; the target hub has no way to start requests toward the linking hub.
- [ ] **Link states and backoff** (P0): `connected/connecting/down/blocked/no_hub/incompatible/mismatch`; `down` backs off from 5 s to 5 min, `no_hub`/`incompatible` retry every 10 min, `blocked`/`mismatch` wait for a user retry.
- [ ] **SSH failure classification** (P0): auth refusals and host-key changes (from ssh's stderr) give `blocked` with the stderr line as the reason; everything else is transient; across several names `no_hub` beats `blocked`, which beats `down`, which beats `mismatch`.
- [ ] **Gossip exchange** (P0): `POST /cluster/gossip` swaps whole records every 30 s, on connect and on own-record change; the higher `(startedAt, heartbeat)` wins; two failures in a row restart the link.
- [ ] **Host-key policy** (P1): `StrictHostKeyChecking=accept-new` with Leyline's own `known_hosts` first; the user's `known_hosts` is never written; every ssh run uses `ConnectTimeout=10` and bypasses the user's ControlMaster.
- [ ] **Auto-linking learned nodes** (P1): a hub tries one link to every node it learns through gossip and publishes the outcome in its own record.
- [ ] **Forget and expiry** (P1): records stale for 7 days drop; `cluster forget` leaves a tombstone so stale copies do not come back.
- [ ] **SSH targets** (P1): default advertised targets are FQDN, host name, mDNS name and short name; `LEYLINE_SSH_TARGETS` overrides; `cluster target` pins a per-host alias; unsafe targets (leading `-`, whitespace) are dropped.
- [ ] **User retry** (P1): `leyline cluster retry [node]` and `_leyline/cluster/retry` re-attempt stopped links.
- [ ] **Cluster info and notification** (P1): `_leyline/cluster` returns `{self, nodes, routes}`, and `_leyline/cluster_changed` fires on change.
- [ ] **Windows peer endpoint** (P1): a Windows hub serves peers on a loopback port with a per-start token in `peer.port` (requests without `X-Leyline-Peer-Token` get 403); probes fall back to `cmd` when `sh` is missing; a Windows linking hub forwards to a loopback port.
- [ ] **Shared settings via gossip** (P2): cluster-wide settings such as per-agent model pins travel in `shared`; the newest edit wins.

## 21. Relay

Spec: [03 §4](spec/03-cluster-and-operations.md#4-relay-clients-reaching-other-hubs).

- [ ] **Path relay** (P0): `/nodes/<nodeId|name>/acp` and `/nodes/<id>/<path>` pipe bytes to the node over the link without parsing ACP.
- [ ] **Relay restrictions** (P0): `/cluster/*`, `/pair/*`, `/auth` and `/mcp` are never relayed; a request carrying `Leyline-Via` only gets `/acp` and `/healthz`, and only on the peer socket.
- [ ] **Header hygiene** (P0): `Origin`, `Authorization`, cookies, hop-by-hop headers and the `token` query are stripped; `Leyline-Via` and `Leyline-Client` are set.
- [ ] **Multi-hop routes** (P1): BFS over connected links (own plus gossiped) within each hub's `relayHops` and `LEYLINE_RELAY_MAX_HOPS` (default 3, max 8); loops are refused; a dead route gives 502.
- [ ] **Link drop closes relays** (P1): relayed sockets close at every hub on the path when a link goes down.
- [ ] **App via one entry hub** (P1): the app lists and drives every reachable node through its entry hub, and the hosts menu shows "via A → B" and the down reasons.

## 22. Agents across hubs

Spec: [03 §5](spec/03-cluster-and-operations.md#5-agents-across-hubs-peer-api).

- [ ] **Peer API** (P0): `/cluster/peer/<op>` serves agents, sessions, has_session, read, delegate, task, cancel, message, turn, session_tool, agent/agent_ack/agent_result, persistent_agents, event_*, swarm_board, config_preview/apply, model_pins, auto_compact, incognito_instructions and forward.
- [ ] **`node` parameter on tools** (P0): every session tool (`list_agents`, `list_sessions`, `read_session`, `delegate_task`, `send_message`, steer, interrupt, fork, configure …) accepts `node` and is forwarded with the caller's ceiling; `list_*` tools report `other_hubs`.
- [ ] **Remote delegation with wake-up** (P0): a child on hub B gets task id `<id>@<B>`, the caller's ceiling and depth; hub A long-polls (25 s, retrying every 15 s while the link is down) and wakes the parent with the result.
- [ ] **Session lookup fan-out** (P1): a session tool without `node` finds the owning linked hub through `has_session` (10 s), or fails with `-32002 session_not_found` naming the hubs it asked.
- [ ] **Persistent delegation links** (P1): `kv.remote_delegations` survives a restart of the caller hub, and polling resumes.
- [ ] **Peer forward** (P1): `/cluster/peer/forward` relays any peer op along the route with a per-hop 2 s timeout margin (cap 2,100 s).
- [ ] **Remote workflow agents with exactly-once receipts** (P1): `agent({node})` runs on another hub with journaled attempt tokens; the peer binds each token to one session and persists its result; an acknowledgement leaves a tombstone; stopping the run cancels it there.
- [ ] **Multi-hub settings apply** (P2): `config/preview` and `config/apply` with `nodes[]` change harness settings on several hubs at once.

## 23. Restart, drain and resume

Spec: [03 §6](spec/03-cluster-and-operations.md#6-restart-with-drain-and-resume), [02 §6.6](spec/02-agent-tools-and-orchestration.md#66-replay-cache-journal-and-resume).

- [ ] **Drain on restart** (P0): `leyline restart` and `_leyline/hub/restart` send each session at work a `phase="draining"` note once, then restart when none has been busy for two 1 s checks, or at the deadline (default 10 min, `--timeout`).
- [ ] **Restart state hand-off** (P0): the hub writes `restart-state.json` `{version, at, mode, sessions, tasks, workflows}`; the next hub reads it once, renames it, and ignores it when older than 6 h.
- [ ] **Resume** (P0): workflow runs resume from their journal with in-flight local workers reattached to their existing sessions; running `delegate_task` children are told to carry on and still report to their parent; other sessions get a `phase="resumed"` note listing what the hub already resumed.
- [ ] **Hard mode** (P1): `--now`, any plain shutdown (SIGTERM, `kickstart -k`, `systemctl restart`) or a drain that times out with sessions still busy saves `mode: hard`, and the resume notes say the turn was cut off.
- [ ] **Drain side effects** (P1): no new workflow agents start, scheduled tasks pause, idle compaction is skipped, and a subagent's drain checkpoint is not taken as its result.

## 24. Host guards

Spec: [03 §7–8](spec/03-cluster-and-operations.md#8-memory-and-disk-pressure-guards).

- [ ] **Memory pressure watch** (P1): a 15 s probe per OS (macOS sysctl + swap, Linux PSI + MemAvailable, others free %) opens incidents that close after 2 min of normal readings.
- [ ] **Disk pressure watch** (P1): a 60 s statfs probe of home, temp and system volumes; warn at <100 GiB or <10%, critical at <30 GiB or <3%; recovery after 5 min.
- [ ] **One alert per active top-level session per incident** (P1): the alert goes through the mailbox (steered or prompted) and is withdrawn when the incident recovers.
- [ ] **Watch toggles** (P2): `LEYLINE_MEMORY_WATCH` / `LEYLINE_DISK_WATCH` (`off`) or `memoryWatch` / `diskWatch: false`.
- [ ] **Keep-awake lease** (P2): on macOS the hub atomically writes `keep-awake.json` every 20 s, with `until` = now + 80 s while sessions are at work and 0 when idle or on shutdown.
- [ ] **Keep-awake root daemon** (P2): a LaunchDaemon sets `pmset disablesleep` from the lease and the battery level (default floor 30%), sleeps the Mac at once when the lid is closed on battery, and turns it off when the daemon stops.

## 25. Push notifications (hub side)

Spec: [03 §9](spec/03-cluster-and-operations.md#9-push-notifications).

- [ ] **Push relay client** (P1): when `notify.url` / `LEYLINE_NOTIFY_URL` is set, the hub pushes messages, requests, permission prompts and forms with the documented category, thread, collapse id, level, title (≤80 chars) and body (≤200 chars); the token file is re-read after a 401.
- [ ] **Owner-only push and dismiss** (P1): only the owning hub pushes; handling an item anywhere dismisses it by collapse id (waiting for an in-flight push); the last 2000 dismissed ids are remembered.
- [ ] **Non-blocking push** (P1): 5 s timeout, failures only logged, never affecting the triggering turn.
- [ ] **Device registration** (P1): `_leyline/push/status|register|devices|unregister` is proxied to the relay's device registry.
- [ ] **Answer from notification** (P1): `_leyline/permissions/list|answer` and `_leyline/forms/list|answer` settle prompts (first answer wins) and validate form content against `requestedSchema`.
- [ ] **Secret forms stay on desktop** (P1): secret forms cannot be accepted through `forms/answer`, and agents cannot set `_meta.leyline.secret` themselves.
- [ ] **Private HTTPS access** (P2): the hub is reachable from the phone through a same-host HTTPS proxy on a private network; hosts off that network are reached via relay.

## 26. Build, install and release

Spec: [03 §10–12](spec/03-cluster-and-operations.md#11-installing-hubs).

- [ ] **macOS LaunchAgent installer** (P0): writes a KeepAlive/RunAtLoad plist with PATH and `LEYLINE_*` env, logs to `hub.log`, waits for `/healthz`; supports `--uninstall` and `--dry-run`.
- [ ] **Linux systemd user unit** (P0): `Restart=on-failure`, `EnvironmentFile=-%h/.leyline/env`, enabled and started by the activate hook.
- [ ] **Windows scheduled task and runner** (P0): an at-logon task runs a hidden PowerShell loop that loads `env`, restarts the hub on exit 75 (after 1 s) or on failure (after 10 s), and stops on exit 0.
- [ ] **Build stamp** (P1): `build-info.mjs` writes `{commit, builtAt}` (`LEYLINE_COMMIT` or the git short hash); `/healthz`, gossip and `cluster status` show the hub and desktop-app commits.
- [ ] **Release build** (P1): `release.sh` builds from a clean worktree at `HEAD`, as version `0.2.<commit count>`, into a hub tarball plus macOS and Windows desktop zips; rerunning it is idempotent.
- [ ] **Release-agent hooks** (P1): `install` (prod pnpm install with the service's node), `activate` (repoint the service to `current`, drain-restart, keep a first-move backup), `health` (wait up to 25 min for `/healthz` to show the release commit, else roll back), `uninstall` (restore the pre-agent service).
- [ ] **Windows desktop app installer** (P2): replaces the per-user install after asking the app to close, keeps no backup, adds a Start-menu shortcut.
- [ ] **Dev hub beside the real hub** (P2): port 7351, `~/.leyline-dev`, `dist-dev`, its own node id, and no cluster unless told.

## 27. Client library

Spec: [04 §2](spec/04-apps-and-ui.md#2-client-library-leylineclient).

- [ ] **Reconnecting hub connection** (P0): `connectHub(url)` does ACP `initialize` (form elicitation, no fs/terminal) then `_leyline/watch_sessions`, reconnects with 500 ms → 10 s exponential backoff, times out an attempt at 15 s, and fails requests immediately while not open.
- [ ] **Token on connect** (P0): the per-device token is read on every attempt and sent as `?token=` (browser) or a bearer header (native).
- [ ] **Typed notifications** (P0): every `_leyline/*` notification and ACP `session/update` is shape-checked and emitted as a typed event; malformed payloads are dropped.
- [ ] **Multi-hub store with frame batching** (P0): `HubStore` keeps one connection per hub and one transcript per open session, publishes at most one immutable snapshot per animation frame, and turns prompt/cancel/load errors into transcript error items.
- [ ] **Transcript reducer** (P0): chunks merge by kind and `messageId`, tool calls merge by `toolCallId` without placeholders wiping data, terminal output streams from `_meta.terminal_*`, and hub `<leyline-note>` blocks are hidden.
- [ ] **Session summaries** (P0): rows from `_leyline/session_state` upsert and sort by `updatedAt`; `null` clears a field, `deleted` removes the row; `in_use_elsewhere → cold` reloads an open session.
- [ ] **Permission and form fan-in** (P0): hub permission requests and form elicitations become pending cards; the first answer from any client wins and the others' cards disappear on abort.
- [ ] **Secret-safe forms** (P0): a secret form's field default is stripped before it reaches client state, and its value is only ever sent in the `elicitation/create` response.
- [ ] **Cluster relays** (P1): for each node an entry hub can route to but no direct connection reaches, the store adds a relayed connection at `/nodes/<id>/acp`, keeps it while the route exists, and drops it with its entry hub.
- [ ] **Older history paging** (P1): long sessions load the latest page and fetch older pages on scroll.

## 28. Desktop app (Electron)

Spec: [04 §3](spec/04-apps-and-ui.md#3-desktop-app-packagesapp-electron).

- [ ] **Secure shell** (P0): sandboxed, context-isolated renderer served from `app://leyline` with a strict CSP; navigation outside it opens in the system browser; every IPC call checks the sender and re-validates arguments.
- [ ] **Local hub detection and self-pairing** (P0): the app probes `/healthz`, pairs with the local hub through its admin socket (no code), and spawns a hub only for loopback URLs in dev or with `LEYLINE_HUB_SPAWN=1`.
- [ ] **Native window chrome** (P0): hidden-inset title bar with traffic lights centred in a 44 px bar on macOS, a colour-matched caption overlay on Windows, persisted and clamped window bounds.
- [ ] **Desktop bridge** (P0): `window.leyline` exposes folder picker, notifications, badge, open external (safe schemes only), reveal path, path exists, dropped-file paths, zoom and window controls; the UI works without it in a browser.
- [ ] **Menu and shortcuts** (P0): one shortcut table drives both the native menu and in-page keys (⌘N, ⌘K, ⌘., ⌘\, ⌘,, ⌘F, ⌘⇧L/P/M/E, ⌘⇧[ ], ⌘[ ], ⌘1–9); a press arriving from both runs once.
- [ ] **Deep link handling** (P1): `leyline://` links open the right view on cold start, from a second instance and via macOS `open-url`; dev builds never register the scheme.
- [ ] **Open paths with local apps** (P1): open, reveal, Terminal and VS Code actions for local paths, and VS Code Remote-SSH or `ssh -t` for paths on a remote hub.
- [ ] **Renderer crash recovery** (P1): a crashed renderer reloads after 500 ms, at most 3 times in 5 minutes.
- [ ] **Microphone-only media permission** (P1): only audio capture is granted (never the camera) and only to the trusted renderer.
- [ ] **Build reporting** (P2): the packaged app reports its build commit to the local hub at start and every 30 minutes.
- [ ] **Packaging** (P2): electron-builder produces an ad-hoc signed arm64 macOS `.app` and a Windows directory build with only English locales and the `leyline` scheme registered.

## 29. Web build and pairing UI

Spec: [04 §4](spec/04-apps-and-ui.md#4-web-build-and-connecting-to-hubs).

- [ ] **Hub-served web UI** (P0): each hub serves the same renderer at `/`; the page connects to `ws[s]://<its host>/acp` unless `?hub=` overrides it.
- [ ] **Code pairing** (P0): `/auth` check, `POST /pair/start` shows a code and the host command, `/pair/status` polling stores the token per entry hub in localStorage.
- [ ] **Approve from a trusted client** (P1): a device already connected to the hub can approve a code with `_leyline/pair/approve`; Settings › Connections lists hubs with waiting devices.
- [ ] **Mock mode** (P2): `?mock=1` runs the whole UI on in-memory fixtures (only in dev-server or `VITE_MOCK=1` builds), including dictation success and failure switches.

## 30. Sidebar and navigation

Spec: [04 §5](spec/04-apps-and-ui.md#5-main-window-layout-ui).

- [ ] **Session list** (P0): Active (pinned, user-ordered by drag) and Settled (by activity, paged) sections; subagents, workflow agents and persistent agents' sessions are not top-level rows.
- [ ] **Row state and unread** (P0): each row shows harness icon, title, running/needs-input/error state, an unread dot from the hub, and relative time.
- [ ] **Session context menu** (P0): Rename, Auto-title, Make active/Settle, Mark read/unread, Reveal folder, Copy session ID, Continue in…, Restart harness, Archive/Unarchive, Delete with confirmation.
- [ ] **Quick switcher** (P1): ⌘K finds sessions, agents, commands and settings sections; a `>` prefix (or ⌘⇧P) lists commands only.
- [ ] **Connection menu** (P1): All connections or one hub, each with status, link state and a lapsing-login warning; hub names appear on rows only with several hubs.
- [ ] **URL hash state** (P1): the hash records the open session, agent, worksheet, Inbox or Settings section so a reload restores the view.
- [ ] **Back/forward history** (P2): ⌘[ and ⌘] move through sessions opened in this window.
- [ ] **Touch-friendly focus** (P2): on iPad/iPhone browsers views skip auto-focusing their text box so the on-screen keyboard does not pop up uninvited.
- [ ] **Hub banner** (P2): a dismissable banner explains a disconnected hub (pairing needed, or how to start it) with Retry.

## 31. Session view

Spec: [04 §6.1–6.3](spec/04-apps-and-ui.md#6-session-view).

- [ ] **Streaming transcript** (P0): Markdown (GFM, highlighted code), thoughts collapsed, tool calls rendered by kind (diff, command with live output and exit code, compact reads/searches, MCP JSON and images).
- [ ] **Turn collapsing and tool folding** (P0): a finished turn folds into one "Worked for …" row with steering messages kept visible; consecutive tool calls fold into a summary row.
- [ ] **Permission card** (P0): the blocked call's diff or command with one button per ACP option.
- [ ] **Question card** (P0): form fields as choice buttons, toggles, text, number and yes/no, with an "Other" box whose typed answer alone is enough, mapped per adapter.
- [ ] **Secret card** (P0): masked input with show/hide whose value stays in the card and goes only in the single form response.
- [ ] **Queued prompts** (P1): a prompt sent mid-turn waits at the bottom marked queued and moves to where it takes effect when the turn ends.
- [ ] **Elapsed timers** (P1): running tool calls show elapsed time and finished commands keep their duration.
- [ ] **Smooth text reveal** (P1): agent text and open thoughts reveal character by character with a fade, never wrapping whitespace-only text.
- [ ] **Path links** (P1): path-like text becomes a link once the hub confirms it exists, with open/reveal/terminal/editor actions, mounted-path resolution, and an SSH fallback.
- [ ] **Find in session** (P1): ⌘F searches only the rendered transcript using CSS highlights, steps with Enter/⇧Enter and closes with Esc.
- [ ] **Reply, quote and threads** (P1): reply to a message, quote a selection into the composer, or start a side thread from a selection; threads are listed in the details panel and can be resolved with a summary.
- [ ] **Edit (rewind) and fork** (P1): editing a past prompt rewinds and resends; fork branches a new session with the prompt as a draft, both only when idle and supported.
- [ ] **Mermaid and generated images** (P2): Mermaid blocks render after streaming with a source toggle; images a turn generated show full size after the answer.
- [ ] **Inter-session envelopes** (P2): messages from other sessions and background-work reports render as distinct cards.

## 32. Composer

Spec: [04 §6.4](spec/04-apps-and-ui.md#64-composer).

- [ ] **Send, steer, stop** (P0): Enter sends, ⇧Enter adds a newline, a send during a turn steers or queues, ⌘. stops.
- [ ] **Config pickers** (P0): model, effort and mode from `configOptions`, other options in a popover, plan-only options hidden, permission-skipping modes shown in amber.
- [ ] **Slash commands** (P0): `/` lists the session's `available_commands`, prefix matches first.
- [ ] **Attachments** (P0): pasted or dropped images as image blocks; text files up to 1 MiB and pastes over 32 KiB embedded as resources; binary non-images refused.
- [ ] **Drafts** (P0): unsent text per session survives reloads (50 drafts, 400 ms debounce); handoff prefills are never persisted.
- [ ] **Mentions** (P1): `@` offers the session's touched and pinned files and other sessions; `!` Irminsul documents and `$` skills when the harness has Irminsul.
- [ ] **Complexity levels in the model picker** (P1): with hub complexity tiers set, picking a level applies its harness, model and effort, and the picker shows the matching level or "Custom".
- [ ] **Usage ring and compaction** (P1): a ring shows context used/size and compacts the context on click when allowed.
- [ ] **Session toggles** (P1): Orchestrate, Swarm and Incognito toggles persist on the hub per session.
- [ ] **Backlog tray** (P1): ⌘⇧↩ saves text to the session's hub-side backlog; items send on demand, show queued until the hub takes them, and pulled items stay marked read until cleared.
- [ ] **Prompt recall** (P2): ↑/↓ in an empty composer cycles earlier prompts of the session.
- [ ] **Drop as paths** (P2): dropping on the path target sends file paths for the agent to read in place.

## 33. New session and handoff

Spec: [04 §6.6](spec/04-apps-and-ui.md#66-home-new-session-and-continue-in).

- [ ] **Home composer** (P0): pick hub, harness, model/effort/mode and folder (no project by default, recent folders, native picker locally, remote folder browser) and send the first prompt to create the session.
- [ ] **Continue in…** (P1): prefill Home with the old folder and a handoff prompt that reads the old session with `read_session` (or embeds recent messages when the target hub cannot reach it), editable before sending.

## 34. Details panel

Spec: [04 §6.5](spec/04-apps-and-ui.md#65-details-panel).

- [ ] **Pins and touched files** (P1): pinned files, folders and links (with favicons, editable, reorderable) and files the tool calls touched, paged.
- [ ] **Background work** (P1): Leyline subagents, workflow runs and harness background shells, subagents and monitors, running first, with elapsed time, details and Stop.
- [ ] **Session schedules** (P2): manage the session's scheduled tasks from the panel.

## 35. Inbox, requests and worksheets UI

Spec: [04 §7](spec/04-apps-and-ui.md#7-inbox-requests-and-worksheets).

- [ ] **Merged Inbox** (P0): worksheets, requests and `@user` messages from every connected hub in one view; opening a message marks it read on its hub.
- [ ] **Answer requests** (P0): choice buttons or a text field with optional comment, Decline with a reason, Dismiss without notifying; the answer reaches the agent as a new turn.
- [ ] **Worksheet page** (P1): sections and items with recommendation and reasoning, grid option cards with images, answers saved to the hub at once (typing after 700 ms), per-section accept-recommendations, Submit and re-submit.
- [ ] **Worksheet assets** (P1): option images and user-pasted images are stored on the worksheet's hub and fetched as base64 so they work through relays and under the CSP.
- [ ] **Worksheet limits enforced** (P2): title 200 chars, 2000 items, 64 options, 8 images per option, 12 MiB per image, 512 MiB per worksheet.

## 36. Notifications (desktop and browser)

Spec: [04 §8](spec/04-apps-and-ui.md#8-notifications-desktop-and-browser).

- [ ] **Session notifications** (P0): turn finished, failed or needs permission on any hub raises a system or browser notification (click opens the root session), except for the session in view in a focused window.
- [ ] **Notification rules** (P0): nothing for sessions seen for the first time or across reconnects; subagents report only permission asks; persistent agents' sessions never report finished turns.
- [ ] **Badge** (P1): dock/taskbar or favicon badge counts sessions needing permission, unread listed sessions and open threads with unread replies.
- [ ] **Inbox and agent-chat notifications** (P1): new requests, `@user` messages and persistent-agent chat messages notify with sender and first line; urgent ones play the input sound; bursts over 3 are batched; nothing for items present at startup.
- [ ] **Notify mode and sounds** (P1): per-viewer Off/Alerts/Sound/Both setting; WebAudio "done" and "input" sounds after the first user gesture.

## 37. Dictation

Spec: [04 §10](spec/04-apps-and-ui.md#10-dictation).

- [ ] **Composer microphone** (P1): click or ⌘⇧D (tap toggles, hold >300 ms records until release) records, Esc or ✕ discards, level bars show input, and the words land at the caret without sending.
- [ ] **Hub transcription** (P1): the clip (≤10 MB, auto-stop at 300 s) goes base64 to `_leyline/dictation/transcribe` on the composer's hub, which calls an OpenAI-compatible `/audio/transcriptions` endpoint and returns the text.
- [ ] **Retry and empty results** (P1): failures keep the clip for Retry with the hub's reason; an empty transcript shows "No speech heard".
- [ ] **Cluster-wide provider setting** (P1): Settings › Dictation edits base URL, model, language and key once for the cluster; the key is never returned to clients.
- [ ] **Graceful absence** (P2): no microphone control on old hubs, plain-http browsers, or without a recorder; a native recorder bridge (`leylineDictation`) for web-wrapper apps.

## 38. Settings

Spec: [04 §9](spec/04-apps-and-ui.md#9-settings-page-).

- [ ] **Connections** (P0): list direct and relayed hubs with state and version; reconnect, retry cluster link, restart hub, remove; add a connection by pairing.
- [ ] **Appearance** (P1): System/Light/Dark theme, font, transcript and code text sizes, interface zoom (desktop) and notification mode, stored per viewer.
- [ ] **Accounts and updates** (P1): harness accounts with usage-limit projection bars, and a hub × harness grid of versions and logins with upgrade and login jobs.
- [ ] **Harness settings UI** (P1): instructions, MCP, models, permissions, providers, behaviour, compaction, model lists, complexity, permission review and raw files, applied after a per-file diff review.
- [ ] **Mounted paths** (P2): per hub, map remote folders to local mounts (stored on this machine) so remote files open locally.
- [ ] **Incognito instructions editor** (P2): Settings › Instructions edits the hub's incognito instructions that incognito sessions receive instead of the Irminsul README.
- [ ] **Event bus UI** (P2): hub stream links and positions, subscriptions, schedules, event log, stream, types and webhooks.

## 39. Persistent agents and schedules UI

Spec: [04 §14](spec/04-apps-and-ui.md#14-persistent-agents-in-the-clients).

- [ ] **Agents section and page** (P1): sidebar list across hubs with an archived group; agent page with Chat, Transcript and Settings views and pause/resume/restart/archive/delete actions.
- [ ] **Agent chat UI** (P1): message-app conversation kept by the home hub, with grouped bubbles, typing indicator, one-line composer and previews of inbox items the agent created.
- [ ] **Schedule editor** (P2): every-N, daily, weekly, monthly or cron with a plain-words description and the next three runs in a chosen time zone; list with last outcome, run now, enable/disable.

## 40. Browser integration

Spec: [04 §11](spec/04-apps-and-ui.md#11-browser-integration).

- [ ] **Per-session browser MCP proxy** (P2): when a host has the browser daemon, each session gets a `browser` MCP server at the hub's `/mcp/browser`, with session id, title and read-only access passed per call.
- [ ] **Tab cleanup at turn end** (P2): the hub reports turn ends (and forgotten sessions) to the daemon so unmarked tabs close; the harnesses' own browser features are disabled so there is one browser route.

## 41. iPhone and iPad app

Spec: [04 §15](spec/04-apps-and-ui.md#15-iphone-and-ipad-app-swiftui).

- [ ] **Native hub connection** (P0): Swift JSON-RPC over `URLSessionWebSocketTask` with ACP initialize, `_leyline/watch_sessions`, 25 s pings, backoff reconnect and a stop on 401.
- [ ] **Pairing and Keychain tokens** (P0): add a hub by address (plain http only for mDNS names and private addresses, https otherwise), pair by code, store the token in the Keychain for this device only, reach relayed nodes through entry hubs.
- [ ] **Inbox with answers** (P0): messages, requests, permission prompts and questions merged across hubs, with schema-validated question answers, secret requests answered only through `elicitation/create`, and request dismissal.
- [ ] **Sessions and chat** (P0): list with pinned order, search, cached rows at launch and progressive paging; chat with collapsed turns, folded tools, permission and question cards and a messaging layout.
- [ ] **Push registration** (P0): ask permission after the first pairing, register the APNs token with every reachable hub (development or production), unregister before removing a hub.
- [ ] **Actionable notifications** (P0): Approve/Deny for permissions, Reply/Mark as Read for messages, Open for requests, tap-to-open for questions, answered through the owning hub, and removed when the hub sends a dismiss.
- [ ] **Composer parity** (P1): photos scaled to 2048 px JPEG, camera, files (text inline, others uploaded up to 10 MB), model chip with complexity slider, `/ @ ! $` suggestions, queued messages, Save for later.
- [ ] **Session actions parity** (P1): rename, pin and reorder, read/unread, copy ID, continue in, archive, delete, fork, rewind, threads, restart harness, compact from the context indicator.
- [ ] **Dictation** (P1): mono AAC clips up to 300 s sent to the chat's hub, inserted at the cursor, with level bars, discard, retry and ⇧⌘D.
- [ ] **iPad layout** (P1): persistent sidebar and a dockable resizable inspector on wide windows; hardware-keyboard shortcuts matching the desktop.
- [ ] **Agents, settings, event bus and schedules** (P2): agent management, harness settings with diff review, dictation provider, event bus panels and scheduled tasks on the phone.
- [ ] **Fixture cluster and release checks** (P2): an in-memory hub cluster drives unit and UI tests; the release check runs ten core iPhone workflows and fails if any is missing or skipped.

## 42. Apple Watch app

Spec: [04 §16](spec/04-apps-and-ui.md#16-apple-watch-app).

- [ ] **Hubs from the phone** (P1): the phone shares paired hubs and tokens over WatchConnectivity; the watch stores them in its Keychain and asks when it has none.
- [ ] **ACP over Streamable HTTP** (P1): POST/SSE transport with `Acp-Connection-Id` and `Acp-Session-Id` headers, polling every 8 s while on screen instead of subscribing.
- [ ] **Needs-you and sessions pages** (P1): approvals and questions first, then requests and messages; a second page of running and waiting sessions with their children.
- [ ] **Answer on the wrist** (P1): choices, switches, dictated text and decline reasons for requests and questions; one button per option for permissions.
- [ ] **Mirrored notification actions** (P2): the watch registers the same categories and carries out Approve, Deny, Mark as Read and Reply taps itself.

## 43. Planned, not built in the reference

Spec: [01 §14](spec/01-architecture-and-sessions.md#14-status-at-this-revision), [02 §6.9](spec/02-agent-tools-and-orchestration.md#69-not-built-yet-marked-planned-in-docs), [04 §17](spec/04-apps-and-ui.md#17-planned-and-not-yet-built). Not needed for parity.

- [ ] **`leyline run` CLI** (P2): start a session with an agent, folder and prompt from the command line.
- [ ] **ACP stdio bridge for editors** (P2): a stdio ↔ WebSocket bridge so editors that speak ACP can use a hub.
- [ ] **Workflow extras** (P2): worktree isolation, nested `workflow()`, a one-turn Orchestrate keyword, waiting for usage-limit resets, per-harness caps, token counts on agent rows.
- [ ] **Persistent-agent extras** (P2): moving an agent between hubs, automatic rotation by context size, setting the ceiling from the app, files from agent to user in chat.
- [ ] **Hub housekeeping** (P2): log rotation, CORS headers on `/healthz`.
- [ ] **Manual end-to-end checks** (P1): two windows plus a browser driving one session, adapter kill mid-turn, reboot recovery, and continuing sessions started in each harness's own app.
