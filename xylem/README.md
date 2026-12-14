# Xylem

Xylem is a Markdown store for AI agents. Every document is one row in PostgreSQL: a Markdown body plus a short abstract and a JSON metadata object. Agents use it over MCP the way they use a file system (stat, list, glob, read, grep, write, edit, patch, move), with an optimistic version check on every write. On top of that it adds managed wiki links that survive renames, and hybrid search (BM25 + vectors + LLM reranking) with grounded, cited answers.

It is the storage engine behind an **Irminsul** vault: the shared memory of journals, topics and skills that every agent reads at session start (see [../irminsul](../irminsul)). **Leyline** agents reach it as an MCP server, either directly or through an MCP gateway.

This directory describes the reference implementation at release v0.3.8 well enough to rebuild it. It contains no source code.

## Components

```mermaid
flowchart LR
  subgraph Clients
    A[Agent harnesses<br/>Claude Code, Codex, OpenCode, ...]
    G[MCP gateway<br/>optional, aggregates many servers]
    W[Web workspace<br/>React SPA]
    P[Python client<br/>xylem-client]
  end

  subgraph Server["xylem-server (one process per database)"]
    T[Transports<br/>/rpc JSON-RPC · /mcp MCP · /readme · /health · /python/]
    D[Document service<br/>paths, versions, write lock,<br/>links, patches, grep]
    Q[Query service<br/>search, expand, answer, sql]
    S[System service<br/>README, config, status, sync]
    I[Index worker thread<br/>chunking, embedding,<br/>generations]
    M[Provider client<br/>OpenAI-compatible HTTP]
  end

  DB[(PostgreSQL 18<br/>pg_search BM25 + pgvector<br/>documents · search_gen_* · config doc)]
  LLM[Hosted model APIs<br/>embedding · expansion ·<br/>rerank · answer]
  SNAP[Hourly pg_dump snapshots]

  A -->|MCP| T
  A -->|MCP| G -->|MCP| T
  W -->|same-origin /rpc| UI[Node UI proxy] -->|JSON-RPC| T
  P -->|JSON-RPC| T
  T --> D & Q & S
  D -->|notify changed paths| I
  S --> I
  D & Q & S & I --> DB
  Q & I & S --> M --> LLM
  DB --> SNAP
```

The whole runtime is two containers (PostgreSQL and the Python server), plus the optional web UI container. There is no queue, cache server, GPU or separate search engine. Model calls go to hosted OpenAI-compatible APIs.

## Reading order

1. **[spec/01-data-model-and-storage.md](spec/01-data-model-and-storage.md)**: what a document is, the schema, versions and the write lock, all 13 `document.*` methods, managed links and move rewriting, reserved system paths. Read this first; everything else builds on it.
2. **[spec/03-service-mcp-and-operations.md](spec/03-service-mcp-and-operations.md)**: the process layout, JSON-RPC and MCP transports, the error code table, the host/origin boundary, the six `system.*` methods with the full configuration schema, deployment, snapshots and rollback.
3. **[spec/02-search-and-retrieval.md](spec/02-search-and-retrieval.md)**: the model provider client, chunking, index generations and the background worker, scopes, the `query.search` pipeline (expansion, fusion, reranking, paging), `query.answer` and `query.sql`.
4. **[spec/04-web-editor-and-clients.md](spec/04-web-editor-and-clients.md)**: the browser workspace (frontmatter projection, conflict merge, link navigation) and the Python client.
5. **[FEATURES.md](FEATURES.md)**: the consolidated checklist with P0/P1/P2 priorities. Use it to track parity.

Each topic has one home. Where two files touch the same topic, the other one links to it: the configuration schema lives in 03 §5.2, the provider client in 02 §3, snapshots in 03 §9, the complete error table in 03 §3.

## Minimal viable replica

Goal: agents can register your server over MCP and use the same tool names with the same semantics: `document_*`, `query_search`, `system_README`. Build in this order and stop after any step that already gives you what you need.

### Tech choices you must make first

| Decision | Reference choice | Notes |
|---|---|---|
| Database | PostgreSQL 18 with `pg_search` (ParadeDB BM25) and `pgvector`; the ParadeDB container ships both | A managed PostgreSQL with pgvector but no pg_search (for example Cloud SQL or AlloyDB) works only if you deliberately replace BM25 with `tsvector` + `ts_rank_cd` and accept that BM25 thresholds change meaning ([03 §12](spec/03-service-mcp-and-operations.md#12-minimal-reproduction-plan-fresh-workstation-managed-services)). |
| Server language and framework | Python 3.12, FastAPI + Uvicorn, psycopg 3, pydantic 2 strict models | Anything works if it keeps the JSON shapes, error codes and byte budgets. |
| MCP | Official MCP SDK, Streamable HTTP, stateless, JSON responses | Tool names are method names with the first dot replaced by `_`. |
| Markdown parser | markdown-it-py (CommonMark) plus a custom wiki-link inline rule | Must give exact source positions; never extract links with a regex. |
| Tokenizer | tiktoken `cl100k_base` | Used for chunk windows and every model-context budget. |
| Text search for `grep` | the `ripgrep` binary | |
| SQL validation for `query.sql` | pglast (the PostgreSQL parser) | Only needed for P1 `query.sql`. |
| Models | Any OpenAI-compatible endpoint: an embedding model, a chat model for expansion/answers, a chat model or OpenRouter Decisions for reranking | Secrets stay in environment variables; config stores only their names. |
| Access | Loopback only, or behind a VPN / authenticating reverse proxy | Xylem has no auth of its own. |

### Build order

1. **Storage core (FEATURES §1–3, P0 only).** The `documents` table, version sequence and indexes, the idempotent bootstrap, the startup database wait, virtual paths, body measurements, metadata replace semantics, the `if_version` guard and the global advisory write lock.
2. **Document API, P0 methods (FEATURES §4–5).** `stat`, `list`, `read` (body view with byte-budget paging), `write`, `edit`, `move`, `delete` and Codex-format `apply_patch` with exact preconditions and atomicity.
3. **Transports (FEATURES §17–19, P0).** `/rpc` with batching and the error table, `/mcp` with underscore tool names, single text-block results and the MCP-only defaults (`page_bytes`, `allow_truncation: false`, `detail: "brief"`), the host/origin allowlist, `/health`.
4. **README and configuration (FEATURES §20 and §8, P0).** `system.README`, `GET /readme`, the config document with `list_configs` / `get_config` / versioned `configure`, secrets by reference. At this point agents can read their master instructions and use the vault as a file system.
5. **Managed links (FEATURES §6, P0).** Wiki and Markdown link parsing with exact positions, the `links` projection, backlinks, and move rewriting. Do this before you import real content, because moves without it break references.
6. **Lexical search (FEATURES §10–13, P0 subset).** Chunking, one generation table with a BM25 index, the change-driven worker, coverage, scopes, `query.search` in `lexical` mode with byte-budgeted pages and the freshness recheck.
7. **Vectors and hybrid search (FEATURES §9, §10, §12, P0).** The provider client, batched embeddings with content-hash reuse, semantic mode, hybrid RRF fusion, query expansion and reranking on the single score scale; then replacement builds with recall-safe activation and leased cleanup so model changes never break search.
8. **Groups and answers (FEATURES §14–15, P0).** Named search groups (agents query `topics`, `skills` and a date-bounded `journals` group side by side), then `query.answer` with citation validation.
9. **Operations (FEATURES §21–22).** `system.status`, `system.sync`, hourly snapshots with a tested `template0` restore.
10. **P1 everywhere, then the web workspace and the Python client (FEATURES §23–24)** if people or scripts need them. Agents do not.

### Wiring agents to it

- Register `https://<your-vault-host>/mcp` (or `http://127.0.0.1:8080/mcp`) in each harness, for example `{"mcpServers": {"irminsul": {"url": "http://127.0.0.1:8080/mcp"}}}`.
- Create the root `readme.md` with `document.write` (`if_version: null`) holding the agents' master instructions, and have each harness inject `GET /readme` or `system_README` at session start. The vault layout and conventions that README describes are in [../irminsul](../irminsul).
- If an MCP gateway also re-exports the vault, list the gateway's host name in both `XYLEM_ALLOWED_HOSTS` and `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS` so clients do not preload two copies of the hot tools.
