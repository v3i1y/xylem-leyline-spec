# Irminsul feature checklist

One checklist for the Irminsul memory convention, grouped by area. Tick an item (`- [x]`) when your replica shows the described behavior; the item text is the acceptance check. Priorities: **P0** is needed for a minimal working vault, **P1** for day-to-day parity, **P2** is polish. Items marked "convention" are vault content or agent behavior, not server code, so you satisfy them by writing documents and skills rather than by building features.

Spec: [spec/memory-conventions.md](spec/memory-conventions.md). Overview and build order: [README.md](README.md). Server-side features that Irminsul depends on are tracked in more detail in the [Xylem](../xylem/) and [Leyline](../leyline/) checklists; the items below cover only what the memory convention relies on.

## Vault layout and document model

- [ ] **Three memory directories** (P0): `journals/YYYY-MM-DD/`, `topics/` and `skills/` exist and are indexed by Xylem's default search scope. Reserved `_system/` and `operations/` hold no memory.
- [ ] **Vault-unique slugs** (P0): every document slug is unique across directories (lowercase letters, digits, `.`, `_`, `-`; starts with a letter or digit), so `[[slug]]` resolves without a path.
- [ ] **Version is a concurrency token** (P0): every mutation takes `if_version` (`null` to create); a link target appearing or moving updates the source's `links` without bumping its version.
- [ ] **Abstract on every memory document** (P0, convention): topics, skills and journals are written with a non-empty abstract.
- [ ] **Metadata keys** (P0, convention): `tags`, `source_refs`, and on journals `event_date` (matching the folder), `timezone` and `session` are set on creation through `document.write`.
- [ ] **Whole-object metadata writes** (P0): agents read, merge and resend the complete metadata object. A partial `set.metadata` provably replaces the whole object.
- [ ] **Journal creation never by append** (P1, convention): a journal created by `document.append` (`null` abstract, `{}` metadata) is treated as a defect and fixed.
- [ ] **Research jobs** (P2, convention): `jobs/research/<slug>.md` with `kind: research` and `status` in queued/running/done/blocked. Claimed by a version-guarded edit.

## Links and retrieval

- [ ] **Wikilinks resolve** (P0): `[[slug]]`, `[[dir/slug]]`, `[[slug#Heading]]`, `[[slug|label]]`, `![[slug]]` and relative or root-anchored Markdown links appear in the document's server-owned `links` array; links in code, escaped text and comments do not.
- [ ] **Moves rewrite inbound links** (P1): `document.move` of a topic or skill rewrites every referencing body, keeping labels and subpaths, so merges keep the graph intact.
- [ ] **Journal-to-skill links as usage record** (P1): `document.list` on `journals` with `links_all: ["<skill>"]` returns the journals that used a skill.
- [ ] **Grouped search with topics and skills always in scope** (P0): one `query.search` with `groups` returns separately ranked `topics` and `skills` results.
- [ ] **Date-bounded journal search** (P1): `time_range` on `metadata.event_date` filters journals by episode date, not edit time.
- [ ] **Tag filtering** (P1): `metadata_contains: {"tags": [...]}` restricts results without changing relevance.
- [ ] **Structured lookups with `query.sql`** (P1): a read-only SELECT over `documents` (with computed `path`) finds today's journal for a session by `directory` and `metadata->>'session'`, and writes or multiple statements are rejected.
- [ ] **Reranker sees tags and event dates** (P2): `search.metadata_fields` includes `tags` and `event_date`, and directory `contexts` describe each memory kind.

## README

- [ ] **Root README served** (P0): `system.README` returns root `readme.md` with body and version. A missing file returns `-32001`, and the read never creates content.
- [ ] **Plain-text README endpoint** (P1): `GET /readme` returns the exact body as text/plain with `no-store`, 404 when absent, 503 on fault.
- [ ] **User and agent regions** (P0, convention): the README has the `USER MANAGED CONTENT` and `AGENT MANAGED CONTENT` comment-marked regions, and agents only rewrite the agent region.
- [ ] **Curated Skills list** (P1, convention): grouped one-line `[[slug|label]] — when to use` entries that agents open directly.
- [ ] **Memory Summary** (P2, convention): compact working context, durable rules and recent focus, each linking to its topic.

## Leyline README injection

- [ ] **Vault discovery from harness MCP config** (P0): for each harness, the first enabled HTTP registration named `irminsul`, `xylem` or `xylem.md` (case-insensitive) gives an endpoint (`/mcp` becomes `/rpc`, headers copied); a URL not ending in `/rpc` after the rewrite gives none.
- [ ] **Per-harness config sources** (P1): Claude Code user-scope `~/.claude.json`, Codex `$CODEX_HOME/config.toml` and Antigravity `~/.gemini/config/mcp_config.json` are read, and a vault registered there flips the agent's `irminsul` flag. OpenCode and project-scope Claude registrations give no vault.
- [ ] **Periodic refresh and README cache** (P0): endpoints and README bodies refresh at start, every 5 minutes and on config change. A failed or empty read keeps the last good copy.
- [ ] **Priming before the first prompt** (P0): a session's first sent prompt carries the README inside a hidden `<leyline-note>`, and `primed` is saved per session in the hub DB.
- [ ] **Fallback note** (P1): when no README body is cached, the note tells the agent to call `system_README` itself.
- [ ] **Separate-context delivery** (P1): adapters advertising `_meta.leylineContext` receive the note in `_meta.leyline.context`, not in the prompt text. Client-sent `_meta.leyline` is stripped.
- [ ] **Re-prime after compaction** (P0): after compaction the README is delivered again, mid-turn by steering or a wake prompt, and retried on failure.
- [ ] **Skip native subagents** (P1): native subagent sessions are not primed.
- [ ] **Priming retried on failure** (P1): a prompt that carried the note and was cancelled or failed resets `primed`, so the next prompt carries it again.
- [ ] **Fork inherits priming** (P2): a forked session keeps the original's incognito flag and `primed` value and is not primed a second time.
- [ ] **Incognito mode** (P1): an incognito session gets the hub's incognito instructions (at most 20,000 characters) instead of the README, a set-aside notice when switched mid-session, and child sessions inherit incognito.

## Xylem tool preloading

- [ ] **Always-load tool schemas** (P2): MCP `tools/list` marks `query_search` and `document_read` with `_meta: {"anthropic/alwaysLoad": true}`, except for request hosts listed in `XYLEM_MCP_PRELOAD_EXCLUDE_HOSTS`.

## Composer references

- [ ] **`!` document picker** (P2): typing `!text` lists name matches (skills, then topics, then others, prefix matches first) plus lexical search hits, from the session's harness vault (any vault as fallback), at most 50 results (default 12); an empty query lists `skills/*.md`.
- [ ] **`$` skill picker** (P2): `$text` searches only `skills/`, and `$5` or `$(` does not trigger it.
- [ ] **`irminsul://` reference expansion** (P2): a picked document is sent as `irminsul://<path>` and the hub replaces it with an instruction to read that path with `document_read`.

## Learning workflows (vault skills)

- [ ] **Core vault skills written** (P0, convention): query, learn, skill-edit, topic-research, retrospective, upkeep and maintain procedures exist under `skills/` in the standard skill shape. Backed by the seed documents: satisfied by the "Seed documents" items below ([README](README.md#seed-documents)).
- [ ] **Online learning by subagent** (P0, convention): a learning trigger appends a `## HH:MM — <episode>` section to the session's day journal (one per session per local day, found by `metadata.session`) and makes depth-0 topic edits or skill feedback.
- [ ] **Skill feedback triage** (P1, convention): the cause is classified (wrong step, not discovered, not followed, external), and only the first two change the skill. Uncertain changes become labeled proposal blocks.
- [ ] **Weekly retrospective** (P1, convention): a scheduled pass writes a `retrospective` period journal with `coverage_start`/`coverage_end` and Coverage, Events, Interpretation (including Tool failures) and Follow-ups sections, then updates topics, skills and the README.
- [ ] **Weekly upkeep** (P1, convention): runs after the retrospective within a budget (default 6 changes, 2 merges). It compacts, merges, deepens, trims or demotes, and writes an `upkeep` journal.
- [ ] **Topic research with bounded frontier** (P2, convention): research runs to a stated depth and page budget, and only concrete unresolved checks become jobs.

## Seed documents

Each item is satisfied by copying the file into the vault at the same path with `document.write` (abstract and metadata from its YAML block, body without it) and reading it back with `view: "links"`. Steps: [README, Seed documents](README.md#seed-documents).

- [ ] **Seed `skills/irminsul-query.md`** (P0, convention): [file](skills/irminsul-query.md) is in the vault, and the README's Curated Skills list links it.
- [ ] **Seed `skills/irminsul-learn.md`** (P0, convention): [file](skills/irminsul-learn.md) is in the vault, and an online-learning subagent following it creates the day journal with `document.write`, not append.
- [ ] **Seed `skills/irminsul-skill-edit.md`** (P0, convention): [file](skills/irminsul-skill-edit.md) is in the vault.
- [ ] **Seed `skills/irminsul-maintain.md`** (P0, convention): [file](skills/irminsul-maintain.md) is in the vault, and a curation run leaves every byte outside the README's agent region unchanged.
- [ ] **Seed `skills/irminsul-topic-research.md`** (P1, convention): [file](skills/irminsul-topic-research.md) is in the vault.
- [ ] **Seed `skills/irminsul-retrospective.md`** (P1, convention): [file](skills/irminsul-retrospective.md) is in the vault, with its `<host-…>` placeholders replaced by your hub hosts.
- [ ] **Seed `skills/irminsul-upkeep.md`** (P1, convention): [file](skills/irminsul-upkeep.md) is in the vault.
- [ ] **Seed `skills/research-in-depth.md`** (P2, convention): [file](skills/research-in-depth.md) is in the vault.
- [ ] **Seed `skills/research-in-depth-workflow.md`** (P2, convention): [file](skills/research-in-depth-workflow.md) is in the vault, and the script is saved as `<leyline home>/workflow-scripts/irminsul-deep-research.js` on each hub that should offer it, with the SHA-256 the page states, so `list_workflows` shows it.
- [ ] **Seed `topics/irminsul-memory.md`** (P0, convention): [file](topics/irminsul-memory.md), the conventions topic, is in the vault and the seed skills' `[[irminsul-memory]]` links resolve.
- [ ] **Seed `topics/irminsul.md`** (P1, convention): [file](topics/irminsul.md) is in the vault, with the example URLs replaced by your own vault host.
- [ ] **Seed `topics/irminsul-evidence.md`** (P1, convention): [file](topics/irminsul-evidence.md) is in the vault.
- [ ] **Seed `topics/irminsul-research.md`** (P2, convention): [file](topics/irminsul-research.md) is in the vault.
- [ ] **Seed `topics/irminsul-skill-learning.md`** (P2, convention): [file](topics/irminsul-skill-learning.md) is in the vault.
- [ ] **Seed links resolve** (P0): after all seed documents are written, `document.read` with `view: "links"` on each shows no unresolved `[[slug]]` other than the optional deployment-specific pages the skills mark "if the vault has one".

## Scheduled passes

Spec: [spec/scheduled-passes.md](spec/scheduled-passes.md).

- [ ] **Curator persistent agent** (P1): a Leyline persistent agent (for example `@irminsul-curator`) exists with a charter scoped to the weekly passes, and its harness has the vault registered as `irminsul`, so its sessions are primed with the README.
- [ ] **Weekly schedule without an end date** (P1): the curator owns one `scheduled_task_create` task with a weekly `cron` in the user's IANA timezone and no `ends_at`, and its firing arrives as a `schedule.fired` inbox entry.
- [ ] **Retrospective before upkeep** (P1): one firing runs the retrospective skill, then the upkeep skill; the upkeep pass starts only after the `retrospective` journal for the same week is saved.
- [ ] **Missed week recovered** (P2): after the hub was down over a scheduled time, the coalesced `missed` run's retrospective adds the uncovered week as its one catch-up interval.
- [ ] **Health gate** (P2): an optional gate `script` that cannot reach the vault skips the run, and the skip is recorded with its exit code.
- [ ] **Deep-research route available** (P2): the curator (not a workflow worker) can start `run_workflow` with the `irminsul-deep-research` script, and the result arrives as a new message.

## End-to-end check

- [ ] **Bootstrap check** (P0): on a fresh setup, a new Leyline session shows the README note, `GET /readme` works, and a grouped search returns `topics` and `skills` groups.
