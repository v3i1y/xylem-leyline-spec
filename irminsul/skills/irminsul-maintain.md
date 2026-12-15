---
abstract: Repair vault conventions and routes, and curate the README's agent-managed skill list and memory summary, while keeping the user-managed README region byte-for-byte unchanged.
metadata: {"tags": ["workflow", "maintenance", "curation", "agent-instructions", "irminsul"]}
---

# Maintain the vault and README

Use this when a route breaks, conventions drift, or duplicate procedures confuse discovery. Also run it at the end of each retrospective pass to curate the README.
This skill edits vault documents. The weekly whole-vault sweep that selects compaction, merge and trim work is [[irminsul-upkeep]], which calls this skill. Deployment, model and index changes are operational tasks: follow the vault's runtime or operations topic, if it has one (for example `irminsul-runtime`).

## Protect the README boundary

`readme.md` is the shared instruction file that every agent reads through `system.README`. It has exactly one user-managed region and one agent-managed region:

```text
<!-- USER MANAGED CONTENT START, DO NOT TOUCH -->
<!-- USER MANAGED CONTENT END -->
<!-- AGENT MANAGED CONTENT START-->
<!-- AGENT MANAGED CONTENT END -->
```

Edit only the text between the agent markers. Use `document.edit` with the observed version, never a whole-body write. If the markers are missing or out of order, stop and report; do not guess ownership. Report a stale or inconsistent user rule to the user; an agent never corrects one. Only an explicit user request naming the change permits editing protected text.

## Repair conventions

1. Read the affected documents and keep their versions. Find callers with `document.list` and `links_all: ["<slug>"]`, and unresolved targets with `view: links`. Page to the end when the dependency set matters.
2. Classify the problem: broken link, stale claim, duplicate scope, misleading instruction or retrieval gap.
3. Fix the smallest surface: the affected documents and their immediate callers. Factual doubt goes to [[irminsul-topic-research]]. Procedural change goes to [[irminsul-skill-edit]].
4. Rename with `document.move` so inbound links follow. To merge duplicates, compare their evidence and callers, then keep one route from the old reference. Delete only when the task calls for it and the evidence is kept elsewhere.
5. Each convention lives in one document:
   - memory, metadata, tags, dates and jobs: [[irminsul-memory]]
   - evidence scope: [[irminsul-evidence]]
   - API and edit contracts: the vault's Xylem topics, if it has them (for example `xylem`, with edits in `xylem-documents`)

   When the same rule appears in several places, keep one and link the rest.
6. Read back every change and check links. Journal a material maintenance episode through [[irminsul-learn]]. Skip typo fixes.

Never restore seed text over the live vault.

## Curate README

Run this after a retrospective's journals, topics and skills are saved, or on request. Input: the current README and this pass's saved references.

**Curated Skills.** Keep the list to skills that sessions actually use or that prevent expensive mistakes. The usage evidence is the set of journals linking to a skill: `document.list` on `journals` with `links_all: ["<slug>"]`.
- Each entry is a resolving wiki link plus a one-line "when to use".
- Group entries by a few stable work areas, with host limits visible.
- Promote a new skill when evidence supports it. Demote entries that are obsolete, superseded or unused.
- A router entry replaces several leaves only when it states the selection decision and links them.
- Removing an entry does not delete the skill.

**Memory Summary.** Roughly 500 to 900 words of concrete working context for an unfamiliar agent. It covers:
- who the user is and how they work
- which hosts run what, and where repositories live
- environment boundaries
- a dated recent-focus section
- a map of where deeper knowledge lives

Prefer facts an agent will act on over lessons about memory itself. Link each cluster to its topic. Merge repeats, qualify dated observations and drop stale entries. The summary is derived recall, not evidence and not a task queue.

**Save and verify.**
1. Review both sections together for duplication, unsupported claims and conflict with the user region.
2. Edit the agent interior with the observed version.
3. Call `system.README` again and confirm that every byte outside the agent region is unchanged.
4. Count the curated targets and check that each link resolves.
5. Report promotions, demotions and summary changes. If nothing changed, leave the README untouched and say so.

## Done when

Report the changed references, the reason for each change, the verification performed and the remaining gaps. A valid link proves that the route exists, not that agents follow it.
