---
abstract: Dedicated or retrospective topic research. Covers the bounded breadth-first frontier, the steps for researching one topic, the test for a self-contained article, and when a jobs/research item is warranted.
metadata: {"tags": ["workflow", "research", "semantic-memory", "irminsul"]}
---

# Research a topic

Use this for a dedicated research request, a queued `jobs/research` item, or the knowledge step of [[irminsul-retrospective]].
Online corrections use [[irminsul-learn]] instead.

## Inputs and bounds

Inputs: starting topics or questions, evidence pointers, traversal depth and page budget.
Default: depth 1 and at most eight topic pages, counting the starting pages. A caller's tighter bound wins. An explicit vault-wide request can go beyond it.
Before reading, state the selected questions, depth, page budget and completion condition.
Depth is a boundary, not a quota. Neighbors beyond it are out of scope, not pending work.

## Build the frontier

1. Match existing topics by subject with [[irminsul-query]]. Check `jobs/research` for queued or running work on the same question.
2. Seed the queue with the starting topics at depth 0, giving a reason for each one.
3. Work the smallest depth first and keep a visited set. Admit a neighbor only when it serves a selected question and fits within the depth and page budget.
4. Each topic gets one writer. In parallel work, finish a depth before dispatching the next one.

## Research one topic

1. Read the current article and its linked journals. Pick readers for the original material using the vault's source-selection skill (for example a `find-sources` skill), if it has one.
2. Write down the questions the article must answer and the claims to verify. Include evidence that could disprove them.
3. Read original items: implementation, specifications, incident records, user decisions. Follow a data flow from end to end rather than reading one type definition.
4. Reconcile intent, implementation and observed behavior. Keep disagreements and version boundaries next to the claim they affect.
5. Write a coherent article, or a focused revision that keeps the correct existing content. Integrate new material into the right section instead of appending a digest.
6. Save with a short flat `source_refs` list, with one repo-and-commit reference per revision. Read it back and check the links.

## Completion test

A finished topic teaches the subject the way a focused encyclopedia article does. A reader should be able to explain how it works, answer its main practical questions and understand its significant choices without reopening the sources.

For a software subject that normally means:
- purpose and use cases
- stack
- components and data flow
- data model and invariants
- design decisions and their reasons
- APIs and configuration, with meaningful examples
- deployment and operation
- known limits

Adapt this to the subject. Empty template sections and a list of source locations are not knowledge.

Check central claims against primary material. Report real source gaps rather than filling them. A long page can still fail this test.

## Queue only concrete checks

Save `jobs/research/<slug>.md` only in these cases:
- a selected question is still unanswered after an interruption
- a required source could not be read
- contradictory evidence needs a specific further check

The body states the question, the target topic, why it matters, source pointers, the next action and the completion condition. Metadata: `kind: research` and `status: queued | running | done | blocked`.

To claim a job, make a guarded edit that names the session. When the edit changes `status`, read the current metadata and send the complete merged object, because `set.metadata` replaces the whole object rather than merging keys. Use `blocked` only with a stated unblocking condition.

A completed pass that answered its selected questions needs no job. Excluded neighbors and general uncertainty do not get jobs.

## Done when

Return the created, updated and re-confirmed topics, the questions answered, material evidence limits and any job references. Keep unfinished selected work separate from deliberate scope boundaries.

Conventions: [[irminsul-memory]] and [[irminsul-evidence]]. Rationale and graph model: [[irminsul-research]]. Edit mechanics: the Xylem document API (if the vault has a topic for it, for example `xylem-documents`).
