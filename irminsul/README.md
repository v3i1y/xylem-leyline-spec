# Irminsul

Irminsul is the long-term memory that coding agents share. It is not a separate service. It is a set of conventions for what goes into a Markdown vault served by [Xylem](../xylem/), plus the way [Leyline](../leyline/) hands that vault's README to every agent session. Agents record what happened (journals), what is currently understood (topics) and how to do things (skills), and they keep it tidy with scheduled retrospective and upkeep passes.

## How it depends on Xylem and Leyline

| Piece | What Irminsul needs from it | Spec |
|---|---|---|
| **Xylem** (vault server) | Versioned document storage with vault-unique slugs and opaque JSON metadata; server-managed wikilinks that are rewritten on move; hybrid search with scopes, `metadata_contains`, `time_range` and named groups; read-only `query.sql`; `system.README` and `GET /readme` for the root `readme.md`; MCP tools with `query_search` and `document_read` preloaded | [xylem/spec](../xylem/spec/01-data-model-and-storage.md) |
| **Leyline** (agent hub) | Finds the vault in each harness's own MCP config, caches the README and injects it as a hidden note before a session's first prompt and again after compaction; incognito mode; `!` / `$` vault references in the composer; persistent agents, scheduled tasks and workflows to run the weekly passes ([spec/scheduled-passes.md](spec/scheduled-passes.md)) | [leyline/spec](../leyline/spec/01-architecture-and-sessions.md) |
| **Vault content** (Irminsul itself) | The `journals/` `topics/` `skills/` layout, metadata keys, README regions, document templates, and the learning, retrospective and upkeep skills | [spec/memory-conventions.md](spec/memory-conventions.md); full skills and topics in [skills/](skills/) and [topics/](topics/) |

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
4. §7-9: the querying convention, the learning workflows and document templates. §8 summarizes the procedures; the full versions are the [seed documents](#seed-documents) below.
5. §10-11: bootstrapping a new vault and known gaps.
6. [spec/scheduled-passes.md](spec/scheduled-passes.md): how the weekly retrospective and upkeep are scheduled (a persistent Leyline curator agent) and the deep-research workflow route.
7. [FEATURES.md](FEATURES.md): the checklist to tick as your replica reaches parity.
8. For server detail, the Xylem specs ([storage](../xylem/spec/01-data-model-and-storage.md), [search](../xylem/spec/02-search-and-retrieval.md), [service and MCP](../xylem/spec/03-service-mcp-and-operations.md)) and the Leyline specs ([sessions and priming](../leyline/spec/01-architecture-and-sessions.md), [scheduled tasks and workflows](../leyline/spec/02-agent-tools-and-orchestration.md)).

## Seed documents

[skills/](skills/) and [topics/](topics/) hold the full Irminsul procedures and convention articles from the original vault, ported for reuse: personal names, hosts and private projects are replaced by placeholders such as `<host-a>` and `<gpu-node>`. They are the real documents agents follow, not summaries. [spec/memory-conventions.md](spec/memory-conventions.md) §8 summarizes them; where the two differ, the seed document wins.

Each file starts with a YAML block holding the document's `abstract` and `metadata`. That block is only a way to ship them as files: Xylem stores abstract and metadata as separate fields, and a body must never contain front matter (spec §3). Links between them are vault wikilinks (`[[irminsul-learn]]`), which Xylem resolves by slug once the documents are in the vault; on GitHub they show as plain text.

### Skills (`skills/`)

| Document | Purpose | When it runs |
|---|---|---|
| [irminsul-query](skills/irminsul-query.md) | Find topics, skills and journals: curated reads, grouped search, progressive reading, which search mode fits, and the tool-argument mistakes agents repeat | Start of every task, and whenever a step needs past evidence |
| [irminsul-learn](skills/irminsul-learn.md) | Online learning: append the episode to the session's day journal, then a depth-0 topic correction or skill feedback | When a README learning trigger fires, in a subagent |
| [irminsul-skill-edit](skills/irminsul-skill-edit.md) | Create or revise a skill: decide the unit, diagnose the cause, standard shape, version-guarded persist, labeled proposals | A "remember how to do this" request, a failed or unclear instruction, or a recurring retrospective pattern |
| [irminsul-topic-research](skills/irminsul-topic-research.md) | Research a topic with a bounded breadth-first frontier to a self-contained article; queue only concrete checks as jobs | Dedicated research, a queued `jobs/research` item, the retrospective's topic step, upkeep's "deepen" step |
| [irminsul-retrospective](skills/irminsul-retrospective.md) | Review a period: window, source coverage, period journal, topic enrichment, skill formation, repeated tool failures, README curation | Weekly (scheduled, first) or for a requested window |
| [irminsul-upkeep](skills/irminsul-upkeep.md) | Whole-vault health: inventory by size, age and usage, then compact, merge, deepen, trim or demote within a budget | Weekly, right after the retrospective, or a whole-vault tidy request |
| [irminsul-maintain](skills/irminsul-maintain.md) | Repair broken routes and drifted conventions; curate the README's agent region while keeping the user region byte-for-byte | A broken link or duplicate procedure; the curation step at the end of retrospective and upkeep |
| [research-in-depth](skills/research-in-depth.md) | Deep research on a question needing many sources and one cited report, fanned out through a Leyline workflow, delegated tasks or subagents, then folded back into topics | A multi-source research request |
| [research-in-depth-workflow](skills/research-in-depth-workflow.md) | Not a procedure: the verbatim `irminsul-deep-research` Leyline workflow script used by route 1 of research-in-depth | Opened only to install or refresh the script |

### Topics (`topics/`)

| Document | Purpose | When it is read |
|---|---|---|
| [irminsul](topics/irminsul.md) | Architecture and ownership boundaries, the three memories, README instructions, online and retrospective learning, evidence, persistence | Orientation; the root of the convention topics |
| [irminsul-memory](topics/irminsul-memory.md) | The single home for journal dating, session journals, topic identity, job vocabulary, metadata, tags, links, versions and README ownership | Whenever an agent writes a document or checks a convention |
| [irminsul-evidence](topics/irminsul-evidence.md) | Source provenance, event versus access time, host identity, evidence ancestry, conflicts and coverage gaps | When deciding what a source supports, or recording a host or reference |
| [irminsul-research](topics/irminsul-research.md) | Why topic research is bounded the way it is, and the finished-article standard | Rationale behind topic-research and upkeep's deepen step |
| [irminsul-skill-learning](topics/irminsul-skill-learning.md) | Why skills form, compose and improve the way they do: usage-based curation, the diagnosis table, proposals | Rationale behind skill-edit and README curation |

### Seed a new vault

1. Deploy and register Xylem first (build steps 1 and 3 below).
2. For each file in `skills/` and `topics/`, split the leading YAML block from the body and call `document.write` with `path` set to the same relative path (`skills/irminsul-learn.md`, `topics/irminsul-memory.md`), `content` set to the body without the YAML block, `abstract` and `metadata` from the block, and `if_version: null`. Write all of them before checking links, because a link to a slug that does not exist yet stays unresolved until the target appears.
3. Read each one back with `view: "links"` and confirm every `[[slug]]` resolves. A few references deliberately point at documents your vault may not have (a source-selection skill such as `find-sources`, a runtime topic such as `irminsul-runtime`, Xylem API topics); the skills say "if the vault has one". Either write those for your deployment or leave them as plain text.
4. Write `readme.md` from the templates: the user-managed region covering the list in spec §5.2, and an agent-managed region whose Curated Skills list links the seed skills (start with irminsul-query, irminsul-learn, irminsul-skill-edit, irminsul-topic-research, irminsul-retrospective, irminsul-upkeep and irminsul-maintain under a "Vault learning and upkeep" group). Leave the Memory Summary short; the first retrospective fills it.
5. Adapt the placeholders. Replace `<host-a>`, `<gpu-node>` and similar with your own host names where the text is an instruction (for example the hosts the retrospective sweeps for agent memory files). Example evidence counts ("four journals in one week") are history from the original vault; keep or drop them.
6. From then on the vault copy is the source of truth. Never re-copy these files over a live vault: that erases what agents learned since ([topics/irminsul.md](topics/irminsul.md), "Persistence and evolution").

## Minimal viable replica

Build in this order. Each step is usable on its own, so you can stop after step 3 and still have working memory.

1. **Vault server (Xylem P0).** PostgreSQL 16-18 with `pgvector` and a BM25 extension (for example ParadeDB `pg_search`), or Postgres full-text search as a deliberate substitute on a managed database. Any OpenAI-compatible embedding endpoint; a reranker is optional. Implement the document API with `if_version` guards, managed wikilinks, scoped and grouped `query.search`, `system.README`, and the MCP endpoint. Follow [xylem/spec/03 §12](../xylem/spec/03-service-mcp-and-operations.md). Keep it on loopback or behind an authenticating proxy or VPN; Xylem has no auth of its own.
   Checklist: three memory directories, vault-unique slugs, version token, wikilinks resolve, grouped search, root README served.
2. **Seed the vault (convention P0).** Copy the [seed documents](#seed-documents) from [skills/](skills/) and [topics/](topics/) into the vault at the same paths, then write `readme.md` with the user-managed and agent-managed regions (spec §5.2 and the templates in §9). The seed topics already include the conventions topic ([topics/irminsul-memory.md](topics/irminsul-memory.md)) that restates spec §2-4 from inside the vault.
   Checklist: abstract on every memory document, metadata keys, whole-object metadata writes, user and agent regions, every seed document written.
3. **Register the vault in every harness** under the name `irminsul` with an HTTP URL ending in `/mcp` (Claude Code at user scope). Without Leyline, a session-start hook that fetches `GET /readme` gives you the README injection; agents can already search, learn and write journals.
4. **Leyline injection (P0).** Vault discovery from harness config, the README cache with 5-minute refresh, priming before the first prompt, and re-priming after compaction.
   Checklist: vault discovery, periodic refresh and README cache, priming before the first prompt, re-prime after compaction, online learning by subagent.
5. **Weekly passes (P1).** Create a persistent Leyline curator agent with one weekly scheduled task that runs the retrospective and then upkeep ([spec/scheduled-passes.md](spec/scheduled-passes.md)). Add `tags` and `event_date` to `search.metadata_fields` and directory `contexts` so the reranker can tell memory kinds and dates apart.
6. **Polish (P1-P2).** Incognito mode, the composer `!` / `$` pickers, the curated skills list and memory summary, research jobs, and tool preloading.

Finish with the end-to-end check in [FEATURES.md](FEATURES.md): a new Leyline session shows the README note, `GET /readme` returns the body, and a grouped search returns separate `topics` and `skills` groups.

Tech choices you must make up front: the Postgres flavor (self-hosted with BM25 vs managed with full-text fallback), the embedding and optional reranker provider, how the vault is reached securely from every machine (loopback, VPN or an authenticating proxy, with its host added to Xylem's allowed hosts and origins), and where the hub runs the weekly passes.
