# Running the weekly passes

Irminsul relies on two periodic passes to recover what working agents missed and to keep the vault in shape: the **weekly retrospective** ([skills/irminsul-retrospective.md](../skills/irminsul-retrospective.md)) and the **weekly upkeep** ([skills/irminsul-upkeep.md](../skills/irminsul-upkeep.md)). Neither Xylem nor Leyline knows what these passes are. Something has to start an agent on a schedule and tell it to follow those two skills. This file describes how the original setup does that and how to set it up yourself.

Related: [memory-conventions.md §8](memory-conventions.md#8-learning-workflows-vault-procedures) (summaries of the procedures), [Leyline scheduled tasks](../../leyline/spec/02-agent-tools-and-orchestration.md#7-scheduled-tasks), [Leyline persistent agents](../../leyline/spec/01-architecture-and-sessions.md#11-persistent-agents-persistent-agents), [persistent agents and schedules in the clients](../../leyline/spec/04-apps-and-ui.md#14-persistent-agents-in-the-clients).

## 1. Why a schedule, and why this order

The topic [topics/irminsul.md](../topics/irminsul.md) records the reason: before the passes were scheduled, retrospectives were run by hand and soon stopped running regularly. Task-focused agents miss many online-learning triggers, so without a periodic review the vault quietly falls behind.

The order is fixed: **retrospective first, then upkeep.**

1. The retrospective reads new activity (journals, agent transcripts, harness memory files) for the previous local week, writes the period journal, enriches topics, forms or revises skills, tracks repeated tool failures, and curates the README.
2. The upkeep pass reads no new activity. It works on the vault as a whole (compact, merge, deepen, trim or demote, drain research jobs) and starts by reading the latest retrospective journal, so it must see that pass's output. It then curates the README again with its own changes and usage counts.

Both end with the "Curate README" section of [skills/irminsul-maintain.md](../skills/irminsul-maintain.md). Running the curation twice is intended: "no change" is a valid result the second time.

## 2. The original setup: a persistent "Irminsul curator" agent

In the original deployment a single **persistent Leyline agent** (call it `@irminsul-curator`) owns both passes. A persistent agent ([leyline/spec/01 §11](../../leyline/spec/01-architecture-and-sessions.md#11-persistent-agents-persistent-agents)) is a named worker with a home hub, a workspace folder (`CHARTER.md`, `NOTES.md`, handoffs) and a chain of harness sessions, exactly one active at a time. That fits the job:

- **No end date.** A scheduled task owned by a regular session must have `ends_at`; one owned by a persistent agent may omit it ([leyline/spec/02 §7](../../leyline/spec/02-agent-tools-and-orchestration.md#7-scheduled-tasks), "Owner"). The weekly schedule can run indefinitely.
- **Survives context loss.** When the agent's session is restarted (by the user or its own `request_restart`), it writes a handoff and the next session continues from it. `NOTES.md` carries working memory between weeks, such as which hosts were unreachable last time.
- **Hub restarts are handled.** Firings missed while the hub was down are coalesced into one run marked `missed` ([02 §7](../../leyline/spec/02-agent-tools-and-orchestration.md#7-scheduled-tasks), "Missed firings"). The retrospective's own catch-up rule (one older uncovered interval per run) then recovers the skipped week.
- **Reports through chat.** The agent tells the user what happened with `chat_send` and raises decisions with `request_user` or a worksheet ([02 §8](../../leyline/spec/02-agent-tools-and-orchestration.md#8-asking-the-human)).

### 2.1 Set it up

1. **Make sure the vault reaches the agent.** The curator's harness must have the vault registered under the name `irminsul` (see [memory-conventions.md §6.1](memory-conventions.md#61-finding-the-vault-irminsults)), so its session is primed with the README and can call `query_search`, `document_read` and the write tools.
2. **Create the agent** in the Leyline app (Agents, New agent) or with `_leyline/agents/create {handle, name?, workspace?, charter?, harness, model?, effort?, mode?, start?}` ([01 §11.3](../../leyline/spec/01-architecture-and-sessions.md#113-lifecycle)). Pick a capable model; these passes read many transcripts and edit many documents. Use a permission mode that lets it write vault documents and read the agent transcript folders without stopping for approval, because nobody is there to answer.
3. **Write the charter** (`CHARTER.md`). A short example:

   ```markdown
   # Irminsul curator
   Goal: keep the shared Irminsul vault complete and healthy.
   Scope: the weekly retrospective and the weekly upkeep, run in that order, each
   following its vault skill (skills/irminsul-retrospective.md, then
   skills/irminsul-upkeep.md). Read the skill fresh from the vault every run; never
   work from a remembered copy.
   Non-goals: product work, deploys, editing the README's user-managed region.
   Authority: create and edit journals, topics, skills and jobs/research items;
   curate the README's agent-managed region.
   Ask the user (request_user) only for: a merge or deletion touching the user's own
   documents, a stale user rule, or a required source that stays unreadable.
   Report each run with chat_send: coverage, documents changed, open items.
   ```

4. **Create the schedule.** From the agent's session call `scheduled_task_create` (or use the schedule editor on the agent's Settings page, [04 §14](../../leyline/spec/04-apps-and-ui.md#14-persistent-agents-in-the-clients)):

   ```json
   {
     "name": "Weekly Irminsul retrospective + upkeep",
     "cron": "0 6 * * 1",
     "timezone": "<your IANA timezone>",
     "prompt": "Run the weekly Irminsul passes. 1) Read skills/irminsul-retrospective.md from the vault and follow it for the previous local week (Monday 00:00 to Monday 00:00), plus at most one older uncovered interval. 2) When it is done and its journals are saved, read skills/irminsul-upkeep.md and follow it with the default budget. Report both results with chat_send."
   }
   ```

   Parameters and limits: `cron` is five fields or `@weekly`-style shorthands, evaluated in the IANA `timezone` (default: the hub's zone); `prompt` up to 32 KB ([02 §7](../../leyline/spec/02-agent-tools-and-orchestration.md#7-scheduled-tasks)). The firing reaches the agent as a `schedule.fired` inbox entry.

   Use the user's own timezone. The retrospective's default window is the previous local week, Monday to Monday, so a Monday-morning firing covers exactly the week that just ended.

5. **Optional gate script.** `script` runs before each firing; a non-zero exit skips that run. A useful gate is a quick vault health check (for example `curl -fsS https://<your-vault-host>/readme > /dev/null`), so a run does not start against an unreachable vault and write nothing. A skipped run is recorded with its exit code; the next week's retrospective catches the gap.

6. **Check the first run.** Use "run now" in the schedule list (`_leyline/schedules/run_now`) once, then confirm that the vault has a `retrospective` journal at the coverage start date with `coverage_start`/`coverage_end` metadata, an `upkeep` journal at the run date, and that the README still matches byte for byte outside the agent region.

### 2.2 One firing or two

Put both passes in **one** firing, as above, so the upkeep cannot start before the retrospective finishes. Two separate crons (for example Monday 06:00 and Monday 12:00) only guess at how long the retrospective takes; a busy week or a slow transcript read can make the upkeep run on a stale vault. If you do want two tasks, have the upkeep's prompt first check that the latest `retrospective` journal covers last week and stop with a note if it does not.

### 2.3 Without a persistent agent

The same prompt works from any scheduler that can start an agent:

- **A regular Leyline session** can own the schedule with `scheduled_task_create`, but it must set `ends_at` ("choose the shortest span that works"), so you renew it periodically. Each firing is a new turn in that session, and the session's context grows every week until compaction.
- **Without Leyline**, run the harness headless from the operating system's scheduler (cron, launchd, Task Scheduler) with the same prompt. The harness must have the vault registered, and without Leyline nothing injects the README, so start the prompt with "Call the irminsul MCP server's `system_README` tool, read the whole document and follow it."

## 3. Work the passes fan out

The passes stay one agent's job, but two steps benefit from other hosts or other agents:

- **Memory-store sweep (retrospective).** The retrospective lists Claude Code's auto-memory files changed since the last coverage end on every host that runs a hub. The curator reaches other hosts with `delegate_task` or `send_message` with `node` ([02 §3](../../leyline/spec/02-agent-tools-and-orchestration.md#3-delegation-tools), [02 §4](../../leyline/spec/02-agent-tools-and-orchestration.md#4-messaging-and-session-control-tools)). At most 4 delegated children run at once per parent, and delegation depth is at most 2.
- **Topic enrichment.** The retrospective calls [skills/irminsul-topic-research.md](../skills/irminsul-topic-research.md) at depth 1 with an eight-page budget. Each topic has exactly one writer, and parallel work finishes a depth before dispatching the next, so topic research may be split across delegated tasks by topic.

### 3.1 The deep-research workflow route

A question that needs many outside sources and one cited report (not just a vault article) follows [skills/research-in-depth.md](../skills/research-in-depth.md). Its first route is a Leyline workflow script, kept verbatim in the vault at [skills/research-in-depth-workflow.md](../skills/research-in-depth-workflow.md) because hubs do not share saved scripts.

- **Install or pass the script.** Either save the code block as `<leyline home>/workflow-scripts/irminsul-deep-research.js` on each hub that should offer it (user scope; `list_workflows` then shows it by name), or pass it inline to `run_workflow` as `script`. Saved-script lookup and scopes: [02 §6.1](../../leyline/spec/02-agent-tools-and-orchestration.md#61-tools). Check the saved copy's SHA-256 against the value on the vault page; a different hash means it drifted.
- **Run it.** `run_workflow {name: "irminsul-deep-research", args: {question, today, researchers: [...], writer?, defaults?}}` returns a `run_id` at once; the result arrives later as a new message, so the caller ends its turn instead of polling. The script cannot read the clock, so `today` is passed in `args`.
- **Who may run it.** Any normal session or persistent agent. A workflow worker cannot start a workflow ([02 §6.1](../../leyline/spec/02-agent-tools-and-orchestration.md#61-tools), "Workers cannot start workflows"), so a researcher inside the workflow cannot fan out again. Run the curator as a persistent agent or a normal session, not as a workflow worker, if it should be able to start deep research.
- **Fold back.** The report is the deliverable; the durable findings go into `topics/` through topic research, and the run is journaled.

The curator uses this route when a retrospective or a queued `jobs/research` item raises a question the vault and the week's transcripts cannot answer. It is not part of every weekly run.

## 4. Feature checklist

The matching checklist items are in [FEATURES.md](../FEATURES.md) under "Seed documents" and "Scheduled passes".
