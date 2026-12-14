# Xylem web workspace and Python client

Xylem ships two clients of its JSON-RPC API. The first is a browser workspace for people: a file explorer, a Markdown editor with a YAML frontmatter projection, conflict review and merge, preview with link navigation, and a query panel. It is served by a small Node proxy that targets exactly one Xylem instance. The second is a thin Python library (`xylem-client`) for scripts and agent harnesses. It discovers the vault from the machine's existing MCP registration and adds version-tracking file tools. Both use only the public API described in [03-service-mcp-and-operations.md](03-service-mcp-and-operations.md), [01-data-model-and-storage.md](01-data-model-and-storage.md) (document methods) and [02-search-and-retrieval.md](02-search-and-retrieval.md) (query methods). Neither holds database access or model credentials.

Reference revision: Xylem v0.3.8, web subproject in `web/`, client `clients/python` version 0.1.3.

## 1. Web workspace: architecture

```
browser (React SPA)  --same-origin POST /rpc + X-Xylem-Instance-->  Node UI server (server.mjs)
                                                                     --POST JSON-RPC-->  Xylem /rpc (fixed at startup)
```

- Stack: React 19, Vite, Tailwind 4, shadcn/ui on Radix primitives, CodeMirror 6 (`@uiw/react-codemirror`, Markdown and YAML languages), `react-markdown` + `remark-gfm` for preview, `yaml` for frontmatter, `diff` (jsdiff) for conflicts, lucide icons, `react-resizable-panels`. Node.js 24+.
- Code splitting: the main chunk holds the app shell (about 240 KB). React and Radix load as separate long-lived chunks. The preview, the query panel, the editor (largest) and jsdiff each load on first use.
- One UI deployment targets one Xylem instance. There is no instance selector, no tenant routing and no auth. The local deployment binds to loopback port 8081.

### 1.1 UI server (`server.mjs`)

Routes:

| Route | Behavior |
|---|---|
| `GET /runtime-config` | `{instanceId, label, limits: {requestBytes, responseBytes, timeoutMs}}`. `instanceId` = first 24 hex chars of SHA-256 of the normalized target URL. `label` = `XYLEM_INSTANCE_LABEL`, or the target host name (1 to 120 chars) |
| `GET /health` | `{status: "ok"}` |
| `POST /rpc` | Forward the JSON-RPC body to the fixed upstream; requires header `X-Xylem-Instance` equal to the current `instanceId`, else 409 `{"error": "Instance changed; reload the workspace."}` |
| everything else (GET/HEAD) | Built static assets from the build directory, resolved with `realpath` and confined to it (path escapes are 400/404). An unknown path without a file extension and outside `/assets/` falls back to `index.html` (SPA routing); a missing asset is 404; a missing build is 503 |
| any other method on a non-`/rpc` path | 405 with `Allow: GET, HEAD` |

Startup configuration (invalid values stop startup with a message naming the variable):

| Variable | Default | Rule |
|---|---|---|
| `XYLEM_RPC_URL` | required | Absolute http(s) URL ending in `/rpc`; no credentials, query or fragment |
| `XYLEM_INSTANCE_LABEL` | target host | Status-bar label |
| `UI_HOST` / `UI_PORT` | `127.0.0.1` / `8081` | Listener (the container uses `0.0.0.0`); host must not be blank, port 1 to 65535 |
| `UI_ALLOWED_HOSTS` | `localhost,127.0.0.1,::1` | Host names only (no scheme, port or path) |
| `UI_PROXY_TIMEOUT_MS` | 300000 | 1 to 300000 (Node `fetch` stops waiting for headers at 300 s anyway) |
| `UI_MAX_REQUEST_BYTES` | 8388608 (8 MiB) | Positive, at most 512 MiB |
| `UI_MAX_RESPONSE_BYTES` | 33554432 (32 MiB) | Positive, at most 512 MiB |

Compose passes these as `XYLEM_UI_RPC_URL`, `XYLEM_UI_LABEL`, `XYLEM_UI_ALLOWED_HOSTS` and `XYLEM_UI_PROXY_TIMEOUT_MS`. Changing them needs a restart, not a rebuild.

Same-origin guard on every request (failure: 403 `{"error": "Request origin or host is not allowed"}`):

- `Host` must parse, contain no whitespace or `, / @ \ ? #`, and its host name must be in `UI_ALLOWED_HOSTS`.
- If `Origin` is present, it must be http(s), serialize exactly to itself, and match the Host's host name and effective port.
- `Sec-Fetch-Site` must not be `cross-site`.

Security headers on every response, including errors:

- CSP: `default-src 'self'`. Scripts, styles, fonts and connections come only from the same origin; images from self and `data:`. Inline styles are allowed because CodeMirror needs them. The policy also blocks objects, `<base>` changes, cross-origin form posts and framing (`frame-ancestors 'none'`).
- `Referrer-Policy: same-origin`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`.
- An unexpected server fault answers 500 `{error, reason: "internal_error"}` and logs only the error class name.
- `server.headersTimeout` is 15 s.

The backend must list the proxy's upstream host name in its `XYLEM_ALLOWED_HOSTS` (Compose uses the service name `server`).

Proxy failure replies are JSON `{error: <sentence>, reason: <stable id>, ...}` and never copy the upstream body or the target URL:

| HTTP | `reason` | Cause |
|---|---|---|
| 504 | `timeout` | No answer within `UI_PROXY_TIMEOUT_MS` (the API may still finish) |
| 502 | `unreachable` | Connection failed; `code` such as `ECONNREFUSED`, `ENOTFOUND` |
| 502 | `redirect` | Upstream redirected; point `XYLEM_RPC_URL` at the final `/rpc` |
| 502 | `bad_content_type` | Upstream answered without JSON (for example an HTML error page) |
| 502 | `invalid_json` | Unparseable JSON |
| 502 | `bad_status` | HTTP error without a JSON-RPC envelope. For upstream 403, adds a `hint` to add the host to `XYLEM_ALLOWED_HOSTS` |
| 502 | `invalid_rpc` | 2xx without a JSON-RPC envelope |
| 502 | `response_too_large` | Declared or streamed size over the response limit |
| 413 | `request_too_large` | Request over the request limit |
| 400/405/415 | `invalid_request_json`, `invalid_rpc_request`, `method_not_allowed`, `unsupported_media_type` | Malformed browser request |

Each failed `/rpc` call logs one stderr line, for example `rpc query.answer failed: timeout after 300001 ms`. The line holds the method, reason, upstream status or code, and elapsed time; never params, bodies or the URL. If the browser disconnects first, the proxy sends nothing and logs `client_closed`.

### 1.2 Browser RPC client

- Every call posts to same-origin `/rpc` with `Content-Type: application/json` and `X-Xylem-Instance: <instanceId from /runtime-config>`.
- Before sending, it counts the UTF-8 bytes of the request. Over `UI_MAX_REQUEST_BYTES`, it fails locally with `request_too_large`, reporting `limit_bytes` and `request_bytes`, and sends nothing.
- After the target changes, old pages get 409. Open drafts stay available for review and export before reloading. The app root is keyed by `instanceId`, so a new instance resets every open document.
- Error display: the message and JSON-RPC code, then one line per cause: up to 5 `field: message` entries, the PostgreSQL message with its SQLSTATE, the rejected SQL function or construct, the path with expected and current versions on a conflict, and provider details (`http_status`, `error_code`, `retry_after`). A proxy failure shows its sentence plus `code`, `content_type`, `limit_bytes` or `hint`. If the UI server itself is unreachable, the message says so.

## 2. Layout and navigation

- Left sidebar with two panels: **Files** (explorer) and **Query**. Right side: document tabs. Each tab has Preview, Edit and Split views, plus a collapsible inspector. A status bar shows the instance label, connection state and index status.
- Shortcuts:
  - `Cmd/Ctrl+P`: quick open. Substring match on paths, the first 100 results, deferred input so a large vault stays responsive.
  - `Cmd/Ctrl+B`: toggle the sidebar.
  - `Cmd/Ctrl+N`: new document.
  - `Cmd/Ctrl+Shift+F`: open the Query panel.
- Narrow screens (under 700 px wide) show the sidebar as an overlay that closes when a document opens. The query panel mounts on its first visit and stays mounted, through a portal container that survives layout changes. So its inputs, results and pending requests survive hiding the sidebar or switching between desktop and narrow layouts.
- Theme: light, dark or system.
- Status: `system.status` is polled every 30 s. A popover shows coverage and the latest index error with its cause (phase, slug, count, `error_detail`).

## 3. File explorer

- Startup loads every path with `document.list` and `{detail: "path"}`, 500 per page, following `next_offset`. This needs server v0.3.0 or newer. Directories are derived from paths.
- The workspace's own saves, moves and deletes update the catalog locally (upserted and removed paths) with no request. A failed save reports nothing.
- Reload rules:
  - Window focus reloads only when no load is running and the last one finished at least 30 s ago.
  - `Refresh files` aborts any running load and restarts at offset 0; the abandoned listing is ignored.
  - A local change applied during a load survives an older listing.
  - A reload that finds paths added or removed by another writer reports them to the inspector.
- Virtualized rendering above 1,000 visible rows: only rows near the viewport render, arrow-key focus moves and stays in view, and rendering recovers when the list shrinks below the scroll position.
- `System files` toggle: shows `_system` and `operations` folders, matched by whole path segments (`operations-guide` is an ordinary folder).
  - Read-only: the index-state document, and queued or running records directly in `operations/search`. Finished records open normally.
  - The configuration document is editable but cannot be moved or deleted.
- Document actions: create, save, rename/move (`document.move` with `if_version`), delete (`document.delete` with `if_version`), export.

## 4. Editor and frontmatter projection

### 4.1 Source projection

The editor shows a YAML frontmatter block above the body. This is a **UI projection only**: the API stores `abstract` (nullable text), `metadata` (JSON object) and `body` in separate columns, and no frontmatter is ever added to the stored body.

- Build: `---\n` + YAML of `{abstract, metadata}` (no line wrapping) + `---\n` + body. The header's line endings match the body's uniform line ending (LF, CRLF or CR; LF when mixed or empty).
- Split:
  - The source must start with a `---` line (trailing spaces or tabs allowed) and contain a closing `---` line.
  - Everything after the closing line is the body, including any frontmatter the body itself starts with. That stays body content below the generated header.
  - `bodyLineOffset` = the number of line breaks in the header. Outline, citation and line navigation add it to body line numbers.
- Parse rules (each blocks saving and keeps the draft):
  - The YAML must parse (core schema) with no errors or warnings, and keys must be unique.
  - No aliases. All keys must be string scalars.
  - The top level must be an object with only `abstract` and `metadata`. Unknown keys fail with "Put custom fields inside metadata: ...".
  - `abstract` is a string or `null`; omitted means null.
  - `metadata` is an object of JSON-compatible values (finite numbers, strings, booleans, null, arrays, objects); omitted means `{}`.
  - Clear fields with `abstract: null` and `metadata: {}`. Dates are kept as strings.
- YAML comments and formatting are not stored; they normalize after a save.
- Save sends one `document.write` ([01 §6.6](01-data-model-and-storage.md#66-documentwrite)) with `{path, content: body, abstract, metadata, if_version: <version originally read> | null for new}`, over JSON-RPC, so there is no MCP truncation guard and no `page_bytes`.
- Line endings: uniform LF, CRLF and CR survive edits. Editing a mixed-ending body normalizes it to LF.
- `Export document` and `Download draft` include the frontmatter, so unsaved metadata is not lost. `/readme` and API body reads still return only the stored body.
- The inspector no longer has its own metadata editor; frontmatter is the only metadata editor.

### 4.2 Read completeness and read-only states

A tab is editable only when the whole body was read:

- The read was not marked `truncated`, and the body's UTF-8 byte length equals the stored `length`. The UI never sends `page_bytes` (body reads send only `path` and `view`), so a partial read means something cut the body in transit.
- Partial reads open read-only with a notice. So do documents whose body comes within 64 KiB of `UI_MAX_REQUEST_BYTES` (a save would not fit) and system-managed documents.
- Partial or oversized documents can still be moved or deleted, because those calls send no body.
- Known issue: the 64 KiB margin ignores JSON escaping, so a document near the limit can open editable but fail to save.

### 4.3 Editor state

- Each tab keeps its CodeMirror state (undo history, selection, scroll) across preview switches and tab switches.
- A citation or outline jump moves the cursor once, keyed by the location object; returning to the tab does not repeat it.
- Closing, reloading or resolving a conflict starts a new history, and so does saving while the editor is hidden.
- Unsaved tabs ask before closing, and the page sets the browser's unsaved-changes warning. Drafts live only in page memory.

## 5. Conflict review and merge

Triggered when `document.write` returns `-32002` (another writer saved first; version rules in [01 §4](01-data-model-and-storage.md#4-versions-and-concurrency)). The UI reads the latest version, then loads jsdiff on first use (if loading fails, the next conflict retries).

- The dialog shows two hunk lists, each against the draft's base version: **Changed by the other writer** (base -> latest) and **Your changes** (base -> draft). Each list has 3 lines of context, shows at most 400 diff lines and counts the rest. The comparison covers frontmatter plus body, using the canonical source projection.
- Actions:
  - **Merge their changes** (default, focused when available): applies each of their hunks at its own place in the draft, shifted only by the lines the user added or removed above it. It then rebases the draft on the latest version. It does **not** save; the user reviews, then saves with the new version.
  - **Keep my draft**: rebases the unchanged draft on the latest version. Saving then overwrites the other writer's body and metadata changes; the dialog says so.
  - **Use latest**: discards the draft.
  - **Download draft**: saves the draft with frontmatter as a file. The download link stays attached during the click and its object URL is revoked after 60 s.
- Merge is blocked (button disabled, with an explanation) when:
  - `overlap`: either side changed or added a line within 3 lines of a change by the other, including both sides appending at the end;
  - `new`: the draft is a new document at a path someone else created;
  - `partial`: the latest version was only partly read;
  - `too-many`: either side inserted plus deleted more than 2,000 lines.
- Correctness bar from the tests: across thousands of random edit pairs on repetitive text (CRLF included), every merge equals both line diffs spliced into the base. An edit to the second copy of a repeated passage lands in that copy, not the first. A merge that no longer applies leaves the draft, the conflict and the undo snapshot unchanged.
- Known issue: inside long runs of identical lines, a merge places changes where the diff aligns them, so the dialog asks for review before saving.

## 6. Preview and link navigation

- Renders CommonMark + GFM (tables, lists, code, footnotes). Raw HTML is inert. Remote images show as placeholders, so no automatic external requests. External links open with `rel=noreferrer`.
- Render throttling, by UTF-16 length: under 20,480 renders on every change; up to 65,536 renders 150 ms after typing pauses; larger waits 400 ms; above 262,144 shows only the frontmatter and a `Render preview` button. An unchanged body is not re-parsed by status polls or other tabs.
- Metadata is shown above the rendered Markdown (nested values disclosed progressively). Preview and split views show frontmatter as text.
- Links: wiki links (`[[target]]`, `[[target#Heading]]`, `[[#Heading]]`, `[[target#^block]]`) and relative Markdown links open stored documents. Navigation never downloads a whole body just to find a place:
  - Heading ids use GitHub-style slugs: lowercase, letters, numbers and hyphens kept, whitespace to `-`, repeats suffixed (`usage`, `usage-1`, `usage-1-1`).
  - Within the open document: heading and footnote links scroll the preview with no request. A block link `#^id` moves the editor to the line that ends with `^id`.
  - Heading in another document: read only its outline (`document.read` with `view: "outline"`) and jump to the matching heading's line.
  - Block in another document: `document.glob` to resolve the path if needed, then one `document.grep` for `^id` at line end with no context lines. A longer id (`^abc-12` vs `^abc-1`) and mid-line mentions are skipped. Block ids may contain only letters, digits and hyphens; invalid ids fail before any request.
  - A missing section shows an alert.
- Inspector panel:
  - **Outline**: headings with line numbers; click to jump, with the frontmatter offset added.
  - **Links and backlinks**: from `view: "links"`, each with target, file status and subpath status. It reloads when a linked document or a listed backlink is created, saved, moved or deleted (link changes do not bump the linking document's version, so versions cannot be used).
  - **Refresh details**.

## 7. Query panel

Modes: **search** (`query.search`), **answer** (`query.answer`), **expand** (`query.expand`), **sql** (`query.sql`).

- Requests run only on submit. Typing, changing options or switching modes never calls a model. Lexical search and SQL never use generation models.
- Search defaults in the UI: `mode: "hybrid"`, `expand: true`, `rerank: true`.
- The options dialog holds:
  - result limit 1 to 200 and SQL row limit 1 to 1000 (validated before sending);
  - scope filters, including `time_range` with a timestamp field and date bounds;
  - `intent`;
  - model metadata fields as a JSON array of paths (blank inherits the server default, `[]` selects none);
  - named `groups` as a JSON object.
- Expand mode generates `lex`, `vec` and `hyde` probes that the user can edit and then search with (probe editor).
- Results:
  - Grouped results render as separate labeled lists. Each hit shows compact metadata and built-in timestamps.
  - `Load more` continues one list from its `next_offset`; in a grouped search it sends only that group. A document already shown is dropped.
  - If `ranking_id` changes or `ranking_reused` is false, the list notes that the next page came from a new ranking. `Stale hits omitted` sums across the pages of one ranking.
  - Changed inputs mark old results stale.
  - `Stop waiting` aborts the browser request; the server may keep working.
- Answers render Markdown with citations. Each citation shows the source quote, line range and observed version, and opens the cited passage. A source that changed since is shown as distinct from the captured evidence.
- SQL results are a horizontally scrolling table.

## 8. Development and checks (web)

- `npm ci`, then `XYLEM_RPC_URL=http://127.0.0.1:8080/rpc npm start` (UI server on 8081) and `npm run dev`. Vite runs on 5173 and proxies `/rpc` and `/runtime-config` to 8081.
- `npm test` (Vitest + jsdom with real CodeMirror; mocked JSON-RPC; temporary HTTP servers for proxy tests), `npm run check` (TypeScript + Prettier), `npm run build`.
- Image: built assets plus the Node server only, with no env files or keys. Healthcheck is `fetch('/health')`.
- Verification style the repo uses: count requests and work instead of timing them. Run the production build behind `server.mjs` against a mock JSON-RPC upstream in a real browser, and assert there are no CSP violations or console errors. As a control, inject an inline script and a remote image and expect both to be blocked.
- Known issue: a long file tree can render blank after the sidebar is hidden and shown, until the user scrolls.

## 9. Python client (`xylem-client`)

A synchronous adapter over JSON-RPC. Its only runtime dependency is HTTPX (plus `tomli` on Python 3.10). Python 3.10 or newer. It bundles no server code, database driver or model SDK.

### 9.1 Distribution

- The API image builds the client wheel and serves it at `/python/`: a pip find-links HTML page that links each `xylem_client-<ver>-py3-none-any.whl` with a `#sha256=<digest>` fragment, sent `no-store`. `/python/<wheel>` downloads one wheel (`no-cache`).
- Only files matching that wheel-name pattern are served, and never symlinks. With no wheel present, the page returns 404. Host and origin checks apply.
- Install: `python3 -m pip install --upgrade --find-links https://<your-vault-host>/python/ xylem-client`. Dependencies come from the normal index.
- Alternatives: `pip install ./clients/python`, a git URL with `#subdirectory=clients/python`, or a built wheel. The package is not on PyPI. To publish a new client version, bump its version and redeploy the API image.

### 9.2 Endpoint discovery (`Client()` with no URL)

Resolution order:

1. An explicit `Client("https://host/rpc")`. It inherits no headers from any registration.
2. `XYLEM_RPC_URL`: the complete JSON-RPC URL.
3. `XYLEM_MCP_URL`: a trailing `/mcp` becomes `/rpc`. An `/rpc` URL is accepted as is. Any other path fails ("set XYLEM_RPC_URL for a custom route"). Path prefixes and query strings are kept.
4. An MCP config file: `XYLEM_MCP_CONFIG` or `mcp_config=`, otherwise the global Codex config `$CODEX_HOME/config.toml` (default `~/.codex/config.toml`).
   - Formats: TOML `mcp_servers` or JSON `mcpServers`.
   - The server name comes from `XYLEM_MCP_SERVER` or `mcp_server=`. Otherwise the first enabled entries among `irminsul`, `xylem`, `xylem.md` are candidates, and exactly one must be enabled (ambiguous or none is an error).
   - An entry is disabled when `enabled: false` or `disabled: true`.
   - The entry must have an HTTP `url` and no `command`; stdio servers are never launched.
   - Headers are reused: `http_headers` (JSON `headers`), `env_http_headers` (header name to env var, which must be set), and `bearer_token_env_var` (becomes `Authorization: Bearer ...`). Explicit `headers=` override them. OAuth sessions and header helper commands are not imported.
   - Parse errors never quote file contents, because config files can hold secrets.
   - Discovery never scans repositories, applies project overlays or loads `.env`.

### 9.3 API surface

- `Client(url=None, *, mcp_server=None, mcp_config=None, timeout=180, headers=None, transport=None)`, usable as a context manager; `close()` closes the HTTPX pool.
- `client.call(method, /, **params)` is generic, so new server methods work without a client release.
- Namespaces with one method per server method, keyword arguments named exactly as in JSON-RPC:
  - `client.document`: `stat, list, glob, read, grep, write, edit, multi_edit, apply_patch, append, copy, move, delete`
  - `client.query`: `search, expand, sql, answer`
  - `client.system`: `README, list_configs, get_config, configure, status, sync`
- Explicit `None` is sent as JSON null; omitted arguments stay omitted. The client adds, renames and defaults nothing, and validation is left to the server.
- Each call uses a fresh uuid4 hex `id`. The response must be a JSON-RPC 2.0 envelope with the same `id` and exactly one of `result` or `error`, else `ProtocolError`. A server error raises `APIError(code, message, data)`; `str()` is `"<message> (code N): <compact data cut to 500 chars>"`.
- A non-2xx HTTP status raises `httpx.HTTPStatusError` with up to 300 chars of the body, compact JSON if it is JSON. The exception is a proxy that returned this request's JSON-RPC error with an error status: then the client raises that `APIError`.
- No redirects followed, no retries, no batches, no notifications, no version caching. After an ambiguous network failure, inspect server state before repeating a mutation.

### 9.4 `FileTools` (harness adapter)

`FileTools(caller=None)` wraps any object with `call(method, **params)` (default `Client()`). It mirrors agent file tools: `stat, read, list, glob, grep, write, edit, multi_edit, append, copy, move, delete` and `apply_patch(patch, *, paths, format="codex", strip=0)`. `paths` lists the files the patch touches, so their observed versions can be sent.

- It remembers the version it observed for each normalized path. `normalize_document_path` applies the server's path rules, so `./notes//x.md` and `notes/x.md` share one observation. It sends that version as `if_version`.
- A stat of a missing path records "absent", which supplies the create-only condition.
- It never refreshes a version before a write. A stale write fails with `-32002`; read again and reconcile.
- `read` returns whole bodies. It sends `page_bytes` only when the caller passes it. If a page is `truncated`, it reads on from `next_start_line` and joins the pages. Every page must report the same version, else `APIError(-32002, "Document changed while reading")`.
- A read with `start_line`/`end_line`, or one that reported `line_cut`, is partial. After a partial read, `write` refuses that path locally with `APIError(-32602, ...)` before sending. `edit`, `multi_edit`, `append` and `apply_patch` still work, because they change only the text they name.
- `multi_edit` accepts `set={"abstract": ..., "metadata": ...}` for atomic field changes.
- `FileTools` moved from the server package into the client in 0.1.2; the old `xylem.client` import no longer exists.

### 9.5 Tests

`pytest clients/python/tests` uses HTTPX mock transports, so it needs no server, provider or database. The server repo's `tests/test_python_client_contract.py` checks that the client's method catalog matches the server's 23 methods and runs the client against a live test service.

## 10. Rebuild notes

- The web UI is optional for agents but is the owner's main human view of the vault. A simpler rebuild can keep the contracts that matter: the proxy with a fixed target and instance id, whole-body reads only, frontmatter projection to separate fields, version-guarded saves with a conflict dialog, and token-free link navigation (outline and grep instead of body downloads).
- The Python client is small. Rebuild it first if scripts or non-MCP harnesses need the vault. Keep exact JSON-RPC parameter names so the server stays the single source of truth.
