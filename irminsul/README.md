# Irminsul

Irminsul is the long-term memory that coding agents share. It is not a separate service. It is a set of conventions for what goes into a Markdown vault served by [Xylem](../xylem/), plus the way [Leyline](../leyline/) hands that vault's README to every agent session. Agents record what happened (journals), what is currently understood (topics) and how to do things (skills), and they keep it tidy with scheduled retrospective and upkeep passes.

## How it depends on Xylem and Leyline

| Piece | What Irminsul needs from it | Spec |
|---|---|---|
| **Xylem** (vault server) | Versioned document storage with vault-unique slugs and opaque JSON metadata; server-managed wikilinks that are rewritten on move; hybrid search with scopes, `metadata_contains`, `time_range` and named groups; read-only `query.sql`; `system.README` and `GET /readme` for the root `readme.md`; MCP tools with `query_search` and `document_read` preloaded | [xylem/spec](../xylem/spec/01-data-model-and-storage.md) |
| **Leyline** (agent hub) | Finds the vault in each harness's own MCP config, caches the README and injects it as a hidden note before a session's first prompt and again after compaction; incognito mode; `!` / `$` vault references in the composer; scheduled tasks and workflows to run the weekly passes | [leyline/spec](../leyline/spec/01-architecture-and-sessions.md) |
| **Vault content** (Irminsul itself) | The `journals/` `topics/` `skills/` layout, metadata keys, README regions, document templates, and the learning, retrospective and upkeep skills | [spec/memory-conventions.md](spec/memory-conventions.md) |

Neither server knows what a journal, topic or skill is. Every Irminsul rule is followed by agents and checked only by the periodic passes. That keeps the servers generic: you change the memory model by editing vault documents, not by shipping code.

## Components

```mermaid
flowchart LR
  subgraph Harnesses["Agent harnesses (Claude Code, Codex, Antigravity, ...)"]
    A1[Agent session]
    CFG[(Harness MCP config<br/>server named 'irminsul')]
  end
  subgraph Hub["Leyline hub"]
    DISC[Vault discovery<br/>every 5 min]
    CACHE[README cache]
    PRIME[Priming state<br/>per session]
    SCHED[Scheduled tasks /<br/>workflows]
  end
  subgraph Xylem["Xylem server"]
    RPC["/rpc JSON-RPC"]
    MCP["/mcp MCP tools"]
    RD["/readme"]
    PG[(PostgreSQL<br/>+ pgvector + BM25)]
  end
  subgraph Vault["Vault content (Irminsul)"]
    README[readme.md]
    J[journals/YYYY-MM-DD/]
    T[topics/]
    S[skills/]
    JOBS[jobs/research/]
  end
  CFG --> DISC --> RPC
  RPC -->|system.README| CACHE --> PRIME -->|hidden leyline-note| A1
  A1 -->|query_search, document_read/write| MCP
  SCHED -->|weekly retrospective, upkeep| A1
  RPC --- PG
  MCP --- PG
  RD --- PG
  PG --- Vault
```

Flow in one sentence: the harness registers Xylem as an MCP server named `irminsul`; the Leyline hub reads that same registration, fetches `readme.md` and puts it in front of the session; the agent then searches and writes the vault through Xylem's MCP tools, following the skills the README points to.

## Reading order

1. This README, for the shape of the system.
2. [spec/memory-conventions.md](spec/memory-conventions.md) §1-4: responsibilities, vault layout, metadata and links. This is the data contract.
3. §5-6 of the same file: the README regions and how Leyline injects the README.
4. §7-9: the querying convention, the learning workflows and document templates. These are what you write as vault skills.
5. §10-11: bootstrapping a new vault and known gaps.
6. [FEATURES.md](FEATURES.md): the checklist to tick as your replica reaches parity.
7. For server detail, the Xylem specs ([storage](../xylem/spec/01-data-model-and-storage.md), [search](../xylem/spec/02-search-and-retrieval.md), [service and MCP](../xylem/spec/03-service-mcp-and-operations.md)) and the Leyline specs ([sessions and priming](../leyline/spec/01-architecture-and-sessions.md), [scheduled tasks and workflows](../leyline/spec/02-agent-tools-and-orchestration.md)).

## Minimal viable replica

Build in this order. Each step is usable on its own, so you can stop after step 3 and still have working memory.

1. **Vault server (Xylem P0).** PostgreSQL 16-18 with `pgvector` and a BM25 extension (for example ParadeDB `pg_search`), or Postgres full-text search as a deliberate substitute on a managed database. Any OpenAI-compatible embedding endpoint; a reranker is optional. Implement the document API with `if_version` guards, managed wikilinks, scoped and grouped `query.search`, `system.README`, and the MCP endpoint. Follow [xylem/spec/03 §12](../xylem/spec/03-service-mcp-and-operations.md). Keep it on loopback or behind an authenticating proxy or VPN; Xylem has no auth of its own.
   Checklist: three memory directories, vault-unique slugs, version token, wikilinks resolve, grouped search, root README served.
2. **Seed the vault (convention P0).** Write `readme.md` with the user-managed and agent-managed regions, then the core skills: query, learn, skill-edit, topic-research, retrospective, upkeep and maintain, using the templates in spec §9. Add one conventions topic that restates spec §2-4 so agents can look it up from inside the vault.
   Checklist: abstract on every memory document, metadata keys, whole-object metadata writes, user and agent regions, core vault skills written.
3. **Register the vault in every harness** under the name `irminsul` with an HTTP URL ending in `/mcp` (Claude Code at user scope). Without Leyline, a session-start hook that fetches `GET /readme` gives you the README injection; agents can already search, learn and write journals.
4. **Leyline injection (P0).** Vault discovery from harness config, the README cache with 5-minute refresh, priming before the first prompt, and re-priming after compaction.
   Checklist: vault discovery, periodic refresh and README cache, priming before the first prompt, re-prime after compaction, online learning by subagent.
5. **Weekly passes (P1).** Schedule the retrospective and then upkeep as Leyline scheduled tasks or workflows. Add `tags` and `event_date` to `search.metadata_fields` and directory `contexts` so the reranker can tell memory kinds and dates apart.
6. **Polish (P1-P2).** Incognito mode, the composer `!` / `$` pickers, the curated skills list and memory summary, research jobs, and tool preloading.

Finish with the end-to-end check in [FEATURES.md](FEATURES.md): a new Leyline session shows the README note, `GET /readme` returns the body, and a grouped search returns separate `topics` and `skills` groups.

Tech choices you must make up front: the Postgres flavor (self-hosted with BM25 vs managed with full-text fallback), the embedding and optional reranker provider, how the vault is reached securely from every machine (loopback, VPN or an authenticating proxy, with its host added to Xylem's allowed hosts and origins), and where the hub runs the weekly passes.
