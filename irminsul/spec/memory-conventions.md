# Irminsul memory conventions

Irminsul is a set of content conventions for a shared Markdown vault served by Xylem. Coding agents use it as long-term memory. Leyline feeds the vault's README to every agent session. Xylem stores every document the same way and gives custom metadata no meaning. The three memory kinds (journals, topics, skills), the README layout and the learning workflows all live in the vault's own documents and in agent behavior, not in server code. This file says what you must build, what is pure convention, and which parts Xylem and Leyline enforce in code.

Grounding: Xylem at commit `7581754` (v0.3.8) and Leyline at commit `e6c1d8e`. In Xylem, see `reserved.py`, `system.py`, `app.py`, `docs/spec/system-api.md`, `docs/spec/query-api.md` and `docs/links.md`. In Leyline, see `packages/hub/src/irminsul.ts`, `packages/hub/src/context-priming.ts`, the Irminsul section of `packages/hub/src/hub.ts`, and `packages/ui/src/components/composer/*`. Statements about workflows describe the procedure documents the original vault keeps under `skills/`. Those documents, and the convention topics, are ported in full in [../skills/](../skills/) and [../topics/](../topics/); seed a new vault from them ([README, Seed documents](../README.md#seed-documents)). This file summarizes them; where a summary here and a seed document differ, the seed document wins.

Related: [Irminsul overview](../README.md), [feature checklist](../FEATURES.md), [scheduled passes](scheduled-passes.md). Xylem specs: [data model and storage](../../xylem/spec/01-data-model-and-storage.md), [search and retrieval](../../xylem/spec/02-search-and-retrieval.md), [service, MCP and operations](../../xylem/spec/03-service-mcp-and-operations.md). Leyline specs: [architecture and sessions](../../leyline/spec/01-architecture-and-sessions.md) (priming, incognito), [agent tools and orchestration](../../leyline/spec/02-agent-tools-and-orchestration.md) (scheduled tasks, workflows), [apps and UI](../../leyline/spec/04-apps-and-ui.md) (composer, incognito editor). Where this file and a Xylem or Leyline spec describe the same mechanism, the Xylem or Leyline spec is the detailed reference; this file only states what the memory convention relies on.

## 1. Division of responsibility

| Layer | Owns | Does not own |
|---|---|---|
| Xylem ([xylem/spec](../../xylem/spec/01-data-model-and-storage.md)) | Storage, versions, metadata as an opaque JSON object, wikilink resolution, hybrid search with scopes and groups, `system.README` and `GET /readme` | What "journal", "topic" or "skill" mean. Xylem's architecture doc says it "does not assign meanings to skills, journals, jobs or feedback." |
| Leyline hub ([leyline/spec/01](../../leyline/spec/01-architecture-and-sessions.md)) | Finding the vault in each harness's MCP config, reading the README and putting it in front of every session, incognito mode, and `!`/`$` document references in the composer | What the README says, or how learning happens |
| Vault content (Irminsul) | Directory layout, metadata keys, document templates, README regions, and the learning, retrospective and upkeep procedures | Enforcement: every rule is followed by agents, not checked by code |

Why this split: the server stays a generic Markdown store, so the memory model can change by editing documents and needs no new release. The cost is that nothing stops an agent from breaking a convention. That is why the weekly retrospective and upkeep passes exist (section 8).

## 2. Vault layout

| Path | Memory kind | Purpose |
|---|---|---|
| `readme.md` (vault root) | Entry point | The master instructions every agent reads. It is the only document `system.README` returns. |
| `journals/YYYY-MM-DD/<slug>.md` | Episodic | What happened: requests, actions, observations, outcomes, user corrections |
| `topics/<subject-slug>.md` | Semantic | Current understanding of a subject, written as a focused encyclopedia-style article |
| `skills/<skill-slug>.md` | Procedural | How to do a task: when it applies, inputs, steps, the completion check |
| `jobs/research/<slug>.md` | Continuation (not a fourth memory kind) | One concrete unresolved check. Nothing runs just because a job exists. |
| `_system/…`, `operations/…` | Reserved by Xylem | The config document (`_system/config/xylem-config.md`), index state (`_system/index-state/xylem-index-state.md`) and search operation records (`operations/search/…`). Never put memory here. |

Rules:
- Slugs are unique across the whole vault, not just within a directory. Xylem's `documents.slug` is the primary key. That lets a bare `[[slug]]` resolve without a path. Xylem accepts a single path component of lowercase letters, digits, dots, underscores and hyphens, starting with a letter or digit. By convention use hyphenated slugs named after the subject (`postgres-backups`), never after the source that first described it.
- The date folder is the day the episode started in the owner's timezone, not the day it was written or imported.
- A journal's slug carries its date and an identity so it stays unique, for example `journal-YYYY-MM-DD-<session-slug>` for a session journal (harness plus session id; a Codex id needs at least its first 13 characters, because UUIDv7 ids share 8-character prefixes; see [topics/irminsul-memory.md](../topics/irminsul-memory.md)), or `journal-YYYY-MM-DD-weekly-retrospective` for a period journal.
- Navigation pages (a project index, a knowledge map) may live in `topics/`, but they are plainly indexes and are kept apart from subject articles.

## 3. Document model and metadata conventions

Every document has the fields Xylem stores (full model: [xylem/spec/01 §2](../../xylem/spec/01-data-model-and-storage.md)): `slug`, `directory`, `body` (Markdown), `abstract` (nullable text), `metadata` (JSON object), plus server-owned fields: `version`, `links`, `length`, `line_count`, `created_at` and `updated_at`. Never put YAML front matter in the body. Metadata plays the role of front matter: it is returned whole by every read, and the Xylem web UI shows it as editable YAML.

### 3.1 Abstract

- Required by convention on every topic, skill and journal. It is what search hits and listings show, and what AI reranking receives with each passage.
- Topic: describes the subject. Skill: lets an unfamiliar agent decide whether to open it. Journal: a short summary of the whole day, aiming for 600 characters or less.

### 3.2 Metadata keys

Keep metadata small and flat. Add a key only if it serves filtering, retrieval, workflow state or an essential reference.

| Key | Type | Used on | Meaning |
|---|---|---|---|
| `tags` | string[] | all | Subject terms. Reuse existing terms. Cross-cutting tags: `pattern` (a reusable lesson), `feedback` (a skill failed or the user corrected the agent), `retrospective`, `upkeep`, `tool-failures`. |
| `source_refs` | string[] | topics, skills, journals | Flat list of strings that reopen the evidence: a repo-and-commit URL per relevant revision, a URL, a file URI or a thread reference. Replace entries; don't let them pile up. |
| `event_date` | `YYYY-MM-DD` | journals | Must match the date folder. |
| `event_end_date` | `YYYY-MM-DD` | journals (optional) | For multi-day episodes. |
| `event_start`, `event_end` | ISO datetime with offset | journals (optional) | Only when the clock times are actually known. Never invent a time from a date-only source. |
| `timezone` | IANA name | journals | The timezone the date folder was computed in. |
| `session` | string `<harness>:<native-session-id>` | session journals | Identifies the agent session, for example `claude-code:<uuid>`. Use the harness's own transcript id, never an orchestrator's id or a task label. Use full ids for harnesses whose ids share time-ordered prefixes (UUIDv7): an 8-character prefix collides. |
| `host` | string | session journals (optional) | Short logical name of the machine where the work ran. |
| `work_package`, `workflow` | string | journals from subagents or workflow agents | The task label and the workflow run id. An in-process subagent reuses its parent's `session`. |
| `session_note` | string | journals | Used instead of `session` when the id was not passed. Never write placeholders like `unknown`. |
| `coverage_start`, `coverage_end` | date or datetime | retrospective journals | The interval the period review inspected |
| `kind`, `status` | `research`; `queued`\|`running`\|`done`\|`blocked` | jobs | `blocked` needs a stated unblocking condition. A session claims a job with a version-guarded edit that names itself. There is no lease and no scheduler. |

Never store file sizes, hashes, mtimes, inventories, tool arguments, page counters or nested provenance records. Xylem already tracks timestamps and versions.

How the server treats metadata (Xylem behavior you must keep):
- Writing `metadata` (on `document.write`, or `set.metadata` on `document.edit` / `multi_edit`) replaces the whole object, with no deep merge. To change one key, read the document and send back the complete merged object.
- `document.append` keeps the existing abstract and metadata, and creates a new document with the normal creation defaults: `null` abstract and `{}` metadata. So the convention is: never create a journal with append. Create it with `document.write` (`if_version: null`, with abstract and metadata), then append sections.
- Search can filter on metadata: `metadata_contains` (JSON containment, for example `{"tags":["pattern"]}`), and `time_range` on `metadata.event_date` (or `created_at` / `updated_at`), with `gte` inclusive and `lt` exclusive. A date-only bound compares as UTC midnight.
- The default `metadata_fields` setting controls which metadata keys search hits return and the reranker sees. A deployment that wants recency-aware ranking should include `tags` and `event_date` there. Xylem itself has "no built-in event-date convention". Explain meanings through query `intent` or directory `contexts` (configured per directory in the Xylem config and sent to the reranker).

### 3.3 Versions and time

- `version` is a concurrency token from a global sequence, not a revision history. Every mutating call takes `if_version` (`null` to create). On a conflict, reread and reconcile; never retry the old replacement.
- A version changes only when path, body, abstract or metadata change. When a link target appears, disappears or moves, the source's `links` array changes but its version does not.
- `created_at` and `updated_at` record when the document changed, not when the event happened. An old observation does not become current because it was edited recently. Topics qualify dated claims in the prose next to the claim.

## 4. Wikilinks

Xylem parses links with a Markdown parser that supports wiki links (full rules: [xylem/spec/01 §7 Managed links](../../xylem/spec/01-data-model-and-storage.md)). The links the convention relies on:

| Syntax | Use |
|---|---|
| `[[slug]]` | Most links. Resolves by the vault-unique slug. |
| `[[skills/slug]]` | Explicit path from the vault root |
| `[[slug#Heading]]`, `[[slug#^block-id]]` | Point at a section or block |
| `[[slug\|label]]` | Display label (identity unchanged). The README's curated list uses this. |
| `[[slug.md]]` | Same target with the optional `.md` suffix |
| `![[slug]]` | Embed; adds the same graph edge as a link |
| `[text](path.md)`, `[text](/skills/slug.md)` | Markdown links, relative to the source directory or (leading `/`) from the vault root |

Semantics that matter for memory:
- The server owns the `links` array (sorted, resolved, no self-links). Clients cannot set it. Links inside code fences, inline code, escaped literals and comments are ignored. Unresolved references stay in a separate occurrence cache (visible through `document.read` with `view: "links"`) and start resolving once the target exists. External URLs never enter the graph. There is no alias registry or fuzzy matching.
- Metadata never creates graph edges. A tag is not a link. To connect a journal to the skill it used, write `[[skill-slug]]` in the body.
- **Journal → skill links are the vault's usage record.** Upkeep counts how many journals link each skill (`document.list` on `journals`, `recursive: true`, `links_all: ["<slug>"]`) to decide what to demote. Every journal section should link the topics and skills it touched.
- Moving a document through Xylem rewrites inbound links. Merges rely on this.

## 5. The README (`readme.md`)

### 5.1 Serving (implemented in Xylem)

Detailed reference: [xylem/spec/03 §2 `/readme` and §5.1 `system.README`](../../xylem/spec/03-service-mcp-and-operations.md).


- `system.README` (JSON-RPC, and MCP as `system_README`) returns the root `readme.md` in the normal full-body document-read format. The handler is a plain `document.read` of path `readme.md` with view `body`. It makes no search or model call. It works even if collection settings exclude the README from search.
- Only the root document counts. A `readme.md` in a subdirectory is not the entry point. If the root is missing, the call returns error `-32001` with `data.path: "readme.md"`. Never seed, generate or overwrite README content as a side effect of a read.
- `GET /readme` returns the exact Markdown body as `text/plain; charset=utf-8` with `Cache-Control: no-store`. It returns 404 `README document not found.` when the file is absent, and 503 `README is unavailable: <message>` on a server fault.
- Create the README with `document.write` (`if_version: null`) and edit it with the observed version, like any other document.

### 5.2 Regions (convention only, not enforced)

The README is split by HTML comment markers:

```
<!-- USER MANAGED CONTENT START, DO NOT TOUCH -->
...owner's instructions...
<!-- USER MANAGED CONTENT END -->

<!-- AGENT MANAGED CONTENT START-->
# Curated Skills
...
# Memory Summary
...
<!-- AGENT MANAGED CONTENT END -->
```

Neither Xylem nor Leyline enforces these markers; a grep of both repos finds no code that reads them. Protection comes from the instruction, and from maintenance procedures that only rewrite the agent region.

**User-managed region**: the owner's global instructions, read on top of each harness's own instructions. It typically covers:
1. What the vault is, and the three memory kinds with their directories.
2. Querying rules: always include `topics` and `skills` groups in searches, and treat memory as hints to check against live evidence, not as current fact.
3. Online learning triggers and the rule that a subagent does the learning, silently (section 6).
4. Incognito mode: an agent told to work in incognito ignores the vault, and its subagents inherit the instruction.
5. Operating environment notes: the vault is shared across machines, so environment-specific skills should say what environment they apply to.
6. A rule that "create a skill" means a vault skill, not a harness's built-in skill format.
7. Behavior and writing-style preferences.

**Agent-managed region**, maintained by the "Curate README" section of the maintenance skill ([skills/irminsul-maintain.md](../skills/irminsul-maintain.md)):
- **Curated Skills**: short groups (for example "Software and interfaces", "Infrastructure operations", "Sources and personal workflow", "Vault learning and upkeep"). Each entry is one line: `[[skill-slug|Short label]] — when to open it and the key rule`. Agents open a listed skill directly, with no search. This is why a new skill is not added automatically: curation chooses entries by usage.
- **Memory Summary**: compact derived recall, roughly 500 to 900 words. Working context (machines, where repositories live, as placeholders in a new setup), durable operating rules with links to their topics, a "recent focus" digest per retrospective week, and a "where deeper knowledge lives" routing list of topic links. It routes into the vault and is never the only home of a fact.

Keep the README short and link to detail. Leyline puts the full body in front of every session, so its size is paid on every session start and after every compaction.

## 6. How agents get the README (implemented in Leyline)

Summary-level coverage of the same mechanism is in [leyline/spec/01](../../leyline/spec/01-architecture-and-sessions.md) (session flags, link expansion, context delivery); this section is the detailed reference for discovery and priming.

### 6.1 Finding the vault (`irminsul.ts`)

- For each harness (agent adapter), the hub reads that harness's own MCP server registrations through its sidecar: Claude Code's user-scope `mcpServers` in `~/.claude.json` (or `$CLAUDE_CONFIG_DIR/.claude.json`), Codex's `[mcp_servers.<name>]` tables in `$CODEX_HOME/config.toml` (URL, `enabled`, static headers), and Antigravity's `mcpServers` in `~/.gemini/config/mcp_config.json` (`serverUrl`). Project-scope Claude registrations are not read, and the OpenCode sidecars expose no MCP registrations, so OpenCode sessions get no vault.
- The vault is the first enabled HTTP(S) registration named `irminsul`, `xylem` or `xylem.md` (case-insensitive). If its URL path ends in `/mcp`, that is rewritten to `/rpc`. If the result does not end in `/rpc`, there is no endpoint. The registration's static headers (for example a bearer token) are copied as-is.
- Endpoint type: `{ rpcUrl: string; headers: Record<string,string> }`, kept per agent id.
- Calls are plain JSON-RPC 2.0 POSTs with a 10-second timeout. A JSON-RPC `error` becomes an exception.
- Refresh: once at hub start, every 5 minutes (`IRMINSUL_REFRESH_MS`), and again when agent configuration changes. The fresh endpoint always replaces the old one, because headers may carry a rotated token. Clients see only a boolean `irminsul` flag per agent. Hubs started with a custom process spawner (test hubs) skip discovery.

Why discover from the harness config instead of a hub setting: there is one source of truth. If the harness can reach the vault as an MCP server, the hub can reach it too, with the same credentials.

### 6.2 README cache

- After each endpoint refresh, the hub calls `system.README` once per distinct `rpcUrl` and caches the body by URL. If a read fails, or the body is empty or whitespace, the hub logs `irminsul.readme_failed` and keeps the last good copy. Cached entries for endpoints that are gone are dropped.
- Sessions take the README from this cache, so a prompt never waits on the vault.

### 6.3 Priming state machine (`context-priming.ts`)

Each session has a `primed` value of `undefined`, `"readme"` or `"incognito"`. It is kept in memory and saved in the hub DB as `session_meta.primed`, so it survives hub restarts.

Before each prompt that is actually sent:
1. Skip native subagent sessions (their parent already has the README).
2. `want` = `"incognito"` if the session's incognito flag is set, otherwise `"readme"`. If `primed == want`, add nothing.
3. If `want` is `"readme"`: if the agent has no vault endpoint, add nothing (and leave the state alone). If a body is cached, add the README note. If not, add the fallback note, which tells the agent to call `system_README` itself.
4. If `want` is `"incognito"`: add the incognito note (below). Skip it if there is no incognito text and the session was never primed with the README.
5. Set `primed = want`.

Note formats (all wrapped in `<leyline-note>…</leyline-note>`, which Leyline clients hide):
- README note: one sentence saying this is the owner's master instructions from the shared knowledge base, that it has already been read (so don't call `system_README` again), and to follow it. Then the trimmed README body.
- Fallback note: "call the irminsul MCP server's `system_README` tool, read the whole document and follow it".
- Incognito note: "Incognito mode is on for this session." When switching from a README-primed session, it says instead to set aside the README given earlier. Then the owner's incognito instructions (`kv.incognito_instructions`, up to 20,000 characters, edited in Settings and synced to linked hubs).

Delivery (`withContext`):
- Adapters that advertise `_meta.leylineContext` on initialize (Leyline's patched Codex ACP adapter) get the note in `_meta.leyline.context`. The adapter injects it as a separate user-context item, so the visible first message stays the user's request.
- For those adapters any hub reminders for the turn are joined into the same context string after the note.
- All other adapters get the note as a text block in front of the prompt, and hub reminders as text blocks after it.
- The hub strips any `_meta.leyline` a client sends. Only the hub supplies context.

Re-priming:
- **After compaction**: the summary drops the README, so the hub resets `primed` to `undefined`. If a turn is still running (and is not a slash command), the hub delivers the note right away: by steering (`_session/steering` with the context meta) for context-capable adapters, otherwise as a standalone "wake" prompt keyed `context-priming`. If delivery fails, `primed` is reset again so the next prompt retries.
- **Mode switch**: turning incognito on or off changes `want`, so the next prompt carries the other note.
- **Inheritance**: sessions started by an incognito session (subagents, delegated tasks, including across hubs through an `incognito` parameter) are incognito too. A forked session copies both the incognito flag and the `primed` value, because the copied history already holds what the original was given.
- **Interrupted delivery**: if the prompt that carried the note is cancelled or fails to send, `primed` is reset so the next prompt carries it again.
- **Deletion**: deleting a session clears its incognito flag and `primed` row.

### 6.4 Document references in the composer

- In the Leyline composer, `!text` at the start of a word opens a picker over any vault document. `$text` opens one over skills only, like Codex's `$skill`. `$` followed by a digit or another sign is left alone (`$5`, `$(...)`).
- Hub RPC `irminsulSearch({query, agentId?, limit<=50 (default 12), directory?})` uses the vault registered by that agent's harness, falling back to any vault. It runs two queries in parallel:
  - `document.glob` for `**/*<q>*.md` (or `<dir>/*<q>*.md`), with limit 60.
  - Lexical `query.search` (`expand:false`, `rerank:false`, scoped to `directory` if given).
  Results: name matches first, ranked skills, then topics, then everything else, with slug-prefix matches first. Then search matches not already listed, in the same directory ranking. With an empty query, it lists `skills/*.md` (or the given directory). Glob characters are stripped from input. A failed call contributes no results.
- The picked document stays in the text as `!path` (or `$name`) and is sent as a resource link `irminsul://<path>`. The hub replaces that link with a one-line text telling the agent to read the document with the vault's `document_read` tool. Content is never inlined, so the agent reads the current version.

### 6.5 Tool schema preloading (Xylem)

See also [xylem/spec/03 §4](../../xylem/spec/03-service-mcp-and-operations.md).

Xylem marks the MCP tools `query_search` and `document_read` with `_meta: {"anthropic/alwaysLoad": true}`, so Claude Code loads their schemas up front instead of deferring them. Hosts listed in `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS` (comma-separated) get no marks. Use it when an aggregating MCP gateway re-exports the tools, so a client registered with both does not load each schema twice.

## 7. Querying convention

Full procedure: [skills/irminsul-query.md](../skills/irminsul-query.md), including a list of the tool-argument mistakes agents repeat. Agents search with grouped `query.search` calls (parameters and group semantics: [xylem/spec/02 §6-7](../../xylem/spec/02-search-and-retrieval.md)), so topics and skills are ranked independently and journals don't crowd them out:

```json
{"query": "...", "mode": "hybrid", "intent": "what the task needs and whether current or historical matters",
 "groups": {
   "topics": {"scope": {"directories": ["topics"]}, "limit": 10},
   "skills": {"scope": {"directories": ["skills"]}},
   "recent": {"scope": {"directories": ["journals"],
              "time_range": {"field": "metadata.event_date", "gte": "<date>"}}}}}
```

- `topics` and `skills` groups are always included. Journals are optional and usually date-bounded.
- Read progressively: abstracts from hits first, then `document.read` with `view: "outline"`, then line ranges or the full body.
- Treat hits as hints. Verify claims against live state before acting.
- Use `query.sql` (read-only SQL over a `documents` view with a computed `path` column; see [xylem/spec/02 §9](../../xylem/spec/02-search-and-retrieval.md)) for structured lookups such as "today's journal for this session" or "topics by size".

## 8. Learning workflows (vault procedures)

All of these are skills in the vault, run by agents. None is server code. The subsections below summarize them; the full skills are linked at the start of each and win where they differ. Leyline workflows or scheduled tasks can trigger the periodic ones (see [leyline/spec/02](../../leyline/spec/02-agent-tools-and-orchestration.md)). The original deployment runs a persistent Leyline curator agent with one weekly scheduled task: the retrospective, then the upkeep pass ([scheduled-passes.md](scheduled-passes.md)).

### 8.1 Online learning (during normal work)

Triggers (from the README): a new or surprising fact, a vault record that disagrees with reality, or an explicit "remember X" count as **topic** triggers. A skill failing repeatedly, a skill missing a case, user frustration, or "next time do Y" count as **skill** triggers.

Procedure ("learn during a task", full skill: [skills/irminsul-learn.md](../skills/irminsul-learn.md)):
1. Run it in a subagent when the harness has one, silently (don't tell the user). Pass the caller's `<harness>:<session-id>`, the episode, source pointers and the affected topic or skill. The learning agent searches the vault for relevant skills first.
2. **Journal**: one journal per session per local day (one per work package per day when a subagent sets `work_package`). Find it with `query.sql` (`directory = 'journals/<date>' AND metadata->>'session' = <id>`). If it exists, `document.append` a section `## HH:MM — <episode>` with the observed version. If not, create it with `document.write` at `journals/<date>/journal-<date>-<session-slug>.md` with abstract and metadata. After local midnight, start a new day's journal and link the previous one.
3. **Topic correction (depth 0)**: for each topic the new facts touch, edit the affected claim in place, with a date or condition and a source pointer. Create a short new topic only for a durable fact with no home. Queue unreadable sources as `jobs/research` items. Never put "needs checking" flags on topics.
4. **Skill feedback**: name the cause: wrong or missing step, skill not discovered, skill not followed, or external failure. Only the first two change the skill: a wrong step changes its text, a discovery failure changes its abstract or README entry, and an ignored instruction gets no extra text. Apply a clear user correction now. Leave an uncertain diagnosis in the journal for the retrospective.
5. Done when the journal section is saved (path and version returned) and any topic or skill edit has been read back.

Journal section content: what was asked, what the agent did, what was observed, what the user corrected, each attributed. Summarize outcomes and decisions, not every command. A user rule keeps its scope and the user's own words. Add a closing section after a merge or deploy, or at the end of a long session, so late work is not lost. Tag `feedback` and link the skill when a skill failed.

### 8.2 Skill creation and revision

Full skill: [skills/irminsul-skill-edit.md](../skills/irminsul-skill-edit.md). Rationale: [topics/irminsul-skill-learning.md](../topics/irminsul-skill-learning.md).

- A skill is plain Markdown under `skills/` (no package format, no `SKILL.md`). Revise or compose an existing skill before creating a new one. One capability per skill.
- Size targets: under about 3 KB for task skills, under about 5 KB for maintenance skills.
- Shape: title and first lines (when to use, when not to), inputs, numbered imperative steps each with a visible result, "Done when", and links to rationale topics, evidence journals and subskills. Say which branches were observed to work and which are untested.
- Persist new skills with `document.write` (`if_version: null`) and revisions with `edit` / `multi_edit` against the observed version. Read back with `view: "links"` to check that links resolve. A new skill is not added to the README automatically; curation picks entries.
- Uncertain changes go in a labeled proposal block quoted next to the instruction they would change (`> **Proposal <label> — pending** / Change / Preserve / Evidence / Check`). Later agents note in their journals whether they used it. Accept it by folding it in, or reject it by removing it.

### 8.3 Weekly retrospective (period review)

Full skill: [skills/irminsul-retrospective.md](../skills/irminsul-retrospective.md).

1. **Window**: the caller's dates if given; otherwise the previous local week, Monday 00:00 to Monday 00:00 in the user's timezone. Add at most one older uncovered week or interval, judged from the bodies of earlier retrospective journals and coverage-recovery jobs, not from edit timestamps. State the window, sources and known gaps before reading.
2. **Coverage**: read existing journals for the window, then original activity sources (agent transcripts and other sources the deployment lists). Deduplicate. Record every source that could not be read as a gap, and save one `jobs/research` recovery item per required source gap. A missing source is never evidence of inactivity.
3. **Agent memory sweep**: on every host that runs a hub, list harness auto-memory files changed since the last `coverage_end` (for Claude Code, `~/.claude/projects/*/memory/*.md`). Treat each as a derived claim to check, fold new facts in like other evidence, list dispositions in the period journal, and never edit or delete the memory files.
4. **Period journal**: at the coverage start date, tagged `retrospective`, with `coverage_start` / `coverage_end`. It has four parts: Coverage, Events (chronological, attributed, linking session journals), Interpretation (separate from events, including user friction and a **Tool failures** list), and Follow-ups. A quiet week still gets a coverage-only entry.
5. **Topics**: run topic research from the affected subjects (default depth 1, eight-page budget).
6. **Skills**: create or revise skills from recurring patterns and corrections; retrospective evidence can create a skill without a user request. Review pending proposals.
7. **Repeated tool failures**: count failed tool calls by tool and error kind across sessions and earlier retrospectives. A failure in two or more sessions or weeks is a pattern: fix a misleading instruction through skill-edit, add a one-line note to the calling skill, or report a confusing tool or server bug. Tag the journal `tool-failures` when a pattern exists.
8. **README**: run the "Curate README" section of the maintain skill (5.2). "No change" is a valid result.

The retrospective is not complete while a required source is unread.

### 8.4 Weekly upkeep (vault health)

Full skill: [skills/irminsul-upkeep.md](../skills/irminsul-upkeep.md).

Runs after the retrospective. It reads no new activity. Default budget: up to 6 document changes, at most 2 of them merges.
1. **Inventory**: read the latest retrospective and upkeep journals and carry forward what the last upkeep deferred; list topics and skills by size and age (`query.sql`), count journal links per skill, list open `jobs/`.
2. **Pick the work**: compact topics over about 25 KB or ones that grew by appended episodes; merge overlapping topics or skills; deepen shallow topics; trim oversized skills; demote skills no journal links to from the README (keep the page); settle proposals; run or close jobs.
   State the selected items and reasons before editing, and record the rest as deferred.
3. **Do it**: use version guards, never delete the only copy of evidence, re-point inbound links after merges (merge mechanics are in the maintain skill).
4. **Curate the README** with this pass's changes and usage counts.
5. **Record**: an upkeep journal at the run date, tagged `upkeep`, with the inventory summary, each change (path, version, reason), deferred candidates and anything the user should decide. Report to the user any merge or deletion that touched the user's own documents.

### 8.5 Topic research

Full skill: [skills/irminsul-topic-research.md](../skills/irminsul-topic-research.md). Rationale: [topics/irminsul-research.md](../topics/irminsul-research.md).

Builds a self-contained subject article from several sources, with a bounded breadth-first frontier: default depth 1 and at most eight topic pages counting the starting pages, one writer per topic, smallest depth first. Reaching the chosen depth finishes the scope; neighbors left unexplored are not pending work. Only concrete unresolved checks become `jobs/research` items: an unanswered selected question after an interruption, an unreadable required source, or contradictory evidence needing a specific check.

### 8.6 Repair and README curation

Full skill: [skills/irminsul-maintain.md](../skills/irminsul-maintain.md). Fixes broken links, stale claims, duplicate scopes and misleading instructions on the smallest surface (renames through `document.move` so inbound links follow), keeps each convention in one document, and curates the README's agent region: edit only between the agent markers with the observed version, stop and report if the markers are missing, then re-read `system.README` and confirm every byte outside the agent region is unchanged.

### 8.7 Deep research

Full skill: [skills/research-in-depth.md](../skills/research-in-depth.md); workflow script: [skills/research-in-depth-workflow.md](../skills/research-in-depth-workflow.md). For a question that needs many outside sources and one cited report: query the vault first, split the question into mutually exclusive subtopics, fan researchers out (a Leyline workflow, then delegated tasks, then harness subagents, then a narrower solo pass), have one writer synthesize the report, and fold the durable findings into topics. How the workflow script is installed and run: [scheduled-passes.md §3.1](scheduled-passes.md#31-the-deep-research-workflow-route).

## 9. Document templates

Generic shapes. Text in angle brackets is a placeholder.

**Skill** (`skills/<slug>.md`; an abstract that lets an unfamiliar agent decide whether to open it; metadata `{tags:[…], source_refs:[…]}`). Full examples: [../skills/](../skills/).
```markdown
# <Imperative title>
Use when <conditions>. Not for <neighbors; link them>.
Inputs: <what the caller supplies>.
## 1. <Step group>
1. <Imperative step with a visible result>.
## Done when
<Observable completion; what to report.>
Rationale: [[<topic>]]. Evidence: [[<journal>]].
```

**Topic** (`topics/<subject>.md`; abstract describes the subject; metadata `{tags, source_refs}`)
```markdown
# <Subject>
<What it is and why it matters, 2-3 sentences.>
## <Mechanism / contract / decision sections>
<Claims, each dated or conditioned where it can change, with source pointers.>
## Status
<At most one short paragraph; progress logs belong in journals.>
Related: [[<topic>]], [[<skill>]].
```

**Session journal** (`journals/<date>/journal-<date>-<harness>-<id>.md`; metadata `{session, event_date, timezone, tags, source_refs, host?}`)
```markdown
# <Date> — <session summary>
## HH:MM — <episode>
Asked: … Did: … Observed: … Corrected by user: …
Skills used: [[<skill>]]. Topics updated: [[<topic>]].
```

**Research job** (`jobs/research/<slug>.md`; metadata `{kind: research, status: queued}`): question, target topic, why it matters, source pointers, next action, completion condition.

## 10. Bootstrapping a new vault

1. Deploy Xylem (see [xylem/spec/03 §12 Minimal reproduction plan](../../xylem/spec/03-service-mcp-and-operations.md)). Register it in every harness's MCP config under the name `irminsul` (HTTP URL ending in `/mcp`, auth header if needed; use this name rather than an arbitrary one, because Leyline only discovers `irminsul`, `xylem` or `xylem.md`), so Leyline finds it automatically. For Claude Code use user scope (`claude mcp add -s user`), because the hub reads only the user-scope registrations.
2. Configure collections so that `journals/`, `topics/` and `skills/` are indexed. Set directory `contexts` describing each memory kind, and set `search.metadata_fields` to include `tags` and `event_date`.
3. Write `readme.md` with the two regions. Start with a user region covering section 5.2's list, and an empty agent region.
4. Copy the seed documents into the vault at the same paths: the skills in [../skills/](../skills/) (query, learn, skill-edit, topic-research, retrospective, upkeep, maintain, research-in-depth and its workflow script) and the topics in [../topics/](../topics/), including the conventions topic `irminsul-memory`. Step-by-step: [README, Seed documents](../README.md#seed-documents).
5. Schedule the weekly retrospective, then upkeep, in one firing of a persistent Leyline curator agent's weekly scheduled task ([scheduled-passes.md](scheduled-passes.md)).
6. Check: a new Leyline session's first prompt carries a hidden `<leyline-note>` with the README. `GET /readme` returns the body. A grouped search returns separate `topics` and `skills` groups.

## 11. Known gaps and non-goals

- No code enforces the README regions, the metadata keys, journal naming or the one-journal-per-session-per-day rule. Retrospective and upkeep passes clean up drift after the fact.
- Jobs have no lease or scheduler. Claiming is a version-guarded edit.
- Leyline primes only harnesses that register the vault. A harness without a matching MCP registration gets no README and no `!` / `$` picker.
- The README is the only document injected. Curated skills and linked topics are read on demand.
