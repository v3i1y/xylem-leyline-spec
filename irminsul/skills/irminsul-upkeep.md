---
abstract: Weekly whole-vault health pass, run after the weekly retrospective. Inventory topics and skills by size, age and usage. Then, within a bounded budget, compact oversized topics, merge redundant topics or skills, deepen shallow topics, trim or demote unused skills, drain the research job queue and curate the README.
metadata: {"tags": ["workflow", "maintenance", "curation", "irminsul"]}
---

# Keep the vault healthy

Use this for the scheduled weekly upkeep or a request to tidy the vault as a whole. It improves existing topics and skills; it does not read new activity. Recovering missed activity is [[irminsul-retrospective]], which runs first so this pass sees its output. A single broken route or drifted convention goes straight to [[irminsul-maintain]].

Inputs: the budget (default: up to six document changes, at most two of them merges) and any focus the caller names.

## 1. Inventory

1. Read the latest retrospective and upkeep journals (`tags: ["retrospective"]` or `["upkeep"]`). Carry forward what the last upkeep deferred.
2. List topics and skills by size and age with `query.sql`. For example, run this with `["topics"]`, then with `["skills"]`:
   `SELECT directory || '/' || slug AS doc, length(body) AS len, updated_at FROM documents WHERE directory = $1 ORDER BY length(body) DESC`
3. For each candidate skill, count the journals that link to it: `document.list` on `journals`, `recursive: true`, `links_all: ["<slug>"]`. Journal links are the usage record ([[irminsul-memory]]).
4. List open items under `jobs/`.

The result is a candidate list, not yet a work list.

## 2. Pick the work

Score candidates against these signals and take the most valuable ones within budget. Prefer pages that recurring work reads.

| Signal | Action |
|---|---|
| Topic over about 25 KB, or one that grew mostly by appended episodes | Compact: restructure it into an article, move episode detail into linked journals, drop superseded claims |
| Two topics or skills with overlapping scope or near-duplicate abstracts | Merge: keep one, `document.move` or redirect the other, repair callers |
| Topic that is short, lists sources without explaining them, or that retrospectives keep re-asking about | Deepen with [[irminsul-topic-research]] (depth 0 or 1, small page budget) |
| Skill over its size target ([[irminsul-skill-edit]]) or with steps nobody follows | Trim with [[irminsul-skill-edit]] |
| Skill with no linking journals for a long time, or a superseded skill | Demote it from the README; keep the page unless it is wrong or fully duplicated |
| Pending skill proposal with new evidence | Accept or reject it per [[irminsul-skill-edit]] |
| `jobs/research` item whose check is now possible | Run it, or close it with the reason |

Before editing, state the selected items and the reason for each. Write the rest down as deferred.

## 3. Do the work

1. Read the whole document and keep its version. Find callers with `document.list` and `links_all`.
2. Compacting keeps every durable fact somewhere: in the compacted article, a linked journal or a narrower topic. Never delete the only copy of evidence. Aim for an article an unfamiliar agent can read in one pass.
3. Merging follows step 4 of "Repair conventions" in [[irminsul-maintain]]. Re-point inbound links and read back with `view: links`.
4. Procedural changes go through [[irminsul-skill-edit]]. Factual doubt goes through [[irminsul-topic-research]].
5. Edit with version guards. On a version conflict, reread and reconcile. Never overwrite another agent's change.

## 4. Curate README

Run the "Curate README" section of [[irminsul-maintain]] with this pass's changes and the usage counts from step 1. No change is a valid result.

## 5. Record

Write one journal under `journals/YYYY-MM-DD/` (the run date), tagged `upkeep`. It contains:
- the inventory summary (counts, largest topics, unused skills)
- each change with its path, version and reason
- deferred candidates for the next run
- anything the user should decide

## Done when

The selected items are changed and read back, links resolve, the README is curated or confirmed unchanged, and the upkeep journal lists the changes and the deferred work. Report to the user any merge or deletion that touched the user's own documents, and anything that needs their decision.

Rationale: [[irminsul-skill-learning]] and [[irminsul-research]]. Conventions: [[irminsul-memory]]. Edit mechanics: the Xylem document API (if the vault has a topic for it, for example `xylem-documents`).
