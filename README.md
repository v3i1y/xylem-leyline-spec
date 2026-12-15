# Xylem + Leyline: a personal multi-agent workbench, specified

This repository describes, in enough detail to rebuild it, a personal setup where several AI coding agents (Claude Code, Codex, OpenCode, Antigravity) run across a few machines, talk to each other, and share one long-term memory. It has three parts:

| Part | What it is | Where |
|---|---|---|
| **Xylem** | A Markdown knowledge server. Every document is a row in PostgreSQL (body, abstract, JSON metadata). Agents use it over MCP like a file system with optimistic versioning, plus managed wiki links and hybrid search (BM25 + vectors + LLM reranking) with cited answers. Includes a web editor. | [xylem/](xylem/README.md) |
| **Leyline** | A multi-host hub that runs and orchestrates coding agents. One hub per machine drives each agent harness through ACP; hubs link over SSH into a cluster. Every agent session gets an MCP server for delegating tasks, messaging other sessions, running multi-agent workflows, scheduling future turns and asking the human for decisions or secrets. Clients: desktop app, web UI, iPhone/iPad and watch apps. | [leyline/](leyline/README.md) |
| **Irminsul** | A memory convention, not a program. A Xylem vault laid out as episodic journals, semantic topics and procedural skills, plus a README of standing instructions that Leyline injects into every session. Agents query it before work and write back what they learn. | [irminsul/](irminsul/README.md) |

The specs describe behavior at one point in time (December 2026). They were written by reading the source of the reference implementations; no source code is included, only behavior, contracts, data shapes and the reasons behind them. Each part's README names the exact reference revision.

## How the parts connect

```mermaid
flowchart LR
  human([You])
  subgraph Clients
    app[Desktop / web /<br/>phone / watch apps]
  end
  subgraph Cluster["Leyline cluster (one hub per machine, linked over SSH)"]
    hubA[Hub A] <-- SSH link --> hubB[Hub B]
    hubA --> agentsA[Agent sessions<br/>Claude Code, Codex, ...]
    hubB --> agentsB[Agent sessions on<br/>another host]
  end
  subgraph Memory
    xylem[Xylem server<br/>MCP + web editor]
    db[(PostgreSQL<br/>BM25 + pgvector)]
    xylem --> db
  end
  vault{{Irminsul vault<br/>journals / topics / skills / README}}

  human --> app --> hubA
  agentsA -- "Leyline MCP: delegate, message,<br/>workflows, schedules, ask user" --> hubA
  agentsA -- "MCP: search, read, write" --> xylem
  agentsB -- MCP --> xylem
  hubA -- "fetches README, injects it<br/>into every session" --> xylem
  xylem --- vault
```

- Xylem stores the vault and serves it over MCP. It knows nothing about Leyline.
- Leyline runs the agents. It discovers a Xylem MCP server registered in each harness's config, fetches the vault README from it and injects it as standing context into each session. Its scheduled tasks and workflows run the vault's weekly maintenance passes.
- Irminsul is the agreement between the two: directory layout, metadata keys, document templates and the query/learn/maintain procedures the agents follow, shipped here as ready-to-copy seed documents.

## Repository layout

```
README.md                  this file
LICENSE                    CC BY 4.0 notice
xylem/
  README.md                overview, components, reading order, minimal replica and build order
  FEATURES.md              testable checklist, P0/P1/P2
  spec/
    01-data-model-and-storage.md
    02-search-and-retrieval.md
    03-service-mcp-and-operations.md
    04-web-editor-and-clients.md
leyline/
  README.md
  FEATURES.md
  spec/
    01-architecture-and-sessions.md
    02-agent-tools-and-orchestration.md
    03-cluster-and-operations.md
    04-apps-and-ui.md
irminsul/
  README.md                overview, seed documents table, how to seed a vault, build order
  FEATURES.md
  spec/
    memory-conventions.md
    scheduled-passes.md    the weekly retrospective + upkeep curator agent, deep-research route
  skills/                  seed documents: the full vault skills (query, learn, skill-edit,
                           topic-research, retrospective, upkeep, maintain, research-in-depth
                           and its workflow script), ready to copy into a new vault
  topics/                  seed documents: the convention topics (irminsul, irminsul-memory,
                           irminsul-evidence, irminsul-research, irminsul-skill-learning)
```

`irminsul/skills/` and `irminsul/topics/` are not specs but the actual Irminsul documents agents follow, ported from the original vault with personal details replaced by placeholders. Copy them into your own vault to start ([how](irminsul/README.md#seed-documents)).

Each `FEATURES.md` is a GitHub task list. Every item is one testable behavior with a priority and a link to the spec section that defines it:

- **P0**: required for agents to use the system the same way (same tool names, same contracts).
- **P1**: makes it robust and pleasant day to day.
- **P2**: refinements and edge cases.

## Rebuilding it

Work in this order. Each part's README has a "Minimal viable replica" section with the tech choices to make up front and a step-by-step build order.

1. **Xylem P0** ([README](xylem/README.md#minimal-viable-replica), [checklist](xylem/FEATURES.md)). Storage, versioned document tools over MCP, links and hybrid search. You can point any MCP-capable agent at it once this works.
2. **Leyline P0** ([README](leyline/README.md#minimal-viable-replica), [checklist](leyline/FEATURES.md)). A single hub driving your harnesses, the per-session Leyline MCP tools and one client. Cluster items are P0 only if you want several machines; a single-host replica can skip them.
3. **Irminsul conventions** ([README](irminsul/README.md#minimal-viable-replica), [checklist](irminsul/FEATURES.md)). Create the vault layout and README in Xylem, register the server so Leyline discovers it, and copy in the [seed documents](irminsul/README.md#seed-documents) (the core skills and convention topics). Then schedule the weekly passes ([irminsul/spec/scheduled-passes.md](irminsul/spec/scheduled-passes.md)).
4. **P1 items**, then P2, area by area: finish an area's P0 items before starting another area's P1s.

Tick a checklist item only when a test shows the behavior. When a one-line checklist summary and the spec disagree, the spec wins.

Placeholders such as `<mac-hub>`, `<windows-hub>`, `<gpu-node>`, `<your-vault-host>` and `<home>` stand for your own machines and paths.

## License

The text in this repository is licensed under [CC BY 4.0](LICENSE).
