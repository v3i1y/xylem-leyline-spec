---
abstract: The procedure for deep research on a question needing many sources and one synthesized, cited report: query the vault first, decompose into mutually exclusive subtopics, fan researchers out through the Leyline workflow engine or delegated tasks (harness subagents as fallback), synthesize one report, then fold the durable findings back into the vault. Start here; the workflow script itself is a separate artifact page, [[research-in-depth-workflow]], needed only for the workflow-engine route.
metadata: {tags: [workflow, research, delegation, leyline, subagents, irminsul]}
---

# Research a question in depth

Use when a request needs many sources and a synthesized, cited report: comparing options, tracing a trend or history, surveying a market or a literature.
Building or revising a vault article is [[irminsul-topic-research]]; a correction found mid-task is [[irminsul-learn]]; a single factual lookup needs neither.

## Inputs

The question and its temporal, geographic or jurisdictional constraints, the as-of date, how many researchers the caller will pay for, and any earlier report on the same question to extend.

## Route

Take the first route actually available, and name it in the report.

1. **Leyline workflow engine.** The script and its arguments are [[research-in-depth-workflow]]. Leyline shares no saved scripts between hubs, so either the host has it at `~/.leyline/workflow-scripts/irminsul-deep-research.js`, where `list_workflows` offers it by `name`, or you pass that document's code block to `run_workflow` as `script`. Either way one call fans the researchers out and synthesizes the report, with a harness, model and effort per stage, and returns a `run_id` whose result arrives as a new message — do not poll. The script carries the researcher and writer prompts, so the caller supplies only `args`.
2. **Leyline delegated tasks.** `delegate_task` once per subtopic. Each returns a `task_id` and reports back as a message; `task_wait` blocks at most 50 s, so end the turn instead of waiting.
3. **Harness subagents.** The native Agent or Task tool, every researcher spawned in one turn so they run in parallel.
4. **Nothing to delegate to.** Research directly with a deliberately narrower frontier, and say the scope was reduced.

Three constraints shape any script: it cannot read the clock (`Date.now()` and `Math.random()` throw), so the as-of date arrives in args; an agent placed on another hub does not share this host's filesystem, so notes travel as return values and never as paths; and a workflow agent cannot start a workflow, so a researcher cannot fan out again.

## Frame the question

1. Clarify only what would change how the research is conducted — an ambiguous acronym, an unstated jurisdiction, a name with two referents. Unattended, state the assumption and proceed.
2. Query the vault first with [[irminsul-query]]: an existing topic may answer part of the question, `jobs/research` may hold queued work on it, and an earlier report may be there to extend.
3. Decompose into mutually exclusive, collectively exhaustive subtopics — three by default, one for a single factual question, four or five for distinct facets, entities or regions, more only for an enumerable set. Duplicate a subtopic only where independent viewpoints genuinely disagree. Eight agents run at once.
4. Size a model-selection study to what the user asked for, and time-box it. "Help me identify the best model" asks for a decision, not a benchmark program. Before starting, set a time limit and a short candidate list; at the limit, give the pick and what stayed unmeasured, and go deeper only if the user asks. This rule comes from a user stopping an embedding study that had grown too large: "the research is taking too long, can we make a decision fast, I wasn't expecting the research to be this heavy".

## Run

Each researcher gets its subtopic, objective, key questions, source types and the inherited constraints including the as-of date; the vault first and outside sources second; and the notes contract — Takeaway, Cited Findings, Inferences, Gaps, with an inline source on every fact, vault citations as `path@version`, conflicts left visible, and anything unsourced moved to Gaps rather than asserted.

A researcher that measures models (benchmarks, evals, embeddings) runs on a GPU node's hub (for example `node: "<gpu-node>"`), never on the user's primary workstation or laptop; a researcher placed on such a host is told not to run models or download weights there. This rule exists because a research agent's embedding benchmark once crashed the user's main machine.

Allow one gap-closing round at most, then synthesize what you have. The writer reads only the notes and returns a BLUF paragraph, three to five signpost headers, dense narrative prose with inline citations, and a conclusion of new implications only, marking which claims rest on vault belief rather than fresh evidence.

## Deliver, then persist

Save the report and its notes in the session's folder and give the user the absolute path with a short summary. Then journal the run and fold the durable findings into `topics/` through [[irminsul-topic-research]]: the report is the deliverable, the topic is the memory. Queue `jobs/research` only for a concrete unresolved check, never for subtopics deliberately excluded.

## Done when

The report sits at a path the user has been told, the vault carries the journal entry and the topic revisions it implied, and unanswered selected questions are reported apart from deliberate scope bounds.

Route 1 is the observed branch, measured with two researchers and one writer on a macOS hub, and with three Claude researchers and one writer (about 5 minutes) on a Windows hub, after copying the script to `C:\Users\<user>\.leyline\workflow-scripts\irminsul-deep-research.js`. Routes 2 to 4 reuse the same prompts but are untested, as is the script's `structured` branch for JSON notes. Researchers need the irminsul MCP server for the vault step; check that every harness you place researchers on (for example Claude Code, Codex, OpenCode) has it, and tell a researcher on a host that lacks it to skip that step rather than fail.

Conventions: [[irminsul-memory]] and [[irminsul-evidence]]. Source routes: the vault's source-selection and public-web reading skills, if it has them. Orchestration: the vault's Leyline agents-and-workflows topic; the harness-native equivalent is the harness's own workflow or subagent feature (for example Claude Code workflows).
