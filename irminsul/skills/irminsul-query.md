---
abstract: Find topics, skills and journals for a task: curated reads, grouped search, progressive reading, and which search mode or listing tool fits the need.
metadata: {tags: [workflow, retrieval, irminsul]}
---

# Find Irminsul memory

Use at the start of every task, as the README requires, and whenever a later step needs past evidence or a procedure.
A query is read-only. Writing happens through [[irminsul-learn]], [[irminsul-retrospective]] or an explicit request.

## Procedure

0. If the irminsul tools are missing at session start, tell the user at once; do not skip the README and carry on. Check where the server is configured: Codex reads `~/.codex/config.toml` (`[mcp_servers.irminsul]`), Claude Code reads `~/.claude.json` or `~/.claude/settings.json`. A host can have the server configured for one harness only (for example only for Codex), and an orchestrator's config import may not deliver it to the other harness's agents; check each harness's config separately.
1. A skill listed in README's Curated Skills needs no search: read it directly with `document.read`. A known slug resolves with `document.glob` and `**/<slug>.md`.
2. Search the task's own terms with `query.search`. Resolve a short or ambiguous project name through the vault before touching any checkout: when two repositories share a name stem (for example `<group>/<app>` and an older `<group>/<app>-v`), the vault topic says which one the name means; an agent that guessed wrong updated and built the wrong repo, and the user had to correct it. Keep `topics` and `skills` groups in every default query; add `journals` for past activity and `jobs/research` for unfinished work. Named groups rank each category separately so one cannot crowd out another.
3. Read abstract, metadata and snippet together. Metadata is the document's frontmatter: dates, status and session identity qualify the body. A snippet carries `start_line`/`end_line`; read a nearby range for context, or the outline first for a long document.
4. Before relying on an instruction or editing a document, read its current body and keep the returned version.
5. Follow wiki links progressively. `view: links` lists unresolved targets.
6. Treat topics as current understanding and journals as dated observations. Open the original source when that distinction changes the answer.
7. Return the documents, their versions, what they support and any coverage gap.

## Choosing a search

| Need | Use |
|---|---|
| Exact names or terminology | `mode: lexical` |
| Meaning or paraphrase | `mode: semantic` |
| Default | `mode: hybrid` |
| Complete listing regardless of index state | `document.list` or `document.grep` |
| Hard date boundary | `scope.time_range` with `field: "metadata.event_date"` |
| Documents that link one skill | `document.list` with `links_all: ["<slug>"]` |
| Synthesized answer with citations | `query.answer`, then check the cited passages |

Put temporal needs in `intent`: current applicability, original incident evidence or historical comparison. Database timestamps are not event dates.
If a required model is unavailable, say so and choose an explicit alternative instead of silently switching modes.
Scores order results; they do not confirm claims.

## Tool call notes

These are the argument mistakes agents repeat most often (counted by weekly retrospectives):

- Use full virtual paths such as `skills/irminsul-learn.md` and `topics/irminsul-memory.md`. Since Xylem v0.3.5, an existing document can omit `.md` when that exact directory and stem resolve to `<path>.md`; creation still requires `.md`. Extensionless `stat` prefers an existing directory when a directory and document share the stem. A wiki link names a slug, and Irminsul skills are not harness skills.
- Since v0.3.5, omitted `limit` defaults to 100 for `document.grep`, `document.glob` and `document.list`, and 20 for `query.search`; grouped search inherits that limit unless overridden. Explicit limits remain strict. `query.sql` still requires `limit`. List/grep accept `directory` as an alias for `path`; send only one name, and omit an absent directory rather than sending `directory: null`. Brace globs such as `{skills,topics}/**` match nothing; run one glob per directory.
- `query.sql` reads table `documents` (`path`, `directory`, `slug`, `body`, `metadata`, `updated_at`, `version`; `path` is selectable since Xylem v0.3.6). Since v0.3.5, `IN (...)` and `NOT IN (...)` accept lists of bare literals and positional parameters, for example `slug IN ($1, 'other')`; casts, expressions and subqueries inside the list remain rejected. `now()` and `AT TIME ZONE` are rejected too: compute the timestamp yourself and pass it as a literal.
- `document.edit` and, since v0.3.5, `document.multi_edit` accept `set` for abstract/metadata. Multi-edit applies ordered replacements and fields atomically; any replacement or version failure rolls back all changes. Omitted fields are preserved. `set.metadata` replaces the whole object.
- `document.edit` and `document.append` on an existing document require `if_version` from a fresh read; a call without it fails.
- Creating a document uses JSON `if_version: null`; since v0.3.5, `document.write` and `document.append` also accept the string `"null"` or integer `0` as create-only aliases. An existing target still conflicts; booleans and other version types are not aliases.
- In `old_string`, a newline is a real newline, not the two characters `\n`.
- Invented parameters (about 11 calls across 4 hosts in one week): `document.grep` takes one `path` (or `directory`) string plus `glob`, and `before`/`after` for context; there is no `paths`, `directories` or `context`. `document.read` takes `path`, `start_line`/`end_line` and `view`; there is no `slug`, `offset` or `limit`. `document.edit` takes one `old_string`/`new_string`; several replacements go to `document.multi_edit` (`edits`).
- Other repeats in one week across all hosts: `query.sql` without `limit` (~10), `document.grep` `paths` (~8), `document.read` `start_line` past the end ("Line range is outside", 9; read the outline or `line_count` first), skill paths with `/SKILL.md` (3; a skill is `skills/<slug>.md`), `scope.collections: ["topics"]` (2; use `scope.directories`). In `mode: lexical` a word followed by a colon is a field name (`dist:win` fails to parse); quote it or use hybrid.
- More repeats (checked live): `query.search` `snippet_chars: 0` fails (6 Codex workflow workers in one week); it must be > 0, or omit it for the default. `query.sql` refuses anything but `documents` in `FROM`: a function, `unnest(...)`, `LATERAL` or `VALUES` there fails with "unsupported construct List" or "Qualified SQL references must name document columns"; call a set-returning function in the select list instead (`SELECT path, jsonb_array_elements_text(metadata->'tags') AS tag FROM documents`). `regexp_split_to_table` is unsupported. These work: `IN` with literals or `$n`, `= ANY($1)` with an array param, a comma self-join of `documents`.
- `query.search` `scope.time_range.field` accepts only `created_at`, `updated_at` or a dotted metadata path such as `metadata.event_date`; a bare `event_date` fails with "Invalid parameters" (seen about once a week over two consecutive weeks).

Paging, metadata projection and the hit shape are documented in Xylem's search API reference. Memory conventions are in [[irminsul-memory]].
