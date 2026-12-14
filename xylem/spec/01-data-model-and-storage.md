# Xylem data model, storage and document API

Xylem is a Markdown store for agents. It keeps every document as one row in a single PostgreSQL table, derives links and body measurements from the Markdown, and exposes file-like `document.*` methods (stat, list, glob, read, grep, write, edit, multi_edit, append, copy, move, delete, apply_patch) with optimistic concurrency through numeric versions. This file covers the data model, the schema, link management, reserved paths and the full document API. Search indexing, collections and query methods are in [02-search-and-retrieval.md](02-search-and-retrieval.md); transport, MCP mapping, system/configuration methods and operations are in [03-service-mcp-and-operations.md](03-service-mcp-and-operations.md); the web editor and Python client are in [04-web-editor-and-clients.md](04-web-editor-and-clients.md).

Source of truth for this spec: Xylem at release v0.3.8 (`src/xylem/{database,documents,document_models,markdown,metadata,patches,chunking,reserved,temporal}.py`, `docs/spec/database-*.md`, `docs/spec/document-api.md`, `docs/links.md`).

## 1. Design principles

- **One database per vault.** A service instance points at one PostgreSQL database. Requests carry no tenant or vault selector. For a second vault, run a second database and a second endpoint. Auth, roles and permissions are out of scope (put the service behind your own network or gateway auth).
- **The current row is the document.** There is no revision table, no job table, no account, upload, blob, skill or audit table. History comes from scheduled database snapshots (section 11).
- **Markdown owns relationships.** Clients write references in the body. The server parses them and maintains a `links` array. Clients can never set `links` directly.
- **Metadata is first-class, not frontmatter.** Each document has a JSON object `metadata` kept outside the body. Line numbers and patches address only the Markdown. Xylem never interprets application keys (except the reserved operation-record `status`, section 8).
- **Conventions, not types.** Skills, journals, jobs and topics are ordinary documents distinguished by directory and metadata. The backend has no special constructors for them. A "job" is e.g. a document in `jobs/research` with `metadata.status = "queued"`; the store enforces no lifecycle.
- **Derived data is rebuildable.** Links arrays, parse caches, chunks and vectors can all be recomputed from bodies.

## 2. What a document is

| Field | Type | Who sets it | Meaning |
|---|---|---|---|
| `path` | string (virtual, not stored) | derived | `directory + "/" + slug + ".md"`, or `slug + ".md"` at root |
| `slug` | text, primary key | from path basename | Globally unique name across all directories |
| `directory` | text, `''` = root | from path parent | Logical slash-separated directory |
| `body` | text | client | Markdown source, stored byte-exact (line endings preserved) |
| `abstract` | text, nullable | client | Optional short overview; `NULL` on creation unless given |
| `metadata` | JSON object | client | Application data; `{}` on creation unless given |
| `links` | text[] | server | Sorted, unique, resolved, non-self target slugs |
| `length` | bigint | server | UTF-8 byte count of the whole body |
| `line_count` | integer | server | Source line count (rules below) |
| `created_at` | timestamptz | server | Set once on insert |
| `updated_at` | timestamptz | server | Set when authored content changes |
| `version` | bigint > 0 | server | Optimistic-lock token from a store-wide sequence |

A **document summary** (returned by stat, list, glob, read, and write results with `detail: "summary"`) is: `path, slug, directory, abstract, length, line_count, metadata, created_at, updated_at, version`. Timestamps are ISO 8601 strings. Body and outline views of `read` deliberately omit `links`; the links view includes it.

A **write receipt** (`detail: "brief"`) is `{path, version, length, line_count}`: just what the next guarded edit needs.

### Naming rules

- **Slug**: regex `^[a-z0-9][a-z0-9._-]*$` (lowercase letters, digits, dot, underscore, hyphen; starts with a letter or digit). Enforced by a `CHECK` constraint and by path validation.
- **Path suffix**: every document path ends in `.md`. The `.md` is not stored; clients never pass an extension field.
- **Slug uniqueness across directories**: `skills/a/debugging.md` and `notes/debugging.md` cannot both exist. A write that would create a duplicate slug fails with `-32002` "Document slug already exists in another directory". Why: bare wiki links `[[debugging]]` resolve by slug alone, so slugs must be unique for links to survive directory moves.
- **No file/directory overlap**: a document path cannot also be a parent directory of another document (`a.md` vs `a.md/x.md` style collisions) — `-32002`.
- **Path normalization**: backslashes become `/`; empty and `.` segments are dropped; `..` pops a segment; a `..` that would leave the root fails `-32602` "Path leaves the store"; NUL characters fail `-32602` "Path contains a null character". A document path whose last segment is not a valid slug plus `.md` fails `-32602` "Document path must end with a valid lowercase slug and .md". A leading `/` means the store root, never the server filesystem.
- **New directory names must be link-safe**: a directory component cannot start/end with whitespace, cannot contain `[ ] | # ^`, and cannot contain Unicode control, format (e.g. U+202E), line-separator or paragraph-separator characters. Checked only for paths a write *introduces* (write, append, copy, move, apply_patch); legacy rows in such directories stay readable and editable. Error `-32602` "Directory name cannot be written safely in links" with `{path, component}`.
- **`.md` shorthand**: an existing document may be addressed without `.md`, but only the exact same-directory path with `.md` appended matches (no basename search). A miss returns `-32001` with `expected_path`. New paths and patch paths must include `.md`. `stat` prefers an exact directory over the shorthand.

### Body measurements

- `length` = UTF-8 byte count of the body (not characters, not tokens).
- `line_count`: empty body = 0; LF, CRLF and lone CR each end one line (CRLF counts once); a final non-empty segment without a terminator counts as one line; a trailing terminator does not add an empty line. Implementation: count matches of `[^\r\n]*(?:\r\n|\r|\n)|[^\r\n]+$`.

| Body | length | line_count |
|---|---:|---:|
| `""` | 0 | 0 |
| `"a"` | 1 | 1 |
| `"a\n"` | 2 | 1 |
| `"a\n\n"` | 3 | 2 |
| `"a\r\nb"` | 4 | 2 |
| `"a\rb"` | 3 | 2 |
| `"é\n"` | 3 | 1 |

Never normalize line endings to compute these. Recompute both in the same transaction as any body change; a field-only edit leaves them alone. Reject client-supplied counts.

### Metadata

- Must be a JSON object (`CHECK jsonb_typeof(metadata) = 'object'`). Nested values and JSON `null` inside are fine; the column is never null.
- Create: omitted → `{}`. Update: omitted → unchanged. Supplied → **replaces the whole object** (no deep merge). `{}` clears it. Clients read, modify, and resubmit the full object under the version guard.
- Metadata never creates graph edges. To link a tag or result, write a Markdown link in the body.
- Metadata is not embedded or indexed as passage text. Ranked search hits can carry a projection of selected dotted fields (`metadata_fields`, e.g. `status` or `source.repo`); the projection copies only fields that exist, preserving nesting. Field paths must be non-empty dotted segments and unique.

## 3. Database schema

PostgreSQL 18 with the `vector` (pgvector) and `pg_search` (ParadeDB BM25) extensions. Schema creation is idempotent and runs at startup under the shared write advisory lock:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_search;
CREATE SEQUENCE IF NOT EXISTS document_version_seq AS bigint MINVALUE 1;
CREATE TABLE IF NOT EXISTS documents (
  slug text PRIMARY KEY CHECK (slug ~ '^[a-z0-9][a-z0-9._-]*$'),
  directory text NOT NULL DEFAULT '',
  abstract text,
  body text NOT NULL DEFAULT '',
  length bigint NOT NULL DEFAULT 0 CHECK (length >= 0),
  line_count integer NOT NULL DEFAULT 0 CHECK (line_count >= 0),
  links text[] NOT NULL DEFAULT '{}',
  metadata jsonb NOT NULL DEFAULT '{}' CHECK (jsonb_typeof(metadata) = 'object'),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  version bigint NOT NULL DEFAULT nextval('document_version_seq') CHECK (version > 0));
```

Indexes:

- primary key on `slug`;
- B-tree `(directory text_pattern_ops, slug)` for directory equality and prefix (`LIKE 'dir/%'`) scans and sorted listings;
- GIN on `links` for containment/overlap/backlink queries (`links @> ARRAY['x']`);
- GIN on `metadata` for JSONB containment (`metadata @> '{"status":"queued"}'`).

Add expression indexes only when real queries need them.

Derived search storage lives in the same database: per-generation chunk tables `search_gen_<hex>` (with a BM25 index and an optional `vector(N)` column) exposed through a `search_chunks` view. Chunks are keyed by `document_slug` and record the `document_version` they were cut from, so they can always be rebuilt from this table. The chunk columns, the chunker, index generations, fingerprints and the index worker are specified in [02 §4–5](02-search-and-retrieval.md#4-chunking).

### Connection handling

- A psycopg connection pool (min 1, default max 16 via `XYLEM_DB_POOL_SIZE`, rows returned as dicts), with a liveness check on checkout so a backend killed by a PostgreSQL restart is replaced rather than failing the next request.
- Server-side prepared statements are disabled (`prepare_threshold = None`). Why: pg_search 0.25.x fails generic cached plans for BM25 scans.
- Startup waits for PostgreSQL to answer `SELECT 1` over a direct connection (5 s connect timeout), retrying every second, up to `XYLEM_DATABASE_WAIT_SECONDS` (default 300), logging only the exception class and SQLSTATE every 10 s, then opens the pool. On timeout it fails with a dedicated "database unavailable" error. Why: a deployment that restarts PostgreSQL and the API together must not exit while the database recovers.
- Both env settings must be positive integers; blank means default.

## 4. Versions and concurrency

- Every new or changed row gets `nextval('document_version_seq')`. One store-wide sequence means a deleted-and-recreated path never reuses a version, so a stale client cannot match a reset counter. Gaps are meaningless; a version is neither a commit-order watermark nor a historical revision.
- A row gets a new version (and `updated_at = clock_timestamp()`; inserts also take `created_at = clock_timestamp()` unless a preserved creation time is carried over) only when its **authored content** changes: slug, directory, body, abstract or metadata (metadata compared as canonical sorted JSON). A row whose `links` projection alone changed keeps its version and `updated_at`. A true no-op may keep the existing version.
- Moves and copies always get a fresh version for the destination ("forced"), even with identical content.
- **Write lock**: every writer takes `pg_advisory_xact_lock(<constant>)` at transaction start. This serializes all document writes, so rows need no `SELECT ... FOR UPDATE`. Preconditions are checked after the lock, inside the same transaction that applies the change.
- **`if_version` semantics** (required on every mutation):
  - positive integer → the existing row's version must equal it, else `-32002` "Document changed since it was read" with `{path, expected_version, current_version}`;
  - `null` → create-only; target must be absent, else `-32002` "Creation target already exists" with `current_version`;
  - `write` and `append` also accept integer `0` and string `"null"` as create-only aliases. Boolean `false` or float `0.0` are invalid (strict validation).
  - Clients never set `version` directly.
- A failed transaction leaves versions unchanged (it may burn sequence values).
- `created_at` is set once. Copy-to-new and creation get a fresh creation time; a move preserves the original; copy over an existing destination preserves the destination's creation time.
- JSON-RPC ids are not idempotency keys. After an uncertain result, read current state before retrying.
- A workflow can use the version guard to **claim a work item**: read it, write new `metadata.status` with the read version; only one claimant can succeed.

## 5. Write pipeline (all mutating methods)

Every mutation runs this sequence in one transaction:

1. Validate parameters (strict Pydantic models, unknown fields rejected, `-32602` listing each failing `field`, `type`, `message`, `input_type`; never echo values).
2. Take the advisory write lock.
3. Load a **skeleton** of all rows (`slug, directory, version, links, metadata->>'status'`, no bodies). Resolve `.md` shorthands against it.
4. Load full rows (with bodies) only for the paths the request names (patch sources/destinations, copy/move endpoints, or `path`).
5. Apply the change to an in-memory tentative tree (section 6 per method).
6. Validate: new paths are link-safe; reserved-path rules (section 8); reserved slugs exist only at their own paths; the active config document is not moved/deleted; if the config document's content changed, validate it with the configuration validator; slugs unique; no path is also a parent directory.
7. If the operation moved documents, rewrite managed references (section 7.5).
8. **Relink**: parse every changed body (via the parse cache when the version matches) and recompute its `links`. If the set of paths changed (create, delete, move, copy), re-resolve *every* document from cached parses. A body this write sets that cannot be mapped to source positions fails the write (`-32603` "Cannot map Markdown parser positions to source", data `{path}`); a stored body that cannot be mapped keeps its stored links and is logged.
9. **Persist**: delete departed slugs first, then insert/update rows whose authored content changed (fresh version, measurements, `updated_at`), then batch-update `links` alone for rows whose only change is the projection.
10. Commit; store new parses in the parse cache keyed by `(slug, version)`.
11. Notify the index worker with the changed paths (including deleted ones), excluding system paths (`_system/...`, `operations/...`). Link-only updates do not notify (chunks do not depend on links).

**Mutation results** carry `affected`: `{path, version}` for every *other* document whose content the call rewrote (only managed move rewrites produce these), sorted by path, excluding paths the call named and link-only changes. Clients must re-read an affected document before editing it.

**`detail`**: `"summary"` (default over JSON-RPC) returns full summaries; `"brief"` (default over MCP) returns receipts. Accepted by write, edit, multi_edit, append, copy, move, apply_patch. Delete returns no document.

### Parse cache

An in-process LRU of parsed Markdown keyed by slug, valid only for the version it was parsed from (default max 4000 entries and 64 MiB of source). Because versions come from one sequence, `(slug, version)` names exactly one body. Cached parses are shared and never mutated. It is warmed by startup link reconciliation and by writes; misses load bodies in one batched query.

### Startup link reconciliation

On startup (best effort, never fatal) Xylem takes the write lock, re-parses every stored body, and rewrites any `links` array that differs from what the body resolves to — without changing versions or notifying the indexer. Why: rows restored from a snapshot or written outside the API (e.g. via SQL) get a correct projection, and move rewrites rely on `links` to select candidate documents.

## 6. Document API

All methods are exposed as JSON-RPC `document.<action>` on `POST /rpc` and as MCP tools `document_<action>` (see [03 §3–4](03-service-mcp-and-operations.md#3-json-rpc-transport) for envelope, batching and MCP details, including the MCP-only defaults below). Paths are store-relative virtual paths.

Common paging:

- `page_bytes`: positive byte budget for the *whole* result measured as compact UTF-8 JSON (no spaces, no `\u` escapes for non-ASCII). `null` = no budget. MCP-only defaults: 60,000 for `read`; 32,000 for `list`, `glob`, `grep`. JSON-RPC has no default.
- `limit`: default 100, max 1000 for list/glob/grep. `offset` default 0. Results return `next_offset` (null on the last page) and `has_more` (true iff `next_offset` is set). A non-empty page always holds at least one entry even if it alone exceeds the budget.
- Configured defaults: the configuration document's (`document` key, [03 §5.2](03-service-mcp-and-operations.md#52-configuration-storage-and-methods)) `document.read`, `document.list` and `document.grep` sections supply default arguments (initial: `read.view = body`, `list.recursive = false`, `grep.case_sensitive = true, before = 0, after = 0`). Explicit arguments win.

### 6.1 `document.stat`

Input: `path`. Output `{exists, type: "file"|"directory"|null, document?}`. Root always exists as a directory. A directory exists when any document lives at or below it. Missing returns `exists: false`, not an error. If no directory matches and the path lacks `.md`, try the `.md` shorthand.

### 6.2 `document.list`

Input: `path` (alias `directory`; both → `-32602`), `recursive` (false), `limit`, `offset`, `metadata_contains` (JSONB containment), `links_all` (array containment), `detail` (`summary`|`path`), `page_bytes`.

- Listing a file path fails `-32602` "List path must select a directory".
- Non-recursive: direct files plus child directory entries `{path, type: "directory"}`. With filters, a child directory appears only if it contains a matching descendant.
- Recursive: matching file entries only.
- File entries are `{path, type: "file", document: summary}`, or `{path, type: "file", version}` with `detail: "path"`.
- Sorted by path. Includes documents excluded from ranked search.
- Directory scoping uses whole-segment matching: `directory = $p OR directory LIKE '$p/%'` with LIKE metacharacters escaped.
- `metadata_contains` containing NaN/Infinity matches nothing.

### 6.3 `document.glob`

Input: required `pattern`, `path` (default root), `limit`, `offset`, `detail`, `page_bytes`. Output `{matches, next_offset, has_more}` — summaries, or `{path, version}` with `detail: "path"`. Patterns match paths relative to `path`: `*` within a segment, `?` one non-slash char, `**` zero or more segments (`**/` may match zero parent directories).

### 6.4 `document.read`

Input: required `path`; `view` = `body` (default) | `outline` | `links`; `start_line`, `end_line` (1-based inclusive); optional non-null `if_version` (mismatch → `-32002`); `page_bytes`.

Output: the document summary plus view-specific fields, plus `truncated`, `next_start_line`, and `warning` when truncated. `length` and `line_count` always describe the complete body, even on partial reads. `metadata` is always present (it is "frontmatter-equivalent context").

- **Range rules**: an empty body has no lines; supplying a range on it fails `-32602`. Ranges outside `1 <= start <= end <= line_count` fail `-32602`.
- **Body view**: returns `body` (exact source text of the selected lines, original line endings), `start_line`, `end_line`. Empty body → `body: ""`, null endpoints.
  - With a budget, whole source lines are added while the result fits. If it stops before `end_line`: `truncated: true`, `next_start_line` = first omitted line, and a warning of the form "Partial body: lines {start}-{end} of {line_count}. Do not pass this body to document.write. Read the rest with start_line={next}, or change the document with document.edit, multi_edit, append or apply_patch."
  - If the first line alone exceeds the budget, it is cut at a character boundary, `line_cut: true`, `next_start_line` = following line (or null if it ends the selection), and the warning names the cut line and tells the caller to read it with `page_bytes: null`.
  - The budget calculation reserves room for the worst-case envelope and warning so the result never exceeds `page_bytes`.
- **Outline view**: `outline: [{level, text, start_line, end_line}]`. Headings are ATX and Setext from a CommonMark parse; headings in fenced code are ignored; duplicates are kept separately. A heading's `end_line` is the line before the next heading of the same or higher level (or the last line). Heading text concatenates text, code spans, wiki-link labels and image alt text.
- **Links view**: `links` (stored resolved slugs) plus `occurrences: [{original, target, label, embed, subpath, start_line, end_line, start_offset, end_offset, kind, resolved_slug, file_status, subpath_status}]`. `kind` is `wiki` or `markdown` (image links are captured too); offsets are UTF-8 bytes, end exclusive. `file_status`: `resolved` | `unresolved` | `invalid_path`. `subpath_status`: null (no subpath or target unparseable) | `resolved` | `missing` | `duplicate` (block IDs only). Reads run in a `REPEATABLE READ, READ ONLY` snapshot because they touch several rows.
- Outline and links views accept line selectors and return the items that *start* on selected lines. Budgeted pages end between source lines (all items of a line go together), so the next page never repeats an item; truncation fields mean the same as in body view.
- Unmappable body → outline/links views fail `-32603` with `{path}`.

### 6.5 `document.grep`

Input: required `pattern`; `path` (alias `directory`; a directory, the root, or a single document path), `glob` (relative path filter), `literal` (false), `case_sensitive` (true), `multiline` (false), `before`/`after` context lines (0, max 100), `output` = `content` | `files` | `count`, `limit`, `offset`, `page_bytes`.

Implementation contract:

- Uses **ripgrep** (Rust regex syntax), never BM25 or vectors. Searches current source, including search-excluded documents.
- Pattern is validated first by running rg on empty input, so a bad pattern fails even when no document is in scope: `-32602` "Invalid Rust regex" with rg's stderr in `details`.
- Bodies are written in batches (≤512 docs or ~8 MiB) to a temp directory with line endings normalized to LF (CRLF and CR → LF), and rg runs with `--no-config --json --text --encoding none --threads 1` (plus `--fixed-strings`, `--ignore-case`/`--case-sensitive`, `--multiline`). Byte offsets from rg are mapped back to the stored body, so `^`/`$` match at every CR, LF or CRLF, `\n` in multiline patterns matches any line end, and a literal `\r` pattern no longer matches. A leading BOM is counted in offsets; a byte-mode match landing inside a character widens to the whole character.
- Content match: `{path, version, start_line, end_line, start_offset, end_offset, text, context, context_start_line, context_end_line}`; text and context come from the stored body with original line endings. Files output: one summary per matching document. Count output: `{path, version, count}` of non-overlapping matches.
- Sorted by path then position; `limit` counts returned entries. The scope is read in one `REPEATABLE READ, READ ONLY` snapshot; bodies load one batch at a time; `offset` entries are counted but not built. Over MCP the stated tool description tells agents that LF, CRLF and CR each reach the pattern as LF.
- If one content match exceeds the budget: shrink context to the match lines, then cut text and context at a character boundary and set `text_truncated: true` (line/offset fields still describe the whole match).
- Errors: rg missing → `-32004` "Text search backend unavailable" `{backend: "ripgrep"}`; other rg failure → `-32603` "ripgrep failed" with `returncode`; over 30 s → `-32603` "ripgrep timed out" with `timeout_seconds`. Closing the result stream early kills rg.

### 6.6 `document.write`

Input: required `path`, `content`, `if_version`; optional `abstract`, `metadata`, `allow_truncation`, `detail`. `content` replaces the whole body. Create defaults: `abstract = null`, `metadata = {}`. Update: omitted fields preserved. A write never moves a document. Returns `{document, affected}`.

**Truncation guard** (`allow_truncation`, default true over JSON-RPC, false over MCP): on update, reject content that only a truncated read could produce:

- exactly the first k of n stored source lines (1 ≤ k < n) → `-32602` "New content is only the first k of n lines of the stored body", data `{path, kept_lines, stored_lines, hint}`;
- a strict prefix of line 1 that loses some of its text or the lines after it (what a `line_cut` read returns) → `-32602` "New content is only part of line 1 of the n-line stored body", data `{path, kept_lines: 0, stored_lines, cut_line: 1, hint}`.

Other prefixes (trimmed last line, dropped final newline of a one-line body) are ordinary edits. Creation is never guarded. Why: agents that read with a byte budget and write the body back would silently truncate documents; the web UI and the Python client check their own reads, so JSON-RPC allows it.

### 6.7 `document.edit`

Input: `path`, `if_version` (positive), optional `old_string` + `new_string` (both or neither; old non-empty), `replace_all` (false), `set: {abstract?, metadata?}`, `detail`. Must have a text replacement or at least one field in `set`.

- Without `replace_all`: exactly one occurrence must exist. With it: at least one; all non-overlapping occurrences are replaced. Otherwise `-32003` "Exact text is absent or ambiguous" with `match_count`, nothing changes.
- Text and field changes commit together. Metadata in `set` replaces the whole object.

### 6.8 `document.multi_edit`

Input: `path`, `if_version`, non-empty `edits: [{old_string, new_string, replace_all?}]`, optional `set`, `detail`. Edits apply in order to the evolving body with the same exact-match rules. Any failure rolls back everything, including `set`.

### 6.9 `document.append`

Input: `path`, `content`, `if_version` (null/`0`/`"null"` = create), `detail`. Appends bytes exactly; no newline is inserted. Preserves abstract and metadata. With a create-only condition on an absent path it creates the document with defaults (`abstract = null`, `metadata = {}`); a positive version on an absent path fails `-32001`.

### 6.10 `document.copy`

Input: `source`, `destination`, `if_version` (source, required positive), `destination_if_version` (default null = destination must be absent; positive = overwrite only if it matches). Copies body, abstract, metadata byte-for-byte; fresh version; new creation time unless overwriting (then the destination's creation time is kept). Relative Markdown links are *not* rewritten, so they resolve from the new directory and can change targets. Same source and destination → `-32602`.

### 6.11 `document.move`

Input: `source`, `destination` (must be absent), `if_version`. Preserves creation time; fresh version; rewrites references (section 7.5). All-or-nothing. Moving the active config document is rejected. A directory move is expressed as a set of file moves in one `apply_patch`.

### 6.12 `document.delete`

Input: `path`, non-null `if_version`. Removes the row. References elsewhere stay in source text but become unresolved and drop out of `links` arrays (without new versions). Returns `{path, deleted: true, affected}`. Missing → `-32001`. Deleting the active config document is rejected.

### 6.13 `document.apply_patch`

Input: `patch` (text), `if_version` (map path → positive version or null), `format` = `codex` (default) | `unified`, `strip` (non-negative, unified only, default 0), `detail`. Output `{created, updated, moved: [{old_path, document}], deleted: [paths], affected}`.

**Preconditions**: the `if_version` keys (normalized) must cover exactly every source and destination path in the patch, else `-32602` with `missing`/`extra` lists; duplicates after normalization → `-32602`. Existing sources need a positive version; new destinations need null. Conditions refer to the tree before the patch.

**Codex format**: `*** Begin Patch` … `*** End Patch`; sections `*** Add File: p` (every line `+`), `*** Delete File: p`, `*** Update File: p` optionally followed by `*** Move to: q`, hunks introduced by `@@` or `@@ <anchor>`, hunk lines ` `/`+`/`-` (an empty line counts as context ` `), and `*** End of File` to pin the hunk to the end. A move with no hunks is allowed.

**Unified format**: optional `diff --git` and `index` lines (an index mode other than `100644` is rejected); `--- a` / `+++ b` headers, `/dev/null` for missing endpoints; old≠new path = managed move; `@@ -s,c +s,c @@` hunks whose line counts must match exactly; `\ No newline at end of file` honored. Quoted paths, binary patches, file modes and symlinks are rejected.

**Matching rules** (stricter than many harnesses): exact context, no fuzzy whitespace. Each hunk must match exactly once after the cursor (`-32003` "Patch context absent or ambiguous" with `path`, `hunk`, `match_count`). Codex `@@ anchor` must match exactly one line after the cursor (else `-32003` "Patch anchor absent or ambiguous"); if that anchor line is a Markdown heading, the hunk must fit inside that heading's section (ends before the next same-or-higher-level heading; fenced-code headings don't count). Unified hunks use their stated old line plus the running delta. Patch text splits lines only at CRLF/CR/LF. New lines use the file's existing line-ending style; existing line endings outside edits are preserved; a Codex hunk replacing a final unterminated line keeps it unterminated. A unified delete hunk must remove the whole body (`-32003` "Delete patch does not remove the complete document"); a Codex `*** Delete File` carries no body and is checked only by its version. Duplicate sources or destinations, or a destination that is also another operation's source → `-32003`. Patch syntax errors (missing Begin/End markers, an Add File line not starting with `+`, an unsupported section, missing unified headers, a `strip` that removes the whole path, a patch with no file operations) are also `-32003`, raised before the write lock is taken.

**Transaction**: parse all operations → verify versions/absence → apply edits to a tentative tree → apply managed rename effects → recompute measurements and links → commit all or nothing. New files get default metadata; patch text never changes metadata. A JSON-RPC batch of edits is *not* atomic; `apply_patch` is the multi-file atomic primitive. Example: one patch can edit `notes/start.md` to add `[[details]]` and add `notes/details.md`; the new link resolves before commit.

## 7. Managed links

### 7.1 Supported syntax

| Syntax | Meaning |
|---|---|
| `[[slug]]`, `[[slug.md]]` | Global slug lookup |
| `[[dir/slug]]` | Explicit path from the store root |
| `[[slug#Heading]]`, `[[slug#^block-id]]` | Heading or block subpath |
| `[[slug\|Label]]` | Display label (an escaped `\|` inside tables is allowed) |
| `![[slug]]` | Embed (same graph relation) |
| `[label](rel/path.md)` | Path relative to the source directory |
| `[label](/abs/path.md)` | Path from the store root |
| `[[#Heading]]`, `[x](#Heading)` | Location in the current document |
| `[label][ref]` + `[ref]: path.md` | Reference-style links resolve through their definitions |

External URLs (any scheme, host or query) and non-`.md` destinations do not enter the graph. URL escapes in Markdown paths are decoded. Explicit paths must match the document's actual directory and slug exactly; there is no basename guessing, no alias registry, no fuzzy matching.

### 7.2 Parsing

- Use a real CommonMark parser (the reference uses markdown-it-py with `store_labels`) plus a custom inline `wiki_link` rule placed before `link`. Never extract links with a global regex. Link-like text in fenced code, inline code, escaped literals and HTML comments is ignored.
- The body is first normalized (CR/CRLF → LF) with a position map back to the original, so every occurrence records exact source line numbers (1-based) and UTF-8 byte ranges (0-based, end exclusive) in the stored body, plus the internal character span of the target text for rewriting.
- Markdown destinations are taken from the parser's own scan, not a second text search. A reference link keeps its definition's destination; a move rewrites the definition, never text after the label. If one destination appears in multiple definitions ambiguously, its rewrite span is unknown and a move that needs it fails `-32003`.
- Tabs partly consumed by list/quote indentation expand to spaces the source lacks; those virtual spaces map back onto the tab, so Obsidian-style tab-indented lists keep exact positions. If any parser position still cannot be mapped, raise a source-mapping error (write → `-32603`, move → `-32003`).
- Block IDs: `^id` (`[A-Za-z0-9-]+`) at the end of a text line outside code. Duplicate IDs in one document make the block subpath `duplicate`.
- Headings for subpath resolution match by exact parsed heading text; duplicates select the first.

### 7.3 Resolution and projection

- Bare wiki names (no `/`) resolve by slug (`.md` suffix optional). Wiki names with folders and Markdown paths resolve to an exact path; the slug at that path must exist *at that path*.
- `links` = sorted set of resolved target slugs excluding self. Embeds count. A missing heading/block does not remove a valid file edge; it is reported via `subpath_status`.
- Unresolved targets stay in the body and appear in the links view; they are visible state, not an instruction to create content.
- A body change re-resolves that document. A create, delete or move re-resolves every document (from cached parses), because a forward reference can become resolved or a resolved one can break.
- Link-only changes update `links` in place: no new version, no `updated_at`, not listed in `affected`, no index notification. So "unchanged version" does not imply "unchanged links".

### 7.4 Backlinks and graph queries

Backlinks are `SELECT ... WHERE links @> ARRAY[$slug]` (GIN). Clients use `document.list` with `links_all`, or `query.sql`. For labels and positions, read the source's links view. Plain-text mentions are never edges.

### 7.5 Move and rename rewriting

1. Resolve references against the **old** addresses.
2. Candidate documents are only: the moved documents, documents the same patch edits, and documents whose stored `links` name a moved slug (that is why startup reconciliation keeps `links` accurate). Bodies of the index state and of queued/running operation records are never rewritten; their references simply become unresolved.
3. For each occurrence that resolved to a moved document (or, inside a moved document, relative links whose meaning changes):
   - bare wiki link → new slug (keep `.md` if originally present) — so a directory-only move leaves bare links untouched;
   - wiki link with a path → new root path (keep leading `/` and `.md` choice);
   - Markdown link → new path relative to the (possibly moved) source directory, or root-absolute if it was absolute; percent-encoded except `/._~-`.
   - Preserve labels, embed markers and the exact authored fragment/subpath.
4. When the caller also edited the body (a patch), map old spans to the new body using the patch's kept lines (or a bounded token diff for other edits). A reference is rewritten only if its target text survived unchanged as an occurrence of the same kind; explicit caller edits win (e.g. a Markdown link the patch turned into a wiki link keeps the patch's text). Conflicting rewrites of one span → `-32003`.
5. A rewritten wiki target that would contain `|`, `]]`, `#`, `^` or a line break (possible only for legacy directories) fails `-32003` "Cannot write a managed link to this path" and nothing changes.
6. Rewritten rows get fresh versions and appear in `affected`.
7. Other refusals, all `-32003` and all-or-nothing: a candidate whose old body cannot be source-mapped ("Cannot safely rewrite managed links"), a needed reference definition whose destination span is ambiguous ("Cannot safely rewrite an ambiguous reference definition"), and two different rewrites of one span ("Managed reference rewrites conflict").

## 8. Reserved paths and system documents

| Path | Owner | Purpose |
|---|---|---|
| `_system/config/xylem-config.md` | system API (document writes allowed, validated) | Runtime configuration in `metadata` (see [03 §5.2](03-service-mcp-and-operations.md#52-configuration-storage-and-methods)) |
| `_system/index-state/xylem-index-state.md` | system API only | Active/building index generations, embedding bindings, fingerprints ([02 §5.2](02-search-and-retrieval.md#52-index-state)) |
| `operations/search/<slug>.md` | system API creates; finished records editable | Long-running maintenance operation records (arguments, progress, result, error; lifecycle in [03 §5.4](03-service-mcp-and-operations.md#54-systemsynccollections-embed--true-force--false-dry_run--false)) |

Rules enforced in the write pipeline:

- Document methods cannot change the index state at all (`-32602` "Index state is managed by the system API").
- Document methods cannot create a record under `operations/search`, nor set a record's `metadata.status` to `queued` or `running` (`-32602` "Search operation records are managed by the system API").
- A queued or running record rejects edit, move and delete (`-32602` "An active search operation is managed by the system API"). Finished records accept edits and deletes.
- Reserved slugs (`xylem-config`, `xylem-index-state`) may exist only at their reserved paths (`-32602` "Reserved system slug").
- The active configuration document cannot be moved or deleted. Any document-API write that changes it runs the full configuration validator.
- Everything under `_system/` and `operations/` is excluded from ranked search and from index notifications, but remains visible to list, read, glob and grep.

## 9. Temporal fields

Documents have `created_at` and `updated_at`. Search scopes accept a `time_range: {field, gte?, lt?}` filter where `field` is `created_at`, `updated_at`, or a dotted `metadata.<path>` (so applications can filter on their own dates, e.g. `metadata.occurred_at`). Bounds are an ISO date (UTC midnight) or ISO datetime *with* offset; at least one bound is required and `gte < lt`. A document whose field is missing or unparseable (including naive datetimes) is excluded. Used by `query.search` scopes (see [02 §6](02-search-and-retrieval.md#6-scope)); document listing does not take a time range.

## 10. External resources and import

- Binary files, repository templates and large captures stay in their existing storage; documents cite URLs or repository paths. Only Markdown bodies are supported: no symlinks, permissions, notebooks or binaries; adapters must report unsupported operations instead of simulating success. Empty directories do not exist; creating a file creates parent paths implicitly.
- **There is no built-in sync to or from a git repository or filesystem tree.** The repository ships an example importer script (`scripts/ingest-project-docs.py`) that reads git-tracked Markdown at `HEAD`, maps each file to a prefixed vault path, rewrites relative Markdown links to the new paths, stores provenance in metadata (`importer`, `source_repository`, `source_path`, `source_commit`, `source_sha256`, `imported_body_sha256`), sets the first heading as abstract, refuses to overwrite documents edited by hand (body hash mismatch), writes through `document.write` with version guards, and then verifies links. It prints a plan by default and writes only with `--apply`; after writing it re-reads every imported document, reports unresolved links and subpaths from the links view, and can optionally wait until search coverage reports every imported document embedded. The shipped script imports Xylem's own repository docs under a fixed prefix; it is a pattern to copy, not a service feature.
- The web editor shows `abstract` and `metadata` as YAML frontmatter and exports documents with it, but stores them in separate columns; frontmatter is never added to the stored body (see [04-web-editor-and-clients.md](04-web-editor-and-clients.md)).

## 11. History via database snapshots

- No revision table. History comes from scheduled consistent `pg_dump --format=custom` snapshots (hourly, newest 168 kept by default). The snapshot script, retention rules, scheduler and the `template0` restore procedure are specified once in [03 §9](03-service-mcp-and-operations.md#9-snapshots-and-restore).
- To inspect history: restore a snapshot into a *separate* database, run the server on it with workers disabled (`xylem serve --no-worker`), and read with normal methods.
- To recover content: read the historical document, then write the selected Markdown/metadata into the live store with the live version guard. Never copy historical versions or `links`; deleted documents come back as new rows. Provider secrets are restored separately (they are not in the database).

## 12. Error codes used by this layer

The service-wide code table is in [03 §3](03-service-mcp-and-operations.md#error-codes); this table lists the document-layer conditions.

| Code | Use |
|---|---|
| `-32602` | Invalid params, bad path, reserved-path violation, truncation guard, invalid regex, line range |
| `-32603` | Internal error, unmappable Markdown on write/read view, ripgrep failure/timeout, database failure (`error`, `sqlstate`, `database_message`) |
| `-32001` | Document not found (optionally `expected_path`) |
| `-32002` | Stale version, existing creation target, duplicate slug, file/directory overlap |
| `-32003` | Text or patch context/anchor mismatch, patch syntax errors, unsafe/conflicting/ambiguous link rewrite, unmappable source body during a move |
| `-32004` | Backend unavailable (ripgrep missing) |

Logs never include document text or request parameters: caller errors log at DEBUG; server faults log the method, code, message and identifying data keys only.
