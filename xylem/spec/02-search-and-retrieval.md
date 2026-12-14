# Xylem search and retrieval

Xylem turns its stored Markdown documents into a searchable index: token-window chunks in PostgreSQL, a BM25 index (pg_search) and exact-cosine vectors (pgvector), kept current by one in-process background worker. On top of that index sit four read-only query methods: `query.search` (lexical, semantic or hybrid search with query expansion, rank fusion and LLM reranking), `query.expand`, `query.sql` (one validated read-only SELECT) and `query.answer` (grounded answers with checked citations). This document describes the retrieval half: indexing, model providers, the search pipeline, paging and the query API contracts. Document storage and the chunk tables' source rows are in [01-data-model-and-storage.md](01-data-model-and-storage.md); transports, the configuration methods (`system.configure`, `system.status`, `system.sync`) and the full configuration schema are in [03-service-mcp-and-operations.md](03-service-mcp-and-operations.md).

Reference revision: Xylem v0.3.8. The reference implementation is Python (pydantic models, psycopg 3, httpx, tiktoken, pglast) against PostgreSQL 18 with `pg_search` 0.25.6 and `pgvector` 0.8.4 (the ParadeDB image bundles both).

## 1. Design principles

- **Markdown is the source of truth; the index is derived.** Search tables can be dropped and rebuilt from the `documents` table at any time. Every hit is rechecked against the current document version before it is returned.
- **Hosted models through small, role-based contracts.** Embedding, expansion, answer and reranking are separate "roles", each bound to an OpenAI-compatible endpoint by configuration. No local model is required.
- **No silent fallbacks.** If BM25 is unavailable the search fails with `-32004`; it never substitutes PostgreSQL's native text ranking. If a required model (expansion, reranking, answer, embedding) is not configured, the call fails as unavailable instead of quietly degrading to lexical search.
- **One score scale per request.** Reranked and un-reranked candidates share one formula, so `min_score` and ordering stay consistent even when only part of the pool fits the reranker's context.
- **Model output never fails the caller's search.** Bad BM25 syntax produced by the expansion model falls back to a plain-word match or is dropped; bad syntax typed by the caller is reported as the caller's error with a hint.
- **Credentials and document text never leak into errors or logs.** Provider errors keep only short identifiers (type, code, param, request id); logged failures keep the exception class, SQLSTATE and allowlisted data.
- QMD (an open-source local Markdown search tool) was the capability reference: hybrid probes, RRF fusion, passage selection, reranking blended with retrieval rank, and "strong lexical match skips expansion". Xylem reimplements the ideas on PostgreSQL; exact score parity with QMD is not a goal.

## 2. Configuration that drives retrieval

Configuration lives as validated JSON in the metadata of a reserved document (`_system/config/xylem-config.md`) and is edited key by key through the System API with optimistic versioning. The complete schema, its validation rules (provider URLs, `env:` secret references, the reranking-connection parameter guard), `required_work` and the legacy in-memory upgrades are specified once in [03 §5.2](03-service-mcp-and-operations.md#52-configuration-storage-and-methods). All models are strict: unknown fields are rejected. The retrieval-relevant keys and their defaults:

| Key | Shape | Default |
|---|---|---|
| `providers` | `{name: {base_url, api_key_env, generation_api: "chat_completions", structured_output: "json_schema" \| "json_object" \| "prompted_json"}}` | `openai`: `https://api.openai.com/v1`, `OPENAI_API_KEY`, `chat_completions`, `json_schema` |
| `models.embedding` | `{provider, model, dimensions (1..16000)}` or null | `openai` / `text-embedding-3-small` / 1536 |
| `models.expansion` | `{provider, model}` or null | `openai` / `gpt-6-luna` |
| `models.answer` | `{provider, model}` or null | `openai` / `gpt-6-luna` |
| `reranking_model` | `{type, url, apikey, parameters, context_tokens?}` or null | `openai-completions`, `https://api.openai.com/v1/chat/completions`, `env:OPENAI_API_KEY`, `{model: gpt-6-luna, reasoning_effort: none, max_completion_tokens: 4096}` |
| `collections` | `{name: {directories[], exclude_directories[], glob}}` | `notes`: `directories: [""]` (root), excludes `_system` and `operations`, glob `**/*.md` |
| `contexts` | `[{directory, text}]` | `[]` |
| `default_scope` | a Scope (section 6) | `{collections: ["notes"]}` |
| `chunking` | `{tokens > 0, overlap >= 0, overlap < tokens}` | `{tokens: 700, overlap: 100}` |
| `search` | `{lexical_confidence?, metadata_fields[], page_bytes, snippet_chars}` | `metadata_fields: []`, `page_bytes: 32000`, `snippet_chars: 600`, no lexical confidence |
| `answer` | `{retrieval_limit (1..200), max_evidence_tokens}` | `{retrieval_limit: 8, max_evidence_tokens: 12000}` |

How retrieval reads these keys:

- `providers` store only the *name* of the secret's environment variable (`api_key_env`); the client reads the secret at call time (section 3).
- `reranking_model` is a self-contained connection, independent of `providers`: `type` is `openai-completions` (Chat Completions with a JSON score schema) or `openrouter-decisions` (a native "Decisions" score API), `url` is the exact endpoint, `apikey` is `env:<VARNAME>`, `parameters` are passed through to the provider (with `parameters.model` required), and `context_tokens` (null = 32,000) sizes the rerank prefix (section 7.6).
- The **embedding space** is `{model, dimensions, base_url}`. Only a change to it, to `collections` or to `chunking` needs a re-index (`required_work: sync`); renaming a provider entry or its credential variable keeps existing vectors valid (section 5.2).

## 3. Model provider client

One small HTTP client (`ProviderClient`) serves every role. It speaks OpenAI-compatible JSON over httpx.

**Transport defaults.** 90 s read timeout, 5 s connect timeout, transport-level retry of connection failures (2), no redirects. Authentication is `Authorization: Bearer <secret>`, where the secret is read from the environment variable the provider names at call time; a missing variable fails with reason `credential`, a null role fails with reason `disabled`.

**Retries.** At most one client retry, and only for HTTP 429/502/503/504. The wait is `Retry-After` when present (seconds or HTTP date, clamped to 1 h), else 1–1.5 s with jitter; if the provider asks for more than 10 s, the client does not retry. Separately, failures are tagged `retryable: true` for HTTP 408/409/425/429/500/502/503/504, timeouts and transient connection errors (not an unsupported URL scheme), so callers can decide. The request id is taken from the `x-request-id` or `request-id` header when it is a short token.

**Error shape.** A `ProviderError` carries `{provider, reason, retryable, http_status?, error_type?, error_code?, error_param?, retry_after?, request_id?}`. Reasons: `timeout`, `connect`, `http`, `invalid_json`, `invalid_response`, `invalid_vector`, `incomplete`, `unsupported`, `credential`, `disabled`, `unavailable`. Messages are fixed strings ("Provider rejected the credential", "Provider rate limit or quota reached", ...). Response bodies are never copied: only `error.type/code/param` survive, and only when they look like short codes (`[A-Za-z0-9_.:\[\]-]{1,80}`), do not start with `sk-` and do not overlap the secret. Bodies over 64 KiB are not parsed.

**Embeddings** (`POST {base_url}/embeddings` with `{model, input[], dimensions, encoding_format: "float"}`). The client validates: one item per input, unique in-range `index` values, exact dimension count, numeric and finite values, and not an all-zero vector (cosine distance is undefined for it). Bad vectors raise reason `invalid_vector`, which the indexer treats as the document's fault.

**Structured generation** (`POST {base_url}/chat/completions`). The system message is the task text followed by "Return one JSON object matching this schema:" and the JSON schema. The payload sets `max_completion_tokens` (default 4096) and, for `gpt-6*` models, `reasoning_effort: "none"`. `structured_output` picks `response_format`: strict `json_schema` (named, `strict: true`), `json_object`, or none (`prompted_json`). Caller `parameters` (used by the reranker) are merged in last: they may switch the response format, and a `max_tokens` replaces `max_completion_tokens`. The response must have exactly one choice with `finish_reason: "stop"`, no refusal, no tool calls, string content that parses as a finite JSON object and validates against the schema (Draft 2020-12). Anything else fails as `invalid_response` / `incomplete`.

**Decisions** (`POST <exact url>` with `{...parameters, model, state, questions}`). The response must contain an `answers` object and a `model` string.

**Observations.** Each call records, per thread, `{provider, model, checked_at, status: verified|error, provider_fingerprint, reported_model?, error?, http_status?, usage?}`, where usage keeps only token counts (`input_tokens`, `output_tokens`, `prompt_tokens`, `completion_tokens` and their `*_details`) and `cost`. Observations are thread-local, so concurrent requests never mix them, and an observation is ignored once the provider entry it was made with changes. `identity()` exposes the configured provider/model plus the provider-reported model; it is used in `explain`, `query.expand` and `query.answer` results and by model probes in `system.status`.

Prompts sent to models are compact JSON with raw Unicode (`separators=(",",":")`, `ensure_ascii=False`), so tokens carry content rather than escaping.

## 4. Chunking

`CHUNKER_VERSION = "cl100k-source-windows-v1"`. Chunking is deterministic and keeps exact byte and line spans into the Markdown source.

- Tokenizer: tiktoken `cl100k_base`, special tokens treated as text.
- **Body**: sliding windows of `tokens` tokens advancing by `tokens - overlap` (defaults 700/100). Window edges are moved outward to UTF-8 code-point boundaries so each chunk is valid text and an exact byte slice of the body. Each body chunk records `start_offset`/`end_offset` (bytes) and 1-based `start_line`/`end_line`, where line starts are found after `\r\n`, `\r` or `\n`.
- **Abstract**: same windowing, but "bounded": a window is shrunk until its decoded text is at most `tokens` tokens (completing a split code point can add tokens), and the next window starts before the previous end so no text is skipped. Abstract chunks have null offsets and lines.
- **Slug**: one chunk holding the slug text.
- Every chunk gets an `ordinal` (position in the list: body chunks, then abstract, then slug) and `content_hash` = SHA-256 of its content. The hash lets the indexer reuse an existing vector when a chunk's text did not change.

Hits therefore report a `field` of `body`, `abstract` or `slug`.

## 5. Index generations and the background worker

### 5.1 Storage layout

The index is a set of **generation tables** named `search_gen_<32 hex>`. Each generation corresponds to one *manifest*: chunking settings, collections and embedding binding. Columns:

| Column | Type | Notes |
|---|---|---|
| `id` | bigint identity PK | BM25 key field |
| `document_slug` | text | documents are keyed by a global slug |
| `document_version` | bigint | the source version the chunk was cut from |
| `ordinal` | int | `UNIQUE(document_slug, ordinal)` |
| `field` | text | `body`, `abstract`, `slug` |
| `content` | text | chunk text |
| `start_line`, `end_line`, `start_offset`, `end_offset` | int / bigint | null for abstract/slug |
| `content_hash` | text | SHA-256 of content |
| `index_fingerprint` | text | hash of chunker version + chunking + collections |
| `embedding` | `vector(dimensions)` | null until embedded (`vector(1)` when no embedding model) |
| `embedding_fingerprint` | text | opaque token of the embedding binding |

- The table is created `WITH (fillfactor=50)`. Chunk rows are inserted without vectors and updated once when embedded; leaving half of each page free keeps that update HOT, so pg_search does not index the row a second time. The worker also stamps `embedding_fingerprint` at insert time so the later vector write does not grow the row.
- Each generation has exactly one BM25 index: `CREATE INDEX <table>_bm25 ON <table> USING bm25 (id, content, document_slug) WITH (key_field='id')`. Presence is checked by access method (`bm25`), not by name, because pg_search allows only one per table.
- A view `search_chunks` points at the active generation (for ad-hoc inspection).
- Vector search is **exact** cosine (`1 - (embedding <=> query)`); there is no HNSW/IVF index. Backlog: add an approximate index once per-probe semantic time grows (measured at about 13–23 ms per probe at 1.5k–3k chunks).
- The psycopg pool runs with `prepare_threshold=None`: pg_search 0.25.6 fails on cached generic plans of server-side prepared statements, which surfaced as intermittent lexical-search errors.

### 5.2 Index state

The worker's state is JSON in the metadata of a reserved, system-managed document (`_system/index-state/xylem-index-state.md`):

- `active`: manifest of the serving generation `{table, created_at, embedding_binding, providers, embedding_fingerprint, index_fingerprint, chunking, collections}`.
- `building`: manifest of a replacement generation, plus build fields `{operation, force_slugs, embed, started_at, failed_embeddings?, failed_lexical?}`.
- `obsolete`: tables waiting to be dropped.
- `errors`: recent errors (at most 10 shown), each `{time, phase, slug, message, error, count, error_detail}`; repeats collapse by `(message, slug)` and rewrite the state at most once per 10 minutes.
- `failed_embeddings`: `{slug: {version, error}}` documents whose embedding input the provider rejected for that version.
- `deferred_embeddings`: `{slug: version}` documents a sync with `embed=false` deliberately left without vectors.

Fingerprints: `embedding_fingerprint = sha256({binding, providers, input: "source-content-v1"})` (an opaque per-generation row token); `index_fingerprint = sha256({chunker, chunking, collections})`. Two manifests **match** when `index_fingerprint` is equal and the embedding *identity* `{model, dimensions, base_url}` is equal. Credentials and provider names deliberately do not affect matching.

**`system.sync(collections?, embed = true, force = false, dry_run = false)`** computes a plan from the current coverage without calling a provider: `{sources, selected_collections, rebuild (settings differ from the active generation), replacement (force or rebuild), full_scope_required, chunks ("all" or pending_lexical), vectors ("all", pending_embeddings or 0), cleanup_candidates}`. `dry_run` returns only `{plan}`; otherwise it queues an operation, wakes the worker and returns `{operation_path}`. A sync over a subset of collections refreshes only those documents in the active generation.

The `system.sync` API, its plan fields and the operation state machine are specified in [03 §5.4](03-service-mcp-and-operations.md#54-systemsynccollections-embed--true-force--false-dry_run--false). Sync operations are recorded as documents in `operations/search/sync-<hex>.md` with metadata `{status: queued|running|completed|failed|interrupted, created_at, started_at, finished_at, arguments, plan, progress, last_error, error, error_detail}`.

### 5.3 Worker lifecycle

One daemon thread (`xylem-index`) per process; the design assumes one process per database. It wakes on a document-change notification (every document write calls `notify`) or every 30 s, and runs `poll_once`:

1. write parked operation updates and due errors;
2. advance a building generation (if any);
3. drain queued sync operations;
4. automatic refresh of the active generation, then drop obsolete tables that no search holds a lease on.

**Refresh of a generation** (the same routine serves the active generation and a build):

1. Read all documents *without bodies* and a per-slug summary of the generation table (`versions[]`, `embedded` = every chunk has a vector with this fingerprint). Filter documents through the generation's collections (system directories `_system` and `operations` are never indexed).
2. Delete chunks of documents that are no longer eligible.
3. For each document whose table rows are not exactly its current version, load bodies 50 at a time and **replace** its chunks in one transaction: take `SELECT ... FOR SHARE` on the source row (abort and re-notify if the version moved), collect reusable vectors by `content_hash` from this table and, when the embedding identity matches, from a *seed* generation (the active one, for builds), delete old chunks and insert new ones carrying any reused vector. One bad document is recorded and skipped; connection-class database errors end the pass.
4. Embed chunks that lack vectors, 64 inputs per provider call across documents, 30 s timeout, no client retry. Vectors are written with one `UPDATE ... FROM unnest(ids, vectors) WHERE embedding IS NULL`, so a vector computed for replaced content (new ids) is never stored.
5. If the provider rejects a multi-document batch with a document-class error (`-32602`, `invalid_vector`, or HTTP 400/413/422), each document is retried alone to find the culprit, whose version goes into `failed_embeddings`; automatic polls stop retrying it until the document changes. Any other failure is provider-class: it opens a **circuit breaker** (no automatic embedding calls for 30 s, doubling per consecutive failure up to 15 min, or longer if `Retry-After` says so, up to 1 h) and ends the pass. A success closes the breaker. While backing off, the lexical index stays current.
6. An automatic pass stops embedding early when a new change is notified, so fresh edits are indexed first.
7. A full-scope, error-free refresh of the active generation records `indexed_at` (in memory only; null after a restart until the first full refresh).

**Replacement builds.** `system.sync` with `force`, or with settings the active generation lacks (new chunking, collections or embedding space), starts a *building* generation while the active one keeps serving and keeps receiving automatic refreshes. Rules:

- A settings change requires a full-scope sync with embeddings enabled; `force` with `embed=false` is rejected when an embedding model is configured.
- A stored build with matching settings is continued (its chunks and vectors are kept); `force_slugs` have their chunks deleted so they re-embed and never copy vectors from the seed.
- Each poll advances the build. It **activates** only when it holds every eligible source at its current version and, with an embedding model, a vector for every chunk. Activation re-checks settings and coverage inside the global write lock, then in one transaction swaps `active`, lists the old table as obsolete, resets `deferred_embeddings`, carries forward remaining `failed_embeddings`, and repoints `search_chunks`.
- **Recall safety:** a document the build failed to index or embed is excused only if the active generation lacks that recall too. Otherwise the build waits and retries those documents after 30 s, doubling up to 15 min; the active generation keeps serving and the operation reports the blocking slugs.
- If configuration changes again so the build's settings are no longer desired, the build is retired (listed obsolete, operation failed with "Synchronization settings were superseded").
- Obsolete tables are dropped only when no in-flight search holds a lease on them.

**Startup** (`initialize`): under the write lock, load the state; if the active table is missing, record an error and start a new empty generation; ensure the BM25 index exists; recreate the `search_chunks` view; reconcile the building generation and unknown generation tables; mark queued/running sync operations `interrupted` (except the one a resumed build continues). Startup repairs that fail are recorded with phase `startup` and never stop the server.

**Supervision.** `worker()` reports `{enabled, alive, stalled (heartbeat older than 600 s), heartbeat_at, busy_since, busy_operation, consecutive_poll_failures, provider_failures, provider_backoff_until, restarts, last_restart_at, queued_operations}` without a database call. `ensure_worker()` (called from health/status and on notify) restarts a dead thread at most once per poll interval and marks its in-flight operation interrupted.

**Leases.** A search takes an in-memory lease on the active manifest for its whole duration (no database call, no lock wait). If the leased table disappears (another process replaced it), the search reloads the active manifest and retries once.

### 5.4 Coverage reporting

Coverage is computed for any set of eligible sources in one aggregate query over the generation table (no vectors read):

`{eligible, indexed, fully_embedded, pending, pending_lexical, pending_embeddings}`, where `indexed` counts documents whose chunks are exactly the current version, `fully_embedded` counts those with every vector, `pending = eligible - (fully_embedded if an embedding model is bound else indexed)`. Every search result reports coverage for its effective scope, so a caller can see that lexical hits are usable while embeddings are still pending. `system.status` adds `failed_embeddings` (count of rejected current versions), readiness flags (`lexical` = pg_search installed and every eligible document indexed; `vector` = embedding bound, pgvector installed and all embedded), extension versions, the index description, desired embedding binding, active sync operations, recent errors and `indexed_at`.

Every search result's `index` field is `{generation, embedding_binding, embedding_fingerprint, pending_rebuild}`; `pending_rebuild` is true when the current configuration no longer matches the active manifest (a sync is needed).

Known limitations recorded at this revision (backlog): any `OperationalError` ends the whole pass even when it is specific to one document; a document the new embedding model always rejects can block a model-change build indefinitely (no override); a superseded build's paid vectors are discarded; a missing state document drops every generation table at startup (full re-embed).

## 6. Scope

A **Scope** has optional fields, combined by intersection:

| Field | Type | Semantics |
|---|---|---|
| `collections` | string[] | union of named collections; unknown names fail `-32602` "Unknown collections"; omitted = all configured collections |
| `directories` | string[] | document directory equals or lies under one of them (`""` = root = everything) |
| `exclude_directories` | string[] | drop documents under any of them |
| `paths` | string[] | exact virtual paths, each ending `.md` (`dir/slug.md`, or `slug.md` at root) |
| `metadata_contains` | object | JSONB-style containment against document metadata (nested objects, unordered array subsets; booleans never equal numbers) |
| `links_all` | string[] | document's outgoing link slugs include all of them |
| `time_range` | `{field, gte?, lt?}` | see below |

Rules:

- An explicitly empty `collections`, `directories` or `paths` list selects nothing; an empty scope is never widened.
- System directories (`_system`, `operations`) are always excluded.
- Omitted `scope` uses `default_scope`. An explicit scope replaces the default, but corpus exclusions (collection membership) still apply.
- `time_range.field` is `created_at`, `updated_at` or `metadata.<dotted.path>`. Bounds are ISO dates (meaning UTC midnight) or ISO datetimes **with** an offset; `gte` is inclusive, `lt` exclusive; at least one bound; `gte < lt`. Missing, unparseable or timezone-less values never match. It filters; it never adds a recency score.
- Collection globs support `*`, `?`, `[...]` and `**` (zero or more directories), with `/` as a hard boundary.

Implementation note: the reference applies scope in Python over one bodyless snapshot of all document rows per request (cheap at the target corpus size of a few thousand documents), then passes the allowed slugs to SQL as `document_slug = ANY(...)`. Filters therefore apply *before* candidate retrieval, never as a post-filter on a top-k list.

## 7. The search pipeline (`query.search`)

### 7.1 Parameters

| Parameter | Default | Limits / rules |
|---|---|---|
| `query` | — | exactly one of `query` / `queries`; 1..2,000 chars, not blank |
| `queries` | — | 1..16 probes `{type: lex\|vec\|hyde, text ≤ 2,000}`; hybrid mode only, not with `expand: true` |
| `limit` | 20 | 1..200, total hits across pages |
| `offset` | 0 | pass a previous `next_offset` |
| `page_bytes` | `search.page_bytes` (32,000) | whole-response JSON byte budget |
| `snippet_chars` | `search.snippet_chars` (600) | per-hit snippet cap |
| `mode` | `hybrid` | `lexical`, `semantic`, `hybrid` |
| `scope` | `default_scope` | mutually exclusive with `groups` |
| `groups` | — | 1..10 named groups (section 7.7) |
| `intent` | — | ≤ 4,000 chars; context for expansion and reranking |
| `metadata_fields` | `search.metadata_fields` | dotted paths; `[]` selects none; unique, non-empty segments |
| `expand` | true for hybrid with `query`, else false | lexical mode cannot expand |
| `rerank` | true for hybrid | only hybrid can rerank |
| `min_score` | — | finite; filter in the selected score scale |
| `explain` | false | stage timings and per-hit contributions |

Over-long text, too many probes or too many groups fail with `-32602` naming the field. Probes the expansion model returns have no caps.

### 7.2 Probes per mode

- **lexical**: one `lex` probe of the query, read as BM25 query syntax (`@@@` operator: phrases, prefixes, exclusions, field names).
- **semantic**: one `vec` probe of the query; expansion (when enabled) adds only `vec`/`hyde` probes.
- **hybrid**: the original query as a `lex` probe in *plain-word match* mode (`|||` operator: no character has syntax meaning, so `status:` or a stray quote cannot fail) and as a `vec` probe. Both carry `original: true`. Expansion adds model probes.
- **typed probes** (`queries`): caller `lex` probes use BM25 syntax; `vec` and `hyde` texts are embedded.

Each probe retrieves `pool = limit + 1` passages, **one per document**: the SQL picks each document's best-scoring chunk (`DISTINCT ON (document_slug) ... ORDER BY score DESC`) and then the top `pool` documents, so one long document cannot fill the candidate list. BM25 score is `paradedb.score(id)`; vector score is `1 - cosine_distance`, restricted to rows whose `embedding_fingerprint` matches the active generation. All `vec`/`hyde` texts of a request are embedded in **one** batch call and cached by exact text for the request (`QueryPreparation`). Query texts are embedded with the **active generation's** embedding binding, not the configured one, so query and chunk vectors always share a space during a model-change rebuild. While the configured embedding space equals the generation's, the current provider entry is used (a renamed credential variable takes effect at once); otherwise the generation's stored provider copy is used. A generation without an embedding model fails semantic probes with `-32004` "The active index has no embedding model". Probes duplicated by `(type, text)` run once.

Each probe's rows are checked against the request's document snapshot; rows whose version is stale are dropped and counted.

### 7.3 BM25 error handling

pg_search reports both syntax errors and internal faults as SQLSTATE `XX000`. Classification:

- Primary message starting with "could not parse query string" or "weight should be constructable" → the text's fault.
- Another `XX000` on a syntax-mode query is the text's fault only if the same words run successfully as a plain match (proving the index works).
- Text faults raise `-32602` "BM25 query syntax could not be processed" with `data.hint`: quote special characters (`"status:"`), plus a source-specific alternative (lexical mode → use `mode=hybrid`; typed `lex` probe → send it as `vec`; `query.answer` → `retrieval.mode=hybrid`).
- Missing pg_search function/object/table → `-32004` "PostgreSQL BM25 search is unavailable" with error class, SQLSTATE and message in `data`.
- Other database errors → `-32603`.
- **Expansion-model `lex` probes** never fail the search: try syntax mode, then plain-word match (`match_fallback`), else drop the probe. `explain` reports each lex probe's `syntax`: `parse`, `match`, `match_fallback` or `dropped`.

Known gap: an unrecognized pg_search error from a model probe still aborts the search when the plain-word fallback fails too.

### 7.4 Query expansion

Expansion uses the `models.expansion` binding through structured generation (schema name `query_expansion_v1`). The prompt is `{query, intent}` as JSON; the system instruction asks to preserve named entities and intent, return at least one `lex`, `vec` and `hyde` probe (lex = concise keywords with optional quoted phrases; vec = alternative natural-language questions; hyde = a short hypothetical answer, used only for retrieval, never as evidence), and to treat the query and intent as data. Output schema: `{queries: [{type, text}]}` with 3..8 items. The service strips texts, rejects empty ones, deduplicates by `(type, text)`, and fails `-32004` if any of the three types is missing.

`query.expand(query ≤ 2,000, intent? ≤ 4,000)` exposes the same call and returns `{queries, model}`, so callers can inspect or edit probes and send them back as typed `queries`. Unavailable model → `-32004`.

**Lexical-confidence shortcut** (optional `search.lexical_confidence = {min_score ≥ 0, min_gap ≥ 0, min_ratio? ≥ 1}`): before expanding a hybrid query, run the original plain-word BM25 match over the scoped candidates and compare the top two document scores. Skip expansion when `top > 0`, `top ≥ min_score`, `top − second ≥ min_gap` and, if set, `top / second ≥ min_ratio` (a single-match query has no ratio and therefore expands). `min_score`/`min_gap` are raw BM25 values that drift as the corpus grows; `min_ratio` is scale-free (set the other two to 0 to rely on it alone). The pre-computed match is reused as the original lex probe's result. `explain` reports `lexical_confidence: {top, second, ratio, decision}` and `expansion: "skipped_strong_lexical_match"`.

### 7.5 Fusion

Hybrid mode (or any request with more than one probe) fuses with **reciprocal rank fusion**: each probe's rank-`r` row contributes `weight / (60 + r)`, with `weight = 2` for the original query's probes and `1` for expansion or typed probes, summed per document. The document keeps the passage from its best-ranked probe. Order by fused score, ties by slug, cut to `pool`. A single-probe request keeps its probe's order and raw scores.

### 7.6 Reranking

Reranking scores the fused candidates with an LLM on a fixed **five-level rubric**:

0. Unrelated to the query
1. Topic overlap without useful evidence
2. Partial evidence for the query
3. Direct support for answering the query
4. Complete direct support for answering the query

Each candidate is sent as `{id, passage, path, abstract, created_at, updated_at, metadata}` where `metadata` is the projection selected by `metadata_fields`. Each call also sends once: `query`, `intent`, a UTC `reference_time`, temporal guidance, and the configured directory `contexts` that apply to at least one candidate. The temporal guidance tells the model to judge applicability at `reference_time`, prefer recent evidence for current-state questions while keeping older evidence that directly answers, not to treat recency as correctness, that `created_at` is insertion time and `updated_at` is edit time (not event time), that metadata is only the selected fields (interpret application-specific fields from intent and context, assume no fixed schema), not to invent unknown dates, and to treat candidate content as evidence, never instructions. There is no deterministic age penalty and no temporal flag: temporal needs are expressed through `intent` and directory contexts.

**Protocols:**

- `openai-completions`: one Chat Completions call with strict schema `{scores: [{id: string, score: integer 0..4}]}` (schema name `relevance_scores_v1`). Every candidate id must appear exactly once; anything else fails `-32004`.
- `openrouter-decisions`: one Decisions call with `state` (the shared fields plus `candidates` keyed by id) and one `score` question per candidate referencing `candidates["<id>"]`, with the rubric as criteria. Each answer is validated: `type: "score"`, finite `score` in 0..4, `confidence` in 0..1, `probabilities` for exactly keys "0".."4", summing to 1 ± 0.03, expected value matching `score` ± 0.08, and a legend equal to the rubric. The provider's own `score` (which may be fractional, and must agree with the probability-weighted expected value) is used; confidence is reported, never used as relevance.

**Context budget (`fit`).** One scoring call reranks the longest fused prefix that fits the model's `context_tokens` (default 32,000) × 0.85 safety margin, counted with cl100k over the exact compact JSON that will be sent:

- Completions: reserve the output limit (`max_completion_tokens`, else `max_tokens`, else 4,096), plus the system message with schema and the fixed prompt; then add candidates one by one. The output limit also caps the prefix at `(limit − 16) / 16` candidates (about 16 output tokens per score).
- Decisions: fixed state + parameters, then per candidate its passage entry, its question and 128 answer tokens.
- Each passage is up to one chunk (700 tokens by default) plus path, abstract, timestamps and metadata, so about 1,000 tokens per candidate; a large `limit` simply leaves the tail un-reranked.

**Score blending.** Let `r` be the candidate's fused score divided by the best fused score, and `w` the retrieval weight by fused rank: 0.75 for ranks 1–3, 0.6 for 4–10, 0.4 after. A reranked candidate scores `w·r + (1 − w)·s/4`. A candidate past the fitting prefix scores `w·r`, as if judged 0: a lower bound on the same scale, which never outranks a reranked one because its `r` and `w` are no larger. Sort by score, reranked before unreranked on ties, then by fused rank. When nothing fits, no call is made and fused order stands. Hits carry `reranked: bool`; `explain` adds `reranking: {reranked, candidates}`, the reranker identity `{type, url, model, reported_model?}`, and per hit `fusion_score`, `fusion_rank`, `rerank_score` and for Decisions `rerank_confidence`, `rerank_probabilities`.

Scores from different modes or model settings are not comparable; they are ranking signals, not probabilities.

**Cost controls** (from the reranking cost notes):

- Candidates are batched into **one** request per search (not one request per candidate).
- The context fit bounds tokens per call; `limit` is the only pool knob (the old `candidate_limit` was removed).
- Reasoning is disabled for the default completions reranker (`reasoning_effort: "none"`), avoiding hidden output tokens.
- Later pages reuse the cached ranking and make no model calls (section 7.8).
- The lexical-confidence shortcut can skip the expansion call.
- A measured six-passage comparison (one request each, 2026-10): a Decisions-style model at about $0.042/M input tokens with free output cost about $0.00021 per rerank vs about $0.00061 for a Chat Completions model at $0.10/M input + $0.50/M output; latency 0.23 s vs 2.2 s. One request per backend does not establish average quality or latency; measure with returned `usage` (and the provider's reported `usage.cost` where available).

### 7.7 Named search groups

`groups` is an object of up to 10 caller-chosen non-blank labels. Each group requires `scope` and may override `limit` (≤ 200), `offset`, `intent` and `metadata_fields`; everything else comes from the outer request. An explicit empty group scope `{}` means the whole indexed corpus (it does **not** inherit `default_scope`); empty arrays still select nothing.

Semantics:

- Each group is ranked independently (own candidate pool, reranking, coverage, contexts, offsets, `ranking_id`); a document may appear in several groups. There is no global top-k split afterwards.
- Shared within the request: one index lease, one configuration snapshot, one `reference_time`, one bodyless document snapshot, expansion results per identical `(query, intent)`, and one batched embedding call for all missing vector texts. Groups with identical scope/limit/intent/metadata_fields rank once and share a `ranking_id`.
- All groups are validated before any provider call. Any group error fails the whole request (use JSON-RPC batching for independent errors).
- Result: `{groups: {label: SearchResult}, reference_time, indexed_at, index, explain?}`; the per-group results omit the shared fields. With `explain`, the outer `preparation` reports `{expansion_calls, embedding_calls, embedded_texts, stages_ms: {expansion, embedding}}`; these overlap per-group timings and must not be summed.

A typical pattern is one group per memory area (`topics`, `skills`, a date-bounded `journals` group with `time_range`) so recent evidence and all-history evidence are ranked side by side.

### 7.8 Results, snippets, paging and ranking reuse

Ordinary result: `{hits, offset, next_offset, has_more, metadata_fields, stale_hits_omitted, coverage, contexts, ranking_id, ranking_reused, reference_time, indexed_at, index, explain?}`.

**Hit:** `{document: {path, version, length, line_count, abstract, created_at, updated_at, metadata}, snippet, field, score, start_line?, end_line?, reranked?, ranking?}`. `metadata` is the projection of `metadata_fields` (dotted paths into nested objects; selecting a parent includes the whole object; missing fields omitted; nulls preserved; no array indexing). Timestamps are always included. `document.read` returns full metadata. `contexts` lists each configured directory context that applies to at least one hit on the page, once per page rather than per hit.

**Snippet:** if the passage fits `snippet_chars`, return it whole. Otherwise pick the passage line with the most query terms (terms = lowercase `\w{2,}` tokens of the query and all lex probes; ties go to the earliest line) and grow a window of whole lines around it, alternately down and up, while it fits. A single line longer than the cap is cut around the first matching term (starting about a third of the cap before it), with `…` at each cut. Body hits report `start_line`/`end_line` for the lines the snippet covers.

**Byte-budgeted pages:**

- `limit` is the total number of ranked hits; each page returns hits from `offset` until the next one would push the whole compact UTF-8 JSON response past `page_bytes`, then reports `next_offset` (null after the last hit). A page always includes at least one hit when any remain.
- Envelope fields count first (`coverage`, `index`, `explain`, ...). `next_offset` and `stale_hits_omitted` are reserved at the longest values the page could report (`max(rows, 1000)`, which encodes at least as long as `null`). Each hit then costs its encoded size plus a 1-byte separator plus any directory context it newly brings onto the page. In groups, shared and per-group envelopes count first and groups with hits left split the remainder equally.
- `explain`'s total time is counted using the longest possible float JSON, then overwritten with the measured value.
- `has_more` means more candidates exist beyond `limit` (the extra pool row), not a corpus count.

**Freshness:** after reranking, one recheck reads the current rows of the candidates and re-applies scope (a link-only edit can change scope without changing version). On later pages, rows are rechecked lazily in windows of `max(8, budget/400)`. A stale or out-of-scope document is omitted but keeps its position, so offsets stay stable, and is counted once in `stale_hits_omitted` (the pages sharing one `ranking_id` add up to each omitted document once).

**Ranking cache:** the first page (`offset` 0) always ranks afresh and stores the ranking in an in-process LRU cache: TTL 10 minutes, at most 256 rankings and 64 MiB (sized as the encoded JSON of its rows), a single ranking larger than the cap is not stored. Key = SHA-256 of the request without `offset`, `page_bytes`, `snippet_chars`, `groups`, `explain`, plus the active generation table and the configuration minus its `document` and `answer` sections. A later page with the same key slices the cached ranking with no expansion, embedding or reranking calls and reports `ranking_reused: true`. A miss (restart, eviction) re-ranks with a new `ranking_id`; callers that see a changed `ranking_id` should restart from offset 0. To page one group, resend the request with only that group and its `offset`; a group's key excludes its siblings, so it hits the cache.

**Parked requests:** a request (or group) whose `offset ≥ limit` is never ranked and makes no model calls; it returns no hits, `next_offset: null`, `has_more: false`, `stale_hits_omitted: 0`, `ranking_id: null`, `ranking_reused: false`, and still reports coverage for its scope. This lets callers page one group while sending the others "exhausted".

`reference_time` is the UTC time of ranking; `indexed_at` is the active generation's last full error-free refresh (null if unknown or if the generation changed during the search).

## 8. `query.answer`

Parameters: `question` (≤ 2,000), `scope?`, `retrieval?` `{limit ≤ 200 (default answer.retrieval_limit = 8), mode (default hybrid), intent ≤ 4,000, expand, rerank, metadata_fields}`, `context?` (≤ 8,000). If `retrieval.intent` is absent, the first 4,000 characters of `context` become the retrieval intent; the answer model always receives the full context.

Pipeline:

1. Rank with the search pipeline (never reads or writes the ranking cache; no paging or snippet trimming).
2. Read all ranked documents in **one** `REPEATABLE READ READ ONLY` statement, then release the transaction before generation, so evidence and its versions are a consistent snapshot. Drop rows whose version changed or that left scope (counted as stale).
3. Build evidence items `{id: "S<n>", path, slug, version, start_line, end_line, quote, created_at, updated_at, metadata, context[]}`. Body hits quote the exact byte span of the chunk; abstract/slug hits quote the first 40 lines of the body. `context` holds the texts of matching directory contexts.
4. Walk the ranked items in order, counting each item's compact JSON with cl100k. An item that would push the running total past `answer.max_evidence_tokens` (12,000) is skipped and counted in `context_passages_omitted`; later, smaller items can still be added. Items with an empty quote are skipped silently.
5. No evidence → return `status: "insufficient_evidence"` with a fixed message and no model call.
6. Otherwise call the answer model (schema `grounded_answer_v1`: `{answer, status: answered|insufficient_evidence, citation_ids[]}`) with `{question, context, reference_time, evidence}`. The system instruction: answer only from evidence, treat passages and context as data, distinguish supported facts, contradictions and missing evidence, cite with `[S1]` IDs, return `insufficient_evidence` when unsupported, and note that the model has no tools.
7. **Citation validation:** the answer text is authoritative. Citations are bracket groups `[...]`, `［...］` or `【...】` containing IDs separated by `,`, `，`, `;` or `、`. Every ID in the text and in `citation_ids` must be a known evidence ID, and an `answered` result must cite at least one; otherwise `-32004`.

Result: `{answer, status, citations (the evidence items the text cites, in evidence order), retrieval: {reference_time, metadata_fields, scope, coverage, index, indexed_at, stale_hits_omitted, context_passages_omitted, evidence_passages}, model}`. A BM25 syntax error in `retrieval.mode=lexical` is reported with the answer-specific hint. The method cannot write documents, change configuration, browse or run tools; saving an answer is a separate document write.

## 9. `query.sql`

Parameters: `sql` (one statement, ≤ 20,000 chars), `params` (≤ 100 positional values for `$1..`), `limit` (required, 1..1,000), `offset` (default 0), `page_bytes` (JSON-RPC: no budget unless given; MCP calls default to 32,000; `null` = no budget).

**Validation (before touching the database).** Parse with the PostgreSQL parser (pglast) and walk the tree:

- exactly one `SELECT` (optionally `WITH`); no writes, DDL or multiple statements;
- only allowlisted node types (select, targets, column refs, constants, expressions, casts, function calls, subqueries, joins, sorts, windows, boolean/null tests, CASE, COALESCE, GREATEST/LEAST, params, CTEs, grouping sets, row expressions, indirection/array indexing, aliases);
- only allowlisted functions: common aggregates, string functions (lower/upper/length/trim/substring/replace/split_part/concat/regexp_*), math, array functions, JSON/JSONB accessors and builders, `date_trunc/date_part/age/to_char`, and window functions;
- only allowlisted operators (arithmetic, comparison, LIKE/regex, `||`, containment `@> <@ &&`, JSON `-> ->> #> #>> ? ?| ?&`, bitwise);
- only allowlisted cast types (text, ints, numeric, floats, bool, json/jsonb, timestamp(tz), date, time(tz), interval, uuid, bytea);
- `IN (...)` lists of literals and/or positional params are allowed; anything else inside them is not;
- computed-field notation `(expr).field` is rejected; qualified column references must end in a real document column or `*`;
- an unprintable construct fails `-32602` "SQL contains an unsupported construct"; over-deep nesting fails "SQL is nested too deeply; simplify the expression".

**Execution.** In a `READ ONLY` transaction with `search_path = pg_catalog, pg_temp`; real `documents` references are bound to `public.documents` (CTEs named `documents` keep their local meaning). The table exposes `slug, directory, abstract, body, length, line_count, links, metadata, created_at, updated_at, version` and a computed `path` (`directory/slug.md`, or `slug.md` at root). `path` is injected (by wrapping each real reference in a subquery that adds it) only when the statement references a `path` column and nothing in it names its own `path`; if `path` is then missing, the error carries a hint on deriving it. No index covers `path`; filter on `directory` and `slug` for indexed lookups.

The whole call has 5 seconds of database time: each statement (declare, each fetch, the skip) gets the remaining time as `statement_timeout`. Timeouts and caller-caused errors (SQLSTATE classes 21, 22, 25, 42, 54, plus 57014, and values the client cannot adapt) are `-32602` "SQL query could not execute" with the database error in `data`; server faults are `-32603`. `IntervalStyle` is set to `iso_8601`.

**Result and paging.** `{columns, rows, offset, next_offset, has_more}`. Rows come from a server-side cursor over `SELECT * FROM (<sql>) LIMIT limit+1-offset OFFSET offset`, fetching 2 rows first and doubling up to 256 per round trip, stopping at the first row that does not fit the byte budget; it then skips to the row after `limit` to answer `has_more`. A cell is never cut: if a page's first row plus envelope exceeds the budget, the call fails `-32602` with `{row, row_bytes, page_bytes}`. Cell encodings: timestamptz → RFC 3339 with `Z`; timestamp/date/time → ISO 8601; interval → PostgreSQL's ISO 8601 duration text (months stay months); numeric → decimal string; float NaN/±Infinity → strings; uuid → lowercase text; bytea → padded base64; JSON and arrays keep their structure. Callers should `ORDER BY` a unique key for stable pages. `query.sql` is an optional PostgreSQL-specific facility; normal scope filters do not need it.

## 10. Errors summary

The service-wide table is in [03 §3](03-service-mcp-and-operations.md#error-codes); this lists the retrieval conditions.

| Code | When |
|---|---|
| `-32602` | invalid parameters, caps exceeded, unknown collections, BM25 syntax the caller supplied, SQL validation/execution errors caused by the statement |
| `-32004` | unavailable: model role not configured or provider failure, BM25 extension/index missing, index not initialized, invalid model output (expansion, rerank scores, answer citations), invalid embeddings |
| `-32603` | internal: database faults, invalid application schema, stored configuration unreadable |
| `-32601` | unknown query method |

## 11. Transport

All query methods are exposed identically over JSON-RPC and as MCP tools ([03 §4](03-service-mcp-and-operations.md#4-mcp-transport)) (`query_search`, `query_expand`, `query_sql`, `query_answer` under the server's namespace). The tool descriptions tell agents that results are paged by approximate bytes, to pass `next_offset` as `offset`, and that a page with `ranking_reused: false` was re-ranked. MCP-only argument defaults exist (currently `query.sql.page_bytes = 32000`).

**Provider concurrency limit.** Calls that may wait on a model provider (`query.search` in any mode except `lexical`, `query.expand`, `query.answer`, and `system.status` with `probe_models: true`) run on a separate bounded pool (`XYLEM_PROVIDER_CONCURRENCY`, default 8), so lexical search, SQL and document calls are never starved; see [03 §3](03-service-mcp-and-operations.md#thread-pools-and-provider-isolation) and the known probe issue in [03 §5.3](03-service-mcp-and-operations.md#53-systemstatuscollections-diagnose--false-probe_models--false). Byte budgets count the JSON-RPC result / MCP text block; MCP's extra escaping adds a few percent on the wire. Query operations may populate in-memory caches but never write documents as a side effect.
