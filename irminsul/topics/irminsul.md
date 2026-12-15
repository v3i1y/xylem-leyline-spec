---
abstract: Irminsul's architecture and ownership boundaries, three-memory model, shared README instructions, online and retrospective learning, skill improvement, evidence and persistence, with links to the detailed conventions.
metadata: {tags: [irminsul, architecture, agent-instructions]}
---

# Irminsul

Irminsul is a shared, evolving memory for the user and their agents. It retains experience, turns experience into explanatory knowledge, and maintains procedures that improve through use. It is a deployment of Xylem whose conventions and workflows are ordinary Markdown documents; there is no separate workflow server behind the notes.

## System architecture and ownership

Four responsibilities are deliberately separate:

| Layer | What it owns | What it does not do |
|---|---|---|
| Xylem document store | Current Markdown, structured metadata, version guards, parsed links, outlines, search and model-backed answers | Assign special database types to journals, topics or skills |
| Live vault | Shared agent instructions in README, memory categories, workflow and source-reading skills, tags and examples | Run a background agent because a note contains instructions |
| Agent host | Tools and source connections, task execution, subagents and scheduled invocations | Become the sole owner of the shared memory |
| Deployment operations | PostgreSQL, API/UI services, provider credentials, index configuration, snapshots and restore | Reset evolved content from bootstrap seeds |

This separation makes the memory usable across machines. An agent needs the remote MCP connection and its own source-access tools, not a mounted copy of every note. Concurrent changes resolve through numeric document versions: a failed version check means rereading and reconciling, not overwriting another agent's learning.

A deployment runs one Xylem instance named `irminsul` on a server host (for example `<server-host>`). Its API (for example `https://irminsul.<your-domain>`) is the primary interface; a companion web UI (for example `https://irminsul-ui.<your-domain>`) is the browser workspace. Hosted model calls happen in Xylem, while mail, local files and cluster reads happen through the executing agent's own connectors. Keep a separate runtime document in the vault that records the actual host, URLs, database, snapshot schedule and restore procedure of your deployment.

## The three kinds of memory

| Type | Address | What a useful page contains |
|---|---|---|
| Episodic | `journals/YYYY-MM-DD/` | An event or coverage interval: actors, observations, actions, outcomes, corrections and original evidence |
| Semantic | `topics/` | A consolidated explanation of a subject: mechanisms, relationships, decisions, examples, limits and open questions |
| Procedural | `skills/` | When to use a method, required inputs, steps and decision points, expected outcomes and checks |

These are content distinctions, not schemas. [[irminsul-memory]] holds the conventions: journal dating and session journals, topic identity, job vocabulary, metadata, tags and links. A topic works like a focused encyclopedia article; [[irminsul-research]] defines that standard. Jobs under `jobs/` are continuation documents, not a fourth memory type.

## Shared instructions and discovery

The root README is Irminsul's AGENTS.md-equivalent. Every agent reads it through `mcp__irminsul__system_README`, which returns the full body directly without search or models; `GET https://irminsul.<your-domain>/readme` serves the same text. A host's local AGENTS.md contains only the pointer "Read and follow instruction in tool `mcp__irminsul__system_README`", so the shared rules live in one place.

README has two regions. The user-managed region carries the user's own rules: mandatory querying, online-learning triggers, skill creation, environment awareness, behavior and writing style. Agents never edit it. The agent-managed region carries a curated skill catalog with one-line triggers and a compact memory summary; the curation section of [[irminsul-maintain]] keeps it current from observed use.

Work begins with a query that includes topics and skills ([[irminsul-query]]). Retrieved topics are hints and past records, not current external state. Skills are ordinary pages found by the same queries or opened directly from the catalog; they need no `SKILL.md` packaging. Named search groups return topics, skills and journals as separate rankings so one category cannot hide another.

## Learning during work and afterward

| Memory | During a task ([[irminsul-learn]]) | During a retrospective ([[irminsul-retrospective]]) |
|---|---|---|
| Journal | Append the triggering episode to the session's day journal first | Reconstruct a bounded period from original sources with explicit coverage |
| Topic | Correct the affected claim at depth zero | Research selected subjects to depth one within a page budget ([[irminsul-topic-research]]) |
| Skill | Apply a clear user correction; otherwise record feedback | Form skills from recurring evidence and resolve pending proposals ([[irminsul-skill-edit]]) |

Online learning runs in a subagent carrying the parent's session identity, so one session's captures share one journal per local day. Missed online contributions are expected: task-focused agents often do not notice they learned something, so retrospectives read original activity rather than trusting the vault to be complete. A routine retrospective covers the previous local week plus at most one catch-up unit and keeps source gaps explicit. A separate weekly upkeep pass ([[irminsul-upkeep]]) then works on the vault itself: it compacts oversized topics, merges redundant pages, deepens shallow ones and trims or demotes unused skills. Run both on a schedule, for example from a persistent Leyline agent with a weekly scheduled task. Before such scheduling existed, retrospectives were run by hand and soon stopped running regularly.

Research has two independent depths: how far it traverses the topic graph and how thoroughly it studies each page. The chosen traversal depth is a completion boundary; unexplored neighbors are not a backlog, and only a concrete unresolved check becomes a job.

## From an incident to reusable knowledge

Consider an agent reporting that a service migration succeeded because a pod became Ready. The user then finds that authenticated writes fail.

1. The journal records the attempted migration, the observed pod state, the failed user operation and the correction, dated by the episode rather than the later import.
2. The service or storage topic explains the distinct readiness layers: process health, mounts, credentials, data consistency and actual operations. It incorporates other migrations instead of becoming a report about this one.
3. The migration skill receives a focused correction requiring an authenticated operation after cutover, while keeping its existing no-delete and rollback behavior.
4. Later executions test whether that step catches the same class of problem. Retrospectives can recover failures that were never reported online.

One episode produced three documents. They remain one piece of evidence, not three confirmations, and a journal need not produce both a topic and a skill.

## Skill improvement

Skills compose through wiki links that state the trigger, inputs and expected result; the link itself executes nothing. Feedback names the actual cause, whether an unclear instruction, a missing prerequisite, wrong guidance, a discovery failure, an external outage or an instruction simply ignored, because each calls for a different response. A clear user correction takes effect immediately; an uncertain change can wait as a labeled proposal beside the instruction it would alter until later executions supply evidence. Irminsul deliberately has no benchmark environment: it learns from future executions and retrospective audits, which keeps maintenance low at the cost of weaker experimental control. [[irminsul-skill-learning]] explains the design and its lineage.

## Evidence and provenance

Every memory should let another agent reopen the evidence behind it. References are compact, one repo-and-commit per revision, and sit in `source_refs` or beside the claim. Database timestamps are not event dates. A journal, topic and skill descended from one episode are one piece of evidence, not three. [[irminsul-evidence]] explains what each kind of source supports.

## Persistence and evolution

Bootstrap seeds are initial content only. Once initialized, the live vault is the maintained copy, including README and skills; reapplying seed text would erase improvements, so later deployments preserve documents and database-owned model settings. Snapshots capture historical state but not every intervening edit, which is why feedback journals quote the exact instruction and version that caused a problem.

The central tradeoff is a generic storage service with inspectable, revisable workflow knowledge. The benefit is a small backend with evolving behavior. The cost is that agents must actually discover and follow the instructions, source access stays host-dependent, and research quality still needs review. That tradeoff is why the boundary sits where it does.
