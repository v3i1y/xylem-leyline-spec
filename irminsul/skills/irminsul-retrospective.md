---
abstract: Weekly or requested review of a period. Select a bounded window (by default the previous local week), establish source coverage, write the period journal, enrich topics, form or revise skills, track repeated tool failures, then curate the README.
metadata: {"tags": ["workflow", "retrospective", "router", "irminsul"]}
---

# Review a period

Use this for the scheduled weekly retrospective or an explicit request to review a time window. It recovers learning that working agents did not capture online, and it enriches all three memories. Whole-vault health (oversized, redundant or shallow topics; unused or overlapping skills) belongs to [[irminsul-upkeep]], which runs after this pass.

## Select the window

1. Use the caller's dates and source scope when they are given. Otherwise cover the previous local week, Monday 00:00 to Monday 00:00 in the user's timezone. Weekends count.
2. Read the latest retrospective journals (`tags: ["retrospective"]`) and any `jobs/research` coverage-recovery items for the same sources. Judge coverage from their bodies, not from edit timestamps.
3. If they show a missed week or an unread source interval, add at most one older uncovered week or interval. The routine scope is last week plus one catch-up unit. Do not claim the days between two windows.
4. Read the vault's source-priority topic for this deployment (for example `irminsul-sources`). Then read its source-selection skill (for example `find-sources`) for the readers available on this host. State the window, sources and known gaps before reading.

## Establish coverage

1. Query existing journals for the window with [[irminsul-query]], including online session journals, so events are linked rather than retold.
2. Read original user and agent activity through the selected readers. Deduplicate by source identity.
3. Record each unavailable source or unread range. A missing source is a gap, not evidence of inactivity.
4. For a required source gap, save or update one `jobs/research` recovery item with the missing interval and source. Leave a blocked source explicit and review the others.
5. Sweep agent memory stores. On every host that runs a Leyline hub (for example `<host-a>`, `<host-b>`, and `<gpu-node>` while its hub runs), list Claude Code's auto-memory files changed since the last retrospective:
   `find ~/.claude/projects -path '*/memory/*.md' ! -name MEMORY.md -newermt <last coverage_end>`
   (Windows: `%USERPROFILE%\.claude\projects\*\memory\*.md`).
   - Reach other hosts with Leyline `delegate_task` or `send_message` with `node`, or over SSH where your host access rules allow it.
   - Read Codex's memory store with the vault's Codex-memory reader skill, if it has one.
   - Treat each memory as a derived claim written by an agent, not an original. Check it against the vault and, for a quoted user rule, against the session transcript.
   - Fold new or contradicting facts into skills and topics like any other evidence.
   - List files, dispositions and conflicts in the period journal. A good worked example is a dated journal such as `journal-YYYY-MM-DD-claude-builtin-memory-harvest-<host>`.
   - Never edit or delete the memory files. Leave out memories that hold secrets or private codes.

## Write the period journal

Write one journal under `journals/YYYY-MM-DD/` at the coverage start date, tagged `retrospective`, with `coverage_start` and `coverage_end` metadata. It has four parts:

- **Coverage:** interval, timezone, sources read, sources unavailable.
- **Events:** chronological, each with actor, time, observation and source pointer. Link existing detailed journals instead of repeating them. Calendar entries are plans, not attendance.
- **Interpretation:** kept separate from events. Include user corrections and friction even when the task eventually succeeded.
- **Follow-ups:** links to the topics changed, skills changed and jobs queued.

A week with no material learning still gets a short coverage-only entry, so the next run knows the interval was inspected. For a busy week, group events by day or project and link session journals rather than retelling them.

## Enrich topics

1. Pick starting topics from events, discrepancies, repeated questions and the skills used. Prefer subjects that affect recurring work or contradict current understanding.
2. Invoke [[irminsul-topic-research]] with the starting set, source pointers, depth 1 and an eight-page budget, unless the caller set something else.
3. Review the result against the completion test in that skill. Rechecking an existing page counts as much as creating one.

## Form and improve skills

1. Compare recurring tasks, successful methods and difficulties across the evidence. Prioritize episodes with clear user frustration or repeated corrections.
2. Read the relevant existing skills.
3. Invoke [[irminsul-skill-edit]] for each supported creation or revision, passing the evidence, applicability and known successful behavior. Retrospective evidence can create a skill without a separate user request.
4. Review pending proposals that gained evidence.

## Track repeated tool failures

1. While reading transcripts, note each failed tool call: the tool, the error kind (invented or misspelled parameter, wrong type, unknown tool, schema not loaded, server error, permission denied), the session, and what the agent did next.
2. Count recurrence across sessions, and across weeks using the **Tool failures** lists in earlier retrospective journals. A single failure followed by a correct retry is noise. The same failure in two or more sessions or weeks is a pattern.
3. For a pattern, name the cause and fix it where it lives:
   - A misleading vault instruction or a missing step goes through [[irminsul-skill-edit]].
   - When agents confuse one tool's parameters with another's, add a one-line note to the skill that calls the tool.
   - A confusing tool description or a server bug goes to the user (or the project's issue tracker) with the evidence.
4. Add a **Tool failures** list to the period journal's Interpretation: tool, error, count this window, sessions, trend since the last retrospective, action taken. When a pattern exists, add the `tool-failures` tag.

## Refresh README

Invoke the "Curate README" section of [[irminsul-maintain]] with this pass's saved references. It reviews the curated skill list and the memory summary. No change is a valid result.

## Done when

Report coverage, journals written, topics changed or re-confirmed, skills created or revised, repeated tool failures and their fixes, README changes, and unresolved work with job links. Name any required source that was not read. Do not call the retrospective complete when a required source was not read.
