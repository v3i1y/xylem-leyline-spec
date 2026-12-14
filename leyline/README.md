# Leyline

Leyline runs several coding-agent harnesses (Claude Code, Codex, OpenCode, Antigravity) from one place. Each host runs one **hub**: a Node.js daemon that drives every harness through its Agent Client Protocol (ACP) adapter, lets any number of clients watch and drive the same sessions, and gives every agent session an MCP server for delegating work, messaging other sessions, running multi-agent workflows, scheduling its own future turns and asking the human for decisions or secrets. Hubs on different hosts link over SSH into one cluster, so one client (or one agent) can use every machine the user can SSH to.

Clients are a desktop app (Electron), the same UI served by each hub as a web app, and native iPhone/iPad and Apple Watch apps. Leyline stores no transcripts: the harnesses own history, so sessions started in a harness's own CLI or app show up and continue in Leyline.

This folder is a rebuild spec, not source code. It describes behavior, contracts and the reasons behind them, at the reference revision noted in each file.

## Components

```mermaid
flowchart LR
  subgraph Clients
    desk[Desktop app<br/>Electron + React UI]
    web[Web UI<br/>served by each hub]
    ios[iPhone / iPad app]
    watch[Watch app]
  end

  subgraph HostA[Host A]
    hubA[Leyline hub<br/>/acp · /mcp · hub.db]
    adA[ACP adapters<br/>claude · codex · opencode · agy]
    harA[Harness CLIs and<br/>their native state]
    hubA -- stdio ACP --> adA --> harA
    hubA -. sidecars read .-> harA
    adA -- "MCP (per-session token)" --> hubA
  end

  subgraph HostB[Host B]
    hubB[Leyline hub]
  end

  desk -- "ACP over WebSocket" --> hubA
  web --> hubA
  ios -- "wss + bearer token" --> hubA
  watch -- "ACP over Streamable HTTP" --> hubA
  hubA -- "ssh -L to peer.sock<br/>(gossip, relay, peer API)" --> hubB

  hubA -- "POST events" --> phloem[Phloem ingress]
  phloem --> nats[(NATS JetStream<br/>EVENTS stream)]
  nats -- "durable consumer" --> hubA
  hubA -- "push / dismiss" --> relay[Push relay] --> ios
  hubA -. "optional" .-> vault[Irminsul / Xylem<br/>memory vault MCP]
  hubA -. "optional" .-> stt[Speech-to-text<br/>OpenAI-compatible]
```

| Component | What it does | Spec |
|---|---|---|
| Hub | Sessions, adapters, permissions, harness settings, persistent agents, event inbox, SQLite state | [01](spec/01-architecture-and-sessions.md) |
| Agent MCP server (`/mcp` on the hub) | Delegation, messaging, workflows, schedules, requests, secrets, worksheets, backlog, pins | [02](spec/02-agent-tools-and-orchestration.md) |
| Cluster and operations | Pairing, SSH links, gossip, relay, peer API, restart drain, host guards, push, install and release | [03](spec/03-cluster-and-operations.md) |
| Clients | Client library, desktop and web UI, phone and watch apps, dictation, notifications | [04](spec/04-apps-and-ui.md) |
| Phloem (optional) | Event ingress: webhooks, schema registry, mail poller, publishing to NATS JetStream | [04 §13](spec/04-apps-and-ui.md#13-phloem-event-ingress-and-its-ui), [01 §12](spec/01-architecture-and-sessions.md#12-agents-events-on-the-home-hub-events) |
| Push relay (optional, external) | Holds APNs credentials and a device registry; hubs post pushes and dismissals to it | [03 §9](spec/03-cluster-and-operations.md#9-push-notifications) |
| Memory vault (optional, external) | The Irminsul README the hub puts before each session's context | [01 §7.6](spec/01-architecture-and-sessions.md#76-context-priming-context-primingts), [../irminsul](../irminsul/spec/memory-conventions.md) |

## Reading order

1. [spec/01-architecture-and-sessions.md](spec/01-architecture-and-sessions.md): design principles first (section 1), then the hub process, `hub.db`, adapters, the session model and permissions. Sections 9–12 (harness settings, harness ops, persistent agents, events) can wait until you need them.
2. [spec/02-agent-tools-and-orchestration.md](spec/02-agent-tools-and-orchestration.md): the MCP tool surface agents use, the workflow runtime, scheduled tasks and the request/secret/worksheet flows. Read §1–2 and §13 (rebuild notes) even if you skip the rest.
3. [spec/04-apps-and-ui.md](spec/04-apps-and-ui.md): the client library (§2) before any UI, then the desktop/web UI. The phone and watch apps (§15–16) are separate projects.
4. [spec/03-cluster-and-operations.md](spec/03-cluster-and-operations.md): §1 (listeners, auth, admin socket) and §11 (installing a hub) are needed from day one; pairing, cluster, relay and push only once you run more than one host or a phone.
5. [FEATURES.md](FEATURES.md): the checklist to track parity.

Where two files cover the same topic, one is canonical and the other links to it (each spec's intro says which).

## Minimal viable replica

The order below gets a working single-host setup first, then adds what makes it pleasant, then multi-host. Section numbers refer to [FEATURES.md](FEATURES.md).

### Tech choices to make up front

| Choice | Reference uses | Notes |
|---|---|---|
| Runtime and language | Node 24, TypeScript strict ESM, pnpm workspace | The ACP SDK and the Claude/Codex adapters are npm packages, so a Node hub is the path of least resistance. |
| Agent protocol | ACP v1 via `@agentclientprotocol/sdk`, its WebSocket server for `/acp` | The hub is an ACP *client* to adapters and an ACP *agent* to its own clients. |
| Harness adapters | `claude-agent-acp`, `codex-acp` (npm deps, with small patches), `opencode acp`, `agy acp` (from PATH) | Start with one harness; the design is harness-neutral. |
| Hub state | SQLite (`node:sqlite`), one file, WAL | No transcripts stored. |
| Agent tool transport | MCP over plain HTTP JSON-RPC on the hub, per-session bearer tokens | Keep every tool under a 50 s budget. |
| Workflow sandbox | Forked Node process + `vm` context | Determinism boundary, not a security boundary. |
| UI | React 19, Tailwind 4, shadcn-style Radix components; Electron for desktop | One renderer for desktop and browser. |
| Cluster transport | OpenSSH `-L` forwards to a Unix socket per hub | No new network trust; mirrors SSH access. |
| Service manager | launchd LaunchAgent (macOS), systemd user unit (Linux), scheduled task + runner (Windows) | Needed for self-restart (exit code 75). |
| Optional services | NATS JetStream + Phloem (events), an APNs push relay, an OpenAI-compatible speech-to-text endpoint, an MCP memory vault | All optional; each feature hides when its service is not configured. |

### Build order

1. **Hub skeleton** (P0 of §1–2): monorepo, protocol package, config, `hub.db`, `/acp` and `/healthz`, origin allowlist, token auth with `LEYLINE_AUTH=none` on loopback for now, admin socket and CLI, a fake ACP agent for tests.
2. **One harness end to end** (P0 of §3–5): lazy adapter process with crash recovery, merged session list, new/load/prompt/cancel, replay buffer and fan-out, prompt queue, session state notifications, titles and pins, scratch folders for projectless sessions.
3. **Permissions** (P0 of §6): fan-out of permission requests and forms to every client, first answer wins; mode ranks and the ceiling.
4. **Client library and desktop/web UI** (P0 of §27–33, §36): `connectHub`, `HubStore`, transcript reducer; sidebar, session view with permission/question cards, composer, Home. Serve the same build from the hub.
5. **Install as a service** (P0 of §26): LaunchAgent / systemd unit / Windows runner, so restarts work. At this point the replica is usable on one host.
6. **Agent MCP server** (P0 of §8–10, §13–14): `/mcp` with per-session tokens injected into every session, `delegate_task`, `send_message`, `read_session`, scheduled tasks, `request_user`, `request_secret`, plus the mailbox wakes from §4 that deliver their results.
7. **Workflows** (P0 of §11): script host, `agent()`, `parallel`/`pipeline`, framing, `submit_result`, journal and resume. Then the restart drain (P0 of §23) so a rollout does not kill running work.
8. **Daily-use P1s**: steering, background tasks, unread/archive, auto-titles, fork/rewind, settings that survive reloads, context priming from the memory vault, auto-compaction, Inbox and worksheets UI, notifications, harness settings and status.
9. **Multi-host** (P0 of §19–22): pairing with codes (switch auth to `pair`), node identity, peer socket, `ssh -L` links, gossip, relay, the peer API and `node` on tools.
10. **Phone and extras**: push relay (§25), iPhone/iPad app (§41), watch (§42), dictation (§37), persistent agents and events (§17–18, §39), host guards (§24), browser integration (§40).

### What to leave out at first

- Persistent agents and the event bus (sections 17–18): a separate subsystem with its own stream and service.
- Permission review (an automated reviewer session): only matters once sessions run in automatic modes and the harness still asks.
- Antigravity and OpenCode special cases (hub-provided modes, steering by prompt, folder-scoped MCP tokens): only if you run those harnesses.
- Keep-awake and memory/disk guards: useful on laptops and busy build hosts, not needed for correctness.
