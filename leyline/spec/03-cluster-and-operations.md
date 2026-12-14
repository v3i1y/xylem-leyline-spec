# Leyline cluster and operations

This part covers how Leyline hubs run on several hosts and link into one cluster over SSH, how clients pair with and reach them, and how a hub is installed, restarted, rolled out and kept healthy. A hub is a Node.js process (one per OS user per host) that runs coding-agent harnesses as ACP adapters. The cluster lets one client, and the agents on one hub, use every other hub that SSH access reaches, without opening any new network trust.

Session handling, harness settings and persistent agents are specified in [01-architecture-and-sessions.md](01-architecture-and-sessions.md); the Leyline MCP tools and workflows in [02-agent-tools-and-orchestration.md](02-agent-tools-and-orchestration.md); clients in [04-apps-and-ui.md](04-apps-and-ui.md). This file only describes their cross-hub and operational behavior. It is canonical for listeners, origin policy, auth, the admin socket, CLI, logging, push and the restart drain; [01 §3](01-architecture-and-sessions.md#3-the-hub-process) summarizes the same hub process. Feature checklist: [../FEATURES.md](../FEATURES.md).

Host roles used below are generic: `<mac-hub>` (a laptop or desktop Mac, usually the entry hub), `<windows-hub>` (a Windows workstation), `<gpu-node>` (an always-on Linux server).

---

## 1. Process layout and endpoints

### 1.1 Home folder

Everything a hub owns lives in `LEYLINE_HOME` (default `~/.leyline`):

| Path | Purpose |
|---|---|
| `config.json` | Optional settings file (JSON object; every field optional). |
| `env` | `KEY=VALUE` lines read by the Linux systemd unit (`EnvironmentFile=-%h/.leyline/env`) and the Windows runner, before each start. |
| `hub.db` | SQLite: sessions, paired clients (`clients`), cluster tables, `kv`. |
| `hub.sock` | Admin socket (Unix socket, mode 0600; a named pipe on Windows). |
| `peer.sock` | Peer socket for other hubs (Unix socket, mode 0600). Not on Windows. |
| `peer.port` | Windows only: `tcp <port> <token>` for the loopback peer endpoint (mode 0600, new token every start). |
| `peers/<short id>.sock` | Local ends of outgoing SSH forwards to other hubs. |
| `known_hosts` | Host keys Leyline accepted on first contact (the user's `~/.ssh/known_hosts` is never written). |
| `restart-state.json` / `restart-state.resumed.json` | Hand-off between a restarting hub and the next one (section 6). |
| `keep-awake.json` | macOS keep-awake lease (section 7). |
| `notify.token` | Token for the push relay (section 9). |
| `hub.log` | Hub output (LaunchAgent / Windows runner redirect stdout here). |
| `scratch/` | Per-session scratch folders (`LEYLINE_SCRATCH_DIR`). |
| `agents/` | Persistent-agent workspaces (`LEYLINE_AGENTS_DIR`). |

**Legacy home.** When the hub uses the default home and only the home folder of the project's former name exists, it is moved to `~/.leyline` on first start and a symlink is left at the old path, so paths recorded in old sessions keep working (`hub.home_moved` log line).

**Why short paths matter:** macOS allows 104 bytes for a Unix socket path. At start-up the hub checks `peer.sock` and `hub.sock` against 103 bytes and refuses to start ("set LEYLINE_HOME to a shorter folder"). Outgoing forward sockets use a short id for the same reason.

On Windows each socket path maps to a named pipe `\\.\pipe\leyline-<first 24 hex of sha256(lowercased absolute path)>`; the pipe's default ACL keeps other users out. Starting on a socket that still exists: if something answers there it is another hub (error), otherwise the stale file is removed.

### 1.2 Listeners

One hub serves three things:

1. **Client listener** (`LEYLINE_LISTEN`, default `127.0.0.1:7350`; a bare number means `127.0.0.1:<n>`; `[::]:7350` and `0.0.0.0:7350` bind every interface). HTTP routes:
   - `/acp` — ACP over WebSocket upgrade or Streamable HTTP. Needs an allowed Origin and a token.
   - `/nodes/<nodeId>/<path>` — relay to another hub (section 4).
   - `/mcp` — the Leyline MCP server for the hub's own sessions (JSON-RPC over POST, authorized by per-session tokens, never relayed). `/mcp/browser` is a second MCP server for browser control, same tokens.
   - `/auth` (GET: `{required, ok}`), `/pair/start` (POST), `/pair/status` (GET) — pairing (section 2). CORS headers for allowed origins only.
   - `/healthz` — `{ok: true, version, commit}`. Used by install scripts and rollout health checks.
   - Everything else: the static web UI build with SPA fallback (GET/HEAD only; `/assets/*` served as immutable).
   - WebSocket max payload 16 MiB.
2. **Peer socket** (`peer.sock`): the same server again plus `/cluster/*`. Whoever can open it is the same OS user (locally or via SSH), so it needs no token and accepts requests without `Origin`.
3. **Admin socket** (`hub.sock`): newline-delimited JSON for the CLI and the desktop app on the same host (section 1.4).

On Windows a fourth listener replaces the peer socket for other hubs: the peer endpoints on a random loopback TCP port, where every request must carry `X-Leyline-Peer-Token: <token>` (403 otherwise), because other local users could reach a loopback port.

**Origin policy.** Browsers do not apply CORS to WebSockets and the hub can run agents with permissions bypassed, so `/acp`, `/nodes/*` and pairing refuse any request whose `Origin` header is present and not on the allowlist. Requests without `Origin` (native apps, CLI) are allowed. The default allowlist is `app://leyline` (the desktop app), `http://localhost:5173` and `http://127.0.0.1:5173` (Vite dev server), `http://127.0.0.1:<port>`, `http://localhost:<port>`. On a wildcard bind it also allows `http://<each interface IP>:<port>` (IPv4 minus link-local; IPv6 only on a `::` bind), recomputed at most every 5 s on a miss because interfaces change. IP literals cannot be DNS-rebound, so they are safe; the `Host` header is never trusted. Extra origins come from `LEYLINE_ALLOWED_ORIGINS` (comma list) plus `allowedOrigins` in config.json; an entry without `://` is a bare host name allowed at the hub's port. A hub behind an HTTPS proxy on the same host lists the proxy's origin here.

**Auth modes** (`LEYLINE_AUTH`): `pair` (default) requires a paired client's token; `none` leaves `/acp` open but the hub refuses to start with `none` on a non-loopback address. `LEYLINE_TOKEN` is an optional shared secret accepted alongside paired tokens (constant-time compare); it is deleted from the process environment after config load so adapters and scripts do not inherit it. Tokens arrive as `Authorization: Bearer <t>` or `?token=<t>` (browsers cannot set WebSocket headers). Auth is checked per HTTP request and at WebSocket upgrade, so the server tracks open sockets per principal and closes them when that client is revoked.

### 1.3 Gateway (ACP ingress)

`gateway.ts` turns each accepted `/acp` connection into its own ACP agent object. The connection itself is the subscriber the hub fans session updates out to. Each connection gets an id (`c1`, `c2`, …) and records `clientInfo.name` from `initialize` (used as `answered_by` for answers, so a phone should send e.g. "iPhone").

It handles standard ACP methods (`initialize`, `session/new|load|list|prompt|cancel|set_mode|close|delete`, …) plus Leyline extensions under `_leyline/*`. Every handler validates params and returns `-32602 invalid params` with the expected shape on a bad request; settings/config calls surface their own error message as `-32602`; branch/fork failures surface the sidecar's message as `-32603` instead of a bare "Internal error". Extension groups:

| Group | Methods (examples) | Spec |
|---|---|---|
| Host and hub | `_leyline/host`, `_leyline/hub/restart {now?, timeoutMs?}`, `_leyline/agent/restart {agentId}` | this file |
| Cluster | `_leyline/cluster` → `ClusterInfo`, `_leyline/cluster/retry {node?}`, notification `_leyline/cluster_changed` | this file |
| Pairing | `_leyline/pair/pending`, `_leyline/pair/approve {code}` | this file |
| Push | `_leyline/push/*`, `_leyline/permissions/{list,answer}`, `_leyline/forms/{list,answer}` | this file, section 9 |
| Harness config and ops | `config/get|set|preview|apply|reimport|files|file_preview|file_write`, `harness/status|upgrade|login|loginInput|cancel`, notification `_leyline/harness/changed` | [01 §9–10](01-architecture-and-sessions.md#9-harness-settings-across-hosts-harness-config) |
| Sessions, agents, bus, schedules, requests, worksheets, dictation, artifacts, backlog … | many | [01 §13](01-architecture-and-sessions.md#13-the-protocol-package) (method list), [02](02-agent-tools-and-orchestration.md), [04](04-apps-and-ui.md) |

`config/preview` and `config/apply` take `nodes: string[]`: harness settings can be previewed and applied on several hubs of the cluster at once (via the peer ops `config_preview`/`config_apply`).

### 1.4 Admin socket and CLI

Admin protocol: one JSON request per line, one JSON response per line (`{ok: true, …}` or `{ok: false, error}`), 64 KiB line limit, default client timeout 5 s.

| op | Params | Effect |
|---|---|---|
| `approve` | `code` | Approve a pending pairing request. |
| `issue` | `name?` | Pair a local client directly; returns its token (how the desktop app on the same host pairs). |
| `clients` | — | List paired clients. |
| `revoke` | `id` | Remove a client and close its open connections. |
| `cluster` | — | `ClusterInfo`. |
| `cluster_join` | `target` | Link to the hub at an SSH target (CLI waits up to 100 s; join itself times out at 90 s). |
| `cluster_retry` | `node?` | Retry stopped links (all when omitted); returns `retried` count. |
| `cluster_target` | `node`, `target` | Pin this host's SSH target for a node. |
| `cluster_forget` | `node` | Drop a node now. |
| `desktop_app` | `commit`, `builtAt?` | The desktop app reports its build (stored and gossiped). |
| `restart` | `now?`, `timeoutMs?` | Restart, draining first (section 6). |

The admin socket runs on every hub, with or without pairing (cluster ops work either way). The CLI (`leyline`, i.e. `node packages/hub/dist/cli.js`):

```
leyline [serve]                      run the hub
leyline config                       print the resolved config as JSON
leyline auth --otp <4 digits>        approve a pairing device
leyline clients | revoke <id>
leyline cluster [status]             nodes, their hub/app commits, this hub's links
leyline cluster join <ssh target>
leyline cluster retry [<node>]
leyline cluster target <node> <ssh target>
leyline cluster forget <node>
leyline restart [--now] [--timeout <minutes>]
leyline --version
```

`cluster status` prints one line per node: name, short node id, version, hub commit, desktop app commit, and this hub's link state/reason/target; then each other node's reported links.

### 1.5 Shutdown and self-restart

`SIGINT`/`SIGTERM` stop the hub cleanly (close HTTP, peer and admin servers, stop the cluster, close the ACP server, shut the hub down, close the DB). A second signal or 8 s without finishing forces exit 1.

A hub can restart itself only if something will start it again. `restartMethod()` decides: `LEYLINE_RESTART=off|exit` overrides; `node --watch` (dev) → touch the entry file; systemd (`INVOCATION_ID` set) → exit; macOS with parent pid 1 (launchd) → exit. A restart exits with code **75**, non-zero so that `Restart=on-failure` / `KeepAlive` supervisors bring it back. Otherwise `_leyline/hub/restart` fails with JSON-RPC `-32601` "This hub cannot restart itself: nothing would start it again (it was started by hand)".

### 1.6 Configuration summary

Environment wins over `config.json`. Keys relevant to this slice:

| Env | config.json | Default | Meaning |
|---|---|---|---|
| `LEYLINE_HOME` | — | `~/.leyline` | Home folder. |
| `LEYLINE_LISTEN` | — | `127.0.0.1:7350` | Client listener `host:port`. |
| `LEYLINE_AUTH` | — | `pair` | `pair` or `none` (loopback only). |
| `LEYLINE_TOKEN` | — | unset | Extra shared secret for `/acp`. |
| `LEYLINE_ALLOWED_ORIGINS` | `allowedOrigins` | — | Extra origins (merged). |
| `LEYLINE_UI_DIR` | — | `packages/ui/dist` | Web UI build to serve. |
| `LEYLINE_DEFAULT_CWD` | — | `~/Repositories` if present, else `~` | Default session folder. |
| `LEYLINE_SSH_TARGETS` | — | derived | Comma list this host advertises (section 3.4). |
| `LEYLINE_RELAY_MAX_HOPS` | `relayMaxHops` | 3 (1–8) | Relay hop limit. |
| `LEYLINE_MEMORY_WATCH` | `memoryWatch` | on | `0/off/false/no` disables. |
| `LEYLINE_DISK_WATCH` | `diskWatch` | on | Same. |
| `LEYLINE_KEEP_AWAKE`, `LEYLINE_KEEP_AWAKE_MIN_BATTERY` | `keepAwake: {enabled, minBattery}` | on, 30 | macOS only. |
| `LEYLINE_NOTIFY_URL`, `LEYLINE_NOTIFY_TOKEN_FILE` | `notify: {url, tokenFile}` | off; `<home>/notify.token` | Push relay. |
| `LEYLINE_RESTART` | — | auto | `exit` / `off`. |
| `LEYLINE_LOG_LEVEL` | — | `info` | `debug|info|warn|error`. |
| `LEYLINE_COMMIT` | — | git short hash | Build stamp override (build time). |

Other keys (agents, events bus, handoff timeout, scratch/agents dirs, automatic titles) are in the full table in [01 §3.5](01-architecture-and-sessions.md#35-configuration-configts).

### 1.7 Logging

One line per event on stdout: `<ISO time> <LEVEL padded to 5> <scope> <event> key=value …`. Values matching `[\w.:/@+-]+` are bare, other strings are JSON-quoted, objects are JSON truncated to 500 chars, `undefined` fields are skipped. Scopes nest with `.` (`logger.child`). Event names are dotted (`hub.listening`, `hub.build`, `pair.approved`, `cluster.*`, `push.failed`, `memory.pressure`, `hub.drained`, `client.connect`, `http.origin_rejected`, `http.token_rejected`). Supervisors redirect stdout to `<home>/hub.log`. Secrets (tokens, credential files) are never logged.

---

## 2. Pairing

Pairing is "Moonlight-style": a device asks, a 4-digit code is shown on it, a person who can act on the hub approves that code, and the device collects its own token.

### 2.1 Data model

`clients` table: `id` (12 hex), `name` (≤80 chars, default "Leyline client"), `token_hash` (SHA-256 hex of the 32-byte random hex token), `created_at`, `last_seen_at` (updated at most once a minute; a failed write never rejects a valid token). Tokens are compared in constant time against every stored hash.

Pending requests (in memory only): `pairingId` (24 random bytes hex, secret, held by the device), `code` (4 digits, unique among pending), `name`, `source` (remote address), `expiresAt` (5 min), and after approval `token`/`clientId`.

### 2.2 Flow

1. Device: `POST /pair/start {name}` → `{pairingId, code, expiresAt, nodeId}`. `nodeId` lets an app that already reaches this hub through a cluster relay recognize it and offer "Approve from here".
2. Approve, either:
   - on the host: `leyline auth --otp <code>` (admin socket), or
   - from any already-paired client: `_leyline/pair/approve {code}` over `/acp`, also through the relay. `_leyline/pair/pending` lists waiting requests as `{name, source, expiresAt}` — **never the code**, so the approver must read it off the new device (that is the proof one person sees both screens).
3. Device polls `GET /pair/status?id=<pairingId>` → `{state: "pending", expiresAt}` | `{state: "approved", token, clientId}` (returned **once**, then forgotten) | `{state: "expired"}`. After approval the request lives 60 more seconds for collection.

Limits: at most 8 pending requests, at most 2 per source address. A new request evicts the oldest unapproved one (its own oldest first) instead of being refused, so no peer can hold every slot. Behind a same-host HTTPS proxy every request comes from 127.0.0.1, so the per-source limit is shared by all proxied devices; nothing else trusts the client address.

### 2.3 Approval rate limits (`pair-approvals.ts`)

Wrong codes via `_leyline/pair/approve`: 5 per connection per minute, 20 per hub per minute across connections; exceeding either starts a 60 s cool-down. Errors are JSON-RPC `-32000` with `data.reason` = `pairing_off` | `rate_limited` (+ `retryAfterMs`) | `wrong_code`. This bounds guessing to about 50 tries per code lifetime (0.5% of codes), and only from a client the hub already accepts.

### 2.4 Revocation

`leyline revoke <id>` removes the row, fires revoke listeners and closes all of that client's open HTTP/WebSocket connections (including relayed ones it opened through this hub). Revoking a client on its entry hub cuts it off from the whole cluster.

---

## 3. Cluster: links and gossip

### 3.1 Model

- **Node**: one hub. `nodeId` is a random UUID created on first start and stored in `hub.db` `kv`. Display name = host name. It advertises SSH targets.
- **Link**: directed A → B. A runs one long-lived `ssh -L` process forwarding a local socket to B's peer socket. Only A can send requests over it. **B gets nothing back**: links mirror SSH access exactly. If A can SSH to B, A's agents and clients can use B; B cannot reach A unless B can SSH to A.
- **Entry hub**: the hub a client is connected to; the client reaches all other nodes through it.

Peer protocol version: `1` (`PEER_PROTOCOL`).

### 3.2 Opening a link (A → B)

Every ssh the hub runs uses one option set: `-T -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=<see below> -o ControlMaster=no -o ControlPath=none -o ServerAliveInterval=15 -o ServerAliveCountMax=3` (bypassing the user's ControlMaster so a link owns its connection), with `--` before the target.

1. **Probe** over SSH (25 s timeout). The remote command is a POSIX script run under `sh -c` (so fish/csh login shells work) that prints `$HOME` and then `peer` if `~/.leyline/peer.sock` is a socket, else the first line of `~/.leyline/peer.port`, else `none`. If the output says the shell has no `sh` ("is not recognized"), retry with a `cmd /d /c` variant that echoes `%USERPROFILE%` and types `peer.port` (Windows OpenSSH defaults to cmd).
2. **Forward**: `ssh <common options> -N -o ExitOnForwardFailure=yes -o StreamLocalBindUnlink=yes -L <local>:<remote> -- <target>`, then wait up to 20 s for the forward to come up. Never `-R`.
   - local end: `~/.leyline/peers/<short id>.sock` (POSIX A) or `127.0.0.1:<free port>` (Windows A, since Node cannot listen on a socket file there and Windows OpenSSH cannot forward to a named pipe). On a Windows A that local port reaches B without a token, so any process on the Windows host can use B as this user could; accepted for single-user machines;
   - remote end: `<B home>/.leyline/peer.sock`, or `127.0.0.1:<port>` from B's `peer.port` (Windows B; A then sends `X-Leyline-Peer-Token` on every request and relay).
3. **Identify**: `GET /cluster/info` through the forward → `{nodeId, name, version, peerProtocol}`. A different `nodeId` than gossip announced for that target → `mismatch`. Different `peerProtocol` → `incompatible`.
4. Gossip once, then keep and supervise the `ssh` process.

Host keys: links run with `StrictHostKeyChecking=accept-new` and `UserKnownHostsFile="~/.leyline/known_hosts ~/.ssh/known_hosts"`. Existing user keys are checked; a new name's key is recorded only in Leyline's file. A changed key fails as an auth failure. A host is identified by its `nodeId`, not by the name used, so several names (FQDN, mDNS name, short name, IP) are fine. The user's own `~/.ssh/config` (aliases, keys, `ProxyJump`) applies.

Target hygiene: targets arrive by gossip, so any target starting with `-`, containing whitespace/control characters, or longer than 255 chars is dropped. A local socket path over 103 bytes fails with a clear reason instead of retrying.

### 3.3 Link states

| State | Meaning | Retry |
|---|---|---|
| `connecting` | attempt in progress | — |
| `connected` | forward up and `/cluster/info` answered | — |
| `down` | transient: timeout, refused, unresolved, unreachable, link dropped | backoff `min(5 min, 5 s × 2^failures)` |
| `blocked` | SSH auth refused under at least one name (`Permission denied`, too many authentication failures, `Authentication failed`, host key changed/verification failed, no matching host key type) | **never** until user retry |
| `no_hub` | SSH works, no peer socket on B | every 10 min |
| `incompatible` | other peer protocol | every 10 min |
| `mismatch` | target reached a different node | never until retry |

Classification uses `ssh`'s exit status 255 and its stderr (ignoring `@@@` banner lines and "Permanently added" warnings); the matching stderr line is kept as `reason`. Names are tried in order until one connects. If none does, the first match wins: `no_hub` if SSH worked under some name but no hub runs there; else `blocked` if any name reached the host and was refused (even if other names failed to resolve); else `down` for any transient failure; else `mismatch` when every name that answered reached another hub (a wrong name says nothing about the other names, so `down` beats it). Anything not matching the auth patterns is transient. A link that stayed up 60 s resets its backoff when it drops. Each link record stores the target it used.

User retry: `leyline cluster retry [<node>]` or `_leyline/cluster/retry {node?}` (works through relay). Run it after granting access (adding a key, trusting a host key).

### 3.4 SSH targets

Advertised targets default to `hostname -f`, the host name, the mDNS name (short name plus the mDNS suffix) and the short name (Windows has no `hostname -f`; calling it there would rename the host, so it is skipped). The node's display name is the host name without the mDNS suffix. `LEYLINE_SSH_TARGETS` replaces the list. Targets that worked for another hub are tried too. `leyline cluster target <node> <alias>` pins this host's own target for a node (table `cluster_targets`, never gossiped). `leyline cluster join <target>` starts the first link; everything else is learned by gossip.

### 3.5 Gossip

Record per node, owned and changed only by that node:

```
GossipRecord = ClusterNode & {
  peerProtocol: number, startedAt: number /* ms */, heartbeat: number,
  relayHops?: number,        // this node's hop limit; absent on old hubs (last hop only)
  shared?: unknown           // cluster-wide settings, newest edit wins (e.g. model pins)
}
ClusterNode = { nodeId, name, version, platform?, sshTargets: string[],
  links: ClusterLink[], seenAt?: ISO, build?: BuildInfo, desktopApp?: DesktopAppBuild }
ClusterLink = { to: nodeId, state, reason?, since: ISO, target? }
```

- Heartbeat +1 every 30 s. Merge rule: higher `(startedAt, heartbeat)` wins.
- Exchange: `POST /cluster/gossip {records: [...all A has]}` → B merges and answers with all it has. Runs when a link connects, when the own record changes, and every 30 s. Two failed exchanges in a row restart the link.
- Spread: A's records reach B on push; B's (and B's neighbours') reach A in the response, so every node in a connected group learns every node without B ever initiating.
- New node learned → try one link to its advertised targets; the outcome becomes part of this node's own record, so the whole cluster sees e.g. "X → Y: blocked (Host key verification failed)".
- Liveness is not taken from gossip; the app's "up" comes from the entry hub's routes (section 4). A record whose heartbeat has not advanced for 7 days is dropped. `leyline cluster forget <node>` drops it now and leaves a tombstone (`startedAt`/`heartbeat`, kept 28 days in `kv` `cluster_tombstones`) so stale copies elsewhere do not resurrect it; a newer record (restart) or a `join` clears it.
- Storage (`hub.db`; the cluster tables arrive in schema step 2 of the `PRAGMA user_version` migrations): `cluster_nodes`, `cluster_links`, `cluster_targets`, `kv` (node id, tombstones).
- Build stamps (`build`, `desktopApp`) travel in records, so one hub can show whether every hub and desktop app runs the commit a rollout shipped.
- **Shared settings**: `shared` carries cluster-wide settings, e.g. per-agent model pins keyed by agent id with the newest edit winning. A pin change is also pushed one hop to directly linked hubs (`peer/model_pins`) for hubs older than gossiped pins.

---

## 4. Relay (clients reaching other hubs)

### 4.1 Addressing

- `/nodes/<nodeId>/acp` → that node's `/acp` (WebSocket or HTTP).
- `/nodes/<nodeId>/<path>` → that node's `/<path>` over HTTP.
- `<nodeId>` may also be a node name (resolved by the entry hub).

Never relayed: `/cluster/*`, `/auth`, `/pair/*`, `/mcp`. A request that already carries `Leyline-Via` may only use `/acp`, `/healthz`, `/nodes/<id>/acp`, `/nodes/<id>/healthz` (checked on the decoded path), and only on the peer socket; on the client listener it is refused. So a client of one hub can never inject gossip or peer calls into another.

### 4.2 Forwarding and routes

The entry hub checks the client normally (origin, token), opens a connection over the next hop's link socket and pipes bytes both ways without parsing — the ACP stream is end-to-end, so all features work unchanged through relay.

Routing (`Cluster.route(nodeId, via)`): direct `connected` link → one hop. Otherwise a BFS over `connected` links: this hub's own links first, then each hub's gossiped links; only through hubs whose advertised `relayHops` allows that depth, and only to nodes present in gossip. The request goes to the first hub on the path as `/nodes/<node>/<path>`; each hub repeats this until one with a direct link sends `/<path>`. Gossip may be up to 30 s stale: a dead route ends in **502** ("Hub X is not reachable from here") at the hub that finds no way on, and the app retries.

Headers: `Leyline-Via` = comma list of node ids traversed (entry hub first; each hub appends itself; max 8 entries, ids validated). A hub refuses a request whose `Via` already contains itself (loop) and relays only while `len(via)+1 ≤ its relayMaxHops`. `Leyline-Client` = entry hub's client id, kept across hops for logs. A `token` query parameter is stripped from the forwarded URL. Dropped before forwarding: `host`, `origin`, `authorization`, `cookie`, `referer`, hop-by-hop headers, and incoming `Leyline-Via`/`Leyline-Client`/peer-token (re-set by the hub). If a link drops, relayed sockets over it are closed at every hub on the path; the app sees the node go offline and redials when a route returns.

`ClusterInfo = {self, nodes: ClusterNode[], routes?: [{to, through: nodeId[]}]}`. `through` lists hubs in between (empty for a direct link). The app treats a node as up iff a route exists.

### 4.3 Who may relay

Any client the entry hub accepts reaches every node the entry hub reaches, within hop limits. Every link on the way is SSH access the user granted, so this is no more than a chain of SSH logins. A client paired only with a downstream hub can never reach an upstream one. Pairing approval through relay is allowed (section 2.2); the pairing HTTP endpoints themselves are not relayed — the new device pairs with the target hub directly.

### 4.4 App side

The app keeps one entry hub (more may be saved as fallbacks). It opens one connection per reachable node at `<entry>/nodes/<nodeId>/acp` with the entry hub's token. Relayed hubs are not saved; they follow the entry hub's links. A node the app also connects to directly is not relayed; when several saved hubs link to a node, the first saved one relays it. The hosts menu shows "via <entry> → <hub>" and, for unreachable nodes, the link state and reason; selecting one calls `_leyline/cluster/retry`. Per-device folder mappings (remote folder ↔ local mount) are stored client-side keyed by node id (longest-prefix match at folder boundaries, 2 s existence check, fallback to opening over SSH). The Vite dev server proxies `/nodes` to the hub like `/acp`.

**Not done:** keying the app's saved hubs by `nodeId` instead of URL; a dedicated cluster view in the app.

---

## 5. Agents across hubs (peer API)

### 5.1 Peer operations

`POST /cluster/peer/<op>` with a JSON body, served only on the peer socket (caller = same OS user over SSH). Each op answers the caller; nothing reaches back. Op names match `^[a-z][a-z0-9_]{0,63}$`. Implemented ops:

`agents`, `persistent_agents`, `sessions`, `has_session`, `read`, `delegate`, `task`, `cancel`, `message`, `turn`, `session_tool`, `agent`, `agent_ack`, `agent_result`, `event_message`, `event_subscriptions`, `event_schedules`, `swarm_board`, `config_preview`, `config_apply`, `model_pins`, `auto_compact`, `incognito_instructions`, `forward`.

The calling side is `cluster/remote.ts` via `Cluster.peerCall(node, op, body)`.

### 5.2 Multi-hop forwarding

If A has no connected link to C, `peerCall` sends `/cluster/peer/forward {to, op, body, via, timeout_ms}` to the first hub on A's route to C. That hub calls `op` on C over its own link or forwards again. Every op except `forward` itself is forwardable. Each hop subtracts a 2 s margin from `timeout_ms` (minimum 1 s; cap 2,100 s, enough for long waits such as `wait_for_session`). Loops and hop limits are enforced as for relay. C sees an ordinary peer request. An older middle hub answers "unknown peer operation forward" and the caller reports that it runs an older Leyline.

### 5.3 Tool behavior across hubs

Tool contracts are in [02](02-agent-tools-and-orchestration.md); this is only the cross-hub part.

- `list_agents`, `list_sessions`, `read_session`, `delegate_task`, `send_message` take optional `node` (name or id). Without it they act locally, and `list_*` add `other_hubs` with reachability.
- **Session lookup across hubs**: a tool naming a session without `node` first checks locally (record with a folder, sidecar, archive, or adapter `session/list`). If absent, it asks every directly linked hub `has_session {session_id}` (10 s timeout) and routes the call to the owner; the result carries `hub`. If none has it: JSON-RPC `-32002`, `data.reason = "session_not_found"`, message "session … is not on hub A nor on B, C". A call that already names a node (or arrives as a peer request) never fans out further.
- **Remote delegation**: child runs as an ordinary session on B, titled `"<A's name>: <first line of task>"`, with a permission mode no broader than the caller's (A sends its ceiling) and the caller's delegation depth (so the depth limit holds across hubs). Remote children count against the parent's running-subagent limit. Task id: `<B task id>@<B name>`, accepted by `task_wait/status/cancel`. The child keeps running if the link drops.
- **Wake-ups**: A long-polls `task` (25 s waits, retry every 15 s while the link is down) and wakes the parent with the result. Delegation links and task snapshots persist in `kv.remote_delegations`, so A resumes polling after its own restart. B keeps results in memory for 10 min after read and at most a day; if B restarts, A can lose the result payload but keeps the parent/child link. Cancels that fail are retried for 5 min.
- `send_message` to B: B's agent is told its final message of that turn is the reply; A long-polls `turn` and delivers the reply as a new message to the sender.
- Workflows: `agent({node})` runs the agent on B (`peer/agent`, `agent_ack`, `agent_result`); stopping the run cancels it there; a remote workflow agent may not start workflows.
- A remote subagent waiting for a permission on B reports a note saying so; the prompt is answerable on B through relay.

### 5.4 Security summary

Links use `-L` only, so B never gets a socket on A. Peer socket trust = OS user, already authenticated by SSH; a forwarded request goes only where a chain of SSH logins already leads. Origins are checked only at the entry hub. Revoking a client at its entry hub cuts it off cluster-wide.

---

## 6. Restart with drain and resume

Goal: a hub restart (e.g. a rollout) must not lose in-flight agent work. The workflow side (journal, reattaching workers) is in [02 §6.6](02-agent-tools-and-orchestration.md#66-replay-cache-journal-and-resume); delegated tasks in [02 §3](02-agent-tools-and-orchestration.md#3-delegation-tools). Adapters are child processes of the hub, so a plain restart would kill turns, background commands and subagents.

### 6.1 Triggers

`leyline restart [--now] [--timeout <min>]` (admin `restart`) or `_leyline/hub/restart {now?, timeoutMs?}` from the app. Response: `{draining: <sessions noted>, deadline?: ISO}`; it returns immediately and the hub restarts itself (needs a supervisor, section 1.5). A second request during a drain returns the running drain's numbers. A plain stop (`SIGTERM`/`SIGINT`, `launchctl kickstart -k`, `systemctl restart`) does not drain: shutdown saves a `hard` restart state of whatever is at work, so the next hub still resumes it.

### 6.2 State machine

```
idle ──restart()──▶ draining ──(no session at work for 2 ticks 1 s apart)──▶ save "drained" ──▶ exit 75
                        │──(deadline, default 10 min; "drained" if nothing is busy by then)─▶ save "hard" ──▶ exit 75
restart({now}) (after 200 ms) / any shutdown ──────────────────────────────▶ save "hard"    ──▶ exit
idle hub (nothing at work, nobody noted) ─────────────────────────────────▶ save "drained" ──▶ exit (after 200 ms, so the request is answered)
```

During a drain:
- "At work" = in a turn or with one queued, a permission/question pending, mailbox notes in flight, background commands, or harness-native subagents. Waiting only on Leyline subagent tasks or workflow runs does **not** count (the hub resumes those itself).
- Each session at work gets a `<leyline-restart phase="draining">` note once (steered into the running turn, or sent as a prompt if only background work is pending). The note tells the agent: finish or checkpoint the current step, start nothing long, stop its background commands/monitors/subagents and note what each was doing, leave Leyline tasks and workflow runs alone, write down where it is, end the turn. Sessions that start work during the drain get it too, once.
- Workflow `agent()` calls not yet started wait for the next hub (cached ones still answer). Scheduled tasks stop firing. Idle auto-compaction is skipped.
- A subagent/workflow agent ending its turn during a drain is **held**: its checkpoint is not taken as its result. A result already handed in with `submit_result` counts.

### 6.3 Restart state file

`<home>/restart-state.json`:

```
{ version: 1, at: ISO, mode: "drained" | "hard",
  sessions:  [{id, cwd}],                       // at work, to be told to carry on
  tasks:     [{id, cwd, parentId, agent}],      // running delegate_task children
  workflows: [{runId, parentId, awaitingApproval?: {script, args}}] }   // awaitingApproval: legacy, read but no longer written
```

The next hub reads it once at start-up: it renames it to `restart-state.resumed.json`, and ignores a damaged file, a wrong version, or one older than **6 hours** (that hub was stopped, not restarted). Then:
- resumes each workflow run from its journal with saved `args.json`; finished agents come from the journal; an in-flight agent continues **in its own session** with a `phase="resumed"` note instead of starting over; a run recorded as awaiting approval (legacy state from older hubs) starts with its saved args;
- drives each running `delegate_task` child on with a resume note (telling it to hand in via `submit_result` if it had a schema, or to end with its final result) and reports it to the parent when done;
- sends every other session that was at work a `phase="resumed"` note: for `drained`, "carry on, restart what you stopped"; for `hard`, "your last turn was cut off, check state, then carry on". The note lists the tasks and runs the hub already resumed so the agent does not start them again.

A crash or `kill -9` writes nothing; a workflow run can still be resumed by hand with `resume_run_id`.

Session model and effort are saved per session in `hub.db` at start and after each change, and restored (model first, then a validated effort) on reload; an unavailable pick is kept for later and a supported fallback is used for now.

**Not covered (by design, currently):** cross-hub work — a workflow agent or task this hub runs on another hub is started again rather than continued, and agents other hubs run here are reported lost to them. Background commands and harness subagents are stopped, not preserved.

---

## 7. Keep-awake (macOS)

While any session on a Mac's hub is at work, the Mac must not sleep, even with the lid closed, on AC or on battery above a threshold. macOS sleeps on lid close even with `pmset sleep 0`; only `pmset disablesleep 1` (root) prevents it. The hub is not root, so the feature is split:

- **Hub side** (`keep-awake.ts`): every 20 s it atomically writes (tmp + rename) `<home>/keep-awake.json`: `{version: 1, until: <unix s>, minBattery, sessions, updatedAt}`. `until = now + 80 s` (4 intervals) while ≥1 session is at work, `0` otherwise and on shutdown. "At work" here = in a turn (including waiting on a tool or permission) or waiting on background jobs; subagent, delegated and workflow sessions count. Not written on Linux/Windows.
- **Root daemon** (`keep-awake-daemon.sh <lease> [interval=15]`, installed as a system LaunchDaemon by `install-keep-awake.sh`, copied root-owned to `/usr/local/libexec/` so root never runs a user-writable file, logs to `/var/log/leyline-keep-awake.log`): every 15 s reads `until` and `minBattery` (via `plutil`) and `pmset -g batt`. Wants `disablesleep 1` iff the lease is fresh AND (on AC OR battery % > minBattery). On change it runs `pmset -a disablesleep <0|1>` and logs the reason; when turning it off on battery with the lid closed (`ioreg AppleClamshellState`), it runs `pmset sleepnow`. On TERM/INT/HUP it turns `disablesleep` off. It owns the setting and overwrites manual values.

A hub that crashes or hangs stops renewing, so sleep returns within ~95 s. Config: `keepAwake: {enabled, minBattery}` in config.json or `LEYLINE_KEEP_AWAKE=off`, `LEYLINE_KEEP_AWAKE_MIN_BATTERY` (integer 0–100). `install-keep-awake.sh --uninstall` removes the daemon and sets `disablesleep 0`.

---

## 8. Memory and disk pressure guards

Each hub watches its own host and tells active agents to back off before the machine freezes or the disk fills.

### 8.1 Incident engine (`MemoryWatch`, shared by both)

A probe returns `{level: "normal" | "warn" | "critical", detail}`. An incident starts at the first non-normal reading and ends once readings have been normal for `recoverMs` straight; a pressure reading during that wait continues the same incident (no re-alert on flapping). Probe errors are logged sparingly (disk: every 100th failure).

| Watch | Interval | Recover after |
|---|---|---|
| Memory | 15 s | 2 min |
| Disk | 60 s | 5 min |

### 8.2 Memory thresholds

| Platform | warn | critical |
|---|---|---|
| macOS | kernel pressure level 2 (`kern.memorystatus_vm_pressure_level`) with <20% free (`kern.memorystatus_level`), or swap used ≥ RAM | level 4, <5% free, or swap ≥ 1.5 × RAM |
| Linux | PSI `full avg10` ≥ 10 or `some avg10` ≥ 40, or MemAvailable < 5% | `full` ≥ 30 or `some` ≥ 70, or MemAvailable < 2% |
| Windows/other | free physical < 7% | < 3% |

### 8.3 Disk thresholds

Watched paths: macOS — home and temp dir (the data volume; `/` is the sealed system volume); others — system root (`/` or `%SystemDrive%\`), home, temp. One reading per device (deduped by `st.dev`), free = `bavail × bsize`. Per volume: **warn** if free < 100 GiB or < 10%; **critical** if free < 30 GiB or < 3%. The worst volume sets the level; the detail names every low volume ("<path> has X GiB free of Y GiB (Z%)").

### 8.4 Who is alerted

On each reading during an incident, the hub alerts sessions that are:
- **top-level** (user sessions and persistent agents; not delegated, workflow, peer-started, `send_message`-started, forked or harness-native subagent sessions — their parent gets it);
- **active** (in a turn, or waiting on background jobs/subagents/workflow runs);
- **not yet alerted in this incident** (one alert per session per incident; a session that becomes active later gets its one alert then).

Delivery: through the session mailbox as a wake with key `memory-pressure:<incident>` (or disk), sent alone — steered into a running turn, or sent as a prompt to a session only waiting on background work. A persistent agent's alert waits for its turn end. Alerts still queued when the incident recovers are withdrawn. The alert is a `<leyline-alert type="memory-pressure|disk-pressure" host="…">` block: what is low since when, then rules (memory: stop piling on builds/tests/subagents; disk: no large writes such as new build dirs, model downloads, images; free only what you created, e.g. `cargo clean`, merged worktrees; light work can go on), and a footer that Leyline sent it and no recovery notice will follow.

Log events: `memory.pressure`, `memory.alert`, `memory.recovered`, `memory.probe_failed`, and `disk.*` equivalents. Disable with `LEYLINE_MEMORY_WATCH=off` / `memoryWatch: false` and `LEYLINE_DISK_WATCH=off` / `diskWatch: false`.

---

## 9. Push notifications

Canonical push spec; the phone side (registration, buttons, dismissal handling) is in [04 §15.4](04-apps-and-ui.md#154-push-notifications). Hubs push inbox items, permission prompts and agent questions to the phone app through an external **push relay service** (a small HTTP service that holds APNs credentials and a device registry per app; one-way, it never sees taps). The phone answers through the hub that owns the item, over the hub's HTTPS URL (directly or relayed).

```
hub (owner) ──POST /v1/push, /v1/dismiss──▶ push relay ──APNs──▶ phone
phone ──wss://<hub-https-url>/acp──▶ hub (or /nodes/<id>/acp via another hub)
phone ──_leyline/push/register──▶ any hub ──POST /v1/devices──▶ push relay
```

### 9.1 Relay client contract (what the relay must offer)

`POST /v1/push` with `NotifyPush = {to: {app} | {devices: [...]}, title, subtitle?, body, thread?, category?, collapse_id?, level?: "passive"|"active"|"time-sensitive", badge?, sound?, data?, expires_in_s?}` → `{push_id?, results?: [{device_id, status: "sent"|"failed", reason?}]}`. `POST /v1/dismiss {to: {app}, collapse_ids}`. `POST /v1/devices` (register; idempotent refresh) and `DELETE /v1/devices/<id>`. Bearer token per hub client (one relay client per hub). Timeout 5 s. The token file is read on first use and re-read after a 401, so a token installed or rotated later works without a hub restart (a new URL needs one).

### 9.2 What is pushed

Only the owning hub pushes an item, so a cluster never double-pushes. All pushes go to `{to: {app: "<app bundle id>"}}`.

| Item | Owner | category | thread | collapse id | level |
|---|---|---|---|---|---|
| `send_message` to `@user` | sender's hub | `LEYLINE_MESSAGE` | `inbox` | `msg-<message_id>` | `time-sensitive` if urgent else `active` |
| `request_user` opened | requester's hub | `LEYLINE_REQUEST` | `inbox` | `req-<request id>` | same |
| permission prompt | session's hub | `LEYLINE_PERMISSION` | `session-<id>` or `agent-<agent id>` | `perm-<request id>` | `time-sensitive` |
| form (AskUserQuestion, request_user_input, MCP elicitation, request_secret) | session's hub | `LEYLINE_QUESTION` | as above | `form-<request id>` | `time-sensitive` |

Collapse ids must fit APNs' 64 bytes, so prompts use only the hub-generated ULID request id, not the session id. Title (≤80 chars): `@handle` for a persistent agent (and sessions it started), otherwise the session title (custom title first); a message or request with no title uses `Leyline on <hub>`. Body: the first non-empty line / request title / `Needs permission: <tool title>` / form message (or `Asks a question`) / `Needs a secret: <label>`; whitespace folded, ≤200 chars. `data` always has `kind`, `node`, `hub`, and for persistent agents `agent`, `handle`; plus per kind: message `{id, message_id, urgent}`; request `{request_id, urgent, choices: [{id, label≤60}] | input: true}`; permission `{session_id, request_id, tool_call_id, options: [{optionId, name, kind}]}`; question `{session_id, request_id, secret?}`. Values are never pushed.

**Dismiss** when handled anywhere (message marked read, request answered/declined/withdrawn/dismissed or its session/agent deleted, prompt/form answered by any client, cancelled with the turn, or withdrawn because the adapter/session went away). A dismiss waits for an in-flight push with the same collapse id; the hub remembers the last 2000 dismissed ids to avoid repeats. Open requests are pushed once when they open and not again after a hub restart. Forms not tied to a session, and URL elicitations, are not pushed.

**Never in the way**: push calls return immediately; failures log `push.failed` / `push.dismiss_failed` and never affect the tool call or turn.

### 9.3 Methods

| Method | Params → Result |
|---|---|
| `_leyline/push/status` | `{}` → `{enabled, url, problem?}` |
| `_leyline/push/register` | `{token (APNs hex), environment: "development"|"production", name?, platform? (default "ios")}` → `{device}` |
| `_leyline/push/devices` | `{}` → `{devices}` (token only as `token_suffix`) |
| `_leyline/push/unregister` | `{deviceId}` → `{}` |
| `_leyline/permissions/list` | `{}` → `{permissions: [{sessionId, requestId, title, tool, toolCallId?, options, agent?, handle?, created_at}]}` |
| `_leyline/permissions/answer` | `{sessionId, requestId, optionId | null}` → `{answered}` (null = cancelled; first answer wins; `false` = no longer pending) |
| `_leyline/forms/list` | `{}` → `{forms: [{sessionId, requestId, title, agent?, handle?, created_at, message, requestedSchema, secret?}]}` oldest first |
| `_leyline/forms/answer` | `{sessionId, requestId, action: "accept"|"decline"|"cancel", content?}` → `{answered}` |

Without relay config, all push methods except `status` fail with "push is not set up on this hub". `forms/answer` validates `content` strictly against `requestedSchema` (only its fields; types; `oneOf`/`enum` membership incl. array items without repeats; `minLength`/`maxLength`; `pattern` when it compiles, refusing answers over 1024 chars for pattern checks; `minimum`/`maximum`; `minItems`/`maxItems`; every `required` field) and errors with `content.<field>: …` while the form stays pending. **Secret forms** (request_secret, or fields marked `_meta.leyline.secret`, which only the hub itself can set — it strips agent-provided `_meta.leyline`) are never accepted through this method: the value only travels from a watching desktop window straight to a file on the host. Whenever a prompt or form is added or removed, the hub re-sends that session's `_leyline/session_state` so clients reload the lists. Watching clients see the request id as `params._meta.leyline.requestId`.

### 9.4 Reaching hubs from a phone

Use a same-host HTTPS reverse proxy restricted to a private network (e.g. `tailscale serve --bg --https=<port> http://127.0.0.1:7350`, never a public funnel). The app connects to `wss://<host>/acp` with a bearer token, after pairing over the same URL. Hosts not on that network are reached through relay (`wss://<entry>/nodes/<node id>/acp`). To use the web UI from a phone browser, add the proxy's origin to `allowedOrigins`.

---

## 10. Build info

- `scripts/build-info.mjs <out.json>` writes `{commit, builtAt}` next to each build. `commit` = `LEYLINE_COMMIT` if set (copies that are not git checkouts), else `git rev-parse --short=7 HEAD`, else `"unknown"`. The hub build writes `packages/hub/dist/build-info.json`.
- The hub reads it at start (`hub.build` log line; `validBuild`: commit matches `^([0-9a-f]{4,40}|unknown)$`, lowercased; `builtAt` ≤40 chars) and serves the commit on `/healthz`.
- The desktop app reports its own build over the admin socket (`desktop_app`) on start; the hub stores it in `kv` (`desktop_app_build`, with `reportedAt`) and announces it via gossip.
- `leyline cluster status` and `list_agents` show every hub's and app's commit, so a rollout can be verified cluster-wide.

---

## 11. Installing hubs

All installers run `node <repo>/packages/hub/dist/cli.js` as the logged-in user, write output to `<home>/hub.log`, and wait for `/healthz` (about 10–15 s) before reporting success. Build first with `pnpm -F @leyline/hub build`.

### 11.1 macOS: per-user LaunchAgent (`install-launchagent.sh`)

- Label `<reverse-dns>.leyline`, plist in `~/Library/LaunchAgents/`. `ProgramArguments = [node, cli.js]`, `WorkingDirectory = $HOME`, `RunAtLoad`, `KeepAlive`, `ThrottleInterval 10`, `ProcessType Interactive`, stdout/stderr → `hub.log`.
- `EnvironmentVariables`: `PATH` = node's dir + the user's XDG bin folder, `~/.opencode/bin`, `/opt/homebrew/bin`, `/usr/local/bin`, system dirs; `HOME`; `LEYLINE_HOME`; and, if set at install time, `LEYLINE_LISTEN`, `LEYLINE_ALLOWED_ORIGINS`, `LEYLINE_DEFAULT_CWD`, `LEYLINE_UI_DIR`, `LEYLINE_LOG_LEVEL` (XML-escaped).
- `LEYLINE_REPO` overrides the folder the service runs from (used by the release agent). Flags: `--uninstall`, `--dry-run` (print plist). It `launchctl enable`s before `bootstrap` (a previous `disable` would block it) and validates with `plutil -lint`.
- Why a LaunchAgent (GUI domain): launchd provides `SSH_AUTH_SOCK`, so cluster links can use the user's SSH agent; and macOS Local Network privacy is charged to the responsible process (node), not to whatever shell started it.

### 11.2 Linux: systemd user unit

There is no separate installer; the release agent's `activate` hook writes `~/.config/systemd/user/leyline-hub.service` if missing:

```
[Unit]  Description=Leyline hub; After=network-online.target
[Service] Type=simple; ExecStart=<node> <cli.js>; EnvironmentFile=-%h/.leyline/env
          Restart=on-failure; RestartSec=5
[Install] WantedBy=default.target
```

then `systemctl --user daemon-reload && enable && restart leyline-hub`. (For a headless server, enable lingering for the user so the unit runs without a login.)

### 11.3 Windows: scheduled task + runner (`install-windows-hub.ps1`, `windows-hub.ps1`)

- Task **"Leyline hub"**, trigger at logon of the current user (account name from the current token, because `USERDOMAIN` can be stale over SSH), `LogonType Interactive`, `RunLevel Limited`, allowed on battery, no time limit, `MultipleInstances IgnoreNew`, `StartWhenAvailable`, 3 restarts at 1-minute intervals.
- Action: `conhost.exe --headless powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File windows-hub.ps1 -Node <node.exe>` (headless conhost hides the console window).
- Runner loop: before each start, load `<home>\env` `KEY=VALUE` lines (skip blanks/`#`), set `LEYLINE_HOME` and `LEYLINE_RESTART=exit`, run node through `cmd /d /c "... >> hub.log 2>&1"` (cmd appends UTF-8 untouched; PowerShell 5 redirection would re-encode). Exit 0 ends the loop; exit 75 restarts after 1 s; other codes log a line and restart after 10 s.
- `-Listen '[::]:7350'` rewrites `LEYLINE_LISTEN` in the env file. `-Uninstall` stops and unregisters. Stopping the task does not stop the node child, so the script also kills node processes whose command line contains this `cli.js`.
- `install-windows-app.ps1` installs the desktop app per user into `%LOCALAPPDATA%\Programs\Leyline` with a Start-menu shortcut: it asks running windows to close (10 s), then force-stops; moves the old install aside only during the copy, restores it on failure and deletes it on success (no kept backups).

### 11.4 Development hub (`dev-hub.sh`)

A second hub beside the real one so hub changes can be restarted freely while sessions (including the one editing the hub) keep running: port 7351, home `~/.leyline-dev`, compiled into `dist-dev`, restarted on change, launched as a launchd job (for Local Network permission), own node id/DB/scratch, joins no cluster unless told. Both hubs see the same harness sessions on disk; harness-level locks keep a session to one writer. `hub-busy.mjs` (pairs through the admin socket, lists sessions in `running`/`needs_permission`, revokes the pairing; exit 0 idle / 3 busy / 1 error) is kept for older deploy scripts; `restart-hub-when-idle.sh` now just calls `leyline restart`.

---

## 12. Release and distribution

Every rollout goes through a per-host **release agent** (in the original setup, a private app-distribution service whose agent on each host downloads releases, unpacks them to `~/.<agent>/apps/<app>/<version>-<t>`, maintains a `current` link and runs lifecycle hooks; any equivalent works). A release has two apps:

1. **`leyline-hub`** (service, all platforms): `leyline-hub-<v>.tgz` = the git tree at the release commit plus every package's built `dist`, and `release.json {version, commit}`. Each host installs its own `node_modules`.
2. **`leyline`** (desktop): `Leyline-<v>-mac-arm64.zip` (built on a Mac with electron-vite + electron-builder `--dir`, version stamped via `extraMetadata.version` so the agent reads it back from `CFBundleShortVersionString`) and `Leyline-<v>-win-x64.zip` (built on a `<windows-hub>` over SSH by `release-windows.sh`: git bundle → scp → clone → `pnpm install` → build protocol/phloem/ui → electron-vite → electron-builder `--win --dir` → zip → scp back → clean up, one command per SSH call because long cmd chains failed).

`release.sh`: version `0.2.<commit count of HEAD>` (monotonic on `main`); builds in a temporary detached git worktree at `HEAD` so uncommitted files never ship; exports `LEYLINE_COMMIT=<short sha>`; builds `protocol phloem client ui hub` in that order; tars with `COPYFILE_DISABLE=1` (no AppleDouble entries, so the agent can strip the single top folder); is idempotent (skips if `release.json` already names this commit and all artifacts exist). Publishing is done by a deploy tool after the build.

### 12.1 Hook manifest

The repo root holds a JSON manifest mapping each hook to a per-OS command (`macos`, `linux`, `windows`), all `node scripts/<agent>-hub.mjs <hook>` (one script with a sub-command per hook), run from the unpacked version folder with `<AGENT>_CURRENT` (the path of the `current` link) in the environment. The hooks use only old Node APIs because they run under whatever node the login shell finds.

| Hook | Behavior |
|---|---|
| `install` | Find the node the service runs (from the plist's `ProgramArguments[0]`, the unit's `ExecStart`, or the Windows task's `-Node "<path>"`; else this node). Find pnpm next to it, or corepack (`node corepack.js pnpm`), else PATH. Run `pnpm install --frozen-lockfile --prod --filter @leyline/hub...` with `CI=1`, `COREPACK_ENABLE_DOWNLOAD_PROMPT=0`. Fail if `packages/hub/dist/cli.js` is missing. |
| `activate` | Point the service at `<current>/packages/hub/dist/cli.js` and restart onto it. **First move** onto the agent's folder: back up the existing service definition to `<home>/hub-service.previous.<plist|service|xml>`, rewrite it (macOS: replace the whole `ProgramArguments` array with `plutil -replace … -json`, then `bootout`/`bootstrap`; Linux: rewrite `ExecStart`, daemon-reload, enable, restart; Windows: export the task XML, stop the old hub (kill whatever listens on the hub port), run `install-windows-hub.ps1 -Node <node>`; if re-registering fails, restart the old task and fail). **Already on `current`**: `leyline restart` (drain + resume); if that fails (old hub without drain, or not running), hard restart (`launchctl kickstart -k`, `systemctl --user restart`, or kill the listener and let the runner restart it). No service on macOS yet → run `install-launchagent.sh` with `LEYLINE_REPO=<current>`. |
| `health` | Poll `http://127.0.0.1:<LEYLINE_PORT or 7350>/healthz` every 3 s (5 s timeout) for up to **25 min** (a drain can take 10; the agent allows a hook 30) until `commit` equals the release's `dist/build-info.json` commit. On success delete the service backup (from now on rollback goes to the agent's earlier version). Failure → the agent switches `current` back and re-activates the previous version. |
| `uninstall` | Restore the pre-agent service backup if one exists and the service still points into the agent's folder; otherwise leave the service alone. |

Verify a rollout by the agent's own status (every assigned host `current`) and `leyline cluster status` (every hub and app on the expected commit).

---

## 13. Harness sidecars

Sidecars (`sidecars/`) give the hub read (and some write) access to each harness's native state for what ACP does not carry. Every capability is optional and best-effort: a sidecar returns nothing rather than throwing, and the hub falls back to ACP. The harness is recognized by agent id or adapter command (`claude-agent-acp`, `codex-acp`, `opencode`, `agy acp`).

Interface (`HarnessSidecar`, all optional): `recency(ids)`, `models()`, `watchModels()`, `lastSettings()`, `turnOrigins()`, `earlierHistory()`, `replayedUpdate()`, `rename()`, `cwdOf()`, `transcript()`, `fork()`, `rewind()`, `contextUsage()`, `openElsewhere()` / `watchOpenElsewhere()` (keep one writer per session), `isArchived()` / `unarchive()`, `projectlessDirs()`, `mcpServers()`, `accounts()` (plan and usage limits), `openCodeStats()`, `backgroundActivity()`, `backgroundTasks()` (with output tails, last 4000 bytes), `steer()` / `unsteer()`, and flags `selfWakes`, `holdsTurns`, `mcpPerFolder`, `steersByPrompt`, `hubBypass`, `hubModes`.

| Harness | Source of native state |
|---|---|
| Claude Code | Claude Agent SDK session readers (`getSessionMessages`, `forkSession`, `renameSession`, `getContextUsage`); live-session registry via `claude agents --json`; rebuilds pre-compaction history from the transcript. |
| Codex | Read-only: `$CODEX_HOME/state_<n>.sqlite` (`threads.recency_at_ms`), CLI `model/list` with `models_cache.json` fallback; rewrites replayed image links. |
| OpenCode | Its local HTTP API via `opencode api` (fork, revert stage/commit, rename, messages, session stats, models); subscription usage from its own credential DB. |
| Antigravity | `agy acp` unmodified; reads only agy's config files (MCP config, `agy models`, `/usage` in print mode, its local conversation search index). Never touches its credentials. |

How sessions use these is in [01 §5.5 and §6](01-architecture-and-sessions.md#55-sidecars-interface-summary); this list exists so the ops picture (what each host needs installed and readable) is complete.

---

## 14. Phloem container (Dockerfile)

The repository's only Dockerfile builds **Phloem**, the event-bus ingress package (`packages/phloem`), not the hub. Two stages on `node:24-bookworm-slim`: build with pnpm (pinned) filtered to `@leyline/phloem...`, `pnpm deploy --prod --legacy` to `/out/phloem`; runtime as uid/gid 10001, `PHLOEM_DATA_DIR=/data` (volume), `PHLOEM_LISTEN=0.0.0.0:7360`, `EXPOSE 7360`, healthcheck `GET /healthz` every 30 s, `CMD node dist/cli.js serve`. Built from the repo root because it depends on the workspace lockfile and `@leyline/protocol`. Hubs connect to it through `events.*` / `LEYLINE_PHLOEM_*` settings (hub side: [01 §12](01-architecture-and-sessions.md#12-agents-events-on-the-home-hub-events); the service: [04 §13](04-apps-and-ui.md#13-phloem-event-ingress-and-its-ui)).
