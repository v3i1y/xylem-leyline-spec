# Xylem feature checklist

One checklist for everything the reference Xylem (v0.3.8) does. Each item names a behavior you can test, its priority and the spec that defines it.

How to use it:

- Tick an item (`- [x]`) once your replica passes a test that shows the behavior. Reading the code is not enough.
- **P0** items are the minimum for agents to use the vault the same way (same tool names, same versions, same paging, same search). **P1** items make it robust and pleasant. **P2** items are refinements and edge cases.
- Build in the order in [README.md](README.md#minimal-viable-replica): all P0 items of one area before the next area's P1 items.
- When a behavior is ambiguous, the spec section linked under each heading wins over the one-line summary here.

Spec files: [01 data model and storage](spec/01-data-model-and-storage.md) · [02 search and retrieval](spec/02-search-and-retrieval.md) · [03 service, MCP and operations](spec/03-service-mcp-and-operations.md) · [04 web editor and clients](spec/04-web-editor-and-clients.md).

## 1. Database, schema and startup

Spec: [01 §3](spec/01-data-model-and-storage.md#3-database-schema), [03 §1](spec/03-service-mcp-and-operations.md#1-process-layout).

- [ ] **Documents table** (P0): `documents` has a slug primary key with a `^[a-z0-9][a-z0-9._-]*$` check, directory, nullable abstract, body, length, line_count, `links text[]`, `metadata jsonb` with an object check, created_at, updated_at and version > 0.
- [ ] **Version sequence** (P0): every new or changed row takes `nextval('document_version_seq')`; a recreated path never reuses an old version.
- [ ] **Indexes** (P0): B-tree `(directory text_pattern_ops, slug)`, GIN on `links`, GIN on `metadata`.
- [ ] **Idempotent schema bootstrap** (P0): every start creates the `vector` and `pg_search` extensions, the sequence, the table and the indexes under the write advisory lock, without data loss.
- [ ] **Database wait on startup** (P0): the server retries `SELECT 1` (5 s connect timeout) every second for up to `XYLEM_DATABASE_WAIT_SECONDS` (300), logs progress at most every 10 s with only the exception class and SQLSTATE, then opens the pool.
- [ ] **Pool hygiene** (P1): pool size from `XYLEM_DB_POOL_SIZE` (16); idle connections are checked so a PostgreSQL restart does not fail the next request; server-side prepared statements are off (`prepare_threshold=None`) because pg_search fails cached generic plans.
- [ ] **Positive-integer env validation** (P1): `XYLEM_DATABASE_WAIT_SECONDS`, `XYLEM_DB_POOL_SIZE` and `XYLEM_PROVIDER_CONCURRENCY` must be positive integers (blank means default); anything else stops startup naming the variable.
- [ ] **Single process per database** (P0): one process serves `/rpc`, `/mcp`, `/readme`, `/health` and runs the index worker thread; deployments use one replica and a stop-then-start (recreate) strategy.

## 2. Document model

Spec: [01 §2](spec/01-data-model-and-storage.md#2-what-a-document-is).

- [ ] **Virtual paths** (P0): path = `directory/slug.md`; normalization turns `\` into `/`, drops empty and `.` segments, resolves `..`, and rejects paths that leave the root or contain NUL.
- [ ] **Global slug uniqueness** (P0): creating the same slug in a second directory fails with `-32002`.
- [ ] **No file/directory overlap** (P1): a document path cannot also be a parent directory (`-32002`).
- [ ] **Link-safe new directories** (P1): new directory names with edge whitespace, `[ ] | # ^`, control, format or separator characters fail with `-32602` `{path, component}`; existing legacy rows stay editable.
- [ ] **`.md` shorthand** (P2): an existing document resolves without `.md` only at the exact same path; a miss returns `-32001` with `expected_path`.
- [ ] **Body measurements** (P0): `length` is UTF-8 bytes; `line_count` treats LF, CRLF and lone CR as line ends; all seven table examples in the spec pass.
- [ ] **Metadata replace semantics** (P0): create defaults to `{}`, omitting metadata on update keeps it, and a supplied object replaces the old one (no deep merge).
- [ ] **Read-only server fields** (P0): clients cannot set version, links, length, line_count or timestamps.

## 3. Concurrency and the write pipeline

Spec: [01 §4–5](spec/01-data-model-and-storage.md#4-versions-and-concurrency).

- [ ] **`if_version` guard** (P0): a positive value must match (else `-32002` with expected and current version); null means create-only; `write` and `append` also accept `0` and `"null"`.
- [ ] **Advisory write lock** (P0): every mutation takes one transaction-scoped advisory lock and checks preconditions after taking it.
- [ ] **Version only on authored change** (P0): slug, directory, body, abstract or metadata changes bump the version and `updated_at`; a change to the links projection alone does not.
- [ ] **Atomic single-file writes** (P0): the body, fields, measurements and every affected links array commit together or not at all.
- [ ] **`affected` list** (P1): mutation results list `{path, version}` of other documents a managed move rewrote, sorted, excluding the paths the call named.
- [ ] **`detail` summary/brief** (P1): write-type methods return full summaries by default over JSON-RPC and `{path, version, length, line_count}` receipts by default over MCP.
- [ ] **Parse cache** (P2): an LRU keyed by (slug, version), capped at 4,000 entries and 64 MiB, serves outline/links reads and relinking.
- [ ] **Startup link reconciliation** (P1): stored `links` arrays that differ from what their bodies resolve to are corrected without version changes; best effort, never fatal.
- [ ] **Index notification** (P1): after commit, changed non-system paths (deleted ones included) are sent to the index worker; link-only updates are not.

## 4. Document read methods

Spec: [01 §6.1–6.5](spec/01-data-model-and-storage.md#6-document-api).

- [ ] **`document.stat`** (P0): returns `{exists, type, document?}`; the root always exists; a missing path is not an error.
- [ ] **`document.list`** (P0): non-recursive and recursive listing, `metadata_contains`, `links_all` and `detail: "path"`, sorted by path; listing a file path fails.
- [ ] **Paged lists** (P0): `limit` defaults to 100 (max 1,000) with `offset`/`next_offset`/`has_more`; a non-empty page always has at least one entry.
- [ ] **`document.glob`** (P1): `*`, `?` and `**` match relative to `path`; results are summaries or `{path, version}`.
- [ ] **`document.read` body view** (P0): returns whole-line ranges with original line endings; `length` and `line_count` always describe the full body.
- [ ] **Byte-budget paging** (P0): `page_bytes` counts the compact UTF-8 JSON result; a truncated read returns `truncated`, `next_start_line` and the partial-body warning; an oversized first line is cut with `line_cut: true`.
- [ ] **Outline view** (P1): ATX/Setext headings with level, text and section line span; fenced code skipped; duplicates kept; line selectors supported.
- [ ] **Links view** (P1): occurrences with original, target, label, embed, subpath, lines, byte offsets, kind, resolved_slug, file_status and subpath_status, read in one read-only snapshot.
- [ ] **`document.grep` via ripgrep** (P1): Rust regex or literal search, case, multiline, context up to 100 lines, and content/files/count output; CR and CRLF reach the pattern as LF and offsets map back to the stored body.
- [ ] **Grep scope** (P2): `path` may be the root, a directory or one document; `glob` filters relative paths; one read-only snapshot; search-excluded documents included.
- [ ] **Grep failure modes** (P2): an invalid regex returns `-32602` even when nothing is in scope; missing rg returns `-32004`; a 30 s timeout or rg failure returns `-32603`.
- [ ] **Configured read defaults** (P2): `document.read/list/grep` defaults from the configuration document apply, and explicit arguments win.

## 5. Document write methods

Spec: [01 §6.6–6.13](spec/01-data-model-and-storage.md#66-documentwrite).

- [ ] **`document.write`** (P0): creates or replaces the whole body; omitted abstract/metadata are kept on update; a write never moves a document.
- [ ] **Truncation guard** (P1): with `allow_truncation: false` (the MCP default), content that is exactly the first k<n stored lines, or a cut part of line 1, fails `-32602`.
- [ ] **`document.edit`** (P0): exact unique match, or `replace_all` with at least one match; `set` changes abstract/metadata in the same commit; a mismatch returns `-32003` with `match_count`.
- [ ] **`document.multi_edit`** (P1): ordered edits on the evolving body; any failure rolls everything back, including `set`.
- [ ] **`document.append`** (P1): appends bytes exactly with no added newline, keeps fields, creates the document when the condition is null/`0`/`"null"`, and fails `-32001` for a positive version on an absent path.
- [ ] **`document.copy`** (P1): guarded source and optional guarded overwrite; the copy gets a fresh version; relative links are not rewritten; source = destination fails.
- [ ] **`document.move`** (P0): the destination must be absent; creation time is kept; references are rewritten atomically.
- [ ] **`document.delete`** (P0): needs a non-null version; references elsewhere become unresolved without version bumps; returns `{path, deleted, affected}`.
- [ ] **`document.apply_patch`, Codex format** (P0): Begin/End markers, Add/Delete/Update/Move to, `@@` anchors and End of File; context must match exactly once.
- [ ] **`document.apply_patch`, unified format** (P1): `---/+++`, `/dev/null`, `strip`, exact hunk counts and no-newline markers; file modes, symlinks and quoted paths are rejected.
- [ ] **Patch preconditions** (P0): the `if_version` map covers exactly all sources (positive) and new destinations (null).
- [ ] **Patch atomicity** (P0): a multi-file patch commits every change, managed rewrites and links included, or none of them.
- [ ] **Heading-scoped anchors** (P2): a Codex `@@` anchor on a heading confines the hunk to that heading's section.
- [ ] **Patch syntax errors** (P2): missing Begin/End markers, non-`+` Add File lines, unsupported sections, missing unified headers, an over-long `strip`, an anchor matching zero or several lines, and an incomplete unified delete each return `-32003` with nothing written.
- [ ] **Patch line-ending preservation** (P1): patches keep existing line endings, use the file's style for new lines, and keep a final unterminated line unterminated.

## 6. Managed links

Spec: [01 §7](spec/01-data-model-and-storage.md#7-managed-links).

- [ ] **Wiki and Markdown link parsing** (P0): `[[slug]]`, `[[path/slug]]`, `#heading`, `#^block`, `|label`, `![[embed]]`, relative and root Markdown `.md` links and reference-style links, through a CommonMark parser that ignores code, comments and escapes.
- [ ] **Exact source positions** (P0): occurrences carry 1-based lines and 0-based UTF-8 byte ranges into the stored body, CRLF bodies and tab-indented lists included.
- [ ] **Resolution rules** (P0): bare names resolve by slug, explicit paths must match exactly; no fuzzy, basename or alias matching; external and non-`.md` links are ignored.
- [ ] **`links` projection** (P0): sorted unique resolved non-self slugs; a missing subpath keeps the file edge; unresolved targets show in the links view.
- [ ] **Backlink filter** (P0): `links_all` and `links @> ARRAY[...]` find documents that reference a slug.
- [ ] **Move rewriting** (P0): rewrites only references bound to moved documents, keeps labels/embeds/fragments, leaves bare links alone on directory-only moves, and rewrites relative paths inside moved files.
- [ ] **Global re-resolution** (P1): creating, deleting or moving a document re-resolves forward and broken references across the store.
- [ ] **Edit-aware rewriting** (P2): in a patch that also edits a body, rewrites apply only where the target text survived as the same kind; caller edits win; conflicts return `-32003`.
- [ ] **Unsafe rewrite refusal** (P2): a rewrite that would put `| ]] # ^` or a newline into a wiki target, needs an ambiguous reference definition, or conflicts with another rewrite of the same span fails the whole move with `-32003`.
- [ ] **Unmappable body handling** (P2): writing a body whose parser positions cannot be mapped fails `-32603`; a stored body like that keeps its links, and a move touching it fails `-32003`.

## 7. Reserved paths and system documents

Spec: [01 §8](spec/01-data-model-and-storage.md#8-reserved-paths-and-system-documents).

- [ ] **Config document protection** (P0): `_system/config/xylem-config.md` is validated with the configuration validator on every document write that changes it, and cannot be moved or deleted (patches included).
- [ ] **Index state protection** (P0): document methods cannot change `_system/index-state/xylem-index-state.md`.
- [ ] **Operation records** (P1): document methods cannot create records under `operations/search` or set their status to queued/running; active records reject edit, move and delete; finished records are editable.
- [ ] **Reserved slugs** (P1): `xylem-config` and `xylem-index-state` can exist only at their reserved paths.
- [ ] **System paths out of search** (P1): `_system/` and `operations/` are excluded from ranked search and index notifications but stay visible to list, read, glob and grep.

## 8. Configuration (`system.*` config methods)

Spec: [03 §5.2](spec/03-service-mcp-and-operations.md#52-configuration-storage-and-methods), retrieval use in [02 §2](spec/02-search-and-retrieval.md#2-configuration-that-drives-retrieval).

- [ ] **Config document** (P0): all runtime settings are the metadata of `_system/config/xylem-config.md`; it is created from built-in defaults only when absent and never overwritten from defaults later.
- [ ] **`list_configs` / `get_config`** (P0): list returns the 10 keys with descriptions and the shared version; get returns `{key, val, version}`; unknown keys return `-32602`.
- [ ] **Versioned `configure`** (P0): `system.configure(key, val, if_version)` replaces one whole key atomically, validates the full result including cross-references, returns `-32005` on a stale version and `{key, val, version, required_work}` on success; a value that validates to the same config writes nothing.
- [ ] **Config schema** (P0): `document, providers, models, reranking_model, collections, contexts, default_scope, chunking, search, answer` with strict models (unknown fields rejected) and the shapes, bounds and defaults in the spec; validation errors are `-32602` with dotted `field` paths and no echoed values.
- [ ] **Secrets by reference only** (P0): providers store `api_key_env` names and the reranker stores `env:VAR`; literal secrets are rejected; keys live in the server environment.
- [ ] **Reranking connection guard** (P1): `type` is `openai-completions` or `openrouter-decisions`; `parameters.model` is required; service-owned keys (`messages`, `tools`, `stream`, `n`, `headers`, ...) are rejected; completions allow one positive output-token limit and only json_schema/json_object/null `response_format`; Decisions allows no `response_format`; unset `context_tokens` means 32,000.
- [ ] **`required_work` computation** (P1): `probe_models` / `sync` / `refresh_inference`, computed without provider calls; only a new embedding space (model, dimensions, base URL), `collections` or `chunking` needs `sync`.
- [ ] **In-memory config upgrades** (P1): an ordered upgrade list runs on every read and only startup persists a changed result; legacy reranker fields become `reranking_model`, `search.candidate_limit` is dropped and `answer.retrieval_limit` is clamped to 200; ambiguous legacy shapes are rejected.
- [ ] **Invalid stored config is a server fault** (P1): `-32603` "Stored system configuration is invalid" with `{path, fields, hint}`, and startup stops.
- [ ] **Rollback-safe config evolution** (P2): new fields are optional with defaults and never written at startup; removed fields stay readable for one release; a test proves the previous release reads what the current one stores.

## 9. Model providers

Spec: [02 §3](spec/02-search-and-retrieval.md#3-model-provider-client).

- [ ] **OpenAI-compatible provider client** (P0): embeddings (`<base_url>/embeddings`) and Chat Completions (`<base_url>/chat/completions`) against configurable base URLs, with credentials read from named environment variables at call time.
- [ ] **Strict output validation** (P0): embeddings checked for count, indices, dimensions, finiteness and non-zero vectors; completions need one `stop` choice whose JSON validates against the schema.
- [ ] **Leak-free provider errors** (P0): `-32004` data carries `provider, reason, retryable, http_status, retry_after, request_id, error` and short codes that cannot hold a secret; provider bodies and messages are never copied.
- [ ] **Structured-output modes** (P1): strict `json_schema`, `json_object` or prompted JSON per provider.
- [ ] **HTTP policy and bounded retries** (P1): 90 s request / 5 s connect timeouts, no redirects, two transport retries on connection failure, one retry after 429/502/503/504 honoring `Retry-After` up to 10 s (longer fails at once); failures tagged retryable for 408/409/425/429/500/502/503/504, timeouts and transient connection errors.
- [ ] **Provider concurrency pool** (P1): provider-bound calls (non-lexical search, expand, answer, model-probing status) share a bounded pool (`XYLEM_PROVIDER_CONCURRENCY`, 8); lexical search, SQL, document calls and `/health` never wait on it.
- [ ] **Caller text caps** (P1): queries, questions and probes over 2,000 characters, intents over 4,000 and answer context over 8,000 are rejected before any model call.
- [ ] **Model identity and usage observations** (P2): each call records the configured and provider-reported model, status and token usage/cost for explain output and status probes.

## 10. Indexing

Spec: [02 §4–5](spec/02-search-and-retrieval.md#4-chunking).

- [ ] **BM25 and vectors in PostgreSQL** (P0): one database holds documents, pg_search BM25 indexes and pgvector vectors; no separate search engine.
- [ ] **Deterministic cl100k chunking** (P0): body windows of `chunking.tokens` (700) with `overlap` (100), cut on UTF-8 boundaries, with exact byte offsets and 1-based line spans; abstract windows bounded to the token size; one slug chunk; each chunk has an ordinal and a SHA-256 content hash.
- [ ] **Generation tables** (P0): one `search_gen_<hex>` per manifest (chunking + collections + embedding binding), `fillfactor=50`, one BM25 index on `(id, content, document_slug)`, a `vector(dimensions)` column, and a `search_chunks` view on the active generation.
- [ ] **Index state document** (P0): a system-managed document stores `active`, `building`, `obsolete`, recent `errors`, `failed_embeddings` and `deferred_embeddings`.
- [ ] **Change-driven refresh** (P0): every document write wakes the worker, which also polls every 30 s; it re-chunks only documents whose indexed version differs and deletes chunks of documents that left scope.
- [ ] **Vector reuse by content hash** (P0): unchanged chunks keep their vectors across edits and across generations that share an embedding identity.
- [ ] **Batched embedding** (P0): 64 inputs per call across documents, 30 s timeout, vectors written only to rows still lacking one.
- [ ] **Per-document failure isolation** (P0): one bad document is recorded and skipped; a rejected multi-document batch is split to find the culprit, which is not retried until it changes.
- [ ] **Replacement builds with recall-safe activation** (P0): settings changes or `force` build a new generation while the old one serves; it activates atomically only when it covers every eligible document (and every vector), never losing recall the active generation has.
- [ ] **Leased cleanup** (P0): obsolete tables are dropped only when no in-flight search holds a lease; a search whose table vanished reloads the active manifest and retries once.
- [ ] **Coverage reporting** (P0): `{eligible, indexed, fully_embedded, pending, pending_lexical, pending_embeddings}` for any scope, plus `pending_rebuild` when the configuration no longer matches the active generation.
- [ ] **`system.sync` and operation records** (P0): a dry run returns a provider-free `{plan}` (`replacement`, `full_scope_required`, chunk/vector work, `cleanup_candidates`); a real sync returns `{operation_path}` (`operations/search/sync-<hex>.md`) whose metadata moves `queued -> running -> completed | failed | interrupted`; `force` without `embed` (with an embedding model set) and a partial-scope settings rebuild are `-32602`.
- [ ] **Manifest matching by embedding identity** (P1): generations match on index fingerprint plus `{model, dimensions, base_url}`, so a credential or provider-name change never forces re-embedding.
- [ ] **Provider circuit breaker** (P1): after a provider-class failure, no automatic embedding calls for 30 s, doubling to 15 min (or a longer `Retry-After` up to 1 h); the lexical index keeps updating meanwhile.
- [ ] **Fresh edits first** (P1): an automatic embedding pass stops early when a new change arrives.
- [ ] **Superseded build retirement** (P1): a build whose settings are no longer desired is listed obsolete and its sync operation fails as superseded; a later sync for the same settings takes over the build.
- [ ] **Index startup reconciliation** (P1): recreate a missing active generation, BM25 index or view; mark interrupted sync operations; resume a kept build; never fail startup on a repair error.
- [ ] **Worker supervision and self-healing** (P1): heartbeat, stall detection (600 s), busy operation, breaker state and restart counters reported without a database call; status, document writes, sync and `/health` restart a dead worker at most once per poll interval (30 s).

## 11. Search scope

Spec: [02 §6](spec/02-search-and-retrieval.md#6-scope).

- [ ] **Scope filters** (P0): `collections`, `directories`, `exclude_directories`, `paths`, `metadata_contains` (JSONB containment), `links_all` and `time_range`, intersected and applied before candidate retrieval.
- [ ] **Empty means nothing** (P0): an explicit empty collection, directory or path list selects nothing; system directories are always excluded.
- [ ] **Default scope** (P0): an omitted scope uses `default_scope`; an explicit scope replaces it.
- [ ] **Time ranges** (P1): `created_at`, `updated_at` or a `metadata.<path>` field with inclusive `gte` and exclusive `lt`; date-only values mean UTC midnight; values without a timezone or missing values never match.
- [ ] **Collection globs** (P1): `*`, `?`, `[...]` and `**` with `/` as a hard boundary.

## 12. Search pipeline (`query.search`, `query.expand`)

Spec: [02 §7.1–7.6](spec/02-search-and-retrieval.md#7-the-search-pipeline-querysearch).

- [ ] **Lexical mode** (P0): BM25 query syntax over one best passage per document; caller syntax errors return `-32602` with a fix hint; a missing extension returns `-32004` with no native-ranking fallback.
- [ ] **Semantic mode** (P0): exact cosine search on vectors with the active generation's embedding fingerprint.
- [ ] **Hybrid mode** (P0): the original query as a plain-word BM25 match plus a vector probe, both with weight 2, fused by RRF `weight/(60+rank)`.
- [ ] **Query expansion** (P0): the expansion model returns 3–8 `lex`/`vec`/`hyde` probes (all three types required, deduplicated); model `lex` probes fall back to a plain match or are dropped and never fail the search.
- [ ] **Query vectors in the active generation's space** (P0): query texts are embedded with the active generation's binding, so a pending model change never mixes vector spaces; a generation without an embedding model fails semantic probes with `-32004`.
- [ ] **LLM reranking on a 0–4 rubric** (P0): one batched scoring call with query, intent, reference time, temporal guidance, directory contexts and selected metadata; every candidate id must come back exactly once.
- [ ] **Context-budgeted rerank prefix** (P0): rerank the longest fused prefix that fits `context_tokens` (32k) × 0.85, counted with cl100k over the exact request, output tokens reserved.
- [ ] **Single score scale** (P0): `w·r + (1−w)·s/4` with `w` = 0.75 / 0.6 / 0.4 by fused rank; unreranked candidates score `w·r` and never outrank reranked ones; `min_score` applies to every hit.
- [ ] **Typed probes** (P1): callers send up to 16 `lex`/`vec`/`hyde` probes in hybrid mode instead of a query.
- [ ] **`query.expand`** (P1): returns `{queries, model}` for callers to inspect or edit.
- [ ] **Shared request preparation** (P1): one batched embedding call per request, with expansions and vectors cached by exact text for the request.
- [ ] **Temporal relevance through intent** (P1): timestamps always go to the reranker, with no deterministic age penalty; temporal needs are expressed through `intent` and directory contexts.
- [ ] **Metadata projection** (P1): dotted `metadata_fields` (config default, overridable per query and per group) select what ranking and hits receive.
- [ ] **Lexical-confidence shortcut** (P2): an optional `min_score`/`min_gap`/`min_ratio` policy skips expansion when the top BM25 match clearly leads; explain reports the decision.
- [ ] **Decisions reranker protocol** (P2): native score questions with validated probabilities, expected score and legend; confidence reported separately.
- [ ] **Explain output** (P2): stage timings, probes with lex syntax outcome, reranker identity, and per-hit fusion and rerank contributions.

## 13. Search results and paging

Spec: [02 §7.8](spec/02-search-and-retrieval.md#78-results-snippets-paging-and-ranking-reuse).

- [ ] **Hit shape** (P0): document summary (path, version, length, line_count, abstract, timestamps, projected metadata), snippet, field, score, line span for body hits, `reranked`.
- [ ] **Byte-budgeted pages** (P0): `page_bytes` (32,000) covers the whole compact JSON response; at least one hit per page; `next_offset` and `has_more` reported.
- [ ] **Freshness recheck** (P0): stale or out-of-scope documents are omitted, keep their positions and are counted once in `stale_hits_omitted`.
- [ ] **Line-aware snippets** (P1): whole lines around the line with the most query terms, up to `snippet_chars` (600); an over-long line is cut around the first term with `…`.
- [ ] **Ranking cache** (P1): first pages rank afresh; later pages of the same request reuse a 10-minute in-process LRU ranking (256 entries / 64 MiB) with no model calls and report `ranking_id` / `ranking_reused`.
- [ ] **Parked requests** (P1): a request or group with `offset ≥ limit` is never ranked and makes no model calls, but still reports coverage.
- [ ] **Directory contexts on results** (P2): configured contexts that apply to a page's hits are listed once per page.

## 14. Named search groups

Spec: [02 §7.7](spec/02-search-and-retrieval.md#77-named-search-groups).

- [ ] **Grouped search** (P0): up to 10 labeled groups, each with its own scope and optional limit/offset/intent/metadata_fields, ranked independently in one request with one lease, snapshot and reference time.
- [ ] **Group budget sharing** (P1): groups with hits left split the remaining page bytes equally.
- [ ] **Single-group continuation** (P1): resending one group with its `next_offset` reuses that group's cached ranking.
- [ ] **Identical groups rank once** (P2): groups with the same scope, limit, intent and metadata fields share one ranking.

## 15. Grounded answers (`query.answer`)

Spec: [02 §8](spec/02-search-and-retrieval.md#8-queryanswer).

- [ ] **`query.answer`** (P0): rank the scope, quote exact passages from one read-only snapshot, call the answer model, and return `{answer, status, citations, retrieval, model}`.
- [ ] **Citation validation** (P0): bracketed `S<n>` IDs (ASCII, full-width and CJK brackets and separators) must all be known; an `answered` result must cite at least one, otherwise `-32004`.
- [ ] **Prompt-injection posture** (P0): passages and caller context are data; the answer model has no tools and the method cannot write.
- [ ] **Evidence budget** (P1): ranked evidence items are added in order while the running cl100k total stays within `answer.max_evidence_tokens` (12,000); an item that does not fit is skipped and counted in `context_passages_omitted`, and later smaller items can still fit.
- [ ] **Insufficient evidence without a model call** (P1): no usable evidence returns `insufficient_evidence` directly.

## 16. Read-only SQL (`query.sql`)

Spec: [02 §9](spec/02-search-and-retrieval.md#9-querysql).

- [ ] **Validator** (P1): a single SELECT/WITH parsed by the PostgreSQL parser, with allowlisted nodes, functions, operators and cast types; writes, DDL, multiple statements and computed-field notation are rejected before any database access.
- [ ] **Sandboxed execution** (P1): read-only transaction, `search_path = pg_catalog, pg_temp`, `documents` bound to `public.documents`, 5 s total database time across all statements.
- [ ] **Byte-paged rows** (P1): a server-side cursor fills pages within `page_bytes` (MCP default 32,000) without cutting cells; `has_more` is answered by reading the row after `limit`.
- [ ] **JSON-safe cell encodings** (P1): RFC 3339 timestamps, ISO 8601 intervals, decimal-string numerics, padded base64 bytea, NaN/Infinity as strings.
- [ ] **Virtual `path` column** (P2): added only when the statement reads `path` and defines none itself; a hint explains how to derive it when it is missing.

## 17. JSON-RPC transport

Spec: [03 §3](spec/03-service-mcp-and-operations.md#3-json-rpc-transport).

- [ ] **JSON-RPC 2.0 endpoint** (P0): `POST /rpc` with 23 methods (13 `document.*`, 4 `query.*`, 6 `system.*`), named params only, HTTP 200 with a result or error body, never a bare HTTP 500.
- [ ] **Batches and notifications** (P0): batches of up to 32 run independently; 33+ returns one `-32600` "Batch too large" with `data.max_items` and runs nothing; notification-only requests return HTTP 204.
- [ ] **Error code table** (P0): -32700/-32600/-32601/-32602/-32603 plus domain codes -32001 not found, -32002 stale version or existing target, -32003 context mismatch, -32004 backend or provider unavailable, -32005 config version changed; error data never carries credentials or document text.
- [ ] **No-echo validation errors** (P0): `-32602` lists `{field, type, message, input_type, hint?}` and never includes submitted values.
- [ ] **Deterministic JSON encoding** (P1): compact UTF-8 output; timestamps ISO 8601 with `Z`, intervals as ISO durations, bytes as base64, non-finite floats as `"NaN"`/`"Infinity"`; an unencodable result fails only its own id.
- [ ] **Input sanitation** (P1): NUL characters, invalid Unicode and non-finite numbers are rejected with `-32602`; too-deep nesting is `-32602` or `-32700`.
- [ ] **Argument wrapper unwrapping** (P1): exactly one `args`/`arguments`/`params`/`input` key the method does not define is unwrapped (object or JSON string); empty wrappers are ignored; a key both inside and beside the wrapper fails with `duplicate_argument`.
- [ ] **Redacted logging** (P1): server faults log method, code and allowlisted data; unexpected errors log the class plus the innermost 8 frames; caller errors log at DEBUG; params, text, prompts, provider bodies, credentials and database detail never appear.

## 18. MCP transport

Spec: [03 §4](spec/03-service-mcp-and-operations.md#4-mcp-transport).

- [ ] **Streamable HTTP MCP endpoint** (P0): `/mcp` (GET/POST/DELETE), stateless, JSON responses; an official MCP client can initialize, list all 23 tools and call them.
- [ ] **Underscore tool names** (P0): `document.read` is exposed as `document_read` (first dot only), likewise `query_search`, `system_README`; dotted names still resolve in `tools/call`.
- [ ] **Single text-block results** (P0): each result is one compact JSON `TextContent` with no `structuredContent`; domain errors set `isError: true` with `{"error": {code, message, data}}`.
- [ ] **MCP-only defaults** (P0): `document_read` defaults to `page_bytes: 60000`, list/glob/grep/sql to 32,000, `document_write` to `allow_truncation: false`, and write/edit/multi_edit/append/copy/move/apply_patch to `detail: "brief"`; JSON-RPC stays unbounded; an explicit caller value (including null) wins and the schema advertises the default.
- [ ] **Lean tool schemas** (P1): string `title` keywords are stripped; `system_configure.val` is typed object/array/null and rejects scalars and strings with `container_type`.
- [ ] **Server name and group filter** (P1): `XYLEM_MCP_NAME` sets `serverInfo.name` (non-blank); `XYLEM_MCP_GROUPS` hides and blocks whole groups.
- [ ] **Claude Code preload marks** (P1): `query_search` and `document_read` carry `_meta: {"anthropic/alwaysLoad": true}` in `tools/list`.
- [ ] **Gateway preload exclusion** (P1): requests whose HTTP host is in `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS` get a `tools/list` without `alwaysLoad` marks, so a client registered both directly and through an aggregating gateway preloads one copy.

## 19. Access boundary

Spec: [03 §2](spec/03-service-mcp-and-operations.md#host-and-origin-boundary-the-only-access-control).

- [ ] **No built-in auth, loopback by default** (P0): published ports bind to 127.0.0.1; remote access goes through a trusted proxy or VPN whose host name is allowlisted.
- [ ] **Host allowlist** (P0): `XYLEM_ALLOWED_HOSTS` (default loopback names, any port, IPv6 with or without brackets, case and space insensitive); an unknown or malformed `Host` gets 403 `{"error":"Unrecognized host","host":...}`.
- [ ] **Origin allowlist** (P0): when present, `Origin` must exactly match an entry in `XYLEM_ALLOWED_ORIGINS` (trailing slash ignored), else 403.
- [ ] **Rejection log cap** (P2): each distinct rejected value is logged once at WARNING, at most 64 values, cut to 255 characters.

## 20. Onboarding README

Spec: [03 §2 and §5.1](spec/03-service-mcp-and-operations.md#51-systemreadme-no-params).

- [ ] **`system.README`** (P0): no params; returns the root `readme.md` as a full body read (path, version, abstract, metadata, body, line endpoints) without search, sync or model calls, regardless of read-view defaults or search scope.
- [ ] **README absence semantics** (P0): a missing root README returns `-32001` with `data.path: "readme.md"`; nested READMEs never count; the server never seeds or overwrites it.
- [ ] **`GET /readme`** (P0): plain-text UTF-8 body (CRLF preserved, empty allowed), 404 `README document not found.` when absent, 503 `README is unavailable: <msg>` on faults, `Cache-Control: no-store` always.
- [ ] **Master-instructions workflow** (P1): agent harnesses fetch `/readme` or `system_README` at session start and inject it into the prompt; the README is maintained with ordinary versioned document writes.

## 21. Status, health and CLI

Spec: [03 §2, §5.3, §7](spec/03-service-mcp-and-operations.md#53-systemstatuscollections-diagnose--false-probe_models--false).

- [ ] **`system.status` readiness** (P0): `ready` for documents, lexical, vector, worker, expansion, answer and reranker, plus extension versions, coverage, `config_version`, desired models, model states, the worker object and the last 10 errors.
- [ ] **`/health`** (P0): 200 `{status: "ok", version, database: "ok", worker}` when a pooled connection is borrowed within 2 s, `SELECT 1` succeeds and an enabled worker is alive and not stalled; otherwise 503 `unavailable`; a disabled worker does not fail it; at most 2 checks run at once.
- [ ] **`xylem serve`** (P0): loads `.env`, configures logging and serves on `XYLEM_HOST:XYLEM_PORT` (127.0.0.1:8080); `--no-worker` disables indexing for historical restores.
- [ ] **Status when the index backend is down** (P1): status still answers with documents ready, lexical/vector false, the installed extensions and the error.
- [ ] **Diagnose without network** (P1): `diagnose: true` adds `credential_present`, `adapter_supported` and extension availability, with zero provider requests.
- [ ] **Model probes** (P1): `probe_models: true` sends synthetic embedding, strict-JSON generation and reranker requests (never vault text), one run at a time, reusing observations younger than 30 s or finished while waiting, and reports `verified`/`unavailable` with `checked_at` and `error_detail`.
- [ ] **`xylem call`** (P2): posts one JSON-RPC call and prints the response; exit 0 on result, 1 on error or HTTP failure, 2 on invalid JSON params.

## 22. Packaging, deployment and backups

Spec: [03 §8–9](spec/03-service-mcp-and-operations.md#8-packaging-and-deployment), history use in [01 §11](spec/01-data-model-and-storage.md#11-history-via-database-snapshots).

- [ ] **Compose stack** (P0): PostgreSQL 18 with pg_search and pgvector (pinned), server and web services with healthchecks and `depends_on: service_healthy`, all ports on loopback, data in a named volume.
- [ ] **Reproducible API image** (P1): two-stage build on a digest-pinned Python 3.12 slim image, hash-locked build and runtime requirements, ripgrep installed, tokenizer pre-cached, non-root user, client wheel bundled at `/app/python-client`.
- [ ] **Hourly snapshots with retention** (P1): consistent `pg_dump -Fc`, written as a 0600 `.partial` file and renamed into an owner-only (0700) directory; keep 168 by default (`--keep` / `XYLEM_SNAPSHOT_KEEP`, 0 = all); prune only after success; clean `.partial` files older than a day.
- [ ] **Restore and history inspection** (P1): restore into a new database created from `template0`, inspect with `serve --no-worker` on another port, copy content back with guarded writes, never reset the version sequence.
- [ ] **Release images** (P2): a release step builds and pushes linux/amd64 API and web images tagged with the version; deployments pin digests and roll back API and web together.
- [ ] **Upgrade/rollback harness** (P2): a test boots each previous release's store under the new code and asserts no change beyond index state (no new generation, re-embedding or model calls), then boots the old release on the result.
- [ ] **Live smoke test** (P2): an opt-in script exercises real embeddings, expansion, reranking and cited answers on synthetic notes in a throwaway database.
- [ ] **Git Markdown importer script** (P2): an optional script (dry-run plan by default, `--apply` to write) imports git-tracked `.md` at `HEAD` with provenance metadata, rewrites relative links, refuses to overwrite hand-edited copies and verifies links afterwards. Not a built-in sync.

## 23. Web workspace

Spec: [04 §1–8](spec/04-web-editor-and-clients.md).

- [ ] **Fixed-target UI proxy** (P0): the Node server forwards `/rpc` to one `XYLEM_RPC_URL` ending in `/rpc`, serves `/runtime-config` and `/health`; the browser has no database or model credentials.
- [ ] **UI same-origin guard and CSP** (P0): host allowlist, origin/host/port match and rejection of `Sec-Fetch-Site: cross-site` (403); CSP `default-src 'self'` with data images and inline styles only, no framing; `nosniff`, `X-Frame-Options: DENY` and `Referrer-Policy: same-origin` on every response.
- [ ] **YAML frontmatter projection** (P0): the editor shows `abstract` + `metadata` as frontmatter; saving parses strictly (unique string keys, no aliases, only the two top-level keys, JSON-compatible metadata) and sends `content`, `abstract`, `metadata`, `if_version` in one `document.write`; invalid YAML blocks the save and keeps the draft.
- [ ] **Whole-body-only editing** (P0): a tab is editable only if the read was not truncated and the UTF-8 length equals `length`; partial, near-limit and system-managed documents open read-only.
- [ ] **Conflict review dialog** (P0): on `-32002`, show their changes and your changes against the base (3 context lines, 400-line cap), with Merge their changes / Keep my draft / Use latest / Download draft.
- [ ] **Safe preview** (P0): GFM rendering with inert raw HTML, remote images as placeholders, external links without referrer, size-based render throttling and a manual render above 262,144 characters.
- [ ] **Instance pinning** (P1): `/runtime-config.instanceId` (SHA-256 prefix of the target URL) must be echoed in `X-Xylem-Instance`; a mismatch returns 409 and drafts remain exportable.
- [ ] **Confined static serving** (P1): assets come only from inside the build directory (realpath-checked); extensionless unknown paths fall back to `index.html`; missing assets are 404, a missing build 503, non-GET/HEAD 405.
- [ ] **Proxy error taxonomy** (P1): 504 `timeout`, 502 `unreachable`/`redirect`/`bad_content_type`/`invalid_json`/`bad_status`/`invalid_rpc`/`response_too_large`, 413 `request_too_large`; no upstream body or URL leaks; one stderr line per failure.
- [ ] **Size limits** (P1): `UI_MAX_REQUEST_BYTES` (8 MiB) is checked in the browser before sending; `UI_MAX_RESPONSE_BYTES` (32 MiB) is enforced by the proxy; `UI_PROXY_TIMEOUT_MS` is at most 300,000.
- [ ] **Path-only explorer catalog** (P1): loads all paths 500 per page with `detail: "path"`, applies local writes without requests, reloads on focus after 30 s idle, virtualizes above 1,000 rows, and has quick open (`Cmd/Ctrl+P`, first 100 matches).
- [ ] **Editor line-ending preservation** (P1): uniform LF/CRLF/CR survives edits; mixed endings normalize to LF; the frontmatter header uses the body's ending.
- [ ] **Safe three-way line merge** (P1): merge applies their hunks shifted by your edits above them and never saves by itself; it is blocked for overlap within 3 lines, a new path someone else created, a partly read latest version, or more than 2,000 changed lines.
- [ ] **Per-tab editor state** (P1): undo history, selection and scroll survive view and tab switches; jumps apply once; history resets on close, reload, conflict resolution, or save while hidden.
- [ ] **Request-free link navigation** (P1): in-document heading, footnote and block links make no requests; cross-document headings read only the outline; cross-document blocks use one `document.grep` for `^id`; GitHub-style heading slugs with numeric suffixes.
- [ ] **Inspector** (P1): outline with jump-to-line, and links/backlinks with file and section status; it reloads when a linked document or backlink changes.
- [ ] **Query panel** (P1): search/answer/expand/sql modes that run only on submit; an options dialog for limits, scope, time range, intent, metadata fields and named groups; per-group `Load more` with ranking-change notices; answers with citations showing quote, lines and version.
- [ ] **System files view** (P2): `_system`/`operations` hidden by default and matched by whole segments; the index state and active operations are read-only; the config document is editable but cannot be moved or deleted.
- [ ] **Status polling** (P2): `system.status` every 30 s with a popover for coverage and the latest index error.
- [ ] **Keyboard and layout** (P2): `Cmd/Ctrl+B` sidebar, `Cmd/Ctrl+N` new document, `Cmd/Ctrl+Shift+F` query; narrow-screen overlay under 700 px; light/dark/system theme; lazy-loaded editor, preview, query and diff chunks.

## 24. Python client

Spec: [04 §9](spec/04-web-editor-and-clients.md#9-python-client-xylem-client).

- [ ] **Exact-shape namespaces** (P0): `client.document/query/system.<method>(**params)` send the exact JSON-RPC names; `None` is sent as null and omitted stays omitted; `client.call()` covers new methods.
- [ ] **No hidden retries** (P0): no retries, no redirects, no batching, no version refresh.
- [ ] **Self-hosted wheel index** (P1): the API serves `/python/` as a pip find-links page with sha256 fragments and `/python/<wheel>` downloads, only for files matching the client wheel name and never symlinks.
- [ ] **Endpoint discovery** (P1): `Client()` resolves an explicit URL, then `XYLEM_RPC_URL`, then `XYLEM_MCP_URL` (`/mcp` becomes `/rpc`), then the global Codex MCP config (`irminsul`/`xylem`/`xylem.md` or `XYLEM_MCP_SERVER`), reusing configured headers and bearer-token env vars and never launching stdio servers.
- [ ] **Strict envelope checking** (P1): mismatched ids or malformed envelopes raise `ProtocolError`; server errors raise `APIError(code, message, data)`; HTTP errors keep HTTPX types with a 300-character body excerpt.
- [ ] **`FileTools` version tracking** (P1): remembers observed versions per normalized path, treats an absent stat as create-only, joins paged reads with a same-version check, and refuses `write` after a partial read.

## 25. Backlog (not in the reference implementation)

These are known gaps the reference itself lists. They are optional for a replica.

- [ ] **Approximate vector index** (P2): add HNSW/IVF once exact cosine probe time grows (about 13–23 ms per probe at a few thousand chunks today).
- [ ] **Per-document database errors** (P2): end an indexing pass only for connection-level errors; record statement timeouts or program limits per document.
- [ ] **Override for a permanently rejected document** (P2): let a model-change build activate when one document is always rejected.
- [ ] **Seed from superseded builds** (P2): reuse paid vectors when an unrelated settings change supersedes a build.
- [ ] **Probe slot starvation fix** (P2): queued `probe_models` callers should not hold provider slots while waiting for the shared probe run.
- [ ] **Bounded `/health` query** (P2): bound the `SELECT 1` itself, not just connection borrowing.
