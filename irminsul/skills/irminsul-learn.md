---
abstract: Online learning during a task: append the episode to the session's day journal, then make a depth-0 topic correction or apply skill feedback. Run in a subagent with the caller's session identity.
metadata: {tags: [workflow, online-learning, journaling, irminsul]}
---

# Learn during a task

Use when an online-learning trigger in the README fires: a surprising fact, a vault record that disagrees with reality, a user request to remember something, a repeated or failed skill, or a user correction.
Run in a subagent when the harness has one. The caller passes its session identity `<harness>:<id>` (for example `claude-code:<uuid>`), the episode, source pointers and any affected topic or skill. A learning agent that already has these does not delegate again.

The session id is the harness's own transcript id: the Claude Code session UUID (prefix `claude-code:`, never Leyline's `claude:` from session links; four journals in one week used the Leyline form), the Codex thread id, the OpenCode `ses_…` id. It is never a workspace, scratch-folder or desktop-workspace id, a workflow label or a task label (`claude-code:iss-12-ios-app-…`, `claude-code:abc-73-worker`). An in-process subagent (Claude Code Agent tool, worktree subagent) has no transcript id of its own: it uses the parent's real `<harness>:<uuid>`, which the coordinator puts in the spawn prompt (from its `<leyline-note>`), and sets `work_package` to its task. If the id did not reach you, leave `session` out, add `session_note: "parent id not passed"`, and name the journal after the work package; never write a placeholder such as `unknown` or `unavailable` (four journals did in one week). A workflow agent also sets `workflow` (run id) and journals only a durable lesson; review and repair rounds with nothing durable write none, and the coordinator journals the run (step 4 of the Author procedure in the Leyline workflow skill). With `work_package` set, keep one journal per work package per day (add `AND metadata->>'work_package' = $3` to the lookup). Record `host` as the Leyline hub name of the machine that did the work, lowercase and short (`<host-a>`, `<gpu-node>`), not the raw `hostname` output (`<host-a>.local`, `<Owners-MacBook-Pro>.local`, an all-caps Windows `<HOST-B>` and "<host-a> (learning agent); work on <gpu-node>" all appeared in one week's journals and split host queries). A learning agent on another host records the host where the work ran. That is the hub the session runs on (its `<leyline-note>` names it), not a host the scratch folder, the task or the learning agent's own hub suggests: two sessions on one host were once journaled under another host's name.

## 1. Journal the episode

One journal per session per local day (in the owner's local timezone unless the vault says otherwise). Each episode is a new section, not a new file.

1. Look up today's journal for this session:

```json
{"method":"query.sql","params":{"sql":"SELECT slug, directory, version FROM documents WHERE directory = $1 AND metadata->>'session' = $2","params":["journals/YYYY-MM-DD","<harness>:<id>"],"limit":5}}
```

   Since Xylem v0.3.6 `query.sql` can also select `path` from `documents`.
2. Found: `document.append` a section `## HH:MM — <episode>` with the returned version. On a conflict, reread and append again.
3. Not found: create it only with `document.write` at `journals/YYYY-MM-DD/journal-YYYY-MM-DD-<session-slug>.md`, `if_version: null`, the text in `content` (there is no `body` parameter; load the tool schema first), an `abstract` and `metadata` (`session`, `event_date`, `timezone`, `tags`, `source_refs`). Never create a journal with `document.append`: it leaves metadata `{}` and no abstract. Never paste YAML front matter into the body.
4. Keep the abstract a short summary of the whole day (aim for 600 characters or less). To change metadata, read it and send the complete merged object with `document.edit` (or `multi_edit` plus `set`): `set.metadata` replaces the whole object.
5. Past local midnight, start a new journal in the new day's folder and link the previous one.

A section records what was asked, what the agent did, what was observed and what the user corrected, each attributed. A journal is not a running log: sections summarize outcomes and decisions, not every gate run or commit. A rule the user gave keeps its scope and conditions (project, period, budget) and the user's words, so it does not spread to unrelated work. A lesson that contradicts the README's Behavior Traits is saved only as the user's explicit, scoped instruction.

A session that keeps working after its last learning pass loses its later commits, deploys and issues. Append a closing section at the end of a long session, at each fast-dev exit, and after a merge or deploy: what shipped, where, and what is still open. When a later turn or a `request_user` answer resolves an item a section left pending (blocked, awaiting the user), append a short outcome note then. Link the topics and skills involved; those links are the vault's record of which skills get used. Tag `feedback` when a skill failed or the user corrected the agent, and link that skill.

## 2. Correct a topic (when the trigger is a fact)

Depth 0: update every topic the episode's new facts touch, with one focused edit each; no fixed count. Edit the existing claim rather than repeat it in another topic.

1. Find the topic through [[irminsul-query]] and read it.
2. Edit the claim the evidence changes in place, with a date or condition and a source pointer; keep the rest. A topic is current understanding, not a progress log: commit lists, gate timings and dated status paragraphs belong in the journal. A project topic keeps at most a short status paragraph; its abstract describes the subject. Replace `source_refs` entries rather than accumulating them.
3. If no topic covers the subject and the fact is durable, create a short page under `topics/` named for the subject. Mature articles follow [[irminsul-topic-research]]; an online pass does not start one.
4. If a selected question stays unanswered because a source could not be read, queue it under `jobs/research` as described in [[irminsul-memory]]. Do not leave a check flag on the topic.

## 3. Give skill feedback (when the trigger is procedural)

1. Read the skill; note its version and the instruction that failed or was missing.
2. Name the cause: wrong or missing step, skill not discovered, skill not followed, or external failure. Only the first two change the skill.
3. A clear user correction is applied now with [[irminsul-skill-edit]], scoped to what the user said. An uncertain diagnosis stays in the journal section for retrospective review.

## Done when

The journal section is saved and its path and version are returned, any topic edit is saved and read back, and any skill change names its version.

Evidence behind these rules (from the original vault's journals and retrospectives): a partial `set.metadata` dropped fields; topics turned into progress logs, journals used task labels as session ids, and late work after the last learning pass was lost. One retrospective counted 17 journals with task-label sessions (a coordinator's spawn prompt said "claude-code session for <issue>" instead of passing its real id), 5 day journals created by append with empty metadata, pending items never closed after the work shipped, one journal at 71.6 KB with a 4.5 KB abstract, and `SELECT path` failing with UndefinedColumn in journal subagents.

Conventions (these three are topics: read `topics/irminsul-memory`, not `skills/irminsul-memory`, which nine sessions tried in one week): [[irminsul-memory]] for metadata, sources and jobs; [[irminsul-evidence]] for what a source supports; Xylem's document API reference for version guards and append semantics.
