# Xylem service: transports, MCP, system API and operations

Xylem runs as one Python process in front of one PostgreSQL database. That process serves JSON-RPC at `/rpc`, MCP (Streamable HTTP) at `/mcp`, the vault's onboarding README as plain text at `/readme`, a health probe and a pip page for its Python client. This file covers the HTTP and MCP transport, the six `system.*` methods (README, configuration, status, sync), runtime settings, deployment, snapshots, rollback rules, known issues and a minimal plan to rebuild it.

Reference revision: Xylem v0.3.8 (server package `xylem-md` 0.3.8, Python client `xylem-client` 0.1.3). The document methods, link management, storage schema, search pipeline and SQL are covered in [01-data-model-and-storage.md](01-data-model-and-storage.md) and [02-search-and-retrieval.md](02-search-and-retrieval.md). The browser UI and the Python client are in [04-web-editor-and-clients.md](04-web-editor-and-clients.md).

## 1. Process layout

| Component | Where it runs | Owns |
|---|---|---|
| `xylem-server` | One container or process, one replica | All three API groups, link processing, queries, the model-provider client and an in-process index worker thread |
| PostgreSQL 18 with `pg_search` (BM25) and `pgvector` | One database with persistent storage | Documents, configuration, operation records, chunks, vectors, physical indexes |
| Snapshot task | The host scheduler | Hourly `pg_dump` files and retention |
| Hosted model providers | Outside the deployment (OpenAI-compatible HTTPS APIs) | Embedding, expansion, reranking and answer models |

There is no Redis, queue service, GPU, model server or separate search engine. The reference deployment pins ParadeDB's PostgreSQL 18 image with pg_search 0.25.6 and pgvector 0.8.4.

**Run exactly one API process per database.** The active index generation manifest, generation leases, the parse cache and the search ranking cache live in process memory. A second process would not see the other's generation changes. Deploy with a "recreate" strategy (stop old, then start new), never a rolling update.

### Composition (startup order)

1. Read `DATABASE_URL`. Wait for PostgreSQL to answer `SELECT 1` (up to `XYLEM_DATABASE_WAIT_SECONDS`, default 300). Each attempt connects directly with a 5 s connect timeout and retries every second. Log `Waiting for PostgreSQL (Ns of 300s): <ExceptionClass>, SQLSTATE <x>` at most every 10 s. Then open a connection pool (max `XYLEM_DB_POOL_SIZE`, default 16).
   - Why the long wait: the reference deployment restarts PostgreSQL together with the API on every apply, so the API must survive a slow database recovery instead of crash-looping.
   - Pool connections disable server-side prepared statements (`prepare_threshold = None`). pg_search 0.25.6 fails cached generic plans for BM25 scans with "unrecognized node type". The pool also checks idle connections, so a PostgreSQL restart does not fail the next request.
2. Under a transaction-scoped advisory lock (a fixed lock id shared with document writes), run the idempotent schema DDL: create extensions `vector` and `pg_search`, the `document_version_seq` sequence, the `documents` table and its indexes. Columns, indexes and the connection-pool rules are in [01 §3](01-data-model-and-storage.md#3-database-schema).
3. Build services: `ConfigService` (bootstrap the config document if absent, apply in-memory upgrades) -> `ProviderClient` -> `IndexService` (worker) -> `DocumentService` (runs `startup()`: reconcile stored links with bodies, warm the parse cache; best effort, it logs and never raises, because writes keep the links of every document they touch current anyway) -> `QueryService` -> `SystemService`.
4. Build one `Dispatcher` that maps `"<group>.<action>"` to `(pydantic params model, description)` and routes to the group's service `handle(action, params)`.
5. Start the index worker thread in the ASGI lifespan (skipped with `serve --no-worker`). Shutdown stops the worker, closes the provider HTTP client and the pool.

Framework choices in the reference: FastAPI + Uvicorn, psycopg 3 + psycopg-pool, pydantic 2 (strict models, `extra="forbid"`), the official `mcp` Python SDK (`StreamableHTTPSessionManager`, `json_response=True`, `stateless=True`), httpx for providers, tiktoken (`cl100k_base`, cached into the image at build time), markdown-it-py, pglast (SQL parsing for `query.sql`), wcmatch (globs), and the `ripgrep` binary for `document.grep`.

## 2. HTTP surface

| Route | Method | Behavior |
|---|---|---|
| `/rpc` | POST | JSON-RPC 2.0, single or batch |
| `/mcp` | GET, POST, DELETE | MCP Streamable HTTP, stateless, JSON responses (no SSE streams needed) |
| `/readme` | GET | Root `readme.md` body as `text/plain; charset=utf-8` |
| `/health` | GET | Database + worker liveness |
| `/python/` | GET | pip "find-links" HTML page listing the bundled client wheel(s) with `#sha256=` fragments |
| `/python/{filename}` | GET | Download one wheel |

### Host and origin boundary (the only access control)

Xylem has **no authentication**. Its only boundary is a DNS-rebinding/CSRF guard applied by middleware to every route:

- `XYLEM_ALLOWED_HOSTS` (default `localhost,127.0.0.1,::1`): host names without ports; any port is accepted. Entries are trimmed, lowercased, empty entries dropped, IPv6 brackets optional. The request's `Host` header is parsed as `[v6]` or `name`, plus optional `:port`. A malformed header (for example `[` or `evil@localhost`) counts as unknown.
- `XYLEM_ALLOWED_ORIGINS` (default `http://localhost:8080,http://127.0.0.1:8080`): exact origins. Configured entries are trimmed, lowercased and stripped of a trailing slash; the request's `Origin` is lowercased and must equal one entry. Checked only when an `Origin` header is present.
- A rejection returns HTTP 403 with `{"error": "Unrecognized host", "host": "<value up to 255 chars>"}` (or `origin`). The server logs each distinct rejected value once at WARNING, naming the env var to add it to, for at most 64 values, then logs one final "no longer logged" line, so a scan cannot flood the log.
- The MCP SDK repeats its own host/origin check with exact string matching. Xylem therefore lowercases the `Host` and `Origin` headers before handing the request to the SDK, and converts its host list into SDK patterns (`host` and `host:*`, IPv6 bracketed).

Keep published ports on loopback, or put the service behind a trusted access layer (VPN, reverse proxy with auth). Any proxy that rewrites `Host` must have that host listed. A Kubernetes HTTP probe sends the pod IP as `Host` and would get 403; use an exec probe or send `Host: localhost`.

### `/health`

Runs in a worker thread (at most 2 concurrent health checks) so it never blocks the event loop.

1. Read the worker state, then restart the worker thread if it is dead (see 6.4).
2. Borrow a pool connection with a 2 s timeout and run `SELECT 1`.
3. Healthy when the database answered and either the worker is disabled, or it was alive before the check, is alive now and is not stalled.

Response: `{"status": "ok"|"unavailable", "version": "0.3.8", "database": "ok" | {error, sqlstate, database_message}, "worker": {...}}` with HTTP 200 or 503. A probe that finds the worker dead still returns 503 (it restarted it); the next probe returns 200 and `worker.restarts` is incremented. Known gap: the 2 s bound covers only borrowing the connection, not the query itself.

### `/readme`

Calls `system.README` through the same dispatcher. Always sends `Cache-Control: no-store`.

- 200: the exact stored Markdown body (CRLF preserved, empty body allowed), no metadata, no JSON envelope.
- 404: `README document not found.\n` when no root `readme.md` exists. A README in a subdirectory does not count.
- 503: `README is unavailable: <short error message>\n` for any other failure. No database detail leaves the server.

This is how agents and humans fetch "master instructions" without an MCP session (for example `curl -fsS http://127.0.0.1:8080/readme` in a session-start hook).

## 3. JSON-RPC transport

- `POST /rpc`, `Content-Type: application/json`, JSON-RPC 2.0 with **named params only** (an object). Positional params return `-32602` "Named parameters must be an object".
- Method names are `<group>.<action>`: 13 `document.*`, 4 `query.*`, 6 `system.*` (23 total).
- A request object must have `jsonrpc: "2.0"`, a string `method`, and only the keys `jsonrpc`, `id`, `method`, `params`; `id` must be string, integer or null. Anything else is `-32600` "Invalid request".
- Parse errors (bad JSON, bad UTF-8, too-deep nesting, or the non-standard constants `NaN`/`Infinity`) return `-32700`.
- Batches: up to **32** items (`MAX_BATCH_ITEMS`). A larger batch gets one `-32600` "Batch too large" with `data.max_items: 32`, and no call runs. Items run concurrently (`asyncio.gather`), are not transactional and have no ordering promise.
- Notifications (no `id`) produce no response. A batch of only notifications, or a single notification, returns HTTP 204.
- HTTP status is always 200 when a JSON-RPC body is returned, including domain errors. The adapter never answers with a bare HTTP 500: an internal adapter fault still produces a `-32603` JSON-RPC body with `id: null`.
- Results are encoded as compact UTF-8 JSON (`separators=(",", ":")`, `ensure_ascii=False`, `allow_nan=False`). A result that cannot be encoded (for example a lone surrogate) becomes `-32603` "Result is not valid JSON" for that id only; other batch items keep their results.

### Value encoding (`json_value`)

All database values are converted to JSON deterministically: timestamps ISO 8601 with `Z` for UTC; dates and times ISO 8601; intervals as ISO 8601 durations with PostgreSQL-style per-field signs (`P1DT2H3.5S`, `P-1DT-2H-3.5S`, zero is `PT0S`); `Decimal` and `UUID` as canonical text; bytes as padded base64; non-finite floats as the strings `"NaN"`, `"Infinity"`, `"-Infinity"`. This matters mostly for `query.sql` cells.

### Input validation shared by both transports

- Every string must be valid Unicode and must not contain NUL; numbers must be finite. Violations are `-32602`.
- Pydantic validation errors become `-32602` "Invalid parameters" with `data.fields: [{field, type, message, input_type, hint?}]`. Submitted values are **never** echoed (parameters may contain private document text or credentials). When an object or array arrives as a JSON-encoded string, the entry adds a `hint`.
- Parameters nested too deeply to validate: `-32602` "Parameters are nested too deeply".

### Argument wrapper unwrapping (agent-compatibility shim)

Some MCP clients and models wrap arguments, for example `{"args": {"path": "a.md"}}` or `{"args": "{}"}`. Before validation, both transports unwrap exactly one wrapper key among `args`, `arguments`, `params`, `input` **that the method does not define itself** (so `query.sql` keeps its own `params`):

- If more than one wrapper key is present, nothing is unwrapped.
- The value may be an object or a JSON string of an object. An empty wrapper (`{}`, `"{}"`, `""`, `"null"`, `null`) adds nothing, so `system_README` accepts `{"args": "{}"}`.
- Any other value stays in place and fails as an unknown field.
- A key present both inside and beside the wrapper fails with `-32602` and `type: "duplicate_argument"`.
- Unwrapping happens once, before routing, so a wrapped call uses the same thread pool and MCP defaults as an unwrapped one.

### Error codes

| Code | Meaning |
|---|---|
| -32700 | Parse error |
| -32600 | Invalid request / batch too large |
| -32601 | Unknown method |
| -32602 | Invalid parameters (also malformed BM25 syntax, SQL the statement itself caused to fail) |
| -32603 | Server fault: unexpected error, database failure the caller did not cause, stored configuration this release cannot read |
| -32001 | Document not found |
| -32002 | Stale version, create target already exists, slug already used in another directory, or file/directory path overlap |
| -32003 | Text or patch context/anchor mismatch, patch syntax error, or an unsafe, ambiguous or conflicting managed-link rewrite |
| -32004 | Search backend (BM25, ripgrep), feature or model provider unavailable, including a failed provider call and unusable model output |
| -32005 | Configuration version changed since read |

This is the complete table for the whole service. The per-layer tables in [01 §12](01-data-model-and-storage.md#12-error-codes-used-by-this-layer) and [02 §10](02-search-and-retrieval.md#10-errors-summary) list which conditions of each layer map to which code.

Error `data` conventions:

- Database failures carry `error` (exception class), `sqlstate` and `database_message` (PostgreSQL's primary message only; never `DETAIL`/`CONTEXT`, which can quote row values). A client-side failure (lost connection) has no `sqlstate`, and `database_message` is the first line of the driver message.
- Other unexpected errors carry only `{"error": "<ExceptionClass>"}`, message "Unexpected internal error".
- Provider failures (`-32004`) carry `provider`, `reason` (`disabled`, `unavailable`, `credential`, `timeout`, `connect`, `http`, `invalid_json`, `invalid_response`, `invalid_vector`, `incomplete`, `unsupported`), `retryable` (true only for timeout, transient connect failure, or HTTP 408/409/425/429/500/502/503/504), `http_status`, `retry_after` (0 to 3600 s), `request_id`, `error` (HTTP client exception class), and `error_type`/`error_code`/`error_param` only when each is a short code that cannot hold a credential, plus `model` when output was unusable (the provider client that produces these fields is specified in [02 §3](02-search-and-retrieval.md#3-model-provider-client)). Messages are fixed sentences such as "Provider rejected the credential" (401/403), "Provider endpoint or model was not found" (404), "Provider rate limit or quota reached" (429), "Provider service failed" (5xx). The provider's own message or body is never copied, because it can echo prompts, documents or keys.

### Logging policy

- `XYLEM_LOG_LEVEL`: `DEBUG`, `INFO` (default), `WARNING`, `ERROR`; unknown values fall back to INFO with a warning on stderr. Format `%(asctime)s %(levelname)s %(name)s: %(message)s` to stderr. `psycopg.pool` and `mcp` loggers are pinned at WARNING.
- Server faults (`-32603`, `-32004`) log at WARNING/ERROR with method, code, message and allowlisted data keys. Unexpected exceptions log the class plus the innermost 8 traceback frames as `dir/file.py:line:function`, never the exception message.
- Caller errors log only at DEBUG.
- Logs never contain request parameters, document text, prompts, provider bodies, credentials or database detail.

### Thread pools and provider isolation

All handlers are synchronous and run via `anyio.to_thread.run_sync`. Calls that may wait on model providers, sometimes for minutes, use a separate capacity limiter of `XYLEM_PROVIDER_CONCURRENCY` (default 8) so they cannot starve cheap reads, writes and `/health`:

- `query.search` unless `mode == "lexical"`
- `query.expand`, `query.answer`
- `system.status` with `probe_models: true`

Beyond the limit, these calls queue. The limiter is created per event loop (a test client may start new loops).

## 4. MCP transport

Every JSON-RPC method is also an MCP tool with the same params model and handler.

### Tool naming

- Tool name = method name with the **first** dot replaced by underscore: `document.read` -> `document_read`, `query.search` -> `query_search`, `system.README` -> `system_README`, `system.status` -> `system_status`, `system.sync` -> `system_sync`, `system.configure` -> `system_configure`, `system.get_config`, `system.list_configs`.
- Why underscores: MCP gateways and clients join `<server>` and `<tool>` with `_`, which yields uniform names like `<vault>_document_read`. Dots were rejected by some clients.
- `tools/call` with the old dotted name still resolves (clients may have cached it).
- `XYLEM_MCP_GROUPS` (default `document,query,system`) restricts both discovery and calls to a subset of groups. A call to a hidden group returns an `Unknown method` tool error. Known gap: entries are not trimmed, so `"document, query"` hides the query tools.
- `XYLEM_MCP_NAME` (default `xylem.md`, must not be blank) sets `serverInfo.name` in `initialize`. It does not change tool names, paths or data.

### Tool schemas

- `inputSchema` is the pydantic JSON schema with every string-valued `title` keyword removed (they repeat names and cost tokens in every session). A property literally named `title` keeps its schema.
- MCP-only defaults are injected into the schema's `default` so the agent sees what it will actually get.
- `system.configure`'s `val` is typed as `anyOf: [object, array, null]` so models stop sending JSON-encoded strings. A string, number or boolean `val` fails with `type: "container_type"`; strings are never decoded.

### MCP-only defaults

Only MCP `tools/call` receives these. JSON-RPC and in-process callers keep the schema defaults (unbounded). A caller's explicit value, including `null`, wins.

| Tool | Default |
|---|---|
| `document_read` | `page_bytes: 60000` |
| `document_list`, `document_glob`, `document_grep` | `page_bytes: 32000` |
| `query_sql` | `page_bytes: 32000` |
| `document_write` | `allow_truncation: false`, `detail: "brief"` |
| `document_edit`, `document_multi_edit`, `document_append`, `document_copy`, `document_move`, `document_apply_patch` | `detail: "brief"` (a short receipt `{path, version, length, line_count}` per written document instead of the full summary). `document_delete` has no `detail` default. |

`query.search` uses the stored `search.page_bytes` (default 32000) on both transports. Why: agents have limited context; the web UI and Python file tools need whole documents and check their own reads.

The MCP write guard: over MCP, `document.write` rejects content that is only the first lines of the stored body, or only part of a cut first line, unless `allow_truncation: true`. This catches an agent writing back a truncated paged read as if it were the whole body. Details are in the document spec.

### Tool results

- One `TextContent` block containing the compact UTF-8 JSON of the result. No `structuredContent` and no output schemas, so the payload is sent once and its size equals what the byte budgets measured. The MCP envelope escapes the text again, so wire size is somewhat larger.
- Domain failures: `isError: true`, text `{"error": {code, message, data?}}`. MCP protocol errors stay separate.
- Never nest JSON-RPC framing inside a successful tool result.

### Preloading hot tools in Claude Code (`anthropic/alwaysLoad`)

- `query_search` and `document_read` are listed with `_meta: {"anthropic/alwaysLoad": true}`. Claude Code otherwise defers a server's tools behind its tool-search step, so the first vault query costs an extra round trip. Other clients ignore the key. (v0.3.7)
- **Aggregating gateway exclusion (v0.3.8).** An MCP gateway that aggregates several servers re-exports Xylem's tools under its own prefix and passes the `_meta` through. A client registered with both the direct Xylem server and the gateway would then preload two copies of each schema. `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS` lists hosts (comma-separated, normalized like `XYLEM_ALLOWED_HOSTS`, default empty) for which `tools/list` emits **no** marks. The check reads the hostname of the incoming HTTP request inside the MCP request context; if there is no request context, marks are emitted. Set it to the host name the gateway uses to reach Xylem.

### How a gateway aggregates Xylem

The owner's setup registers Xylem behind a personal MCP gateway that fronts many internal MCP servers. The gateway is not part of this repo. The contract Xylem relies on:

- The gateway reaches Xylem at `https://<vault-host>/mcp` with its own `Host`, which must be in `XYLEM_ALLOWED_HOSTS` and in `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS`.
- It exposes tools as `<server-prefix>_<tool>` (for example `<vault>_document_read`, `<vault>_query_search`, `<vault>_system_README`).
- Agents may also register Xylem directly (for example under the name `irminsul`). Then they get the preloaded hot tools from the direct registration and everything else, deferred, from the gateway.

## 5. System API (`system.*`)

Six methods. Configuration lives only here; the document and query groups have no config methods.

### 5.1 `system.README` (no params)

- Returns the root document `readme.md` (slug `readme`, empty directory) in the full body read format: `path, slug, directory, version, length, line_count, abstract, metadata, created_at, updated_at, body` plus source line endpoints. It always uses `view: "body"`, ignoring the configured read default, and never applies a byte budget.
- No search, index sync or model call. It works even if collection settings exclude the README from search. It does not follow links.
- Missing root README: `-32001` with `data.path: "readme.md"`. It never seeds, generates or overwrites onboarding content.
- The method name is case-sensitive. The MCP tool description tells agents to call it first on an unfamiliar vault: "Read this vault's current onboarding instructions. Call this first when using an unfamiliar vault. Returns the full root readme.md document and its version; no search or model call."
- How the owner uses it: the vault's `readme.md` is the agents' **master instruction file** (the Irminsul convention: global rules, curated skill links, memory summary). Agent harnesses fetch it at session start through `system_README` or `GET /readme` and inject it into the prompt. The deployment maintains it with ordinary `document.write`/`edit` calls and version checks.

### 5.2 Configuration storage and methods

All runtime settings are the `metadata` JSON of one reserved document, `_system/config/xylem-config.md` (slug `xylem-config`). Its body may describe the configuration. The document's `version` is the configuration version. There is no config file or config table after bootstrap.

- `system.list_configs()` -> `{items: [{key, description}], version}`.
- `system.get_config({key})` -> `{key, val, version}`. Unknown key: `-32602`.
- `system.configure({key, val, if_version})` -> `{key, val, version, required_work}`.
  - Replaces **one** key's whole value (no deep merge) and keeps every other key, in one transaction under the document write lock.
  - `if_version` is a positive integer and shared by all keys. A stale value returns `-32005` with no change.
  - The complete resulting configuration is validated, including cross-references. Failure: `-32602` "Invalid system configuration" with `data.fields` entries `{field, type, message, input_type, hint?}`. `field` is a dotted path in the whole config (for example `answer.retrieval_limit`), or empty for a rule spanning keys. Values are never quoted, so a rejected credential stays out of errors.
  - Makes no provider request and starts no rebuild. It reports what to do next in `required_work`, a subset in this order: `probe_models`, `sync`, `refresh_inference`.
  - A value that validates to the same configuration writes nothing and keeps the version (so a repeated identical `configure` is a no-op).
  - `if_version` must be a positive integer (`-32602` otherwise). If the config document is missing at call time the result is `-32004` "System configuration is not initialized".
- Direct `document.*` edits of the config document go through the same validator. Moving or deleting the config document is rejected with `-32602` ("The active configuration document cannot be moved" / "... deleted"), including through a patch that would remove it.
- Bootstrap: on startup, under the write lock, if the config document does not exist, create it from built-in defaults with a short explanatory body. Later starts never overwrite stored settings from defaults. If the reserved slug `xylem-config` is taken by a document in another directory, startup fails with `-32004`.

Configuration keys and shapes (all required at the top level; nested fields with defaults are optional):

| Key | Shape and rules | Default for a new store |
|---|---|---|
| `document` | `{read: {view: body\|outline\|links}, list: {recursive: bool}, grep: {case_sensitive: bool, before: 0..100, after: 0..100}}` | body view, non-recursive list, case-sensitive grep with 0 context |
| `providers` | map name -> `{base_url (http/https, host required, no credentials/query/fragment, trailing slash stripped), api_key_env (env var NAME matching ^[A-Za-z_][A-Za-z0-9_]*$), generation_api: "chat_completions", structured_output: json_schema\|json_object\|prompted_json}` | `openai`: `https://api.openai.com/v1`, `OPENAI_API_KEY`, chat_completions, json_schema |
| `models` | `{embedding: {provider, model, dimensions 1..16000} \| null, expansion: {provider, model} \| null, answer: {provider, model} \| null}`; each provider must exist | `text-embedding-3-small` @ 1536; expansion and answer on a current OpenAI chat model |
| `reranking_model` | `{type: openai-completions\|openrouter-decisions, url (complete http(s) endpoint, no path appended, no credentials/query/fragment/whitespace), apikey: "env:<VAR>" (literal secrets rejected), parameters: {model (non-empty), ...passthrough}, context_tokens?: int > 0}` or `null` to disable. `parameters` may not set service-owned keys (`messages, prompt, input, state, questions, tools, tool_choice, functions, function_call, stream, n, url, apikey, headers`). For `openai-completions`: at most one of `max_tokens`/`max_completion_tokens` (positive ints), and `response_format` only `{type: json_schema}`, `{type: json_object}` or null. `openrouter-decisions` rejects `response_format`. An unset `context_tokens` is treated as 32000 when sizing scoring batches | `openai-completions` at `https://api.openai.com/v1/chat/completions`, `env:OPENAI_API_KEY`, `{model, reasoning_effort: "none", max_completion_tokens: 4096}` |
| `collections` | map name -> `{directories: [rel dir], exclude_directories?: [rel dir], glob?: "**/*.md"}`; relative paths only, no `.`/`..`/empty segments | `notes`: root `""`, excluding `_system` and `operations` |
| `contexts` | `[{directory, text}]` (directory descriptions passed to the reranker) | `[]` |
| `default_scope` | query scope fields: `collections, directories, exclude_directories, paths (*.md), metadata_contains, links_all, time_range`; referenced collections must exist | `{collections: ["notes"]}` |
| `chunking` | `{tokens > 0, overlap >= 0, overlap < tokens}` | `{tokens: 700, overlap: 100}` |
| `search` | `{lexical_confidence?: {min_score >= 0, min_gap >= 0, min_ratio?: >= 1 \| null} \| null, metadata_fields?: [path], page_bytes?: 32000, snippet_chars?: 600}` | page_bytes 32000, snippet_chars 600 |
| `answer` | `{retrieval_limit: 1..200, max_evidence_tokens > 0}` | `{retrieval_limit: 8, max_evidence_tokens: 12000}` |

`required_work` rules:

- Model role binding or its provider entry changed: `probe_models` (if the new binding is non-null), plus `sync` if the **embedding space** changed, otherwise `refresh_inference`. The embedding space is `{model, dimensions, base_url}`. Changing a credential env name, `generation_api`, `structured_output` or the provider's name does not change it, so existing vectors stay valid.
- `reranking_model` changed: `probe_models` (if non-null) and `refresh_inference`.
- `collections` or `chunking` changed: `sync`.
- `contexts`, `default_scope`, `search` or `answer` changed: `refresh_inference`.

Provider secrets never enter the database: config stores only env var names (`api_key_env`, `apikey: "env:VAR"`). Changing env values requires restarting the server. Providers are resolved at call time, so renaming the credential variable takes effect immediately.

#### Cross-release compatibility rules

Rollback and upgrade both read a configuration that another image wrote. The rules:

- A new field is optional with a default. Startup never writes it; validation stores only fields that were set (`model_dump(exclude_unset=True)`).
- A removed field stays readable for one release and is ignored.
- A required field never becomes optional.
- A tighter rule on a stored field needs an idempotent upgrade function. Every config read runs an ordered list `CONFIG_UPGRADES` in memory before validating; only startup persists the upgraded value, and only if it changed. Current upgrades: convert the original `models.reranker` + `reranker_backend` fields into `reranking_model`; drop `search.candidate_limit`; clamp `answer.retrieval_limit` to 200.
- Provider entries gain no fields; retry and timeout knobs are code constants or env vars.
- A stored config that still fails validation is a **server fault**: every config-reading method returns `-32603` "Stored system configuration is invalid" with `{path, fields, hint: "Roll forward, or see docs/operations.md Rolling back"}`, and startup stops with the same error.

### 5.3 `system.status({collections?, diagnose = false, probe_models = false})`

Unknown collection names: `-32602`. The call restarts a dead worker first. The result includes:

- `ready`: `{documents, lexical, vector, worker, expansion, answer, reranker}`. Model roles report a state string (`disabled`, `configured`, `verified`, `unavailable`). `worker` is true when the worker is disabled or alive and not stalled.
- `extensions`: `{pg_search: version, vector: version}`.
- Index coverage from the index service: active generation and embedding fingerprint/dimensions, pending and stale counts, `coverage.failed_embeddings`, `index.pending_rebuild` (true when desired chunking, collections or embedding space differs from the active generation), `indexed_at` (last error-free full refresh of the active generation in this process; null right after restart), active operation paths. These fields are defined in [02 §5.4](02-search-and-retrieval.md#54-coverage-reporting).
- `config_version`, `desired_models`, `reranking_model` (stored value), and `models`: per role `{state, provider, model, dimensions?}` merged with the latest probe observation when it matches the current binding and provider entry.
- `provider_checks`: `[{role, state, checked_at, error?, error_detail?, ...identity}]`.
- `worker` (no database call): `enabled, alive, stalled (heartbeat older than 600 s), heartbeat_at, busy_since, busy_operation, consecutive_poll_failures, provider_failures, provider_backoff_until, restarts, last_restart_at, queued_operations`.
- `errors`: up to 10 recent index failures, oldest first, each `{time, phase (poll|lexical|embedding|operation|startup|breaker), slug, message, error, count, error_detail: {code, data, sqlstate}}`. A repeat updates `count` and `time` only.
- If the index backend is unavailable (`-32004`), status still answers with `ready: {documents: true, lexical: false, vector: false}`, the installed extension versions and the error.

`diagnose: true` adds, with **no** network calls: per role `credential_present` (whether the env var is set) and `adapter_supported`, plus `diagnostics: {database, pg_search: available|missing, pgvector: available|missing, provider_network_requests}`.

`probe_models: true` sends tiny synthetic requests (never vault content):

- Embedding: embed `"Synthetic connection test."`.
- Generation roles: a strict-JSON-schema call that must return `{"status": "ready"}`.
- Reranker: score one candidate ("Grass is green.") for "What color is grass?" through the configured protocol, and report `probe_score`.
- Probes run one at a time behind a run lock. A role reuses its observation if it was for the same binding and provider entry and either finished after this call started (it waited for a concurrent run) or is younger than 30 s.
- Observations live in process memory, with `checked_at`, `state: verified|unavailable`, provider-reported identity, or `error` + `error_detail`.
- Known issue (medium): each queued probe caller holds one of the 8 provider slots while it waits for the shared run, so 8 concurrent probe calls block all hybrid search, expansion and answers.

### 5.4 `system.sync({collections?, embed = true, force = false, dry_run = false})`

- `dry_run: true` returns `{plan}`: affected sources, chunk and vector work, whether full scope is required, cleanup candidates, and `replacement` (true when it will build a replacement generation). No writes, no provider calls.
- The plan holds `replacement`, `full_scope_required`, chunk and embedding work counts (`"all"` for a replacement) and `cleanup_candidates`.
- Otherwise it returns `{operation_path}` (`operations/search/sync-<hex>.md` (32 hex characters)) right away and queues work on the in-process worker. Progress is an ordinary document whose metadata holds `status, created_at, arguments {collections, embed, force}, plan`, then `started_at`, `finished_at`, `progress`, `error`, `error_detail` and `last_error` (a completed sync can still list documents whose refresh or embedding failed).
- Operation state machine: `queued -> running -> completed | failed | interrupted`. If the service stops or the worker dies mid-sync, the operation becomes `interrupted` ("submit sync again"). The exception is a sync that owns a replacement build: it stays `running` and the build resumes after restart. A later sync for the same settings takes over the build, and the earlier operation fails with "A later sync continues this build: <path>". A settings change supersedes it ("Synchronization settings were superseded"). If the `running` record update fails 5 times, the sync becomes `failed`.
- `force: true` requires `embed: true` when an embedding model is configured (`-32602` otherwise). A changed embedding space requires full scope and `embed: true`.
- Reserved documents: the index-state document `_system/index-state/xylem-index-state.md` and queued or running records in `operations/search` are system-managed and read-only to document methods. Finished records accept edits and deletes. Document methods cannot create operation records or mark them queued or running. `_system/` and `operations/` are excluded from ranked search by the default collection.

The generation and replacement-build algorithm (seeding vectors by content hash, activation barrier, blocking failures with 30 s -> 15 min retry, provider backoff 30 s doubling to 15 min, `failed_embeddings` and `failed_lexical` maps) is specified in [02 §5](02-search-and-retrieval.md#5-index-generations-and-the-background-worker).

Known gap: `serve --no-worker` still accepts `system.sync`, and the operation then stays `queued` forever.

## 6. Runtime settings and limits

### 6.1 Environment variables (server)

| Variable | Default | Effect |
|---|---|---|
| `DATABASE_URL` | required | libpq URL of the Xylem database |
| `XYLEM_HOST` / `XYLEM_PORT` | `127.0.0.1` / `8080` | Listener (`serve --host/--port` override) |
| `XYLEM_DATABASE_WAIT_SECONDS` | 300 | Startup wait for PostgreSQL |
| `XYLEM_DB_POOL_SIZE` | 16 | Max pooled connections |
| `XYLEM_PROVIDER_CONCURRENCY` | 8 | Max concurrent provider-bound calls |
| `XYLEM_LOG_LEVEL` | INFO | Log level |
| `XYLEM_ALLOWED_HOSTS` | `localhost,127.0.0.1,::1` | Host allowlist |
| `XYLEM_ALLOWED_ORIGINS` | `http://localhost:8080,http://127.0.0.1:8080` | Origin allowlist |
| `XYLEM_MCP_NAME` | `xylem.md` | MCP `serverInfo.name` |
| `XYLEM_MCP_GROUPS` | `document,query,system` | Groups exposed over MCP |
| `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS` | empty | Hosts that get no `alwaysLoad` marks |
| `XYLEM_PYTHON_DIST` | `/app/python-client` | Directory of client wheels served at `/python/` |
| `OPENAI_API_KEY`, `OPEN_ROUTER_API_KEY`, ... | | Provider secrets, referenced by name from config. `serve` also maps a mistyped `OPENAPI_API_KEY` to `OPENAI_API_KEY` |
| `TIKTOKEN_CACHE_DIR` | set in image | Pre-fetched tokenizer, so there is no download at runtime |

The three integer settings must be positive integers; any other value stops startup. `serve` loads `.env` from the working directory (python-dotenv).

### 6.2 Provider client constants

Timeouts (90 s request, 5 s connect), the single retry after 429/502/503/504, the `retryable` tagging and the endpoint paths are specified once in [02 §3](02-search-and-retrieval.md#3-model-provider-client). Worker embedding calls use a 30 s timeout with no client retry because the worker runs its own circuit breaker ([02 §5.3](02-search-and-retrieval.md#53-worker-lifecycle)). Never append `/v1` twice to a base URL, and never assume a `/rerank` endpoint exists.

- Caller text caps before any model call: 2,000 characters for a query, question or probe, 4,000 for an intent, 8,000 for answer context.

### 6.3 Other fixed limits (for reference)

List, glob and grep default to 100 results, max 1000. Search defaults to 20, max 200. Grep has a 30 s budget. The parse cache holds 4,000 documents / 64 MB. The ranking cache holds 256 rankings / 64 MiB. Worker poll interval is 30 s, embed batch 64, document read batch 50.

### 6.4 Worker supervision

The worker loop records failed polls in status `errors` and retries at the next interval. If the worker thread dies, the next `system.status`, document write, sync or `/health` restarts it, at most once per poll interval. Restarting marks a running sync `interrupted` unless it owns a replacement build. A live worker whose heartbeat is older than 600 s is `stalled`.

## 7. CLI

Console script `xylem` (entry `xylem.cli:main`):

- `xylem serve [--host H] [--port P] [--no-worker]` loads `.env`, configures logging, and runs Uvicorn with `create_app(workers=not --no-worker)`. Use `--no-worker` with a restored historical database so nothing re-indexes or calls providers.
- `xylem call <method> ['<json params>'] [--url URL]` posts one JSON-RPC request (`id: 1`; params default `{}`; default URL `XYLEM_URL` or `http://127.0.0.1:8080/rpc`, 180 s timeout) and pretty-prints the response. Exit 0 on result, 1 on JSON-RPC error, HTTP non-2xx, non-JSON body or connection failure (one-line message, body cut to 500 chars), 2 when the params are not JSON.

## 8. Packaging and deployment

### 8.1 Python package

`pyproject.toml`: name `xylem-md`, Python >= 3.12, hatchling backend, dependencies fastapi, uvicorn, psycopg[binary] + psycopg-pool, pydantic 2, httpx, markdown-it-py + mdit-py-plugins, jsonschema, python-dotenv, mcp >= 1.26, tiktoken, pglast 7, wcmatch 10. Optional `test` extras: pytest, pytest-asyncio, ruff. The `ripgrep` binary must be on `PATH`.

### 8.2 API image (two-stage Dockerfile)

1. Build stage, on a digest-pinned `python:3.12-slim`: install hatchling from a hash-locked `build-requirements.lock` (`--require-hashes`). Then build the server wheel and the client wheel with `--no-build-isolation`, so pip never fetches an unpinned backend.
2. Runtime stage, on the same pinned base: apt-install `ripgrep`; install runtime deps from hash-locked `requirements.lock`; install the server wheel `--no-deps`; copy the client wheel to `/app/python-client`; pre-download the `cl100k_base` tokenizer into `TIKTOKEN_CACHE_DIR`; run as non-root uid 10001; `EXPOSE 8080`; `ENTRYPOINT ["xylem"]`, `CMD ["serve"]`.

### 8.3 Local Compose deployment (reference)

Three services; every published port is bound to `127.0.0.1`:

- `postgres`: ParadeDB image (`paradedb/paradedb:0.25.6-pg18`, PostgreSQL 18 + pg_search + pgvector), digest-pinned. `POSTGRES_DB/USER=xylem`, password from `XYLEM_DB_PASSWORD` (a loopback-only default). Named volume for `/var/lib/postgresql`. `pg_isready` healthcheck. Host port 55432 for inspection and tests. All three services use `restart: unless-stopped`.
- `server`: built from `.`. Env: `DATABASE_URL`, provider keys (`OPENAI_API_KEY` falls back to a mistyped `OPENAPI_API_KEY`), `XYLEM_HOST=0.0.0.0`, `XYLEM_PORT=8080`, `XYLEM_MCP_NAME`, `XYLEM_ALLOWED_HOSTS=localhost,127.0.0.1,::1,server` (so the UI container can call it by service name). Healthcheck: Python `urllib` GET on `/health`. Depends on postgres being healthy. Port 8080.
- `web`: built from `./web`. Env: `XYLEM_RPC_URL=http://server:8080/rpc`, `XYLEM_INSTANCE_LABEL`, `UI_HOST=0.0.0.0`, `UI_PORT=8081`, `UI_ALLOWED_HOSTS`, `UI_PROXY_TIMEOUT_MS`. Node `fetch` healthcheck on `/health`. Depends on server being healthy. Port 8081.

`.env.example` holds `OPENAI_API_KEY=`, `OPEN_ROUTER_API_KEY=`, `XYLEM_DB_PASSWORD`, `XYLEM_MCP_NAME`, `XYLEM_UI_RPC_URL`, `XYLEM_UI_LABEL`, `XYLEM_UI_ALLOWED_HOSTS`. Never commit `.env`.

The owner drives this with a small manifest-based deploy tool. Plan runs `docker compose config --quiet`. Apply runs `docker compose up -d --build --wait` and installs the snapshot schedule. Destroy removes the schedule and runs `docker compose down`, keeping the volume and snapshots. Any equivalent (a Makefile, plain Compose) works. A separate release manifest builds and pushes `linux/amd64` images for the API (`.`) and the web UI (`./web`) to a registry, tagged with the package version.

### 8.4 Production deployment shape (the owner's vault)

The shared agent vault runs from a separate deployment repo that pins the published image digests. It runs on a small Kubernetes cluster:

- One pod with the PostgreSQL container and the API container, one replica, `Recreate` strategy. Every apply, a rollback included, restarts PostgreSQL too, so expect a short outage. That is why the API waits up to 300 s for the database.
- A reverse proxy or ingress gives it an internal HTTPS host name, which must be in `XYLEM_ALLOWED_HOSTS` and `XYLEM_ALLOWED_ORIGINS`.
- `XYLEM_MCP_NAME` is set to the vault's name, and `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS` is set to the host name the aggregating MCP gateway uses.
- Hourly dumps are taken by a deployment-side script. Known issue: that script has no retention.

### 8.5 Rolling back

- Redeploy the previous API and web image digests together. Releases change no database schema.
- Before rolling back past the release that added `search.lexical_confidence.min_ratio`, remove that field if an operator set it (read with `system.get_config`, resend without it).
- Rolling back to the oldest releases needs one SQL update that re-adds `search.candidate_limit` and removes `reranking_model.context_tokens` in the config document, bumping its version from `document_version_seq`. Run it right before the apply.
- If startup fails with "Stored system configuration is invalid", the error lists the unreadable fields: roll forward, or remove them.
- For damaged data, restore a pre-deploy snapshot.
- The test suite carries an upgrade harness: it seeds a store with each prior release, boots the current code on it, and asserts that startup plus two polls change nothing except the index state (no new generation, no re-embedding, no model calls). It then boots the earlier release on the result to prove rollback works.

## 9. Snapshots and restore

There is no revision table; these snapshots are Xylem's only history ([01 §11](01-data-model-and-storage.md#11-history-via-database-snapshots) explains how to inspect and recover from them).

- `scripts/snapshot.py` takes a consistent custom-format `pg_dump` by running it inside the Compose `postgres` service (`docker compose exec -T postgres pg_dump ... --format=custom`) and writes `xylem-<UTC timestamp>.dump` into a git-ignored `.backups/` directory (mode 0700) in the checkout, outside the database runtime directory. It exclusive-creates `*.partial` with mode 0600 and renames it on success.
- Retention: keep the newest 168 dumps (one week hourly). Override with `--keep N` or `XYLEM_SNAPSHOT_KEEP` (`0` keeps everything). It prunes only after a successful dump, touches only files named like its own dumps, and removes `.partial` files older than one day. `XYLEM_DOCKER` overrides the docker executable path.
- `scripts/install-snapshot-schedule.py` installs an hourly macOS launchd job (errors to `.backups/scheduler.err`); `--remove` uninstalls it. On other hosts, use cron or systemd timers. Known bugs: reinstalling without `XYLEM_SNAPSHOT_KEEP` drops a recorded value, and an invalid value is written unchecked and stops every backup.
- Back up at least the `documents` table and `document_version_seq` (configuration and operation records are documents). Chunk and vector tables are rebuildable but speed recovery.
- Restore into a **new** database created from `template0`: ParadeDB's default template already contains extension schemas that conflict with a full restore. Use `pg_restore --exit-on-error`. Inspect it with `xylem serve --no-worker` on another port with `DATABASE_URL` pointing at it. Copy selected Markdown back to the live store with guarded document writes. Never reset the live version sequence. Restart any API process whose database was restored underneath it.

## 10. Verification practice

- Server tests: `pip install -e '.[test]'` (Python 3.12+) plus ripgrep. Point `XYLEM_TEST_DATABASE_URL` at a PostgreSQL with both extensions (tests create and drop their own temporary databases). Run `pytest`. Markers: `integration` (needs PostgreSQL), `live` (sends bounded hosted-model requests), `upgrade` (boots an earlier release; needs git). Unit tests use fake model responses. Tests import the checkout's `src` and stop if another installed copy would shadow it.
- `scripts/live-smoke.py`: opt-in end-to-end check with real provider keys on synthetic notes in an isolated, auto-dropped database. It covers embeddings, expansion, reranking, citations and model identity.
- `scripts/bench/*`: one-at-a-time perf scripts that print JSON (poll cost, grep over live-size docs, link parse of 5,000 links, rehearsal of upgrade and rollback on a restored snapshot).
- Release gate examples from the docs: the full suite passes against PostgreSQL 18 + pg_search 0.25.6 + pgvector 0.8.4; ruff and format checks; an official MCP client initializes, lists 23 tools and reads `system_README`; README via JSON-RPC, MCP, `/readme` and the UI proxy match; a snapshot restores into a `template0` database with workers disabled; a container replacement keeps source bytes and versions.

## 11. Known issues at v0.3.8 (service-level)

Severity per the repo's own list (M = medium, L = low). None is known to lose data.

- M: Queued model probes can occupy every provider slot (see 5.3).
- M: The MCP SDK logs a long root-logger warning that includes snippets of submitted text when `tools/call` arguments arrive as a string, which bypasses Xylem's logging policy. Fix: a redacting root-logger filter.
- L: pg_search logs about 6,500 "Aggregate Scan not used" planner warnings a day. Fix: `paradedb.planner_warnings = off` on Xylem connections.
- L: `/health` can hang while PostgreSQL is stalled (only connection borrowing is bounded).
- L: A non-ASCII credential raises `UnicodeEncodeError` (-32603) instead of a credential error.
- L: The startup database wait does not fail fast on authentication errors or a missing database.
- L: `serve --no-worker` accepts `system.sync`, which then stays queued forever.
- L: `XYLEM_MCP_GROUPS` entries are not trimmed.
- L: Kubernetes HTTP probes would get 403 (pod IP as Host).
- L: Some responses are not byte-bounded (move/delete `affected` lists, `view=links`, oversized abstracts).
- L: The MCP write guard rejects trimming the visible end of a one-line document (use JSON-RPC or `allow_truncation: true`).
- Deferred by design: approximate (HNSW) vector index, config caching, multi-replica coordination, auth and tenancy.

## 12. Minimal reproduction plan (fresh workstation, managed services)

Goal: an equivalent vault server reachable by agents over MCP, with the same tool names and semantics.

1. **Database.**
   - Best fit: self-hosted PostgreSQL 16 to 18 with `pgvector` and a BM25 extension (ParadeDB `pg_search`), for example the ParadeDB container.
   - On a managed PostgreSQL that offers `pgvector` but not `pg_search` (for example Cloud SQL or AlloyDB), the reference refuses to silently fall back to native ranking. You must either run ParadeDB yourself, or deliberately implement the lexical channel with PostgreSQL full-text search (`tsvector` + `ts_rank_cd`) and document the scoring change, because BM25 thresholds such as `lexical_confidence` would no longer mean the same thing.
   - Vectors: exact cosine (`<=>`) needs no index at small scale (around 3k chunks cost 13 to 23 ms per probe).
2. **Embeddings and generation.**
   - Any OpenAI-compatible endpoint: OpenAI, Azure OpenAI, OpenRouter, a local vLLM or Ollama gateway, or Vertex AI through an OpenAI-compatible proxy.
   - Configure `providers` with the base URL and the env var name. Set `models.embedding.dimensions` to the model's real output size.
   - Generation roles need Chat Completions with `json_schema`, `json_object` or prompted JSON.
   - The reranker can be any chat model (`openai-completions` protocol), or OpenRouter's Decisions API (`openrouter-decisions`), or `null` to disable it, in which case hybrid queries that require reranking report unavailable.
3. **Server skeleton.** Build it in this order:
   1. A FastAPI app with `/rpc` and the dispatcher (named params, batch limit 32, error codes above).
   2. The host/origin middleware.
   3. The MCP Streamable HTTP endpoint built from the same method registry (underscore tool names, untitled schemas, MCP-only defaults, one text block per result, `isError`).
   4. `/readme` and `/health`.
   5. The config document with versioned `configure`.
   6. `system.status` and `system.sync` over the in-process worker.
4. **Agents.**
   - Register `http://127.0.0.1:8080/mcp` (or your HTTPS host) in each harness, for example `{"mcpServers": {"<vault>": {"url": ".../mcp"}}}`.
   - Create the root `readme.md` with `document.write` (`if_version: null`) holding your agent master instructions. Have harnesses inject `GET /readme` or `system_README` at session start.
5. **Access.** Keep loopback binding, or front it with an authenticating proxy or VPN, and add that proxy's host name to `XYLEM_ALLOWED_HOSTS` and `XYLEM_ALLOWED_ORIGINS`.
6. **Backups.** Run an hourly `pg_dump -Fc` with retention, and test a restore into a `template0` database.
