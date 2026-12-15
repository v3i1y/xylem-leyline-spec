---
abstract: The three memory types and where new information belongs; the single home for journal dating, session journals, topic identity, job vocabulary, metadata, tags, links, versions and README ownership.
metadata: {tags: [irminsul, conventions, memory, tagging]}
---

# Irminsul memory

Irminsul keeps three kinds of memory as ordinary Markdown directories. They are content conventions, not database types: Xylem stores every document the same way and attaches no meaning to custom metadata keys.

| Memory | Directory | Question it answers |
|---|---|---|
| Episodic: journals | `journals/` | What happened, what was observed, what did someone do? |
| Semantic: topics | `topics/` | What do we currently understand about this subject? |
| Procedural: skills | `skills/` | How should an agent perform this task under these conditions? |

Work items under `jobs/` hold concrete unfinished work. They are continuation documents, not a fourth memory type and not an execution service: nothing runs because a job exists.

## Where new information belongs

| New information | Home | Example |
|---|---|---|
| A dated attempt and its result | Journal | A migration's copied data, failed login and later successful authenticated write |
| A durable explanation or relationship | Topic | Why service readiness differs from usable migrated data |
| A repeatable action with conditions and checks | Skill | Quiesce writers, copy consistently, verify data, test a real operation |
| A concrete unresolved check | Research job | A bounded question and the next source to examine |
| A raw binary, long trace or external artifact | Its original location | A database dump, image set or complete chat transcript |

One event can inform several homes. A storage failure may yield a journal, a correction to a storage topic and feedback on a migration skill; those three documents still descend from one episode and are not three confirmations. A reusable lesson is topic knowledge, tagged `pattern`; execution feedback is a journal tagged `feedback`. Neither needs its own directory.

## Journals

Entries live in `journals/YYYY-MM-DD/`, one date folder directly under `journals/`. The folder date is the episode's first day in the user's timezone, never the day the entry was written or imported. `metadata.event_date` matches the folder; `event_end_date`, or offset-bearing `event_start`/`event_end` when clock times are actually known, record richer timing. Date-only sources do not justify inventing a clock time or timezone.

Online captures from one agent session share one journal per local day, identified by `metadata.session` (`<harness>:<id>`, for example `claude-code:<uuid>`). Later episodes append as sections. Codex session ids are UUIDv7, so their first 8 hex characters encode a timestamp and repeat across sessions started close together: on one host in one observed week, 47 eight-character prefixes were shared by 191 of 265 Codex sessions. A Codex journal name or a coverage grep therefore needs the full id (or at least the first 13 characters, through the second group); `codex-01a21e82.md` is ambiguous and a prefix grep overstates coverage. Claude Code ids are random UUIDv4, where 8 characters are normally enough. [[irminsul-learn]] is the procedure; [[irminsul-retrospective]] writes period journals with an explicit Coverage section.

Journals that record a skill defect or a user correction carry the `feedback` tag and link the skill. Those links are also the vault's record of which skills sessions actually use.

## Topics

A topic is named for its subject, not for the source that first described it: `filesystem-model-registry`, not `codex-memory-filesystem-model-registry`. The slug stays stable when new sources, hosts or repositories contribute. Evidence from repositories, conversations, mail and runtime observation about the same subject belongs on the same page; split only along subject boundaries, never by source type or ingestion batch.

A topic should read like a focused encyclopedia article: a reader learns the mechanisms, contracts and decisions from the page and returns to sources only to verify or to inspect a newer revision. [[irminsul-research]] defines that standard and how research reaches it. Navigation pages such as a project index (`projects`) or a concept map (`knowledge-map`) are deliberately indexes and stay distinguishable from subject articles.

## Jobs

A `jobs/research/<slug>.md` document owns a concrete unresolved check: a selected question left unanswered, a required source that could not be read, or contradictory evidence that needs a specific further look. The body states the question, the target topic, why it matters, source pointers, the next action and the completion condition.

Metadata: `kind: research` and `status` one of `queued`, `running`, `done`, `blocked`. `blocked` requires a stated unblocking condition. A session claims a job by a guarded edit that names itself; there is no automatic lease or scheduler. Topics never carry a pending-check flag; the job owns the follow-up and the topic keeps the uncertainty beside the affected claim. Reaching a research pass's chosen depth completes its scope; unexplored neighbors are not pending work.

Other job folders (for example `jobs/backfill/` for one-time imports or audits) may use their own vocabulary, such as `complete` or no status; treat them as historical records rather than as research jobs.

## Metadata

Metadata is the document's frontmatter-equivalent, returned whole with every read and shown above the Markdown in the UI. Keep it small and flat, with a field only when it serves filtering, retrieval, workflow state or an essential reference:

- `tags`: distinct subject strings, reusing existing terms. `pattern`, `feedback` and `retrospective` are the cross-cutting ones.
- Event dates as described under Journals; `status` and `kind` for jobs.
- `source_refs`: a flat list of strings that reopen the evidence. For a repository, one repo-and-commit URL per relevant revision. A URL, file URI or thread reference is usually enough; a reference already cited in the body or a linked journal need not repeat here.

Nothing else: no file sizes, mtimes, hashes, file inventories, import receipts, tool arguments, pagination counters or nested provenance records. Xylem already owns creation and edit timestamps and versions. A limitation that changes how a claim should be read belongs in prose beside that claim.

Supplying metadata on a write replaces the whole object, so an edit that changes tags must carry the other keys. The Xylem document API documents the write and edit contracts.

## Tags and links

Tags group documents across directories and constrain retrieval through `metadata_contains`; they do not boost relevance. A filter fragment:

```json
{"scope": {"directories": ["topics"], "metadata_contains": {"tags": ["pattern", "export"]}}}
```

Wiki links identify specific related knowledge, skills or evidence. A tag never substitutes for a link to the affected skill or supporting episode. Inline hashtags are not a second tag system.

## Versions and time

Document versions are concurrency tokens, not a revision history. A conflicting write means another agent learned something; the response is to reread and reconcile, never to retry the old replacement. Scheduled snapshots recover capture-time history; a feedback journal can quote the exact instruction text that mattered.

Database timestamps describe when a document changed. They are not event dates and do not make an old observation current. A topic qualifies version-specific or dated claims in prose; one whole-document review date cannot qualify every fact in a multi-source article.

## README

The root README is the shared AGENTS.md-equivalent that every agent reads through `system.README`. Its user-managed region holds the user's instructions and is protected from agent edits. Its agent-managed region holds a curated skill list and a compact memory summary: derived recall that routes into the vault, not a second source of truth. The curation section of [[irminsul-maintain]] maintains that region.
