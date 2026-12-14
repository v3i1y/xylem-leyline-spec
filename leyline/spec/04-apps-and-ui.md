# Leyline clients: desktop app, web UI, client library, mobile and watch apps

Leyline has one hub daemon per host (see [01-architecture-and-sessions.md](01-architecture-and-sessions.md) and [03-cluster-and-operations.md](03-cluster-and-operations.md)) and several clients that all speak the same protocol to it: ACP (Agent Client Protocol) JSON-RPC over a WebSocket at `/acp`, plus Leyline's own `_leyline/*` methods and notifications. This file specifies those clients: the shared TypeScript client library, the React renderer that ships both inside an Electron desktop app and as a web build the hub serves, and the native SwiftUI iPhone/iPad and Apple Watch apps, including pairing, notifications, push, dictation, worksheets and request/approval UI. It also explains where Phloem (the event ingress package) sits, since its UI lives in the clients.

Source revision: Leyline repo at `e6c1d8e`; the iOS/watchOS repo at `4c15e4f`. Anything marked **(planned)** is not built at that revision. Agent tools behind the request, worksheet, backlog and schedule UI are in [02](02-agent-tools-and-orchestration.md). Feature checklist: [../FEATURES.md](../FEATURES.md).

## 1. Packages and how they fit

| Package | Runtime | Role |
|---|---|---|
| `packages/protocol` | TS, no deps | Shared types and constants: `_leyline/*` method names, `SessionState`, `DesktopBridge`/`DesktopCommand`, deep links, push, dictation, requests, worksheets. Every client and the hub import it. |
| `packages/client` | TS, browser or Node | `connectHub()` (one reconnecting ACP-over-WebSocket connection), `HubStore` (multi-hub state container for UIs), the transcript reducer. Depends on `@agentclientprotocol/sdk` 1.8.0 and its experimental `ws-client`. |
| `packages/ui` | React 19 + Tailwind 4 (shadcn-style Radix components, cmdk) | The renderer. One build serves both the desktop app and browsers. |
| `packages/app` | Electron 41, electron-vite | Desktop shell: window chrome, native menu, IPC bridge, `app://` protocol, deep links, local-hub pairing, optional hub spawning. No business logic. |
| `packages/phloem` | Node 24 service | Event ingress (not a client; see section 13). |
| separate iOS repo | SwiftUI, iOS/iPadOS 26.1+, watchOS 26.0+ | Native phone/tablet app and a watch app, with their own Swift client library (`LeylineKit`). |

Design rules that drive everything below:

- **The hub is the source of truth.** Clients keep no transcripts. Pins, archive, unread marks, backlog, titles, worksheets and requests live on the hub and are broadcast, so every client (desktop, browser, phone) sees the same thing. Client-local storage is only for per-viewer conveniences (theme, widths, drafts, hub list, tokens, mounted paths).
- **One renderer.** The UI never assumes Electron. Desktop-only features go through an optional `window.leyline` bridge; when it is absent (browser) the feature is hidden or degrades (e.g. "Copy path" instead of "Open in Finder").
- **Sessions are not scoped to folders or projects, and there is no source-control UI** (no git panel, branches, worktrees, PRs), now or later. A session is a conversation that can touch any folder.

## 2. Client library (`@leyline/client`)

### 2.1 `connectHub(url, options) → HubConnection`

One long-lived connection to one hub (or to a relayed node, `ws://entry/nodes/<nodeId>/acp`).

Options (`ConnectHubOptions`):

| Option | Default | Meaning |
|---|---|---|
| `WebSocket` | `globalThis.WebSocket` | Constructor (Node 22+ and browsers have one). |
| `clientName` / `clientVersion` | `"leyline-client"` / `"0.2.0"` | Sent in `initialize.clientInfo`. The hub records the name as `answered_by` on requests, so each client should name itself ("iPhone", the app). |
| `reconnect` | `true` | Reconnect after a drop. |
| `backoff` | `{initialMs: 500, maxMs: 10000}` | Delay = `min(max, initial * 2^attempt)`. Reset to 0 after a successful open. |
| `connectTimeoutMs` | `15000` | An attempt that has not finished `initialize` by then is closed and retried. |
| `token(url)` | none | Read on every attempt; sent as `?token=` on the WebSocket URL (browsers cannot set headers on WebSocket). |
| `onLog` | none | Log sink. |

Lifecycle and state machine: `connecting → open → reconnecting → open … → closed`. On open:

1. ACP `initialize` with `protocolVersion`, `clientCapabilities: {fs: {readTextFile: false, writeTextFile: false}, terminal: false, elicitation: {form: {}}}`. The client never serves files or terminals; it does accept form elicitations (agent questions).
2. `_leyline/watch_sessions` to subscribe to the hub's broadcasts. A failure is logged, not fatal (old hubs).
3. Status becomes `open`.

A `generation` counter guards every async step so a late answer from a dead attempt is dropped. Requests made while not open fail at once with `HubConnectionError` (`code: "not_connected" | "disconnected"`), never queue. `close()` is final.

**Incoming notifications** become typed events (`on(event, listener) → unsubscribe`):

| Event | From | Payload |
|---|---|---|
| `status` | local | `ConnectionStatus` |
| `sessionUpdate` | ACP `session/update` | `(sessionId, update)` |
| `sessionState` | `_leyline/session_state` | `SessionStateNotification` (see 2.3) |
| `agentsChanged` | `_leyline/agents_changed` | agents, complexity tiers, permission-review setting, dictation provider info |
| `sessionArtifacts` | `_leyline/session_artifacts` | `(sessionId, pins)` |
| `sessionBacklog` | `_leyline/session_backlog` | `(sessionId, items)` |
| `sessionBackground` | `_leyline/session_background` | `sessionId` (re-read background tasks) |
| `sessionReloaded` | `_leyline/session_reloaded` | `sessionId` (history changed under the client; reload) |
| `clusterChanged`, `harnessChanged`, `persistentAgentsChanged`, `agentChatChanged`, `busChanged`, `schedulesChanged`, `requestsChanged`, `worksheetsChanged` | the respective `_leyline/*/changed` notifications | typed payloads |
| `permissionRequest` / `permissionResolved` | ACP `session/request_permission` and `elicitation/create` (requests *from* the hub) | see 2.4 |
| `error` | local | message |

Every notification payload is shape-checked (`parseX` functions) and rejected if malformed.

**Outgoing methods** are thin typed wrappers. The groups (exact method names: [01 §13](01-architecture-and-sessions.md#13-the-protocol-package)):

- Host and cluster: `host()`, `restartHub()`, `cluster()`, `clusterRetry(node?)`, `pairPending()`, `pairApprove(code)` (errors become `PairApproveFailure` with `reason: "wrong_code" | "rate_limited" | "pairing_off" | "unsupported" | "unknown"` and `retryAfterMs`).
- Sessions (ACP + extensions): `listSessions`, `newSession`, `loadSession`, `openSession`, `sessionHistory` (paged older history), `prompt`, `cancel`, `setConfigOption`, `closeSession`, `deleteSession`, `forkSession`, `rewindSession`, `createThread(sessionId, quote)`, `resolveThread(sessionId, summarize)`, `renameSession`, `autoTitleSession`, `focusSession(sessionId|null)` (tells the hub what the user is looking at, for unread marks), `markUnread`, `archiveSession`, `pinSession(sessionId, pinned, pinnedAt?)`, `restartAgent`, `setOrchestrate`, `setSwarm`, `setIncognito`, incognito instructions get/set.
- Side panel: `pinArtifact`, `editArtifact`, `favicon(url)`, `statPaths(paths, cwd)`, `listDirs(path?)` (remote folder picker), `sessionImage(sessionId, src)`, `backgroundTasks`, `stopBackgroundTask`, `editBacklog(op)`, and a legacy `approveWorkflow(sessionId, runId, approve)` (`_leyline/workflow/approve`, which current hubs no longer serve; see 6.5).
- Harness ops/config (UI in this file, semantics in [01 §9–10](01-architecture-and-sessions.md#9-harness-settings-across-hosts-harness-config)): `harnessConfig`, `saveHarnessConfig`, `previewHarnessConfig`, `applyHarnessConfig`, raw config file read/preview/write, `harnessStatus`, `upgradeHarness`, `loginHarness`, `sendLoginInput`, `cancelHarnessJob`, `accounts`, `openCodeStats`, `pinModel`, `setModelList`, `setAutoCompact`, `setPermissionReviewer`, `setComplexity`.
- Dictation: `setDictation(settings|null)`, `transcribe(base64Audio, mimeType) → text`.
- Push (used by the phone): `pushStatus`, `pushRegister`, `pushDevices`, `pushUnregister`, `pendingPermissions`, `answerPendingPermission`, `pendingForms`, `answerPendingForm`.
- Generic families keyed by op: `_leyline/requests/<op>`, `_leyline/worksheets/<op>`, `_leyline/schedules/<op>`, `_leyline/bus/<op>`, persistent-agent ops.
- `irminsulSearch(...)` for `!`/`$` references in the composer.

`relayUrl(entryUrl, nodeId)` builds `…/nodes/<nodeId>/acp` on the entry hub.

### 2.2 `HubStore`

A framework-agnostic store for UIs. It owns one `HubConnection` per hub and one `TranscriptState` per open session, and exposes `subscribe`/`getSnapshot` for React's `useSyncExternalStore`.

- **Batching.** Every mutation (including each streamed chunk) only marks the store dirty and schedules a flush. The UI passes `requestAnimationFrame` as `schedule`, so there is at most one render per frame no matter how fast the agent streams. Why: chunk sizes differ by ~80× across harnesses (one harness sends 233 chunks for 1.2k characters, another 3).
- **Error policy.** `prompt`, `cancel`, `load` and config changes never reject: failures become `error` items in the session's transcript. `newSession`, `closeSession`, `deleteSession`, `refreshSessions` reject so the caller can show the error in place.
- **Keys.** A transcript key is `"<hubUrl>|<sessionId>"`. Session ids are `<agentId>:<nativeId>` (e.g. `claude:<uuid>`).
- **Hub list persistence.** `storage` (localStorage) under key `leyline.hubs` holds the directly-added hub URLs. Relayed hubs are never saved.
- **Cluster sync.** For every *entry* hub (added directly) the store reads its cluster view (`ClusterInfo`: nodes, links, routes). For every node no direct connection reaches, it adds a relayed connection through the first entry hub (in the order they were added) that has a route to it; it keeps an existing relay as long as its entry still routes there; it drops relays whose node vanished. Removing an entry hub drops its relays. `redial(url)` (the Retry button) replaces a connection but keeps the last cluster view until re-read.
- **Session summaries.** `_leyline/session_state` upserts `HubSessionSummary` rows (state, title, cwd, updatedAt, pinnedAt, archivedAt, unreadAt, parentId, task, workflowRunId, orchestrate/swarm/incognito flags, backgroundTasks count, remoteChildren, persistentAgent, thread). `deleted: true` removes it. Explicit `null` clears a field; `undefined` leaves it. The list is sorted by `updatedAt` newest first.
- **Reload triggers.** A session shown here whose state goes `in_use_elsewhere → cold` (another process let go) is loaded again. `sessionReloaded` reloads it.
- **Orphan updates.** Updates for a session that is not open yet are kept briefly (`orphans`) so a just-created session does not lose its first chunks.
- **Periodic refresh.** Accounts (plan limits) every 3 minutes while open. Path-exists answers cached 30 s. Favicons cached 1 h (misses 5 min).

`HubState` per hub: `url, status, via?, nodeId?, name?, cluster?, host?, agents[], complexity?, permissionReview?, dictation?, sessions[], error?, accounts?, openCodeStats?, harness?, pendingPermissions?, persistentAgents?, bus?`. A field that is `undefined` means "not read yet, or the hub is too old"; the UI hides the feature rather than erroring.

### 2.3 Session states

`SessionState = "cold" | "live" | "running" | "needs_permission" | "in_use_elsewhere" | "detached" | "error"`.

- `cold`: known from the harness list, not loaded. `live`: loaded, idle. `running`: a turn is in progress. `needs_permission`: a turn is blocked on a permission prompt or form. `in_use_elsewhere`: another process owns it (Codex lock, or a Claude CLI session open elsewhere); shown read-only with a fork action. `detached`: the adapter process died; reloads on next use. `error`: the last turn failed (`error` text).
- Busy = `running | needs_permission`. Idle = `live | cold | detached`. Notifications are derived from transitions between these (section 8).

### 2.4 Permission prompts and forms on the client

The hub forwards ACP `session/request_permission` and `elicitation/create` (forms) to every watching client. The client turns each into a `PendingPermission` with a local `requestId` (`form-<n>` for forms) and emits `permissionRequest`. The UI answers with `answerPermission(requestId, optionId|null)` or `answerForm(requestId, FormAnswer)`. If the hub aborts the request (another client answered first, the turn was cancelled), the client resolves it as cancelled and emits `permissionResolved` so the card disappears. First answer wins across all clients. Hub-side ids are visible as `params._meta.leyline.requestId`.

`PendingForm`: `{message, requestedSchema: FormSchema, secret?: SecretForm}`. `FormSchema` is an object of fields of type `string | number | integer | boolean | array` (string arrays) with `title, description, oneOf[{const,title,description}], enum, items.anyOf/enum, default, _meta`. `FormAnswer` = `{action:"accept", content}` | `{action:"decline"}` | `{action:"cancel"}`.

**Secret forms.** A form is a secret form when `_meta.leyline.secret` is set on it or on a field (only the hub's own `request_secret` tool sets these; the hub strips `leyline` meta from agent-supplied forms). `pendingForm()` extracts `{field, label, reason, path?, agent?, envVar?, placeholder?}` and **removes any `default` from the secret field** so a value can never enter client state. The value goes only in the `elicitation/create` response; the hub writes it straight to a file and the agent gets the path, never the value.

### 2.5 Transcript reducer

Pure, immutable functions fold ACP `session/update`s into `TranscriptState`. Unchanged items keep object identity so React can memoize per item.

`TranscriptItem` kinds:

| Kind | Fields |
|---|---|
| `user` | `text, images[], resources[], messageId?, local?` (optimistic echo), `origin?: "notification" \| "auto-compact"` (not typed by the user) |
| `agent` | Markdown `text`, `messageId?` |
| `thought` | `text`, rendered collapsed |
| `tool` | `id` (toolCallId), `toolKind, title, status, content[], locations[], rawInput?, rawOutput?, terminal?, mcp?, mcpTool?{server,tool}, output?` (result meant for the user, e.g. a generated image), `command?, description?, name?, startedAt?, endedAt?` |
| `plan` | `entries[]` (single item, id `plan`) |
| `notice` | `level: info \| warning \| error, text` |
| `compaction` | `summary, status?, error?` |
| `turn_end` | `stopReason` |
| `error` | `text` |

Merging rules:
- Message, thought and user chunks append to the last item only if it is the same kind and has the same `messageId` (or one side has none). Anything in between starts a new item.
- `tool_call` and `tool_call_update` merge by `toolCallId`; an update replaces only fields it provides; a repeated `tool_call` with empty placeholders (`content: []`, `locations: []`, `rawInput: {}`) does not wipe existing data. Why: adapters send partial fields (titles and diffs arrive in later updates).
- Command output arrives in `_meta.terminal_info` (start), `_meta.terminal_output`/`terminal_output_delta` (always appended) and `_meta.terminal_exit`.
- `<leyline-note>…</leyline-note>` blocks the hub appends to prompts are stripped from displayed user text.

Other state: `toolIndex`, `configOptions`, `commands` (slash commands), `usage {used, size, cost}`, `title`, `running`, `pendingPermissions`, `loading`, `historyStart` (older history can be paged with `loadOlder`), `panel` (output of a local command like `/status`, shown once), `artifacts`, `background`, `backlog`.

## 3. Desktop app (`packages/app`, Electron)

### 3.1 Startup

1. Load `ShellConfig` from env (table below). Dev runs use their own profile dir and app name ("Leyline Dev") so they can run next to the installed app; smoke runs use a throwaway profile.
2. Register the privileged `app://` scheme (standard, secure, fetch, CORS, code cache).
3. On ready: serve the UI build from `app://leyline/` (or load the Vite dev server), configure permissions, register IPC, install the menu, set the about panel (version + build commit), register as default handler for `leyline://` (packaged builds only, so a dev run never steals links).
4. Open the window; deliver any deep link received before ready.
5. `ensureHub`: probe `http(s)://<hub>/healthz` (1.5 s). If nothing answers, the URL is loopback, the hub CLI script exists, and either `LEYLINE_HUB_SPAWN=1` or this is a dev run, spawn the hub as a child process (system `node` preferred, else Electron's Node via `ELECTRON_RUN_AS_NODE=1`), log to `<userData>/logs/hub.log`. Never starts a second hub. On quit it stops only a hub it spawned; a service-managed hub is never touched.
6. Packaged builds report their build commit to the local hub's admin socket (`{op:"desktop_app", commit, builtAt}`) now and every 30 minutes, so the cluster can show hosts whose app a rollout missed.

Single instance: a second launch focuses the first; on Windows/Linux a second instance carrying a `leyline://` link forwards it. macOS delivers links through `open-url`. With all windows closed on macOS, the app stays running and a link opens a new window.

| Env var | Default | Meaning |
|---|---|---|
| `LEYLINE_HUB_URL` | `ws://127.0.0.1:7350/acp` | The hub the renderer connects to first (must be ws/wss). Passed to the sandboxed preload via `--leyline-hub-url=`. |
| `LEYLINE_UI_DEV_URL` | `http://localhost:5173` | Vite dev server. |
| `LEYLINE_UI_DIR` | packaged `Resources/ui` | Serve this directory instead. |
| `LEYLINE_HUB_SPAWN` | off | Spawn a hub when none answers (outside dev too). |
| `LEYLINE_HUB_CLI` / `LEYLINE_HUB_ARGS` | `../hub/dist/cli.js` | What to spawn. The spawned hub gets `LEYLINE_LISTEN` from the hub URL and the dev server origin added to `LEYLINE_ALLOWED_ORIGINS`. |
| `LEYLINE_HUB_NODE` | `node` on PATH | Node binary for the spawned hub. |
| `LEYLINE_DEVTOOLS` | dev only | DevTools and Reload menu items. |
| `LEYLINE_SMOKE` / `--smoke` | off | Load the renderer, check the bridge, exit with a status code. |
| `LEYLINE_HOME` | `~/.leyline` | Where the local hub's admin socket is (`hub.sock`; on Windows a named pipe `\\.\pipe\leyline-<sha256(path)[0:24]>`). |

### 3.2 Window and security

- Title bar: macOS `hiddenInset` with traffic lights at (16, 15) centred in a 44 px renderer-drawn bar, transparent window with `sidebar` vibrancy; Windows `hidden` with a `titleBarOverlay` whose colours and height the renderer sets (`setTitleBarColors`, height scaled by zoom). Window bounds and maximized state persist and are clamped to current displays.
- `webPreferences`: `contextIsolation`, `sandbox`, no `nodeIntegration`, `webSecurity`, spellcheck on.
- Navigation guard: only `app://leyline` (and the dev server URL in dev) may load; any other http(s) navigation or `window.open` goes to the system browser; webviews are refused.
- Permissions: only `clipboard-sanitized-write`, `fullscreen`, and **audio-only** `media` (dictation; the camera is never granted), and only for trusted renderer URLs.
- CSP for `app://`: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; media-src 'self' data: blob:; connect-src 'self' ws: wss: http: https:` (any hub the user adds), `object-src 'none'; frame-ancestors 'none'; form-action 'none'`. Responses add `X-Content-Type-Options: nosniff`. SPA routes fall back to `index.html`; a missing build shows a "UI not built" page.
- Renderer crash recovery: on `render-process-gone` (not clean exit) reload after 500 ms, at most 3 times per 5 minutes; the UI rebuilds all state from the hubs. Why: an idle window streaming for hours once ran out of memory and went blank.
- Every IPC call checks the sender frame URL is trusted and re-validates arguments in the main process.

### 3.3 The bridge (`window.leyline`, type `DesktopBridge`)

| Member | Behaviour |
|---|---|
| `platform`, `hubUrl` | From the main process. |
| `pairLocalHub()` | Sends `{op:"issue", name:"Leyline app on <host>"}` to the local hub's admin socket (newline-delimited JSON; only the hub's OS user can open it) and returns a client token. This is how the desktop app pairs with its own machine's hub without a code. |
| `openPathWith({action, path, line?, sshHost?})` | `open` (default app), `reveal` (Finder/Explorer), `terminal` (Terminal.app via AppleScript, Windows Terminal or `cmd`, `x-terminal-emulator` on Linux), `editor` (`vscode://file/<path>:<line>`). With `sshHost`: `editor` opens `vscode://vscode-remote/ssh-remote+<host><path>`; `terminal` runs `ssh -t -o StrictHostKeyChecking=no <host> 'cd <folder> && exec "$SHELL" -l'` (Windows hosts get `cmd /k cd /d`). Host key checking is off because the targets are the user's own hubs and a prompt would stall the window. Paths must be absolute (POSIX or Windows), ≤4096 chars, no control characters; host names are validated. |
| `pathExists(path)` | `stat` with a timeout; false when a network mount is unreachable. |
| `pathForFile(file)` | Where a dropped file is on disk (`webUtils.getPathForFile`). |
| `pickFolder(defaultPath?)` | Native folder dialog. |
| `notify({title, body?, sessionId?, open?:"inbox"})` | System notification; click focuses the window and sends `open-session` or `open-inbox`. Notifications are kept referenced until dismissed so clicks are not lost. |
| `setBadgeCount(n)` | Dock/taskbar badge, 0–9999. |
| `setZoomFactor(f)` | 0.5–2, Appearance › interface size. |
| `openExternal(url)` | http(s), mailto and other apps' deep links (`vscode://`, `obsidian://`…); refuses `javascript, vbscript, data, file, blob, about, filesystem`. |
| `revealPath(path)` | Show in file manager. |
| `onCommand(listener)` | Menu items, notification clicks and deep links arrive as `DesktopCommand`s; up to 20 are queued until React subscribes. |
| `window.{minimize, toggleMaximize, close, isFullScreen, onFullScreenChange, setTitleBarColors}` | Custom chrome. |

`DesktopCommand` union: `new-session, open-session{sessionId}, open-link{url}, open-inbox, quick-open, stop-turn, toggle-sidebar, settings, find, appearance, toggle-theme, command-palette, model-picker, effort-picker, previous-session, next-session, history-back, history-forward, sidebar-session{index}, toggle-details`.

### 3.4 Menu and shortcuts

One table (`ui/src/app/commands.ts`) drives keyboard handling in the page, mirrored in the native menu. ⌘ on macOS, Ctrl elsewhere, matched by physical key code. A command arriving from both the keyboard and the menu within 300 ms for the same press runs once.

| Shortcut | Command |
|---|---|
| ⌘N | New session |
| ⌘K | Quick open (sessions, agents, commands) |
| ⌘⇧P | Command palette only (same as typing `>` in ⌘K) |
| ⌘. | Stop the turn |
| ⌘\ | Toggle sidebar |
| ⌘, | Settings |
| ⌘F | Find in session |
| ⌘⇧L | Toggle light/dark |
| ⌘⇧M / ⌘⇧E | Model picker / effort picker |
| ⌘⇧[ / ⌘⇧] | Previous / next session in sidebar order |
| ⌘[ / ⌘] | Back / forward through sessions shown in this window |
| ⌘1–9 | n-th visible sidebar row |
| ⌘⇧D | Dictate (handled in the composer) |
| ⌘⇧↩ | Save composer text to the session backlog |

Menu extras: Toggle Details, Appearance…, Open Logs Folder, Close Window (⌘W).

### 3.5 Packaging

electron-builder: arm64 `dir` target on macOS (ad-hoc signature, no notarization, min macOS 13), a Windows `dir` target, only `en`/`en-US` Chromium locales (Windows renderers crash on start without `en-US.pak`), asar, `leyline` URL scheme registered, `NSMicrophoneUsageDescription` set. The UI build is copied to `Resources/ui`. Because the ad-hoc signature changes every build, macOS asks for microphone access again after each update. App icons are pinned by revision and hash in `build/icon-source.json`.

## 4. Web build and connecting to hubs

The same renderer is served by each hub at `/` (`LEYLINE_UI_DIR`, default the repo's `packages/ui/dist`).

Hub URL resolution (`resolveHubUrl`): `?hub=ws://host:port/acp` wins; then `window.leyline.hubUrl` (Electron); then, when served over http(s), the page's own host (`ws[s]://<host>/acp`); else `ws://127.0.0.1:7350/acp`.

Typed addresses become hub URLs: add `ws://` if no scheme, `http→ws`, default port 7350 for `ws:`, path `/acp`.

### 4.1 Pairing (client side)

Tokens are stored per device in localStorage `leyline.hubTokens` keyed by the **entry** hub URL (a relayed `…/nodes/<id>/acp` URL uses its entry hub's token).

1. `GET /auth?token=…` → `{ok}`; 404 means an old hub without pairing ("ok").
2. If not ok: `POST /pair/start {name}` → `{pairingId, code, expiresAt, nodeId?}`. Show the code and the host command (`leyline auth --otp <code>`).
3. **Approve from here**: if the device already has a connection to that hub (matched by `nodeId` or address), the UI offers to send `_leyline/pair/approve {code}` through it, so no terminal is needed. Settings › Connections also polls each connected hub for waiting devices; the code still has to be read off the new device (the hub never lists codes).
4. Poll `GET /pair/status?id=<pairingId>` until it returns the token; save it.

The local desktop app skips this entirely via `pairLocalHub()`.

Browsers need the page origin in the hub's allowed origins (`LEYLINE_ALLOWED_ORIGINS` / config `allowedOrigins`), except the hub's own interface addresses. Browsers expose a microphone only on https or localhost.

### 4.2 Mock mode

`?mock=1` (available only from the Vite dev server or a build made with `VITE_MOCK=1`; `?mock=0` turns it off) runs the whole UI against an in-memory store (fixtures for sessions, agents, bus, harness config/ops, requests, schedules, worksheets, usage). `?mock=1&dictation=1` records without a microphone and returns a fixed sentence; `dictation=fail` makes the service refuse. Build-time `VITE_MOCK=1` makes mock the default. Used for development and screenshots without hubs.

## 5. Main window layout (UI)

- **Sidebar** (resizable, ⌘\ toggles):
  - Header buttons: hide sidebar, New session, Search (⌘K).
  - **Pinned agents** row, then **Agents** section (persistent agents across hubs, New agent button, collapsed Archived group). A persistent agent's sessions are reached through the agent, never listed as sessions.
  - **Active** section: pinned sessions, in the user's order (drag to reorder; sort keys are pin timestamps, a moved pin takes its neighbour's key). New sessions start here (the hub pins them).
  - **Settled** section: everything else including archived, by last activity, paged ("show more"); the selected session is always listed even past the page.
  - Subagents and workflow agents are not top-level rows; they live under the session that started them.
  - Row: agent icon, title, state indicator (running spinner, needs-input, error), unread dot, relative time; hover card with details; with "All connections" selected and more than one hub, the hub name.
  - Row context menu: Rename, Auto-title ("Named from what the session is about"), Make active / Settle, Mark as read/unread, Reveal folder (desktop), Copy session ID, Continue in…, Restart harness ("Picks up new skills and MCP servers"), Archive/Unarchive, Delete session… (confirm).
  - **Footer**: Inbox entry with count, connection menu (All connections or one hub, each with a status dot, link state and reason; warning when a harness login is lapsing; Settings…), accounts/plan-usage summary.
- **Main area**: Home (new session), a session, an agent, the Inbox, a worksheet, or Settings. The window hash encodes the view so reloads restore it: `#s=<session>&h=<hubUrl>`, `#a=<agent>`, `#w=<worksheet>`, `#inbox`, `#settings=<section>&hub=<url>`.
- **Quick switcher** (⌘K): sessions (rendering capped, typing narrows), agents, commands, settings sections (by keywords); `>` prefix lists only commands.
- **Hub banner**: when the hub of the session in view will not connect, show pairing if that is what is missing, else what failed, how to start the hub, and Retry. Dismissable.
- **Error boundary** with a Reload button.
- **Touch devices**: on iPad/iPhone browsers (and the iPad web-wrapper app, which reports its own `navigator.platform`) views do not auto-focus their text box on open, so the on-screen keyboard does not cover the page; desktops still auto-focus.
- **In-page commands**: a `leyline://` link clicked inside a message dispatches the same `DesktopCommand` the menu would (a `leyline:app-command` window event), so links work identically in the browser and the desktop app.

## 6. Session view

Order top to bottom: header (title, hub name, harness, details toggle), transcript, permission/question cards, backlog tray, composer. An optional right **details panel**.

### 6.1 Transcript rendering

- **Streaming**: agent text is revealed a character at a time at a pace that speeds up with the backlog, and newly added text fades in (a `.stream-fade` span, never wrapped around whitespace-only text because it breaks Markdown tables). Open thoughts stream the same way.
- **Markdown**: GFM, Shiki syntax highlighting (plain first, coloured once the grammar loads, so nothing moves), Mermaid diagrams drawn only after the message finishes streaming, with a toggle to source and an error view.
- **Turn collapsing** (Codex style): once a turn finishes, everything between the prompt and the final agent message folds into one "Worked for …" row. Mid-turn user messages (steering) stay visible after that row. ACP history has no turn markers, so turns are inferred: a turn ends with an agent message or a turn end seen live; `/compact` is a turn of its own.
- **Tool calls**: consecutive calls fold into a summary ("Edited 3 files, ran 2 commands"). By kind: `edit` → unified diff with line numbers; `execute` → command + live output + exit code; `read`/`search` → compact rows; MCP → server/tool name with collapsible JSON and image results; anything else → name + collapsible JSON. Running calls show elapsed time; finished commands keep their duration. Delegated subagents (`delegate_task`) render as a subagent row linking to the child session. Generated images (tool items with `output: true`) show full size after the turn's answer; working images stay as thumbnails.
- **Hub envelopes**: messages from other sessions (inter-session `send_message`) and "background work finished" reports render as distinct cards, not as user text.
- **Queued prompts**: a prompt sent during a running turn is held visually at the bottom, marked queued, and moved to where it takes effect when the turn ends (the store echoes immediately, which would otherwise split the streaming answer).
- **Paging**: long sessions render a window of rows; scrolling near the top reveals more or fetches older history from the hub.
- **Find (⌘F)**: searches the rendered transcript only, painted with the CSS Custom Highlight API (no DOM mutation, so streaming is unaffected); Enter/⇧Enter step, Esc closes. Electron's `findInPage` is not used because it cannot be scoped.
- **Path links**: path-like text becomes a link once the hub confirms the path exists (`statPaths`, checked on first hover). Actions: open, reveal, terminal, editor (desktop), else copy and pin. Remote hubs' paths open through a **mounted path** mapping if one matches (longest prefix), else over SSH. `leyline://` links navigate in-app.

### 6.2 Message actions

- Copy (buttons stay inside the hover area and are keyboard reachable).
- **Reply**: quote a message (Telegram style) shown over the composer until sent; long quotes are cut.
- **Quote selection** inside one agent message → insert as `>` lines into the composer, or **start a thread**.
- **Threads** (side conversations): `createThread(sessionId, quote)` forks a child session with the quote prefilled; the details panel lists open threads first; a thread can be resolved, optionally with a summary back to the main session. Only ordinary sessions with a finished turn and a harness that supports fork can start threads.
- **Edit** a past user message = rewind to before it and resend the edited text (`rewindSession`, then prompt). **Fork** from a message = new session branched there, with the text as a draft. Both only when idle and the harness advertises the capability.

### 6.3 Permission card, question card, secret card

- **PermissionCard**: the blocked tool call (its diff or command) and one button per ACP option (`allow_once`, `allow_always`, `reject_once`, `reject_always`).
- **QuestionCard** (form elicitation: Claude's AskUserQuestion, Codex's request_user_input, MCP forms): message, then each field: single choice as buttons, multiple choice as toggles, text, number, yes/no; fields Codex marks secret (`_meta.codex.isSecret`) are masked. Submit or Skip. An **"Other"** box takes the user's own words and a typed answer alone is a valid submission. How "Other" maps depends on the adapter: a companion field (`question_<n>_custom` for Claude; a `user_note` field plus the "None of the above" choice for Codex; `q<n>_other` for Antigravity) or inline (the typed text becomes the field's value).
- **SecretCard** (`request_secret`): masked input with show/hide; the raw value stays inside the card's local state (no draft, no store) until its single response; the card shows where the hub will save it.

### 6.4 Composer

- Auto-growing textarea. Enter sends; ⇧Enter newline. While a turn runs, a send **steers** (joins the running turn where the harness supports it) or queues. Send while dictating finishes the recording first.
- Pickers from the session's `configOptions`: model, effort, mode inline; other options (fast mode, agent profile…) in a settings popover. Plan-only options are hidden (Codex collaboration mode; "plan" removed from Claude/OpenCode mode lists). Permission-skipping modes are shown in amber. Models can be pinned in the picker; the button shows the model behind "Default (recommended)". When the hub has complexity levels (Settings › Complexity), the model picker also offers the levels: picking one applies that tier's harness, model and effort, and the picker shows which level the current settings match ("Custom" when none).
- Usage ring: context used/size; clicking it compacts the context (if allowed now).
- Toggles: **Orchestrate** (agent plans substantive work as workflows), **Swarm** (agents may recruit helpers), **Incognito** (the session gets the hub's incognito instructions instead of the Irminsul README).
- Menus: `/` slash commands (prefix matches first), `@` mentions (the session's files from the details panel and other sessions of the hub; on Home only sessions), `!` Irminsul documents and `$` Irminsul skills (only when the harness registers Irminsul). Mentions are sent as resource links.
- Attachments: pasted/dropped images (ACP `image` blocks); text files up to 1 MiB embedded as `resource` blocks; pastes over 32 KiB become an attachment; binary non-image files are refused. Dropping on the "path" target sends file paths instead (the agent reads them in place).
- Prompt history: ↑/↓ in an empty composer recalls earlier prompts of this session.
- **Drafts** per session (and "home") in memory, mirrored to localStorage (50 drafts max, 100k chars, 400 ms write delay). Transient drafts (a "Continue in…" prefill) are never persisted.
- **Backlog tray** (⌘⇧↩ saves): messages set aside per session on the hub. Nothing auto-sends; Send does, or the agent pulls items on request via its `backlog_list`/`backlog_pull` tools. Pulled items stay dimmed as "read" until deleted (or "Clear read"); editing makes them unread. A sent item names itself in the prompt (`_meta.leyline.backlogId`) and the hub removes it when its turn starts or it is steered in; until then it shows queued and cannot be re-sent or edited.
- Dictation (section 10).

### 6.5 Details panel

Pinned files, folders and links (agents can pin through MCP; link pins show favicons; pins can be edited and reordered), files the session's tool calls touched (newest first, "Show more" paging), background work (Leyline subagents, harness background shells/subagents/monitors; running first; Stop; elapsed time), threads, and scheduled tasks for the session (compact list). Workflow runs appear here with their phases and agent rows, and can be stopped (see [02 §6.3](02-agent-tools-and-orchestration.md#63-execution-model)). The panel still has Approve/Reject controls from an earlier workflow-approval step; current hubs start workflows without approval ([02 §6.1](02-agent-tools-and-orchestration.md#61-tools)), so a replica can omit them.

### 6.6 Home (new session) and "Continue in…"

A large composer: pick hub, agent (harness), model/effort/mode, and folder (default: no project, the hub makes a scratch folder; or a recent folder; native picker on the local host; `_leyline/fs/list_dirs` browser on remote hosts), then type the first prompt. Submitting creates the session and sends the prompt.

"Continue in…" (session menu) opens Home prefilled with the old session's folder and a handoff prompt telling the new agent to read the old session with the `read_session` MCP tool (`session_id`, `last_n` ≤50, `node` for another hub). If the chosen hub cannot reach the old session's hub (cluster links can be one-way), the recent messages are embedded instead. The user can edit everything and pick any hub/harness.

## 7. Inbox, requests and worksheets

**Inbox** (sidebar footer, `#inbox`, `leyline://request/<id>`): merged across every connected hub, in order: worksheets (open and changed-since-submit first), requests to the user (open ones with answer controls, then resolved), then info messages to `@user`, newest first. Opening a message marks it read on the hub that keeps it; its sender session opens from it.

**Requests** (`request_user` from agents, [02 §8.1](02-agent-tools-and-orchestration.md#81-request_user-request_withdraw-request_list); protocol `_leyline/requests/<op>`, `list|get|answer|decline|dismiss`, change notification `_leyline/requests/changed`). `UserRequest`: `id, created_at, hub, from{node, node_id?, session?, agent?, handle?, title?}, title (≤200), details (Markdown ≤32 KiB), choices[{id,label,description?}] (2–8) | null, input{placeholder?, multiline?} | null, urgent, status: open|answered|declined|withdrawn|dismissed, answer{choice?, choice_label?, text?, comment?, reason?}, resolved_at, answered_by, withdraw_reason, delivery_error?, delivered_at?`. UI: choice buttons or a text field plus an optional comment; Decline needs a reason; Dismiss closes without telling the requester. The answer reaches the agent as a new turn wrapped in `<leyline-request-answer>`. Only hubs whose bus status reports request counts are queried. A persistent agent's Requests tab shows the same for that agent.

**Worksheets** (a page of decisions an agent prepares, [02 §8.3](02-agent-tools-and-orchestration.md#83-worksheets-a-batch-of-decisions); protocol `_leyline/worksheets/<op>`):
- Data model: `Worksheet {id, hub, from, title, status: open|submitted|closed, progress{decided,total}, created_at, updated_at, submitted_at?, submissions, dirty, close_reason?, revision, intro?, sections[{id, title, intro?, items[]}], answers{itemId: WorksheetAnswer}}`. Item: `{id, title, body?, kind: single|multi|text, options[{id, label, description?, images?[]}], recommended?[], recommended_text?, reasoning?, placeholder?, layout?: grid|list}`. Answer: `{choice?[], text?, note?, other?, other_images?[], updated_at?}`. An item counts as decided if it has a choice, text, other text or other images (a note alone does not).
- Ops: `list, get, answer{id, answers: {itemId: answer|null}}` (null clears; saves at once; a submitted sheet becomes dirty), `upload{id, mime_type, data}` → asset id (user-pasted images), `asset{id, asset}` → base64 (images go through the hub so they work across relays and under the desktop CSP), `submit`, `dismiss`. Change notification `_leyline/worksheets/changed {worksheet, open}`.
- Limits: title 200, text 32 KiB, 2000 items, 64 options per item, 8 images per option, 12 MiB per image, 512 MiB per worksheet.
- UI: a full page with room to read; per-section "accept the recommendations"; recommendation and reasoning shown per item; option cards in a grid when they have images; typing saves after 700 ms; can be left and resumed on any device; Submit (and re-submit after changes) sends the answers to the agent as a new turn (`<leyline-worksheet>`), or into a persistent agent's inbox.

## 8. Notifications (desktop and browser)

Per-viewer setting `notifyMode` (localStorage): `off | notifications ("Alerts", default) | sound | both`.

Session events come from comparing each session's state between two looks at the hub lists (so sessions not open in this window count):
- `needs_input`: became `needs_permission`. Body "Needs permission: <tool call title>".
- `finished`: busy → idle. Body: first line of the last agent message (≤160 chars) or "Turn finished".
- `failed`: busy → `error`. Body: the error.
- Rules: nothing for a session seen for the first time, nor on a hub that was not open at the previous look (a reconnect replaces every state). Subagents only report permission asks, attributed to the root session that started them (an open thread counts as its own session). A persistent agent's sessions never report finished turns (their news comes through chat/inbox). Nothing for the session the user is viewing in a focused window.
- Delivery: desktop `bridge.notify` (click opens the session), browser Notification API, and/or a WebAudio sound (no files: "done" rising two notes, "input" falling three; audio unlocks on the first user gesture).

Inbox events: a new open request or a new `@user` message on any hub notifies with the sender (`@handle` or session title) and its title/first line; urgent ones play the "input" sound; click opens the Inbox (or a message's session). Items present at startup or after a reconnect are not announced. More than 3 at once collapse into "N new messages and requests". Suppressed while the Inbox is in view in a focused window. Persistent-agent chat messages notify similarly.

**Badge**: count of sessions with `needs_permission`, plus unread sessions that the sidebar lists (not archived, not subagents, not persistent agents'), plus open threads with an unread reply. Desktop: dock/taskbar badge. Browser: favicon badge and title.

## 9. Settings page (⌘,)

One page with its own sidebar; the hub picker at the top selects whose harness settings are shown. Sections:

- **Appearance**: theme System/Light/Dark (⌘⇧L), font, transcript and code text sizes, interface zoom (desktop), notification mode.
- **Connections**: every hub, direct or relayed (through which entry), state and version; Reconnect, Retry cluster link, Restart hub, Remove; cluster nodes no connection reaches; Add connection (pairing, section 4.1); Approve device (pending pairing codes); **Mounted paths** per hub (remote folder → local folder, stored on this machine only, keyed by the hub's node id).
- **Accounts & updates**: harness accounts and plan-usage limits with a projection bar (used, projected to reset, spare or over; no projection before ~15% of the window has elapsed), then a hub × harness grid of installed/latest versions and login state, with Upgrade (one hub or all lagging) and Log in (device code or sign-in URL, including on remote hubs) and their job progress.
- **OpenCode usage**: token/cost statistics.
- **Event bus**: per-hub stream link status and position, subscriptions, schedules, event log, stream view, event types, webhooks (Phloem; see section 13).
- **Instructions** also holds the hub's **incognito instructions** editor (the text incognito sessions get instead of the Irminsul README).
- **Harness settings** (one hub's copy, cluster-wide or hub-local, edited and applied after a per-file diff review): Instructions, MCP, Models (defaults, title generation), Permissions, Providers, Behavior, Compaction (auto-compaction timeouts/thresholds), Model lists, Complexity (task levels → model/effort tiers), Permission review, Dictation, Edit files (raw config files with backup/rollback). Semantics: [01 §9](01-architecture-and-sessions.md#9-harness-settings-across-hosts-harness-config).

The command palette indexes every section by keywords.

## 10. Dictation

Speech to text into the composer; it never sends by itself.

- **Control**: a microphone beside Send in every composer (session, Home, persistent agent chat). Click to start (turns into a red stop square), click to stop; a spinner while transcribing. ⌘⇧D: a tap toggles; held >300 ms it records until released. Escape or the ✕ discards. Level bars show the mic hears you: in place of the empty text field, or in a floating pill over a draft that has text (which stays editable).
- **Insertion**: at the caret, replacing a selection, adding a space where words would otherwise run into neighbouring text.
- **Limits**: auto-stop and transcribe at 300 s; clip ≤10 MB (decoded).
- **Errors**: unreachable/refused service shows why and keeps the clip for Retry; empty result shows "No speech heard" for 2.5 s.
- **State machine** (`useDictation`): `idle → starting → recording → transcribing → idle`, with `error`, `canRetry`, `note`; `available` is false when the hub has no `dictation` info (old hub) or there is no recorder, and then no control is shown.
- **Recorders**: Electron and secure-context browsers use `MediaRecorder` (Opus in WebM). The iPad web-wrapper app ("Leyline HD") exposes a native recorder through `window.webkit.messageHandlers.leylineDictation.postMessage({op: "start"|"level"|"stop"|"cancel"})` returning `{audio?, mimeType?, level?}` (AAC in M4A). Plain-http browsers have no microphone; the control is hidden.
- **Hub contract**: `_leyline/dictation/transcribe {audio: base64, mimeType}` → `{text}` (trimmed, empty if no speech), sent to the hub that owns the composer (works through relays). The hub posts to `<baseUrl>/audio/transcriptions` (OpenAI-compatible: `file`, `model`, `response_format=json`, optional `language`, optional bearer key) and returns `text`. Clips are not stored.
- **Provider setting**: `DictationInfo {baseUrl, model, language?, apiKeySet, custom}`; `_leyline/dictation/set {settings: {baseUrl, model, language?, apiKey?} | null}` (`apiKey: ""` removes it, absent keeps it, `null` resets to defaults). One cluster-wide setting (gossiped, newest edit wins), stored in each hub's database; the key is never returned. The built-in default is a self-hosted speech service running NVIDIA Parakeet TDT 0.6B v3 (`model: "parakeet-tdt-0.6b-v3"`, base URL `https://<speech-service.your-domain>/v1`); set your own.

## 11. Browser integration

Browser control is a separate project (a per-machine daemon plus a Chrome extension over native messaging, serving an MCP server on loopback). Leyline's side is in the hub; the clients show nothing special.

- When the daemon is installed on the host, every session gets a second HTTP MCP server, `browser`, at the hub's own `/mcp/browser` with the same bearer token as the `leyline` MCP server.
- The hub proxies each JSON-RPC message to the daemon and, on tool calls, adds headers: session id, session title (names the Chrome tab group; "<Harness> session" before auto-titling) and access level (`read-only` for the lowest-rank mode, e.g. plan/read-only). It does this per call because ids are unknown at `session/new`, OpenCode shares one MCP server per folder, and titles/modes change. If the daemon is down, tool calls return an error result.
- At each turn end (only for sessions that used a browser tool since hub start) the hub posts `/sessions/<id>/turn-end`; the daemon closes the session's unmarked tabs and releases claimed ones. A forgotten session gets `DELETE /sessions/<id>`. The per-call headers are the session id, the URL-encoded title and `full` or `read-only` access.
- One browser route: the hub disables the harnesses' own browser features (Claude's Chrome integration; Codex's browser-use features and bundled Chrome/browser plugins). User-configured MCP servers are untouched.
- No cross-hub browser: a session can only drive the browser on its own hub's machine. Hosts without the daemon get no `browser` server.

## 12. Deep links

Canonical format and parser rules: [02 §12](02-agent-tools-and-orchestration.md#12-leyline-deep-links). `leyline://session/<id>`, `leyline://agent/<handle>` (leading `@` allowed), `leyline://request/<id>`, `leyline://worksheet/<id>`, each with optional `?hub=<cluster name>`. Session ids keep their `:`; whitespace, `/ ? # % &` are percent-encoded. Without `hub`, every connected hub is searched; a session no hub lists opens on the current/primary hub. Agents write these in replies and messages (the hub tells each session its own link in a `<leyline-note>`), the OS hands them to the desktop and iOS apps, and Markdown links in the transcript navigate in-app. `isExternalLink` defines which other schemes are openable (any scheme of ≥2 chars except the unsafe list), so Windows paths like `C:\work` are not links.

## 13. Phloem (event ingress) and its UI

Phloem is not a client. It is the small Node 24 service that puts events onto the event stream (NATS JetStream stream `EVENTS`, subjects `events.<type>`, 90-day retention): it authenticates publishers (admin, per-hub `phb_…` tokens, human `phh_…` tokens; sha256-hashed), validates each event against a schema registry (JSON Schema 2020-12, additive-only changes per version), deduplicates by event id/`dedupe_key` for the whole retention period, receives webhooks (`POST /hooks/<id>` with bearer or HMAC secret and an optional sandboxed QuickJS transform), and polls Gmail (read-only OAuth with PKCE) into `email.received` events. Hubs read the stream with one durable pull consumer each, run each persistent agent's sandboxed filter script, and write agent inbox rows. The hub side (consumer loop, filters, inbox, nudges) is in [01 §12](01-architecture-and-sessions.md#12-agents-events-on-the-home-hub-events) and the container image in [03 §14](03-cluster-and-operations.md#14-phloem-container-dockerfile); this section is the only spec of the service itself. For the clients what matters is:

- Package entry points used elsewhere: `@leyline/phloem/client` (`PhloemIngressClient`, fetch only), `@leyline/phloem/sandbox` (the QuickJS sandbox and filter contract, used by hubs), `@leyline/phloem/nats` (consumer helpers).
- The clients' **Settings › Event bus** and each persistent agent's Subscription/Inbox/Schedules tabs are the UI for it: hub link status, positions, gaps and outbox, ingress health, subscriptions and filter tests/replays, schedules, the event log and stream view (through one hub), event types and webhooks (through one hub's operator token).

## 14. Persistent agents in the clients

(Agent semantics are in [01 §11](01-architecture-and-sessions.md#11-persistent-agents-persistent-agents); scheduled-task semantics in [02 §7](02-agent-tools-and-orchestration.md#7-scheduled-tasks); this is the UI.) An agent page has one toolbar (name, avatar, state, home hub, actions: pause, resume, restart in…, archive, unarchive, delete) and three views: **Chat** (default; a message-app conversation kept by the home hub apart from the transcript: bubbles grouped by sender and day, typing dots, one-line composer with dictation; the agent answers with its `chat_send` tool; inbox items it created are previewed with an Open button), **Transcript** (the active session; earlier sessions of its chain are read-only), and **Settings** tabs (overview with editable name/handle/avatar, charter, sessions, inbox, requests, subscription, schedules). New agent dialog derives a handle from the name ("Mail triage" → `mail-triage`) and picks harness/model/effort/mode. Scheduled tasks: an editor with every-N minutes/hours/days, daily, weekly, monthly or cron, showing the meaning in words and the next three runs in the chosen time zone (croner); a task has name, schedule, end time (required for a session's task), prompt and an optional gate script; list shows last outcome ("Fired 5m ago", "Skipped (exit 1)…"), with edit, enable/disable, run now, delete.

## 15. iPhone and iPad app (SwiftUI)

Native client for iOS/iPadOS 26.1+. On iPhone the sidebar slides away and a conversation fills the screen; on wide iPad windows the sidebar stays and a resizable inspector can dock beside the conversation. Resizing keeps place and drafts.

### 15.1 Code layout

| Part | Contents |
|---|---|
| `LeylineRPC` (Swift package) | JSON-RPC 2.0 over a text transport: framing, requests, notifications, requests from the peer; `URLSessionWebSocketTask` transport; an HTTP streaming transport (below); backoff. |
| `LeylineKit` | One hub: `HubConnection` (ACP `initialize`, `_leyline/watch_sessions`, reconnect, ping every 25 s with 10 s timeout, 30 s request timeout; a 401 means "pair again" and stops retrying), typed `_leyline/*` methods, models, pairing, push payloads, sessions/agents APIs, the transcript reducer, `LeylineLink` parser (same rules as the TS one), notification categories, watch link payload. |
| `LeylineMarkdown` | Block Markdown parser and view (tables, code with syntax colours). |
| `LeylineFixtures` | An in-memory hub cluster (an entry hub relaying a second node, plus a third) for unit tests, UI tests and screenshots; launch with `-LeylineFixture inbox` or `empty` (Debug only). |
| App target | `AppModel` (paired hubs, one connection per node, relays through entry hubs), `InboxStore`, `SessionsStore`/`AgentsStore`, `ChatController` + `TranscriptLayout` (turn collapsing), `PushController`, notification actions, views. Colours only from one `Theme.swift`. |
| Bundled JS | Croner 10.0.1 (cron previews in JavaScriptCore; the hub owns the real schedule) and Mermaid 11.17.2 (diagrams rendered to images in a restricted WebKit view), both pinned by SHA-256 with their MIT licenses. |

Project generated with XcodeGen (`project.yml`): app target with `aps-environment` entitlement, `UIBackgroundModes: [remote-notification]`, `leyline` URL scheme, local-network and microphone usage descriptions; a watchOS app target; unit and UI test targets for both.

### 15.2 Connecting and pairing

Hubs are added by address. On a home network a hub is reached over plain http by mDNS name or private IP (bare address → port 7350; hubs listen on `[::]` because mDNS names resolve to IPv6 first); anything else needs https (for example a Tailscale-served name: `tailscale serve` terminating TLS and proxying to the hub on loopback, tailnet only, never Funnel). Pairing uses the same `/pair/start` → code → approve → `/pair/status` flow; codes are approved on an already trusted client (Settings › Connections) or with `leyline auth --otp` on the host. Tokens live in the Keychain ("after first unlock, this device only") and are sent as `Authorization: Bearer`. A native app sends no `Origin`, which the hub accepts. Relayed nodes are reached at `/nodes/<nodeId>/acp` on an entry hub. The app initializes with `clientInfo.name` "iPhone" so answers are attributed. Sessions lists are requested with `_meta.leyline.compact: true` so the hub truncates long delegated task texts to 280 chars.

### 15.3 Features

- **Inbox**: messages, requests, waiting permission prompts and agents' questions, merged across hubs (`_leyline/permissions/list`, `_leyline/forms/list`, requests and user inbox). Question screen: single/multiple choice, free-text "Other", text, comma/line separated lists, locale-aware numbers, yes/no, Codex secret questions as secure fields; Submit stays disabled until every answer fits the schema (length, pattern, range, item count, no duplicate choice) with a hint under the field. **Secret requests** have a secure field with show/hide, Save or Decline; the value is sent only as the answer to the hub's `elicitation/create` (on Save the app opens the session so the hub re-offers it), never via `_leyline/forms/answer`. Requests can be dismissed (swipe or screen). Message/request screens have a reply field in the bottom accessory; a reply to a request carries a `leyline://request/<id>` link; a refused reply goes back into the field with an alert. Unknown statuses show as closed.
- **Sessions**: plain sessions of every hub (pinned first in the hub's shared order; archived under a collapsed entry with a count; agent sessions, subagents and workflow runs never listed); search; new chat (hub, folder: no project / recent / typed with suggestions, harness and options, Orchestrate, Incognito, first prompt). Launch shows each hub's cached sessions (marked not running until the hub says otherwise), then pages in progressively. Long-press menu mirrors the desktop (Rename, Pin, Reorder pins with drag handles using the same sort-key rules, Mark read/unread, Copy ID, Continue in…, Archive/Unarchive also by swipe, Delete with confirmation).
- **Chat**: desktop content rules (finished turns collapse, tool calls fold, permission and question cards including for child sessions, plan-only options hidden) in a messaging layout: user bubbles right, agent replies full width. Composer card: "+" (photos, several at once, scaled to 2048 px long edge and sent as JPEG `image` blocks; camera; Files: text inline as `resource`, other files ≤10 MB uploaded with `_leyline/files/upload` and sent as `resource_link`; "Save for later" to the backlog), a model chip ("<model> <effort>"), send. With hub complexity levels the chip opens a popover with the model row and a Low/Medium/High/Max slider that applies that level's model then effort (another harness's level only in a new chat); otherwise it opens the Select model sheet (models, effort, other options, Orchestrate and Incognito). One suggestion list above the composer for `/`, `@` (persistent agents and sessions, sent as `leyline://` links), `!` and `$` (Irminsul, when available). Queued messages wait at the bottom marked "Queued"; Stop or a failure puts them back in the composer. Per-chat composer state (text, files, picked links) survives switching chats; text survives relaunch. Long-press a message to copy or reply; long-press an answer to select text or start a quoted thread; long-press a prompt to fork or rewind-and-resend (with confirmation). "…" menu: context used and cost (tap to compact when the harness has `/compact`), Details (pins, "Pin a link", background work, touched files), Restart harness, Reload. A quiet line says when the chat's hub is disconnected. Search covers earlier turns and folded tool details. Hub folders can be mapped to a Files location to open artifacts locally.
- **Dictation**: mic before Send in every composer on hubs that report `dictation`; mono AAC ≤300 s to `_leyline/dictation/transcribe`; same insertion, retry and level-bar rules as desktop; ⇧⌘D with a hardware keyboard. Components: a recorder (and a fake for fixtures), a per-draft controller state machine, views.
- **Agents**: open in chat; avatar opens details; transcript follows the active session; create/configure, edit profile, photo and charter, notes, previous sessions and handoffs, pause/restart/archive/delete; inbox marking, nudges, quiet hours; test subscriptions, compare workspace vs active filter scripts, apply, replay events. Failed messages and their files are kept for retry.
- **Settings**: approve pairing requests, manage connections and hub restarts, harness sign-in and updates, account limits, OpenCode usage, appearance, notifications, text; harness settings with staged config and per-file diff review before applying to selected hubs, raw files with revision checks, incognito instructions, compaction, model lists, complexity, permission review; dictation provider. Field definitions for harness settings are generated from the Leyline repo by a sync script.
- **Event bus**: status, subscriptions, schedules, event log, types, webhooks, stream.
- **Scheduled tasks** with their session or agent: create, next-run preview in a chosen time zone, recent runs, edit, pause, run now, delete.
- **Keyboard (iPad)**: ⌘K quick open, ⇧⌘P commands/settings, ⌘N new chat, ⌘[ / ⌘] back/forward, ⇧⌘[ / ⇧⌘] cycle active sessions, ⌘1–9, ⇧⌘M / ⇧⌘E model/effort, ⌘F find, ⌘. stop, ⇧⌘D dictation.
- **Deep links**: the `leyline` scheme opens the app; a persistent agent's session link opens the agent.

### 15.4 Push notifications

The hub side (relay contract, what is pushed, dismissal, methods) is canonical in [03 §9](03-cluster-and-operations.md#9-push-notifications); the table and payload below repeat it from the phone's point of view. Pipeline: the hub that owns an item pushes it through a small push relay service (an APNs sender with a per-hub client token; one-way, it never sees taps). The phone answers through the owning hub over the normal connection, directly or relayed.

- Registration: after the first hub is paired the app asks for notification permission, registers with APNs, and calls `_leyline/push/register {token (hex), environment: "development"|"production", name?, platform?}` on every reachable hub whenever its connection opens (idempotent; the relay's device registry is per app, so one registration reaches all hubs' pushes). `development` for Xcode builds (APNs sandbox), `production` for TestFlight/App Store. Before removing a hub the app unregisters (`_leyline/push/unregister {deviceId}`).
- What is pushed (category, thread, collapse id, interruption level):

| Item | Category | Thread | Collapse id | Level |
|---|---|---|---|---|
| message to `@user` | `LEYLINE_MESSAGE` | `inbox` | `msg-<message_id>` | time-sensitive if urgent, else active |
| request opened | `LEYLINE_REQUEST` | `inbox` | `req-<request id>` | same |
| permission prompt | `LEYLINE_PERMISSION` | `session-<id>` or `agent-<id>` | `perm-<request id>` | time-sensitive |
| form (question / secret) | `LEYLINE_QUESTION` | as above | `form-<request id>` | time-sensitive |

  Title: `@handle` for a persistent agent (and its child sessions), else the session title. Body: first non-empty line, request title, `Needs permission: <tool>`, the form message (or "Asks a question"), or `Needs a secret: <label>`; whitespace folded, ≤200 chars. Collapse ids must fit APNs' 64 bytes, which is why they use the hub-made ULID request id rather than session ids. The payload's `data` carries `kind, node, hub, agent?, handle?` plus per kind: message `id, message_id, urgent`; request `request_id, urgent, choices[{id,label≤60}] | input:true`; permission `session_id, request_id, tool_call_id, options[{optionId, name, kind}]`; question `session_id, request_id, secret?`. Never a secret value.
- Notification buttons (categories registered identically by the phone and watch apps): permission → Approve (auth required) / Deny; message → Reply (text input, auth required) / Mark as Read; request → Open (foreground); question → no buttons, tap opens it. Approve/Deny call `_leyline/permissions/answer {sessionId, requestId, optionId|null}` (first answer wins; `answered:false` = no longer pending). Forms are answered with `_leyline/forms/answer {sessionId, requestId, action, content?}`, validated by the hub against the schema; a secret form is never accepted there.
- Dismissal: when an item is handled anywhere, the owning hub sends a dismiss with the same collapse id and the app removes the delivered notification (message marked read, request resolved, prompt/form answered, cancelled or withdrawn). The hub remembers the last 2000 dismissed ids; a dismiss waits for an in-flight push of the same id. Open requests are pushed once, not again after a hub restart.
- Push never blocks: 5 s timeout to the relay; failures are logged only. Push is off on a hub unless configured (`notify.url` + `notify.tokenFile` in the hub config, or `LEYLINE_NOTIFY_URL` / `LEYLINE_NOTIFY_TOKEN_FILE`; the token file is re-read after a 401). `_leyline/push/status` reports `{enabled, url, problem?}`; without config, push methods other than status fail with "push is not set up on this hub".
- The app reloads pending permissions/forms whenever a `_leyline/session_state` arrives for a session (the hub re-sends it on any prompt add/remove), and on open, since notifications may have been missed.

### 15.5 Testing and delivery

`scripts/check.sh --release` (default) runs the package suite, every iOS unit test, all watch tests and ten iPhone UI workflows (pairing, answering an inbox question, starting a chat, attachments and model change, a scheduled task, quick open, quoted threads, session links, approving a push, dictating); a missing or skipped workflow fails the release. `--full` adds long transcripts, the remaining settings and notification actions. Push is tested with `xcrun simctl push` payload files and the fixture hub's call log. Fixture switches: dictation service failing once, hubs without dictation, microphone denied. Delivery is TestFlight only; never install on physical devices directly.

## 16. Apple Watch app

- **Hubs from the phone**: the iPhone sends its paired hubs (`WatchHubLink {id, name, baseURL, nodeId?, token}`) as a WatchConnectivity application context under key `hubs`; the watch stores them in its Keychain and asks (`"hubs?"` message) whenever it has none. Relayed nodes are found the same way as on the phone.
- **Transport**: watchOS apps may not open WebSockets, so the watch speaks ACP over **Streamable HTTP**: `POST /acp` with `initialize` and no connection id returns the response and an `Acp-Connection-Id` header; later messages are `POST`s with that header (202), and everything the server sends arrives as `data: <json>` server-sent events on a `GET` stream (`Accept: text/event-stream`); messages that name a session also carry `Acp-Session-Id` and that session's traffic comes on its own `GET` stream; `DELETE` closes. The watch does not subscribe to broadcasts; it polls every 8 s while on screen.
- **Screens**: two pages turned with the crown: what needs the user (approvals and questions first since a session is blocked on each, then requests, then messages) and what the sessions are doing (running, waiting, asking, plus pinned ones at rest; per session its approvals, questions, subagents and background tasks, running children first, at most 8). Answer views: request (pick a choice, dictate an answer, or decline with a quick or dictated reason), permission (one button per option), question (tick choices, switch, type or dictate, "Other"), message (read once opened). A hubs footer shows each hub's connection state. Always dark, the phone's palette.
- **Notification actions on the watch**: with the watch app installed, watchOS shows a mirrored iPhone notification's buttons from the watch's categories and delivers taps to the watch app, which carries out Approve, Deny, Mark as Read and Reply itself, over the open connection or a short-lived one (direct to a paired hub, or relayed through the first one).

## 17. Planned and not yet built

From the project plan and backlog at this revision:

- **(planned)** A `leyline run --agent <id> --cwd <dir> "prompt"` CLI command and a stdio↔WebSocket ACP bridge so editors (Zed and other ACP clients) can use a hub.
- **(planned)** Manual exit checks still open: continuing sessions started in each harness's own CLI/app; two windows plus a browser driving one session; killing an adapter mid-session; reboot recovery; Electron "open in Finder/Terminal/VS Code" verified by hand.
- **(planned, cleanups)** The hub appends a mid-turn message immediately and the UI reorders it (`queued.ts`); no CORS headers on `/healthz`; the hub log is not rotated; the hub's service definition pins the current Node path; remote browser origins by DNS name must be added to the allowed-origins list by hand.
- **(planned)** The desktop CSP comment notes remote hubs' origins were meant to be added explicitly; today `connect-src` allows any ws/wss/http/https.
- Backlog items at this revision are all marked done (raw config editing, streamed thought fade, auto-compaction, compact button, harness settings groups, harness versions and logins, OpenCode permission modes, OpenCode steering, foreground tool timers, blank-screen fix, the rename to Leyline, folder grouping removed, `@` mention scope, copy button, handoff, no source control, secret cards, hub names in headers, SSH host-key checking for Terminal launches, the Settings page, mounted paths).
